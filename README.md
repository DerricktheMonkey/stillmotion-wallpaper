# Ukiyo — 4K live anime wallpapers from any still

Ukiyo turns a still image (anime art, a screenshot, a photo) into a **seamless 4K live wallpaper**. It runs entirely in your browser. Nothing is uploaded, and there's no server or account.

**▶ Live site:** https://derrickthemonkey.github.io/stillmotion-wallpaper/

## What it does

| Step | How |
|---|---|
| **4K upscale** | GPU upscaling in 2× steps: Catmull-Rom bicubic, plus contrast-adaptive sharpening after every step to keep line art crisp. Any input is brought up to at least 3840×2160. |
| **AI depth** | [Depth Anything V2 Small](https://huggingface.co/onnx-community/depth-anything-v2-small) runs locally through transformers.js, on WebGPU when available and on CPU otherwise. The depth map drives real 2.5D parallax. |
| **Motion** | Camera orbit, drift or dolly zoom. Painted **wind** sway, **water** ripples with glints, and **sky** flow. The sky is detected automatically by a depth-guided flood fill. |
| **Atmosphere** | Sakura petals, snow, rain, fireflies or golden dust (three depth layers with depth-of-field), light rays from a chosen light source, bloom, an anime color grade, grain and vignette. |
| **Perfect loops** | Every effect is made of whole cycles of the loop length, so the last frame flows into the first. |

## Exports

- **MP4 loop** in 4K UHD, 4K phone (vertical), 5K ultrawide, 1440p or 1080p, at 30 or 60 fps. Encoded with H.264 through WebCodecs, faster than real time. Works in Wallpaper Engine, Lively and phone live-wallpaper apps.
- **Live wallpaper pack (.zip)**: drag it straight into [Lively Wallpaper](https://www.rocksdanister.com/lively/). It includes `LivelyInfo.json` and a Wallpaper Engine `project.json`. It renders live at your monitor's native resolution.
- **Standalone live HTML**: a single file that plays the wallpaper in any browser or web-wallpaper app.
- **4K still PNG**.

## Run it

Open `index.html` in Chrome or Edge, or visit the GitHub Pages site. There is no build step. Everything lives in one file:

- `<script id="engine">` holds the WebGL 2 renderer (upscaler and effects shader). The same code is embedded in every exported wallpaper.
- `<script type="module">` holds the studio UI, the AI depth step, painting and the exporters.

It needs WebGL 2. The first AI depth run downloads the roughly 25 MB model, which the browser then caches. Without internet access, Ukiyo falls back to a simple depth gradient and everything else still works.

## Hosting on GitHub Pages

Go to **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
