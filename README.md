# Safari AirFox
<br/>

[![Latest release](https://img.shields.io/github/v/release/syhatimer/Safari-AirFox?style=for-the-badge&labelColor=0d1117)](https://github.com/syhatimer/Safari-AirFox/releases)
[![Downloads]([https://img.shields.io/github/downloads/kushagrasinghx/BitChord/total?style=for-the-badge&labelColor=0d1117](https://img.shields.io/github/v/release/syhatimer/Safari-AirFox?style=for-the-badge&labelColor=0d1117))](https://github.com/syhatimer/Safari-AirFox/releases)

<br/>

[**Download**](#download) ·

## Preview

<div align="center">
  <img src="https://github.com/user-attachments/assets/9af63f14-e699-4bed-ac1d-2839ed8343e2" width="100%" alt="Image 1" />
  <br><br>
  <img src="https://github.com/user-attachments/assets/331395b3-acf7-4af6-970a-31eb8b72f38e" width="100%" alt="Image 2" />
</div>

## Install

1. Open Firefox, go to `about:profiles`, and click **Open Folder** next to *Root Directory* of the profile in use.
2. Copy the `chrome` from folder [Release](RELEASE) into that profile folder. If a `chrome` folder already exists, rename it first to keep a backup.
3. Set the following preferences in `about:config`:

| Preference | Value |
| :--- | :--- |
| `toolkit.legacyUserProfileCustomizations.stylesheets` | `true` |
| `browser.nova.enabled` | `false` |
| `svg.context-properties.content.enabled` | `true` |
| `gfx.webrender.all` | `true` |
| `gfx.webrender.enabled` | `true` |

4. Restart Firefox.

## Customization

Create these Boolean preferences in `about:config` to modify the UI:

| Preference | Description |
| :--- | :--- |
| `gwt.hover` | Enable hover animations (*available soon*) |
| `gwt.atbc` | Enable compatibility with the Adaptive Tab Bar Colour extension |

### For toolbar colours that follow each website, install **Adaptive Tab Bar Colour** from addons.mozilla.org:
https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/

## Credits and licence
- Made by [Syhatimer](https://github.com/syhatimer).
- Based on [GWfox-T](https://github.com/akkva/GWfox-T) by akkva.
- Licensed under the Mozilla Public License 2.0 - see [LICENSE](LICENSE).
