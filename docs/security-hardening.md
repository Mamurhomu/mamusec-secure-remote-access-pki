# Security hardening backlog

These items are proposed improvements, not completed changes.

| Priority | Improvement | Acceptance criterion |
|---|---|---|
| High | Move CA signing key off n8n server into encrypted offline storage; test recovery | CA key absent from app host; recovery and signing documented |
| High | Bind n8n published Docker port to loopback, preserving volumes and environment | Only local proxy can reach TCP 5678; external negative test passes |
| High | Confirm actual Tailscale grants and test deny behavior | No broad allow-all or remote n8n HTTP rule; expected allowed/denied tests pass |
| High | Configure proxy-aware n8n URL and trusted proxy hops for actual topology | Correct HTTPS links/webhooks; no unnecessary proxy trust |
| High | Restrict existing broad SSH/SNMP host firewall allowances; adopt SSH keys | Only required clients can connect, recovery method tested before disabling passwords |
| Medium | Enable HTTPS for Splunk | Valid certificate, authenticated remote access; no plain HTTP credentials |
| Medium | Verify iOS CA trust and protect CA lifecycle | Fingerprint verified, renewal schedule documented, old trust removed when obsolete |
| Medium | Review key expiry and offboard obsolete Tailscale devices | Only active authorized endpoints remain; renewal/recovery plan documented |
| Medium | Forward SSH, VPN service and reverse proxy logs to SOC | Authentication and error events available for monitoring |
| Medium | Add redundant DNS and evaluate subnet router failover | Simulated outage does not unnecessarily interrupt remote access |
| Medium | Remove unnecessary LAN HTTP exposure; test Nginx and Docker behavior | Verified intended service ports only |

## Operational cautions

- Tailscale transport encryption does not automatically encrypt plaintext HTTP from the subnet router to another host.
- Default subnet SNAT means local applications may see the router's LAN address; use identity-based grants and appropriate logs rather than relying on that source address as individual identity.
- Do not trust or distribute any private CA signing key. Installing the public root on a phone grants broad TLS trust, so protect that key carefully.
- Docker-published ports can bypass conventional UFW INPUT rules. Confirm actual binding and packet-filter behavior, and back up the existing configuration before changes.
- Never publish live credentials, auth URLs, private topology, private keys, unredacted screenshots, or workflow exports containing secrets.
