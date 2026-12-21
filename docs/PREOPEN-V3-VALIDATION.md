# RC1 validation: `preopen-v3`

[English](PREOPEN-V3-VALIDATION.md) | [Русское заключение](../README.ru.md#статус-проверки) | [Вся документация](README.md)

Status date: **2026-12-21**.  
Release: [v2026.12.21-rc.1](https://github.com/oi-res/nbt-id4-carplay/releases/tag/v2026.12.21-rc.1).

This page is the evidence record for the exact binaries in RC1. It is not a general compatibility guarantee. The Releases page is authoritative for package availability and the ZIP SHA-256; the hashes below identify individual components, not the ZIP.

## Summary for users

- Clean QNX build and host test suites passed.
- The exact fresh daemon passed an on-car smoke test on one BMW X6 F16 2016 with `NBT-B069`, QNX 6.5.0 x86 and a Carlinkit CPC200-CCPA-compatible adapter.
- Ordinary iDrive menu behavior, camera/PDC → CarPlay returns, full-size updating video, music and hands-free calls worked during that session.
- No NBT restart, black screen or hang occurred; rollback was not required.
- A brief **CarPlay → PDC** flash and possible echo with the car microphone remain known limitations.

The rest of this page is intended for technical review. Installation does not require choosing between PREOPEN or guard variants: use the RC1 package as a whole and follow the [installation guide](INSTALL-RU.md).

## Source and clean build

- Source repository: `oi-res/nbt-next-carplay`.
- Published `main` commit: `0970f54fcb8271822beec25d50b62ed43560a2da`.
- Source tree: `556a8422ac7216f5f51e8419ce1bb7297dd6d532`.
- Integrated source PR: `oi-res/nbt-next-carplay#1`.
- QNX toolchain commit used locally: `f41f59a4cf786dac7724e3dcdbdebbd941039a02`.
- Compiler/linker: Debian Clang/LLD 14.0.6.
- Clean command: `rm -rf out && ./build.sh all`.
- Host command: `./build.sh test`.

The clean QNX build and the host suites passed. The private QNX toolchain is not redistributed in this repository or in release packages.

## Exact components

| File | SHA-256 | POSIX/QNX `cksum` and bytes |
|---|---|---|
| `cpd` | `659dbb1cfd5317f918de5cccbc58441a33ed0e9ea22b77150a4caca0f03cfc55` | `2983348199 2025280` |
| `nbt_decoder` | `2d5df6c57d27ce8d3eae9057c4a8a1b9eb1afeec0b0a060dce843fb06e3148e9` | `102603378 2018252` |
| `NbtCarPlay.manifest` | `b011b33e32d3536a0be84029ee5b0ac64a253ba1ab0a4636e6c212cfba0d6556` | `2702077238 615` |
| `NbtCarPlay.xml` | `6511fe26aa3a1feefefaa63f5d285a1479eabaa05b5e32bc418f3089bc4d06cd` | `1663431623 28701` |
| `NbtCarPlay_ALL_Images.zip` | `8739c76e681f900923b900c9df0ef75cf421d39cabb54650c4b9ad19b6a76d85` | `2952020891 22` |
| `NbtCarPlay_ALL_Texts.zip` | `bf520cd4ee2a5e4b1334957452a04177ce9b3721bfc8c7f42dbf664b5c995f14` | `1943871174 3891` |
| `libNbtCarPlay.so` | `32bd3bac711602e08491fc556e6d48ab921f458f2abfabf1a6a1a36599495a8a` | `1724484724 36064` |

The original hardware decoder remains required and was not modified. `cpd.debug`, experimental stream-retention variants and the QNX toolchain are not installation payloads.

## Why a second on-car test was required

The earlier on-car-tested daemon had:

- SHA-256 `047f443f1c4787cf3bf24cc68e580d40431ab80ab1a12688bae7203c6195fd3b`;
- `cksum 4130188013 2025280`.

The fresh build had the same size but was not byte-identical. Differences were not limited to the embedded build timestamp: 18,096 bytes differed, including 17,598 in `.rodata` and 498 in `.text`. ELF program headers, section headers, the NEEDED list and the dynamic symbol table matched.

No equivalence was assumed. The fresh `659dbb1c…` daemon was therefore installed separately, with the previous daemon retained as `cpd.oncar-preopen-v3-tested`, and tested on the car. The successful result below applies to the **fresh** daemon, not only to the earlier binary.

## Vehicle and observed behavior

Test vehicle: BMW X6 F16 2016, original NBT-B069, QNX 6.5.0 x86, Carlinkit CPC200-CCPA-compatible adapter.

Observed during the smoke test:

- ordinary iDrive menu behavior remained as before;
- PDC → CarPlay returned without the intermediate flash;
- camera → CarPlay returned without the intermediate flash;
- the picture was full-size and continued updating;
- music and hands-free calls worked;
- no NBT restart, black screen or hang occurred;
- rollback was not required.

This is a report from one vehicle and one test session.

## Technical evidence

The sanitized log contains only allowlisted technical lines: [fresh-main on-car excerpt](../evidence/preopen-v3-clean-main-oncar-sanitized.log).

Recorded evidence includes:

- the expected daemon `cksum 2983348199 2025280` and build marker `preopen-v3`;
- `WAL visibility handle ready` and `WAL viewport mask available`;
- three complete PREOPEN cycles: request → 1×1 viewport mask → hidden stream recreation → IDR gate → viewport restore → WAL window shown;
- five successful IDR gate openings and four hidden-video pauses in the selected events;
- no PREOPEN timeout;
- no `0x80110053`, `VideoDecode failed`, PREOPEN signal failure or WAL failure text;
- 156 decoder statistics lines with zero reported errors.

Final decoder statistics:

```text
431.000 stats 5.0 s: 151 decoded (30.0/s), 151 shown (0 repeats), 0 replaced, 0 while hidden, 0 errors; decode 0.5 ms (max 1.0), upload 0.3 ms (max 1.0)
431.000 hw: 11089 pictures decoded by the car, 0 errors so far
```

Final state:

```text
PREOPEN_FILE=missing
decoder.stale=0
proven=preopen-v2-2026.12.19
boots=0
cpd-boots=0
state=running
```

The previous tested daemon remained available on the head unit with `cksum 4130188013 2025280`.

## Behavior included in this configuration

- Persistent plugin lifecycle journal and build-specific `proven` marker.
- Separate menu-start and phone-session restart guards (`boots` and `cpd-boots`).
- Lifecycle tickets prevent an old monitor thread from updating state after `destroy()`.
- H.264 input is paused while hidden and its queue is cleared.
- Video resumes only after an IDR frame; a key frame is requested again once per second while waiting.
- `/dev/shmem/cpd-preopen` is a direct one-byte level signal, without temporary-file rename.
- Camera/PDC still close the NVIDIA stream; the stream is deliberately not retained across those transitions.
- Early hidden recreation uses WAL visibility and, when available, a 1×1 viewport mask with mandatory restoration.
- PREOPEN is cancelled on session loss, repeated PDC, MENU, request loss or timeout.

Rejected experimental variants `stream-keep-v1` and `idle-keep-v2` caused `0x80110053`, WAL failures and an NBT restart on the tested head unit. They are not part of this configuration.

## Known limits

- A brief flash can still occur during **CarPlay → PDC**. The verified fix concerns the return path, not this opposite direction.
- Only the listed vehicle/head-unit configuration has this fresh-binary smoke-test evidence.
- The automatic installers and old `carplay/` payloads have not been updated.
- With the car microphone, the remote caller may hear their own voice; this remains a known limitation from the source project.
- Phone theme changes during an active session are not guaranteed to be applied by the phone.

## Privacy and publication

The raw on-car log is not published. It can contain device/network identifiers and media metadata. The public excerpt was produced by selecting technical lines, not by assuming that deleting a few obvious fields would be sufficient.

Before publishing any future log, review it for phone names, MAC/UUID-like identifiers, VINs, account data, media titles, local paths and other personal information. When in doubt, omit the line.
