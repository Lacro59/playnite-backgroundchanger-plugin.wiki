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

### ViewItem (supporting the different options in the plugin settings)
```
<ContentControl x:Name="SuccessStory_PluginViewItem" />
```

### Button (supporting the different options in the plugin settings)
```
<ContentControl x:Name="SuccessStory_PluginButton" />
```
![](https://i.imgur.com/mU3mRdH.png) ![](https://i.imgur.com/K0qMIaW.png)

### Graphic datetime unlock achievements (supporting the different options in the plugin settings)
```
<ContentControl x:Name="SuccessStory_PluginChart" />
```
Height is managed in plugin settings but you can defined a `MinHeight` and `MaxHeight`.
![](https://i.imgur.com/Q5OP2KS.png)

### List with all achievements (supporting the different options in the plugin settings)
```
<ContentControl x:Name="SuccessStory_PluginList" />
```
Height is managed in plugin settings but you can defined a `MinHeight` and `MaxHeight`.
![](https://i.imgur.com/QB1w9Bd.png)

### List compact with all achievements (supporting the different options in the plugin settings)
```
<ContentControl x:Name="SuccessStory_PluginCompactList" />
```
Height is managed in plugin settings but you can defined a `MinHeight` and `MaxHeight`.
![](https://i.imgur.com/SNQuXoa.png)

### ProgressBar with your achievement progression (supporting the different options in the plugin settings)
```
<ContentControl x:Name="SuccessStory_PluginProgressBar" />
```
![](https://i.imgur.com/ZiLKNaI.png)

### Compact list with achievements unlocked (supporting the different options in the plugin settings)
```
<ContentControl x:Name="SuccessStory_PluginCompactUnlocked" />
```
Height is managed in plugin settings but you can defined a `MinHeight` and `MaxHeight`.
![](https://i.imgur.com/pNpjr0A.png)

### Compact list with achievements locked (supporting the different options in the plugin settings)
```
<ContentControl x:Name="SuccessStory_PluginCompactLocked" />
```
Height is managed in plugin settings but you can defined a `MinHeight` and `MaxHeight`.
![](https://i.imgur.com/fGn8UZH.png)

### User game stats (supporting the different options in the plugin settings)
```
<ContentControl x:Name="SuccessStory_PluginUserStats" />
```
Height is managed in plugin settings but you can defined a `MinHeight` and `MaxHeight`.  
![](https://i.imgur.com/4Z0HFJP.png)

## Custom elements with plugin data

### Button (example)
```
<Button Name="PART_CustomScButton">
    <ContentControl x:Name="SuccessStory_PluginViewItem" />
</Button>
```