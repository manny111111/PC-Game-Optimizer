# Security Policy

## Supported versions

| Version | Reporting status |
| --- | --- |
| 2.0.0 / current default branch | Security reports welcome |
| Older versions | Not actively maintained under this policy |
| Third-party forks and modified builds | Contact their respective maintainers |

This policy does not guarantee a particular support period or update schedule.

## Report a vulnerability privately

Use GitHub's [private vulnerability reporting](https://github.com/manny111111/PC-Game-Optimizer/security/advisories/new) when enabled. Do not open a public issue containing vulnerability details, credentials or exploit material.

If private reporting is unavailable, open a general issue requesting a private security contact without including sensitive details.

Include the affected version or commit, component, expected security boundary, observed behaviour, potential impact, and any safely shareable reproduction information. Remove personal information and live secrets from logs or attachments.

Relevant areas include Electron IPC, privileged Windows operations, input validation, backup and restoration, optional authentication, backend authorization, and update integrity.

## Responsible reporting

- Test only systems and accounts you own or have explicit permission to test.
- Avoid accessing other people's data, interrupting services or making destructive changes.
- Stop and report if sensitive information is encountered.
- Allow reasonable time for review and coordinated disclosure.

Maintainers will aim to acknowledge and assess good-faith reports when available. There is no guaranteed response or remediation deadline and no promised bug bounty.

## For users and publishers

Review source and build provenance before running software. Keep production credentials, databases, private signing keys and personal information outside the repository. Keep dependencies updated and use the minimum privileges required. For ordinary bugs or feature requests, use GitHub Issues.
