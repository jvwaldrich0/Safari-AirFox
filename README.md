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






# Install 

1. Open Firefox, go to `about:profiles`, and click **Open Folder** next to *Root Directory* of the profile in use.
2. Copy the `chrome` from folder [Release](../../releases/latest). into that profile folder. If a `chrome` folder already exists, rename it first to keep a backup.
3. Set the following preferences in `about:config`:

| Preference | Value |
| :--- | :--- |
| `toolkit.legacyUserProfileCustomizations.stylesheets` | `true` |
| `browser.nova.enabled` | `false` |
| `svg.context-properties.content.enabled` | `true` |
| `gfx.webrender.all` | `true` |
| `gfx.webrender.enabled` | `true` |

4. Restart Firefox.

# Linux (KDE Plasma on X11)

The original theme was made for Windows 11; this version also runs on Linux. Tested on KDE Plasma 6.7 (X11) with Firefox 162.

What changes:
- **Menus and panels** were fully transparent: on Windows their background comes from the native acrylic, which Linux does not draw. They now use the same glass as the address bar dropdown.
- **Window controls** (minimize, maximize, close) are on the right, and the restore button of a maximized window is styled.
- **New tab "+"** sits in the toolbar pill (`[extensions | + | menu]`) instead of being pinned with `position: fixed`, so it follows the layout when Alt shows the menu bar.

Steps, after the [Install](#install) steps above:

1. **Move the "+" button**: right-click the toolbar → *Customize Toolbar…* and drag the *New Tab* button from the tab strip to the toolbar, right after the extension buttons.
2. **Blur behind the glass** (optional, needs the KWin *Blur* desktop effect and `xprop`, `xwininfo`, `xev`): Firefox does not ask KWin for blur, so `linux/firefox-kwin-blur` sets `_KDE_NET_WM_BLUR_BEHIND_REGION` on every Firefox window and menu. Install it as a user service:

   ```bash
   install -Dm755 linux/firefox-kwin-blur ~/.local/bin/firefox-kwin-blur
   install -Dm644 linux/firefox-kwin-blur.service ~/.config/systemd/user/firefox-kwin-blur.service
   systemctl --user daemon-reload
   systemctl --user enable --now firefox-kwin-blur.service
   ```

   The blur follows the visible frame of each window, without the shadow around it. The rounded corners assume an 8px radius at your desktop's scale; to change it, set `FIREFOX_KWIN_BLUR_RADIUS` (in pixels) in the service.

   To remove it: `systemctl --user disable --now firefox-kwin-blur.service`.

Known limitation: KWin blurs a rectangle, so a little blur can show outside the rounded corners of menus.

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
  <img src="https://github.com/user-attachments/assets/331395b3-acf7-4af6-970a-31eb8b72f38e" width="100%" alt="Safari AirFox with Adaptive Tab Bar Colour">
</p>

# Credits and licence
This project is maintained by [jvwaldrich0](https://github.com/jvwaldrich0). It builds on:
- [Safari AirFox](https://github.com/syhatimer/Safari-AirFox) by [Syhatimer](https://github.com/syhatimer), with Idrinkalmondmilk (discord): the original theme.
- [GWfox-T](https://github.com/akkva/GWfox-T) by akkva: the base of the original theme.

Licensed under the Mozilla Public License 2.0 - see [LICENSE](LICENSE).
