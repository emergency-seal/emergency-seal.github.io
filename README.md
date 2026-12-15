# Emergency Seal opener

This repository publishes one static web page: **https://emergency-seal.github.io/open**

A trusted contact uses it to open an Emergency Seal handover in a browser, without the app:
scan the card's QR with the phone camera → this page opens → enter the code the owner gave you → choose the file
the owner sent you → read it.

- One self-contained HTML file. No backend, no network requests after loading, no analytics, no cookies or storage.
  A strict Content-Security-Policy pins the inline script and style by hash.
- Everything is opened on the visitor's own device. The page never receives anything from a server and sends nothing.
- The part of the card after `#` in the link is never sent to GitHub by the browser.

## Files

| File | What |
|---|---|
| `open.html` | The opener, served at `/open` (no redirect) |
| `index.html` | The same file, served at `/` |
| `SHA256SUMS` | SHA-256 of both HTML files |
| `robots.txt` | Asks search engines not to index the site |

## Verify

The page is built deterministically from the source project (`web-opener/`, release `v1.0.0` built from source
commit `01a80b4b7d866828f07e47b27f9779e01748e27f`):

```
sha256  2336c6a6d65c0a22e2300e6f9dce697044cd1c818b29312ba89d6c635390dc90  open.html
```

Check the live page:

```
curl -s https://emergency-seal.github.io/open | sha256sum
```

The result must equal the hash above. If it doesn't, don't use the page; see SECURITY.md.

## Deploys

Only a tag `v*` deploys (`.github/workflows/deploy.yml`). The workflow checks `SHA256SUMS` before
publishing and uses SHA-pinned GitHub-owned actions only. Deploys go through the protected `github-pages` environment.

**Never rename, delete or transfer this repository or the organization**: printed cards point here permanently.
