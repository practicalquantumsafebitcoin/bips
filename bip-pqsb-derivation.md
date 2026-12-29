```
  BIP: ?
  Layer: Applications
  Title: Deterministic Derivation of PQSB Vault Scripts
  Authors: Matthew Black
  Status: Draft
  Type: Specification
  Assigned: ?
  License: CC0-1.0
```

_Unnumbered working draft._

## Abstract

This proposal specifies how a wallet derives the secrets and funding script of a Practical Quantum
Safe Bitcoin (PQSB) vault from seed bytes, a network, a profile identifier and an index. A wallet
uses the same procedure to create a vault and to recover it later, possibly in another wallet.
It covers the bare `legacy-124` and SegWit v0 P2WSH `tags-80` profiles. It changes no Bitcoin validation or relay rules.

## Motivation

A wallet can recover an ordinary deterministic address by deriving its keys and applying the right
output template. A PQSB script also commits to an ordered collection of one-time secrets. Two
implementations that choose valid secrets in different orders will scan for different outputs.
Even using the same upstream lock name can select a different script after an implementation update.

Wallets that create vaults with a shared, reproducible mapping from backup material to the exact
bytes on chain can recover each other's vaults. The main use case is recovery: restoring from a seed
when the wallet that created the vault is unavailable. This proposal makes that mapping testable
without a wallet vendor's account, service or signing device.

## Specification

