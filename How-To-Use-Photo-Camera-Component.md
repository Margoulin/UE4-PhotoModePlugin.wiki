Taking photos :

To take photo with the Photo Camera Component, you have the TakeScreenshot function, that take a resolution width and height. Even if you're in game resolution is 1080p, you can force 4K resolution if you want. During the short screenshot period, the engine will change it's render resolution.

Post Processing : 

Before entering the photo session, you can choose to copy the current camera Post Process Settings (if you are not using the Photo Camera as Main Camera) to keep the same tone.
Then you can toggle different effects directly from the camera such as : 
- Brightness
- Saturation
- Grain
- ChromaticAberration
- Vignetting
- Filters (Color LUT)
- Overlay textures (Frames and logo)

Other :

It's possible to create a PhotoPostProcessSettingsAsset, by right clicking in the Content Browser, Miscellaneous/PhotoPostProcessSettingsAsset. With that, you can edit the selection of filters, logo and frame you propose during a photo session. That asset can be referenced in the Photo Camera Component.