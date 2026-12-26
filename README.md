# MamuSec | Secure Remote Access & Private PKI

**Hands-on cybersecurity engineering project · Proxmox home lab · December 2026**

I designed, implemented and validated identity-controlled remote access to my private MamuSec lab using Tailscale, a Linux subnet router, Nginx, a private OpenSSL certificate authority and host firewall rules. I accessed my SIEM and an existing n8n automation workflow from an iPhone over cellular data without adding public-facing VPN or SSH port forwards.

> Portfolio edition: actual lab addresses, account identities, device identifiers and workflow details are withheld. Configuration examples use placeholders or documentation-only addresses. Screenshots are original lab evidence with permanent redactions and cropping.

## Architecture

```mermaid
flowchart TD
    C["Tailscale cloud<br/>Identity and coordination"]
    M["Remote administrator<br/>iPhone on 5G / laptop"]
    R["Linux network server<br/>Tailscale subnet router"]
    V["Private server VLAN"]
    S["Splunk SIEM<br/>TCP 8000 (HTTP at time of test)"]
    H["SSH administration<br/>TCP 22"]
    F["Host firewall<br/>Source-restricted TCP 443"]
    N["Nginx<br/>HTTPS / TLS termination"]
    A["n8n Docker container<br/>HTTP upstream on TCP 5678"]
    P["MamuSec Root CA<br/>Signs server certificate"]
    C -. "Control plane" .-> M
    C -. "Control plane" .-> R
    M == "Encrypted WireGuard tunnel" ==> R
    R --> H
    R --> V
    V --> S
    V --> F --> N --> A
    P -. "Certificate signing" .-> N
    P -. "Public CA certificate trusted by client" .-> M
```

FortiGate remains the perimeter firewall. The Linux subnet router and n8n host reside in the server network. Same-VLAN traffic may not traverse FortiGate; Tailscale grants and application-host firewall controls therefore matter. The WireGuard tunnel ends at the subnet router, while HTTPS protects the browser-to-Nginx application session independently.

## Implementation highlights

- Restored lab DNS availability when an offline domain controller prevented Tailscale cloud login.
- Reused an existing Ubuntu network server; no additional virtual machine was required.
- Joined the existing tailnet, validated peer connectivity and inspected forwarding rules before advertising the server VLAN.
- Replaced the default allow-all grant with identity- and service-specific permissions.
- Approved the subnet route and tested access from a mobile client on cellular data.
- Deployed an Nginx reverse proxy for the existing n8n Docker container.
- Created an encrypted RSA 4096-bit root CA key, issued an RSA 2048-bit server certificate with DNS/IP subject alternative names, and validated its signature.
- Enabled TLS 1.2/1.3, redirected HTTP to HTTPS and retained n8n secure cookies.
- Diagnosed remote HTTPS timeout as a missing host firewall allowance and added narrowly scoped TCP 443 rules.
- Transferred only the public CA certificate to a client; no keys or credentials are included in this repository.

## Evidence & validation

| Test | Observed result |
|---|---|
| Tailscale local peer test | Direct response, 1–2 ms on local network |
| Mobile tailnet connection | Connected over 5G |
| Splunk web access | Application responded remotely; login not tested |
| SSH to network server | Authenticated and ran Linux commands from phone |
| FortiGate GUI | Unreachable as expected; positive local comparison still needed |
| OpenSSL certificate verification | OK |
| Nginx HTTPS test | TLS verified with lab CA; HTTP 200 |
| n8n HTTPS login | Login screen loaded after correcting UFW |
| Existing n8n workflow | Opened after successful sign-in; workflow execution not tested |

### 1. VPN and remote administration

| Mobile tailnet | Remote SIEM |
|---|---|
| <img src="screenshots/01-tailnet-cellular.png" alt="Redacted mobile Tailscale connection over 5G" width="260"> | <img src="screenshots/02-splunk-over-5g.png" alt="Redacted Splunk web access over 5G" width="260"> |

<img src="screenshots/03-remote-ssh.png" alt="Remote Linux commands with IP and username redacted" width="350">

[Peer connectivity evidence](screenshots/07-peer-to-peer.png) · [Initial restricted grants](screenshots/08-initial-grants.png)

The grants screenshot is from the initial configuration, before the n8n service was migrated from TCP 5678 to HTTPS. The example configuration reflects the intended HTTPS-only remote grant.

### 2. TLS and firewall troubleshooting

| Before: secure-cookie restriction | After: HTTPS login | Authenticated workflow |
|---|---|---|
| <img src="screenshots/04-secure-cookie-error.png" alt="n8n secure cookie error before HTTPS" width="240"> | <img src="screenshots/05-n8n-https-login.png" alt="n8n login page over mobile VPN" width="240"> | <img src="screenshots/06-authenticated-workflow.png" alt="Authenticated n8n workflow with sensitive labels redacted" width="240"> |

[Certificate verification](screenshots/09-certificate-verification.png) · [Nginx HTTPS verification](screenshots/10-nginx-https-verification.png) · [UFW rules before the HTTPS fix](screenshots/11-ufw-before-https.png)

## Key security decisions

| Layer | Control |
|---|---|
| Identity | Existing authenticated tailnet; narrow grants |
| Network | Advertised server VLAN only; no exit node |
| Transport | WireGuard VPN and independently verified TLS |
| Host | Preserve Docker/Tailscale chains and restrict HTTPS sources |
| Application | Preserve n8n secure cookies and application authentication |
| PKI | Public CA distribution only; encrypted root signing key |
| Privacy | Redacted public documentation and screenshots |

## Repository contents

- [Deployment runbook](docs/deployment.md): sanitized commands and verification stages.
- [Troubleshooting and validation](docs/troubleshooting.md): failure symptoms, root causes, evidence and remaining tests.
- [Security hardening backlog](docs/security-hardening.md): outstanding improvements and risk notes.
- [Example Tailscale grants](configs/tailscale-grants.example.json): documentation-only addresses and identity.
- [Example Nginx site](configs/n8n-nginx.example.conf): TLS and reverse proxy configuration.
- [Example certificate extensions](configs/n8n-san.example.cnf): server certificate SANs.
- [Screenshot evidence index](screenshots/README.md).

## Remaining work

This is a validated home-lab proof of concept, not a production security certification. Pending hardening includes binding Docker's published n8n port to loopback, validating the final grants and negative-access tests, setting n8n's proxy-aware URLs, securing Splunk with HTTPS, moving the CA signing key offline, monitoring authentication events, and improving DNS/subnet-router resilience.

## Skills demonstrated

Network security · VPN administration · Linux administration · PKI · TLS · Nginx · Docker · Firewall management · Identity-based access control · SIEM access · Systems troubleshooting · Technical documentation.

## References

- [Tailscale: Subnet routers](https://tailscale.com/docs/features/subnet-routers)
- [Tailscale: Subnet route masquerading](https://tailscale.com/docs/reference/troubleshooting/network-configuration/disable-subnet-route-masquerading)
- [Tailscale: Route injection](https://tailscale.com/docs/reference/route-injection)
- [Docker: Packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- [Apple: Trust manually installed certificate profiles](https://support.apple.com/en-ca/102390)
