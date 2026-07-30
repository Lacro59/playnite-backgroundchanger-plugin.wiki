# Images manager

Manage backgrounds, covers, and icons for a single game.

Quick links:

- [Home](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/User-guide)
- [Media sources](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Media-sources)
- [Plugin settings](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Plugin-settings)
- [Troubleshooting](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Troubleshooting)

***

## Open the manager

From a game’s context menu (when the matching media type is enabled in settings):

- **Manage background images**
- **Manage cover images**
- **Manage icon images**

<!-- SCREENSHOT: images/images-manager-game-menu.png | Images manager — game menu Manage background/cover/icon -->

***

## Main window

The Images Manager lists plugin assets for the selected media type. You can add, remove, preview, and choose which item is the favorite or Playnite default.

<!-- SCREENSHOT: images/images-manager-main.png | Images manager — main window -->

***

## Favorite vs default

| Concept                 | Behavior                                                                                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Favorite** (`IsFavorite`) | Pinned plugin asset that stays first after Playnite metadata updates. Used by the “Favorite if set, otherwise Playnite default” selection mode.           |
| **Set as default**      | Updates Playnite’s game media (background / cover / icon) to the selected file so non-plugin UI and metadata consumers see it.                              |

Use a favorite when you want rotation / plugin controls to prefer one asset without losing it on metadata refresh.
Use set as default when you want Playnite itself to store that file as the game’s media.

<!-- SCREENSHOT: images/images-manager-favorite-default.png | Images manager — Favorite and Set as default actions -->

***

## Add media

Use the Add actions to import from:

- Local file
- URL
- Google Image search
- Official Steam artwork
- SteamGridDB

Details for each source: [Media sources](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Media-sources).

Animated formats (APNG, WebP, GIF, WebM) require FFmpeg / ffprobe and are converted to MP4 — see [Plugin settings — Media conversion](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Plugin-settings#media-conversion-ffmpeg).

<!-- SCREENSHOT: images/images-manager-add-menu.png | Images manager — Add menu (file, URL, Google, Steam, SteamGridDB) -->

***

## Related

- [Home](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/User-guide)
- [Media sources](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Media-sources)
- [Bulk media download](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Bulk-media-download)
- [Troubleshooting](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Troubleshooting)
