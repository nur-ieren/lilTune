# lilTune

[日本語](README.ja.md)

A Unity Editor tool for batch-copying selected lilToon material settings.

## Overview

- **Unity Version:** 6000.0.67f1
- **Menu:** `nur_ieren > lilTune`

## Features

- **Search target materials** — Collects materials from a folder or a GameObject hierarchy.
- **lilToon-family shader support** — Recognizes lilToon materials and derived shaders.
- **Batch settings copy** — Copies shadow, rim shade, distance fade settings, and related shader keywords.
- **Preview and batch processing** — Lists target materials and displays progress with cancellation support.

## How to use

1. Copy the files in this repository to `Assets/nur_ieren/lilTune` in your Unity project.
2. Open `nur_ieren > lilTune`.
3. Choose folder-based or GameObject-based selection, then specify the target folder or GameObject.
4. Specify a template material that uses a supported lilToon-family shader.
5. Select the settings to copy:
6. Click `Preview` to review the target materials.
   - `Shadow settings`
   - `Rim Shade settings`
   - `Distance Fade settings`
   - `Also sync related ON/OFF keywords`
7. Click `Run Batch Overwrite` and confirm the operation.

### Important notes

- The template material is used as the source and is excluded from batch processing.
- Only the selected categories of shader properties are copied.
- Keyword synchronization applies only to keywords related to the selected categories (shadow / rim shade / distance fade). Keywords in unselected categories keep their current ON/OFF states. Keyword synchronization alone cannot run the batch: at least one of Shadow, Rim Shade, or Distance Fade must be selected.
- Properties that do not exist on a target material are skipped. Color, Vector, Float, Range, Int, and Texture properties are copied.
- In GameObject mode, only materials assigned to MeshRenderers and SkinnedMeshRenderers are collected.
- In GameObject mode, renderers on objects tagged `EditorOnly` and their descendants are excluded.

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
