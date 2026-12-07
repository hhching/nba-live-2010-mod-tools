# NBA Live 10 PS3 Modding Tools

Two unofficial tools for working with extracted NBA Live 10 PS3 assets (BLES00637).

## Download

Get the toolkit ZIP from [Releases](https://github.com/hhching/nba-live-2010-mod-tools/releases). Extract it to get the Blender add-on ZIP and the Windows executable.

## Blender Model Importer v2.5.0

1. In Blender, open **Edit → Preferences → Add-ons** and choose **Install from Disk**. Select `nba_live10_model_importer.zip` and enable the add-on.
2. In the 3D Viewport, press **N** and open the **NBA Live 10** panel.
3. Import a `.rpsgl` or `.rpsgl.1` model. The add-on finds the matching file automatically.
4. After editing the model, use the export button and enter a base filename. The add-on writes both files in the pair.

<img width="1435" height="839" alt="head41" src="https://github.com/user-attachments/assets/f81300fc-208a-4fda-849a-86cbe046ba1b" />

## RPSGL Texture Studio for Windows

1. Run `RPSGL_Texture_Studio.exe`.
2. Open your extracted `data/gfx/sceneassets/fxsimple` folder or a subfolder such as `stadium`.
3. Select a container and a texture to preview it or export it as PNG. DXT1, DXT3, and DXT5 are supported.
4. To replace a texture, use **Import PNG and Write Back**. This updates the opened `.rpsgl.1` file in place, so work on a backup copy.

The app starts in English on non-Chinese systems. On the Chinese interface, click **EN** in the top-right corner to switch.

<img width="959" height="665" alt="texture" src="https://github.com/user-attachments/assets/8845a686-d3ea-4ef6-adef-01faab6f200b" />


## Bug reports

Please include the asset filename, the steps you took, and any error message.
