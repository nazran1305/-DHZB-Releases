# DHZB Android Installation Guide

Complete installation guide for Distant Horizons Android Bridge (DHZB).

**Developer:** Dirt ice

---

## 1. Requirements

Before installing DHZB, make sure you have:

| Component | Requirement |
|---|---|
| Minecraft | 1.21.5 |
| Distant Horizons | 3.5.0 |
| Java | 21 or newer |
| Android Architecture | ARM64 |
| Mod Loader | Fabric or NeoForge |
| DHZB | 0.2.0 Beta |

> [!WARNING]
> DHZB is experimental software. Compatibility with devices and configurations outside the tested environment is not guaranteed.

## 2. Download DHZB

Download the official release:

[**DHZB GitHub Releases**](https://github.com/nazran1305/-DHZB-Releases/releases)

Choose the correct file:

| Mod Loader | File |
|---|---|
| Fabric | `DHZB-Fabric-0.2.0.jar` |
| NeoForge | `DHZB-NeoForge-0.2.0.jar` |

> [!IMPORTANT]
> Use only the build that matches your Minecraft mod loader.

## 3. Install Required Mods

Make sure the following components are installed:

- Minecraft Java Edition 1.21.5.
- Distant Horizons 3.5.0.
- Fabric Loader or NeoForge.
- Java 21 or newer.

DHZB is a compatibility bridge and does not replace Distant Horizons.

## 4. Install DHZB

1. Download the appropriate DHZB JAR.
2. Open your Android Minecraft Java launcher.
3. Open the Minecraft instance or game directory.
4. Find the `mods` folder.
5. Put the DHZB JAR inside the `mods` folder.
6. Make sure Distant Horizons is also installed.
7. Launch Minecraft.

## 5. Android Launcher Notes

DHZB is intended for Android ARM64 environments.

Possible launcher environments include:

- Zalith Launcher.
- Other Android launchers capable of running Minecraft Java Edition.

> [!NOTE]
> Launcher compatibility is not guaranteed. Different launchers may handle native libraries differently.

## 6. Verify Installation

After launching Minecraft:

1. Open the Mods menu if available.
2. Check whether Distant Horizons and DHZB are loaded.
3. Enter a world.
4. Check the Minecraft logs for DHZB initialization messages.
5. Verify that Distant Horizons functions correctly.

If Minecraft crashes, check `latest.log` and the crash report.

## 7. Troubleshooting

### Minecraft crashes during startup

Possible causes:

- Incorrect Minecraft version.
- Incorrect mod loader.
- Unsupported Java version.
- Missing Distant Horizons dependency.
- Android native library loading problems.
- Conflicting mods.

Verify the requirements before trying again.

### DHZB does not appear in the Mods menu

Check:

- The JAR is inside the correct `mods` folder.
- The downloaded file is not corrupted.
- You selected the correct mod loader build.
- Your launcher is using the intended Minecraft instance.

### Native library loading error

Android environments may handle native libraries differently from desktop Linux.

If an error occurs, provide:

- Device model.
- Android version.
- CPU architecture.
- Launcher name and version.
- Minecraft logs.

## 8. Known Limitations

- DHZB is experimental beta software.
- Android device compatibility may vary.
- Performance depends on hardware and Minecraft settings.
- Only Minecraft 1.21.5 is currently the compatibility target.
- Other Minecraft versions require separate testing.
- Some other mods may have their own Android compatibility problems.

## 9. Version History

| Version | Status |
|---|---|
| 0.1.0 | Failed internal development — Never released |
| 0.2.0 Beta | First successful public release |

> [!CAUTION]
> DHZB 0.1.0 was an unsuccessful internal development version. It was never publicly released and is not available for download.

## 10. Support

If you encounter problems, visit:

- [FAQ](FAQ.md)
- [Support Guide](SUPPORT.md)
- [Security Policy](SECURITY.md)
- [GitHub Releases](https://github.com/nazran1305/-DHZB-Releases/releases)

When reporting an issue, include your Minecraft logs and device information.

---

**Project:** Distant Horizons Android Bridge (DHZB)

**Developer:** Dirt ice
