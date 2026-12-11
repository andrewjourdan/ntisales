# Security Policy

## Supported versions

Security fixes apply to the latest version on the `main` branch and the current deployment of https://ntisales.com/. Older commits, forks, and third-party services are not maintained by this project.

## Reporting a vulnerability

Please report suspected vulnerabilities privately to [hnahmias@ntisales.com](mailto:hnahmias@ntisales.com) with the subject `Security report: ntisales.com`.

Do not post vulnerabilities, credentials, personal information, or exploit details in public issues or pull requests.

Include:

- The affected URL, file, or component and a description of the potential impact.
- Clear reproduction steps and a minimal proof of concept, using test data.
- Relevant dates, browser or tool versions, and redacted screenshots or logs.
- A contact address for follow-up.

Never include passwords, API tokens, or real contact-form submissions. If a secret is exposed, notify the maintainer privately so it can be revoked and replaced.

## Responsible testing and disclosure

Limit testing to systems you own or have explicit permission to test. This policy does not grant authorization to test GitHub, Cloudflare, Network Solutions, or other third-party infrastructure. Do not disrupt service, send unsolicited messages, access other people's data, or attempt destructive testing. Stop and report privately if you encounter sensitive information.

Allow the maintainer time to investigate and coordinate a fix before publishing details. Reports will be reviewed as availability permits; no response-time guarantee or bug bounty is offered.

## Security maintenance

Changes should use pull requests and pass the repository's required checks before merging. Keep credentials in the hosting provider's secret storage, never in repository files or browser code. Review dependencies and GitHub Actions when they change, and verify the deployed site and contact links after security-related changes. Account access, DNS, email, and hosting settings require separate review.

## Workflow safeguards

Repository workflows use reviewed action releases pinned to full commit SHAs,
read-only repository permissions for checks, and explicit job timeouts. Checkout
does not persist credentials. Dependabot proposes weekly action updates; review
them before merging. Deployment permissions are granted only where needed. CodeQL security analysis
has a separate job with permission to upload security results; it scans Actions,
JavaScript, and Python where present on pull requests, main, and a weekly schedule.

The Static site and input safety job runs the existing repository checks on pull requests and pushes to main.

GitHub-hosted workflow logs remain subject to retention and deletion permissions.
These workflow safeguards do not create an immutable external log archive or an
automatic anomaly-based token revocation service. Keep credentials narrowly scoped
and revoke exposed credentials promptly. VS Code extension enforcement belongs in
application or managed-device policy, not repository extension recommendations.
