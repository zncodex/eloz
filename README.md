<h1 align="center"><img src="images/eloz.png" alt="eloz" width="300"></h1>

<p align="center">
  <strong>Android games on your Windows PC.</strong><br>
  Android 17, GPU graphics, and keyboard, mouse and gamepad controls in one small app.
</p>

<p align="center"><sub>The name is Albanian: <strong>e loz</strong> means “I’m playing it”.</sub></p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f2328" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/Android-17-1f2328" alt="Android 17">
  <img src="https://img.shields.io/badge/Price-free-30DD81" alt="Free">
  <img src="https://img.shields.io/badge/License-noncommercial-1f2328" alt="Noncommercial license">
</p>

<p align="center">
  <a href="../../releases/latest/download/eloz-windows-x64.zip"><strong>Download</strong></a> ·
  <a href="#why-eloz">Why eloz</a> ·
  <a href="#install">Install</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#license">License</a> ·
  <a href="https://ko-fi.com/zncodex">Donate</a>
</p>

<p align="center"><img src="images/home.jpg" alt="The eloz home screen with Android 17 running" width="100%"></p>

## Why eloz

**A faster engine, not only a new window.** eloz runs on the open-source Android Emulator engine. We
build it from source and changed how it handles time and signals between processor cores. On the same PC:

| | Original engine | eloz |
|---|---|---|
| Signal to four busy cores | 267 µs | **17 µs** |
| Reading the clock | 11 µs | **0.03 µs** |

<sub>Core i7-12700H, RTX 3070 Laptop, 16 GB RAM. A busy PC gives less.</sub>

