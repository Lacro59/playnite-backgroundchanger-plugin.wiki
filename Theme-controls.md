# Theme controls — background, cover, icon

Compare the three built-in **BackgroundChanger** media controls and choose which slots to enable.

Quick links:

- [Home](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki)
- [Theme modders guide](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Theme-modders-guide)
- [Addition in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Addition-in-a-custom-theme)
- [Troubleshooting](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Troubleshooting)

***

## Control overview

| Control    | `ContentControl` `x:Name`                 | Display toggle          | Typical slot                 |
| ---------- | ----------------------------------------- | ----------------------- | ---------------------------- |
| Background | `BackgroundChanger_PluginBackgroundImage` | `EnableBackgroundImage` | Game details background      |
| Cover      | `BackgroundChanger_PluginCoverImage`      | `EnableCoverImage`      | Cover / box art              |
| Icon       | `BackgroundChanger_PluginIconImage`       | `EnableIconImage`       | List / details icon          |

All three are registered via `AddCustomElementSupport` with `SourceName` **BackgroundChanger**.

<!-- SCREENSHOT: images/theme-controls-comparison.png | Theme controls — overview of background, cover, and icon slots -->

***

## When to enable each

| Goal                                              | Enable     |
| ------------------------------------------------- | ---------- |
| Replace theme background with plugin rotation / video | Background |
| Replace cover with plugin assets                  | Cover      |
| Replace icon in list / details                    | Icon       |
| Theme has no matching slot                        | Leave the matching toggle off |

Selection modes (random, timer, shuffle) apply in plugin settings per media type. Icons do not support timer / on-select random — see [Plugin settings](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Plugin-settings#icon-limits).

***

## Video and stills

- Animated imports are stored as MP4 after FFmpeg conversion.
- Theme data flags `BackgroundIsVideo` / `CoverIsVideo` indicate whether the current display layer is video (for custom visibility logic).
- Optional video delay and random start point are configured in [Plugin settings](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Plugin-settings#video-options).

***

## Per-control screenshots

### Background

<!-- SCREENSHOT: images/theme-controls-background.png | Theme controls — PluginBackgroundImage in game details -->

### Cover

<!-- SCREENSHOT: images/theme-controls-cover.png | Theme controls — PluginCoverImage -->

### Icon

<!-- SCREENSHOT: images/theme-controls-icon.png | Theme controls — PluginIconImage -->

***

## Related

- [Addition in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Addition-in-a-custom-theme) — XAML snippets and PluginSettings tables
- [Theme modders guide](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Theme-modders-guide)
- [Plugin settings](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Plugin-settings)
- [Troubleshooting](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Troubleshooting)
