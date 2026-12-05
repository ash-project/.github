# Security Policy

[![OpenSSF Vulnerability Disclosure](https://img.shields.io/badge/OpenSSF-Vulnerability_Disclosure-green)](https://github.com/ossf/oss-vulnerability-guide/blob/main/finder-guide.md)
[![GitHub Report](https://img.shields.io/badge/GitHub-Security_Advisories-blue)](#reporting-a-vulnerability)
[![Email Report](https://img.shields.io/badge/Email-security%40ash--hq.org-blue)](mailto:security@ash-hq.org)

This repository follows the [OpenSSF Vulnerability Disclosure guide](https://github.com/ossf/oss-vulnerability-guide/tree/main). You can learn more about it in the [Finders Guide](https://github.com/ossf/oss-vulnerability-guide/blob/main/finder-guide.md).

## Reporting a Vulnerability

Please report vulnerabilities privately against the repository of the package
they affect, using the **Report a vulnerability** button on that repository's
**Security** tab, i.e. `https://github.com/ash-project/<repository>/security/advisories/new`.
For example, a vulnerability in `ash_postgres` should be reported at
<https://github.com/ash-project/ash_postgres/security/advisories/new>.

If you are unsure which package is affected, or the issue spans several
packages, report it against [`ash`](https://github.com/ash-project/ash/security/advisories/new)
and we will move it where it belongs. If GitHub reporting does not work for
you, email [`security@ash-hq.org`](mailto:security@ash-hq.org).

## AI Policy

See the [Security & Vulnerability Reports section of the AI Policy](https://github.com/ash-project/.github/blob/main/AI_POLICY.md#security--vulnerability-reports) before proceeding.

## Response Time

Someone from the core team respond within 3 working days of your
report. If the issue is confirmed as a vulnerability, we will open a Security
Advisory. This project follows a 90 day disclosure timeline.

If you have questions about reporting security issues, email the vulnerability
management team: [`security@erlef.org`](mailto:security@erlef.org)
