# NTI Sales mail recovery

Snapshot taken December 14, 2026 for ntisales.com. This is a manual backup. Committing or removing files here has no effect on live services.

## Before restoring

Export the current Cloudflare zone and compare it with this snapshot. Confirm that Network Solutions still provides mail for this domain. Restore only missing or incorrect entries. Keep the current export for rollback.

## Cloudflare DNS

1. In ntisales.com → DNS → Records, compare the five aliases in [mail-records.json](mail-records.json). Keep them DNS only. The wildcard can answer for deleted aliases.
2. Check [mx-records.json](mx-records.json) for the four MX targets at the zone root. Each priority is 10. Avoid duplicate records. A TTL of 1 means Auto in Cloudflare.
3. Check [email-security.json](email-security.json) for the SPF and DMARC policies. Compare existing TXT values before editing. Avoid adding a second policy of either type. JSON escapes represent stored TXT quotes. Retain unrelated TXT records.
4. Confirm public DNS responses and test sending and receiving with an authorized mailbox. If service fails after a change, restore the affected values from the pre-change export.

## Network Solutions and Zero Trust

[Direct mail endpoints](netsol-oxcs.json) are provider hostnames from the saved list. Confirm current settings with Network Solutions before configuring a client. Do not create these names in the NTI zone.

In Cloudflare Zero Trust → Reusable components → Lists, compare NTI Network Solutions mail servers with [zero-trust.json](../cloudflare/zero-trust.json). Check policy references before adding missing names. Preserve later intentional additions. The list contains 11 hostnames and does not itself activate monitoring.

This snapshot excludes mailboxes, credentials, routing rules, Gateway policies, and unrelated zone records.
