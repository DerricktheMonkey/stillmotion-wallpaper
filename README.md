# Stillmotion

Turn a photo or illustration into a looping live wallpaper. The default animation separates the main subject from the background and moves the layers with a camera. Facial features and outlines keep their proportions. Everything runs locally in a browser with WebGL 2.

## Run the editor

1. Download [Stillmotion.html](./Stillmotion.html) using GitHub’s **Download raw file** button. Open the file in Edge or Chrome with graphics acceleration enabled.
2. Click **Open image** and choose a PNG, JPEG, or WebP. Click **Show selection** to see the foreground in green. Drag **Frame** around the centerpiece or paint with **Add** and **Erase** to refine it.
3. Choose **Layer drift** for subtle parallax, **Manga impact** for an eased camera punch with an optional ink accent, or **Cutout swing** for a rotating cutout. Adjust **Intensity** and **Loop duration**.
4. To animate a detail separately, choose **Paint detail** and paint one connected piece, such as an earring or a lock of hair. Click **Set hinge** and click where it attaches. The orange layer rotates around that point. With **Cutout swing** and no painted detail, the hinge controls the entire green cutout.
5. Click **Preview wallpaper** to watch a clean loop before saving. Pause or scrub to inspect any frame, then choose **Back to editor** to refine it.
6. Choose **Download for Lively** and drag the ZIP into [Lively Wallpaper](https://www.rocksdanister.com/lively/) on Windows. **Save standalone HTML** exports a wallpaper you can play directly in a browser. **Record one loop as video** captures one loop at source resolution using the browser’s video encoder. Keep the tab visible during recording. The output uses MP4 or WebM according to browser support.

Try the [Dahlia sample wallpaper](./examples/Dahlia-Lively.zip) to preview the effect in Lively.

## Image quality

The exported player embeds the original image bytes and samples them at playback. The layered presets move artwork with rotation, translation and uniform scaling. Stillmotion fills the narrow areas uncovered behind moving edges with neighboring colors. Complex patterns behind the cutout can show seams. The earlier motion-arrow presets remain under **Distortion effects**. Video exports use compression. Optional bicubic interpolation smooths enlargement on larger displays. The entire editor, including its JavaScript and shaders, is in `Stillmotion.html`.

## Photo credit

The included dahlia photograph is by [Vultilion](https://www.flickr.com/photos/vultilion/6056698931/) and is used under [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). Stillmotion adds a subject mask and animated motion.
