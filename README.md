# Wireless Conveyor Systems

**1.0.0 · Frozen private build · Windows · Space Engineers 2 on Steam · Single-player prototype**

Move materials between powered grids without docking. A transmitter can pull stock from connected cargo, send it across a wireless link and deliver it to storage on the other grid.

[Installation and updates](docs/INSTALL.md) · [Compatibility](docs/COMPATIBILITY.md) · [Known limitations](docs/KNOWN-LIMITATIONS.md) · [Changelog](CHANGELOG.md)

> **Unofficial modification.** This project modifies Space Engineers 2 using Keen Software House's prototype tooling. Space Engineers 2 belongs to Keen Software House s.r.o. This free prototype is for licensed players only. See [Keen's SE2 EULA](https://2.spaceengineersgame.com/eula/), including the modding provisions and section 9A on original plugins.

## Before you run it

This is a prototype plugin, not part of the game. A plugin is code that runs inside Space
Engineers 2 with the same access to your PC as any program you start, and it is not signed or
checked by anyone. Only run it if you trust the person who gave you this zip, and back up any
save you care about first.

**The installer and plugin are unsigned. Multiplayer compatibility is unverified.** Use a disposable single-player world. Never enable two versions of this block project in one world.

## Start playing

Use the Windows release package. The repository source archive is for developers. [Gameplay acceptance](docs/ACCEPTANCE.md) is complete. Keep this package private pending clean-PC testing and redistribution clarification. See the [release notes](RELEASE_NOTES.md), [clean-PC checklist](docs/CLEAN-PC.md) and [build instructions](docs/BUILD.md).

Installation
1. Download the latest WCS release ZIP.
2. Extract the entire ZIP into a folder.
3. Double-click launch.cmd.
4. Enable Wireless Conveyor Systems in your world's Mods menu.
WCS automatically installs the required files on first launch. No developer tools or separate installation steps are required.
Updating
Close SE2, extract the new release and run Setup.cmd. Select 2 – Update.
Uninstalling
Close SE2, run Setup.cmd and select 3 – Uninstall.

## Choose a transmitter

| Variant | Width | Default range | Default total rate |
|---|---:|---:|---:|
| Compact | 0.5 m | 25 m | 50 kg/s |
| Standard | 1.5 m | 100 m | 250 kg/s |
| Industrial | 2.5 m | 250 m | 1,000 kg/s |

The shorter range and lower rate govern each pair. Additional peers share a block's total rate. Network names are case-sensitive. **Both** follows deterministic routing rules to avoid bouncing stock between grids.

**Show advanced settings** opens filters, per-item reserves, receiver ceilings and priorities. Enter stock in units and transfer rates in kg/s. Use a decimal point without thousands separators. A blank receiver ceiling is unlimited.

## Credits

Built with [Keen's Prototype Engineers skill](https://github.com/KeenSoftwareHouse/Se2PrototypeHubandSkill) and [Harmony](https://github.com/pardeike/Harmony). The ZIP includes the dependency notices and licence texts in **Files**. The [source notices](licenses/NOTICE.txt) are also available here. No game installation, developer tools or third-party middleware runtimes are supplied.


