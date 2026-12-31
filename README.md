# CachyOS Tuning Audit

**Ryan Musante** · Beelink GTR9 Pro v2.2 · 31 December 2026

[Read the 208-page book][interior] · [View the hardcover][hardcover] · [Contents](#contents) · [Verify the PDFs](#verify-the-pdfs) · [Changelog](./CHANGELOG.md) · [License](./LICENSE)

[Software commits](#pinned-sources) · [Field addendum](#field-addendum) · [Verification record](#verification-record) · [Print setup](#print-setup) · [Sources](#selected-technical-sources)

A configuration can match all 18 expected files while the next boot still points to an unusable image. This guide follows each setting from its source, through installation and verification, to what the running machine can actually show.

> [!WARNING]
> **Before a routine reboot, check pages 189 and 208.** Do not restart if the installer exits with status 4, a boot image is missing, root settings conflict or you cannot verify recovery. Keep the current session available while safe. A thermal or electrical hazard takes priority. Never paste a retry command without checking its scope. Bare `ry-install` starts a full unattended installation.

| If you need to… | Start here | What decides the next step |
| --- | --- | --- |
| Recover an installation | 36–38, 106–109, 136–140, 181–182 | Match the mounted root, intended entry, kernel, initrds and independent recovery copy. |
| Fix a failed game launch | 35, 47, 54, 63–65, 71 | Confirm the process, graphics stack and first failure before timing a game. |
| Compare performance and noise | 39–40, 52–60, 67–85 | Use the same scene and paired runs. Report timing, input response, power and sound together. |
| Interpret a clean report | 145–162, 187–189 | Match the host and boot. Check exits, missing samples, excluded devices and the raw private evidence. |
| Prepare a test deployment | 117, 173–174, 204 | Require working recovery and a clean control paired with a safe response to a controlled failure. |

**What the book covers.** Follow ry-install and ry-verify **7.313.0** from profile generation through post-boot checks, then interpret gtr9-postboot-log-analysis **7.43.0**. The 23 December workstation record predates these builds. Use the [exact source commits](#pinned-sources) and the [verification record](#verification-record) to separate current behavior from historical results.

**Digital proof.** Both local PDF/X-4 checks passed. Mixam approval and a bound sample remain outstanding. This publication contains no installer, workstation logs or live benchmark results for this machine.

## Contents

| Pages | What you can check |
| --- | --- |
| 1–9 | Find a worked case, illustration or chapter. |
| 10–38 | Identify the hardware and source commits. Compare the 7.312.0 and 7.313.0 scripts. |
| 39–85 | Choose a tuning candidate and measure frame times, audio or network behavior. The six paired render-scale trials use synthetic data. |
| 86–104 | Check boot policy, GPU firmware, IOMMU configuration and rollback conditions. |
| 105–122 | Inspect boot entries, CPU policy, memory, wireless and recovery copies in Fish. |
| 123–140 | Trace all 18 managed files, their hashes, hooks and installer exit codes. |
| 141–162 | Interpret the 237 static and 90 runtime results recorded on 23 December. Compare the logs. |
| 163–174 | Reproduce the profile trials, document a retest and check deployment readiness. |
| 175–191 | Identify the firmware branch, plan a live ISO recovery, check the KVM baseline and read telemetry. |
| 192–204 | Find a command, setting, file or symbol. Page 204 also indexes the [field addendum](#field-addendum). |
| 205–208 | Check print dimensions and type specimens, review the evidence and decide whether to reboot. |

## Reference platform

The owner reports a v2.2 workstation with a Ryzen AI Max+ 395, Radeon 8060S graphics, an XDNA 2 NPU and 128 GB of LPDDR5X-8000 memory. The recorded network devices are two Realtek RTL8127 Ethernet controllers and a MediaTek MT7925 wireless adapter. The 32 GiB graphics reservation and 85 W power profile are owner selections. Confirm the values in firmware setup before interpreting memory or power readings. The cover and the drawings on pages 1, 175, 179, 183 and 186 are illustrations. Do not use them to locate components. Use the board identifiers on page 175 to confirm the hardware before maintenance.

### Pinned sources

Use the commit in each link. Two copies can report the same version and still generate different files.

| Project | Version and commit | Evidence |
| --- | --- | --- |
| [ry-install][install] | 7.313.0 · `acadbc40` | Installer, generated files and hooks |
| [ry-verify][verify] | 7.313.0 · `b0182fec` | Expected files, static checks and runtime checks |
| [gtr9-postboot-log-analysis][analyzer] | 7.43.0 · `4614cd0b` | Input requirements and report comparisons |
| [gtr9-pro-bios-reference][bios] | 1.14.6 · `d642e574` | Firmware tables, board branches and the 100-page manual |
| [cachyos-gtr9-iso][iso] | 7.312.0 · `eec5804c` | ISO preparation and recovery |
| [CachyOS-Live-ISO][upstream] | `8881bd4b` | Upstream build tree used by the setup script. The [companion fork][liveiso] also contains this commit. |
| [cachyos-kvm-configuration][kvm] | 7.3.0 · `7ddbe833` | Offline baseline, disposable restore and optional proxy |
| [ry-dashboard][dashboard] | 1.9.0 · `7a587f9b` | Interactive panels and recorded telemetry |

Pages 11–12 use **I** for `ry-install.fish`, **V** for `ry-verify.fish` and **R** for `build_report.py`. Their line numbers refer to the 31 December UTC trees above except where an earlier comparison is identified. Table 02 gives the project commits. Table 03 shows 14 software file digests and the BIOS guide README. The analyzer license and `ruff.toml` complete the 16-file software inventory.

**Recovery boundary.** The live ISO and KVM material retain the 7.312.0 pair. Use the [earlier installer](https://github.com/ryanmusante/ry-install/tree/82d7513c05cd9b9bd527f99461a3b078e2c1503b) and [earlier verifier](https://github.com/ryanmusante/ry-verify/tree/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359) for that comparison. The ISO check rejected 7.313.0 and both mixed pairs. File 17 in the older profile is 521 B. The operational example on page 164 produces 533 B. Keep separate checkouts for pages 120 and 180.

**Board boundary.** Guide 1.14.6 catalogs 918 settings for `GTRPRPI1001C`. It marks 900 compiled defaults. Neither count establishes what a specific machine exposes or currently uses. Confirm the board branch, firmware build and setup screen. Page 44 follows the [Linux 7.4 declaration](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L309) and [driver code](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.c#L2212-L2216) for `amdgpu.gttsize`. That driver still accepts the deprecated parameter and warns.

<details>
<summary>Compare the 30 and 31 December software snapshots, file by file</summary>

Both sets matched the corresponding Git trees by path, size and raw bytes. The three release labels stayed the same. Twelve files changed. All three licenses and the analyzer configuration retained their bytes. The source comparison includes line endings, Unicode and final newlines.

| Project | UTC date | Full commit |
| --- | --- | --- |
| ry-install | 30 Dec | [`9c9cd1249624798d75278c1069dc09367beeb4ca`](https://github.com/ryanmusante/ry-install/tree/9c9cd1249624798d75278c1069dc09367beeb4ca) |
| ry-install | 31 Dec | [`acadbc40ec3d939348342c45335f5e2348079c91`](https://github.com/ryanmusante/ry-install/tree/acadbc40ec3d939348342c45335f5e2348079c91) |
| ry-verify | 30 Dec | [`74695d315b97d65085fd13b9a2ccc3016edea7ee`](https://github.com/ryanmusante/ry-verify/tree/74695d315b97d65085fd13b9a2ccc3016edea7ee) |
| ry-verify | 31 Dec | [`b0182fec8079ea48c673cbf899b2df82d0ca8b38`](https://github.com/ryanmusante/ry-verify/tree/b0182fec8079ea48c673cbf899b2df82d0ca8b38) |
| gtr9-postboot-log-analysis | 30 Dec | [`443a1f280e2c5224d2a868e360cdb74a2fd6b051`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/443a1f280e2c5224d2a868e360cdb74a2fd6b051) |
| gtr9-postboot-log-analysis | 31 Dec | [`4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc) |

The dates below identify the two source snapshots. A row marked **Both** applies to the same file on both dates.

**ry-install**

| File | Date | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `CHANGELOG.md` | 30 Dec | 64,700 | `fa095fca1bf0defddef6df72faaa015ab53eb75488607f7297abf9231c24067c` |
| `CHANGELOG.md` | 31 Dec | 59,026 | `1d02a02270b81003e24bf764c39a674d54ef3c264ec3f2f0db2aeef53efab366` |
| `LICENSE` | Both | 1,069 | `2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64` |
| `README.md` | 30 Dec | 59,443 | `91b21c7ec0b8ba24f049915c73625f508ddc43ac6c0c42534ddddcd918f779f1` |
| `README.md` | 31 Dec | 45,653 | `b75e31c6035d9c3b0834eb61b32bfeb238e4b6c74176d312b3af6a8c0eb6f610` |
| `README.pdf` | 30 Dec | 328,999 | `ff8911a2c08cc44506b13ea849b77caf8753730f2130dd41939bd1078cac4f68` |
| `README.pdf` | 31 Dec | 280,140 | `11f15881c455884e744508e82c6b6c1fedac6ef9c57f07a62ecd39335583f736` |
| `ry-install.fish` | 30 Dec | 439,307 | `8ea8a174e20699e492336f79d08f4c0475a7f7123137da02e5b0f819657a285c` |
| `ry-install.fish` | 31 Dec | 442,603 | `f494ee8e83bff3410318719374af671199f3407bb84e991e3d122866c3af682e` |

**ry-verify**

| File | Date | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `CHANGELOG.md` | 30 Dec | 55,491 | `79e5d91ecb2a79f87074c88fc868727c00c0cbc42857407ee83d63af72df1c2d` |
| `CHANGELOG.md` | 31 Dec | 50,546 | `c2dfe1001c4e1fc77f2e8e7453db935364d03131f82c48e1e4b60816f107407c` |
| `LICENSE` | Both | 1,069 | `2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64` |
| `README.md` | 30 Dec | 26,559 | `9b46fc63b47aafd0a1a433480e2181f706022de73ab50fc44beca9698c5f5532` |
| `README.md` | 31 Dec | 17,076 | `299df0284d4bb63ba7de5720d29805b4897f799e39ae9814e79fc263d872376c` |
| `README.pdf` | 30 Dec | 277,187 | `23bbf09c2de4e9124087649f600d57a5dc713f35a96ba59597e5612446aa7c6b` |
| `README.pdf` | 31 Dec | 238,875 | `22c5d6e6f3c254ef986739ee57245c41b1a1ce4f2863feaf248dbaa12217f601` |
| `ry-verify.fish` | 30 Dec | 311,794 | `dcb31510783cd1a176c44c1779d693d60a2cfbdf3e418e9784887c103aa0a9fe` |
| `ry-verify.fish` | 31 Dec | 316,351 | `2489e13ca5879595bac18b458273de0c85004b499552efcf42cd07be178ffe15` |

**gtr9-postboot-log-analysis**

| File | Date | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `CHANGELOG.md` | 30 Dec | 63,249 | `5aeee7abd20c4929fea64e8157f53f365f4dbb5866538694d6e322a43be60252` |
| `CHANGELOG.md` | 31 Dec | 58,305 | `cfe44bfc3db5adac610602b14efa22f08210622fd45b9470be29059a8a916ad7` |
| `LICENSE` | Both | 1,069 | `2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64` |
| `README.md` | 30 Dec | 55,403 | `64174a29bde500d580af107d8ad50defd269403242c96bbf7371375ab3e688fa` |
| `README.md` | 31 Dec | 39,953 | `dc7bf883b07410d305d16508b928b2066b5893ad72e510738932d7f49cda4c82` |
| `README.pdf` | 30 Dec | 322,176 | `060dbbd0073cb5ccf11a74f7ed8a7f0e0af86e9c1b7fb70272fe0ddfd4a3eba0` |
| `README.pdf` | 31 Dec | 271,526 | `5befc0a4f8f913684aa700feb51dca2f8a6b155da13f18cc6a6aabd71da45a4e` |
| `build_report.py` | 30 Dec | 554,064 | `a08013989a024e605d37b9a38797b49929baae94ba29692782819f9dae22fc13` |
| `build_report.py` | 31 Dec | 555,660 | `e2abaddea19766727cd7c6be4e4139badc2908f3684cbe3ab6da82662bde380e` |
| `ruff.toml` | Both | 1,912 | `c0099d293490addafd84d718a850b935b2e7ea4023188a46a6c0473b5e982c83` |

The later Fish sources contain 4,728 and 3,443 lines. The analyzer contains 9,484. The 30 December sources contain 4,702, 3,418 and 9,460 respectively. Compare [installer history][ilog], [verifier history][vlog] and [analyzer history][rlog] with the script at the same commit. A proposed change or documentation update alone establishes no runtime behavior.

</details>

## Verify the PDFs

In the extracted `cachyos-tuning-audit-main` directory, run this Fish command with GNU coreutils. Both filenames should print `OK`. A mismatch means the local bytes differ from this edition. The check assumes that this README came from a trusted copy.

```fish
printf '%s *%s\n' \
  3d80ef5deece36c909c809d082ab03b4c1916859f50ebf376623816746508101 \
  CachyOS-Tuning-Audit_Interior.pdf \
  aa63dfbeb20258c07d459bf825ec472ab96cf44be5ec232890a7cc270fcbf2d8 \
  CachyOS-Tuning-Audit_Hardcover.pdf | sha256sum --check --strict
and test "$pipestatus" = "0 0"
```

## Field addendum

Page 204 points here from the book’s index. All 125 pages of Ryan Musante’s *CachyOS Systems Audit* dated 26 December 2026 were reviewed for material that changes a decision. The field checks adapt its recovery, evidence and fault-handling guidance to this software. The 52 acceptance cases and 27 probe notes retain separate identifiers. All page ranges below refer to the **Tuning Audit**.

### How to compare a game

The protected profile uses 3440 × 1440 at fixed 60 Hz, a 32 GiB graphics reservation, 85 W and 90 °C. Confirm the real configuration and both fans before testing. These are owner choices. A maximum chip specification or a published review of a different unit does not authorize changing them.

| Objective | Matched comparison | Record before choosing |
| --- | --- | --- |
| Consistent play | Start with one 60 fps cap and FIFO. For a GPU-bound scene, compare native rendering with 85% scale at the same output size. | Track the 99th percentile frame time, the share above 25 ms, input response and image detail. |
| Peak throughput | Use an offline scene, no frame generation and an uncapped baseline. Lower only shadow quality one step. | Compare FPS and slow frames. A 60 Hz display still refreshes 60 times per second. |
| Quiet operation | Compare one cap at 60 with one at 30 fps. Keep the seat, microphone, room noise, airflow and fan control fixed. | Use 33.33 ms as the 30 fps frame budget. Record background sound, average and peak dBA, response and any tonal fan changes. Treat an uncalibrated phone as a relative indicator. |
| Sustained power | Keep the selected firmware limits. Log package power, clocks and temperatures alongside frame times for ten minutes. | Distinguish wall input from processor power. Stop on a stalled fan, loss of cooling, abnormal heat, machine errors or resets. |
| Streamed play | Establish local play first. Compare wired and wireless paths with the same host, client, codec, bitrate and display mode. | Record render, encode and decode times separately. Match gateway and remote intervals. Reset the comparison if routes or counters change. |

Warm the scene to a stable temperature. Match starting conditions and duration, alternate both orders, and keep cold and warm cache runs separate. Preserve the unmodified launch field and restore it after each comparison. A diagnostic run with extra logging belongs outside the timing set. The experiments in the book are grouped on pages 59, 60 and 66.

The [ComputerBase test of 3 January 2026](https://www.computerbase.de/artikel/prozessoren/amd-ryzen-ai-max-395-test.95300/) used an earlier GTR9 Pro with Intel networking. The game charts on page 52 show 83.4% to 96.4% of the 120 W mean FPS retained at 85 W. The reviewer also saw two games progress less than expected during fixed 20-second runs. Keep the ending position as well as the elapsed time. The published first percentile and the reciprocal of a slow-frame mean are different measurements.

Use **one change at a time**. Check what the game received before adding another scheduler, power manager or limiter. The profile already sets processor, graphics and session policy. Compare pages 21, 47, 110–112 and 119 with the process and hardware actually running. A smoother graph alone cannot establish lower input latency.

### Evidence to retain

- **Storage recovery** — Identify source and destination by physical device, capacity and filesystem. Stop repeated reads on unstable media. On healthy media, keep an independent copy, check file counts, byte totals, exclusions and digests, then reconnect and open a restored file in its application.
- **Networking** — Compare the same wired and remote endpoints over the same interval. Preserve link state, route, packet counts and loss separately from latency. Verify the actual management path before any reload, including the VPN and rules owned by other services.
- **Privacy** — Keep raw logs and the hosts they identify private. An attachment-free report can still disclose paths, account details, identifiers and application data. Inspect the exact PDF, metadata and exported JSON. Keep access limited and set a retention date.
- **Verification** — Distinguish missing observations from zero values. Record stdout, stderr and immediate status separately. Preserve both successful and failed controls, including inconclusive probes and skipped checks. Repeat on the same builds before claiming a fix.

See the [recovery guidance from NIST](https://csrc.nist.gov/pubs/sp/800/184/final), [incident response guidance](https://csrc.nist.gov/pubs/sp/800/61/r3/final), [Linux USB4 and Thunderbolt documentation](https://docs.kernel.org/admin-guide/thunderbolt.html) and [nftables manual](https://netfilter.org/projects/nftables/manpage.html).

### Acceptance tests

**Proposed checks, with no hardware sign-off.** The IDs preserve the 52 test cases of the separate Systems Audit. Each row identifies where to look and what to verify. The rows do not claim that every current program meets the criterion. Use disposable fixtures for failures. Reserve physical trials for a matching test system with local access, verified recovery and board-specific approval.

Keep the test ID, build, owner, UTC interval, boot, expected outcome, immediate status, observed result, private evidence digest, rollback and next review date together. A critical omission keeps the corresponding check open. Retest across the same restart, reconnect or login boundary that exposed the problem.

<details>
<summary>AT01–AT52 · Source identity, boot, storage, devices, networking and recovery</summary>

#### Source identity and logs

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT01 | 20, 123, 163–169 | Pin both scripts. Compare constants, dispatch and all generated bytes. Alter one renderer in a fixture. Identify its producer and retain both manifests. |
| AT02 | 139–143, 170–171 | Test all 18 destinations with changed bytes, missing files, denied reads, links, directories and FIFOs. Reject special files before reading. Separate a lost sudo ticket from drift. |
| AT03 | 120–121, 145–146 | Capture both streams and the immediate `--check` status. Expect silence, 0 when clean, 3 if blocked before confirming drift and 10 for confirmed drift even after a later block. |
| AT04 | 121, 139, 151 | Reconcile startup, static, runtime and footer counts. Expect 0 for warnings alone, 1 for a static or runtime FAIL or GEN_FAIL and 3 for a preflight block. A static failure keeps 1 across a later runtime gate. |
| AT05 | 120–122, 140, 152 | Check ownership, 0700 on new `~/ry-install` and log directories, and 0600 on logs. Test existing parents separately. Simulate a write failure and check early cleanup, stale logs and preflight names. |
| AT06 | 121–122, 149, 153 | Link a complete, successful full installation to the next boot on the same host. Match each later capture to that boot. Reject stale, ambiguous, single-file or same-boot installation records. |

#### Boot and storage

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT07 | 86–87, 106–109, 156 | Compare default, one-shot and actual boot selections. Preserve token order and duplicate roots. Match the running kernel and mounted root. Distinguish later disk updates from boot evidence. |
| AT08 | 36, 107–109, 181 | Test stale, missing, empty and corrupt nonempty images. Resolve every path and link within the boot tree. Verify fallback, custom entries and an independent rescue boot after regeneration. |
| AT09 | 106–107, 137, 145 | Distinguish restricted access from an absent EFI partition. Verify the exact mount, supported links and effective FAT masks. Hold deployment on an unsupported layout. |
| AT10 | 106, 137–139 | Discover supported columns in `lsblk` and `findmnt` separately. Flag omitted fields. A failed query leaves the affected observation open even when some output looks valid. |
| AT11 | 106–107, 126, 137 | Trace the mounted root to the intended device. Separate a new filesystem error, an actual read-only remount and the configured `errors=remount-ro` policy. |
| AT12 | 102, 107, 129, 157 | Identify the boot, device and checker in the initrd or host. Preserve raw status bits for repairs, reboot requests and failures even if the service wrapper reports success. |

#### Runtime evidence

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT13 | 117, 143–145, 162 | Distinguish a completed inactive oneshot from a failed unit. Test a missing user bus and timeouts in both unit queries. A missing PowerDevil service must leave other failed units visible. |
| AT14 | 113–114, 157–159 | Separate I/O incidents and recovered GPU resets from routine session messages. Match device, boot and time. Keep severity, recurrence, recovery and any truncation visible. |
| AT15 | 114, 122, 162 | Compare adjacent boots. Record journal access, retention and filters. Keep older incidents dated. A gap cannot clear them, and a current failure needs current evidence. |
| AT16 | 122, 144, 160 | Match SMART fields to each drive. Decode warning bits, spare thresholds and wear. Keep large counts exact. Omit one drive’s data and require an unknown result even when another drive passes. |
| AT17 | 115–116, 160 | Compare ordered readings on the same controller with matching units and scope. Start a new baseline after replacement, a counter reset or an incompatible firmware change. |

#### Processor and device paths

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT18 | 100, 110–112 | Run an approved accelerator workload as the intended user. Distinguish failed binding or firmware initialization from missing tools, denied access and unsupported hardware. |
| AT19 | 19, 110–112 | Trace PCI ID `1022:17f0` to `amdxdna`, its IOMMU group and accelerator node. Renumber the fixture with a second accelerator present. Confirm identity, access and execution separately. |
| AT20 | 95, 100, 112, 132 | For a deliberately disabled accelerator, confirm the policy and actual binding before marking its workload inapplicable. A second device can keep the driver loaded. |
| AT21 | 100, 102–103, 110 | Compare requested DMA policy and group defaults. Distinguish denied access from a missing group. Check each client’s binding and active domain before claiming isolation. |
| AT22 | 110–111, 144, 158 | Map online CPUs to distinct policies. Compare driver, governor, limits and exposed preferences. Preserve valid differences. Flag invalid ranges, missed targets and absent readings separately. |
| AT23 | 47, 54, 63–64, 114, 119 | Run a known application for each required Vulkan architecture. Confirm the bound GPU, libraries, display state and completed work. Separate a reset from a benign headless diagnostic. |

#### Networking and sessions

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT24 | 100, 104, 117, 131 | Vary input and forward drops, rule order, hook priority and dormancy in a fixture. Match bound sockets to policy. Test required and denied traffic with local recovery. Preserve unrelated tables. |
| AT25 | 101, 115–117, 138 | Check expected DNS answers and NXDOMAIN, clock sync, link, route and service separately. A sync flag gives no offset. The disabled connectivity probe cannot certify the route. |
| AT26 | 69, 116, 136, 138 | Model filtered ICMP with working routes and DNS. Check the actual interface, destination and service. A timeout alone cannot establish an outage or a silent-check mismatch. |
| AT27 | 117–119, 144, 188 | Distinguish a headless session, missing user bus, idle audio service, absent camera and disconnected headset. Skip only affected checks. Leave stopped services and client files unchanged. |

#### Package integrity and probe safety

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT28 | 117–118, 143–145 | Tie a changed mode, group or ACL to the installed build, exact path and effective tmpfiles rule or access policy. Limit each exception to the field it explains. |
| AT29 | 117, 143, 171 | Check altered executable content against the authenticated package of the same build. Use the recorded digest algorithm. A legitimate mode change cannot excuse changed bytes. |
| AT30 | 106, 118, 139 | Revisit package warnings by version and path. Separate stale cache, branding, timestamp, permission and content differences. Account for FAT metadata derived from mount options. |
| AT31 | 21–22, 143–146 | Omit an optional tool, then a required one. Keep unaffected checks usable. Identify each lost observation and apply the selected mode’s prerequisite and exit rules. |
| AT32 | 121–122, 152–153 | Use synthetic identifiers to check console output and log excerpts. Verify the shareable PDF contains no attachments. Inspect its text, metadata and separate JSON before sharing. |
| AT33 | 22, 137, 143–145 | Simulate partial output, slow reads, FIFOs and traversal loops. Bound time, depth and output. Preserve each producer’s status and any truncation. Test the overall deadline separately. |
| AT34 | 119, 137–140, 144 | Track successful, failed and interrupted verification in a disposable session. Allow approved log writes only. Flag new client files, network configuration writes and idle audio activation. |

#### Repeatability and failure handling

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT35 | 163–166, 207 | Run separate syntax and behavior checks in clean Fish sessions at the minimum and target versions. Keep `regex-easyesc` enabled. Record exact Fish and Awk builds. |
| AT36 | 20–23, 123–134 | Compare 18 paths, 15 boot tokens, ordered arrays, dispatch and output trees. Identify each deliberate profile edit. Changing only the fixture root UUID should affect file 02 alone. |
| AT37 | 135–136, 145–146 | Model a deferred restart alone and then add a file mismatch. Deferral alone should leave a clean `--check` at 0. Independent confirmed drift must give 10. Recheck after activation. |
| AT38 | 136–140, 151, 181 | Distinguish a preflight block (3), a single-file write or readback failure (1) and a boot-critical rebuild failure (4). Pair exit 4 with a conflicting PASS. Preserve recovery copies and do not reboot. |
| AT39 | 106, 137–139, 160 | Trace every storage parent, including device-mapper, RAID and multipath where present. Keep diagnostics separate from deployment support. Hold deployment on an ambiguous mapping. |
| AT40 | 22, 137–138, 143 | Identify the effective package database, transaction and lock holder. Separate dependency or ownership faults from blocked inspection. Preserve the evidence without a refresh or repair. |
| AT41 | 121–122, 151, 166 | Replay the same events through compatible readers. Compare phase counts, skipped rows, process exits, PDF and JSON results. Keep new metadata versioned. A skip cannot add a pass. |

#### Hardware and recovery

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT42 | 91, 115, 127, 144, 160 | Expect OK for each active zram device, INFO for other swap and WARN for none. With xswap present and zswap off, expect a separate warning. An unreadable swap list warns and skips that check. |
| AT43 | 106, 126, 138, 160 | Check free bytes and ext4 inodes separately. A missing FAT inode count cannot prove exhaustion. Verify journal state on the mapped device. Distinguish lifetime errors from new ones. |
| AT44 | 89, 117, 160 | Compare requested APST with controller readback and the trim timer with the last service result. Model missing `smartctl` and decode its status bits. Issue no trim, feature write or self-test. |
| AT45 | 44, 52–53, 112–114 | Match sensor channels to devices and verify both fans. Preserve typed values. Separate zero, missing and invalid readings from configured limits. Check sustained behavior across the run. |
| AT46 | 44, 102, 158, 175–177 | Distinguish loaded microcode from proof of a boot-time update. Check kernel mitigation status and persistent taint flags. Confirm board applicability with the manufacturer. |
| AT47 | 69, 116, 161, 175 | Match controllers, radios and routes. Restart counts after a reset or replacement. Separate radio blocking, capability, negotiated rate and throughput. Check both ports after cold and warm starts. |
| AT48 | 36, 118, 138–140 | Trace original, latest and volatile copies through interrupted writes or failed flushes. Keep valid empty originals. Reject linked or ambiguous markers. Prove restoration from this run. |
| AT49 | 104, 116–117, 136 | Map VPNs, management paths, boot consumers of `network-online.target` and the actual readiness provider. Allow documented offline operation. Defer changes on an uncertain required path. |
| AT50 | 100, 102–103, 161 | Trace the dock to its USB4 controller, authorization, DMA protection and driver after renumbering. Distinguish denied inspection from an unauthorized device. Keep bindings unchanged. |
| AT51 | 34–35, 139–140 | Treat longer retention and new diagnostics as proposals pending approval. Specify compatible limits, restore selection, rollback and side effects before counting any new coverage. |
| AT52 | 114, 117, 162 | Match unit, executable, session, boot and symptom. Check system and user journals. Distinguish no visible crash from a denied, failed or wrong-boot query. Exclude core contents. |

</details>

### Interpreting a probe

An empty answer can mean a successful search with no matches, a missing prerequisite or a failed request. Keep the diagnostic and the exit status with the result. Match the device and boot before comparing two samples.

<details>
<summary>T01–T27 · How to interpret partial, empty or conflicting output</summary>

| Probe | Pages | Interpretation |
| --- | --- | --- |
| T01 | 183–185 | For virtualization detection, distinguish a negative result from a probe failure. Save the returned name, diagnostics and status together. |
| T02 | 137, 143 | An empty orphan or foreign query may exit 1. Check DBPath and package-database access. Foreign classification also depends on the available sync metadata. |
| T03 | 114, 117, 162 | A nonzero coredump query may simply mean no matches. Check boot selection, journal visibility and the diagnostic before closing the case. |
| T04 | 117, 160 | For oneshot units inspect the last result and actual effect. Check persistent and live firewall policy separately. A scheduled trim need not have completed. |
| T05 | 117–119, 145 | A headless session or a deliberate sleep mask can be valid. List each observation lost when the user manager is unavailable. |
| T06 | 106, 145, 155 | Confirm the mounted ESP and effective FAT masks. Compare bytes separately from synthesized owner, group and mode. |
| T07 | 28, 106, 137 | Track usable space and image growth. Zero or unavailable FAT inode totals alone cannot establish exhaustion. |
| T08 | 106–107, 137 | Use only authorized reads. Distinguish an expired ticket or denied path from a missing file. |
| T09 | 106–107, 137, 179 | Resolve both boot paths. The host profile can use a supported link to the ESP. The live ISO installer requires a direct mount at `/boot`. Neither profile supports a separate XBOOTLDR here. |
| T10 | 106, 126, 137 | Discover `lsblk` and `findmnt` fields independently. Record unsupported fields and failed queries, even where partial rows parse. |
| T11 | 107, 140–143, 170 | Bound traversal depth, duration and output. Do not follow directory links recursively. Exclude FIFOs and unexpected file types before reading. Record failed walks. |
| T12 | 19, 110–112, 160–161 | Bind CPU policies, disks, graphics nodes, interfaces and accelerator paths to stable identities. Repeat after device renumbering. |
| T13 | 110–111, 144 | An empty enumeration can be valid or incomplete. Capture the producer’s status and expected device count. A diagnostic such as “No devices found” is not a path. |
| T14 | 95, 110–112, 132 | Compare a module dry run with loaded modules, PCI driver binding and the device node. Never change binding to prove it. |
| T15 | 86–87, 106–109, 142–144 | Resolve conflicts in boot-token order and inspect both sides of `--`. Check the applicable runtime value independently. |
| T16 | 116, 138 | Use an authorized, bounded probe to a selected destination. A filtered ICMP reply cannot establish a host outage. A fallback HTTPS response cannot certify the intended service. |
| T17 | 116, 138 | NetworkManager connectivity tests are disabled in this profile. Confirm link, route and application response independently of the connectivity label. |
| T18 | 116, 144 | Check resolver settings at each responsible component. Host settings alone cannot establish router validation or upstream encryption. |
| T19 | 106–107, 175–178 | Document Secure Boot and TPM requirements, the active trust chain and recovery access. A single firmware flag proves only that setting. |
| T20 | 114, 122, 153, 162 | Keep the selected boot, device, unit, timestamp, recurrence, recovery and omitted ranges with each incident. Confirm attribution anew. |
| T21 | 115, 160 | Compare compatible readings on one physical controller. Lifetime counters have no inherent event date. A reboot may leave power-cycle counts unchanged. |
| T22 | 52–58, 78–81, 112–114 | Use repeatable scenes, matched limits, frame times and uncertainty. A frequency or utilization sample is insufficient to quantify a gain. |
| T23 | 30, 93, 107, 157 | Match the boot and device. Decode the actual checker status bitmask, then read the service result separately. |
| T24 | 114, 158 | Decode taint against the running kernel and retain the raw value. A bit can persist after module removal. Historical `clearcpuid` examples do not define this profile. |
| T25 | 120–122, 139, 145–146 | Store stdout, stderr and status separately. The silent verifier and analyzer check modes have different contracts. Capture help to a private regular file. |
| T26 | 117–118, 139, 143–145 | Tie a mode or ACL exception to the installed build, exact path, field and applicable policy. A second discrepancy needs its own explanation. |
| T27 | 21–22, 143–146 | List checks lost to missing optional tools. Apply required dependencies and exits for the selected mode. A skipped probe supplies no evidence of drift. |

</details>

## Verification record

**31 December 2026 · Digital results.** A passing test means the observed result matched the prediction. Some tests deliberately reproduced a missed fault. Source inspection, isolated execution and measurements of a running workstation answer different questions.

| Area | Result | Evidence |
| --- | --- | --- |
| Software identity | PASS | All 16 original files and all 16 current files matched their own pinned Git objects. The installer has 305 functions and the verifier 224. |
| Generated profile | PASS | Both current tools agreed on 42 shared settings, 15 system files totaling 5,103 B and three user files totaling 1,223 B. Each Fish version passed 432 file comparisons across 24 profiles. |
| Isolated behavior | PASS within the test scope | Eight Fish and Awk combinations produced 11,080 observations. Missing evidence, conflicting summaries and failures before and after replacement were included. |
| Printed programs | PASS within the test scope | MuPDF and Poppler recovered 46 listings and 793 lines each after normalizing leading indentation. All 368 syntax checks and 8,072 selected fixture runs agreed with expectations. |
| Navigation | PASS | 102 contents entries, 274 bookmarks, 14 worked cases, 35 numbered figures, 22 engineering details and 34 comparison tables. The 211 index rows contain 874 page references. Page 204 adds nine addendum destinations. |
| Editorial review | PASS | Both readers agreed on normalized reading order across all 208 pages. All 479 explicit and 12 contextual software references were checked. At 144 and 300 dpi, every raster difference from the previous book and case fell inside a documented edit region. |
| Local prepress | PASS | Both explicit PDF/X-4 profiles, the independent object checks and [Mixam template measurements](#template-measurements) passed on the final files. |
| Historical replay and live operation | UNVERIFIED | No original host logs, deployment, firmware readback, controlled game trial, acoustic measurement or network reconfiguration. |
| Production | UNVERIFIED | Mixam order, output conversion, downloaded proof and bound sample still require confirmation. |

The default 7.312.0 pair and the earlier 7.313.0 pair produced 6,314 B. The current pair produces **6,326 B**. Two MangoHud comments in file 17 account for all 12 additional bytes. The other 17 files retain their bytes. An unchanged generated setting does not rule out an installer, verifier or analyzer behavior change.

By occupied area the interior is **77.81% text** and the complete book including the case is **77.20% text**. This estimate measures the union of native text spans outside illustration, chart and diagram panels. It excludes running page furniture and whitespace. Diagram labels count with their graphics. A second measurement with independent panel boundaries put both results within 0.1 percentage point of these estimates.

### Findings that change a decision

- **Recovery, pages 36, 136–140 and 208.** Verify the intended boot chain before acting on a summary. A rollback copy under `/run/ry-install` can disappear at shutdown. Confirm the path and preserve any usable copy off the affected device. A single-file failure can prompt a bare installer command. Do not execute it as a retry.
- **Conflicting status, pages 149–152.** In a synthetic log with a PASS matrix, exit 4 and no explicit error banner, analyzer 7.43.0 omitted the boot-critical HIGH finding. If the installer exits with status 4, do not reboot. The analyzer’s `--check` mode can exit 0 with unresolved checks.
- **Storage, page 160.** The analyzer could count duplicate health fields from one drive while a second drive lacked data. A previous failure could appear resolved. Match the drive, scope and sample time independently. A controller replacement begins a new baseline.
- **Graphs and traces, pages 52, 56–58 and 77–81.** The six published game comparisons are distinct from the synthetic frame examples. Run 1A has 3,547 intervals. Eight exceed 25 ms and two equal 25 ms. The 12 runs in the paired example account for 42,651 intervals. Compare shares when counts differ.
- **Permission and privacy, pages 117, 152 and 185.** Verify port ownership on the loopback proxy. Inspect both route listings even after a successful guest probe. Use an empty private report directory. A late failure can leave a new PDF beside an older JSON file. Verify both outputs and their timestamps before review.
- **Boot order, pages 22, 30 and 108–109.** A matching UUID in one argument cannot establish the last root in the selected Linux entry. Inspect repeated keys, any later `ro`, the `--` boundary, all initrds and the loaded command line. A matching prefix can conceal trailing bytes. Check the entire installed image.
- **Measures of success, pages 139–146 and 187–188.** An extra mount failure can repeat an existing message. A failed unit query can still produce rows. Confirm producer status, error count and mount identity. Read raw CPU policies, swap and disk results. Preserve empty observations and check both ends of a telemetry interval.

<details>
<summary>Test environments and observation counts</summary>

Clean Fish 3.6.0 and 4.0.2 sessions ran locally. Fish 4.9.3 and a separately installed signed Fish 4.10.0 ran in an isolated Linux x86-64 [CachyOS userspace](https://github.com/CachyOS/docker). The image was `cachyos/distrobox@sha256:4536f16b7f6b59e336e4893a55f8c9c346291cd4c103842f2292c47c03495a8b`. Its unprivileged test process had a read-only system tree, no network, disposable storage and the host kernel. Tests used GNU Awk and mawk. No complete installer ran. Boot files, firmware and services on a live system remained untouched.

| Set | Cases and repetitions |
| --- | --- |
| Script behavior | 1,373 distinct scenarios plus 12 repeated controls in each of eight combinations. The 63 diagnostic observations were recorded separately. |
| Later script changes | 128 cases in eight combinations produced 1,024 outcomes. These cover systemd parsing, package database lookup, presets, pending work and device checks. |
| Further controls | 800 observations across two environments. Each ran 183 generator and content controls, 188 silent file and log checks, 19 boot-path and CPU controls and ten hook-order controls. |
| Programs read from the book | Each of 16 reader and interpreter combinations ran 393 frame, 36 cache and 25 pressure cases. Eight reader and Fish combinations ran 82 input-selection cases and 19 recording cases apiece. This gives 7,264 + 656 + 152 = 8,072. |
| Independent replay | A second review exercised 182 executable lines with 1,232 outcomes across eight combinations. It checked 50 checksum controls and 16 historical output trees separately. The two reviews overlap. |
| Synthetic reports | Tests included 111 reader cases, 42 report and output cases, 15 paired model and command-line tests derived from the Systems Audit and 23 boundary checks. With two inputs, example comparisons reached 14/14 or 15/15. With three, they reached 21/21 or 22/22. Counts vary with the evidence available. |
| Editorial controls | Independent tests detected 103 navigation faults, 19 chart faults and 57 mutations to the line records. The original press files were never used as fault fixtures. |

The tests include negative and inconclusive results. They do not establish the safety of a future installation. A filter selecting a JSON object cannot validate the complete JSONL stream. Verify line boundaries, one complete run, typed fields, footer and exit criteria independently. Treat unavailable measurements differently from measured zero. The analyzer can attach originals by default. Even with `--no-attach`, inspect text, metadata and JSON before sharing.

</details>

### Limits of the evidence

**23 December 2026.** The earlier record on pages 153–162 reported 237 static and 90 runtime results. The separate Systems Audit lists two historical input identities. Neither those entries nor the bug-report excerpts can supply the raw verifier log, bug report or third installer log. The two-input replay and the historical three-input replay remain **UNVERIFIED**. The separate October journal cannot fill those gaps.

**What would close the remaining checks.** For a historical replay, obtain the original files privately and compare their digests, program versions, host, boot and timestamps before analysis. For present behavior, obtain a fresh full capture from the target after a verified boot. Record the software digests, selected image and live settings. Preserve logs locally. Protect the source files and review a redacted copy before sharing.

The earlier 7.311.0 r2 archive on page 11, a contemporaneous private firmware export and the original benchmark recordings were unavailable. Historical values remain attributed to their dated sources. Some Arch and GNU manual endpoints returned HTTP 503. The references below include alternate manual hosts where available. Always compare the installed command version and its supported options. The public firmware catalog describes available settings. Only direct inspection can establish the active configuration.

### Recommended follow-up

These are proposals for the companion projects. The book documents existing behavior. None of these suggestions changes an installed program.

| Action | Priority and pages | Reason and acceptance check |
| --- | --- | --- |
| Add | High · 30, 38, 108–109, 208 | Record the boot ID, selected entry, root device, loaded kernel and exact script hashes with each sanitized log. Compare those values after a planned reboot to catch a stale entry. |
| Add | High · 151–152, 188 | Give each analyzer output pair a shared run identifier. Simulate failure of the second write and verify that a stale summary cannot be mistaken for the current report. |
| Modify | High · 139–145 | Compare mount findings by target and count. Report the effective package database, distinguish journaled and unjournaled ext4 mounts, and flag missing ownership data. Repeat the same-message and unavailable-probe cases. |
| Modify | Medium · 186–187 | Report capture duration, missing readings and the longest gap. Verify the first and last timestamps against the requested interval. |
| Remove | Medium · 63–64, 151–154 | Retire fixed comparison totals and old driver requirements as acceptance criteria. Keep the dated examples. Verify the actual input set and the libraries loaded by the game. |
| Add | High · 151, 160, 174 | Give an installer exit of 4 precedence over the PASS matrix. Require a matching health record for every expected drive. Retest the conflicting summary and duplicate-drive fixtures. |
| Modify | High · 36, 104, 136 | Hold dependent actions when the recovery copy or management route cannot be confirmed. Simulate a failed lookup and require a safe stop with the original session intact. |
| Remove | High · 136, 208 | Suppress unscoped installer retry suggestions. Model a single-file failure and require a non-executable warning until the operator verifies the target and recovery path. |

### Source checks for this edition

- **Historical package table, pages 13–16 and 64–65.** The original 55 records cover 53 archives. All 53 detached signatures verified against the reviewed keyrings. The 45 printed SHA-256 values matched. The eight other packages were identified by version and signed contents. No historical digest was inferred for them. The original four rolling database snapshots remain historical evidence.
- **Kernel configurations, page 95.** All nine original images were examined. Eight 7.4 images matched 18 of 18 selected options. LTS 6.18.69-1 lacks `CONFIG_SCHED_CACHE`. The seven available matching header sets also agreed on 69,775 assignments. The [separate eight-package comparison](#signed-kernel-packages--page-95) below uses a different selection.
- **Display driver dependencies, pages 63–65.** The dated generic 32-bit `3:26.3.1-1` RADV archive was recovered and verified. It requires `libdisplay-info.so.3`. In the later ten-package sample, all required `.so.4`, including generic 32-bit `3:26.3.3-1`. Confirm both user-space architectures and the libraries loaded by the game. Never symlink one ABI to the other.
- **System settings, pages 89–95 and 125–127.** The signed `1:1.5.0-1` settings package changes the vendor SysRq value from 1 to 176 and the transparent huge page defrag setting from `defer+madvise` to `madvise`. Compare the package, local overrides and live settings separately. Do not reapply a vendor setting over a managed file.
- **Firmware, pages 44, 96–99 and 175–178.** Twenty-four extracted file comparisons across 12 signed firmware packages matched the selected upstream files. Check the firmware loaded on the target. Review the Ryzen AI Max 300 entries in [AMD-SB-7073](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7073.html) and [AMD-SB-7072](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7072.html). AMD-SB-7073 lists StrixHalo `PI-FP11_1.0.0.2d` and also requires an operating system update. AMD-SB-7072 lists `PI-FP11_1.0.0.2e` or the EDK II patch. Ask Beelink which fixes the exact board build includes.
- **Gaming, pages 39–85.** The review covered 3,661 extracted lines, including headings. It checked 22 published frame rates and six power-profile ratios against the cited test. Synthetic traces were checked separately. The original benchmark captures for this workstation were unavailable.
- **Type specimens, page 206.** All six publisher PDFs were available, including the 369-page Red Hat manual of 4,548,941 bytes with SHA-256 `e886ea58e8bad6407585d0e8c46fd4129255f89027d0d6f7300f26e4a16d927b`. The comparison used 1,382 lowercase x samples at 1,728 dpi and 12 caption locations. Red Hat Figure 2.1 and Table 6.1 appear on PDF pages 23 and 76.

[RHEL 9.0](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/pdf/monitoring_and_managing_system_status_and_performance/red_hat_enterprise_linux-9-monitoring_and_managing_system_status_and_performance-en-us.pdf) · [SLES 15 SP7](https://documentation.suse.com/sles/15-SP7/pdf/book-tuning_en.pdf) · [Lenovo Press LP2210](https://lenovopress.lenovo.com/lp2210.pdf) · [CUDA 13.5](https://docs.nvidia.com/cuda/pdf/CUDA_C_Best_Practices_Guide.pdf) · [FreeBSD Handbook](https://download.freebsd.org/doc/en/books/handbook/handbook_en.pdf) · [PostgreSQL 18.7](https://www.postgresql.org/files/documentation/pdf/18/postgresql-18-US.pdf)

### Signed kernel packages · page 95

The 30 December comparison was repeated on 31 December 2026. Nine image and header pairs gave eight distinct sets. The v3 and v4 EAC archives matched byte for byte. Each embedded configuration agreed with its corresponding header. Five standard or EAC sets matched 18 of 18 settings. Three LTS sets lacked `CONFIG_SCHED_CACHE`. Keep these results separate from the nine original images at the top of page 95.

Each download matched the repository SHA-256. GnuPG verified all eight detached signatures against key `882DCFE48E2051D48E2562ABF3B607488DB35A47` from the [CachyOS keyring](https://cdn77.cachyos.org/repo/x86_64/cachyos/cachyos-keyring-20240331-1-any.pkg.tar.zst). The keyring came from the same mirror. This check assumes that keyring is authentic. The links identify the packages tested and can expire as the repository rolls forward. The configuration digest covers the decompressed configuration embedded in the packaged kernel.

| Tier and package | Release | Config bytes | SHA-256 prefix | Matches |
| --- | --- | ---: | --- | ---: |
| [v3 standard](https://cdn77.cachyos.org/repo/x86_64_v3/cachyos-v3/linux-cachyos-7.4.0-6-x86_64_v3.pkg.tar.zst) | 7.4.0-6 | 300,371 | `506c7a79f4d4932e` | 18/18 |
| [v4 standard](https://cdn77.cachyos.org/repo/x86_64_v4/cachyos-v4/linux-cachyos-7.4.0-6-x86_64_v4.pkg.tar.zst) | 7.4.0-6 | 300,371 | `d205b454260ecfb1` | 18/18 |
| [znver4 standard](https://cdn77.cachyos.org/repo/x86_64_v4/cachyos-znver4/linux-cachyos-7.4.0-6-x86_64_v4.pkg.tar.zst) | 7.4.0-6 | 300,347 | `1ea9a2195e3d995a` | 18/18 |
| [v3 and v4 EAC](https://cdn77.cachyos.org/repo/x86_64_v4/cachyos-v4/linux-cachyos-eac-7.4.0-5-x86_64.pkg.tar.zst) | 7.4.0-5 | 300,195 | `8008d98ccfaf4d77` | 18/18 |
| [znver4 EAC](https://cdn77.cachyos.org/repo/x86_64_v4/cachyos-znver4/linux-cachyos-eac-7.4.0-6-x86_64.pkg.tar.zst) | 7.4.0-6 | 300,171 | `c0dea096beae38d6` | 18/18 |
| [v3 LTS](https://cdn77.cachyos.org/repo/x86_64_v3/cachyos-v3/linux-cachyos-lts-6.18.68-1-x86_64_v3.pkg.tar.zst) | 6.18.68-1 | 290,046 | `70ed02e9cd636561` | 17/18 |
| [v4 LTS](https://cdn77.cachyos.org/repo/x86_64_v4/cachyos-v4/linux-cachyos-lts-6.18.68-1-x86_64_v4.pkg.tar.zst) | 6.18.68-1 | 290,046 | `3df3fc43a2f33825` | 17/18 |
| [znver4 LTS](https://cdn77.cachyos.org/repo/x86_64_v4/cachyos-znver4/linux-cachyos-lts-6.18.69-1-x86_64_v4.pkg.tar.zst) | 6.18.69-1 | 290,022 | `82a426ad5208a9c3` | 17/18 |

<details>
<summary>Full SHA-256 values for the eight packages and their embedded configurations</summary>

**v3 standard · 7.4.0-6**

- Package `21505d9ba834f4e3d5f301662a4c1656f59e70f0466adb72202ebaae21267fc7`
- Configuration `506c7a79f4d4932e7c403f983ea9fb6114cd9953be8f94e653634596ee3ae7ae`

**v4 standard · 7.4.0-6**

- Package `55f29b81b8bcc55cbb6bded8c43c6b79b4a5166ba131fea71a004ac89e0c19f5`
- Configuration `d205b454260ecfb1a24fd996e7e777feea9181216c95f1970384f9bd26a2ff9d`

**znver4 standard · 7.4.0-6**

- Package `5c55efcd679e0ee4e032e949890d8ddcb7bf7320fde36145332065c3bf44e41d`
- Configuration `1ea9a2195e3d995a6d4452dc946c2f721280e525cbf4854179430c1317305670`

**v3 and v4 EAC · 7.4.0-5**

- Package `e9d7772dfdfeca6e765402218b5d0ad529c3c5a96a735e87b81253a0295605d7`
- Configuration `8008d98ccfaf4d77157544af432bf0dcbc9fb285c962c3b1414cdd790901e3af`

**znver4 EAC · 7.4.0-6**

- Package `b40022b4f7415a2248e98c5e7fdf091af5b8a846d44c277c3a6d2d4dea0b894b`
- Configuration `c0dea096beae38d6602630664fcc68b33386a1a0ae205485a340cbfa1c94abeb`

**v3 LTS · 6.18.68-1**

- Package `e6576cd9f5f9abd68829008ee8f2ba332f47e15e46e8de7ce31160513cbed59a`
- Configuration `70ed02e9cd6365617080764b6d376b5051de0f186dd12de6939ec8ca1cbd743a`

**v4 LTS · 6.18.68-1**

- Package `b23bff873e46bfea9a0765dcf53e7762e3456139902e1ef16416ff7c19cf1250`
- Configuration `3df3fc43a2f3382545b2ee9e2fcf14832e791ff88be5ec900da88b39edc8cfbe`

**znver4 LTS · 6.18.69-1**

- Package `2b7e23b29eb465e35d0f3b345e9ac9339254c5445d5ede365f032ded0cfa2cd1`
- Configuration `82a426ad5208a9c3da9375f01ac892a69f5994762874be84aa5fdd0235449ad1`

Keyring package SHA-256 `a0df7a06ddd0f315b46ca9353886f786922083d0a4a4502e440473005a20d6a4`

</details>

To identify the running kernel, use `uname -r` and compare its release with the intended boot entry. A packaged setting alone cannot show which image booted or which modules loaded.

### Historical comparisons

Page 12 identifies the previous interior by its full SHA-256, `a5a6f89c54393c86842ed30f53533ec384d57bf051ce79d31c8df39cd6ac16af`. That digest is solely for source comparison. Use the [current verification command](#verify-the-pdfs) for the files here.

The dated tests in the [changelog](./CHANGELOG.md) describe the software and evidence available at the time. The reported host results, earlier script trials and the current isolated tests have different denominators.

<details>
<summary>Earlier platform work and software comparisons</summary>

Four public snapshots document the progression from the first available hardcover to the platform guide. Historical page counts compare extracted text after excluding whitespace and running stamps. The last comparison uses MuPDF order because Poppler rearranged labels on page 45.

| Commit | Changed pages | Evidence |
| --- | ---: | --- |
| [`8f9f1560`](https://github.com/ryanmusante/cachyos-tuning-audit/commit/8f9f1560bf843a7a969500c193696d009d0bebb2) | — | Earliest available hardcover reissue, with 262 bookmarks |
| [`770c70b4`](https://github.com/ryanmusante/cachyos-tuning-audit/commit/770c70b485e6006b0c08a827d33f7adf0eb480c2) | 0 | README update with both PDFs unchanged |
| [`b324e679`](https://github.com/ryanmusante/cachyos-tuning-audit/commit/b324e679a8967ad72dec257575be3e51ab9834a9) | 58 | Intermediate platform integration |
| [`296cb062`](https://github.com/ryanmusante/cachyos-tuning-audit/commit/296cb06223ab11461ebada6a6eaaf7a7f9942da1) | 25 | Platform guide with 271 bookmarks |

The oldest installer source in that comparison was [3.5.0](https://github.com/ryanmusante/ry-install/commit/03e46cccbe00f5098edf610633fa5a82dbfa3d22). Its changelog mentions 3.0.0. The installer produced 17 files at [7.70.0](https://github.com/ryanmusante/ry-install/commit/44dbdc2ae0b9aef163ccfb5bf47b7b6a39f11e56) and 18 again by 7.73.0. The tools split in [7.177.0](https://github.com/ryanmusante/ry-install/commit/32530928c61cae0dd0b1c6440b07f5690d663450) before [ry-verify moved to a separate repository](https://github.com/ryanmusante/ry-verify/commit/90caa587a3b7d4a40b820d6fbfb97d46450bf3b8) at 7.190.0. A [source comparison](https://github.com/ryanmusante/ry-install/compare/bbaa218710ee20e1a04471ebc7dbc691d0a5c4b6...5c14c52da61f9c9e08b3d6ea0bfaaea322b5cf91) dates the blacklist header change on page 29 to 7.251.0.

The earlier review recorded 74 script snapshots at 72 commits under 58 version labels. Its default and missing-UUID trials gave 444 observations across three Fish versions. Between 7.219.0 and 7.302.0, 17 files totaling 5,599 B became 18 totaling 6,229 B. Twelve files stayed identical, five changed and one was added. The reported patch reversals, earlier proofs and capture replays remain historical results. The present tests use the source tables above.

</details>

### Public project review

The 31 December 2026 UTC check covered all 26 public repositories returned for [ryanmusante](https://github.com/ryanmusante?tab=repositories). Each link below opens the exact tree. The counts show files read against all file objects in that tree. Of 305 entries, 251 were file objects. The review indexed 207 files, including 19 PDFs with 854 pages, and catalogued 44 other objects. It checked the default branches, document identities and 120,106 extracted lines for relevant changes. This scope excludes private projects, unrelated assets and live operation of those systems.

**Where earlier guidance differs**

- The [profile](https://github.com/ryanmusante/ryanmusante/blob/ccfa98701ab8dd608d3294f9bd5c863e9e8d5dc0/README.md#L60) and [website](https://github.com/ryanmusante/ryanmusante.github.io/blob/afefd0bda6eaa313a8ba70745fea822c245c076c/README.md#L58-L60) still describe an earlier book with the 7.312.0 pair, analyzer 7.42.0 and BIOS guide 1.13.0. Preserve those links for historical use. Match the three commits on page 12 before comparing a new run. Of 358 project links in the reviewed Markdown, 284 pointed to current targets, 73 used earlier references and one used a previous repository name.
- The [controller guide](https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/README.md#L593-L602) cites an older pair. The same three IDs appear at [I667](https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/ry-install.fish#L667) and [V471](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L471). Compare the actual game environment before changing any override. The [keyboard rules](https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/README.md#L108-L130) govern access to different device nodes.
- The [streaming trial](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/README.md#L11-L21) requests 2560 × 1440 at 60 fps with a 40 Mbit/s cap. Verify the decoded stream. A TV mode or saved request cannot establish delivered frame rate. The [troubleshooting row](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/README.md#L79) includes TCP 27037. [Valve’s Remote Play list](https://help.steampowered.com/en/faqs/view/2EA8-4D75-DA21-31EB) specifies UDP 27031–27036 and TCP 27036. Inspect effective host and forwarding policy before any change.
- The [router report](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#L102) discusses waiting for 7.4 after a [multi-link Wi-Fi stall](https://discuss.cachyos.org/t/mt7925-wifi-7-mlo-breaks-connectivity-on-7-1-x-mt76-regression/31972). The [7.3.6 changelog](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.6) already records backport `3eea7a990506` of [the MT7925 link-add fix](https://github.com/torvalds/linux/commit/dd3f17ef69ed6d0085cd94a15b9dec227b4ebfb1). Confirm the distribution build, firmware and affected path. A single patch cannot settle every disconnect.

<details>
<summary>All 26 public projects and their relevance to this book</summary>

| Project at the reviewed commit | Commit | Read / files | Application |
| --- | --- | ---: | --- |
| [ry-install](https://github.com/ryanmusante/ry-install/tree/acadbc40ec3d939348342c45335f5e2348079c91) | `acadbc40` | 5/5 | Before reboot. Files, hooks and recovery on pages 123–140. |
| [ry-verify](https://github.com/ryanmusante/ry-verify/tree/b0182fec8079ea48c673cbf899b2df82d0ca8b38) | `b0182fec` | 5/5 | After reboot. Static and runtime evidence on pages 141–148. |
| [gtr9-postboot-log-analysis](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc) | `4614cd0b` | 6/6 | Report selection, confidence, hidden attachments and exit handling on pages 149–162 and 188. |
| [gtr9-pro-bios-reference](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/d642e574ad9566a2d6db4fa83c08df953d00d92c) | `d642e574` | 4/4 | Use the board branch and the 100-page guide on pages 175–178. |
| [cachyos-gtr9-iso](https://github.com/ryanmusante/cachyos-gtr9-iso/tree/eec5804cbc15d136fc105981e168574e12a04e92) | `eec5804c` | 8/8 | Recovery media. Keep the 7.312.0 pair for the payload on page 180. |
| [CachyOS-Live-ISO](https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df) | `8881bd4b` | 78/118 | Upstream ISO fork. Separate its base tree from the GTR9 payload. |
| [cachyos-kvm-configuration](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/7ddbe8337e4c558c00c2282390a55ffe041d91a4) | `7ddbe833` | 5/5 | Guest restore. Check the offline pair before enabling a proxy on pages 183–185. |
| [ry-dashboard](https://github.com/ryanmusante/ry-dashboard/tree/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b) | `7a587f9b` | 4/4 | Sampling and missing values on pages 186–187. |
| [cachyos-tuning-audit](https://github.com/ryanmusante/cachyos-tuning-audit/tree/a0bdd58549a5727332a4370c6c13bd5e553d892a) | `a0bdd585` | 5/5 | Earlier public book snapshot. Use the checksums in this README for this copy. |
| [ryanmusante](https://github.com/ryanmusante/ryanmusante/tree/ccfa98701ab8dd608d3294f9bd5c863e9e8d5dc0) | `ccfa9870` | 2/3 | Profile links still lead to an earlier book and software pair. |
| [ryanmusante.github.io](https://github.com/ryanmusante/ryanmusante.github.io/tree/afefd0bda6eaa313a8ba70745fea822c245c076c) | `afefd0bd` | 8/10 | Website reading list has the same historical link. |
| [joystick-ignore-check](https://github.com/ryanmusante/joystick-ignore-check/tree/513b781671f6a42b1b82a4edb9d0b75c14d43774) | `513b7816` | 5/5 | Compare the three SDL IDs against the process environment on page 119. |
| [keychron-udev](https://github.com/ryanmusante/keychron-udev/tree/914237086b28cd3379ac16b6f0fcfeec0bc304f9) | `91423708` | 4/4 | Separate USB and HID access rules from controller filtering. |
| [pc-to-tv-game-streaming-1440p](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/tree/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4) | `a6a96ef1` | 4/4 | Measure the delivered stream and the host separately on pages 69 and 104. |
| [rt-be92u-ssh-audit](https://github.com/ryanmusante/rt-be92u-ssh-audit/tree/ab20794662c1c7d3428ef79d959a4224afcaeb88) | `ab207946` | 4/4 | Router-side observations. Host services and firewall policy need separate checks. |
| [rt-be92u-wifi-expansion-report](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/tree/94e3bc50a7e3277210ec2558f855e7f279eb2f09) | `94e3bc50` | 4/4 | Wi-Fi topology. Check the driver build before interpreting an MLO report. |
| [retroarch-appletv4k](https://github.com/ryanmusante/retroarch-appletv4k/tree/df0be8643c7271ca8b3837eb3b50da851c4fff60) | `df0be864` | 5/5 | Client setup and recovery. Keep client timing apart from Linux render times. |
| [retroarch-configs](https://github.com/ryanmusante/retroarch-configs/tree/da2c7f7f6a1d05c4d6b61d21c9770586457046ad) | `da2c7f7f` | 18/19 | Core profiles. Per-core overrides can differ from the global client settings. |
| [vox-populi-linux-guide](https://github.com/ryanmusante/vox-populi-linux-guide/tree/860dbb6c4640094beb96a0c09a3ad3802720590c) | `860dbb6c` | 4/4 | Title-specific mod and compatibility steps. Keep them local to that game. |
| [zero-hour-reforged-linux-guide](https://github.com/ryanmusante/zero-hour-reforged-linux-guide/tree/53afa5c4caeb7242db51e67f773543f0a70e6a1e) | `53afa5c4` | 5/5 | Game-specific setup. Preserve a working prefix and loader path before a trial. |
| [ry-crostini](https://github.com/ryanmusante/ry-crostini/tree/8d1c632441f5265a05e7b3b21d98101cd3951be4) | `8d1c6324` | 4/4 | ChromeOS container tooling. A separate operating environment. |
| [kenwood-ddx57-firmware-update-guide](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/tree/0cdff5efbb00c073e7749535b32f7df7b11e2c1e) | `0cdff5ef` | 4/4 | Vehicle receiver firmware. Its update procedure does not apply to this board. |
| [mechanical-keyboards-and-accessories](https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/57f53738242d456a9b50aca621fbf7db4d071799) | `57f53738` | 4/4 | Accessory inventory. A product listing cannot establish the connected USB ID. |
| [pbtfans-blush-buying-guide](https://github.com/ryanmusante/pbtfans-blush-buying-guide/tree/0c01394882d274a4855b70fd2567f83b91b4b6af) | `0c013948` | 4/4 | Keycap selection. No input latency or device binding evidence. |
| [print-plan-and-collectors-guide](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/44745297dbb185f6bedc4222e86c47f544a0b2ec) | `44745297` | 4/4 | A separate print job. Keep its order specifications out of this book. |
| [reading-collecting-horror-rome-comics](https://github.com/ryanmusante/reading-collecting-horror-rome-comics/tree/9f9fd1483b9815048b7a1e53af1f4234be6ae267) | `9f9fd148` | 4/4 | Collection guide. No platform or order settings transferred. |

</details>

## Print setup

**Digital preflight passed. Production approval remains open.** The dimensional reference is Mixam’s seven-page US Letter hardcover template for this 208-page order. The recorded quote of 28 December 2026 was for ten copies. Select **Professional Photo Quality Books** and **Adhesive Casebound** binding. The [US product table][quote] lists 20–700 pages for this paper and binding. Confirm the stock, spine and finishing options on the actual order before submitting files. No artwork was uploaded.

| Setting | Template and supplied artwork |
| --- | --- |
| Book block | Left-bound US Letter, 8.5 × 11 in portrait. Print 208 pages in color on both sides of 104 leaves of 80 lb Satin Text. |
| [Interior][interior] | 19,668,421 bytes. Supply 208 single pages in reading order. Page 1 goes on the right, page 208 on the left. |
| Interior bleed | 0.125 in per side. The file is 8.75 × 11.25 in. The template displays 0.13 in after rounding. Its body pages measure 630 × 810 pt. |
| Interior clear space | The template asks for 0.50 in at the binding edge and 0.25 in elsewhere. Artwork clears trim by at least 60 pt (0.83 in) and 36 pt (0.50 in) respectively. |
| Case | Full-color printed case, matte lamination, unprinted stock white endpapers and no dust jacket. |
| [Hardcover][hardcover] | 5,307,986 bytes. One continuous spread, back on the left and front on the right. Use the outer spread on template page 6 to check alignment. |
| Spine and hinges | The span before wrapping is 8.50 + 0.20 + 0.62 + 0.20 + 8.50 = 18.02 in. Each 0.20 in hinge sits outside the 0.62 in spine. |
| Wrap and clear space | A 0.80 in wrap on all four outer edges brings the file to 19.62 × 12.60 in. Panel text clears the 0.60 in spine-side and 0.25 in outer quiet areas. |
| Type and images | Atkinson Hyperlegible Next main text at 10 pt, Atkinson Hyperlegible Mono for code and Source Serif 4 headings. The smallest interior labels are 7 pt. All eight picture placements measure 300 ppi on both axes. |

### Template measurements

The [hardcover instructions][setup], [file setup](https://mixam.com/support/filesetup), [bleed guide](https://mixam.com/support/bleed) and [upload checklist][upload] were checked on 31 December 2026. At 100% scale, 72 pt equal one inch. The back panel sits on the left of the outside spread. Because each 8.70 in side already includes a hinge, the 0.20 in hinge is counted once on each side.

| Template pages | Required geometry | Measured in the supplied PDFs |
| --- | --- | --- |
| 1 and 2 · Front and back | Each panel 612 × 792 pt. Keep 43.2 pt clear from each spine edge, including the hinge, and 18 pt elsewhere. | PASS · 76.10 pt at the front binding side, 78.40 pt at the back and at least 61.00 pt at the other edges, rounded to 0.01 pt. |
| 3 · Spine | 44.64 × 792 pt before wrap. Text runs top to bottom. | PASS · Left and right clearances of 13.053 and 13.136 pt. The smaller clearance remains 7.293 pt after 0.08 in lateral movement. |
| 4 and 5 · Left and right pages | Each sheet 630 × 810 pt. Trim 612 × 792 pt inset 9 pt. Quiet area 36 pt at the binding and 18 pt elsewhere. | PASS · All 104 even and 104 odd pages. Box deviation 0.000 pt. Minimum content clearance 60 and 36 pt from trim. Bleed remains white. |
| 6 · Full spread | 1,297.44 × 792 pt before wrap and 1,412.64 × 907.20 pt after wrap. | PASS · Trim inset 57.6 pt on each side. Box deviation 0.000 pt. Both 14.4 pt hinges flank the spine. Continuous artwork crosses the folds. |
| 7 · Preparation | Follow the job and bleed links. Omit construction artwork, printer marks and template pages. | PASS · No guides, imposition or extra sheets. Page 205 retains the 1 in and 50 mm scales. |

The comparison measured 33 reference regions and checked all 209 surfaces. Maximum template vector difference was below 0.0001 pt. The page overlays differed by less than 0.000001 pt in guide position. The test resolution was 0.001 pt for vectors and one pixel for raster inspection, or 0.50 pt at 144 dpi and 0.24 pt at 300 dpi. One source pixel at 300 ppi covers 0.24 pt.

The [binding movement guidance](https://mixam.com/support/filesetup) allows ±0.08 in horizontally and ±0.125 in vertically. Combining both shifts leaves at least 55.46 pt of vertical spine clearance. The job check allowed for up to 0.25 in of board overhang, a 0.10 in board edge and about 0.25 in of visible inside wrap within the existing geometry. Mixam’s generic setup describes 0.125–0.20 in of overlap. Recheck actual folds and visible wrap on a bound copy. The QR symbol decoded to [the author’s site](https://ryanmusante.com/) in all 16 raster trials.

### PDF/X-4 verification

Both files use [ISO 15930-7:2010](https://www.iso.org/standard/55843.html) complete exchange, PDF 1.6 with an embedded output profile. The checks used the explicit PDF/X-4 profiles. Each file was tested at its published SHA-256 and again after extraction.

| Digital check for these PDF hashes | Interior | Hardcover |
| --- | --- | --- |
| Page inventory | PASS · 208 pages and 274 bookmarks | PASS · one outside spread |
| Template geometry, clearance and picture resolution | PASS · 104 left and 104 right | PASS · wrap, hinges, panels and spine |
| proof-pdf 0.7.0, explicit PDF/X-4 | PASS · 149 checks, no warnings or errors | PASS · 149 checks, no warnings or errors |
| PDF Oxide 0.3.82, explicit PDF/X-4 | PASS · no warnings or errors | PASS · no warnings or errors |
| Printer-side conversion and physical proof | UNVERIFIED | UNVERIFIED |

The independent checks covered the page tree, cross-references, streams, identifier pairs, matching Info and XMP, trapping, fonts, glyph maps, boxes, color spaces, separation behavior and soft masks. The interior has eight embedded font programs and the case six. Neutral interior text uses black ink. Colored and reversed text were checked separately. No encryption, executable actions, attachments, form fields, external print resources or extra plates were found. The embedded GRACoL2006_Coated1v2 CMYK profile is 2,747,956 bytes in each file.

The illustrations were resampled from the originals to the [300 dpi print recommendation](https://mixam.com/support/resolution). This reduces source detail. The new CMYK samples and the shared image’s mask use lossless Flate compression. No JPEG or JPEG 2000 generation was added. Type, diagrams and vector marks remain native.

**Ink coverage.** The project ceiling is 240%. [Mixam’s guidance](https://mixam.com/support/ink) recommends 150–250% for the darkest colors. The maximum vector sum was 240% in both files. The highest decoded image samples were 238.82% inside and 238.43% on the case. With the embedded profile preserved, Ghostscript reached 240.00% at both 144 and 300 dpi. MuPDF reached 239.22% and 238.82% respectively. Neither renderer found any pixel above 240% on the 209 surfaces.

**Conversion risk.** A different conversion can exceed that limit. The earlier preview reached 293.73% inside and 294.12% on the case. With the final samples, a relative colorimetric conversion to Artifex SWOP with black point compensation reached 293.73% on the opening illustration and 294.51% on the case’s second image at 144 dpi. At 300 dpi, the shared illustration reached 295.29% in both files. LittleCMS reproduced the converted channel values. Ask Mixam to confirm its profile, conversion settings and final separations at or below 240% for this job. The measurements of alternative previews cannot predict its production conversion.

**Export settings.** Mixam’s upload checklist recommends PDF/X-4. Its optional [Adobe preset](https://d1e8vjamx1ssze.cloudfront.net/joboptions/mixam-single-pages-color.joboptions) specifies PDF/X-1a:2001 and disables live transparency. Keep these PDFs intact. Repeat preflight on any file that undergoes conversion.

<details>
<summary>Validator coverage, negative controls and report digests</summary>

The proof-pdf 0.7.0 command used `--pdfx x4` and returned 149 passing checks for each file with no skipped or exempt checks reported. PDF Oxide 0.3.82 used `validate_pdf_x("4")` and reported a valid result, zero errors and zero warnings. Its result does not enumerate skipped rules. Neither result alone establishes exhaustive coverage of the standard.

Seven single-fault copies of each PDF tested missing intent, missing profile, an unembedded font, invalid boxes, missing trapping metadata, a mismatched XMP identifier and a conflicting title. In each set, proof-pdf missed the absent trapping key and PDF Oxide missed the title conflict. The independent object checks detected all 14 faults. None of the test copies is distributed.

| Record | SHA-256 |
| --- | --- |
| Embedded ICC profile | `7f822b354f3f4081e3b1dadd381c9f16d583257d1574e583be7d0e3433a6b45b` |
| Interior · proof-pdf | `0a1604860f5f878faf7be9e18cb05ac08a0cd410bf18048a70cc77421a14f48c` |
| Hardcover · proof-pdf | `03bb97cf970aa7c408d9c85aecee0dcf60c91815e03d36154b78df21538d7df7` |
| PDF Oxide · identical result for both | `198c9bd39014e6836b29566cbe2a03cc3be569a5804788661615b5bdbdbfe8b2` |

Report digests use sorted JSON. The proof-pdf records use the published filename in place of local paths. PDF Oxide returned the same short result for both files. File identity is checked separately with the [PDF checksums](#verify-the-pdfs).

</details>

### Before approving a print run

1. Select the final specifications and download the template below the [Instant Quote Calculator][quote]. Follow the [download instructions][upload]. If the spine, binding or trim differs, stop and adjust the artwork. Keep the template out of the print files.
2. Supply the interior and the [outside cover spread][setup] separately at 100% scale. Check that the cover spans both boards and the spine. Avoid adding a second bleed, printer marks or blank pages.
3. Review all 208 pages and the cover in the [downloaded Mixam proof][proof] with Overprint Preview enabled. Inspect spine centering, hinge alignment, the back panel, QR code, page order and any upload warnings.
4. For a bound sample, measure the 1 in and 50 mm scales on page 205. Read the type samples on page 206 at actual size. Inspect diagrams, pale rules, shadow detail and small reversed text under normal reading light.
5. Keep the [license and notices](./LICENSE) with each copy. Supply them separately to preserve the 208-page count.

## Selected technical sources

The book’s page ranges lead to the corresponding procedures and qualifications. The [software commits](#pinned-sources) control the line references. Dated packages and earlier documentation retain their own versions. Links were reviewed on 31 December 2026. A mirror can replace or retire a package.

<details>
<summary>Manuals and source code by page</summary>

| Pages | What to check | Primary references |
| --- | --- | --- |
| 1–10, 19, 44, 52–53 | Processor specifications, board power modes and panel timing | [AMD Ryzen AI Max+ 395](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) · [Beelink power profiles](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9-pro-TFn) · [BenQ PD3420Q](https://www.benq.com/en-us/monitor/creative-pro/pd3420q/spec.html) |
| 13–18, 63–65 | Kernel release dates and package changes | [Kernel archives](https://www.kernel.org/) · [Arch mkinitcpio](https://archlinux.org/packages/core/any/mkinitcpio/) · [Arch compiler library transition](https://archlinux.org/news/gcc-libs-to-be-replaced-by-libgcc-libstdc-etc-by-next-gcc-release/) |
| 27–38, 86–87 | Boot selection, generated options, entry replacement and the `--` separator | [CachyOS boot guide](https://wiki.cachyos.org/configuration/boot_manager_configuration/) · [Manager 26-1 source](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/a4b99d76fd7de191c4fff078cec393512a6f2775/systemd-boot-manager/sdboot-manage) · [bootctl](https://www.freedesktop.org/software/systemd/man/latest/bootctl.html) · [Linux parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html) |
| 27, 48–49, 52 | Graphics pipe selection and IOMMU state | [Mainline fix](https://github.com/torvalds/linux/commit/8125240b6d69c975c3112c56f1c4704215c4f19b) · [Stable backport](https://github.com/gregkh/linux/commit/5c211b91c85c4e1defc4034ac01152bed0a4045d) · [Linux 7.4 AMD IOMMU](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/amd/iommu.c) |
| 41–55, 59–66 | RADV, per-game overrides and compatibility layers | [Mesa options](https://docs.mesa3d.org/envvars.html) · [Mesa 26.3.3 fixes](https://docs.mesa3d.org/relnotes/26.3.3.html) · [Proton-CachyOS launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton) · [DXVK 3.2.1](https://github.com/doitsujin/dxvk/blob/v3.2.1/dxvk.conf) · [vkd3d-proton 3.2](https://github.com/HansKristian-Work/vkd3d-proton/blob/v3.2/README.md) |
| 44, 53, 74, 203 | Graphics memory thresholds and upscaling measurements | [TTM defaults](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/ttm/ttm_device.c#L91-L100) · [TTM reclaim](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/ttm/ttm_tt.c#L388-L397) · [AMD timings](https://gpuopen.com/amd-fsr-upscaling/) |
| 46–47, 56–58, 70–85, 187 | Logging hotkeys, elapsed timestamps, CSV layout and paired experiments | [0.8.5-rc2 CSV writer](https://github.com/flightlessmango/MangoHud/blob/v0.8.5-rc2/src/logging.cpp#L178-L221) · [CSV data types](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.h#L16-L32) · [MangoHud defaults](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay_params.cpp) · [CSV writer](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp) · [NIST blocking designs](https://www.itl.nist.gov/div898/handbook/pri/section3/pri332.htm) |
| 67–69 | Pressure stalls, audio quantum and network timing | [Linux PSI](https://docs.kernel.org/accounting/psi.html) · [PipeWire pw-top](https://pipewire.pages.freedesktop.org/pipewire/page_man_pw-top_1.html) · [RFC 2681](https://www.rfc-editor.org/rfc/rfc2681.html) · [RFC 3393](https://www.rfc-editor.org/rfc/rfc3393.html) |
| 86–89, 105–111 | Boot manager history, filesystem checks and NVMe power policy | [CachyOS manager history](https://github.com/CachyOS/CachyOS-PKGBUILDS/commits/master/systemd-boot-manager/sdboot-manage) · [systemd 263 fsck](https://github.com/systemd/systemd/blob/v263/src/fsck/fsck.c) · [Linux 7.4 NVMe](https://github.com/torvalds/linux/blob/v7.4/drivers/nvme/host/core.c) |
| 89–95, 112–116, 125–127 | CPU frequency policy, memory tuning and vendor storage rules | [AMD P-State](https://github.com/torvalds/linux/blob/v7.4/Documentation/admin-guide/pm/amd-pstate.rst) · [CachyOS 1.4.9 sysctls](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/sysctl.d/70-cachyos-settings.conf) · [1.5.0 sysctls](https://github.com/CachyOS/CachyOS-Settings/blob/1.5.0/usr/lib/sysctl.d/70-cachyos-settings.conf) · [1.5.0 device rules](https://github.com/CachyOS/CachyOS-Settings/tree/1.5.0/usr/lib/udev/rules.d) · [THP](https://github.com/CachyOS/CachyOS-Settings/blob/1.5.0/usr/lib/tmpfiles.d/thp.conf) · [Mount limits](https://github.com/CachyOS/CachyOS-Settings/blob/1.5.0/usr/lib/systemd/system.conf.d/20-mount-ratelimit.conf) |
| 90, 96–99 | AMD GPU scheduler, CPU microcode, Ethernet and MT7925 firmware comparisons | [Linux MES driver](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c) · [WHENCE 20261124](https://gitlab.com/kernel-firmware/linux-firmware/-/raw/20261124/WHENCE) · [WHENCE 20261224](https://gitlab.com/kernel-firmware/linux-firmware/-/raw/20261224/WHENCE) |
| 100–104, 117–118 | Device isolation, NPU driver support and firewall rules | [Linux IOMMU](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/iommu.c) · [AMD XDNA driver](https://github.com/torvalds/linux/blob/v7.4/drivers/accel/amdxdna/amdxdna_pci_drv.c) · [nftables](https://netfilter.org/projects/nftables/manpage.html) |
| 118–133 | Fish syntax and the 18 managed system and user files | [User manager environment](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html#show-environment) · [Fish 4.10 syntax](https://fishshell.com/docs/4.10/language.html) · [Installer destinations](https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/ry-install.fish#L629-L639) · [Verifier destinations](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L432-L442) |
| 134–148 | Pending changes, boot recovery hints and runtime checks | [Pending changes](https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/ry-install.fish#L3860-L3894) · [Boot checks](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L1511-L1759) · [Runtime checks](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L3244-L3274) |
| 23, 149–162, 188 | Analyzer input and comparison logic. The archived replay used 7.42.0 | [Log reader](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/build_report.py#L525-L553) · [Boot token comparison](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/build_report.py#L2557-L2576) · [Input requirements](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/README.md) · [Comparison logic](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/build_report.py#L8455-L8596) |
| 163–172, 195–196 | Fish syntax checks, generator output and checksum verification | [Fish 4.10 options](https://fishshell.com/docs/4.10/cmds/fish.html) · [Fish 4.0 language](https://fishshell.com/docs/4.0/language.html) · [sha256sum](https://manpages.debian.org/trixie/coreutils/sha256sum.1.en.html) |
| 173–178, 197–198, 203 | CPU power policy, board specifications and saved boot entries | [AMD P-State](https://docs.kernel.org/admin-guide/pm/amd-pstate.html) · [Beelink GTR9 Pro](https://www.bee-link.com/products/beelink-gtr9-pro-amd-ryzen-ai-max-395) · [loader.conf](https://www.freedesktop.org/software/systemd/man/latest/loader.conf.html) |
| 175–178, 203 | Firmware identity, errata and update paths | [Board history 1.14.6](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#L273-L315) · [Archived catalog 1.11.1, HTML source](https://raw.githubusercontent.com/ryanmusante/gtr9-pro-bios-reference/427d10061d1fd48dfbab573d04f07697d919a900/GTR9Pro_Audit.html) · [lspci](https://man7.org/linux/man-pages/man8/lspci.8.html) · [Beelink branch notes](https://www.bee-link.com/blogs/all/bios-update-summary-for-q1-2026) · [AMD-SB-7055](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7055.html) · [AMD-SB-7073](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7073.html) |
| 179–182, 199 | Live ISO boot test, read-only disk inspection and chroot recovery | [Payload manifest](https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/setup.fish) · [ISO digest format](https://github.com/CachyOS/CachyOS-Live-ISO/blob/8881bd4bea1f00efdfc27152e2ad44307de808df/util.sh#L81-L85) · [QEMU options](https://www.qemu.org/docs/master/system/invocation.html) · [ext4 journal replay](https://docs.kernel.org/admin-guide/ext4.html) · [e2fsck](https://man7.org/linux/man-pages/man8/e2fsck.8.html) · [Unmounting](https://man7.org/linux/man-pages/man8/umount.8.html) · [fsck.fat](https://manpages.debian.org/trixie/dosfstools/fsck.fat.8.en.html) · [arch-chroot](https://manpages.debian.org/trixie/arch-install-scripts/arch-chroot.8.en.html) |
| 183–185, 189 | KVM kernel fixes, VM network interfaces and proxy rules | [CVE-2026-99312](https://lists.openwall.net/linux-cve-announce/2026/11/18/2) · [libvirt domain XML](https://libvirt.org/formatdomain.html) · [Squid ACLs](https://www.squid-cache.org/Doc/config/acl/) |
| 186–187, 189 | CPU temperature, APU package power and sensor availability | [APU overlay](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/hud_elements.cpp#L650-L653) · [Sensor selection](https://github.com/ryanmusante/ry-dashboard/blob/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b/ry-dashboard.bash#L758-L768) · [k10temp](https://docs.kernel.org/hwmon/k10temp.html) · [AMDGPU thermals](https://docs.kernel.org/gpu/amdgpu/thermal.html) · [hwmon attributes](https://docs.kernel.org/hwmon/sysfs-interface.html) |
| 187–190, 201 | Log selection, PDF attachment checks and direct printer setup | [Power label test](https://github.com/ryanmusante/ry-dashboard/blob/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b/ry-dashboard.bash#L1440-L1448) · [Fish 4.10 read](https://fishshell.com/docs/4.10/cmds/read.html) · [pdfdetach](https://manpages.debian.org/trixie/poppler-utils/pdfdetach.1.en.html) · [CUPS lpadmin](https://openprinting.github.io/cups/doc/man-lpadmin.html) |
| 205–208 | Trim, cover dimensions, proofing and final boot check | [Mixam hardcover setup][setup] · [File preparation][upload] · [Review a proof][proof] · [bootctl](https://www.freedesktop.org/software/systemd/man/latest/bootctl.html) |

</details>

### How the outside evidence was used

The 31 December review gave priority to shipped code, signed packages, vendor instructions and upstream documentation. Independent reviews supply comparisons. Forum reports help identify conditions worth reproducing. The forum review retrieved all 405 visible post identifiers across 41 selected topics, including 402 posts with text. The twelve discussions below illustrate specific decisions. None is a substitute for a controlled result on this workstation.

<details>
<summary>Official guidance, reviews, technical blogs and community reports</summary>

| Source | Date and locator | Implication for this book |
| --- | --- | --- |
| [CachyOS year-end report](https://cachyos.org/blog/2026-christmas-new-year/) | 2026-12-23 · Gaming | Check the per-game EAC agreement, Steam Linux Runtime and the native Proton build before switching runners. |
| [CachyOS gaming guide](https://wiki.cachyos.org/configuration/gaming/) | Checked 2026-12-31 · Do Not Combine gamemode and ananicy-cpp | GameMode and ananicy-cpp can both adjust niceness. Identify the active policy owner first. |
| [CachyOS EAC requirements](https://wiki.cachyos.org/configuration/easy_anti_cheat/) | Checked 2026-12-31 · Requirements and Setup | Check Secure Boot, kernel trust, TPM 2.0, IOMMU and the chosen boot manager. Title acceptance remains external. |
| [Beelink fan control](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9pro) | Checked 2026-12-31 · Automatic Mode and startup PWM | The example for automatic startup uses at least 65 decimal. It supplies no universal manual fan setting. |
| [Beelink power settings](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9-pro-TFn) | Checked 2026-12-31 · Balance and Performance profiles | Compare the board profile with the specific package limit. Record their units separately. |
| [ComputerBase · GTR9 Pro](https://www.computerbase.de/artikel/prozessoren/amd-ryzen-ai-max-395-test.95300/) | 2026-01-03 · Editor’s warning and chart series | The earlier Intel-networked unit yielded the 22 game values on page 52. Two scene-progress discrepancies limit interpretation. |
| [ServeTheHome · acoustics](https://www.servethehome.com/beelink-gtr9-pro-review-amd-ryzen-ai-max-395-system-with-128gb-and-dual-10gbe/4/) | 2025-10-11 · Page 4, Beelink GTR9 Pro Power Consumption | Windows idle and AI noise measurements cannot predict Linux gameplay at a different listening position. |
| [Phoronix · Radeon 8060S](https://www.phoronix.com/review/amd-radeon-8060s-linux) | 2025-05-12 · Review, pages 1–8, Introduction and conclusion | The GPU is comparable. The test configuration limits the use of those results for this workstation. |
| [Phoronix · sustained power](https://www.phoronix.com/review/framework-desktop-power) | 2025-08-18 · Review, pages 1–5, cooling, package power, clocks | Cooling differs between cases. Repeat the sustained load and thermal test in the actual enclosure. |
| [Phoronix · kernel comparison](https://www.phoronix.com/news/Linux-7.3-Strix-Halo) | 2026-09-22 · Ubuntu 26.10 on Framework Desktop, test system paragraph | The Ubuntu and Framework Desktop sample leaves CachyOS behavior open. Record userspace as well as the kernel. |
| [Phoronix · IOMMU PerfOpt](https://www.phoronix.com/news/AMD-PerfOpt-Linux-7.4) | 2026-09-28 · IOMMU PerfOpt discussion | A feature preview cannot establish activation. Check the running kernel, domain and reported errors. |
| [GameGPU · C-state claim](https://en.gamegpu.com/news/zhelezo/otklyuchenie-global-c-state-control-na-amd-ryzen-7000-i-9000-povyshaet-pokazatel-1-low-fps-na-5-10) | 2026-11-21 · Headline and Ryzen 7000 / 9000 scope | A result for Ryzen 7000 and 9000 desktop CPUs gives no expected percentage for the Max+ 395. |
| [SkatterBencher · boost limits](https://skatterbencher.com/2022/10/26/update-on-ryzen-7000-c-state-boost-limit/) | 2022-10-26 · February update on 7950X3D and AGESA | A different processor and AGESA build limit the scope of the result. |
| [SkatterBencher · Threadripper](https://skatterbencher.com/2023/11/21/9-new-things-about-overclocking-ryzen-threadripper-7000/) | 2023-11-21 · Threadripper 7000, C-state boost discussion | Keep Threadripper boost observations separate from Strix Halo firmware decisions. |
| [Forum 39917 · niceness](https://discuss.cachyos.org/t/ananicy-gamemode-niceness-and-paranoia/39917/8) | 2026-12-06 · Public posts 1, 8 | The official gaming guide confirms the overlap. The thread supplies no controlled gain. |
| [Forum 40481 · Vulkan rebuild](https://discuss.cachyos.org/t/package-rebuild-vulkan-broken-after-libdisplay-info-0-4-0-update-znver4/40481/8) | 2026-12-20 to 2026-12-21 · Public posts 1, 5, 8 | A rebuild resolved one library mismatch. Check both architectures and the loaded libraries after a coherent upgrade. |
| [Forum 40540 · EFI detection](https://discuss.cachyos.org/t/eac-setup-could-not-find-efi-partition/40540/17) | 2026-12-21 to 2026-12-23 · Public posts 1, 17 | The partition lookup was referred for investigation. Verify the actual ESP before setup. |
| [Forum 40750 · GPU hang](https://discuss.cachyos.org/t/framework-desktop-strix-halo-radeon-8060s-gpu-hangs-with-mes-failures-on-linux-cachyos-7-3-gone-on-linux-cachyos-lts-6-18/40750/1) | 2026-12-26 · Public post 1 | A Framework Desktop behaved differently with 7.3.5 and LTS 6.18. Repeat comparable trials on the target before attributing a cause. |
| [Forum 40790 · Proton builds](https://discuss.cachyos.org/t/give-the-information-about-proton-cachyos-variants/40790/5) | 2026-12-27 to 2026-12-28 · Public posts 1, 4, 5 | Confirm the selected runtime and its installed files before diagnosing launch behavior. |
| [Forum 40849 · stutter](https://discuss.cachyos.org/t/strange-vrchat-stutter-performance-issue/40849/3) | 2026-12-29 to 2026-12-31 · Public posts 1, 3 | The original poster withdrew a kernel explanation when first-session lag disappeared. Separate warm-up from recorded trials. |
| [Forum 39377 · IOMMU bypass](https://discuss.cachyos.org/t/eac-fail-iommu-is-bypassed-by-000000-1/39377/7) | 2026-11-22 to 2026-12-15 · Public posts 1, 7 | One launch result cannot settle EAC policy. Check the shipped helper and current requirements. |
| [Forum 40896 · boot manager](https://discuss.cachyos.org/t/booting-the-eac-kernel-directly-from-limine-once-limine-13-is-out/40896/3) | 2026-12-30 to 2026-12-31 · Public posts 1, 3 | The discussion concerned future Limine 13 support. Keep the documented signed boot path. |
| [Forum 40735 · modules](https://discuss.cachyos.org/t/question-signing-third-party-kernel-modules-for-cachyos-eac-kernel/40735/5) | 2026-12-26 to 2026-12-28 · Public posts 1, 5 | Third-party signing requirements are independent of whether a game starts. Check the supported kernel configuration. |
| [Forum 40544 · Bluetooth](https://discuss.cachyos.org/t/mediatek-mt7925-rz717-bluetooth-adapter-disappears-kernel-7-3-10-1-and-7-4-rc7-1/40544/1) | 2026-12-21 · Public post 1 | A radio disappeared under two kernels on one machine. Check enumeration and service state separately. |
| [Forum 40877 · memory](https://discuss.cachyos.org/t/gta-v-enhanced-and-rocket-league-vram-shortages/40877/3) | 2026-12-29 to 2026-12-30 · Public posts 1, 3 | The example used a discrete 6 GB card. Measure pressure on the unified-memory platform before drawing a parallel. |
| [Forum 40902 · heavy load](https://discuss.cachyos.org/t/crashes-freezes-visual-glitches-while-gaming-under-heavy-load/40902/4) | 2026-12-30 to 2026-12-31 · Public posts 1, 4 | The report remained unresolved. Preserve the incident record and do not present a suggested reset as a remedy. |

</details>

[interior]: ./CachyOS-Tuning-Audit_Interior.pdf
[hardcover]: ./CachyOS-Tuning-Audit_Hardcover.pdf
[install]: https://github.com/ryanmusante/ry-install/tree/acadbc40ec3d939348342c45335f5e2348079c91
[verify]: https://github.com/ryanmusante/ry-verify/tree/b0182fec8079ea48c673cbf899b2df82d0ca8b38
[analyzer]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc
[bios]: https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/d642e574ad9566a2d6db4fa83c08df953d00d92c
[iso]: https://github.com/ryanmusante/cachyos-gtr9-iso/tree/eec5804cbc15d136fc105981e168574e12a04e92
[liveiso]: https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[kvm]: https://github.com/ryanmusante/cachyos-kvm-configuration/tree/7ddbe8337e4c558c00c2282390a55ffe041d91a4
[dashboard]: https://github.com/ryanmusante/ry-dashboard/tree/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b
[setup]: https://mixam.com/support/hardcoversetup
[proof]: https://mixam.com/support/proof
[upstream]: https://github.com/CachyOS/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[quote]: https://mixam.com/hardcoverbooks
[upload]: https://mixam.com/support/file-upload-guide
[ilog]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/CHANGELOG.md
[vlog]: https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/CHANGELOG.md
[rlog]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/CHANGELOG.md
