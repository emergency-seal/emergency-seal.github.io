# Security

## Reporting

If you think this page was changed, is not the expected file, or you found a vulnerability, please report it
privately with GitHub's **"Report a vulnerability"** button on this repository (Security tab). Please don't open a
public issue.

## What to expect from this page

- The live file must match `SHA256SUMS` and the hash in `README.md`. A mismatch is treated as an incident: the page is
  taken down or replaced with a warning, and contacts are told to use the app instead.
- The page makes no network requests and stores nothing. It cannot check whether a card was cancelled.
- GitHub (the host) may log visitors' IP address and browser type. It never receives the part of the link after `#`.

## Rules for maintainers

- Deploy only from tags `v*` through the reviewed `github-pages` environment; never edit files on the live site by hand.
- Never rename, delete or transfer this repository or the organization, and never add a custom domain here.
- Keep 2FA (passkey or hardware key preferred) on every owner account.
