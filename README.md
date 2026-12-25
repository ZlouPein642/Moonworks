# Moonworks — Surface Loader and Map Editor

An independent Windows exterior map editor and loader for **Lethal Company v81**, by ZlouPein.

[Download official builds](https://github.com/ZlouPein642/Moonworks/releases)

## Features
- Edit exterior terrain, objects, groups and native assets. The searchable bilingual catalog has 7,302 descriptors; some entries are non-placeable or unclassified.
- Add water, mud, hazard zones, point lights, spotlights and emissive shapes.
- Configure stock fog and native random exterior props on supported moons.
- Optional Reactor Afterlight door-indicator preview and verified mounting anchors. No Afterlight dependency is required.

## Installation
Windows 10/11 x64, Steam Lethal Company v81 and BepInEx 5.4.23.5. WebView2 is required by the editor. Extract the release ZIP, launch `Moonworks-Editor.exe`, and place `Moonworks.SurfaceLoader.dll` in `BepInEx/plugins/Moonworks/`. Choose your game path and use **Build for game** to install your `.moonmap.zip`. Keep `.moonproject.json` for further editing.

## Compatibility
The editor does not require Unity Editor. Game view approximates HDRP; protected or unsupported native objects cannot all be edited. Local single-player LAN is the main tested environment. Online synchronization is experimental and opt-in. New authoring features have passed offline and editor checks; verify your maps in-game.

**RU:** Редактор и загрузчик находятся в ZIP в разделе Releases. Рабочие проекты и игровые архивы сохраняются отдельно.

This is the official binary distribution repository, not an open-source license grant. See the original license and third-party notices in the release ZIP. No personal projects, media or game installation files are included. Independent fan project, not affiliated with the game developer.
