# DitNative

> **Status: `0.18.0-alpha` (pre-v1).** The core rendering pipeline and component library work, but the API still changes between commits and there is no native window event loop or mobile GPU bridge yet.

DitNative is an experimental UI framework written in pure [Dit](https://github.com/ditlang/Dit). Instead of shipping a Dart VM or a JavaScript runtime with a native bridge, it compiles your widgets, layout math, theme, state store, and software rasterizer into a single standalone native binary using fixed-point integer math.

## What's inside

- **77 modules** in `src/` covering math, easing, color, layout, state, 256-level SDF anti-aliasing, vector fonts (`A-Z`, `0-9`, punctuation), glassmorphism widgets, charts, forms, media, icons, and system controls.
- **21 example screens** in `examples/` rendered at `360x640` (`PPM P6`).
- **21 test suites** in `tests/` with **410** deterministic assertions.
- **Zero external runtime dependencies**: pure fixed-point integers, no floats, no C/JS/Python runtime.

## Example screens (360x640)

Every image below was generated directly by a compiled pure-Dit binary via `./ditnative render-all`.

| Hello | Counter | Dashboard | Kit | Sheets |
| :---: | :---: | :---: | :---: | :---: |
| ![Hello](docs/hello.png) | ![Counter](docs/counter.png) | ![Dashboard](docs/dashboard.png) | ![Kit](docs/kit.png) | ![Sheets](docs/sheets.png) |

| Media | Wallet | Social | Analytics | Fitness |
| :---: | :---: | :---: | :---: | :---: |
| ![Media](docs/media.png) | ![Wallet](docs/wallet.png) | ![Social](docs/social.png) | ![Analytics](docs/analytics.png) | ![Fitness](docs/fitness.png) |

| Settings | Maps | Studio | Home | Arcade |
| :---: | :---: | :---: | :---: | :---: |
| ![Settings](docs/settings.png) | ![Maps](docs/maps.png) | ![Studio](docs/studio.png) | ![Home](docs/home.png) | ![Arcade](docs/arcade.png) |

| Travel | AI | Video | Catalog | Showcase | Hub |
| :---: | :---: | :---: | :---: | :---: | :---: |
| ![Travel](docs/travel.png) | ![AI](docs/ai.png) | ![Video](docs/video.png) | ![Catalog](docs/catalog.png) | ![Showcase](docs/showcase.png) | ![Hub](docs/hub.png) |

## Quickstart

You need the [Dit](https://github.com/ditlang/Dit) compiler available on `PATH`, at `../Dit/dit`, or passed through `DIT=/path/to/dit`.

```sh
./ditnative list                          # List built-in apps and src/ modules
./ditnative check                         # Type and effect check all 119 .dt files
./ditnative test                          # Run 410 assertions across 21 suites
./ditnative render hello build/hello.ppm  # Render one 360x640 PPM P6 screen
./ditnative render-all                    # Render all 21 example screens
./ditnative build counter build/counter   # Compile a standalone native binary
./ditnative bench                         # Print binary sizes and render timings
```

## Measured numbers

On an Apple M-series machine, rendering `360x640` `PPM P6` frames:

| App | Binary size | Render time |
| --- | --- | --- |
| `examples/hello_app.dt` | ~36 KB | ~1.05 s |
| `examples/counter_app.dt` | ~36 KB | ~1.17 s |
| `examples/dashboard_app.dt` | ~36 KB | ~1.66 s |
| `examples/showcase_app.dt` | ~53 KB | software CPU |
| `examples/hub_app.dt` (`f970..f1024`) | ~53 KB | software CPU |
| `examples/catalog_app.dt` (12 imports, 125 functions) | ~70 KB | software CPU |

## Module overview

The library lives in `src/` and is split into small, composable `.dt` files. See [SPEC.md](SPEC.md) for the exact function ID map (`f10..f1024`).

| Area | Modules |
| --- | --- |
| Core & math | `math.dt`, `easing.dt`, `math_ext.dt`, `color.dt`, `color_ext.dt`, `theme.dt`, `theme_ext.dt`, `state.dt` |
| Layout & scrolling | `layout.dt`, `layout_ext.dt`, `layout_kit.dt`, `grid_kit.dt`, `scroll.dt`, `dirty.dt`, `a11y.dt` |
| Drawing & effects | `canvas.dt`, `sdf.dt`, `glass.dt`, `effects.dt`, `shapes_ext.dt`, `anim.dt`, `anim_kit.dt`, `gesture.dt` |
| Typography & icons | `font.dt`, `vector_font.dt`, `vector_digits.dt`, `vector_alpha.dt`, `typography.dt`, `text_layout.dt`, `icons.dt` |
| Base UI & forms | `widgets.dt`, `components.dt`, `forms.dt`, `input_kit.dt`, `dialogs.dt`, `overlays.dt`, `feedback_kit.dt`, `settings.dt` |
| Navigation & system | `nav.dt`, `nav_kit.dt`, `notifications.dt`, `system_kit.dt`, `status_kit.dt`, `security.dt`, `onboarding.dt` |
| Data & charts | `charts.dt`, `charts_pro.dt`, `chart_kit.dt`, `data_viz.dt`, `data_kit.dt`, `table.dt`, `kanban.dt` |
| Domain kits | `media.dt`, `media_kit.dt`, `audio_kit.dt`, `video.dt`, `music_eq.dt`, `camera.dt`, `gallery.dt`, `editor.dt`, `chat.dt`, `social_kit.dt`, `profile_kit.dt`, `calendar.dt`, `calendar_kit.dt`, `commerce.dt`, `commerce_kit.dt`, `finance.dt`, `crypto.dt`, `travel.dt`, `maps.dt`, `map_kit.dt`, `weather.dt`, `fitness.dt`, `smarthome.dt`, `game.dt`, `ai_ui.dt` |

## Upstream Dit improvements

Building DitNative surfaced three compiler limits in [`ditlang/Dit`](https://github.com/ditlang/Dit), which were fixed upstream:

- `1072801`: expanded the function table from 256 to 1024 functions (`f0..f1023`).
- `5ddb365`: replaced the aliased import deduplication table with a dedicated 64-entry `imp_seen_buf`.
- `adac5fb`: expanded the function table from 1024 to 2048 functions (`f0..f2047`).

## How it compares

| | Flutter | React Native | DitNative (`0.18.0-alpha`) |
| --- | --- | --- | --- |
| Language | Dart | JavaScript / TypeScript | Pure [Dit](https://github.com/ditlang/Dit) (`.dt`) |
| Runtime | Dart VM + Skia/Impeller | Hermes/JS + native bridge | None (standalone native binary) |
| Math | Floating-point | Yoga (C++) + native views | Fixed-point integers |
| Checking | Dart analyzer | TypeScript (optional) | Built-in `dit check` (`@i`, `@n` effects) |
| Maturity | Production | Production | Early alpha (software renderer, no window host yet) |

## What's next before 1.0

- Retained widget tree diffing and full dirty-rect partial redraws.
- An interactive event loop and native window host (`kqueue` / macOS window).
- Complete ScrollView, TextInput, Modal, and Navigation Stack widgets wired to real input.
- `dit llvm --lib` C ABI bridges for iOS (Metal), Android (Vulkan/SurfaceView), and WebAssembly (Canvas).

## License

Licensed under either of:

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or https://www.apache.org/licenses/LICENSE-2.0)
- MIT License ([LICENSE-MIT](LICENSE-MIT) or https://opensource.org/licenses/MIT)

at your option (`MIT OR Apache-2.0`).
