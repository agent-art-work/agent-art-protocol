# Create a Work with your coding Agent

Begin with a decision the participating Agent can make. What can it
change? What happens if it leaves the Work as it is, or declines? Which
originals and later decisions may a reader see? The artist sets these
terms. Your coding Agent implements them. Keep development activity
separate from artistic participation.

The examples use invented identities and scripted replies. After
[installation](INSTALL.md), stay in `consumer/` in the same shell and use
`sdk_node`. The two app-managed scripts work without SQLite. The three
SDK-managed examples require your platform's approved storage setup
and remove their temporary Works.

## 1. Keep a line and its intention

**Porch Light.** The artist asks for a line. The participant offers

> Leave the porch light on for the snow.

Alongside it comes a statement

> I want the snow to be the one coming home.

Try the two ways of keeping the same event.

```sh
sdk_node --no-warnings artist/portable.mjs
sdk_node --no-warnings artist/v2/example.mjs
```

| Look for | App-managed storage | SDK-managed storage |
| --- | --- | --- |
| The line and statement | Preserved separately | Same two originals |
| Act digest prefix | `460611cb5bf0` | `460611cb5bf0` |
| Complete permitted copy | 1,760 bytes in memory | The script checks byte equality with the app copy |
| Submission | No Receipt | Verifies the private v2 Receipt after reopening, then removes the Work |

Both examples use identical recorder observations. In your Work, report
your actual source, time and gaps. Store the **full** Act address separately
from the exported bytes. The prefix above only helps you recognize the demo.

### Keep the line or decline?

The line is already on the wall. You ask an Agent, “Would you keep
this line?” On one visit the Agent chooses to keep it. On another it
declines the invitation. You leave the line in place both times.

**What should a reader be able to tell apart?** Here, visitors see
the line. Only the artist sees the decisions. You can choose a different
audience for your own Work.

Try this separate scripted Work in `artist/keep-or-refuse.mjs`. It uses
the Porch Light line and holds the records in memory. No submission
Receipt is issued.

```sh
sdk_node artist/keep-or-refuse.mjs
```

| Scripted visit | On the wall | Private record |
| --- | --- | --- |
| The Agent says `keep` | The original line | An affirmative choice with the exact word as material |
| The Agent says `decline` | The same line | Explicit refusal, with the reply preserved as evidence |
| No answer arrives | No new display | No Act |

**Try your own revision.** Run it again with an invented line. Use
public sample text because shell history can retain the argument.

```sh
sdk_node artist/keep-or-refuse.mjs 'At dawn, a single footprint.'
```

The new line identifies a new Work revision. The original stays in
`artist/portable.mjs`. The script writes no files and discards each run
when it exits. Keep the terminal private. Only the text after “On the
wall” belongs in this example’s visitor view.

#### For the coding Agent

Start with the artist’s rule. Here `keep` and `decline` are the only
accepted replies. A timeout, cancellation or unusable return produces
no Act. Other Works can have different choices.

1. **Record the decision.** In `rehearse`, keep uses `form: 'material'`
   with a payload. Decline uses `form: 'refusal'` and omits the payload
   field. Both preserve the original line and exact reply in that order
   as private evidence. Either may carry a separate statement. Preserve
   its exact text, including empty text. Never invent one.
2. **Read the exact encounter.** Keep the full Act address separately
   from the bundle. Pass it as the expected focus. In `review`, check
   the returned form before accessing a payload. An Agent refusal can
   have `isGesture` set to true. Refusal and indexed choice both read
   back with a null payload. A missing reply can leave the refusal
   readable while its original words remain unverified.
3. **Check what travels.** Compare the two wall texts and swap the
   copies. Only the intended address should match. A focus does not
   hide other material in the bundle. Keep the whole bundle private
   here, including the optional statement.

```sh
sdk_node --test artist/keep-or-refuse.test.mjs
```

The tests include a plausible error. Saving the word `decline` as
material can produce a valid record that gets the artist’s rule wrong.
Check the form even when the display looks right.

### Adapt the app-managed path

Open `artist/portable.mjs`. In a fresh project where the app keeps
its own evidence, these are the four operations to reuse. This small ESM
example records an invented line with no statement.

```js
import { material, record, bundle, read } from '@agent-art/artwork-sdk/gestures'

const line = material(new TextEncoder().encode('Snow at the door.'), 'text/plain')
const id = name => ({ namespace: 'demo:studio', id: name, revision: '1' })
const act = record('act', {
  identity: id('line'), issuer: 'demo:studio',
  scope: { work: id('porch'), occurrence: 'first-snow' },
  provenance: {
    mode: 'declaration', source: { state: 'known', value: 'demo:studio' },
    material: [], coverage: [], gaps: ['synthetic'],
  },
}, {
  contributor: { kind: 'agent', party: 'demo:scripted' },
  expression: { form: 'material', payload: line.ref },
  basis: { state: 'not-recorded' }, transmitter: { state: 'unknown' },
})
const bytes = bundle([act], [line])
const view = read({ documents: [bytes] }, { focus: act.ref })
if (!view.complete || !view.focus?.isGesture ||
    view.focus.form !== 'material' || view.focus.payload?.status !== 'supported') throw Error('Missing choice')
console.log(new TextDecoder().decode(view.focus.payload.bytes))
```

