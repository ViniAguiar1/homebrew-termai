# homebrew-termai

Homebrew tap for [termAI](https://github.com/ViniAguiar1/termai) — a
GPU-accelerated terminal emulator with built-in AI assistance.

## Install

```bash
brew tap viniaguiar1/termai
brew install --cask termai
```

If Homebrew refuses with "untrusted tap" (a security check for third-party
taps), trust it once:

```bash
brew trust viniaguiar1/termai
```

## Update

```bash
brew upgrade --cask termai
```

> The cask is bumped automatically by termAI's release workflow on each
> `vX.Y.Z` tag. Apple Silicon only for now.
