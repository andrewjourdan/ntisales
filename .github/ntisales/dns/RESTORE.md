# NTI Sales mail recovery

Partial snapshot taken December 14, 2026 for ntisales.com. This is a manual backup. Committing or removing files here has no effect on live services.

## Before restoring

Export the current Cloudflare zone and compare it with this snapshot. Confirm that Network Solutions still provides mail for this domain. Restore only missing or incorrect entries. Keep the current export for rollback.

## Cloudflare DNS

1. Check [email-security.json](email-security.json) for the SPF and DMARC policies. Compare existing TXT values before editing. Avoid adding a second policy of either type. JSON escapes represent stored TXT quotes. Retain unrelated TXT records.
2. Confirm public DNS responses and test sending and receiving with an authorized mailbox. If service fails after a change, restore the affected values from the pre-change export.

## Network Solutions and Zero Trust

[Direct mail endpoints](netsol-oxcs.json) are provider hostnames from the saved list. Confirm current settings with Network Solutions before configuring a client. Do not create these names in the NTI zone.

The saved [Zero Trust list](../cloudflare/zero-trust.json) includes only the two provider endpoints. Do not use it to replace the live list.

This snapshot excludes mail aliases, MX targets, mailboxes, credentials, routing rules, Gateway policies, and unrelated zone records.
