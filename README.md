# Ukiyo — bring the character in your wallpaper to life, in 4K

Ukiyo takes a still anime wallpaper and **animates what's already in it**, the way editors puppet-warp characters. The character breathes, tilts and nods their head, and sways, and their hair and clothes flow. The background can drift gently in 3D. Nothing is drawn on top. The result is upscaled to 4K and exported as a seamless loop. Everything runs in your browser, and images are never uploaded.

**▶ Live site:** https://derrickthemonkey.github.io/stillmotion-wallpaper/

## How it works

| Step | How |
|---|---|
| **Find the character** | [SkyTNT anime-seg](https://huggingface.co/skytnt/anime-seg) (ISNet, Apache-2.0) cuts out the character, running locally with onnxruntime-web on WebGPU. [Depth Anything V2](https://huggingface.co/onnx-community/depth-anything-v2-small) provides depth for the 3D background, and serves as a fallback detector based on what stands out. |
| **Rig it** | Ukiyo automatically places a **feet/bottom pin** for body sway and breathing, and a **neck pin** for head tilt and nod. It also traces a band along the silhouette edge for hair and clothes. Every part can be fixed by hand: drag the pins with **📍 Pins**, or paint and erase the Character and Hair & clothes areas. |
| **Puppet-warp** | The original pixels are warped smoothly, so there are no holes or cut-out edges. Breathing lifts the chest and shoulders, the head rotates around the neck, the body leans from the feet, and hair and clothes ripple. |
| **4K upscale** | Upscaling happens in 2× steps on the GPU: Catmull-Rom bicubic, plus contrast-adaptive sharpening after each step so line art stays crisp. |
| **Perfect loops** | Every motion is made of whole cycles of the loop length, so the last frame flows into the first. |

Optional background motion moves existing pixels too: a gentle 3D drift or push-in, water ripples, and clouds drifting in the sky. All of it can be turned off.

## Exports

- **MP4 loop** in 4K UHD, 4K phone (vertical), 5K ultrawide, 1440p or 1080p, at 30 or 60 fps. Encoded with H.264 through WebCodecs. Works in Wallpaper Engine, Lively and phone live-wallpaper apps.
- **Live wallpaper pack (.zip)**: drag it into [Lively Wallpaper](https://www.rocksdanister.com/lively/). It includes a Wallpaper Engine `project.json` too, and renders live at native resolution.
- **Standalone live HTML** and a **4K still PNG**.

## Run it

Open `index.html` in Chrome or Edge, or use the site above. Everything is in that one file, with no build step. It needs WebGL 2.

The AI models download on first use: about 25 MB for depth and about 170 MB for character detection. They're cached after that.
