# cachyos-tuning-audit

Deep-research audit companion for a CachyOS desktop tuning profile on the Beelink GTR9 Pro
(Ryzen AI Max+ 395 "Strix Halo", gfx1151).

This repository holds the **brief, not the installer**. `cachyos-tuning-audit.md` is pinned to
the [`ry-install.fish` + `ry-verify.fish` pair](#pin) at **7.219.0**, and is ordered by
implementation safety, observation-only actions first, protected decisions last.

**This edition is a value-moving re-pin across twenty-two minor versions.** 7.197.0 → 7.219.0
rewrote thirteen of the seventeen generated bodies (Σ 5,303 → 5,599 B), moved three oracle
counts (`KERNEL_PARAMS` 14 → 15, `ENV_VARS` 9 → 11, ry-verify's argument spec 5 → 6) and flipped
the CPU governor to `powersave` — the third flip since 7.204.0. ry-verify grew an HTML report
layer and closed two of the brief's own findings (T1-5, T2-7).

**§3 is a standing hunt for gaming and performance headroom.** Twenty-six gated candidates,
ranked by expected frametime effect, each with a mechanism, a tier, a source and the evidence
that would settle it — plus a measurement protocol, an effort-ordered shortlist, and a protected
list. This edition returns all twenty-six: two adopted by the owner, two decided, one reverted,
and the whole section re-framed by a hardware fact earlier editions never carried — **the
display is a fixed 60 Hz panel with no adaptive sync.**

## Files

| File | Purpose |
|---|---|
| [`cachyos-tuning-audit.md`](cachyos-tuning-audit.md) | the brief |
| `README.md` | this file |
| [`CHANGELOG.md`](CHANGELOG.md) | per-pin history, newest first |

Released as a single `zip -0 -X` archive, top-level directory `cachyos-tuning-audit-v7_219_0`,
documents mode `0644`.

## Pin

Every value in the brief was re-derived from the 7.219.0 scripts themselves: array contents by
live `fish` evaluation, configuration bodies by executing the generator functions. All seventeen
bodies were rendered from **each** script, compared body-for-body across the pair (identical),
and diffed against the previous edition's fences — thirteen changed, four byte-identical.

| Artifact | SHA256 | Size |
|---|---|---|
| `ry-install-main.zip` | `8945a7c8` | 68,517 B |
| `ry-install.fish` | `7a90a4c9` | 3,479 L / 218,245 B |
| `ry-install README.md` | `f3e8d862` | 296 L / 18,382 B |
| `ry-install CHANGELOG.md` | `0ebf4f2a` | 169 L / 6,068 B |
| `ry-verify-main.zip` | `e75fdb50` | 64,589 B |
| `ry-verify.fish` | `d208f2f8` | 3,099 L / 208,318 B |
| `ry-verify README.md` | `b5e4374c` | 135 L / 9,090 B |
| `ry-verify CHANGELOG.md` | `649b7a45` | 155 L / 5,616 B |
| `LICENSE` (both) | `2e1e7c8a` | 21 L / 1,069 B |

The copies audited are the GitHub `main` zips (git-archive form, topdirs `ry-install-main` and
`ry-verify-main`, no mode bits), fetched 2026-09-27. **No release zip was supplied this rebase,
so no release anchors are recorded** — do not reconstruct them. Both READMEs run `chmod +x` in
their Quick Start because git tracks the scripts 0644; re-apply `0755` when repacking.
Disambiguate by zip, README or CHANGELOG hash: both repos carry the same version string by the
lockstep rule, so `--version` cannot even tell the two scripts apart.

The upstream set was re-fetched on 2026-09-27. Mainline is **7.3.0-rc4**; stable is 7.2.8 and
linux-cachyos is **7.2.8-1**. Mesa's release line is **26.2.3** (CachyOS 3:26.2.3-1), and both
RADV flags the profile now ships are parsed by that release. linux-firmware updated GC 11.5.1
MES again on 2026-09-11 (tag 20260916), and `cachyos-settings 1:1.4.1-1` sets the live
swappiness to 150 from a udev rule — not the 100 its sysctl file says. proton-cachyos is
unchanged at 11.0-20260703, MangoHud 0.8.4 is still the latest release, and MangoHud #1794 and
systemd #33579 are both still open.

## Hardware target

Beelink GTR9 Pro — Ryzen AI Max+ 395 "Strix Halo" (Zen 5, 16C/32T, gfx1151) · Radeon 8060S (40
RDNA 3.5 CUs) · XDNA 2 NPU · 128 GB LPDDR5X-8000 unified, 32 GiB BIOS carveout · dual M.2 NVMe ·
dual 10 GbE (RTL8127) + Wi-Fi 7 (MT7925) + BT 5.4 · 140 W TDP with an **85 W BIOS ceiling** ·
CachyOS · systemd-boot. Display: BenQ PD3420Q, 3440x1440 at a **fixed 60 Hz, no adaptive sync**.

As deployed, **both 10 GbE links are down and `wlan0` carries the default route** (T0-8), the 85
W ceiling frames every performance candidate in §3, and the 60 Hz panel caps what any of them
can show. A recommendation that assumes any of the three away is describing the hardware rather
than the machine.

**The deployed host is sixteen minor versions behind the artifact** — it runs 7.203.0 (deployed
2026-09-17, 295 OK at `--verify`) while the pair ships 7.219.0, so no `--verify` OK count is
current and the MES firmware figure predates two linux-firmware updates.

## Requirements

| Requirement | Minimum |
|---|---|
| Platform | CachyOS (Arch-based), systemd-boot with BLS entries |
| CPU | matches `Ryzen AI Max` — sole bypass `RY_INSTALL_SKIP_HARDWARE_CHECK=1` |
| Kernel | no floor, neither enforced nor advisory |
| Mesa | no floor, `MESA_MIN` removed |
| systemd | 250 or newer (checked by `ry-install.fish` only) |
| fish | 3.6 or newer |
| Root filesystem | `ext4`, confirmed by T0-3 |

The profile carries **no version gates of any kind**. The CPU-model match is the only hardware
precondition; since 7.219.0 the installer checks `MODULES` against each installed kernel, a
consistency check rather than a floor.

## What the profile configures

| Area | Detail |
|---|---|
| Kernel command line | 15 params. CPU and power: `amd_pstate=active`, `processor.max_cstate=1`, `split_lock_detect=off`, `nowatchdog`. Link latency: `pcie_aspm.policy=performance`, `nvme_core.default_ps_max_latency_us=0`, `usbcore.autosuspend=-1`, `btusb.enable_autosuspend=n`. Wireless: `mt7925e.disable_aspm=1`. Platform: `iommu=pt`, `ipv6.disable=1`, `zswap.enabled=0`, `quiet`. Filesystem: `fsck.mode=force`, `fsck.repair=yes` |
| CPU and GPU power | governor `powersave` (owner decision, 7.217.0), EPP `performance` via udev — the live control under powersave — GPU DPM `high`, driver asserted as `amd-pstate-epp` (a verify-only global). `power-profiles-daemon` and `ananicy-cpp` masked so no second authority competes |
| Packages | 17 added (incl. `cachyos-gaming-meta`, `cachyos-benchmarker`), 9 removed, 11 units masked, RADV Vulkan via chwd. A package in both add and remove sets, or a unit in both mask and enable sets, is refused at preflight |
| Memory and network | 9 sysctl keys at priority 95, loading after CachyOS's vendor `70-cachyos-settings.conf`; BBR + `fq`. Three of the four ArchWiki zram keys are satisfied; the live swappiness is the vendor udev rule's 150 |
| DNS | **Nothing.** No upstream, no DoT, no DNSSEC, no NetworkManager `[global-dns]`; per-link DHCP DNS from the router, which forwards to AdGuard over DoT. NetworkManager connectivity checking is off |
| Firewall | nftables default-deny-inbound with inbound IPv4 ping and the ICMPv6 base accept; `ufw.service` masked behind a gate that confirms a live default-deny ruleset first |
| Boot | systemd-boot with `timeout 0`, mkinitcpio `MODULES=(amdgpu)` for early KMS, zstd `-3` |
| Session | **11** environment variables (Proton, DXVK/VKD3D, MangoHud incl. `MANGOHUD_DLSYM=1`, PowerDevil, `GSK_RENDERER=gl`, `RADV_PERFTEST=nggc,nircache`) and a 19-directive readout-only MangoHud HUD |

## How the brief is organized

| § | Section | Read it for |
|---|---|---|
| 0 | Provenance | archive hashes and the upstream set — verify before trusting anything |
| 1 | Delta vs 7.197.0 | the value moves release by release, the code and gate moves, and the roster of retired questions |
| 2 | Action queue | the eight T0 results, then tiers T1 through T5 |
| 3 | **Gaming and performance** | the candidate surface, its gates, the measurement method and the 60 Hz frame |
| 4 | Settled | closed by upstream evidence, each claim dated; do not re-research |
| 5 | Corrections | what this edition withdraws or reframes |
| 6 | Security posture | ordered exposure deltas, quantify only |
| 7 | Verify block | post-reboot commands, grouped, all self-resolving |
| 8 | Reference data | counts, scalars, the 15 perf sites, all 17 generated bodies, byte anchors, gates |
| 9 | Verify-surface ownership | which sub asserts which value, the two efficacy paths, and what nothing asserts |
| 10 | Reproduction method | the two harnesses and every trap in them |
| 11 | Scope and output contract | rules and required deliverable shape |

## The safety tiers

| Tier | Blast radius | State at 7.219.0 |
|---|---|---|
| T0 | none — observation only | all eight returned; A3 answered at 7.203.0 and reopened, A4 re-targeted to linux-firmware 1:20260916-1 |
| T1 | user scope, no root, no reboot | T1-5 closed by the artifact (all 19 HUD directives asserted); user files still have no backup at all |
| T2 | managed config value; self-heals on the next deploy | T2-7 closed by the artifact; **T2-8 INFO** — the live ping assert matches the ICMPv6 line; the vendor zram rule governs swappiness |
| T3 | kernel command line; reboot required | 15 tokens; **T3-7** records `nowatchdog`; `max_cstate` KEEP by decision; `fsck.mode=force` stands |
| T4 | boot chain, firewall handoff, detector severity | fallback-entry window and the DRIFT design remain open; the ufw gate WARNs when it withholds the mask |
| T5 | closed — do not recommend changing | DNS posture, DPM `high`, the `powersave` decision, no version gates, `BLACKLIST_AMDXDNA=false`, and no `dynamic` or `custom` EPP level |

## What changed in this edition

- **Re-pinned 7.197.0 to the 7.219.0 pair.** Thirteen bodies changed and four are
  byte-identical, Σ 5,599 B, identical from both scripts; `KERNEL_PARAMS` 15, `ENV_VARS` 11,
  tripwires 20 install / 18 verify. Census 208 / 172 → **209 / 232**; harness cuts **L3350 /
  L3010**.
- **Tracked the value moves release by release.** Boosters in and out (7.198.0 → 7.200.0),
  `ttm.pages_limit` in and out (7.199.0 → 7.217.0), `nowatchdog` in (7.204.0), the governor
  flipped three times (7.204.0, 7.211.0, 7.217.0), `RADV_PERFTEST` and `MANGOHUD_DLSYM` added
  (7.212.1, 7.217.0), and a house header on every managed file but the cmdline (7.203.0).
- **Closed T1-5 and T2-7 on the artifact.** ry-verify asserts all nineteen HUD directives in
  emission order and reads back all seven sysfs-readable module tokens through
  `_vrkm_param_assert`, plus `nowatchdog` via `kernel.watchdog`. §9 is 69 functions; the
  57-function `--report` layer asserts nothing.
- **Added T2-8 and T3-7.** The live ping assert still accepts the ICMPv6 line (7.219.0 fixed
  only the static greps); `nowatchdog` returned at 7.204.0 and is read back.
- **Returned all twenty-six G-items with new states.** G-6 and G-10 adopted — G-10 is inert,
  MangoHud 0.8.4 never reads the variable — G-2 and G-11 decided by the owner, G-25 reverted
  with a kernel reopen trigger, G-3 narrowed to 150 vs 180.
- **Re-framed §3 around a fixed 60 Hz panel.** No VRR: a stable 60 with V-Sync is the target,
  G-18 leads the shortlist, G-7 is about `fifo`, and every VRR-premised line is withdrawn. §11
  gains rule 13 — adopted is not measured.
- **Corrected the previous edition.** The EPP string set is six at v7.2 and seven at 7.3
  (`custom` was missed); the `bios_min_perf` floor is 7.3 code; the live swappiness is 150 from
  `30-zram.rules`; the wlan0 daily drop is the scheduled router reboot, which a cable does not
  remove.
- **Refreshed every upstream row.** Mainline 7.3.0-rc4, stable 7.2.8, linux-cachyos 7.2.8-1,
  Mesa 26.2.3, gamescope 3.16.30-1, cachyos-settings 1:1.4.1-1, linux-firmware 20260916 with a
  2026-09-11 MES head; `amdgpu_gtt_mgr.c` still registers no dmem region.

## Reproducing the numbers

§10 records both harnesses and their traps. In short: cut each script just before its `MAIN:
ARGPARSE` banner (**L3350** and **L3010** at 7.219.0 — always locate it, never hardcode; across
this rebase it moved 46 and 504 lines), delete the line-3 source guard, shadow `exit`, and
`source` the result as a non-root user with a writable `$HOME` and `/tmp` — **with stderr
visible**, or `_err_loud` refusals vanish.

```fish
sed -n '1,3349p' ry-install.fish | sed '3d' > hi.fish
sed -n '1,3009p' ry-verify.fish  | sed '3d' > hv.fish
```

Array counts must come from live `fish` evaluation, never text parsing; generated bytes must be
measured as written files, never through `string collect`; and the function census must come
from `^function ` at column 0 in source, because the fallen-through top level erases its own
signal handlers before any post-source probe. WARN/INFO text is QUIET-suppressed in the harness
— assert warn branches by rc and JSONL. Determinism this edition: 3/3 renders, sorted
per-generator manifest sha `13cc3bd1e5875e5b` and deploy-order concatenation sha
`cbb4b29f2da14f23` (methods in §10, re-validated against the 7.197.0 fences), Σ 5,599 B across
all seventeen generators, identical from both scripts.
