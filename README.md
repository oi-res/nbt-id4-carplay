# NBT ID4 CarPlay wireless

[English](README.md) | [Русский](README.ru.md)

Apple CarPlay on the factory BMW NBT head unit (original NBT / iDrive ID4, not NBT Evo) through a Carlinkit CPC200-CCPA-compatible USB adapter.

This is a **maintained noncommercial fork** of [deeeznuds/nbt-id4-carplay](https://github.com/deeeznuds/nbt-id4-carplay). It is not an official BMW or Carlinkit product and is not an officially transferred successor to the original project.

This repository contains **release documentation, verified packages and validation evidence**. Daemon and plugin development lives in [oi-res/nbt-next-carplay](https://github.com/oi-res/nbt-next-carplay).

> [!IMPORTANT]
> **Current release: [v2026.12.21-rc.1](https://github.com/oi-res/nbt-id4-carplay/releases/tag/v2026.12.21-rc.1).** Download only `NBT-CarPlay-preopen-v3-clean-main.zip` from that release and verify the ZIP SHA-256 shown there. Files in `carplay/` and `dist/` are legacy payloads and do not contain the RC1 configuration.

## Quick start

| What do you need? | Where to go |
|---|---|
| Install CarPlay for the first time | Download the RC1 ZIP, then follow the [Russian installation guide](docs/INSTALL-RU.md) from the beginning |
| Update an existing installation | Use the same [installation and update guide](docs/INSTALL-RU.md); make backups before replacing files |
| Only enable the car microphone | Use the short [`mic=car` guide](docs/MIC-RU.md); reinstalling CarPlay is not required |
| Check what was tested | Read the [validation summary and technical evidence](docs/PREOPEN-V3-VALIDATION.md) |
| Understand the old installers and payloads | Read [Legacy payloads and installers](docs/LEGACY.md) |

**Canonical documentation for RC1:** the online Russian installation guide linked above is authoritative for documentation corrections. The `INSTALL-RU.md` inside the original RC1 ZIP is an offline snapshot. If they differ, use the online version; do not substitute different binaries. Starting with the next release, the package and online guide should be generated from the same documented commit.

## Supported and tested environments

| Item | Current status |
|---|---|
| Laptop | Windows 10/11, PowerShell 5.1 and OpenSSH client are documented |
| macOS / Linux | No current RC1 installation guide; old installers must not be treated as RC1 |
| Head unit | Original BMW NBT / iDrive ID4, QNX 6.5.0 x86 |
| Actually tested hardware | One BMW X6 F16 2016 with `NBT-B069` |
| Adapter | Carlinkit CPC200-CCPA-compatible adapter; other adapters remain unverified |
| Connection | Direct laptop-to-NBT ENET connection without a router |
| Required preparation | Root SSH, its password and completed `HU_NBT` coding |

A successful test on one vehicle is **not a general compatibility promise**. Other head units, software levels and adapters are untested.

## What RC1 changes for the user

- Improves camera/PDC → CarPlay returns in the tested configuration, without the intermediate flash observed earlier.
- Documents SSH activation of `mic=car` with the `miccar` flag, without reinstalling the package or resetting the adapter.
- Adds lifecycle journaling and separate restart guards for the plugin and daemon.
- Keeps the original hardware `nbt_decoder` unchanged.

A brief flash in the opposite **CarPlay → PDC** direction remains a known limitation. With the car microphone, the remote caller may hear their own echo.

Technical names such as `preopen-v3`, `guard-v2`, WAL and IDR describe the implementation. They are not separate products or additional installation options; see the validation report for details.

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

RC1 was built from source commit [`0970f54fcb8271822beec25d50b62ed43560a2da`](https://github.com/oi-res/nbt-next-carplay/commit/0970f54fcb8271822beec25d50b62ed43560a2da). The clean QNX build and host test suites passed. The exact fresh daemon then passed an on-car smoke test on the single configuration listed above.

The test covered ordinary iDrive menu behavior, camera/PDC → CarPlay returns, full-size updating video, music and hands-free calls. No NBT restart, black screen or hang occurred during that session.

Component hashes, build details, known limits and the sanitized technical log are in the [validation report](docs/PREOPEN-V3-VALIDATION.md). Verify the **ZIP hash on the Releases page**; component hashes inside the validation report are not the ZIP hash.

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

