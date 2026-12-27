# Frequently Asked Questions (FAQ)

Common questions and answers about Distant Horizons Android Bridge (DHZB).

**Developer:** Dirt ice

---

## General Questions

### 1. What is DHZB?

Distant Horizons Android Bridge (DHZB) is an experimental Android ARM64 compatibility bridge designed to help Distant Horizons run on Android devices.

It provides Android-compatible native libraries for Zstandard and SQLite JDBC, along with runtime native library loading support.

### 2. Who develops DHZB?

DHZB is independently developed by **Dirt ice**.

### 3. Is DHZB affiliated with Distant Horizons?

No. DHZB is an independent community project and is not affiliated with or endorsed by the Distant Horizons development team.

---

## Version Questions

### 4. What is the latest public version?

The first successful public release is:

**DHZB 0.2.0 Beta**

### 5. What happened to version 0.1.0?

> [!CAUTION]
> Version 0.1.0 was an unsuccessful internal development version. It was never publicly released and is not available for download.

Version 0.2.0 Beta became the first successful public release.

### 6. Where can I download DHZB?

Download DHZB from the official GitHub Releases page:

https://github.com/nazran1305/-DHZB-Releases/releases

Available builds:

- Fabric
- NeoForge

---

## Compatibility Questions

### 7. Which Minecraft version is supported?

The current compatibility target is:

- Minecraft 1.21.5
- Distant Horizons 3.5.0
- Java 21 or newer
- Android ARM64

Other Minecraft versions have not been confirmed.

### 8. Does DHZB support Fabric?

Yes. DHZB provides a Fabric build.

### 9. Does DHZB support NeoForge?

Yes. DHZB provides a NeoForge build.

### 10. Does DHZB support Forge?

Forge support is not currently provided.

### 11. Does DHZB work on every Android device?

No guarantee.

DHZB targets Android ARM64 devices, but compatibility may vary depending on the device, chipset, Android version, launcher, and Java environment.

### 12. Does DHZB support other Minecraft versions?

Additional Minecraft versions are planned for investigation.

However, support is not guaranteed until each version has been developed, tested, and officially released.

See [ROADMAP.md](ROADMAP.md).

---

## Installation Questions

### 13. How do I install DHZB?

1. Download the correct DHZB build.
2. Install Distant Horizons 3.5.0.
3. Make sure Java 21 or newer is available.
4. Put the DHZB JAR inside your Minecraft `mods` folder.
5. Launch Minecraft.

### 14. Which JAR should I download?

Choose the build that matches your mod loader:

- Fabric Loader → Fabric build.
- NeoForge → NeoForge build.

Do not install the wrong loader build.

### 15. Do I need Distant Horizons?

Yes. DHZB is a compatibility bridge for Distant Horizons and is not a replacement for it.

---

## Troubleshooting

### 16. Minecraft crashes when launching.

Possible causes include:

- Incorrect Minecraft version.
- Incorrect mod loader.
- Unsupported Java version.
- Incompatible mods.
- Android native library loading problems.
- Unsupported device environment.

Check your Minecraft logs and verify that all required versions match.

### 17. DHZB does not appear to work.

Check the following:

- DHZB is inside the `mods` folder.
- You installed the correct loader build.
- Distant Horizons 3.5.0 is installed.
- Your Minecraft version is 1.21.5.
- Your Java version is 21 or newer.
- Your device uses Android ARM64.

### 18. Why is performance different between devices?

Performance depends on several factors:

- CPU and GPU performance.
- Available RAM.
- Android system limitations.
- Minecraft settings.
- Distant Horizons settings.
- Other installed mods.

DHZB does not guarantee a specific FPS.

---

## Development Questions

### 19. Will DHZB support more Minecraft versions?

Additional version support is a development goal.

Each Minecraft version may require separate compatibility work and testing.

### 20. Will DHZB receive future updates?

Future updates are planned, but their timing and features are not guaranteed.

Follow the repository and check the Releases page for updates.

### 21. Is DHZB open source?

The original DHZB source repository is private.

Public users can download and use the original, unmodified release binaries under the project's license.

---

## License Questions

### 22. Can I modify DHZB?

Modification of the original DHZB is restricted unless prior written permission is granted by the copyright holder.

### 23. Can I redistribute DHZB?

Redistribution and re-uploading of the original DHZB binaries are restricted unless prior written permission is granted.

### 24. Are third-party components covered by the DHZB license?

No. Third-party components remain subject to their respective licenses.

See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

## Support

If your question is not answered here, please visit:

- [GitHub Releases](https://github.com/nazran1305/-DHZB-Releases/releases)
- [Support Guide](SUPPORT.md)
- [Development Roadmap](ROADMAP.md)
- [Changelog](CHANGELOG.md)

When reporting a problem, include:

- Minecraft version.
- DHZB version.
- Mod loader and version.
- Android device model.
- Android version.
- Java version.
- Crash log or latest.log.

---

**Distant Horizons Android Bridge (DHZB)**

**Developer:** Dirt ice
