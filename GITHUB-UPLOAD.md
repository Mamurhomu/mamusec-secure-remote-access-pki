# Publish to GitHub

Suggested repository name: `mamusec-secure-remote-access-pki`

Suggested description:
> Identity-based VPN, private PKI, Nginx HTTPS and Linux firewall hardening in a Proxmox cybersecurity lab.

Suggested topics: `cybersecurity`, `tailscale`, `pki`, `nginx`, `linux`, `docker`, `homelab`, `network-security`, `n8n`, `splunk`.

## Browser upload

1. Extract the ZIP into a new folder.
2. Create a new GitHub repository. Start private if you want to review the redactions before publishing.
3. Choose Add file > Upload files. Upload the contents of the project folder, including subfolders and the README; do not upload the ZIP or original screenshots.
4. Commit with the message: `Document MamuSec remote access and private PKI lab`.
5. Open the README and check that all images render. Review the privacy and security footnotes before making the repository public.

## Git command-line upload

From the extracted project folder, after creating an empty repository in GitHub:

```bash
git init
git add .
git status
git diff --cached --stat
git commit -m "Document MamuSec remote access and private PKI lab"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/mamusec-secure-remote-access-pki.git
git push -u origin main
```

Replace the username. Authenticate using GitHub's normal secure process; do not paste a token into this repository. Review the staged files before committing; do not add private config exports, credential files, originals, or CA material.
