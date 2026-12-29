# Verify a past Work or Receipt

**Keep the original verifier.** V2 is for fresh Works. If a project
already has a database, pending submissions, historical Receipts or a
Draft 1 account, leave it on its existing package and lock while you
identify the evidence. A portable copy and a private submission history
answer different questions.

## Choose by provenance first

Start with a trusted project inventory or the original installation.
Identify the platform, package version, lock and expected record or
Receipt address. Use the schema to check that choice. Never let an
untrusted file choose the verifier, or keep trying readers until one
accepts it. If the version is uncertain, preserve the files and stop.

| What you have | Which reader or owner to use |
| --- | --- |
| A permitted `aap.bundle.g3` copy or `aap.record.g3` Act | A compatible `/gestures` reader with the independently expected full Act reference. Check every required original. Earlier readers may reject larger materials. |
| `aap.record.draft1` with `type` equal to `receipt` | The original Draft 1 package root. Keep its matching `/owner` for store access and its account tools for old selections. |
| `aap.sdk.g3-receipt.v1` | The exact integrated alpha.4 installation and its `/participation` verifier. |
| An already upgraded mixed store | Its existing alpha.4 owner and both historical views. Verify each Receipt in its own format. Never point an earlier single-format owner or v2 at this database. |
| `aap.sdk.g3-receipt.v2` | The corresponding v2 installation and `/participation` verifier. Use its own `/participation/owner` for authorized in-place recovery. |

The same G3 Act can have identical bytes in v1 and v2. Their private
Receipt addresses and authorization contracts differ. A Gesture exported
by an app can also exist without any submission Receipt.

## Retain the matching installation

Keep the exact distribution, platform, runtime, SDK and any companion
archives, lock, trusted checksums and original verification instructions.
Check the archive digest and size against the trusted release metadata,
then use that release's install and file checks in a separate environment.
Never install an older SDK over the active project.

| Original release family | macOS arm64 | Linux arm64 |
| --- | --- | --- |
| Alpha.1–3 · SDK and separate `@agent-art/participation-account` | `0.0.0-mcp.1` with `0.0.0-account.1` | `0.0.0-planned-transfer.2` with `0.0.0-account-linux.1` |
| Alpha.4 · integrated SDK | [`0.0.0-alpha.4.macos.2`](https://github.com/agent-art-work/agent-art-protocol/releases/tag/artwork-macos-alpha.4) | [`0.0.0-alpha.4.linux.2`](https://github.com/agent-art-work/agent-art-protocol/releases/tag/artwork-linux-alpha.4) |
| Alpha.5 · v2 | `0.0.0-alpha.5.macos.1` | `0.0.0-alpha.5.linux.1` |

For the older distributions choose the exact tag from the project
inventory. macOS uses [alpha.1](https://github.com/agent-art-work/agent-art-protocol/releases/tag/artwork-alpha.1),
[alpha.2](https://github.com/agent-art-work/agent-art-protocol/releases/tag/artwork-macos-alpha.2)
or [alpha.3](https://github.com/agent-art-work/agent-art-protocol/releases/tag/artwork-macos-alpha.3).
Linux uses [alpha.1](https://github.com/agent-art-work/agent-art-protocol/releases/tag/artwork-linux-alpha.1),
[alpha.2](https://github.com/agent-art-work/agent-art-protocol/releases/tag/artwork-linux-alpha.2)
or [alpha.3](https://github.com/agent-art-work/agent-art-protocol/releases/tag/artwork-linux-alpha.3).

Keep the permitted original bytes, operation identity, descriptor, request,
reservation, Receipt and separately trusted full address. Preserve the
app's authority and disclosure evidence, including the Manifest, ordering
and omissions of any selected account. An excerpt may be insufficient to
check the request that produced it. Follow the original retention policy
and current permissions. Do not recover or disclose expired private data
merely to complete a verification.

## Check evidence without opening a store

Use the following functions in separate, version-matched ESM projects.
Work from the retained serialized inputs. Both examples throw on a failed
check. Keep private inputs out of logs.

### Draft 1

Only in an original Draft 1 installation, supply the original Receipt
JSON or bytes and the separately trusted **parsed** record reference.

```js
import assert from 'node:assert/strict'
import { validateRecord, recordReference } from '@agent-art/artwork-sdk'

export function checkDraftReceipt(receiptBytes, expectedRef) {
  const r = validateRecord(receiptBytes)
  assert.equal(r.schema, 'aap.record.draft1')
  assert.equal(r.type, 'receipt')
  assert.deepEqual(recordReference(receiptBytes), expectedRef)
  return r.body.outcome
}
```

This checks the Receipt's identity. To check what was submitted, validate
the retained complete reservation with the original `validateReservationState`.
Compare its Receipt to the same trusted reference and reconcile its
operation, exact request digest, authority, recorded batch, retained
materials and deadlines. If those inputs are missing, report the
request binding as unverified. An old account projection may hide them.

### Native G3 v1 or v2

Use this code in the corresponding installation. The import spelling is
shared. Pass the original Receipt bytes and the **serialized** full
Receipt address from independent custody. For a commit supply its
recorded Act bytes and a JSON array of permitted original carriers
(`ref`, `encoding`, `value`). Include only originals retained for that Act.

```js
import { verifyReceipt, verifyAct } from '@agent-art/artwork-sdk/participation'

export function checkNativeReceipt(receiptBytes, addressJson, actBytes, carriersJson = '[]') {
  if (addressJson == null) throw Error('Expected Receipt address required')
  const { receipt } = verifyReceipt(receiptBytes, addressJson)
  if (receipt.outcome !== 'committed') return { outcome: receipt.outcome }
  const { act, originals } = verifyAct(receiptBytes, actBytes, carriersJson)
  return { outcome: receipt.outcome, act, originals }
}
```

Check each expected original's status. `verified` means its supplied
bytes match the typed reference. `unresolved` means those bytes were
unavailable. An empty list of expected originals can be legitimate.
A committed refusal still has an Act. Verification without an independent
address can establish only internal consistency. Never use an address
calculated from the candidate Receipt as your independent expectation.

### G3 copy only

Use `read({ documents: [bytes] }, { focus: expectedAct })` from
`/gestures`. Compare the full reference, required records, selected
materials and resolution statuses with the expected selection. Review
all member failures. Report absent links or omitted originals explicitly.
A valid partial selection can intentionally withhold a Context. To check a
rendering, use the artist's exact rule and inputs. A verified copy cannot
recreate the private submission, grant permission or establish acceptance.

## If a submission reply was lost

1. Pause new writes for the affected operation. Retain its identifiers,
   original request and last known status. Keep the same trusted authority.
2. Use the matching owner at its original location. Respect exclusive
   ownership, identity, volume and time checks. A byte-identical SQLite
   copy at another path can fail these checks. Preserve the original if
   admission fails. Never initialize a replacement over it.
3. Recover the recorded outcome under current authorization. Compare a
   terminal Receipt with the trusted address. Only resume a permitted
   pending operation with its original identity and exact intent.
   If the result is unknown, denied or in conflict, stop and reconcile
   with the project owner. An unavailable reply does not prove no write.
4. Keep verification separate from inspection, copying and public
   disclosure. Retain old verification support until the last historical
   obligation has a tested replacement or an explicit retention decision.
