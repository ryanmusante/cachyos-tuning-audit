# CachyOS tuning audit

**7.311.0 r2 · 22 December 2026** · Beelink GTR9 Pro · Ryzen AI Max+ 395 · Radeon 8060S

[Open the full audit](cachyos-tuning-audit.md) · [Read the changes](CHANGELOG.md) · [Run the host checks](cachyos-tuning-audit.md#host)

This repository documents a CachyOS desktop profile for the Beelink GTR9 Pro and how to verify it. The installer [ry-install](https://github.com/ryanmusante/ry-install) and the verifier [ry-verify](https://github.com/ryanmusante/ry-verify) live in separate repositories. Nothing here deploys settings.

> **Check the kernel and the boot entries first.** Kernels 7.3.0 to 7.3.10 and the 7.4 release candidates can hang this GPU. Linux 7.4.0 removes the cause. An open report also has this chip resetting when every display powers off ([A5 and A6](cachyos-tuning-audit.md#queue) give the steps). Installing or updating a kernel regenerates the boot entries, and `systemd-boot-manager` 25-1 can delete hand-written ones without writing them back. It also writes the 15 kernel options twice, so a regular entry can contain 32 fields. ry-verify notices neither a deleted entry nor a wrong root device in an entry ([T4-3 and T4-9 to T4-11](cachyos-tuning-audit.md#queue)).

A failed `ry-install --install-file` write or readback can return **1** before entry regeneration, so read the write and restore messages as well as the exit code. Stop before reboot on exit 4, an unresolved write, an uncertain restore or a missing intended entry.

## Review result

**PASS-WITH-FIXES [high]** for the documentation. All 18 configuration bodies agree between the current scripts, and no tuning value changed. The fixes concern the installed kernel, boot-entry guidance and the origin of recovery copies.

| Area | Change since 7.310.0 |
|---|---|
| Generated output | 6,258 → 6,314 B. Only the nftables ICMPv6 comment changed. A firewall file from an earlier release reads MISMATCH until it is re-deployed ([how to clear only that mismatch](cachyos-tuning-audit.md#changes)). |
| [Checks and gates](cachyos-tuning-audit.md#changes) | An expected service that is active but not enabled now fails full verification. Both scripts judge an unresolved device-mapper or md root by its name. Malformed environment values exit 3 before anything is deployed. |
| Recovery | A symlink at a recovery-copy name now warns and does not count. Copies from 7.176.0–7.308.x can hold ry-install's own content ([T4-11](cachyos-tuning-audit.md#queue)). |
| Gaming | The [33-candidate matrix](cachyos-tuning-audit.md#gaming) keeps the fixed 60 Hz target and adds seven candidates. Every kernel option, sysctl, variable and configuration file now has a [source rating](cachyos-tuning-audit.md#upstream). No new A/B traces were supplied. |

## Exact source pair

[high] Match **both** digests before using these conclusions. Each version command reports `v7.311.0`. The [provenance section](cachyos-tuning-audit.md#provenance) also identifies both READMEs, changelogs and licenses.

| Script | Commit on GitHub | Lines | SHA-256 |
|---|---|---:|---|
| `ry-install.fish` | [484f3d16](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish) | 4,147 | `53f1f62ed17199ccdc93dc61234532a0221fd8b4ae72a0c06b0889226b1d69be` |
| `ry-verify.fish` | [373f440c](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish) | 3,065 | `eabfb6a5a6b14456d5cb3d8d36864a3f5c5b8520aabd191d62894357acb81675` |

### Identify the local installation

Assume the normal user has the projects' recommended checkouts under `~/src`. Run this **read-only check** in fish. It prints the digests of the two scripts and the running kernel, and runs neither script.

```fish
sha256sum -- "$HOME/src/ry-install/ry-install.fish" "$HOME/src/ry-verify/ry-verify.fish"
uname -r
```

A different checkout path needs its own investigation. [§7a of the audit](cachyos-tuning-audit.md#host) records the packages, mounts and storage.

[medium] The last supplied host report identified 7.255.0 on 2026-10-27. The recorded network state, 32 GiB reservation, fixed 85 W policy, 90 °C limit and display configuration need local confirmation. The older 295 OK result belongs to 7.203.0. Neither result is a 7.311.0 baseline.

### Requirements and safety

- **Platform** · CachyOS with multilib, systemd-boot Type #1 entries, the EFI system partition at `/boot` or behind a `/boot` link, and no separate XBOOTLDR. The installer requires systemd 250 or newer for the full deploy and for each of the four boot files. There is no kernel or Mesa minimum in this profile. A5 is advice for the host.
- **Hardware and storage** · The default CPU check matches `Ryzen AI Max`. The recorded root was ext4. Confirm the backing device. The installer can refuse Btrfs subvolumes, ZFS, device-mapper or md roots when the relevant file is being generated. A single-file run is not a compatibility test.
- **Execution** · Use a normal desktop user with fish 3.6 or newer and `regex-easyesc` enabled. Never source or pipe a full script. Follow [§7h of the audit](cachyos-tuning-audit.md#host) for the verifier, including authentication and JSONL logging. `--check` cannot prompt for sudo.
- **Recovery** · Preserve hand-written entries outside the managed entry directory and keep an independent recovery path. Only the four boot files and fstab can get an original and a rolling copy.
- **Environment** · The installer expects `bluez` and `cpupower`. It writes 15 system paths and three user files. A new login can be required for user settings.

## What the pair manages

[high] The following settings come from the pinned sources. The [reference data](cachyos-tuning-audit.md#reference) includes the complete ordered lists, exact file contents and the consequences of adding or removing a setting.

| Area | Profile intent | Verify separately |
|---|---|---|
| CPU and graphics | `powersave` governor, `performance` energy preference (EPP) and `high` GPU performance level (DPM). AMD XDNA stays eligible to load. | Read the active CPU driver and every policy, GPU level and NPU binding. |
| Boot and storage | 15 kernel options, saved entry with zero timeout, 11 hooks, early `amdgpu`, zstd `-3` and a separate ext4 fstab edit. | Check preset overrides, every intended entry, current root and mounted options. |
| Network and memory | Nine sysctls including BBR and `fq`. Wi-Fi power saving and connectivity probes are disabled by policy. No host upstream DNS list is imposed. | Check live swappiness, actual routes, resolver selection and connection overrides. |
| Security | The nftables file flushes the current ruleset, unrelated rules included, then applies input and forward drop policies. It includes IPv4 ping and ICMPv6 exceptions. | Inspect other firewall owners, reachability and the ufw handoff before any reload. |
| Software | 18 add targets, nine removal candidates, two expected RADV packages, 11 mask targets and five enable targets. | Inspect effective package providers, active services and surviving state from earlier releases. |
| User session | 12 environment variables, 21 active MangoHud directives and four Bluetooth audio roles. The input policy covers the Xbox controller and three Keychron IDs. | Confirm the active game environment, frame capture, audio transport and actual device routing. |

## Reading guide

| Section | Use |
|---|---|
| [0–1 · Provenance and changes](cachyos-tuning-audit.md#provenance) | Source hashes, package versions and what changed since the previous pin |
| [2 · Action queue](cachyos-tuning-audit.md#queue) | Findings by tier with impact and risk, the kernel change step by step, earlier readings and protected decisions |
| [3 · Gaming](cachyos-tuning-audit.md#gaming) | Per-game checks, open GPU hangs, frame-time protocol and reviewed levers |
| [4–5 · Evidence and corrections](cachyos-tuning-audit.md#upstream) | Upstream behavior, firmware, source ratings and corrected interpretations |
| [6 · Exposure](cachyos-tuning-audit.md#exposure) | Firewall, DMA, telemetry, integrity and recovery |
| [7 · Verify](cachyos-tuning-audit.md#host) | Fish checks for the running system, hang triage and the post-login baseline |
| [8 · Reference](cachyos-tuning-audit.md#reference) | 22 installer and 18 verifier length checks, all generated bodies and recovery rules |
| [9 · Coverage](cachyos-tuning-audit.md#coverage) | Full and silent verification, readbacks, omissions and isolated tests |
| [10–11 · Reproduction](cachyos-tuning-audit.md#reproduction) | Methods, evidence boundaries and requirements for the next review |

## Verify the documentation

[high] The generators of both releases and 194 isolated cases per release gave the same results under fish 3.6.0, 3.7.0, 4.0.2, 4.9.3 and 4.10.0. Both scripts, the boot manager and the upgrade to Linux 7.4.0 with LTS beside it also ran on a test system built from CachyOS and Arch packages. The [reproduction section](cachyos-tuning-audit.md#reproduction) lists the results with their limits and holds one self-contained fish block that re-creates all 18 files and both digests from local clones.

The three Markdown files can be compared across extractions with this command from the project directory.

```fish
sha256sum -- CHANGELOG.md README.md cachyos-tuning-audit.md
```
