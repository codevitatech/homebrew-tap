# homebrew-tap

Personal Homebrew tap for [yagizkambak](https://github.com/yagizkambak)'s casks.

## Install

```
brew tap yagizkambak/tap
brew trust --cask yagizkambak/tap/vitaline
brew install --cask vitaline
```

`brew trust` is required since Homebrew 6 for any third-party tap.
[Vitaline](https://github.com/yagizkambak/vitaline) is also unsigned, so
Gatekeeper may still block it after install — if so:

```
xattr -cr "/Applications/Vitaline.app"
```

## Casks

- **vitaline** — CI pipeline status as a notch-style HUD for GitLab, GitHub
  Actions, and Azure DevOps.
