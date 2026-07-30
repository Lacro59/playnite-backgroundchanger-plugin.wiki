# Use localization string in a custom theme

Use this guide to load and preview plugin localization keys in your custom theme.

Quick links:

- [Home](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki)
- [Addition in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Addition-in-a-custom-theme)
- [Troubleshooting](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Troubleshooting)

## Prerequisites

- A custom Playnite theme project.
- Access to plugin `LocSource.xaml` (keys prefixed with `LOCBc`).
- Theme resources configured to merge external dictionaries.

## Setup

1. Locate and copy plugin `LocSource.xaml`.
2. Add or merge it into your theme resources (Blend or XAML dictionaries).
3. Reference localization keys via `DynamicResource`.

<!-- SCREENSHOT: images/theme-locsource-file.png | Use localization — LocSource.xaml in the plugin folder -->

<!-- SCREENSHOT: images/theme-locsource-merged.png | Use localization — LocSource.xaml merged in theme -->

## Example usage

```xml
<TextBlock Text="{DynamicResource LOCBcManageBackground}" Style="{DynamicResource BaseTextBlockStyle}" />
```

<!-- SCREENSHOT: images/theme-localization-label.png | Theme — resolved BackgroundChanger localization label -->

Other useful keys include `LOCBcManageCover`, `LOCBcManageIcon`, `LOCBcBulkDownloadMenu`, and settings labels under the same `LOCBc` prefix.

## Runtime fallback when plugin keys are missing

If the plugin is not installed (or resources are missing), localization keys may resolve to empty text.

Use a string-to-visibility converter to hide empty labels:

```xml
<TextBlock Text="{DynamicResource LOCBcManageBackground}"
           Margin="0,15,0,5"
           Style="{DynamicResource BaseTextBlockStyle}"
           Visibility="{Binding RelativeSource={RelativeSource Self}, Path=Text, Converter={converters:StringNullOrEmptyToVisibilityConverter}}" />
```

## Common errors

| Symptom                                | Likely cause                       | Fix                                                          |
| -------------------------------------- | ---------------------------------- | ------------------------------------------------------------ |
| `DynamicResource LOCBc...` is empty    | `LocSource.xaml` not merged        | Merge `LocSource.xaml` into active runtime dictionaries      |
| Key works in editor but not in Playnite | Resource dictionary scope mismatch | Ensure merge is done in dictionaries loaded by runtime theme |
| Layout shows blank gaps                | Missing fallback visibility handling | Use string-to-visibility converter for labels based on plugin keys |

***

> [!WARNING]
> Localization keys are embedded into the final theme by the Playnite toolbox, but this does not affect performance.

<!-- SCREENSHOT: images/theme-locsource-toolbox.png | Use localization — Playnite toolbox theme packaging -->
