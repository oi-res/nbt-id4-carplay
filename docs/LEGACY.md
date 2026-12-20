# Legacy payloads and installers

The following files are preserved from the original distribution and are intentionally unchanged by the documentation update:

- `carplay/cpd_final`;
- `carplay/nbt_decoder8`;
- `carplay/NbtCarPlay_final.tar`;
- `carplay/manifest.json`;
- `dist/NbtCarPlayInstaller.exe`;
- `dist/NbtCarPlayInstaller-mac.zip`.

They are historical installation payloads, **not the integrated `preopen-v3` configuration**.

## What this means

- `cpd_final` is not the fresh daemon whose SHA-256 is `659dbb1cfd5317f918de5cccbc58441a33ed0e9ea22b77150a4caca0f03cfc55`.
- `NbtCarPlay_final.tar` is not the plugin whose library SHA-256 is `32bd3bac711602e08491fc556e6d48ab921f458f2abfabf1a6a1a36599495a8a`.
- The automatic installers have not been rebuilt with the new daemon/plugin and must not be described as containing those changes.
- `nbt_decoder8` is the original decoder retained for the validated configuration; its SHA-256 is `2d5df6c57d27ce8d3eae9057c4a8a1b9eb1afeec0b0a060dce843fb06e3148e9`.

The legacy `manifest.json` remains useful for checking the old files against their own historical hashes. It does not certify a future `preopen-v3` package; that package must carry its own `SHA256SUMS`.

## Historical installation documentation

The original README and its installer/manual-install instructions remain available in Git history at commit `a4b8efbab5801e6519bb18692988ec03f71f0208` and in the [original repository](https://github.com/deeeznuds/nbt-id4-carplay).

Those instructions are not the recommended procedure for the integrated configuration. In particular, some tested NBT environments lacked `wc`, `sync` or a working `tar`, and `appreset` could fail to start. The updated manual guide avoids depending on them and uses a full NBT sleep cycle when the existing CarPlay menu cannot restart the head unit.

Do not rerun an old installer over a working updated installation merely to obtain the new features. Wait for an explicitly identified package and follow its own verification and rollback instructions.

## Source and attribution

Original author and notices remain acknowledged. The maintained source fork is [oi-res/nbt-next-carplay](https://github.com/oi-res/nbt-next-carplay); the original source project is [deeeznuds/nbt-next-carplay](https://github.com/deeeznuds/nbt-next-carplay).

All files remain subject to their respective licenses and required notices. Preserving these legacy files does not make this fork an official transfer of the original project.
