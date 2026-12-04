# Stillmotion

Turn a photo or illustration into a looping live wallpaper. Stillmotion animates a selected subject while the surrounding image stays still. Everything runs locally in a browser with WebGL 2.

## Run the editor

1. Download [Stillmotion.html](./Stillmotion.html) using GitHub’s **Download raw file** button. Open the file in Edge or Chrome with graphics acceleration enabled.
2. Click **Open image** and choose a PNG, JPEG, or WebP. Review the green selection. Drag **Frame** around the centerpiece or paint with **Add** and **Erase** to refine it.
3. Turn off **Show selection**, choose **Sway**, **Breathe**, or **Ripple**, and adjust the intensity and loop duration.
4. Choose **Download for Lively** and drag the ZIP into [Lively Wallpaper](https://www.rocksdanister.com/lively/) on Windows. **Save standalone HTML** exports a wallpaper you can play directly in a browser.

Try the [Dahlia sample wallpaper](./examples/Dahlia-Lively.zip) to preview the effect in Lively.

## Image quality

The exported player embeds the original image bytes and samples them at playback. Movement tapers off at the edge of the selection. Optional bicubic interpolation smooths enlargement on larger displays. The entire editor, including its JavaScript and shaders, is in `Stillmotion.html`.

## Photo credit

The included dahlia photograph is by [Vultilion](https://www.flickr.com/photos/vultilion/6056698931/) and is used under [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). Stillmotion adds a subject mask and animated motion.
