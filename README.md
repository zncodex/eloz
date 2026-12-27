<p align="center"><a href="https://elozemulator.com"><img src="images/hero.webp" alt="eloz emulator. Drop it. Play it. Android 17 on your Windows PC, with your keyboard, mouse and gamepad." width="100%"></a></p>

<h1 align="center">Android games, at home on your PC</h1>

<p align="center">
  Drag a game onto the window, grab your keyboard and play.<br>
  One small app with our own build of Android 17. No ads, no account, no installer.
</p>

<p align="center">
  <a href="../../releases/latest/download/eloz-windows-x64.zip"><img src="images/download.svg" alt="Download for Windows" width="300"></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#help">Help</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="https://elozemulator.com">Website</a>
</p>

<p align="center"><img src="images/numbers.svg" alt="Android 17. About 4 seconds to your home screen. Up to 120 Hz. No ads and no account." width="100%"></p>

<p align="center"><sub>Measured from the click to the home screen after the first start, on a Core i7-12700H with an RTX 3070 Laptop and 16 GB RAM.</sub></p>

## Features

<table width="100%">
  <tr>
    <td width="33%" valign="top"><strong>Our own Android 17</strong><br><br>Built from the source code of Android. Clean, current, and nothing on it that you did not ask for.</td>
    <td width="33%" valign="top"><strong>Back in seconds</strong><br><br>Close the window and Android is saved. The next start skips the long boot.</td>
    <td width="33%" valign="top"><strong>Phone games included</strong><br><br>Games made only for ARM64 phones are translated while they run.</td>
  </tr>
  <tr>
    <td width="33%" valign="top"><strong>Your keys, your rules</strong><br><br>Put any key anywhere on the screen, aim with the mouse, and record macros. Each game keeps its own layout.</td>
    <td width="33%" valign="top"><strong>Real graphics power</strong><br><br>Vulkan and OpenGL on your graphics card, up to 3200 × 2000 and 120 Hz.</td>
    <td width="33%" valign="top"><strong>One folder</strong><br><br>No setup and no administrator rights. Want it gone? Delete the folder.</td>
  </tr>
</table>

**Also on board:** Several devices side by side, screenshots and 720p video with sound, live FPS and 1% lows, a test
that names what slows a game down, phone and tablet mode, dark and light design, and six languages.

<table width="100%">
  <tr>
    <td width="50%"><img src="images/home.webp" alt="The home screen with Android 17 running"></td>
    <td width="50%"><img src="images/keymap.webp" alt="The key editor with WASD, aim and action keys on the screen"></td>
  </tr>
  <tr>
    <td align="center">A clean home for your games</td>
    <td align="center">Drag each key to where the game has its button</td>
  </tr>
  <tr>
    <td width="50%"><img src="images/performance.webp" alt="Performance settings with profiles, processor cores, memory and graphics"></td>
    <td width="50%"><img src="images/interface.webp" alt="Interface settings with theme, accent color, glass and language"></td>
  </tr>
  <tr>
    <td align="center">Pick a profile, or set every value yourself</td>
    <td align="center">Your color, your glass, your language</td>
  </tr>
</table>

## We rebuilt the engine

A beautiful window is not enough. Underneath runs the open-source Android Emulator engine, which we build from source and
changed where games feel it: in how it handles time and signals between processor cores.

<p align="center"><img src="images/engine.svg" alt="One signal to four busy processor cores takes 267 microseconds in the original engine and 17 in ours" width="100%"></p>

Reading the clock got quicker too. It went from 11 µs to **0.03 µs**. [Every change is public](../../releases/tag/eloz-android-17).

<sub>Measured on the PC named above. These are times inside the engine, not frame rates. A busy PC gives less.</sub>

## Get started

1. **Download** [`eloz-windows-x64.zip`](../../releases/latest/download/eloz-windows-x64.zip) and unpack it into a folder of its own, for example `C:\eloz`.
2. **Open** `eloz.exe`. The first time, it downloads Android 17 (1.2 GB), checks every byte and sets everything up.
3. **Drop** a game onto the window: `.apk`, `.apks`, `.apkm` or `.xapk`. Play.

> [!NOTE]
> Windows may show a warning, because the app is not signed yet. To check that your copy is the original, run
> `Get-FileHash eloz.exe` in PowerShell and compare the result with `SHA256SUMS.txt` from the release.

<details>
<summary><strong>Add Google Play</strong></summary>
<br>

Only Google may give out its apps, so they are not included. If you want Google Play, bring it yourself:

