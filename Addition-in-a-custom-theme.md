You can see a example with [https://github.com/Lacro59/playnite-defaultextend-theme](https://github.com/Lacro59/playnite-defaultextend-theme).

# Differents resources disponible with _[PluginSettings](https://playnite.link/docs/playnite9/tutorials/extensions/customUiIntegration.html#plugin-settings)_

The _SourceName_ for the plugin is **BackgroundChanger**

### Plugin settings

| CustomOption                          | Type      | Default       | Description                                                           |
| ------------------------------------- | --------- | ------------- | --------------------------------------------------------------------- |
| EnableBackgroundImage                 | bool      | false         | Parameters to display or not the plugin background image.             | 
| EnableImageAnimatedBackground         | bool      | false         | Indicates if background image animation is enabled.                   | 
| EnableCoverImage                      | bool      | false         | Parameters to display or not the plugin cover image.                  | 
| EnableImageAnimatedCover              | bool      | false         | Indicates if cover image animation is enabled.                        | 

### Plugin data for game selected

| CustomOption                   | Type                   | Default       | Description                                                 |
| ------------------------------ | ---------------------- | ------------- | ----------------------------------------------------------- |
| HasDataBackground              | bool                   | false         | Indicates if the game has background images.                | 
| HasDataCover                   | bool                   | false         | Indicates if the game has cover images                      | 

# Integration of plugin elements with [ContentControl](https://playnite.link/docs/playnite9/tutorials/extensions/customUiIntegration.html#theme-integration)

## Visibility 

### Visibility according to the presence of the plugin

```
<StackPanel Visibility="{PluginStatus Plugin=<PluginId>, Status=Installed}">
</StackPanel>
```

### Visibility depending the element visibility parameter in plugin settings

If the item is not enabled in the plugin settings, it is collapsed.

### Visibility according to the visibility of the element

```
<StackPanel Visibility="{Binding ElementName=<SourceName>_<ElementName>, Path=Visibility}">
</StackPanel>
```

## Plugin elements