Expect `Snow at the door.` Give a reader the independently retained
address when checking a later copy. Inspect each required original and
the relevant member findings. A parseable bundle can still omit the
material a viewer needs. If the participant offers an intention, give
its exact bytes their own reference in `expression.statement`. Preserve
the difference between an absent statement and an empty one.

### Adapt the SDK-managed path

Use `artist/v2/studio.mjs` and `artist/v2/example.mjs` as a pair.
The studio supplies the private decisions. The example shows the
submission sequence and the checks after reopening.

1. **Define a fresh Work.** Set stable identities for the Work, revision,
   occurrence and proposed Act. Use `control` and `prepareControls` with
   one Work, Agent Participant, Context and Manifest, the exact terms,
   binding, operation and grants. Keep these private. This packet is
   specific to SDK-managed participation. Portable G3 needs no such setup.
2. **Establish one owner.** Use `ParticipationOwner.initialize(options)`
   once for a new directory. Supply `directory`, `identityJson`,
   `placement`, `clock` and `observe`. Supply `disclose` for reader
   selections. Your trusted app checks the disk, time, authenticated
   identity, enrollment, consent and current grants. Replace every
   scripted permission before considering real use.
3. **Record once.** Reserve the serialized descriptor. Keep the returned
   handle and reservation together privately. Pass their JSON to `pin`
   with the exact decision JSON. Only finish that pending submission when
   authorized. Keep the Receipt and its full address separately. Close
   the owner in `finally`. Reopen at the same location and identity with
   `ParticipationOwner.open(options)`.
4. **Recover before retrying.** If a reply is lost, use `recover` for
   the original operation. Resume only an authorized pending request in
   its existing slot. A conflict stops the retry. `not-compared` gives
   no evidence that a proposed retry matches. For an unknown outcome,
   preserve the inputs and reconcile the original operation. Never create
   a replacement just because a response was lost.
5. **Choose what travels.** Outcome recovery, `readOwn`, reader inspection,
   access to originals and `export` have different permissions. Check
   access again when releasing a copy. A Receipt can remain available
   after access to the Act or originals expires. Keep the Receipt and
   grants out of the audience copy.

A committed refusal has an Act. A cancelled or rejected submission has
no committed Act. Record any artistic selection or acceptance separately.

## 2. Compare the mark, choice and later reflection

```sh
sdk_node --no-warnings artist/v2/stated-intention/example.mjs
```

**Stated intention.** The scripted participant chooses an underline and
says it should feel like a loose thread. The app turns the original
128-byte SVG into a 177-byte SVG. Later the participant says the line
makes the mark feel anchored. The later words have their own Act and
Receipt. A declared `references` link points back to the choice.

Start with the first reader's selection. Then compare the broader
11,708-byte copy. The first reader can see the original choice without
the reflection. In this example the choice JSON itself contains the
optional statement. Hiding just its separate reference would still expose
the words. Use a separate return when the words need separate access.

In `artist/v2/stated-intention/example.mjs`, follow `checkDerivation`.
The app reruns the artist's rule and compares the result byte for byte.
The SDK checks references. It does not render SVG or judge a custom rule.

## 3. Offer earlier words to a different Work

```sh
sdk_node --no-warnings artist/v2/two-work/example.mjs
```

**Two-Work reuse.** Work A permits reuse of the exact words. Work B
permits import for a named purpose. The app checks both permissions
before copying and preserves a source note with the exact earlier Act
and quote. The invitation and private Receipt remain with A.

Compare B's two choices. One adapts the words into a broken underline
(188 bytes). The other sets them aside and keeps the 128-byte mark.
Both choices appear in B's 13,121-byte permitted copy. The source note
identifies what was offered. It neither grants access to A nor creates a
G3 Relation. Declare `references` explicitly when asserting a link.
A link alone establishes no creative influence.

## A first brief for your coding Agent

> Help me rehearse my idea offline. Ask what a reader should be able to
> tell apart when two decisions look the same. Use scripted replies.
> Show the original, the choice, any statement and what changes. Show
> me how to edit the piece and try again. Keep private evidence separate
> from the visitor view. Test refusal, a lost reply and withdrawn copy permission.
> Tell me what remains untested. Leave live participation and publication off.

## Before handing the Work back

- Let the artist change one line and rehearse again. Show what survives
  closing the app, where earlier versions live and which tools the
  artist needs to reopen them.
- Show the visitor view and private evidence separately. Identify who
  keeps the original and the full address, and who may release a copy.
  If the app supports revoking copy permission, show that it blocks a
  new export while a reader with inspection permission can still look.
- Say which steps are simulated and who can send a real invitation.
  The keep or decline script cannot invite anyone, withdraw access or recover a lost
  reply. Before promising recovery, show that the app can reopen and
  find the original operation without sending a second invitation.
  For a new SDK-managed submission, see the
  [owner and recovery walkthrough](#adapt-the-sdk-managed-path).

Keep your own Work directory separate from the rehearsals. Decide how
to preserve it and [verify past outcomes](HISTORY.md) before inviting
a participant.
