[日本語](README.md) | [English](README.en.md)

**Helping you find your way in the world.**

# A Tool for Mapping “That”

(...or “AreMap” for short)

AreMap is a mapping tool that lets you view “that game's” world from above.<br>
Open world data stored in a Minecraft Java Edition save to display the Overworld as a color-coded map.

No mods are required. You can export the visible map area or the entire map as a PNG image. AreMap supports Japanese and English.

> **AreMap is an unofficial Minecraft tool. It is not approved by or affiliated with Mojang or Microsoft.**

## Contents

- [World data](#world-data)
- [Screen](#screen)
- [Main features](#main-features)
- [PNG export examples](#png-export-examples)
- [Requirements](#requirements)
- [Download](#download)
- [Official site and user guide](#official-site-and-user-guide)
- [Terms of Use and Bundled Software Licenses](#terms-of-use-and-bundled-software-licenses)
- [Biome name source](#biome-name-source)
- [Developer](#developer)

## World data

AreMap treats world data as read-only and is designed to prioritize Minecraft's operation and data preservation. It does not modify Minecraft itself or world data.

The map is not a real-time view; it displays the world as of the latest saved data. If loading fails, for example during Minecraft's automatic saving, wait about a minute and try again.

PNG images can be saved in the application's default folder or in a location of your choice. To prevent accidental overwrites, images cannot be saved inside a world save folder.<br>
Back up your world before migrating it to another Minecraft version.

## Screen

<a href="docs/images/map-preview_01.webp"><img src="docs/images/map-preview_01.webp" alt="AreMap screen with menus, a pumpkin icon, and a red flag on the map" width="500"></a>

### Screen overview

- Title bar: displays the **application name and the open world name**.
- Menu bar: **File**, **Navigate**, **View**, **Language**, and **Help**.
- Main area: displays the **map**.
- Window: drag the edges to resize it. The visible map area changes with the window size.

### Map markers

- Pumpkin icon: the player's last saved position in the Overworld, when available.
- Flag: the world's initial spawn point. It is red by default; its color can be changed from the View menu. AreMap264 restores the selected color the next time you start the application.

## Main features

| Feature | Description |
| --- | --- |
| Open a world | Choose a save and display its Overworld terrain.<br>The map initially centers on the player's last saved position when available; otherwise, or if the player is in another dimension, it centers on the initial spawn point. |
| Move and zoom | Left-drag to move around the map.<br>Use the mouse wheel to change the zoom level. |
| Jump to coordinates | Enter X and Z coordinates to move to a location.<br>Coordinates not stored in the save data cannot be opened. |
| Reload a world | Reload the latest data saved by Minecraft and update the map without restarting the application. |
| Save a map as PNG | Save the visible area or the entire map as a PNG image. |

## PNG export examples

<table>
  <thead><tr><th>Visible area</th><th>Entire map</th></tr></thead>
  <tbody>
    <tr>
      <td align="center"><a href="docs/images/map-export-view.webp"><img src="docs/images/map-export-view.webp" alt="Map exported from the visible area" width="320"></a></td>
      <td align="center"><a href="docs/images/map-export-full.webp"><img src="docs/images/map-export-full.webp" alt="Exported image of the entire map" width="320"></a></td>
    </tr>
    <tr><td colspan="2" align="center">Click an image to view it at full size.</td></tr>
  </tbody>
</table>

## Requirements

- Windows 11
- AreMap264: a world saved with a Minecraft Java Edition 26.3, 26.4, or 26.4.1 release
- AreMap263: a world saved with Minecraft Java Edition 26.3

AreMap264 may also load other 26.x releases provisionally after you review the warning and agree to continue. Map accuracy is not guaranteed, and loading may take longer because the disk cache is not used.<br>
Snapshots, worlds whose versions cannot be determined, and world data from versions outside the 26.x series cannot be opened.

## Download

### AreMap264 Ver.1.0.0

Supports Minecraft Java Edition 26.3, 26.4, and 26.4.1 releases.

Please review the [AreMap264 terms of use](LICENSE.txt) before downloading. By downloading from the links below, you agree to the terms of use.

The AreMap264 links will be available after the official release.

- **[[Setup version (EXE)](https://github.com/Nikukiu-Systems/AreMap/releases/download/264-v1.0.0/AreMap264-1_0_0-Setup.exe)]**
- **[[Portable version (ZIP)](https://github.com/Nikukiu-Systems/AreMap/releases/download/264-v1.0.0/AreMap264-1_0_0.zip)]**
- [Corresponding source code for bundled software](https://github.com/Nikukiu-Systems/AreMap/releases/download/264-v1.0.0/AreMap264-1_0_0-ThirdPartySources.zip)

### AreMap263 Ver.1.0.0

Supports Minecraft Java Edition 26.3.

Please review the [AreMap263 terms of use](https://github.com/Nikukiu-Systems/AreMap/blob/263-v1.0.0/LICENSE.txt) before downloading. By downloading from the links below, you agree to the terms of use.

#### Setup version (EXE) <span style="color: red; font-weight: normal;">Recommended!</span>

Follow the on-screen instructions to install it in a location of your choice.<br>
A desktop shortcut is created to launch the application.

**[[Download](https://github.com/Nikukiu-Systems/AreMap/releases/download/263-v1.0.0/AreMap263-1_0_0-Setup.exe)]**

#### Portable version (ZIP)

No installation required. Extract it to a folder of your choice and use it from there.

**[[Download](https://github.com/Nikukiu-Systems/AreMap/releases/download/263-v1.0.0/AreMap263-1_0_0.zip)]**

- Both versions offer the same features and support Japanese and English.
- Neither distribution writes application-specific settings to the Windows Registry.

Corresponding source code for bundled third-party software is available on GitHub Releases.<br>
For previous versions and release information, visit **[[GitHub Releases](https://github.com/Nikukiu-Systems/AreMap/releases)]**.

## Official site and user guide

For instructions, the user guide, and product information, visit the [official product page](https://nsys.studiol.co.uk/software/aremap.html).

## Terms of Use and Bundled Software Licenses

See the terms of use for [AreMap264](LICENSE.txt) or [AreMap263](https://github.com/Nikukiu-Systems/AreMap/blob/263-v1.0.0/LICENSE.txt), as applicable. Keep the watermark visible when sharing or publishing map images.

Bundled third-party software is subject to its respective licenses. Corresponding source code is available from each version's GitHub Release.<br>
See `THIRD-PARTY-SOURCES.txt` and `runtime-portable/legal/` in the distribution for licenses and notices.

## Biome name source

The Japanese biome display names refer to the Java Edition biome ID list in the [Japanese Minecraft Wiki's Biome article](https://ja.minecraft.wiki/w/バイオーム#バイオームID).

## Developer

[Nikukiu-SYSTEMs / にくきぅSYSTEMs](https://nsys.studiol.co.uk/)
