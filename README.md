# atlas-updates

The update channel for Atlas. Two files, and nothing else:

- `manifest.json` — the current release: a version, a wheel filename and that
  wheel's sha256.
- `manifest.json.sig` — a detached RSA PKCS#1 v1.5 signature over the
  manifest's exact bytes.

**This is not a download.** The manifest names no URL and no address is ever
taken from it; an install reads it only to answer "is something newer than me
out there, and who signed it?". Where the artifact itself lives is a separate
question this repository does not answer.

## Why it is public

The reader holds no credential and sends nothing — no version, no identity, no
query string — so it cannot authenticate to a private host. What that costs in
disclosure is this file list: that software called Atlas exists at some
version, and the digest of a wheel nobody here can fetch.

The host is therefore allowed to be untrusted. Integrity comes from the
signature, which an install checks against its own built-in key set *before*
the manifest is parsed. A manifest nobody trusted signed is refused, whatever
it says and wherever it was served from.

## What a signature proves

That the publisher holds a trusted key. It is provenance, not review: it says
who published a release, not that anyone has looked at the code in it.

## Updating this channel

`manifest.json` and `manifest.json.sig` are produced together by Atlas's own
release script and are copied here verbatim. The signature is over the exact
bytes of the manifest beside it, so the two always move as a pair and neither
is ever edited by hand.
