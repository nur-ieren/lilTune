# lilTune

[日本語](README.ja.md)

A Unity Editor tool for batch-copying selected lilToon material settings.

## Concept

lilTune was created to simplify repetitive material configuration when working with avatars.

When an avatar uses multiple materials, manually adjusting shadow, rim shade, and distance fade settings across each material can be time-consuming.

This tool lets you select a template material and copy the settings you need to multiple target materials in one operation.

## Overview

- **Unity Version:** 2022.3.22f1 (also expected to work on 6000.0.67f1)
- **Menu:** `nur_ieren > lilTune`
- **Display Languages:** Japanese / English

## Features

- **Multiple Target Selection Methods** — Find materials by specifying a folder or a GameObject hierarchy.
- **Recursive Folder Search** — Optionally include materials in subfolders.
- **GameObject Hierarchy Search** — Collect materials assigned to MeshRenderers and SkinnedMeshRenderers, with an option to include inactive objects.
- **lilToon Family Support** — Recognizes lilToon materials and supported derived shaders, including Uzumore Shader.
- **Shadow Settings** — Copies matching shadow-related shader properties.
- **Rim Shade Settings** — Copies matching rim shade shader properties.
- **Distance Fade Settings** — Copies matching distance fade shader properties.
- **Keyword Synchronization** — Optionally synchronizes related shader keywords while preserving unrelated keywords.
- **Preview** — Lists the materials found before applying changes.
- **Progress and Cancellation** — Displays a progress bar during batch processing and allows the operation to be canceled.
- **Detailed Logs** — Reports the materials processed and the results of the operation. This per-material log can be turned off with the verbose log option.
- **Undo Support** — Records material changes for Unity's Undo system.
- **Bilingual Interface** — Switches between Japanese and English, with the selected language saved in EditorPrefs.

## How to use

1. Open `nur_ieren > lilTune`.
2. Choose either folder-based selection or GameObject-based selection.
3. Specify the target folder or GameObject.
4. If using a folder, choose whether to include subfolders.
5. If using a GameObject, choose whether to include inactive renderers.
6. Assign a template material that uses a supported lilToon-family shader.
7. Select the settings to copy:
   - Shadow
   - Rim Shade
   - Distance Fade
   - Related ON/OFF shader keywords
8. Optionally turn off the verbose log if there are many materials.
9. Click `Preview (check target materials)` to review the materials that will be processed.
10. Click `Run Batch Overwrite` and confirm the operation.

You can switch the interface language between Japanese and English using the toolbar at the top of the window.

### Important notes

- The template material is used as the source and is skipped during batch processing. The preview list includes the template material, so the number of materials actually updated is one less when the template is among the targets.
- Only the selected categories of shader properties are copied.
- Properties that do not exist on a target material are skipped. Shader properties of unsupported types (such as Int) are also skipped.
- When keyword synchronization is enabled, unrelated shader keywords are preserved. In the current version, keywords related to shadow, rim shade, and distance fade are synchronized as a group, regardless of which property categories are selected.
- In GameObject mode, only materials assigned to MeshRenderers and SkinnedMeshRenderers are collected.
- In GameObject mode, renderers on objects tagged `EditorOnly` and their descendants are excluded.
- Unsaved material instances are excluded from GameObject-based processing.
- Canceling an operation stops further processing, but materials already updated remain changed.
- Back up your project before running a large batch operation.

## Author

- nur_ieren
- vor_ges

## License

This project is distributed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) (SPDX: `PolyForm-Noncommercial-1.0.0`).

- Noncommercial use, modification, and redistribution are permitted for personal use, hobbies, research, educational institutions, nonprofit organizations, and public institutions.
- Commercial use, including use for business purposes by companies, is not permitted.
- When redistributing this software, you must include a copy of the license terms (or the URL above) and the following `Required Notice` line.
- This is a source-available license, not an open-source license as defined by the Open Source Initiative (OSI).

`Required Notice: Copyright (C) 2026 vor_ges and nur_ieren`
