# CachyOS tuning audit

**7.312.0 · 25 December 2026** · Beelink GTR9 Pro v2.2 · Ryzen AI Max+ 395 · Radeon 8060S · `gfx1151` · `systemd-boot`

[Table of contents](cachyos-tuning-audit.md#toc) · [Full audit](cachyos-tuning-audit.md) · [Action queue](cachyos-tuning-audit.md#queue) · [Gaming matrix](cachyos-tuning-audit.md#gaming) · [Host checks](cachyos-tuning-audit.md#host) · [Reference index](cachyos-tuning-audit.md#index) · [Changelog](CHANGELOG.md)

This repository documents a CachyOS desktop and gaming profile for the Beelink GTR9 Pro and how to verify it against primary upstream sources. The unattended installer [`ry-install`](https://github.com/ryanmusante/ry-install), the post-boot verifier [`ry-verify`](https://github.com/ryanmusante/ry-verify) and the log analyzer [`gtr9-postboot-log-analysis`](https://github.com/ryanmusante/gtr9-postboot-log-analysis) live in separate repositories. Nothing in this repository deploys settings.

> [!IMPORTANT]
> **Check the running kernel, display-sleep resets and boot entries first.** Kernels `7.3.0` to `7.3.10` and the `7.4` release candidates enable a second graphics pipe on `gfx1151` that hangs games and KWin; **Linux `7.4.0`** (`7.4.0-4` on `cachyos-znver4`, `7.4.0-3` on `cachyos-v3`) and upstream **Linux `7.3.11`** (`2026-12-23`) remove it, while `generic` and `v4` mirrors still serve `7.3.9-1` ([A5](cachyos-tuning-audit.md#sec-2b)). An open DCN 3.5.1 report also hard-resets AI Max+ 395 desktops with code `0x08000800` about two seconds after every display powers off ([A6](cachyos-tuning-audit.md#sec-2b)). Installing or updating a kernel triggers `systemd-boot-manager` (**`26-1`** on CachyOS mirrors), which deletes every existing `*.conf` entry first—hand-written and `cachyos-eac.conf` entries included—and writes the 15 kernel options twice (`32` fields). In **`7.312.0`**, `ry-verify` catches dropped boot entries, missing regular kernel entries, mismatched `root=UUID=` tokens and later overriding kernel parameters, but it still cannot detect a deleted non-kernel entry or which entry EFI `@saved` selects next ([T4-3 and T4-9 to T4-11](cachyos-tuning-audit.md#sec-2f)).

## Contents

1. [Review result](#readme-1)
2. [Exact source pair and companion baseline](#readme-2) — [2a. Identify the local installation](#readme-2a) · [2b. Requirements and safety](#readme-2b)
3. [What the pair manages](#readme-3)
4. [Gaming and performance quick-start (`3440 × 1440` · fixed `60 Hz`)](#readme-4)
5. [Audit section directory](#readme-5)
6. [Verify the documentation](#readme-6)

<a id="readme-1"></a>

## 1. Review result

**PASS-WITH-FIXES [high]** for the documentation. Both `7.312.0` scripts render the exact same 18 default configuration files (`6,314 B`), and no tuning value, array length or managed path changed since `7.311.0`. The updates align all checks and line references to `7.312.0` and `gtr9-postboot-log-analysis` `7.42.0`, incorporate `2026-12-25` kernel and package rollouts, add a complete Table of Contents and three-part Reference Index and expand the gaming and performance matrix to 40 source-rated candidates.

| Area | Change since `7.311.0` |
|---|---|
| Generated output | **`6,314 → 6,314 B`** (`0 B` delta under default `BLACKLIST_AMDXDNA=false`; identical manifest `7fef0e02680e825f` and stream `89ac55f0584dcf7e` digests). Only the non-default `BLACKLIST_AMDXDNA=true` comment in `60-ry-modules.conf` shortened (`173 → 166 B`). |
| [Checks and gates](cachyos-tuning-audit.md#changes) | `ry-verify` `7.312.0` parses boot entries as `systemd-boot` does, fails missing kernel entries, mismatched `root=UUID=`, overridden kernel tokens, unparseable `bash`/`systemd`/`udev` syntax, unloaded `nftables.conf` and dormant `inet filter` tables, judges self-managed `MT7925` regulatory domains on Linux `7.3+` per WIPHY and exits `10` in `--check` when `systemd-resolved` is down or a kernel token is overridden. `ry-install` adds `sh`, `pacman-conf`, `sort`, `truncate`, non-Btrfs package disk-space preflight, `pacman`-lock guards, post-rebuild kernel/entry checks and 11-target `pending-apply` tracking. |
| [Post-boot and BIOS cross-check](cachyos-tuning-audit.md#provenance) | Cross-checked against `gtr9-postboot-log-analysis` `7.42.0` ([`663a1856`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/663a1856e2df57debcbb368f89ee6177eb168fde), rule-only analyzer tested through `7.312.0`, no embedded host logs) and `gtr9-pro-bios-reference` `1.11.3` ([`a5ca3248`](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/a5ca3248d90cd3f332f8d6f4646748b1559bb2de), `GTRPRPI1001C` v2.2 dual-`RTL8127` board, `Auto` `120 W` vs profile `85 W` cap). |
| [Upstream and boot manager](cachyos-tuning-audit.md#upstream) | Upstream Linux `7.3.11` (`2026-12-23`) and `7.4.0` (`linux-cachyos 7.4.0-4` and `linux-cachyos-eac 7.4.0-3` on `znver4`) both disable `gfx1151` pipe 1. `systemd-boot-manager 26-1`, Arch `systemd 263-1`, `gamescope 3.17.4-2` and `linux-firmware 20261224` (`core-testing`, new `MT7925` build `20261126112940a`, unchanged `GC 11.5.1` MES `0x96`) are verified. |
| [Gaming and performance](cachyos-tuning-audit.md#gaming) | Expanded to a **[40-candidate matrix](cachyos-tuning-audit.md#sec-3b)** (`G-1` to `G-40`) with per-title `3440 × 1440` `60 Hz` Steam launch recipes: Linux `7.4` `AMD-Vi PerfOpt` (`G-34`), `85 W` vs `120 W` BIOS SPL/PPT headroom (`G-35`), Zen 5 dual-CCD `PROTON_CPU_TOPOLOGY` locality (`G-36`), live `/dev/ntsync` FD verification (`G-37`), RDNA 3.5 `FSR 4.1.1 int8` upscaling (`G-38`), `vkd3d-proton 3.2` UMA heap diagnostics (`G-39`) and KWin `6.8.4` direct scanout bandwidth conservation (`G-40`). |

<a id="readme-2"></a>

## 2. Exact source pair and companion baseline

[high] Match **both** script digests before applying these conclusions. Each `--version` command reports `v7.312.0`. The [provenance section](cachyos-tuning-audit.md#provenance) records all companion files, PDF guides and sibling repositories. Note that `ry-install`'s Git tag `ry-install` remains on an older commit (`ec412a55`), so verify `HEAD` or file SHA-256 digests directly.

| Repository / File | Commit on GitHub | Lines | SHA-256 |
|---|---|---:|---|
| `ry-install / ry-install.fish` | [`82d7513c`](https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish) | 4,561 | `d469d26f23fb3ffce50f728fc436a5e5ec4b854cb2c6f08749e33a5edc5d8e0a` |
| `ry-verify / ry-verify.fish` | [`b179ac76`](https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish) | 3,353 | `76de80414cbd40ba6506913873e31fb9b66dd21c2d153b8ac2a8201d0f9c8605` |
| `gtr9-postboot-log-analysis / build_report.py` | [`663a1856`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/build_report.py) (`7.42.0`) | 9,036 | `6d82b785205fdbc03204cd033ada7d0d2ef3d023187dbe92f507eabeeef91198` |
| `gtr9-pro-bios-reference / README.md` | [`a5ca3248`](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/a5ca3248d90cd3f332f8d6f4646748b1559bb2de/README.md) (`1.11.3`) | 238 | `2db1a4cdf706d1a34b139ad9b090e383b533f79fb65a9daf8206b064138acb8a` |

<a id="readme-2a"></a>

### 2a. Identify the local installation

Assume the normal desktop user holds the recommended checkouts under `~/src`. Run this **read-only check** in `fish`; it prints the digests of the companion tools and the running kernel without executing any script.

```fish
sha256sum -- "$HOME/src/ry-install/ry-install.fish" "$HOME/src/ry-verify/ry-verify.fish"
uname -r
```

A different checkout path needs its own inspection. [§7a of the audit](cachyos-tuning-audit.md#sec-7a) records the packages, repository tier, mounts and storage stack.

[medium] Neither `gtr9-postboot-log-analysis` `7.42.0` nor any public sibling repository embeds raw host logs. The last supplied host report identified `7.255.0` on `2026-10-27`, and the older `295 OK` result belongs to `7.203.0` on `2026-09-17`. Neither is a `7.312.0` baseline; collect fresh post-reboot `ry-verify --verify` JSONL and `cachyos-bugreport.log` captures for [A3](cachyos-tuning-audit.md#sec-2b).

<a id="readme-2b"></a>

### 2b. Requirements and safety

> [!CAUTION]
> A failed `ry-install --install-file` write or readback returns **`1`** before boot-entry regeneration, whereas a locked or failed boot rebuild returns **`4`**. Read the write, restore and kernel-completeness messages alongside the exit code. Stop before reboot on exit **`4`**, a `DO NOT REBOOT` banner, an unresolved write, an uncertain restore or a missing intended entry ([T4-3](cachyos-tuning-audit.md#sec-2f), [§8g](cachyos-tuning-audit.md#sec-8g)).

- **Platform** · CachyOS with `multilib`, `systemd-boot` Type #1 entries, the EFI system partition mounted at `/boot` or behind a `/boot` symlink and no separate `XBOOTLDR`. The installer requires `systemd` `250` or newer, `sh`, `pacman-conf`, `sort` and `truncate` for the full deploy and single boot-file targets. Neither script enforces a kernel or Mesa floor; `A5` is host guidance. Virtualization hosts should also run a `CVE-2026-99312`-patched kernel (`6.18.64+`, `7.3.5+` or `7.4.0+`).
- **Hardware and storage** · The default CPU gate matches `Ryzen AI Max`. The recorded root was plain `ext4`. Confirm the backing block stack: the installer refuses detected Btrfs subvolumes, ZFS, device-mapper or `md` roots when generating dependent boot files, and refuses non-Btrfs upgrades when `/usr` lacks package and cache headroom.
- **Execution** · Run as a normal desktop user under `fish` `3.6+` (`4.10.0-1` current) with `regex-easyesc` enabled. Both `7.312.0` scripts erase user functions that shadow `fish` builtins (`exit`, `set`, `test`) and pin `command sudo`. Never source, pipe or `eval` either script. Follow [§7h](cachyos-tuning-audit.md#sec-7h) for version-locked verification; `--check` never prompts for `sudo`.
- **Recovery** · Copy hand-written entries (and regenerate `cachyos-eac.conf` via `sudo eac-setup`) outside `/boot/loader/entries` before any kernel or boot-file operation, and keep a live USB ready. Only the four boot files and `/etc/fstab` receive `.ry.orig` and `.ry.bak` copies under `~/ry-install/backups/`.
- **Environment** · The installer expects `bluez` and `cpupower`. It writes 15 system paths and three user files (`6,314 B` total). A fresh graphical login is required before `environment.d` changes reach Steam and desktop launches.

<a id="readme-3"></a>

## 3. What the pair manages

[high] The following settings come directly from the pinned `7.312.0` sources. [§8 Reference data](cachyos-tuning-audit.md#reference) contains the ordered arrays, exact 18 file bodies and class 1–3 reconciliation rules.

| Area | Profile intent | Verify separately |
|---|---|---|
| CPU and graphics | `powersave` governor (lowest nonlinear CPPC floor), `performance` EPP (`0` on Strix Halo) and `high` GPU DPM level on `gfx1151`. `amdxdna` stays eligible under `iommu=pt`. | Confirm `amd-pstate-epp` on all 32 CPUs, single graphics ring `gfx_0.0.0` (`A5`), `AMD-Vi PerfOpt` on Linux `7.4` (`G-34`), `amd-pmf` slider (`G-29`) and NPU device binding. |
| Boot and storage | 15 kernel options, `@saved` default with `timeout 0`, 11 `mkinitcpio` hooks, early `amdgpu`, `zstd -3` and `noatime,lazytime,commit=10` on `ext4` `fstab` rows. | Inspect `sdboot-manage.conf.d` overrides, all regular and custom entries, non-UTF-8 locale hazards (`LC_ALL=C.UTF-8` for `sdboot-manage`) and live mount options. |
| Network and memory | Nine sysctls including `bbr` + `fq`, `vm.max_map_count=2147483642` and `zram` watermark tuning (`0` / `125`). Wi-Fi powersave (`2`) and connectivity probes disabled; no upstream DNS forced. | Check live `vm.swappiness` (`100` sysctl vs `150` `30-zram.rules`), `node_unreclaimable`, self-managed `MT7925` WIPHY regdomain, MLO link count and active route (`wlan0` vs `RTL8127` 10GbE). |
| Security | `/etc/nftables.conf` flushes the live ruleset, rejects dormant `inet filter` state and sets `input`/`forward` `drop` (`ct state invalid drop` before loopback, IPv4 ping and RFC 4890 ICMPv6). | Audit container/VM/VPN tables before reload (`forward drop` blocks `libvirt` NAT), verify `ufw` mask handoff and keep screen blanking disabled if `0x08000800` resets appear (`A6`). |
| Software | 18 `PKGS_ADD` targets, nine `PKGS_DEL` removals, two RADV packages, 11 `MASK` units (including all five sleep targets and `power-profiles-daemon`) and five `EXPECTED_SERVICES`. | Verify `znver4` repository priority (`G-28`), `lib32-vulkan-radeon` shared-library linkage (`§7g`), active + enabled service parity and `/dev/ntsync` permissions. |
| User session | 12 `environment.d` variables (`RADV_PERFTEST=nggc,nircache`, `PROTON_LOCAL_SHADER_CACHE=1`, `GSK_RENDERER=gl`, log suppressions), 21 MangoHud directives and four BlueZ A2DP/BAP roles. | Verify game process `/proc/<pid>/environ` and `/dev/ntsync` file descriptors (`G-37`), single-file Fossilize cache growth (`G-12`) and Keychron joystick exclusions (`0x3434`). |

<a id="readme-4"></a>

## 4. Gaming and performance quick-start (3440 × 1440 · fixed 60 Hz)

[high] At `3440 × 1440` and fixed `60.000 Hz` (`16.667 ms` refresh budget, no VRR), tuning targets **p99 / p99.9 frame-time consistency, lower click-to-photon latency and zero GPU hangs** without altering the pinned 18-file baseline. Full evidence, gates and protocols live in [§3](cachyos-tuning-audit.md#gaming).

| Priority | Goal on GTR9 Pro (`gfx1151`) | Verified action or per-title Steam launch option | Audit reference |
|---:|---|---|---|
| 1 | Eliminate dual-pipe GPU/KWin hangs and unlock `AMD-Vi PerfOpt` | Move to `linux-cachyos 7.4.0-4` (`znver4`: single `gfx_0.0.0` pipe + automatic `AMD-Vi PerfOpt` on top of `iommu=pt`; upstream `7.3.11+` fixes pipe 1 only), keeping `linux-cachyos-lts` (`6.18.69-1`) installed alongside. | [A5](cachyos-tuning-audit.md#sec-2b), [G-24](cachyos-tuning-audit.md#g-21-26), [G-34](cachyos-tuning-audit.md#g-34-40) |
| 2 | Reclaim `3440 × 1440` GPU headroom on Direct3D 12 / FSR 3.1 titles | `PROTON_FSR4_UPGRADE=1 %command%` (enables FSR `4.1.1` `int8` on RDNA 3.5 APUs at `~3.0 ms`/frame; never pin `4.0.0` FP8 or removed `PROTON_FSR4_RDNA3_UPGRADE`; add `PROTON_HIDE_APU=1` only if a game locks presets on iGPUs). | [G-38](cachyos-tuning-audit.md#g-34-40), [§3c](cachyos-tuning-audit.md#sec-3c) |
| 3 | Cut input lag at fixed `60 Hz` without VRR | Enable in-game **Anti-Lag 2** on Mesa `26.3.3+` (native RADV `VK_AMD_anti_lag`, `#16959` fixed; old implicit layer removed), pair one `60 fps` cap with `FIFO` or `Mailbox`, or test `PROTON_DXVK_LOWLATENCY=1` / `PROTON_VKD3D_LOWLATENCY=1` offline. | [G-7](cachyos-tuning-audit.md#g-6-10), [G-18](cachyos-tuning-audit.md#g-11-20), [G-27](cachyos-tuning-audit.md#g-27-33) |
| 4 | Stop cross-CCD L3 cache bounce on `> 6`-thread games | `PROTON_CPU_TOPOLOGY=16:0,1,2,3,4,5,6,7,16,17,18,19,20,21,22,23 %command%` (aliases `WINE_CPU_TOPOLOGY`; verify exact CCD0 siblings via `lscpu -e=CPU,CORE,CACHE` first, since `0-15` crosses both `32 MiB` L3 CCDs). | [G-16](cachyos-tuning-audit.md#g-11-20), [G-36](cachyos-tuning-audit.md#g-34-40) |
| 5 | Smooth frame delivery under background CPU contention | `chrt -o -T 500000 %command%` (`util-linux 2.42+`, inherited `0.5 ms` EEVDF slice—use **only** under background CPU contention) and confirm active `/dev/ntsync` descriptors in `/proc/<pid>/fd`. | [G-31](cachyos-tuning-audit.md#g-27-33), [G-37](cachyos-tuning-audit.md#g-34-40) |
| 6 | Lift sustained `8060S` clocks in power-capped ultrawide scenes | If 10-minute `turbostat` logs plateau at `85 W` with `< 85 °C` thermals, test `gtr9-pro-bios-reference` `Auto` SPL/PPT (`120 W` compiled ceiling) while holding `TjMax = 90 °C`. | [G-1](cachyos-tuning-audit.md#g-1-5), [G-29](cachyos-tuning-audit.md#g-27-33), [G-35](cachyos-tuning-audit.md#g-34-40) |

<a id="readme-5"></a>

## 5. Audit section directory

| Section | Contents |
|---|---|
| [Table of contents](cachyos-tuning-audit.md#toc) | Complete ordered section and subsection outline (`§§0`–`13`, `0a`–`13c`) |
| [0–1 · Provenance and `7.312.0` changes](cachyos-tuning-audit.md#provenance) | Source hashes, `gtr9-postboot-log-analysis` `7.42.0` scope, `2026-12-25` package matrix and operational `7.312.0` diffs |
| [2 · Action queue and findings](cachyos-tuning-audit.md#queue) | Ordered pre-change sequence, findings by tier (`T0`–`T5`, `A1`–`A6`), kernel migration, `sdboot-manage 26-1` handling and protected decisions |
| [3 · Gaming and performance](cachyos-tuning-audit.md#gaming) | 40-candidate uplift matrix (`G-1`–`G-40`), launch recipes, open `gfx1151` hangs and `60 Hz` raw CSV frame-time protocol |
| [4–5 · Upstream evidence and corrections](cachyos-tuning-audit.md#upstream) | `sdboot-manage` `21`–`26` matrix, EPP/kernel table, `20261224` firmware hashes, source ratings and prior-edition corrections |
| [6 · Security, integrity and recovery](cachyos-tuning-audit.md#exposure) | Ordered home-LAN exposure review, `nftables` dormant/flush rules, `AMD-Vi PerfOpt`, RAPL privacy and backup provenance |
| [7 · Verify the deployed host](cachyos-tuning-audit.md#host) | Copy-paste read-only `fish` probes (`§§7a`–`7h`), GPU hang/reset classifier and version-locked `7.312.0` verification |
| [8 · Reference data](cachyos-tuning-audit.md#reference) | `22` / `18` array assertions, 15 performance review sites, all 18 generated bodies (`6,314 B`), `pending-apply` and exit codes |
| [9 · What `ry-verify` checks](cachyos-tuning-audit.md#coverage) | All 89 verification functions across 14 prefixes, `7.312.0` static/runtime parsers, `--check` vs `--verify` and 36 isolated cases |
| [10–12 · Reproduction, contract and sources](cachyos-tuning-audit.md#reproduction) | Self-contained `fish` generator harness, multi-pass test inventory, review contract, companion defect ledger and primary source register |
| [13 · Index](cachyos-tuning-audit.md#index) | Three-part reference index covering `A1`–`A6`, `T0`–`T5`, `G-1`–`G-40`, managed files `01`–`18` and an alphabetical `A`–`Z` parameter/symbol directory |

<a id="readme-6"></a>

## 6. Verify the documentation

[high] Both `7.312.0` generators (`ry-install.fish` and `ry-verify.fish`) were executed in isolated `fish` fixtures and reproduced all 18 managed files (`6,314 B` default, `0` byte differences between installer and verifier, manifest `7fef0e02680e825f7ab9a733aa03e60db347380f13f55639f03631fa09e5c579`, stream `89ac55f0584dcf7e199c6992565c47a7d9bec1ec19dab7c9cb64a183ff85888f`). Every `fish` command block across this `README.md` and the full audit passed `fish --no-config --no-execute` syntax verification. The [reproduction section](cachyos-tuning-audit.md#reproduction) contains the self-contained block that regenerates all 18 files and both digests from local clones.

Compare the three Markdown files across extractions from the repository root:

```fish
sha256sum -- CHANGELOG.md README.md cachyos-tuning-audit.md
```
