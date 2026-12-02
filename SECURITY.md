# Security policy

This policy covers every repository in the `taigikeyboard` organization that
does not carry its own `SECURITY.md`. The keyboard itself has a more detailed
policy in [taigikeyboard/taigikeyboard](https://github.com/taigikeyboard/taigikeyboard/security/policy).

## Reporting a vulnerability

Report it privately through GitHub — open the affected repository's
**Security → Report a vulnerability** — or email **<info@taigikeyboard.tw>**
with `SECURITY` and the repository name in the subject. Please do not open a
public issue for a vulnerability.

Include what you have: the affected repository and commit or version, what an
attacker can do, and the smallest reproduction you can manage. A report
without a working reproduction is still worth sending.

The organization has two maintainers. Expect an acknowledgement within a week,
and a fix timeline with it. Please give a reasonable window before disclosing
publicly.

## Supported versions

Only the default branch and, where a repository publishes releases, the most
recent release receive fixes.

## Scope

Out of scope: vulnerabilities in third-party dependencies that are already
public and awaiting an upstream fix — report those upstream; and repositories
in this organization that are forks of other projects — report those to the
upstream project unless the issue exists only in our changes.
