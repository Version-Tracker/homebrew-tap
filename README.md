# Version Tracker — Homebrew Tap

The official Homebrew tap for [Version Tracker](https://version-tracker.app/), the macOS app that tracks and installs updates across applications, package managers and system software.

## Install

```sh
brew tap version-tracker/tap
brew install --cask version-tracker/tap/version-tracker
```

If you already installed Version Tracker manually, add `--force` so Homebrew takes over the existing installation:

```sh
brew install --cask --force version-tracker/tap/version-tracker
```

## Updates

Version Tracker updates itself (Sparkle). The cask declares `auto_updates true`, so `brew upgrade` will not fight the app's own updater.
