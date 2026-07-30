# Addition in a custom theme

For general instructions on how to integrate plugins into Playnite custom themes, refer to the official documentation:

- [Playnite Theme Extension Integration Guide](https://api.playnite.link/docs/tutorials/themes/extensionIntegration.html)

You can see a full example with [playnite-defaultextend-theme](https://github.com/Lacro59/playnite-defaultextend-theme).

Quick links:

- [Home](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki)
- [Theme controls — background, cover, icon](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Theme-controls)
- [Troubleshooting](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Troubleshooting)

***

## Specific Plugin Resources

To integrate **BackgroundChanger** into your theme, you will need the following identifiers:

- **Plugin ID**: `3afdd02b-db6c-4b60-8faa-2971d6dfad2a` (used with `{PluginStatus}`)
- **SourceName**: `BackgroundChanger` (used with `{PluginSettings}`)

### Integration sanity checklist

Before troubleshooting deeper, verify these basics:

- `Plugin=BackgroundChanger` is used exactly in bindings.
- `ContentControl x:Name` matches one of the registered names exactly.
- The matching `EnableBackgroundImage` / `EnableCoverImage` / `EnableIconImage` setting is enabled.
- Test on a game that actually has plugin media for that type.

***

### 1. Plugin Settings

These properties are accessible through:

```text
{PluginSettings Plugin=BackgroundChanger, Path=SettingName}
```

| Setting Property          | Type | Default | Description                                           |
| ------------------------- | ---- | ------- | ----------------------------------------------------- |
| `EnableBackgroundImage`   | bool | false   | Displays or hides the plugin background image control |
| `EnableCoverImage`        | bool | false   | Displays or hides the plugin cover image control      |
| `EnableIconImage`         | bool | false   | Displays or hides the plugin icon image control       |

> Animated playback no longer uses separate `EnableImageAnimated*` theme flags. Animated assets are converted to MP4 via FFmpeg (see [Plugin settings — Media conversion](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Plugin-settings#media-conversion-ffmpeg)).

***

### 2. Selected Game Data

These properties correspond to the currently selected game:

```text
{PluginSettings Plugin=BackgroundChanger, Path=Property}
```

| Data Property       | Type | Description                                              |
| ------------------- | ---- | -------------------------------------------------------- |
| `HasDataBackground` | bool | Selected game has at least one plugin background asset   |
| `HasDataCover`      | bool | Selected game has at least one plugin cover asset        |
| `HasDataIcon`       | bool | Selected game has at least one plugin icon asset         |
| `BackgroundIsVideo` | bool | Current background display layer is video (MP4)          |
| `CoverIsVideo`      | bool | Current cover display layer is video (MP4)               |

***

### 3. UI Controls

Insert a `ContentControl` with one of the registration names below. Enable the matching display toggle (see [Plugin Settings](#1-plugin-settings)).

For a comparison of slots, see [Theme controls — background, cover, icon](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Theme-controls).

| Control    | `ContentControl` `x:Name`                   | Setting toggle          |
| ---------- | ------------------------------------------- | ----------------------- |
| Background | `BackgroundChanger_PluginBackgroundImage`   | `EnableBackgroundImage` |
| Cover      | `BackgroundChanger_PluginCoverImage`        | `EnableCoverImage`      |
| Icon       | `BackgroundChanger_PluginIconImage`         | `EnableIconImage`       |

#### Visibility helpers

Presence of the plugin:

```xml
<StackPanel Visibility="{PluginStatus Plugin=3afdd02b-db6c-4b60-8faa-2971d6dfad2a, Status=Installed}">
</StackPanel>
```

Collapse theme native media when the plugin control is visible (example pattern):

```xml
<StackPanel Visibility="{Binding ElementName=BackgroundChanger_PluginBackgroundImage, Path=Visibility}">
</StackPanel>
```

#### `PluginBackgroundImage`

```xml
<ContentControl x:Name="BackgroundChanger_PluginBackgroundImage"
                HorizontalAlignment="Center"
                VerticalAlignment="Top" />
```

<!-- SCREENSHOT: images/addition-plugin-background.png | Addition — PluginBackgroundImage ContentControl in theme -->

Example: hide native `FadeImage` while the plugin background is shown:

```xml
<StackPanel Tag="{PluginSettings Plugin=BackgroundChanger, Path=HasDataBackground}">
  <StackPanel.Style>
    <Style TargetType="{x:Type StackPanel}">
      <Setter Property="Visibility" Value="Visible" />
      <Style.Triggers>
        <DataTrigger Binding="{Binding ElementName=BackgroundChanger_PluginBackgroundImage, Path=Visibility}" Value="Visible">
          <Setter Property="Visibility" Value="Collapsed" />
        </DataTrigger>
      </Style.Triggers>
    </Style>
  </StackPanel.Style>

  <FadeImage x:Name="PART_ImageBackground" Stretch="Uniform"
             HorizontalAlignment="Center" VerticalAlignment="Top" />
</StackPanel>

<ContentControl x:Name="BackgroundChanger_PluginBackgroundImage"
                HorizontalAlignment="Center" VerticalAlignment="Top" />
```

#### `PluginCoverImage`

```xml
<ContentControl x:Name="BackgroundChanger_PluginCoverImage"
                DockPanel.Dock="Right"
                VerticalAlignment="Bottom"
                Height="{Settings GameDetailsCoverHeight}" />
```

<!-- SCREENSHOT: images/addition-plugin-cover.png | Addition — PluginCoverImage ContentControl in theme -->

Example: hide native cover while the plugin cover is shown:

```xml
<StackPanel DockPanel.Dock="Right" VerticalAlignment="Bottom"
            Tag="{PluginSettings Plugin=BackgroundChanger, Path=HasDataCover}">
  <StackPanel.Style>
    <Style TargetType="{x:Type StackPanel}">
      <Setter Property="Visibility" Value="Visible" />
      <Style.Triggers>
        <DataTrigger Binding="{Binding ElementName=BackgroundChanger_PluginCoverImage, Path=Visibility}" Value="Visible">
          <Setter Property="Visibility" Value="Collapsed" />
        </DataTrigger>
      </Style.Triggers>
    </Style>
  </StackPanel.Style>

  <Image Name="PART_ImageCover" VerticalAlignment="Bottom"
         Height="{Settings GameDetailsCoverHeight}"
         StretchDirection="Both" Stretch="Uniform"
         RenderOptions.BitmapScalingMode="Fant" />
</StackPanel>

<ContentControl x:Name="BackgroundChanger_PluginCoverImage"
                DockPanel.Dock="Right" VerticalAlignment="Bottom"
                Height="{Settings GameDetailsCoverHeight}" />
```

#### `PluginIconImage`

```xml
<ContentControl x:Name="BackgroundChanger_PluginIconImage" />
```

<!-- SCREENSHOT: images/addition-plugin-icon.png | Addition — PluginIconImage ContentControl in theme -->

Use `HasDataIcon` the same way as `HasDataBackground` / `HasDataCover` when you need to hide native icon elements.

***

## Related

- [Theme controls — background, cover, icon](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Theme-controls)
- [Theme modders guide](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Theme-modders-guide)
- [Use localization string in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Use-localization-string-in-a-custom-theme)
- [Use font in a custom theme](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Use-font-in-a-custom-theme)
- [Troubleshooting](https://github.com/Lacro59/playnite-backgroundchanger-plugin/wiki/Troubleshooting)
