# Uniswap CLI (`uni`)

> `uni` is an experimental developer tool provided “as is” under the terms of the LICENSE.md file. It is non-custodial: your keys never leave your machine, Uniswap Labs has no access to them, and no one can recover funds sent from a wallet you control.
>
> Use at your own risk. We strongly recommend using `uni` only with test wallets holding small amounts you can afford to lose. Keys are read from environment variables rather than an encrypted keystore, opt-in logs and traces record your trading activity, and with `--execute` the tool signs and submits transactions, including on behalf of AI agents, with whatever parameters it is given.
>
> Use of the Uniswap Labs APIs through `uni` is subject to the Uniswap Labs API Terms of Use you accept when obtaining a key.

Security guidance ships inside the binary: run 'uni --skill uni/references/security.md'.

`uni` swaps tokens on Uniswap from the terminal, as a human or through an AI agent. This repository holds its release builds and the install script. The release workflow writes this file, `LICENSE.md` and `CHANGELOG.md` on every release.

## Install

macOS and Linux, on Intel and ARM. There is no Windows build.

Download the install script, read it, then run it:

```bash
curl -fsSL https://github.com/Uniswap/uni-cli-releases/releases/latest/download/install.sh -o install.sh
less install.sh
bash install.sh
```

The script picks the archive for your machine, checks it against the release's `SHA256SUMS`, and puts `uni` in `~/.uniswap/bin`. If that directory is not on your `PATH`, it prints the line to add. `UNI_VERSION=vX.Y.Z bash install.sh` installs one specific release.

`uni upgrade` installs the newest release; `uni upgrade --check` only reports whether one exists.

[CHANGELOG.md](https://github.com/Uniswap/uni-cli-releases/blob/main/CHANGELOG.md) lists what changed in each release, newest first.

| Platform | Asset |
|---|---|
| macOS, Apple Silicon | `uni-darwin-arm64.tar.gz` |
| macOS, Intel | `uni-darwin-x64.tar.gz` |
| Linux, ARM64 | `uni-linux-arm64.tar.gz` |
| Linux, x86-64 | `uni-linux-x64.tar.gz` |
| Linux, x86-64 without AVX2 | `uni-linux-x64-baseline.tar.gz` |

### What a download can be checked against

The checksum detects a truncated or corrupted download. It is fetched from the same place as the archive, so on its own it does not prove who built the file. Each release also ships `SHA256SUMS.sigstore.jsonl`, a GitHub build-provenance attestation that `SHA256SUMS` was made by Uniswap's release workflow on `main`. Neither the installer nor `uni upgrade` checks it; you can. The macOS signature is ad hoc and names no identity, and the builds are not reproducible.

### Checking the `uni` you installed

After `install.sh` or `uni upgrade`, this confirms the installed binary is byte for byte the one Uniswap's workflow released. It needs the [GitHub CLI](https://cli.github.com) (no login) and works offline from the bundle except for fetching Sigstore's trust root. Use your platform's asset from the table above; on macOS use `shasum -a 256 -c -` in place of `sha256sum -c -`.

```bash
(
set -euo pipefail
bin=$(command -v uni)
tag="v$("$bin" --version)"
asset=uni-darwin-arm64.tar.gz
base="https://github.com/Uniswap/uni-cli-releases/releases/download/${tag}"
curl -fsSL -O "${base}/${asset}" -O "${base}/SHA256SUMS" \
  -O "${base}/SHA256SUMS.sigstore.jsonl"

# SHA256SUMS came from the release workflow on main.
gh attestation verify SHA256SUMS \
  --bundle SHA256SUMS.sigstore.jsonl \
  --repo Uniswap/uni-cli \
  --cert-identity https://github.com/Uniswap/uni-cli/.github/workflows/release.yml@refs/heads/main

# The archive is the one SHA256SUMS names.
line=$(grep " ${asset}\$" SHA256SUMS)
printf '%s\n' "$line" | sha256sum -c -

# The installed binary is the one in that archive.
mkdir -p uni-check
tar -xzf "${asset}" -C uni-check uni
cmp uni-check/uni "$bin"
echo "installed uni matches ${tag}"
)
```

The block runs in a subshell with `set -euo pipefail`, so the first failed step stops it before the success line, without closing your terminal. `--cert-identity` is what pins the check to this project's release workflow on `main`; leave it out and any workflow in the repository would pass. To check before installing, run the first two steps on a downloaded archive and install only if both pass.

## Get started

Run `uni --help`. The CLI tells you what it needs as you go: where to get an API key, where credentials live, and which flag sends a transaction. Nothing is signed or sent unless you type `--execute`.

An agent skill ships inside the binary. `uni skills add` installs it for your coding agents, and `uni --llms-full` prints the full manual. Anything an agent reads can leave your machine, including the credential file, so deny your agent read access to `~/.uniswap/`.

## License and security

`uni` is licensed under `LICENSE.md`. Every release archive carries it and a `THIRD_PARTY_NOTICES` file; `uni --licenses` prints both.

Report vulnerabilities privately to <security@uniswap.org>, never in a public issue.
