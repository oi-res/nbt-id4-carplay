# NBT ID4 CarPlay — maintained fork

Apple CarPlay on the factory BMW NBT head unit (original NBT / iDrive ID4, not NBT Evo) through a Carlinkit CPC200-CCPA-compatible USB adapter.

This is a **maintained noncommercial fork** of [deeeznuds/nbt-id4-carplay](https://github.com/deeeznuds/nbt-id4-carplay). It is not an official BMW or Carlinkit product and is not presented as an official successor transferred by the original author.

Daemon and plugin development now lives in [oi-res/nbt-next-carplay](https://github.com/oi-res/nbt-next-carplay). This repository is for distribution documentation, verified packages and release evidence.

## Current status — 2026-12-21

The integrated `preopen-v3` daemon and `preopen-v2` / `guard-v2` plugin have been built from the published source `main` and the fresh daemon has passed an on-car smoke test on one BMW X6 F16 2016 with NBT-B069, QNX 6.5.0 x86.

- Source commit: [`0970f54fcb8271822beec25d50b62ed43560a2da`](https://github.com/oi-res/nbt-next-carplay/commit/0970f54fcb8271822beec25d50b62ed43560a2da).
- Verified: ordinary iDrive menu behavior, camera/PDC → CarPlay returns, full updating picture, music and hands-free calls in the tested configuration.
- Not a compatibility promise: other head units, software levels and adapters remain untested.
- A brief flash in the opposite **CarPlay → PDC** direction remains a known limitation.
- **No Release or Pre-release containing this configuration has been published yet.** Do not treat the documentation as proof that a download is already available; actual availability is determined by the [Releases page](https://github.com/oi-res/nbt-id4-carplay/releases).

See [the validation report and sanitized evidence](docs/PREOPEN-V3-VALIDATION.md).

## Documentation

| Document | Purpose |
|---|---|
| [Ручная установка и обновление](docs/INSTALL-RU.md) | Detailed Windows PowerShell 5.1 / `cmd.exe` procedure, verification, sleep-based restart and rollback |
| [Проверка `preopen-v3`](docs/PREOPEN-V3-VALIDATION.md) | Exact source revision, binary hashes, host tests, on-car results, known limits and privacy rules |
| [Legacy payloads and installers](docs/LEGACY.md) | What the old `carplay/` and `dist/` files are, and why they are not the updated release |

The manual installation guide describes the planned Pre-release package layout. Until that package appears under Releases, its download step is intentionally not actionable.

## Important: old binaries are still old

The existing files under `carplay/` and `dist/` are preserved unchanged from the original distribution. **They do not contain `guard-v2`, hidden-video pausing or the verified camera/PDC return changes.** The automatic installers have not been rebuilt for the integrated configuration.

Do not download `NbtCarPlayInstaller.exe`, `NbtCarPlayInstaller-mac.zip`, `cpd_final` or `NbtCarPlay_final.tar` assuming that they match the tested hashes below. Use only a future release package whose own `SHA256SUMS` and documentation identify this configuration.

## Verified component identity

| Component | SHA-256 | QNX `cksum` and size |
|---|---|---|
| `cpd` | `659dbb1cfd5317f918de5cccbc58441a33ed0e9ea22b77150a4caca0f03cfc55` | `2983348199 2025280` |
| `libNbtCarPlay.so` | `32bd3bac711602e08491fc556e6d48ab921f458f2abfabf1a6a1a36599495a8a` | `1724484724 36064` |
| original `nbt_decoder` | `2d5df6c57d27ce8d3eae9057c4a8a1b9eb1afeec0b0a060dce843fb06e3148e9` | `102603378 2018252` |

The decoder was not modified for `preopen-v3`. The plugin and daemon must be used together for the documented PREOPEN behavior.

## Requirements

- Original BMW NBT / iDrive ID4 with QNX 6.5.0 x86; the validated hardware identification is `NBT-B069`.
- Root SSH access over a direct ENET connection. The tested head unit is reachable as `root@169.254.199.99` and may require the legacy SSH options shown in the guide.
- `HU_NBT` coding completed before installation: `A4A_REMOTE_APPS = aktiv`, `REMOTE_HMI = aktiv`, `CONNECTED_DRIVE = aktiv`.
- Carlinkit CPC200-CCPA-compatible adapter.
- A laptop, verified release files and enough time for a full 35–40 minute NBT sleep cycle when the menu restart item is unavailable.

## Safety essentials

- Use at your own risk. Keep the engine running during file operations and perform camera/PDC checks only while parked.
- Never start a second `cpd`; stop only `cpd` before its replacement.
- **Do not stop or manually restart `nbt_decoder`.**
- Do not use `shutdown`, `mmecli`, `appreset`, `sync` or battery disconnection as installation steps.
- Upload to staging names, verify checksums and only then activate with `mv`; do not overwrite a running daemon in place.
- Keep backups. Do not routinely delete `proven`, `boots`, `cpd-boots` or other diagnostic/guard state.
- After an error, black screen, restart or hang, stop the test and preserve logs instead of repeating transitions.

The full procedure and rollback are in [docs/INSTALL-RU.md](docs/INSTALL-RU.md).

## Source and building

- Source: [oi-res/nbt-next-carplay](https://github.com/oi-res/nbt-next-carplay).
- Build entry points: `./build.sh all` and `./build.sh test`.
- The QNX toolchain is private and must not be republished or included in packages. It is not distributed here.

The original `nbt_decoder` comes from the separate [nbt-android-auto](https://github.com/JayJay3071/nbt-android-auto) project and retains its own licensing and notices.

## Bug reports and privacy

Open an issue with the exact action, observed behavior, relevant technical log lines and component checksums. Raw logs can contain phone/device identifiers, network identifiers and media metadata. **Do not publish raw logs with personal information.** Publish only a reviewed, sanitized excerpt; the supplied evidence file is an allowlisted example.

## License and notices

[PolyForm Noncommercial License 1.0.0](LICENSE): noncommercial use, modification and sharing are permitted under its terms; selling the software or selling it installed in cars is not permitted.

Keep the `LICENSE` file and every `Required Notice:` line, including:

```text
Required Notice: Copyright (c) 2026 Alisher Amanov (https://github.com/deeeznuds)
```

Third-party components retain their own licenses and notices.
