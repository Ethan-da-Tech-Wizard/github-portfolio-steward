# Security Policy

## Supported Versions

Security updates are applied to the latest commit on the `main` branch.

| Version | Supported |
| --- | --- |
| `main` (latest) | Yes |
| Older commits | No |

## Reporting a Vulnerability

Please do not open public GitHub issues for suspected security vulnerabilities.

To report a vulnerability privately:

1. Use GitHub's **Private Vulnerability Reporting** feature under the repository's **Security** tab (`Security` -> `Advisories` -> `Report a vulnerability`).
2. Include reproduction steps, affected files or commands, and potential impact.
3. Expect an initial acknowledgment within 7 days and coordinated remediation before public disclosure.

## Scope & Operational Safety

- Never commit GitHub tokens, API keys, or local environment files to the repository.
- Review proposed metadata changes with `--dry-run` before running mutating `sync --apply` commands against remote GitHub repositories.
