# homebrew-tap

Homebrew casks and formulae for apps by Haris Miftahul Hudha.

```sh
brew tap harismiftahulhudha/tap
brew trust harismiftahulhudha/tap   # Homebrew asks you to trust third-party taps once
```

## Apps

| App | Install | About |
|---|---|---|
| **Nakhoda** (macOS, Apple Silicon & Intel) | `brew install --cask nakhoda` | Run AI coding agents in parallel, each in its own git worktree — [nakhoda.harismiftahulhudha.co](https://nakhoda.harismiftahulhudha.co/) |

Homebrew picks the right package for your Mac (Apple Silicon or Intel) automatically.

### Nakhoda notes

- The app is self-signed, not notarized by Apple. The cask removes the quarantine flag after installing, so it opens
  without the "unidentified developer" prompt.
- Nakhoda updates itself (Settings → Updates). `brew upgrade --cask nakhoda` works too.
- Open Nakhoda once: it installs its `nk` / `nakhoda` command-line tools into
  `~/Library/Application Support/Nakhoda/bin` and adds that folder to your `PATH` in `~/.zshrc` (zsh) or
  `~/.bash_profile` (bash). Open a new terminal and run `nk --version`. Using fish, or not found? See
  [Set up nk in Terminal](https://nakhoda.harismiftahulhudha.co/download/#path).
- Uninstall: `brew uninstall --cask nakhoda` (add `--zap` to also remove its data).

This repository only holds install recipes; it contains no application source code.

## Nakhoda for Linux: signing key

Linux packages are signed with [nakhoda-linux-key.asc](nakhoda-linux-key.asc), fingerprint
`1A18 FA3B B40D 53D9 EF19 6E7F 17C6 4DF6 3BE1 6B0F`.
How to check a package: [Download page](https://nakhoda.harismiftahulhudha.co/download/#linux).
