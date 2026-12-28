# DitNative Specification

`DitNative` is a pure-[Dit](https://github.com/ditlang/Dit), deterministic, ultra-compact cross-platform UI framework — designed as a native, zero-runtime alternative to Flutter and React Native.

## Rendering & Widget Contract

Every widget function evaluates deterministically with pure fixed-point integer math (zero floating-point operations) and returns:

- Packed `0x00RRGGBB` color when opaque at local pixel `(dx, dy)`
- `-1` when transparent / outside widget bounds

Screens compose widgets back-to-front inside `draw_px(x, y, ...)` and stream raw `PPM P6` (`360×640` mobile default) via a single reusable heap scanline buffer (`H#1200`) and direct `s #1` syscalls.

## Module Function ID Map

| Module | ID Range | Purpose |
|---|---|---|
| `src/math.dt` | `f10..f19` | `min`, `max`, `abs`, `clamp`, `lerp`, `dist_sq`, `rem`, `inv_lerp`, `sin_wave`, `cos_wave` |
| `src/easing.dt` | `f20..f25` | `linear`, `in_quad`, `out_quad`, `in_out_quad`, `smoothstep`, `out_cubic` |
| `src/color.dt` | `f30..f38` | `rgb`, `ch_r`, `ch_g`, `ch_b`, `lerp_ch`, `blend_rgb`, `add_rgb`, `scale_rgb`, `mix_rgb` |
| `src/font.dt` | `f40..f46` | 5×5 bitmap font (`A–Z`, `0–9`, `- + . : / ! % ( )`) + `glyph_px`, `text_width` |
| `src/layout.dt` | `f50..f58` | `box_hit`, `hit_test`, `center_in`, `pad_inner`, `flex_item_size`, `flex_item_pos`, `align_pos`, `flex_grow`, `safe_top` |
| `src/canvas.dt` | `f60..f68` | `rect_hit`, `circle_hit`, `rrect_hit`, `rrect_border`, `ring_hit`, `soft_glow`, `pill_hit`, `dot_grid`, `border_box` |
| `src/theme.dt` | `f70..f77` | Semantic dark (`0`) / light (`1`) tokens: `bg`, `surface`, `card`, `border`, `primary`, `accent`, `text`, `muted` |
| `src/state.dt` | `f80..f87` | Heap-backed reactive state store: `get`, `set`, `inc`, `dec`, `toggle`, `add_clamp`, `reset`, `dispatch` |
| `src/widgets.dt` | `f90..f97` | `w_card`, `w_card_mode`, `w_button`, `w_progress`, `w_switch`, `w_badge`, `w_char`, `w_header` |
| `src/glass.dt` | `f100..f108` | iOS glassmorphism: `g_wallpaper`, `g_surface`, `g_tint_card`, `g_pill_btn`, `g_island`, `g_switch`, `g_slider`, `g_dock`, `g_home_bar` |
| `src/sdf.dt` | `f140..f149`, `f160..f162` | Exact integer `isqrt`, 256-level SDF anti-aliased `circle`, `rrect`, `pill`, `ring`, rounded `segment` |
| `src/vector_font.dt` | `f171..f177` | Smooth SF-Rounded-style vector stroke glyphs (`D,I,T,N,A,V,E`, `7`, `-`, `+`) & dock icons (`home`, `grid`, `sliders`) |
| `src/components.dt` | `f180..f189` | Ready-to-use glass UI kit: `gc_avatar`, `gc_checkbox`, `gc_radio`, `gc_chip`, `gc_spinner`, `gc_toast`, `gc_input`, `gc_segmented`, `gc_progress_ring`, `gc_fab` |
| `src/gesture.dt` | `f190..f196` | `g_tap_in`, `g_swipe_dir`, `g_drag_pct`, `g_nav_push`, `g_nav_pop`, `g_nav_peek`, `g_focus_next` |
| `src/anim.dt` | `f200..f206` | `a_progress`, `a_spring`, `a_bounce`, `a_pulse`, `a_tween`, `a_stagger`, `a_shimmer` |
| `examples/kit_app.dt` | `f210..f213`, `f0` | iOS Glassmorphism Component Kit showcase (360×640 PPM P6) |
| `src/overlays.dt` | `f220..f225` | `go_scrim`, `go_bottom_sheet`, `go_alert_dialog`, `go_tooltip`, `go_snackbar`, `go_skeleton` |
| `src/charts.dt` | `f230..f235` | `gch_bar`, `gch_spark_dot`, `gch_stepper`, `gch_rating_orb`, `gch_badge_dot`, `gch_list_row` |
| `src/scroll.dt` | `f240..f244` | `sc_clamp_offset`, `sc_visible_start`, `sc_visible_count`, `sc_scrollbar_y`, `sc_grid_cols` |
| `examples/sheets_app.dt` | `f250..f253`, `f0` | Overlays, bar charts, grouped list rows & Bottom Sheet showcase (360×640 PPM P6) |
| `src/vector_digits.dt` | `f260..f271` | Full SF-Rounded-style vector stroke digits `0..9`, `:`, and `vd_digit` dispatcher |
| `src/forms.dt` | `f280..f286` | `gf_search_bar`, `gf_dropdown`, `gf_textarea`, `gf_password_dot`, `gf_otp_box`, `gf_pagination_dots`, `gf_status_tag` |
| `src/media.dt` | `f290..f294` | `gm_play_btn`, `gm_wave_bar`, `gm_volume_pill`, `gm_album_art`, `gm_mini_player` |
| `examples/media_app.dt` | `f300..f303`, `f0` | Media player, waveform, `9:41` vector clock, search bar, OTP & mini player (360×640 PPM P6) |
| `src/vector_alpha.dt` | `f310..f312` | Remaining smooth SF-Rounded uppercase letters (`B,C,F,G,H,J,K,L,M,O,P,Q,R,S,U,W,X,Y,Z`) completing **A–Z** |
| `src/calendar.dt` | `f330..f335` | `gcal_day_cell`, `gcal_event_dot`, `gcal_range_pill`, `gcal_clock_face`, `gcal_clock_hand`, `gcal_timeline_node` |
| `src/commerce.dt` | `f340..f345` | `gcm_bank_card`, `gcm_price_pill`, `gcm_qty_badge`, `gcm_verified_badge`, `gcm_story_ring`, `gcm_qr_corner` |
| `examples/wallet_app.dt` | `f350..f354`, `f0` | Apple-Card wallet, story rings, verified badge, calendar, analog clock & timeline (360×640 PPM P6) |
| `src/icons.dt` | `f360..f369` | 10 smooth vector icons: `heart`, `star`, `bell`, `check`, `close`, `back`, `search`, `settings`, `lock`, `mail` |
| `src/chat.dt` | `f370..f375` | `gch_msg_sent`, `gch_msg_recv`, `gch_typing_dots`, `gch_online_dot`, `gch_reaction_pill`, `gch_composer` |
| `src/weather.dt` | `f380..f384` | `gw_sun`, `gw_cloud`, `gw_battery`, `gw_signal_bars`, `gw_temp_bar` |
| `examples/social_app.dt` | `f390..f394`, `f0` | Chat bubbles, weather widget, status bar signal/battery, SF-style icons & composer (360×640 PPM P6) |
| `src/a11y.dt` | `f400..f404` | `a11y_luma`, `a11y_contrast_diff`, `a11y_auto_fg`, `a11y_focus_ring`, `a11y_min_tap` |
| `src/data_viz.dt` | `f410..f415` | `dv_donut_ring`, `dv_area_slice`, `dv_gauge_arc`, `dv_heat_cell`, `dv_meter_seg`, `dv_legend_dot` |
| `src/nav.dt` | `f420..f424` | `gn_top_bar`, `gn_tab_pill`, `gn_step_bar`, `gn_sidebar_item`, `gn_kbd_key` |
| `examples/analytics_app.dt` | `f430..f434`, `f0` | Donut chart, gauge, heatmap, area chart, legend, pill tabs, step bars & keycaps (360×640 PPM P6) |
| `src/fitness.dt` | `f440..f444` | `gf_activity_rings`, `gf_ecg_slice`, `gf_metric_pill`, `gf_water_drop`, `gf_sleep_stage` |
| `src/kanban.dt` | `f450..f454` | `gk_task_card`, `gk_priority_dot`, `gk_avatar_stack`, `gk_divider_gap`, `gk_check_pill` |
| `src/effects.dt` | `f460..f464` | `gx_vignette`, `gx_grain`, `gx_specular_spot`, `gx_aurora_blob`, `gx_prism_card` |
| `examples/fitness_app.dt` | `f470..f474`, `f0` | Apple Fitness rings, ECG waveform, sleep stages, task cards, avatar stack & prism card (360×640 PPM P6) |
| `src/table.dt` | `f480..f484` | `gt_table_header`, `gt_table_row`, `gt_progress_cell`, `gt_dot_status`, `gt_sort_arrow` |
| `src/settings.dt` | `f490..f494` | `gs_icon_tile`, `gs_section_card`, `gs_profile_banner`, `gs_slider_knob`, `gs_chevron_right` |
| `src/dialogs.dt` | `f500..f504` | `gd_empty_orb`, `gd_banner_strip`, `gd_action_btn`, `gd_badge_label`, `gd_ring_pulse` |
| `examples/settings_app.dt` | `f510..f514`, `f0` | iOS Settings, colored icon tiles, profile banner, data table & action buttons (360×640 PPM P6) |
| `src/maps.dt` | `f520..f524` | `gmp_map_bg`, `gmp_pin`, `gmp_user_dot`, `gmp_route_dot`, `gmp_compass` |
| `src/notifications.dt` | `f530..f534` | `gn_notif_card`, `gn_app_icon_sm`, `gn_unread_dot`, `gn_stack_peek`, `gn_live_pill` |
| `src/text_layout.dt` | `f540..f544` | `tl_char`, `tl_glyph_adv`, `tl_measure`, `tl_center_x`, `tl_truncate_count` |
| `examples/maps_app.dt` | `f550..f554`, `f0` | Maps, route pins, compass, Live Activity pill & stacked Lockscreen notifications (360×640 PPM P6) |
| `src/camera.dt` | `f560..f564` | `gcm_viewfinder`, `gcm_shutter_btn`, `gcm_zoom_pill`, `gcm_focus_box`, `gcm_level_bar` |
| `src/editor.dt` | `f570..f574` | `ged_window_dots`, `ged_tab_bar`, `ged_line_hl`, `ged_color_swatch`, `ged_hue_slider` |
| `src/gallery.dt` | `f580..f584` | `ggl_photo_tile`, `ggl_select_check`, `ggl_video_badge`, `ggl_scrubber_dot`, `ggl_aspect_card` |
| `examples/studio_app.dt` | `f590..f594`, `f0` | Pro Camera viewfinder, hue slider, swatches, gallery tiles & shutter button (360×640 PPM P6) |
| `src/smarthome.dt` | `f600..f604` | `gsh_tile`, `gsh_thermostat`, `gsh_bulb_orb`, `gsh_power_icon`, `gsh_dimmer_bar` |
| `src/security.dt` | `f610..f614` | `gsec_faceid`, `gsec_shield`, `gsec_fingerprint`, `gsec_strength`, `gsec_key_dot` |
| `src/onboarding.dt` | `f620..f624` | `gob_feature_icon`, `gob_hero_badge`, `gob_step_circle`, `gob_card_glow`, `gob_cta_pill` |
| `examples/home_app.dt` | `f630..f634`, `f0` | Smart Home thermostat, dimmers, HomeKit tiles, FaceID, shield & CTA (360×640 PPM P6) |
| `src/dirty.dt` | `f640..f644` | `dr_intersects`, `dr_in_bbox`, `dr_union_min`, `dr_union_max`, `dr_area_pct` |
| `src/game.dt` | `f650..f654` | `gg_health_bar`, `gg_heart_life`, `gg_dpad`, `gg_coin_orb`, `gg_xp_ring` |
| `src/charts_pro.dt` | `f660..f664` | `gcp_candle`, `gcp_scatter_dot`, `gcp_radar_web`, `gcp_ref_line`, `gcp_bullet_bar` |
| `examples/arcade_app.dt` | `f670..f674`, `f0` | Game HUD, HP bar, hearts, D-Pad, XP ring, candlesticks & radar web (360×640 PPM P6) |
| `src/travel.dt` | `f680..f684` | `gtr_ticket_card`, `gtr_perf_line`, `gtr_barcode`, `gtr_flight_arc`, `gtr_gate_badge` |
| `src/crypto.dt` | `f690..f694` | `gcr_coin_badge`, `gcr_delta_pill`, `gcr_order_bar`, `gcr_portfolio_card`, `gcr_spark_tick` |
| `src/layout_ext.dt` | `f700..f704` | `lx_grid_x`, `lx_grid_y`, `lx_aspect_h`, `lx_gutter`, `lx_col_width` |
| `examples/travel_app.dt` | `f710..f714`, `f0` | Boarding pass, flight arc, barcode, crypto badges, order bars & deltas (360×640 PPM P6) |
| `src/ai_ui.dt` | `f720..f724` | `gai_voice_orb`, `gai_spark_icon`, `gai_prompt_bar`, `gai_thinking_bar`, `gai_suggest_chip` |
| `src/music_eq.dt` | `f730..f734` | `gme_knob`, `gme_vu_bar`, `gme_fader`, `gme_eq_dot`, `gme_bpm_pill` |
| `src/theme_ext.dt` | `f740..f744` | `thx_bg`, `thx_primary`, `thx_secondary`, `thx_surface`, `thx_border` (`Midnight`/`OLED`/`Ocean`/`Sunset`) |
| `examples/ai_app.dt` | `f750..f754`, `f0` | AI Voice Orb, sparkles, thinking bar, chips, prompt bar & pro audio mixer (360×640 PPM P6) |
| `src/video.dt` | `f760..f764` | `gv_timeline`, `gv_live_dot`, `gv_pip_frame`, `gv_ctrl_circle`, `gv_cc_badge` |
| `src/finance.dt` | `f770..f774` | `gfn_receipt_card`, `gfn_progress_goal`, `gfn_split_bar`, `gfn_tx_icon`, `gfn_status_dot` |
| `src/typography.dt` | `f780..f784` | `ty_exclaim`, `ty_percent`, `ty_slash`, `ty_equals`, `ty_period` |
| `examples/video_app.dt` | `f790..f794`, `f0` | Video timeline, PiP, LIVE dot, CC/HD badges & finance receipt card (360×640 PPM P6) |
| `src/math_ext.dt` | `f800..f809` | 10 math/physics helpers (`sign`, `sq`, `cube`, `midpoint`, `wrap_range`, `snap_grid`, `map_range`, `smooth_step`, `chebyshev`, `manhattan`) |
| `src/color_ext.dt` | `f810..f819` | 10 color grading filters (`invert`, `gray`, `warm`, `cool`, `brighten`, `darken`, `sepia`, `contrast`, `posterize`, `tint_white`) |
| `src/shapes_ext.dt` | `f820..f829` | 10 SDF shapes/patterns (`diamond`, `cross`, `capsule_v`, `frame`, `checker`, `stripe_h/v/diag`, `dot_mask`, `ring_soft`) |
| `src/input_kit.dt` | `f830..f839` | 10 form/input controls (`toggle_sm`, `radio_lg`, `check_round`, `slider_h/v`, `range_track`, `num_stepper`, `color_dot`, `tag_close`, `pill_input`) |
| `src/nav_kit.dt` | `f840..f849` | 10 nav chrome widgets (`app_bar`, `bottom_pill`, `tab_dot`, `tab_line`, `drawer_row`, `breadcrumb`, `fab_sm`, `fab_pill`, `page_bar`, `sticky_hdr`) |
| `src/feedback_kit.dt` | `f850..f859` | 10 feedback/loaders (`spinner_dot`, `pulse_ring`, `skel_circ`, `skel_card`, `alert_bar`, `badge_new`, `badge_dot_sm`, `progress_thin`, `status_pill`, `empty_card`) |
| `src/media_kit.dt` | `f860..f869` | 10 media widgets (`eq_bar`, `eq_bar_warn`, `record_dot`, `pause_bars`, `skip_bar`, `mute_orb`, `hd_pill`, `time_pill`, `thumb_ring`, `wave_dot`) |
| `src/data_kit.dt` | `f870..f879` | 10 chart/KPI/table widgets (`hbar`, `vbar`, `kpi_dot`, `trend_up/dn`, `cell_bar`, `rank_badge`, `delta_bar`, `stack_seg`, `grid_cell`) |
| `src/social_kit.dt` | `f880..f889` | 10 social/chat widgets (`avatar_sm/md`, `story_dot`, `online_ring`, `like_pill`, `reply_bar`, `msg_dot`, `typing_bar`, `share_pill`, `mention_tag`) |
| `src/layout_kit.dt` | `f890..f899` | 10 layout helpers (`pad2`, `center_y`, `row_w`, `col_h`, `aspect_w`, `clamp_box`, `inset_pos`, `inset_size`, `margin_x`, `snap_step`) |
| `examples/catalog_app.dt` | `f900..f904`, `f0` | 100-Component Catalog showcase (12 imports, 125 functions, 360×640 PPM P6) |
| `src/anim_kit.dt` | `f910..f919` | 10 motion/easing helpers (`ping_pong`, `saw`, `triangle`, `step_hold`, `delay`, `loop`, `ease_in_cubic`, `ease_out_quart`, `mix_pct`, `blink`) |
| `src/grid_kit.dt` | `f920..f929` | 10 grid/safe-area helpers (`cols_bp`, `span_w`, `cell_x`, `cell_y`, `center_span`, `safe_bottom`, `pad_x`, `pad_y`, `min_card_w`, `max_container`) |
| `src/chart_kit.dt` | `f930..f939` | 10 chart/gauge primitives (`bar_cyan/mint/rose/amber`, `dot_plot`, `ring_sm/md`, `bar_track`, `tick_h/v`) |
| `src/profile_kit.dt` | `f940..f949` | 10 profile widgets (`cover_grad`, `avatar_lg`, `verified_sm`, `pro_pill`, `follow_btn`, `stat_pill`, `bio_line`, `social_dot`, `level_bar`, `crown_orb`) |
| `src/system_kit.dt` | `f950..f959` | 10 system/CC widgets (`notch_sm`, `home_pill_sm`, `wifi_arc`, `bt_dot`, `dnd_moon`, `airdrop_ring`, `flash_orb`, `volume_bar`, `bright_bar`, `lock_dot`) |
| `examples/showcase_app.dt` | `f960..f964`, `f0` | Profile, charts & system quick-toggles showcase (360×640 PPM P6) |
| `examples/hello_app.dt` | `f110..f112`, `f0` | Mobile welcome screen (360×640 PPM P6) |
| `examples/counter_app.dt` | `f120..f122`, `f0` | Stateful counter screen (360×640 PPM P6) |
| `examples/dashboard_app.dt` | `f130..f132`, `f0` | Multi-card dashboard with progress bars & toggles (360×640 PPM P6) |
| `tests/core_test.dt` | `f150`, `f0` | 61 deterministic core assertions |
| `tests/glass_test.dt` | `f150`, `f0` | 14 deterministic SDF, vector glyph & glassmorphism assertions |
| `tests/components_test.dt` | `f150`, `f0` | 21 deterministic gesture, navigation stack & animation assertions |
| `tests/extras_test.dt` | `f150`, `f0` | 13 deterministic scroll, overlay & chart assertions |
| `tests/v3_test.dt` | `f150`, `f0` | 12 deterministic vector digits, forms & media assertions (verifies `f260..f294`) |
| `tests/v4_test.dt` | `f150`, `f0` | 13 deterministic vector alpha, calendar & commerce assertions (verifies `f310..f345`) |
| `tests/v5_test.dt` | `f150`, `f0` | 12 deterministic icons, chat & weather assertions (verifies `f360..f384`) |
| `tests/v6_test.dt` | `f150`, `f0` | 14 deterministic a11y, data_viz & nav assertions (verifies `f400..f424`) |
| `tests/v7_test.dt` | `f150`, `f0` | 11 deterministic fitness, kanban & effects assertions (verifies `f440..f464`) |
| `tests/v8_test.dt` | `f150`, `f0` | 12 deterministic table, settings & dialogs assertions (verifies `f480..f504`) |
| `tests/v9_test.dt` | `f150`, `f0` | 12 deterministic maps, notifications & text_layout assertions (verifies `f520..f544`) |
| `tests/v10_test.dt` | `f150`, `f0` | 12 deterministic camera, editor & gallery assertions (verifies `f560..f584`) |
| `tests/v11_test.dt` | `f150`, `f0` | 12 deterministic smarthome, security & onboarding assertions (verifies `f600..f624`) |
| `tests/v12_test.dt` | `f150`, `f0` | 12 deterministic dirty, game & charts_pro assertions (verifies `f640..f664`) |
| `tests/v13_test.dt` | `f150`, `f0` | 12 deterministic travel, crypto & layout_ext assertions (verifies `f680..f704`) |
| `tests/v14_test.dt` | `f150`, `f0` | 13 deterministic ai_ui, music_eq & theme_ext assertions (verifies `f720..f744`) |
| `tests/v15_test.dt` | `f150`, `f0` | 13 deterministic video, finance & typography assertions (verifies `f760..f784`) |
| `tests/v16_logic_test.dt` | `f150`, `f0` | 33 deterministic assertions (`math_ext`, `color_ext`, `shapes_ext`, `layout_kit`) |
| `tests/v16_ui_test.dt` | `f150`, `f0` | 26 deterministic assertions (60 UI components across 6 kit modules) |
| `tests/v17_test.dt` | `f150`, `f0` | 29 deterministic assertions (`anim_kit`, `grid_kit`, `chart_kit`, `profile_kit`, `system_kit`) |
| `src/audio_kit.dt` | `f970..f979` | 10 SDF audio, podcast & voice-note UI components |
| `src/calendar_kit.dt` | `f980..f989` | 10 SDF scheduling, agenda & calendar UI components |
| `src/commerce_kit.dt` | `f990..f999` | 10 SDF e-commerce, pricing & checkout UI components |
| `src/map_kit.dt` | `f1000..f1009` | 10 SDF map, transit & location UI components |
| `src/status_kit.dt` | `f1010..f1019` | 10 SDF system status, telemetry & health UI components |
| `examples/hub_app.dt` | `f1020..f1024`, `f0` | Audio, calendar, commerce, map & status hub (360×640 PPM P6, uses `f0..f2047`) |
| `tests/v18_test.dt` | `f150`, `f0` | 53 deterministic assertions (`audio_kit`, `calendar_kit`, `commerce_kit`, `map_kit`, `status_kit`) |

## Packing Convention (4-arg ABI)

Because Dit v0.13 functions accept up to 4 arguments:
- Coordinates/sizes are packed as `x * 4096 + y` and `w * 4096 + h` (supports screens up to `4095×4095`).
- Unpack with `hi = v / 4096`, `lo = v - hi * 4096`.

## Multi-Platform Target Path

- **macOS ARM64 (current)**: native binary via `dit build` (~36 KB standalone, renders `PPM P6` directly).
- **Linux / Windows / FreeBSD / Wasm (planned)**: portable LLVM IR via `dit llvm` + `clang -O3`.
- **iOS / Android (planned)**: C ABI library via `dit llvm --lib` presenting the framebuffer to Metal / Vulkan / SurfaceView and forwarding touch/key events into `state_dispatch`.
