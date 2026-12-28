# handy-tinyasr-git

Offline dictation [Handy](https://github.com/cjpais/Handy) v0.10.3 with
**TinyASR** support (INT4 models from Telegram, 75 languages, ~32 MiB per pack).
Built from the fork branch
[`izzzzzi/Handy @ feature/tinyasr`](https://github.com/izzzzzi/Handy/tree/feature/tinyasr)
(PR [cjpais/Handy#2701](https://github.com/cjpais/Handy/pull/2701)) with
`--features tinyasr`, x86_64 Linux.

The PKGBUILD mirrors the AUR `handy` source package: the same dependencies
and the same layout as its deb bundle — `/usr/bin/handy` + `/usr/lib/Handy/`
(upstream RPATH works as-is, no patchelf), plus `/usr/lib/Handy/resources/`
(tray icons, sounds, `default_settings.json`).

**Source-based build**, mirroring the AUR `handy` package: `makepkg`
downloads the fork branch `izzzzzi/Handy @ feature/tinyasr` (pinned to commit
`168a3d3`) from GitHub and builds on-device via the Tauri CLI
(`bun tauri build --bundles deb --features tinyasr`), then installs the deb
payload in `package()`. The TinyASR VAD model (`silero_vad.onnx.gz`, compiled
into the binary via `include_bytes!`) is fetched from `dkaraush/tinyasr`
@ `fe093cb` with a partial clone. `options=('!lto')` keeps makepkg's `-flto`
flags away from the static C archives that rustc links without LTO.

## Installation

```bash
cd handy-tinyasr-git
makepkg -si   # pulls makedepends (rust, bun, cmake) from the repos, builds, installs
# or with the prebuilt package:
sudo pacman -U handy-tinyasr-git-0.10.3-1-x86_64.pkg.tar.zst
```

The package **replaces** `handy-bin` (and the old `handy-tinyasr-bin`): it
provides the virtual name `handy` and conflicts with both — pacman removes
them on install. User data (`~/.local/share/com.pais.handy/`) is preserved.

## Usage

1. Menu → «Handy (TinyASR)» (or just `handy`). If the original Handy is
   running, close it first (shared app id; single-instance redirects to the
   existing window).
2. Settings → Models → find **TinyASR** → download a pack, e.g.
   `TinyASR · EN-RU-UK` (31.9 MiB, en+ru+uk in one file).
3. Assign dictation hotkeys — words appear in the focused field, with
   CPU live preview (~18x realtime on the test hardware).

CLI without GUI:

```bash
handy --list-models                          # model list with ids
handy --transcribe-file audio.wav --model tinyasr-en-ru-uk
```

(`--transcribe-file` needs a 16 kHz mono WAV; packs are downloaded via the GUI)

## Notes

- **Production mode**: the Tauri CLI injects the `custom-protocol` feature,
  so a plain `cargo build` would bake in dev mode (webview loads
  `localhost:1420` → «Could not connect to localhost»); the frontend is
  embedded and served via `tauri://localhost`.
- **Vulkan**: unlike the earlier CPU-only variant, the transcribe-cpp Vulkan
  backend is built (makedepends: `vulkan-headers`, `shaderc`, `spirv-headers`);
  TinyASR itself still runs on CPU.
- **License**: TinyASR and the language packs are GPL-3.0-or-later, Handy
  itself is MIT. Licenses live in `/usr/share/licenses/handy-tinyasr-git/`.
- Built without the Vulkan backend (CPU-only); irrelevant for dictation —
  TinyASR runs on CPU, and whisper models fall back to the ggml CPU backends
  in `/usr/lib/Handy/` when needed.
- Tested: pack loading, WAV transcription via CLI, 38 TinyASR packs in the
  model list, launch from an unpacked layout without LD_LIBRARY_PATH.