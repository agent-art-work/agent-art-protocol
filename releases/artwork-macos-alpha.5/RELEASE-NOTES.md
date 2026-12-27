# Artwork SDK alpha.5 · release notes

**Breaking change for new installations.** Draft 1 and native v1
controls are retired from this distribution. Existing Works keep their
original verification methods. The G3 record format is unchanged.

## What artists gain

- One package for the chosen platform. Use `/gestures` by itself or add
  private submission and recovery for a new Work.
- A portable material can contain **160,000 decoded bytes**. The
  offline rehearsal preserved both exact
  SVGs, including a 156,383-byte output. Alpha.4 retains 131,072.
  [Native and total limits](README.md#check-the-size-before-promising-a-copy)
  are unchanged.
- [Porch Light, Stated intention and Two-Work reuse](CREATE.md) now
  share the fresh participation controls. Older examples remain with
  their original releases. The new examples show how an app records a
  consequence and selects a permitted copy.

## What changes for an integration

| Existing dependency | Action |
| --- | --- |
| `/gestures` | Keep full G3 addresses and originals. Check the receiving reader's size limits before sharing. G1/G2 citations retain their original addresses. |
| `/participation` and `/participation/owner` | These paths now use v2. Prepare new controls, requests and Receipts. Review v1 uses of `profile` and `schema`. There is no v2 upgrade or mixed-store opener. |
| Package root, `/owner`, `/mcp`, `/testing/inert-resolver` | Absent. Do not alias them to the new entries. Keep dependent services pinned. |
| Separate participation account or `/draft1/account`, its `/collect` and `/local-inspection` entries | Absent. An authorized G3 export does not assemble the former account, collect private controls or implement MCP. Preserve the original reader and collection environment. |
| Root `payloadReference` | Compare typed references and the exact bytes used by your app. `material(bytes, type).ref` can represent the same material with different JSON key order. Replacing a helper can change an app digest. |
| Existing Linux store or planned move | Keep its original owner. Linux v2 `transferPlanned` handles a planned move of an eligible v2 Work only. The macOS entry has no transfer method. |

## Before changing an app

1. Inventory active imports, pinned versions, outstanding operations,
   account exports, policy decisions and historical verification duties.
   Keep any path that lacks an equivalent on the old release.
2. For a fresh Work, test a separate project with the exact replacement
   archive and lock. Compare approved originals, references, ordering,
   omissions, authorization, expiry, withdrawal, retry and recovery.
3. Exercise rollback before switching traffic. Preserve the old
   installation and its database binding. Avoid running two writers.
   A rollback must account for any new operations already committed.
4. [Verify prior evidence](HISTORY.md) using the original methods.
   A successful synthetic example never changes a production dependency.

Real client participation, authentication services, hosted storage,
publication and deployment remain outside these examples. The artist's
app controls access, rendering, selection, approval and storage policy.
