# Encrypted backup, restore and Windows offsite reference

## Oracle backup pipeline

Use separate backups for Coolify management state and WordPress state. For WordPress, capture consistent MariaDB dump (`--single-transaction` where applicable) and entire persistent WordPress files volume, then archive and encrypt to **approved age recipients**, validate SHA-256 and decrypt/archive integrity, and publish encrypted `.age`, `.age.sha256`, then completion `.age.ok` atomically. Stage plaintext in restricted temporary locations and remove through traps; never retain fresh plaintext in daily/weekly directories. Use a lock (`flock`) to prevent overlap, maintain stable naming and verify scripts/timers. Never print backup private keys, tokens, passwords, or sidecar content that embeds secrets.

Suggested timers are example-only: daily WordPress 04:30 Asia/Kolkata and weekly Sunday 05:30; check actual `systemctl list-timers`, `systemctl cat`, and journal results. Existing Coolify timers may differ. Avoid automatic pruning until offsite + restore are proven; preserve historical plaintext separately for approved cleanup, not in Windows collector.

## Restore drill

Perform isolated restore: verify `.age` sidecar and completion marker, decrypt through approved private key without logging, extract/validate archive, start disposable DB and WordPress volumes/networks, import dump, test DB connection and a disposable post, then remove only test assets. Do **not** restore to live or import quarantined DB. For backups containing OAuth settings, treat encrypted archives and key custody as sensitive even if the plugin encrypts option values.

## Windows collector

Keep WordPress and Coolify collectors in **different** PowerShell 5.1 scripts, task names, locks, logs and destination folders. Use pinned SSH known_hosts, key authentication, BatchMode, no prompts, and narrow `sudo -n` read access for root-owned encrypted archives. Binary data through PowerShell 5.1 pipelines can corrupt streams: use tested `cmd.exe` redirection or other truly binary-safe transfer to `.partial`, calculate local SHA-256, compare with sidecar and live remote hash, then atomic rename. Require the production naming pattern and all three `.age`, `.sha256`, `.ok` artifacts; exclude historical `daily-*` tests and plaintext files. Check first pull, idempotent second pull, scheduled task run, exit status and no residual `.partial` files. Trigger daily plus on logon with retries, accounting for a laptop being off/sleeping. A previous successful collector test does not prove the newest archive is already downloaded.

## Readiness rules

Report separately: local Oracle archive verified; isolated restore verified; offsite collector configured; latest offsite file actually received; schedule operational when machine awake. Don't call any single status a full disaster-recovery proof.