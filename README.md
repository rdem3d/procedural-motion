# Procedural Motion · Node Edition

**[Download Node Edition 0.9.0-rc.39 (ZIP)](https://github.com/rdem3d/procedural-motion/releases/download/v0.9.0-rc.39/Procedural-Motion-Node-Edition-0.9.0-rc.39-Installer-R2-Docs.zip)** · [Release notes](https://github.com/rdem3d/procedural-motion/releases/tag/v0.9.0-rc.39)

The guides and examples below are paths inside the extracted Node Edition ZIP.

**0.9.0-rc.39 · DIST06** · Release candidate for Cascadeur
[Русский](README_RU.md)

What's new since Classic (`docs/CHANGELOG.md`) · User guide (`docs/USER-GUIDE.en.md`) · Known limitations (`docs/KNOWN-LIMITATIONS.md`)

Build a camera drift from a slow wave and a little noise. Animate its strength, route the result to one or more axes, then inspect the motion before writing to a scene.

**Upgrading from Classic 0.8.0**
The installer backs up the recognized Classic plugin, then replaces its panel, command and startup hook in this Cascadeur installation. Keep your user preset files. Open **Preset Library → Legacy User** to insert a compatible Classic v1 preset as a group. To keep an editable Node Edition copy, right-click the group and choose **Save As User Preset**.

**From Classic to nodes.** One wave can drive several outputs. Delay just one branch, key its strength, then compare the result with your original animation. Animation Input is preview-only: an output fed by it cannot write to the scene. The installer does not import archived preset folders.

![Camera drift graph, rotation curve and 3D preview](images/camera-en.png)

Open the offline handbook (`START_HERE.html`)

## Install or update

**Installer R2 · panel rc.39**
Upgrade directly from rc.37 or rc.38, including installations with backups of retired modules. The installer verifies earlier originals and keeps them under `original` in the installation archive, including after uninstall. Keep the installation record and backups if verification fails. Existing rc.39 installations need no update.

1. Save your work and quit Cascadeur. Extract **the whole ZIP** into a writable folder. Keep `payload`, the installer and the scripts together.
2. Install **Python 3.9 or later** on your computer if needed. Run the file for your platform from the extracted folder.

| Platform | Install or update | Remove Node Edition |
| --- | --- | --- |
| Windows | `Install.bat` | `Uninstall.bat` |
| macOS | `./Install.command` | `./Uninstall.command` |
| Linux | `sh ./install.sh` | `sh ./uninstall.sh` |

**3.** Select your Cascadeur installation. If prompted for a path, choose its Python scripts folder containing `models` and `scripts/animation_scripts`, usually `resources/scripts/python`. You can pass `--scripts-root "PATH"` to a wrapper.

**4.** Restart Cascadeur. Choose **Scripts → Animation Scripts → Procedural Motion (Node Edition)**. On macOS you can also use **⌥⇧E**. Check for **0.9.0-rc.39 [DIST06]** in the footer.

To update, run the new installer against the same directory. To remove the plugin, close Cascadeur and run the matching uninstaller from the package you installed. Keep the ZIP for that purpose. Your projects, presets and settings stay in place. Uninstalling Node Edition leaves Classic in the backup.

## Your first minute

1. Choose **Project → Open** and open camera-drift.pmgraph (`examples/camera-drift.pmgraph`). Save your current project first.
2. Select the rightmost **Object Output**. Press **T** over the graph to frame a selection. Clear the selection and press **T** for the whole graph. Select the output again for the 3D preview.
3. Press **Space** in the panel. Lower the Noise amplitude to smooth out the shake. Change Rotation Gain in Transform to scale the combined motion.
4. Use **Save As** for your version. You can do all of this with the output unbound.

**Before Apply** · Save a new scene copy and your graph separately. Check the bound object or controller, space (Object, Global or Manipulator where available), FPS, frame range, enabled Position/Rotation/Scale axes and strength. Confirm the Animation Stack is empty. Review the actual write frames and mode. Inspect playback on both sides afterwards.

**Selected Keys Only** writes to eligible existing keys. Zero-effect frames can be skipped. **Fix Interpolation** can write between keys. Cascadeur can recalculate poses outside the write range in either mode. Use a fresh Review after any edit.

For a quick check, watch the same section at 1× before and after Apply. Include the previous and next poses. For a two-pass rig, undo Rotation and then Position in Cascadeur. Check the evaluated pose, not just the key markers. If it differs, return to your saved copy. Graph Undo only changes the graph.

## Choosing a workflow

| Goal | Start here |
| --- | --- |
| Vary intensity over time | Add parameter keys and use the curve editor (`docs/USER-GUIDE.en.md`). |
| Put a burst on a separate axis | Open layered-motion.pmgraph (`examples/layered-motion.pmgraph`). |
| Add a reusable group | Paste the text of Exhausted-Character.clipboard.json (`examples/Exhausted-Character.clipboard.json`) on the canvas. |
| Inspect existing animation | Native curves and Animation Input are read-only. An output that depends on Animation Input cannot Apply. |
| Exchange or generate graphs | Node reference (`docs/NODES.md`) · Formats (`docs/GRAPH-FORMATS.md`) · Python API (`docs/PYTHON-API.md`) · Graph authoring (`docs/AGENT-SKILL.md`) |

## Compatibility and feedback

The reference host is **Cascadeur 2026.3.2 on macOS**. This package includes Windows and Linux installers. In-app behavior on those platforms still needs verification. Apply requires base animation with an empty Animation Stack. See limitations (`docs/KNOWN-LIMITATIONS.md`) before testing rigs.

[Report an issue](https://github.com/rdem3d/procedural-motion/issues) with your OS, Cascadeur version, plugin build, steps, selected channels, range, expected result and actual result. Remove personal data before attaching files. [Discuss on Discord](https://discord.com/channels/553166696916189184/1557580375968972943).

Independent community plugin by RDEM3d. Distribution and third-party notices (`docs/LICENSE.md`) · [Classic 0.8.0 Community Beta](https://github.com/rdem3d/procedural-motion/releases/tag/v0.8.0-beta)

Tested on macOS in Cascadeur 2026.3.2: Installer R2 upgraded rc.37 to rc.39, the panel opened, four active Classic presets loaded as groups, and Camera and Rig Apply were exercised with native Undo. Classic was already inactive on this installation, so this run did not test its removal.
