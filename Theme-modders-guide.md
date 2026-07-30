# Theme modders guide

This page is the main entry point for integrating **BackgroundChanger** into custom Playnite themes.

## Start here

1. Add plugin controls with correct `ContentControl` names.
2. Choose which media slots you need (background, cover, icon).
3. Add localization and icon font resources if your theme uses them.
4. Use troubleshooting if controls or bindings are not visible.

## Main pages for modders

- [Addition in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Addition-in-a-custom-theme) — Identifiers, controls, bindings, and examples.
- [Theme controls — background, cover, icon](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Theme-controls) — Compare the three media controls and display toggles.
- [Use localization string in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Use-localization-string-in-a-custom-theme) — Merge localization resources and use plugin keys.
- [Use font in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Use-font-in-a-custom-theme) — Load icon font and use Unicode glyphs.
- [Troubleshooting](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Troubleshooting) — Fix common integration and binding problems.

## Suggested integration sequence

- Enable only the display toggles you need (`EnableBackgroundImage`, `EnableCoverImage`, `EnableIconImage`).
- Validate one control first (usually background).
- Add cover and icon after the baseline works.
- See a full example theme: [playnite-defaultextend-theme](https://github.com/Lacro59/playnite-defaultextend-theme).

<!-- SCREENSHOT: images/theme-modders-guide-integration-overview.png | Theme modders guide — integration overview -->

## Related

- [Home](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/User-guide)
