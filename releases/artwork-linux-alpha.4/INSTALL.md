# Install the Artwork SDK on Ubuntu 24.04.5 arm64

Work in a new private scratch directory. The only package to install is
already in the download. Use Node **22.23.4** with SQLite **3.53.4**,
npm **10.9.9** and Python 3.12. Use a non-root account and verify the intended private ext4 mount and UUID before unpacking. Keep the consumer and temporary data on that same volume.

## 1. Check the download

Get `agent-art-artwork-linux-alpha.4.tar.gz` and `BUNDLE.json` from a trusted release source.
Compare the archive name, size and SHA-256 with that metadata before
extracting. Stop on any mismatch. A matching digest depends on trusting
the metadata.

```sh
umask 077
wc -c < agent-art-artwork-linux-alpha.4.tar.gz
sha256sum agent-art-artwork-linux-alpha.4.tar.gz
```

```sh
tar -xzf agent-art-artwork-linux-alpha.4.tar.gz
cd artwork-linux-alpha.4
sha256sum -c SHA256SUMS
cd consumer
node -p '[process.platform, process.arch, process.version, process.versions.sqlite].join(" ")'
npm --version
```

Expect all checksums to pass, then `linux arm64 v22.23.4 3.53.4` and
`10.9.9`. Stop if they differ. Stay in `consumer/` for the rest of this
guide. Use the fresh copy only. Running npm CI in an existing project
can remove its installed dependencies.

## 2. Install once, offline

Keep the scratch directories beside the extracted download. Use an
empty cache, empty user and global configuration, and no lifecycle scripts.
Use the Node distribution's own bin directory on your PATH. A version
manager that depends on your usual HOME may not find npm in this step.
Stop at the first error, including an existing scratch directory.

```sh
unset AAP_TWO_WORK_EVIDENCE
export NODE_DISABLE_COMPILE_CACHE=1
mkdir ../../sdk-scratch
scratch="$(cd ../../sdk-scratch && pwd -P)"
mkdir "$scratch/cache" "$scratch/tmp" "$scratch/home"
touch "$scratch/user.npmrc" "$scratch/global.npmrc"
export TMPDIR="$scratch/tmp" TEMP="$scratch/tmp" TMP="$scratch/tmp"
python3 -I -B ../package_verify.py --identity identities/core.json --archive vendor/artwork-sdk-0.0.0-alpha.4.linux.2.tgz --lock package-lock.json
HOME="$scratch/home" npm ci --offline --ignore-scripts --no-audit --no-fund --bin-links=false --strict-peer-deps --update-notifier=false --logs-max=0 --loglevel=error --no-progress --cache "$scratch/cache" --userconfig "$scratch/user.npmrc" --globalconfig "$scratch/global.npmrc"
python3 -I -B ../package_verify.py --identity identities/core.json --archive vendor/artwork-sdk-0.0.0-alpha.4.linux.2.tgz --lock package-lock.json --installed node_modules/@agent-art/artwork-sdk
```

Both checks should report `verified`. The second should also show
`installedChecked` as true. Stop if any command fails.

## 3. Try Porch Light

```sh
node --no-warnings porch-light/portable.mjs
node --no-warnings porch-light/example.mjs
```

Look for “Leave the porch light on for the snow.” Both paths should show
the same Act digest beginning `460611cb5bf0`. The second also verifies a
separate Receipt after reopening the Work. Read `porch-light/GUIDE.md`
to trace the choice, the optional intention and the two permissions.

## 4. Try the older Draft 1 examples

```sh
node --no-warnings --test --test-reporter=tap examples/stated-intention/proof.mjs
node --no-warnings --test --test-reporter=tap examples/two-work/proof.mjs
```

Expect one passing test per command. Follow the [mark](GUIDE.md) and
[reuse](TWO-WORK.md) guides to understand what each preserves. The
examples remove their own synthetic stores. Your extracted files,
installed SDK and scratch directories remain local.
