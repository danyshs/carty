# Carty

Carty turns a phone walk-through video into an offline top-down D&D map. Classical computer vision builds the map geometry from pose-stamped camera frames, and an on-device LLM (Gemma 4 E2B via LiteRT-LM) proposes reviewable corrections on low-confidence regions. Everything runs on the phone without cloud inference.

> **Status (Nov 2026):** Active development, mid-rewrite of the capture path around ARCore depth. The C/FFI bridge, Dart inference layer, Git-style map version-control engine, world-frame fusion, and live capture loop run on device, and on-device Gemma 4 E2B decode is measured on hardware (~6 s session load, ~30 s/decode, ~2.44 GiB resident, mild thermals). Next up: door recovery in vectorization, real-device walk validation, the LLM correction pass, and final D&D map rendering. An earlier design that had the LLM emit the map directly was dropped in favour of the pipeline below.

## What it produces today

The end-to-end gate replays a recorded capture of a two-room test scene through the native pipeline (`fuse -> vectorize`) and scores the result against ground truth: **occupancy IoU 0.917, room/door F1 0.80** (floors ratcheted to 0.91 / 0.80).

| Fused occupancy grid (Carty's own live renderer) | Vectorized rooms (native classical CV) |
|---|---|
| ![fused occupancy](docs/images/fused_occupancy.png) | ![vectorized rooms](docs/images/vectorized_rooms.png) |

Caveats: the capture is synthetic (ray-cast depth, no sensor or VIO noise), so this checks wiring and geometry rather than real-world robustness, and the door between rooms is not recovered yet. Real-device walks are the next step. To regenerate the images: `SHOWCASE_OUT=docs/images flutter test test/showcase/render_showcase_test.dart` (after the native build below).

## Design choices

- **Offline by default:** Recording, inference, editing, and storage run locally on the phone.
- **CV for geometry, LLM for reviewable edits:** Classical CV builds the 2.5D occupancy grid and floor plan; on-device Gemma runs only on low-confidence cells and writes reviewable, revertible commits.
- **Git-style map history:** Maps use content-addressed objects, branches, and three-way merges on device, with optional sharing/forking.

## The pipeline

CAPTURE -> FUSE -> VECTORIZE -> COMMIT -> CORRECT -> RENDER

Pose-stamped keyframes feed classical CV to fuse and vectorize a version-controlled MapGraph; the on-device LLM patches low-confidence regions. Carty supports two offline capture modes: a primary live camera + ARCore VIO flow for metric pose, and a fallback SLAM flow for pre-recorded video (relative scale only).

## Tech stack

Flutter (Dart) UI · C++ native bridge via `dart:ffi` · ARCore VIO for pose ·
LiteRT / LiteRT-LM for on-device Gemma 4 E2B · CMake + Ninja + clang · ffigen for
bindings. Android-first (tested emulator → device); not a desktop app.

## Building & running

The toolchain is global (Flutter/Dart, Android SDK/NDK/emulator, clang/cmake/ninja,
jdk17, installed via `/etc/nixos/configuration.nix`; there are no Nix flakes). On macOS the
same steps work with Homebrew's flutter, cmake and ninja.

```bash
flutter pub get
flutter analyze && flutter test          # run in repo root and in example/
dart run ffigen --config ffigen.yaml     # regenerate FFI bindings after a header change

# native bridge + tests
cmake -S native -B native/build -G Ninja
cmake --build native/build
ctest --test-dir native/build --output-on-failure   # 6 pass / 2 skip without a model (8/8 with CARTY_GEMMA_MODEL)

# the example app
cd example && flutter build apk --debug  # then: adb install -r -d <apk>
```

Tests run host first, then on the emulator, then on a device; the model-backed
tests are opt-in via `CARTY_GEMMA_MODEL`.

## Further reading

[`The-Story-of-Carty.md`](The-Story-of-Carty.md) is the plain-English story of how Carty was built,
for a general reader.

## Project layout

- `native/`: the C++ bridge (`carty_bridge.cpp` + `carty_frame/model/ortho/fusion.cpp`),
  its public C ABI (`include/carty_bridge.h`), and ctests.
- `lib/`: the Dart library: the FFI seam (`carty.dart`), the inference layer
  (`inference/`), the version-control engine (`vc/`), the video pipeline (`video/`),
  and the capture/render surfaces (`capture/`, `render/`).
- `example/`: the Flutter app (product face + a hidden developer surface) and its
  Android/Kotlin platform channels.
- `test/`: host unit tests; `tool/`: the end-to-end probe, corpus and benchmark tools.

## About this repo

Developed with AI-assisted tooling; the design, decisions and review are mine.

## License

Copyright (c) 2026 Danysh Soomro. Licensed under the **GNU GPL v3.0 or later**
(SPDX: GPL-3.0-or-later); see [LICENSE](LICENSE).

That means you can use, study, modify and share Carty freely under those terms.
The GPL is copyleft: it does not allow folding this code into a closed-source
product. For a commercial license, [contact me](https://github.com/danyshs).
