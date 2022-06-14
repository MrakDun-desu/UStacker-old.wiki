## Creating a custom background pack

1. Create a directory named backgroundPacks in your persistent data path. This directory can also be created and opened from in-game customization settings.
2. Think up your own background pack name and create a directory named after it in the backgroundPacks directory.
3. Put your background files in your background pack directory and name them accordingly. These are [currently supported changeable backgrounds](#background-names).
4. Pick your background pack in the game customization settings and wait for it to load.

## Loading a premade background pack

1. Create a directory named backgroundPacks in your persistent data path. This directory can also be created and opened from in-game customization settings.
2. Copy the background pack source directory into the backgroundPacks directory. Be sure to rename the background pack if you have one with the same name already.
3. Pick your background pack in the game customization settings and wait for it to load.

## Background names
Each different scene can have a different background. Background names **are case sensitive**.
| Scene | Background name |
| :----:| :----:|
| Main menu | mainMenu |
| Settings | globalSettings |
| Game settings | gameSettings |
| Custom game | gameCustom |

TODO for dev here: 
1. Make a default background name so players don't have to define each one
2. Make backgrounds also be able to load as directories, so the scene backgrounds can be randomly picked on load.

## Supported background formats

Still backgrounds:
1. .png
2. .jpg

Video backgrounds: 
1. .mp4

(even in video backgrounds with sound, sound will not be played)

Other video formats should be supported by Unity, but .mp4 is the only tested format so far. BlockStacker-desu uses Unity video player to render video backgrounds, so you can look up your options [here](https://docs.unity3d.com/Manual/VideoSources-FileCompatibility.html).