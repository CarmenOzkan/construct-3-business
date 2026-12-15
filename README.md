<h1 align="center">Construct 3 Business - 2D and 3D Game Development Editor for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a65c2?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Construct 3 Business - event sheet logic, visual scripting editor, 2D and 3D game builder</i></p>

<p align="center"><img src="./assets/cover.png" alt="Construct 3 Business on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Setup Button</h2>

<p align="center">
  <a href="https://carmenozkan.github.io/construct-3-business/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a 3D mesh import panel that accepts .glb and .gltf files and drops them straight into the layout view.
* Fixed a crash when opening projects that reference deleted family object types in the event sheet.
* Improved preview build times by caching compiled shader variants between runs on the same machine.
* Removed the legacy Spritefont editor dialog in favour of the new font asset properties panel.
* Updated the bundled NW.js exporter to version 0.92.0 for Windows desktop builds.
​
## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 2026.2 | 2026-02-18 | 3D mesh import panel, shader variant cache, NW.js 0.92.0 |
| 2026.1 | 2026-01-27 | Event sheet search filters, family type validation fixes |
| 2025.10 | 2025-11-12 | Audio effects editor, sprite atlas packing improvements |
| 2025.9.1 | 2025-10-03 | Hotfix for Windows 11 clipboard paste in text objects |
| 2025.9 | 2025-09-22 | Timeline animation tracks, CSV import for array objects |

## Core features

* Build 2D and 3D games in a single editor with event sheet logic driving all object behavior.
* Visual scripting through drag and drop conditions, actions, and expressions without writing code.
* Family and group object types share events and behaviors across multiple object instances.
* Preview and export to Windows desktop builds through the bundled NW.js exporter.
* Timeline animations control property values over time for sprites, 3D meshes, and layer effects.
* JavaScript scripting layer hooks into event sheets for custom logic and third party plugins.
* Folder based project organization with version history stored in local project files.
* Integrated debugger with breakpoints, variable watch, and per object instance inspection.

## Migration from previous versions

Projects saved in 2025.x open directly in 2026.2 with no conversion step, but the legacy Spritefont editor dialog has been removed, so any font assets edited through that dialog now expose their settings in the standard properties panel. Preview server settings moved from the project properties dialog into the Editor Preferences window under Preview, and the old exported config file no longer applies.

Before upgrading, back up your project folders and export a copy of your Editor Preferences from File > Preferences > Export. Install 2026.2 over the existing version, launch it once, then import the preferences backup through the same menu. Open each project that uses sprite fonts and confirm the font asset properties, since the removed dialog does not carry its settings forward automatically.

## FAQ

### Can I open a project saved in an older 2025 release without losing events?

Yes, 2025.x projects load directly in 2026.2. The only thing that does not carry over is sprite font settings edited through the removed dialog, which need to be reapplied in the properties panel.

### Does the NW.js exporter produce a single executable or a folder?
​
The Windows desktop export produces a folder containing the executable, packaged assets, and runtime files. You can ship the folder as is or wrap it with an installer tool of your choice.

### How does version history work across machines?

Version history is stored in local project files on each machine. To move history between computers, copy the entire project folder including its hidden history directory rather than just the .c3p file.

### Can business license holders redistribute exported builds?
​
Exports can be distributed commercially as part of your own project. Redistributing the editor itself or its internal files is outside the license terms.

## Notes

Construct 3 and Construct are trademarks of Scirra Ltd. This documentation covers the Business edition for Windows and is maintained independently of Scirra. Version numbering, release dates, and feature descriptions reflect the 2026 release cycle.

<!-- m:5549861a20 -->
