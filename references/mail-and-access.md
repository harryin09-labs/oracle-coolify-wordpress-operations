# WordPress administrator + Gmail API mail

## Administrator recovery

First check exactly one intended administrator with expected email, ID, role and active status. Confirm current valid password using WordPress API without printing hashes/secret. Old root-owned password files might be stale. If browser login is unknown, request explicit reset approval, create a fresh high-entropy password in mode-600 root-owned file under a 700 directory, update existing user via WordPress `wp_set_password`, and verify new password works and historical values fail. Give user a direct **SSH terminal retrieval method**, not a secret-containing transcript. The same recovery task must not install plugins or publish routes.

## Mail diagnosis

The official Apache WordPress image may have PHP `mail()` enabled but no `/usr/sbin/sendmail`; this yields `The email could not be sent` from lost-password flow. Verify executable, existing mail plugins, SMTP/API relay reachability, current plugin settings and errors before choosing provider. Do not install a local mail server by default.

## Gmail OAuth with FluentSMTP

1. Compare provider needs: Gmail API OAuth is reasonable for low-volume personal sender; transactional services with verified domain may suit business growth. Google account send limits and provider policies may change.
2. Verify current FluentSMTP release from WordPress.org, PHP/core compatibility, SHA and source code. The historical audited release was 2.4.5 with Gmail API scope `https://www.googleapis.com/auth/gmail.send`; always reverify current code, callback and storage.
3. Prepare Google Cloud project; enable Gmail API; configure OAuth branding, Audience External, supported privacy policy/homepage URLs, and Web application OAuth client. FluentSMTP historically used exact redirect `https://fluentsmtp.com/gapi/`. This is vendor-operated: explicitly explain token/code handling and consult current documentation.
4. Google External Testing apps requesting Gmail send generally have 7-day refresh tokens. 'In production' removes this particular testing restriction, **not** all revocation or verification requirements. A personal-use verification exception may apply; do not assume unlimited users, automatic verification or permanent tokens. Never automate the user consent warning.
5. Publish a truthful privacy policy (purpose, sender/recipient and content processing, Google limited-use, third parties, token storage, retention, user revocation, contact). Verify publicly via HTTPS and add homepage link. Domain ownership for a DuckDNS subdomain is not automatically established; flag Google verification issues without inventing verified domains.
6. Back up; install only official FluentSMTP, activate and verify existing admin/site. A scaffold may show **Unknown mail provider**: inspect/edit or remove only the known incomplete, tokenless connection, then create real Gmail/Google Workspace provider. Do not destroy a working connected provider.
7. User enters Client ID and Client Secret directly in authenticated WordPress UI, not agent chat. Choose authenticated Gmail API, correct sender, supported encryption (`use_encrypt` enabled, `disable_encryption` off), and turn off mail logs of reset links. OAuth consent by user to `gmail.send` only; tokens are sensitive even if encrypted in `wp_options` and backups.
8. Verify 'Connected' and valid access token; then send **one** test email and request **one** legitimate password-reset email. Confirm actual inbox receipt, HTTPS reset-link host, no localhost, password unchanged. **Never paste full reset URLs with tokens into chat**; if exposed, let expire or generate a fresh one privately.
9. Verify new encrypted post-OAuth backup, old infected stack stopped and unrelated site still online. Confirm long-term refresh after access token expiry separately. A UI stating token valid for ~57 minutes is expected access token lifetime, not evidence that refresh will work indefinitely.

## Findings to preserve

A completed example had an initially unrecognized provider scaffold, later corrected to one Gmail connection with token encrypted and mail logging off; a real reset message reached the approved inbox and used public HTTPS domain. The final test-email inbox receipt and a future automatic refresh were not separately confirmed. Never turn these into guaranteed results for a new deployment.