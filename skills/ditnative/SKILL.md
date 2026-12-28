---
name: ditnative
description: Build, check, test, and render pure-Dit cross-platform UI screens with DitNative.
---

# DitNative Skill

Ultra-compact, pure-Dit alternative to Flutter/React Native. All UI modules live in `src/` with zero external runtime dependencies.

## Commands
- `./ditnative list` — list built-in apps and core modules
- `./ditnative check` — type & effect check all 112 `.dt` files
- `./ditnative test` — run 357 deterministic assertions across 20 test suites
- `./ditnative render showcase [out.ppm]` — render Profile, Charts & System Control (`f910..f959`)
- `./ditnative render-all` — render all 20 example screens
- `./ditnative build <app> [out]` — compile standalone native binary (~36 KB)
- `./ditnative bench` — print binary sizes and render timings

## Module ID Ranges
- `src/math.dt` (`f10..f19`), `src/easing.dt` (`f20..f25`), `src/color.dt` (`f30..f38`)
- `src/font.dt` (`f40..f46`), `src/layout.dt` (`f50..f58`), `src/canvas.dt` (`f60..f68`)
- `src/theme.dt` (`f70..f77`), `src/state.dt` (`f80..f87`), `src/widgets.dt` (`f90..f97`)
- `src/glass.dt` (`f100..f108`), `src/sdf.dt` (`f140..f149`, `f160..f162`), `src/vector_font.dt` (`f171..f177`)
- `src/components.dt` (`f180..f189`), `src/gesture.dt` (`f190..f196`), `src/anim.dt` (`f200..f206`)
- `src/overlays.dt` (`f220..f225`), `src/charts.dt` (`f230..f235`), `src/scroll.dt` (`f240..f244`)
- `src/vector_digits.dt` (`f260..f271`), `src/forms.dt` (`f280..f286`), `src/media.dt` (`f290..f294`)
- `src/vector_alpha.dt` (`f310..f312`), `src/calendar.dt` (`f330..f335`), `src/commerce.dt` (`f340..f345`)
- `src/icons.dt` (`f360..f369`), `src/chat.dt` (`f370..f375`), `src/weather.dt` (`f380..f384`)
- `src/a11y.dt` (`f400..f404`), `src/data_viz.dt` (`f410..f415`), `src/nav.dt` (`f420..f424`)
- `src/fitness.dt` (`f440..f444`), `src/kanban.dt` (`f450..f454`), `src/effects.dt` (`f460..f464`)
- `src/table.dt` (`f480..f484`), `src/settings.dt` (`f490..f494`), `src/dialogs.dt` (`f500..f504`)
- `src/maps.dt` (`f520..f524`), `src/notifications.dt` (`f530..f534`), `src/text_layout.dt` (`f540..f544`)
- `src/camera.dt` (`f560..f564`), `src/editor.dt` (`f570..f574`), `src/gallery.dt` (`f580..f584`)
- `src/smarthome.dt` (`f600..f604`), `src/security.dt` (`f610..f614`), `src/onboarding.dt` (`f620..f624`)
- `src/dirty.dt` (`f640..f644`), `src/game.dt` (`f650..f654`), `src/charts_pro.dt` (`f660..f664`)
- `src/travel.dt` (`f680..f684`), `src/crypto.dt` (`f690..f694`), `src/layout_ext.dt` (`f700..f704`)
- `src/ai_ui.dt` (`f720..f724`), `src/music_eq.dt` (`f730..f734`), `src/theme_ext.dt` (`f740..f744`)
- `src/video.dt` (`f760..f764`), `src/finance.dt` (`f770..f774`), `src/typography.dt` (`f780..f784`)
- v16 100-component pack (`f800..f899`): `math_ext`, `color_ext`, `shapes_ext`, `input_kit`, `nav_kit`, `feedback_kit`, `media_kit`, `data_kit`, `social_kit`, `layout_kit`
- v17 50-component pack (`f910..f959`): `anim_kit`, `grid_kit`, `chart_kit`, `profile_kit`, `system_kit`

## Widget Contract
- Pure functions returning packed `0x00RRGGBB` when opaque, `-1` when transparent.
- Max 4 arguments per function; pack `(x, y)` or `(w, h)` as `hi * 4096 + lo`.
