<img src="https://github.com/user-attachments/assets/02888a74-2b42-450c-80c5-45390754a385" />
</p>
<p align="center">
  <a href="#install"><img src="https://github.com/user-attachments/assets/28f89bb8-8363-480c-bf47-1fa16dc365d3" width="200" alt="Download" /></a>&nbsp;<a href="#customization"><img src="https://github.com/user-attachments/assets/324eebaf-a152-4cc7-a698-c1137c862912" width="200" alt="Customize" /></a>&nbsp;<a href="#credits-and-licence"><img src="https://github.com/user-attachments/assets/22499027-7e9d-47b0-83e9-38f733a33f81" width="300" alt="Credits and licence" /></a>



<p align="center">
  <img src="https://github.com/user-attachments/assets/9af63f14-e699-4bed-ac1d-2839ed8343e2" width="100%" alt="Safari AirFox Preview">
</p>
<p align="center">
  <i>A macOS-inspired Liquid Glass theme for Firefox.</i>
</p>

> [!NOTE]
> **This is a fork of [syhatimer/Safari-AirFox](https://github.com/syhatimer/Safari-AirFox) with fixed window controls and a more compact, Safari-style top bar.**
> The theme files live in the [`chrome`](chrome) folder of this repo instead of a release zip.

## What this fork changes

All changes are in [`chrome/userChrome.css`](chrome/userChrome.css). `userContent.css` is the same as the original.

- **Traffic lights in macOS order.** The window buttons now go close, minimize, zoom (red, yellow, green). Before, they followed Windows' order (yellow, green, red).
- **Green button when maximized.** The restore button Windows shows on a maximized window is now green like the zoom button. Before, it had no colour.
- **Sharp, high-resolution lights.** The lights and their ×, − and zoom symbols are drawn as vector shapes instead of text and borders, so they stay crisp at any Windows display scaling. The green button shows macOS's two arrow triangles. To make the lights bigger, change `--tl-size` (default `12px`).
- **Lights lined up with the toolbar.** They sit on the toolbar's centre line like Safari, with Safari's 8px spacing.
- **Less empty space in the top bar.**
  - The toolbar starts right after the traffic lights (76px instead of 140px).
  - Toolbar buttons are closer together (3px side margins instead of 8px).
  - Flexible spaces next to the address bar are at most 24px wide.
  - The tab strip is a little slimmer.

  To get the original spacing back, delete the block marked `Safari-style compact top bar` at the end of `userChrome.css`.

### Traffic lights: before and after

Screenshots from Firefox on Windows 11, enlarged 4× with no smoothing so you can see the actual pixels.

| Before | After |
| :---: | :---: |
| <img src="images/traffic-lights-before.png" width="320" alt="Traffic lights before: darker blurry rims and a highlight along the top"> | <img src="images/traffic-lights-after.png" width="340" alt="Traffic lights after: clean flat circles with a thin edge"> |
| Thick, darker rims from a 0.5px border rounded to whole pixels | Clean circles with a thin edge, drawn as vector shapes |






# Install 

1. Open Firefox, go to `about:profiles`, and click **Open Folder** next to *Root Directory* of the profile in use.
2. Download this repo (**Code → Download ZIP**), unzip it, and copy its [`chrome`](chrome) folder into that profile folder. If a `chrome` folder already exists, rename it first to keep a backup.
3. Set the following preferences in `about:config`:

| Preference | Value |
| :--- | :--- |
| `toolkit.legacyUserProfileCustomizations.stylesheets` | `true` |
| `browser.nova.enabled` | `false` |
| `svg.context-properties.content.enabled` | `true` |
| `gfx.webrender.all` | `true` |
| `gfx.webrender.enabled` | `true` |

4. Restart Firefox.

# Customization

Create these Boolean preferences in `about:config` to modify the UI:

| Preference | Description |
| :--- | :--- |
| `gwt.hover` | Enable hover animations (*available soon*) |
| `gwt.atbc` | Enable compatibility with the Adaptive Tab Bar Colour extension |

### For toolbar colours that follow each website, install **Adaptive Tab Bar Colour** from addons.mozilla.org:
https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/
### <p align="center"> Preview

<p align="center">
  <img src="https://github.com/leachou0/Safari-AirFox-Fixed-Traffic-Controls-/blob/7311eb73d4c7ef6f2fa6480ab98ee68c4e07afdd/images/previewgithub.png" width="100%" alt="Safari AirFox with Adaptive Tab Bar Colour">
</p>

# Credits and licence
- Made by [Syhatimer](https://github.com/syhatimer), with Idrinkalmondmilk (discord).
- Based on [GWfox-T](https://github.com/akkva/GWfox-T) by akkva.
- Traffic-light and top bar fixes in this fork by [leachou0](https://github.com/leachou0).
- Licensed under the Mozilla Public License 2.0 - see [LICENSE](LICENSE).
