# Plugin settings

Configure **BackgroundChanger** under **Settings → Extensions → BackgroundChanger**.

Quick links:

- [Home](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/User-guide)
- [Images manager](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Images-manager)
- [Troubleshooting](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Troubleshooting)

***

## General behavior

Enable management independently for **background**, **cover**, and/or **icon**.

Optional: use the same display settings as the Playnite theme background (`BackgroundImageSameSettings`) so plugin backgrounds follow theme stretch / fade behavior.

<!-- SCREENSHOT: images/plugin-settings-general.png | Plugin settings — enable BG/Cover/Icon and same-settings -->

***

## Selection modes (exclusive)

For background and cover, choose **one** exclusive mode:

| Mode UI (label)                                      | Behavior                                                                 |
| ---------------------------------------------------- | ------------------------------------------------------------------------ |
| Favorite if set, otherwise Playnite default          | Shows the pinned favorite, else Playnite’s default media                 |
| Random once on Playnite start                        | One random pick per game, stable for the session                         |
| Random each time a game is selected                  | New random pick when the selected game changes                           |
| Change automatically on a timer                      | Rotates through the pool on a timer                                      |

Modes do not overlap: enabling one clears the others for that media type.

### Timer shuffle (no-repeat queue)

When the timer mode is active, optionally enable **Shuffled order**:

- Enabled: items are shuffled once and shown without repeats until the pool is exhausted, then reshuffled.
- Disabled: items advance in list order.

<!-- SCREENSHOT: images/plugin-settings-selection-modes.png | Plugin settings — exclusive selection modes and shuffle -->

### Icon limits

Icons support **default / favorite** and **random on Playnite start** only.

- Timer mode is not available for icons (list / overview safety).
- Legacy “timer” / “on select” flags in saved settings are coerced to a safe OnStart mode.

***

## Video options

For background and cover (MP4 after conversion):

- **Delay video start** — wait N seconds before playback begins.
- **Randomize video start point** — on first play of that asset, start at a random position in the clip.

<!-- SCREENSHOT: images/plugin-settings-video-options.png | Plugin settings — video delay and random start point -->

***

## Media conversion (FFmpeg)

Animated imports (APNG, WebP, GIF, WebM) are converted to **MP4** on import and at startup for reliable playback.

1. Point to **FFmpeg** and **ffprobe** binaries (usually in the same folder).
2. Tune default CRF and optional per-format options.
3. Note: H.264 output does **not** preserve alpha / transparency.

Without FFmpeg / ffprobe configured, animated imports will not convert and playback may be limited. Playnite may show a startup notification if paths are missing or outdated.

<!-- SCREENSHOT: images/plugin-settings-media-conversion.png | Plugin settings — FFmpeg, ffprobe, and CRF -->

***

## SteamGridDB

Enter your [SteamGridDB](https://www.steamgriddb.com) API key to browse and download assets from the Images Manager and bulk download.

Invalid keys, permission errors, and rate limits surface clear notifications (401 / 403 / 429).

<!-- SCREENSHOT: images/plugin-settings-steamgriddb.png | Plugin settings — SteamGridDB API key -->

***

## Theme integration toggles

These flags control whether built-in theme controls are shown (theme must also host matching `ContentControl` slots):

| Setting                 | Description                              |
| ----------------------- | ---------------------------------------- |
| `EnableBackgroundImage` | Display the plugin background control    |
| `EnableCoverImage`      | Display the plugin cover control         |
| `EnableIconImage`       | Display the plugin icon control          |

See [Theme controls](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Theme-controls) and [Addition in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Addition-in-a-custom-theme).

<!-- SCREENSHOT: images/plugin-settings-integration.png | Plugin settings — display plugin image toggles -->

***

## Related

- [Home](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/User-guide)
- [Images manager](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Images-manager)
- [Media sources](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Media-sources)
- [Troubleshooting](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Troubleshooting)