- **Ready in about 4 seconds.** From the click to the home screen, on the PC above. After the first start, eloz continues from the Android that it saved when you closed it.
- **No ads.** No sponsored apps and no app store. [Donations](https://ko-fi.com/zncodex) and sponsors pay for eloz. If they do not reach their goal, later versions may show ads or cost money, as the [license](LICENSE.txt) says.
- **Android 17.** The other emulators below are on Android 13 to 15, or still in beta with 16.
- **One folder.** No installer and no administrator rights. After you close it, eloz saves Android for a few seconds and then ends completely.
- **An engine you can check.** Its source code and [every change we made](../../releases/tag/android-17-r2) are public, and eloz verifies the engine files at each start.
- **Your data stays yours.** No account, and statistics only if you say yes.

| | Android | Ads |
|---|---|---|
| **eloz** | **17** | **None** |
| BlueStacks | [16 in beta](https://www.bluestacks.com/products/bluestacks16), [13 in BlueStacks 5](https://support.bluestacks.com/hc/articles/360058931031) | [Shown in BlueStacks 5](https://support.bluestacks.com/hc/en-us/articles/10721739047309-How-to-disable-ads-in-BlueStacks-5) unless you turn them off |
| LDPlayer | [14](https://decrypt.co/373261) | [Not ad-free](https://www.ldplayer.net/blog/ldplayer-vs-bluestacks-ad-experience.html) |
| MuMuPlayer | [15](https://www.mumuplayer.com/) | [Ad-free only for paying members](https://www.mumuplayer.com/help/win/membership-benefits.html) |

<sub>As of December 2026, from the linked pages. The other emulators include Google Play. eloz does not, see [Troubleshooting](#troubleshooting).</sub>

## Features

- **ARM64 games on a PC.** Games built only for phones are translated while they run.
- **GPU graphics.** Vulkan and OpenGL on your graphics card, up to 3200 × 2000 and 120 Hz.
- **Controls for every game.** Place keys on the screen, start from an FPS, MOBA or racing layout, and eloz remembers the layout of each game.
- **Mouse aim.** One key locks the mouse to the camera for shooters.
- **Turbo keys, swipes and macros.** Record a sequence once and bind it to a key.
- **Phone or tablet.** Switch and rotate at any time.
- **Several devices side by side.** Each has its own apps and accounts, and your input can repeat on all of them.
- **See what limits a game.** Live FPS, frame time and 1% lows, plus a test that names the bottleneck: CPU, GPU or RAM.
- **Screenshots and video.** Recordings are 720p WebM with sound, up to 15 minutes each.
- **A clean Android.** Besides your games, the home screen has only Files and Settings.

<table>
  <tr>
    <td width="50%"><img src="images/keymap.jpg" alt="Keymap editor with WASD, aim and action keys placed on the screen"></td>
    <td width="50%"><img src="images/settings.jpg" alt="Performance settings with profiles, CPU cores, memory and graphics"></td>
  </tr>
  <tr>
    <td align="center">Drag keys to where the game has its buttons</td>
    <td align="center">Choose a profile or set each value yourself</td>
  </tr>
</table>

The interface is available in English, German, French, Spanish, Italian and Portuguese.

## Requirements

| | Minimum | Recommended |
|---|---|---|
| **Windows** | Windows 10 version 2004, 64-bit | Windows 11 |
| **Processor** | 4 cores, Intel VT-x or AMD-V turned on | 6 fast cores or more |
| **Memory** | 8 GB | 16 GB |
| **Graphics** | Current driver with Vulkan support | Dedicated graphics card |
| **Free disk space** | 5 GB, plus your games | SSD |

## Install

1. Download [`eloz-windows-x64.zip`](../../releases/latest/download/eloz-windows-x64.zip).
2. Unpack it into a folder of its own, for example `C:\eloz`.
3. Start `eloz.exe`. The first start downloads Android 17 (1.0 GB) into the same folder.
4. Drop a game onto the window. eloz installs `.apk`, `.apks`, `.apkm` and `.xapk` files.

> [!NOTE]
> eloz is not signed yet, so Windows may show a warning at the first start. To check that your copy is
> the original, run `Get-FileHash eloz.exe` in PowerShell and compare the result with `SHA256SUMS.txt`
> from the release.

### Google Play

eloz comes without Google's apps, because only Google may give them out. If you want Google Play, bring it
yourself:

1. Download a package of Google's apps for **Android 17** and **x86_64**, for example the newest *core*
   package of [LiteGapps](https://sourceforge.net/projects/litegapps/files/litegapps/x86_64/37/core/).
2. Drop the `.zip` file onto the window. eloz installs only apps that Google itself has signed.
3. Android restarts, and Google Play is on the home screen. It keeps itself up to date.

If Google says that the device is not certified, register it once on
[Google's page for that](https://www.google.com/android/uncertified). LiteGapps is not part of eloz.

### Web browser

When a game or an app opens a web page, for example to sign in, eloz offers to install Firefox directly from
Mozilla. It is a normal app that you can uninstall at any time.

**Update:** eloz tells you on the home screen when there is a new version. Download it, close eloz and
replace `eloz.exe`. Your apps and settings are in the `data` folder and stay.

**Remove:** delete the folder. It holds Android, your apps and all settings.

## Controls

Press <kbd>Ctrl</kbd> + <kbd>K</kbd> to search every command. These have their own keys:

| Keys | Action |
|---|---|
| <kbd>Ctrl</kbd> + <kbd>O</kbd> | Install a game |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd> | Game controls on or off |
| <kbd>F1</kbd> | Lock the mouse for aiming |
| <kbd>F2</kbd> | FPS counter |
| <kbd>F3</kbd> | Detailed performance display |
| <kbd>F4</kbd> | FPS test; on the home screen, the delay from a tap to the picture |
| <kbd>F11</kbd> | Fullscreen |
| <kbd>Ctrl</kbd> + <kbd>R</kbd> | Rotate |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | Screenshot |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> | Record video |
| <kbd>Ctrl</kbd> + <kbd>,</kbd> | Settings |

To place your own keys, open the command list and choose **Edit Keymap Overlay**. Gamepads that support
XInput, such as Xbox controllers, use the same layout. Gamepad support is still experimental.

## Troubleshooting

<details>
<summary><strong>Android does not start</strong></summary>

1. Turn on virtualization in the BIOS or UEFI. It is called Intel VT-x, AMD-V or SVM.
2. Open **Turn Windows features on or off**, select **Windows Hypervisor Platform** and restart the PC.
3. If it still fails, open an [issue](../../issues) and attach `data\logs\engine.log`.
   The file can contain folder names from your PC, so look through it first.

</details>

<details>
<summary><strong>A game is slow</strong></summary>

- Close programs that use a lot of memory or processor time. eloz tells you when memory runs low.
- Choose a lower resolution in **Settings > Display**.
- Press <kbd>F4</kbd> while the game runs to see what limits it.
- The first start of an ARM64 game takes longer, because it is translated for your PC.

</details>

<details>
<summary><strong>A game does not open or asks for Google Play</strong></summary>

eloz contains no Google Play and no Google apps, but you can add them; see [Google Play](#google-play).
Games that only run on certified devices may still not start or may not let you sign in.

</details>

## Privacy

eloz needs no account. It sends usage statistics only if you agree. At each start it asks the eloz server
for the newest version and sends the version you have. You can switch off both in **Settings > Info**.

## License

eloz is free for personal, noncommercial use under its own [license](LICENSE.txt). It is not open source.

Android 17 and the emulator engine are open-source software under their own licenses. Their source code
and our changes to the engine are in the [Android 17 release](../../releases/tag/android-17-r2).
eloz builds on the work of the [Android Open Source Project](https://source.android.com),
[LineageOS](https://lineageos.org), [AOSStudio](https://github.com/aosstudio/avd),
[Digitalis](https://github.com/DigitalisX64) and
[MSYS2](https://www.msys2.org). eloz is not an official build of LineageOS, and none of them endorses eloz.

Android and Google Play are trademarks of Google LLC. Firefox is a trademark of the Mozilla Foundation. eloz is not affiliated with or endorsed by either of them.

<p align="center"><sub>© 2026 zncodex</sub></p>
