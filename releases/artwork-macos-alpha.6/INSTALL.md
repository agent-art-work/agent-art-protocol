# Install the Artwork SDK on macOS arm64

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

Use Apple silicon and a private local volume. Use physical paths without symlinks.

## Verify before extracting

Keep `agent-art-artwork-macos-alpha.6.tar.gz` and its matching `BUNDLE.json`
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
python_bin="$(python3 -I -B -c 'import sys; print(sys.executable)')"
test "$(env -i "$node_bin" -p '[process.platform,process.arch,process.version,process.versions.sqlite].join(" ")')" = "darwin arm64 v22.23.4 3.53.4"
archive="${DOWNLOADS:?trusted download directory required}/agent-art-artwork-macos-alpha.6.tar.gz"
"$python_bin" -I -B - "$DOWNLOADS/BUNDLE.json" "$archive" "$npm_cli" <<'PY'
import hashlib, json, pathlib, sys
manifest, path, npm = map(pathlib.Path, sys.argv[1:])
info = json.loads(manifest.read_bytes())
assert sys.version_info[:2] == (3, 12)
assert json.loads((npm.parent.parent / 'package.json').read_bytes())['version'] == '10.9.9'
assert info['release'] == 'artwork-macos-alpha.6' and info['archive'] == path.name
assert info['platform'] == 'darwin' and info['cpu'] == 'arm64'
assert info['packages']['core']['version'] == '0.0.0-alpha.5.macos.1'
assert path.stat().st_size == info['bytes']
assert hashlib.sha256(path.read_bytes()).hexdigest() == info['sha256']
print('Verified download')
PY
tar -xzf "$archive" --strip-components=1
shasum -a 256 -c SHA256SUMS
cd consumer
test ! -e node_modules
sdk=vendor/artwork-sdk-0.0.0-alpha.5.macos.1.tgz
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
  env -i HOME="$project/home" PATH="$(dirname "$node_bin"):/usr/bin:/bin" \
    TMPDIR="$project/tmp" TMP="$project/tmp" TEMP="$project/tmp" \
    NODE_DISABLE_COMPILE_CACHE=1 AAP_TEST_PYTHON="$python_bin" \
    "$@"
}
sdk_node "$npm_cli" ci --offline --ignore-scripts --no-audit --no-fund \
  --bin-links=false --strict-peer-deps --update-notifier=false \
  --logs-max=0 --loglevel=error --no-progress \
  --cache "$project/cache" --userconfig "$project/user.npmrc" \
  --globalconfig "$project/global.npmrc"
"$python_bin" -I -B ../verify.py --identity identities/core.json --archive "$sdk" \
  --lock package-lock.json --installed node_modules/@agent-art/artwork-sdk
```

Expect `verified`, both check flags true and 62 files.

## Check your installation

```sh
sdk_node --no-warnings --test --test-reporter=tap --test-concurrency=1 public.test.mjs
sdk_node --no-warnings --test --test-reporter=tap --test-concurrency=1 artist/keep-or-refuse.test.mjs artist/v2/*.test.mjs artist/v2/*/*.test.mjs
```

Expect **3** entry checks and **36** artist tests to pass without skips.
Continue with the [artist walkthroughs](CREATE.md) in this shell.
The examples remove their temporary Works. The project, installed modules
and local cache stay in the directory you created. Keep real Works separate.

Reopen a retained Work at its original location with its original identity.
The macOS owner offers no planned transfer or upgrade.
