# Armatch

[日本語](README.ja.md)

A Unity Editor tool for synchronizing armature hierarchies with matching bone names and related avatar settings.

## Overview

- **Unity Version:** 6000.0.67f1
- **Menu:** `nur_ieren > Armatch`

## Features

- **Transform, Active, and Tag synchronization** — Synchronizes position, rotation, scale, active state, and tag based on matching bones. Transform, Active, and Tag can each be toggled independently.
- **PhysBone synchronization** — Synchronizes PhysBone, PhysBoneCollider, and other component settings, adding missing components.
- **Matching hierarchy value synchronization** — Copies BlendShape weights and object references to corresponding objects.
- **Modular Avatar component removal (enabled by default)** — When BlendShape synchronization is enabled, removes MA Blendshape Sync and MA Shape Changer components on the Target before synchronization. This removal is enabled by default and runs only when BlendShape synchronization is on.
- **Unmatched bone list** — Lists bones that exist only on the target side and protects Prefabs and referenced bones.

## How to use

1. Copy the files in this repository to `Assets/nur_ieren/Armatch` in your Unity project.
2. Open `nur_ieren > Armatch`.
3. Assign the reference armature and the target armature.
4. Select the settings you want to synchronize.
5. Click `Run` to apply the synchronization and generate the unmatched bone list.
6. If necessary, review the unmatched bone list and select the bones in the Hierarchy.

You can click `Refresh list only` to update the unmatched bone list without applying synchronization.

### Important notes

- Bones are matched primarily by name. If duplicate names exist, the tool attempts to match them by hierarchy path. If no exact path match is found, the candidate whose hierarchy path is closest to the Target bone's path is used and a warning is logged.
- During reference remapping, if a reference pointing into the reference scope has no counterpart on the Target, the reference is cleared (set to null). A warning is logged, and the change can be reverted with Undo.
- PhysBone-related components may be removed from the target when they are absent from the reference or when the reference contains fewer instances of the same component type.
- Other component types are not removed automatically.
- Unmatched bones are not automatically deleted. The tool only lists them.
- The same object cannot be assigned as both the reference and the target, and objects in a parent/child relationship cannot be used together; validation prevents execution in these cases.
- Changes are grouped into a single Undo operation, so the synchronization can be reverted with Ctrl+Z.
- Review the selected synchronization options before applying changes, especially when working with Modular Avatar components.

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
