---
name: oracle-coolify-wordpress-operations
description: Reproduce, audit, secure, back up, restore, and maintain an Oracle Cloud Always Free Ampere A1 host running Coolify, private/public WordPress with MariaDB, Traefik HTTPS, age-encrypted backups, a Windows PowerShell offsite collector, and Gmail API OAuth through FluentSMTP. Use for safe phased deployments, incident recovery and clean rebuilds, password recovery, OAuth mail repair, monitoring, audits, and post-launch operations; especially when delegating commands to a Hermes agent. Never assume a reported PASS equals independent verification.
---

# Oracle A1 + Coolify + WordPress Operations

Operate a reusable **verification-first workflow**. This skill captures lessons from a completed implementation, not a one-command installer. Gather actual OCI region, server shape, Coolify version, service UUIDs, volume mounts, DNS ownership, and platform state before touching anything. Treat the included example inventory as historical context, never as live truth.

## Operating contract

1. **Scope and authorization:** Start read-only. Explicit approval is required for provisioning, opening ports, plugin installation, password rotation, OAuth consent, public cutover, deletion, backup restoration, and any material service changes. Keep each action within its approval. Stop at missing human consent, credentials, billing, or identity verification.
2. **Prove identity:** Match the target by authoritative Coolify service UUID, live Docker inspect, mount destinations, Compose configuration and routing owner. Similar names and stale v1 volumes are not interchangeable.
3. **Preserve evidence:** Quarantine suspicious stacks; disable their restart policy; never reuse compromised files, DB, volumes or credentials. Protect forensic evidence and hashes. Never use infected assets as rollback.
4. **Handle secrets:** Do not print plaintext secrets, password hashes, OAuth codes, reset URLs or cookies. Avoid secrets in shell arguments, environment dumps, copied chat logs, and debug output. Use restricted files/streams and secure browser entry. Historical exposed credentials require rotation; root-owned mode 600 files are not automatically safe to echo into transcripts.
5. **Backups first:** Before stateful changes, verify last known-good encrypted archive, hash, completion marker and restore procedure. An `.ok` marker alone is insufficient; distinguish published encrypted archives from staging plaintext. Never use `docker compose down -v`, prune persistent volumes, or delete historical backup sets without separate approval.
6. **Reversible changes:** Record before-state and targeted rollback plan. Preserve unrelated site routes, Docker services, timers, backups, DNS and firewall. Do not silently self-improve or edit Hermes skills.
7. **Evidence honest:** State `PASS`, `FAIL`, `UNVERIFIED`, or `BLOCKED` per check. Public HTTPS 200 does not prove login or email delivery. A mail provider accepting a message does not prove inbox receipt. OAuth access token validity does not prove refresh-token durability.
8. **Hermes handoff:** Put every agent instruction in an easy-copy fenced code block with target, permission scope, preflight, change, verify, rollback, and final report. Never assume the ChatGPT assistant can directly connect to the user's local Hermes or Oracle host.

## Workflow router

- **Fresh A1 / Coolify setup:** Read [references/deployment.md](references/deployment.md). Verify Always Free eligibility, region capacity, arm64 images, ports and costs; never promise persistent free capacity or free egress beyond OCI allowances.
- **WordPress compromise, isolation or new clean deployment:** Read [references/incident-and-wordpress.md](references/incident-and-wordpress.md). Enforce fresh volumes/DB, checksums, least privilege, service UUID and private initialization gates.
- **Backups, recovery, Windows sync:** Read [references/backups.md](references/backups.md). Verify age encrypted full-file + DB capture, independent restore, scheduled jobs and binary-safe offsite collection.
- **Domains, Traefik, HTTPS and redirects:** Read [references/deployment.md](references/deployment.md). Diagnose router owner, `Host`, TLS, forwarded HTTPS, `siteurl`/`home`, redirect chains. Never publicly route an infected service.
- **Administrator recovery, Gmail/FluentSMTP:** Read [references/mail-and-access.md](references/mail-and-access.md). Use restricted password recovery, one approved admin, Gmail API `gmail.send` and human OAuth consent.
- **Overall status and final report:** Use [references/acceptance.md](references/acceptance.md); separate *completed primary milestones* from ongoing maintenance and remaining verification.

## Minimal execution pattern

1. Produce read-only inventory and backup/rollback readiness. Verify host, service and requested scope.
2. Flag blockers before attempting mutation; ask for missing authorization only when needed.
3. Apply the smallest supported change through the owning control plane (OCI/Coolify/WordPress), not hidden DB edits or global proxy rewrites.
4. Verify from internal service **and public client**; compare state and error logs without exposing secrets.
5. Recheck old compromise containment, other sites, active timers, persistent volumes, certificates and access controls.
6. Deliver a compact evidence table, changed-file/setting inventory, backup identifier, deviations and `SUCCESS / BLOCKED / ROLLED BACK / UNVERIFIED` conclusion.

## Historical reference deployment

The completed project used an Oracle Mumbai Always Free A1 (2 OCPU, 12 GB memory, 100 GB boot), Coolify 4.6.0, a clean WordPress/MariaDB deployment and Traefik with Let's Encrypt. It maintained an independent static Nginx HTTPS test site, age-encrypted WordPress and Coolify backup timers, and separate Windows PowerShell scheduled collectors. Its WordPress outgoing mail was fixed with FluentSMTP 2.4.5 using a personal Gmail account and Gmail API send-only OAuth. **These are example results, not default targets or guaranteed current versions.** No passwords, tokens, private SSH keys, client secrets, recovery URLs, or actual recipient identifiers are bundled.