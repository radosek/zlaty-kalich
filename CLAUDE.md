# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Runner for the 2002 Czech Flash adventure *Zlatý Kalich*: the movie runs in Ruffle, the original Delphi `player.exe` helper (MIDI music + `kalich.sav` saves) is reimplemented in Rust. No game data in the repo; user supplies `ZlatyKalich.exe`, its folder, or installer `32-ZKinstall.exe`. README.md documents user-facing behaviour, keys, settings and the `player.exe` mapping.

## Commands

```sh
cargo run --release -- /path/to/ZlatyKalich.exe   # run desktop app
cargo test                                        # all workspace tests (what CI runs)
cargo test -p kalich-core <name>                  # single core test
cargo run --release -- --export-texts texts.tsv /path/to/game

# Ignored tests need real game data:
ZK_GAME=/path/to/game ZK_SHOTS=/tmp/out cargo test headless -- --ignored   # offscreen playthrough, PNGs
ZK_INSTALLER=/path/to/32-ZKinstall.exe cargo test unpacks_original_installer -- --ignored

./scripts/package-macos.sh     # universal .app + zip into dist/
./scripts/package-linux.sh     # AppImage (Linux only)
web/build.sh                   # browser bundle into web/dist
web/build-ruffle.sh            # custom Ruffle wasm build; rerun only when Ruffle rev or vendor/swf changes
```

Ruffle build needs Java (AVM2 globals). Web build needs `wasm32-unknown-unknown`, `wasm-bindgen-cli`, optionally `wasm-opt`. CI (`.github/workflows/release.yml`) tests + packages macOS/Windows/Linux on every push; `v*` tags publish a release.

## Architecture

Cargo workspace, three crates:

- **`core/` (`kalich-core`)** — platform-independent, shared by desktop and web: `projector` (extract SWF from the Flash projector exe), `patch` (in-memory SWF rewrite: host API clip, hotspot highlight overlays, dialogue hover-label fix, static text translations), `bytecode` (AVM1 helpers for patching), `texts` (TSV text overrides; format documented there, built-ins in `assets/texts.tsv`), `save` (byte-identical `kalich.sav` encoder).
- **root crate (`zlaty-kalich`)** — desktop app: winit + ruffle_render_wgpu + egui. `main.rs` event loop (plus `headless` test harness), `host.rs` handles the movie's `fscommand`s (`exec player.exe…` → music/save, `zk` → host events) and save slots, `music.rs` rustysynth MIDI with bundled GeneralUser GS, `game.rs` locating/unpacking the game (unrar), `keys`/`gamepad`/`settings`/`settings_window`/`ui`.
- **`web/patcher/`** — wasm-bindgen wrapper around `kalich-core` for the browser. `web/src/player.js` is the mountable player (`mount(element, {lang, onQuit})`), served by the external boxb.org site at `/zlaty-kalich/`; uses SpessaSynth for MIDI, IndexedDB (`idb`) for saves, libarchive.js for the installer RAR. Controls are unstyled HTML; host page styles them.

Key constraints:
- User files are never modified; all fixes apply to the SWF in memory at load.
- `vendor/swf/` is Ruffle's `swf` crate patched (via `[patch]` in Cargo.toml) with a settable legacy code page (SWF5 text is cp1250, upstream assumes cp1252) and a text-override hook. Desktop sets it with `swf::set_legacy_encoding`; web Ruffle build seds the default to cp1250. Ruffle is pinned to one git rev in both Cargo.toml and `web/build-ruffle.sh` — keep them in sync.
- Save encoding must stay byte-identical to the original (tested against the shipped file).
