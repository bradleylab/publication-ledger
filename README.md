# Publication ledger

This repository is a public record of posts published on
[bradleylab.org](https://www.bradleylab.org) and
[fossettlab.org](https://fossettlab.org). For each version of each post it holds
the text, a SHA-256 hash of that text, the author's signature, and timestamps
from three services that are independent of the lab and of each other. Together
they show what was published, who published it, and that it existed no later
than a given time.

Entries are added automatically when a post is published or revised. They are
never edited or removed. A post later withdrawn from a website stays here.

## Layout

```
entries/<site>/<post>/v<N>/
  canonical.txt                the exact text that was hashed
  statement.json               the hash, the post's address and dates, the signer
  statement.json.sig           the author's signature over statement.json
  statement.json.freetsa.tsr   timestamp from FreeTSA (RFC 3161)
  statement.json.digicert.tsr  timestamp from DigiCert (RFC 3161)
  statement.json.ots           OpenTimestamps proof, anchored in Bitcoin
  record.json                  when and from which commit the entry was recorded
index.json                     every entry, newest first
keys/allowed_signers           public keys of the people who sign posts
keys/tsa/                      root certificates of the two timestamp authorities
```

The hashed text is the post's title, description and body as written in
Markdown. Layout, images' placement and site design are not part of it, so a
redesign of either website changes no hash. Images in a post are listed by
their own SHA-256 hashes in `statement.json`.

## Checking an entry

[VERIFY.md](VERIFY.md) shows how to check an entry with `shasum`, `ssh-keygen`
and `openssl`, which are installed on most Mac and Linux machines. The
[`ledger` command](https://github.com/bradleylab/publication-ledger-tool) runs
the same checks in one step:

```bash
ledger verify entries/<site>/<post>/v1
```

## Citing an entry

Link to the entry's folder at a specific commit, so the link always shows the
files as they were recorded.
