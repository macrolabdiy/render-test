# MacroLab Render Test: how long does YOUR GPU take?

The same 5.6 second 3D animation from the Short, with the same settings.

| Computer | Time |
|---|---|
| 2 CPU cores, no graphics card | 38.5 min |
| Radeon RX 7900 XT | 42.8 s |
| **Yours** | **?** |

## How to run it
1. Install Blender 5.3 or newer (free) from blender.org.
2. Download `macrolab-render-test.blend` and open it.
3. To use your graphics card: Edit > Preferences > System > Cycles Render Devices, then tick your card. To test the CPU only, choose None.
4. Open the **Scripting** tab. `RUN_ME.py` is already there. Press **Run Script** (the play button).
5. Wait for all 168 frames. Then pick **MY RESULT** in the text list to see your time.

A slow computer can take more than 30 minutes. Press Esc in the render window to stop.

## Share your time
Comment on the YouTube Short, for example: `RTX 3060 - 80 seconds` (made-up example).

## Rules
- Please don't change the settings: 540x960, up to 16 rays per pixel, 168 frames, denoiser on.
- Close other heavy programs first.

The script only renders and measures time. It sends nothing anywhere. Frames are saved in your temp folder, in `macrolab_render_test`.
