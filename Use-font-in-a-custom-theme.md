# Use font in a custom theme

Use this guide to load and preview the plugin icon font in your custom theme.

Quick links:

- [Home](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki)
- [Addition in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Addition-in-a-custom-theme)
- [Troubleshooting](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Troubleshooting)

## Prerequisites

- A custom Playnite theme project.
- Access to the plugin install folder to copy `font.ttf` (shipped under plugin `Resources`).
- A font resource key already used by your theme (for example `CommonFont`).

## Setup

1. Locate and copy `font.ttf` from the plugin folder.
2. Paste it into your theme `Fonts` folder.
3. Register or merge the font resource in your theme (Blend or XAML resource dictionary).

<!-- SCREENSHOT: images/theme-font-copy-to-theme.png | Use font — copy font.ttf into theme Fonts folder -->

<!-- SCREENSHOT: images/theme-font-blend-resource.png | Use font — register font resource in Blend -->

## Find Unicode icon codes

To inspect `font.ttf` and find icon Unicode values, you can use [FontDrop](https://fontdrop.info/).

<!-- SCREENSHOT: images/fontdrop-unicode-code.png | FontDrop — Unicode icon code -->

## Example usage

Once the resource is available, use it with `DynamicResource` and an explicit Unicode code.

**BackgroundChanger** registers an open-folder style glyph as **`U+EC5B`** (`&#xEC5B;`) via shared icon resources:

```xml
<TextBlock Text="&#xEC5B;" FontFamily="{DynamicResource CommonFont}" />
```

<!-- SCREENSHOT: images/theme-icon-font-rendered.png | Theme — rendered plugin icon font -->

## Runtime fallback

If the font resource is missing at runtime, avoid relying on icon-only UI for critical actions:

- Pair icon with a text label where possible.
- Keep buttons readable even if the icon glyph does not render.

## Common errors

| Symptom                                 | Likely cause                                  | Fix                                                   |
| --------------------------------------- | --------------------------------------------- | ----------------------------------------------------- |
| Square/missing glyph                    | `font.ttf` not copied in theme resources      | Copy `font.ttf` into `Fonts`, then reload theme       |
| Glyph renders in editor but not runtime | Wrong font resource key in runtime dictionary | Reuse the same resource key loaded by the final theme |
| Icon not visible on specific theme      | Foreground/color merge issue                  | Set explicit `Foreground` and verify style inheritance |
