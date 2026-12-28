# DitNative

An ultra-compact, deterministic cross-platform UI framework written **purely in [Dit](https://github.com/ditlang/Dit)** — designed as a zero-runtime alternative to **Flutter** and **React Native**.

Instead of shipping a Dart VM/Skia engine or a JS runtime + native bridge, **DitNative** compiles your UI tree, theme, layout engine, state store, and software rasterizer straight into a standalone native binary (**~36 KB**) with pure fixed-point integer math and zero external runtime dependencies.

## Rendered Pure-Dit Mobile Screens (360×640)

Every pixel below was rendered directly by a standalone pure-Dit binary (`./ditnative render-all`):

| Hello | Counter | Dashboard | Kit | Sheets | Media |
| :---: | :---: | :---: | :---: | :---: | :---: |
| ![Hello](docs/hello.png) | ![Counter](docs/counter.png) | ![Dashboard](docs/dashboard.png) | ![Kit](docs/kit.png) | ![Sheets](docs/sheets.png) | ![Media](docs/media.png) |

| Wallet | Social | Analytics | Fitness | Settings |
| :---: | :---: | :---: | :---: | :---: |
| ![Wallet](docs/wallet.png) | ![Social](docs/social.png) | ![Analytics](docs/analytics.png) | ![Fitness](docs/fitness.png) | ![Settings](docs/settings.png) |

| Maps | Studio | Home | Arcade | Travel | AI | Video | Catalog | Showcase |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ![Maps](docs/maps.png) | ![Studio](docs/studio.png) | ![Home](docs/home.png) | ![Arcade](docs/arcade.png) | ![Travel](docs/travel.png) | ![AI](docs/ai.png) | ![Video](docs/video.png) | ![Catalog](docs/catalog.png) | ![Showcase](docs/showcase.png) |

| App | Binary Size | Output | Render Time (M-series) |
| --- | :---: | :---: | :---: |
| `examples/hello_app.dt` | ~36 KB | 360×640 `PPM P6` | ~1.05 s |
| `examples/counter_app.dt` | ~36 KB | 360×640 `PPM P6` | ~1.17 s |
| `examples/dashboard_app.dt` | ~36 KB | 360×640 `PPM P6` | ~1.66 s |

## Architecture

- **`src/math.dt` & `src/easing.dt`**: deterministic fixed-point math (`0..1000` normalized time, integer `sin_wave`/`cos_wave`, zero floats) and easing curves.
- **`src/color.dt` & `src/theme.dt`**: packed `0x00RRGGBB` color blending, additive glow, and semantic Dark/Light design tokens.
- **`src/font.dt`**: built-in 5×5 bitmap font (`A–Z`, `0–9`, punctuation) with integer scaling and `text_width` measurement.
- **`src/layout.dt`**: fixed-point box model, hit-testing (`hit_test`), centering, padding, equal/weighted flex layout, alignment, and safe-area insets.
- **`src/canvas.dt`**: 2D primitives (`rect`, adaptive `rrect`, `circle`, `ring`, `soft_glow`, `pill`, `dot_grid`, `border_box`).
- **`src/state.dt`**: heap-backed reactive state store (`state_get`, `state_set`, `state_inc`, `state_dec`, `state_toggle`, `state_dispatch`).
- **`src/widgets.dt`**: reusable pure-Dit UI widgets (`w_card`, `w_button`, `w_progress`, `w_switch`, `w_badge`, `w_char`, `w_header`).
- **`src/glass.dt`**: iOS-style glassmorphism engine — aurora mesh wallpaper backdrop, frosted translucent surfaces with soft ambient drop shadows and specular rim bevels, glossy pill buttons with continuous vertical sheen, Dynamic Island capsule, frosted pill switches, glowing glass sliders, floating glass dock, and Home Indicator.
- **`src/sdf.dt` & `src/vector_font.dt`**: true 256-level SDF anti-aliasing (exact integer `isqrt`, smooth rounded corners/circles/rings/capsules, zero jagged edges) and SF-Rounded-style vector stroke glyphs + dock icons (Home, Grid, Sliders) — zero blocky pixel text.
- **`src/components.dt`**: ready-to-use SDF iOS glassmorphism UI kit — `gc_avatar`, `gc_checkbox`, `gc_radio`, `gc_chip`, `gc_spinner`, `gc_toast`, `gc_input` (with focus glow), `gc_segmented`, `gc_progress_ring`, and `gc_fab`.
- **`src/gesture.dt` & `src/anim.dt`**: tap hit-testing, swipe direction detection, slider drag mapping, navigation stack (`push`/`pop`/`peek`), focus traversal, damped iOS spring/bounce curves, timeline progress, stagger, pulse, and skeleton shimmer.
- **`src/overlays.dt`, `src/charts.dt` & `src/scroll.dt`**: backdrop scrim, iOS Bottom Sheet with grabber pill, alert modal dialog, tooltip, semantic status snackbar (`info`/`success`/`warning`/`danger`), skeleton shimmer bar, rounded vertical bar chart, sparkline dot, `- | +` stepper, rating orb, notification badge dot, grouped list row with chevron, virtualized scroll math, scrollbar thumb, and responsive grid breakpoints.
- **`src/vector_digits.dt`, `src/forms.dt` & `src/media.dt`**: full SF-Rounded-style vector stroke digits `0–9` + `:` (powered by expanded **`f0..f1023`** support contributed directly to [`ditlang/Dit`](https://github.com/ditlang/Dit)), pill search bar with focus glow, dropdown select, multi-line textarea, password dots, OTP/PIN boxes, pagination dots, semantic status tags, glossy Play/Pause button, audio waveform bars, volume capsule, album art tile, and floating mini player.
- **`src/vector_alpha.dt`, `src/calendar.dt` & `src/commerce.dt`**: completes the full **A–Z** smooth SF-Rounded vector font, plus calendar day cells (`normal`/`today`/`selected`/`muted`), event dots, date-range pill, analog glass clock face & hands, vertical timeline nodes, iridescent Apple-Card-style bank card (with EMV chip & contactless arcs), pricing pill, cart badge, verified badge, gradient story rings, and QR finder pattern.
- **`src/icons.dt`, `src/chat.dt` & `src/weather.dt`**: 10 SF-Symbols-style smooth anti-aliased vector icons (`heart`, `star`, `bell`, `check`, `close`, `back`, `search`, `settings`, `lock`, `mail`), outgoing/incoming glass chat bubbles, animated typing dots, presence dot (`online`/`away`/`busy`/`offline`), reaction pill, floating message composer bar, glowing sun orb, frosted cloud, dynamic battery indicator, cellular signal bars, and weather temperature gradient capsule.
- **`src/a11y.dt`, `src/data_viz.dt` & `src/nav.dt`**: accessibility luminance & auto-contrast foreground picker (`a11y_luma`, `a11y_auto_fg`, `a11y_focus_ring`, `a11y_min_tap`), donut ring chart, translucent area chart with glowing crest, semicircular gauge arc, GitHub-style heatmap tiles, segmented meter blocks, legend orbs, translucent nav top bar, pill tabs, step progress bars, sidebar nav items, and 3D frosted keyboard keycaps.
- **`src/fitness.dt`, `src/kanban.dt` & `src/effects.dt`**: triple concentric Apple Fitness rings (Move/Exercise/Stand), glowing ECG heartbeat crest, health metric pills, hydration water droplet, sleep stage bars, priority-striped task cards, overlapping team avatar stack, radial vignette, deterministic film grain, specular light spots, composable aurora blobs, and iridescent Liquid-Glass prismatic rim cards.
- **`src/table.dt`, `src/settings.dt` & `src/dialogs.dt`**: frosted data table headers, zebra-striped rows, inline progress cells, status dots, sort arrows, iOS Settings colored rounded icon tiles, grouped section cards, profile header banner, glossy slider thumb, disclosure chevron `>`, empty-state orb, announcement banner strip, semantic action buttons (`primary`/`destructive`/`secondary`), badge labels, and expanding radar pulse rings.
- **`src/maps.dt`, `src/notifications.dt` & `src/text_layout.dt`**: dark-mode street grid map backdrop, glowing teardrop location pins, blue current-location dot with accuracy halo, route waypoints, frosted compass badge (red-north/white-south needle), stacked Lockscreen notification cards with mini app icons & unread dot, Dynamic Island Live Activity pills, and unified A–Z vector text measurement/centering (`tl_char`, `tl_measure`, `tl_center_x`).
- **`src/camera.dt`, `src/editor.dt` & `src/gallery.dt`**: iOS Camera rule-of-thirds viewfinder, circular shutter button (`photo`/`video`/`stop`), zoom selector pills, amber tap-to-focus reticle, horizon level bar, macOS traffic-light window dots, IDE tab bar, active code line highlight, rounded color swatches, rainbow hue spectrum slider, gradient photo tiles, multi-select check overlay, video play badge, and timeline scrubber dot.
- **`src/smarthome.dt`, `src/security.dt` & `src/onboarding.dt`**: Apple HomeKit accessory tiles (`ON` warm glow / `OFF` frosted), smart thermostat dial (cool cyan→warm coral), smart bulb orb with halo, rounded power symbol, vertical Control Center dimmer capsule, FaceID corner-bracket reticle, security shield badge, biometric fingerprint rings, 4-segment password strength meter, passkey dots, feature icon tiles, onboarding step circles, and gradient CTA pill.
- **`src/dirty.dt`, `src/game.dt` & `src/charts_pro.dt`**: dirty-rect partial redraw & early bbox culling (`dr_intersects`, `dr_in_bbox`, `dr_union_min`, `dr_union_max`, `dr_area_pct`), game HP bar (emerald/amber/coral), life hearts, translucent glass virtual D-Pad, gleaming gold coin orb, XP progress ring, financial candlesticks with wicks, scatter/bubble dots, concentric radar web, dashed reference line, and bullet KPI bar.
- **`src/travel.dt`, `src/crypto.dt` & `src/layout_ext.dt`**: frosted digital boarding pass card with side perforation notches, dashed tear line, deterministic barcode strip, curved flight progress arc, gate status badges, circular crypto token badges (`BTC`/`ETH`/`SOL`/`USDT`), delta `%` pills, order-book depth fill bars, portfolio balance card, sparkline ticks, and responsive grid/aspect-ratio/gutter helpers.
- **`src/ai_ui.dt`, `src/music_eq.dt` & `src/theme_ext.dt`**: iridescent Siri/AI voice orb with outer halo, 4-point sparkle badge, glowing AI prompt input bar, shimmering thinking pill, suggested-prompt chips, circular mixer rotary knobs, stereo VU meter columns (emerald→amber→coral), vertical faders, parametric EQ nodes, BPM pill, and 4 extended theme presets (`Midnight`, `OLED`, `Ocean`, `Sunset`).
- **`src/video.dt`, `src/finance.dt` & `src/typography.dt`**: video scrubber timeline with buffered/played bars, glowing `LIVE` coral dot, Picture-in-Picture (PiP) frame, circular player control buttons, `CC`/`HD` badges, frosted receipt/invoice card with gradient top border, savings goal bar with milestone tick, expense split bar, transaction category icon tiles, payment status dots, and smooth vector punctuation (`!`, `%`, `/`, `=`, `.`).
- **v16 — 100 New Features & Components (`f800..f899`, 10 modules × 10 functions)**: `math_ext.dt` (10 physics/math helpers), `color_ext.dt` (10 color grading filters), `shapes_ext.dt` (10 SDF shapes/patterns), `input_kit.dt` (10 form controls), `nav_kit.dt` (10 nav chrome items), `feedback_kit.dt` (10 loaders/alerts/badges), `media_kit.dt` (10 audio/video widgets), `data_kit.dt` (10 KPI/leaderboard/chart widgets), `social_kit.dt` (10 social/chat widgets), and `layout_kit.dt` (10 responsive layout helpers). Powered by our upstream fix in [`ditlang/Dit`](https://github.com/ditlang/Dit) (`5ddb365`: dedicated 64-entry `imp_seen_buf`).
- **v17 — 50 New Features & Components (`f910..f959`, 5 modules × 10 functions)**: `anim_kit.dt` (10 wave/easing/loop helpers), `grid_kit.dt` (10 responsive grid/span/safe-area helpers), `chart_kit.dt` (10 colored bars, KPI rings, plot dots & axis ticks), `profile_kit.dt` (10 profile covers, avatars, badges & follow controls), and `system_kit.dt` (10 Control Center quick-toggle orbs, Wi-Fi/AirDrop rings & volume/brightness bars).

## DitNative vs Flutter vs React Native

| | Flutter | React Native | DitNative |
| --- | --- | --- | --- |
| Authoring language | Dart | JavaScript / TypeScript | Pure [Dit](https://github.com/ditlang/Dit) (`.dt`) |
| Runtime | Dart VM + Skia/Impeller | Hermes/JS + native bridge | None — standalone native binary (**~36 KB**) |
| Layout & paint math | Floating-point | Yoga (C++) + native views | Fixed-point integers (bit-exact) |
| Type & effect checking | Dart analyzer | TypeScript (optional) | Built-in `dit check` (`@i`, `@n` effects) |
| Current status | Production | Production | Early alpha (core UI engine + software renderer) |

## Quickstart

Requires the [Dit](https://github.com/ditlang/Dit) compiler (`dit` on `PATH`, at `../Dit/dit`, or via `DIT=/path/to/dit`).

```sh
./ditnative list                          # List built-in apps and core modules
./ditnative check                         # Type & effect check all 112 .dt files
./ditnative test                          # Run 357/357 deterministic assertions across 20 suites
./ditnative render hello build/hello.ppm  # Render 360×640 PPM P6 screen
./ditnative render-all                    # Render all 20 example screens
./ditnative build counter build/counter   # Compile standalone native binary (~36 KB)
./ditnative bench                         # Print binary sizes and render timings
```

## Roadmap

- [x] Core fixed-point math, easing, color, font, layout, canvas, theme, state, and widgets in pure Dit
- [x] 3 example mobile screens (`hello`, `counter`, `dashboard`) rendering `PPM P6`
- [x] iOS glassmorphism UI revamp (`src/glass.dt`: aurora backdrop, frosted specular cards, Dynamic Island, floating dock)
- [x] True 256-level SDF anti-aliasing & smooth rounded vector glyphs/icons (`src/sdf.dt`, `src/vector_font.dt`)
- [x] Ready-to-use component kit (`src/components.dt`: avatar, checkbox, radio, chip, spinner, toast, input, segmented, progress ring, FAB)
- [x] Gesture, navigation stack & animation modules (`src/gesture.dt`, `src/anim.dt`)
- [x] Overlays, bottom sheets, snackbars, skeleton shimmer, bar charts, list rows & scroll/grid helpers (`src/overlays.dt`, `src/charts.dt`, `src/scroll.dt`)
- [x] Expanded `ditlang/Dit` compiler from 256 to **1024 functions (`f0..f1023`)** (`1072801`)
- [x] Full vector digits `0–9` + `:`, forms/auth kit & media player kit (`src/vector_digits.dt`, `src/forms.dt`, `src/media.dt`)
- [x] Full **A–Z** smooth vector font, Calendar/Clock/Timeline kit & Fintech/Wallet kit (`src/vector_alpha.dt`, `src/calendar.dt`, `src/commerce.dt`)
- [x] SF-Symbols-style icons, Chat/Messaging kit & Weather/System widgets (`src/icons.dt`, `src/chat.dt`, `src/weather.dt`)
- [x] Accessibility (`a11y.dt`), advanced data viz (`data_viz.dt`) & app chrome/keycaps (`nav.dt`)
- [x] Apple Fitness rings, ECG, sleep stages (`fitness.dt`), task cards/avatar stack (`kanban.dt`) & Liquid-Glass prism effects (`effects.dt`)
- [x] Data table (`table.dt`), iOS Settings tiles/banners (`settings.dt`) & semantic dialogs/buttons (`dialogs.dt`)
- [x] Maps/Compass (`maps.dt`), Lockscreen notifications/Live Activity (`notifications.dt`) & unified A–Z text layout (`text_layout.dt`)
- [x] Pro Camera (`camera.dt`), Studio Editor/Hue Slider (`editor.dt`) & Photo Gallery (`gallery.dt`)
- [x] Smart Home (`smarthome.dt`), Security/FaceID (`security.dt`) & Onboarding (`onboarding.dt`)
- [x] Dirty-rect partial redraw helpers (`dirty.dt`), Game HUD (`game.dt`) & Financial candlesticks/radar (`charts_pro.dt`)
- [x] Digital Boarding Pass (`travel.dt`), Crypto Portfolio (`crypto.dt`) & Responsive Grid (`layout_ext.dt`)
- [x] AI Assistant/Voice Orb (`ai_ui.dt`), Pro Audio Mixer (`music_eq.dt`) & Extended Themes (`theme_ext.dt`)
- [x] Video Player (`video.dt`), Finance Receipts (`finance.dt`) & Vector Punctuation (`typography.dt`)
- [x] Fixed `ditlang/Dit` import deduplication (`5ddb365`: dedicated 64-entry `imp_seen_buf`)
- [x] **100 new features & components** (`f800..f899` across 10 kit modules + `catalog_app.dt`)
- [x] **50 new features & components** (`f910..f959` across 5 kit modules + `showcase_app.dt`)
- [x] **357/357** deterministic unit assertions across **20 suites**
- [ ] Retained widget tree diffing & dirty-rect partial redraws
- [ ] Interactive terminal/window event loop (`kqueue` / native macOS window host)
- [ ] ScrollView, TextInput, Modal, and Navigation Stack widgets
- [ ] `dit llvm --lib` C ABI bridges for iOS (Metal), Android (Vulkan/SurfaceView), and WebAssembly (Canvas)

## License

MIT — see [LICENSE](LICENSE).
