# Uniswap CLI (`uni`)

> **Experimental software**
>
> The Software is experimental. Uniswap Labs recommends using it only with wallets holding amounts you can afford to lose and reviewing the security documentation accompanying the Software before use.
>
> *Quoted from [LICENSE.md](LICENSE.md), section 6(d).*

uni has no key store: credentials live in a plaintext file the operator writes by hand. Use a dedicated wallet holding only an amount you are willing to lose.

`uni` swaps tokens on Uniswap from the terminal, as a human or through an AI agent. This repository holds its release builds and the install script.

## Install

macOS and Linux, on Intel and ARM. There is no Windows build.

Download the install script, read it, then run it:

```bash
curl -fsSL https://github.com/Uniswap/uni-cli-releases/releases/latest/download/install.sh -o install.sh
less install.sh
bash install.sh
```

The script picks the archive for your machine, checks it against the release's `SHA256SUMS`, and puts `uni` in `~/.uniswap/bin`. If that directory is not on your `PATH`, it prints the line to add. `UNI_VERSION=vX.Y.Z bash install.sh` installs one specific release.

Update with `uni upgrade`. `uni upgrade --check` only reports whether a newer release exists.

| Platform | Asset |
|---|---|
| macOS, Apple Silicon | `uni-darwin-arm64.tar.gz` |
| macOS, Intel | `uni-darwin-x64.tar.gz` |
| Linux, ARM64 | `uni-linux-arm64.tar.gz` |
| Linux, x86-64 | `uni-linux-x64.tar.gz` |
| Linux, x86-64 without AVX2 | `uni-linux-x64-baseline.tar.gz` |

### What a download can be checked against

The checksum detects a truncated or corrupted download. It is fetched from the same place as the archive, so it does not prove who built the file. The binaries carry no publisher signature: the macOS signature is ad hoc and names no identity, and the builds are not reproducible.

## Set up

Create an API key in the [Uniswap Developer Portal](https://developers.uniswap.org/dashboard/welcome). Then write your credentials to `~/.uniswap/.env` with an editor, not with `echo`, which leaves the secret in your shell history:

```bash
mkdir -p ~/.uniswap && chmod 700 ~/.uniswap
$EDITOR ~/.uniswap/.env
```

```ini
UNI_API_KEY=your-key
UNI_PRIVATE_KEY=0x...          # or UNI_MNEMONIC=word1 word2 ...
```

Only standard (EOA) wallets are supported. `uni quote` needs only the API key; `uni swap` needs a wallet as well, even to preview.

## Use

```bash
uni quote ETH USDC 1 -c base                     # price a swap; signs nothing
uni swap ETH USDC 1 -c base                      # preview; signs nothing
uni swap ETH USDC 1 -c base --execute            # sign and send
uni swap ETH USDC 0.5 -c ethereum --to-chain base  # cross-chain preview
uni permit2 check USDC -c base                   # inspect token approvals
```

Nothing is signed or sent unless you type `--execute`. A cross-chain swap settles asynchronously: the destination side lands after the source transaction confirms.

`uni --help` and `uni <command> --help` list every flag. `uni analytics on|off|status` answers whether `uni` may send anonymous usage events; nothing is sent until you answer.

## Agents

An agent skill ships inside the binary. `uni skills add` installs it for your coding agents, and `uni --llms-full` prints the full manual.

Anything an agent reads can leave your machine, including `~/.uniswap/.env`. Deny your agent read access to `~/.uniswap/`, and keep `--execute` your own decision.

## License and security

`uni` is licensed under [LICENSE.md](LICENSE.md). Every release archive carries it and a `THIRD_PARTY_NOTICES` file.

Report vulnerabilities privately to <security@uniswap.org>, never in a public issue.
