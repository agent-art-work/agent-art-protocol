# Install the Artwork SDK on Ubuntu 24.04.5 arm64

The alpha.6 download includes the exact alpha.5 SDK package and lock.
Expect the package version and vendor filename to retain alpha.5.

This download is for fresh Works. If your application already has a
store, see [historical verification](HISTORY.md) first. Use a new
private directory outside your application and any shared or synced
folders. Never run `npm ci` in an existing project. It removes installed
dependencies.

Use native arm64 Node **22.23.4** with SQLite **3.53.4**, the included
npm **10.9.9** CLI from that Node distribution and Python **3.12**.
Use a clean Bash or Zsh shell, without aliases, preload hooks or version
managers. Use the same shell throughout. Stop on any mismatch.

## Check the approved ext4 volume

Both `artist/portable.mjs` and `artist/keep-or-refuse.mjs` use the portable
`/gestures` entry and need no Work database or disk settings. For the complete rehearsal including the three
SDK-managed examples, start with an independently approved storage record.

| Shell variable | Value from the operator |
| --- | --- |
| `AAP_EXAMPLE_ROOT` | Absolute physical project directory, exactly one directory below the dedicated mount. Its parent is the approved mount. Use simple path components with ASCII letters, digits, dots, underscores or hyphens. |
| `AAP_EXAMPLE_UUID` | Lowercase filesystem UUID of the approved ext4 volume. |
| `AAP_EXAMPLE_UID` | Decimal non-root owner UID, without leading zeros. Both real and effective UIDs must match. |

Set the three variables in a clean shell **before staging anything**.
Do not generate the expectations from the current working directory,
mounted disk or login. Check the observations below against the approved
values. Start in the empty, private project directory.

```sh
set -eu
umask 077
test "$(pwd -P)" = "${AAP_EXAMPLE_ROOT:?approved project path required}"
test "$(id -ru)" = "${AAP_EXAMPLE_UID:?approved owner UID required}"
test "$(id -u)" = "$AAP_EXAMPLE_UID"
mount_path="$(dirname "$AAP_EXAMPLE_ROOT")"
findmnt -R -M "$mount_path" -o TARGET,SOURCE,FSTYPE,FSROOT,UUID,OPTIONS
readlink -e "/dev/disk/by-uuid/${AAP_EXAMPLE_UUID:?approved filesystem UUID required}"
stat -c '%u %a %n' "$mount_path" "$AAP_EXAMPLE_ROOT"
```

Expect one writable ext4 mount with filesystem root `/`, the approved
UUID, the same block device as the UUID link and `rw,nodev,nosuid,noexec`.
It must be separate from the system disk's root filesystem. Stop on a
different device, missing mount, bind alias, nested mount or mismatch.
Use owner-only directories (mode `0700`) for the mount, project,
`consumer/` and `tmp/`. Keep the Node runtime outside the data mount.
The host must prevent mount changes and competing use during the run.
Keep the rehearsal offline.

## Verify before extracting

Keep `agent-art-artwork-linux-alpha.6.tar.gz` and its matching `BUNDLE.json`
together in a separate trusted download directory. Set `DOWNLOADS` to
that directory's absolute path. Check the release and digest of
`BUNDLE.json` against your trusted distribution record. A file from the
same untrusted source as the archive cannot authenticate it.

From the empty project directory, check the platform and exact download.

