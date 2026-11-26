# Oracle A1 / Coolify / Traefik deployment reference

## Read-only inventory

Inspect OCI tenancy region, limits, Free Tier subscription, shape, boot volumes, backing storage, public IP persistence and monthly cost usage. Verify intended A1 CPU/RAM/boot consumption against live Always Free entitlements; confirm capacity rather than assume it. Validate SSH key custody, host OS/architecture, Docker and compose availability. For an existing stack inspect `docker ps`, `docker inspect`, Coolify API/UI records, enabled systemd units, network, and proxy. Never print `.env` secrets.

## Deployment sequence

1. Confirm chosen region and Free Tier allocation. Provision only after explicit approval; keep SSH least-privileged, key-only, with firewall ingress limited to necessary ports.
2. On ARM64, verify supported manifests and pin tested versions/digests; don't assume a `latest` tag is reproducible. Plan memory and disk overhead for Coolify, Traefik, WordPress, MariaDB and backups.
3. Restrict Coolify management ports to loopback. Reach management via SSH forwarding or another approved secure access path. Don't expose databases or dashboards publicly.
4. Establish verified HTTPS for independent landing/test site before adding WordPress. Confirm cert SAN, public DNS and HTTPS chain, not just 200 locally.
5. Create a **new clean** WordPress+MariaDB service with unique Coolify UUID, private Docker network, persistent named volumes and fresh credentials. Confirm `docker inspect` mount destinations `/var/www/html` and `/var/lib/mysql` and no host-published 80/3306.
6. Initialize only after a working encrypted backup and user's approved username/email. Keep public hostname unassigned until preflight passes.
7. Attach hostname through the supported Coolify service configuration (field/API changes with release); do not manually overwrite Coolify PostgreSQL or global Traefik. Use WordPress internal HTTP port 80 behind TLS-terminating Traefik.
8. Confirm homepage/login HTTP 200, port 80 redirect to HTTPS, cert chain SAN/expiry, no bad redirect to localhost, WordPress URL options, 1 intended admin and existing independent site still 200.

## Proxy/redirect troubleshooting

Check form `action`, hidden `redirect_to`, public `Location` headers and `/wp-admin/` unauthenticated redirects *before* editing. Inspect `siteurl`, `home`, `WP_HOME`, `WP_SITEURL`, `FORCE_SSL_ADMIN` and trusted `X-Forwarded-Proto`. Differentiate CLI's `IS_SSL=NO` from real proxied HTTP traffic. Change only confirmed source; reject broad SQL search/replace. Roll back a failed public cutover by detaching **only** the new clean service hostname/router; preserve volumes and unrelated router.

## Historical lessons

One deployment used a separate static test app on HTTPS and a separate live WordPress hostname. DNS was already pointed at the host so public cutover was a routing change, not a DNS edit. An initial bad redirect label briefly caused 503; the supported router labels were corrected. Host public IP was ephemeral; verify current address and avoid hardcoding historical addresses in automation. A working HTTPS test page is not a production marketing website.