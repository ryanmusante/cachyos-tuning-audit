<a id="top"></a>

# CachyOS tuning audit for the Beelink GTR9 Pro

**7.312.0** · 25 December 2026 · Beelink GTR9 Pro v2.2 · Ryzen AI Max+ 395 · Radeon 8060S · `gfx1151` · `systemd-boot`

[Table of contents](#toc) · [0. Provenance](#provenance) · [1. Changes](#changes) · [2. Action queue](#queue) · [3. Gaming matrix](#gaming) · [4. Upstream](#upstream) · [5. Corrections](#corrections) · [6. Security](#exposure) · [7. Host checks](#host) · [8. Reference data](#reference) · [9. Verifier coverage](#coverage) · [10. Reproduction](#reproduction) · [11. Contract](#contract) · [12. Sources](#source-register) · [13. Index](#index) · [README](README.md) · [Changelog](CHANGELOG.md)

**PASS-WITH-FIXES [high] for this documentation and verification review.** [`ry-install`](https://github.com/ryanmusante/ry-install/tree/82d7513c05cd9b9bd527f99461a3b078e2c1503b) deploys the CachyOS profile for this computer, [`ry-verify`](https://github.com/ryanmusante/ry-verify/tree/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359) checks it, and [`gtr9-postboot-log-analysis`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/663a1856e2df57debcbb368f89ee6177eb168fde) (`7.42.0`) correlates `cachyos-bugreport.log` with their JSONL telemetry. Both `7.312.0` scripts produce the exact same 18 default configuration files (`6,314 B`, `0 B` delta from `7.311.0`, identical manifest `7fef0e02680e825f` and stream `89ac55f0584dcf7e` digests; only the non-default `BLACKLIST_AMDXDNA=true` comment in `60-ry-modules.conf` shortened by `7 B`). No tuning value changed. Two host gates precede all performance tweaking: kernels `7.3.0` to `7.3.10` and the `7.4` release candidates enable a second graphics pipe on `gfx1151` that hangs games and KWin, whereas **Linux `7.4.0`** (`7.4.0-4` on `cachyos-znver4`, `7.4.0-3` on `cachyos-v3`) and upstream **Linux `7.3.11`** (`2026-12-23`) remove it (`A5`); and an open DCN 3.5.1 report hard-resets AI Max+ 395 desktops (`0x08000800`) two seconds after every display powers off (`A6`). This edition also expands the gaming uplift matrix from 33 to **40 source-rated candidates (`G-1` to `G-40`)** with per-title `3440 × 1440` `60 Hz` launch recipes. Hardware health, live boot state and game frame-time gains remain local measurements.

> [!WARNING]
> **Before any kernel change (`A5` included) or entry regeneration**, run [§§7a–b](#sec-7a) and the recovery-copy check in [§7f](#sec-7f). `systemd-boot-manager`—now **`26-1`** on the CachyOS mirror—deletes every existing `*.conf` entry first under `REMOVE_EXISTING="yes"` (hand-written and `cachyos-eac.conf` entries included) and writes the 15 kernel options twice (`32` fields, `T4-3`, `T4-9`). While `ry-verify` `7.312.0` catches dropped entries, missing regular kernel entries, mismatched `root=UUID=` tokens and overridden kernel options, it still cannot detect a deleted non-kernel entry or verify which entry EFI `@saved` selects next. Do not reboot with an unresolved boot-file or rebuild error, whatever the exit code ([T4-3](#sec-2f), [§8g](#sec-8g)).

| If you need to… | Start here |
|---|---|
| Browse the full document structure or look up a specific symbol, file or ID | [Table of contents](#toc) and [Reference index](#index) |
| Review what changed in `7.312.0` and upstream through `2026-12-25` | [0. Provenance](#provenance) and [1. Changes from `7.311.0`](#changes) |
| Decide what to check or update on this computer first | [2. Action queue and findings](#queue), [6. Security, integrity and recovery](#exposure) and [7. Verify the deployed host](#host) |
| Maximize gaming frame-time stability and lower latency at `3440 × 1440` `60 Hz` | [3. Gaming and performance (`G-1` to `G-40`, launch recipes and CSV protocol)](#gaming) |
| Check an upstream mechanism, firmware hash or disputed setting | [4. Upstream evidence](#upstream), [5. Corrections and limits](#corrections) and [12. Sources](#source-register) |
| Compare generated files or explain a `ry-verify` / `build_report.py` result | [8. Reference data](#reference), [9. What `ry-verify` checks](#coverage) and [10. Reproduction](#reproduction) |
| Maintain the next release or track companion repository defects | [11. Scope and review contract](#contract) and [`CHANGELOG.md`](CHANGELOG.md) |

<a id="toc"></a>

## Table of contents

- **[0. Provenance](#provenance)**
  - [0a. Scope and assumptions](#sec-0a)
  - [0b. Immutable inputs and cross-checked companion repositories](#sec-0b)
  - [0c. Package evidence](#sec-0c)
  - [0d. Upstream snapshot on 2026-12-25](#sec-0d)
- **[1. Changes from 7.311.0](#changes)**
  - [1a. What changed across the pair](#sec-1a)
  - [1b. Operational changes in 7.312.0 and post-boot analyzer alignment](#sec-1b)
- **[2. Action queue and findings](#queue)**
  - [2a. Findings matrix](#sec-2a)
  - [2b. T0 — Historical measurements and advisories A1 to A6 · PASS-WITH-FIXES](#sec-2b)
  - [2c. T1 — User session · PASS](#sec-2c)
  - [2d. T2 — Managed configuration · PASS](#sec-2d)
  - [2e. T3 — Kernel command line · PASS](#sec-2e)
  - [2f. T4 — Boot, recovery and firewall · PASS-WITH-FIXES](#sec-2f)
  - [2g. T5 — Protected decisions · PASS](#sec-2g)
- **[3. Gaming and performance](#gaming)**
  - [3a. Test conditions](#sec-3a)
  - [3b. Gaming uplift matrix (`G-1` to `G-40`)](#sec-3b)
    - [3b.1 · Power, memory and protection (`G-1` to `G-5`)](#g-1-5)
    - [3b.2 · Graphics, logging and the network path (`G-6` to `G-10`)](#g-6-10)
    - [3b.3 · Memory, audio and per-title experiments (`G-11` to `G-20`)](#g-11-20)
    - [3b.4 · Driver and kernel gates (`G-21` to `G-26`)](#g-21-26)
    - [3b.5 · Latency, repository tier, PMF, EEVDF and C-state levers (`G-27` to `G-33`)](#g-27-33)
    - [3b.6 · Strix Halo unified-memory, CCD and 60 Hz levers (`G-34` to `G-40`)](#g-34-40)
  - [3c. Session, launch checks and open driver bugs](#sec-3c)
  - [3d. Reproducible measurement method](#sec-3d)
  - [3e. Ordered optimization sequence and per-title Steam launch recipes](#sec-3e)
  - [3f. Protected decisions](#sec-3f)
  - [3g. Levers reviewed and excluded](#sec-3g)
- **[4. Upstream evidence and decisions](#upstream)**
  - [4a. Boot manager, presets and command-line ownership](#sec-4a)
  - [4b. CachyOS kernel defaults and EPP by release](#sec-4b)
  - [4c. Parameter meaning and readback](#sec-4c)
  - [4d. GPU scheduler firmware](#sec-4d)
  - [4e. Memory, vendor packages and network policy](#sec-4e)
  - [4f. Graphics stack, game runtime and desktop](#sec-4f)
  - [4g. Source ratings of the managed settings](#sec-4g)
- **[5. Corrections and limits](#corrections)**
  - [5a. Corrections and superseded statements across 7.310.0 r2 → 7.312.0](#sec-5a)
  - [5b. Firmware cross-check](#sec-5b)
  - [5c. What remains uncertain](#sec-5c)
- **[6. Security, integrity and recovery](#exposure)**
  - [6a. Network access and device isolation](#sec-6a)
  - [6b. Local execution, telemetry and privacy](#sec-6b)
  - [6c. Availability and data integrity](#sec-6c)
- **[7. Verify the deployed host](#host)**
  - [7a. Host, versions and root layout · `T0-3`, `A2`, `T4-9`, `T4-10`, `G-25`, `G-28`](#sec-7a)
  - [7b. Boot entries, active kernel options and parser diagnostics · `T3`, `T4`, `G-34`](#sec-7b)
  - [7c. CPU policies, PCIe, clocksource, module values and XDNA · `T0-2`, `T0-6`, `T2-7`, `T3-1`, `G-4`, `G-16`, `G-21`, `G-23`, `G-29` to `G-31`, `G-33`, `G-36`, `G-37`](#sec-7c)
  - [7d. Power, sensors, GPU firmware and memory · `T0-1`, `T0-4`, `A4` to `A6`, `G-1`, `G-2`, `G-5`, `G-24`, `G-32`, `G-35`, `G-39`, `G-40`](#sec-7d)
  - [7e. Memory pressure and networking · `T0-5`, `T0-8`, `T2-5`, `G-3`, `G-8`](#sec-7e)
  - [7f. Firewall, units and recovery · `T0-7`, `T2-8`, `T4`](#sec-7f)
  - [7g. Session and graphics · `T1`, `G-6`, `G-7`, `G-9`, `G-10`, `G-38`, `G-40`](#sec-7g)
  - [7h. Version-locked verification · `A3`](#sec-7h)
- **[8. Reference data](#reference)**
  - [8a. Array sizes and validation](#sec-8a)
  - [8b. Performance settings and the fifteen review sites](#sec-8b)
  - [8c. Configured values and ownership](#sec-8c)
  - [8d. Generated sizes and SHA-256](#sec-8d)
  - [8e. All 18 generated bodies (`01` to `18`)](#sec-8e)
  - [8f. Reconciliation after an addition, change or removal](#sec-8f)
  - [8g. Gates, exits and recovery](#sec-8g)
- **[9. What ry-verify checks](#coverage)**
  - [9a. Full static checks](#sec-9a)
  - [9b. Runtime checks and kernel readbacks](#sec-9b)
  - [9c. Silent drift, omissions and A3](#sec-9c)
  - [9d. Isolated verification cases](#sec-9d)
- **[10. Reproduction and test boundaries](#reproduction)**
  - [10a. Inputs, isolating the generators and measuring bytes](#sec-10a)
  - [10b. Reproduction commands](#sec-10b)
  - [10c. Test inventory and exceptions](#sec-10c)
  - [10d. Publication checks](#sec-10d)
- **[11. Scope and review contract](#contract)**
  - [11a. Boundaries](#sec-11a)
  - [11b. What every revision must deliver](#sec-11b)
  - [11c. Change accounting for this edition](#sec-11c)
- **[12. Sources](#source-register)**
- **[13. Index](#index)**
  - [13a. Advisories, tier findings and gaming candidates](#sec-13a)
  - [13b. Managed configuration files (`01` to `18`)](#sec-13b)
  - [13c. Alphabetical subject, parameter and symbol index (`A`–`Z`)](#sec-13c)

<a id="provenance"></a>

## 0. Provenance

<a id="sec-0a"></a>

### 0a. Scope and assumptions

- **Target [medium]** · The owner's record describes a Beelink GTR9 Pro v2.2 mini PC with an AMD Ryzen AI Max+ 395 (`16` Zen 5 cores across two `8`-core CCDs, `32` threads, `2 × 32 MiB` L3, `55 W` default TDP, `45–120 W` cTDP, `100 °C` Tjmax), Radeon 8060S integrated graphics (`gfx1151` / `GC 11.5.1`, `40` CUs up to `2,900 MHz`), `128 GB` unified `LPDDR5X-8000` (`256-bit`), dual M.2 NVMe, dual Realtek `RTL8127` 10GbE NICs (`[10ec:8127]`, distinct from v1 Intel E610 boards), MediaTek `MT7925` Wi-Fi 7 / Bluetooth 5.4 and an XDNA 2 NPU (`1022:17f0`). The reference BIOS (`GTRPRPI1001C` / PI `1.0.0.1c`) reserves `32 GiB` UMA for graphics. Both companion READMEs assume a manual `85 W` flat SPL/fPPT/sPPT ceiling and a `90 °C` temperature limit, whereas `gtr9-pro-bios-reference` `1.11.3` documents `Auto` (`120 W` compiled ceiling) for SPL/PPT (`G-1`, `G-35`). The display is a BenQ PD3420Q at `3440 × 1440` and fixed `60.000 Hz` (no VRR).
- **Last deployment evidence [medium]** · Neither `gtr9-postboot-log-analysis` `7.42.0` nor any public sibling repository embeds host logs or measurement outputs. The owner last reported a deployed version at `7.255.0` on `2026-10-27`, and the older `295 OK` verifier count came from `7.203.0` on `2026-09-17`. Plain `ext4`, the `wlan0` Wi-Fi default route, two 10GbE links that were down and the router DoT/DNSSEC policy come from earlier reports (`T0-3`, `T0-8`, §6a). Each can change independently and needs local confirmation on `7.312.0`.
- **Evidence boundary [high]** · This review used the uploaded `7.311.0` archive, live first-party GitHub files fetched by full commit SHA (`ry-install`, `ry-verify`, `gtr9-postboot-log-analysis`, `gtr9-pro-bios-reference` and sibling GTR9 Pro tools), live CachyOS and Arch repository databases, unpacked package payloads (`systemd-boot-manager 26-1`), upstream Linux/Mesa/firmware/Proton/vkd3d/Gamescope/`systemd` trees as of `2026-12-25`, and isolated `fish` generator and validation runs. Nothing was read from or executed on the owner's machine.
- **Evidence rule [high]** · A configuration value, file presence, version label, generated-file digest or passing check establishes only that state. An effect on behavior, input latency, power or frame time requires a controlled measurement meeting §3d.
- **Confidence** · `[high]` marks a reproducible source result, direct package/binary inspection or primary specification. `[medium]` marks a deployment assumption, conditional inference or dated owner report. `[low]` marks weak or disputed evidence. `UNCERTAIN` means available evidence cannot settle the question without host data.
- **Terminology** · *The pair* refers to `ry-install` and `ry-verify` together, *the pin* to their two commits in §0b and *the vendor* to CachyOS. Full verification is `ry-verify --verify`, the silent probe is `ry-verify --check`, and post-boot correlation uses `build_report.py` from `gtr9-postboot-log-analysis`. Strix Halo is AMD's codename for this processor; `gfx1151` and `GC 11.5.1` name its GPU, MES its scheduler and KIQ its kernel interface queue. EPP is the CPU energy performance preference, DPM the GPU performance level, GTT the system memory the GPU maps via TTM and ESP the EFI system partition. Findings `A1`–`A6` and `T0`–`T5` live in §2, and `G-1`–`G-40` live in §3.

<a id="sec-0b"></a>

### 0b. Immutable inputs and cross-checked companion repositories

The supplied `cachyos-tuning-audit-main.zip` (`124,402 B`, SHA-256 `d82043ba50abb68219f24be4915f59aef7340135976ca3d302100116d90bd557`) carries the GitHub ZIP comment [`46092d89`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/46092d895650e488e1e8788167e5b05616d7fab7), the `7.311.0` r2 edition of `2026-12-22` (which replaced the first `7.311.0` upload [`c884e8ff`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/c884e8ff2c2beee1f4e0602d4b4a3265e62ea256) and `7.310.0` r2 [`6360cb00`](https://github.com/ryanmusante/cachyos-tuning-audit/tree/6360cb000e7518cd27c9184d2d5533a8bbfcbec9)). All three extracted files matched commit `46092d89` byte for byte, and `main` on GitHub held zero newer commits on `2026-12-25`.

| Supplied `7.311.0` input | Lines | Bytes | SHA-256 |
|---|---:|---:|---|
| `CHANGELOG.md` | 725 | 50,385 | `f175b5930b08020abed5e990057487bd64fd39d6f2e4671e7237faa34f9a684d` |
| `README.md` | 89 | 9,361 | `955c97311f3cdf4ac5b155df1e5cd499f273b024c4f2d6d4ba32d9ad3ace8468` |
| `cachyos-tuning-audit.md` | 2,131 | 274,203 | `ca4e95eb015dc3c25eed024d7fe4c671c57d8aeeded12b2dc798c7329847214d` |

**Companion repositories [high]** · On `2026-12-24` UTC both companion `main` branches advanced through `7.312.0` and a documentation/PDF pass (`ry-install-main.zip` `298,648 B`, SHA-256 `3d8cada8ebd928e020f17321c50c40e46e2e66f079ee0c81f9d252cd8a0893df`; `ry-verify-main.zip` `229,425 B`, SHA-256 `30ea58541b4aa21acab0bc51d514551a1efe84ea47e016176258142943a8f0a9`), remaining at these commits on `2026-12-25`. Note that the Git tag `ry-install` still points to older commit `ec412a554184bbece3e4adf16749073985f8c1ca`, whereas tag `ry-verify` matches `b179ac7684b4`.

| Source | Current commit (`7.312.0` / `7.42.0` / `1.11.3`) | Previous commit |
|---|---|---|
| `ry-install` | [`82d7513c05cd9b9bd527f99461a3b078e2c1503b`](https://github.com/ryanmusante/ry-install/tree/82d7513c05cd9b9bd527f99461a3b078e2c1503b) (`2026-12-24T04:58:45Z`) | [`484f3d16`](https://github.com/ryanmusante/ry-install/tree/484f3d16459c77a0d9546f2469a4f93037932c33) (`7.311.0`) |
| `ry-verify` | [`b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359`](https://github.com/ryanmusante/ry-verify/tree/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359) (`2026-12-24T05:01:03Z`) | [`373f440c`](https://github.com/ryanmusante/ry-verify/tree/373f440c1b13bb6f45f3b322ec27a4906115c5b5) (`7.311.0`) |
| `gtr9-postboot-log-analysis` | [`663a1856e2df57debcbb368f89ee6177eb168fde`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/663a1856e2df57debcbb368f89ee6177eb168fde) (`7.42.0`, `2026-12-24T05:01:34Z`) | Cross-checked companion log analyzer |
| `gtr9-pro-bios-reference` | [`a5ca3248d90cd3f332f8d6f4646748b1559bb2de`](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/a5ca3248d90cd3f332f8d6f4646748b1559bb2de) (`1.11.3`, `2026-12-17T23:31:40Z`) | Cross-checked BIOS `GTRPRPI1001C` reference |

| `7.312.0` / `7.42.0` file | Lines | Bytes | SHA-256 |
|---|---:|---:|---|
| [`ry-install / ry-install.fish`](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish) | 4,561 | 405,650 | `d469d26f23fb3ffce50f728fc436a5e5ec4b854cb2c6f08749e33a5edc5d8e0a` |
| [`ry-install / README.md`](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md) | 426 | 36,444 | `d6a702be229aa2e333e0717e682aee2bc6c364fe02ab860268082c226049bce0` |
| [`ry-install / CHANGELOG.md`](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/CHANGELOG.md) | 1,318 | 50,490 | `a8ff59135b3917c0ad7d5428d8bee14501268a375c176847045c01777ec839de` |
| [`ry-install / LICENSE`](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/LICENSE) | 21 | 1,069 | `2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64` |
| [`ry-install / README.pdf`](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.pdf) | 19 pp. | 188,584 | `a76d3b837ef8e598457338521d12c7af4656b78d57e20da52ee362331d4acb58` |
| [`ry-verify / ry-verify.fish`](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish) | 3,353 | 295,723 | `76de80414cbd40ba6506913873e31fb9b66dd21c2d153b8ac2a8201d0f9c8605` |
| [`ry-verify / README.md`](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.md) | 175 | 15,998 | `e6ab06e6cc730860a6d15f8f041f15cbd497b39d31b8af2c207803f35fb010fb` |
| [`ry-verify / CHANGELOG.md`](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/CHANGELOG.md) | 1,201 | 45,223 | `c7bc03989d0d049a4b62d369ad7b4b7ac5fa63f2b4ee0c07a4f728d81dc604cb` |
| [`ry-verify / LICENSE`](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/LICENSE) | 21 | 1,069 | `2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64` |
| [`ry-verify / README.pdf`](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.pdf) | 10 pp. | 143,673 | `1fcb4fd1624f79f8f59615b0d030213dfc983154ea2cac5cd3e4abc98f79526c` |
| [`gtr9-postboot-log-analysis / build_report.py`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/build_report.py) | 9,036 | 522,493 | `6d82b785205fdbc03204cd033ada7d0d2ef3d023187dbe92f507eabeeef91198` |
| [`gtr9-postboot-log-analysis / README.md`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.md) | 451 | 40,765 | `332f6b06df7917c03b2ff97f6e30af4089ce3ba8df08b465960714095135d3af` |
| [`gtr9-postboot-log-analysis / CHANGELOG.md`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/CHANGELOG.md) | 1,225 | 51,729 | `401d1a24547ac34548de60a70623bc03d393167b938d26a43aab648f5a2323d9` |
| [`gtr9-postboot-log-analysis / README.pdf`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.pdf) | binary | 179,214 | `63204918a86e5942071b5f26cdebbcade1a12cfe6d47ce36db9bf7fd38ed1d9f` |
| [`gtr9-pro-bios-reference / README.md`](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/a5ca3248d90cd3f332f8d6f4646748b1559bb2de/README.md) | 238 | 23,264 | `2db1a4cdf706d1a34b139ad9b090e383b533f79fb65a9daf8206b064138acb8a` |

Unlike `7.311.0`, the two companion `README.pdf` files (`ModDate: 2026-12-24 04:53:34 UTC`) are **standalone ReportLab guides** with structured tables and callouts (`19` pages for `ry-install` covering the six phases, 18 targets, 15 kernel parameters and exit matrix; `10` pages for `ry-verify` covering `--verify` vs `--check` and exit triage) rather than verbatim exports of `README.md`. Both match all `7.312.0` counts and flags (§5a).

To recognize older local checkouts: `7.311.0` scripts have SHA-256 `53f1f62ed17199ccdc93dc61234532a0221fd8b4ae72a0c06b0889226b1d69be` (`ry-install.fish`) and `eabfb6a5a6b14456d5cb3d8d36864a3f5c5b8520aabd191d62894357acb81675` (`ry-verify.fish`); `7.310.0` scripts have `e58b577aafa2ecd48ab529658b0cf9fd5d256a81ad97400f5ddb5c148fcd8cb0` and `a196ab77c6b7bf100d9bbe4b3a357284e4459748b10b550de042de2beaa086d8`.

`I` and `V` stand for line prefixes in the pinned `7.312.0` installer and verifier; a number after `I` or `V` is a 1-based line in that script. Verify local checkouts with §7h (`git rev-parse HEAD` misses uncommitted working-tree edits).

<a id="sec-0c"></a>

### 0c. Package evidence

[high] Package archives and compressed repository databases (`cachyos.db`, `cachyos-v3.db`, `cachyos-v4.db`, `cachyos-znver4.db`) were fetched from the CachyOS [`x86_64`](https://mirror.cachyos.org/repo/x86_64/cachyos/) and [`Zen 4/5`](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/) mirrors, the [CachyOS archive](https://archive.cachyos.org/archive/cachyos/) and Arch mirrors, and inspected as files without host installation.

| Package payload | Captured / DB verified | SHA-256 | Inspected material |
|---|---|---|---|
| [`linux-cachyos 7.4.0-4` (`znver4`)](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/linux-cachyos-7.4.0-4-x86_64_v4.pkg.tar.zst) | 2026-12-25 | `21eba121b8a22ee11cfee90ef081fa9b8a2ea798f4cee2001a48178434e948a5` | Current `znver4` build replacing `7.4.0-1` (`06fffbfd3b52…` of `2026-12-22`); single `gfx1151` pipe (`A5`) and `AMD-Vi PerfOpt` (`G-34`) |
| [`linux-cachyos-headers 7.4.0-4` (`znver4`)](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/linux-cachyos-headers-7.4.0-4-x86_64_v4.pkg.tar.zst) | 2026-12-25 | `75c912450f9a0b1787e71fc03b3ea4bbe1a2e06813e67b50a35300dfd6468cd9` | Current `znver4` headers replacing `7.4.0-1` (`9ac7291dec53…` of `2026-12-22`, §4b) |
| [`linux-cachyos-eac 7.4.0-3` (`znver4`)](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/linux-cachyos-eac-7.4.0-3-x86_64.pkg.tar.zst) | 2026-12-25 | `34da58c3a3bc550d184a9f9d0a5160ce8566a72ff91a2427d2cd99a09817b1f2` | Easy Anti-Cheat kernel on `znver4`, now on `7.4.0` without pipe 1 (§4a, `A5`) |
| [`linux-cachyos-lts 6.18.69-1` (`znver4`)](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/linux-cachyos-lts-6.18.69-1-x86_64_v4.pkg.tar.zst) | 2026-12-25 | `2b7e23b29eb465e35d0f3b345e9ac9339254c5445d5ede365f032ded0cfa2cd1` | Fallback LTS kernel for `A5` |
| [`systemd-boot-manager 26-1`](https://mirror.cachyos.org/repo/x86_64/cachyos/systemd-boot-manager-26-1-any.pkg.tar.zst) | 2026-12-25 | `fbc4de66cc91dd421a446e8a92552113a4fb939dcddb1e6d9f2c57d28a93581e` | Unpacked `usr/bin/sdboot-manage` (`16,458 B`, SHA-512 prefix `17bf6ef28fbe`), `.PKGINFO` (`depend = initramfs`) and three hooks (`T4-9`, §4a) |
| [`systemd-boot-manager 25-1`](https://archive.cachyos.org/archive/cachyos/systemd-boot-manager-25-1-any.pkg.tar.zst) | 2026-12-18 | `58f5c0e2d366813e14053e1fcfe38a3e0f6d69ec8eec4da1b6f378c6a4a6dacd` | Replaced on mirror by `26-1`; `usr/bin/sdboot-manage` SHA-512 prefix `b2604fba8b80` |
| [`systemd-boot-manager 24-1`](https://archive.cachyos.org/archive/cachyos/systemd-boot-manager-24-1-any.pkg.tar.zst) | 2026-12-13 | `c95ef4496edf7182e0c6267cf7aade182bbf300df780af8c4165fadf545a281b` | Archive copy; `usr/bin/sdboot-manage` SHA-512 prefix `76c0f0b67664` (§4a) |
| [`linux-firmware-amdgpu 1:20261124-1`](https://mirror.cachyos.org/repo/x86_64/cachyos/linux-firmware-amdgpu-1%3A20261124-1-any.pkg.tar.zst) | 2026-12-18 | `ea3f6d9557ae7a7132e2c5438593a9cb02c9622961e39e21be2db7122e01a0ee` | `GC 11.5.1` MES `0x96`, KIQ `0x75` (§5b) and `gc_11_5_1_pfp.bin` v1.0 header (`G-24`); identical in upstream tag `20261224` |
| [`cachyos-settings 1:1.4.9-1`](https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-settings-1%3A1.4.9-1-any.pkg.tar.zst) | 2026-12-25 | `7d8f81e9b46e05e4aa111b195fb9994579fa341983d0bfbe1123ab24cc80f02c` | `70-cachyos-settings.conf`, `zram-generator.conf`, `30-zram.rules`, `60-ioschedulers.rules` and `ntsync.conf` |
| [`cachyos-gaming-applications 1.0.0-4`](https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-gaming-applications-1.0.0-4-any.pkg.tar.zst) | 2026-12-25 | `fbd5958c24fb94ab56c64f207c83e15f7312aa38387e59b0a8872a91f8ce7ec9` | `.PKGINFO` dependency list (`G-15`) |
| [`cachyos-gaming-meta 1:1.0.0-9`](https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-gaming-meta-1%3A1.0.0-9-any.pkg.tar.zst) | 2026-12-25 | `8bf3c710afb4e830db40f681f041ec59b0d28a90a8588e388a31d6a18a0608c1` | `.PKGINFO` (23 gaming dependencies) and `99-splitlock.conf` |
| [`mkinitcpio 42.2-1`](https://geo.mirror.pkgbuild.com/core/os/x86_64/mkinitcpio-42.2-1-any.pkg.tar.zst) | 2026-12-25 | `7c412bc5f45a145e11794d85d0c7945f038452a29655af4d4d433db1ae9db972` | Main configuration and `hook.preset` template |

**Signature evidence [high]** · Detached signature `systemd-boot-manager-26-1-any.pkg.tar.zst.sig` (`438 B`, SHA-256 `f6fa6dad8792d60cefb4de12a546b1a65701bf2b68614d0840bda4e8a4472233`) was captured beside `26-1`. Prior CachyOS captures returned `VALIDSIG` for [CachyOS's published fingerprint](https://wiki.cachyos.org/cachyos_basic/download/) `882DCFE48E2051D48E2562ABF3B607488DB35A47`, and [`mkinitcpio`](https://archlinux.org/packages/core/any/mkinitcpio/) for [Lukas Fleischer](https://archlinux.org/people/developers/) at `2E36D8620221482FC45CB7F2A91764759326B440`. Repository `.db` SHA-256 fields matched the downloaded `26-1` archive directly.

<a id="sec-0d"></a>

### 0d. Upstream snapshot on 2026-12-25

[high] Checked on `2026-12-25` UTC across `kernel.org/releases.json`, CachyOS tier databases (`cachyos`, `cachyos-v3`, `cachyos-v4`, `cachyos-znver4`), Arch `core`/`extra`/`multilib`/`core-testing`, GitLab firmware tags and upstream GitHub trees. Notice the **mid-rollout asymmetry** across CachyOS tiers: `znver4` and `v3` already carry `linux-cachyos 7.4.0-*`, while `generic` and `v4` remain on `7.3.9-1`.

| Component | `2026-12-22` → `2026-12-25` | Source and consequence |
|---|---|---|
| Linux | **7.4** mainline (`2026-12-20`, no `7.4.1` or `7.5-rc1` yet), `7.3.10` → **7.3.11** stable (`2026-12-23`), `6.18.70` → **6.18.71** longterm (`2026-12-23`) | [kernel.org `releases.json`](https://www.kernel.org/releases.json), [`ChangeLog-7.3.11`](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.11), [mainline `v7.4`](https://github.com/torvalds/linux/blob/v7.4/Makefile). **Both `7.4` and `7.3.11`** carry `commit 8125240b6d69` disabling `gfx1151` pipe 1 (`A5`). |
| `linux-cachyos` | **7.3.9-1** `generic` and `v4`, `7.3.9-1` → **7.4.0-3** `v3`, `7.4.0-1` → **7.4.0-4** `znver4`, recipe **7.4.0-3** (`24673f8b`). `linux-cachyos-eac`: **7.3.9-1** `generic` and `v4`, **7.4.0-2** `v3`, **7.4.0-3** `znver4`. `linux-cachyos-lts`: **6.18.68-1** `generic`/`v3`/`v4`, **6.18.69-1** `znver4`. `linux-cachyos-rc`: **7.4.rc5-2** `generic`, **7.4.rc7-1** `v3`/`v4`/`znver4` | [`x86_64`](https://mirror.cachyos.org/repo/x86_64/cachyos/), [`v3`](https://mirror.cachyos.org/repo/x86_64_v3/cachyos-v3/), [`v4`](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-v4/), [`znver4`](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/) and [`CachyOS/linux-cachyos`](https://github.com/CachyOS/linux-cachyos/commit/24673f8b02051128bcaa0fcfcc13f6dbb81edc36). On `znver4` and `v3`, both `linux-cachyos` and `linux-cachyos-eac` are now pipe-1-free (`A5`). |
| Mesa and RADV | **26.3.3** upstream (`26.3.4` scheduled `2026-12-30`; `main` `27.0.0-devel`). `3:26.3.3-1` across `v3`, `v4` and `znver4` (`1:26.3.3-1` in Arch `extra`/`multilib`). `generic` remains `3:26.3.2-3` (`mesa`, `vulkan-radeon`) and `3:26.3.1-1` (`lib32-*`) | [Mesa `26.3.3` notes](https://docs.mesa3d.org/relnotes/26.3.3.html), [release calendar](https://docs.mesa3d.org/release-calendar.html) and tier databases. `26.3.3` fixes the RADV Anti-Lag pacer stall (`G-27`). Generic `lib32-vulkan-radeon` remains stale (§7g). |
| Firmware | CachyOS and Arch `core`: **1:20261124-1**. Upstream tagged **20261224** (`6569e83cfaab`, `2026-12-24`; Arch `core-testing` **20261224-1** on `2026-12-25`) | [Upstream tags](https://gitlab.com/kernel-firmware/linux-firmware/-/tags) and [Arch `core-testing`](https://archlinux.org/packages/core-testing/any/linux-firmware/). Tag `20261224` keeps `gc_11_5_1_mes_2.bin` (`0x96`), `mes1.bin` (`0x75`) and `pfp.bin` (v1.0) byte-identical (§5b), and updates all three `MT7925` images to patch header `20261126112940a` (`G-8`). |
| Boot and init | `systemd-boot-manager` `25-1` → **26-1**. Arch `core` **mkinitcpio 42.2-1** unchanged, `systemd` `262.3-1` → **263-1** (`2026-12-24`) | [`CachyOS-PKGBUILDS`](https://github.com/CachyOS/CachyOS-PKGBUILDS/commit/a4b99d76fd7de191c4fff078cec393512a6f2775), [`mkinitcpio`](https://archlinux.org/packages/core/any/mkinitcpio/), [Arch `systemd`](https://archlinux.org/packages/core/x86_64/systemd/) and [`systemd` `v263` NEWS](https://github.com/systemd/systemd/blob/v263/NEWS). `26-1` skips redundant `bootctl update` calls and depends on `initramfs` (`T4-9`). `systemd 263` adds `net.vsock.child_ns_mode=local`, docked display-sleep retention in `logind`, `resolvectl` Varlink and local `.onion` `NXDOMAIN`, with zero conflict against the 18 managed files. |
| `cachyos-settings` | **1:1.4.9-1** unchanged (`HEAD` `323f895aa389` of `2026-12-19`) | Generic mirror and [`CachyOS-Settings`](https://github.com/CachyOS/CachyOS-Settings/commit/323f895aa3896bc9f073865df855e6cf05affe37). |
| Gaming packages | `cachyos-gaming-applications` **1.0.0-4** and `cachyos-gaming-meta` **1:1.0.0-9** on mirror (recipe `1:1.0.0-10`). `gamescope` `3.17.0-1`/`3.17.3-2` → **3.17.4-2** on `generic`, `v3` and `znver4` (`3.17.0-1` on `v4`; **3.17.4-1** in Arch `extra`, `2026-12-23`) | Tier databases and [Arch `gamescope`](https://archlinux.org/packages/extra/x86_64/gamescope/). `gamescope 3.17.4` keeps `HasCapSysNice()` high-priority queue fallback (`G-24`). |
| `proton-cachyos` | `proton-cachyos-slr` **1:11.0.20261204-1** stable (`cachyos-11.0-20261221-nightly` prerelease tagged `2026-12-25`) | [SLR source](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton) and [changelog](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/CHANGELOG.md#L1-L7). |
| Runtime and shell | DXVK **3.2.1**, `vkd3d-proton` **3.2**, MangoHud **0.8.4-1** (`v0.8.5-rc2` latest tag), `gtk4` **1:4.24.2-1**, `fish` **4.10.0-1** (Arch `extra`, `2026-12-22`), `bluez` **5.88-1**, `wireplumber` **0.5.21-1**, `kwin` **6.8.4-3**, `powerdevil` **6.8.4-1** | [DXVK](https://github.com/doitsujin/dxvk/releases/tag/v3.2.1), [`vkd3d-proton`](https://github.com/HansKristian-Work/vkd3d-proton/releases/tag/v3.2), [MangoHud](https://github.com/flightlessmango/MangoHud/releases/tag/v0.8.5-rc2), [Arch `fish`](https://archlinux.org/packages/extra/x86_64/fish/) and Arch `extra`. |
| GitHub trackers (verified live `2026-12-25`) | [MangoHud #1794](https://github.com/flightlessmango/MangoHud/issues/1794), [`systemd` #33579](https://github.com/systemd/systemd/issues/33579) and [`ROCm/TheRock` #10703](https://github.com/ROCm/TheRock/issues/10703) **open**; [`systemd` #37079](https://github.com/systemd/systemd/pull/37079) **open draft PR** (unmerged); [`systemd` #33973](https://github.com/systemd/systemd/issues/33973) and [ROCm #6165](https://github.com/ROCm/legacy-rocm-build/issues/6165) **closed** | Read directly via GitHub API (HTTP 200). `TheRock #10703` documents `gfx1151` TCP page faults above `~2.1 GHz sclk` under compute load, stable at a `2,000 MHz` cap (§4g, `G-40`). |
| Freedesktop trackers | `drm/amd` [#6107](https://gitlab.freedesktop.org/drm/amd/-/work_items/6107) closed (`Closes:` tag confirmed in `ChangeLog-7.3.11`). [#6342](https://gitlab.freedesktop.org/drm/amd/-/work_items/6342), [#6293](https://gitlab.freedesktop.org/drm/amd/-/work_items/6293), [#6075](https://gitlab.freedesktop.org/drm/amd/-/work_items/6075), [#6089](https://gitlab.freedesktop.org/drm/amd/-/work_items/6089), [#6299](https://gitlab.freedesktop.org/drm/amd/-/work_items/6299), [#6143](https://gitlab.freedesktop.org/drm/amd/-/work_items/6143), [#6164](https://gitlab.freedesktop.org/drm/amd/-/work_items/6164), [#4867](https://gitlab.freedesktop.org/drm/amd/-/work_items/4867), [#5481](https://gitlab.freedesktop.org/drm/amd/-/work_items/5481), [#5581](https://gitlab.freedesktop.org/drm/amd/-/work_items/5581) and Mesa [#16943](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16943), [#17036](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17036), [#17321](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17321), [#17243](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17243), [#16492](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16492) open as of `2026-12-22`; [#16959](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16959) closed in Mesa `26.3.3` | `gitlab.freedesktop.org` enforced an Anubis JS challenge on `2026-12-25` (§12); none of the five open Mesa IDs appears in `relnotes/26.3.3.html`. |

Compare the running kernel, installed packages and **already cached** repository metadata in `fish`:

```fish
uname -r
set -l audit_packages linux-cachyos linux-cachyos-lts mesa vulkan-radeon lib32-vulkan-radeon linux-firmware-amdgpu systemd systemd-boot-manager mkinitcpio cachyos-settings cachyos-gaming-applications cachyos-gaming-meta proton-cachyos-slr gamescope mangohud gtk4 fish
pacman --query $audit_packages
env LC_ALL=C pacman --sync --info $audit_packages | string match -r '^(?:Repository|Name|Version)\s+.*'
```

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="changes"></a>

## 1. Changes from 7.311.0

<a id="sec-1a"></a>

### 1a. What changed across the pair

[high] Both `7.312.0` scripts were fetched at their `main` `HEAD` commits and executed in isolated `fish` fixtures (§10). The `7.311.0` baseline figures were re-verified from the `7.311.0` scripts in the same environment.

| Measure | `7.311.0` | `7.312.0` | Significance |
|---|---:|---:|---|
| Source lines, `ry-install` / `ry-verify` | 4,147 / 3,065 | 4,561 / 3,353 | +414 / +288 (+702 combined) |
| Source bytes, combined | 599,229 | 701,373 | +102,144 (`405,650` + `295,723`) |
| Fish function declarations | 261 / 201 | 290 / 217 | +29 / +16. `ry-install` adds 30 and removes `_idf_use_sudo_for_dst`; `ry-verify` adds 17 and removes `_vsb_preset_configs`. 109 existing bodies changed in `ry-install` and 73 in `ry-verify` (§10c). |
| Shared function names | 83 | 85 | 59 equal and 26 different. Both add `_hand_sudo` (equal) and `_db_lck_held` (different); `_echo`, `_log`, `_mkinitcpio_hook_exists` and `_msg_print` now differ. |
| Verification function group | 83 | 89 | 12 `_verify_*` + 77 helpers across 14 prefixes (`_vsb_` 13 → 17, `_vss_` 9 → 10, `_vrsv_` 13 → 14; §9). |
| Embedded config constants | 47 / 43 | 47 / 43 | All 42 shared constants remain equal; both scripts add top-level `_RY_ON_HUP` (§10a). |
| Length checks | 22 / 18 | 22 / 18 | Same literals (`I750`, `V529`). |
| Managed files, system + user | 15 + 3 | 15 + 3 | Same order and destination paths (`I628–634`). |
| Generated bytes (default) | 6,314 | 6,314 | **`0 B`** delta across all 18 default files. With non-default `BLACKLIST_AMDXDNA=true`, file 15 is `173 → 166 B` (`-7 B`). |
| User environment / sysctl / kernel options | 12 / 9 / 15 | 12 / 9 / 15 | Same ordered values. |
| Governor / EPP / DPM | `powersave` / `performance` / `high` | Same | Policy intent unchanged (`I654`, `I658`, `I660`). |
| Full installer dependencies | 42 required + 7 optional | 45 required + 7 optional | `_ry_check_deps` (`I1546`) adds `pacman-conf`, `sort` and `truncate`; startup also requires `sh` (`I201`). |

Historical pair transitions live in the [`7.311.0` r2](https://github.com/ryanmusante/cachyos-tuning-audit/blob/46092d895650e488e1e8788167e5b05616d7fab7/cachyos-tuning-audit.md#changes) and [`7.310.0` r2](https://github.com/ryanmusante/cachyos-tuning-audit/blob/6360cb000e7518cd27c9184d2d5533a8bbfcbec9/cachyos-tuning-audit.md#changes) editions.

<a id="sec-1b"></a>

### 1b. Operational changes in 7.312.0 and post-boot analyzer alignment

[high] Every row below was confirmed directly in the `7.312.0` `fish` sources ([installer changelog](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/CHANGELOG.md), [verifier changelog](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/CHANGELOG.md)) and cross-checked against [`gtr9-postboot-log-analysis` `7.42.0`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/CHANGELOG.md).

| Change | Scope | New behavior in `7.312.0` | See also |
|---|---|---|---|
| Builtin shadowing and startup shells | Both | `builtin functions -e (builtin -n)` (`I12`, `V12`) erases user functions or aliases named like `fish` builtins (`exit`, `set`, `test`). Both run `builtin cd /` after clearing `PWD` variable handlers (`I195`, `V202–203`), allow `nohup` runs (`_RY_ON_HUP`), abort cleanly on `Ctrl-C` during a `sudo` check and accept `NOPASSWD` rules beside password rules. `ry-install` additionally requires `sh` (`I201`, exit `3`). | §8g |
| UTF-8, PUA and home validation | Both | `ENV_VARS` values containing invalid UTF-8, Unicode noncharacters or private-use characters, and invalid `HOME` paths under `fish` 3, now exit `3` at startup (`I813–835`, `V588–610`). `ry-verify` sanitizes control and invalid bytes in output as `?` (`_tty_str`). | §8a |
| State and backup ownership | Both | `ry-verify` exits `3` if log directories under `~/ry-install` belong to another user or link out (`V222–245`), and warns on foreign-owned or symlinked `~/ry-install/backups` (`V2028`) while noting that `.ry.orig` can hold `ry-install`'s own content (`T4-11`). User files under `/boot` get mode `0600` except on VFAT. | §8g |
| Package disk preflight and conflict swaps | `ry-install` | `_packages_fit` / `_packages_need` (`I1630–1648`, `DISK_CHECK_PACKAGES`) refuse non-Btrfs installs lacking `/usr` space for missing packages and downloads (exit `3`). Interrupted or disk-full `pacman` steps repair or rerun; provider conflicts such as `mesa-git` swap cleanly to repository packages; root-only `pacman.conf` reads via `_pac_read`; root network preflight ignores user shell proxies. | §8g |
| Pacman lock and non-UTF-8 boot guards | Both | `--install-file` refuses boot-critical files while `/var/lib/pacman/db.lck` exists (`I4096`, exit `3`), and boot rebuilds refuse when a package manager holds `db.lck` (`_mki_lock_refused` at `I3575`, `I4137`, exit `4`). `_hand_sudo` (`I1755`, `V1536`) prepends `LC_ALL=C.UTF-8` in non-UTF-8 multibyte locales (such as `ja_JP.EUC-JP`) where `grep -P` in `sdboot-manage` would otherwise wipe entries and write none back. | `T4-3`, §8g |
| Boot-entry parser, `root=UUID=` and kernel gaps | Both | `_pbs_entry_read` (`I3505`) and `_vsb_entry_read` (`V1491`) parse entries as `systemd-boot` does and fail entries it drops (empty, foreign-arch or mixed `linux`/`uki`/`efi`; `ry-install` exits `4`). `_pbs_check_kernels` (`I3559`) exits `4` and `_vsb_entry_gap` (`V1633`) fails when an installed non-UKI kernel lacks a regular boot entry (`linux-cachyos-eac` excluded in `ry-verify` with an `eac-setup` hint). `_vsb_entry_options` (`V1524–1527`) fails a mismatched final `root=UUID=` token. | `T4-3`, `T4-9`, §9a |
| Kernel token override detection | `ry-verify` | `_kp_last` (`V1235`) fails in `--verify` (boot entries and `/proc/cmdline`) and exits `10` in `--check` (`V2170–2173`) whenever a later token overrides any of the 15 `KERNEL_PARAMS` or `rw` (such as from an `sdboot-manage.conf.d` drop-in). | `T3`, §§9a–c |
| Bash, `systemd`, `udev` and `nftables` fidelity | `ry-verify` | `_ry_sourced_var` (`V1140`), `_chk_bash_syntax` (`V1243`) and `_sysctl_shown` (`V2846`) parse shell-sourced, `systemd`, `udev` and NetworkManager files (including `[device-*]` sections and symlinked/stricter connection files) as their daemons do, failing ignored or unparseable settings and empty sysctls. `_vss_nft_load` (`V1761`) fails an `/etc/nftables.conf` that `nft` rejects. | §§9a–b |
| Dormant firewall and `ufw` handoff | Both | `_nft_input_drop_live` (`I3161`, `V3219`) rejects a `flags dormant` `inet filter` table (`FAIL` in `--verify`, exit `10` in `--check` and reloaded by `ry-install`). `ry-install` masks `ufw.service` only after `nftables` is both live and enabled (`WARN` otherwise, even when `ufw` is inactive, `I3169–3279`). Ping matching ignores comments and log prefixes. | `T4-4`, §6a |
| Silent `--check` `systemd-resolved` probe | `ry-verify` | `_check_phase_units` (`V2263–2269`) requires an installed `systemd-resolved.service` to be active, exiting `10` when it is down (matching `--verify`'s `FAIL`). | §9c |
| Self-managed Wi-Fi regdomain and multipath | Both | `_vre_regdom` (`V2992–3013`) checks a self-managed card's own WIPHY regulatory domain (`phy#N (self-managed)`, used by `mt7925e` from Linux `7.3` on) before falling back to `global`. `ry-install` defers `NetworkManager` restarts whenever any leg of a multipath default route uses Wi-Fi. | §7e, §8f, §9b |
| `fstab` safety and 11-target `pending-apply` | `ry-install` | `_fstab_atomic_replace` (`I2874`) preserves non-UTF-8 `/etc/fstab` rows and refuses rewrites when `findmnt --verify` gives no verdict (`_far_no_verdict` at `I2869`). `~/ry-install/pending-apply` expands from four targets to all 11 same-boot reloadable targets (`gtr9-postboot-log-analysis` `7.42.0` matches this retry matrix). | §§8f, 8g |
| Post-boot log analyzer (`7.42.0`) | Sibling | `build_report.py` (`7.42.0`) extends tested compatibility to `ry-install` `7.304.0–7.312.0` and `ry-verify` `7.265.0–7.312.0` (requiring `--bugreport cachyos-bugreport.log` and a `ry-verify --verify` `verify-*.jsonl` log; `--check` logs are rejected), checks overridden kernel tokens across `4,096` cmdline characters, requires full `dmesg` + journal reads before calling a boot `Healthy` and adds/splits `drive-health` (`HIGH`), `machine-check` (`HIGH`), `machine-check-corrected` (`WATCH`), `verify-unlogged` (`MED`, `LOW` for `WARN`-only), `systemd-oomd` (`MED`), `start-failed` (`WATCH`), `kernel-trace` (`LOW`), `aer-firmware`/`fan-speed`/`usb-lpm`/`audio-default` (`INFO`) and GPU compute-queue reset rules. | §0b, §7d, §7h |

**Generated difference [high]** · Under the default `BLACKLIST_AMDXDNA=false`, **zero generated bytes changed** between `7.311.0` and `7.312.0` (`6,314 B`; deployment-order stream `89ac55f0584dcf7e199c6992565c47a7d9bec1ec19dab7c9cb64a183ff85888f`). Hosts still carrying a `7.310.0` or older `/etc/nftables.conf` (`1,049 B` vs `1,105 B` ICMPv6 comment) read `MISMATCH` until redeployed with `fish --no-config ~/src/ry-install/ry-install.fish --install-file /etc/nftables.conf` (diff first, because `/etc/nftables.conf` has no backup copy and reloading flushes unrelated live tables, §6a). Only hosts customized to `BLACKLIST_AMDXDNA=true` see a `7.312.0` byte change, where `/etc/modprobe.d/60-ry-modules.conf` shortened from `173` to `166 B` on a comment edit.

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="queue"></a>

## 2. Action queue and findings

**Execute this four-step pre-change verification sequence before running any upgrade, boot rebuild or game benchmark:**

1. **Kernel and single-pipe gate (`A5`, [§7a](#sec-7a), [§7d](#sec-7d)).** Check `uname -r`. If the running kernel falls inside `7.3.0` to `7.3.10` or any `7.4` release candidate (`gfx_0.1.0` second graphics pipe active), back up `/boot/loader/entries` as root, confirm at least `200 MiB` free on `/boot` and follow the six-step `A5` transition in [§2b](#sec-2b) from a text console (`Ctrl+Alt+F3`) to boot `linux-cachyos 7.4.0+` (`7.4.0-4` on `znver4`, `7.4.0-3` on `v3`), upstream `7.3.11+` or `linux-cachyos-lts` (`6.18.69-1`).
2. **Display-sleep reset gate (`A6`, [§7d](#sec-7d)).** Scan the kernel journal for `system reset reason [0x08000800]`. If that reset appeared after display blanking, set KDE **Turn off screen** to **Never** before starting package updates or long captures (a locked session otherwise blanks at `60 s`).
3. **Boot-entry and backup provenance gate (`T4-3`, `T4-9` to `T4-11`, [§7b](#sec-7b), [§7f](#sec-7f)).** Confirm non-empty kernel/initramfs images, matching final `root=UUID=` tokens and `32`-field option sequences across `/boot/loader/entries/*.conf`; restore any custom or `cachyos-eac.conf` entries removed by `sdboot-manage 26-1`; and inspect `.ry.orig` / `.ry.bak` headers before trusting pre-`7.309.0` backups.
4. **Version-locked host baseline (`A3`, [§7h](#sec-7h)).** Run the SHA-256-locked `ry-verify 7.312.0` (`--verify` followed by `--check`) probe as a normal desktop user, and optionally pair `cachyos-bugreport.log` + `verify-*.jsonl` in `gtr9-postboot-log-analysis 7.42.0` (`build_report.py`) before measuring [§3](#gaming) (`G-1` to `G-40`).

<a id="sec-2a"></a>

### 2a. Findings matrix

Impact rates the consequence of getting the finding wrong. Risk rates the proposed **read, preservation step or documentation correction**; live boot edits, firewall flushes and reboot tests carry much higher operational risk and are gated separately. `A5` is rated directly for its kernel transition. `KEEP` leaves the profile unchanged; `FIX` updates audit guidance or, for `A5`, moves off an affected kernel.

| Item | Current state | Call | Recommended action | Impact | Risk | Evidence |
|---|---|---|---|---|---|---|
| `T0-1–8` | Dated `7.158.0` host reads | `KEEP` | Retain as historical baselines; re-measure on `7.312.0` | Med | Low | §2b `T0` table |
| `A1` | PCIe ASPM link read | `KEEP` | Retain `T0-2` history; revisit on BIOS or kernel change | Low | Low | `T0-2` |
| `A2` | Active Proton tool unknown | `UNCERTAIN` | Record installed `proton-cachyos-slr` and per-title Steam pick | Med | Low | `G-14`, §7a |
| `A3` | `7.203.0` (`295 OK`) only | `UNCERTAIN` | Capture post-login `7.312.0` `ry-verify` + `7.42.0` report | High | Low | §7h, §9 |
| `A4` | MES `0x92` (`2026-09-30`) | `UNCERTAIN` | Pair running MES/KIQ sysfs values with `20261124`/`20261224` (`0x96`) | Med | Low | §4d, §5b, §7d |
| `A5` | `7.3.0–7.3.10` / `7.4-rc` pipe 1 | `FIX` | Run Linux `7.4.0+` (`7.4.0-4` `znver4`), `7.3.11+` or `6.18` LTS fallback | High | High | `G-24`, §7d |
| `A6` | DCN 3.5.1 display-off reset | `UNCERTAIN` | Scan journal for `0x08000800`; disable screen power-off if present | High | Low | §7d |
| `T1-1` | 21 active MangoHud keys | `KEEP` | Keep `cpu_temp` off on `0.8.4`; note APU `vram` = VRAM + GTT | Low | Low | `V1837`, `G-2` |
| `T1-2,3,5` | Closed user-session items | `KEEP` | Keep global Wayland/FSR 4 variables absent; 21 HUD keys verified | Low | Low | `V465`, `V1837` |
| `T1-4` | No backup on 3 user files | `KEEP` | Preserve custom `environment.d`, MangoHud and WirePlumber edits | High | Low | `I2239` |
| `T2-1,6–8` | Closed system-config items | `KEEP` | Keep netdev budgets out; preserve retries, module and ping checks | Med | Low | §4e, §9b |
| `T2-2` | `ct state invalid` first | `KEEP` | Keep drop order; `7.312.0` also checks `nft -c` and dormant flag | Med | Low | `V1761`, `V1772` |
| `T2-3` | RAPL `energy_uj` `0400` | `KEEP` | Keep restricted permissions; MangoHud reads APU `hwmon` power | Med | Low | `T0-4`, §6b |
| `T2-4` | `amd_pstate=active` | `KEEP` | Confirm `amd-pstate-epp` driver and `performance` EPP live | Med | Low | `V2383` |
| `T2-5` | Vendor `zram` swappiness | `UNCERTAIN` | Read live `vm.swappiness` (`100` sysctl vs `150` `udev` rule) | Med | Low | `V2953`, `G-3` |
| `T3-1` | `processor.max_cstate=1` | `KEEP` | Retain owner cap; verify active `cpuidle` driver | Med | Low | §7c, `G-33` |
| `T3-2,5` | Closed cmdline tokens | `KEEP` | Keep `clearcpuid` and `amd_iommu=on/off` absent | Med | Low | `I642` |
| `T3-3` | `fsck.mode=force` + `yes` | `KEEP` | Audit `systemd-fsck` boot journal and `commit=10` exposure | High | Low | `T0-3`, §6c |
| `T3-4` | Dual PCIe/MT7925 ASPM off | `KEEP` | Retain both controls; confirm `ASPM Disabled` across links | Med | Low | `T0-2`, §4c |
| `T3-6` | 15 kernel parameters | `KEEP` | `7.312.0` fails overridden tokens (`_kp_last`) in entries and live | High | Low | `T4-9`, `V1235` |
| `T3-7` | `nowatchdog` + NMI `0` | `KEEP` | Verify all three watchdog sysctls read `0` | Med | Low | `V2438` |
| `T4-1` | Legacy fallback entries | `UNCERTAIN` | Enumerate actual entries; `22-1` to `26-1` emit no fallback entry | High | Low | `V1491`, §4a |
| `T4-2,7,8` | Closed boot/ICMPv6 items | `KEEP` | Retain `zstd -3`, base ICMPv6 and exact loader hook target | Med | Low | §8, §9 |
| `T4-3` | `REMOVE_EXISTING="yes"` | `KEEP` | Preserve custom/`eac` entries outside `/boot/loader/entries` | High | Low | `I641`, `V1633` |
| `T4-4` | `nftables` / `ufw` handoff | `UNCERTAIN` | `7.312.0` masks `ufw` only after live + enabled `nftables`; verify live | High | Low | `I3161`, `V3219` |
| `T4-5` | Six advisory sweeps | `KEEP` | Review `WARN` and `INFO` rows even when `--check` exits `0` | Med | Low | `V2272` |
| `T4-6` | Sweep-order claim | `KEEP` | Remains withdrawn (exact order in `T4-5` table) | Low | Low | `V2274` |
| `T4-9` | `systemd-boot-manager 26-1` | `FIX` | Account for `26-1` (`17bf6ef28fbe`), `32` fields and dual-`root=` rule | High | Low | `I4163`, §4a |
| `T4-10` | Root storage topology | `UNCERTAIN` | Confirm plain `ext4` backing device chain with §7a | High | Low | `I709`, `V503` |
| `T4-11` | Five backup copy targets | `FIX` | Verify `.ry.orig`/`.ry.bak` provenance before restoring pre-`7.309.0` hosts | High | Low | `I2105`, `V2023` |
| `T5` | Protected owner choices | `KEEP` | Enforce scope and retirement checks across all 40 gaming levers | High | Low | `I640–682` |

**Overall documentation verdict · PASS-WITH-FIXES.** None of the three `FIX` rows alters any tuning value, array count, validation literal or default generated byte in either `7.312.0` script. The host itself has no deployment verdict until §7h runs locally.

<a id="sec-2b"></a>

### 2b. T0 — Historical measurements and advisories A1 to A6 · PASS-WITH-FIXES

[medium] Eight observations from the 7.158.0 edition, as supplied.

| ID | Returned observation | Evidence limit |
|---|---|---|
| T0-1 | Two idle samples. Package 21.33 / 21.69 W, cores 3.93 / 4.20 W, Busy% 0.13 / 0.24. | Reference for matched idle tests only. |
| T0-2 | Every inspected PCIe link showed `ASPM Disabled`, including links advertising L0s/L1 and L1 substate capability. | Confirms link state at capture. The incremental effect of each ASPM control is unmeasured. |
| T0-3 | Root filesystem was ext4. | An ext4 filesystem can sit above encryption, LVM or RAID. Confirm its backing device for T4-10. |
| T0-4 | One labeled k10temp channel, Tctl on `temp1_input`. No Tdie or Tccd label. `energy_uj` mode 0400. | Identify the source of each HUD metric separately. |
| T0-5 | Two reads of `/proc/net/softnet_stat`, the second after about twice as much traffic. Zero drops and squeezes on all 32 CPUs. | Reassess only on representative load, especially after a route change. |
| T0-6 | Global `dynamic_epp` read disabled, per-CPU EPP read `performance`. | The global node exists in 7.1 and 7.2 and, since 6.18.52, [also in 6.18 LTS](https://github.com/gregkh/linux/blob/v6.18.71/drivers/cpufreq/amd-pstate.c#L1751). Linux 7.3 [removed it](https://github.com/torvalds/linux/blob/v7.3/drivers/cpufreq/amd-pstate.c#L1844-L1848) (§4b). |
| T0-7 | Four `.ry.bak` and two `.ry.orig` files. | The 2026-09-17 run left no `.ry.bak`, and no `.ry.orig` remained in `/etc` by 2026-10-02. |
| T0-8 | Foreign `resolv.conf` mode, both 10 GbE links down, default route through `wlan0`. | Re-read the route for any comparison with G-8. |

| Advisory | Status | What is known and what to do next |
|---|---|---|
| A1 | Answered by T0-2 | Revisit if firmware, kernel or PCI topology changes. |
| A2 | Open | Record the installed proton-cachyos build and the compatibility tool actually selected for the title. §7a has the reading and G-14 the reason. |
| A3 | Open for this pair | The 7.203.0 run on 2026-09-17 returned 295 OK (211 static + 84 runtime), zero FAIL, WARN and GEN_FAIL, 17/17 matches and zero reported parser rejections. That count is no threshold for this pair. No baseline followed the last reported deploy (§0a). Collect a new result after the intended deploy, reboot and graphical login. |
| A4 | Open | MES `0x91` and KIQ `0x75` on 2026-08-14, then MES `0x92` on 2026-09-30 with no package record. Take the next reading as §7d describes. The current GC 11.5.1 MES image encodes `0x96` (§5b). |
| A5 | Open | Linux 7.3.0 to 7.3.10 and every 7.4 release candidate run a second graphics pipe that can hang this GPU in games and in KWin (evidence in G-24, log lines in §7d). Linux 7.4 removes it. [Linux 7.3.11](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.11), released on `2026-12-23`, also carries the fix (`commit 8125240b6d69`). Move to `7.4.0` or later (`7.4.0-4` on `cachyos-znver4`, `7.4.0-3` on `cachyos-v3`), or to `7.3.11+` once packaged on your tier. 6.18 LTS [never had the pipe](https://github.com/gregkh/linux/blob/v6.18.71/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L54), but the same log was reported there too (§7d). It also lacks L3-aware scheduling (G-16) and PerfOpt (§6a), and CachyOS [builds it without ThinLTO](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos-lts/PKGBUILD#L91) or an AutoFDO profile. Use LTS as the fallback, or until your repository has a fixed kernel. A laptop with this GPU ([drm/amd #6164](https://gitlab.freedesktop.org/drm/amd/-/work_items/6164)) hung on 7.3.4 and 7.3.5 with MES `0x88`, `0x92` and `0x96` and with the GPU level at `high`, so neither a firmware update nor this profile prevents it. Follow the steps below even without a hang. Classify a hang that has already happened with the log table in §7d. |
| A6 | Open | [drm/amd #6342](https://gitlab.freedesktop.org/drm/amd/-/work_items/6342), opened on 2026-12-21, has an AI Max+ 395 desktop hard-resetting about two seconds after every display powers off, on 7.3.6 to 7.3.10. The next boot logs reset reason `0x08000800`. On this display engine (DCN 3.5.1) Linux allows the deepest idle state [only while no display is enabled](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_dmub.c#L451-L470), the same from 6.18 to 7.4. With sleep masked by the pair, a blanked screen is this machine's idle state. Search for that reset reason with the last command in §7d. If it appears and the screen had blanked just before that reset, set **Turn off screen** to **Never** in KDE's power settings and avoid every other way of switching all displays off. A longer delay is not enough, because a [locked session](https://github.com/KDE/powerdevil/blob/v6.8.4/PowerDevilProfileSettings.kcfg#L64-L66) still blanks after 60 s by default. The reported workaround `amdgpu.dcdebugmask=0x800` would be a 16th kernel option in both scripts and is not proposed without that evidence. The report also cites the same symptom and workaround on an AI Max 385. The reporter has two displays connected and has not tested with only one. [#5581](https://gitlab.freedesktop.org/drm/amd/-/work_items/5581) uses the same workaround against a different freeze on a Strix Point laptop. |

**A5 step by step [high for the loader's behavior].** These steps apply if `uname -r` shows 7.3.0 to 7.3.10 or a 7.4 release candidate. They call the running kernel package `linux-cachyos`. If yours is another build, such as `linux-cachyos-bore`, read that name instead. On `2026-12-25` `cachyos-znver4` ships `linux-cachyos` `7.4.0-4` (and `linux-cachyos-eac` `7.4.0-3`), and `cachyos-v3` ships `linux-cachyos` `7.4.0-3` (and `linux-cachyos-eac` `7.4.0-2`), all without the second pipe. The `generic` (`cachyos`) and `cachyos-v4` repositories still hold `7.3.9-1`, so on those two tiers `linux-cachyos-lts` (`6.18.68-1`, or `6.18.69-1` on `znver4`) remains the maintained fallback without pipe 1, while `linux-cachyos-rc` remains at `7.4.rc7-1` (`7.4.rc5-2` generic). If you run one of these two, add `linux-cachyos` to the command in step 2 and judge that package in step 4. At the reboot in step 4 choose that package's entry in the menu, because the saved entry can be another one. The LTS source supports this machine's [Wi-Fi](https://github.com/gregkh/linux/blob/v6.18.71/drivers/net/wireless/mediatek/mt76/mt7925/pci.c#L13-L23), [Ethernet](https://github.com/gregkh/linux/blob/v6.18.71/drivers/net/ethernet/realtek/r8169_main.c#L227) and [NPU](https://github.com/gregkh/linux/blob/v6.18.71/drivers/accel/amdxdna/amdxdna_pci_drv.c#L39-L54) and every kernel option in the profile. Its [configuration](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos-lts/config) builds all three drivers. The `7.4.0-4` (`znver4`) and `7.4.0-1` packages (§0c) carry the same drivers and options. Step 2 installs LTS in every case, because an upgrade to 7.4.0 replaces the old kernel and leaves nothing to fall back on. Step 2, both copy commands, the two §7b blocks and the loader commands of steps 3 to 6 were tested (§10c).

1. Run §7a, §7b and the recovery-copy list in §7f. Copy the entry directory to a new folder with `sudo cp --recursive /boot/loader/entries ~/boot-entries` and list it with `sudo ls ~/boot-entries`. Do not use a wildcard, because your user normally cannot read that partition, and fish then reports no match although entries exist. `/boot` needs at least 200 MiB free, the installer's own stop limit (§8c). Have a live USB ready, because an interruption during step 2 can leave nothing bootable.
2. Leave `linux-cachyos` installed, close games and run `sudo pacman -Syu linux-cachyos-lts`, best from a text console (Ctrl+Alt+F3), because a KWin hang can end the desktop session and its terminal. Keep the screen on until it finishes (A6), because the package hooks delete the old kernel images and the boot entries before they write new ones. The same upgrade moves `linux-cachyos` to the version in your repository. With the generic `lib32-vulkan-radeon` that upgrade can also break 32-bit Vulkan games (§0d), so run the `ldd` check in §7g before you judge the new kernel by such a game.
3. Repeat the first two §7b blocks. The first lists each kernel and initramfs image with its size, the second compares each entry's options and root. Do not reboot until both entries have the right root and nonempty images. Then copy only the hand-written entries back, for example `sudo cp ~/boot-entries/memtest.conf /boot/loader/entries/`, and run `sudo eac-setup` if you use the Easy Anti-Cheat entry (§4a). Last, run `sudo bootctl set-timeout 10`, so that the loader shows its menu for ten seconds at every start. The profile hides that menu, and the key that opens it [can be missed](https://man.archlinux.org/man/systemd-boot.7.en).
4. Read the new version with `pacman -Q linux-cachyos`. **If it is 7.3.11 or later and not a release candidate**, reboot. The loader starts the saved `linux-cachyos` entry, which is now the fixed kernel. If it fails, choose the LTS entry in the menu at the next power-on.
5. **If it is 7.3.10 or older, or a release candidate**, run `sudo bootctl set-oneshot linux-cachyos-lts.conf` and reboot to start LTS once. If LTS fails, the next power-on returns to `linux-cachyos`, which can be a newer 7.3 build than the one you ran before. If LTS works, choose it in the menu at the next start. systemd-boot [remembers a menu choice but not a one-time boot](https://github.com/systemd/systemd/blob/v262.3/src/boot/boot.c#L3231-L3254) and then keeps starting LTS. When a fixed `linux-cachyos` is installed later, hold Space at power-on and choose its entry once.
6. Confirm the kernel with `uname -r`. Repeat the §7d log check after some hours of use, then hide the menu again with `sudo bootctl set-timeout ""`.

For `A3`, record the §7h output and optionally feed `cachyos-bugreport.log` plus the JSONL logs into `gtr9-postboot-log-analysis` `7.42.0` (`build_report.py`). For a deployment from `7.248.0` on, an `nftables.conf` older than `7.311.0` (§1b) and a `99-ry-perf.rules` older than `7.310.0` each read `MISMATCH` on a comment alone (plus `60-ry-modules.conf` before `7.312.0` only if `BLACKLIST_AMDXDNA=true`). File 18, the WirePlumber roles file, arrived in `7.256.0`, so a default-config machine last deployed at `7.255.0` fails the content comparison on exactly those three files.

<a id="sec-2c"></a>

### 2c. T1 — User session · PASS

- **T1-1 [high].** Keep 21 active MangoHud directives. `cpu_power` and `vram` remain on and `cpu_temp` commented. On this APU the HUD's `vram` figure already includes GTT (G-2). On Strix Halo, MangoHud 0.8.4 [takes the GPU driver's temperature first](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/cpu.cpp#L295-L310) and shows 0 °C. [0.8.5-rc1 falls back to the k10temp value](https://github.com/flightlessmango/MangoHud/commit/4f75139fc36d5ced2b6fb861038376232c78c056). The older [MangoHud #1794](https://github.com/flightlessmango/MangoHud/issues/1794), last read on 2026-12-13, has a zero `cpu_power` with `cpu_temp` on, but on a 9800X3D with a discrete card. A HUD change requires both generators ([installer](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L1024-L1050), [verifier](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish#L786-L812)) and the literal list at V1837–1838. See G-9 for logging.
- **T1-4 [high].** No recovery copy covers the user files `10-environment.conf`, `MangoHud.conf` and `51-ry-bluez-roles.conf` (§8g). Keep custom content independently.
- **Closed [high].** T1-2 removed the global Proton Wayland request in 7.156.0. T1-3 retired the remaining FSR 4 switches (T5). T1-5 has covered every active HUD directive since 7.197.1.

<a id="sec-2d"></a>

### 2d. T2 — Managed configuration · PASS

Service reloads and external overrides (§8f) and per-connection settings (G-8) can still change effective behavior.

- **T2-2 [high].** Keep invalid-state drop before established/related and loopback. This intentionally drops an invalid packet even on loopback. Upstream examples differ on this order (§4e). V1772 checks individual statements. A pure reordering is caught by the full-file comparison.
- **T2-3 [high].** Keep access to `energy_uj` [restricted](https://github.com/torvalds/linux/commit/949dd0104c496fa7c14991a23c03c62e44637e71). [MangoHud 0.8.4](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/cpu.cpp#L732-L796) tries hwmon, then positive AMD APU power telemetry before falling back to RAPL, the processor's energy counters. §6b gives the reason for the restriction.
- **T2-4 [high].** Keep `amd_pstate=active` explicit. It is also the CachyOS default (§4b). Another mode would also need another `EXPECTED_SCALING_DRIVER` (§8b).
- **T2-5 [high for source, medium for expected runtime].** The vendor's sysctl file and its zram rule set different swappiness values (§4e). Read the live value and identify its last writer (§7e) before diagnosing drift. §9b lists how V2953–2972 reports swap.
- **Closed [high].** T2-1 left both netdev budget settings (retired in 7.157.0) out after T0-5. T2-6 covers `autoconnect-retries-default=0`. T2-7 covers the eight readable module parameters (§4c). T2-8 covers the IPv4 line in the live ping probe (§9b).

<a id="sec-2e"></a>

### 2e. T3 — Kernel command line · PASS

**Where to look [high].** Both scripts require 15 kernel options (§8a) made of letters, digits and `._,=-`, and render the list twice (§4a). Only `ry-install` writes the two files, `/etc/kernel/cmdline` and `/etc/sdboot-manage.conf`. V1349 and V1406 check the source files, V1501 the boot entries, and V2294 and silent V2167 the running command line (§9). In `7.312.0`, `V1406` checks `/etc/kernel/cmdline`'s `root=UUID=`, `V1524–1527` checks the last `root=UUID=` in each regular Linux boot entry, and `_kp_last` (`V1235`) fails any managed option overridden by a later token in entries or `/proc/cmdline`.

- **T3-1 [high].** Retain `processor.max_cstate=1` by decision. It limits [acpi_idle state indices](https://docs.kernel.org/admin-guide/pm/cpuidle.html) when that driver is active (§7c). Sources disagree about its net benefit (G-33).
- **T3-3 [high].** Keep `fsck.mode=force`, restored in 7.195.0 after the earlier switch to `auto`, and `fsck.repair=yes`. [systemd-fsck(8)](https://man.archlinux.org/man/systemd-fsck.8.en) requests a full check and answers yes to every repair prompt, not only the safe ones, **when the checker runs**. Check the initramfs, filesystem type, mount policy and fstab pass number.
- **T3-4 [high].** Keep `pcie_aspm.policy=performance` and `mt7925e.disable_aspm=1`. The second returned in 7.123.0. The [Linux PCIe policy](https://github.com/gregkh/linux/blob/v7.3.10/drivers/pci/pcie/aspm.c#L291-L318) requests ASPM and clock power management off on links Linux controls. [`pcie_aspm=off`](https://docs.kernel.org/admin-guide/kernel-parameters.html) leaves firmware settings alone. T0-2 showed ASPM disabled on every inspected link while the profile shipped both settings.
- **T3-6 [high].** The source cmdline has 17 fields, the 15 kernel options, `rw` and `root=UUID=…`. Count the rendered entry separately under T4-9.
- **T3-7 [high].** Keep `nowatchdog`, which returned in 7.204.0. `kernel.nmi_watchdog=0` stops only the hard-lockup detector, so this option adds the loss of the soft-lockup detector (§4c).
- **Closed [high].** T3-2 left `clearcpuid=umip` out in 7.160.0. T3-5 retired `amd_iommu=on` in 7.164.0. The [AMD parser](https://github.com/gregkh/linux/blob/v7.3.10/drivers/iommu/amd/init.c#L3802-L3839) has no `on` branch in 7.3.10 or 7.4. See §6a for the effect of the retained `iommu=pt`.

<a id="sec-2f"></a>

### 2f. T4 — Boot, recovery and firewall · PASS-WITH-FIXES

**T4-9 · FIX in this audit [high].** Identify the installed manager and inspect its generated entries now. The [CachyOS mirror](https://mirror.cachyos.org/repo/x86_64/cachyos/) now ships `systemd-boot-manager-26-1-any.pkg.tar.zst` (built `2026-12-22`, replacing `25-1` of `2026-12-15`). Versions `25-1` and [`26-1`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/a4b99d76fd7de191c4fff078cec393512a6f2775/systemd-boot-manager/sdboot-manage#L304-L328) both append `LINUX_OPTIONS` to a populated `/etc/kernel/cmdline` and clear existing entries first (`T4-3`). With both `7.312.0` inputs unmodified and a matching root UUID, a regular entry has **32 fields**: the 17 of `/etc/kernel/cmdline` (`T3-6`) plus a second copy of the 15 kernel options. Since `25-1` (retained in `26-1`), the manager compares the file's `root=` against the mounted root's UUID, PARTUUID and device; if none matches, it appends the detected `root=UUID=`, producing two `root=` tokens (`ry-verify` `7.312.0` checks the final `root=UUID=` at `V1524–1527`). Version `26-1` additionally skips `bootctl update` when the ESP's installed `systemd-boot` version is already current (avoiding non-zero `-ESTALE` returns on `systemd ≥ 262`) and relaxes its package dependency from `mkinitcpio` to `initramfs` (`is_mkinitcpio_installed()`).

**By installed version.** §4a shows what each manager version writes. Under 21, check the derived root, surviving fallback entries and their images. Under 22, expect each option once. From `23-1` on, expect the `32` fields, and under `25-1` or `26-1` also look for a second `root=`. For an unknown build, inspect the installed manager and its entries. The installer then prints the 23-and-later advice as a hint only (I4163–4176).

With a missing or empty cmdline, versions `25-1` and `26-1` emit the detected `root=UUID=` and `LINUX_OPTIONS` without `rw` on this layout. Version 24 also emitted `rw`. The [CachyOS boot guide](https://wiki.cachyos.org/configuration/boot_manager_configuration/) covers only `LINUX_OPTIONS`. The manager also reads `/etc/kernel/cmdline`, so check that file, `/etc/sdboot-manage.conf` and the drop-ins (§4a).

**Decision rule.** If every option appears twice with the same value, leave both files alone, because no supplied evidence shows a performance loss. A conflicting value, unexpected root, stale drop-in or missing entry requires investigation before reboot. Avoid one-sided edits. A single-file run on either source can regenerate entries with the other source still stale.

**Compatibility calculation, conditional only.** A future profile that drops 21 support could keep the complete 342-byte cmdline and emit `LINUX_OPTIONS=""`, which would remove the repeats. Removing the obsolete fallback assignment too yields **502 → 180 B** for `/etc/sdboot-manage.conf` (SHA-256 `f62b00c971ed987953a8ce91170b9a9645cd836f477b5325a7c1e74791802531`). It would touch both generators, the installer's key check (I1808), the verifier's sdboot-manage checks (V1367–1371), the guidance in both scripts and the installer README. On 21 or when the full cmdline is absent this variant could lose the tuned kernel options. **Do not apply it to this pair.**

**T4-1 · Legacy fallback [medium].** Do not assume every deployment has a fallback. Manager 22 and later write no fallback entry, and 21-1 misses a fallback image under `/boot` (§4a). A 21-style `LINUX_FALLBACK_OPTIONS="quiet"` keeps **one** of the 15 kernel options. With the referenced [CachyOS config](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/config), a boot from such an entry gets a translated lazy DMA default, firmware-default ASPM and a possible zswap-on window until the zram rule runs. It also lacks the explicit IPv6 disable, the C-state cap, the forced fsck policy and `nowatchdog`.

**T4-3 · Recovery and entry ownership [high].** Require the ESP mounted at `/boot`, or `/boot` linked to its mount point, with no separate XBOOTLDR. `DEFAULT_ENTRY=manual` has no effect, because managers `21-1` to `26-1` never act on it. [`default @saved` and `timeout 0`](https://man.archlinux.org/man/loader.conf.5.en) control systemd-boot, subject to EFI overrides. Holding a key before it launches can show the menu. `editor no` disables its command-line editor. Confirm the selected entry when the `LoaderEntryLastBooted` EFI variable is missing, as on the first boot under `@saved` or after an NVRAM reset, or names a deleted entry.

- `REMOVE_EXISTING="yes"` in `/etc/sdboot-manage.conf` (`SDBOOT_REMOVE_EXISTING` in the scripts) makes every regeneration delete all entries first, hand-written and Easy Anti-Cheat ones included (§4a). The [package hook](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-kernel-update.hook) triggers regeneration on a kernel install or update. The `25-1` and `26-1` hooks ignore `linux-cachyos-eac`, whereas the [packaged `24-1` hook](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-kernel-update.hook) does not. First copy needed entries out of `/boot/loader/entries`, as in step 1 of A5. The T4-11 copies exclude them.
- Confirm the paths, selected root and nonempty kernel and initramfs files for each intended entry. In `7.312.0`, `ry-verify` (`_vsb_entry_gap` at `V1633`, `_vsb_entry_options` at `V1501`) fails when an installed non-UKI regular kernel lacks a boot entry or carries a wrong `root=UUID=`, and `ry-install` (`_pbs_check_kernels` at `I3559`) exits `4` on an incomplete kernel rebuild. However, deleted **non-kernel** entries (`memtest.conf`, dual-boot OS entries) and `cachyos-eac.conf` still go unnoticed, and the image check still proves only non-empty regular files inside `$BOOT`. Keep a live USB. The installer README's [boot-failure steps](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L353-L386) rebuild images and entries from a chroot, with the ESP mounted at the link's target if `/boot` is a symlink. **Stop before reboot on exit 4, a DO NOT REBOOT warning, an unresolved boot-file write or readback, or a missing intended entry, whatever the exit code (§8g).** Inspect package operations, hook output, recovery copies and the actual regenerated entries in that order.
- A third-party [mkinitcpio configuration](https://man.archlinux.org/man/mkinitcpio.8.en) can override the managed settings. Presets explicitly passing a configuration can bypass the drop-in directory even when they name the standard file.

**T4-10 · Root-layout check [high].** The installer refuses a detected Btrfs subvolume, ZFS, device-mapper or md root, depending on the target (table under Root and boot boundaries in §8g). The shipped cmdline lacks subvolume and encryption options, and the hooks lack the matching storage setup. A failed source lookup, an LVM `/dev/<vg>/<lv>` link without a working `realpath` or a source outside `/dev` still leaves the topology unknown. Confirm the device chain with §7a.

**T4-11 · FIX in this audit [high].** Check where each copy came from before restoring it. Since 7.309.0 the installer attempts an original and a rolling copy of the four boot files and of a rewritten `/etc/fstab` (§8g). Releases 7.176.0 to 7.308.x kept only the rolling `.ry.bak`. Where they rewrote a file more than once, that copy and any `.ry.orig` seeded from it hold `ry-install`'s own content ([README](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L171-L176)). Compare each copy with §8e. `mt7925e.disable_aspm=1` among its options or a first line starting with `# ry-install:` means it is `ry-install`'s own output, not a recovery source. Their absence proves nothing. Before 7.203.0 `loader.conf` began with `# systemd-boot loader configuration` and `mkinitcpio.conf` with `# mkinitcpio configuration`. In an fstab copy the mark is `lazytime` with `commit=10` on the ext4 rows, because `noatime` can be stock. [Uninstall step 3](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L405-L408) says what to do per file. No `.ry.bak` was left after the 2026-09-17 run (T0-7), so a boot-file copy on this machine probably holds `ry-install`'s own content.

**T4-4 · Firewall handoff [high for control flow, medium for host outcome].** I3161–3279 takes the following steps when `ufw.service` is in `MASK`. Work at the machine itself, because the new ruleset accepts no new SSH or Remote Play connection (§6a).

1. `_csm_enable_nftables_first` requires `nftables.service` in `EXPECTED_SERVICES`. In `7.312.0`, it requires a non-dormant live `inet filter input` base chain with `policy drop` **and** `nftables.service` enabled (`NFT_PRE_ENABLE_NOT_ENABLED` logs when live but disabled), or tries to enable and start `nftables` and probes again. An expired sudo cache can leave the result unknown. Look in the run's JSONL log (§8g) for `NFT_PRE_ENABLE_SKIP`, `NFT_PRE_ENABLE_OK`, `NFT_PRE_ENABLE_FAIL`, `NFT_PRE_ENABLE_LAPSE` or `NFT_PRE_ENABLE_UNMANAGED`.
2. In `7.312.0` (`I3195–3255`), `_csm_prepare_ufw_masking` checks next-boot and live exposure before permitting any mask. When `nftables` is live-only (`unenabled`) or unconfirmed (`false`), a masked, uninstalled or inactive `ufw` (`_csm_ufw_inactive`, `I3185`) returns `2` (`UFW_MASK_DEFERRED`, loud `SECURITY:` warning), whereas an active or boot-enabled `ufw` returns `1` to withhold masking and preserve firewall coverage. Only when `nftables` is confirmed live **and** enabled (`true`) does an absent `ufw` binary return `0` immediately (`I3233`), or an active `ufw` run `ufw --force disable` (withholding the mask on failure, lost privilege or missing capture dir). Both nonzero returns remove `ufw.service` from `safe_mask` and mark the phase `WARN`.
3. In the same log, look for `UFW_MASK_DEFERRED`, `UFW_RULE_FLUSH_OK`, `UFW_RULE_FLUSH_FAIL`, `UFW_RULE_FLUSH_LAPSE`, `UFW_RULE_FLUSH_SKIP` and `SECURITY_POSTURE`. The posture message precedes the actual mask. Starting nftables can already have loaded the file containing `flush ruleset`. A full run's `enable --now` re-runs the oneshot (I3346), which flushes and reloads the live ruleset even when the file is unchanged.

**Verification boundary.** V1924 and V2750 check masks and unit state, V2544 the live input policy and V2535 the IPv4 ping accept (§§9a–b). A failed file deployment can still reach the service phase (§8g).

**T4-5 · Severity [high].** Keep the six advisory sweeps at their current levels. Review them even when `--check` exits 0. Full verification logs the same keys as the silent check.

| Verifier function | Full verification when found | Silent check evidence |
|---|---|---|
| `_vss_modprobe` | WARN on unmanaged `60-ry-*.conf` | `MODPROBE_STALE_DROPIN` before cached sudo is required |
| `_vssv_orphan_masks` | INFO on administrator masks outside `MASK` | `MASK_ORPHAN` after sudo and systemctl gates |
| `_vsb_sdboot_dropins` | WARN on possible overriding configuration | None |
| `_vsb_mkinitcpio_dropins` | WARN on drop-ins or another preset configuration, INFO when the preset explicitly selects the main file | None |
| `_vsu_wireplumber` | WARN on other role setters or property overrides | None |
| `_vsc_strays` | INFO for identified extra files beside managed paths. WARN `Package ownership unread` when `pacman -Qo` cannot be read (V2104), and package files then list as strays too | None |

**Closed [high for current behavior].** T4-2 retained zstd `-3`, which replaced `-1` in 7.158.0. T4-7 added the ICMPv6 base accept in 7.159.0. T4-8 narrowed the first post-hook from a broad boot glob to the exact loader path by 7.169.0. T4-6, a misreading of the `--check` sweep order, remains withdrawn (order in the table above).

<a id="sec-2g"></a>

### 2g. T5 — Protected decisions · PASS

**Apply these boundaries to §3.** Only a measured change or an explicit new decision reopens them.

| Area | Keep | Interpretation |
|---|---|---|
| CPU | `CPUPOWER_GOVERNOR=powersave` and `EPP_PREFERENCE=performance` | The governor moved to `powersave` in 7.204.0, back to `performance` in 7.209.0 and to `powersave` again in 7.217.0 on 2026-09-25. An [AMD P-State proposal](https://ratatoskr.run/lkml/2026/07/17328179) measured the EPP preference and the policy minimum, two separate controls (§4b), on a Steam Deck APU in Civilization VI. EPP `performance` instead of `balance_performance` cut p99.9 frame time by about 40%. Raising the busy core's minimum to nominal, as the `performance` governor does on every core, made it 13–21% worse. The author [attributes the frequency drop to that chip's firmware](https://ratatoskr.run/lkml/2026/07/17339260), so the size of the gain may not transfer. The [CachyOS guide](https://wiki.cachyos.org/configuration/general_system_tweaks/) also recommends `powersave` plus an EPP preference. |
| EPP | Five named choices only | `dynamic` lets the driver change the EPP with the platform profile and power source, and `custom` stands for a raw number. Neither belongs in the allowed set. |
| GPU | `GPU_DPM_LEVEL=high`, never `profile_peak` or a manual profile | The [AMDGPU documentation](https://docs.kernel.org/gpu/amdgpu/thermal.html) says that `high` forces the clocks to the highest power state. Pinning the level stopped a laptop's hang at AC plug-in ([#6089](https://gitlab.freedesktop.org/drm/amd/-/work_items/6089)) but does not prevent the hang in A5. |
| Platform | `BLACKLIST_AMDXDNA=false` with `iommu=pt`, C-state cap (T3-1), ASPM controls (T3-4), CPU mitigations (G-4), 32 GiB UMA reservation, no new THP policy | The NPU driver can load without a working NPU (§6a). The rest are owner decisions. |
| Display and BIOS | Fixed 60 Hz without adaptive sync, current BIOS settings | Owner decisions. No change is proposed. |
| Resolver | No upstream server, DoT or DNSSEC pin in the profile since 7.148.0 | Keep the reported router design. Requiring DoT to a plaintext-only LAN resolver could interrupt name resolution. |
| Audio | BlueZ auto-enable and three reconnect attempts, A2DP and BAP sink/source roles, no HFP/HSP | LE Audio stays off by the 2026-10-27 decision. The managed BlueZ file omits `Experimental` and `KernelExperimental`, so the two BAP roles [stay idle](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L326-L332). |
| Packages | Keep the gaming meta package, `lib32-mesa`, `MODULES=(amdgpu)`, Wi-Fi backend and `WINEDEBUG=-all` | Continue with no kernel or Mesa floor. A5 is host guidance, not a new floor. |
| Persistence | No new package-state ledger or report mode | A name removed from `PKGS_ADD` stays installed (§8f). `--report` was removed in 7.264.0. |

**Retirement checks.** Check absence in the effective arrays and managed files.

- The kernel options stay free of `tsc=reliable`, `8250.nr_uarts=0`, both UMIP clearing forms (`clearcpuid=umip` and `clearcpuid=514`), `amd_iommu=on`, `amd_iommu=off`, `ttm.pages_limit`, `amdgpu.gttsize`, `pcie_aspm=off` and `preempt=`.
- No global `AMD_VULKAN_ICD`, `DXVK_LOG_PATH`, `VKD3D_CONFIG`, `PROTON_ENABLE_WAYLAND`, `PROTON_FSR4_RDNA3_UPGRADE`, `FSR4_UPGRADE`, `PROTON_FSR4_UPGRADE`, `FSR4_WATERMARK` or `PROTON_FSR4_INDICATOR`. The five FSR 4 names left between 7.105.10 and 7.195.0.
- No declared additions of `ddcutil`, `git-delta`, `archlinux-contrib`, `dmemcg-booster`, `plasma-foreground-booster`, `scx-tools` or `scx-scheds`, and no `scx_loader.service`. The owner rejected sched_ext on 2026-08-15. No ModemManager mask, netdev budget pins (T2-1), `vm.swappiness` pin (removed in 7.171.0), `vm.page-cluster` pin, dedicated soft-mixer drop-in (7.229.0), `RY_REMOTE_PLAY_PORTS` (7.137.0), preemption advisory (7.139.0 r2), explicit `-T0` option (7.140.0) or legacy floor and NTP bypasses (`RY_INSTALL_SKIP_KERNEL_FLOOR_CHECK` and `RY_NO_NTP_REMEDIATION`).
- The old `60-ry-blacklist-amdxdna.conf` and `60-ry-mt7925e.conf` remain candidates for the stale-file sweep. Preserve the IPv4 ping and ICMPv6 accepts, all five sleep target masks and the single-header sysctl layout.

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="gaming"></a>

## 3. Gaming and performance

**Follow the safety-first sequence in [§3e](#sec-3e), beginning with the single-pipe kernel transition (`A5`).** Every step below preserves the pinned 18-file profile (`T5`) and isolates changes to reversible host reads or per-title Steam launch options.

This edition covers **40 source-rated candidates (`G-1` to `G-40`)**, organized into six numbered subsystem groups (`§§3b.1`–`3b.6`), including seven Strix Halo gaming and unified-memory levers (`G-34` to `G-40`) added on `2026-12-25`. Because no host frame-time CSV captures were supplied, every empirical effect size remains `not_determinable` until measured under [§3d](#sec-3d).

<a id="sec-3a"></a>

### 3a. Test conditions

**Assumptions [medium].** Target the machine in §0a driving its `3440 × 1440` panel at fixed `60.000 Hz` without adaptive sync (VRR). Each refresh interval is **`16.667 ms`** (`1.5` intervals = **`25.000 ms`** late-frame threshold in §3d). Because the panel cannot display more than 60 complete, tear-free frames per second, optimization focuses on tightening **p99 / p99.9 frame-time tails**, minimizing **input-to-photon queue latency**, eliminating **shader, cross-CCD and memory-pressure stalls** and holding **60.0 fps (`≤ 16.667 ms`)** at high visual quality.

Configured profile values live in [§8e](#sec-8e), upstream source ratings in [§4g](#sec-4g) and read-only host probes in [§§7b–g](#sec-7b).

<a id="sec-3b"></a>

### 3b. Gaming uplift matrix

Source ratings follow §4g (`G-21` and `G-24` state upstream kernel status). `New (25 Dec)` marks candidates `G-34`–`G-40`; `22 Dec` marks `G-27`–`G-33`. `T0` is read-only observation, `T1` a reversible per-title or session override, `T2` managed system configuration, `T3` kernel command line and `T5` a protected owner decision. No row authorizes an unmeasured edit to either companion script.

| ID | Lever | Gate state | Source rating, `2026-12-25` | Tier | Next step |
|---|---|---|---|---|---|
| `G-1` | `85 W` power budget | Open | Current (`45–120 W` cTDP verified on `amd.com`), see `G-29` and `G-35` | `T0` / BIOS | Read `amd-pmf` (`G-29`), then log 10-minute `turbostat` power, clocks and `Tctl`. |
| `G-2` | UMA reservation and GTT | Decided | Disputed, AMD ROCm advises `0.5 GB` BIOS + dynamic TTM | `T5` | Monitor `mem_info_vram_used` and `mem_info_gtt_used` separately under load (§7d). |
| `G-3` | `zram` and swappiness | Narrowed | Disputed, `100` vs `150` vs `180` | `T0` → `T2` | Correlate `pswpin`/`pswpout`, PSI memory pressure, `node_unreclaimable` and `oomd`. |
| `G-4` | `mitigations=off` | Blocked pending risk acceptance | Current | `T5` | Keep CPU protections active; review §6b exposure first. |
| `G-5` | `pp_power_profile_mode` | Blocked by DPM decision | Current | `T5` | Retain `GPU_DPM_LEVEL=high`. |
| `G-6` | `RADV_PERFTEST=nggc,nircache` | Adopted, unmeasured | Disputed upstream for `nggc`, current for `nircache` | `T1` | Compare `RADV_DEBUG=nonggc %command%` per title against the shipped pair. |
| `G-7` | Vulkan presentation mode | Open | Current (`docs.vulkan.org` verified) | `T1` | Record active swapchain mode, then compare `FIFO` against `Mailbox`. |
| `G-8` | Wired (`RTL8127`) vs wireless (`MT7925`) | Open | Host fact (`20261224` updates `MT7925` FW) | `T0` / host | Verify default route, MLO link count and p95 RTT/jitter at a fixed endpoint. |
| `G-9` | Frame-time CSV logging | Narrowed to live capture | Current (`0.8.4` and `0.8.5-rc2`) | `T0` / `T1` | Toggle `Left Shift + F2` and verify raw per-frame CSV output in `$HOME`. |
| `G-10` | `MANGOHUD_DLSYM=1` | Adopted, retired as a lever | Superseded | `T1` | Leave set; use `mangohud %command%` only for OpenGL titles (§3c). |
| `G-11` | Transparent huge pages | Decided | Disputed, CachyOS `always` vs ArchWiki `never` | `T5` | Read live `/sys/kernel/mm/transparent_hugepage/enabled`. |
| `G-12` | Mesa shader-cache backend | Conditional interaction | Limit contradicted on single-file FOZ | `T0` / `T1` | Hold Steam pre-caching state fixed and inspect `/proc/<pid>/environ`. |
| `G-13` | PipeWire quantum | Symptom-gated | Current (native `winepipewire.drv` default) | `T1` → `T2` | Inspect `pw-top` `QUANT/RATE` and `ERR` deltas; test `256` quantum for one session. |
| `G-14` | Proton-CachyOS version | Open, `A2` | Current, `1:11.0.20261204-1` SLR | `T0` / host | Record installed package and per-title Steam compatibility selection (§7a). |
| `G-15` | Gamescope and scaling | Open | Current, `3.17.4-2` (`generic`/`v3`/`znver4`) | `T1` | Measure `MANGOHUD=0 gamescope --mangoapp` overhead at native `3440 × 1440` first. |
| `G-16` | Core locality and L3 balancing | Open | Current, runtime-switchable on Linux `7.2+` | `T1` | Compare `/sys/kernel/debug/sched/llc_balancing/enabled` `1` vs `0` before pinning. |
| `G-17` | `amdgpu.ppfeaturemask` | `UNCERTAIN` | Current | `T3` | Leave unset; OverDrive safety on `gfx1151` is unverified. |
| `G-18` | Single `60 Hz` frame limiter | Open | Current, DXVK advises against its own limiter | `T1` | Enforce exactly one `60 fps` cap (in-game, MangoHud or Gamescope `-r 60`). |
| `G-19` | Per-application Mesa `.drirc` | Standing scope rule | Current | `T1` | Apply only documented Mesa options scoped to a single executable. |
| `G-20` | `amdgpu.sg_display=0` | Symptom-gated | Current | `T3` | Reserve for repeatable scatter/gather display flicker under memory pressure. |
| `G-21` | `amd_pstate.epp_boost` | Monitor only | Absent in Linux `7.3.11` and `7.4` (unmerged) | Upstream | No action; profile already runs `EPP=performance` across all cores. |
| `G-22` | RADV RT Wave32 | Retired, default | Current (`Mesa 26.0+` default on GFX11+) | Upstream | Keep default Wave32 ray-tracing shaders. |
| `G-23` | CPPC floor priority | `UNCERTAIN` | Current (Linux `7.1+`, absent on `6.18` LTS) | `T0` / `T2` | Read `amd_pstate_floor_freq` and `amd_pstate_floor_count` in §7c. |
| `G-24` | Second graphics pipe (`gfx_0.1.0`) | Withdrawn upstream | Active in `7.3.0–7.3.10` and `7.4-rc`; removed in **`7.3.11`** and **`7.4.0`** | `T0` / kernel | Upgrade to `linux-cachyos 7.4.0-4` (`znver4`) or `7.3.11+`, or boot `6.18` LTS (`A5`). |
| `G-25` | Device-memory boosters | Reverted | Current (`GTT` lacks `dmem`; `systemd #37079` draft) | `T5` / `T2` | Keep absent unless AMDGPU registers GTT with `cgroup` `dmem`. |
| `G-26` | Forced variable-rate shading | Quality-gated | Current (`RADV_FORCE_VRS` per-title only) | `T1` | Test `RADV_FORCE_VRS=2x2` per title only if UI/text degradation is acceptable. |
| `G-27` | Input latency path (`Anti-Lag 2`) | Open | `22 Dec`, pacer fixed in Mesa `26.3.3` | `T1` | Enable in-game Anti-Lag 2 on Mesa `26.3.3+`, then compare `Mailbox` / queue caps. |
| `G-28` | `znver4` repository and kernel tier | Open | `22 Dec` (`znver4` has `7.4.0-4` and `Mesa 26.3.3`) | `T0` / host | Confirm `cachyos-znver4` repo priority and `x86_64_v4` package tags (§7a). |
| `G-29` | ACPI platform profile (`amd-pmf`) | Host-gated | `22 Dec` | `T0` | Read `/sys/class/platform-profile/...` to see if `balanced` overrides BIOS `85 W`. |
| `G-30` | `tsc` clocksource verification | Open | `22 Dec` | `T0` | Confirm `current_clocksource` reads `tsc` without adding `tsc=reliable`. |
| `G-31` | Per-title EEVDF `0.5 ms` slice | Open | `22 Dec` (`util-linux 2.42+`) | `T1` | Test `chrt -o -T 500000 %command%` when background CPU load competes. |
| `G-32` | GFX power-gating delay (`RLC_PG_DELAY_3`) | Monitor only | `22 Dec` (`drm/amd #6293` open) | Upstream | Monitor upstream; do not poke MMIO registers by hand. |
| `G-33` | C-state cap vs single-core boost | Decided, `T3-1` | `22 Dec`, disputed | `T5` | Re-test only if owner reopens `T3-1`. |
| `G-34` | Linux `7.4` `AMD-Vi PerfOpt` iGPU DMA fast-path | Active on `7.4.0+` | **New (25 Dec)**, current in Linux `7.4` | `T0` / kernel | Verify `PerfOpt` in `dmesg` `AMD-Vi` line and `identity` domain on GPU group. |
| `G-35` | BIOS `Auto` (`120 W`) vs `85 W` SPL/PPT ceiling | Host thermal-gated | **New (25 Dec)**, `gtr9-pro-bios-reference 1.11.3` | `T0` / BIOS | If `PkgWatt` saturates `85 W` below `85 °C` in `3440 × 1440` games, A/B BIOS `Auto`. |
| `G-36` | Zen 5 dual-CCD `PROTON_CPU_TOPOLOGY` pinning | Open | **New (25 Dec)**, current in `proton-cachyos` | `T1` | Pin stutter-prone `> 6`-thread games to one `8C/16T` CCD (`32 MiB` L3) after `lscpu -e`. |
| `G-37` | Live `/dev/ntsync` descriptor verification | Open | **New (25 Dec)**, current in Linux `7.4` and SLR | `T0` / `T1` | Confirm open `/dev/ntsync` FDs in `/proc/<pid>/fd` during play (§3c). |
| `G-38` | Per-title `PROTON_FSR4_UPGRADE=1` (`4.1.1` `int8`) | Open | **New (25 Dec)**, current on RDNA 3.5 | `T1` | Use `PROTON_FSR4_UPGRADE=1` on DX12 FSR 3.1 titles at `3440 × 1440`; avoid `4.0.0`. |
| `G-39` | `vkd3d-proton 3.2` UMA `no_upload_hvv` triage | Symptom-gated | **New (25 Dec)**, current in `vkd3d-proton 3.2` | `T1` | Test `VKD3D_CONFIG=no_upload_hvv` per title only on DX12 upload-heap stalls. |
| `G-40` | KWin `6.8.4` Wayland direct scanout and `sclk` fault watch | Open | **New (25 Dec)**, current (`TheRock #10703` live) | `T0` / `T1` | Use native fullscreen without desktop overlays; check `> 2.1 GHz` fault signature on crashes. |

<a id="g-1-5"></a>

#### 3b.1 · Power, memory and protection (G-1 to G-5)

**G-1 [medium].** The prior BIOS record lists the sustained, fast and slow power limits (SPL, fPPT and sPPT) at 85,000 mW. The [installer's BIOS notes](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L345-L349) also specify STAPM Boost Override 1, STAPM Boost 0 and a 90 °C limit. Treat those settings as assumptions. AMD's [Ryzen AI Max+ 395 specifications](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) (verified live on `2026-12-25`; see also [Tom's Hardware](https://www.tomshardware.com/pc-components/cpus/amds-beastly-strix-halo-ryzen-ai-max-debuts-with-radical-new-memory-tech-to-feed-rdna-3-5-graphics-and-zen-5-cpu-cores)) list a `55 W` default TDP, `45–120 W` configurable cTDP, `100 °C` Tjmax and `40` GPU cores up to `2,900 MHz`. See **G-35** for reconciling this `85 W` cap against `gtr9-pro-bios-reference`'s `Auto` (`120 W`) BIOS recommendation. [Beelink](https://www.bee-link.com/products/beelink-gtr9-pro-amd-ryzen-ai-max-395) lists 120 W default and advertises 140 W peak. If `PkgWatt` is available, identify its domain before comparing it with firmware limits. A plateau near 85 W supports the power-limit hypothesis. Lower rendering cost can still help under a power cap.

**G-2 [high for code, medium for host history].** The owner chose 32 GiB UMA on 2026-09-06. `ttm.pages_limit=20971520` (80 GiB) shipped at 7.199.0 and left at 7.217.0. The [AMDGPU driver](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L296-L303) marks `amdgpu.gttsize` deprecated. Without `ttm.pages_limit`, [TTM](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/ttm/ttm_tt.c#L480-L481) limits itself to [about half of system memory](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/ttm/ttm_device.c#L88-L100). [AMD's ROCm 10.2 guide](https://rocm.docs.amd.com/en/docs-10.2.0/reference/system-optimization/rdna3-5.html) recommends the opposite for these APUs, a small BIOS reservation such as 0.5 GB and a higher TTM limit. It sees little benefit in reserved memory for most workloads. T5 keeps `ttm.pages_limit` and `amdgpu.gttsize` absent. Read VRAM and GTT use during play (§7d). MangoHud [reads both counters](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/amdgpu.cpp#L525-L528), but on an APU its `vram` figure [is their sum](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/hud_elements.cpp#L650-L654). The `gpu_vram_used` column of its log [holds VRAM alone](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay.cpp#L147).

**G-3 [high for defaults].** The vendor's sysctl file, its zram rule and the ArchWiki recipe give three different swappiness values (§4e). [Linux VM guidance](https://docs.kernel.org/admin-guide/sysctl/vm.html) bases swappiness on relative I/O cost. Since Linux 7.0 a `kswapd` that gave up on a node resumes [only once that node is balanced again](https://github.com/gregkh/linux/blob/v7.3.10/mm/vmscan.c#L7642-L7654). The [ArchWiki](https://wiki.archlinux.org/title/Gaming) warns that single-node desktops can stay locked out once swap fills, with stalls and very slow file reads. `node_unreclaimable` 1 shows that state (§7e). A game that vanishes under pressure may have been ended by systemd-oomd (§7e). `cachyos-settings` 1.4.9 [has it watch every slice of the user manager](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/systemd/user-generators/cachyos-oomd-generator#L19-L34) and [enables the service](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/cachyos-settings/cachyos-settings.install#L1) [on new installs](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/cachyos-settings/cachyos-settings.install#L23-L27). Its [exception for the session slice](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/systemd/user/session.slice.d/10-ignore-session-slice.conf) does not reach KWin or the Plasma shell inside it, because systemd [does not apply that preference to child groups](https://man.archlinux.org/man/systemd.resource-control.5.en). The service acts when memory and swap use both pass 90% ([oomd.conf](https://man.archlinux.org/man/oomd.conf.5.en)), or when a slice stays above 80% memory pressure for 30 s. Without concurrent pressure and stutter, leave the vendor's swappiness alone.

**G-5 [high].** [AMDGPU power control](https://docs.kernel.org/gpu/amdgpu/thermal.html) requires `manual` before adjusting `pp_power_profile_mode`. Profiling modes such as `profile_peak` disable clock and power gating.

<a id="g-6-10"></a>

#### 3b.2 · Graphics, logging and the network path (G-6 to G-10)

**G-6 [high for parsing].** `nggc` entered at 7.212.1 and `nircache` at 7.217.0. [Mesa](https://docs.mesa3d.org/envvars.html) associates them with NGG culling on GFX11+ and per-stage graphics NIR caching. The [parser](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_instance.c#L132-L138) reads both, and its [26.3.2](https://gitlab.freedesktop.org/mesa/mesa/-/raw/mesa-26.3.2/src/amd/vulkan/radv_instance.c) and [26.3.3](https://gitlab.freedesktop.org/mesa/mesa/-/raw/mesa-26.3.3/src/amd/vulkan/radv_instance.c) versions are the same Git blob, `ea450f1f0c772711d2027bfb12b5d17f43f04004`. The [culling path](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L2819-L2828) checks the opt-in on GFX11+, honors `RADV_DEBUG=nonggc` and is still marked as to be investigated for GFX11. Upstream also has an open question on [enabling it](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16492). The [cache switch](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_device.c#L1310) reaches [graphics compilation](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_pipeline_graphics.c#L2457-L2481). A launch option replaces the entire `RADV_PERFTEST` string. Confirm the title uses RADV. Leave `sam`, `nosam`, `dmashaders` and `nogttspill` out. The last one removes an allocation fallback.

**G-7 and G-18 [high for behavior].** The [Vulkan specification](https://github.com/KhronosGroup/Vulkan-Docs/blob/v1.4.372/chapters/VK_KHR_surface/wsi.adoc#L4428-L4474) defines FIFO (queue, wait for vertical blank), mailbox (replace the pending image) and immediate (no wait, can tear). [Mesa's `MESA_VK_WSI_PRESENT_MODE` override](https://docs.mesa3d.org/envvars.html) accepts `fifo`, `relaxed`, `mailbox` and `immediate`. In a native Wayland window, Mesa offers `immediate` only with compositor [tearing control](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/vulkan/wsi/wsi_common_wayland.c#L2014-L2019) and never offers `relaxed`. It [ignores an unsupported override](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/vulkan/wsi/wsi_common.c#L645-L658) and keeps the game's own mode. KWin 6.8.4 [allows tearing by default](https://github.com/KDE/kwin/blob/v6.8.4/src/kwin.kcfg#L271-L273). Start with the game's own synchronization control. Test one limiter at a time, from the game, MangoHud `fps_limit`, Gamescope `-r` or [DXVK](https://github.com/doitsujin/dxvk/blob/v3.2.1/dxvk.conf#L94-L96), whose `dxvk.maxFrameRate` overrides [`dxgi.maxFrameRate`](https://github.com/doitsujin/dxvk/blob/v3.2.1/src/dxgi/dxgi_options.cpp#L215-L216) and [`d3d9.maxFrameRate`](https://github.com/doitsujin/dxvk/blob/v3.2.1/src/d3d9/d3d9_options.cpp#L45-L46). DXVK's own file [advises against its limiter](https://github.com/doitsujin/dxvk/blob/v3.2.1/dxvk.conf#L75-L80) when MangoHud's or Gamescope's is available.

Check inherited frame caps before labeling a run uncapped. The [SLR launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2606-L2609) calls a [frame-rate helper](https://github.com/loathingKernel/umu-protonfixes/blob/f346a31a540d1708bf26ee8f5c44519acfb03a29/utilities.py#L59-L70). It takes the first defined value in the order `DXVK_FRAME_RATE`, `VKD3D_FRAME_RATE`, `PROTON_FRAME_RATE` and adds `dxgi.maxFrameRate` and `d3d9.maxFrameRate` to `DXVK_CONFIG`.

**G-8 [medium].** Verify the route to the actual destination first (T0-8). Owners disagree about this model's Realtek ports. [One owner](https://bbs.bee-link.com/d/7762-gtr-9-pro-ethernet-malfunction-under-load?page=27) lost them under both Windows and Ubuntu until the machine had been switched off and unplugged for 30 s. Another on the same page had no failure. Compare Wi-Fi and Ethernet at the same endpoint and load, measuring median and p95 round-trip time, jitter and loss. The reported 04:05 router/modem reboot affects a shared upstream path. Exclude that window. The profile's [`autoconnect-retries-default=0`](https://www.networkmanager.dev/docs/api/latest/NetworkManager.conf.html) applies only to connections that can auto-connect and set no retry count of their own.

Rule out two reported MT7925 faults before comparing routes. On kernels 7.1 to 7.3.5 a multi-link connection on 5 and 6 GHz could [stop passing traffic within minutes](https://ratatoskr.run/regressions/2026/08/17413014/t) while the link still looked healthy. The fix is in 7.3.6, whose [changelog](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.6) lists it as `mt7925: keep MLD membership consistent during link add`, and in 7.4. Linux 6.18 never had the fault. Firmware build `20260813113118`, shipped in linux-firmware 20260910 to 20261019, has [one report](https://ratatoskr.run/linux-wireless/2026/09/17508975/t) of 23–29% packet loss at about −70 dBm. A second tester could not reproduce it. Tag `20261124` ships build `20261016233029`, and upstream tag `20261224` (`core-testing` on `2026-12-25`) advances `MT7925` to patch build `20261126112940a`. §7e reads the link count and the loaded build.

**G-9 [high for upstream behavior, unverified on host].** None of the 21 directives in the profile's MangoHud file sets a logging option (file 17 in §8e). The [MangoHud 0.8.4 README](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/README.md#L523-L529) calls a configured output folder required, but the code at this tag does not need one.

- The [logger constructor](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L246-L271) falls back to the process's `HOME` when the configured folder is empty.
- The [Linux defaults](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay_params.cpp#L914-L984) select `log_interval=0` and **Left Shift + F2**. The [hotkey handler](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/keybinds.cpp#L34-L43) toggles capture. **Right Shift + F12** toggles display.
- The [per-frame path](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay.cpp#L258-L305) attempts a sample with zero interval. [Recording](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L316-L330) requires active logging and valid data.

Confirm the overlay belongs to the intended process. Toggle logging on and off, then verify a new nonempty, timestamped CSV in the game's writable home or configured directory. Look for [frame records](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L190-L234) with `frametime` in milliseconds and `elapsed` in nanoseconds on this tag. Exclude `_summary.csv`. `0.8.5-rc1` and `0.8.5-rc2` keep the same logging defaults and hotkeys.

**G-10 [high].** `MANGOHUD_DLSYM=1` entered at 7.212.1. MangoHud no longer reads it, because the lookup is commented out in [0.8.4](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/gl/shim.c#L263-L269) and [0.8.5-rc1](https://github.com/flightlessmango/MangoHud/blob/v0.8.5-rc1/src/gl/shim.c#L294-L299). The [wrapper](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/bin/mangohud.in#L25-L28) also treats `--dlsym` as a no-op. The variable does nothing, so leave it set.

<a id="g-11-20"></a>

#### 3b.3 · Memory, audio and per-title experiments (G-11 to G-20)

**G-11 [medium for the host].** The owner withdrew `transparent_hugepage=madvise` on 2026-09-25. CachyOS kernels default to `always` (§4b). Read the [top-level and per-size policies](https://docs.kernel.org/admin-guide/mm/transhuge.html), starting at `/sys/kernel/mm/transparent_hugepage/enabled`, before recording that as live. `vm.compaction_proactiveness=0` stops only [proactive compaction](https://docs.kernel.org/admin-guide/sysctl/vm.html), not compaction on demand or THP.

**G-12 [high for the tagged launch path].** The [installer README](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L266-L268) notes that the per-game cache has no size cap.

1. Both scripts set `PROTON_LOCAL_SHADER_CACHE=1` and `MESA_SHADER_CACHE_MAX_SIZE=16G`.
2. [Proton-CachyOS 11.0-20261204 SLR](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2606-L2613) maps the switch to `localshadercache` and calls its pinned [protonfixes helper](https://github.com/loathingKernel/umu-protonfixes/blob/f346a31a540d1708bf26ee8f5c44519acfb03a29/utilities.py#L74-L117). The helper returns early without the flag or a nonempty `STEAM_COMPAT_SHADER_PATH`.
3. Otherwise `setdefault` supplies `MESA_DISK_CACHE_SINGLE_FILE=1` when absent. An inherited 16G string survives its 10G default. An explicit `MESA_DISK_CACHE_SINGLE_FILE=0` also survives.
4. [Mesa's Fossilize single-file backend](https://docs.mesa3d.org/envvars.html) ignores that size limit. ry-verify's environment check can pass anyway, because it compares only the variable's value.
5. The [Proton README](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L137) says the switch keeps a per-game cache even with Steam's shader pre-caching off. CachyOS [advises turning pre-caching off](https://wiki.cachyos.org/configuration/gaming/) for its Proton builds and raising the cache limit.

[Mesa selects](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/util/disk_cache.c#L228-L242) single-file before database, then multi-file. A [read-only Fossilize cache](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/util/disk_cache.c#L296-L312) can coexist with another writable backend.

For your own running game, enter the rendering `.exe` PID. This read-only `fish` check prints selected cache, pacer, FSR 4 and topology variables from its [initial environment](https://man7.org/linux/man-pages/man5/proc_pid_environ.5.html), its live CPU affinity mask (`G-36`) and any open `/dev/ntsync` kernel synchronization descriptor (`G-37`).

```fish
begin
    set --local game_pid
    if read --prompt-str 'Game PID > ' game_pid
        if string match --quiet --regex '^[1-9][0-9]*\z' -- "$game_pid"
            grep --null-data --extended-regexp '^(PROTON_LOCAL_SHADER_CACHE|MESA_DISK_CACHE_SINGLE_FILE|MESA_DISK_CACHE_DATABASE|MESA_DISK_CACHE_MULTI_FILE|MESA_DISK_CACHE_COMBINE_RW_WITH_RO_FOZ|MESA_SHADER_CACHE_MAX_SIZE|DXVK_FRAME_RATE|VKD3D_FRAME_RATE|PROTON_FRAME_RATE|RADV_PERFTEST|PROTON_FSR4_UPGRADE|PROTON_FSR4_MODEL|WINE_CPU_TOPOLOGY|PROTON_NO_NTSYNC|VKD3D_CONFIG)=[a-zA-Z0-9_,.:;-]*$' "/proc/$game_pid/environ" | tr '\0' '\n'
            grep -E '^Cpus_allowed_list:' "/proc/$game_pid/status"
            find "/proc/$game_pid/fd" -maxdepth 1 -lname '*/ntsync*' -printf 'ntsync fd: %p -> %l\n' 2>/dev/null
        end
    end
end
```

**G-13 [high for scope].** Neither script pins the PipeWire quantum. In [`pw-top`](https://docs.pipewire.org/page_man_pw-top_1.html) compare driver `QUANT / RATE` in seconds and changes in `ERR` during audio problems. A shorter period can increase underruns. For one session, `pw-metadata -n settings 0 clock.force-quantum 256` [lowers the quantum](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L179-L182) and `0` restores automatic selection. Proton-CachyOS 11.0-20261204 [uses its native PipeWire driver by default](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L1619). `PROTON_USE_PIPEWIRE=0` [switches it to PulseAudio](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2069-L2070).

**G-14 [high for the reference build].** §0d gives the current Proton-CachyOS release. Steam can choose a custom tool for a title regardless of the installed package.

**G-15 [high for package source].** The [gaming applications recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/cachyos-gaming-applications/PKGBUILD) pulls in Gamescope, MangoHud, its 32-bit build, Steam and the gaming meta package. §0d lists the packaged Gamescope versions. [Gamescope](https://github.com/ValveSoftware/gamescope/blob/3.17.4/README.md) (`3.17.4-2` on CachyOS `generic`, `v3` and `znver4`) supports nested composition, limiting, FSR 1.0 and NIS. For the upscaling test, hold the wrapper and output resolution fixed and lower the internal resolution at the same aspect ratio.

**G-16 [high for the scheduler code, unverified on host].** Since Linux 7.2 the scheduler [tries to keep one process on one L3 group](https://github.com/gregkh/linux/blob/v7.3.10/init/Kconfig#L1039-L1048). CachyOS [builds this in](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/config#L264), and it is [on by default](https://github.com/gregkh/linux/blob/v7.3.10/kernel/sched/topology.c#L857) where a chip has more than one group. For a group of 16 hardware threads it [acts only while about six or fewer threads of the process run at once](https://github.com/gregkh/linux/blob/v7.3.10/kernel/sched/fair.c#L1531-L1549). [`/sys/kernel/debug/sched/llc_balancing/enabled`](https://github.com/gregkh/linux/blob/v7.3.10/kernel/sched/debug.c#L747-L750) takes 0 or 1 without a reboot, so one title can be compared both ways. No published game result for such a chip was found. For a manual test, read the [actual L3 sharing groups](https://man7.org/linux/man-pages/man1/lscpu.1.html) instead of guessing from CPU IDs. Keep SMT siblings together. Compare one verified group with unrestricted scheduling through [`taskset`](https://man7.org/linux/man-pages/man1/taskset.1.html) for that launch only.

**G-17 and G-20 [high for interfaces].** The [power mask](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L494-L500) overrides driver power features. A safe mask and OverDrive support on this system remain **UNCERTAIN**. The [scatter/gather display parameter](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L968-L976) defaults to automatic selection.

**G-19 [high].** [Mesa reads the user's `.drirc`](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/util/xmlconfig.c#L1520-L1525). Use only a documented, supported option for the matched application.

<a id="g-21-26"></a>

#### 3b.4 · Driver and kernel gates (G-21 to G-26)

**G-21 and G-23 [high for the source tags].** `epp_boost` is absent from `drivers/cpufreq/amd-pstate.c` in both [Linux 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c) and [7.4](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.c). The [proposal](https://ratatoskr.run/lkml/2026/07/17328179) is unmerged. It raises EPP to `performance` on busy cores and restores the policy value when they go idle. This profile already sets `performance` on every core, so the option alone would change nothing here (T5). From a lower EPP value it raised 1% lows by 31.8% in the author's Steam Deck runs, against about 16% for `performance` on every core, but left p99.9 unchanged.

For G-23, the [CPPC Performance Priority attributes](https://docs.kernel.org/admin-guide/pm/amd-pstate.html) communicate a preferred point for throttling under power or thermal constraints. [Visibility](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c#L1575-L1591) depends on `X86_FEATURE_CPPC_PERF_PRIO`. Both attributes [came with Linux 7.1](https://github.com/torvalds/linux/blob/v7.1/drivers/cpufreq/amd-pstate.c#L1525-L1526), so 6.18 LTS shows them on no CPU. Check `amd_pstate_floor_freq` **and** `amd_pstate_floor_count` across policies (§7c).

**G-22 [high].** The [Mesa 26.0 notes](https://docs.mesa3d.org/relnotes/26.0.0.html) record RT Wave32 on GFX11+. The [26.3.3 implementation](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L2840-L2861) also selects 32 for ray-tracing shaders on this family absent a Wave64 override.

**G-24 [high for code, unverified on host].** A5 describes the hang and names the kernels to use. The second pipe came with [this Linux 7.3 commit](https://git.kernel.org/linus/fec62b5e14254a7ce545f7a098c0b4aff88c6732).

| Source | When the driver selects one graphics pipe | Result on this GPU |
|---|---|---|
| [Linux 7.3.0–7.3.9](https://github.com/gregkh/linux/blob/v7.3.9/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1623-L1635) and 7.4-rc1 to [7.4-rc5](https://github.com/torvalds/linux/blob/v7.4-rc5/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1681-L1693) | `rs64_enable` is true. | The GC 11.5.1 image of the command prefetch parser in the §0c package (`gc_11_5_1_pfp.bin`) has a v1.0 header, not the v2.0 that sets `rs64_enable`, so two pipes are active. |
| [Linux 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1638-L1652), 7.4-rc6 and [7.4-rc7](https://github.com/torvalds/linux/blob/v7.4-rc7/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1680-L1694) | Either `rs64_enable` or `gmc.tmz_enabled` is true. | Two pipes stay active with default Trusted Memory Zone settings. On GC 11.5.1 that feature is [experimental and off by default](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_gmc.c#L964-L983). |
| [Linux 7.3.11](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.11) (`2026-12-23`) and [Linux 7.4](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1677-L1690) | Always (`commit 8125240b6d69`). | Only `gfx_0.0.0` should exist. |

The [7.4 change](https://git.kernel.org/linus/8125240b6d69c975c3112c56f1c4704215c4f19b) cites user problems with pipe 1 and notes that other operating systems do not use it. CachyOS tag [7.3.10-1](https://github.com/CachyOS/linux/blob/cachyos-7.3.10-1/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1638-L1652) still builds two pipes. [7.4.0-1](https://github.com/CachyOS/linux/blob/cachyos-7.4.0-1/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1677-L1690) (and `7.4.0-3` / `7.4.0-4` on `v3` and `znver4`) builds one. The 7.4 change closes three reports. In [#6107](https://gitlab.freedesktop.org/drm/amd/-/work_items/6107) an AI Max+ 395 like this one hung with MES `0x96` in native Vulkan, DXVK and vkd3d-proton games and in `kwin_wayland`. Disabling GFXOFF or CWSR did not help there. [#6075](https://gitlab.freedesktop.org/drm/amd/-/work_items/6075) has the same log on CachyOS with 7.3.1.

The [priority test](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_gfx.c#L149-L190) reserves pipe 1, queue 0 for high-priority contexts, which fits the reports of KWin failing on `gfx_0.1.0`. §7d looks for that ring.

Gamescope can request the same priority. In [3.17.4](https://github.com/ValveSoftware/gamescope/blob/3.17.4/src/rendervulkan.cpp#L555-L562) (as in `3.17.3`) that request depends on `HasCapSysNice()`, and `VK_ERROR_NOT_PERMITTED_KHR` triggers a [retry at regular priority](https://github.com/ValveSoftware/gamescope/blob/3.17.4/src/rendervulkan.cpp#L689-L702).

**G-25 [high for code].** `dmemcg-booster` and `plasma-foreground-booster` entered at 7.198.0 and left at 7.200.0, with manual removal reported 2026-09-19. The [VRAM manager](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_vram_mgr.c#L968-L976) registers a device-memory region, while the [GTT manager](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_gtt_mgr.c) has no `dmem` or `cgroup` references. Both files are unchanged in 7.4. [Cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) documents `dmem.capacity` for visible regions. The systemd patches that would set device-memory limits for units, [PR 37079](https://github.com/systemd/systemd/pull/37079), are unmerged (§0d).

**G-26 [high for hardware scope].** [Mesa's test override](https://docs.mesa3d.org/envvars.html) allows `RADV_FORCE_VRS` rates `2x2`, `1x2`, `2x1` and `1x1` on GFX10.3 and newer. [Pipeline checks](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_pipeline_graphics.c#L1767-L1774) can prevent forcing the rate. Explicit VRS and flat shading limit applicability. The [driver restricts `RADV_FORCE_VRS_CONFIG_FILE`](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_device.c#L1521-L1543) to GFX10.3 devices without dedicated VRAM. That excludes gfx1151. Never add either variable to `ENV_VARS`.

<a id="g-27-33"></a>

#### 3b.5 · Latency, repository tier, PMF, EEVDF and C-state levers (G-27 to G-33)

| ID | Expected gain | Risk | Measurement gate | fish read |
|---|---|---|---|---|
| G-27 | Less input delay. No frame-rate gain. | Lower frame rate on Mesa before 26.3.3. Possible ban where libraries are replaced online. | §3d plus an external latency tool | §0d Mesa version |
| G-28 | CachyOS claims 5–20% for v3 over the generic build, without game data. | Replaces most packages at once. | Same title before and after, §3d | §7a repositories and architecture |
| G-29 | Restores the intended power budget if a profile overrides it. | None for the read. | G-1 power trace | §7c platform profile |
| G-30 | Unmeasured, and only if the TSC was rejected. | None for the read. | Repeat the title after fixing the cause | §7c clocksource |
| G-31 | Steadier frame times under CPU contention. | Can slow the other work. | §3d with one fixed background load | §7c slice test |
| G-32 | Shorter bursts on the 8060S, at 50.9 W instead of 37.7 W of graphics power. | A hand-written register value can hang the GPU. | None until upstream changes | §7d GPU clocks |
| G-33 | Unknown direction. | Less predictable wake latency. | Alternating boots with and without the cap, §3d | §7c idle states |

**G-27 [high for code, unverified on host].** Start with the least invasive option.

1. **In-game Anti-Lag 2.** Mesa 26.3 [implements `VK_AMD_anti_lag` in RADV](https://docs.mesa3d.org/relnotes/26.3.0.html), and vkd3d-proton 3.2 [exposes it to Direct3D 12 titles](https://github.com/HansKristian-Work/vkd3d-proton/blob/v3.2/libs/vkd3d/device.c#L3856-L3866). No variable is needed (Mesa `26.3.0` deleted the old implicit Vulkan anti-lag layer when native RADV `VK_AMD_anti_lag` landed, so do not set legacy `ENABLE_LAYER_MESA_ANTI_LAG` variables). Before 26.3.3 the delay that RADV's Anti-Lag adds could keep growing after a sudden load change. [One report](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16959) has 60 fps falling to 20 for 20–50 s. The [fix](https://gitlab.freedesktop.org/mesa/mesa/-/commit/095f9492aad7da4311a91f5dd1750e6d6a8dc9cd) is in 26.3.3, which every repository except the generic one now has (§0d).
2. **Presentation mode.** Where a title renders well above 60 fps, compare mailbox with FIFO (G-7). Mailbox queues less and costs GPU power.
3. **Queue depth.** DXVK's [`dxgi.maxFrameLatency` and `d3d9.maxFrameLatency`](https://github.com/doitsujin/dxvk/blob/v3.2.1/dxvk.conf#L65-L72) cap queued frames per title through `DXVK_CONFIG`.
4. **Low-latency builds.** Proton-CachyOS accepts [`PROTON_DXVK_LOWLATENCY` and `PROTON_VKD3D_LOWLATENCY`](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2028-L2029) ([README](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L110-L111)). Both work at a fixed refresh rate. Variable refresh is an optional mode of the [DXVK fork](https://github.com/netborg-afps/dxvk-low-latency/blob/f0d10fa2e84c06e832b8f008ed203f88a4fd7215/README.md#L34-L36) only. The [vkd3d fork](https://github.com/netborg-afps/vkd3d-low-latency/blob/a578981e184166d0f151c12f373eb2e735a10d7e/README.md#L5) acts only in titles that use Reflex or waitable swapchains. It [supports neither Anti-Lag 2 nor frame generation](https://github.com/netborg-afps/vkd3d-low-latency/blob/a578981e184166d0f151c12f373eb2e735a10d7e/README.md#L66-L70). The opt-in [`LOW_LATENCY_LAYER`](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2079-L2081) [adds its own `VK_AMD_anti_lag`](https://github.com/Korthos-Software/low_latency_layer/blob/3138b14ebd059cd540444771dd184fbf7ead2a12/README.md#L41) on top of RADV's. DXVK [warns about bans](https://github.com/doitsujin/dxvk/blob/v3.2.1/README.md#online-multi-player-games) when online games see replaced graphics libraries.

**G-28 [high for packaging, unverified on host].** CachyOS publishes [x86-64-v3, v4 and Zen 4/5 repositories](https://wiki.cachyos.org/features/optimized_repos/). The [default kernel](https://wiki.cachyos.org/features/kernel/) enables `CONFIG_SCHED_BORE=y` (BORE burst-oriented fairness on top of EEVDF), Clang ThinLTO, AutoFDO (`7.4.0-4` on `znver4` rebuilds after `#1260`), `CONFIG_NTSYNC=m`, `CONFIG_TRANSPARENT_HUGEPAGE_ALWAYS=y` and a `1,000 Hz` tick (`300 Hz` on `linux-cachyos-eac`). Its [recipe](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/PKGBUILD#L53-L74) defaults to `-O3` and full preemption on every tier, so at the same version the generic and znver4 kernels differ only in their CPU target. On a generic or v3 tier, moving to znver4 is the broadest software change available. Finish the T4 boot checks first and follow the wiki's migration steps.

**G-29 [high for code, medium for this board].** Linux's AMD Platform Management Framework (PMF) driver can own the same limits as the BIOS policy. Where firmware exposes the static slider, it [starts in `balanced` and applies that profile](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmf/sps.c#L424-L448), which writes [SPL, fPPT and sPPT](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmf/sps.c#L208-L226) on interface version 1 or a [combined limit pair](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmf/sps.c#L193-L206) on version 2. Its [ID table](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmf/core.c#L280-L287) covers the root IDs that AMD's sibling driver [also uses for model 70h](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmc/pmc.c#L241-L246), which is this processor. With `power-profiles-daemon` masked, nothing moves the profile afterwards. If `amd-pmf` is not listed (§7c), the row closes for that boot.

**G-30 [high for mechanism].** Games read the clock constantly. The [ArchWiki](https://wiki.archlinux.org/title/Gaming) reports about 50 times higher `tsc` throughput than `hpet` or `acpi_pm` on a Zen 3 system. If §7c shows another clocksource than `tsc`, read the kernel log for the reason. Do not restore `tsc=reliable`, which [disables the stability checks](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L7963-L7969).

**G-31 [high for the interface].** Since Linux 6.12 an ordinary task can request its own EEVDF slice through [`chrt`](https://man.archlinux.org/man/chrt.1.en). The [ArchWiki](https://wiki.archlinux.org/title/Gaming) suggests the launch option `chrt -o -T 500000 %command%` for a 0.5 ms slice that child threads inherit. Leaving out the priority argument works on Arch/CachyOS `util-linux 2.42.4-1` (`0.1–100 ms` range in Linux `7.4` `kernel/sched/syscalls.c`). Because `chrt -o -T 500000` omits `-R` (`SCHED_RESET_ON_FORK`), Linux `7.4` (`kernel/sched/core.c` `L4932`) copies `se.custom_slice` across `fork`/`clone`/`exec` into every Wine and engine worker thread—helping under background CPU contention, but increasing worker preemption overhead if left on for uncontended CPU-bound titles.

**G-32 [high for the report, open upstream].** [drm/amd #6293](https://gitlab.freedesktop.org/drm/amd/-/work_items/6293) measures bursty GPU work on an 8060S. The reporter traced lower clocks to the register `RLC_PG_DELAY_3`, which Linux 7.3.10 and 7.4 [set](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L5830) to [`0x1388`](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L58) and Windows to `0xffffffff`. With 1.5 ms of work and a 1.5 ms gap, the Linux value averaged 2,416 MHz and 1.94 ms per burst. The Windows value, set on the same Linux system, averaged 2,725 MHz and 1.46 ms. The runs used DPM `auto`, so the effect under this profile's `high` is unknown.

**G-33 [high for the conflict, low for this APU].** Sources disagree about capping C-states (T3-1). [Lenovo's Zen 5 server guide](https://lenovopress.lenovo.com/lp2210-tuning-uefi-settings-5th-gen-amd-epyc-processor-servers) recommends leaving them on except for low-jitter work. [SkatterBencher](https://skatterbencher.com/2022/10/26/update-on-ryzen-7000-c-state-boost-limit/) measured lower clocks on a Ryzen 9 7950X with them off until about eight cores were busy, on two 2022 versions of AMD's AGESA firmware. The larger loss came from a boost limiter that the author later found absent on one newer AGESA but [active again on Threadripper 7000](https://skatterbencher.com/2023/11/21/9-new-things-about-overclocking-ryzen-threadripper-7000/). [GameGPU](https://en.gamegpu.com/news/zhelezo/otklyuchenie-global-c-state-control-na-amd-ryzen-7000-i-9000-povyshaet-pokazatel-1-low-fps-na-5-10) reports 5–10% better 1% lows on desktop Ryzen without naming its benchmarks, and a 50–150 MHz lower single-thread boost on some models. All three describe the BIOS switch, not this kernel limit, and none covers this APU. Per [`gtr9-pro-bios-reference` `1.11.3`](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/a5ca3248d90cd3f332f8d6f4646748b1559bb2de/README.md#L136-L142), `Global C-state Control` defaults to `Auto [0x3]` on `GTRPRPI1001C` (versus hidden `Disabled [0x0]` on `GTRPR07`/`GTRPR09`); while `processor.max_cstate=1` caps ACPI `cpuidle` at `C1`, hardware `CC6` remains firmware-governed, and disabling hardware `CC6` under a shared `85 W` APU ceiling leaves idle-core leakage competing with active Zen 5 boost and `8060S` `sclk` headroom.

<a id="g-34-40"></a>

#### 3b.6 · Strix Halo unified-memory, CCD and 60 Hz levers (G-34 to G-40)

| ID | Expected gain | Risk | Measurement gate | `fish` read |
|---|---|---|---|---|
| `G-34` | Lower iGPU-to-DRAM overhead (`~2–12%` in unified-memory compute/LLM tests) by arming `AMD-Vi PerfOptEn` on top of `identity` mode. | None on Linux `7.4+`; auto-clears if GPU moves to `VFIO`/translated domain. | Confirm `PerfOpt` in `AMD-Vi` boot log and `identity` domain on GPU group | §6c and §7b `AMD-Vi` / IOMMU read |
| `G-35` | Higher sustained `8060S` `sclk` (`2.4–2.9 GHz`) when combined CPU+GPU load hits the `85 W` ceiling at `3440 × 1440`. | Higher fan noise and SoC power up to `120 W` (`TjMax` stays `90 °C`). | `PkgWatt` plateau near `85 W` with temperatures `< 85 °C` in 10-min `turbostat` | §7d `turbostat` load trace |
| `G-36` | Eliminates cross-CCD Infinity Fabric L3 misses (`2 × 32 MiB` L3) when games spawn `> 6` active threads. | Caps game to `8` physical cores / `16` threads; starve check on 16-core engines. | §3d paired A/B on stutter-prone DX12/UE5 titles after `G-16` L3 check | §3b.3 `/proc/<pid>/status` and `lscpu -e` |
| `G-37` | Lower Wine thread-synchronization overhead (`ntsync` kernel primitives vs `fsync`/`esync` futex fallback). | Rare title regression (`PROTON_NO_NTSYNC=1` isolates). | Verify open `/dev/ntsync` file descriptors inside running Wine processes | §3b.3 `/proc/<pid>/fd` `ntsync` probe |
| `G-38` | `~30–55%` render-pixel reduction at `3440 × 1440` (`2293 × 960` Quality) via hardware `int8` FSR `4.1.1` (`~3.0 ms` pass) to hold `60.0 fps`. | Slight neural-upscaler softness; `4.0.0` FP8 fails on `gfx1151`. | §3d frame-time tail + visual motion inspection (`PROTON_FSR4_INDICATOR=1` once) | §3b.3 game `/proc/<pid>/environ` |
| `G-39` | Resolves rare UMA host-visible upload-heap contention or descriptor-heap stalls in heavy Direct3D 12 titles. | `no_upload_hvv` adds staging copies if misused globally; per-title only. | Repeatable DX12 allocation stutter with sufficient free VRAM + GTT | §7d VRAM/GTT + per-title launch test |
| `G-40` | Saves `~1.2–2.4 GB/s` of shared `LPDDR5X-8000` bandwidth at `3440 × 1440 @ 60 Hz` via Wayland fullscreen direct scanout, and rules out `> 2.1 GHz sclk` page faults. | Compositor overlays/notifications briefly break direct scanout when visible. | Fullscreen window without HUD/compositor scaling; check `dmesg` on faults | §7d `sclk` and fault log check |

**G-34 [high for Linux 7.4 code].** On a unified-memory APU every texture fetch, geometry read and command-buffer access crosses system DRAM. While `iommu=pt` already places `gfx1151` in an `identity` (passthrough) domain with no page-table walk, earlier kernels left the AMD IOMMU hardware's `PerfOptEn` control bit (`MMIO 016Ch`, bit 27) unset. **Linux `7.4`** ([`commit b32ecac779bb`](https://github.com/torvalds/linux/commit/b32ecac779bba6e7ac7caeae8c40db4280941634), `iommu/amd: Enable performance optimizations`) automatically enables `PerfOptEn` whenever every attached PCIe endpoint uses `identity` or `blocked` domains, dynamically clearing the bit if any device attaches to a translated (`VFIO` or strict DMA) domain. Unlike `amd_iommu=off` (which breaks the XDNA 2 NPU and is refused by both scripts when `BLACKLIST_AMDXDNA=false`, §6a, §8g), `linux-cachyos 7.4.0-4` + `iommu=pt` preserves NPU and USB4 IOMMU support while cutting IOMMU upstream transaction overhead. Note that upstream `Linux 7.3.11` fixes pipe 1 (`A5`) without carrying `PerfOpt`. Verify `PerfOpt` in the `AMD-Vi` boot features line with §7b and `identity` domain state with §6c.

**G-35 [high for cross-repo BIOS documentation, medium for host thermals].** The [installer's BIOS section](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L345-L349) explicitly notes that its flat `85,000 mW` (`85 W`) manual SPL/fPPT/sPPT cap is a profile choice where multi-thread CPU curves flatten, while [`gtr9-pro-bios-reference` `1.11.3`](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/a5ca3248d90cd3f332f8d6f4646748b1559bb2de/README.md) (`GTRPRPI1001C`) advises **`Auto`** (`120 W` / `0x3` compiled default, matching [AMD's official `45–120 W` cTDP](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) and Beelink's `120 W` Balance mode, with Automatic Mode `Fan start PWM ≥ 65` decimal / `70` conditional) for SPL and PPT and flags `90 °C` (`0x5A`) on the `1001C` form against AMD's `100 °C` processor maximum. In `3440 × 1440` gaming, the `40`-CU Radeon `8060S` alone can draw `50+ W` (`G-32`) alongside Zen 5 game and audio threads; an `85 W` package ceiling can pull `sclk` down during heavy scenes even when thermals remain well below `90 °C`. Run the 10-minute `turbostat` load trace in §7d first (`G-1`). Only if `PkgWatt` pins near `85 W` while `Tctl` stays comfortably below `90 °C` and `1%` lows dip below `60 fps`, test BIOS `SPL`/`PPT` = `Auto` (keeping `TjMax = 90 °C`) under §3d. Neither `ry-install` nor `ry-verify` checks BIOS power limits.

**G-36 [high for scheduler and Proton code, unverified on host].** Strix Halo pairs **two 8-core Zen 5 CCDs**, each with a separate `32 MiB` L3 cache (`32` logical CPUs total). Linux `7.2+`'s `llc_balancing` (`G-16`) consolidates a process onto one L3 domain [only while roughly six or fewer threads run concurrently on a 16-thread LLC](https://github.com/gregkh/linux/blob/v7.3.10/kernel/sched/fair.c#L1531-L1549); once a Direct3D 12 title, worker pool and driver threads exceed six runnable tasks, threads spill across both CCDs and pay cross-CCD L3 snoop latency. [Proton-CachyOS](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L1738-L1741) forwards `PROTON_CPU_TOPOLOGY` directly to `WINE_CPU_TOPOLOGY`. Strix Halo's two CCDs are symmetric (`32 MiB` L3 each, no 3D V-Cache, so `amd_3d_vcache` does not apply), and on Linux CCD0 typically maps to `0-7,16-23` while `0-15` crosses both CCDs. Always verify exact `CACHE` (`L3`) grouping via `lscpu --extended=CPU,CORE,CACHE` (§3c) so SMT siblings stay paired, then compare single-CCD isolation (`PROTON_CPU_TOPOLOGY=16:0,1,2,3,4,5,6,7,16,17,18,19,20,21,22,23 %command%` or `taskset -c <CCD0_list> %command%`) against default 16-core scheduling on p99 and p99.9 frame times.

**G-37 [high for runtime verification].** `cachyos-settings` loads `ntsync` at boot (`/dev/ntsync`) and `ry-verify` checks module/node presence (`_vre_ntsync`, §9b), while [`ry-install`'s gaming notes](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L313) state that Proton uses `/dev/ntsync` directly unless `PROTON_NO_NTSYNC=1` is set. Module presence alone does not prove an active title opened `/dev/ntsync` (older Proton builds or custom compatibility tools in `A2` silently fall back to `fsync` or `esync`). Use the expanded §3b.3 PID check during gameplay to confirm open file descriptors pointing to `/dev/ntsync` across `wineserver` and the game executable.

**G-38 [high for Proton-CachyOS RDNA 3.5 path].** Rendering native `3440 × 1440` (`4.95` megapixels/frame) on a shared `256-bit` `LPDDR5X-8000` bus (`256 GB/s` theoretical peak shared by CPU, GPU and display scanout) is often the primary bottleneck preventing a locked `16.667 ms` (`60 fps`). For any Direct3D 12 title shipping FSR `3.1`, adding `PROTON_FSR4_UPGRADE=1 %command%` to that title's Steam launch options activates FSR `4.1.1`'s hardware-accelerated `int8` neural upscaler on `gfx1151` ([`~3.0 ms` pass cost at `1440p`](https://gpuopen.com/amd-fsr-upscaling/)), cutting internal shading load by `56%` in Quality mode (`1.5×` per axis) while keeping global `ENV_VARS` untouched (`T5`). Verify activation once with `PROTON_FSR4_INDICATOR=1`, then remove the indicator for §3d captures. Where `4.1.1` `int8` still misses `16.667 ms`, test `PROTON_FSR4_MODEL=int8_lite` with a local FSR `4.1.2` DLL (§3c). Never pin `PROTON_FSR4_UPGRADE=4.0.0`, which requires native FP8 (`GFX11.7+`).

**G-39 [high for vkd3d-proton 3.2 interfaces].** In [`vkd3d-proton` `3.2`](https://github.com/HansKristian-Work/vkd3d-proton/blob/v3.2/README.md#L202-L220), RADV exposes [`VK_EXT_descriptor_heap`](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L851) automatically (§4f; note that the old `PROTON_VKD3D_HEAP` switch is retired in [Proton-CachyOS](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L231), matching `T5`). Because the GTR9 Pro exposes a `32 GiB` host-visible UMA carveout, Direct3D 12 games place `UPLOAD` heaps directly into host-visible VRAM (ReBAR/UMA). If a specific DX12 title exhibits repeatable ReBAR/UMA `UPLOAD`-heap CPU stalls or VRAM exhaustion despite free GTT (§7d), test `VKD3D_CONFIG=no_upload_hvv %command%` for that title only, which [blocks host-visible VRAM for `UPLOAD` heaps](https://github.com/HansKristian-Work/vkd3d-proton/blob/v3.2/README.md#L211) at a typical `~10–12%` GPU-bound throughput cost ([`vkd3d-proton` #1406](https://github.com/HansKristian-Work/vkd3d-proton/issues/1406)). Never add `VKD3D_CONFIG` globally (`T5`).

**G-40 [high for unified-memory bandwidth and fault triage].** Every extra compositor copy of a `3440 × 1440` `10-bit`/`8-bit` buffer at `60 Hz` consumes `~1.2–2.4 GB/s` (read + write) from the same `LPDDR5X-8000` controller feeding the `8060S`. Run games in true borderless/exclusive fullscreen at native `3440 × 1440` (`100%` fractional scaling or unscaled output) so KWin `6.8.4` engages Wayland **direct scanout** (zero-copy DRM plane flip) whenever notifications and external overlays are hidden; remember that `MANGOHUD=1` renders inside the game's own Vulkan swapchain and preserves direct scanout, whereas separate desktop windows, fractional desktop scaling or active Wayland HDR composition can suspend direct scanout. Separately, if a compute-heavy or ray-traced title triggers a GPU page fault in §7d (`GCVM_L2_PROTECTION_FAULT_STATUS`) at boost clocks above `~2,100 MHz`, cross-check [`ROCm/TheRock` #10703](https://github.com/ROCm/TheRock/issues/10703) (verified live `2026-12-25`: `gfx1151` TCP page faults with one high address bit cleared above `~2.1 GHz sclk`, stable at `2,000 MHz`) before blaming Mesa or game shaders.

<a id="sec-3c"></a>

### 3c. Session, launch checks and open driver bugs

Use the game's own launch-options field for title-specific tests. Record the original value and restore it after each comparison.

- **Wayland and input.** The [tagged SLR launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2032-L2033) maps `PROTON_ENABLE_WAYLAND` and `PROTON_USE_WAYLAND` to `wayland`. With `WAYLAND_DISPLAY`, [the input branch](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2296-L2321) defaults `PROTON_NO_STEAMINPUT` to 1 and deletes `SDL_GAMECONTROLLER_IGNORE_DEVICES` when that switch is nonzero. An explicit 0 avoids that deletion there. `PROTON_PREFER_SDL=1` and its alias `PROTON_USE_SDL=1` [always delete `SDL_GAMECONTROLLER_IGNORE_DEVICES`](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2327-L2331). Once it is deleted, SDL games see the three Keychron joystick interfaces again.
- **Proton diagnostics.** `PROTON_LOG=1` alone can leave the profile's four logging suppressions in place. The [SLR code](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L1974-L1989) supplies defaults for unset values. For a separate diagnostic run consult the [installer's title-specific settings](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L262-L275) for `WINEDEBUG`, `DXVK_LOG_LEVEL`, `VKD3D_DEBUG` and `VKD3D_SHADER_DEBUG`.
- **OpenGL and Gamescope.** [MangoHud's launch guidance](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/README.md#L270-L296) uses `mangohud %command%` for OpenGL in Steam. The plain `MANGOHUD=1` switch enables the Vulkan layer. For Gamescope the supported route is `gamescope --mangoapp`, whose separate MangoApp process draws the HUD. The profile's `MANGOHUD=1` still reaches the game there, so a Vulkan, DXVK or vkd3d-proton title [draws a second HUD of its own](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/vulkan.cpp#L1737-L1751). Start such a title with `MANGOHUD=0 gamescope --mangoapp -- %command%`, which switches off only the HUD inside the game.
- **CachyOS wrapper.** [`game-performance`](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/bin/game-performance) [sets the `performance` governor](https://wiki.cachyos.org/configuration/gaming/) while a game runs, through `powerprofilesctl` or else `tlpctl`. With neither executable it exits 1 before starting the game. With no listed performance profile it starts the game directly. That is the case here, because `power-profiles-daemon` is masked ([installer README](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L316)).
- **FSR 4.** The profile sets none of the five FSR 4 names in T5. The [SLR launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2612-L2618) installs the FSR 4 file for every title, but this Proton build [leaves the upgrade off on integrated GPUs](https://github.com/CachyOS/wine-cachyos/blob/deb9b85fce70bf6198128499891cea28a2641978/dlls/win32u/d3dkmt.c#L836-L839). [`PROTON_FSR4_UPGRADE=1`](https://github.com/loathingKernel/umu-protonfixes/blob/f346a31a540d1708bf26ee8f5c44519acfb03a29/upscalers.py#L798-L802) in a title's launch options turns it on. Proton then [reports a gfx11 card](https://github.com/CachyOS/wine-cachyos/blob/deb9b85fce70bf6198128499891cea28a2641978/dlls/win32u/d3dkmt.c#L867-L871), so FSR 4.1.1 runs its `int8` model. AMD [uses the same full model on the 8060S](https://gpuopen.com/amd-fsr-upscaling/) and gives about 3.0 ms per frame at 2560 × 1440. A version number instead of 1 is only a request, because the [helper](https://github.com/loathingKernel/umu-protonfixes/blob/f346a31a540d1708bf26ee8f5c44519acfb03a29/upscalers.py#L55-L66) matches it against a [manifest](https://loathingkernel.github.io/proton-upscalers/manifest.json) and otherwise takes the last entry, 4.1.1 on `2026-12-25` (`fsr_40_drv` in `manifest.json` still lists `4.0.0` and `4.1.1`, while `PROTON_FSR4_RDNA3_UPGRADE` was removed in `11.0-20260702`). The [installer README's example](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L314), 4.0.0, fails here by default. Proton [refuses that file](https://github.com/CachyOS/wine-cachyos/blob/deb9b85fce70bf6198128499891cea28a2641978/dlls/amdxc64/main.c#L257-L262) without native FP8, which RADV offers [only from GFX11.7](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L926). `PROTON_FSR4_MODEL` [selects another model](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L114). The lighter `int8_lite`, which Proton's [patch](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/patches/wine/fsr4-model-select.patch#L32-L35) labels gfx11.5, needs FSR 4.1.2 from [your own copy of the file](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/CHANGELOG.md#L61). AMD gives no figure for it on this GPU, so compare quality and frame time per title. `PROTON_FSR4_INDICATOR=1` [requests watermarks](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2435-L2437).
- **Integrated-GPU preset locks.** Where a Windows title misclassifies the Radeon `8060S` as a low-power iGPU and hides Ultra presets or ray tracing, test `PROTON_HIDE_APU=1 %command%` ([`WINE_HIDE_APU=1`](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2012) in `proton-cachyos`) for that title only.
- **Steam recording.** CachyOS documents `LD_PRELOAD="" %command%` for [stutter caused by Steam's Game Recorder](https://wiki.cachyos.org/configuration/gaming/). It also stops the Steam overlay. Turning recording off tests the same cause without that side effect.
- **Mesa 26.3 regressions.** [#17243](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17243) has War Thunder's minimum falling from 126–164 to under 50 fps between 26.2.7 and 26.3.2 on an RDNA 2 card. No gfx1151 report was found. If a title slowed after that update, rule this out before tuning.
- **Open RADV hangs on gfx1151.** Three reports do not depend on the second pipe (A5). [#16943](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16943) needs a partial clear of a compressed color target. [#17321](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17321) hangs 3DMark Time Spy in 16 of 16 runs on 6.18, 7.3.9 and 7.4-rc7. [#17036](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17036) hangs a CARLA build on Unreal Engine 5.8 within 20 windowed frames, on Mesa 26.0.8 and kernel 7.0. No RADV switch tried there helped. `RADV_DEBUG=nodcc` cleared the first reproducer. `RADV_DEBUG=syncshaders` cleared the second at roughly half the score. Use either only for a title that hangs, after classifying the failure with §7d.

**Optional checks during an active game and audio session.** The file search lists only nonempty CSV captures at the top level of your home directory that changed in the last ten minutes. The reads serve G-9, G-11, G-13, G-15, G-16 and G-25.

```fish
type --all gamescope mangoapp mangohud powerprofilesctl tlpctl
lscpu --extended=CPU,CORE,SOCKET,CACHE,ONLINE
if command --query pw-top
    pw-top --batch-mode --iterations=3
end
find "$HOME" -maxdepth 1 -type f -name '*.csv' -not -name '*_summary.csv' -size +0c -mmin -10 -print
for attr in /sys/kernel/mm/transparent_hugepage/enabled /sys/kernel/mm/transparent_hugepage/hugepages-*/enabled /sys/fs/cgroup/dmem.capacity
    if test -r "$attr"
        printf '%s\n' "$attr"
        cat "$attr"
    end
end
```

<a id="sec-3d"></a>

### 3d. Reproducible measurement method

**Suggested protocol [medium].** Refuse a numerical verdict if either side lacks a valid trace.

1. Record game build, scene, graphics settings, output and render resolution, refresh, cap, presentation mode, kernel, firmware, Mesa and Proton. Keep the 85 W setting, fan mode, placement and background workload fixed. Keep frame generation off, or identical on both sides, and say whether the capture includes generated frames.
2. Warm the title consistently. Analyze cold shader compilation separately from repeat runs. Keep the benchmark route, camera and duration fixed. Change a single variable. Alternate the order of A and B, using at least three paired runs as an initial screen. Record the run order and the temperatures.
3. Inspect the raw timeline for gaps, invalid frames, loading screens and mismatched durations. Define exclusions before testing. Keep raw files. Count valid frames and use the same aggregation method on both sides.
4. For each run report median, p99 and p99.9 frame time in milliseconds and the share of late frames, longer than 1.5 refresh intervals. At a cap equal to the refresh rate, about half of a perfect run measures slightly over one interval. Use the ordinary median and the ascending nearest ranks `ceil(0.99 × N)` and `ceil(0.999 × N)`. App-frame overruns are a proxy for pacing. Only a display-side trace establishes actual missed refreshes.
5. Define the 1% low here as 1,000 divided by the arithmetic mean in milliseconds of the slowest `ceil(0.01 × N)` valid frames. Use `ceil(0.001 × N)` for the 0.1% low. Report N, which sets both tail sample counts. At 60 fps a ten-minute capture gives roughly 36,000 frames and only 36 frames in the slowest 0.1%.
6. Compare paired differences and show their spread. Decide the smallest meaningful gain in advance. Repeat if direction varies or the effect is comparable to run-to-run noise. Mark such a result inconclusive. A repeatable measured null retires the tested combination.

**Use the raw CSV [high].** MangoHud 0.8.4's [summary writer](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L106-L116) uses [a selected rank](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/fps_metrics.h#L53-L86) for its percentage lows. These differ from the slow-tail means above. The calculator below implements steps 4 and 5. It returned the expected values on 40 synthetic captures. Set `hz` to the active refresh rate and `csv` to a reviewed raw capture.

```fish
set -l csv /path/to/raw.csv
set -l hz 60
awk -F, 'c {if ($c + 0 > 0) print $c + 0; next} {for (i = 1; i <= NF; i++) if ($i == "frametime") c = i}' "$csv" | sort --general-numeric-sort | awk -v hz="$hz" '
    function up(x) { return x == int(x) ? x : int(x) + 1 }
    function low(p,   k, i, s) { k = up(p * NR); for (i = NR - k + 1; i <= NR; i++) s += v[i]; return 1000 * k / s }
    { v[NR] = $1; if ($1 > 1500 / hz) late++ }
    END {
        if (!NR) { print "no valid frames"; exit 1 }
        median = NR % 2 ? v[(NR + 1) / 2] : (v[NR / 2] + v[NR / 2 + 1]) / 2
        printf "frames %d  median %.3f ms  p99 %.3f ms  p99.9 %.3f ms\n", NR, median, v[up(0.99 * NR)], v[up(0.999 * NR)]
        printf "1%% low %.2f fps (%d frames)  0.1%% low %.2f fps (%d frames)  late frames %.2f%%\n", low(0.01), up(0.01 * NR), low(0.001), up(0.001 * NR), 100 * late / NR
    }'
```

Record each comparison in this form.

| Candidate and run | A / B change | Valid frames and duration | Median / p99 / p99.9 ms | 1% / 0.1% lows | Late frames | Power and quality | Verdict |
|---|---|---|---|---|---|---|---|
| No capture supplied | — | — | — | — | — | — | `not_determinable` |

<a id="sec-3e"></a>

### 3e. Ordered optimization sequence and per-title Steam launch recipes

1. **Settle stability and kernel fast-paths first (`A5`, `A6`, `G-24`, `G-34`).** Boot `linux-cachyos 7.4.0-4` (`znver4`, giving both single-pipe `gfx_0.0.0` and automatic `AMD-Vi PerfOpt`; upstream `7.3.11+` fixes pipe 1 without `PerfOpt`), confirm `cachyos-znver4` package tier (`G-28`) and `Mesa 3:26.3.3-1`, and rule out `0x08000800` display-sleep resets (`A6`).
2. **Verify baseline clocks, synchronization and telemetry (`G-1`, `G-9`, `G-12`, `G-14`, `G-29`, `G-30`, `G-37`, `G-40`).** Confirm `tsc` (`G-30`), check `amd-pmf` (`G-29`), verify open `/dev/ntsync` FDs and single-file shader cache state via the `Game PID` block (`G-12`, `G-37`), run fullscreen for KWin `6.8.4` direct scanout (`G-40`) and test raw CSV capture (`Left Shift + F2`, `G-9`).
3. **Unlock `3440 × 1440` `60 Hz` GPU headroom (`G-38`, `G-15`, `G-6`, `G-35`).** In Direct3D 12 titles with FSR 3.1, enable `PROTON_FSR4_UPGRADE=1` (`G-38`) before lowering native output or wrapping in Gamescope (`G-15`). Test `RADV_DEBUG=nonggc` (`G-6`) per title if geometry anomalies or regressions appear. Only if 10-minute `turbostat` runs pin `PkgWatt` at `85 W` with cool thermals, evaluate BIOS `Auto` (`120 W`) SPL/PPT (`G-35`).
4. **Tighten click-to-photon latency and `16.667 ms` pacing (`G-27`, `G-7`, `G-18`).** Turn on in-game **Anti-Lag 2** (safe on Mesa `26.3.3+`), enforce **one** `60 fps` cap (never stack in-game + MangoHud + DXVK caps) and compare `FIFO` against `Mailbox`.
5. **Eliminate CPU/CCD frame spikes (`G-16`, `G-36`, `G-31`, `G-39`).** Toggle `llc_balancing` (`G-16`) first; if `> 6`-thread DX12/UE5 titles still stutter from cross-CCD L3 traffic, isolate to CCD0 (`G-36`). Add `chrt -o -T 500000` (`G-31`) only under background CPU load, and test `VKD3D_CONFIG=no_upload_hvv` (`G-39`) only for DX12 UMA upload-heap stalls.
6. **Isolate network and audio symptoms separately (`G-8`, `G-13`, `G-2`, `G-3`).** Compare `RTL8127` 10GbE against `MT7925` Wi-Fi 7 (`G-8`) outside local GPU benchmarks, inspect `pw-top` before touching PipeWire quantum (`G-13`) and check `systemd-oomd` / `node_unreclaimable` (`G-3`) on sudden exits or swap lockouts.

**Per-title Steam launch-option recipes [high for syntax, measure per title under §3d].** Apply in Steam → Game Properties → Launch Options, never in global `ENV_VARS` (`T5`). Restore the empty field if §3d shows no repeatable gain.

| Symptom or workload at `3440 × 1440` `60 Hz` | Steam launch option (`%command%`) | Active mechanisms and safety notes |
|---|---|---|
| Heavy DX12 title with FSR 3.1 missing `60 fps` | `PROTON_FSR4_UPGRADE=1 %command%` | Upgrades FSR 3.1 to RDNA 3.5 `FSR 4.1.1` `int8` (`G-38`). Add `PROTON_FSR4_INDICATOR=1` once to confirm, then remove. |
| Older/non-FSR4 GPU-bound title needing clean `1440p` upscaling | `MANGOHUD=0 gamescope --mangoapp -W 3440 -H 1440 -w 2580 -h 1080 -F fsr -r 60 -- %command%` | Nested `21:9` (`0.75×`) FSR 1.0 + single `60 Hz` limiter (`G-15`, `G-18`); `MANGOHUD=0` prevents double Vulkan HUD (§3c). |
| CPU/cache-sensitive DX12 or UE5 title stuttering across CCDs | `PROTON_CPU_TOPOLOGY=16:0,1,2,3,4,5,6,7,16,17,18,19,20,21,22,23 %command%` | Confines Wine to one `8C/16T` `32 MiB` L3 CCD (`G-36`); confirm exact sibling list with `lscpu -e` first. |
| Frame-time spikes while background tasks compile or stream | `chrt -o -T 500000 %command%` | Inherited `0.5 ms` EEVDF slice (`G-31`, `util-linux 2.42+`); **contention-only** (adds preemption overhead when uncontended). |
| Game locks presets or hides features on integrated APU detection | `PROTON_HIDE_APU=1 %command%` | Sets `WINE_HIDE_APU=1` in `proton-cachyos` (§3c) without altering global `ENV_VARS` (`T5`). |
| Offline DX11/DX12 title needing lower queue latency without Anti-Lag 2 | `PROTON_DXVK_LOWLATENCY=1 %command%` *(or `PROTON_VKD3D_LOWLATENCY=1` for Reflex/waitable DX12)* | **Offline / single-player only** (`G-27`); anti-cheat titles can flag replaced DLLs. |
| Wayland experimental test preserving Keychron joystick ignore list | `PROTON_ENABLE_WAYLAND=1 PROTON_NO_STEAMINPUT=0 %command%` | Prevents Proton's Wayland branch from deleting `SDL_GAMECONTROLLER_IGNORE_DEVICES` (§3c). |
| Title hitting open RADV `gfx1151` DCC clear hang (`#16943`) | `RADV_DEBUG=nodcc %command%` *(or `RADV_DEBUG=syncshaders` for `#17321`)* | Diagnostic workaround only after §7d rules out pipe-1 hang `A5` (§3c). |

<a id="sec-3f"></a>

### 3f. Protected decisions

T5 in §2 lists the protected decisions, including those that bind this section.

<a id="sec-3g"></a>

### 3g. Levers reviewed and excluded

| Lever | Current source | Why it stays out |
|---|---|---|
| `tsc=reliable` | [ArchWiki Gaming](https://wiki.archlinux.org/title/Gaming) | Turns off the TSC stability checks (G-30). |
| `vm.swappiness=10` with zswap | ArchWiki Gaming | Written for disk swap. The [kernel documentation](https://docs.kernel.org/admin-guide/sysctl/vm.html#swappiness) allows values beyond 100 for in-memory swap. |
| `vm.watermark_boost_factor=1` and `vm.watermark_scale_factor=500` | ArchWiki Gaming | The profile's 0 and 125 follow the zram recipe (§4e). |
| `vm.page_lock_unfairness=1` | ArchWiki Gaming, [kernel documentation](https://docs.kernel.org/admin-guide/sysctl/vm.html#page-lock-unfairness) | Documented, default 5, no result for this host. It would be a tenth sysctl in both scripts. |
| Multi-Gen LRU `5`, `nr_migrate=8`, `sched_cfs_bandwidth_slice_us=3000` | ArchWiki Gaming | Boot-time sysfs, debugfs and sysctl writes without a result for this host. |
| THP `never` | ArchWiki Gaming | Owner decision (G-11). The page itself states a performance cost. |
| SMT off | ArchWiki Gaming | BIOS change (T5). |
| `scx_lavd`, `scx_cosmos` | ArchWiki Gaming | The owner rejected sched_ext (T5). |
| Real-time kernel | [CachyOS kernel FAQ](https://wiki.cachyos.org/features/kernel/) | The FAQ says it does not improve gaming performance. |
| ADIOS I/O scheduler for NVMe | [CachyOS tweaks](https://wiki.cachyos.org/configuration/general_system_tweaks/) | The kernel includes it, but CachyOS does not call it stable enough as a default and warns of lockups in edge cases. The profile pins `none`. Revisit only with measured storage latency under mixed load. |
| BBRv3 | [CachyOS kernel features](https://wiki.cachyos.org/features/kernel/) | A separate algorithm, `bbr3`, in its own module beside the `bbr` the profile selects. It shapes TCP throughput and queueing, not frame time. |
| `bpftune-gaming` | [Tuner guide](https://github.com/KyleGospo/bpftune/blob/f562f776aac16478a2eeae1bf4871a66dd0070c3/docs/bpftune-gaming.rst), [packaged by CachyOS](https://mirror.cachyos.org/repo/x86_64/cachyos/) since September 2026 | Rewrites socket limits and NAPI budgets while a game sends steady UDP. That reverses the netdev-budget decision (T2-1), and the guide gives no measurements. |
| `gpu_sched.sched_policy=2` | [GPU scheduler, 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/scheduler/sched_main.c#L87-L94) | The new fair policy [helps short jobs beside heavy GPU clients](https://ratatoskr.run/dri-devel/2026/03/9271478/t). The kernel marks it experimental and keeps FIFO. It would be a 16th kernel option. |

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="upstream"></a>

## 4. Upstream evidence and decisions

[12. Sources](#source-register) gives the `2026-12-25` verification timestamp and the remaining bot-challenged pages.

<a id="sec-4a"></a>

### 4a. Boot manager, presets and command-line ownership

[high] **Source evidence for `T4-9`.** Both `7.312.0` generators place all 15 `KERNEL_PARAMS` in `/etc/kernel/cmdline` (`342 B`, `17` tokens including `rw` and `root=UUID=…`) and in `LINUX_OPTIONS` inside `/etc/sdboot-manage.conf` (`502 B`) ([`I909–919`](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L909-L919), [`V671–681`](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish#L671-L681)), followed at runtime by any drop-ins in `/usr/lib/sdboot-manage.conf.d` and `/etc/sdboot-manage.conf.d`. Each unpacked or recipe `sdboot-manage` script below was matched by SHA-512 against its `PKGBUILD`.

| Package recipe | Source SHA-512 prefix | How the regular entry gets its options | Fallback entry |
|---|---|---|---|
| [`21-1`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/423e8a07f1138a1a00da03d842e7baf071892cae/systemd-boot-manager/sdboot-manage#L173-L212) | `4376edb889cb` | Generated boot options plus `LINUX_OPTIONS`. | [Fallback existence test](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/423e8a07f1138a1a00da03d842e7baf071892cae/systemd-boot-manager/sdboot-manage#L181-L213) omits the ESP prefix (`/initramfs-*-fallback.img` at `/`). `T4-1` lists what it loses. |
| [`22-1`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/d9699555fb1c294b9e6d1b943437dbc0cc1b5576/systemd-boot-manager/sdboot-manage#L298-L347) | `16b23c4c7304` | Uses populated `/etc/kernel/cmdline` directly (`17` fields); generates only if absent/empty. | None |
| [`23-1`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/b096d39725c06dc0caf1f76d2f7ba8ab3b5bb8fc/systemd-boot-manager/sdboot-manage#L298-L349) | `8f5b22e0141b` | Appends `LINUX_OPTIONS` to a populated `/etc/kernel/cmdline` (`32` fields). | None |
| [`24-1`, package of `2026-12-13`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-manage#L291-L359) | `76c0f0b67664` | Same append behavior (`32` fields). | None |
| [`24-1`, recipe of `2026-12-07`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/systemd-boot-manager/sdboot-manage#L300-L372) | `9bee37a2aa6f` | Same append behavior; [`commit 4319674e`](https://github.com/CachyOS/CachyOS-PKGBUILDS/commit/4319674eb456b0cf2986f9533f703e295f688582) skips `linux-cachyos-eac` without bumping `pkgver`. | None |
| [`25-1`, archive package](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L225-L316) | `b2604fba8b80` | Same append behavior; appends detected `root=UUID=` if cmdline `root=` is stale, and omits `rw` when cmdline is empty (`T4-9`). | None |
| [`26-1`, live mirror package (§0c)](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/a4b99d76fd7de191c4fff078cec393512a6f2775/systemd-boot-manager/sdboot-manage#L304-L328) | `17bf6ef28fbe` | **Identical `32`-field and stale-`root=` entry logic to `25-1`** (`L211–328`). Skips `bootctl update` when ESP `systemd-boot` version is already up to date (`#2312`) and guards `mkinitcpio` calls with `is_mkinitcpio_installed()` (`L82`, `L106`, `L292`). | None |

**Four separate checks matter before relying on the next boot.**

1. **Entry survival.** With `REMOVE_EXISTING=yes`, `24-1`, `25-1` and [`26-1` (`L395`)](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/a4b99d76fd7de191c4fff078cec393512a6f2775/systemd-boot-manager/sdboot-manage#L395) delete every regular `*.conf` file below `/boot/loader/entries`, backup subdirectories included, before checking new images. `PRESERVE_FOREIGN=yes` does not protect them (`L163` in `26-1`). Deleted files include hand-written entries (`memtest.conf`, dual-boot OS entries) and `cachyos-eac.conf` written by [`eac-setup`](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/bin/eac-setup#L616-L648) for [Easy Anti-Cheat titles](https://wiki.cachyos.org/configuration/easy_anti_cheat/). Re-run `sudo eac-setup` after each regeneration. Both `25-1` and `26-1` (`L99`) skip `linux-cachyos-eac` (and their `sdboot-kernel-update.hook` excludes `*-cachyos-eac`). Because `eac-setup` copies the running kernel's options, [reboot first](https://wiki.cachyos.org/configuration/easy_anti_cheat/) if options changed; its [six added options](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/bin/eac-setup#L17) include `iommu.passthrough=0`, which overrides `iommu=pt` for that boot (`ry-verify` `7.312.0` flags such an override via `_kp_last`). On `2026-12-25`, `linux-cachyos-eac` is `7.4.0-3` on `znver4` and `7.4.0-2` on `v3` (no second graphics pipe), while `generic` and `v4` remain on `7.3.9-1` (`A5`). Also remember (`_hand_sudo`, `V1536`) that in non-UTF-8 multibyte locales such as `ja_JP.EUC-JP`, running `sdboot-manage gen` without `LC_ALL=C.UTF-8` deletes entries and fails `grep -P`, writing none back.
2. **Actual option sequence.** From `23-1` through `26-1`, both `/etc/kernel/cmdline` and `LINUX_OPTIONS` reach the `options` line (`T4-9`), and [drop-ins](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/a4b99d76fd7de191c4fff078cec393512a6f2775/systemd-boot-manager/sdboot-manage#L74-L80) load afterward from `/usr/lib/sdboot-manage.conf.d` and `/etc/sdboot-manage.conf.d`. `ry-verify` `7.312.0` fails when a later token overrides any of the 15 managed parameters (`_kp_last`, `V1235`), while duplicate identical values pass.
3. **Correct root and usable image.** `ry-verify` `7.312.0` (`_vsb_entry_options` at `V1524–1527`, `_vsb_entry_images` at `V1607–1632`) verifies that each regular Linux entry's final `root=UUID=` matches the mounted root and that `systemd-boot` does not drop the entry, while its image check still proves only non-empty regular files inside `$BOOT`. Keep running the §7b screen to see duplicate counts, non-`UUID=` root forms and every entry's full field list.
4. **Complete kernel inventory.** In `26-1` (`L394–470`), as in `24-1` and `25-1`, `sdboot-manage` skips any kernel missing either image and tests directory emptiness with `ls -A` (`L466`), so a leftover subdirectory can still make `sdboot-manage` exit `0` with zero entries written (§10c). `ry-install` `7.312.0` (`_pbs_check_kernels` at `I3559`) and `ry-verify` `7.312.0` (`_vsb_entry_gap` at `V1633`) close that gap during pair runs by checking every installed non-UKI kernel directly.

[high] The installer rebuilds images with `mkinitcpio -P` (`I3678`, `I4138`), processing every preset in `/etc/mkinitcpio.d`. The [`42.2-1` package](https://geo.mirror.pkgbuild.com/core/os/x86_64/mkinitcpio-42.2-1-any.pkg.tar.zst) ships only `default` in `usr/share/mkinitcpio/hook.preset` and uses the pair's 11 hooks in the same order, with `MODULES=()` where the pair adds `amdgpu`.

§7a reads the packages, repository tier, root and mounts. §7b prints `sdboot-manage`'s SHA-512 prefix, active presets and every entry.

<a id="sec-4b"></a>

### 4b. CachyOS kernel defaults and EPP by release

[high] The [CachyOS configuration for 7.4.0-1](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/config) sets `X86_AMD_PSTATE_DEFAULT_MODE=3` ([active](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/Kconfig.x86#L55-L67)), `PCIEASPM_DEFAULT=y`, `IOMMU_DEFAULT_DMA_LAZY=y`, `TRANSPARENT_HUGEPAGE_ALWAYS=y`, `ZSWAP_DEFAULT_ON=y`, `CGROUP_DMEM=y`, `DRM_ACCEL_AMDXDNA=m` and `NTSYNC=m`. Both lockup detectors are compiled in. The built 7.4.0-1 package (§0c) and the recipes of 7.3.9-1, 7.3.10-1 and LTS have the same values.

| Source | Driver behavior | Consequence for this profile |
|---|---|---|
| [v7.2](https://github.com/torvalds/linux/blob/v7.2/drivers/cpufreq/amd-pstate.c#L1398-L1432) | A separate dynamic EPP switch can block manual writes. The driver [registers `amd_dynamic_epp`](https://github.com/torvalds/linux/blob/v7.2/drivers/cpufreq/amd-pstate.c#L2357), which [7.1](https://github.com/torvalds/linux/blob/v7.1/drivers/cpufreq/amd-pstate.c#L2358) introduced. 6.18 LTS [has the same switch](https://github.com/gregkh/linux/blob/v6.18.71/drivers/cpufreq/amd-pstate.c#L1341-L1352) since 6.18.52, without that boot option and off by default. | The old T0-6 reading applies to that interface alone. |
| [v7.3.10 EPP writer](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c#L1398-L1496) | The driver accepts a per-policy `dynamic` preference, subject to policy and platform support. The literal `custom` is refused. The performance policy refuses dynamic and positive EPP values. | Both scripts deliberately allow fewer names (T5). |
| [v7.3.10 limits](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c#L680-L711) | The performance policy uses a BIOS minimum if supplied, otherwise nominal performance, bounded by the maximum. Other policies derive the minimum from the policy frequency limit. | The shipped `powersave` governor is one of these, so its minimum and the EPP preference are separate controls. |
| [v7.4](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.c#L1470-L1522) | The performance policy refuses positive EPP values, except the number that `performance` stands for on the CPU in use. [Tables](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.h#L173-L205) still list seven names. | [Per-SoC values](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.c#L169-L197) cover five Zen 6 client models only. On this CPU `performance` still programs 0. |

**Linux 7.3 removed `amd_dynamic_epp=`.** Its [driver](https://github.com/torvalds/linux/blob/v7.3/drivers/cpufreq/amd-pstate.c#L2364-L2365) registers only `amd_pstate` and `amd_prefcore`, but the [v7.3 parameter list](https://github.com/torvalds/linux/blob/v7.3/Documentation/admin-guide/kernel-parameters.txt#L504) still named the option. The [v7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt) and [v7.4](https://github.com/torvalds/linux/blob/v7.4/Documentation/admin-guide/kernel-parameters.txt) lists omit it.

This command prints the build options from the first paragraph of §4b for the running kernel. §7c reads the live CPU policies.

```fish
if test -r /proc/config.gz
    zgrep -E '^CONFIG_(X86_AMD_PSTATE_DEFAULT_MODE|PCIEASPM_DEFAULT|IOMMU_DEFAULT_[A-Z_]+|TRANSPARENT_HUGEPAGE_ALWAYS|ZSWAP_DEFAULT_ON|CGROUP_DMEM|DRM_ACCEL_AMDXDNA|NTSYNC|SOFTLOCKUP_DETECTOR|HARDLOCKUP_DETECTOR)=' /proc/config.gz
end
```

<a id="sec-4c"></a>

### 4c. Parameter meaning and readback

[high] Modes are **source declarations** in Linux 7.3.10.

| Kernel option | Type and mode | How to interpret it |
|---|---|---|
| [`processor.max_cstate`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/acpi/processor_idle.c#L43) | uint, 0400 | Requires privileged readback. |
| [`pcie_aspm.policy`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/pci/pcie/aspm.c#L1682-L1683) | callback, 0644 | The selected value is bracketed. |
| [`mt7925e.disable_aspm`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/net/wireless/mediatek/mt76/mt7925/pci.c#L33) | bool, 0644 | [Probe](https://github.com/gregkh/linux/blob/v7.3.10/drivers/net/wireless/mediatek/mt76/mt7925/pci.c#L598-L600) requests ASPM disable for the explicit flag or MT7927 hardware. The latter is not a reason to remove the MT7925 setting. |
| [`nvme_core.default_ps_max_latency_us`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/nvme/host/core.c#L77) | ulong, 0644 | The default latency budget does not measure current power state on either drive. |
| [`usbcore.autosuspend`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/usb/core/usb.c#L69) | int, 0644 | A default delay does not establish every device's runtime PM state. |
| [`btusb.enable_autosuspend`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/bluetooth/btusb_main.c#L4858) | bool, 0644 | `N` only stops the driver from [enabling autosuspend at probe](https://github.com/gregkh/linux/blob/v7.3.10/drivers/bluetooth/btusb_main.c#L4551-L4552). |
| [`ipv6.disable`](https://github.com/gregkh/linux/blob/v7.3.10/net/ipv6/af_inet6.c#L82) | int, 0444 | The module option and interface-specific sysctls have different scope. |
| [`zswap.enabled`](https://github.com/gregkh/linux/blob/v7.3.10/mm/zswap.c#L97) | callback, 0644 | The disabled state can also come from the vendor zram rule (§8c). |

- [`nowatchdog`](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L4712-L4713) disables the soft and hard lockup detectors. [`kernel.nmi_watchdog`](https://docs.kernel.org/admin-guide/sysctl/kernel.html#nmi-watchdog) controls the hard detector on x86.
- [`clearcpuid`](https://github.com/gregkh/linux/blob/v7.3.10/arch/x86/kernel/cpu/common.c#L1772-L1782) remains test-only and can taint the kernel, so the profile leaves it out (T3-2).

<a id="sec-4d"></a>

### 4d. GPU scheduler firmware

**A4 [high] · The scheduler image has a readable revision.** Since the March release (tag 20260309), GC 11.5.1 images changed on [2026-05-07](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/62dfb617c8f699b27fd6705f28718ffbc4f99a94), [2026-08-10](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/385ed4e463c28bc6b2a9faf24f438854db2ae576), [2026-09-11](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/617fe7d035e7cbf7055804864a9d269a480becb5) and [2026-10-16](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/7a4a30b05a998a54e98a6019b9741c7f7c0b8521). The Git blob for `amdgpu/gc_11_5_1_mes_2.bin` is `333d7d54e4814248d887c1365296dce4ddeb087b` at that last commit, at [20261019](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/blob/20261019/amdgpu/gc_11_5_1_mes_2.bin) and at [20261124](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/blob/20261124/amdgpu/gc_11_5_1_mes_2.bin), the newest tag.

The common header's `ucode_version` field is zero. Linux 7.3.10 instead reads the [little-endian word](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c#L775-L818) at byte **352** of the decompressed image ([256-byte header](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.h#L440-L471) plus 24 four-byte words) and applies the [12-bit mask](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.h#L40). The images in release tags 20260309, 20260519, 20260810, 20260916, 20261019 and 20261124 gave `0x86`, `0x88`, `0x91`, `0x92`, `0x96` and `0x96`, in that order. Tag 20260910 still gave `0x91`. The driver can use an alternate image and [checks for differences](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c#L852-L861) against the [hardware register](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c#L1238-L1262). [ROCm #6165](https://github.com/ROCm/legacy-rocm-build/issues/6165) (§0d) concerns a compute workload and sets no safe minimum MES revision for games.

<a id="sec-4e"></a>

### 4e. Memory, vendor packages and network policy

- **Swappiness [high].** The tagged [vendor sysctl file](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/sysctl.d/70-cachyos-settings.conf) sets 100 and the [zram rule](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/udev/rules.d/30-zram.rules#L13-L14) requests 150. The [unreleased head](https://github.com/CachyOS/CachyOS-Settings/blob/323f895aa3896bc9f073865df855e6cf05affe37/usr/lib/sysctl.d/70-cachyos-settings.conf#L47) of that repository changes only `kernel.sysrq`, to 176. §8c lists all 12 tagged sysctls and the [generator](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/systemd/zram-generator.conf) settings. The pair's `95-ry-overrides.conf` [sorts after the vendor's `70-` file](https://man.archlinux.org/man/sysctl.d.5.en) and sets no swappiness. The [ArchWiki recipe](https://wiki.archlinux.org/title/Zram) suggests 180, watermark boost 0, scale 125 and page cluster 0.
- **Map count [high].** [Linux 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/mm/mmap.c#L1498-L1504) uses an integer handler with lower bound zero and no upper bound of its own. `2147483642` is five below the signed 32-bit maximum.
- **Gaming dependencies [high].** [`cachyos-gaming-meta` 1:1.0.0-9](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/e1a3f78a07cbd9f028956da03aaa1c7d7b88d031/cachyos-gaming-meta/PKGBUILD) requires 23 packages, among them Proton SLR, umu-launcher, protontricks, Wine and winetricks. Its [`99-splitlock.conf`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/e1a3f78a07cbd9f028956da03aaa1c7d7b88d031/cachyos-gaming-meta/99-splitlock.conf) sets `kernel.split_lock_mitigate=0`. [Trap mitigation](https://github.com/gregkh/linux/blob/v7.3.10/arch/x86/kernel/cpu/bus_lock.c#L248-L276) and `split_lock_detect=off` are different controls. CachyOS kernels already [turn the split-lock delay off by default](https://github.com/CachyOS/linux/blob/cachyos-7.3.10-1/arch/x86/kernel/cpu/bus_lock.c#L50-L54).
- **Network budget [high].** [Red Hat](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/tuning-the-network-performance_monitoring-and-managing-system-status-and-performance) illustrates 600 packets and 4,000 µs after examining processing pressure. [ESnet](https://fasterdata.es.net/host-tuning/linux/100g-tuning/other-tuning/) lists the same values with a much larger backlog for some WAN hosts, warns that such changes can cut throughput considerably and recommends the defaults. The two budget keys stay absent (T2-1).
- **Ethernet [high].** Compare the [v6.15](https://github.com/torvalds/linux/blob/v6.15/drivers/net/ethernet/realtek/r8169_main.c) and [v6.16 PCI tables](https://github.com/torvalds/linux/blob/v6.16/drivers/net/ethernet/realtek/r8169_main.c#L226-L231). The latter includes RTL8127, as does [v7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/net/ethernet/realtek/r8169_main.c#L247).
- **Firewall [high].** [Gentoo's two workstation examples](https://wiki.gentoo.org/wiki/Nftables/Examples) drop invalid packets before accepting loopback, and two of their three input chains accept established traffic first. [ArchWiki's examples](https://wiki.archlinux.org/title/Nftables) accept loopback before dropping invalid packets. The nftables wiki's [quick reference](https://wiki.nftables.org/wiki-nftables/index.php/Quick_reference-nftables_in_10_minutes) and [workstation example](https://wiki.nftables.org/wiki-nftables/index.php/Simple_ruleset_for_a_workstation), unread this time, differed from each other when read for the 7.310.0 r2 edition. No universal order follows.
- **DNS [high].** [systemd-resolved](https://man.archlinux.org/man/systemd-resolved.8.en) selects the best matching routing domain. Equal matches may fan out. Unmatched queries can use both default-route links and global servers. A route-only root domain catches less-specific traffic but cannot override a more-specific match. Upstream DNS selection stays outside this profile (T5).
- **Congestion control [high].** Upstream's `bbr`, version 1, [can use `fq`, and otherwise paces with one timer per socket](https://github.com/gregkh/linux/blob/v7.3.10/net/ipv4/tcp_bbr.c#L56-L58), which may cost more.

§7e reads the memory, network and DNS values on the machine, and §7f the firewall rules.

<a id="sec-4f"></a>

### 4f. Graphics stack, game runtime and desktop

| Decision | Checked implementation and boundary |
|---|---|
| Check actual Vulkan capability | RADV [offers `VK_EXT_descriptor_heap`](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L851) unless `RADV_DEBUG=noheap` is set. Compare the extensions that the selected Vulkan driver advertises. |
| Leave Proton choices per title | The [documented ntsync opt-out](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/README.md#L328) `PROTON_NO_NTSYNC` and [vendor module-load request](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/modules-load.d/ntsync.conf) cannot establish actual use by one prefix. |
| Keep `GSK_RENDERER=gl` and `POWERDEVIL_NO_DDCUTIL=1` | [GTK's documented renderer set](https://docs.gtk.org/gtk4/running.html#gsk_renderer) includes `gl`. [4.17.4](https://github.com/GNOME/gtk/blob/4.24.2/NEWS#L3281-L3312) removed the old renderer and [4.19.1](https://github.com/GNOME/gtk/blob/4.24.2/NEWS#L2650-L2680) accepted `gl` for the current one. [KDE](https://github.com/KDE/powerdevil/blob/v6.8.4/daemon/controllers/ddcutildetector.cpp#L86) checks a positive integer. |

<a id="sec-4g"></a>

### 4g. Source ratings of the managed settings

Rated on `2026-12-25` against Linux `7.3.10`/`7.3.11` and `7.4`, the packages in §0d and the vendor guides. **Current** means the setting still exists and does what the profile assumes. **Disputed** means credible sources disagree about the benefit. **Contradicted** means a source shows it failing its purpose in a named case. **Superseded** means nothing reads it any more. A rating is not a measured gain. The package, mask and service lists in §8c have no rating.

| Setting | Rating | Source | Limit or conflict |
|---|---|---|---|
| `amd_pstate=active` | Current | [Parameter list](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L476-L497) | Same as the CachyOS default (§4b). |
| Governor `powersave`, EPP `performance` | Current | [amd-pstate](https://docs.kernel.org/admin-guide/pm/amd-pstate.html), [CachyOS guide](https://wiki.cachyos.org/configuration/general_system_tweaks/), [frame times on another AMD APU](https://ratatoskr.run/lkml/2026/07/17328179) (T5) | CachyOS's `game-performance` wrapper has no effect here (§3c). |
| GPU level `high` | Current | [AMDGPU](https://docs.kernel.org/gpu/amdgpu/thermal.html) | [`ROCm/TheRock` #10703](https://github.com/ROCm/TheRock/issues/10703) (verified live `2026-12-25`) reports `gfx1151` TCP page faults with one high bit cleared above `~2.1 GHz sclk` under compute load, stable at a `2,000 MHz` cap [medium]. |
| `processor.max_cstate=1` | Disputed | [cpuidle](https://docs.kernel.org/admin-guide/pm/cpuidle.html) | Wake latency against peak boost (G-33). |
| `pcie_aspm.policy=performance`, `mt7925e.disable_aspm=1` | Current | T3-4, §4c | If Linux does not control ASPM, `mt7925e.disable_aspm=1` still clears the link bits, in 7.3.10 through the [driver itself](https://github.com/gregkh/linux/blob/v7.3.10/drivers/net/wireless/mediatek/mt76/pci.c#L40-L51) and in 7.4 through the [PCI core](https://github.com/torvalds/linux/blob/v7.4/drivers/pci/pcie/aspm.c#L1506-L1529). |
| `nvme_core.default_ps_max_latency_us=0`, `usbcore.autosuspend=-1`, `btusb.enable_autosuspend=n` | Current | §4c | Wake-latency choices with no frame-time evidence. |
| `iommu=pt` | Current | [Parameter list](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L2616-L2622) | Trades DMA isolation (§6a). |
| `BLACKLIST_AMDXDNA=false` | Current | [NPU driver](https://github.com/gregkh/linux/blob/v7.3.10/drivers/accel/amdxdna/amdxdna_pci_drv.c#L53-L69) | The modprobe file holds comments only, so the driver stays eligible to load. A loaded driver proves no NPU workload (§6a). |
| `ipv6.disable=1`, `zswap.enabled=0` | Current | §4c | The vendor zram rule also turns zswap off (§8c). |
| `nowatchdog`, `kernel.nmi_watchdog=0` | Current | §4c | The sysctl repeats the vendor value (§8c). |
| `split_lock_detect=off` | Current | [Parameter list](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L7260-L7297) | Matters only where the CPU supports detection (§6b). CachyOS already skips the penalty (§4e). |
| `fsck.mode=force`, `fsck.repair=yes`, `quiet` | Current | T3-3, [parameter list](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L5578) | Boot time and messages. |
| `net.core.default_qdisc=fq`, `net.ipv4.tcp_congestion_control=bbr` | Current | [tcp_bbr.c](https://github.com/gregkh/linux/blob/v7.3.10/net/ipv4/tcp_bbr.c#L56-L58) | Selects upstream BBR, not CachyOS's separate BBRv3 module (§3g). |
| `net.ipv4.tcp_notsent_lowat=16384`, `net.ipv4.tcp_slow_start_after_idle=0` | Current | [ip-sysctl, lowat](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/networking/ip-sysctl.rst#L1245-L1256) and [idle](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/networking/ip-sysctl.rst#L932-L943) | Affect only data this host sends. |
| `vm.compaction_proactiveness=0` | Current | [vm.rst](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/sysctl/vm.rst#L119-L131) | The same page warns that compaction can cause latency spikes. |
| `vm.max_map_count=2147483642` | Current | [vm.rst](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/sysctl/vm.rst#L461-L473) | It only raises a limit, so a game that stays under Arch's default gains nothing. [ArchWiki](https://wiki.archlinux.org/title/Gaming) calls that default of 1,048,576 likely sufficient and warns that high values, that default included, can break old core-dump readers. |
| `vm.watermark_boost_factor=0`, `vm.watermark_scale_factor=125` | Disputed | [vm.rst](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/sysctl/vm.rst#L1155-L1190), [zram recipe](https://wiki.archlinux.org/title/Zram) | ArchWiki Gaming suggests 1 and 500 (§3g). |
| `RADV_PERFTEST=nggc,nircache` | Disputed for `nggc`, current for `nircache` | G-6 | Upstream has not settled GFX11 culling. |
| `MESA_SHADER_CACHE_MAX_SIZE=16G` | Contradicted for Proton's per-game cache | G-12 | The single-file backend ignores the limit. |
| `PROTON_LOCAL_SHADER_CACHE=1` | Current | G-12 | — |
| `MANGOHUD=1` and 21 HUD directives | Current | [0.8.4 parameters](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay_params.h#L40-L191), [launch guidance](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/README.md#L270-L296) | Every name also exists in `0.8.5-rc1` and `0.8.5-rc2`. |
| `MANGOHUD_DLSYM=1` | Superseded | G-10 | Harmless. |
| `DXVK_LOG_LEVEL`, `VKD3D_DEBUG`, `VKD3D_SHADER_DEBUG`, `WINEDEBUG` | Current | [DXVK](https://github.com/doitsujin/dxvk/blob/v3.2.1/README.md#L87), [vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton/blob/v3.2/README.md#L217-L220), [Proton for `WINEDEBUG`](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L1985-L1989) | Hide diagnostics (§3c). |
| `GSK_RENDERER`, `POWERDEVIL_NO_DDCUTIL`, `SDL_GAMECONTROLLER_IGNORE_DEVICES` | Current | §4f, [SDL 3.4](https://github.com/libsdl-org/SDL/blob/release-3.4.0/include/SDL3/SDL_hints.h#L960) | Desktop and input behavior only. |
| udev rules, mkinitcpio, sdboot-manage | Current, two keys Superseded | §§4a, 8c | NVMe `none` repeats the vendor rule and the hooks match Arch's default. Since November 2026 CachyOS's own installer [leaves `kms` out](https://cachyos.org/blog/2611-november-release), and `cachyos-drm-awaiter` waits for the GPU driver instead. Managers `25-1` and `26-1` ignore `DEFAULT_ENTRY` and `LINUX_FALLBACK_OPTIONS` (`T4-1`, `T4-3`). |
| NetworkManager, resolved, logind, loader | Current | [NetworkManager](https://www.networkmanager.dev/docs/api/latest/NetworkManager.conf.html), [resolved](https://man.archlinux.org/man/resolved.conf.5.en), [logind](https://man.archlinux.org/man/logind.conf.5.en), [loader](https://man.archlinux.org/man/loader.conf.5.en) | `wpa_supplicant` is already the default backend. |
| BlueZ and WirePlumber | Current | BlueZ 5.88 [reconnect policy](https://github.com/bluez/bluez/blob/5.88/src/main.conf#L404-L417) and [fast connection](https://github.com/bluez/bluez/blob/5.88/src/main.conf#L65-L70), [WirePlumber](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/bluetooth.html) | `AutoEnable=true` is already the default. `ReconnectAttempts=3` is below BlueZ's 7. |
| Regulatory domain `US`, dispatcher log level | Current | [Vendor script](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/iw-set-regdomain#L40-L48), [Linux wireless](https://wireless.docs.kernel.org/en/latest/en/developers/regulatory.html), [systemd.exec](https://man.archlinux.org/man/systemd.exec.5.en) | The domain must match the real country (§8c). The log level is housekeeping. |
| nftables | Current | §4e | Rule order is a choice, not a speed setting. |
| fstab `noatime,lazytime,commit=10` | Current | [ext4](https://docs.kernel.org/admin-guide/ext4.html), [mount](https://man.archlinux.org/man/mount.8.en) | Raises what a power cut can lose (§6c). |

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="corrections"></a>

## 5. Corrections and limits

<a id="sec-5a"></a>

### 5a. Corrections and superseded statements across 7.310.0 r2 → 7.312.0

[high] The first five rows below update `7.311.0` r2 statements superseded by `7.312.0` or `2026-12-25` upstream releases; the remaining four preserve the `7.310.0` r2 → `7.311.0` r2 corrections. Older corrections remain in [§5 of the `7.310.0` r2 edition](https://github.com/ryanmusante/cachyos-tuning-audit/blob/6360cb000e7518cd27c9184d2d5533a8bbfcbec9/cachyos-tuning-audit.md#corrections).

| Earlier statement | True in `7.312.0` / on `2026-12-25` | Evidence |
|---|---|---|
| `ry-verify` notices neither a missing kernel entry, a wrong `root=` nor an overriding kernel option (`7.311.0`) | `7.312.0` fails installed non-UKI regular kernels without an entry (`V1633`), mismatched final `root=UUID=` tokens (`V1524–1527`), dropped entries (`V1615`) and overridden `KERNEL_PARAMS` (`V1235`). Deleted non-kernel/`eac` entries and EFI `@saved` selection still need manual checks. | `T4-3`, §9a |
| `--check` ignores `systemd-resolved` active state and returns `0` when it is enabled/static but inactive (`7.311.0`) | `7.312.0` `--check` (`V2267`) exits `10` when `systemd-resolved.service` is inactive, and also exits `10` on an overridden `/proc/cmdline` token (`V2171`). | §1b, §9c |
| Both companion `README.pdf` files contain every word of their `README.md` (`7.311.0`) | Rebuilt on `2026-12-24` as standalone ReportLab guides (`19` and `10` pages) with structured tables and layout; neither is a verbatim export of `README.md`. | §0b |
| No `7.3` release fixes pipe 1 (`7.3.11-rc1` under review) and `linux-cachyos-eac` still has pipe 1 (`7.311.0`) | Upstream **Linux `7.3.11`** released `2026-12-23` with `commit 8125240b6d69`, and `linux-cachyos-eac` is now `7.4.0-3` on `znver4` and `7.4.0-2` on `v3` (still `7.3.9-1` on `generic`/`v4`). | §0d, `A5`, §4a |
| `ROCm/TheRock #10703` and `amd.com` Ryzen AI Max+ 395 specs could not be read directly (`7.311.0`) | Both verified live (HTTP 200) on `2026-12-25`: `amd.com` confirms `55 W` TDP, `45–120 W` cTDP and `100 °C` Tjmax; `TheRock #10703` confirms `> 2.1 GHz sclk` compute TCP page faults. | §0d, `G-1`, §4g |
| The ESP must be mounted at `/boot` | A `/boot` symlink to the ESP's mount point also passes, in 7.310.0 too. | T4-3, §7a |
| `--check` misses package changes, live DPM and user environment drift | It also misses fstab and the mounted ext4 options. | §9c |
| `journalctl --kernel` reads the kernel log | No such option exists, so both log checks showed an `unrecognized option` error and no log lines. They now use `--dmesg`. The verifier's own scan already used `-k`. Repeat any reading taken with the 7.310.0 r2 commands. | §§7b, 7d |
| Frames longer than one refresh interval are over budget | The limit is now 1.5 intervals. | §3d |

<a id="sec-5b"></a>

### 5b. Firmware cross-check

[high] At firmware tag [20261124](https://gitlab.com/kernel-firmware/linux-firmware/-/tree/20261124/amdgpu), the scheduler and KIQ images for GC 11.5.1 carry these values. §4d shows how the version is read.

| Uncompressed image | Bytes | SHA-256 | Version field |
|---|---:|---|---:|
| `gc_11_5_1_mes_2.bin`, scheduler | 267,232 | `588c11015b4bfdd81ff814c96d059552d204942f1beb772aeb5d46d006e35945` | `0x96` |
| `gc_11_5_1_mes1.bin`, KIQ | 238,720 | `02edbd9fe20ff73977046c5159a92187447dd5e9cb11b0a7be6343e2df40db20` | `0x75` |

Both images in CachyOS packages `1:20261019-1` and `1:20261124-1` ([§0c](#sec-0c))—and in upstream tag [`20261224`](https://gitlab.com/kernel-firmware/linux-firmware/-/tree/20261224/amdgpu) (`6569e83cfaab`, Arch `core-testing` `20261224-1`)—match these exact byte counts, SHA-256 digests and version fields (`0x96` and `0x75`). Skip a pipeline result if either exit status is nonzero.

```fish
for name in gc_11_5_1_mes_2.bin gc_11_5_1_mes1.bin
    set -l image "/usr/lib/firmware/amdgpu/$name.zst"
    echo "$name"
    if test -f "$image"; and test -r "$image"
        zstd --decompress --stdout -- "$image" | sha256sum
        echo $pipestatus
    else
        echo 'Compressed image unavailable'
    end
end
```

A [live reading](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.c#L800-L801) (§7d) that differs from this table can justify inspecting an old initramfs or another firmware source. **A4 stays open.**

<a id="sec-5c"></a>

### 5c. What remains uncertain

- **A2–A6** · The selected Proton tool, matching post-login results, live firmware, running kernel and past reset reasons are unavailable.
- **G-17 and G-23** · The supported feature-mask choice and this CPU's exposed CPPC floor controls cannot be settled from a generic capability list.
- **G-29, G-33 and G-34 to G-40** · Whether firmware exposes the AMD power slider, what the C-state cap costs single-core boost, whether `85 W` throttles `8060S` clocks below `90 °C` (`G-35`), and per-title frame-time gains from `AMD-Vi PerfOpt`, CCD0 pinning, `FSR 4.1.1 int8` and direct scanout all require paired §3d host measurements.
- **T2-5, T4-1 and T4-10** · The live swappiness, the boot entries on disk and the storage under the root need host readings.
- **T4-4 and T4-11** · The firewall handoff was only read in the source, the restore only run on fixtures (§10c). No test of either on this host is recorded.
- **Gaming** · No effect size can be given without frame traces (§3).

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="exposure"></a>

## 6. Security, integrity and recovery

**Exposure order for the reported home desktop.** This assessment assumes a trusted home LAN, third-party software including games, and no deliberate inbound application service.

<a id="sec-6a"></a>

### 6a. Network access and device isolation

1. **Firewall ownership, dormant tables and handoff · `T4-4`.** The managed `nftables.conf` sets `input` and `forward` to `drop` and `output` to `accept`. In `7.312.0`, both scripts also treat a `flags dormant` `inet filter` table as no active firewall (`ry-install` reloads it; `ry-verify` reports `FAIL` or exit `10` drift), and `ry-install` withholds `ufw.service` masking unless `nftables` is both live and enabled. Its leading `flush ruleset` affects [every table in the same network namespace except those another process owns](https://man.archlinux.org/man/nft.8.en). Container, virtualization, VPN or custom rules can disappear during a successful load. The profile provides no inbound exception for a new SSH or Remote Play session. Every full installer run restarts the oneshot and repeats that flush (T4-4). Review enablement, all base chains and their rules before and after a change (§7f).
2. **ufw state · T4-4.** The installer can disable active ufw before masking its service. The package stays installed if present. Unmasking alone does not undo a persistent disable. During recovery, confirm that the replacement firewall filters traffic. The [uninstall notes](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#uninstall) cover restoration of the previous ufw policy.
3. **DMA isolation · T3-5, T5.** [`iommu=pt`](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L2616-L2622) requests default DMA bypass. Devices using identity domains lose the isolation that translated mappings provide. Do not infer the same domain for every NVMe, NIC or externally connected device. [Linux 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/iommu/iommu.c#L1898-L1936) requires a translated DMA domain for groups containing a PCI device marked untrusted and can reject a conflicting driver request. On Linux 7.4 an integrated GPU in an identity domain also [gets PerfOpt](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/amd/iommu.c#L2990-L3010) if the IOMMU supports it. Its accesses to system memory then bypass the IOMMU. That kernel [chooses an identity domain for the GPU of an APU](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/amd/iommu.c#L3208-L3262) even without `iommu=pt` and has no switch for PerfOpt. A [community guide](https://github.com/hogeheer499-commits/strix-halo-guide/blob/8555085a88cbab70f088761ee436c03f1d76d86f/STRIX_HALO_LOCAL_LLM_SETUP.md#L105) quotes a Phoronix test with a gain of 2 to 4% in language models on this chip. The switch it names, `amdgpu.iommu_perfopt`, was dropped in 7.4-rc2. No game measurement was found.
4. **NPU evidence boundary · T5.** The pair keeps `BLACKLIST_AMDXDNA=false` and refuses an IOMMU-off option beside it (§8g). The NPU driver loaded in the earlier host report. Linux 7.3.10 [stops the driver if the NPU has no IOMMU group](https://github.com/gregkh/linux/blob/v7.3.10/drivers/accel/amdxdna/aie2_pci.c#L494-L497). [Opening a client](https://github.com/gregkh/linux/blob/v7.3.10/drivers/accel/amdxdna/amdxdna_pci_drv.c#L77-L141) needs shared virtual addressing and a valid process address space ID (PASID), unless the `force_iova` option or a debugfs carveout is in use. Verify driver binding and device node with §7c, and an actual workload separately.
5. **DNS trust · T0-8, T5.** The owner reported plaintext DNS between host and router, with DoT to AdGuard and DNSSEC validation beyond the host. That leaves the LAN exchange and router trust boundary exposed. The pair does not touch upstream DNS (T5). In [foreign mode](https://man.archlinux.org/man/systemd-resolved.8.en) another component manages `resolv.conf`.
6. **Reachability and discovery · T2-8, T4-7.** IPv4 echo requests are explicitly allowed without an interface or subnet restriction. The profile has no explicit ICMP rate limit. The ICMPv6 set covers neighbor discovery, multicast query, error traffic and inbound ping on IPv6-enabled boots. All its types appear in [RFC 4890](https://www.rfc-editor.org/rfc/rfc4890) section 4.4.1, which lists more, such as multicast listener reports. The normal entry requests `ipv6.disable=1`. Avahi's service and socket are masked. The managed resolved drop-in disables mDNS and LLMNR. V2774 checks both live (§9b).

<a id="sec-6b"></a>

### 6b. Local execution, telemetry and privacy

7. **CPU mitigations · G-4.** The pair does not ship `mitigations=off`. That option would [disable optional CPU protections](https://docs.kernel.org/admin-guide/kernel-parameters.html) system-wide on a supported kernel, with implications for browsers and untrusted native and Wine workloads. [`split_lock_detect=off`](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L7260-L7297) is a separate owner choice. On hardware supporting split-lock or bus-lock detection, a problematic workload can disrupt other work without the normal detection response.
8. **Energy counter · T0-4, T2-3.** [PLATYPUS](https://platypusattack.com/) established a power side-channel risk on Intel. That research supports restricting access but does not prove the same result on this APU.
9. **Wi-Fi Direct and connectivity probes · T0-8.** The [NetworkManager](https://man.archlinux.org/man/NetworkManager.conf.5.en) device section sets `managed=0` for Wi-Fi Direct (P2P) devices. Connectivity checking is off. That avoids a periodic request to a test server but loses the captive-portal and route-quality signal. V checks one derived P2P device (V2708) and the connected adapter's power save (V2695, §9b).
10. **Bluetooth profiles · T1, T5.** Leaving out the HFP and HSP [WirePlumber roles](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/bluetooth.html) (T5) also removes the classic headset microphone path. V3014 checks connected cards (§9b).
11. **Session access · T5.** Five sleep targets are masked and eight logind key actions are set to ignore. Confirm screen-lock policy independently on an always-on desktop.

<a id="sec-6c"></a>

### 6c. Availability and data integrity

12. **Boot selection and recovery · T4-1, T4-3, T4-9–11.** A hand-written boot entry can disappear during regeneration. A loader menu timeout of zero can hide the choice. Drop-ins or preset configuration can change the result even when the managed file matches. The recovery copies cover neither boot entries nor images (T4-3). A failed single-file attempt can skip the rebuild and the boot checks entirely (§8g).
13. **Filesystem writes · T3-3.** The fstab edit (§8c) raises the [journal transaction age](https://docs.kernel.org/admin-guide/ext4.html) from five to ten seconds where the default applied. Delayed allocation can expose older unsynced data to sudden power loss. [Lazytime](https://man.archlinux.org/man/mount.8.en) can defer timestamp-only updates until another writeback condition or about 24 h. `fsck.repair=yes` accepts every repair prompt (T3-3).
14. **Overwrites · T1-4, T4-11.** The 14 managed files outside the boot set, all three user files among them, are replaced without a copy (§8g). An earlier `.ry.orig` defect in 7.109.0–7.135.0 shows why an implemented guard still needs a recovery test. An INFO or OK inventory cannot certify that the contents predate the first deploy.
15. **Freeze diagnostics · T3-7.** With both lockup detectors off (§4c), a missing lockup report does not clear a CPU hang or establish a GPU firmware fault. The [aggregate watchdog value](https://docs.kernel.org/admin-guide/sysctl/kernel.html) reads the logical OR of the two detector switches. Classify a freeze or reset with the log table in §7d (A5, A6) and keep the A4 firmware reading beside the evidence.

**Supplementary read-only checks [high].** Run alongside §7c. The [IOMMU group attribute](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-kernel-iommu_groups) reports a group's default domain. `identity` indicates bypass. `DMA` and `DMA-FQ` indicate translation with different invalidation behavior. The three watchdog values should read 0 when the policy is effective. Interpret any nonzero [taint mask](https://docs.kernel.org/admin-guide/tainted-kernels.html) independently.

```fish
for group_type in /sys/kernel/iommu_groups/*/type
    printf '%s ' "$group_type"
    cat -- "$group_type"
end
sysctl kernel.watchdog kernel.soft_watchdog kernel.nmi_watchdog kernel.tainted
```

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="host"></a>

## 7. Verify the deployed host

**Scope [high]** · Commands reviewed on `2026-12-25` against the [installer](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish) and [verifier](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish) at `7.312.0`. Run individual blocks in an ordinary **fish 3.6+ desktop session** on the target. Use the post-reboot session for A3. The commands make no profile changes. Authentication can refresh the sudo cache and queries can wake hardware.

- **Evidence [high]** · Record the kernel, package versions, date, script hashes, exit codes and every warning. The expected values below describe the pin or a dated observation. A missing tool, empty glob, unreadable attribute, failed pipeline stage or unavailable service leaves its result **unverified**.
- **Interpretation [high]** · Immediately after a pipeline, `echo $pipestatus` prints the status of each stage. For ordinary [GNU grep](https://man7.org/linux/man-pages/man1/grep.1.html), 0 means a match, 1 means none and 2 means an error. [Fish](https://fishshell.com/docs/3.6/language.html#wildcards-globbing) allows zero matches in `for` and `set`.
- **Privacy** · Review output locally. Redact host names, UUIDs, network identifiers, connection names, paths and addresses before sharing. Do not publish full journals, manager environments, keyfiles or JSONL logs.

<a id="sec-7a"></a>

### 7a. Host, versions and root layout · T0-3, A2, T4-9, T4-10, G-25, G-28

In Steam, note the exact compatibility tool selected for the tested game (G-14), because the block lists only installed tools. From the output record either booster if [pacman](https://man.archlinux.org/man/pacman.8.en) lists it (G-25), the repository order and the two architecture tags (G-28). `x86_64_v4` from a `znver4` repository is the most specific build.

```fish
date --iso-8601=seconds
uname -r
fish --version
pacman --query | grep -Ei '^(linux-cachyos[^ ]*|linux-firmware[^ ]*|amd-ucode|cachyos-settings|systemd|systemd-boot-manager|mkinitcpio|fish|mesa|lib32-mesa|vulkan-radeon|lib32-vulkan-radeon|gamescope|mangohud|lib32-mangohud|[^ ]*proton[^ ]*|wireplumber|pipewire|dmemcg-booster|plasma-foreground-booster) '
echo $pipestatus
pacman-conf --repo-list
env LC_ALL=C pacman --query --info linux-cachyos mesa | grep -E '^(Name|Version|Architecture) '
echo $pipestatus
for steam in "$HOME/.steam/root" "$HOME/.local/share/Steam"
    if test -d "$steam"
        realpath -- "$steam"
        for dir in "$steam/compatibilitytools.d"/* "$steam/steamapps/common"/Proton*
            test -d "$dir"; and string escape -- "$dir"
        end
    end
end
findmnt --mountpoint / --output SOURCE,UUID,FSTYPE,FSROOT,OPTIONS
findmnt --types ext4 --output TARGET,OPTIONS
lsblk --output NAME,TYPE,FSTYPE,MOUNTPOINTS
findmnt --target /boot --output SOURCE,FSTYPE,TARGET,OPTIONS
sudo bootctl --print-esp-path
sudo bootctl --print-boot-path
```

**Expected [high]** · A plain ext4 root, as in T0-3. Check live ext4 options for `noatime,lazytime,commit=10`. Both [bootctl](https://man.archlinux.org/man/bootctl.1.en) paths should resolve to the same ESP at `/boot`, or at the mount point a `/boot` symlink names. [findmnt](https://man.archlinux.org/man/findmnt.8.en) with `--target` can return the parent filesystem. A result of `/` for `/boot` requires investigation. On vfat the `/boot` mount options must leave `/boot/loader` owned by `root:root` and closed to group and other writes (§9b).

**Stop before deployment** on an unexpected root or boot layout. Some single-file targets skip the root-layout check (§8g). See I685–737 for the root and I3448–3458 for the boot layout, and V503–520 and V1328–1344.

<a id="sec-7b"></a>

### 7b. Boot entries, active kernel options and parser diagnostics · T3, T4, G-34

**Local checks [high]** · Inspect the installed manager, drop-ins, active presets and available space. Identify which entry actually booted. Check `HOOKS`, `MODULES` and compression against §8e. Check each intended `pkgbase` against its kernel, initramfs and boot entry. If a preset holds the manager's override markers, read §4a before any regeneration. The recursive inventory shows regular files matched by the manager's deletion pattern (§4a), including backups inside the tree. In the initramfs systemd [writes its own `systemd-fsck-root.service`](https://github.com/systemd/systemd/blob/v262.3/src/shared/generator.c#L346-L352) to check the root, and the installed unit of that name [does not repeat the check](https://man.archlinux.org/man/systemd-fsck@.service.8.en). [systemd-analyze](https://man.archlinux.org/man/systemd-analyze.1.en) shows how long each fsck unit took to start.

```fish
sudo bootctl --no-pager status
sudo bootctl --no-pager list
find /usr/lib/modules -mindepth 2 -maxdepth 2 -type f -name pkgbase -exec grep -H . '{}' +
sudo find -H /boot -maxdepth 1 -type f '(' -name 'vmlinuz-*' -o -name 'initramfs-*.img' ')' -printf '%s %p\n'
sudo find / -maxdepth 1 -name 'initramfs-*-fallback.img' -print
sudo find /etc/mkinitcpio.d -maxdepth 1 -type f -name '*.preset' -exec grep -nHE '^## ATTENTION! (START|END) OF SYSTEMD-BOOT-MANAGER GENERATED OVERRIDE' '{}' +
sudo find -H /boot/loader/entries -type f -name '*.conf' -print
sudo find -H /boot/loader/entries -maxdepth 1 -type f -iname '*.conf' -exec grep -HE '^[[:space:]]*(title|linux|initrd|options)[[:space:]]' '{}' +
df --human-readable /boot
for d in /usr/lib/sdboot-manage.conf.d /etc/sdboot-manage.conf.d /etc/mkinitcpio.conf.d
    if sudo test -d "$d"
        sudo find -H "$d" -maxdepth 1 -name '*.conf' -print
    else
        printf '%s missing or inaccessible\n' "$d"
    end
end
sudo find /etc/mkinitcpio.d -maxdepth 1 -type f -name '*.preset' -exec grep -HE '^[[:space:]]*(export[[:space:]]+)?(PRESETS[+]?|[[:alnum:]_]+_(image|config))=' '{}' +
sudo find /etc -maxdepth 1 -type f -name mkinitcpio.conf -exec grep -E '^(MODULES|HOOKS|COMPRESSION|COMPRESSION_OPTIONS)=' '{}' +
for tool in (command --search sdboot-manage)
    sha512sum -- "$tool"
    grep -nE '/etc/kernel/cmdline|LINUX(_FALLBACK)?_OPTIONS' "$tool"
end
sudo journalctl --boot=0 --no-pager --unit='systemd-fsck*'
systemd-analyze --no-pager blame | grep -i fsck
echo $pipestatus
```

**Check for missing, repeated or conflicting values [high]** · In `7.312.0`, `ry-verify` checks presence, final `root=UUID=` and trailing overrides (`_kp_last`), while tolerating identical repeats (§§9a–b). Use this supplemental screen to inspect exact field totals, duplicate counts and non-`UUID=` root tokens across all 15 kernel options, `rw` and the current root UUID. It scans the running command line first and then regular top-level Linux entries on the expected ESP, including fallbacks. Like V1665, it accepts mixed-case extensions and excludes hidden files and `auto-*`. Repeated `options` lines accumulate. The screen handles [CR, LF and CRLF endings](https://github.com/systemd/systemd/blob/v262.3/src/boot/efi-string.c#L446-L475).

```fish
begin
    set -l uuid (findmnt --first-only --noheadings --output UUID --mountpoint /)
    set -l esp (sudo bootctl --print-esp-path)
    set -l boot (sudo bootctl --print-boot-path)
    set -l target (realpath -- /boot)
    set -l args amd_pstate=active btusb.enable_autosuspend=n fsck.mode=force fsck.repair=yes \
        iommu=pt ipv6.disable=1 mt7925e.disable_aspm=1 nowatchdog nvme_core.default_ps_max_latency_us=0 \
        pcie_aspm.policy=performance processor.max_cstate=1 quiet split_lock_detect=off usbcore.autosuspend=-1 zswap.enabled=0
    set -l scan '
        function key(t) { sub(/=.*/, "", t); gsub(/-/, "_", t); return t }
        BEGIN {
            RS = "[\r\n]+"
            n = split(want, a)
            for (i=1; i<=n; i++) expected[key(a[i])] = a[i]
        }
        function report(   i,k,s) {
            if (!linux_entry) return
            s = file
            gsub(/[[:cntrl:]]/, "?", s)
            print s, "fields=" total
            for (i=1; i<=n; i++) {
                k = key(a[i])
                if (!seen[k]) print "  missing", k
                if (seen[k] > 1) print "  repeated", k, seen[k]
                if (wrong[k]) print "  unexpected value or spelling", k
            }
            if (extra) print "  other fields", extra, review
            if (stop) print "  review arguments after -- separately"
        }
        FNR==1 {
            report()
            file=FILENAME
            linux_entry=(file=="/proc/cmdline")
            delete seen
            delete wrong
            total=extra=stop=0
            review=""
        }
        file!="/proc/cmdline" && $1=="linux" { linux_entry=1; next }
        file!="/proc/cmdline" && $1!="options" { next }
        {
            for (i=(file=="/proc/cmdline" ? 1 : 2); i<=NF; i++) {
                if ($i=="--") stop=1
                if (stop) break
                total++
                k=key($i)
                if (k in expected) {
                    seen[k]++
                    if ($i!=expected[k]) wrong[k]++
                } else {
                    extra++
                    if (k ~ /^(ro|amd_iommu|amd_dynamic_epp|clearcpuid|ttm\.pages_limit|tsc|8250\.nr_uarts|preempt|mitigations|transparent_hugepage)$/)
                        review=review " " k
                }
            }
        }
        END { report() }'
    if string match --quiet --regex '^[a-fA-F0-9]{8}(-[a-fA-F0-9]{4}){3}-[a-fA-F0-9]{12}$' -- "$uuid"
        set -l want (string join ' ' -- rw "root=UUID=$uuid" $args)
        awk -v want="$want" "$scan" /proc/cmdline
        if test -n "$target"; and test "$esp" = "$target"; and test "$boot" = "$target"
            sudo find -H /boot/loader/entries -maxdepth 1 -type f -iname '*.conf' -not -name '.*' -not -iname 'auto-*' -exec awk -v want="$want" "$scan" '{}' +
        else
            echo 'BLS comparison skipped. Check ESP and boot paths.'
        end
    else
        echo 'Comparison skipped. Root UUID unresolved.'
    end
end
```

**Read the results [medium]** · With manager `23-1` through `26-1` expect `32` fields with `15` repeats in each regular entry it writes (`T4-9`). An Easy Anti-Cheat entry has six more fields (§4a). The running line has 33, because systemd-boot [adds `initrd=`](https://github.com/systemd/systemd/blob/v262.3/src/boot/boot.c#L2658-L2683), counted under `other fields`. A second root shows as `repeated root`, a wrong one as `unexpected value or spelling root` and a missing one as `missing root`. If no entry row, skip message or error appears, the directory holds no regular Linux entry. Resolve that before any reboot (T4-3). A duplicate alone cannot establish which value the kernel used. Older fallback entries can differ deliberately. This diagnostic splits on whitespace, which suits this profile's simple options but not the quoted values that the [kernel syntax](https://docs.kernel.org/admin-guide/kernel-parameters.html) allows. Review quoting, aliases, empty or linked entries and nonstandard layouts separately. The block sets no overall pass/fail exit code.

```fish
sudo journalctl --dmesg --boot=0 --no-pager --no-hostname --output=short-monotonic | grep -Ei 'unknown (option|parameter|kernel command line)|malformed early option|invalid (option|parameter)|(invalid|too large) for parameter'
echo $pipestatus
sudo dmesg | grep -Ei 'default domain type|AMD-Vi|amdxdna'
echo $pipestatus
```

**Classifier [high]** · The first grep is for triage of parser complaints. On 6.18 LTS it also prints an `Unknown kernel command line parameters` line that names `split_lock_detect=off`. That kernel [reads the option straight from the command line](https://github.com/gregkh/linux/blob/v6.18.71/arch/x86/kernel/cpu/bus_lock.c#L121-L122), so this is no rejection. §9b gives the rules of the verifier's own scan (V2309–2363), including its privileged `dmesg` fallback. The second grep shows the default IOMMU domain type, `Passthrough` under `iommu=pt`, and the NPU driver's messages (§6a). On 7.4 the `AMD-Vi` features line in it also names [`PerfOpt`](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/amd/init.c#L2395-L2396) if the IOMMU supports that (§6a).

<a id="sec-7c"></a>

### 7c. CPU policies, PCIe, clocksource, module values and XDNA · T0-2, T0-6, T2-7, T3-1, G-4, G-16, G-21, G-23, G-29 to G-31, G-33, G-36, G-37

**Targets [high]** · Compare every readable CPU policy with `amd-pstate-epp`, `powersave` and EPP `performance`. Globally expect status `active`, preferred cores `enabled`, boost `1` and, where exposed, `dynamic_epp` `disabled`. For G-21 and G-23, absence of a visible control closes the test on that kernel. Expect `tsc` as the clocksource (G-30) and 0 from the slice test (G-31). On 7.2 or later the L3 balancing switch should read 1 (G-16). Record any platform-profile name, value and choices for G-29.

```fish
for policy in /sys/devices/system/cpu/cpufreq/policy*
    test -d "$policy"; or continue
    echo "$policy"
    for attr in scaling_driver scaling_governor energy_performance_preference energy_performance_available_preferences scaling_min_freq amd_pstate_floor_freq amd_pstate_floor_count
        if test -r "$policy/$attr"
            printf '  %s ' "$attr"
            cat "$policy/$attr"
        else
            printf '  %s unavailable\n' "$attr"
        end
    end
end
for f in /sys/devices/system/cpu/amd_pstate/{status,prefcore,dynamic_epp} /sys/devices/system/cpu/cpufreq/boost /sys/module/amd_pstate/parameters/epp_boost
    printf '%s ' "$f"
    if test -r "$f"
        cat "$f"
    else
        echo unavailable
    end
end
for f in /sys/devices/system/cpu/cpuidle/current_driver /sys/devices/system/cpu/cpu0/cpuidle/state*/name /sys/block/nvme*n*/queue/scheduler /sys/devices/system/cpu/vulnerabilities/*
    printf '%s ' "$f"
    cat "$f"
end
for f in /sys/class/platform-profile/platform-profile-*/{name,profile,choices} /sys/devices/system/clocksource/clocksource0/{current,available}_clocksource
    printf '%s ' "$f"
    cat "$f"
end
chrt -o -T 500000 true
printf 'slice test exit %s\n' "$status"
printf 'L3 balancing '
sudo cat /sys/kernel/debug/sched/llc_balancing/enabled
sudo lspci -Dvv | awk '/^[[:xdigit:]]+:/ {dev=$0} /LnkCtl:.*ASPM/ {print dev; print}'
echo $pipestatus
```

**Interpretation [high]** · Compare [lspci](https://man.archlinux.org/man/lspci.8.en) `LnkCtl` with T0-2. Expect `[none]` on NVMe namespaces. The C-state cap acts only when the idle driver reads `acpi_idle` (T3-1), and the state names show what it leaves exposed. Keep the vulnerability rows as the baseline for G-4.

```fish
for f in /sys/module/usbcore/parameters/autosuspend /sys/module/nvme_core/parameters/default_ps_max_latency_us \
        /sys/module/zswap/parameters/enabled /sys/module/btusb/parameters/enable_autosuspend \
        /sys/module/mt7925e/parameters/disable_aspm /sys/module/pcie_aspm/parameters/policy \
        /sys/module/ipv6/parameters/disable /sys/module/processor/parameters/max_cstate /proc/sys/kernel/watchdog
    printf '%s ' "$f"
    sudo cat -- "$f"
end
lspci -Dnnk -d 1022:17f0
for d in /sys/class/accel/accel*
    realpath -- "$d/device/driver"
end
for node in /dev/accel/accel* /dev/ntsync
    stat --format='%a %U:%G %n' -- "$node"
end
find /etc/modprobe.d -maxdepth 1 -name '60-ry-*' -print
test -f /etc/modprobe.d/60-ry-modules.conf; and grep -Ec '^[[:space:]]*blacklist[[:space:]]+' /etc/modprobe.d/60-ry-modules.conf
```

**Expected in read order [high]** · `-1`, `0`, `N/0`, `N/0`, `Y/1`, `[performance]` in the policy list, `1`, `1` and `0`. V2420–2445 reads these values. The last line counts blacklist directives and should read 0. On the reported `1022:17f0` NPU, look for `Kernel driver in use: amdxdna` and the matching acceleration device. None of these reads proves a working NPU (§6a).

<a id="sec-7d"></a>

### 7d. Power, sensors, GPU firmware and memory · T0-1, T0-4, A4 to A6, G-1, G-2, G-5, G-24, G-32, G-35, G-39, G-40

**Optional active probe [high]** · Skip all `turbostat` invocations if runtime module activation or a change in the probe's own cgroup is undesirable. In Linux 7.3.10 the [startup path](https://github.com/gregkh/linux/blob/v7.3.10/tools/power/x86/turbostat/turbostat.c#L11692-L11732) attempts to move the probe into the root cgroup and initializes before returning column names. Even `--list` can reach the [MSR module check](https://github.com/gregkh/linux/blob/v7.3.10/tools/power/x86/turbostat/turbostat.c#L6984-L6994).

**Idle [medium]** · Allow the desktop to settle. The 7.158.0 comparison samples are in T0-1. Inspect the supported [turbostat](https://man.archlinux.org/man/turbostat.8.en) columns first. [AMDGPU](https://docs.kernel.org/gpu/amdgpu/thermal.html) reports `power1_average` in microwatts for the SoC, **including the CPU on APUs**. Adding this to package power double-counts overlapping measurements.

```fish
sudo turbostat --list
sudo turbostat --quiet --Summary --interval 5 --num_iterations 12
```

```fish
for d in /sys/class/hwmon/hwmon*
    printf '%s ' "$d"
    cat "$d/name"
    for f in "$d"/temp*_label "$d"/power1_average
        test -r "$f"; or continue
        printf '  %s ' "$f"
        cat "$f"
    end
end
for f in /sys/class/powercap/*/energy_uj
    stat --format='%a %U:%G %n' -- "$f"
end
command --query sensors; and sensors
```

**Under load [medium]** · Use this separate ten-minute G-1 window during a repeatable scene. Keep sensor permissions unchanged.

```fish
sudo turbostat --quiet --Summary --interval 10 --num_iterations 60
```

**Firmware and GPU [high]** · For A4, pair kernel and package versions with both live [MES firmware values](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.c#L800-L801) from the same boot. If the attributes are absent, leave A4 open or use the optional [debugfs](https://docs.kernel.org/gpu/amdgpu/debugfs.html) check.

```fish
uname -r
pacman --query linux-firmware linux-firmware-amdgpu
for card in /sys/class/drm/card*
    string match --quiet --regex '/card[0-9]+$' -- "$card"; or continue
    set -l dev "$card/device"
    test -L "$dev/driver"; or continue
    string match --quiet -- '*/amdgpu' (realpath "$dev/driver"); or continue
    echo "$card" (realpath "$dev")
    for item in fw_version/mes_fw_version fw_version/mes_kiq_fw_version power_dpm_force_performance_level \
            mem_info_vram_total mem_info_vram_used mem_info_gtt_total mem_info_gtt_used pp_power_profile_mode pp_dpm_sclk
        printf '  %s ' "$item"
        if test -r "$dev/$item"
            cat "$dev/$item"
        else
            echo unavailable
        end
    end
end
for f in /sys/module/ttm/parameters/pages_limit /sys/module/amdgpu/parameters/async_gfx_ring
    printf '%s ' "$f"
    sudo cat -- "$f"
end
```

**Optional privileged checks [medium]** · Use only an already mounted debugfs. Read the [graphics ring setting](https://docs.kernel.org/gpu/amdgpu/module-parameters.html), ring file names, driver messages and device identity together for A5 and G-24. A [ring named `gfx_0.1.0`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_ring.c#L773-L789), as the file `amdgpu_ring_gfx_0.1.0` or in the journal, means pipe 1 is active. Expect it only on the kernels that A5 lists as affected. Read firmware metadata only, never binary ring contents. Compare the second value on each line, the hexadecimal [firmware version](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_kms.c#L1993-L2007), with the A4 readings.

```fish
if findmnt --mountpoint /sys/kernel/debug --types debugfs
    sudo find /sys/kernel/debug/dri -maxdepth 2 -type f -name 'amdgpu_ring_gfx_*' -print
    sudo find /sys/kernel/debug/dri -maxdepth 2 -type f -name amdgpu_firmware_info -exec grep -HE 'MES(_KIQ)? feature version' '{}' +
end
sudo journalctl --dmesg --boot=0 --no-pager | grep -Ei 'CP RS64|Trusted Memory Zone|page fault|ring (gfx_0\.|vpe )|MES failed to respond|MODE2 reset|device wedged|system reset reason'
echo $pipestatus
sudo journalctl --no-pager --output=short-iso --grep='system reset reason' _TRANSPORT=kernel
```

**After a freeze, reset or black screen [high for the log strings]** · Repeat the `--dmesg` line above with `--boot=-1` for the boot that failed. A healthy boot also prints lines here, such as the previous reset reason and one `ring … uses VM inv eng` line for each graphics and video processing (VPE) ring. The last command above lists the reset reason of every recorded boot. CachyOS [limits the journal to `SystemMaxUse=50M`](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/systemd/journald.conf.d/00-journal-size.conf), so an empty result does not rule out an older reset. Classify the failure before changing anything.

| Log | Likely family | Next step |
|---|---|---|
| [`ring gfx_0.x.0 timeout`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_job.c#L122-L151), [`MES failed to respond to msg=RESET`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c#L269-L277), [`MODE2 reset`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/soc21.c#L434-L436), on 7.3.0–7.3.10 or a 7.4 release candidate | A5, the second graphics pipe | Change the kernel (A5). Leave Mesa and the profile alone. |
| The same lines on another kernel | Not the second pipe. Reported on [6.18.4](https://gitlab.freedesktop.org/drm/amd/-/work_items/4867) and [7.1.3 with MES `0x88`](https://gitlab.freedesktop.org/drm/amd/-/work_items/5481) | Compare the live firmware with A4 first. |
| `ring gfx_0.0.0 timeout`, then `Ring gfx_0.0.0 reset succeeded` or [`device wedged, but no recovery needed`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/drm_drv.c#L599-L600) ([`but recovered through reset`](https://github.com/gregkh/linux/blob/v6.18.71/drivers/gpu/drm/drm_drv.c#L596-L597) on 6.18), without `MES failed` | An open RADV hang (§3c) | Record the title and Mesa version. Test its named workaround for that title only. |
| `ring vpe timeout` during video playback or capture | [drm/amd #6299](https://gitlab.freedesktop.org/drm/amd/-/work_items/6299), hardware video scaling under GPU load | Try that application without hardware video processing. |
| Nothing before the reset, then `system reset reason [0x08000800]` on the next boot | A6 if the screen had just blanked. Otherwise a general [data-fabric error](https://github.com/gregkh/linux/blob/v7.3.10/arch/x86/kernel/cpu/amd.c#L1353-L1398) | Follow A6 and record what preceded the reset. |
| A GPU page fault before the timeout | None of these | Keep the full kernel log and search [drm/amd](https://gitlab.freedesktop.org/drm/amd/-/work_items) before testing anything. |

For G-2, compare [VRAM and GTT byte counters](https://docs.kernel.org/gpu/amdgpu/driver-misc.html) before and during the scene. Shared memory and mapping limits make a sum of their totals unsuitable as a physical capacity figure. For G-5, `power_dpm_force_performance_level` should read `high`.

<a id="sec-7e"></a>

### 7e. Memory pressure and networking · T0-5, T0-8, T2-5, G-3, G-8

**Before and after the same interval [high]** · Repeat the first block around the workload. Compare counter deltas within one boot. For [`softnet_stat`](https://github.com/gregkh/linux/blob/v7.3.10/net/core/net-procfs.c#L123-L157), columns 2 and 3 are hexadecimal drops and time-squeeze counters. Compare per row with an unchanged online CPU set. Swap counters are system-wide and cumulative. `node_unreclaimable` prints one line per zone that holds memory. G-3 explains a 1. A `Marked … for killing` line names the group that systemd-oomd chose to end.

```fish
date --iso-8601=seconds
cat /sys/devices/system/cpu/online
awk '{print "row", NR, "cpu_hex", $13, "drop", $2, "time_squeeze", $3}' /proc/net/softnet_stat
grep -E '^(pswpin|pswpout) ' /proc/vmstat
grep node_unreclaimable /proc/zoneinfo
cat /proc/pressure/memory
swapon --show
zramctl
printf 'systemd-oomd '
systemctl is-active systemd-oomd.service
sudo journalctl --unit=systemd-oomd.service --boot=0 --no-pager | grep -E 'Marked .+ for killing'
echo $pipestatus
```

**Live policy [high]** · Compare the nine managed keys against file 13 in §8e. Read `vm.swappiness`, `vm.page-cluster` and the netdev budget separately. Record any [swappiness](https://docs.kernel.org/admin-guide/sysctl/vm.html) differences between the merged sysctl configuration, udev rules and live value.

```fish
sysctl kernel.nmi_watchdog net.core.default_qdisc net.ipv4.tcp_congestion_control \
    net.ipv4.tcp_notsent_lowat net.ipv4.tcp_slow_start_after_idle vm.compaction_proactiveness \
    vm.max_map_count vm.watermark_boost_factor vm.watermark_scale_factor
sysctl net.core.netdev_budget net.core.netdev_budget_usecs
systemd-analyze --no-pager cat-config sysctl.d | grep -nE 'nmi_watchdog|page-cluster|swappiness|watermark'
echo $pipestatus
for d in /usr/lib/udev/rules.d /run/udev/rules.d /etc/udev/rules.d
    test -d "$d"; and find "$d" -maxdepth 1 -type f -name '*.rules' -exec grep -H 'swappiness' '{}' +
end
sysctl vm.swappiness vm.page-cluster
```

**Network [high]** · Recheck the historic Wi-Fi default route and both Ethernet links before assigning any wireless effect. Use [nmcli](https://man.archlinux.org/man/nmcli.1.en) on connected adapters and [resolvectl](https://man.archlinux.org/man/resolvectl.1.en) for active resolver settings.

```fish
ip -brief link show
ip -4 route show default
if systemctl is-active --quiet NetworkManager.service
    env LC_ALL=C nmcli --terse --fields TYPE,STATE,DEVICE device status
    for iface in (env LC_ALL=C nmcli --terse --fields TYPE,STATE,DEVICE device status | string match --regex --groups-only '^wifi:connected:(.+)$')
        printf '%s ' "$iface"
        iw dev "$iface" get power_save
        printf 'links '
        iw dev "$iface" link | grep -cE '^[[:space:]]*Link [0-9]+ BSSID'
    end
end
sudo journalctl --dmesg --boot=0 --no-pager | grep -F 'WM Firmware Version'
echo $pipestatus
iw reg get | grep -Ei '^(global|phy#)|country'
if systemctl is-active --quiet systemd-resolved.service
    resolvectl --no-pager status
end
realpath -- /etc/resolv.conf
test -f /etc/resolv.conf; and grep -E '^[[:space:]]*nameserver[[:space:]]' /etc/resolv.conf
if test -f /etc/NetworkManager/conf.d/99-cachyos-nm.conf
    grep -E '^\[|^(wifi\.backend|wifi\.powersave|autoconnect-retries-default|match-device|managed|enabled)=' /etc/NetworkManager/conf.d/99-cachyos-nm.conf
end
printf 'link timeouts '
sudo journalctl --boot=0 --unit=NetworkManager.service --no-pager | grep -ic 'link timed out'
echo $pipestatus
sudo find -H /etc/NetworkManager/system-connections -maxdepth 1 -type f -printf '%m %u:%g\n' | sort | uniq --count
echo $pipestatus
```

**Expected [high]** · Check `wpa_supplicant`, `wifi.powersave=2` with power save off on the connected adapter, an unmanaged Wi-Fi P2P device where listed, connectivity checking off, retries default 0 and `country US` on `phy#0 (self-managed)` (used by `mt7925e` from Linux `7.3` on, and checked directly by `ry-verify` `7.312.0` at `V2992–3013`) as well as `global`. The link count is 0 on an ordinary connection, 1 on a Wi-Fi 7 connection with one link and 2 or more with multi-link. Compare it and the firmware build time with G-8. `link timeouts` counts NetworkManager's `link timed out` warnings in this boot, which do not show a cause. NetworkManager keyfiles should show `600 root:root`.

<a id="sec-7f"></a>

### 7f. Firewall, units and recovery · T0-7, T2-8, T4

**Privileged inspection [high]** · [nft --check](https://man.archlinux.org/man/nft.8.en) validates a ruleset without applying it. Retain `--check` because the generated file contains `flush ruleset`. Inspect all live base chains, then the managed table. Keep the full ruleset private. Expect input/forward drop and output accept. Check invalid-drop, established/related accept, loopback, IPv4 ICMP and ICMPv6 in that order. A separate IPv4 echo-request accept matters even when the ICMPv6 line mentions the same type.

```fish
sudo nft list ruleset
sudo nft list table inet filter
if sudo test -f /etc/nftables.conf; and sudo test '!' -L /etc/nftables.conf
    sudo nft --check --file /etc/nftables.conf
    printf 'nft validation exit %s\n' "$status"
end
systemctl --no-pager show --property=Id,LoadState,UnitFileState,ActiveState \
    ananicy-cpp.service power-profiles-daemon.service NetworkManager-wait-online.service \
    avahi-daemon.service avahi-daemon.socket ufw.service sleep.target suspend.target \
    hibernate.target hybrid-sleep.target suspend-then-hibernate.target \
    fstrim.timer NetworkManager.service cpupower.service nftables.service bluetooth.service
systemctl --no-pager list-unit-files --state=masked,masked-runtime --no-legend --plain
systemctl --user --no-pager --failed --plain --no-legend
```

The first 11 named units should be inactive and, when installed, persistently masked. Missing inactive units are informational. The final five are enable targets. Check service-specific exceptions in §9b, especially nftables oneshot behavior and a missing Bluetooth controller. The total count of system masks may exceed 11.

```fish
if test -d "$HOME/ry-install/backups"
    find "$HOME/ry-install/backups" -maxdepth 1 -name '*.ry.*' -printf '%y %m %u:%g %s %f\n'
else
    echo 'Backup directory absent or inaccessible'
end
if test -e "$HOME/ry-install/pending-apply"
    stat --format='%F %a %s %y %n' -- "$HOME/ry-install/pending-apply"
end
sudo find -H /etc /boot -maxdepth 5 '(' -name '*.ry.orig' -o -name '*.ry.bak' -o -name '*.ry.absent' ')' -print
for d in "$HOME/.config/environment.d" "$HOME/.config/MangoHud" "$HOME/.config/wireplumber/wireplumber.conf.d"
    test -d "$d"; and find "$d" -maxdepth 1 -name '*.ry.*' -print
end
```

**Recovery [high]** · Check the four boot files and fstab individually. `.ry.bak` is the latest copy and `.ry.orig` the first one kept, which can be ry-install's own output (T4-11). §8g explains absence markers and empty copies, links and directories at these names. `pending-apply` lists applies still due across the 11 reloadable targets in the boot that wrote it, so a file dated before the last boot means nothing is due (§8f).

**Read the write outcome [high]** · In a local installer log look for `INSTALL_FILE_WRITE_FAIL`, `POSTWRITE_VERIFY_FAIL`, `POSTWRITE_VERIFY_SKIP` and the related `POSTWRITE_RESTORE_` records. T4-3 has the stop rule and §8g the exit codes.

<a id="sec-7g"></a>

### 7g. Session and graphics · T1, G-6, G-7, G-9, G-10, G-38, G-40

**Desktop user only [high]** · Compare the managed files with §8e. Inspect only selected keys from [systemctl show-environment](https://man.archlinux.org/man/systemctl.1.en). A launched game may have inherited older values or per-game overrides.

```fish
begin
    set -l keys '^(DXVK_LOG_LEVEL|GSK_RENDERER|MANGOHUD|MANGOHUD_DLSYM|MESA_SHADER_CACHE_MAX_SIZE|POWERDEVIL_NO_DDCUTIL|PROTON_LOCAL_SHADER_CACHE|RADV_PERFTEST|SDL_GAMECONTROLLER_IGNORE_DEVICES|VKD3D_DEBUG|VKD3D_SHADER_DEBUG|WINEDEBUG|MESA_VK_WSI_PRESENT_MODE|[A-Z0-9_]*FSR4[A-Z0-9_]*)='
    set -l envfile "$HOME/.config/environment.d/10-environment.conf"
    set -l hud "$HOME/.config/MangoHud/MangoHud.conf"
    set -l wp "$HOME/.config/wireplumber/wireplumber.conf.d/51-ry-bluez-roles.conf"
    if test -f "$envfile"; and not test -L "$envfile"
        grep -Ec '^[A-Z][A-Z0-9_]*=' "$envfile"
        grep -E "$keys" "$envfile"
    end
    systemctl --user show-environment | grep -E "$keys"
    echo $pipestatus
    if test -f "$hud"; and not test -L "$hud"
        grep -Ec '^[a-z]' "$hud"
        grep -E '^(cpu_stats|cpu_temp|text_outline|no_small_font|alpha|output_folder|log_duration|log_interval|toggle_logging)(=|$)' "$hud"
    end
    test -f "$wp"; and not test -L "$wp"; and grep -F 'bluez5.roles' "$wp"
end
test -f /etc/udev/rules.d/99-ry-perf.rules; and grep -F 'LIBINPUT_IGNORE_DEVICE' /etc/udev/rules.d/99-ry-perf.rules
systemctl --user --no-pager is-active wireplumber.service pipewire-pulse.service pulseaudio.service
systemctl --no-pager show --property=ExecStart,DropInPaths bluetooth.service
```

- **Profile [high]** · Expect 12 assignments that match file 16 in §8e. No forced presentation mode or FSR 4 variable ships here.
- **HUD [high]** · Expect 21 active directives that match file 17 in §8e.
- **Input and audio [high]** · Check the Xbox libinput rule and four A2DP/BAP roles. With a connected card and a running audio server, read ry-verify's rows under `Bluetooth audio roles` (§9b). Avoid a bare `pactl` probe on an idle session because it can start services or create a cookie. BlueZ 5.88 accepts [startup overrides](https://github.com/bluez/bluez/blob/5.88/src/main.c#L1622-L1632) and gates BAP twice, as an [experimental profile](https://github.com/bluez/bluez/blob/5.88/src/profile.c#L838-L842) and through the kernel's [ISO socket](https://github.com/bluez/bluez/blob/5.88/profiles/audio/bap.c#L4100-L4103). Check the daemon configuration and actual card. V3022–3024 honors only exported, nonempty `PULSE_SERVER` and `PULSE_COOKIE`.
- **Driver libraries [high]** · A package check passes even if the driver cannot load. CachyOS drivers built before 2026-12-20 need `libdisplay-info.so.3`, which [version 0.4.0 replaced](https://discuss.cachyos.org/t/40481). The `ldd` line should print nothing. A hit names the affected driver file.
- **Optional graphics probe [medium]** · Initializing the Vulkan loader may load layers, wake the GPU or create cache state. Run outside idle measurements. Check for RADV on the 8060S.

```fish
ldd /usr/lib/libvulkan_radeon.so /usr/lib32/libvulkan_radeon.so | awk '/^\// {file=$0} /not found/ {print file, $0}'
if command --query vulkaninfo
    vulkaninfo --summary | grep -E 'deviceName|driverName|driverInfo'
    echo $pipestatus
else
    echo 'Vulkan device enumeration unavailable'
end
```

<a id="sec-7h"></a>

### 7h. Version-locked verification · A3

**Assumption [high]** · The two trusted checkouts follow the projects' Quick Start paths under `~/src`. The block stops before either script runs if a source is missing, linked or fails its SHA-256 check. It runs only `--version` on the installer. Never source or pipe either script. [fish --no-config](https://fishshell.com/docs/3.6/cmds/fish.html) skips startup files. Run this block in a normal desktop fish session so its checks of the pair's reserved names and the `regex-easyesc` flag see your usual variables. The scripts need no executable bit with this invocation.

**Side effects [high]** · `sudo --validate` may prompt. Both verifier modes normally write a JSONL log (§8g) and can create or secure the log tree. Only `--verify` prints normal results, on stderr. A comparison against an older deployment measures differences from the new pin. It cannot serve as the new deployment's baseline.

```fish
begin
    set -l installer "$HOME/src/ry-install/ry-install.fish"
    set -l verifier "$HOME/src/ry-verify/ry-verify.fish"
    set -l ih d469d26f23fb3ffce50f728fc436a5e5ec4b854cb2c6f08749e33a5edc5d8e0a
    set -l vh 76de80414cbd40ba6506913873e31fb9b66dd21c2d153b8ac2a8201d0f9c8605
    if test (id -u) -eq 0; or set -q RY_INSTALL_SKIP_HARDWARE_CHECK
        echo 'Skipped. Use a normal desktop user with no hardware bypass.'
    else if not status test-feature regex-easyesc
        echo 'Skipped. This session has regex-easyesc disabled.'
    else if set --universal --names | string match --quiet --regex '^_(?:(?:RY|PROG|KCONFIG)_[A-Z0-9_]*|flag_[A-Za-z0-9_]+|CLEANUP_DONE|FOOTER_WRITTEN|INTENDED_EXIT_CODE|TRACKED_TMPFILES|SYS_TMP_DIRS|USR_TMP_DIRS|ROOT_UUID|MY_UID|ORIG_ARGV)$'
        echo 'Skipped. An internal universal variable name conflicts with the pair.'
    else if not test -f "$installer"; or test -L "$installer"; or not test -f "$verifier"; or test -L "$verifier"
        echo 'Skipped. Expected both regular files under ~/src.'
    else if printf '%s  %s\n' "$ih" "$installer" "$vh" "$verifier" | sha256sum --check --strict -
        if command fish --no-config "$installer" --version; and command fish --no-config "$verifier" --version; and sudo --validate
            command fish --no-config "$verifier" --verify
            set -l verify_rc $status
            printf 'verify exit %s\n' "$verify_rc"
            if contains -- "$verify_rc" 0 1
                command fish --no-config "$verifier" --check
                printf 'check exit %s\n' "$status"
            end
        end
    else
        echo 'Skipped. The pair does not match the audited bytes.'
    end
end
```

**Read the exit codes [high]** · Expect `v7.312.0` twice (`I91`, `V85`), although only the SHA-256 digests prove which files ran. §8g explains the two exit codes. After a 3 from `--verify` the block skips the silent check.

**A3 evidence [high]** · Record both commit IDs, the JSONL logs, both section summaries, the Combined line including any startup warnings, the 18 managed comparisons, generation failures, skipped probes, both exit codes and the tested deployment version. [Verifier usage and exits](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.md#usage), `V2272–2291`, `V3170–3192` and `V3272–3353` define the two modes. To generate a correlated post-boot PDF audit once `cachyos-bugreport.log` (`--bugreport`) and the newest `ry-verify --verify` log `~/ry-install/logs/.../verify-*.jsonl` (`--verify`; `--check` logs are rejected, `--install` is optional) exist, run [`gtr9-postboot-log-analysis` `7.42.0`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.md) (`build_report.py`, SHA-256 `6d82b785205fdbc03204cd033ada7d0d2ef3d023187dbe92f507eabeeef91198`) locally and redact private identifiers before sharing.

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="reference"></a>

## 8. Reference data

[high] The values below came from the [installer](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L627-L682) and [verifier](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish#L427-L481) at `7.312.0`. §10 covers the fixture, the comparison and the measurement limits.

<a id="sec-8a"></a>

### 8a. Array sizes and validation

The two `_ir_validate_counts` functions assert these lengths (I750–778, V529–553). A dash indicates no corresponding assertion. All 22 installer and 18 verifier assertions held across `7.310.0`, `7.311.0` and `7.312.0`.

| Array | Installer | Verifier | Purpose |
|---|---:|---:|---|
| `KERNEL_PARAMS` | 15 | 15 | Entries in each option source |
| `MKINITCPIO_HOOKS` | 11 | 11 | Initramfs hooks |
| `MKINITCPIO_MODULES` | 1 | 1 | Early kernel modules |
| `LOGIND_IGNORE_KEYS` | 8 | 8 | Power and long-press handlers |
| `WP_BLUEZ_ROLES` | 4 | 4 | Bluetooth audio roles |
| `ENV_VARS` | 12 | 12 | User environment assignments |
| `SYSCTL_VALUES` | 9 | 9 | Runtime sysctl keys |
| `PKGS_ADD` | 18 | 18 | Explicit package targets |
| `PKGS_DEL` | 9 | 9 | Removal candidates |
| `MASK` | 11 | 11 | Units to mask |
| `EXPECTED_VULKAN_PKGS` | 2 | 2 | Vulkan driver names |
| `EXPECTED_SERVICES` | 5 | 5 | Enable targets |
| `_RY_PKG_MANAGED_SERVICES` | 1 | — | Units left as is when already enabled |
| `_RY_POST_HOOKS` | 18 | — | Ordered target and handler map |
| `_RY_ARGPARSE_SPEC` | 3 | 5 | CLI grammar |
| `_RY_BOOT_CRITICAL_DSTS` | 4 | 4 | Boot files subject to readback |
| `_RY_PHASE_NAMES` | 6 | — | Full installer phases |
| `_RY_BACKUP_TARGETS` | 4 | 4 | Four files plus fstab handled separately |
| `_RY_TMPDIR_GLOBS` | 4 | — | Process-specific cleanup patterns |
| `SYSTEM_DESTINATIONS` | 15 | 15 | Non-user managed files |
| `USER_DESTINATIONS` | 3 | 3 | Per-user managed files |
| `MKINITCPIO_COMPRESSION_OPTIONS` | 1 | 1 | zstd options |

Boot files are the first four system destinations. The installer's 18 single-file hook rows follow destination order and use 17 distinct tags, because rows 1 and 3 share `loader` (I4042–4047).

| Scope | Members |
|---|---|
| `ry-install` · `_RY_ARGPARSE_SPEC` (`I21`) | `h/help v/version install-file=+` |
| `ry-verify` · `_RY_ARGPARSE_SPEC` (`V18`) | `--exclusive=verify,check h/help v/version verify check` |
| Both scripts · `_RY_EPP_LEVELS` | `default performance balance_performance balance_power power` |
| Both scripts · `_RY_DPM_LEVELS` | `auto low high manual profile_standard profile_min_sclk profile_min_mclk profile_peak perf_determinism` |
| Both scripts · `_RY_BLUEZ_ROLES` | `hsp_hs hsp_ag hfp_hf hfp_ag a2dp_sink a2dp_source bap_sink bap_source bap_bcast_sink bap_bcast_source asha_sink` |

The last three lists define accepted names. For the DPM level, amdgpu's write parser also takes [`profile_exit`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/pm/amdgpu_pm.c#L393-L425), which only leaves a `profile_*` level. Both scripts exclude it on purpose. At startup they exit `3` on a control character in `ENV_VARS` or `SYSCTL_VALUES`, on an `ENV_VARS` value that is empty or holds a quote, backslash, `$`, leading/trailing blank, invalid UTF-8, Unicode noncharacter or private-use character (`I813–835`, `V588–610`), and under `fish` 3 on an invalid `HOME` path. The message names the entry. A well-formed wrong value still passes.

<a id="sec-8b"></a>

### 8b. Performance settings and the fifteen review sites

| Global | Value in both scripts unless marked | Host read or limit |
|---|---|---|
| `CPUPOWER_GOVERNOR` | `powersave` | §7c |
| `EPP_PREFERENCE` | `performance` | §7c |
| `GPU_DPM_LEVEL` | `high` | §7d |
| `EXPECTED_SCALING_DRIVER` | `ry-verify` only (`V461`) · `amd-pstate-epp` | A verifier expectation. It holds only for `amd_pstate=active` and must read `amd-pstate` under [`passive` or `guided`](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L210). |
| `BLACKLIST_AMDXDNA` | `false` | No blacklist directive is generated. |

If a future proposal changes the first three settings, review **all 15 sites**.

| Sites | Source | Required review |
|---|---|---|
| 1–2 | I654 and V454 | Governor and the explanation of the CPPC floor |
| 3–4 | I658 and V458 | DPM and the claim about clock behavior |
| 5–6 | I660 and V460 | EPP, accepted values and kernel caveats |
| 7–8 | [Installer README L95–97](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L134-L136) | cpupower and udev summaries |
| 9–11 | [Installer README L190–196](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L245-L251) | Three service-key rows |
| 12 | [Installer README L245–254](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L245-L254) and `README.pdf` §9 | Governor and EPP explanation |
| 13 | [Installer README L316](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#L316) | `game-performance` note |
| 14–15 | Both companion changelogs | New release entry for each repository |

Regenerate the cpupower and udev files, and the installer's `README.pdf`, which repeats sites 7–13. Then inspect `_verify_static_system`, `_vss_udev`, `_vrk_cpu_state` and `_vrk_gpu_state`.

**Size controls [high]** · With DPM `profile_peak` file 14 would be `867 B`, not `851 B`; with a `performance` governor file 12 would be `126 B`, not `124 B`; and in `7.312.0` with `BLACKLIST_AMDXDNA=true` file 15 (`60-ry-modules.conf`) is `166 B` (`173 B` in `7.311.0`), not `167 B`. None changes an array length.

<a id="sec-8c"></a>

### 8c. Configured values and ownership

The exact spellings and order of all emitted settings appear in §8e.

| Control | Exact inputs and interpretation |
|---|---|
| CPU and disk gates | `EXPECTED_CPU_MATCH` = `Ryzen AI Max`. The installer's critical / warning thresholds are 200 / 500 MiB for boot and 2 / 5 GiB for root. |
| Initramfs | I1689–1711 checks eight ordered hook pairs plus leading base, no duplicates and trailing fsck when present. It emits an error **count**. |
| Runtime policy | Both scripts use `RESOLVED_MDNS`, `RESOLVED_LLMNR`, `NM_DISPATCHER_LOGLEVELMAX`, `COUNTRY`, `LOGIND_IGNORE_KEYS`, `NM_WIFI_BACKEND`, `NM_WIFI_POWERSAVE`, `NM_LOG_LEVEL`, `CPUPOWER_GOVERNOR`, `BT_AUTO_ENABLE`, `BT_FAST_CONNECTABLE`, `BT_RECONNECT_ATTEMPTS`, `WP_BLUEZ_ROLES`, `GPU_DPM_LEVEL`, `EPP_PREFERENCE` and `BLACKLIST_AMDXDNA`. |
| Network | `COUNTRY=US` is a profile assumption. Confirm the actual jurisdiction. |
| Input | The libinput rule matches the device name. The SDL value lists three vendor/product pairs. A direct reader, Steam Input or a launcher can bypass these mechanisms. |
| Sysctl | Nine `key=value` members (§8e) render with spaces around the equals sign. |
| Filesystem | A separate edit writes `noatime,lazytime,commit=10` to every well-formed ext4 row of `/etc/fstab` (I2783–2948). §6c gives the consequences. No fstab is generated among the 18 bodies. |

**Package and unit sets [high]** · Entries are in source order.

- **`PKGS_ADD`** (18) · `nvme-cli`, `cachyos-gaming-meta`, `cachyos-gaming-applications`, `cachyos-benchmarker`, `lib32-mesa`, `mkinitcpio-firmware`, `fd`, `sd`, `dust`, `procs`, `bottom`, `htop`, `lm_sensors`, `rtkit`, `realtime-privileges`, `pipewire-jack`, `nftables`, `pacman-contrib`
- **`EXPECTED_VULKAN_PKGS`** (2) · `vulkan-radeon`, `lib32-vulkan-radeon`
- **`PKGS_DEL`** (9) · `plymouth`, `cachyos-plymouth-bootanimation`, `cachyos-plymouth-theme`, `breeze-plymouth`, `plymouth-kcm`, `micro`, `cachyos-micro-settings`, `cachy-update`, `kdeconnect`
- **`MASK`** (11) · `ananicy-cpp.service`, `power-profiles-daemon.service`, `NetworkManager-wait-online.service`, `avahi-daemon.service`, `avahi-daemon.socket`, `ufw.service`, `sleep.target`, `suspend.target`, `hibernate.target`, `hybrid-sleep.target`, `suspend-then-hibernate.target`
- **`EXPECTED_SERVICES`** (5) · `fstrim.timer`, `NetworkManager.service`, `cpupower.service`, `nftables.service`, `bluetooth.service`
- **`_RY_PKG_MANAGED_SERVICES`** (1) · `NetworkManager.service`

`bluez` and `cpupower` are documented prerequisites of `ry-install`, not explicit add targets.

**Vendor comparison [high]** · Values from the captured `cachyos-settings` 1:1.4.9-1 package (§0c), never a suggested drop-in.

| Input | Values or rule |
|---|---|
| `70-cachyos-settings.conf` · memory | `vm.swappiness=100`, `vm.vfs_cache_pressure=50`, `vm.dirty_ratio=10`, `vm.page-cluster=0`, `vm.dirty_background_ratio=3` |
| Same · kernel | `kernel.nmi_watchdog=0`, `kernel.unprivileged_userns_clone=1`, `kernel.printk=3 3 3 3`, `kernel.kptr_restrict=2`, `kernel.sysrq=1` |
| Same · network and files | `net.core.netdev_max_backlog=4096` and `fs.file-max=2097152` |
| `zram-generator.conf` | zram0, zstd, size expression `ram`, priority 100, type swap |
| `30-zram.rules` | A change event for initialized zram0 requests swappiness 150 and disables zswap. Later writes can supersede it. |
| `60-ioschedulers.rules` | The vendor already selects `none` for matching nonrotational NVMe. |

<a id="sec-8d"></a>

### 8d. Generated sizes and SHA-256

[high] Same fixture UUID throughout. Sizes include the final LF. Prefixes below identify the current bodies. A different real root UUID normally changes the cmdline hash.

| # | Destination | `7.311.0` B | `7.312.0` B | Δ B | SHA-256 prefix |
|---:|---|---:|---:|---:|---|
| 1 | `/boot/loader/loader.conf` | 130 | 130 | 0 | `8e1c5fcf66e63eff` |
| 2 | `/etc/kernel/cmdline` | 342 | 342 | 0 | `318b36e9e4a4a665` |
| 3 | `/etc/sdboot-manage.conf` | 502 | 502 | 0 | `95f7308dc751719e` |
| 4 | `/etc/mkinitcpio.conf` | 248 | 248 | 0 | `7e9482d9a0756a87` |
| 5 | `/etc/systemd/resolved.conf.d/99-cachyos-resolved.conf` | 130 | 130 | 0 | `96ffafcf642b45e2` |
| 6 | `/etc/systemd/logind.conf.d/99-cachyos-logind.conf` | 331 | 331 | 0 | `750adcc68e69fd1a` |
| 7 | `/etc/systemd/system/NetworkManager-dispatcher.service.d/logging.conf` | 219 | 219 | 0 | `cc62451d216080dd` |
| 8 | `/etc/NetworkManager/conf.d/99-cachyos-nm.conf` | 308 | 308 | 0 | `a1a6d43a9412e76c` |
| 9 | `/etc/iw-regdomain` | 88 | 88 | 0 | `ca8389254ea1c4e9` |
| 10 | `/etc/bluetooth/main.conf` | 147 | 147 | 0 | `90a09de2aaffadc9` |
| 11 | `/etc/nftables.conf` | 1,105 | 1,105 | 0 | `349ab7be16791947` (`1,049 B` in `7.310.0`) |
| 12 | `/etc/default/cpupower-service.conf` | 124 | 124 | 0 | `e97fc4ed038af6fa` |
| 13 | `/etc/sysctl.d/95-ry-overrides.conf` | 411 | 411 | 0 | `ea7b5203a88c4a77` |
| 14 | `/etc/udev/rules.d/99-ry-perf.rules` | 851 | 851 | 0 | `3625dee195c65c6f` |
| 15 | `/etc/modprobe.d/60-ry-modules.conf` | 167 | 167 | 0 | `807a12d985a6655c` |
| 16 | `~/.config/environment.d/10-environment.conf` | 428 | 428 | 0 | `b681ef7a26c32bef` |
| 17 | `~/.config/MangoHud/MangoHud.conf` | 521 | 521 | 0 | `a2451dbb7b31d044` |
| 18 | `~/.config/wireplumber/wireplumber.conf.d/51-ry-bluez-roles.conf` | 262 | 262 | 0 | `3247be3f5eee75a8` |
| — | **All files** | **6,314** | **6,314** | **0** | See §10a (`6,258 B` in `7.310.0`) |

<a id="sec-8e"></a>

### 8e. All 18 generated bodies

**Reference only.** These blocks preserve the pinned comments and exact bytes. The UUID is synthetic. The firewall body contains `flush ruleset`. Do not run a block or copy it onto the machine.

<a id="file-01"></a>

#### 01 · `/boot/loader/loader.conf` · 130 B

```ini
# ry-install: systemd-boot loader config (managed file, do not edit by hand)
default @saved
timeout 0
console-mode keep
editor no
```

<a id="file-02"></a>

#### 02 · `/etc/kernel/cmdline` · 342 B

```text
rw root=UUID=12345678-1234-1234-1234-123456789abc amd_pstate=active btusb.enable_autosuspend=n fsck.mode=force fsck.repair=yes iommu=pt ipv6.disable=1 mt7925e.disable_aspm=1 nowatchdog nvme_core.default_ps_max_latency_us=0 pcie_aspm.policy=performance processor.max_cstate=1 quiet split_lock_detect=off usbcore.autosuspend=-1 zswap.enabled=0
```

<a id="file-03"></a>

#### 03 · `/etc/sdboot-manage.conf` · 502 B

```ini
# ry-install: sdboot-manage config (managed file, do not edit by hand)
LINUX_OPTIONS="amd_pstate=active btusb.enable_autosuspend=n fsck.mode=force fsck.repair=yes iommu=pt ipv6.disable=1 mt7925e.disable_aspm=1 nowatchdog nvme_core.default_ps_max_latency_us=0 pcie_aspm.policy=performance processor.max_cstate=1 quiet split_lock_detect=off usbcore.autosuspend=-1 zswap.enabled=0"
LINUX_FALLBACK_OPTIONS="quiet"
DEFAULT_ENTRY="manual"
REMOVE_EXISTING="yes"
OVERWRITE_EXISTING="yes"
REMOVE_OBSOLETE="yes"
```

<a id="file-04"></a>

#### 04 · `/etc/mkinitcpio.conf` · 248 B

```conf
# ry-install: mkinitcpio config (managed file, do not edit by hand)
MODULES=(amdgpu)
BINARIES=()
FILES=()
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block filesystems fsck)
COMPRESSION="zstd"
COMPRESSION_OPTIONS=(-3)
```

<a id="file-05"></a>

#### 05 · `/etc/systemd/resolved.conf.d/99-cachyos-resolved.conf` · 130 B

```ini
# ry-install: systemd-resolved drop-in, link DNS from DHCP (managed file, do not edit by hand)
[Resolve]
MulticastDNS=no
LLMNR=no
```

<a id="file-06"></a>

#### 06 · `/etc/systemd/logind.conf.d/99-cachyos-logind.conf` · 331 B

```ini
# ry-install: systemd-logind drop-in, desktop power handling (managed file, do not edit by hand)
[Login]
HandlePowerKey=ignore
HandlePowerKeyLongPress=ignore
HandleSuspendKey=ignore
HandleSuspendKeyLongPress=ignore
HandleHibernateKey=ignore
HandleHibernateKeyLongPress=ignore
HandleRebootKey=ignore
HandleRebootKeyLongPress=ignore
```

<a id="file-07"></a>

#### 07 · `/etc/systemd/system/NetworkManager-dispatcher.service.d/logging.conf` · 219 B

```ini
# ry-install: NetworkManager-dispatcher logging drop-in (managed file, do not edit by hand)
# LogLevelMax drops info-level dispatcher lines (journald-logged; StandardError=null ineffective)
[Service]
LogLevelMax=notice
```

<a id="file-08"></a>

#### 08 · `/etc/NetworkManager/conf.d/99-cachyos-nm.conf` · 308 B

```ini
# ry-install: NetworkManager config, wpa_supplicant backend (managed file, do not edit by hand)
[main]
autoconnect-retries-default=0

[device]
wifi.backend=wpa_supplicant

[device-no-p2p]
match-device=type:wifi-p2p
managed=0

[connection]
wifi.powersave=2

[logging]
level=WARN

[connectivity]
enabled=false
```

<a id="file-09"></a>

#### 09 · `/etc/iw-regdomain` · 88 B

```ini
# ry-install: wireless regulatory domain (managed file, do not edit by hand)
COUNTRY=US
```

<a id="file-10"></a>

#### 10 · `/etc/bluetooth/main.conf` · 147 B

```ini
# ry-install: BlueZ daemon config (managed file, do not edit by hand)
[General]
FastConnectable=true

[Policy]
AutoEnable=true
ReconnectAttempts=3
```

<a id="file-11"></a>

#### 11 · `/etc/nftables.conf` · 1,105 B

```nftables
#!/usr/bin/nft -f
# ry-install: default-deny-inbound ruleset, ufw masked (managed file, do not edit by hand)
flush ruleset
table inet filter {
    chain input {
        type filter hook input priority filter; policy drop;
        ct state invalid drop # early drop of invalid connections
        ct state established,related accept
        iif "lo" accept
        # IPv4 ICMP: inbound ping (echo-request) + error/PMTUD types (replies match ct established)
        icmp type { echo-request, destination-unreachable, time-exceeded, parameter-problem } accept
        # ICMPv6: inbound ping (echo-request) + NDP, MLD query, and error/PMTUD types (a desktop host's subset of RFC 4890 4.4.1); live on a boot without ipv6.disable=1
        icmpv6 type { echo-request, destination-unreachable, packet-too-big, time-exceeded, parameter-problem, nd-router-solicit, nd-router-advert, nd-neighbor-solicit, nd-neighbor-advert, mld-listener-query } accept
    }
    chain forward { type filter hook forward priority filter; policy drop; }
    chain output { type filter hook output priority filter; policy accept; }
}
```

<a id="file-12"></a>

#### 12 · `/etc/default/cpupower-service.conf` · 124 B

```ini
# ry-install: cpupower.service governor, read via EnvironmentFile= (managed file, do not edit by hand)
GOVERNOR='powersave'
```

<a id="file-13"></a>

#### 13 · `/etc/sysctl.d/95-ry-overrides.conf` · 411 B

```ini
# ry-install: sysctl tunables, priority 95 loads after vendor 70-cachyos-settings.conf (managed file, do not edit by hand)
kernel.nmi_watchdog = 0
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_notsent_lowat = 16384
net.ipv4.tcp_slow_start_after_idle = 0
vm.compaction_proactiveness = 0
vm.max_map_count = 2147483642
vm.watermark_boost_factor = 0
vm.watermark_scale_factor = 125
```

<a id="file-14"></a>

#### 14 · `/etc/udev/rules.d/99-ry-perf.rules` · 851 B

```udev
# ry-install: udev performance and input rules (managed file, do not edit by hand)
# NVMe scheduler none (lowest tail latency; pins what cachyos-settings 60-ioschedulers.rules sets)
ACTION=="add|change", KERNEL=="nvme[0-9]*n[0-9]*", ENV{DEVTYPE}=="disk", ATTR{queue/scheduler}="none"
# AMD P-State EPP performance (CPPC hint)
ACTION=="add|change", SUBSYSTEM=="cpu", KERNEL=="cpu[0-9]*", ATTR{cpufreq/energy_performance_preference}="performance"
# GPU performance level high (gfx1151)
ACTION=="add", KERNEL=="card[0-9]*", SUBSYSTEM=="drm", ENV{DEVTYPE}=="drm_minor", DRIVERS=="amdgpu", ATTR{device/power_dpm_force_performance_level}="high"
# Xbox Wireless Controller ignored by libinput (games still read it directly)
ACTION!="remove", SUBSYSTEM=="input", KERNEL=="event[0-9]*", ATTRS{name}=="Xbox Wireless Controller", ENV{LIBINPUT_IGNORE_DEVICE}="1"
```

<a id="file-15"></a>

#### 15 · `/etc/modprobe.d/60-ry-modules.conf` · 167 B

```conf
# ry-install: module blacklist (managed file, do not edit by hand)
# no directives: BLACKLIST_AMDXDNA=false (NPU path); MT7925 ASPM handled on the kernel command line
```

<a id="file-16"></a>

#### 16 · `~/.config/environment.d/10-environment.conf` · 428 B

```ini
# ry-install: session environment for systemd --user services and graphical sessions (managed file, do not edit by hand)
DXVK_LOG_LEVEL=none
GSK_RENDERER=gl
MANGOHUD=1
MANGOHUD_DLSYM=1
MESA_SHADER_CACHE_MAX_SIZE=16G
POWERDEVIL_NO_DDCUTIL=1
PROTON_LOCAL_SHADER_CACHE=1
RADV_PERFTEST=nggc,nircache
SDL_GAMECONTROLLER_IGNORE_DEVICES=0x3434/0x0e20,0x3434/0xd030,0x3434/0x0b00
VKD3D_DEBUG=none
VKD3D_SHADER_DEBUG=none
WINEDEBUG=-all
```

<a id="file-17"></a>

#### 17 · `~/.config/MangoHud/MangoHud.conf` · 521 B

```ini
# ry-install: MangoHud readout-only HUD (managed file, do not edit by hand)
horizontal
legacy_layout=0
position=top-left
toggle_hud=Shift_R+F12
fps
frametime
frame_timing
gpu_stats
gpu_temp
gpu_core_clock
gpu_power
cpu_stats
# cpu_temp intentionally disabled — enable if you want CPU temperature in the HUD
# cpu_custom_temp_sensor is inert here — MangoHud reads apu_cpu_temp from gpu_metrics before any hwmon lookup
cpu_mhz
cpu_power
vram
ram
font_size=20
text_outline=0
no_small_font
alpha=0.8
background_alpha=0.4
```

<a id="file-18"></a>

#### 18 · `~/.config/wireplumber/wireplumber.conf.d/51-ry-bluez-roles.conf` · 262 B

```conf
# ry-install: WirePlumber Bluetooth audio roles (managed file, do not edit by hand)
# no hfp_*/hsp_* role: no headset profile to drop to when an app opens a microphone
monitor.bluez.properties = {
  bluez5.roles = [ a2dp_sink a2dp_source bap_sink bap_source ]
}
```

<a id="sec-8f"></a>

### 8f. Reconciliation after an addition, change or removal

[high] Class 1 changes reach the managed files on the next deployment. Class 2 leaves a file or mask behind that ry-verify can report. Class 3 leaves state that neither script undoes, or loses an edit that neither can restore. A file can be correct while a running process or the boot image still uses an old value.

| Class | Change | What the next deployment does | What ry-verify can establish |
|---|---|---|---|
| 1 | Change a value in an existing generated file | Replaces the complete file when its content differs. Unchanged bytes can still lead to mode or owner repair. | Both modes compare the managed text and size. Only `--verify` runs the detailed assertions in §9. |
| 1 | Change a shared array, scalar or generator | Requires matching source edits in both repositories. Update each applicable count literal in §8a and recompute §§8d–e. | Each script checks its **own** counts. Same-length value changes can pass both count checks. |
| 1 | Add a destination | Coordinate both destination lists, their count literals and `_RY_MANAGED_FILE_COUNT`, both generators, install validation and the install-only ordered post-hook list. Review boot, backup and restart sets. | Generic content checks follow the destination lists. A key-specific diagnosis or a live readback needs its own check. |
| 1 → 3 | Change `KERNEL_PARAMS` | Rewrites two source files. The entries need regeneration and the running kernel needs a subsequent boot. A one-file run updates only one source. | Each place has its own check (T3). |
| 2 | Remove a unit from `MASK` | Leaves an existing mask in place. | `_vssv_orphan_masks` reports matching administrator masks (T4-5). |
| 2 | Leave an old `60-ry-*.conf` in `modprobe.d` | Keeps the extra file. | `_vss_modprobe` reports it (T4-5). |
| 2 | Retire a managed path | Stops writing it. No automatic deletion. | `_vsc_strays` reports candidates beside **remaining** managed paths. A retired sole path, or an unrelated name in a shared directory, can escape the scan. Check the old path directly. |
| 2 | External boot-manager or mkinitcpio overrides | Leaves the other files intact. | `--verify` can log `SDBOOT_DROPIN_PRESENT`, `MKINITCPIO_DROPIN_PRESENT` or `MKINITCPIO_PRESET_CONFIG` (severities in T4-5). |
| 2 | Another WirePlumber role setter or property override | Leaves it intact. Lists [merge across files](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/conf_file.html), and a later section with the [`override.` prefix](https://gitlab.freedesktop.org/pipewire/wireplumber/-/blob/0.5.21/lib/wp/conf.c#L445-L476) replaces the managed list. | `_vsu_wireplumber` reports each candidate and logs `WP_ROLES_SWEEP` (T4-5). The result is conditional on the actual search path and readability. |
| 3 | Drop a package from either package list, or remove a service from `EXPECTED_SERVICES` | Does not reverse an earlier install, removal, conflict swap, enable or start. | No historical inventory is reconciled. |
| 3 | Add, change or drop an environment variable | Updates the file. The user manager may reload it. Values that [`environment.d`](https://man.archlinux.org/man/environment.d.5.en) would mangle are refused before deployment (§8a). A running client can keep its inherited values. | `_vre_envvars` reads the user manager (§9b). Missing is WARN, different or empty is FAIL and a removed name is no longer queried. |
| 3 | Edit one of the 14 files without recovery copies (§8g) by hand | Can replace the edited bytes. | A pre-deploy comparison can expose drift. |
| 3 | Delete a key from a sysctl or udev generator | Removes it from the managed file. An already applied setting may persist until another writer, a device event or a reboot. | A removed key has no automatic reverse check, so inspect the live value and other sources. |

Class 2 observations alone do not set exit 10. T4-5 shows which sweeps `--check` runs.

**Apply boundaries [high].** See [I3726–3878](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L3726-L3878) and [I4042–4434](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L4042-L4434). The table covers only the hooks of `--install-file`. A full install has its own sequence (§8g) and re-runs the nftables oneshot every time (T4-4).

| Target | Hook behavior on changed content | Limit to check |
|---|---|---|
| Four boot files | A successful file step dispatches the boot hook even on unchanged bytes. | A marked preset can trigger an indirect image rebuild in the manager (§4a). |
| resolved, logind, dispatcher, NetworkManager | Restarts resolved, reports when logind settings apply, reloads system unit definitions for the dispatcher and attempts a NetworkManager restart unless deferred. | Wi-Fi route detection relies on `ip` and a route heuristic. |
| Regulatory domain, BlueZ, cpupower, nftables | Tries the domain change and a Bluetooth restart, restarts cpupower, and validates then restarts nftables. | Missing tools, disabled units, failed service operations or deferred work can leave file and live state different. |
| sysctl, udev | Loads system-wide sysctl configuration. The udev path can reload rules and retrigger block and CPU devices. | Other sysctl files participate. The trigger does not replay DRM or input device addition, so a changed GPU level or input rule waits for a reboot or reconnect. |
| modprobe | Prints guidance only. | The shipped file has no directive (§8b). |
| Environment, MangoHud, WirePlumber | Reloads the user manager and tries to restart PowerDevil for the environment file, only reports the next application launch for the HUD, and tries to restart WirePlumber for its roles file. | Existing clients may need relaunch. |

**Conditional correction [high].** The statement in `_post_modprobe` at I4433 that no rebuild is needed is too broad. The [`modconf` hook](https://wiki.archlinux.org/title/mkinitcpio#Hook_list) copies modprobe configuration into the image. A future edit intended for early userspace must also reach the image, and neither verifier mode compares the embedded copy. [lsinitcpio(1)](https://man.archlinux.org/man/lsinitcpio.1.en) lists or extracts the image.

An apply is the restart or reload that puts a changed file into effect. In `7.312.0`, the installer records pending applies across all **11** same-boot reloadable targets (`resolved`, `NetworkManager-dispatcher`, `NetworkManager`, `iw-regdomain`, `bluetooth`, `nftables`, `cpupower`, `sysctl`, `udev`, `environment.d` and `WirePlumber`) in `~/ry-install/pending-apply`, stamped with the boot ID (matching `gtr9-postboot-log-analysis` `7.42.0`). A following full run or `--install-file` (`I4110`) retries due applies on the same boot even when file bytes are unchanged, rejecting a FIFO at `pending-apply` (`I3727–3728`). Finalize keeps entries that failed, never ran or were deferred over a single-path or multipath Wi-Fi default route. A file from an earlier boot is ignored.

<a id="sec-8g"></a>

### 8g. Gates, exits and recovery

**Startup and mode selection [high].** Both scripts guard against sourcing, piping and a top-level `eval` from another fish file (I5, V5). Run a regular file as a normal user. Help and version precede the root-usage check, but follow that entry guard. Both check fish ≥3.6 with `regex-easyesc`, clear inherited internal globals and reject colliding internal universal names.

| Check | ry-install | ry-verify |
|---|---|---|
| Arguments | Running without arguments starts an unattended, system-changing install. `--install-file` takes one absolute managed path. Invalid or repeated targets are usage errors before the CPU gate. | Default is `--verify`. `--check` and `--verify` exclude each other. Neither script accepts positionals. Use full spellings. |
| Explicit startup command checks | `id true test timeout find stat date sh` plus coreutils probes and a temporary rename in `/tmp` (`I124–215`). | `id true test find stat date timeout findmnt` plus capability tests including a temporary rename inside the log tree (V133–256). Both scripts need `timeout` with `--foreground` and `--kill-after` (I193, V211). |
| Root UUID | Required only for full install and the cmdline target (I685–708). | Unknown UUID stops `--check` with 3. `--verify` warns and uses the limited fallback in §9a (V484–502). |
| Root layout | See the table under Root and boot boundaries. Runs before the CPU comparison. | Only `--verify` warns on detected unsupported layouts (V503–520, V623). |
| CPU | Case-insensitive substring `Ryzen AI Max`. Unreadable or different model normally exits 3 in both install modes (I857–893). | Same match. Full verification warns and continues. The silent check normally exits 3 (V624–655). |
| Privilege | Full install and system targets use sudo. Both scripts call sudo(8), never a user function or alias (I123, V132). Both prompt only when stdin and stderr are terminals. A user-file target needs no sudo. | Full verification checks sudo at each section boundary. Silent mode only probes the cache. |
| Lock | Both modes take `~/ry-install/.lock` after initialization. PID, boot ID, start time and claim checks govern reclamation (I310–431, I4542–4546). | No deployment lock. A simultaneous install can yield observations from different stages. |

`RY_INSTALL_SKIP_HARDWARE_CHECK=1` bypasses only the CPU decision, not the root or boot requirements. A nonempty `NO_COLOR` or `TERM=dumb` disables color and the installer's progress bar (I180–181, I1353, V190–191). The install-only `RY_RUN_TIMEOUT` controls wrapped commands (I1423–1445, I1490–1541). Its default is 3,600 s, zero disables it, and otherwise long operations get at least 7,200 s. Pacman receives INT with a 600 s grace, other commands TERM with 10 s. After a timeout the final KILL may reach only sudo. Check that no pacman process is running before removing `db.lck`. The installer checks `/var/lib/pacman/db.lck` before proceeding and at retry points (I2350, I2617–2650). On a custom database path compare `pacman-conf DBPath` with that default separately.

**Root and boot boundaries [high].** [I709–737](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L709-L737) tests detected layouts, without an ext4-only allowlist.

| Requested operation | Btrfs where `FSROOT` is known and differs from `/` | ZFS, or a device-mapper or md device by resolved or reported name | Direct image build |
|---|---|---|---|
| Full deploy | Refuse | Refuse | Yes, if boot gates pass |
| Cmdline alone | Refuse | Refuse | No, but the hook regenerates entries |
| `mkinitcpio.conf` alone | No subvolume-specific refusal | Refuse | Yes |
| `loader.conf` or `sdboot-manage.conf` alone | Layout check skipped | Layout check skipped | No, but the hook can still regenerate entries |
| Other single file | Layout check skipped | Layout check skipped | No |

If `realpath` cannot resolve the source, or the source is a `/dev/mapper` node that is no symlink, both scripts judge it by the reported name and recognize `/dev/mapper/*`, `/dev/dm-*` and `/dev/md*` (I709–737, V503–520). The check does not walk the whole storage stack, and T4-10 lists what else evades it. Both scripts read that name with [findmnt(8)](https://man.archlinux.org/man/findmnt.8.en) and its `--nofsroot` option.

**Validation [high].** See I750–903, I4048–4062 and V529–665.

1. Both scripts call `_ir_validate_counts`, `_ir_validate_keys` and `_ir_validate_sets`, and check the independent managed total of 18. Field checks include the three NetworkManager words, letters-only logind key names, the verify-only driver word and the value rules in §8a.
2. With `BLACKLIST_AMDXDNA=false`, the exact kernel option `amd_iommu=off` or `iommu=off` is refused. Absence of `ipv6.disable=1` with managed nftables generates a warning.
3. The forbidden intersections in both scripts are `PKGS_ADD` or `EXPECTED_VULKAN_PKGS` against `PKGS_DEL`, and `EXPECTED_SERVICES` against `MASK`. Install also checks `_RY_PKG_MANAGED_SERVICES` against `MASK`.
4. Install alone calls `_ir_validate_post_hooks` and `_ir_validate_change_keys`. They check that every post-hook has a handler, that the 18 hook rows follow the destination order, that the reloadable paths tracked by `_ir_validate_change_keys` are managed destinations and that each boot-critical file is in the system list. Both scripts reject a backup target under `sysctl.d` or `environment.d` and a package name beginning with a dash.
5. The full install and the four single boot targets also run `_ry_check_deps` (I1544–1557, I4090). In `7.312.0`, its **45 required** commands (`I1546`) add `pacman-conf`, `sort` and `truncate` alongside `sync` (plus early `sh` at `I201`). The **seven optional** commands are `modinfo pgrep tput ping realpath ip kill`. GNU df output and systemd ≥250 are checked here. On failure the helper returns 1 and its caller exits 3.
6. Full preflight checks `/boot` and `/` capacity, non-Btrfs `/usr` package and download space (`_packages_fit` at `I1637`), the ESP layout in `T4-3`, `/var/lib/pacman/db.lck`, root network connectivity (ignoring user shell proxies and accepting HTTP errors as reachability) and embedded formats. The four single boot targets also run the ESP gate and refuse `/var/lib/pacman/db.lck` with exit `3` (`I4096`), while boot rebuilds refuse an active package-manager lock with exit `4` (`I3575`, `I4137`). Only the `mkinitcpio.conf` single-file target also runs the hook, module and space checks (`I4082–4125`). The module check covers installed kernels with pkgbase files, or else the running kernel. Missing `modinfo` skips that probe with a warning (I1777–1798).

**Execution.** The six install phases are Preflight → Packages → Configuration → Services → Boot → Finalize. Services handles fstab, resolved, removals, masks, enables and regulatory domain in order (I3387–3396). The package step seeds `mkinitcpio.conf` and has its own temporary snapshot and rollback path. The installer may still mark already present `PKGS_ADD` packages explicit after a failed upgrade (I2674–2693). If it cannot confirm that mark, it holds the `PKGS_DEL` removal for the next run and logs `PKG_REMOVE_HELD_EXPLICIT` (I3022), or `PKG_REMOVE_BATCH_LAPSE` / `PKG_REMOVE_BATCH_NORUN` (`_run_norun`, `I1131`, `I3021`) if `sudo` expired or capture setup failed. A failed package step does not stop Configuration or Services, and a failed Configuration does not stop Services. A failed package step always holds the `PKGS_DEL` removal (I3068–3071). A failed seed rollback skips Configuration and Services (I3891–3916). A failed seed without a snapshot keeps the current `mkinitcpio.conf` for the run, and `DEPLOY_HELD` names it (I2731, I2764). If `-Syu` and its `-Syyu` retry both fail, the run ends with DO NOT REBOOT and exit 4. Boot includes image and entry checks. A boot-critical result skips Finalize (I4020–4039). Individual renames are atomic. The six phases do not form a single rollback transaction.

**Inventory edge case [high].** The installer names only missing packages to pacman, which assumes a readable local inventory. At I2737 a failed query treats the two Vulkan names as present for candidate selection. At I2623 a separate failed query treats the candidate list as missing. I2696–2717 checks the selected list after the transaction. If an inventory read fails, resolve it first, because naming an installed package overrides `IgnorePkg` and can downgrade a newer version (I2623). `pacman -Qq >/dev/null; echo $status` prints 0 when pacman can read the inventory.

| Exit | Interpretation |
|---|---|
| 0 | Success, possibly with warnings. In `--check` the subset reported no drift. |
| 1 | Ordinary install failure, **including a failed single-file boot write or readback**, any FAIL or generator failure in a full verification, a refused source, pipe or top-level `eval`, or failed help/version output. In a full verification an earlier static failure keeps 1 when a runtime gate then fails. |
| 2 | Usage error or a run as root, except for a valid `--check` run as root. |
| 3 | Preflight refusal or inconclusive check before drift. Includes a valid `--check` run as root, unusable state paths, a `~/ry-install` where another user owns the directory, the link or its target (I222, V228), refused profile values, a symlinked install lock directory and lock creation failures. |
| 4 | Install only. A boot-critical operation failed, was blocked, or failed sanity checks. **Do not reboot until resolved.** |
| 5 | Install only. Lock held, being reclaimed or ambiguous. Inspect ownership before any intervention. |
| 10 | Only `ry-verify --check`. Confirmed drift wins over a later inconclusive probe. |
| 128 + signal number | Handled signals are HUP 129, INT 130, ABRT 134 and TERM 143. Cleanup starts once the running command ends. Other fatal signals skip it. An interrupted package or boot phase needs inspection. |

The scripts declare 14 distinct exit constants, 13 in install and 10 in verify. Internal returns are 11–14 for generator conditions and 250 for misuse of `_as` in both, plus 251 and 255 for `_run` conditions in install.

**Boot stop condition [high].** In `--install-file` a mismatch or failed readback can cause `_awf_postwrite_verify_restore` to return 1 whether the restore succeeds, fails or has no eligible copy. The [file writer](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L2245-L2255) propagates that failure. The [single-file path](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L4104-L4124) returns 1 before dispatch, so the boot gate, rebuild and sanity checks may never run. A failure after entering the [boot hook](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L4148-L4161) can instead return 4. Resolve any `POSTWRITE_VERIFY_FAIL` or uncertain restoration before reboot. A `POSTWRITE_VERIFY_SKIP` leaves the result unverified even on success.

**Recovery copies [high].** [I2070–2197](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L2070-L2197), [I2238–2256](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L2238-L2256) and [I2874–2948](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish#L2874-L2948) distinguish three cases.

| Scope | Before replacement | After replacement |
|---|---|---|
| Four boot files | Best-effort first and rolling copies for existing regular files. An originally absent file can get an absence marker, `.ry.absent`. | Compare regenerated text and byte length. A mismatch or unreadable file can trigger restoration from a copy made **this run**. A failed generator re-run or lost sudo can skip verification with a warning. |
| `/etc/fstab` | Separate ext4 transformation. A symlink fails only if it needs a rewrite. In `7.312.0`, preserves non-UTF-8 non-`ext4` rows verbatim (`LC_ALL=C`), preserves mode and POSIX ACL, restores owner, runs `findmnt --verify` (refusing the rewrite via `_far_no_verdict` at `I2869` if verification produces no verdict) and attempts the same backup procedure. | No boot-file post-write restore. |
| Remaining 14 destinations | No routine original or rolling backup. | Prior content is lost unless independently preserved. |

Both copies go to `~/ry-install/backups/`, under slash-encoded names such as `_etc_fstab.ry.bak`. The seed order for `.ry.orig` is legacy sibling original, legacy sibling backup, earlier central backup, then current file. Eligible earlier copies must be nonempty regular files and not symlinks. The first successful original is retained. If copying the earlier central backup to `.ry.orig` fails, the installer keeps that backup and logs `BACKUP_KEPT` (I2143–2147). An existing `.ry.absent` prevents writing an original. A copy or marker failure can warn while the rewrite proceeds without a reliable recovery source. Check provenance as described in T4-11.

**Path type matters [high].** I2083–2115 can mark a destination absent if the regular-file test fails, sudo still works and there is no blocking copy. A dangling symlink is one such case. I2275 treats a managed symlink as a replacement candidate. ry-verify warns about a symlink at a copy name and does not count it, because a restore would follow it (V2048). Real directories at copy names also warn. A marker alone does not establish that the path never existed or that deletion is appropriate.

Temporary copies are flushed before rename. A failure to sync the parent afterward is logged as `FSYNC_DIR_FAIL`. [V2023–2063](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish#L2023-L2063) counts recovery files. Finding no copies, an absence marker or an empty original is informational. So is an empty backup beside an empty original, and other empty copies warn. Legacy siblings are listed.

Both modes of each tool normally log to `~/ry-install/logs/YYYY-MM-DD/MODE-YYYYMMDD-HHMMSS±ZZZZ-PID.jsonl` at 0600. Files may be absent on early exits, incomplete after write failures or retain a preflight name on rename failure. Help and version use stdout. Progress, diagnostics and summaries use stderr.

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="coverage"></a>

## 9. What ry-verify checks

**Use `--verify` for the `A3` baseline ([§7h](#sec-7h)) [high].** A clean `--check` probes a narrower drift subset ([§9c](#sec-9c)).

Of the verifier's **217** `fish` functions in `7.312.0` (raw column-zero `^function ` matches `219` lines because `_ry_sourced_var` embeds two `awk` functions at `V1146` and `V1151`), **89** carry one of the 14 verification group prefixes (`+6` over `7.311.0`). Twelve start with `_verify_` (seven static groups, four runtime groups and one summary). The other **77** helpers break down as follows:

| Helper prefix | Count | Helper prefix | Count | Helper prefix | Count |
|---|---:|---|---:|---|---:|
| `_vsb_` | 17 *(+4)* | `_vss_` | 10 *(+1)* | `_vsu_` | 1 |
| `_vsp_` | 3 | `_vssv_` | 1 | `_vsc_` | 5 |
| `_vmh_` | 1 | `_vrk_` | 5 | `_vrkm_` | 6 |
| `_vrsv_` | 14 *(+1)* | `_vre_` | 8 | `_vrs_` | 5 |
| `_vpd_` | 1 | — | — | — | — |

*(Changes in `7.312.0`: `_vsb_` adds `_vsb_entry_gap`, `_vsb_entry_read`, `_vsb_fix`, `_vsb_preset_values` and `_vsb_syu_hint` and drops `_vsb_preset_configs`; `_vss_` adds `_vss_nft_load`; `_vrsv_` adds `_vrsv_boot_note`.)*

<a id="sec-9a"></a>

### 9a. Full static checks

[`_ry_verify_static`, `V2127–2135`](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish#L2127-L2135) runs the seven static groups in order. Shell-sourced files are evaluated through `_ry_sourced_var` (`V1140`) and `_chk_bash_syntax` (`V1243`) so syntax errors or assignments that `bash` ignores report `FAIL`.

| Group | Responsible code | Evidence and limits in `7.312.0` |
|---|---|---|
| `_verify_static_boot` `V1328–1698` | `_vsb_loader` → `_vsb_esp_layout`, `_vsb_sdboot`, `_vsb_cmdline` | Checks the ESP layout in `T4-3` (accepting a `/boot` symlink without false error) and four loader keys. Parses `sdboot-manage.conf` as `bash` does: `LINUX_OPTIONS` must hold the 15 kernel options, duplicate assignments warn and fallback + four management keys must match. `/etc/kernel/cmdline` must carry the 15 options, `rw` and detected `root=UUID=…` (falling back to any non-empty UUID shape when `_ROOT_UUID` is unknown). |
| Boot overrides | `_vsb_sdboot_dropins`, `_vsb_mkinitcpio_dropins` → `_vsb_dropins`, `_vsb_preset_values` | Warns on override drop-ins and inspects preset `_config` and `_image` assignments (as root where `/etc/mkinitcpio.d` restricts access). |
| Initramfs configuration | `_vsb_mkinitcpio`, `_ry_mkinitcpio_array`, `_vsb_mki_unread`, `_chk_bash_syntax` | Validates `bash` syntax and array evaluation (`MODULES`, `HOOKS`, empty `BINARIES`/`FILES`, `COMPRESSION`, `COMPRESSION_OPTIONS`), failing CR endings, trailing words after `)` or unparseable syntax (`V1243`, `V1284–1305`, `V1428`). Live `/etc/mkinitcpio.conf` is checked; the built initramfs image is not unpacked. |
| Boot entries | `_vsb_entries` → `_vsb_entry_read`, `_vsb_entry_options` (`_kp_last`), `_vsb_entry_images`, `_vsb_entry_gap`, `_vsb_fix` | **Major `7.312.0` expansion.** Parses regular entries (excluding `.*` and `auto-*`) as `systemd-boot` does (`V1491–1500`, including single-quote unquoting on `systemd ≥ 260`), **failing** entries `systemd-boot` drops (`none` or `mixed` `linux`/`uki`/`efi`, `V1615`). In non-fallback Linux entries (`V1501–1530`), requires all 15 `KERNEL_PARAMS` with **no overriding later value** (`_kp_last`, `V1235`) and **fails** a final `root=UUID=` that mismatches the mounted root (`V1524–1527`). `_vsb_entry_gap` (`V1633–1656`) **fails** when any installed non-UKI regular kernel lacks a boot entry (`linux-cachyos-eac` excluded, with `_vsb_fix` adding an `eac-setup` hint when installed). `_vsb_fix` (`V1563–1606`) tailors repair hints so `sdboot-manage gen` is not advised when images or `loader.conf` are missing, and prepends `LC_ALL=C.UTF-8` in non-UTF-8 multibyte locales (`_hand_sudo`). **Residual limits:** deleted non-kernel custom entries, non-`UUID=` `root=` forms and EFI `@saved` boot selection remain outside verifier scope. |
| `_verify_static_system` `V1701–1805` | Inline `resolved` and `cpupower`, `_vss_logind`, `_vss_nmdispatch`, `_vss_nm` | Validates `resolved` mDNS/LLMNR, `cpupower` `bash` syntax and governor, eight `logind` `ignore` keys, dispatcher `LogLevelMax` and seven `NetworkManager` settings (judging `wifi.backend` across `[device]` and named `[device-*]` sections as NetworkManager does). |
| System, device and firewall policy | `_vss_regdom`, `_vss_bluetooth`, `_vss_sysctl`, `_vss_udev`, `_vss_modprobe`, `_vss_nft`, `_vss_nft_load` | Validates `bash`-parsed `COUNTRY`, three BlueZ keys, nine sysctls (as `systemd-sysctl` parses them), four `udev` rules (as `udev` parses them), optional `amdxdna` blacklist, 10 `nftables.conf` statement assertions (`V1772`) **plus** live `nft` syntax/load acceptance (`_vss_nft_load` at `V1761`). |
| `_verify_static_user` `V1808–1843` | Inline `environment.d` and MangoHud, `_vsu_wireplumber` | Validates 12 `ENV_VARS` assignments (as `environment.d` parses them), 21 MangoHud directives and WirePlumber BlueZ roles + competing overrides across five search roots. |
| `_verify_static_packages` `V1846–1917` | `_vsp_required`, `_vsp_removed`, `_vsp_pacman_conf`, `_ry_pac_bounded` | Bounds `pacman` / `pacman-conf` reads to `30 s` (`V3205`, fast-failing subsequent calls after one stall). Missing `PKGS_ADD` or `EXPECTED_VULKAN_PKGS` is `FAIL` (with an installer hint for missing Vulkan drivers); surviving `PKGS_DEL` is `WARN`. |
| `_verify_static_services` `V1918–1939` | Inline `MASK` states, `_vssv_orphan_masks` | Checks persistent masking of the 11 `MASK` units (`INFO` when absent, `WARN` when unreadable) and inventories non-alias administrator `/dev/null` masks under `/etc` or `/run`. |
| `_verify_static_syntax` `V1940–1953` | `_ry_validate_mkinitcpio_hooks` → `_vmh_existence_only`, `_vsb_mki_unread` | Verifies `/etc/mkinitcpio.conf` `bash` syntax and live hook script presence in `initcpio` install directories (only `ry-install` runs `_vmh_order_checks`). |
| `_verify_static_checksum` `V1956–2126` | `_vsc_check_one` → `_vsc_uuid_fallback`, `_vsc_mismatch`, `_vsc_backups`, `_vsc_strays` | Compares exact content (trailing newlines retained) and `stat` byte size for all 18 managed destinations, rejects destination symlinks, grades `~/ry-install/backups` (warning on foreign ownership, symlinks or unexpected empty copies, and noting `.ry.orig` pre-`7.309.0` provenance) and lists neighboring stray files. |

<a id="sec-9b"></a>

### 9b. Runtime checks and kernel readbacks

[`_ry_verify_runtime`, `V3162–3169`](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish#L3162-L3169) executes four runtime groups; user-manager, `pactl` and `nmcli` calls stop after `5 s` (`_ry_bounded` at `V3204`).

**Kernel command line (`_verify_runtime_kparams`, `V2294–2514`).** Calls `_vrk_cmdline`, `_vrk_param_rejects`, `_vrk_gpu_state`, `_vrk_cpu_state` and `_vrk_module_state` (including `_vrkm_amdgpu` at `V2446`).

| Evidence | Source | What can fail in `7.312.0` |
|---|---|---|
| Presence and override order | `_vrk_cmdline` → `_kp_last` (`V1235`, `V2294`) | Missing kernel option, missing `rw` **or a later unmanaged value overriding any of the 15 managed keys** on `/proc/cmdline`. (Live `root=UUID=` is still not compared here.) |
| Parser rejections | `_vrk_param_rejects` `V2309–2363` | Scans this boot's kernel journal (`SYSTEMD_COLORS=0`) with privileged `dmesg` fallback; filters `6.18` LTS `split_lock_detect` raw-read notice as `KPARAM_RAW_READ` `INFO`. |
| Module, `amdgpu` and watchdog readbacks | `_vrkm_module_params`, `_vrkm_amdgpu`, `_chk_sysfs_read` (`V1048`, `V2420–2501`) | Reads root-only sysfs parameters via `sudo -n` when needed (`processor.max_cstate`, `amdgpu` parameters), normalizes hex/octal integers (`_int_dec`, `V1068`), checks four exact values, three booleans, bracketed `[performance]` ASPM policy and `/proc/sys/kernel/watchdog = 0`. |
| AMD P-State, GPU DPM and NVMe | `_vrk_gpu_state` (`V2364`), `_vrk_cpu_state` (`V2383`), `_vrk_module_state` (`V2502`) | Compares DPM `high`, `amd_pstate/status`, per-CPU scaling driver, governor and EPP (accepting kernel-reported `EPP_PREFERENCE=default` mappings), optional `prefcore`/`dynamic_epp`/`boost`, and `none` scheduler on every NVMe block device. |

As in `7.311.0`, `10` of the `15` kernel options have dedicated runtime sysfs/proc readbacks; `fsck.mode`, `fsck.repair`, `iommu`, `quiet` and `split_lock_detect` rely on `/proc/cmdline` (`_kp_last`) and parser-rejection scans.

**Services, networking, environment and permissions (`V2517–3159`).**

| Caller or helper | Behavior and `7.312.0` refinements |
|---|---|
| `_vrsv_sys_units`, `_vrsv_boot_note` (`V2517`, `V2624`) | Expected services must be both **active and enabled** (`FAIL` when active but disabled/masked, with `_vrsv_boot_note` explaining next-boot behavior and exact unmask/enable commands). Absent `bluetooth` hardware downgrades an enabled inactive `bluetooth.service` to `WARN`. |
| `_vrsv_chk_nftables` → `_nft_input_drop_live`, `_vrsv_nft_assert_ping` (`V2535`, `V2544`, `V3219`) | Requires a live, **non-dormant** `inet filter input` chain with `policy drop` **and** `nftables.service` enabled (`FAIL` if dormant, flushed or disabled, `V2564`, `V2579`, `V2583`, `V2587`). Ping detection strips comments and log prefixes before matching IPv4 `icmp type echo-request accept`. |
| `_vrsv_chk_resolved` (`V2591`) | Passes when active and `enabled` or `static`, warns when active in another state, and **fails** when inactive (`V2599–2601`). Skipped only when `99-cachyos-resolved.conf` is absent. |
| `_vrsv_wifi` (`V2708`) | Evaluates `wifi.backend` across `[device*]` sections as NetworkManager does, rejects FIFOs or non-regular config files without hanging (`V2653`), checks unmanaged P2P devices and verifies `iw` power save `off` (`_vrsv_wifi_powersave`, `V2695`). |
| `_vrsv_live_conf`, `_vrsv_user_units` (`V2774`, `V2804`) | `3 s` D-Bus property reads for `logind` and `resolved`; `5 s` bounded user-unit check failing a failed `plasma-powerdevil.service` and warning when the user manager does not answer. |
| `_vre_envvars`, `_vre_sysctl_runtime`, `_vre_fstab`, `_vre_swap` (`V2825–2972`) | Decodes `$'...'` `show-environment` quoting; normalizes `/proc/sys` whitespace and **fails** an empty sysctl read (reading root-only sysctls via `sudo`); checks on-disk and mounted `ext4` options; verifies active `zram` swap. |
| `_vre_regdom`, `_vre_bluez_roles` (`V2992`, `V3014`) | **Self-managed Wi-Fi update:** `_vre_regdom` checks `phy#N (self-managed)` blocks (used by `mt7925e` on Linux `7.3+`, advising a reboot if global is `US` while the card's WIPHY differs) before falling back to `global`. `_vre_bluez_roles` warns on offered HFP/HSP profiles across both PipeWire-Pulse and PulseAudio. |
| `_vrs_nm_perms`, `_vrs_installed_file_perms`, `_vrs_parent_dirs` (`V3052–3159`) | Judges NetworkManager connection files (symlinks and stricter modes included, rejecting group/world access), `0644 root:root` system files (`loader.conf` skipped on VFAT), `0600` user files (including `HOME` under `/boot` on non-VFAT) and non-group/world-writable parent directories (`/boot/loader` included). |

<a id="sec-9c"></a>

### 9c. Silent drift, omissions and A3

[`_ry_do_check`, `V2138–2291`](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish#L2138-L2291) runs three phases silently:

1. `_check_phase_files` (`V2142`): compares all 18 managed byte streams, sizes, symlinks, modes and system ownership (`/boot/*` modes skipped on VFAT).
2. `_check_phase_cmdline` (`V2167`): checks all 15 `KERNEL_PARAMS` plus `rw` through **`_kp_last`**, exiting **`10`** if any token is missing **or overridden by a later token** on `/proc/cmdline`.
3. `_check_phase_units` (`V2254`) and `_svc_chk_expected` (`V2176`): verifies `EXPECTED_SERVICES` active + enabled, non-dormant live `nftables` `input drop` policy, `MASK` units masked + inactive, **and** (`V2263–2269`, new in `7.312.0`) installed implied `systemd-resolved.service` **active** (inactive sets drift exit `10`; non-`enabled`/`static` enablement remains log-only `CONFD_UNIT_NOT_ENABLED`).

Search JSONL logs for `CHECK_DRIFT_CONFIRMED_BEFORE_PREFLIGHT` when diagnosing exit `10`. Even in `7.312.0`, a clean `--check` (`0`) does **not** cover package drift, `fstab` or live `ext4` mount options, `pending-apply`, external drop-ins that do not override `/proc/cmdline`, live sysctl or GPU DPM drift, unbooted stale boot entries or user-manager `environment.d` state. Neither mode checks a kernel or Mesa version floor, firmware revision, BIOS `85 W`/`120 W` limit, clocksource, `amd-pmf` slider, `znver4` repo tier, THP, `/dev/ntsync` open FDs or frame-time performance.

**Silent vs full service outcomes in `7.312.0` [high].** Verified against `V2176–2270` and `V2544–2645` (§10c):

| Example | Silent `--check` exit | Full `--verify` finding |
|---|---:|---|
| Implied `systemd-resolved` enabled/static but **inactive** | **10** *(was `0` in `7.311.0`)* | `FAIL` |
| Implied `systemd-resolved` active but disabled | `0` (`CONFD_UNIT_NOT_ENABLED` logged) | `WARN` |
| `NetworkManager.service` unit absent | `0` (`CHECK_UNIT_NOT_INSTALLED` logged) | `WARN` |
| `nftables.service` unit absent (`nftables` is in `PKGS_ADD`) | `10` | `WARN` |
| `nftables` table `inet filter` live with `flags dormant` | **10** *(new in `7.312.0`)* | `FAIL` |
| `nftables` enabled and failed, non-dormant `input drop` and IPv4 ping live | `0` | `WARN` |
| Non-dormant `input drop` live, IPv4 ping rule missing | `0` | `WARN` |
| `nftables` live-ruleset probe hits lapsed `sudo` cache | `3` (without earlier drift) | `WARN` |

**Totals for `A3`.** `_verify_summary` (`V1026–1038`) prints per-section tallies; `_ry_verify_all` (`V3170–3192`) folds startup warnings and emits the `Combined` line.

<a id="sec-9d"></a>

### 9d. Isolated verification cases

[high] Thirty-six isolated cases (`30` carried forward from `7.311.0` plus `6` new `7.312.0` parser/gate cases) were verified against the `7.312.0` function bodies under `fish 3.6.0` (§10c).

| Cases | Function and inputs | Observed `7.312.0` outcome |
|---:|---|---|
| 1 | `_vrkm_module_params`, shipped `KERNEL_PARAMS` and mock sysfs readers | Nine readbacks: four exact, three boolean, one bracketed policy and `kernel.watchdog`. |
| 5 | `_vrk_param_rejects`, synthetic boot logs (managed IOMMU rejection, active quoting, filesystem complaint, `6.18` raw `split_lock_detect` + splash, raw `split_lock_detect` alone) | `FAIL`, `WARN`, ignored complaint, `KPARAM_RAW_READ` + unrelated `INFO`, `KPARAM_RAW_READ` `INFO` + clean scan. |
| 4 | `_kp_last` *(new in `7.312.0`)*: single match, duplicate identical token (`32`-field entry), trailing override (`iommu=off` / `iommu.passthrough=0` / `amd_pstate=passive`), absent token | `rc 0` (pass), `rc 0` (pass), `rc 2` + overriding token printed (`FAIL` in `--verify`, exit `10` in `--check`), `rc 1` (missing). |
| 2 | `_vsb_entry_read` and `_ry_sourced_var` *(new in `7.312.0`)*: valid `32`-field Type #1 entry vs empty/mixed `linux`+`uki` entry; `bash`-valid `cpupower` file vs trailing syntax error | `linux` type vs `none`/`mixed` (`FAIL`); exact `bash` value vs syntax `FAIL`. |
| 3 | `_vre_swap`: empty `/proc/swaps`, swapfile only, `zram0` active | `WARN`, `INFO`, `OK`. |
| 3 | `_vre_envvars`: `MANGOHUD` missing, `0`, `1` | `WARN`, `FAIL`, `OK`. |
| 3 | `_vrsv_wifi_powersave`: empty output, `off`, `on` (expected `NM_WIFI_POWERSAVE=2`) | `INFO`, `OK`, `WARN`. |
| 5 | `_vrsv_live_conf`: `logind` unreadable, `ignore`, `poweroff`; active `resolved` with `yes` or `no` | `INFO`, `OK`, `WARN`, two `WARN`, two `OK`. |
| 6 | `_vsc_check_one`: byte match, changed text, NUL-padded size mismatch, `sudo` lapse, symlink, unreadable | `OK`, `MISMATCH`, `MISMATCH` despite equal string hash, `WARN` (`rc 2`), `FAIL`, `FAIL`. |
| 4 | `_ry_do_check`: clean state, preflight `ERR_NO_DATA`, inactive `systemd-resolved`, drift before failed probe | Exit `0`, exit `3`, exit **`10`**, exit `10`. |

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="reproduction"></a>

## 10. Reproduction and test boundaries

<a id="sec-10a"></a>

### 10a. Inputs, isolating the generators and measuring bytes

[high] Both `7.311.0` and `7.312.0` scripts were fetched directly at their pinned 40-character GitHub commit SHAs, verified by SHA-256 against §0b, syntax-checked with `fish --no-config --no-execute` and executed in isolated non-root `fish` fixtures.

1. Work as an unprivileged user in an empty temporary directory with `fish --no-config`. Confirm the SHA-256 of both scripts against §0b (`d469d26f…` and `76de8041…`).
2. Extract only the embedded destination lists, profile constants, `_ir_validate_*` validators, `_content_*` generators, `_ry_get_file_content`, `_dst_key`, JSONL helpers and hook-order checker. Never source the full script, strip its entry guard or invoke deployment hooks.
3. Set `HOME=/home/fixture` and `_ROOT_UUID=12345678-1234-1234-1234-123456789abc`. Run the five installer and three verifier `_ir_validate_*` validators unchanged; shipped values return `0` with empty stderr.
4. Within the `# ── EMBEDDED CONFIG: DESTINATIONS` region (`I627–684`, `V427–483`), the installer declares **47** `set -g` constants and the verifier **43**; all **42** shared constants are equal. Across top-level header globals, `VERSION` moved from `7.311.0` to `7.312.0` and both scripts added `_RY_ON_HUP`.
5. Render all 18 files (`SYSTEM_DESTINATIONS` then `USER_DESTINATIONS`) directly via `>` redirection into files named after `_content_fn_for $dst` (command substitution strips trailing newlines and invalidates byte counts).
6. Diff every rendered installer file against its verifier counterpart (`0` byte differences across all 18 files in `7.312.0`) and against the `7.311.0` outputs (`0` byte differences under default `BLACKLIST_AMDXDNA=false`; `-7 B` on `_content__etc_modprobe.d_60-ry-modules.conf` under `BLACKLIST_AMDXDNA=true`).

| Digest method | `7.302.0` | `7.310.0` | `7.311.0` | `7.312.0` (default) |
|---|---|---|---|---|
| Total generated bytes | `6,229` | `6,258` | `6,314` | **`6,314`** |
| SHA-256 of sorted manifest | `b30d856bfa0582a2a3e749e79dead57fcf8b374e25d3a6f806210ce5bddfb52f` | `efa35485bd920440d8c459da9608dc2ec3292e837709521d97782a0be390a420` | `7fef0e02680e825f7ab9a733aa03e60db347380f13f55639f03631fa09e5c579` | **`7fef0e02680e825f7ab9a733aa03e60db347380f13f55639f03631fa09e5c579`** |
| SHA-256 of deployment-order stream | `9964a414979aaa65387540d47a3ec27c77e141b7fd00781efa475ed47e510051` | `48326246ebd711abaad92f615bed41c5d84bb3eaf945494d41b41240496e1019` | `89ac55f0584dcf7e199c6992565c47a7d9bec1ec19dab7c9cb64a183ff85888f` | **`89ac55f0584dcf7e199c6992565c47a7d9bec1ec19dab7c9cb64a183ff85888f`** |

<a id="sec-10b"></a>

### 10b. Reproduction commands

This self-contained `fish` block requires only local clones of `ry-install` and `ry-verify` under `~/src` containing the pinned `7.312.0` objects. It extracts the embedded constants and generators with `awk` (`mawk` and `gawk` compatible), renders all 18 files in a temporary directory, prints total bytes plus both SHA-256 digests, diffs the two trees and removes the temporary workspace.

```fish
begin
    set -l work (mktemp --directory)
    set -l take '
        fn { print; if (/^end/) fn = 0; next }
        /^# ── EMBEDDED CONFIG: DESTINATIONS/ { region = 1 }
        /^# ── RUNTIME INIT/ { region = 0 }
        more || /^set -g EXIT_/ || (region && /^set -g /) { print; more = /\\\\$/; next }
        /^function (_content_[^ ]*|_ry_get_file_content|_dst_key|_json_str|_jsonl_write|_log) / { print; fn = !/; end( #.*)?$/ }'
    set -l render '
        set -g HOME /home/fixture
        set -g _ROOT_UUID 12345678-1234-1234-1234-123456789abc
        source $argv[1]; and mkdir $argv[2]; or exit 1
        for dst in $SYSTEM_DESTINATIONS $USER_DESTINATIONS
            set -a names (_content_fn_for $dst)
            _ry_get_file_content $dst > $argv[2]/$names[-1]; or exit 1
        end
        cd $argv[2]
        printf "%s files, %s bytes\n" (count $names) (cat $names | wc -c | string trim)
        printf "manifest %s\n" (sha256sum (printf "%s\n" $names | env LC_ALL=C sort) | sha256sum | string sub --length 64)
        printf "stream   %s\n" (cat $names | sha256sum | string sub --length 64)'
    for pin in ry-install:82d7513c05cd9b9bd527f99461a3b078e2c1503b ry-verify:b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359
        set -l p (string split : $pin)
        git -C "$HOME/src/$p[1]" show $p[2]:$p[1].fish | awk "$take" > "$work/$p[1].fish"
        echo "$p[1] $pipestatus"
        fish --no-config -c "$render" "$work/$p[1].fish" "$work/$p[1]"
    end
    diff --recursive "$work/ry-install" "$work/ry-verify"; and echo 'both scripts render the same 18 files (6,314 bytes)'
    rm -rf "$work"
end
```

<a id="sec-10c"></a>

### 10c. Test inventory and exceptions

| Scope | Verified result on `7.312.0` (`fish 3.6.0` + `mawk 1.3.4` in this review; `7.311.0` baseline across `fish 3.6.0`–`4.10.0`) | Excluded from the result |
|---|---|---|
| Isolated generators (`§10b`) | `18` files, `6,314 B` from each `7.312.0` script (`0` diffs between `ry-install` and `ry-verify`; `0` diffs vs `7.311.0` default; `166 B` vs `173 B` on file 15 with `BLACKLIST_AMDXDNA=true`). Both digests match §10a. | Production preflight, privileged filesystem writes and live service hooks |
| Validation and UTF-8/PUA negative controls | Shipped arrays return `0`. Extra `ENV_VARS` item, `PKGS_ADD`∩`PKGS_DEL` overlap, invalid `NM_WIFI_BACKEND`, quotes/backslashes/`$`/control bytes, invalid UTF-8, Unicode noncharacters (`U+FDD0`, `U+FFFE`) and PUA codepoints in `ENV_VARS` all exit `3` (`I813–835`, `V588–610`); missing `_ROOT_UUID` returns generator `12`. | Full process logging and live `environment.d` daemon reload |
| Hook ordering (`_vmh_order_checks`) | `0` errors on shipped 11-hook order, `2` with `sd-vconsole` before `systemd`, `4` with the two swapped (`I1689–1711`). | Live initramfs image unpacking |
| Boot-entry and override parsers (`7.312.0`) | `_kp_last` (`V1235`), `_vsb_entry_read` (`V1491`) and `_ry_sourced_var` (`V1140`) verified on valid `32`-field entries, trailing override tokens, stale/dual `root=UUID=` lines, dropped `none`/`mixed` entries and malformed `bash` syntax (§9d). | Real VFAT ESP permissions and UEFI NVRAM `@saved` boot selection |
| Supplemental §7b and §3d `awk` calculators | §7b entry scanner (`18` synthetic BLS files across CR/LF/CRLF, repeats, dual `root=` and overrides) and §3d frame-time tail calculator (`40` synthetic CSV traces) verified cleanly under `mawk 1.3.4` (as well as `gawk` in `7.311.0`). | Display-side photodiode latency or missed-refresh hardware capture |
| `systemd-boot-manager 26-1` inspection | Unpacked `26-1` (`fbc4de66…`, `sdboot-manage` SHA-512 `17bf6ef28fbe`) diffed line by line against `25-1` (`b2604fba8b80`): confirmed identical `32`-field append, `REMOVE_EXISTING=yes` wipe, stale-`root=` append, `linux-cachyos-eac` skip and `ls -A` check, plus new `systemd-analyze compare-versions` `bootctl update` skip and `is_mkinitcpio_installed()` guard. | Live UEFI capsule boot under `systemd 263-1` |
| Every `fish` block in `README.md` and `§§0d–10b` | Every fenced `fish` block across `README.md` and `cachyos-tuning-audit.md` passed `fish --no-config --no-execute` with zero warnings or errors. | Execution against physical `gfx1151` / `MT7925` / `RTL8127` hardware |

*(Prior `7.311.0` container and EFI VM findings—covering `sdboot-manage` `21-1` through `25-1`, `pacman -Syu linux-cachyos-lts` entry regeneration, `bootctl set-timeout 10` / `set-oneshot` menu behavior and `ry-install --install-file /etc/nftables.conf` table flushing—remain valid and are retained by reference from [`7.311.0` §10c](https://github.com/ryanmusante/cachyos-tuning-audit/blob/46092d895650e488e1e8788167e5b05616d7fab7/cachyos-tuning-audit.md#reproduction).)*

To count `fish` function definitions accurately in `7.312.0`, match `^function [A-Za-z0-9_.-]+([[:space:];]|$)` at column zero (`290` in `ry-install.fish`, `217` in `ry-verify.fish`); a bare `^function ` regex matches two extra embedded `awk` helper lines (`function word(...)` and `function undo()`) inside `_ry_sourced_var` at `V1146` and `V1151`.

<a id="sec-10d"></a>

### 10d. Publication checks

Verify hierarchical headings outside fenced blocks, Table of Contents order and link parity, Reference Index completeness and alphabetical sort order, every local Markdown anchor (including all 13 legacy HTML anchors) and cross-file link, every finding ID (`A1`–`A6`, `T0`–`T5`, `G-1`–`G-40`), every `I<line>` and `V<line>` reference against the pinned `7.312.0` files, `fish --no-config --no-execute` syntax on every fenced `fish` block, Markdown pipe-table column symmetry and separator placement, zero graphical or box-drawing blocks, byte-for-byte integrity of all 18 generated bodies in §8e, version parity across `README.md`, `CHANGELOG.md` and `cachyos-tuning-audit.md` and final ZIP archive member integrity.

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="contract"></a>

## 11. Scope and review contract

<a id="sec-11a"></a>

### 11a. Boundaries

This audit and its verification procedures cover the Beelink GTR9 Pro v2.2 profile in §0, including the 15 system and three user managed destinations, the `systemd-boot` path, independent recovery requirements, the `ry-install` / `ry-verify` `7.312.0` pair, post-boot correlation via `gtr9-postboot-log-analysis` `7.42.0` and per-title `3440 × 1440` `60 Hz` gaming test gates. Unrelated dotfiles, editors, credentials, general off-host backup architecture, other operating systems, multi-user deployments, laptops, UKIs and BIOS SPI flashing procedures are outside scope.

Keep the deliberate owner decisions in `T5` visible. Preserve closed questions alongside the evidence threshold required to reopen them.

<a id="sec-11b"></a>

### 11b. What every revision must deliver

1. Record full 40-character commit IDs, source and archive SHA-256 digests, version strings, check dates and actual local evidence. Separate current verified observations, dated historical reports and unresolved host items. Inspect every companion script and documentation surface (`README.md`, `CHANGELOG.md` and `README.pdf`), dating changes by the commit that shipped them.
2. Return the findings matrix grouped by `T0`–`T5` (`KEEP`, `TUNE`, `FIX` or `UNCERTAIN`), rating impact and risk independently, alongside the ordered §6 exposure review and per-tier plus overall verdicts (`FAIL` requires a demonstrated blocking defect; never claim host deployment success from a documentation audit).
3. For every `FIX` or `TUNE`, state before/after values, owning globals or functions (`I<line>`, `V<line>`), operational tier, reconciliation class (§8f), verifier coverage, count literals and generated-byte deltas (even when `0 B`).
4. Re-evaluate counts and ordered arrays under `fish --no-config`, render all 18 files from both scripts, compare complete byte streams and exercise negative controls plus both `--verify` and `--check` code paths.
5. Return the complete gaming uplift matrix (`G-1`–`G-40`) and rate every managed kernel option, sysctl, variable and configuration file against a current primary source (§4g), following the §3d fixed-`60 Hz` measurement protocol.
6. Track differing upstream versions by repository tier (`generic`, `v3`, `v4`, `znver4`) and date. Contemporary upstream source outranks older issue comments for code behavior; local host measurement outranks both for deployed state. Preserve historical `CHANGELOG.md` entries intact.
7. Maintain the ordered Table of Contents (`#toc`), uniform section/subsection numbering (`0a`–`13c`), three-part Reference Index (`#index`) and all §10d publication checks after assembly.

<a id="sec-11c"></a>

### 11c. Change accounting for this edition

| Finding / Area | Guidance in `7.311.0` r2 → guidance in `7.312.0` | Script and verifier implications | Count and generated-byte effect |
|---|---|---|---|
| `A5`, `G-24` | `7.4.0` on `znver4` or `7.3.11-rc1` review patch; `linux-cachyos-eac` still affected → **Linux `7.3.11` released** (`2026-12-23`), `znver4` at `7.4.0-4` (`eac` `7.4.0-3`) and `v3` at `7.4.0-3` (`eac` `7.4.0-2`); `generic`/`v4` still `7.3.9-1`. | None. Neither script enforces a kernel floor. | None, `0 B`. |
| `T4-9`, `§4a` | Inspect for `systemd-boot-manager 25-1` → update to **`26-1`** (`17bf6ef28fbe`: skips redundant `bootctl update`, `initramfs` dep, same `32`-field and dual-`root=` logic). | `ry-verify` `7.312.0` adds `_vsb_entry_read`, `_vsb_entry_gap`, final `root=UUID=` check and `_kp_last` override check; `ry-install` adds `_pbs_check_kernels` (exit `4`). | None, `0 B`. |
| `T4-4`, `§6a`, `§9c` | Live `inet filter input` `policy drop` check; `--check` ignores `systemd-resolved` active state → **`7.312.0` rejects dormant `inet filter` tables**, masks `ufw` only after live + enabled `nftables` and exits `10` in `--check` when `systemd-resolved` is inactive or a cmdline token is overridden. | Implemented in `I3161–3279`, `V1761`, `V2170`, `V2267`, `V3219`. | None, `0 B` default (`-7 B` on file 15 only if `BLACKLIST_AMDXDNA=true`). |
| `G-34`–`G-40`, `§3e` | 33 gaming candidates → **40 candidates** adding `AMD-Vi PerfOpt`, BIOS `120 W` `Auto` vs `85 W` reconciliation, dual-CCD `PROTON_CPU_TOPOLOGY`, live `/dev/ntsync` FD check, `FSR 4.1.1 int8`, `vkd3d-proton 3.2` UMA `no_upload_hvv` and KWin `6.8.4` direct scanout + Steam launch recipes. | Reversible host reads and per-title Steam launch options only (`T5` respected). | None, `0 B`. |

**Disposition of companion defects noted in `7.311.0` (and new `7.312.0` notes) [high].** Recorded for companion maintenance; none requires a change on the deployed machine.

- **Fixed in `7.312.0`:** Both companion changelogs corrected the historical dates for the governor's temporary return to `performance` (`7.209.0`, `2026-09-20`) and the initial `performance` / `high` move (`7.128.0`, `2026-07-20`). `ry-install/README.md` (`L314`) also removed the outdated claim that non-`4.0.0` FSR 4 versions require OptiScaler.
- **Still open in `7.312.0`:**
  - Both scripts still render and require `DEFAULT_ENTRY="manual"` (`I641`, `I1808`, `V441`, `V1372`), which `sdboot-manage` `21-1` through `26-1` ignore (`ry-install/README.md` `L201` documents that `21` to `25` ignore it—update `25` → `26`).
  - `_vsb_esp_layout` (`V1341`) still prints `ESP layout: ESP at /boot, no XBOOTLDR` when `/boot` is a symlink to the ESP mount point (the symlink false-error itself is fixed; the verdict is right).
  - `_post_modprobe` (`I4433`) still prints `No initramfs rebuild needed for this file`, which holds for the shipped comment-only file but understates early-userspace `modconf` embedding if directives are added (§8f).
  - `ry-install/README.md` (`L314`) still gives `PROTON_FSR4_UPGRADE=4.0.0` as an example pin, which fails on `gfx1151` without native FP8 (§3c).
  - Comments at `I660`, `V460` and `V2412`, plus `ry-verify/README.md` (`L121`), still tie global `dynamic_epp` only to Linux `7.1–7.2`, omitting `6.18.52+` LTS (`T0-6`, §4b).
- **New `7.312.0` repository observations:**
  - `ry-install`'s Git tag `ry-install` points to older commit `ec412a554184`, whereas `ry-verify`'s tag `ry-verify` matches `HEAD` (`b179ac7684b4`).
  - `ry-install.fish` (`I201`) checks `command -q sh` at startup (exit `3`), while `ry-verify.fish` has no matching `sh` gate (though `_ry_sourced_var` invokes `bash` when present).
  - `ry-install/README.md` (`L349`) links `https://github.com/ryanmusante/gtr9pro-bios-reference` (HTTP 301 redirect) instead of the canonical `gtr9-pro-bios-reference` slug.
  - Optional repository parity note: `cachyos-tuning-audit` remains the only project repository in the owner's 25-repository catalog without a standalone `LICENSE` file (`ry-install`, `ry-verify` and `gtr9-postboot-log-analysis` use `MIT`). No extra file was added in this archive to preserve the strict three-file repository layout.

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="source-register"></a>

## 12. Sources

Primary evidence is linked inline at each claim. All online repository, mirror, kernel, firmware and GitHub API checks were re-executed on **`2026-12-25`** unless an explicit earlier capture date is stated. Historical host readings come from prior audit editions ([`7.311.0` r2](https://github.com/ryanmusante/cachyos-tuning-audit/tree/46092d895650e488e1e8788167e5b05616d7fab7), [`7.310.0` r2](https://github.com/ryanmusante/cachyos-tuning-audit/tree/6360cb000e7518cd27c9184d2d5533a8bbfcbec9)).

**Previously unreachable sources verified live on `2026-12-25` (HTTP 200):**

- [AMD Ryzen AI Max+ 395 official specifications](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) (`55 W` default TDP, `45–120 W` cTDP, `100 °C` Tjmax, Radeon `8060S` `40` cores at `2,900 MHz`).
- [Vulkan `VkPresentModeKHR` reference](https://docs.vulkan.org/refpages/latest/refpages/source/VkPresentModeKHR.html) and [Khronos Vulkan specification](https://registry.khronos.org/vulkan/specs/latest/html/vkspec.html).
- GitHub REST API and web pages for [`ROCm/TheRock` #10703](https://github.com/ROCm/TheRock/issues/10703), [MangoHud #1794](https://github.com/flightlessmango/MangoHud/issues/1794), [`systemd` #37079](https://github.com/systemd/systemd/pull/37079), [`systemd` #33579](https://github.com/systemd/systemd/issues/33579), [`systemd` #33973](https://github.com/systemd/systemd/issues/33973) and [ROCm #6165](https://github.com/ROCm/legacy-rocm-build/issues/6165).

**Pages still blocked or unavailable on `2026-12-25`:**

| Page | Result on `2026-12-25` | Primary fallback used |
|---|---|---|
| `gitlab.freedesktop.org` (`drm/amd` and `mesa/mesa` work items) | Anubis v1.27.0 JS Proof-of-Work bot challenge | `2026-12-22` direct readings (§0d), upstream [`ChangeLog-7.3.11`](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.11) confirming `Closes: #6107` via `commit 8125240b6d69`, and [Mesa `26.3.3` release notes](https://docs.mesa3d.org/relnotes/26.3.3.html) |
| `wiki.nftables.org` workstation ruleset | Anubis JS Proof-of-Work bot challenge | [Gentoo](https://wiki.gentoo.org/wiki/Nftables/Examples) and [ArchWiki](https://wiki.archlinux.org/title/Nftables) examples (§4e), `nft(8)` (§6a) and `7.310.0` r2 reading |
| AMD EPYC 9005 UEFI tuning portal | HTTP 404 on `amd.com/en/developer/epyc-tuning-guides.html` | [Lenovo Press LP2210 5th Gen AMD EPYC (Zen 5) UEFI tuning guide](https://lenovopress.lenovo.com/lp2210-tuning-uefi-settings-5th-gen-amd-epyc-processor-servers) (`G-33`) |

| Question | Evidence to use | Verification |
|---|---|---|
| What changed across first-party GitHub repos? | [`ry-install` commits](https://github.com/ryanmusante/ry-install/commits/main/), [`ry-verify` commits](https://github.com/ryanmusante/ry-verify/commits/main/) and [`gtr9-postboot-log-analysis` commits](https://github.com/ryanmusante/gtr9-postboot-log-analysis/commits/main/). | Match §0b SHA-256 digests, then run §10b and §7h. |
| How are boot entries produced and verified? | `systemd-boot-manager 26-1` in §0c, version matrix in §4a, [`systemd-boot(7)`](https://man.archlinux.org/man/systemd-boot.7.en) and `ry-verify` `7.312.0` (`V1491–1697`). | Inspect installed manager SHA-512, presets, custom entries and options with §§7a–b. |
| Which kernel and graphics stack behavior applies? | [`kernel.org` releases](https://www.kernel.org/), driver sources in §§3–4 and [Mesa release notes](https://docs.mesa3d.org/relnotes.html) (`chaotic-cx/mesa-mirror` `26.3.3` blobs verified against upstream GitLab; `linux-firmware` `20261124`/`20261224` blobs verified directly on `gitlab.com`). | Distinguish repository tier, installed package and booted kernel via §§7a, 7c–d and 7g. |
| Did a gaming tweak improve frame times or latency? | Only paired local raw-CSV captures meeting §3d at fixed `60.000 Hz` (`16.667 ms`). | Run the §3d `awk` tail calculator and record all paired metrics. |

[↑ Table of contents](#toc) · [Reference index](#index)

<a id="index"></a>

## 13. Index

<a id="sec-13a"></a>

### 13a. Advisories, tier findings and gaming candidates

#### Advisories (`A1` to `A6`) and tier findings (`T0` to `T5`)

| ID | Scope | Status / Call | Primary audit and host-probe sections |
|---|---|---|---|
| `A1` | PCIe ASPM link verification (`ASPM Disabled`) | `KEEP` (answered by `T0-2`) | [§2a](#sec-2a), [§2b](#sec-2b), [§7c](#sec-7c) |
| `A2` | Installed `proton-cachyos-slr` and active per-title Steam tool | `UNCERTAIN` (host read) | [§2a](#sec-2a), [§2b](#sec-2b), [§3b.3 (`G-14`)](#g-11-20), [§7a](#sec-7a) |
| `A3` | Post-login `7.312.0` `ry-verify --verify` + `build_report.py` `7.42.0` baseline | `UNCERTAIN` (host read) | [§2a](#sec-2a), [§2b](#sec-2b), [§7h](#sec-7h), [§9](#coverage) |
| `A4` | Live `GC 11.5.1` MES (`0x96`) and KIQ (`0x75`) firmware readback | `UNCERTAIN` (host read) | [§2a](#sec-2a), [§2b](#sec-2b), [§4d](#sec-4d), [§5b](#sec-5b), [§7d](#sec-7d) |
| `A5` | `gfx1151` second graphics pipe (`gfx_0.1.0`) hang on `7.3.0–7.3.10` and `7.4-rc` | `FIX` (`7.4.0+` / `7.3.11+` / `6.18` LTS) | [§0d](#sec-0d), [§2a](#sec-2a), [§2b](#sec-2b), [§3b.4 (`G-24`)](#g-21-26), [§7d](#sec-7d) |
| `A6` | DCN 3.5.1 `0x08000800` hard reset two seconds after display power-off | `UNCERTAIN` (host journal check) | [§2a](#sec-2a), [§2b](#sec-2b), [§7d](#sec-7d) |
| `T0-1` | Historical idle `turbostat` power (`21.33 / 21.69 W` package) | `KEEP` | [§2b](#sec-2b), [§7d](#sec-7d) |
| `T0-2` | Historical `lspci` `ASPM Disabled` across all links | `KEEP` | [§2b](#sec-2b), [§2e (`T3-4`)](#sec-2e), [§7c](#sec-7c) |
| `T0-3` | Historical `ext4` root filesystem observation | `KEEP` | [§2b](#sec-2b), [§2f (`T4-10`)](#sec-2f), [§7a](#sec-7a) |
| `T0-4` | `k10temp` `Tctl` channel and `0400` RAPL `energy_uj` mode | `KEEP` | [§2b](#sec-2b), [§2d (`T2-3`)](#sec-2d), [§6b](#sec-6b), [§7d](#sec-7d) |
| `T0-5` | `/proc/net/softnet_stat` zero drops and squeezes across 32 CPUs | `KEEP` | [§2b](#sec-2b), [§7e](#sec-7e) |
| `T0-6` | `dynamic_epp` (`6.18.52+` LTS, `7.1–7.2`; removed in `7.3`) and `performance` EPP | `KEEP` | [§2b](#sec-2b), [§4b](#sec-4b), [§7c](#sec-7c), [§11c](#sec-11c) |
| `T0-7` | Historical `.ry.bak` and `.ry.orig` backup file counts | `KEEP` | [§2b](#sec-2b), [§2f (`T4-11`)](#sec-2f), [§7f](#sec-7f) |
| `T0-8` | Historical `wlan0` Wi-Fi route, downed `10GbE` links and router DoT | `KEEP` | [§2b](#sec-2b), [§3b.2 (`G-8`)](#g-6-10), [§6a](#sec-6a), [§7e](#sec-7e) |
| `T1` (`T1-1`–`T1-5`) | User session: 21 MangoHud keys, retired Wayland/FSR 4 globals, unbacked user files | `PASS` (`KEEP`) | [§2a](#sec-2a), [§2c](#sec-2c), [§7g](#sec-7g), [§8e (`16`–`18`)](#file-16) |
| `T2` (`T2-1`–`T2-8`) | System config: `nftables` drop order, RAPL `0400`, `amd_pstate`, `zram` swappiness | `PASS` (`KEEP` / `T2-5` `UNCERTAIN`) | [§2a](#sec-2a), [§2d](#sec-2d), [§4e](#sec-4e), [§7e](#sec-7e), [§7f](#sec-7f) |
| `T3` (`T3-1`–`T3-7`) | Kernel command line: 15 options, `max_cstate=1`, `fsck.mode=force`, ASPM, `nowatchdog`, `_kp_last` | `PASS` (`KEEP`) | [§2a](#sec-2a), [§2e](#sec-2e), [§4c](#sec-4c), [§7b](#sec-7b), [§7c](#sec-7c), [§9a](#sec-9a), [§9b](#sec-9b) |
| `T4` (`T4-1`–`T4-11`) | Boot, recovery and firewall: `sdboot-manage 26-1`, `REMOVE_EXISTING`, `ufw` handoff, backups | `PASS-WITH-FIXES` (`T4-9`, `T4-11` `FIX`) | [§2a](#sec-2a), [§2f](#sec-2f), [§4a](#sec-4a), [§6a](#sec-6a), [§7b](#sec-7b), [§7f](#sec-7f), [§8g](#sec-8g) |
| `T5` | Protected owner decisions and retirement checks | `PASS` (`KEEP`) | [§2a](#sec-2a), [§2g](#sec-2g), [§3f](#sec-3f), [§11a](#sec-11a) |

#### All 40 gaming and performance candidates (`G-1` to `G-40`)

| ID | Candidate lever | Tier | Analysis and protocol | Host probe / launch recipe |
|---|---|---|---|---|
| `G-1` | `85 W` SPL/fPPT/sPPT power budget | `T0` / BIOS | [§3b](#sec-3b), [§3b.1](#g-1-5) | [§7d](#sec-7d) |
| `G-2` | `32 GiB` UMA reservation and dynamic TTM GTT | `T5` | [§3b](#sec-3b), [§3b.1](#g-1-5) | [§7d](#sec-7d) |
| `G-3` | `zram`, `vm.swappiness` (`100` vs `150`), PSI and `systemd-oomd` | `T0` → `T2` | [§3b](#sec-3b), [§3b.1](#g-1-5), [§4e](#sec-4e) | [§7e](#sec-7e) |
| `G-4` | `mitigations=off` (blocked pending risk acceptance) | `T5` | [§3b](#sec-3b), [§3b.1](#g-1-5), [§6b](#sec-6b) | [§7c](#sec-7c) |
| `G-5` | `pp_power_profile_mode` vs `GPU_DPM_LEVEL=high` | `T5` | [§3b](#sec-3b), [§3b.1](#g-1-5) | [§7d](#sec-7d) |
| `G-6` | `RADV_PERFTEST=nggc,nircache` vs per-title `RADV_DEBUG=nonggc` | `T1` | [§3b](#sec-3b), [§3b.2](#g-6-10), [§4g](#sec-4g) | [§3e](#sec-3e), [§7g](#sec-7g) |
| `G-7` | Vulkan swapchain presentation mode (`FIFO` vs `Mailbox`) | `T1` | [§3b](#sec-3b), [§3b.2](#g-6-10) | [§3e](#sec-3e), [§7g](#sec-7g) |
| `G-8` | Wired `RTL8127` 10GbE vs `MT7925` Wi-Fi 7 MLO path | `T0` / host | [§3b](#sec-3b), [§3b.2](#g-6-10) | [§7e](#sec-7e) |
| `G-9` | Raw per-frame MangoHud CSV logging (`Left Shift + F2`) | `T0` / `T1` | [§3b](#sec-3b), [§3b.2](#g-6-10), [§3d](#sec-3d) | [§3c](#sec-3c), [§7g](#sec-7g) |
| `G-10` | `MANGOHUD_DLSYM=1` (superseded for Vulkan, harmless) | `T1` | [§3b](#sec-3b), [§3b.2](#g-6-10), [§4g](#sec-4g) | [§3c](#sec-3c), [§7g](#sec-7g) |
| `G-11` | Transparent Huge Pages (`always` CachyOS default) | `T5` | [§3b](#sec-3b), [§3b.3](#g-11-20), [§3g](#sec-3g) | [§3c](#sec-3c) |
| `G-12` | Single-file Mesa Fossilize shader cache and `16G` limit interaction | `T0` / `T1` | [§3b](#sec-3b), [§3b.3](#g-11-20), [§4g](#sec-4g) | [§3b.3 PID check](#g-11-20) |
| `G-13` | PipeWire quantum (`pw-top` XRUN gate before `256` quantum test) | `T1` → `T2` | [§3b](#sec-3b), [§3b.3](#g-11-20) | [§3c](#sec-3c) |
| `G-14` | `proton-cachyos-slr` (`1:11.0.20261204-1`) version and Steam tool selection | `T0` / host | [§3b](#sec-3b), [§3b.3](#g-11-20), [`A2`](#sec-2b) | [§7a](#sec-7a) |
| `G-15` | `gamescope 3.17.4-2` nested `21:9` FSR 1.0 upscaling | `T1` | [§3b](#sec-3b), [§3b.3](#g-11-20), [§3c](#sec-3c) | [§3e](#sec-3e) |
| `G-16` | Linux `7.2+` `llc_balancing` L3 core locality (`≤ 6` threads) | `T1` | [§3b](#sec-3b), [§3b.3](#g-11-20) | [§7c](#sec-7c) |
| `G-17` | `amdgpu.ppfeaturemask` OverDrive bitmask (left unset) | `T3` | [§3b](#sec-3b), [§3b.3](#g-11-20) | — |
| `G-18` | Single `60 Hz` frame-rate limiter discipline (`16.667 ms`) | `T1` | [§3b](#sec-3b), [§3b.2](#g-6-10), [§3b.3](#g-11-20) | [§3e](#sec-3e) |
| `G-19` | Per-executable Mesa `.drirc` configuration rule | `T1` | [§3b](#sec-3b), [§3b.3](#g-11-20) | — |
| `G-20` | `amdgpu.sg_display=0` scatter/gather flicker diagnostic | `T3` | [§3b](#sec-3b), [§3b.3](#g-11-20) | — |
| `G-21` | `amd_pstate.epp_boost` (unmerged upstream; monitor only) | Upstream | [§3b](#sec-3b), [§3b.4](#g-21-26) | [§7c](#sec-7c) |
| `G-22` | RADV Wave32 ray-tracing shaders (default in Mesa `26.0+`) | Upstream | [§3b](#sec-3b), [§3b.4](#g-21-26) | — |
| `G-23` | `amd_pstate_floor_freq` / `floor_count` CPPC priority controls | `T0` / `T2` | [§3b](#sec-3b), [§3b.4](#g-21-26) | [§7c](#sec-7c) |
| `G-24` | Disabling `gfx1151` second graphics pipe (`gfx_0.1.0`) in `7.3.11` and `7.4.0` | `T0` / kernel | [§3b](#sec-3b), [§3b.4](#g-21-26), [`A5`](#sec-2b) | [§7d](#sec-7d) |
| `G-25` | `dmemcg-booster` / `plasma-foreground-booster` (reverted; GTT lacks `dmem`) | `T5` / `T2` | [§3b](#sec-3b), [§3b.4](#g-21-26) | [§3c](#sec-3c), [§7a](#sec-7a) |
| `G-26` | Per-title `RADV_FORCE_VRS=2x2` coarse shading trade-off | `T1` | [§3b](#sec-3b), [§3b.4](#g-21-26) | — |
| `G-27` | RADV `Anti-Lag 2` (`Mesa 26.3.3+`) and offline low-latency DXVK/vkd3d toggles | `T1` | [§3b](#sec-3b), [§3b.5](#g-27-33) | [§3e](#sec-3e) |
| `G-28` | `cachyos-znver4` (`x86_64_v4`) repository tier and kernel priority | `T0` / host | [§3b](#sec-3b), [§3b.5](#g-27-33), [§0d](#sec-0d) | [§7a](#sec-7a) |
| `G-29` | `amd-pmf` ACPI platform profile readback vs BIOS `85 W` limit | `T0` | [§3b](#sec-3b), [§3b.5](#g-27-33) | [§7c](#sec-7c) |
| `G-30` | Hardware `tsc` clocksource verification (without `tsc=reliable`) | `T0` | [§3b](#sec-3b), [§3b.5](#g-27-33), [§3g](#sec-3g) | [§7c](#sec-7c) |
| `G-31` | Contention-only `0.5 ms` EEVDF custom slice (`chrt -o -T 500000`) | `T1` | [§3b](#sec-3b), [§3b.5](#g-27-33) | [§3e](#sec-3e), [§7c](#sec-7c) |
| `G-32` | `gfx1151` `RLC_PG_DELAY_3` power-gating delay (`drm/amd #6293` monitor) | Upstream | [§3b](#sec-3b), [§3b.5](#g-27-33) | [§7d](#sec-7d) |
| `G-33` | `processor.max_cstate=1` vs BIOS `Global C-state Control` and boost headroom | `T5` | [§3b](#sec-3b), [§3b.5](#g-27-33), [`T3-1`](#sec-2e) | [§7c](#sec-7c) |
| `G-34` | Linux `7.4` `AMD-Vi PerfOpt` (`PerfOptEn`) iGPU DMA fast-path | `T0` / kernel | [§3b](#sec-3b), [§3b.6](#g-34-40), [§6a](#sec-6a) | [§6c](#sec-6c), [§7b](#sec-7b) |
| `G-35` | BIOS `Auto` (`120 W`) vs profile `85 W` SPL/PPT ceiling reconciliation | `T0` / BIOS | [§3b](#sec-3b), [§3b.6](#g-34-40), [§0a](#sec-0a) | [§7d](#sec-7d) |
| `G-36` | Zen 5 symmetric dual-CCD (`2 × 32 MiB` L3) `PROTON_CPU_TOPOLOGY` pinning | `T1` | [§3b](#sec-3b), [§3b.6](#g-34-40) | [§3b.3](#g-11-20), [§3e](#sec-3e), [§7c](#sec-7c) |
| `G-37` | Live `/dev/ntsync` open file-descriptor verification in Wine/game PIDs | `T0` / `T1` | [§3b](#sec-3b), [§3b.6](#g-34-40) | [§3b.3](#g-11-20), [§7c](#sec-7c) |
| `G-38` | Per-title `PROTON_FSR4_UPGRADE=1` (`FSR 4.1.1 int8`) at `3440 × 1440` | `T1` | [§3b](#sec-3b), [§3b.6](#g-34-40), [§3c](#sec-3c) | [§3e](#sec-3e), [§7g](#sec-7g) |
| `G-39` | `vkd3d-proton 3.2` UMA `VKD3D_CONFIG=no_upload_hvv` stall diagnostic | `T1` | [§3b](#sec-3b), [§3b.6](#g-34-40), [§4f](#sec-4f) | [§7d](#sec-7d) |
| `G-40` | KWin `6.8.4` Wayland fullscreen direct scanout and `> 2.1 GHz sclk` fault check | `T0` / `T1` | [§3b](#sec-3b), [§3b.6](#g-34-40), [§4g](#sec-4g) | [§7d](#sec-7d), [§7g](#sec-7g) |

<a id="sec-13b"></a>

### 13b. Managed configuration files (01 to 18)

All 18 files sum to **`6,314 B`** (`15` system destinations = `5,103 B`; `3` user destinations = `1,211 B`; manifest SHA-256 `7fef0e02680e825f…`, deployment stream SHA-256 `89ac55f0584dcf7e…`; [§8d](#sec-8d), [§10a](#sec-10a)).

| # | Managed path | Bytes | Generated body | Host probe | Verifier coverage |
|---:|---|---:|---|---|---|
| `01` | `/boot/loader/loader.conf` | 130 | [File `01`](#file-01) | [§7b](#sec-7b), [§7f](#sec-7f) | `_vsb_loader` ([§9a](#sec-9a)) |
| `02` | `/etc/kernel/cmdline` | 342 | [File `02`](#file-02) | [§7b](#sec-7b), [§7f](#sec-7f) | `_vsb_cmdline`, `_vrk_cmdline` ([§§9a–c](#sec-9a)) |
| `03` | `/etc/sdboot-manage.conf` | 502 | [File `03`](#file-03) | [§7b](#sec-7b), [§7f](#sec-7f) | `_vsb_sdboot` ([§9a](#sec-9a)) |
| `04` | `/etc/mkinitcpio.conf` | 248 | [File `04`](#file-04) | [§7b](#sec-7b), [§7f](#sec-7f) | `_vsb_mkinitcpio`, `_verify_static_syntax` ([§9a](#sec-9a)) |
| `05` | `/etc/systemd/resolved.conf.d/99-cachyos-resolved.conf` | 130 | [File `05`](#file-05) | [§7e](#sec-7e) | `_verify_static_system`, `_vrsv_chk_resolved` ([§§9a–c](#sec-9a)) |
| `06` | `/etc/systemd/logind.conf.d/99-cachyos-logind.conf` | 331 | [File `06`](#file-06) | [§7f](#sec-7f) | `_vss_logind`, `_vrsv_live_conf` ([§§9a–b](#sec-9a)) |
| `07` | `/etc/systemd/system/NetworkManager-dispatcher.service.d/logging.conf` | 219 | [File `07`](#file-07) | [§7e](#sec-7e) | `_vss_nmdispatch` ([§9a](#sec-9a)) |
| `08` | `/etc/NetworkManager/conf.d/99-cachyos-nm.conf` | 308 | [File `08`](#file-08) | [§7e](#sec-7e) | `_vss_nm`, `_vrsv_wifi` ([§§9a–b](#sec-9a)) |
| `09` | `/etc/iw-regdomain` | 88 | [File `09`](#file-09) | [§7e](#sec-7e) | `_vss_regdom`, `_vre_regdom` ([§§9a–b](#sec-9a)) |
| `10` | `/etc/bluetooth/main.conf` | 147 | [File `10`](#file-10) | [§7f](#sec-7f), [§7g](#sec-7g) | `_vss_bluetooth` ([§9a](#sec-9a)) |
| `11` | `/etc/nftables.conf` | 1,105 | [File `11`](#file-11) | [§7f](#sec-7f) | `_vss_nft`, `_vss_nft_load`, `_vrsv_chk_nftables` ([§§9a–c](#sec-9a)) |
| `12` | `/etc/default/cpupower-service.conf` | 124 | [File `12`](#file-12) | [§7c](#sec-7c) | `_verify_static_system`, `_vrk_cpu_state` ([§§9a–b](#sec-9a)) |
| `13` | `/etc/sysctl.d/95-ry-overrides.conf` | 411 | [File `13`](#file-13) | [§7e](#sec-7e) | `_vss_sysctl`, `_vre_sysctl_runtime` ([§§9a–b](#sec-9a)) |
| `14` | `/etc/udev/rules.d/99-ry-perf.rules` | 851 | [File `14`](#file-14) | [§7c](#sec-7c), [§7d](#sec-7d), [§7g](#sec-7g) | `_vss_udev`, `_vrk_gpu_state`, `_vrk_cpu_state` ([§§9a–b](#sec-9a)) |
| `15` | `/etc/modprobe.d/60-ry-modules.conf` | 167 | [File `15`](#file-15) | [§7c](#sec-7c) | `_vss_modprobe` ([§9a](#sec-9a)) |
| `16` | `~/.config/environment.d/10-environment.conf` | 428 | [File `16`](#file-16) | [§7g](#sec-7g) | `_verify_static_user`, `_vre_envvars` ([§§9a–b](#sec-9a)) |
| `17` | `~/.config/MangoHud/MangoHud.conf` | 521 | [File `17`](#file-17) | [§7g](#sec-7g) | `_verify_static_user` ([§9a](#sec-9a)) |
| `18` | `~/.config/wireplumber/wireplumber.conf.d/51-ry-bluez-roles.conf` | 262 | [File `18`](#file-18) | [§7g](#sec-7g) | `_vsu_wireplumber`, `_vre_bluez_roles` ([§§9a–b](#sec-9a)) |

<a id="sec-13c"></a>

### 13c. Alphabetical subject, parameter and symbol index

Entries are sorted strictly in case-insensitive alphanumeric order (ignoring leading `_` and formatting delimiters so internal script functions sort alongside `0`–`9` and `A`–`Z` terms, parameters, packages and hardware subsystems).

| Term, parameter or symbol | Category | Primary references |
|---|---|---|
| `0x08000800` (`system reset reason`) | Hardware / driver fault | DCN 3.5.1 display-off hard reset on Ryzen AI Max+ 395 (`drm/amd #6342`) · [`A6`](#sec-2b), [§7d](#sec-7d) |
| `30-zram.rules` | Vendor udev rule | Requests `vm.swappiness=150` and disables `zswap` on `zram0` init · [§2d (`T2-5`)](#sec-2d), [§3b.1 (`G-3`)](#g-1-5), [§4e](#sec-4e), [§7e](#sec-7e), [§8c](#sec-8c) |
| `70-cachyos-settings.conf` | Vendor sysctl file | Base CachyOS sysctl defaults (`vm.swappiness=100`, `kernel.nmi_watchdog=0`) · [§4e](#sec-4e), [§8c](#sec-8c) |
| `amd-pmf` (ACPI platform profile) | Kernel driver | Platform power slider readback (`/sys/class/platform-profile/...`) · [§3b.5 (`G-29`)](#g-27-33), [§7c](#sec-7c) |
| `amd-pstate-epp` / `amd_pstate=active` | Kernel parameter and driver | Autonomous CPPC scaling driver (`powersave` governor + `performance` EPP `0`) · [§2d (`T2-4`)](#sec-2d), [§2g (`T5`)](#sec-2g), [§4b](#sec-4b), [§4g](#sec-4g), [§7c](#sec-7c), [§8b](#sec-8b), [File `02`](#file-02) |
| `AMD-Vi PerfOpt` (`PerfOptEn`) | Linux `7.4` IOMMU feature | Automatic iGPU DMA fast-path (`commit b32ecac779bb`, `MMIO 016Ch` bit 27) on `identity` mode · [§3b.6 (`G-34`)](#g-34-40), [§6a](#sec-6a), [§6c](#sec-6c), [§7b](#sec-7b) |
| `amdgpu.dcdebugmask=0x800` | Diagnostic kernel parameter | Unadopted `16`th-option workaround reported for `0x08000800` display-off resets · [`A6`](#sec-2b) |
| `amdgpu.ppfeaturemask` | Diagnostic kernel parameter | OverDrive mask left unset on `gfx1151` (`UNCERTAIN` safety) · [§3b (`G-17`)](#sec-3b) |
| `amdgpu.sg_display=0` | Diagnostic kernel parameter | Symptom-gated scatter/gather display-flicker test · [§3b (`G-20`)](#sec-3b) |
| `amd_pstate.epp_boost` | Unmerged kernel proposal | Absent in Linux `7.3.11` and `7.4`; profile already sets `EPP=performance` · [§3b.4 (`G-21`)](#g-21-26), [§7c](#sec-7c) |
| `amdxdna` (`1022:17f0` XDNA 2 NPU) | Kernel driver and hardware | Kept eligible (`BLACKLIST_AMDXDNA=false`) under `iommu=pt` · [§0a](#sec-0a), [§2g (`T5`)](#sec-2g), [§4g](#sec-4g), [§6a](#sec-6a), [§7c](#sec-7c), [File `15`](#file-15) |
| `Anti-Lag 2` (`VK_AMD_anti_lag`) | Mesa / RADV extension | Native RADV implementation (`#16959` pacer stall fixed in Mesa `26.3.3`; old layer removed) · [§3b.5 (`G-27`)](#g-27-33), [§3e](#sec-3e) |
| Backups (`.ry.orig`, `.ry.bak`, `.ry.absent`) | Recovery mechanism | Centralized `~/ry-install/backups/` copies for four boot files + `/etc/fstab` and pre-`7.309.0` provenance · [§2f (`T4-11`)](#sec-2f), [§7f](#sec-7f), [§8g](#sec-8g) |
| BenQ PD3420Q (`3440 × 1440 @ 60.000 Hz`) | Target display | Fixed `16.667 ms` refresh interval (`25.000 ms` late-frame gate, no VRR) · [§0a](#sec-0a), [§3a](#sec-3a), [§3d](#sec-3d) |
| BIOS `GTRPRPI1001C` (`gtr9-pro-bios-reference 1.11.3`) | Firmware baseline | `32 GiB` UMA, `85 W` manual cap vs `120 W` `Auto` SPL/PPT, `TjMax 90 °C`, `Global C-state Control Auto` · [§0a](#sec-0a), [§0b](#sec-0b), [§3b.1 (`G-1`)](#g-1-5), [§3b.5 (`G-33`)](#g-27-33), [§3b.6 (`G-35`)](#g-34-40) |
| BlueZ (`5.88-1`) and WirePlumber (`0.5.21-1`) | Bluetooth audio stack | `AutoEnable=true`, `FastConnectable=true`, `ReconnectAttempts=3`, A2DP/BAP roles without HFP/HSP · [§2g (`T5`)](#sec-2g), [§4g](#sec-4g), [§7g](#sec-7g), [File `10`](#file-10), [File `18`](#file-18) |
| `btusb.enable_autosuspend=n` | Kernel parameter | Prevents `btusb` from enabling USB autosuspend at probe · [§4c](#sec-4c), [§4g](#sec-4g), [§7c](#sec-7c), [File `02`](#file-02) |
| `build_report.py` (`gtr9-postboot-log-analysis 7.42.0`) | Companion analyzer | Correlates `cachyos-bugreport.log` (`--bugreport`) with `ry-verify --verify` JSONL (`--check` rejected) · [§0b](#sec-0b), [§1b](#sec-1b), [§7h](#sec-7h) |
| `cachyos-eac.conf` / `eac-setup` | Boot entry and helper | Easy Anti-Cheat boot entry wiped by `REMOVE_EXISTING="yes"` (`iommu.passthrough=0` override) · [§0d](#sec-0d), [§2b (`A5`)](#sec-2b), [§2f (`T4-3`)](#sec-2f), [§4a](#sec-4a) |
| `cachyos-znver4` | Repository tier | Zen 4/5 `x86_64_v4` package tier (`linux-cachyos 7.4.0-4`, `Mesa 3:26.3.3-1`) · [§0c](#sec-0c), [§0d](#sec-0d), [§3b.5 (`G-28`)](#g-27-33), [§7a](#sec-7a) |
| `_chk_bash_syntax` | Verifier symbol | Bash syntax validator (`V1243`) · [§1b](#sec-1b), [§9a](#sec-9a) |
| `chrt -o -T 500000` (EEVDF custom slice) | Per-title launch wrapper | Inherited `0.5 ms` EEVDF slice (`util-linux 2.42+`, contention-only) · [§3b.5 (`G-31`)](#g-27-33), [§3e](#sec-3e), [§7c](#sec-7c) |
| `CONFIG_SCHED_BORE=y` | Kernel config | Burst-Oriented Response Enhancer layered on EEVDF (`1,000 Hz` tick) in `linux-cachyos` · [§3b.5 (`G-31`)](#g-27-33), [§4b](#sec-4b) |
| `cpupower.service` (`CPUPOWER_GOVERNOR=powersave`) | Managed service and file | Applies `powersave` governor across all 32 CPUs · [§2g (`T5`)](#sec-2g), [§7f](#sec-7f), [§8b](#sec-8b), [File `12`](#file-12) |
| `_csm_prepare_ufw_masking` | Installer symbol | `ufw.service` handoff and next-boot firewall gate (`I3195–3255`) · [§2f](#sec-2f) |
| `DEFAULT_ENTRY="manual"` | Superseded config key | Rendered in `/etc/sdboot-manage.conf` (`502 B`) and ignored by `sdboot-manage` `21-1`–`26-1` · [§2f (`T4-3`)](#sec-2f), [§4g](#sec-4g), [§11c](#sec-11c), [File `03`](#file-03) |
| `DXVK_LOG_LEVEL=none` | Managed `ENV_VARS` key | Suppresses DXVK log I/O (`3.2.1`); clear temporarily with `PROTON_LOG=1` · [§3c](#sec-3c), [§4g](#sec-4g), [File `16`](#file-16) |
| Exit codes (`0`, `1`, `2`, `3`, `4`, `5`, `10`, `128+N`) | CLI contract | `0` clean, `1` failure, `2` usage/root, `3` preflight/inconclusive, `4` boot-critical (`DO NOT REBOOT`), `5` lock, `10` `--check` drift · [§7h](#sec-7h), [§8g](#sec-8g), [§9c](#sec-9c) |
| `EXPECTED_SERVICES` (`5` units) | Profile array | `fstrim.timer`, `NetworkManager`, `cpupower`, `nftables`, `bluetooth` (active + enabled) · [§7f](#sec-7f), [§8a](#sec-8a), [§8c](#sec-8c), [§9b](#sec-9b) |
| `ext4` (`noatime,lazytime,commit=10`) | Filesystem policy | Applied to `/etc/fstab` `ext4` rows; raises power-loss journal window to `10 s` · [§2b (`T0-3`)](#sec-2b), [§2e (`T3-3`)](#sec-2e), [§2f (`T4-10`)](#sec-2f), [§4g](#sec-4g), [§6c](#sec-6c), [§7a](#sec-7a), [§8c](#sec-8c), [§8g](#sec-8g) |
| `fish` (`3.6+` / `4.10.0-1`) | Execution shell | Requires `regex-easyesc`, normal user invocation (`fish --no-config`), builtin unshadowing · [§0d](#sec-0d), [§1b](#sec-1b), [§7h](#sec-7h), [§8g](#sec-8g), [§10a](#sec-10a) |
| `fsck.mode=force` and `fsck.repair=yes` | Kernel parameters | Full boot-time filesystem check and unattended repair when `systemd-fsck` runs · [§2e (`T3-3`)](#sec-2e), [§4g](#sec-4g), [§6c](#sec-6c), [§7b](#sec-7b), [File `02`](#file-02) |
| `FSR 4.1.1 int8` (`PROTON_FSR4_UPGRADE=1`) | Per-title upscaler | RDNA 3.5 `int8` neural upscaler (`~3.0 ms` at `1440p`); avoid `4.0.0` FP8 and retired `PROTON_FSR4_RDNA3_UPGRADE` · [§2g (`T5`)](#sec-2g), [§3b.6 (`G-38`)](#g-34-40), [§3c](#sec-3c), [§3e](#sec-3e), [§11c](#sec-11c) |
| `_fstab_atomic_replace` | Installer symbol | Locale-safe `/etc/fstab` `ext4` rewriter and `findmnt --verify` gate (`I2874`) · [§1b](#sec-1b), [§8c](#sec-8c), [§8g](#sec-8g) |
| `gamescope` (`3.17.4-2`) | Micro-compositor | Nested FSR 1.0 upscaling (`MANGOHUD=0 gamescope --mangoapp`) and `HasCapSysNice()` queue fallback · [§0d](#sec-0d), [§3b.3 (`G-15`)](#g-11-20), [§3b.4 (`G-24`)](#g-21-26), [§3c](#sec-3c), [§3e](#sec-3e) |
| `gc_11_5_1_mes_2.bin` (`0x96`) and `gc_11_5_1_mes1.bin` (`0x75`) | GPU firmware | `GC 11.5.1` MES scheduler and KIQ images (identical across `20261019`, `20261124` and `20261224`) · [§0c](#sec-0c), [§0d](#sec-0d), [§2b (`A4`)](#sec-2b), [§4d](#sec-4d), [§5b](#sec-5b), [§7d](#sec-7d) |
| `gfx_0.1.0` (second `gfx1151` graphics pipe) | Kernel regression | Active in `7.3.0–7.3.10` and `7.4-rc`; disabled in Linux `7.3.11` and `7.4.0` (`commit 8125240b6d69`) · [§0d](#sec-0d), [§2b (`A5`)](#sec-2b), [§3b.4 (`G-24`)](#g-21-26), [§7d](#sec-7d) |
| `GPU_DPM_LEVEL=high` (`power_dpm_force_performance_level`) | GPU power policy | Pins Radeon `8060S` DPM state to `high` via `99-ry-perf.rules` · [§2g (`T5`)](#sec-2g), [§3b.1 (`G-5`)](#g-1-5), [§4g](#sec-4g), [§7d](#sec-7d), [§8b](#sec-8b), [File `14`](#file-14) |
| `GSK_RENDERER=gl` | Managed `ENV_VARS` key | Selects GTK 4 OpenGL renderer (`gtk4 1:4.24.2-1`) · [§4f](#sec-4f), [§4g](#sec-4g), [File `16`](#file-16) |
| `_hand_sudo` | Shared symbol | `LC_ALL=C.UTF-8` wrapper protecting `sdboot-manage` in multibyte locales (`I1755`, `V1536`) · [§1a](#sec-1a), [§1b](#sec-1b), [§4a](#sec-4a), [§9a](#sec-9a) |
| `iommu=pt` and `iommu.passthrough=0` | Kernel parameters | Passthrough DMA default (`identity` domain; paired with `AMD-Vi PerfOpt` on `7.4`, overridden by `eac-setup`) · [§2e (`T3-5`)](#sec-2e), [§3b.6 (`G-34`)](#g-34-40), [§4a](#sec-4a), [§4g](#sec-4g), [§6a](#sec-6a), [§7b](#sec-7b), [File `02`](#file-02) |
| `ipv6.disable=1` | Kernel parameter | Disables IPv6 protocol stack in `af_inet6` · [§4c](#sec-4c), [§4g](#sec-4g), [§7c](#sec-7c), [§8g](#sec-8g), [File `02`](#file-02) |
| `kernel.nmi_watchdog=0` and `nowatchdog` | Sysctl and kernel parameter | Disables hard (NMI) and soft lockup detectors (`/proc/sys/kernel/watchdog = 0`) · [§2e (`T3-7`)](#sec-2e), [§4c](#sec-4c), [§4g](#sec-4g), [§7c](#sec-7c), [§7e](#sec-7e), [File `02`](#file-02), [File `13`](#file-13) |
| `_kp_last` | Verifier symbol | Trailing kernel-parameter override detector (`V1235`) · [§1b](#sec-1b), [§2e](#sec-2e), [§4a](#sec-4a), [§9a](#sec-9a), [§9b](#sec-9b), [§9c](#sec-9c), [§9d](#sec-9d) |
| `KWin 6.8.4` (Wayland direct scanout) | Desktop compositor | Zero-copy fullscreen plane flip conserving `~1.2–2.4 GB/s` unified `LPDDR5X-8000` bandwidth · [§0d](#sec-0d), [§3b.6 (`G-40`)](#g-34-40), [§3e](#sec-3e) |
| `linux-cachyos` (`7.4.0-4`), `7.3.11` and `linux-cachyos-lts` (`6.18.69-1`) | Kernel packages | Tier availability, single-pipe fix (`A5`), `CONFIG_SCHED_BORE`, ThinLTO/AutoFDO and LTS fallback · [§0c](#sec-0c), [§0d](#sec-0d), [§2b (`A5`)](#sec-2b), [§3b.4 (`G-24`)](#g-21-26), [§4b](#sec-4b) |
| `llc_balancing` (`/sys/kernel/debug/sched/llc_balancing/enabled`) | Scheduler tunable | Linux `7.2+` single-LLC consolidation (`≤ 6` concurrent threads on 16-thread CCD) · [§3b.3 (`G-16`)](#g-11-20), [§3b.6 (`G-36`)](#g-34-40), [§7c](#sec-7c) |
| `MangoHud` (`0.8.4-1` / `0.8.5-rc2`) and raw CSV calculator | Telemetry and HUD | 21 directives, APU `vram` = VRAM + GTT, `cpu_temp` `0 °C` caveat, `Left Shift + F2` raw CSV `awk` tail calculator · [§2c (`T1-1`)](#sec-2c), [§3b.2 (`G-9`, `G-10`)](#g-6-10), [§3d](#sec-3d), [§7g](#sec-7g), [File `17`](#file-17) |
| `MASK` (`11` systemd units) | Profile array | Masks `ananicy-cpp`, `power-profiles-daemon`, `NetworkManager-wait-online`, `avahi` (`2`), `ufw` and five sleep targets · [§7f](#sec-7f), [§8a](#sec-8a), [§8c](#sec-8c), [§9a](#sec-9a) |
| `Mesa 3:26.3.3-1` (`vulkan-radeon`, `lib32-vulkan-radeon`) | Graphics driver | RADV `gfx1151` driver, `#16959` Anti-Lag fix, open hangs (`#16943`, `#17036`, `#17321`) and `libdisplay-info.so.3` `ldd` check · [§0d](#sec-0d), [§3b.5 (`G-27`)](#g-27-33), [§3c](#sec-3c), [§7g](#sec-7g) |
| `MESA_DISK_CACHE_SINGLE_FILE` and `MESA_SHADER_CACHE_MAX_SIZE=16G` | Shader cache variables | Proton single-file Fossilize cache ignores `16G` directory limit · [§3b.3 (`G-12`)](#g-11-20), [§4g](#sec-4g), [File `16`](#file-16) |
| `MESA_VK_WSI_PRESENT_MODE` (`FIFO` vs `Mailbox`) | Vulkan presentation | Fixed-`60 Hz` tear-free swapchain pacing and frame-queue trade-off · [§3b.2 (`G-7`)](#g-6-10), [§3b.3 (`G-18`)](#g-11-20), [§3e](#sec-3e) |
| `mitigations=off` | Excluded kernel parameter | Blocked pending explicit security risk acceptance · [§3b.1 (`G-4`)](#g-1-5), [§6b](#sec-6b), [§7c](#sec-7c) |
| `mkinitcpio` (`42.2-1`) | Initramfs builder | 11 ordered hooks, early `MODULES=(amdgpu)`, `zstd -3` compression and `_vmh_order_checks` · [§0c](#sec-0c), [§4a](#sec-4a), [§8a](#sec-8a), [§8c](#sec-8c), [§9a](#sec-9a), [§10c](#sec-10c), [File `04`](#file-04) |
| `MT7925` Wi-Fi 7 and `mt7925e.disable_aspm=1` | Wireless NIC and parameter | ASPM disable, firmware `20261126112940a` (`20261224`), MLO link checks and `phy#0 (self-managed)` `US` regdomain · [§0a](#sec-0a), [§0d](#sec-0d), [§1b](#sec-1b), [§2e (`T3-4`)](#sec-2e), [§3b.2 (`G-8`)](#g-6-10), [§4c](#sec-4c), [§7e](#sec-7e), [§9b](#sec-9b), [File `02`](#file-02), [File `09`](#file-09) |
| `net.core.default_qdisc=fq` and `net.ipv4.tcp_congestion_control=bbr` | Managed sysctls | Upstream TCP BBRv1 pacing with `fq` qdisc (distinct from `bbr3` module) · [§3g](#sec-3g), [§4e](#sec-4e), [§4g](#sec-4g), [§7e](#sec-7e), [File `13`](#file-13) |
| `net.ipv4.tcp_notsent_lowat=16384` and `tcp_slow_start_after_idle=0` | Managed sysctls | Send-buffer low-water mark and idle cwnd retention · [§4g](#sec-4g), [§7e](#sec-7e), [File `13`](#file-13) |
| `NetworkManager` (`99-cachyos-nm.conf`) | Managed service and file | `wpa_supplicant` backend, `wifi.powersave=2`, unmanaged P2P, connectivity probes disabled, multipath Wi-Fi restart deferral · [§1b](#sec-1b), [§4g](#sec-4g), [§6b](#sec-6b), [§7e](#sec-7e), [§9a](#sec-9a), [§9b](#sec-9b), [File `07`](#file-07), [File `08`](#file-08) |
| `nftables.conf` (`inet filter`, `flags dormant`) | Firewall policy | `flush ruleset`, `input`/`forward` `drop`, `ct state invalid drop` first, dormant-table rejection and `ufw` handoff · [§1b](#sec-1b), [§2d (`T2-2`)](#sec-2d), [§2f (`T4-4`)](#sec-2f), [§4e](#sec-4e), [§6a](#sec-6a), [§7f](#sec-7f), [§9a](#sec-9a), [§9b](#sec-9b), [§9c](#sec-9c), [File `11`](#file-11) |
| `_nft_input_drop_live` | Shared symbol | Live non-dormant `inet filter input` `policy drop` probe (`I3161`, `V3219`) · [§1b](#sec-1b), [§9b](#sec-9b) |
| `ntsync` (`/dev/ntsync`, `PROTON_NO_NTSYNC`) | Kernel synchronization | Windows NT synchronization primitive module and `/proc/<pid>/fd` live verification · [§3b.3 (`G-12`)](#g-11-20), [§3b.6 (`G-37`)](#g-34-40), [§4f](#sec-4f), [§7c](#sec-7c) |
| `nvme_core.default_ps_max_latency_us=0` | Kernel parameter | Disables autonomous NVMe APST power-state transitions; paired with `none` I/O scheduler · [§3g](#sec-3g), [§4c](#sec-4c), [§4g](#sec-4g), [§7c](#sec-7c), [File `02`](#file-02), [File `14`](#file-14) |
| `_packages_fit` | Installer symbol | Non-Btrfs `/usr` package and cache disk-space preflight (`I1637`) · [§1b](#sec-1b), [§8g](#sec-8g) |
| `_pbs_check_kernels` | Installer symbol | Post-rebuild installed non-UKI kernel entry completeness gate (`I3559`, exit `4`) · [§1b](#sec-1b), [§2f](#sec-2f), [§4a](#sec-4a) |
| `pcie_aspm.policy=performance` | Kernel parameter | Disables PCIe link ASPM where OS-controlled (`[performance]`) · [§2b (`T0-2`, `A1`)](#sec-2b), [§2e (`T3-4`)](#sec-2e), [§4c](#sec-4c), [§4g](#sec-4g), [§7c](#sec-7c), [File `02`](#file-02) |
| `pending-apply` (`~/ry-install/pending-apply`) | Installer state file | Boot-ID-stamped retry ledger across all 11 same-boot reloadable targets in `7.312.0` · [§1b](#sec-1b), [§7f](#sec-7f), [§8f](#sec-8f) |
| `PipeWire` (`pw-top`, `winepipewire.drv`) | Audio runtime | Symptom-gated `256`-sample quantum test on XRUN/ERR increments · [§3b.3 (`G-13`)](#g-11-20), [§3c](#sec-3c) |
| `PKGS_ADD` (`18`) and `PKGS_DEL` (`9`) | Profile arrays | Managed package installations, removals and `EXPECTED_VULKAN_PKGS` (`2`) · [§8a](#sec-8a), [§8c](#sec-8c), [§8g](#sec-8g), [§9a](#sec-9a) |
| `POWERDEVIL_NO_DDCUTIL=1` | Managed `ENV_VARS` key | Disables KDE PowerDevil `ddcutil` I2C monitor polling · [§4f](#sec-4f), [§4g](#sec-4g), [File `16`](#file-16) |
| `processor.max_cstate=1` and `Global C-state Control` | Kernel parameter and BIOS | Caps `acpi_idle` at `C1` while firmware governs hardware `CC6` (`Auto` on `1001C`) · [§2e (`T3-1`)](#sec-2e), [§3b.5 (`G-33`)](#g-27-33), [§4c](#sec-4c), [§4g](#sec-4g), [§7c](#sec-7c), [File `02`](#file-02) |
| `proton-cachyos-slr` (`1:11.0.20261204-1`) | Compatibility runtime | Steam Linux Runtime Proton build (`ntsync`, `FSR 4.1.1`, `winepipewire.drv`) · [§0d](#sec-0d), [§2b (`A2`)](#sec-2b), [§3b.3 (`G-14`)](#g-11-20), [§3c](#sec-3c), [§7a](#sec-7a) |
| `PROTON_CPU_TOPOLOGY` (`WINE_CPU_TOPOLOGY`) | Per-title launch option | Confines `> 6`-thread games to one `8C/16T` `32 MiB` L3 Zen 5 CCD (`0-7,16-23`) · [§3b.6 (`G-36`)](#g-34-40), [§3e](#sec-3e) |
| `PROTON_DXVK_LOWLATENCY=1` and `PROTON_VKD3D_LOWLATENCY=1` | Per-title launch options | Offline-only low-latency DLL toggles when native Anti-Lag 2 is absent · [§3b.5 (`G-27`)](#g-27-33), [§3e](#sec-3e) |
| `PROTON_ENABLE_WAYLAND=1` | Per-title launch option | Experimental Wayland driver test (pair with `PROTON_NO_STEAMINPUT=0` to keep SDL ignore list) · [§2c (`T1-2`)](#sec-2c), [§2g (`T5`)](#sec-2g), [§3c](#sec-3c), [§3e](#sec-3e) |
| `PROTON_HIDE_APU=1` (`WINE_HIDE_APU=1`) | Per-title launch option | Prevents games from locking Ultra/RT presets on integrated Radeon `8060S` detection · [§3c](#sec-3c), [§3e](#sec-3e) |
| `PROTON_LOCAL_SHADER_CACHE=1` | Managed `ENV_VARS` key | Enables per-title local shader cache under Proton · [§3b.3 (`G-12`)](#g-11-20), [§4g](#sec-4g), [File `16`](#file-16) |
| Radeon `8060S` (`gfx1151` / `GC 11.5.1`) | Integrated GPU | `40` RDNA 3.5 CUs up to `2,900 MHz`, `32 GiB` UMA + TTM GTT, `> 2.1 GHz sclk` compute fault note (`TheRock #10703`) · [§0a](#sec-0a), [§0d](#sec-0d), [§3b.6 (`G-38`, `G-40`)](#g-34-40), [§4g](#sec-4g), [§7d](#sec-7d) |
| `RADV_DEBUG` (`nonggc`, `nodcc`, `syncshaders`) | Per-title diagnostic flags | Isolates `nggc` culling (`G-6`) or open `gfx1151` hangs (`#16943`, `#17321`) · [§3b.2 (`G-6`)](#g-6-10), [§3c](#sec-3c), [§3e](#sec-3e) |
| `RADV_FORCE_VRS=2x2` | Per-title override | Quality-gated coarse shading test for GPU-bound scenes · [§3b.4 (`G-26`)](#g-21-26) |
| `RADV_PERFTEST=nggc,nircache` | Managed `ENV_VARS` key | Enables NGG culling (disputed upstream) and NIR shader cache (current) · [§3b.2 (`G-6`)](#g-6-10), [§4g](#sec-4g), [§7g](#sec-7g), [File `16`](#file-16) |
| RAPL (`energy_uj` mode `0400`) | Power telemetry | Restricted root-only energy counter preventing unprivileged side-channel reads · [§2b (`T0-4`)](#sec-2b), [§2d (`T2-3`)](#sec-2d), [§6b](#sec-6b), [§7d](#sec-7d) |
| `RTL8127` (`[10ec:8127]` dual 10GbE) | Wired NIC | Beelink GTR9 Pro v2.2 10GbE interfaces (`r8169` driver in Linux `6.16+` and `6.18` LTS) · [§0a](#sec-0a), [§2b (`T0-8`, `A5`)](#sec-2b), [§3b.2 (`G-8`)](#g-6-10), [§4e](#sec-4e), [§7e](#sec-7e) |
| `ry-install` (`v7.312.0`, `82d7513c`) | Companion installer | `4,561` lines, `290` functions, 6 phases, 18 managed destinations (`6,314 B`), 45 required commands · [§0b](#sec-0b), [§1a](#sec-1a), [§1b](#sec-1b), [§8](#reference), [§10](#reproduction) |
| `ry-verify` (`v7.312.0`, `b179ac76`) | Companion verifier | `3,353` lines, `217` functions (`89` across 14 prefixes), `--verify` full audit and `--check` silent probe · [§0b](#sec-0b), [§1a](#sec-1a), [§1b](#sec-1b), [§7h](#sec-7h), [§9](#coverage) |
| `_ry_do_check` | Verifier symbol | Three-phase silent drift detector (`--check`, `V2138–2291`) · [§9c](#sec-9c), [§9d](#sec-9d) |
| `_ry_sourced_var` | Verifier symbol | Daemon-faithful shell variable evaluator (`V1140`) · [§1b](#sec-1b), [§9](#coverage), [§9a](#sec-9a), [§9d](#sec-9d), [§10c](#sec-10c) |
| Ryzen AI Max+ 395 (Strix Halo) | Host processor | `16` Zen 5 cores (`2 × 8` CCDs, `2 × 32 MiB` L3), `55 W` TDP (`45–120 W` cTDP), `100 °C` Tjmax · [§0a](#sec-0a), [§3b.1 (`G-1`)](#g-1-5), [§3b.6 (`G-35`, `G-36`)](#g-34-40), [§12](#source-register) |
| `SDL_GAMECONTROLLER_IGNORE_DEVICES` | Managed `ENV_VARS` key | Excludes three Keychron `0x3434` keyboard virtual joystick endpoints · [§3c](#sec-3c), [§4g](#sec-4g), [§8c](#sec-8c), [File `16`](#file-16) |
| `split_lock_detect=off` and `kernel.split_lock_mitigate=0` | Kernel parameter and sysctl | Disables x86 split-lock trap detection (`KPARAM_RAW_READ` `INFO` on `6.18` LTS) · [§4e](#sec-4e), [§4g](#sec-4g), [§7b](#sec-7b), [§9b](#sec-9b), [File `02`](#file-02) |
| `systemd` (`263-1`) and `systemd-logind` (`99-cachyos-logind.conf`) | Init and session policy | Ignores eight power/sleep keys; five sleep targets masked · [§0d](#sec-0d), [§4g](#sec-4g), [§8a](#sec-8a), [§9a](#sec-9a), [File `06`](#file-06) |
| `systemd-boot` (`loader.conf`, `@saved`) and `systemd-boot-manager 26-1` | Bootloader and manager | `REMOVE_EXISTING="yes"` entry wipe, `32`-token duplication, `17bf6ef28fbe` `bootctl update` skip · [§0c](#sec-0c), [§0d](#sec-0d), [§2f (`T4-3`, `T4-9`)](#sec-2f), [§4a](#sec-4a), [§7b](#sec-7b), [File `01`](#file-01), [File `03`](#file-03) |
| `systemd-oomd` and `node_unreclaimable` | Memory pressure monitor | Out-of-memory killer telemetry and zone reclaimability probes · [§1b](#sec-1b), [§3b.1 (`G-3`)](#g-1-5), [§7e](#sec-7e) |
| `systemd-resolved` (`99-cachyos-resolved.conf`) | DNS resolver | Disables mDNS and LLMNR; `--check` in `7.312.0` exits `10` when inactive; router DoT preserved · [§1b](#sec-1b), [§2g (`T5`)](#sec-2g), [§4e](#sec-4e), [§7e](#sec-7e), [§9b](#sec-9b), [§9c](#sec-9c), [File `05`](#file-05) |
| Transparent Huge Pages (`THP=always`) | Memory policy | Compiled CachyOS default retained by owner decision (`T5`) · [§3b.3 (`G-11`)](#g-11-20), [§3c](#sec-3c), [§3g](#sec-3g), [§4b](#sec-4b) |
| `tsc` (`current_clocksource`, `tsc=reliable`) | System clocksource | Hardware TSC verification without disabling kernel stability checks · [§2g (`T5`)](#sec-2g), [§3b.5 (`G-30`)](#g-27-33), [§3g](#sec-3g), [§7c](#sec-7c) |
| `turbostat` | Power and frequency probe | Idle and 10-minute load SoC/package wattage and `Tctl` profiling · [§2b (`T0-1`)](#sec-2b), [§3b.1 (`G-1`)](#g-1-5), [§3b.6 (`G-35`)](#g-34-40), [§7d](#sec-7d) |
| UMA (`32 GiB`) and TTM GTT (`ttm.pages_limit`) | Unified GPU memory | BIOS `32 GiB` VRAM carveout + dynamic TTM GTT (`~64 GiB`); APU MangoHud `vram` sums both · [§0a](#sec-0a), [§2g (`T5`)](#sec-2g), [§3b.1 (`G-2`)](#g-1-5), [§3b.6 (`G-39`)](#g-34-40), [§7d](#sec-7d) |
| `usbcore.autosuspend=-1` | Kernel parameter | Disables default USB runtime autosuspend delay · [§4c](#sec-4c), [§4g](#sec-4g), [§7c](#sec-7c), [File `02`](#file-02) |
| `VKD3D_DEBUG=none`, `VKD3D_SHADER_DEBUG=none` and `WINEDEBUG=-all` | Managed `ENV_VARS` keys | Suppresses `vkd3d-proton` and Wine debug logging overhead · [§2g (`T5`)](#sec-2g), [§3c](#sec-3c), [§4g](#sec-4g), [File `16`](#file-16) |
| `VK_EXT_descriptor_heap` and `vkd3d-proton 3.2` (`VKD3D_CONFIG=no_upload_hvv`) | Direct3D 12 layer | Automatic RADV descriptor heap support and per-title UMA `UPLOAD`-heap stall triage · [§0d](#sec-0d), [§3b.6 (`G-39`)](#g-34-40), [§3e](#sec-3e), [§4f](#sec-4f) |
| `vm.compaction_proactiveness=0` | Managed sysctl | Disables background proactive memory compaction latency spikes · [§4g](#sec-4g), [§7e](#sec-7e), [File `13`](#file-13) |
| `vm.max_map_count=2147483642` | Managed sysctl | Raises VMA map ceiling (`INT_MAX - 5`) for heavy Wine/DX12 titles · [§4e](#sec-4e), [§4g](#sec-4g), [§7e](#sec-7e), [File `13`](#file-13) |
| `vm.swappiness` (`100` vs `150` vs `180`) | Unpinned sysctl | Interaction between `70-cachyos-settings.conf` (`100`) and `30-zram.rules` (`150`) · [§2d (`T2-5`)](#sec-2d), [§3b.1 (`G-3`)](#g-1-5), [§3g](#sec-3g), [§4e](#sec-4e), [§7e](#sec-7e), [§8c](#sec-8c) |
| `vm.watermark_boost_factor=0` and `vm.watermark_scale_factor=125` | Managed sysctls | Kswapd reclaim watermarks tuned for `128 GB` RAM + `zram` · [§3g](#sec-3g), [§4e](#sec-4e), [§4g](#sec-4g), [§7e](#sec-7e), [File `13`](#file-13) |
| `_vre_regdom` | Verifier symbol | Self-managed `phy#N` WIPHY and `global` regulatory-domain verifier (`V2992–3013`) · [§1b](#sec-1b), [§7e](#sec-7e), [§9b](#sec-9b) |
| `_vsb_entry_gap` | Verifier symbol | Missing non-UKI kernel boot-entry detector (`V1633–1656`) · [§1b](#sec-1b), [§2f](#sec-2f), [§4a](#sec-4a), [§9a](#sec-9a) |
| `_vsb_entry_read` | Verifier symbol | `systemd-boot` Type #1 entry parser and dropped-entry filter (`V1491–1500`) · [§1b](#sec-1b), [§9a](#sec-9a), [§9d](#sec-9d), [§10c](#sec-10c) |
| `_vss_nft_load` | Verifier symbol | Static `nft` syntax/load check on `/etc/nftables.conf` (`V1761`) · [§1b](#sec-1b), [§9a](#sec-9a) |
| `zram` (`zram0`, `zstd`) and `zswap.enabled=0` | Compressed memory swap | In-memory `zram` swap device with `zswap` explicitly disabled · [§3b.1 (`G-3`)](#g-1-5), [§4c](#sec-4c), [§4e](#sec-4e), [§7e](#sec-7e), [§8c](#sec-8c), [§9b](#sec-9b), [File `02`](#file-02) |

[↑ Table of contents](#toc) · [↑ Top](#top)
