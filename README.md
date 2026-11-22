# cachyos-tuning-audit

Deep-research audit companion for a CachyOS desktop tuning profile on the Beelink GTR9 Pro
(Ryzen AI Max+ 395 "Strix Halo", gfx1151).

This repository holds the **brief, not the installer**. `cachyos-tuning-audit.md` is pinned to
the [`ry-install.fish` + `ry-verify.fish` pair](#pin) at **7.302.0**, and is ordered by
implementation safety, observation-only actions first, protected decisions last.

**This edition is a re-pin across eighty-three minor versions that moved no performance
scalar.** 7.219.0 → 7.302.0 rewrote five of the seventeen generated bodies and added an
eighteenth, the WirePlumber Bluetooth-roles drop-in (Σ 5,599 → 6,229 B); moved six oracle counts
(`ENV_VARS` 11 → 12, `PKGS_ADD` 17 → 18, `USER_DESTINATIONS` 2 → 3, `_RY_POST_HOOKS` 17 → 18,
ry-install's `_RY_TMPDIR_GLOBS` 6 → 4, ry-verify's argument spec 6 → 5) and added a seventh,
`WP_BLUEZ_ROLES`; removed ry-verify's HTML report layer; and closed one of the brief's own
findings (T2-8). The governor, EPP, DPM and all fifteen cmdline tokens held. The unpublished
`7.219.0 r2` of this brief folds into this release, each of its errata re-verified rather than
copied.

**§3 is a standing hunt for gaming and performance headroom.** Twenty-six gated candidates,
ranked by expected frametime effect, each with a mechanism, a tier, a source and the evidence
that would settle it — plus a measurement protocol, an effort-ordered shortlist, and a protected
list. This edition returns all twenty-six and adds none; no row moved because the owner acted,
and four moved because upstream did — G-24's kernel is the distribution's now. The frame is
unchanged: **the display is a fixed 60 Hz panel with no adaptive sync.**

## Files

| File | Purpose |
|---|---|
| [`cachyos-tuning-audit.md`](cachyos-tuning-audit.md) | the brief |
| `README.md` | this file |
| [`CHANGELOG.md`](CHANGELOG.md) | per-pin history, newest first |

Released as a single `zip -0 -X` archive, top-level directory `cachyos-tuning-audit-v7_302_0`,
documents mode `0644`.

## Pin

Every value in the brief was re-derived from the 7.302.0 scripts themselves: array contents by
live `fish` evaluation, configuration bodies by executing the generator functions. All eighteen
bodies were rendered from **each** script, compared body-for-body across the pair (identical),
and diffed against bodies rendered from the 7.219.0 commits — five changed, twelve
byte-identical, one new.

| Artifact | SHA256 | Size |
|---|---|---|
| `ry-install` `main` | commit `0f7218a` | 4 files |
| `ry-install-main.zip` | `fcd33c48` | 102,187 B |
| `ry-install.fish` | `39a5e513` | 3,962 L / 319,934 B |
| `ry-install README.md` | `bd053f66` | 298 L / 26,386 B |
| `ry-install CHANGELOG.md` | `1eb3f11e` | 327 L / 17,990 B |
| `ry-verify` `main` | commit `ef17ed7` | 4 files |
| `ry-verify-main.zip` | `a92e4e55` | 71,170 B |
| `ry-verify.fish` | `183091c1` | 2,881 L / 220,442 B |
| `ry-verify README.md` | `2c0a5db6` | 122 L / 10,682 B |
| `ry-verify CHANGELOG.md` | `665e8a37` | 266 L / 13,577 B |
| `LICENSE` (both) | `2e1e7c8a` | 21 L / 1,069 B |

The pair was audited from `git clone` of both `main` branches (both pushed 2026-11-21), and the
owner's two GitHub `main` zips, uploaded mid-rebase, match the clones member for member — each
zip's comment is its full commit ID. The zips store no mode bits and git tracks both scripts
`100644`, which is why both READMEs run `chmod +x` in their Quick Start; re-apply `0755` when
repacking. **No release zip was supplied this rebase, so no release anchors are recorded** — do
not reconstruct them. Disambiguate by commit, zip, README or CHANGELOG hash: both repos carry
the same version string by the lockstep rule, so `--version` cannot even tell the two scripts
apart.

The upstream set was re-fetched on 2026-11-22. Mainline is **7.4.0-rc3**; stable is 7.3.5 and
linux-cachyos builds **7.3.5-2**, so the 7.3 facts the last edition carried as dated now
describe the distribution kernel. Mesa's release line is **26.3.1** (CachyOS 3:26.3.1-5), and
both RADV flags the profile ships are still parsed by it. linux-firmware updated GC 11.5.1 MES
again on 2026-10-16 (tag 20261019), and `cachyos-settings 1:1.4.5-1` ships a different twelve
sysctl keys while its udev rule still sets the live swappiness to 150. proton-cachyos moved to
11.0-20261015, gamescope to 3.17.0-1, and MangoHud 0.8.4 is still the latest release. github.com
refused this session, so MangoHud #1794 and systemd #33579 are recorded `source_unreachable` at
their last reading.

## Hardware target

Beelink GTR9 Pro — Ryzen AI Max+ 395 "Strix Halo" (Zen 5, 16C/32T, gfx1151) · Radeon 8060S (40
RDNA 3.5 CUs) · XDNA 2 NPU · 128 GB LPDDR5X-8000 unified, 32 GiB BIOS carveout · dual M.2 NVMe ·
dual 10 GbE (RTL8127) + Wi-Fi 7 (MT7925) + BT 5.4 · AMD rates the part 45–120 W (55 W default)
and Beelink's top chassis mode is 140 W, with an **85 W BIOS ceiling** · CachyOS · systemd-boot.
Display: BenQ PD3420Q, 3440x1440 at a **fixed 60 Hz, no adaptive sync**.

As deployed, **both 10 GbE links are down and `wlan0` carries the default route** (T0-8), the 85
W ceiling frames every performance candidate in §3, and the 60 Hz panel caps what any of them
can show. A recommendation that assumes any of the three away is describing the hardware rather
than the machine.

**The deployed host is forty-seven minor versions behind the artifact** — it runs 7.255.0 (owner
report, 2026-10-27) with no `--verify` baseline recorded, while the pair ships 7.302.0, so no
`--verify` OK count is current and the owner's MES reading of 2026-09-30 predates the 2026-10-16
firmware update.

## Requirements

| Requirement | Minimum |
|---|---|
| Platform | CachyOS (Arch-based), systemd-boot with BLS entries, the ESP mounted at `/boot` (no XBOOTLDR) |
| CPU | matches `Ryzen AI Max` — sole bypass `RY_INSTALL_SKIP_HARDWARE_CHECK=1` |
| Kernel | no floor, neither enforced nor advisory |
| Mesa | no floor, `MESA_MIN` removed |
| systemd | 250 or newer (checked by `ry-install.fish` only) |
| fish | 3.6 or newer, with its default `regex-easyesc` feature on |
| Root filesystem | `ext4`, confirmed by T0-3 |

The profile carries **no kernel or Mesa version gate of any kind**. The CPU-model match is the
only hardware precondition; the installer checks `MODULES` against each installed kernel, a
consistency check rather than a floor, and since 7.260.0 refuses an ESP that is not at `/boot`
or an XBOOTLDR `$BOOT`.

## What the profile configures

| Area | Detail |
|---|---|
| Kernel command line | 15 params. CPU and power: `amd_pstate=active`, `processor.max_cstate=1`, `split_lock_detect=off`, `nowatchdog`. Link latency: `pcie_aspm.policy=performance`, `nvme_core.default_ps_max_latency_us=0`, `usbcore.autosuspend=-1`, `btusb.enable_autosuspend=n`. Wireless: `mt7925e.disable_aspm=1`. Platform: `iommu=pt`, `ipv6.disable=1`, `zswap.enabled=0`, `quiet`. Filesystem: `fsck.mode=force`, `fsck.repair=yes` |
| CPU and GPU power | governor `powersave` (owner decision, 7.217.0), EPP `performance` via udev — the live control under powersave — GPU DPM `high`, driver asserted as `amd-pstate-epp` (a verify-only global). `power-profiles-daemon` and `ananicy-cpp` masked so no second authority competes |
| Packages | 18 added (incl. `cachyos-gaming-applications`, which brings gamescope, MangoHud and Steam, plus `pipewire-jack` and `cachyos-benchmarker`), 9 removed, 11 units masked, RADV Vulkan via chwd and installed when missing. A package in both add and remove sets, a Vulkan package in the remove set, or a unit in both mask and enable sets is refused at preflight |
| Memory and network | 9 sysctl keys at priority 95, loading after CachyOS's vendor `70-cachyos-settings.conf`; BBR + `fq`. Three of the four ArchWiki zram keys are satisfied; the live swappiness is the vendor udev rule's 150. NetworkManager leaves the Wi-Fi P2P device unmanaged |
| DNS | **Nothing.** No upstream, no DoT, no DNSSEC, no NetworkManager `[global-dns]`; per-link DHCP DNS from the router, which forwards to AdGuard over DoT. NetworkManager connectivity checking is off |
| Firewall | nftables default-deny-inbound with inbound IPv4 ping and the ICMPv6 base accept; `ufw.service` masked behind a gate that confirms a live default-deny ruleset first |
| Boot | systemd-boot with `timeout 0`, mkinitcpio `MODULES=(amdgpu)` for early KMS, zstd `-3` |
| Input and audio | libinput ignores the Xbox Wireless Controller (games still read it); SDL games skip the Keychron K2 HE, its Link receiver and the Q0 HE; WirePlumber offers the A2DP and BAP roles only, so no Bluetooth headset profile — LE Audio stays off by owner order |
| Session | **12** environment variables (Proton, DXVK/VKD3D, MangoHud incl. `MANGOHUD_DLSYM=1`, PowerDevil, `GSK_RENDERER=gl`, `RADV_PERFTEST=nggc,nircache`, `SDL_GAMECONTROLLER_IGNORE_DEVICES`) and a 21-directive readout-only MangoHud HUD |

## How the brief is organized

| § | Section | Read it for |
|---|---|---|
| 0 | Provenance | archive hashes and the upstream set — verify before trusting anything |
| 1 | Delta vs 7.219.0 | the value moves release by release, the code and gate moves, and the roster of retired questions |
| 2 | Action queue | the eight T0 results, then tiers T1 through T5 |
| 3 | **Gaming and performance** | the candidate surface, its gates, the measurement method and the 60 Hz frame |
| 4 | Settled | closed by upstream evidence, each claim dated; do not re-research |
| 5 | Corrections | what this edition withdraws or reframes |
| 6 | Security posture | ordered exposure deltas, quantify only |
| 7 | Verify block | post-reboot commands, grouped, all self-resolving |
| 8 | Reference data | counts, scalars, the 15 perf sites, all 18 generated bodies, byte anchors, gates |
| 9 | Verify-surface ownership | which sub asserts which value, the three efficacy paths, and what nothing asserts |
| 10 | Reproduction method | the two harnesses and every trap in them |
| 11 | Scope and output contract | rules and required deliverable shape |

## The safety tiers

| Tier | Blast radius | State at 7.302.0 |
|---|---|---|
| T0 | none — observation only | all eight returned; A3 open for 7.302.0 with the host at 7.255.0 and no baseline, A4 re-targeted to linux-firmware 1:20261019-1 |
| T1 | user scope, no root, no reboot | the HUD is 21 asserted directives; the three user files still have no backup at all |
| T2 | managed config value; self-heals on the next deploy | **T2-8 closed by the artifact** — the live ping assert matches the IPv4 rule line alone; the vendor zram rule governs swappiness |
| T3 | kernel command line; reboot required | 15 tokens; **T3-7** records `nowatchdog`; `max_cstate` KEEP by decision and now read back; `fsck.mode=force` stands |
| T4 | boot chain, firewall handoff, detector severity | the fallback-entry window is conditional on a fallback image; **T4-9 WATCH** — systemd-boot-manager 22+ changes the entry format; the DRIFT design remains open |
| T5 | closed — do not recommend changing | DNS posture, DPM `high`, the `powersave` decision, no version gates, `BLACKLIST_AMDXDNA=false`, LE Audio off, and no `dynamic` or `custom` EPP level |

## What changed in this edition

- **Re-pinned 7.219.0 to the 7.302.0 pair.** Five bodies changed, twelve are byte-identical and
  one is new, Σ 6,229 B, identical from both scripts; `ENV_VARS` 12, `PKGS_ADD` 18,
  `WP_BLUEZ_ROLES` 4, tripwires 22 install / 18 verify. Census 209 / 232 → **255 / 193**;
  harness cuts **L3837 / L2798**.
- **Tracked the moves release by release, from the upload commits.** The SDL ignore list,
  `pipewire-jack` and the Wi-Fi P2P stanza (7.220.0); a WirePlumber soft-mixer rule in and out
  (7.220.0 → 7.229.0); the Xbox controller rule and a third Keychron id (7.248.0); the
  WirePlumber roles drop-in (7.256.0); `--report` removed by owner order (7.264.0).
- **Closed T2-8 on the artifact and re-derived §9.** ry-verify's verify surface is 80 functions
  (+14 / −3, two of the fourteen renames); efficacy is tested in three places,
  `processor.max_cstate` joining the module readback at 7.266.0 and `amd_pstate` status taking
  its expectation from the array at 7.260.0.
- **Added T4-9 and re-scoped T4-1.** systemd-boot-manager 22+ builds entries from
  `/etc/kernel/cmdline`; the repository ships 21-1, which writes a fallback entry only when a
  fallback image exists.
- **Returned all twenty-six G-items.** None moved by owner action; G-24 shrinks to one `uname
  -r`, and G-14's Proton head moved.
- **Folded in the unpublished r2 and corrected the previous edition.** Four release bounds
  recovered from git and T4-6 withdrawn, the GTK rename dated, five FSR4 variables rather than
  three, `--check` never recording `SDBOOT_DROPIN_PRESENT`, ry-verify's load-time dependency
  gates, and `cachyos-gaming-applications` as the gamescope source.
- **Refreshed every upstream row.** Mainline 7.4.0-rc3, stable 7.3.5, linux-cachyos 7.3.5-2,
  Mesa 26.3.1, gamescope 3.17.0-1, proton-cachyos 11.0-20261015, cachyos-settings 1:1.4.5-1,
  linux-firmware 20261019 with a 2026-10-16 MES head, mkinitcpio 42.2-1.

## Reproducing the numbers

§10 records both harnesses and their traps. In short: cut each script just before its `MAIN:
ARGPARSE` banner (**L3837** and **L2798** at 7.302.0 — always locate it, never hardcode; across
this rebase it moved 487 lines down and 212 up), delete the line-3 source guard, shadow `exit`,
and `source` the result as a non-root user with a writable `$HOME` and `/tmp` — **with stderr
visible**, or `_err_loud` refusals vanish — then set `_ROOT_UUID` after the source, because
since 7.250.0 the load-time guard erases inherited globals named like internal state.

```fish
sed -n '1,3836p' ry-install.fish | sed '3d' > hi.fish
sed -n '1,2797p' ry-verify.fish  | sed '3d' > hv.fish
```

Array counts must come from live `fish` evaluation, never text parsing; generated bytes must be
measured as written files, never through `string collect`; and the function census must come
from `^function ` at column 0 in source, because the fallen-through top level erases its own
signal handlers before any post-source probe. WARN/INFO text is QUIET-suppressed in the harness
— assert warn branches by rc and JSONL. Determinism this edition: 3/3 renders, sorted
per-generator manifest sha `b30d856bfa0582a2` and deploy-order concatenation sha
`9964a414979aaa65` (methods in §10, re-validated against bodies rendered from the 7.219.0
commits), Σ 6,229 B across all eighteen generators, identical from both scripts.