1. Download a package of Google's apps for **Android 17** and **x86_64**, for example the newest *core* package of
   [LiteGapps](https://sourceforge.net/projects/litegapps/files/litegapps/x86_64/37/core/).
2. Drop the `.zip` file onto the window. Only apps that Google itself has signed are installed.
3. Android restarts, and Google Play is on the home screen. It keeps itself up to date.

If Google says that the device is not certified, register it once on
[Google's page for that](https://www.google.com/android/uncertified). LiteGapps is not part of eloz.

</details>

<details>
<summary><strong>Add a web browser</strong></summary>
<br>

When a game or an app opens a web page, for example to sign in, you are offered Firefox directly from Mozilla. It is a
normal app that you can uninstall at any time.

</details>

<details>
<summary><strong>Update or remove</strong></summary>
<br>

**Update:** Turn on **Check for new versions** in **Settings > Info**, and the home screen tells you when there is one.
Download it, close the app and replace `eloz.exe`. Your games and settings are in the `data-aosp` folder and stay.

**Remove:** Delete the folder. It holds Android, your games and all settings.

</details>

## Requirements

<table width="100%">
  <tr>
    <th width="280" align="left">Your PC</th>
    <th width="600" align="left">Minimum</th>
    <th width="600" align="left">Recommended</th>
  </tr>
  <tr>
    <td><strong>Windows</strong></td>
    <td>Windows 10, version 2004 (64-bit)</td>
    <td>Windows 11</td>
  </tr>
  <tr>
    <td><strong>Processor</strong></td>
    <td>4 cores with Intel VT-x or AMD-V</td>
    <td>6 fast cores or more</td>
  </tr>
  <tr>
    <td><strong>Memory</strong></td>
    <td>8 GB RAM</td>
    <td>16 GB RAM</td>
  </tr>
  <tr>
    <td><strong>Graphics</strong></td>
    <td>Vulkan support and a current driver</td>
    <td>Dedicated graphics card</td>
  </tr>
  <tr>
    <td><strong>Storage</strong></td>
    <td>5 GB free, plus your games</td>
    <td>SSD</td>
  </tr>
</table>

## Controls

One shortcut is enough to start: <kbd>Ctrl</kbd>+<kbd>K</kbd> finds every command.

<table width="100%">
  <tr>
    <th width="380" align="left">Play</th>
    <th width="360" align="left">Shortcut</th>
    <th width="380" align="left">Screen and speed</th>
    <th width="360" align="left">Shortcut</th>
  </tr>
  <tr>
    <td>Install a game</td>
    <td><kbd>Ctrl</kbd>+<kbd>O</kbd></td>
    <td>Fullscreen</td>
    <td><kbd>F11</kbd></td>
  </tr>
  <tr>
    <td>Game keys on or off</td>
    <td><kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd></td>
    <td>Rotate</td>
    <td><kbd>Ctrl</kbd>+<kbd>R</kbd></td>
  </tr>
  <tr>
    <td>Aim with the mouse</td>
    <td><kbd>F1</kbd></td>
    <td>Screenshot</td>
    <td><kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd></td>
  </tr>
  <tr>
    <td>Record a macro</td>
    <td><kbd>F8</kbd></td>
    <td>Record video</td>
    <td><kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd></td>
  </tr>
  <tr>
    <td>Pause Android</td>
    <td><kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Space</kbd></td>
    <td>FPS counter</td>
    <td><kbd>F2</kbd></td>
  </tr>
  <tr>
    <td>Paste text</td>
    <td><kbd>Ctrl</kbd>+<kbd>V</kbd></td>
    <td>Detailed performance</td>
    <td><kbd>F3</kbd></td>
  </tr>
  <tr>
    <td>Settings</td>
    <td><kbd>Ctrl</kbd>+<kbd>,</kbd></td>
    <td>FPS test</td>
    <td><kbd>F4</kbd></td>
  </tr>
</table>

Gamepads with XInput, such as Xbox controllers, use the same layout. Gamepad support is still experimental.

## How it compares

<table width="100%">
  <tr>
    <th width="280" align="left">Emulator</th>
    <th width="600" align="left">Android version</th>
    <th width="600" align="left">Ads in the emulator</th>
  </tr>
  <tr>
    <td><img src="images/eloz.png" alt="eloz" height="20"></td>
    <td><strong>17</strong></td>
    <td><strong>None</strong></td>
  </tr>
  <tr>
    <td>BlueStacks</td>
    <td><a href="https://www.bluestacks.com/products/bluestacks16">16 in beta</a>, <a href="https://support.bluestacks.com/hc/articles/360058931031">up to 13 in BlueStacks 5</a></td>
    <td><a href="https://support.bluestacks.com/hc/en-us/articles/10721739047309-How-to-disable-ads-in-BlueStacks-5">On in BlueStacks 5</a>, can be turned off</td>
  </tr>
  <tr>
    <td>LDPlayer</td>
    <td><a href="https://decrypt.co/373261">14</a></td>
    <td><a href="https://www.ldplayer.net/blog/membership-system-introduction.html">Removed for paying members</a></td>
  </tr>
  <tr>
    <td>MuMuPlayer</td>
    <td><a href="https://www.mumuplayer.com/">15</a></td>
    <td><a href="https://www.mumuplayer.com/help/win/membership-benefits.html">Removed for paying members</a></td>
  </tr>
</table>

<sub>As of December 2026, from the linked pages. The other emulators include Google Play; here you [add it yourself](#get-started).</sub>

## Help

<details>
<summary><strong>Android does not start</strong></summary>
<br>

1. Turn on virtualization in the BIOS or UEFI. It is called Intel VT-x, AMD-V or SVM.
2. Open **Turn Windows features on or off**, select **Windows Hypervisor Platform** and restart the PC.
3. If it still fails, open an [issue](../../issues/new/choose) and attach `data-aosp\logs\engine.log`. The file can contain
   folder names from your PC, so look through it first.

</details>

<details>
<summary><strong>A game is slow</strong></summary>
<br>

- Close programs that use a lot of memory or processor time.
- Choose a lower resolution in **Settings > Display**.
- Press <kbd>F4</kbd> while the game runs to see what limits it.
- Give an ARM64 game a moment at its first start, because it is translated for your PC.

</details>

<details>
<summary><strong>A game does not open or asks for Google Play</strong></summary>
<br>

Google Play is not included, but you can [add it](#get-started). Games that only run on certified devices may still not
start or may not let you sign in.

</details>

Something else? [Open an issue](../../issues/new/choose).

## Privacy

No account, and no usage data leaves your PC unless you say yes. Usage statistics and update checks are separate and off by default,
and **everything works the same without them**.

<details>
<summary><strong>What is sent if you say yes</strong></summary>
<br>

- **Once:** The date and time of your yes and the version of the text you agreed to, as a record of the consent.
- **At most once a day, at a later start:** CPU and GPU model, a RAM range (up to 8 GB, over 8 through 16 GB, or over
  16 GB) and how long the window was in front (under 15, 15–59, 60–119 or 120+ minutes).

The question and the settings show the models and the RAM range that your PC would send. Unrecognized models fall back to
a brand or "other". A rare hardware combination may make your PC more recognizable. The server sees the IP address of the
connection and can infer your country.

No game names, dates, serial numbers, installation IDs or session IDs are in the report, and the record has no ID either.
Turning off sharing clears pending statistics. What was sent cannot be looked up by installation. If you have an old
installation ID, **Delete old statistics** sends it to request deletion of earlier statistics. Update checks compare the
versions on your PC.

</details>

## License

Free for personal, noncommercial use under its own [license](LICENSE.txt). The app itself is not open source.

**Open-source parts.** Android 17 is our own build of the [Android Open Source Project](https://source.android.com), with
our own home screen and configuration. It is not a build by Google or another Android distribution. The open-source code in
it and in the engine belongs to its authors and stays under their licenses. The
[Android release](../../releases/tag/eloz-android-17) holds the source code of the engine with our changes
(`eloz-engine-source.tar.xz`), the exact list of the AOSP sources (`eloz-sources.xml`) and all notices
(`THIRD-PARTY.txt`), with links to the source code of the Linux kernel, which is Google's own build, unchanged.

**Support.** [Donations](https://ko-fi.com/zncodex) and sponsors pay for the work. If they do not reach their goal, later
versions may show ads or cost money, as the license says.

<sub>Android and Google Play are trademarks of Google LLC. Firefox is a trademark of the Mozilla Foundation. The emulator is not affiliated with or endorsed by either of them.</sub>

<br>

<h2 align="center">Your keyboard is waiting.</h2>

<p align="center"><a href="../../releases/latest/download/eloz-windows-x64.zip"><img src="images/download.svg" alt="Download for Windows" width="300"></a></p>

<p align="center"><sub>In Albanian, <strong>e loz</strong> means “I’m playing it”. © 2026 zncodex</sub></p>
