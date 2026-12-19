# homebrew-tap

Formulae built from my own forks, for fixes that haven't shipped upstream yet.

```sh
brew install just-joshing/tap/<formula>
```

| Formula | Fork | Why | Drop it when |
|---|---|---|---|
| `sketchybar` | [just-joshing/SketchyBar](https://github.com/just-joshing/SketchyBar) `build/menubar-agent` (upstream master with `fix/macos27-menubar-agent` merged in) | On macOS 27.2, clicks on the bar reveal the auto-hidden menu bar instead of reaching the bar ([FelixKratz/SketchyBar#852](https://github.com/FelixKratz/SketchyBar/issues/852)) | A FelixKratz release includes the fix. Then `brew uninstall sketchybar && brew install felixkratz/formulae/sketchybar` |
