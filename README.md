# homebrew-tap

Personal Homebrew tap for [yagizkambak](https://github.com/yagizkambak)'s casks.

## Install

```
brew tap yagizkambak/tap
brew install --cask --no-quarantine vitaline
```

`--no-quarantine` is required: [Vitaline](https://github.com/yagizkambak/vitaline)
is unsigned, so it won't open if installed with the quarantine flag set.

## Casks

- **vitaline** — CI pipeline status as a notch-style HUD for GitLab, GitHub
  Actions, and Azure DevOps.
