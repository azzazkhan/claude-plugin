# VPS Deployment Skill

## When to Invoke

Activate when the user asks to:

- Deploy a project or service to the VPS
- Set up a new project (DNS, TLS, compose, CI/CD)
- Tear down or remove a deployed project
- Perform any live server operation (restart, logs, rollback)
- Implement or update the resume-automation project on n8n
- Manage Cloudflare DNS records or origin certificates

---

## Step 1 — Read config.yml (mandatory, do this first)

```
/home/azzazkhan/Code/knowledgebase/config.yml
```

This file contains (do NOT ask the user for these — read the file):
- VPS IP, SSH alias (`docker`), key path (`secrets/docker`), deploy user (`deployer`)
- Cloudflare zone IDs for all domains
- Active project list with domains, VPS paths, repos, and CI platform

---

## Step 2 — Open SSH ControlMaster (mandatory before any server command)

The default SSH key is passphrase-protected. Always use the key from `secrets/docker`.
Open a persistent socket once per session — all subsequent commands reuse it:

```bash
# Open (once per session)
ssh -M -S /tmp/docker-ctl -fN \
    -i /home/azzazkhan/Code/knowledgebase/secrets/docker \
    -o StrictHostKeyChecking=accept-new \
    docker

# Verify
ssh -S /tmp/docker-ctl docker 'whoami && uptime'

# All commands use the socket
ssh -S /tmp/docker-ctl docker '<command>'

# File transfer
scp -o "ControlPath=/tmp/docker-ctl" <local> docker:<remote>

# Close when done
ssh -S /tmp/docker-ctl -O exit docker
```

> The socket lives at `/tmp/docker-ctl` and is ephemeral — it's gone after a reboot
> or explicit close. Always open it at the start of a new session.

---

## Step 3 — Search the KB for relevant docs

```bash
bun tools/docs.ts search <topic>
```

Key docs to load based on task:

| Task | Docs to read |
|---|---|
| New project deploy | `docs/areas/infra/server-ops.md`, `docs/areas/infra/compose-traefik.md`, `docs/areas/infra/env-and-secrets.md` |
| GitHub CI/CD | `docs/areas/infra/ci-github.md` |
| GitLab CI/CD | `docs/areas/infra/ci-gitlab.md` |
| DNS or TLS cert | `docs/areas/infra/conventions.md` |
| Restart / logs / recovery | `docs/areas/infra/runbook.md` |
| n8n workflow deploy | `projects/resume-automation/docs/n8n-setup.md`, `projects/resume-automation/docs/host-setup.md` |
| General infra context | `docs/areas/infra/vps.md`, `docs/areas/infra/deployment-approach.md` |

---

## Non-negotiable rules

**SSH**
- Always use `secrets/docker` key — never the default system key (passphrase-protected)
- Always use ControlMaster socket — never open a new connection per command

**TLS / Certs**
- Never remove cert files from `~/docker/volumes/traefik/certs/`
- Never remove entries from `~/docker/volumes/traefik/dynamic/tls.yml`
- Cert retention is permanent regardless of whether any project currently uses the domain

**Cloudflare**
- DNS A records: always proxied (orange cloud) for all projects on this VPS
- Origin certs: one wildcard per domain (`<domain>` + `*.<domain>`), ECC, 15yr
- Use zone IDs from `config.yml` — don't fetch them at runtime
- Before creating DNS records, check for conflicts and show a summary before applying

**Destructive operations** (confirm before running)
- `docker compose down -v` (volumes deleted)
- `rm -rf` on project directories (use `sudo` if Docker wrote root-owned files)
- Deleting DNS records

**Config**
- After any infrastructure change (new project, teardown, new domain, new cert), update `config.yml` and the relevant doc in `docs/areas/infra/`

---

## New project deployment checklist

1. Read `config.yml` — note VPS IP and zone ID for the target domain
2. Open ControlMaster SSH socket
3. Create project directory on VPS and clone repo (`server-ops.md` §1)
4. Provision database if needed (`server-ops.md` §2)
5. Create Cloudflare DNS A record via MCP — proxied, VPS IP from `config.yml`
6. Check if wildcard cert for the domain already exists on VPS — if not, create via Cloudflare MCP, SCP to server, append `tls.yml`, restart Traefik (`conventions.md` automation flow)
7. Populate `.env` from `.env.example` on server (`env-and-secrets.md`)
8. `docker compose pull && docker compose up -d` — watch logs
9. Smoke test the URL via `ctx_execute` sandbox
10. Set up CI/CD (`ci-github.md` or `ci-gitlab.md`) — remind user to add secrets/variables
11. Update `config.yml` projects list and `docs/areas/infra/vps.md`

---

## Teardown checklist

1. `docker compose down -v` in project dir (confirm with user first — volumes deleted)
2. `sudo rm -rf ~/projects/<org>/<project>` (sudo needed if Docker wrote root-owned files)
3. Delete Cloudflare DNS A record via MCP
4. **Do NOT** touch `tls.yml` or cert files
5. Remove project from `config.yml` projects list and `docs/areas/infra/vps.md`

---

## resume-automation specifics

- n8n instance: `n8n.azzaz.dev` → container `n8n-personal-n8n-1` → VPS path `~/projects/azzazkhan/n8n-personal`
- Workflow deployment is via **n8n MCP tools** (`n8n_create_workflow` / `n8n_update_full_workflow`) — not SSH
- Gotenberg (DOCX→PDF) needs to be added to the `n8n-personal` compose stack — not yet deployed
- Read `projects/resume-automation/docs/host-setup.md` before touching n8n stack
- Read `projects/resume-automation/docs/n8n-setup.md` for the workflow build/deploy blueprint
- Invoke `/n8n` skill for workflow design and validation tasks
