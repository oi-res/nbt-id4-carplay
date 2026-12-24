# Legacy payloads and installers

[Documentation index](README.md) | [Русский обзор проекта](../README.ru.md)

> [!WARNING]
> **These files are not the current RC4 release.** Use only `NBT-CarPlay-preopen-v3-callgain-v2-fps60-trackkeys.zip` from [v2026.12.24-rc.4](https://github.com/oi-res/nbt-id4-carplay/releases/tag/v2026.12.24-rc.4), verify its SHA-256 and follow the current [installation guide](INSTALL-RU.md).

The following files are preserved unchanged from the original distribution:

- `carplay/cpd_final`;
- `carplay/nbt_decoder8`;
- `carplay/NbtCarPlay_final.tar`;
- `carplay/manifest.json`;
- `dist/NbtCarPlayInstaller.exe`;
- `dist/NbtCarPlayInstaller-mac.zip`.

They remain available for historical reference and for users who deliberately need the original distribution. Their presence in the default branch does **not** make them the recommended installation path.

## What this means

- `cpd_final` is not the RC4 daemon whose SHA-256 is `08cd1e4f55f7feb6d2834f94fe4f801900aeb49d3664ecd0fac7b605e2d2f3a4`.
- `NbtCarPlay_final.tar` is not the RC4 plugin whose library SHA-256 is `367caa095b9ff92c57dce302736ec6930747122880b3a8baf6e60c99d2f25b4f`.
- The automatic installers have not been rebuilt with the RC4 daemon/plugin and must not be described as containing its changes.
- `nbt_decoder8` is the original decoder retained for the validated RC4 configuration; its SHA-256 is `2d5df6c57d27ce8d3eae9057c4a8a1b9eb1afeec0b0a060dce843fb06e3148e9`.

The legacy `manifest.json` verifies only the old files against their historical hashes. It does not certify the RC4 package; RC4 has its own ZIP SHA-256 and component `SHA256SUMS`.

## Historical installation documentation

The original README and its installer/manual-install instructions remain available in Git history at commit `a4b8efbab5801e6519bb18692988ec03f71f0208` and in the [original repository](https://github.com/deeeznuds/nbt-id4-carplay).

Those instructions are not the recommended procedure for RC4. Some tested NBT environments lacked `wc`, `sync` or a working `tar`, and `appreset` could fail to start. The current guide avoids those dependencies and uses a full NBT sleep cycle when the existing CarPlay menu cannot restart the head unit.

Do not run an old installer over a working RC4 installation to obtain features or documentation changes. For the car microphone, use the short [`mic=car` guide](MIC-RU.md); reinstalling the package is unnecessary.

## Source and attribution

Original author and notices remain acknowledged. The maintained source fork is [oi-res/nbt-next-carplay](https://github.com/oi-res/nbt-next-carplay); the original source project is [deeeznuds/nbt-next-carplay](https://github.com/deeeznuds/nbt-next-carplay).

All files remain subject to their respective licenses and required notices. Preserving these legacy files does not make this fork an official transfer of the original project.
