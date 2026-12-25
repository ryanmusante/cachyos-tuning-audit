# Changes for cachyos-tuning-audit

Newest first. Version numbers follow the pinned companion pair. Each entry describes its own revision. For current behavior use the [audit](cachyos-tuning-audit.md).

[README](README.md) · [Full audit](cachyos-tuning-audit.md) · [Table of contents](cachyos-tuning-audit.md#toc) · [Reference index](cachyos-tuning-audit.md#index)

## 7.312.0 · 25 December 2026

The companion releases are **7.312.0**, cross-checked against [`gtr9-postboot-log-analysis` `7.42.0`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/663a1856e2df57debcbb368f89ee6177eb168fde) and [`gtr9-pro-bios-reference` `1.11.3`](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/a5ca3248d90cd3f332f8d6f4646748b1559bb2de). This edition upgrades the [`7.311.0` r2 release](https://github.com/ryanmusante/cachyos-tuning-audit/tree/46092d895650e488e1e8788167e5b05616d7fab7), re-verifies upstream kernel, mirror, firmware and tracker sources as of `2026-12-25`, adds a complete Table of Contents (`#toc`), uniform subsection numbering (`0a`–`13c`) and a three-part Reference Index (`#index`) and expands the gaming and performance section to 40 source-rated candidates (`G-1` to `G-40`).

### Source and evidence

- Re-pinned to [`ry-install` `82d7513c`](https://github.com/ryanmusante/ry-install/commit/82d7513c05cd9b9bd527f99461a3b078e2c1503b) (`4,561` lines, `405,650 B`, SHA-256 `d469d26f23fb3ffce50f728fc436a5e5ec4b854cb2c6f08749e33a5edc5d8e0a`) and [`ry-verify` `b179ac76`](https://github.com/ryanmusante/ry-verify/commit/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359) (`3,353` lines, `295,723 B`, SHA-256 `76de80414cbd40ba6506913873e31fb9b66dd21c2d153b8ac2a8201d0f9c8605`), committed `2026-12-24` UTC and current on `main` on `2026-12-25`. Noted that `ry-install`'s Git tag remains on `ec412a55` and that both `README.pdf` files (`19` and `10` pages) are standalone ReportLab guides rather than verbatim `README.md` exports ([§0b](cachyos-tuning-audit.md#sec-0b)).
- Cross-audited `gtr9-postboot-log-analysis` `7.42.0` (`build_report.py`, `9,036` lines, SHA-256 `6d82b785205fdbc03204cd033ada7d0d2ef3d023187dbe92f507eabeeef91198`): confirmed it embeds rule logic tested through `ry-install` / `ry-verify` `7.312.0` (`--bugreport` + `--verify` JSONL pairing with `--check` logs rejected, `4,096`-character overridden-parameter cmdline scan, `drive-health` and `machine-check` `HIGH`, `verify-unlogged` and `systemd-oomd` `MED`, `machine-check-corrected` and `start-failed` `WATCH`, `kernel-trace` `LOW`, split `aer-firmware`/`fan-speed`/`usb-lpm`/`audio-default` `INFO`, GPU compute-queue resets and 11-target `pending-apply` retry rules) with zero embedded host telemetry, leaving `A3`–`A6` dependent on local host captures ([§§0a–b](cachyos-tuning-audit.md#sec-0a), [§1b](cachyos-tuning-audit.md#sec-1b), [§7h](cachyos-tuning-audit.md#sec-7h)).
- Verified `0 B` default generated-output delta between `7.311.0` and `7.312.0`: both scripts render identical `18` files (`6,314 B`, sorted manifest `7fef0e02680e825f7ab9a733aa03e60db347380f13f55639f03631fa09e5c579`, deployment stream `89ac55f0584dcf7e199c6992565c47a7d9bec1ec19dab7c9cb64a183ff85888f`). Under non-default `BLACKLIST_AMDXDNA=true`, `/etc/modprobe.d/60-ry-modules.conf` shortened from `173` to `166 B` (`-7 B`) on a comment update ([§§1a–b](cachyos-tuning-audit.md#sec-1a), [§8d](cachyos-tuning-audit.md#sec-8d), [§10a](cachyos-tuning-audit.md#sec-10a)).
- Updated pair metrics: `fish` function declarations `261 / 201` → `290 / 217` (noting two embedded `awk` functions at column zero inside `_ry_sourced_var`), shared names `83` (`62` equal, `21` different) → `85` (`59` equal, `26` different; adds `_hand_sudo` and `_db_lck_held`), 14-prefix verification group `83` → `89`, embedded constants `47 / 43` (`42` shared equal) unchanged, `22 / 18` length assertions unchanged and installer required dependencies `42 + 7` → `45 + 7` (`pacman-conf`, `sort`, `truncate`, plus startup `sh` at `I201`).
- Remapped every `I<line>`, `V<line>` and companion `README.md#L…` reference to the `7.312.0` commit SHAs.

### Upstream updates on 2026-12-25

- **Linux `7.3.11` and CachyOS `7.4.0` rollout (`A5`, `G-24`).** Upstream [Linux `7.3.11`](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.11) shipped on `2026-12-23` carrying `commit 8125240b6d69` (`drm/amdgpu/gfx11: disable gfx pipe1 support`, closing `#6107`), and `6.18` LTS reached `6.18.71`. Across CachyOS mirrors on `2026-12-25`, `cachyos-znver4` ships `linux-cachyos 7.4.0-4`, `linux-cachyos-eac 7.4.0-3` and `linux-cachyos-lts 6.18.69-1`, and `cachyos-v3` ships `7.4.0-3` and `eac 7.4.0-2` (all single-pipe), whereas `generic` and `cachyos-v4` remain on `7.3.9-1` ([§§0c–d](cachyos-tuning-audit.md#sec-0c), [§2b](cachyos-tuning-audit.md#sec-2b), [§4a](cachyos-tuning-audit.md#sec-4a)).
- **Boot manager `26-1` and `systemd 263-1` (`T4-9`, `§4a`).** Unpacked `systemd-boot-manager 26-1` (`fbc4de66…`, `sdboot-manage` SHA-512 prefix `17bf6ef28fbe`): it skips `bootctl update` when the ESP's `systemd-boot` version is already current and relaxes `mkinitcpio` to `initramfs` (`is_mkinitcpio_installed()`), while preserving `25-1`'s `32`-field option duplication, `REMOVE_EXISTING="yes"` wipe, `linux-cachyos-eac` exclusion and stale-`root=` second-token append. Arch `core` advanced to `systemd 263-1` (`2026-12-24`) with no breaking change to managed settings ([§0d](cachyos-tuning-audit.md#sec-0d)).
- **Firmware `20261224`, Gamescope `3.17.4` and live primary pages.** Inspected upstream `linux-firmware` tag `20261224` (`6569e83cfaab`, in Arch `core-testing` `20261224-1`): `GC 11.5.1` MES (`0x96`), KIQ (`0x75`) and PFP (v1.0) binaries are byte-identical to `20261124`, while `MT7925` Wi-Fi/BT firmware advances to patch header `20261126112940a` ([§0d](cachyos-tuning-audit.md#sec-0d), [G-8](cachyos-tuning-audit.md#g-6-10), [§5b](cachyos-tuning-audit.md#sec-5b)). `gamescope` updated to `3.17.4-2` on `generic`, `v3` and `znver4` ([G-15](cachyos-tuning-audit.md#g-11-20), [G-24](cachyos-tuning-audit.md#g-21-26)). Verified `amd.com` Ryzen AI Max+ 395 (`45–120 W` cTDP, `100 °C` Tjmax), `docs.vulkan.org`, `registry.khronos.org` and GitHub trackers including [`ROCm/TheRock` #10703](https://github.com/ROCm/TheRock/issues/10703) live over HTTP 200 ([§12](cachyos-tuning-audit.md#source-register)).

### Companion 7.312.0 verification and gate updates

- **Boot-entry and cmdline verification (`T3`, `T4-3`, `§§9a–c`).** Documented `ry-verify` `7.312.0`'s `systemd-boot`-faithful parser (`_vsb_entry_read`), missing-kernel entry detector (`_vsb_entry_gap`, plus `ry-install` `_pbs_check_kernels` exit `4`), final `root=UUID=` assertion (`V1524–1527`) and trailing kernel-parameter override detector (`_kp_last`, failing `--verify` and exiting `10` in `--check`), while keeping the residual boundary explicit for deleted non-kernel/`eac` entries and EFI `@saved` boot selection.
- **Daemon-faithful parsers, dormant firewall and silent `--check` (`§1b`, `T4-4`, `§6a`, `§9`).** Added `_ry_sourced_var`, `_chk_bash_syntax`, `_vss_nft_load`, `flags dormant` `inet filter` rejection, live + enabled `nftables` requirement before `ufw` masking, `--check` exit `10` on inactive `systemd-resolved.service`, self-managed `MT7925` WIPHY regulatory-domain checks (`_vre_regdom`, plus updated §7e `iw reg get` filter), `LC_ALL=C.UTF-8` multibyte locale protection (`_hand_sudo`), builtin-shadowing erasure, UTF-8/noncharacter/PUA `ENV_VARS` guards, `pacman`-lock gates and 11-target `pending-apply` tracking.
- **Companion defect ledger (`§11c`).** Marked historical governor/EPP/DPM changelog dates and the `ry-install` OptiScaler claim fixed in `7.312.0`, updated line references on the remaining four items and noted the stale `ry-install` tag, `ry-install`-only `sh(1)` check and `gtr9pro-bios-reference` redirect link.

### Gaming and performance enhancements

- **Expanded 40-candidate matrix (`G-1` to `G-40`, `§3b`).** Added seven Strix Halo gaming and unified-memory levers: Linux `7.4` `AMD-Vi PerfOpt` (`commit b32ecac779bb`, arming `PerfOptEn` on top of `iommu=pt` identity mode while keeping NPU/USB4 IOMMU active, `G-34`), BIOS `Auto` (`120 W`) vs profile `85 W` SPL/PPT ceiling reconciliation from `gtr9-pro-bios-reference` `1.11.3` (`G-35`), Zen 5 dual-CCD (`2 × 32 MiB` L3) `PROTON_CPU_TOPOLOGY` / `taskset` single-CCD isolation (`G-36`), live `/dev/ntsync` open file-descriptor verification (`G-37`), RDNA 3.5 `PROTON_FSR4_UPGRADE=1` (`FSR 4.1.1` `int8`) upscaling at `3440 × 1440` `60 Hz` (`G-38`), `vkd3d-proton 3.2` UMA `VKD3D_CONFIG=no_upload_hvv` upload-heap triage (`G-39`) and KWin `6.8.4` Wayland direct scanout unified-memory bandwidth conservation plus `> 2.1 GHz sclk` page-fault triage (`G-40`).
- **Actionable `3440 × 1440` `60 Hz` launch playbook and live PID probe (`README.md`, `§§3b.3`, `3c`, `3e`).** Added a symptom-indexed Steam launch-option table and extended the game-PID inspector to read `Cpus_allowed_list`, FSR 4 / topology variables and open `/dev/ntsync` descriptors in `/proc/<pid>/fd`.

### Structure, navigation and verification

- Standardized all three files (`CHANGELOG.md`, `README.md`, `cachyos-tuning-audit.md`) on clean native GitHub Markdown tables, ordered lists and semantic alert callouts with zero embedded diagrams or ASCII box-drawing blocks, while preserving all 13 legacy HTML section anchors and the strict three-file repository layout.
- Added a full hierarchical [Table of contents](cachyos-tuning-audit.md#toc), uniform numbering across all sections and subsections (`0a`–`13c`, `3b.1`–`3b.6`, `01`–`18`), section-break navigation links and a three-part [Reference index](cachyos-tuning-audit.md#index) covering `A1`–`A6`, `T0`–`T5`, `G-1`–`G-40`, managed files `01`–`18` and an alphabetical `A`–`Z` parameter, hardware and symbol directory.
- Executed multi-pass isolated `fish 3.6.0` generator, validator and parser checks (`36` §9d cases, `mawk 1.3.4` §7b and §3d screens, `fish --no-config --no-execute` across every fenced `fish` block, line-anchor verification against `7.312.0` and ToC/Index/link/table audits).

## 7.311.0 · 22 December 2026

The companion releases are 7.311.0. This edition replaces the [first upload of 7.311.0](https://github.com/ryanmusante/cachyos-tuning-audit/tree/c884e8ff2c2beee1f4e0602d4b4a3265e62ea256). It rechecks every sentence, number, link and command of the three files and removes repetition. The audit's Sources section lists the linked pages that could not be read. The sections of this entry from "Source and evidence" on describe the first upload and are unchanged.

### Corrected

- **A5.** Every 7.4 release candidate also runs the second graphics pipe, and [#6107](https://gitlab.freedesktop.org/drm/amd/-/work_items/6107) reports the hang on 7.4.0-rc1. The verdict, the README and the gaming shortlist named only 7.3.0 to 7.3.10.
- **Linux 7.4.0** reached CachyOS's Zen 4/5 repository on 2026-12-22. The A5 steps use it where it is available and install LTS as the fallback in every case. Linux 7.4 also brings PerfOpt, a faster path to system memory for integrated GPUs (§6a). Mesa 26.3.3 is now in every CachyOS repository except the generic one (§0d).
- **A5 steps.** Copying the hand-written entries now has tested commands. The boot partition is normally readable only by root, and a wildcard in fish then fails with a misleading message. The steps now warn that an interrupted upgrade can leave nothing bootable, and they show the loader menu for ten seconds while a new kernel is tested.
- **6.18 LTS.** The audit now names what differs on the kernel that A5 installs as the fallback: a dynamic EPP switch (§4b), a harmless `split_lock_detect` log line (§7b), no CPPC floor attributes (G-23) and a plainer build (A5).
- **Proton.** The native PipeWire driver is the default, not PulseAudio (G-13). FSR 4 stays off on integrated GPUs until a launch option turns it on, and version 4.0.0 fails on this GPU by default (§3c).
- **MangoHud.** On this APU the HUD's `vram` figure already includes GTT (G-2). With `gamescope --mangoapp`, a Vulkan title draws a second HUD unless it starts with `MANGOHUD=0` (§3c).
- **Boot manager.** `DEFAULT_ENTRY=manual` has no effect in any audited version (T4-3). A §7b screen with no entry row, skip message or error means that no regular Linux entry exists. `eac-setup` copies the options of the running system, and of the packaged managers only 25-1 skips `linux-cachyos-eac` (§4a).
- **Wi-Fi.** A link count of 1 in §7e is a Wi-Fi 7 connection with one link, not multi-link.
- **Sources.** AMD's ROCm guide recommends a small graphics reservation on these APUs (G-2). ESnet recommends the default network budget (§4e). CachyOS warns of lockups with ADIOS (§3g). The `nircache` fix shipped in [Mesa 26.2.0](https://docs.mesa3d.org/relnotes/26.2.0.html). MES revisions now name firmware tags, because two September 2026 tags differ (§4d).
- **Ratings.** G-2, G-18 and the two `RADV_PERFTEST` flags now follow the terms in §4g, and G-21 and G-24 give the kernel status instead. The scope of the §4g table is stated.
- **Releases.** The governor returned to `performance` in 7.209.0, not 7.211.0. The MT7925 option returned in 7.123.0, not 7.129.0. The verifier has covered every HUD directive since 7.197.1, not 7.198.0.
- **Script rules.** A failed package step always holds the `PKGS_DEL` removal. A full install does not run the `--install-file` hooks. The systemd 250 check also covers the four single boot files (§§8f–8g).
- Added a third open RADV hang on this GPU (§3c) and three missing entries to the list of open questions (§5c).
- Named the defects found in the two companion repositories for their next release (§11c).

### Statements in older entries

- The first upload said that all results match the 7.310.0 r2 tables apart from new behavior. One line there was wrong. Before the hook runs only a failed write or readback returns 1. An unmanaged target returns 2 and a gate refusal 3, in both releases.
- The first upload said that the kernel-log checks were broken in earlier editions. Only 7.310.0 r2 used `journalctl --kernel`. The editions from 7.195.0 r2 to 7.302.0 used `journalctl -k`, so readings taken with those stand.
- The first upload said that earlier editions never explained the reconciliation classes. Those from 7.135.1 to 7.302.0 did, as tiers 1 to 3.
- The first upload said that no change to the user's machine is implied. A5 does ask for a kernel change.
- The first upload said that every unread page was replaced or listed. The Gamescope repository page was neither. Its link now goes to the README of the tagged release.
- 7.158.0 took disabled ASPM on every link as proof that `pcie_aspm.policy=performance` does real work. The reading shows only the link state (T0-2).
- 7.162.2 called MES `0x86` a hang fix for this GPU. Hangs were later reported with `0x88`, `0x92` and `0x96` (A5).
- 7.163.0 r2 said that `MANGOHUD=1` does not reach a game running inside Gamescope. It does (§3c).

### Tested

- Ran both scripts, six revisions of the boot manager, the upgrade to Linux 7.4.0 with LTS beside it and the command blocks of §§0d to 7h on a test system built from real CachyOS and Arch packages. The loader commands of A5 ran in a virtual machine with EFI firmware. §10c lists the results and what the test system cannot show.
- Read both companion `README.pdf` files. Each contains every word of its README.
- The §7c blocks now read the idle driver and both CPPC floor attributes. The §7g check names the driver whose library is missing. The calculator prints the size of both tail samples. The systemd-oomd filter no longer matches a line that only counts candidates (§7e).

### Merged and trimmed

- §1c and the list in §3f are now part of T5, the table under T4-9 is part of §4a, and the tables in §§3a, 4d and 7h went to the sections that already held their facts. Four command blocks are gone, because §7 now makes their reads.
- Every finding ID, hash in use, generated body, anchor and open question is kept. Protected decisions are unchanged.
- The introduction to the historical entries now points to the sections that replace them. The entries are unchanged.
- `cachyos-tuning-audit.md` went from 2,214 lines and 262,239 bytes to 2,131 lines and 274,203 bytes, including the new evidence.

### Source and evidence

- Re-pinned to [ry-install 484f3d16](https://github.com/ryanmusante/ry-install/commit/484f3d16459c77a0d9546f2469a4f93037932c33) and [ry-verify 373f440c](https://github.com/ryanmusante/ry-verify/commit/373f440c1b13bb6f45f3b322ec27a4906115c5b5), both 7.311.0 of 16 December 2026. Every uploaded file matched GitHub byte for byte, and both `main` branches still pointed at these commits on 22 December.
- Reproduced the 7.310.0 render first, 6,258 bytes and both published digests. 7.311.0 renders 6,314 bytes from either script. Only the nftables ICMPv6 comment changed (+56 bytes). New digest prefixes are `7fef0e02680e825f` for the manifest and `89ac55f0584dcf7e` for the ordered stream.
- Function counts 260 / 199 → 261 / 201. Both scripts add `sudo`, the verifier adds `_ry_bounded`. 83 shared names, 62 equal and 21 different. The 83-function verification group and the 22 / 18 count literals are unchanged. No tuning value, array or managed path changed.
- Remapped every installer and verifier line reference by a line-level diff. Moved upstream citations to Linux 7.3.10 and 7.4, Mesa 26.3.3, Proton-CachyOS 11.0-20261204, Gamescope 3.17.3 and systemd 262.3 after comparing the cited lines.
- Checked two new package captures and their signatures, systemd-boot-manager 25-1 and linux-firmware-amdgpu 1:20261124-1. The two packages they replace are now linked from the CachyOS archive, whose copies match the recorded hashes.

### New findings

- **A5.** Linux 7.3 enabled a second graphics pipe on this GPU. It hangs games and KWin, and Linux 7.4 removes it. No 7.3 release through 7.3.10 has the fix, but the 7.3.11 review patch does. The GC 11.5.1 firmware header confirms that this chip takes the two-pipe path. 6.18 LTS lacks the pipe, but the same hang log was reported there too. §2 gives the kernel change in a safe order. G-24 is withdrawn as a tuning idea.
- **A6.** An open report has an AI Max+ 395 desktop hard-resetting when every display powers off. Added one log check. No kernel parameter is proposed.
- **T4-9.** The listed boot manager is 25-1. It still repeats the 15 options and now adds a second root when the file's root is stale.
- Added G-27 to G-33: input latency, package architecture, platform profile, clocksource, per-title scheduler slice, GFX power gating and the C-state cap. Each has an expected gain, a risk, a gate and a fish read.
- Added a source rating for every managed setting (§4g), a list of reviewed levers that stay out (§3g) and a log table for GPU hangs (§7d).
- MangoHud 0.8.4 reads CPU temperature as 0 °C on Strix Halo. The fix is in 0.8.5-rc1. Keep `cpu_temp` off until then.
- Added measured support for the governor and EPP pair from another AMD APU (T5), and why the unmerged `epp_boost` option would change nothing at this profile's EPP value (G-21).
- Reworked G-16. Linux 7.2 added L3-aware scheduling, which CachyOS builds in and which can be switched at run time for a direct comparison. 6.18 LTS lacks it.
- Added two reported MT7925 faults to rule out in G-8. The multi-link freeze is fixed in 7.3.6 and later.
- Recorded that `REMOVE_EXISTING="yes"` also deletes the Easy Anti-Cheat boot entry, which the manager does not write back (§4a).
- Added a check that both Vulkan drivers find their libraries (§7g) and a read for systemd-oomd kills (§7e, G-3).

### Corrections and verification

- Traced every 7.311.0 change that affects a gate, exit code, check, warning or recovery rule (§1b). Active but not enabled services now fail, symlinks no longer count as recovery copies, and an unresolved device-mapper or md root is judged by name.
- Added the caveat that copies from 7.176.0–7.308.x can hold ry-install's own content.
- Rebuilt the lost fixtures from the audit text and ran 194 cases per release under fish 3.6.0, 3.7.0, 4.0.2, 4.9.3 and 4.10.0. All five agree. Results match the 7.310.0 r2 tables except where 7.311.0 changed behavior.
- **Both kernel-log checks were broken.** `journalctl --kernel` does not exist, so the blocks in §7b and §7d showed an option error and no log lines in earlier editions. They now use `--dmesg`. Repeat any earlier reading taken with them.
- The frametime calculator now counts a frame as late above 1.5 refresh intervals. The old limit of one interval counted about half of a perfect 60 fps run.
- Replaced the §10b commands and the frametime command. Both needed files that were never in this repository. The new blocks are self-contained and tested under gawk and mawk.
- Defined the three reconciliation classes in §8f. Earlier editions used the numbers without saying what they mean.
- Replaced or listed every page that could not be read (Sources).
- A2, A3 and A4 stay open. Protected decisions are unchanged. No change to either companion repository or to the user's machine is implied by this release.

### Trimmed

- The upload-by-upload history from 7.302.0 to 7.310.0, the corrections already merged into their sections and repeated evidence warnings. They remain in the [7.310.0 r2 edition](https://github.com/ryanmusante/cachyos-tuning-audit/blob/6360cb000e7518cd27c9184d2d5533a8bbfcbec9/cachyos-tuning-audit.md). Every finding ID, hash in use, generated body and anchor is kept.
- `cachyos-tuning-audit.md` went from 2,741 lines and 266,882 bytes to 2,214 lines and 262,239 bytes, including the new material above.

## 7.310.0 r2 · 13 December 2026

The companion releases remain 7.310.0. This is a documentation and test revision.

- Trace a boot-file failure through exit 1, including an unsuccessful restore before hook dispatch. Qualify the meaning of absence markers and the limited backup scan.
- Reconcile every intended kernel with its images and entries. Explain the historical 21-1 fallback path and the 24-1 preset override and directory checks.
- Cover CR, LF and CRLF in the entry diagnostic. Check for universal variable conflicts before isolated verification and document the possible effects of turbostat.
- Distinguish the exact silent service test from full verification and separate package failures from later phase execution.
- Check the six detached package signatures against published fingerprints. Extend the isolated runtime checks to fish 4.9.3.
- Refine the shader-cache, frame cap, logging and queue priority checks. Document the exact percentile and tail calculations and include a raw CSV calculator in the evidence archive.

## 7.310.0 · 13 December 2026

### Source and evidence

- Replaced the 7.302.0 reference with [ry-install 2256d229](https://github.com/ryanmusante/ry-install/commit/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8) and [ry-verify 57c98411](https://github.com/ryanmusante/ry-verify/commit/57c98411021caf0a59b699b1b350b20488fec06e).
- Matched all three uploaded Markdown files to [65282b43](https://github.com/ryanmusante/cachyos-tuning-audit/commit/65282b43b88d0a2ffe2eaec6a8f9db73e3da5f84). Compared 11 installer and 10 verifier snapshots through the current uploads.
- Added full source digests, a six-package evidence table and links to version-specific upstream implementations. Distinguished repository recipes, architecture-specific mirrors and installed versions.
- Reproduced 6,229 bytes at 7.302.0 and 6,258 at 7.310.0. Sixteen files are unchanged. Two comments changed, in nftables and udev. The new digest prefixes are `efa35485bd920440` for the manifest and `48326246ebd711ab` for the ordered stream.
- Updated function counts from 255 / 193 to 260 / 199. Defined the comparison boundary for 82 shared names, 62 identical and 20 different. The verification group now covers 83 names.
- Retained the 22 / 18 count checks. Documented the installer’s post-hook change for sdboot-manage.conf. Governor, EPP, DPM and all 15 kernel arguments are unchanged.

### Corrections and verification

- Replaced the future warning about boot manager 22 with a 21–24 source matrix. Flagged duplicate options, conflicting values, wrong roots and the removal of custom entries before regeneration.
- Added T4-10 for the layout gate and T4-11 for recovery copies. Distinguished the original, rolling backup and absence marker from independent recovery of boot entries.
- Reworked the firmware and GPU checks. Matched the two packaged GC 11.5.1 images to their upstream hashes. Separated the offline MES field from running firmware and graphics support from observed rings.
- Updated the coverage map for swap, bus properties, Wi-Fi, package fallback and parser diagnostics. Corrected the content-and-size comparison and warning semantics.
- Returned all 26 gaming candidates with decision gates and the 60 Hz measurement protocol. Corrected logging defaults and shader-cache interpretation.
- Replaced the obsolete full-source harness recipe with isolated checks. Added a separate evidence bundle with the snapshot inventory, test inputs, outcomes and a line coverage map.
- Left A2, A3 and A4 open pending host evidence. No change to either companion repository or to the user's machine is implied by this release.

## Historical entries

The previous entries below retain their original wording and dates where supplied. They include interpretations that the current [audit](cachyos-tuning-audit.md) replaces, notably the boot-manager watch (T4-9), the checksum description (§9a), the former verifier baseline (A3) and the old graphics-pipe test (G-24). Their external research was performed for those earlier editions.

### 7.302.0

  - docs: re-pin 7.219.0 -> the 7.302.0 pair. ry-install.fish 39a5e513
    and ry-verify.fish 183091c1; harness cuts L3837 and L2798
  - docs: 5 of 17 bodies changed, 12 byte-identical, 1 new; sigma 5,599 ->
    6,229 B, identical from both scripts and 3/3 deterministic
  - docs: manifest b30d856bfa0582a2, concatenation 9964a414979aaa65; both
    methods reproduce the 7.219.0 figures from the old commits
  - docs: audited from git clones of both main trees; the owner's two main
    zips match them member for member, commit IDs in the comments
  - docs: the unpublished 7.219.0 r2 folds into this release; each of its
    errata was re-verified at its source, none copied
  - surface: no perf scalar moved in 83 minor versions: KERNEL_PARAMS 15,
    governor powersave, EPP performance, DPM high, all unchanged
  - surface: ENV_VARS 11 -> 12 (SDL_GAMECONTROLLER_IGNORE_DEVICES), PKGS_ADD
    17 -> 18 (pipewire-jack), WP_BLUEZ_ROLES new at 4
  - surface: 18 managed files, 3 of them user, the new one WirePlumber roles;
    tripwires 20 / 18 -> 22 / 18; verify _RY_ARGPARSE_SPEC 6 -> 5
  - surface: census 209 / 232 -> 255 / 193; verify surface 69 -> 80, +14 / -3
    with two renames; the --report layer left at 7.264.0
  - surface: shared functions re-measured: 60 + 20 at 7.219.0, 59 + 22 at
    7.302.0; the old 62 + 18 line was a variant count
  - surface: round trips no count shows: managed files 17 -> 18 -> 17 -> 18,
    PKGS_DEL 9 -> 10 -> 9 (jack2, 7.220.0 - 7.223.0)
  - gates: T2-8 closed by the artifact; from the 7.233.0 upload the live
    ping assert matches the IPv4 icmp rule line alone
  - gates: add T4-9 (WATCH). systemd-boot-manager 22+ builds entries from
    /etc/kernel/cmdline; the cachyos repo still ships 21-1
  - gates: T4-1 waits on a fallback image: mkinitcpio 42.2 presets build
    default only, and 21-1 writes no entry without an image
  - gates: A3 stays open with the host at 7.255.0 and no baseline; A4
    re-targets linux-firmware 1:20261019-1
  - gates: efficacy is tested in three places: processor.max_cstate joined
    the readback at 7.266.0, amd_pstate status at 7.260.0
  - gates: _ir_validate_sets refuses EXPECTED_VULKAN_PKGS in PKGS_DEL since
    7.257.1; the uncovered fourth intersection is covered
  - gates: section 8f gains the stray and value-change rows; a changed
    ENV_VARS value FAILs a pre-deploy session until re-login
  - gates: section 7 runs root-only reads through sudo and leaves no glob to
    fish; both sdboot-manage drop-in trees are grepped
  - gates: a sd-vconsole move breaks two HOOKS pairs and a full swap four;
    ry-verify checks existence only since 7.234.0
  - scope: section 3 returns all 26 rows, none moved by the owner; G-24
    shrinks to one uname -r now that linux-cachyos builds 7.3
  - scope: section 11 rule 12 dates 7.4, not 7.3; rule 3 keeps two
    UNCERTAINs, G-17's value set and CPPC_PERF_PRIO
  - errata: four release bounds recovered from git and T4-6 withdrawn as a
    misreading; GTK NEWS dates the ngl rename 4.17.4 / 4.19.1
  - errata: five FSR4 variables passed through ENV_VARS, not three or four;
    FSR4_WATERMARK left at 7.181.0, not 7.185.0
  - errata: vm.swappiness=150 left at 7.171.0, not 7.195.0; the fallback
    entry restores only the soft-lockup detector
  - errata: --check never recorded SDBOOT_DROPIN_PRESENT; it logs only
    MASK_ORPHAN and MODPROBE_STALE_DROPIN
  - errata: ry-verify gates commands at load with exit 3; 'no dependency
    gate in ry-verify' was half a fact even at 7.219.0
  - errata: cachyos-gaming-applications, not -meta, brings gamescope;
    kcompactd, not khugepaged, runs proactive compaction
  - errata: G-1 wattage: AMD rates the 395 at 45-120 W with 55 W default,
    Beelink's top chassis mode is 140 W, the BIOS holds 85 W
  - errata: grep -c prints 0 on zero matches; fish count also counts piped
    newlines; vm.max_map_count sits at INT_MAX - 5
  - errata: KERNEL_PARAMS nets 0 from 7.203.0 to 7.219.0; four section 3a
    axes entered at 7.219.0, none from upstream
  - research: mainline 7.4.0-rc3, stable 7.3.5, linux-cachyos 7.3.5-2, Mesa
    26.3.1, gamescope 3.17.0-1, proton-cachyos 11.0-20261015
  - research: linux-firmware 20261019 carries a 2026-10-16 GC 11.5.1 MES
    update; mkinitcpio 42.2-1 keeps the shipped HOOKS default
  - research: cachyos-settings 1:1.4.5-1 ships a different twelve sysctl
    keys; zram swappiness 150 and zswap N are unchanged
  - research: github.com refused this session: MangoHud #1794 and systemd
    #33579 are source_unreachable; PR #37079 is unmerged
  - research: the 2026-07-27 rows' sources sit in the 2026-07-27 to 2026-08-05
    block; the MangoHud profile is named, not its private repo
  - structure: section 10's harness fence sits inside its list item; version
    dates come from upload commits, not folded CHANGELOG ranges
  - structure: four history literals sit in backticks; GitHub read their
    `_` and `*` as emphasis and dropped the `<date>` placeholder
  - structure: the 7.219.0 block keeps its surface and research bullets
    together

### 7.219.0

  - docs: re-pin 7.197.0 -> the 7.219.0 pair. ry-install.fish 7a90a4c9
    and ry-verify.fish d208f2f8; harness cuts L3350 and L3010
  - docs: 13 of 17 bodies changed, 4 byte-identical; sigma 5,303 ->
    5,599 B, identical from both scripts and 3/3 deterministic
  - docs: manifest 13cc3bd1e5875e5b, concatenation cbb4b29f2da14f23;
    both methods reproduce the 7.197.0 figures from the old fences
  - surface: KERNEL_PARAMS 14 -> 15 (nowatchdog), ENV_VARS 9 -> 11,
    verify _RY_ARGPARSE_SPEC 5 -> 6; tripwires still 20 / 18
  - surface: census 208 / 172 -> 209 / 232; verify surface 68 -> 69 with
    _vrkm_param_assert. The 57 `_rpt_` report functions assert nothing
  - surface: governor performance -> powersave at 7.217.0, the third flip
    since 7.204.0; EPP, DPM and driver unchanged, perf sites 17 -> 15
  - surface: ry-install's CHANGELOG omits the 7.204.0 governor move to
    powersave; only ry-verify's records it (INFO, docs only)
  - gates: T1-5 and T2-7 closed by the artifact at 7.198.0; 19 HUD
    literals and seven module tokens read back, plus kernel.watchdog
  - gates: add T2-8 (INFO). The live ping assert matches echo-request on
    the ICMPv6 line; 7.219.0 anchored only the static nftables greps
  - gates: add T3-7 for nowatchdog (7.204.0), read back through
    kernel.watchdog; it leaves the removed-and-absent list
  - gates: A3 answered at 7.203.0 (295 OK, 211 + 84) and reopened for
    7.219.0; A4 re-targets linux-firmware 1:20260916-1
  - scope: section 3 returns 26 rows. G-6 and G-10 adopted, G-2 and G-11
    decided, G-25 reverted; G-10 is inert on MangoHud 0.8.4
  - scope: the display is a fixed 60 Hz panel without VRR. G-18 leads
    section 3e, G-7 is reframed around fifo, VRR advice withdrawn
  - scope: add section 11 rule 13, adopted is not measured; section 3a
    gains decided rows for the governor, THP, RADV and the HUD hook
  - errata: the vendor 30-zram.rules sets swappiness 150 and zswap N at
    zram0 init; G-3's residue is 150 vs 180, not 100 vs 180
  - errata: the EPP string set is six at v7.2 and seven at 7.3 (custom
    was missed); the bios_min_perf floor is 7.3 code, not v7.2
  - errata: under powersave the udev EPP write is live and dynamic EPP
    is reachable on 7.3; both "no-op" and "unreachable" are withdrawn
  - errata: the wlan0 daily drop is the scheduled router reboot, which a
    cable does not remove; G-8 keeps only its latency argument
  - errata: ry-verify carries no `_post_*` bodies or _run calls at 7.219.0;
    the install-side-token warning in section 9 is void
  - research: mainline 7.3.0-rc4, stable 7.2.8, linux-cachyos 7.2.8-1,
    Mesa 26.2.3, gamescope 3.16.30-1, cachyos-settings 1:1.4.1-1
  - research: linux-firmware 20260916 carries a 2026-09-11 GC 11.5.1 MES
    update; amdgpu_gtt_mgr.c still registers no dmem region at rc4
  - research: the CHANGELOG refold to 7.139.0 - 7.189.0 tightens the
    vm.swappiness=150 drop bound from <= 7.191.0 to <= 7.189.0
  - structure: section 5 rewritten for this pin; clock-floor is gone from
    both scripts, so the do-not-edit instruction is void

### 7.197.0

  - docs: re-pin 7.195.0 r2 -> the 7.197.0 pair. ry-install.fish
    820730e8 and ry-verify.fish 6b2235ce; harness cuts L3304 and L2506
  - docs: no generated byte moved; all seventeen bodies byte-identical
    to the r2 fences from both scripts, sigma 5,303 B, counts unchanged
  - surface: no perf value changed, now sixty-seven releases
    (7.130.0 -> 7.197.0). All four perf scalars identical, both scripts
  - surface: census 207 / 170 -> 208 / 172; verify surface 66 -> 68 with
    _vrkm_module_params and _vrkm_kp_value under _vrk_module_state
  - surface: ry-install gains a fifth validator, _ir_validate_change_keys;
    five install / three verify validators rc 0 unshadowed
  - gates: add T2-7 (INFO). _vrkm_module_params reads back three sysfs
    module params; btusb, mt7925e, pcie_aspm and ipv6 stay unasserted
  - gates: efficacy is tested in TWO places now; every verify-surface
    statement names both, and section 9 is re-derived from call sites
  - gates: T4-4 tightened. An unmanaged nftables.service withholds the
    ufw mask since 7.197.0, where 7.195.0 flushed and masked
  - gates: T0-6 is version-conditional. Linux 7.3 removes the dynamic_epp
    sysfs file and amd_dynamic_epp=; the EPP value dynamic replaces them
  - gates: --check silence past the argv peek is the design (7.195.1,
    7.195.2), count tripwire included; read the JSONL
  - scope: section 3 grows 22 -> 26. Add G-23 amd_pstate_floor_freq,
    G-24 gfx pipe1 (7.3), G-25 dmemcg-booster, G-26 RADV_FORCE_VRS
  - scope: G-2 sharpened by AMD's RDNA3.5 page (ttm.pages_limit via
    modprobe, small BIOS VRAM); its GTT-backed-VRAM commit is amdkfd only
  - scope: add A4, the MES version against linux-firmware 20260810; the
    2026-05-07 GC 11.5.1 commit is no longer the head
  - errata: the performance governor sets the CPPC floor to nominal, not
    highest (0c411b39); "CPU pinned at max" wording withdrawn
  - errata: manifest 34b27247cdcccfe9 retired as irreproducible; method
    pinned, new figures 9c3c3ae09133b8c1 and 342893c838f101ab
  - research: mainline 7.3.0-rc1, stable 7.2.3, linux-cachyos 7.2.3-1
    (v4 mirror 7.2.2-1), mesa 26.2.2 release with main 26.3.0-devel
  - research: epp_boost still zero occurrences at 7.3-rc1; the EPP string
    set is six with dynamic, which _RY_EPP_LEVELS must not adopt
  - research: RADV_PERFTEST at main adds sam, nogttspill, rtwave64;
    proton-cachyos, MangoHud 0.8.4, #1794 and #33579 unchanged
  - structure: section 5 rewritten for this pin (twelve corrections);
    section 11 gains rule 12, a 7.3 consequence is dated not current

### 7.195.0 r2

  - docs: re-verify the same 7.195.0 pair; both archives, all seventeen
    rendered bodies and sigma 5,303 B byte-identical to r1
  - docs: r2 is a content revision against an unchanged pin, not a
    re-pin; only the brief's own accuracy moved
  - surface: section 9's ownership map is now derived from CALL SITES,
    not from function prefixes; three r1 attributions were wrong
  - surface: _vss_orphan_masks belongs to _verify_static_services, and
    it is the only sub that orchestrator calls
  - surface: the two `_vmh_` subs belong to _ry_validate_mkinitcpio_hooks,
    which _verify_static_syntax calls with --existence-only
  - surface: _vrsv_nft_assert_ping is nested under _vrsv_chk_nftables;
    _vrs_vfat_skip has two callers, not one
  - gates: add T1-5. _verify_static_user iterates ENV_VARS but checks
    the HUD against seven hardcoded literals out of nineteen
  - gates: the literal list did not move when 7.195.0 activated
    cpu_stats, so the new directive has no _chk_grep
  - gates: T1-5 is INFO because _vsc_check_one SHA256-compares all
    seventeen destinations, user files included
  - errata: qualify every unasserted-value claim, T2-6's history
    included; a missing _chk_grep costs diagnosability, not detection
  - errata: only an override in a DIFFERENT file is invisible, since no
    checksum of the managed file can see one
  - errata: the SERVICE KEYS block declares 17 globals install-side and
    18 verify-side, leaving 15 / 16 keys after the internal arrays
  - structure: prose re-flowed to the 96-character house wrap; r1 ran
    to 98 in thirty-three places
  - structure: the GSK_RENDERER=help probe is command -q guarded, so
    every fence stays self-resolving

### 7.195.0

  - docs: re-pin 7.163.0 r2 -> the 7.195.0 PAIR. ry-install.fish
    604420a2 and ry-verify.fish c0d13d60, two repositories, one version
  - docs: harness cuts are now L3293 and L2502; the single-script L4790
    figure describes an artifact that no longer exists
  - surface: no perf value changed, now sixty-five releases
    (7.130.0 -> 7.195.0). All four perf scalars identical, both scripts
  - surface: KERNEL_PARAMS 15 -> 14, ENV_VARS 10 -> 9, PKGS_ADD 16 ->
    17, _RY_ARGPARSE_SPEC 6 -> 3 install / 5 verify
  - surface: sigma 5,393 -> 5,303 B; five bodies changed, twelve
    byte-identical; manifest sha 34b27247cdcccfe9, 3/3 deterministic
  - surface: SYSCTL_VALUES reads 9 in both editions and its contents
    changed anyway; the third case of the oracle missing a real change
  - surface: fsck.mode auto -> force and MangoHud cpu_stats commented
    -> active; both are maintainer reversals, recorded not re-argued
  - surface: GSK_RENDERER ngl -> gl, and no FSR4 variable ships at all
  - structure: the count oracle is two tables, 20 install / 18 verify,
    union 21; each script asserts only what it owns
  - structure: perf-change sites 11 -> 17; ten script sites across the
    lockstep pair, five README rows, two CHANGELOG entries
  - structure: section 9 rebuilt for ry-verify alone; 62 -> 66 verify
    functions after five rebases of no census movement
  - structure: add cross-script generator equality as an invariant; it
    is the only check that catches a lockstep break in a value
  - gates: T2-6 and T3-5 both SHIPPED. _vss_nm asserts autoconnect-
    retries first, in emission order; amd_iommu=on is gone
  - gates: T4-8 closed, the post-hook keys on an exact path; T1-4 void,
    the .ry.orig preserve was removed at 7.176.0
  - gates: _vrk_param_rejects tests EFFICACY for kernel parameters in
    two tiers; the presence-only finding is scoped, not withdrawn
  - gates: the --verify OK count is VOID, not stale. The host runs
    7.165.0 against a 7.195.0 artifact; re-baseline after deploy
  - scope: G-3 narrowed to swappiness alone. The vendor file sets
    page-cluster=0 and 7.195.0 added watermark_scale_factor=125
  - scope: G-21 amd_pstate.epp_boost added as monitor-only, zero
    occurrences at v7.2; G-22 RADV RT Wave32 retired as default-on
  - errata: amdgpu.gttsize is DEPRECATED upstream and int 0600, not
    0644. Withdrawn as a G-2 knob; ttm.pages_limit is the supported one
  - research: every kernel row re-verified at tag v7.2 after linux-
    cachyos moved off the 7.1 line; all held
  - research: mainline is 7.2.0 final, linux-cachyos 7.2.2-1, and mesa
    VERSION answered, so source_unreachable is retired
  - research: cachyos-settings 1:1.4.0-1 ships twelve sysctl keys
    including page-cluster 0; it sets neither watermark key
  - research: GTK documents help|broadway|cairo|opengl|gl|vulkan at
    4.23.3 and no longer lists ngl; the rename version stays UNCERTAIN

### 7.163.0 r2

  - docs: re-verify the same 7.163.0 archive; zip c890a83b and all
    seventeen rendered bodies byte-identical to r1, sigma 5,393 B
  - docs: no value in the brief moved, so r2 is a content revision
    against an unchanged pin, not a re-pin
  - scope: section 3 grows 17 -> 20 candidates; add G-18 frame cap
    under the 85 W wall, G-19 per-app drirc, G-20 sg_display
  - scope: add section 3e, a shortlist ordered by effort against
    return; the protected list moves to 3f
  - scope: record that MANGOHUD=1 does not reach a game running
    inside gamescope, which silently voids an A/B run
  - research: dxvk.conf ships dxgi.maxFrameRate and d3d9.maxFrame
    Rate; amdgpu.sg_display is int 0444, -1 auto and 0 disable
  - research: no WINE_FULLSCREEN_FSR claim is made; the Proton
    README fetched this pass does not document it
  - structure: second prose pass; tier items, the settled cells,
    the gates list and the traps list all cut, no value removed
  - structure: non-section-3 material is down about a fifth from
    the 7.162.2 edition across r1 and r2

### 7.163.0

  - docs: re-pin 7.162.2 -> 7.163.0 (4919 lines, 294 functions,
    sha256 1f2a1bae; main zip c890a83b; harness cut L4790, held)
  - docs: no release zip was supplied; only the GitHub main archive
    is anchored, and its members carry no mode bits
  - surface: no perf value changed, now thirty-three releases
    (7.130.0 -> 7.163.0). All four perf scalars identical
  - surface: ENV_VARS 9 -> 10 with GSK_RENDERER=ngl; the GTK4 Vulkan
    renderer aborts on gfx1151
  - surface: two generated bodies changed; 17-file total 5,338 ->
    5,393 B
  - surface: 99-cachyos-nm.conf 148 -> 186 B, a new [main] section
    carrying autoconnect-retries-default=0
  - surface: 10-environment.conf 282 -> 299 B; every other body is
    byte-identical and was re-rendered to prove it
  - gates: verify OK count 268 (189 static + 79 runtime) from the
    clean host run of 2026-08-16, exactly +2 for the new variable
  - gates: _ir_validate_counts carried ENV_VARS:10; the standing
    check from the 7.162.0 escape passed its first exercise
  - scope: add section 3, a standing gaming and performance
    candidate surface, 17 gated levers ranked by frametime effect
  - scope: section 3 covers the 85 W ceiling, the GTT/VRAM budget,
    zram sysctls, mitigations, Mesa levers, gamescope and pinning
  - scope: add T2-6; autoconnect-retries-default=0 is deployed but
    unasserted by _vss_nm, the first managed value with no verifier
  - scope: reopen T3-5 as a FIX candidate; the host logs AMD-Vi
    Unknown option for amd_iommu=on, so the token is inert
  - errata: verify tests token presence, never efficacy, on all
    three KERNEL_PARAMS surfaces; a rejected token passes clean
  - errata: FSR4_WATERMARK=1 is verification, not a tuning value,
    and is not evidence FSR4 helps on gfx1151
  - research: read ttm_tt.c, amdgpu_drv.c, mesa envvars, the amdgpu
    thermal docs and the ArchWiki zram recipe for section 3
  - research: mesa VERSION returned 504 twice and is carried
    forward, not re-derived; upstream otherwise re-fixed 2026-08-16
  - structure: line numbers removed throughout; they moved on five
    of the last six rebases and were never load-bearing
  - structure: trim; closed items collapse into one roster in 1b
    instead of repeating as tier entries
  - structure: determinism manifest d9b5b3f3e4bea768, same sorted
    per-file method as the previous edition

### 7.162.2

  - docs: re-pin 7.158.0 -> 7.162.2 (4919 lines, 294 functions,
    sha256 9ff2fae0; release zip d81475e6; harness cut L4790)
  - docs: audited from the GitHub main zip 153d75b3; members are
    byte-identical to the release, mode bits absent by form
  - surface: no perf value changed, now thirty-two releases (7.130.0
    -> 7.162.2). All four perf scalars identical
  - surface: KERNEL_PARAMS moved 15 -> 14 -> 15; clearcpuid=umip out
    at 7.160.0, amd_iommu=on plus iommu=pt in at 7.162.0
  - surface: five generated bodies changed; 17-file total 4,858 ->
    5,338 B; nftables 729 -> 1,059 B with the ICMPv6 base accept
  - surface: MangoHud body 383 -> 555 B, cpu_stats commented with an
    inert-sensor note; modprobe 183 -> 177 B, comment-only
  - gates: verify OK count re-baselined at 266 (188 static + 78
    runtime) from the clean host run of 2026-08-14
  - gates: MES read returned; the unit reports MES 0x91 / KIQ 0x75,
    past the 0x86 gfx1151 hang fix. A2 stays the one open read
  - scope: T1-1, T3-2, T4-6 and T4-7 closed by the artifact between
    7.159.0 and 7.162.1; the queue has no open change item
  - scope: add T3-5; amd_iommu=on is not a parsed value, iommu=pt is
    the load-bearing half, and the cost is one boot notice
  - errata: 7.162.0 shipped with the count tripwire unsynced and
    refused every run at rc 3; certify validators unshadowed
  - errata: T1-1's sensor pair is inert on this APU; MangoHud reads
    apu_cpu_temp from gpu_metrics before any hwmon lookup
  - errata: the AMD-Vi-disabled exposure is gone; the residual is the
    passthrough identity-domain trade, and fallback inverts it
  - errata: line anchors moved +2 to +4; five of the last six rebases
    moved them. Always locate the symbol
  - research: re-fix upstream 2026-08-15; mainline 7.2.0-rc7,
    linux-cachyos 7.1.8-1, Mesa 26.3.0-devel, proton 20260703
  - research: MangoHud #1794 and systemd #33579 both still open
  - research: read amd/init.c, pci-dma.c, iommu.c and MangoHud
    src/cpu.cpp; three new settled rows come from them
  - structure: determinism manifest is now a sorted per-file sha list
    hashed once (8c6623d5db5f8b23); older shas are incomparable

### 7.158.0

  - docs: re-pin 7.155.0 -> 7.158.0 (4915 lines, 294 functions,
    sha256 13a467b8; zip cc97b5a5; harness cut L4786, unmoved)
  - surface: no perf value changed, now twenty-eight releases (7.130.0
    -> 7.158.0). All four perf scalars identical
  - surface: five generated bodies changed; 17-file total 4,949 ->
    4,858 B
  - surface: mkinitcpio.conf changed content at ZERO byte delta,
    COMPRESSION_OPTIONS -1 -> -3; only the fence diff catches it
  - surface: kernel/cmdline 352 -> 351 B and sdboot-manage.conf 544 ->
    543 B after fsck.mode=force -> auto
  - surface: 95-ry-overrides.conf 441 -> 376 B; both netdev_budget
    keys removed at 7.157.0
  - surface: 10-environment.conf 306 -> 282 B; PROTON_ENABLE_WAYLAND
    removed after 7.155.0
  - gates: all eight T0 observations returned. T0 is now a results
    table, not an action list
  - gates: idle floor 21.33 / 21.69 W package, 3.93 / 4.20 W core at
    Busy% 0.13 / 0.24; max_cstate=1 retired to KEEP
  - gates: every PCIe link reads LnkCtl ASPM Disabled, so
    pcie_aspm.policy=performance does real work on this board
  - gates: root filesystem is ext4, k10temp exposes only Tctl
    (temp1_input), and energy_uj is mode 400
  - gates: softnet squeezed is 0 on all 32 CPUs; both 10 GbE links are
    down and wlan0 carries the default route
  - errata: T3-3 was framed against a Btrfs root. The root is ext4, so
    fsck.mode=force forced a full check on every boot
  - errata: two oracle values moved, ENV_VARS 10 -> 9 and
    SYSCTL_VALUES 11 -> 9; the never-moved claim is retired
  - errata: T2-3 is declined on PLATYPUS grounds, not scope; relaxing
    energy_uj re-opens the RAPL side channel
  - errata: the 278 expected verify OK count is stale and now UNKNOWN;
    three assertion counts fell with no verify-function edit
  - errata: line anchors did not move this rebase, the first time.
    Always locate the symbol regardless
  - scope: T1-2 closed by the artifact, the second such retirement in
    three rebases; T2-1 closed on measurement
  - scope: T3-1 and T3-2 retired to KEEP by maintainer decision;
    record the trade rather than re-proposing removal
  - scope: add T4-7 icmpv6 coupling and T4-8 /boot post-hook glob as
    tracked LOW and INFO items
  - scope: add a tier-3 removal row; an ENV_VARS drop persists in a
    live systemd --user session until logout
  - research: re-fix the upstream version set on 2026-08-07; mainline
    7.2.0-rc6, linux-cachyos 7.1.6-1, Mesa 26.3.0-devel, all unmoved
  - research: MangoHud #1794 and systemd #33579 both still open

### 7.155.0

  - docs: re-pin 7.141.0 r2 -> 7.155.0 (4915 lines, 294 functions,
    sha256 0f65a126; zip ebd5fc13; harness cut L4786)
  - surface: no perf value changed, now twenty-five releases (7.130.0
    -> 7.155.0). 21 tripwires and 4 perf scalars identical
  - surface: three generated bodies DID change and none moved a count;
    17-file total 5,089 -> 4,949 B
  - surface: 99-cachyos-resolved.conf 154 -> 90 B after the 7.147.0
    DNS= cut and the 7.148.0 DNSOverTLS/DNSSEC cut
  - surface: 99-cachyos-nm.conf 219 -> 148 B; 7.147.0 removed the
    global-dns and global-dns-domain-* blocks
  - surface: 10-environment.conf 311 -> 306 B; 7.154.0 swapped
    PROTON_FSR4_UPGRADE=1 for FSR4_WATERMARK=1
  - errata: the T5 DNS item was wrong on both halves. The host pins
    nothing and the router has run DoT to AdGuard since 2026-07-31
  - errata: T1-3 is closed by the artifact, not withdrawn on evidence.
    There is no global FSR4 flag left for the RDNA3 workaround
  - errata: a perf-value change touches 11 sites, not 13. The udev
    generator description and the README prose were never edit sites
  - errata: sixteen service keys, not nineteen. The old figure listed
    RESOLVED_DOT, removed at 7.148.0
  - errata: BOOT_SPACE_CRIT/WARN is MiB, not MB, and the 278 verify OK
    count is empirical rather than a script literal
  - errata: the sysctl drop-in does NOT annotate 3 of 11 keys at 64
    chars. It carries one header comment and never annotated keys
  - errata: the udev comment lines are sites 4 and 5 of the 11-site
    list; the stale back-reference said 5 and 6 of 13
  - anchors: every line number moved; the script lost 75 lines to
    helper packing and the DNS removals
  - anchors: perf globals shift -1 to 585/587/589/590/591 and MASK to
    609; harness cut moves backwards 4861 -> 4786
  - anchors: _ir_validate_post_hooks 4591 -> 4524,
    _check_record_orphans 2632 -> 2589, _msg_print 1109 -> 1087
  - anchors: README perf sites 84/86/189/193/194 -> 96/98/201/205/206
  - research: re-fetch fourteen settled claims on 2026-08-05; mainline
    is 7.2.0-rc6 and linux-cachyos 7.1.6-1
  - research: clearcpuid still absent from kernel-parameters.txt at
    rc6; dynamic_epp still defaults false at v7.1
  - research: MangoHud #1794 and systemd #33579 both still open
  - scope: add T0-8, read per-link DNS off the running system; nothing
    in the verify surface asserts it any more

### 7.141.0

  - docs: re-pin 7.139.0 r3 -> 7.141.0 r2 (4990 lines, 294 functions,
    sha256 f8210c9e; zip 76c47d95; harness cut L4861)
  - docs: 7.141.0 shipped twice with an identical script hash;
    disambiguate by zip, README or CHANGELOG hash only
  - surface: no tuning value changed, now eleven releases (7.130.0 ->
    7.141.0). 21 tripwires and 4 perf scalars identical
  - surface: sole byte delta is the redundant -T0 cut from the
    initramfs compression options; 17-file total 5,093 -> 5,089 B
  - structure: embed all 17 generated bodies byte-exact, up from two,
    so a fence cannot disagree with the size table beside it
  - structure: add a corrections section so a withdrawn finding cannot
    be re-raised from an older copy. Section map is now 0-10
  - structure: date every claim in the settled table
  - errata: netdev_budget 600 / usecs 4000 is Red Hat's guidance, not
    ESnet's; ESnet recommends the 300 / 2000 kernel defaults
  - errata: the profile ships 600 / 5000, matching Red Hat on budget
    and neither authority on usecs
  - errata: PROTON_FSR4_UPGRADE=1 is current, not near-obsolete.
    Setting it is what triggers the automatic DLL download
  - errata: the real FSR4 gap on RDNA 3.5 is the missing
    DXIL_SPIRV_CONFIG=wmma_rdna3_workaround pairing
  - errata: amd_pstate=active restates the CachyOS compiled default
    (X86_AMD_PSTATE_DEFAULT_MODE=3 is Active/EPP)
  - errata: pcie_aspm.policy=performance IS load-bearing by contrast;
    PCIEASPM_PERFORMANCE is explicitly unset in the CachyOS config
  - errata: _vsb_entry_options is a sub of _vsb_entries, not of
    _verify_static_boot
  - errata: JSONL lives under `~/ry-install/logs/<date>/`, not the
    profile root; a shorter glob returns zero hits silently
  - research: close the CachyOS dynamic_epp question; it ships since
    kernel 7.1 and linux-cachyos builds 7.1.5, so it is present
  - research: dynamic_epp defaults false; when enabled it blocks every
    manual EPP write with -EBUSY
  - research: amd_dynamic_epp= is now a documented kernel parameter
  - research: clearcpuid still has zero occurrences in mainline
    kernel-parameters.txt while the code parses it
  - research: resolve the nftables invalid-before-loopback question to
    KEEP; no upstream rule prescribes either order
  - research: re-verify at mainline 7.2.0-rc5 that the performance
    policy returns -EBUSY for any epp>0
  - research: re-verify that PCIEASPM_PERFORMANCE disables L0s and L1
    while pcie_aspm=off leaves firmware config untouched
  - research: re-verify mt7925e.disable_aspm as a live 0644 module
    param and RTL8127 as present in r8169
  - research: Mesa 26.3.0-devel documents RADV_DEBUG=noheap and drops
    heap from RADV_EXPERIMENTAL, closing the descriptor-heap removal
  - research: MangoHud #1794 and systemd #33579 both remain open
  - scope: add T0 items for softnet_stat pressure and dynamic_epp
    state; T0 is now seven items
  - scope: add T1 items to move PROTON_ENABLE_WAYLAND to per-game
    launch options and to pair the RDNA3 FSR4 workaround
  - scope: record _vsb_sdboot_dropins, which warns on drop-ins that
    are sourced after the managed conf and outrank LINUX_OPTIONS
  - scope: the -T0 removal is not a lost threading option; mkinitcpio
    already threads by default

### 7.139.0

  - docs: re-pin 7.135.1 -> 7.139.0 r3 (4974 lines, 293 functions,
    sha256 bcbb695f; zip ec54f631; harness cut L4845)
  - structure: replace subsystem order with one action queue ordered
    by blast radius, T0 observation-only through T5 closed
  - structure: fold the 21-question research queue into a settled
    table plus open items placed in their own tier
  - structure: trim 1,140 lines / 156,506 B to 970 lines / 65,401 B
  - research: the performance governor returns -EBUSY for any epp>0
    and forces epp 0, so the udev EPP write is a redundant no-op
  - research: Kconfig PCIEASPM_PERFORMANCE disables L0s and L1 even
    where the BIOS enabled them; pcie_aspm=off does not
  - research: close the PowerDevil, descriptor-heap, ntsync, MES
    firmware and DNS-precedence items with citations
  - scope: RY_REMOTE_PLAY_PORTS is gone (7.137.0); the nftables body
    is 729 B in a single form and the mDNS note is retired
  - scope: the preemption advisory is gone (7.139.0 r2) with its dmesg
    fetch and both cache globals; optional deps 20 -> 19
  - errata: the modprobe fence came from the BLACKLIST_AMDXDNA=false
    variant (177 B); the size table had the shipped 183 B default
  - errata: every script line anchor in the previous edition was off
    by one to two lines; all re-derived

### 7.135.1

  - docs: rebase across five releases (7.130.0 -> 7.135.1); no tuning
    value changed, structural and verification surface only
  - verify: close the modprobe-leftover gap; _ry_stale_ry_dropins has
    two callers, _vss_modprobe (WARN) and _check_record_orphans (JSONL)
  - verify: close the stale-mask gap; _ry_orphan_masked_units diffs
    live masks against MASK, INFO because ownership is unattributable
  - design: neither orphan class sets DRIFT and neither self-heals;
    exit 10 would go permanently non-zero
  - preflight: add _ir_validate_sets, refusing PKGS_ADD n PKGS_DEL,
    MASK n EXPECTED_SERVICES and MASK n _RY_PKG_MANAGED_SERVICES
  - robustness: the .ry.orig preserve was dead code from 7.109.0 to
    7.135.0; a fish set -l inside an if block is invisible after it
  - robustness: 13 of 17 destinations were overwritten with no backup
    and no forensic trace in that window; fixed at 7.135.1
  - packages: PKGS_ADD orphans stay undetectable by design; a
    persisted manifest would add its own drift surface

### 7.130.0

  - power: the last release to move a tuning value. Governor and EPP
    powersave/balance_performance -> performance, DPM auto -> high
  - kernel: KERNEL_PARAMS 14 -> 15, mt7925e.disable_aspm=1 re-added
    alongside pcie_aspm.policy=performance
  - env: ENV_VARS 11 -> 10, FSR4_UPGRADE renamed PROTON_FSR4_UPGRADE
  - sysctl: SYSCTL_VALUES 10 -> 11, kernel.nmi_watchdog=0 added at
    priority 95 without restoring the nowatchdog boot token
  - network: systemd-resolved gains explicit AdGuard upstreams
  - errata: the amdxdna probe failure is -ENODEV (ret -19)

### 7.105.8 - 7.122.0

  - kernel: pcie_aspm=off reverted to pcie_aspm.policy=performance;
    all version gates removed and none have returned
  - env: VKD3D_CONFIG=descriptor_heap added then dropped;
    PROTON_FSR4_RDNA3_UPGRADE renamed
  - sysctl: vm.watermark_boost_factor=0 added
  - packages: ddcutil and git-delta dropped; modemmanager.service
    dropped from MASK
  - network: DNSSEC allow-downgrade -> no; ct state invalid drop moved
    ahead of the loopback accept
  - network: the dispatcher logging drop-in became its own managed
    file
  - docs: the reference was rewritten as a deep-research brief; the
    do-not-carry-values-forward rule added
  - audit: state the removal-reconciliation asymmetry as a general
    principle; first raise the stale-mask gap

### 7.88.2 - 7.101.0

  - kernel: IPv6 disabled system-wide with an IPv4-only nftables
    ruleset, coupled at preflight
  - kernel: clearcpuid 514 renamed to the version-stable umip form
  - modprobe: standalone drop-ins merged into 60-ry-modules.conf
  - services: avahi-daemon service and socket masked as a second mDNS
    responder; NTP remediation made unconditional
  - gpu: udev EPP and GPU matchers fixed. The prior GPU rule never
    applied, voiding any earlier high-vs-auto observation
  - backup: .ry.bak plus post-write verify and restore across all four
    boot-critical destinations
  - verify: tcp, zram, ntsync-module, iommu and clocksource asserts
    retired; the Vulkan check folded into the required-package check
  - packages: archlinux-contrib dropped

### 7.70.0 - 7.77.1

  - kernel: IOMMU inverted to amd_iommu=off, with the XDNA NPU as the
    named casualty; Wi-Fi backend set to wpa_supplicant
  - gpu: RADV drirc and TTM/GTT module params removed; ntsync reduced
    from managed autoload to assert-only
  - mem: vm.page-cluster and vm.vfs_cache_pressure dropped as vendor
    duplicates
  - hud: cpu_temp commented out; cpu_custom_temp_sensor key corrected
  - bt: main.conf added with FastConnectable, AutoEnable and
    ReconnectAttempts
