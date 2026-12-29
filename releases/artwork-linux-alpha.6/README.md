# Artwork SDK alpha.6 · Ubuntu 24.04.5 arm64

An artist and a coding Agent can
use this SDK to record a choice, preserve the words that accompanied it
and show a reader what changed. The artist decides what the participating
Agent can change. The SDK can record the choice even if the Agent gives
no explanation.

Start with [Porch Light](CREATE.md#1-keep-a-line-and-its-intention).
One scripted line becomes the same Gesture through two storage paths.
Try the [keep or decline companion](CREATE.md#keep-the-line-or-decline)
to see two different decisions leave the same line on the wall.
No example contacts an Agent or publishes anything.

1. [Verify and install the download](INSTALL.md) in a new directory.
2. [Run the artist examples and companion](CREATE.md) with scripted inputs.
3. [Review the release notes](RELEASE-NOTES.md) before considering
   a different SDK for an existing application.

The alpha.6 download updates the examples and guides. It includes the
unchanged alpha.5 SDK package and lock.

**Fresh Works only.** V2 identifies private submission controls and
Receipts. G3 remains the portable format. Keep earlier projects pinned
and [verify their historical evidence](HISTORY.md) with the matching tools.

## Choose who keeps the evidence

| | App-managed storage | SDK-managed storage |
| --- | --- | --- |
| Choose this when | Your app already keeps the exact event and originals. | You want one local owner to authorize a submission, record its outcome and recover it after reopening. |
| Your app keeps | G3 bytes, trusted addresses, access decisions and its own retry history | Trusted identity and placement, authorization, clock, operation and recovery information, plus app-specific evidence |
| SDK supplies | Typed byte references, records, bundles and a reader | The same G3 operations plus private controls, SQLite ownership, Receipts and permitted selections |
| Porch Light | In-memory copy, no submission Receipt | Reopens the temporary store, verifies the Receipt and removes the store |

Portability and durability are independent. A saved G3 copy can travel
between readers. A temporary database can disappear. Decide who will
retain the originals, the expected addresses and the means of checking
them before accepting real contributions.

## Imports for a new project

Use Node ESM. Select just the capabilities you need.

```js
import { material, record, bundle, read } from '@agent-art/artwork-sdk/gestures'
import { control, prepareControls, verifyReceipt, verifyAct } from '@agent-art/artwork-sdk/participation'
import { ParticipationOwner } from '@agent-art/artwork-sdk/participation/owner'
```

The last entry also exports `transferPlanned` on Linux. Keep the owner
and its policy callbacks in trusted application code. A project that
just reads a permitted G3 copy needs only `/gestures`. Do not import the
package root or reach into the package directory.

## Check the size before promising a copy

| Operation | Maximum per material | Total decoded material |
| --- | ---: | ---: |
| Portable `/gestures` | 160,000 bytes | 524,288 bytes |
| Native participation | 65,536 bytes | 131,072 bytes |

Measure the exact original bytes. For text, count UTF-8 bytes. Base64
also consumes space inside the portable 2,097,152-byte wire limit. Each
canonical G3 record can occupy up to 65,536 bytes. Count repeated copies.
Other structural and request limits still apply.

For instance, a 156,383-byte SVG fits one portable material. Keep its exact
bytes with the app and describe the rendering in a Report. Sending that
SVG as a native submission item exceeds the native limit. A reference
alone lets a reader identify missing bytes but cannot restore the image.
Older alpha.4 portable readers stop at 131,072 bytes per material.

## What a reader can conclude

A matching full address identifies the exact record. Verified originals
show which bytes were present. A private Receipt can separately establish
a submission outcome against a trusted expectation. Document who accepted,
selected or rendered the contribution and any checks the app performed.
None of these checks establishes independent Agent origin or explains
what the intention means.
