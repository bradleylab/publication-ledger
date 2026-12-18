# Verifying an entry

Each step below uses standard tools and trusts neither this repository nor the
websites. Run the commands from the root of a copy of this repository, with
`E` set to the entry being checked:

```bash
E=entries/www.bradleylab.org/<post>/v1
```

## 1. The text matches its hash

```bash
shasum -a 256 "$E/canonical.txt"
grep content_sha256 "$E/statement.json"
```

The two hashes must be identical. To confirm the live post still carries this
text, fetch the site's copy of it (the post's address followed by `.txt`) and
hash that too:

```bash
curl -s https://www.bradleylab.org/notes/<post>.txt | shasum -a 256
```

A different hash on the live copy means the post has since been revised; the
newer text is in a later version folder.

## 2. The author signed it

```bash
ssh-keygen -Y verify \
  -f keys/allowed_signers \
  -I "$(grep -o '"signer": "[^"]*"' "$E/statement.json" | cut -d'"' -f4)" \
  -n publication-ledger \
  -s "$E/statement.json.sig" < "$E/statement.json"
```

A good signature prints `Good "publication-ledger" signature for ...`. The
signature covers `statement.json`, which contains the text's hash, so it
covers the text as well. The public key in `keys/allowed_signers` is also
listed among the SSH signing keys of the `bradleylab` GitHub account.

If the signer's key has since been retired, its line in `allowed_signers`
carries an end date and OpenSSH will reject it as of today. Check the
signature as of the timestamp instead, by adding
`-Overify-time=YYYYMMDD` with the date from step 3.

## 3. It existed by the time stated

Each timestamp authority signed the hash of `statement.json`:

```bash
openssl ts -verify -in "$E/statement.json.freetsa.tsr" \
  -data "$E/statement.json" -CAfile keys/tsa/freetsa-root.pem
openssl ts -verify -in "$E/statement.json.digicert.tsr" \
  -data "$E/statement.json" -CAfile keys/tsa/digicert-root.pem
```

Both should print `Verification: OK`. Read the time each authority recorded
with:

```bash
openssl ts -reply -in "$E/statement.json.digicert.tsr" -text | grep 'Time stamp'
```

The root certificates in `keys/tsa/` are the authorities' own: FreeTSA
publishes its root at <https://freetsa.org/files/cacert.pem>, and DigiCert
Trusted Root G4 is included in the certificate stores of common operating
systems and browsers. Compare them against those sources rather than trusting
the copies here.

## 4. Bitcoin confirms it

The OpenTimestamps proof links the hash of `statement.json` to a Bitcoin block.
With the [OpenTimestamps client](https://github.com/opentimestamps/opentimestamps-client)
and a Bitcoin node:

```bash
ots verify -f "$E/statement.json" "$E/statement.json.ots"
```

Without a node, `ots info "$E/statement.json.ots"` lists the block height the
proof claims. `ledger verify` reads the proof, computes the value it commits
to, and compares that with the Merkle root of that block from public block
explorers; anyone can repeat the comparison against their own copy of the
chain.

A proof less than about a day old may still be waiting for its block. The
ledger completes such proofs automatically.
