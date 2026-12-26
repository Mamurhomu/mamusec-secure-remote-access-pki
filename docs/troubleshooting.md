# Troubleshooting & validation

| Symptom | Investigation | Resolution / result |
|---|---|---|
| Tailscale cloud login DNS timeout | Queried cloud hostname; identified offline AD DNS server | Started domain controller, restored DNS and authenticated desktop |
| No remote path to the private VLAN | Inspected Linux routing, forwarding and Docker firewall chains | Reused existing network server as an approved subnet router |
| Initial permissive tailnet | Reviewed default wildcard grant | Replaced with narrowly scoped identity and destination/port rules |
| Mobile n8n secure-cookie error | Application responded, ruling out total VPN outage | Enabled Nginx HTTPS and kept secure cookies enabled |
| HTTPS works locally but times out remotely | Confirmed TLS and HTTP 200 locally; inspected UFW | Added source-restricted TCP 443 allows; remote login page loaded |
| SFTP authentication failed | Used a secure shell file transfer alternative | SCP successfully transferred the public CA certificate |
| Remote login and workflow | Used phone on cellular data with Tailscale connected | Existing workflow editor opened after authentication |

## Test boundaries

- Direct 1–2 ms VPN peer response measured only on the local network.
- Splunk responded over cellular, but was not authenticated or tested further, and used HTTP.
- Remote SSH authentication and commands were confirmed on the network server.
- FortiGate GUI was unreachable over VPN, consistent with the policy. A positive local test and a controlled negative VPN test against a known listening service remain needed.
- n8n TLS was verified locally using the lab CA. Mobile login and existing editor access were confirmed; the exact certificate-trust toggle and final grant were not captured independently.
- DC RDP, direct backend denial, workflow execution and certificate renewal were not tested.
- Screenshots and session observations are evidence from the original lab, not synthetic test results or an independent security audit.

## Follow-up acceptance tests

1. Recheck the actual final tailnet policy, ensuring no old wildcard or TCP 5678 rule remains.
2. From cellular, verify n8n HTTPS with no trust warning and inspect the presented certificate.
3. From the same authorized client, test a known locally reachable but unauthorized service and record the expected denial.
4. After restricting Docker's backend binding, verify port 5678 cannot be reached from another LAN host or VPN client while Nginx continues functioning.
5. Validate a harmless test workflow, without modifying production credentials or data.
