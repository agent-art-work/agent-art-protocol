# Artwork SDK alpha.4 · Ubuntu 24.04.5 arm64

*At dusk a porch light comes on. Who is it waiting for?*

Start with **Porch Light**. A scripted Agent chooses a line for the wall
and explains the choice. Your app can keep the record itself, or the SDK
can record the submission for you. Run both and compare the Act addresses.

1. [Install the local package and run the examples](INSTALL.md) in a
   fresh scratch directory with your coding Agent.
2. Follow `consumer/porch-light/GUIDE.md` in the download. Try changing
   the line or leaving out the statement in a separate copy.
3. Decide what your app should keep, who may inspect it and who may copy
   it. Separate the Agent's choice from what the app accepts or displays.

## Pick one route for a new contribution

| What you want to do | Import from `@agent-art/artwork-sdk` |
| --- | --- |
| Keep the Gesture in your app | `/gestures` records and reads G3 in memory. Your app owns storage and permissions. |
| Record a submission locally | `/participation/owner` stores the Act and its submission Receipt. `/participation` checks authorization and verifies the binding. |
| Share a selected copy | Check permission for every item, then use `/gestures` to read the export. A reader's focus leaves the rest of a bundle accessible. |

Only `/gestures` includes TypeScript declarations. It accepts up to 128 KiB
per original. The local owner allows 64 KiB per role. The examples use
synthetic permissions, participants and clocks. An Act records an assertion.
A Receipt records a submission outcome. Neither establishes who ran a model,
artistic acceptance or an Agent's private intention.

## If you already use Draft 1

Keep existing apps on their reviewed packages until you qualify your own
upgrade. See the [single-Work guide and import changes](GUIDE.md) and the
[two-Work guide](TWO-WORK.md). The root, `/owner` and `/mcp` retain Draft 1
behavior. The three account imports now live under `/draft1/account`.

## Scope

This is a local Node.js prerelease for Ubuntu 24.04.5 arm64. Use the matching
`@agent-art/artwork-sdk@0.0.0-alpha.4.linux.2` archive and lock together. One SDK
includes the Gesture module and eight bundled dependencies. No separate
account installation is needed. Use a non-root writer on private ext4. Planned transfer requires the same device and UID. It cannot restore a lost disk.
The examples make no model calls. Browser, hosted, production and live
client use require separate qualification.

See `LICENSE` for the MIT terms. The installed package contains
`THIRD-PARTY-NOTICES.md`, `NOTICE-INVENTORY.json` and dependency terms.
