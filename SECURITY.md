# Security policy

## Supported versions

Fixes go into the [latest release](https://github.com/erikpuw/puwdesk/releases/latest). Older versions are not patched, so please check that the problem still happens there.

## Reporting a vulnerability

Please do not open a public issue, discussion or pull request.

[Report it privately on GitHub](https://github.com/erikpuw/puwdesk/security/advisories/new), or open the repository's Security tab and choose "Report a vulnerability". Only you and the maintainer can see the report.

Please include:

- the puwdesk version and your Windows version
- the steps to reproduce the problem
- what an attacker could do with it

Remove passwords, tokens and personal data from logs and screenshots before you attach them.

## Areas of interest

- Files that puwdesk opens: a video, picture, theme pack or settings file that can crash it or run code
- The installer and uninstaller, which can run as administrator
- The Start with Windows entry, and whether another program could use it to start something else

The missing code signature and the Windows SmartScreen warning are already known. The [README](README.md#install) explains them.

puwdesk is published only at [github.com/erikpuw/puwdesk](https://github.com/erikpuw/puwdesk). Problems in copies from other sites cannot be fixed here.
