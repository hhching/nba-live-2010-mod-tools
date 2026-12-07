# NBA Live 10 PS3 Modding Tools

Two unofficial tools for working with extracted NBA Live 10 PS3 assets (BLES00637).

## Download

Get the toolkit ZIP from [Releases](https://github.com/hhching/nba-live-2010-mod-tools/releases). Extract it to get the Blender add-on ZIP and the Windows executable.

## Blender Model Importer v2.5.0

1. In Blender, open **Edit → Preferences → Add-ons** and choose **Install from Disk**. Select `nba_live10_model_importer.zip` and enable the add-on.
2. In the 3D Viewport, press **N** and open the **NBA Live 10** panel.
3. Import a `.rpsgl` or `.rpsgl.1` model. The add-on finds the matching file automatically.
4. After editing the model, use the export button and enter a base filename. The add-on writes both files in the pair.

![NBA Live 10 model imported into Blender](https://i.postimg.cc/MKcbxL9y/head41.png)

## RPSGL Texture Studio for Windows

1. Run `RPSGL_Texture_Studio.exe`.
2. Open your extracted `data/gfx/sceneassets/fxsimple` folder or a subfolder such as `stadium`.
3. Select a container and a texture to preview it or export it as PNG. DXT1, DXT3, and DXT5 are supported.
4. To replace a texture, use **Import PNG and Write Back**. This updates the opened `.rpsgl.1` file in place, so work on a backup copy.

The app starts in English on non-Chinese systems. On the Chinese interface, click **EN** in the top-right corner to switch.
![RPSGL Texture Studio on Windows](https://i.postimg.cc/NMfCx4BG/ping-mu-jie-tu-2026-12-07-174439.png)
## Bug reports

Please include the asset filename, the steps you took, and any error message.
