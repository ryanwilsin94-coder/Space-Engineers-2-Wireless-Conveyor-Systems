# Wireless Conveyor Systems (WCS) — Installation Guide

**Version:** 1.0.0 · **Platform:** Windows / Steam · **Tested SE2 build:** 4.1.1.97

> **Release status:** This guide is prepared for the frozen 1.0.0 build. Public distribution remains pending clean-PC installation testing and asset redistribution clarification.

Wireless Conveyor Systems is an independent Space Engineers 2 community plugin that transfers materials between nearby grids without physical docking.

## 1. Before you start

- Install Space Engineers 2 through Steam and check that the game build matches the supported version.
- Back up any important worlds before installing or updating WCS.
- Close Space Engineers 2.
- Download WCS only from the authorised project release page. The software is unsigned; verify its checksum before running it. Do not disable security software.
- No Blender, VRAGE SDK, Visual Studio or other development tools are required by the packaged installer.

## 2. Download and install

1. Open the project's **Releases** section on GitHub.
2. Select **v1.0.0** and download `Wireless-Conveyor-Systems-1.0.0.zip`. Do not select GitHub's automatically generated source-code ZIP.
3. Right-click the downloaded ZIP and choose **Extract All**. Keep all extracted files together.
4. Open the extracted folder and double-click `Setup.cmd`.
5. Select **Install** in the setup menu. Follow the on-screen prompts and wait for installation to finish.

### Optional: verify the download

Download the accompanying `.sha256` file. In PowerShell, opened in the folder containing the ZIP, run:

```powershell
Get-FileHash -Algorithm SHA256 .\Wireless-Conveyor-Systems-1.0.0.zip
```

Compare the result with the published checksum. If the hashes do not match, do not run the installer.

## 3. Launch the game

1. Double-click `launch.cmd` in the extracted WCS folder.
2. Wait for Space Engineers 2 to open.
3. Create a new test world or open the settings for an existing world.
4. Enable the included WCS companion mod in the world's mod settings. It may appear under its retained internal project name, `WCS10Lab`.
5. Load the world.

Use the WCS launcher when you want the plugin active. Launching the game normally through Steam may not load the WCS plugin.

## 4. Your first wireless transfer

1. Open the build menu (G menu) and look under **Logistics** for **WCS Wireless Conveyors**.
2. Build a WCS block on each of two separate, powered grids. Connect each to cargo storage through its conveyor port.
3. Open the **Grid → WCS** terminal tab.
4. Enable wireless transfers on both blocks.
5. Set one block to **Send** and the other to **Receive**.
6. Enter the same network name on both blocks, including matching capitalisation (for example, `Base`).
7. Set a suitable range and transfer rate for each block, then select **Apply**.
8. Make sure the two grids are within the lower of their configured ranges and that the receiving cargo has free capacity.
9. Put materials into the sender's connected cargo. The receiver should begin receiving automatically.

No physical docking, alignment or parking key is required for WCS wireless transfers. The **Both** mode allows both sending and receiving, subject to the configured network rules.

## 5. Updating WCS

1. Back up important worlds and close the game.
2. Download and extract the new authorised release.
3. Run the new release's `Setup.cmd` and select **Update**.
4. Follow its prompts. Check the release notes for any game-build or save compatibility changes.
5. Launch with the new version's `launch.cmd` and verify settings in a test world before using an important save.

## 6. Uninstalling WCS

1. Back up any worlds containing WCS blocks. Removing the companion mod from a save may remove or affect those blocks.
2. Close the game.
3. Run `Setup.cmd` and select **Uninstall**.
4. Follow the prompts. Disable the companion mod in worlds where you no longer wish to use it.
5. Start the standard game through Steam.

## 7. Troubleshooting

| Problem | What to check |
| --- | --- |
| Installer cannot find SE2 | Confirm that SE2 is installed through Steam. Follow the installer prompts and check its displayed game path. |
| WCS tab is missing | Close the game and relaunch with WCS's `launch.cmd`. Confirm the installed plugin and supported game build. |
| Blocks do not appear | Check that the WCS companion mod is enabled for the world and search the Logistics category. |
| No materials transfer | Check power, wireless enablement, mode, exact network name, range, cargo connection, free receiver space, ownership and filter/stock rules. Apply settings. |
| A game update has stopped WCS working | Check the project's Releases section for a version supporting the new game build. Do not force an incompatible plugin to load. |
| Security software flags the unsigned installer | Stop and review the alert. Verify the downloaded source and checksum; do not bypass protection simply because the file is unsigned. |

If the issue continues, report it through GitHub **Issues**. Include the WCS version, SE2 build, a description of the problem, steps to reproduce it and relevant screenshots or logs. Remove personal information from logs before sharing.

## Compatibility and limitations

- **Single-player:** Tested.
- **Multiplayer:** Not yet verified.
- **Clean-PC installation:** Pending final acceptance testing.
- **Installer and plugin:** Unsigned.
- Future Space Engineers 2 updates may require a matching WCS update.

WCS is an independent community project and is not affiliated with or endorsed by Keen Software House.
