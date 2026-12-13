# CachyOS tuning audit

**7.310.0 r2 · 13 December 2026** · Beelink GTR9 Pro · Ryzen AI Max+ 395 · Radeon 8060S

[Open the full audit](cachyos-tuning-audit.md) · [Read the changes](CHANGELOG.md) · [Run the host checks](cachyos-tuning-audit.md#host)

This repository documents the CachyOS desktop profile and its verification. The installer and verifier live in separate repositories. Nothing here deploys settings.

> **Check boot entries before the next kernel upgrade.** With the shipped configuration, `systemd-boot-manager` 24-1 can remove custom entries before replacements are ready. The 15 kernel options also occur in both inputs. The resulting regular entry can contain 32 words, including 15 repeated options. A passing option-presence check cannot establish the correct root device or recover a deleted entry. See [T4-9 through T4-11](cachyos-tuning-audit.md#queue).

**Revision 2** · The companion scripts remain at 7.310.0. This revision adds package signature checks, a check for missing boot entries and tests for the single-file failure path. A failed boot-file readback can return **1** before entry regeneration. Treat an unresolved write, uncertain restore or missing intended entry as a reason to stop before reboot.

## Review result

**PASS-WITH-FIXES [high]** for the documentation. All 18 configuration bodies agree between the current scripts. The update corrects the boot and recovery guidance, adds checks for conflicting entries and distinguishes detected settings from measured performance. The profile remains unchanged.

| Change since 7.302.0 | Verified result |
|---|---|
| Generated output | 6,229 → 6,258 bytes. The nftables ICMPv6 comment gained 11 bytes and the udev NVMe comment gained 18. The remaining 16 files are identical. An older deployment can report two content mismatches from comments alone. |
| Recovery | Four boot files and fstab can receive a retained original and rolling copy. Previously absent boot files can get a marker. The 14 other destinations and the generated entry set have no comparable automatic recovery copy. |
| Boot checks | The installer tests selected root layouts. Full verification warns on detected unsupported layouts. Silent verification omits that warning. Earlier boot-manager versions use different option sources. |
| Verification | Active swap, live logind and resolved settings and Wi-Fi power save now have dedicated checks. Read the warnings even when the exit code is zero. |
| Gaming | The [26-candidate matrix](cachyos-tuning-audit.md#gaming) keeps the fixed 60 Hz target. It adds capture and shader-cache checks. No new A/B traces were supplied. |

## Exact source pair

[high] Match **both** digests before using these conclusions. Each version command reports `v7.310.0`. The [source register](cachyos-tuning-audit.md#provenance) also identifies both READMEs, changelogs and licenses.

| Script | Commit on GitHub | Lines | SHA-256 |
|---|---|---:|---|
| `ry-install.fish` | [2256d229](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish) | 4,115 | `e58b577aafa2ecd48ab529658b0cf9fd5d256a81ad97400f5ddb5c148fcd8cb0` |
| `ry-verify.fish` | [57c98411](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish) | 3,025 | `a196ab77c6b7bf100d9bbe4b3a357284e4459748b10b550de042de2beaa086d8` |

### Identify the local installation

Assume the normal user has the projects' recommended checkouts under `~/src`. Run this **read-only inventory** in fish. Missing packages or a different checkout path need separate investigation. It does not run either script.

```fish
sha256sum -- "$HOME/src/ry-install/ry-install.fish" "$HOME/src/ry-verify/ry-verify.fish"
uname -r
pacman --query systemd-boot-manager mkinitcpio cachyos-settings mesa vulkan-radeon linux-firmware-amdgpu
findmnt --mountpoint / --output SOURCE,FSTYPE,FSROOT
lsblk --output NAME,TYPE,FSTYPE,MOUNTPOINTS
```

The last supplied host report identified 7.255.0 on 27 October 2026 [medium]. Its network state, 32 GiB reservation, fixed 85 W policy, 90 °C firmware target and display configuration need local confirmation. The older 295 OK result belongs to 7.203.0. Neither result is a 7.310.0 baseline.

### Requirements and safety

- **Platform** · CachyOS with multilib, systemd-boot Type #1 entries, ESP mounted at `/boot` and no separate XBOOTLDR. The installer requires systemd 250 or newer for the full deploy. There is no kernel or Mesa minimum in this profile.
- **Hardware and storage** · The default CPU check matches `Ryzen AI Max`. The recorded root was ext4. Confirm the backing device. The new guard can refuse Btrfs subvolumes, ZFS, device-mapper or md roots when the relevant file is being generated. A single-file run is not a compatibility test.
- **Execution** · Use a normal desktop user with fish 3.6 or newer and `regex-easyesc` enabled. Never source or pipe a full script. Follow §7h for the verifier, including authentication and JSONL logging. `--check` cannot prompt for sudo.
- **Recovery** · Preserve custom entries outside the managed entry directory and keep an independent recovery path. Check the write and restore messages as well as the exit code. Resolve boot errors before rebooting, including exit 4 and single-file readback failures.
- **Environment** · The installer expects `bluez` and `cpupower`. It writes 15 system paths and three user files. A new login can be required for user settings. The nftables configuration can replace unrelated rules.

## What the pair manages

[high] The following settings come from the pinned sources. The [reference data](cachyos-tuning-audit.md#reference) includes the complete ordered lists, exact file contents and the consequences of adding or removing a setting.

| Area | Profile intent | Verify separately |
|---|---|---|
| CPU and graphics | `powersave` governor, `performance` EPP and `high` GPU DPM. AMD XDNA stays eligible to load. | Read the active CPU driver and every policy, GPU level and NPU binding. |
| Boot and storage | 15 kernel options, saved entry with zero timeout, 11 hooks, early `amdgpu`, zstd `-3` and a separate ext4 fstab edit. | Check preset overrides, every intended entry, current root and mounted options. |
| Network and memory | Nine sysctls including BBR and `fq`. Wi-Fi power saving and connectivity probes are disabled by policy. No host upstream DNS list is imposed. | Check live swappiness, actual routes, resolver selection and connection overrides. |
| Security | The nftables file flushes the current ruleset, then applies input and forward drop policies. It includes IPv4 ping and ICMPv6 exceptions. | Inspect other firewall owners, reachability and the UFW handoff before any reload. |
| Software | 18 add targets, nine removal candidates, two expected RADV packages, 11 mask targets and five enable targets. | Inspect effective package providers, active services and surviving state from earlier releases. |
| User session | 12 environment variables, 21 active MangoHud directives and four Bluetooth audio roles. The input policy covers the Xbox controller and three Keychron IDs. | Confirm the active game environment, frame capture, audio transport and actual device routing. |

## Reading guide

| Section | Use |
|---|---|
| [0–1 · Provenance and changes](cachyos-tuning-audit.md#provenance) | Source hashes, package versions and every upload since the previous pin |
| [2 · Action queue](cachyos-tuning-audit.md#queue) | Decisions by risk, earlier readings and unresolved measurements |
| [3 · Gaming](cachyos-tuning-audit.md#gaming) | Per-game checks, frametime protocol and protected decisions |
| [4–5 · Evidence and corrections](cachyos-tuning-audit.md#upstream) | Upstream behavior, firmware, source conflicts and corrected interpretations |
| [6 · Exposure](cachyos-tuning-audit.md#exposure) | Firewall, DMA, telemetry, integrity and recovery |
| [7 · Verify](cachyos-tuning-audit.md#host) | Fish checks for the running system and post-login baseline |
| [8 · Reference](cachyos-tuning-audit.md#reference) | 22 installer and 18 verifier length checks, all generated bodies and recovery rules |
| [9 · Coverage](cachyos-tuning-audit.md#coverage) | Full and silent verification, readbacks, omissions and isolated tests |
| [10–11 · Reproduction](cachyos-tuning-audit.md#reproduction) | Methods, evidence boundaries and requirements for the next review |

## Verify the documentation

[high] The isolated tests ran on fish 3.6.0, 4.0.2 and 4.9.3. Each interpreter reproduced all 21 source snapshots, the earlier 18 embedded configurations and the new 18-file output. Each passed 133 synthetic boot, installer and verifier cases plus 20 separate boot diagnostic cases. The evidence archive includes a calculator for raw MangoHud captures. The [reproduction section](cachyos-tuning-audit.md#reproduction) gives the methods and complete hashes.

The three Markdown files can be compared across extractions with this command from the project directory.

```fish
sha256sum -- CHANGELOG.md README.md cachyos-tuning-audit.md
```
