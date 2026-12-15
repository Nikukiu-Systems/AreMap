[日本語](README.md) | [English](README.en.md)

**Map a world that stretches as far as you can explore.**

# AreMap

AreMap is a mapping tool that lets you view a game world from above.<br>
Open a Minecraft Java Edition save to see its generated and saved Overworld as a color-coded map of oceans, grasslands, deserts, and more.

No mods are required, and save data is opened read-only. AreMap supports Japanese and English.

> **AreMap is an unofficial Minecraft tool. It is not approved by or affiliated with Mojang or Microsoft.**

## Contents

- [Screen](#screen)
- [Main features](#main-features)
- [PNG export examples](#png-export-examples)
- [Requirements](#requirements)
- [Download](#download)
- [Official site and user guide](#official-site-and-user-guide)
- [Terms of Use and Bundled Software Licenses](#terms-of-use-and-bundled-software-licenses)
- [Biome name source](#biome-name-source)
- [Developer](#developer)

## Screen

<a href="docs/images/map-preview_01.webp"><img src="docs/images/map-preview_01.webp" alt="AreMap screen with menus, a pumpkin icon, and a red flag on the map" width="500"></a>

### Screen overview

- Title bar: displays the **application name and the open world name**.
- Menu bar: **File**, **Move**, **View**, **Language**, and **Help**.
- Main area: displays the **map**.
- Window: drag the edges to resize it. The visible map area changes with the window size.

### Map markers

- Pumpkin icon: the player's last saved position in the Overworld, when available.
- Flag: the world's initial spawn point. It is red by default; its color can be changed from the View menu.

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
- A world saved with Minecraft Java Edition 26.3

## Download

For Minecraft Java Edition 26.3 — Ver.1.0.0

### Setup version (EXE)

Follow the on-screen instructions to install.

**[[Download](https://github.com/Nikukiu-Systems/AreMap/releases/download/263-v1.0.0/AreMap263-1_0_0-Setup.exe)]**

### Portable version (ZIP)

No installation required. Extract it to a folder of your choice and use it from there.

**[[Download](https://github.com/Nikukiu-Systems/AreMap/releases/download/263-v1.0.0/AreMap263-1_0_0.zip)]**

- Both versions offer the same features and support Japanese and English.
- Neither distribution writes application-specific settings to the Windows Registry.

Corresponding source code for bundled third-party software is available on GitHub Releases.<br>
For previous versions and release information, visit **[[GitHub Releases](https://github.com/Nikukiu-Systems/AreMap/releases)]**.

## Official site and user guide

For instructions, the user guide, and product information, visit the [official product page](https://nsys.studiol.co.uk/software/aremap.html).

## Terms of Use and Bundled Software Licenses

See [LICENSE.txt](LICENSE.txt) for the terms of use. Keep the watermark visible when sharing or publishing map images.

Bundled third-party software is subject to its respective licenses. Corresponding source code is available as `AreMap263-1_0_0-ThirdPartySources.zip` from [GitHub Releases](https://github.com/Nikukiu-Systems/AreMap/releases). <br>
See `THIRD-PARTY-SOURCES.txt` and `runtime-portable/legal/` in the distribution for licenses and notices.

## Biome name source

The Japanese biome display names refer to the Java Edition biome ID list in the [Japanese Minecraft Wiki's Biome article](https://ja.minecraft.wiki/w/バイオーム#バイオームID).

## Developer

[Nikukiu-SYSTEMs / にくきぅSYSTEMs](https://nsys.studiol.co.uk/)
