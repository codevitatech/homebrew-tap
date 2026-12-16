# homebrew-tap

Homebrew tap for [CodeVita](https://codevita.solutions)'s apps.

## Vitaline

```
brew tap codevitatech/tap
brew trust --cask codevitatech/tap/vitaline
brew install --cask vitaline
```

`brew trust` is required since Homebrew 6 for any third-party tap. Vitaline is
not signed yet, so Gatekeeper may still block it after install. If so:

```
xattr -cr "/Applications/Vitaline.app"
```

If you tapped `yagizkambak/tap` before, it keeps working: that address now
points here.

More: https://codevita.solutions/vitaline/
