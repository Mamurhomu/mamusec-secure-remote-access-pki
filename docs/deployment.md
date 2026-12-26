# Deployment runbook (sanitized)

These examples describe the lab implementation, with non-live addresses and account identifiers. Review all changes and substitute your **own** privately stored values before executing anything. Existing Docker volumes, workflows and secrets must be preserved. No private key or root certificate from the real lab is distributed here.

## 1. Verify existing network, DNS and cloud enrollment

On the Windows client:

```powershell
nslookup login.tailscale.com
tailscale status
tailscale netcheck
```

When the configured AD DNS server was offline, external DNS lookups timed out. Restoring the domain controller and flushing DNS resolved the login problem.

On the existing Linux network server:

```bash
hostname
ip -br addr
ip route
cat /etc/os-release
sysctl net.ipv4.ip_forward
sudo iptables -L FORWARD -n -v
sudo ufw status verbose
```

Preserve Docker and Tailscale firewall chains. Do not flush iptables or set forwarding to unrestricted ACCEPT.

## 2. Install and authenticate Tailscale

Review the official installation method first. The lab used:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo systemctl status tailscaled
sudo tailscale up --accept-dns=false
tailscale status
tailscale ip -4
```

Authenticate using your own existing tailnet account; never commit auth links, tokens or keys. The DNS option was used to preserve the router's existing DNS settings. From a client, verify the peer tunnel with `tailscale ping <ROUTER_TAILSCALE_IP>`. The local peer test showed direct responses in 1–2 ms, not a measurement of cellular latency.

## 3. Subnet router and access control

IPv4 forwarding was already active in the actual lab. If absent, review the host's routing/firewall requirements and configure persistent forwarding following the official subnet-router guide.

```bash
# Example subnet only; replace with the private authorized subnet.
sudo tailscale set --advertise-routes=192.0.2.0/24
tailscale status
sudo iptables -L ts-forward -n -v
sudo iptables -t nat -L ts-postrouting -n -v
```

In the admin console:

1. Back up the existing policy; preserve other required sections.
2. Remove or narrow any unrestricted grant that would overlap these rules. Use [the example](../configs/tailscale-grants.example.json) as a pattern, substituting your own identity and destinations.
3. Validate and save the policy, then approve only the intended route in Machines.
4. Connect the mobile client on cellular data, keeping the exit node disabled.
5. Test allowed services and compare a denied connection with a locally confirmed working baseline.

The example allowlist is SSH, Splunk web, RDP to the domain controller and n8n HTTPS. Only SSH, Splunk and n8n were positively validated. Direct n8n HTTP was permitted during the initial test; TCP 443 is the intended final remote grant. Re-check the actual policy before marking direct HTTP denied.

## 4. Validate n8n and Nginx before TLS

On the n8n server:

```bash
sudo docker ps
sudo docker inspect n8n --format '{{json .Mounts}}'
sudo docker compose ls
sudo nginx -t
sudo ss -tlnp
```

Review volume paths privately; inspect environment settings with care because they may reveal credentials. The existing Nginx installation initially served its default page. A site configuration was created with the n8n backend on TCP 5678, enabled through the normal sites-enabled symlink, checked with `nginx -t`, and reloaded. A local request with the correct Host header returned HTTP 200 and n8n's HTML.

## 5. Create an internal CA and sign the server certificate

The original lab CA was created on the application server for learning. In a hardened setup, perform CA signing in a separate protected environment, ideally offline. Keep an encrypted backup and transfer only the CSR to the signer and signed certificates back to the server.

On the CA system, with a fresh private directory:

```bash
sudo install -d -m 700 /root/lab-ca
sudo openssl genrsa -aes256 -out /root/lab-ca/rootCA.key 4096
sudo chmod 600 /root/lab-ca/rootCA.key
sudo openssl req -x509 -new -key /root/lab-ca/rootCA.key \
  -sha256 -days 3650 -out /root/lab-ca/rootCA.crt \
  -subj "/O=MamuSec/CN=MamuSec Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
sudo openssl x509 -in /root/lab-ca/rootCA.crt -noout -subject -issuer -dates
```

On the n8n host, generate the server key and CSR. Never place private keys in this repository.

```bash
sudo install -d -m 700 /etc/nginx/ssl
sudo openssl genrsa -out /etc/nginx/ssl/n8n.key 2048
sudo chmod 600 /etc/nginx/ssl/n8n.key
sudo openssl req -new -key /etc/nginx/ssl/n8n.key \
  -out /etc/nginx/ssl/n8n.csr -subj "/O=MamuSec/CN=automation.example"
```

Copy the CSR securely to the signer, and prepare a reviewed SAN extension file using [the example](../configs/n8n-san.example.cnf), substituting the actual service DNS name and IP. On the signer, after staging the CSR and extension file in the CA directory:

```bash
sudo openssl x509 -req -in /root/lab-ca/n8n.csr \
  -CA /root/lab-ca/rootCA.crt -CAkey /root/lab-ca/rootCA.key \
  -CAcreateserial -out /root/lab-ca/n8n.crt -days 365 -sha256 \
  -extfile /root/lab-ca/n8n.ext
sudo openssl verify -CAfile /root/lab-ca/rootCA.crt /root/lab-ca/n8n.crt
```

Transfer the signed leaf and public CA certificate to the appropriate hosts. Place the leaf certificate at `/etc/nginx/ssl/n8n.crt`; preserve the server key. The passphrase and CA signing key remain with the signer.

## 6. Nginx and host firewall

Back up the site configuration. Adapt [the example site](../configs/n8n-nginx.example.conf) with your real hostname and private IP, then enable it using the distribution's Nginx site mechanism.

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo ss -tlnp | grep :443
# Use your real HTTPS endpoint and trusted public CA certificate:
sudo curl -I --cacert /path/to/public-root-ca.crt https://192.0.2.40
```

The lab received HTTP 200 with certificate verification enabled. Do not make insecure certificate bypasses permanent.

When the mobile HTTPS connection timed out, UFW's rule listing showed no TCP 443 allow rule. With default subnet-router SNAT, the n8n host sees the router's LAN source. Narrowly authorize the intended router and administrator desktop only after confirming actual source addresses.

```bash
# Documentation-only example values; substitute actual authorized source addresses.
sudo ufw allow from 192.0.2.10 to any port 443 proto tcp
sudo ufw allow from 192.0.2.50 to any port 443 proto tcp
sudo ufw status numbered
```

The reverse proxy listens on TCP 443, and the VPN policy should authorize only that service port for n8n. Docker's published TCP 5678 may bypass UFW input rules; restricting it to loopback is a separate hardening task.

## 7. Client certificate trust and validation

The public CA certificate was copied using SCP, then transferred to the mobile device. Verify the fingerprint or file hash through a trusted independent channel before installation. Never distribute the CA private key or server key.

On iOS, manually install the certificate profile, then explicitly enable trust under Settings > General > About > Certificate Trust Settings. This establishes system-wide trust: only trust a CA you control and protect. Remove the profile when it is no longer needed.

With Wi-Fi off and Tailscale on, access the real HTTPS URL. Validate login and existing workflow accessibility. The final test showed the existing workflow editor after user authentication.