The key words MUST, MUST NOT, SHOULD and MAY are to be interpreted as described in
[BCP 14](https://www.rfc-editor.org/rfc/rfc8174) when they appear in all capitals.
[Appendix A](#appendix-a-from-seed-to-vault-secrets) and
[Appendix B](#appendix-b-lock-types-and-funding-scripts) are normative.

The inputs are the seed bytes (normally the output of [BIP 39](bip-0039.mediawiki)), a network
(`mainnet`, `testnet4`, `signet`, `regtest`), a profile (`legacy-124` or `tags-80`) and an integer
index in `[0, 2147483647]`. A wallet MUST identify which profiles it supports and report unsupported
profiles separately from an empty result.

1. Derive the symmetric root with SLIP-0021 under the literal ASCII label `Lygos PQSB`.
2. Compute HMAC-SHA256 under that root over the ASCII path
   `pqsb/<network>/<kind>/<level>/v1/vault/<index>`. Encode the index in canonical decimal.
   Use `legacy/124` or `tags/80` for the kind and level.
3. Expand this key using the independent purpose streams, rejection rules and ordered samples
   in Appendix A. Produce the profile's scalar vectors, list secrets and ordinary key.
   For `tags-80`, retain the `pins/` prefix of the inner streams even though the label uses `tags/80`.
4. Construct the exact script and funding scriptPubKey in Appendix B. Recovery software MUST
   compare the full funding script to outputs on the selected chain. A match identifies a candidate
   outpoint. It conveys no permission to sign.

A scanner SHOULD accept an explicit index range for each profile and report the range actually
checked. A wallet that stops at a gap MUST disclose that it may have missed higher indices.
This proposal assigns no universal gap limit. Discovery services, records of previous releases,
transaction construction and signature formats are outside its scope.

## Worked examples

Use the 64 bytes `0x00` through `0x3f` in ascending order on mainnet at index 0. This public test seed
yields the same symmetric root for both profiles. Never send funds to these scripts.

```text
slip21_key     20c743ece47b25200c863e6788d455818c34ec411ada88e37b6729125de4d8a8

legacy-124
label          pqsb/mainnet/legacy/124/v1/vault/0
vault_key      e2ace83de4a1ebcd73c7456941af7cfab6f236e33b63f7191c2caa67a65939e8
script_hash    90e5ee39479039b4f074f4851769796194acca74adb34de6ee4ebcd6ba5373b8

tags-80
label          pqsb/mainnet/tags/80/v1/vault/0
vault_key      43345eaa32e5d292a221748f9e98f4354d4651e3d9e9b26a337ac02cc69c2e45
script_pubkey  00205b27fcdf0ede44d7cdfd1070199265e11b874a0272781a44f88713e1aa6d9257
script_hash    b8568d0c3590ba29661405c7e247342a9b3aa5cd5674760c0cb7db9c335635d0
```

For both profiles, `script_hash` is SHA256 of the complete funding scriptPubKey. For
`legacy-124`, compare the digest of the 9,987-byte bare script. For `tags-80`, the last
32 bytes of `script_pubkey` are the digest of the witness script. Hash all 34 bytes of
`script_pubkey` to obtain the displayed `script_hash`.

Implementations MUST reject index `2147483648`, network `bitcoin`, text index `01` and unknown profiles.

## Rationale

Deterministic, separately labeled streams preserve the original builders' order and rejection
behavior. An extra draw in one purpose cannot shift another purpose's stream. Separating the
profile and network prevents an index from referring to the same pool across these domains.
A symmetric root fits the need for arbitrary secret material. An ordinary account xpub cannot
supply it. The two profiles provide existing recovery targets with fixed examples.

## Backward Compatibility

The original vendor string is part of the derivation. Changing it would make existing outputs
invisible to recovery tools. An incompatible mapping MUST use a new label. Other lock families,
separate receive branches and test layouts fall outside these profiles. A wallet MUST NOT infer
a profile from a display name or treat an unsupported vault as recovered.

## Security and Privacy Considerations

Recovery may be performed in read-only mode. Keep the seed, streams and openings private. A
remote history service can correlate a batch of scripts. Empty results can reflect an incorrect
passphrase, an incomplete scan or a service failure.

A spend discloses one-time material. A valid spend may already have been shared privately or
dropped from a mempool. Neither the seed nor an unspent output proves that no disclosure
occurred. A wallet unable to establish release history MUST NOT authorize a fresh spend on the
strength of this procedure. Preserve conflicting records and surface additional deposits separately.
This proposal makes no security-level, audit, relay or spendability guarantee.

## Reference Implementation

[pqsb-recover v0.2.0](https://github.com/LygosLabs/pqsb-recover/tree/f0fe7dc6e735afee1ce9d7040aff47ee52bbd6e4)
is an independent Rust implementation under the MIT license. Its
[derivation module](https://github.com/LygosLabs/pqsb-recover/blob/f0fe7dc6e735afee1ce9d7040aff47ee52bbd6e4/crates/lygos-qsb/src/derive.rs)
implements Appendix A, and its
[vector tests](https://github.com/LygosLabs/pqsb-recover/blob/f0fe7dc6e735afee1ce9d7040aff47ee52bbd6e4/crates/lygos-qsb/tests/vectors.rs)
reproduce the worked examples above, including the intermediate values and complete funding scripts.
The tool also recognizes vault kinds outside the two profiles defined here. This proposal does
not specify those kinds. The implementation has not been audited.

## Appendix A. From seed to vault secrets

Given the same seed bytes, network, profile and index, implementations MUST reproduce the same ordered
secrets and funding script. Implementations MUST reject unknown inputs and failed derivations. They
MUST NOT substitute another profile, advance the index on error or change the version 1 byte strings.

This derivation supplies deterministic draws to the builders in
[Appendix B](#appendix-b-lock-types-and-funding-scripts). Treat all intermediate values,
including stream state and selection order, as secret.

### Notation

- `n` is the secp256k1 group order, `G` its generator. Integers are big-endian unless specified otherwise. A
  32-byte block read "as an integer" is `int(block)`, its first byte most significant.
- `HMAC-SHA256(key, msg)` and `HMAC-SHA512(key, msg)` are RFC 2104. `SHA1` and `SHA256` are FIPS 180-4,
  `RIPEMD160` is the 1996 RIPEMD-160, and `HASH160(x) = RIPEMD160(SHA256(x))`.
- `BE32(j)` is j as 4 bytes big-endian. `||` is concatenation. Strings are ASCII without a terminator.
- `bounds(D)` for a length D in bytes uses `b = D - 28`, `a = 2^(8b - 9)`, `L = 2^(8b - 1) - 1`.
- `r` is the fixed r of every opening. It is the x-coordinate of `((n + 1) / 2) * G`, below `n`, encoded in 21 bytes as
  `r = 0x3b78ce563f89a0ed9414f5aa28ad0d96d6795f9c63`.
- `INT(v)` for an integer `v >= 1` is v's big-endian bytes with no leading zero byte, then one `0x00` byte put in
  front when the first byte is `0x80` or more. `INT(r)` is the 21 bytes above (its first byte is `0x3b`).
- `DER(r, s) = 0x30 || len || 0x02 || len(INT(r)) || INT(r) || 0x02 || len(INT(s)) || INT(s)`, every length one
  byte, with `len = 4 + len(INT(r)) + len(INT(s))`.

#### The signature-encoding predicate

`reads_as_signature(c)` applies Bitcoin Core's `IsValidSignatureEncoding`
([BIP 66](bip-0066.mediawiki)) to all of `c`. It treats the last byte as the hash type and
leaves its value unchecked. For a 20-byte commitment this requires `c[1] = 17` because the
length excludes the hash type byte. Let `N = len(c)` and index bytes from zero. The predicate
is true exactly when all checks below pass. Stop at the first failure so that subsequent
checks only access valid indices.

1. `9 <= N <= 73`.
2. `c[0] = 0x30` and `c[1] = N - 3`.
3. `lenR = c[3]`, and `5 + lenR < N`.
4. `lenS = c[5 + lenR]`, and `lenR + lenS + 7 = N`.
5. `c[2] = 0x02`, `lenR >= 1` and `c[4] < 0x80`.
6. Not (`lenR > 1` and `c[4] = 0x00` and `c[5] < 0x80`).
7. `c[4 + lenR] = 0x02`, `lenS >= 1` and `c[6 + lenR] < 0x80`.
8. Not (`lenS > 1` and `c[6 + lenR] = 0x00` and `c[7 + lenR] < 0x80`).

### 1. The SLIP-21 key

A wallet supplies the 64-byte [BIP 39](bip-0039.mediawiki) seed after passphrase processing.
The primitive accepts raw seed bytes. Do not feed it mnemonic
text, a BIP 32 extended key or a hex encoding. Apply [SLIP-0021](https://github.com/satoshilabs/slips/blob/master/slip-0021.md)
with one label. Preserve the space and capitals in `Lygos PQSB` exactly. Slices exclude the end.

```
m     = HMAC-SHA512("Symmetric key seed", seed)
child = HMAC-SHA512(m[0..32], 0x00 || "Lygos PQSB")
slip21_key = child[32..64]
```

### 2. The vault label and the vault key

```
label     = "pqsb/" network "/" kind "/" level "/v1/vault/" index
vault_key = HMAC-SHA256(slip21_key, label)
```

- `network` is `mainnet`, `testnet4`, `signet` or `regtest`. Mainnet is never `bitcoin`.
- The profile fixes `kind` and `level`. Use `legacy` and `124` for `legacy-124`, or `tags` and `80` for `tags-80`.
- `index` is decimal without leading zeros, `0 <= index < 2^31`. Anything else is refused.

Two valid labels are `pqsb/mainnet/legacy/124/v1/vault/0` and `pqsb/mainnet/tags/80/v1/vault/0`.

### 3. Streams

Each purpose has independent state for this vault. A stream is named by a purpose string. Compute block j as follows.

```
block(j) = HMAC-SHA256(vault_key, "pqsb-v1/" || purpose || 0x00 || BE32(j))
```

A stream starts at j = 0, gives blocks in order and never reuses one. Its last block is `j = 2^32 - 1`. Asking for
another block after that MUST fail the derivation of the vault. Return an error without wrapping to block zero.

Two operations draw from a stream.

- `below(m)` for `m >= 1`. Let `bits` be the bit length of `m - 1`. If `bits` is 0 (m = 1), the result is 0 and no
  block is used. Otherwise take the next block, read it as an integer, shift right by `256 - bits` (keeping its top
  `bits` bits), and return it if it is below `m`. If not, take the next block and try again. A refused block is
  used up.
- `shuffle(count)`. Start from `cells = [0, 1, ..., count - 1]`. For `i` from `count - 1` down to 1 inclusive, set
  `j = below(i + 1)` and swap `cells[i]` and `cells[j]` (Durstenfeld). `shuffle(0)` and `shuffle(1)` use no block.
  The result is `cells` in its final order.

### 4. A scalar vector

A vector of `count >= 1` scalars (zero is refused) is drawn for a layout with longest length `D_max` (the largest D
of the layout, 56 for legacy-124 and 59 for tags-80), with `L` from `bounds(D_max)`, a purpose prefix, and an acceptance
rule.

```
lo     = L + 1
hi     = (n - 1) / 2 - L
width  = floor((hi - lo + 1) / count)
spread = width - (2L + 1)          # refused unless spread >= 2^200
order  = shuffle(count) on stream prefix "/cells"
draws  = stream prefix "/scalars"
for cell in order:
    repeat:
        s = lo + cell * width + draws.below(spread)
    until accept(s)
    append s
```

The scripts commit to the scalars in the order drawn. Entry j (1-based) is the scalar drawn for
cell `order[j - 1]`. Never sort the vector by cell or by value. The spacing between cells keeps
the scalar windows disjoint within a vector. Each scalar is at most `(n - 1) / 2`, so low S holds.

One stream with suffix `/scalars` serves the whole vector. A rejected draw consumes its blocks.
Retry the same cell starting with the next block.

The opening of a scalar is its signature `Sigma = DER(r, s) || 0x01`, with the fixed `r` above. Its commitment is
`SHA1(Sigma)` for legacy and `HASH160(Sigma)` for tags.

### 5. Legacy (legacy-124)

Use the `legacy-124` parameters in Appendix B. Start with one empty set `seen` of 20-byte
commitments shared by every vector and the list.

1. Vector i (i = 0, 1, 2, 3) uses prefix `legacy/v<i>`. Its acceptance rule computes `c = SHA1(Sigma)`. It refuses
   `s` when `reads_as_signature(c)` or when `c` is already in `seen`. Otherwise it adds `c` to `seen`
   and accepts. The vectors are drawn in order 0, 1, 2, 3.
2. The list uses the stream `legacy/list`. Each block `x` (its 32 bytes as they are) is a candidate secret, with
   `c = HASH160(SHA256(x))`. It is refused when `reads_as_signature(c)` or `c` is in `seen`. Otherwise `c` joins
   `seen` and `x` becomes the next entry. This repeats until there are K entries. Entry e (1-based) is the e-th
   accepted block.
3. The co-signature key is `1 + below(n - 1)` on the stream `legacy/cosig`.

The 150 scalar commitments and the 206 list commitments are all distinct. None passes the
signature-encoding predicate.

### 6. Tags (tags-80)

Use the `tags-80` parameters in Appendix B. The vault label contains `tags/80`. The stream names
inside that vault retain the literal prefix `pins`. Changing that prefix changes the output.

1. Start with an empty set `seen`. Draw one vector of 113 scalars with `D_max = 59`,
   using `pins/cells` and `pins/scalars`. For each candidate compute `c = HASH160(Sigma)`.
   Reject duplicates in `seen`. Otherwise insert `c` and accept. Do not apply the legacy
   signature-encoding filter.
2. Draw the ordinary key as `1 + below(n - 1)` on `pins/cosig`. There is no list of secrets.

There is no separate tag stream. The spend selects tags computed from pool openings. Script recovery
needs only the ordered commitments and the ordinary public key.

### 7. Output

Return the ordered scalar vectors, the ordered list of raw secrets (empty for tags) and the ordinary
private key. Encode scalars and the key as 32-byte big-endian integers for comparison.
Build the funding script as specified in Appendix B.
The seed does not supply a spend's fresh search randomness or a record of what has already been signed.

## Appendix B. Lock types and funding scripts

A profile ID selects one script builder and one set of parameters. Wallets MUST use the ID from
recovery metadata or scan each supported profile separately. Display names and numeric suffixes
alone are ambiguous. The suffixes identify upstream levels and carry no security guarantee.

| ID | Label words | Ordered parameters | Funding output |
| --- | --- | --- | --- |
| `legacy-124` | `legacy/124` | Four vectors of 30, 37, 40, 43 scalars. D = (56, 56, 56, 56). Subset sizes t = (4, 4, 4). K = 206 list entries. | Bare script, 9,987 bytes |
| `tags-80` | `tags/80` | 113 scalars. D = (56, 59, 59, 59, 59, 59, 59, 59). Three groups, schedule `AllBlCllllf`, join codes `422`. | SegWit v0 P2WSH, 34 bytes |

### Byte mapping

Use the ordered outputs of [Appendix A](#appendix-a-from-seed-to-vault-secrets). The ordinary public key is the compressed
33-byte secp256k1 encoding of the private key times G. The two profiles use different revisions of
Espresso Systems' PQSB implementation. The pinned builders below define the script bytes.
Implementations MAY use any language. They MUST reproduce the same bytes, including push
encodings and code separators. In both calls, `key` is the ordinary private key as an integer.

* For `legacy-124`, use [legacy_four.Lock at 944bc93](https://github.com/EspressoSystems/PQSB/blob/944bc932151ea61bfd4774b6855a36a2b96b62bb/pqai-btc-everything/implementation-app/qsb2/legacy_four.py).
  Take `Lock(D, t, vectors, list_secrets, key).script` as both `script` and `script_pubkey`.
  Pass the 206 raw list entries in order. No script hash wrapper or address encoding applies.
* For `tags-80`, use [p2wsh_tags.TagLock at 7f04250](https://github.com/EspressoSystems/PQSB/blob/7f042505cc1b01cf8476c5e7c67f0fd7245c3970/pqai-btc-everything/implementation-app/qsb2/p2wsh_tags.py).
  Take `TagLock(scalars, key, D, "AllBlCllllf", "422", 1).script` as the 2,686-byte witness
  script. The schedule is case-sensitive and uses lowercase L. Pass the single flat vector of
  113 scalars. The final argument is the signer's arrangement cap and adds no bytes to the script.
  Set `script_pubkey = 0x00 || 0x20 || SHA256(script)`. Use the full script with all gates.

In both cases the example field `script_hash` is lowercase hex of SHA256 of the **funding scriptPubKey**,
in digest order. It has no byte reversal or length prefix. For tags this differs from the witness program.
Match the raw scriptPubKey against transaction outputs. Record each matching outpoint and amount separately.

### Recovery limits

Matching the number of commitments or the numeric level alone is insufficient. Compare the
complete funding scriptPubKey. Script recognition says nothing about whether the wallet can
safely spend. A bare legacy output can pose relay problems even when a transaction satisfies
consensus rules. See [Security and Privacy Considerations](#security-and-privacy-considerations).

## Acknowledgments

Espresso Systems developed PQSB. The deterministic mapping and profile identifiers come
from existing wallet practice.

## Copyright

This BIP text and its normative appendices are offered under
[CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Referenced software retains its own terms.
