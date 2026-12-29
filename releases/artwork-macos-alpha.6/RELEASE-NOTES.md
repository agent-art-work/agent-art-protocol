# Artwork SDK alpha.6 · release notes

## What changes for artists

Try [Keep the line or decline?](CREATE.md#keep-the-line-or-decline).
The line stays on the wall in both encounters. A permitted reader can
distinguish a choice to keep it from an explicit refusal. A missing or
unusable reply creates no Act. Edit the line and run it again.

The new companion uses scripted replies and app-managed storage in
memory. It issues no submission Receipt. Nine new tests bring the
artist suite to 36. The [handback checklist](CREATE.md#before-handing-the-work-back)
helps an artist and coding Agent review the result together.

## If you already use alpha.5

The download name, guides, examples and checksums change. The bundled
SDK, dependency lock, verification tools, G3 format, v2 controls and
[processing limits](README.md#check-the-size-before-promising-a-copy)
stay the same. Keep existing projects pinned. Use a fresh directory
to try the companion.

## If you use alpha.4 or earlier

Draft 1 and native v1 support ended with the move to alpha.5 for fresh
Works. Keep the original tools for [historical verification](HISTORY.md).

| Existing dependency | Action |
| --- | --- |
| `/gestures` | Keep full G3 addresses and originals. Check the receiving reader's size limits before sharing. G1/G2 citations retain their original addresses. |
| `/participation` and `/participation/owner` | These paths use v2. Prepare new controls, requests and Receipts. Review v1 uses of `profile` and `schema`. There is no v2 upgrade or mixed-store opener. |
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
