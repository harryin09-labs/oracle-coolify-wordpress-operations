<div align="center">

# Oracle Coolify WordPress Operations

**Self-hosted web infrastructure · Secure operations**

[![Harpreet Singh Lab](https://img.shields.io/badge/Harpreet%20Singh%20Lab-0D1117?style=flat-square&logo=github&logoColor=white)](https://github.com/harryin09-labs) ![Focus](https://img.shields.io/badge/Focus-DevOps-0969DA?style=flat-square)

</div>

---

A reusable, verification-first ChatGPT Skill for deploying, securing, backing up, restoring, and maintaining WordPress on an Oracle Cloud Always Free Ampere A1 instance with Coolify.

## Capabilities

- Oracle A1 and Coolify preflight, architecture, and deployment safety checks
- Clean WordPress + MariaDB installs and public HTTPS routing via Traefik
- Compromised WordPress containment, clean rebuild, and administrator credential recovery
- Age-encrypted, verified Oracle backups and Windows off-server collection
- Gmail API OAuth with FluentSMTP and end-to-end password-reset delivery checks
- Evidence-based acceptance reports, reversible changes, and explicit approval gates

## Install

This repository is a standalone ChatGPT Skill folder. Use the Skill installation option in ChatGPT to import the repository contents or package this folder as a ZIP with `SKILL.md` at the root. Follow the installation instructions for your ChatGPT client.

## Usage examples

- "Audit my Oracle A1 + Coolify server in read-only mode and report backup and HTTPS health."
- "Prepare a secure clean WordPress deployment and pause before public cutover."
- "Verify my age-encrypted WordPress backups and offsite Windows collector."
- "Diagnose WordPress password-reset email and plan Gmail OAuth setup without revealing secrets."

## Safety model

Read [`SKILL.md`](SKILL.md) first. Treat the project deployment details as *historical examples*, not live infrastructure state. Require explicit approval before mutations. Never commit passwords, OAuth tokens, private keys, recovery URLs, database dumps, or encrypted backup archives.

## Structure

- [`SKILL.md`](SKILL.md): Entry point, operating contract, and workflow router
- [`references/deployment.md`](references/deployment.md): Oracle A1, Coolify, TLS, and routing
- [`references/incident-and-wordpress.md`](references/incident-and-wordpress.md): WordPress security and clean rebuild
- [`references/backups.md`](references/backups.md): Backup, restore, and offsite sync
- [`references/mail-and-access.md`](references/mail-and-access.md): Administrator recovery and Gmail OAuth
- [`references/acceptance.md`](references/acceptance.md): Final evidence and acceptance criteria
- [`agents/openai.yaml`](agents/openai.yaml): Skill UI metadata

No executable deployment scripts or credentials are bundled. Operators must inspect their current environment before acting.