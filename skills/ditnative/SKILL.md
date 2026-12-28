---
name: ditnative
description: Build, check, test, and render pure-Dit cross-platform UI screens with DitNative.
---

# DitNative Skill

Ultra-compact, pure-Dit alternative to Flutter/React Native. All UI modules live in `src/` with zero external runtime dependencies.

## Commands
- `./ditnative list` — list built-in apps and core modules
- `./ditnative check` — type & effect check all 13 `.dt` files
- `./ditnative test` — run 61 deterministic assertions (`tests/core_test.dt`)
- `./ditnative render <hello|counter|dashboard> [out.ppm]` — render 360×640 `PPM P6` screen
- `./ditnative render-all` — render all 3 example screens
- `./ditnative build <app> [out]` — compile standalone native binary (~36 KB)
- `./ditnative bench` — print binary sizes and render timings

## Module ID Ranges
- `src/math.dt` (`f10..f19`), `src/easing.dt` (`f20..f25`), `src/color.dt` (`f30..f38`)
- `src/font.dt` (`f40..f46`), `src/layout.dt` (`f50..f58`), `src/canvas.dt` (`f60..f68`)
- `src/theme.dt` (`f70..f77`), `src/state.dt` (`f80..f87`), `src/widgets.dt` (`f90..f97`)

## Widget Contract
- Pure functions returning packed `0x00RRGGBB` when opaque, `-1` when transparent.
- Max 4 arguments per function; pack `(x, y)` or `(w, h)` as `hi * 4096 + lo`.
