<p align="center">
  <img src="https://raw.githubusercontent.com/khalil9632/night-gamers-launcher-releases/media/banner.png" width="100%" alt="Night Gamers">
</p>

<h1 align="center">Night Gamers</h1>

<p align="center">
  <strong>A Windows build for Grand Theft Auto VI</strong><br>
  Desktop launcher · DirectX 12 runtime · In-game performance tools
</p>

<p align="center">
  <a href="https://github.com/khalil9632/night-gamers-launcher-releases/releases/latest"><img alt="Latest stable release" src="https://img.shields.io/github/v/release/khalil9632/night-gamers-launcher-releases?label=STABLE&color=9d57e9&labelColor=241934"></a>
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-7354d8?labelColor=241934">
  <img alt="Signed updates" src="https://img.shields.io/badge/Updates-Ed25519-36ba99?labelColor=241934">
</p>

<p align="center">
  <a href="https://github.com/khalil9632/night-gamers-launcher-releases/releases/latest/download/NightGamers-Setup.exe"><img alt="Download Windows installer" src="https://img.shields.io/badge/Download_Windows_Installer-8836D8?style=for-the-badge"></a>
  &nbsp;
  <a href="https://github.com/khalil9632/night-gamers-launcher-releases/releases/latest/download/NightGamers-win64.zip"><img alt="Download portable ZIP" src="https://img.shields.io/badge/Portable_ZIP-392554?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> &nbsp; · &nbsp;
  <a href="#graphics-and-performance">Graphics</a> &nbsp; · &nbsp;
  <a href="#saves-and-mods">Saves &amp; mods</a> &nbsp; · &nbsp;
  <a href="#updates">Updates</a> &nbsp; · &nbsp;
  <a href="https://github.com/khalil9632/night-gamers-launcher-releases/releases/latest">Release notes</a>
</p>

We develop the Night Gamers interface, in-game overlays and update system together. Each Windows release pairs the launcher with a tested runtime, so the graphics settings you choose before launch are easy to check and adjust while you play.

<p align="center">
  <a href="https://raw.githubusercontent.com/khalil9632/night-gamers-launcher-releases/media/play.png"><img src="https://raw.githubusercontent.com/khalil9632/night-gamers-launcher-releases/media/play.png" width="94%" alt="Play screen with Smart Optimization, console profiles, resolution and upscaling controls"></a><br>
  <sub>Night Gamers for Windows · Play screen with an example hardware profile</sub>
</p>

## Quick start

**You’ll need your own game files.** Night Gamers is an independent community project and is not affiliated with Rockstar Games or Take-Two Interactive.

1. **Install Night Gamers.** Run the [Windows installer](https://github.com/khalil9632/night-gamers-launcher-releases/releases/latest/download/NightGamers-Setup.exe) or extract the [portable ZIP](https://github.com/khalil9632/night-gamers-launcher-releases/releases/latest/download/NightGamers-win64.zip) into a writable folder. For the portable edition, open `NightGamers-launcher.exe` and keep `NightGamers.exe` beside it.
2. **Select your game.** Confirm the folder the launcher finds or browse to it manually. Open **System** to install any missing runtime components.
3. **Choose a starting point.** Click **Smart Optimization** to apply settings based on your hardware. Click it again to restore your previous settings.
4. **Prepare shaders.** Start preparation from **Play** and follow the progress in the bottom bar. You can explore the launcher while it runs. Select **Play when ready** to start automatically.

## Graphics and performance

| Control | What to try |
| --- | --- |
| **Graphics preset** | Start with **Balanced**. Choose **Quality** for image detail, or **Performance** and **Max FPS** to prioritize frame rate. |
| **Console profile** | **Series S** uses less video memory. **Series X** shows more detail when your GPU has room for it. |
| **Upscaling** | Compare the game's default TAAU with DLSS, FSR or XeSS. Available options depend on your GPU and installed components. |
| **Frame generation** | Choose a supported multiplier separately from your upscaler. Check the active mode in the game. |
| **Shader cache** | Open **Settings → Shaders** to inspect cache size, check free space or run preparation again. |

### Tune a scene without leaving the game

Press <kbd>F9</kbd> to check FPS, frame time and 1% lows. Press <kbd>F10</kbd> to open graphics, display, controller and key binding settings.

For a useful comparison, keep the camera in the same spot and change one option at a time. If average FPS looks good but movement still feels uneven, watch the frame time and 1% lows as you move through the scene.

## Saves and mods

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/khalil9632/night-gamers-launcher-releases/media/saves.png"><img src="https://raw.githubusercontent.com/khalil9632/night-gamers-launcher-releases/media/saves.png" alt="Night Gamers save library and story progress presets"></a>
      <h3>Save library</h3>
      Pick from 11 saves covering story progress, chapters, missions and a modified starter. The launcher backs up your current progress before an import and keeps your settings.
    </td>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/khalil9632/night-gamers-launcher-releases/media/mods.png"><img src="https://raw.githubusercontent.com/khalil9632/night-gamers-launcher-releases/media/mods.png" alt="Night Gamers Mod Menu, Arabic translation and Spotify integration"></a>
      <h3>Optional packages</h3>
      Install the Night Gamers Mod Menu, Arabic game translation or Spotify radio integration individually. Close the game before installing or removing a package.
    </td>
  </tr>
</table>

The launcher includes English and Arabic menus with right-to-left navigation. The Arabic game translation is a separate package under **Mods**.

## Updates

Close the game, then select **Updates → Check for updates → Update → Install Night Gamers & Restart**. Keep your current installation folder to preserve saves, preferences, mods and compatible shader caches.

<details>
<summary><strong>Why did I get a full download instead of a small patch?</strong></summary>

The upgrade from v1.1.0 to v1.1.1 installs delta support through a full download. From v1.1.1 onward, the launcher can fetch just the changes when a patch exists for your installed version. If a required file differs or the patch fails verification, the launcher downloads the full ZIP.

</details>

<details>
<summary><strong>Why do the launcher and in-game version numbers differ?</strong></summary>

A launcher update can ship with the same game runtime. For example, launcher v1.1.1 keeps runtime v1.1.0. Seeing v1.1.0 in the in-game overlay is expected for that release.

</details>

<details>
<summary><strong>How do I check a download?</strong></summary>

The updater checks the Ed25519 signature on the release manifest and compares the package against its SHA-256 digest. A delta must rebuild the same ZIP as the full download before installation.

For a manual download, open PowerShell in the download folder and run `Get-FileHash .\NightGamers-Setup.exe -Algorithm SHA256`. Compare the result with the installer entry in [SHA256SUMS.txt](https://github.com/khalil9632/night-gamers-launcher-releases/releases/latest/download/SHA256SUMS.txt) for the same release.

</details>

<details>
<summary><strong>Which files should I download from GitHub?</strong></summary>

Choose **NightGamers-Setup.exe** for a standard installation or **NightGamers-win64.zip** for a portable copy. You only need one. GitHub’s automatic source archives for the stable releases contain the release page README.

</details>

---

<p align="center">
  <strong>Night Gamers</strong><br>
  <a href="https://github.com/khalil9632/night-gamers-launcher-releases/releases/latest">Latest stable build</a> &nbsp; · &nbsp;
  <a href="https://github.com/khalil9632/night-gamers-launcher-releases/releases">Release history</a> &nbsp; · &nbsp;
  <a href="https://github.com/khalil9632/night-gamers-launcher-releases/releases/latest/download/SHA256SUMS.txt">Checksums</a>
</p>

