# Keydance

Keydance is a local-only macOS 14+ typing analytics app. It measures timing,
corrections, sentence speed, and editing activity without persisting sentences,
app identity, window titles, clipboard contents, or ordered key history. The
optional Insights surface stores only bounded daily counters for a small set of
frequent/flagged words and typing patterns; raw text remains in memory only.

## Requirements

- macOS 14 or later
- Xcode or the Xcode command-line tools with a Swift 6 toolchain (`swift build`)
  (check with `swift --version`). The package uses Swift 5 language mode for
  its executable target, as defined in [`Package.swift`](Package.swift).
- macOS tools used by [`scripts/build-app.sh`](scripts/build-app.sh): `sips`, `iconutil`, `codesign`, and `security`
- `xcrun coremlcompiler` to compile `ml/SessionTextTransformer.mlpackage` when that package is present
- Python 3.9 or later (`python3`, standard library only) for [`scripts/convert-contextual-scorer.py`](scripts/convert-contextual-scorer.py)
  when `ml/ContextualAccuracyScorer.pt` is present and either newer than
  `Sources/Keydance/Resources/ContextualAccuracyScorer.weights` or that
  weights file is missing. The converter writes the native weights resource
  without requiring a PyTorch installation. It does not train the model.
  If the checkpoint is absent, the build skips conversion and uses the
  existing weights file when available.

## Run

Clone the repository and enter its directory first:

```sh
git clone https://github.com/rpatra29/keydance.git
cd keydance
```

The recommended path builds the `Keydance` executable in release mode, signs the macOS app bundle, and opens it:

```sh
./scripts/run.sh
```

[`run.sh`](scripts/run.sh) rebuilds the app each time, replacing `dist/Keydance.app`. To reopen
the existing bundle without rebuilding, run this from the repository directory:

```sh
open dist/Keydance.app
```

On first launch, allow Keydance under **System Settings → Privacy & Security →
Input Monitoring**. Keydance can keep tracking from the menu bar while the
dashboard window is closed.

The onboarding can be replayed at any time from the Keydance menu-bar icon.
Dashboard settings are available from the radial navigation control in the
window; the menu-bar popover stays focused on tracking and quick actions.

For a direct development launch:

```sh
swift run Keydance
```

Launch-at-login is intended for the bundled app created by `build-app.sh`.

## Dashboard

The dashboard shows an accuracy-adjusted WPM estimate, raw WPM in the details,
historical daily charts, and comparison insights. Typing insights adds a
collapsible navigation page with a keyboard heatmap, misspelling whitelist,
frequent/slow word patterns, and double-letter signals. Settings contains
tracking, privacy, history-retention, and data-purge controls.

## Model and metrics

Local training inputs under `ml/` are ignored by Git by default. The model checkpoint, exported Core ML package, and its metadata are explicit exceptions in [`.gitignore`](.gitignore).

The runtime combines in-memory text context with timing, pauses, corrections,
punctuation, shortcuts, navigation, pointer movement, clicks, and scrolling.
When the exported Core ML model is present, it provides a local signal; a small
hybrid layer adds sentence-shape evidence before producing the dashboard state.
If `ml/SessionTextTransformer.mlpackage` is absent at build time, the app uses
the text-aware fallback instead. The build output reports which path was used.
When the model is bundled, the build also copies `ml/SessionTextTransformer.metadata.json`
into the app’s resources if that file exists.
The recovered `ContextualAccuracyScorer` transformer also runs locally from a
native weight resource. It compares completed words with nearby SymSpell
alternatives and counts only a strong contextual mismatch as a model signal.

Passive typing still has no reference text, so these are estimates rather than
proofread truth. Raw text remains in memory only and is never persisted.

## Verify

```sh
./scripts/build-app.sh
codesign --verify --deep --strict dist/Keydance.app
```

The build script creates and signs the runnable app bundle in `dist/`. To see the bundle’s signing identity, run `codesign -dv --verbose=4 dist/Keydance.app` and look for `Authority` entries or `Signature=adhoc`.

## Troubleshooting

If tracking stops after a rebuild (especially with an ad-hoc signature from
`codesign --sign -`), macOS can treat the rebuilt app as different. Keydance
may stop receiving key events even though it still appears enabled under
**System Settings → Privacy & Security → Input Monitoring**.

The build script uses `CODESIGN_IDENTITY` when provided; otherwise, it selects
an available Apple Development identity or falls back to ad-hoc signing. To
choose an identity explicitly, run
`CODESIGN_IDENTITY="Apple Development: Name (TEAMID)" ./scripts/build-app.sh`.
Run `security find-identity -v -p codesigning` to list available identities and
copy the full quoted identity name for `CODESIGN_IDENTITY`.
A stable identity can help preserve Input Monitoring access across rebuilds.

Remove Keydance from Input Monitoring and re-add it, or run
`tccutil reset ListenEvent com.local.Keydance` and relaunch, then grant
permission again. If you changed the bundle identifier in [`scripts/Info.plist`](scripts/Info.plist), use that identifier in the reset command.

## Vocabulary

The bundled SymSpell frequency dictionary contains roughly 80,000 common
English terms and provides the rankings used to select correction candidates.
See the [vocabulary attribution](Sources/Keydance/Resources/VOCABULARY_ATTRIBUTION.md)
for the dictionary source and license information.
