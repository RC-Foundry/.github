<!--
  RC-Foundry Security Policy template.

  This file lives in the organization-level .github repository and applies to
  every RC-Foundry repository that does not provide its own SECURITY.md.
  To reuse it in a repository: copy this file to the repository root as
  SECURITY.md and replace the <ANGLE_BRACKET> placeholders with repository-specific
  values. Keep the private reporting channels, safe-harbor terms and the
  prohibition on public disclosure intact.

  Do not add real secrets, personal records or private contact details here.
-->

# Security Policy

This policy covers all repositories published under the **RC-Foundry** organization
(`https://github.com/rc-foundry`) unless a repository provides its own `SECURITY.md`.
RC-Foundry is the publishing name of the individual project founder and administrator,
not a separate legal entity.

## Reporting a Vulnerability

**Do not open a public issue, pull request, discussion or comment for a security
problem.** Public reports can expose users before a fix is available and may reveal
personal or confidential data.

Preferred channel — **GitHub Private Vulnerability Reporting**:

1. Open the affected repository on GitHub.
2. Go to the **Security** tab → **Report a vulnerability**.
3. Submit the report privately. This creates a private advisory visible only to you
   and the maintainers.

If private reporting is unavailable or the issue also affects several repositories,
use the fallback channel: contact the project administrator privately through the
project profile ([@aiiii01](https://github.com/aiiii01), GitHub User ID `119109091`) or by email at
`github.rcfoundry@gmail.com`. Do not post personal records, credentials, tokens,
identity documents or confidential third-party material in any public place or
issue tracker.

Please include enough detail to reproduce and assess the problem:

- affected repository, component, branch, commit or release version;
- a clear description of the vulnerability and its impact;
- steps to reproduce, a minimal proof of concept, or request/response samples;
- any known mitigation or workaround;
- how you would like to be credited (name or pseudonym), if at all;
- whether you intend to publish the finding and your preferred disclosure timeline.

## Scope

In scope:

- source code, configuration, templates, workflows and build scripts of
  RC-Foundry repositories (`rcs-*`, `scl-*`, `rck-*`, `rct-*`, `rcl-*` and the
  organization profile repository);
- the organization's GitHub configuration, workflows and automation where they
  process untrusted input or handle credentials;
- release artifacts, installers, playbooks and documentation that could mislead
  users into an insecure setup.

Out of scope (report to the appropriate party instead):

- `third_party/**` and other external components — report to their upstream
  maintainers under upstream rules;
- GitHub platform, GitHub Actions runner or third-party service vulnerabilities —
  report to GitHub via its own security program;
- licensing, CLA, attribution and commercial-licensing questions — these are not
  security issues; contact the administrator through the project profile;
- issues in forks, personal copies or unofficial builds that are not published by
  RC-Foundry.

## Safe Harbor

We consider good-faith security research that follows this policy to be authorized.
We will not pursue legal action or ask GitHub to penalize a researcher for
research conducted in good faith and within scope, provided that you:

- test only against your own accounts, devices, forks and local instances, or
  against systems you have explicit permission to test;
- do not access, modify, delete, exfiltrate or retain other users' data;
- do not degrade or disrupt services, cause denial of service or run destructive
  tests;
- do not use social engineering, phishing, physical intrusion or credential
  attacks against maintainers, contributors or users;
- do not publicly disclose the issue before the coordinated disclosure date;
- give maintainers a reasonable opportunity to fix the issue before publishing.

This safe harbor does not authorize testing of third-party services, does not waive
any rights of third parties and does not apply to malicious or negligent conduct.

## What to Expect

| Stage | Target |
| --- | --- |
| Acknowledgement of the report | `<ACK_DAYS>` business days |
| Initial assessment and triage | `<TRIAGE_DAYS>` business days |
| Status update for valid reports | `<UPDATE_DAYS>` business days |
| Coordinated disclosure | `<DISCLOSURE_DAYS>` days after the report, or as agreed |

RC-Foundry is an early-stage independent workshop; response times are targets, not
guaranteed service levels. Valid reports are prioritized and handled privately. If
the issue is accepted, we will coordinate a fix, a public advisory and credit with
you before any public disclosure. If the report is declined, we will explain why.

## Supported Versions

| Component | Supported | Notes |
| --- | --- | --- |
| `<SUPPORTED_BRANCH_OR_VERSION>` | `<YES_NO>` | `<NOTES>` |
| `<UNSUPPORTED_BRANCH_OR_VERSION>` | No | `<NOTES>` |

Unless a repository states otherwise, only the latest published state of the default
branch is supported. Pre-release, alpha, experimental (`rcl-*`), planned and
end-of-life branches may receive fixes at maintainers' discretion.

## Out of Scope

- vulnerabilities requiring an already compromised device, account or privileged
  local attacker without a security boundary crossing;
- missing security headers, SPF/DMARC/DKIM records, clickjacking or cookie flags
  with no demonstrated impact;
- automated scanner output or dependency reports without a verified, reproducible
  vulnerability;
- denial-of-service, brute-force, spam or volumetric attacks;
- issues in third-party dependencies, services or upstream projects that have not
  been confirmed to affect RC-Foundry code;
- findings that rely on modifying the user's own device or system settings in a way
  that is already documented as expected behavior;
- disclosure of information that is intentionally public under the project's
  licenses and notices.

## Disclosure Policy

We follow coordinated disclosure. Please keep the report private until a fix or
mitigation is available and a disclosure date is agreed. We aim to publish a GitHub
security advisory for confirmed issues and will credit reporters who wish to be
named. If a report is not confirmed, it will not be published. Nothing in this
policy requires you to keep information confidential after a coordinated disclosure
date has passed.

## Bug Bounty and Recognition

RC-Foundry does not currently operate a paid bug bounty program. We gratefully
acknowledge valid reports and, with your consent, credit you in the advisory and
release notes. Any reward or separate agreement is at the administrator's sole
discretion and must be agreed in writing beforehand.

## Third-Party and Upstream Components

Components under `third_party/**` or otherwise designated as external remain under
their own licenses and security processes. Report their issues to the upstream
project. Do not include third-party confidential material or code you are not
authorized to share in a report. Security reports do not grant any license rights
to Covered Software or other project material; see `LICENSE-draft`, `NOTICE-draft.md` and
`LICENSE-MAP-draft.md` for the applicable terms.
