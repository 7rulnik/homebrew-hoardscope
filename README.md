# Homebrew tap for Hoardscope

[Hoardscope](https://github.com/7rulnik/hoardscope) is a disk space analyzer for macOS: scan once, then
browse folders by size instantly.

```sh
brew install --cask 7rulnik/hoardscope/hoardscope
```

Hoardscope isn't notarized by Apple, so macOS blocks the first launch: open it once, then click
**Open Anyway** in System Settings → Privacy & Security.

Update with `brew upgrade --cask hoardscope`, remove with `brew uninstall --cask hoardscope`
(add `--zap` to also delete its saved scans and settings).
