# NBT ID4 CarPlay wireless

[English](README.md) | [Русский](README.ru.md)

Apple CarPlay on the factory BMW NBT head unit (original NBT / iDrive ID4, not NBT Evo) through a Carlinkit CPC200-CCPA-compatible USB adapter.

This is a **maintained noncommercial fork** of [deeeznuds/nbt-id4-carplay](https://github.com/deeeznuds/nbt-id4-carplay). It is not an official BMW or Carlinkit product and is not an officially transferred successor to the original project.

This repository contains **release documentation, verified packages and validation evidence**. Daemon and plugin development lives in [oi-res/nbt-next-carplay](https://github.com/oi-res/nbt-next-carplay).

> [!IMPORTANT]
> **Current release: [v2026.12.24-rc.4](https://github.com/oi-res/nbt-id4-carplay/releases/tag/v2026.12.24-rc.4).** Full package: `NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys.zip`; for a clean RC3 installation, `NBT-CarPlay-trackkeys-v1-update.zip` replaces only `cpd`. A separate direct upgrade guide covers the original deeeznuds installation. Verify the ZIP SHA-256 shown on the release page. Files in `carplay/` and `dist/` are legacy payloads and do not contain RC4.

## Quick start

| What do you need? | Where to go |
|---|---|
| Install CarPlay for the first time | Download the full RC4 ZIP, then follow the [Russian installation guide](docs/INSTALL-RU.md) from the beginning |
| Upgrade directly from the original deeeznuds version | Use the dedicated [deeeznuds → RC4 guide](docs/UPGRADE-FROM-ORIGINAL-RU.md); it verifies original hashes, creates backups and leaves the matching original decoder untouched |
| Update clean verified RC3 to RC4 | Use the [RC3 → RC4 daemon-only guide](docs/UPDATE-RC3-RC4-RU.md) and the update ZIP |
| Update another existing installation | Use the full [installation and update guide](docs/INSTALL-RU.md); make backups before replacing files |
| Adjust incoming-call loudness | Read [`callgain=`: incoming-call gain](docs/CALLGAIN-RU.md); the default is unity gain |
| Only enable the car microphone | Use the short [`mic=car` guide](docs/MIC-RU.md); reinstalling CarPlay is not required |
| Check what was tested | Read the [RC4 validation](docs/TRACKKEYS-V1-VALIDATION.md), [RC3 60 fps validation](docs/FPS60-VALIDATION.md), [RC2 callgain validation](docs/CALLGAIN-V2-VALIDATION.md) and [RC1 video/guard evidence](docs/PREOPEN-V3-VALIDATION.md) |
| Understand the old installers and payloads | Read [Legacy payloads and installers](docs/LEGACY.md) |

**Canonical documentation for RC4:** the full package and online guide are generated from the same documented commit. Verify the release ZIP hash and do not substitute different binaries.

## Supported and tested environments

| Item | Current status |
|---|---|
| Laptop | Windows 10/11, PowerShell 5.1 and OpenSSH client are documented |
| macOS / Linux | No current RC4 installation guide; old installers must not be treated as RC4 |
| Head unit | Original BMW NBT / iDrive ID4, QNX 6.5.0 x86 |
| Actually tested hardware | One BMW X6 F16 2016 with `NBT-B069` |
| Adapter | Carlinkit CPC200-CCPA-compatible adapter; other adapters remain unverified |
| Connection | Direct laptop-to-NBT ENET connection without a router |
| Required preparation | Root SSH, its password and completed `HU_NBT` coding |

A successful test on one vehicle is **not a general compatibility promise**. Other head units, software levels and adapters are untested.

## What RC4 changes for the user

- **RADIO** pauses CarPlay music once and keeps the factory radio playing; one **MEDIA** press returns CarPlay music.
- While factory radio is active, the roller, iDrive and CD-panel buttons do not change CarPlay tracks; camera/PDC returns keep radio audio.
- One upward roller nudge selects the previous track and one downward nudge selects the next track.
- The next/previous buttons beside the CD drive control CarPlay tracks, with release-edge deduplication and startup baseline suppression.
- RC3's 60 fps request, `callgain=1.0..4.0`, PREOPEN, `mic=car` and the separate guards are preserved.
- The original hardware `nbt_decoder` is unchanged; the direct deeeznuds → RC4 procedure does not replace it.

A brief flash in the opposite **CarPlay → PDC** direction remains a known limitation. With the car microphone, the remote caller may hear their own echo. The 60 fps value is an adapter request, not a universal guarantee.

## Preparation and safety

The installation guides explain root SSH, `HU_NBT` coding, direct ENET connection and a fully booted NBT.

> [!WARNING]
> Use the software at your own risk. Keep the engine running during file operations and perform camera/PDC checks only while parked.

- Never start a second `cpd`; stop only `cpd` before replacing it.
- **Do not stop or manually restart `nbt_decoder`.**
- Do not use `shutdown`, `/sbin/shutdown`, `mmecli`, `appreset`, `sync` or battery disconnection as installation steps.
- Upload to staging names, verify checksums and only then activate files with `mv`.
- Keep backups and do not delete `proven`, `boots`, `cpd-boots`, `/var/carplay_hwfail` or other diagnostic/guard state.
- After an error, black screen, restart or hang, stop testing and preserve logs instead of repeating transitions.

## Verification status

RC4 is introduced by source commit [`4c279699b03f2a27f5cfe7ab4552980278552188`](https://github.com/oi-res/nbt-next-carplay/commit/4c279699b03f2a27f5cfe7ab4552980278552188), tree `db007f195aedd8bf89350e9d50e03b3f0b90ed29`. Fourteen new policy checks, complete host/HMI/guard suites, a clean QNX build, ELF NEEDED/undefined comparison and source patch roundtrip passed.

The exact `cpd` passed on-car validation: single nudges and CD-panel buttons work without duplicates, there is no startup phantom track change, radio survives camera/PDC, and one MEDIA press returns CarPlay. Final state was `state=running`; the user reported no new picture or audio errors.

Tested `cpd`: SHA-256 `08cd1e4f55f7feb6d2834f94fe4f801900aeb49d3664ecd0fac7b605e2d2f3a4`, `cksum 615370039 2028464`. See the [RC4 validation](docs/TRACKKEYS-V1-VALIDATION.md) for details and sanitized evidence. Verify the **ZIP hash on the Releases page**; component hashes are not the ZIP hash.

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
