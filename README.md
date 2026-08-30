# cachyos-tuning-audit

Deep-research audit companion for a CachyOS desktop tuning profile on the Beelink GTR9 Pro
(Ryzen AI Max+ 395 "Strix Halo", gfx1151).

This repository holds the **brief, not the installer**. `cachyos-tuning-audit.md` is pinned to
the [`ry-install.fish` + `ry-verify.fish` pair](#pin) at **7.195.0**, edition **r2**, and is
ordered by implementation safety, observation-only actions first, protected decisions last.

**This edition is a structural rebase, not a version bump.** The profile that was one script in
one repository is now two scripts in two repositories, thirty-two releases on. Every count,
every verify-surface attribution and the reproduction method itself was re-derived against both
scripts. Ten of the queue's own items are now closed by the artifact — including both of the
previous edition's FIX candidates — two more were reversed by it, and one was voided outright.

**r2 is a content revision against an unchanged pin**, not a re-pin: the archives, all seventeen
rendered bodies and Σ 5,303 B are byte-identical to r1. What moved is the brief's own accuracy —
§9's ownership map was derived from call sites rather than from prefixes, which corrected three
attributions and surfaced one new finding (T1-5).

**§3 is a standing hunt for gaming and performance headroom.** Twenty-two gated candidates,
ranked by expected frametime effect, each with a mechanism, a tier, a source and the evidence
that would settle it — plus a measurement protocol, an effort-ordered shortlist, and a protected
list. Every G-item is returned with its gate state each rebase.

**No performance value has changed since 7.130.0 — sixty-five releases.** All four performance
scalars are byte-identical, in both scripts.

## Files

| File | Purpose |
|---|---|
| [`cachyos-tuning-audit.md`](cachyos-tuning-audit.md) | the brief |
| `README.md` | this file |
| [`CHANGELOG.md`](CHANGELOG.md) | per-pin history, newest first |

Released as a single `zip -0 -X` archive, top-level directory
`cachyos-tuning-audit-v7_195_0_r2`, documents mode `0644`.

## Pin

Every value in the brief was re-derived from the 7.195.0 scripts themselves: array contents by
live `fish` evaluation, configuration bodies by executing the generator functions. All seventeen
bodies were rendered from **each** script, compared body-for-body across the pair, and diffed
against the previous edition's fences.

| Artifact | SHA256 | Size |
|---|---|---|
| `ry-install-main.zip` | `bc566af6` | 66,906 B |
| `ry-install.fish` | `604420a2` | 3,413 L / 211,813 B |
| `ry-install README.md` | `39837e53` | 298 L / 18,605 B |
| `ry-install CHANGELOG.md` | `6fef1501` | 133 L / 4,420 B |
| `ry-verify-main.zip` | `8b1c383d` | 48,386 B |
| `ry-verify.fish` | `c0d13d60` | 2,591 L / 158,531 B |
| `ry-verify README.md` | `ec8c1c8a` | 121 L / 7,115 B |
| `ry-verify CHANGELOG.md` | `be75eccf` | 92 L / 3,140 B |
| `LICENSE` (both) | `2e1e7c8a` | 21 L / 1,069 B |

The copies audited are the GitHub `main` zips (git-archive form, topdirs `ry-install-main` and
`ry-verify-main`, no mode bits). **No release zip was supplied this rebase, so no release
anchors are recorded** — do not reconstruct them, and re-apply `0755` to each script when
repacking. Disambiguate by zip, README or CHANGELOG hash: both repos carry the same version
string by the lockstep rule, so `--version` cannot even tell the two scripts apart.

The upstream set was re-fetched in full on 2026-08-29. Mainline is **7.2.0 final**,
linux-cachyos has moved off the 7.1 line to **7.2.2-1**, and Mesa's `VERSION` answered this
time — 26.3.0-devel is a fetched value again, not a carried one, and the `source_unreachable`
marker is retired. proton-cachyos is unchanged at 11.0-20260703; MangoHud #1794 and systemd
#33579 are both still open.

## Hardware target

Beelink GTR9 Pro — Ryzen AI Max+ 395 "Strix Halo" (Zen 5, 16C/32T, gfx1151) · Radeon 8060S
(40 RDNA 3.5 CUs) · XDNA 2 NPU · 128 GB LPDDR5X-8000 unified · dual M.2 NVMe · dual 10 GbE
(RTL8127) + Wi-Fi 7 (MT7925) + BT 5.4 · 140 W TDP with an **85 W BIOS ceiling** · CachyOS ·
systemd-boot.

As deployed, **both 10 GbE links are down and `wlan0` carries the default route** (T0-8), and
the 85 W ceiling frames every performance candidate in §3. A recommendation that assumes either
away is describing the hardware rather than the machine.

**The deployed host is thirty releases behind the artifact** — it runs 7.165.0 while the pair
ships 7.195.0. Every host observation in the brief is historical until the next deploy, and no
`--verify` OK count is current.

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
precondition — a posture the 7.1 to 7.2 kernel move confirms costs nothing.

## What the profile configures

| Area | Detail |
|---|---|
| Kernel command line | 14 params. CPU and power: `amd_pstate=active`, `processor.max_cstate=1`, `split_lock_detect=off`. Link latency: `pcie_aspm.policy=performance`, `nvme_core.default_ps_max_latency_us=0`, `usbcore.autosuspend=-1`, `btusb.enable_autosuspend=n`. Wireless: `mt7925e.disable_aspm=1`. Platform: `iommu=pt`, `ipv6.disable=1`, `zswap.enabled=0`, `quiet`. Filesystem: `fsck.mode=force`, `fsck.repair=yes` |
| CPU and GPU power | governor `performance`, EPP `performance` via udev, GPU DPM `high`, driver asserted as `amd-pstate-epp` (a verify-only global). `power-profiles-daemon` and `ananicy-cpp` masked so no second authority competes |
| Packages | 17 added (incl. `cachyos-gaming-meta`, `cachyos-benchmarker`), 9 removed, 11 units masked, RADV Vulkan via chwd. A package in both add and remove sets, or a unit in both mask and enable sets, is refused at preflight |
| Memory and network | 9 sysctl keys at priority 95, loading after CachyOS's vendor `70-cachyos-settings.conf`; BBR + `fq`. Three of the four ArchWiki zram keys are now satisfied — two by the profile, one by the vendor |
| DNS | **Nothing.** No upstream, no DoT, no DNSSEC, no NetworkManager `[global-dns]`; per-link DHCP DNS from the router, which forwards to AdGuard over DoT |
| Firewall | nftables default-deny-inbound with inbound IPv4 ping and the ICMPv6 base accept; `ufw.service` masked behind a gate that confirms a live default-deny ruleset first |
| Boot | systemd-boot with `timeout 0`, mkinitcpio `MODULES=(amdgpu)` for early KMS, zstd `-3` |
| Session | **9** environment variables (Proton, DXVK/VKD3D, MangoHud, PowerDevil, and `GSK_RENDERER=gl`) and a 19-directive readout-only MangoHud HUD |

## How the brief is organized

| § | Section | Read it for |
|---|---|---|
| 0 | Provenance | archive hashes and the upstream set — verify before trusting anything |
| 1 | Delta vs 7.163.0 r2 | what moved across the split, and the roster of retired questions |
| 2 | Action queue | the eight T0 results, then tiers T1 through T5 |
| 3 | **Gaming and performance** | the open candidate surface, its gates and the measurement method |
| 4 | Settled | closed by upstream evidence, each claim dated; do not re-research |
| 5 | Corrections | what this edition withdraws or reframes |
| 6 | Security posture | ordered exposure deltas, quantify only |
| 7 | Verify block | post-reboot commands, grouped, all self-resolving |
| 8 | Reference data | counts, scalars, the 17 perf sites, all 17 generated bodies, byte anchors, gates |
| 9 | Verify-surface ownership | which sub asserts which value, and what nothing asserts |
| 10 | Reproduction method | the two harnesses and every trap in them |
| 11 | Scope and output contract | rules and required deliverable shape |

## The safety tiers

| Tier | Blast radius | State at 7.195.0 |
|---|---|---|
| T0 | none — observation only | all eight returned; T0-7's result is now historical |
| T1 | user scope, no root, no reboot | `cpu_stats` reversed to active; the `.ry.orig` preserve is gone, so user files have no backup at all; **T1-5 INFO** — the HUD grep surface is 7 of 19 |
| T2 | managed config value; self-heals on the next deploy | no open FIX — T2-6 shipped; nftables order KEEP; `energy_uj` DECLINED |
| T3 | kernel command line; reboot required | no open FIX — T3-5 shipped; `fsck.mode` reversed to `force`; `max_cstate` KEEP by decision |
| T4 | boot chain, firewall handoff, detector severity | fallback-entry window, ufw gate and the DRIFT design remain open |
| T5 | closed — do not recommend changing | DNS posture, DPM `high`, no version gates, `BLACKLIST_AMDXDNA=false` |

## What changed in this edition

- **Re-pinned 7.163.0 r2 to the 7.195.0 pair.** `KERNEL_PARAMS` 15 → 14, `ENV_VARS` 10 → 9,
  `PKGS_ADD` 16 → 17, `_RY_ARGPARSE_SPEC` 6 → 3 install / 5 verify, and Σ across the seventeen
  generated bodies 5,393 → **5,303 B**. Five bodies changed; twelve are byte-identical.
- **Rebuilt for two scripts.** The count oracle is now two tables (20 install / 18 verify), the
  perf-change site list grew from 11 to **17**, dependencies are install-only (37 + 9, and
  ry-verify runs no dependency phase at all), and §9's verify census moved 62 → **66** functions
  after five rebases of no movement.
- **Added a new invariant: cross-script generator equality.** All seventeen bodies render
  byte-identically from both scripts. It is the only check that catches a lockstep break in an
  embedded value.
- **Both FIX candidates closed by the artifact.** T2-6 shipped — `_vss_nm` asserts
  `autoconnect-retries-default=0` first, in emission order. T3-5 shipped — `amd_iommu=on` is
  gone and `iommu=pt` is the load-bearing half.
- **Recorded two reversals.** `fsck.mode` went back to `force` (T3-3) and MangoHud `cpu_stats`
  is active again (T1-1). A recorded maintainer decision is closed, not permanent.
- **T1-4 is void and §6 gained an entry for it.** The `.ry.orig` first-adoption preserve was
  removed at 7.176.0; the two user files now have no backup of any kind, which is why G-9's
  logging block must not be hand-added to the managed HUD file.
- **Narrowed G-3 and closed two of its axes.** The CachyOS vendor file already sets
  `vm.page-cluster=0`, and 7.195.0 added `vm.watermark_scale_factor=125`. Three of the four
  ArchWiki zram keys are satisfied; only swappiness differs, against a wiki value rather than a
  kernel default.
- **Withdrew `amdgpu.gttsize`.** Upstream marks it deprecated and slated for removal, and its
  permission is 0600, not 0644. `ttm.pages_limit` is the supported GTT knob.
- **Scoped the presence-vs-efficacy finding.** `_vrk_param_rejects` now reads the boot ring
  buffer and matches parser complaints against managed tokens in two tiers — the direct answer
  to the class of gap `amd_iommu=on` exposed. Everything else is still presence-only.
- **Voided the `--verify` OK count.** The host is deployed at 7.165.0 against a 7.195.0
  artifact. No figure in any prior edition is current; re-baseline after the next deploy.
- **Refreshed every upstream row** against `v7.2` sources, and added `amd_pstate.epp_boost`
  (G-21, zero occurrences — still unmerged) and the GTK renderer set (`ngl` is no longer a
  documented value; `gl` is).

### r2, against the same pin

- **Rebuilt §9's ownership map from call sites instead of prefixes.** Three attributions were
  wrong in r1: `_vss_orphan_masks` belongs to `_verify_static_services`, not
  `_verify_static_system`; the two `_vmh_*` subs belong to `_ry_validate_mkinitcpio_hooks`, which
  `_verify_static_syntax` calls with `--existence-only`; and `_vrsv_nft_assert_ping` is nested
  under `_vrsv_chk_nftables` rather than a sibling of it.
- **Added T1-5.** `_verify_static_user` iterates `$ENV_VARS` but checks the HUD against **seven
  literals hardcoded in the verifier** out of nineteen active directives — and that list did not
  move when 7.195.0 activated `cpu_stats`. INFO, because the checksum path still catches a
  hand-edit.
- **Qualified every "unasserted value" claim, T2-6's history included.** `_vsc_check_one`
  SHA256-compares all seventeen destinations, user files included, so a missing `_chk_grep` costs
  diagnosability and coverage of an override in a *different* file — not detection.
- **Corrected the SERVICE KEYS global count**: the block declares **17** install-side and 18
  verify-side, which is what leaves 15 / 16 service keys after stripping the two internal
  validation arrays.
- **Format:** prose re-flowed to the 96-character house wrap (r1 ran to 98 in 33 places), and the
  one non-self-resolving fence line is now `command -q`-guarded.

## Reproducing the numbers

§10 records both harnesses and their traps. In short: cut each script just before its
`# ── MAIN: ARGPARSE` banner (**L3293** and **L2502** at 7.195.0 — always locate it, never
hardcode), delete the line-3 source guard, shadow `exit`, and `source` the result as a non-root
user with a writable `$HOME` and `/tmp` — **with stderr visible**, or `_err_loud` refusals
vanish.

```fish
sed -n '1,3292p' ry-install.fish | sed '3d' > hi.fish
sed -n '1,2501p' ry-verify.fish  | sed '3d' > hv.fish
```

Array counts must come from live `fish` evaluation, never text parsing; generated bytes must be
measured as written files, never through `string collect`; and the function census must come
from `^function ` at column 0 in source, because the fallen-through top level erases its own
signal handlers before any post-source probe. WARN/INFO text is QUIET-suppressed in the harness
— assert warn branches by rc and JSONL. Determinism this edition: 3/3 renders, sorted per-file
manifest sha `34b27247cdcccfe9`, Σ 5,303 B across all seventeen generators, identical from both
scripts.
