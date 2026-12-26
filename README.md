# YaJarvis Lite 2 (Plum) Music RGB — v0.11.7

[Русская версия](README-RU.md)

Community-maintained **source patch for YaJarvis core**, not a standalone catalogue plugin or an official YaJarvis release. It adds music-reactive light to the three RGB zones of Yandex Station Lite 2 using the existing YaJarvis FFT/music renderer.

## Compatibility

- Exact base: [YaJarvis v0.11.7](https://github.com/newfpv/YaJarvis/releases/tag/v0.11.7), commit `3afeeed0eaf8e0d36cbf8d46964133c4bae3f087`. Upstream 0.11.7 does not include this feature. The four affected source files are byte-identical to their v0.11.6 upstream counterparts, so the previously tested patch applies directly without conflicts. New upstream features (multiroom playback, fallback assistant, plugin release notes) remain intact.
- Target: **Lite 2 / Plum**, complete nine-channel RGB layout (three physical zones). It does not create LEDs or claim Midi-style 24 physical positions. Other board layouts are not claimed to be supported.
- The 48 kHz stereo ALSA dmix playback sampler uses the existing read-only shared-memory path, not microphone audio. Unsupported/missing buffers and LED interfaces fail closed. Idle/pause/activation/mute/alarm handling retains existing priorities and restores native ownership.
- The intended source is compatible YaJarvis playback. Native Alice music and arbitrary external playback sources are **not claimed to be supported**. Multiroom playback introduced by upstream 0.11.7 is retained, but its hardware synchronization with this effect is not certified.
- Plugin `music.spectrum` is readable on Linux Lite 2; no direct LED write API is added. `ring`/`logo` may be empty despite physical Plum animation because the sysfs renderer is not a framebuffer.
- An official core update may overwrite the community feature. Apply this exact patch only to the base tag above; review, rebase and test for each new upstream version. Do not treat this as a firmware modification.

## Build and verification

Use a separate development computer and clean checkout. See the [upstream release workflow](https://github.com/newfpv/YaJarvis/blob/v0.11.7/.github/workflows/release.yml) for toolchain requirements (Node, Rust targets, Zig, libclang, native build dependencies). The patch is source-only; it does not redistribute models or third-party binaries.

```sh
git clone https://github.com/newfpv/YaJarvis.git
cd YaJarvis
git checkout --detach 3afeeed0eaf8e0d36cbf8d46964133c4bae3f087
git apply --check /path/to/lite2-plum-rgb-v0.11.7.patch
git apply /path/to/lite2-plum-rgb-v0.11.7.patch
git diff --check
npm ci
npm run build:panel
cargo test --locked --manifest-path jarvis/Cargo.toml -p jarvis -- --test-threads=1
VERSION=0.11.7 STATION_ARCHES=arm64 sh build.sh
sha256sum build/release/jarvisd-arm64
```

Only install the single `jarvisd-arm64` core asset through the normal YaJarvis update panel. **Not a plugin ZIP**, not an installer or a replacement for the station firmware. In the panel, stop speech and music, save a private backup and verify a restorable copy of the exact old ELF. Compare the candidate checksum. Add no new external remote access or ADB service. Select the local core binary in Settings → Updates (the upstream `PUT /api/update/upload` accepts raw ELF when idle and validates its identity, architecture and exact installed Rust-module set). Never bypass this validation. This default build contains no optional compiled native modules (`modules=[]`); a different installed module set requires a matching build instead.

Enable Settings → Lighting → music effect (RGB). The normal settings fields are `led.music=true` and `led.music_mode="rgb"`. The disable switch `led.music=false` turns off animation without stopping the player. Preserve all unrelated settings.

To roll back: stop music/dialogue, disable the effect, upload the saved original ELF through the same normal updater. For stock 0.11.7 the original binary is available in the exact [official release](https://github.com/newfpv/YaJarvis/releases/tag/v0.11.7); a personalised core should instead use its own saved backup. The updater already checks the architecture/module list. Keep the saved configuration private and restore it only if needed. No credentials, backups, logs or station-specific configuration belong in this repository. Do not write to sysfs manually, change firmware, or bypass security checks.

## Verification status

The [community ARM64 binary](https://github.com/artemiy666000/YaJarvis-Lite2-RGB-0.11.7/releases/tag/v0.11.7-lite2-rgb) passed the physical Lite 2 playback/pause smoke: all nine RGB channels changed during music, then returned to zero when paused. Fresh full native tests for the exact v0.11.7 patch passed 854/854 (850 unit, 4 integration). Build uses the documented low-memory Cargo profile. This is not an official YaJarvis release; do not upload on other models.

See `VERIFICATION.txt` for independent static and build/test evidence. A native test run does not establish physical speaker behavior; when sharing a hardware result, record the exact core SHA and distinguish this version from earlier ones. This patch is a proposal for review, not an upstream approval of hardware coverage.

## License

MIT (upstream license in `LICENSE`). Original YaJarvis by newfpv; this repository contains a small community patch. Please report faults with sanitized diagnostics only.
