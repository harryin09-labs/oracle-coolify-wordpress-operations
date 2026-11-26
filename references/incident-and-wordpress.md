# WordPress containment and clean recovery

## Quarantine before rebuild

Treat obfuscated `index.php`, unexpected PHP in upload-like paths, backdoors and unrecognized pre-existing administrators as compromise indicators. Record container/image/volume identity and a hash manifest; preserve evidence with restricted permissions. Stop compromised WordPress and DB containers and set restart policy `no`; verify public Traefik route no longer reaches them. Never silently clean an infected tree and call it trustworthy. Never import old SQL, themes, plugins, htaccess or administrator credentials into the replacement without separate incident assessment.

## Clean v2

Use new Coolify service UUID and distinct persistent volume names; verify **actual running mounts** rather than a report or service label. Compare core against the official WordPress distribution appropriate to deployed version. Check `wp-content` for unexpected executable files and compare image digests. Create a fresh database/user/password; confirm blank DB before initializing. Beware WordPress automatic core updates changing the live version while the image tag remains at a previous patch version. Validate checksums against the **running core version**, not just its Docker tag.

Initialize via a trusted supported WordPress mechanism; avoid public installer exposure. Use a single approved admin username/email; generate secret with a CSPRNG, place only in restricted storage, input via safe local API/stream rather than arguments or a public POST with literal password. If credentials leak in terminal logs, rotate both admin and DB credentials, and re-verify old passwords invalid. A syntactically valid `$wp$2y$...` hash does not prove a historical password file is current. Prefer `wp_set_password` for authorized resets; do not overwrite user hash directly in SQL. Confirm role, ID, count and actual login separately.

## Change discipline

Record changes through the proper owner (Coolify for managed service, WordPress API for content). Protect forensic directories; a plugin fix should not mutate Hermes skills. If a task footer reports edited files in a read-only operation, trace actual file-write events to distinguish `/tmp` probes from production modification. Do not delete unexplained artifacts just to make reports clean. Never claim an incident vector is known when it was not established.

## Recovery evidence

Confirm isolate-restore test imports the encrypted DB dump and files to disposable DB, network and volumes, then validates application DB connectivity, test post creation/read and clean teardown. Note the distinction between an empty-DB infrastructure restore test and a future complete-content recovery test. Recheck that backups and old forensic volumes remain intact.