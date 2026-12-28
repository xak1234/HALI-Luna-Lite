# HALI & Luna Lite

**Franks Games · Free Windows and Linux demo · Version 1.0**

[**Linux x86-64 (135 MiB)**](https://github.com/xak1234/HALI-Luna-Lite/releases/download/v1.0/HALI-Luna-Lite-Linux-x86_64.tar.gz) | [**Download the Windows x64 demo (17.4 MB)**](https://github.com/xak1234/HALI-Luna-Lite/releases/download/v1.0/HALI-Luna-Lite-Demo-1.0-Windows-x64.zip) · [View Ultimate Edition](https://mateusrod3.itch.io/ultimate-hali-collectors-edition) · [Lite on itch.io](https://mateusrod3.itch.io/hali-luna-lite)

HALI and Luna move around your desktop together. Give each companion her own look with 31 outfits, hair styles, colours, sunglasses and body adjustments. Try **Walk**, **Dance** or **Wave**, then drag either companion wherever you want her.

| HALI · Comet Hero | Luna · Laser Pop |
| :---: | :---: |
| ![HALI in Comet Hero with the wardrobe controls open](screenshots/hali-wardrobe.png) | ![Luna in Laser Pop with the body and hair sliders open](screenshots/luna-editor.png) |

## Install on Linux

1. [Download HALI-Luna-Lite-Linux-x86_64.tar.gz](https://github.com/xak1234/HALI-Luna-Lite/releases/download/v1.0/HALI-Luna-Lite-Linux-x86_64.tar.gz) (135 MiB).
2. Open a terminal in the download folder and run

```sh
tar -xzf HALI-Luna-Lite-Linux-x86_64.tar.gz
cd HALI-Luna-Lite-Linux-x86_64
./HALI-Lite
```

Keep the extracted files together. Both companions start without activation. Right-click either one or press **F2** to open the editor.

Use a current x86-64 Linux desktop with GTK 3, NSS, Chromium sandbox support, a compositor, WebGL 2 and X11 or XWayland. Electron is included. Run as a normal user with the sandbox enabled. Window positioning and transparency depend on your desktop.

On X11, lighting samples four nearby pixel colours per companion locally. Run `./HALI-Lite --no-light` to disable it. Wayland sessions skip sampling.

## Install on Windows

1. [Download the demo ZIP](https://github.com/xak1234/HALI-Luna-Lite/releases/download/v1.0/HALI-Luna-Lite-Demo-1.0-Windows-x64.zip). On the [Releases page](https://github.com/xak1234/HALI-Luna-Lite/releases/latest), choose **HALI-Luna-Lite-Demo-1.0-Windows-x64.zip** under Assets. The green **Code** button downloads only this page and its files.
2. Right-click the ZIP and select **Extract All**.
3. Open the extracted folder and run **HALI-Lite-Demo.exe**. Both companions appear together after the graphics load.
4. Right-click HALI or Luna to open her editor. Changes save automatically for each companion.

**Requirements** — 64-bit Windows, .NET Framework 4.8, Microsoft Edge WebView2 Runtime and a WebGL 2 capable graphics driver. The real-time effects can be demanding on the GPU. This release is unsigned.

## Controls

| To do this | Use |
| --- | --- |
| Open the editor | Right-click a companion or focus her window and press **F2** |
| Change proportions | Expand **Body & hair length** |
| Move a companion | Drag her with the left mouse button |
| Resize or rotate | Scroll to resize or hold **Shift** while scrolling to rotate |
| Try an animation | Choose **Walk**, **Dance** or **Wave** |
| Close the editor | **Done** or **Esc** |
| Hide or bring back a companion | **Close** hides her. Select her name in the other editor to bring her back |
| Quit the demo | **Exit both** |

## Lite and Ultimate

Lite runs offline without an account, subscription or activation key. It focuses on the 3D companions, customisation and animation. For AI chat, voice, furniture and games, [explore the Ultimate Edition on itch.io](https://mateusrod3.itch.io/ultimate-hali-collectors-edition).

## Privacy and licence

On Windows, the demo samples four desktop pixel colours near each companion. Windows settings and WebView2 files are stored under `%LOCALAPPDATA%\FranksGames\HALI-Lite-Demo`. The **View Ultimate Edition** button opens itch.io in your browser.

© 2026 Franks Games. All rights reserved. This demo is for personal, non-commercial use. See [LICENCE.txt](LICENCE.txt) and the third-party notices included in the download. Please share the official download link.