```sh
set -eu
umask 077
project="$(pwd -P)"
node_bin="$(env -i PATH="$PATH" node -p 'process.execPath')"
npm_cli="$(dirname "$node_bin")/../lib/node_modules/npm/bin/npm-cli.js"
python_bin=/usr/bin/python3
test "$(env -i "$node_bin" -p '[process.platform,process.arch,process.version,process.versions.sqlite].join(" ")')" = "linux arm64 v22.23.4 3.53.4"
archive="${DOWNLOADS:?trusted download directory required}/agent-art-artwork-linux-alpha.6.tar.gz"
"$python_bin" -I -B - "$DOWNLOADS/BUNDLE.json" "$archive" "$npm_cli" <<'PY'
import hashlib, json, pathlib, sys
manifest, path, npm = map(pathlib.Path, sys.argv[1:])
info = json.loads(manifest.read_bytes())
assert sys.version_info[:2] == (3, 12)
assert json.loads((npm.parent.parent / 'package.json').read_bytes())['version'] == '10.9.9'
assert info['release'] == 'artwork-linux-alpha.6' and info['archive'] == path.name
assert info['platform'] == 'linux' and info['cpu'] == 'arm64'
assert info['packages']['core']['version'] == '0.0.0-alpha.5.linux.1'
assert path.stat().st_size == info['bytes']
assert hashlib.sha256(path.read_bytes()).hexdigest() == info['sha256']
print('Verified download')
PY
tar -xzf "$archive" --strip-components=1
sha256sum -c SHA256SUMS
cd consumer
test ! -e node_modules
sdk=vendor/artwork-sdk-0.0.0-alpha.5.linux.1.tgz
"$python_bin" -I -B ../verify.py --identity identities/core.json --archive "$sdk" --lock package-lock.json
```

Every checksum should pass. Look for `verified`, `consumerLockChecked`
true and `installedChecked` false. Stay in `consumer/`.

## Install the local dependency

Use the isolated home, cache, temporary directory and empty npm settings
below. The dependency and its own two dependencies are in the archive.
Stop if anything requests the network.

```sh
mkdir ../home ../cache ../tmp
touch ../user.npmrc ../global.npmrc
sdk_node() {
  set -- "$node_bin" "$@"
  set -- "AAP_EXAMPLE_ROOT=${AAP_EXAMPLE_ROOT:?}" "AAP_EXAMPLE_UID=${AAP_EXAMPLE_UID:?}" \
    "AAP_EXAMPLE_UUID=${AAP_EXAMPLE_UUID:?}" "$@"
  env -i HOME="$project/home" PATH="$(dirname "$node_bin"):/usr/bin:/bin" \
    TMPDIR="$project/tmp" TMP="$project/tmp" TEMP="$project/tmp" \
    NODE_DISABLE_COMPILE_CACHE=1 AAP_TEST_PYTHON="$python_bin" \
    "$@"
}
sdk_node --input-type=module -e 'import { allowedVolume } from "./volume.mjs"
  import { resolve } from "node:path"
  if (!allowedVolume(resolve(".."))) throw Error("unapproved volume")'
sdk_node "$npm_cli" ci --offline --ignore-scripts --no-audit --no-fund \
  --bin-links=false --strict-peer-deps --update-notifier=false \
  --logs-max=0 --loglevel=error --no-progress \
  --cache "$project/cache" --userconfig "$project/user.npmrc" \
  --globalconfig "$project/global.npmrc"
"$python_bin" -I -B ../verify.py --identity identities/core.json --archive "$sdk" \
  --lock package-lock.json --installed node_modules/@agent-art/artwork-sdk
```

Expect `verified`, both check flags true and 65 files.

## Check your installation

```sh
sdk_node --no-warnings --test --test-reporter=tap --test-concurrency=1 public.test.mjs
sdk_node --no-warnings --test --test-reporter=tap --test-concurrency=1 artist/keep-or-refuse.test.mjs artist/v2/*.test.mjs artist/v2/*/*.test.mjs
```

Expect **3** entry checks and **36** artist tests to pass without skips.
Continue with the [artist walkthroughs](CREATE.md) in this shell.
The examples remove their temporary Works. The project, installed modules
and local cache stay in the directory you created. Keep real Works separate.

## Keep one active writer

Only the Linux owner entry exports `transferPlanned`. A planned move
requires a healthy source on the same host, mount and UID. Stop intake
and prevent restarts first. Retain the source identity and the handover
checkpoint separately. Keep a retired source closed. Route requests to
the destination only after confirmation and an exact identity check.
If confirmation is uncertain, preserve both directories, block writes
and reconcile the checkpoint. Do not activate a copied database.
