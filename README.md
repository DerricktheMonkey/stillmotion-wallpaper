# Stillmotion

Turn a photo or illustration into a looping live wallpaper. Choose a subject or draw motion arrows over the details you want to animate. Everything runs locally in a browser with WebGL 2.

## Run the editor

1. Download [Stillmotion.html](./Stillmotion.html) using GitHub’s **Download raw file** button. Open the file in Edge or Chrome with graphics acceleration enabled.
2. Click **Open image** and choose a PNG, JPEG, or WebP. Review the green selection. Drag **Frame** around the centerpiece or paint with **Add** and **Erase** to refine it.
3. Choose **Portrait breeze** for soft hair movement, **Graphic pulse** for a rhythmic burst of light and radial streaks, or **Reflected sky** for ripples below an adjustable horizon. The three original motion styles are also available.
4. For precise control, click **Draw motion arrows** and drag on the details you want to move. Adjust **Arrow radius** to keep nearby features steady. Arrows take over the subject motion. You can switch off atmospheric effects independently.
5. Click **Preview wallpaper** to watch a clean loop before saving. Pause or scrub to inspect any frame, then choose **Back to editor** to refine it.
6. Choose **Download for Lively** and drag the ZIP into [Lively Wallpaper](https://www.rocksdanister.com/lively/) on Windows. **Save standalone HTML** exports a wallpaper you can play directly in a browser. **Record one loop as video** captures one loop at source resolution using the browser’s video encoder. Keep the tab visible during recording. The output uses MP4 or WebM according to browser support.

Try the [Dahlia sample wallpaper](./examples/Dahlia-Lively.zip) to preview the effect in Lively.

## Image quality

The exported player embeds the original image bytes and samples them at playback. Subject motion tapers off near its boundary. Atmospheric effects and reflections can extend into the background. Video exports use compression. Optional bicubic interpolation smooths enlargement on larger displays. The entire editor, including its JavaScript and shaders, is in `Stillmotion.html`.

## Photo credit

The included dahlia photograph is by [Vultilion](https://www.flickr.com/photos/vultilion/6056698931/) and is used under [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). Stillmotion adds a subject mask and animated motion.
