# Security

## Reporting

If you think this page was changed, is not the expected file, or you found a vulnerability, please report it
privately with GitHub's **"Report a vulnerability"** button on this repository (Security tab). Please don't open a
public issue.

## What to expect from this page

- The live file must match `SHA256SUMS`, the hash in `README.md` and the hash in the `v1.0.0` Release notes.
  A mismatch is treated as an incident: the page is taken down or replaced with a warning, and contacts are told to
  use the app instead.
- The page makes no network requests and stores nothing. It cannot check whether a card was cancelled.
- GitHub (the host) may log visitors' IP address and browser type. It never receives the part of the link after `#`.

## Monitoring

The `Monitor opener` workflow (`.github/workflows/monitor.yml`) runs twice a day and on demand. It is read-only
and never deploys. It checks that `/open` returns 200 with the expected SHA-256, that `/` serves the same file,
that `http://` redirects to the https address, and that `SHA256SUMS` on `main` still lists the expected hash.
A failed run is a P1 for the maintainers (see the runbook).

## Incident runbook

Severity: any failed monitor run, any report that the page changed, or any loss of control of the organization or
repository is a **P1**. Times below are targets.

### 1. Confirm (within 1 hour)
1. Re-run `Monitor opener` (Actions → Monitor opener → Run workflow).
2. Compare by hand: `curl -s https://emergency-seal.github.io/open | sha256sum` with `SHA256SUMS` and the Release notes.
3. Check the status code and redirects (`curl -sSI`), the Pages settings (source = GitHub Actions, Enforce HTTPS,
   no custom domain), and the org audit log (owners, 2FA, Pages and ruleset changes, new deploy keys or tokens).
4. Record what was found, with times (UTC+7), in a private note. Don't post details publicly before step 3 is done.

### 2. Contain (as soon as a change is confirmed, target within 4 hours)
1. If the live file is wrong or unknown: unpublish Pages (Settings → Pages → unpublish) **or** deploy a static
   warning page from a new reviewed tag, saying the page is unavailable and to open the card with the app instead.
   Prefer the warning page if contacts may be scanning cards right now.
2. If an account or the org may be compromised: revoke suspicious tokens, deploy keys and sessions; check 2FA on
   every owner; remove unknown owners or collaborators; restore rulesets and environment protection.
3. Do **not** rename, delete or transfer the org or repo, and do not add a custom domain. A freed name can be taken
   by someone else.

### 3. Tell people (within 24 hours of confirming)
1. Tell owners in the app (next app update or notice) that the web page should not be used for now, and that
   opening with the app still works.
2. Owners tell their trusted contacts to use the app only, and not to type the code into any web page.
3. Legal / PDPA: assess whether a personal-data breach notice is needed. The host logs IP addresses; the page itself
   stores nothing. Record the decision.

### 4. Recover
1. Find the cause (commit, workflow run, settings change, account) and fix it.
2. Re-deploy the known-good build from a reviewed `v*` tag through the `github-pages` environment, and confirm the
   live hash matches the published SHA-256.
3. If trust in the cards' secrecy is in doubt, owners re-issue their Emergency Seal (new card and new code) and
   cancel the old one.
4. Write a short post-incident note: timeline, cause, impact, fixes, and what changes to prevent a repeat.

### 5. Losing the organization
If the org or repo is ever at risk of being renamed, deleted, transferred or suspended, stop it first: printed cards
point here permanently. Keep at least two owners with 2FA, and keep the owner's succession / estate notes up to date
so another trusted person can keep the org alive.

## Rules for maintainers

- Deploy only from tags `v*` through the reviewed `github-pages` environment; never edit files on the live site by hand.
- Never rename, delete or transfer this repository or the organization, and never add a custom domain here.
- Keep 2FA (passkey or hardware key preferred) on every owner account.
