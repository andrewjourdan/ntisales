# NTI Sales mail recovery

Partial snapshot taken December 14, 2026 for ntisales.com. This is a manual backup. Committing or removing files here has no effect on live services.

This snapshot contains only two provider hostnames. Check Cloudflare directly for the current DNS configuration.

## Network Solutions and Zero Trust

[Direct mail endpoints](netsol-oxcs.json) are provider hostnames from the saved list. Confirm current settings with Network Solutions before configuring a client. Do not create these names in the NTI zone.

The saved [Zero Trust list](../cloudflare/zero-trust.json) includes only the two provider endpoints. Do not use it to replace the live list.

This snapshot excludes mail aliases, MX targets, mailboxes, credentials, routing rules, Gateway policies, and unrelated zone records.
