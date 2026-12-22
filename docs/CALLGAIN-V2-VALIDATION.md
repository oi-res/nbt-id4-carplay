# RC2 validation: persistent incoming-call gain

Release: [v2026.12.22-rc.2](https://github.com/oi-res/nbt-id4-carplay/releases/tag/v2026.12.22-rc.2).

RC2 keeps the RC1 plugin and hardware decoder unchanged and replaces only the daemon. The earlier camera/PDC evidence remains in [PREOPEN-V3-VALIDATION](PREOPEN-V3-VALIDATION.md); this page records the additional callgain change and its exact tested binary.

## Exact changed component

| File | SHA-256 | `cksum` and bytes | Marker |
|---|---|---|---|
| `bin/cpd` | `7b6e5af89c3c726b7e06b4092533171e0f1008fc94999a940b9595acb2a22536` | `4270586115 2027728` | `preopen-v3-callgain-v2` |

The RC1 daemon was `659dbb1cfd5317f918de5cccbc58441a33ed0e9ea22b77150a4caca0f03cfc55`, `cksum 2983348199 2025280`. The RC2 plugin files and `nbt_decoder` retain the hashes listed in the RC1 validation page and in RC2 `SHA256SUMS`.

## Source identity

- Base: [`0970f54fcb8271822beec25d50b62ed43560a2da`](https://github.com/oi-res/nbt-next-carplay/commit/0970f54fcb8271822beec25d50b62ed43560a2da), the merged `preopen-v3` source used by RC1.
- Final feature commit prepared for publication: [`0bee1f55a7d3d760a5f076f211dea28dd7a81f58`](https://github.com/oi-res/nbt-next-carplay/commit/0bee1f55a7d3d760a5f076f211dea28dd7a81f58).
- Source tree: `824cf1867032f8c2906a2f2839f61662ba84e121`.
- The independently recreated Git branch and the original build input have exactly this tree.
- Patch roundtrip against the base: PASS.
- Toolchain: `deeeznuds/nbt-toolchain` at `f41f59a4cf786dac7724e3dcdbdebbd941039a02`; proprietary SDK material is not redistributed.
- Compiler/linker: Debian Clang/LLD 14.0.6.

## Static and host validation

- 32 dedicated callgain checks: PASS.
- Complete daemon host tests: PASS.
- HMI plugin harness: PASS.
- HMI/cpd guard harness: PASS.
- Clean QNX 6.5.0 x86 daemon and plugin build: PASS.
- Sorted NEEDED and undefined-symbol lists compared with the base and previous build: identical; no new runtime dependency or undefined dynamic symbol.
- Final release ZIP: archive integrity, internal SHA-256 manifest, daemon `cksum`, size and marker checked after packaging.

The dedicated tests cover the exact observed stream-1 sequence, active/inactive call windows, another stream, stereo music and prompts, mono/format guards, matching stop/reset behavior, persistent-value parsing and PCM saturation.

## On-car validation

Vehicle and adapter: one BMW X6 F16 2016, NBT-B069, QNX 6.5.0 x86, AutoKit-8914 / Carlinkit-compatible adapter.

The adapter sent call commands 4/5, telephone PCM `decodeType=5` at 16 kHz mono, and music `decodeType=2` at 44.1 kHz stereo on stream 1. The earlier experimental implementation deliberately excluded stream 1 and therefore did not amplify calls; that version is not released.

The final RC2 daemon was tested at gains 1.0, 2.0, 3.0 and 3.5:

- command 4 produced `call: start on stream 1` without the old `start ignored` message;
- telephone PCM appeared as `decodeType=5 (16000 Hz, 1 ch)`;
- command 5 produced a matching `call: stop`;
- music returned as `decodeType=2 (44100 Hz, 2 ch)`;
- microphone capture and packet transmission continued during the calls;
- the user selected 3.5 as comfortable incoming speech loudness;
- music after the call remained at its previous level;
- `/var/carplay_callgain` remained `3.50` after an NBT restart, and the user confirmed the startup version/configured-gain check as OK.

The allowlisted excerpt is [callgain-v2-oncar-sanitized.log](../evidence/callgain-v2-oncar-sanitized.log). Raw media metadata and console paths are excluded. The post-restart note is explicitly identified as user confirmation rather than a fabricated verbatim log excerpt.

## Scope and limitations

This is a one-vehicle, one-adapter pre-release test, not a universal compatibility guarantee. Default `callgain=1.0` preserves unity gain.

If another sound arrives during an active call on the same stream with the same `decodeType=5` mono format, the protocol cannot distinguish it from speech. Stereo music/prompts and audio outside the active call window are excluded by the format and state guards.

The earlier CarPlay → PDC flash and possible car-microphone echo remain outside this change. Old installers and `carplay/` legacy payloads are not updated.
