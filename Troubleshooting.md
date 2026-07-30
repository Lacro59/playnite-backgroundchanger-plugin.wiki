# Troubleshooting

This page lists common problems and quick fixes for **BackgroundChanger**.

## Quick navigation

- [Users](#users)
  - [Animated media does not convert or play](#animated-media-does-not-convert-or-play)
  - [Transparency disappeared after conversion](#transparency-disappeared-after-conversion)
  - [SteamGridDB errors (401 / 403 / 429)](#steamgriddb-errors-401--403--429)
  - [Favorite does not stay after metadata update](#favorite-does-not-stay-after-metadata-update)
  - [Timer random order repeats too soon](#timer-random-order-repeats-too-soon)
  - [Video does not start or starts late](#video-does-not-start-or-starts-late)
  - [Icon timer / on-select random unavailable](#icon-timer--on-select-random-unavailable)
  - [Bulk download skips or finds no games](#bulk-download-skips-or-finds-no-games)
- [Theme Modders](#theme-modders)
- [Need more help](#need-more-help)

## Users

### Animated media does not convert or play

#### Symptoms (Animated media)

- WebP / APNG / GIF / WebM import fails or stays static.
- Startup notification about FFmpeg / ffprobe.

#### Likely causes (Animated media)

- FFmpeg or ffprobe path is empty, wrong, or outdated.
- Conversion failed (see `extensions.log`).

#### Fix (Animated media)

1. Set FFmpeg and ffprobe under [Plugin settings — Media conversion](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Plugin-settings#media-conversion-ffmpeg).
2. Restart Playnite after changing paths.
3. Re-import the asset from the [Images manager](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Images-manager).

### Transparency disappeared after conversion

#### Symptoms (Transparency)

- Animated asset with alpha looks opaque after import.

#### Likely causes (Transparency)

- Output is H.264 yuv420p MP4, which does not preserve alpha.

#### Fix (Transparency)

1. Expected behavior for current conversion pipeline.
2. Prefer assets that do not rely on transparency for backgrounds and covers.

### SteamGridDB errors (401 / 403 / 429)

#### Symptoms (SteamGridDB)

- Notifications mentioning Unauthorized, Forbidden, or rate limit.
- Browser or bulk download returns no results.

#### Likely causes (SteamGridDB)

- Missing, invalid, expired, or revoked API key (401).
- Key lacks permissions (403).
- Too many requests (429).

#### Fix (SteamGridDB)

1. Verify the API key in [Plugin settings](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Plugin-settings#steamgriddb).
2. For 429, wait and retry.
3. Check `extensions.log` if a generic error notification appears.

### Favorite does not stay after metadata update

#### Symptoms (Favorite)

- Preferred plugin image is no longer first after a metadata download.

#### Likely causes (Favorite)

- Asset was set as Playnite default only, not marked as plugin favorite.
- Wrong media type manager was used (background vs cover vs icon).

#### Fix (Favorite)

1. Open the [Images manager](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Images-manager) for the correct type.
2. Mark the asset as **Favorite** (distinct from Set as default).
3. Use selection mode “Favorite if set, otherwise Playnite default” if you want that preference in theme controls.

### Timer random order repeats too soon

#### Symptoms (Shuffle)

- With timer + shuffled order, the same image returns before the full pool was shown.

#### Likely causes (Shuffle)

- Shuffled order is disabled (independent random each tick).
- Pool size is 1.

#### Fix (Shuffle)

1. Enable **Shuffled order** under timer mode in [Plugin settings](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Plugin-settings#timer-shuffle-no-repeat-queue).
2. Confirm the game has multiple assets in the manager.

### Video does not start or starts late

#### Symptoms (Video)

- MP4 background/cover stays blank briefly or never plays.
- Playback starts mid-clip unexpectedly.

#### Likely causes (Video)

- Video delay is enabled.
- Random video start point is enabled (first play only).
- Theme control or display toggle is off.

#### Fix (Video)

1. Check delay and random start options in [Plugin settings — Video options](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Plugin-settings#video-options).
2. Confirm `EnableBackgroundImage` / `EnableCoverImage` and theme `ContentControl` names ([Theme controls](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Theme-controls)).

### Icon timer / on-select random unavailable

#### Symptoms (Icon modes)

- Timer or “random on select” cannot be enabled for icons.

#### Likely causes (Icon modes)

- By design: icons only support default/favorite and random on Playnite start.

#### Fix (Icon modes)

1. Use OnStart random or default/favorite for icons.
2. See [Plugin settings — Icon limits](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Plugin-settings#icon-limits).

### Bulk download skips or finds no games

#### Symptoms (Bulk)

- Summary shows many skipped or zero matched games.

#### Likely causes (Bulk)

- Filters exclude the library slice (skip existing / only games without data).
- No source or media type selected.
- SteamGridDB name match below threshold without confirmation.

#### Fix (Bulk)

1. Review options in [Bulk media download](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Bulk-media-download).
2. Temporarily disable “skip existing” to verify the pipeline.
3. Lower fuzzy threshold or allow the match prompt for SteamGridDB.

## Theme Modders

### Nothing appears in my custom theme

#### Symptoms (Nothing appears in custom theme)

- Plugin controls are not visible in game details.
- `ContentControl` slots exist in XAML, but no UI is rendered.

#### Likely causes (Nothing appears in custom theme)

- Related display toggles are disabled in plugin settings.
- `ContentControl` `x:Name` does not match the expected registration name.
- Selected game has no plugin media (`HasData*` false).

#### Fix (Nothing appears in custom theme)

1. Enable `EnableBackgroundImage` / `EnableCoverImage` / `EnableIconImage` as needed.
2. Verify slot names in [Addition in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Addition-in-a-custom-theme#3-ui-controls).
3. Confirm the game has assets in the Images Manager first.

### My custom bindings return empty values

#### Symptoms (Custom bindings return empty values)

- `{PluginSettings Plugin=BackgroundChanger, Path=...}` returns empty or unexpected defaults.
- `HasDataBackground` / `HasDataCover` / `HasDataIcon` stay `false`.

#### Likely causes (Custom bindings return empty values)

- Plugin name is incorrect in binding.
- Selected game has no plugin media for that type.
- Binding path typo (including removed `EnableImageAnimated*` paths).

#### Fix (Custom bindings return empty values)

1. Use `Plugin=BackgroundChanger` exactly.
2. Validate paths against [Addition in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Addition-in-a-custom-theme#2-selected-game-data).
3. Confirm media in the manager UI before debugging the theme.

### Localization keys do not resolve

#### Symptoms (Localization keys do not resolve)

- `DynamicResource LOCBc...` shows blank text.

#### Likely causes (Localization keys do not resolve)

- `LocSource.xaml` is not merged in theme resources.
- Key name mismatch.

#### Fix (Localization keys do not resolve)

1. Merge the plugin `LocSource.xaml` in your theme resources.
2. Check key names in [Use localization string in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Use-localization-string-in-a-custom-theme).
3. For safe UI, apply a string-to-visibility converter for empty text.

### Font icon does not display

#### Symptoms (Font icon does not display)

- Icon appears as a square or missing glyph.

#### Likely causes (Font icon does not display)

- Plugin font file is not copied into theme resources.
- Wrong font family resource used in XAML.

#### Fix (Font icon does not display)

1. Copy the plugin `font.ttf` into the theme `Fonts` folder.
2. Reference the same font resource used by your theme.
3. Validate using [Use font in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Use-font-in-a-custom-theme).

### PluginIconImage missing after theme upgrade

#### Symptoms (PluginIconImage missing)

- Background and cover work; icon slot never shows.

#### Likely causes (PluginIconImage missing)

- Theme XAML never added `BackgroundChanger_PluginIconImage`.
- `EnableIconImage` is off.

#### Fix (PluginIconImage missing)

1. Add the icon `ContentControl` from [Addition in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Addition-in-a-custom-theme#pluginiconimage).
2. Enable the icon display toggle in plugin settings.

## Need more help

- Open an issue: <https://github.com/Lacro59/playnite-backgroundchanger-plugin/issues>
- Include your Playnite version, plugin version, theme name, and screenshots of the failing area.
- Check developer logs at Playnite’s `extensions.log` when asked.
