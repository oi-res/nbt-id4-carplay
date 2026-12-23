# NBT ID4 CarPlay wireless

[English](README.md) | [Русский](README.ru.md)

Apple CarPlay on the factory BMW NBT head unit (original NBT / iDrive ID4, not NBT Evo) through a Carlinkit CPC200-CCPA-compatible USB adapter.

This is a **maintained noncommercial fork** of [deeeznuds/nbt-id4-carplay](https://github.com/deeeznuds/nbt-id4-carplay). It is not an official BMW or Carlinkit product and is not an officially transferred successor to the original project.

This repository contains **release documentation, verified packages and validation evidence**. Daemon and plugin development lives in [oi-res/nbt-next-carplay](https://github.com/oi-res/nbt-next-carplay).

> [!IMPORTANT]
> **Current release: [v2026.12.23-rc.3](https://github.com/oi-res/nbt-id4-carplay/releases/tag/v2026.12.23-rc.3).** For a full installation use `NBT-CarPlay-preopen-v3-callgain-v2-fps60.zip`; for a verified RC2 installation, `NBT-CarPlay-fps60-update.zip` replaces only the plugin and requests 60 fps. Verify the ZIP SHA-256 shown on the release page. Files in `carplay/` and `dist/` are legacy payloads and do not contain the RC3 configuration.

## Quick start

| What do you need? | Where to go |
|---|---|
| Install CarPlay for the first time | Download the full RC3 ZIP, then follow the [Russian installation guide](docs/INSTALL-RU.md) from the beginning |
| Update verified RC2 to RC3 | Use the [RC2 → RC3 plugin-only guide](docs/UPDATE-RC2-RC3-RU.md) and the update ZIP |
| Update verified RC1 to RC2 | First use the [RC1 → RC2 daemon-only guide](docs/UPDATE-RC1-RC2-RU.md), then RC2 → RC3; alternatively perform a full RC3 installation |
| Update another existing installation | Use the full [installation and update guide](docs/INSTALL-RU.md); make backups before replacing files |
| Adjust incoming-call loudness | Read [`callgain=`: incoming-call gain](docs/CALLGAIN-RU.md); the default is unity gain |
| Only enable the car microphone | Use the short [`mic=car` guide](docs/MIC-RU.md); reinstalling CarPlay is not required |
| Check what was tested | Read the [RC3 60 fps validation](docs/FPS60-VALIDATION.md), [RC2 callgain validation](docs/CALLGAIN-V2-VALIDATION.md) and [RC1 video/guard evidence](docs/PREOPEN-V3-VALIDATION.md) |
| Understand the old installers and payloads | Read [Legacy payloads and installers](docs/LEGACY.md) |

**Canonical documentation for RC3:** the full package and online guide are generated from the same documented commit. Verify the release ZIP hash and do not substitute different binaries.

## Supported and tested environments

| Item | Current status |
|---|---|
| Laptop | Windows 10/11, PowerShell 5.1 and OpenSSH client are documented |
| macOS / Linux | No current RC3 installation guide; old installers must not be treated as RC3 |
| Head unit | Original BMW NBT / iDrive ID4, QNX 6.5.0 x86 |
| Actually tested hardware | One BMW X6 F16 2016 with `NBT-B069` |
| Adapter | Carlinkit CPC200-CCPA-compatible adapter; other adapters remain unverified |
| Connection | Direct laptop-to-NBT ENET connection without a router |
| Required preparation | Root SSH, its password and completed `HU_NBT` coding |

A successful test on one vehicle is **not a general compatibility promise**. Other head units, software levels and adapters are untested.

## What RC3 changes for the user

- Requests **1280×480 at 60 fps instead of 30** from Carlinkit; the tested iPhone 17 / Carlinkit / NBT chain decoded and displayed approximately 60 frames/s and felt smoother.
- Preserves the RC2 daemon, hardware decoder, settings and features; the RC2 → RC3 update replaces only the plugin.
- Adds optional persistent incoming-call gain (`callgain=1.0..4.0`), enabled only for telephone-format PCM during a call; the default `1.0` keeps unity gain.
- Improves camera/PDC → CarPlay returns in the tested configuration, without the intermediate flash observed earlier.
- Documents SSH activation of `mic=car` with the `miccar` flag, without reinstalling the package or resetting the adapter.
- Adds lifecycle journaling and separate restart guards for the plugin and daemon.
- Keeps the original hardware `nbt_decoder` unchanged.

A brief flash in the opposite **CarPlay → PDC** direction remains a known limitation. With the car microphone, the remote caller may hear their own echo.

Technical names such as `callgain`, `preopen-v3`, `guard-v2`, WAL and IDR describe the implementation. They are not separate products or additional installation options; see the validation report for details.

## Preparation and safety

The installation guide explains the prerequisites in detail: unlocking root SSH, `HU_NBT` coding, direct ENET connection and a fully booted NBT.

> [!WARNING]
> Use the software at your own risk. Keep the engine running during file operations and perform camera/PDC checks only while parked.

- Never start a second `cpd`; stop only `cpd` before replacing it.
- **Do not stop or manually restart `nbt_decoder`.**
- Do not use `shutdown`, `/sbin/shutdown`, `mmecli`, `appreset`, `sync` or battery disconnection as installation steps.
- Upload to staging names, verify checksums and only then activate files with `mv`; do not overwrite a running daemon in place.
- Keep backups and do not routinely delete `proven`, `boots`, `cpd-boots` or other diagnostic/guard state.
- After an error, black screen, restart or hang, stop testing and preserve logs instead of repeating transitions.

## Verification status

RC3 is based on RC2 and adds the 60 fps request through source commit [`f13e6c9e50205ddd02e6a7ab3c80d8a86467608a`](https://github.com/oi-res/nbt-next-carplay/commit/f13e6c9e50205ddd02e6a7ab3c80d8a86467608a), tree `746fe83a53423050070e738025be0b9150a8c140`. The clean QNX build, reproducible byte-identical rebuild, complete host/HMI/guard suites and RC2 ABI comparison passed.

The exact plugin passed on-car validation: 5070 decoded pictures over the first 85 measurement seconds, averaging 59.6/s, hardware decoding without `HWFAIL`, and normal ordinary-menu, PDC, camera, music and call behavior. Two isolated replaced pictures are retained in the full evidence; there were no decoder errors. See the report for load and transition details.

Component hashes, build details, known limits and sanitized evidence are in the [RC3 60 fps validation](docs/FPS60-VALIDATION.md), [RC2 callgain validation](docs/CALLGAIN-V2-VALIDATION.md) and [RC1 validation report](docs/PREOPEN-V3-VALIDATION.md). Verify the **ZIP hash on the Releases page**; component hashes are not the ZIP hash.

## Repository map

| Repository | Purpose |
|---|---|
| [oi-res/nbt-id4-carplay](https://github.com/oi-res/nbt-id4-carplay) | Distribution documentation, release packages and validation evidence |
| [oi-res/nbt-next-carplay](https://github.com/oi-res/nbt-next-carplay) | Maintained daemon and plugin source; send code changes here |
| [deeeznuds/nbt-id4-carplay](https://github.com/deeeznuds/nbt-id4-carplay) | Original distribution and prerequisite background |
| [deeeznuds/nbt-next-carplay](https://github.com/deeeznuds/nbt-next-carplay) | Original daemon/plugin source project |
| [JayJay3071/nbt-android-auto](https://github.com/JayJay3071/nbt-android-auto) | Origin of the separate hardware decoder; its own licensing and notices apply |

The QNX toolchain is private and is not distributed here or in release packages. Build entry points in the source repository are `./build.sh all` and `./build.sh test`.

## Bug reports and privacy

Use the [issue tracker](https://github.com/oi-res/nbt-id4-carplay/issues) for installation, release-package and documentation problems. Include:

- vehicle, head-unit identification and adapter;
- release tag and ZIP/component checksums;
- the exact action and observed behavior;
- a reviewed, sanitized excerpt of relevant technical log lines.

> [!CAUTION]
> Raw logs can contain phone/device identifiers, network identifiers, VINs and media metadata. Do not publish raw logs with personal information. Passwords are never needed in an issue.

## License and notices

[PolyForm Noncommercial License 1.0.0](LICENSE): noncommercial use, modification and sharing are permitted under its terms; selling the software or selling it installed in cars is not permitted.

Keep the `LICENSE` file and every `Required Notice:` line, including:

```text
Required Notice: Copyright (c) 2026 Alisher Amanov (https://github.com/deeeznuds)
```

Third-party components retain their own licenses and notices.
