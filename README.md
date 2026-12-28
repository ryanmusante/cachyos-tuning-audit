# CachyOS Tuning Audit

**Ryan Musante** · Revision 12 · 27 December 2026

[Read the book (PDF)][interior] · [View the hardcover (PDF)][hardcover] · [Print setup](#print-setup) · [Changelog](./CHANGELOG.md) · [License](./LICENSE)

This 208-page engineering guide covers CachyOS performance tuning, live verification and offline recovery on the **Beelink GTR9 Pro v2.2**. It traces how `ry-install` generates 18 managed configuration files, how `ry-verify` validates 327 static and runtime checks after reboot, and how the companion firmware, custom live ISO, isolated KVM enclave and live telemetry tools operate together. Fourteen worked cases walk through systemd-boot entries, frame-time percentiles and cross-log diagnostics across 271 PDF bookmarks matching the printed edition.

## Contents

The eleven page groups below follow the deployment lifecycle from hardware provenance, package signing and kernel builds through frame-time measurement, runtime host verification, offline live-ISO recovery and hardcover production checks, pairing every finding with reproducible Fish probes, deterministic file digests and cross-indexed reference tables across 271 bookmarks.

| Pages | Topics |
| --- | --- |
| 1–9 | Overview, companion tool workflow, illustration guide, and worked case index |
| 10–38 | Strix Halo topology, kernel tiers, 7.311.0→7.312.0 deltas, and priority findings |
| 39–85 | Graphics variables, frame pacing, input latency, PipeWire audio, and networking |
| 86–104 | Kernel defaults, GPU firmware, IOMMU device isolation, and rollback gates |
| 105–122 | Fish commands for boot entries, CPU policies, memory, and wireless |
| 123–140 | Eighteen managed files, byte digests, exit codes, and recovery rules |
| 141–162 | Static checks, runtime probes, and 21-check post-boot host log reconciliation |
| 163–174 | Controlled profile permutations, branch maintenance rules, and companion suite lockstep |
| 175–191 | UEFI baseline, live-ISO chroot rescue, KVM enclave, telemetry, and guides |
| 192–204 | Analytical index of parameters, Fish commands, symbols, and configuration paths |
| 205–208 | Hardcover print specifications, type specimens, verification record, and reboot gate |

## Reference platform

All runtime measurements, deterministic file digests and offline recovery procedures target the exact workstation board revision and pinned companion commits listed below. Keep `ry-install`, `ry-verify` and the live ISO at matching `7.312.0` commits, and verify 32 GiB UMA and power limits after any firmware flash or CMOS reset.

| Component | Specification |
| --- | --- |
| Workstation and SoC | Beelink GTR9 Pro v2.2; AMD Ryzen AI Max+ 395 (16C/32T Zen 5) |
| Graphics and NPU | AMD Radeon 8060S (40 RDNA 3.5 CUs, `gfx1151`); AMD XDNA 2 NPU |
| Memory and networking | 128 GB LPDDR5X-8000 (32 GiB UMA); dual RTL8127 10GbE, MT7925 Wi-Fi 7 |
| Configuration and audit | [ry-install][install] 7.312.0 (host installer), [ry-verify][verify] 7.312.0 (verifier), [gtr9-postboot-log-analysis][analyzer] 7.42.0 (post-boot log analyzer) |
| Firmware and rescue | [gtr9-pro-bios-reference][bios] 1.13.0 (UEFI manual), [cachyos-gtr9-iso][iso] 7.312.0 (rescue media), [CachyOS-Live-ISO][liveiso] (upstream ISO builder) |
| Virtualization and TUI | [cachyos-kvm-configuration][kvm] 7.3.0 (`passt`, Squid egress enclave), [ry-dashboard][dashboard] 1.9.0 (live unprivileged telemetry monitor) |

## Print setup

Both PDFs conform to PDF/X-4 with subset-embedded fonts, pure black (`0 0 0 1` CMYK) body ink, WCAG 2.2 AAA and SC 1.4.11 contrast, total ink coverage below 240% and the `GRACoL2006_Coated1v2` output intent, while staying under 24 MB for direct GitHub browser uploads and standard Git pushes.

| Specification | Mixam US hardcover |
| --- | --- |
| [Interior][interior] | 208 single portrait pages in reading order across 104 double-sided printed book leaves |
| Trim and bleed | US Letter 8.5×11 in portrait; 8.75×11.25 in including 0.125 in bleed all around |
| Typography and art | 9.75 pt Atkinson Hyperlegible Next, Source Serif 4, and 309–600 ppi CMYK CAD figures |
| Paper and binding | 80 lb satin text stock, left-bound matte printed case, white endpapers, no dust jacket |
| [Hardcover][hardcover] | Single continuous wrap spread spanning back board, 0.62 in spine (0.20 in hinges), front |
| Case dimensions | 19.62×12.60 in overall spread including 0.80 in outer wrap allowance on every edge |

Confirm spine width against the active [Mixam order template][setup] before approving the [digital proof][proof].

## Verify the PDFs

Validate both PDF deliverables locally before submitting a print order, archiving a release snapshot or copying rescue documentation onto offline USB-C media. The SHA-256 digests below cover every byte of the 208-page PDF/X-4 interior and hardcover case wrap, catching partial downloads, bit-rot or unintended viewer metadata edits offline.

<details>
<summary>SHA-256 checksums for the interior and hardcover</summary>

Run this command in Fish, Bash or Zsh from the directory containing both PDFs. The binary `*` prefix instructs `sha256sum` to read exact file bytes on Linux, macOS (`gsha256sum`) and BSD systems; each filename prints `OK` on a verified match, and `--strict` exits nonzero if any line is malformed or altered. Keep verified copies read-only (`chmod 0444 *.pdf`) before uploading to a commercial print press, staging a Git release archive or copying documentation onto an offline live-USB recovery partition (`§12a.2`, page 179), and re-run this verification command whenever transferring either PDF across external storage or network shares.

```sh
printf '%s *%s\n' \
  fb7e2d06536ce889343d58f0f5887c7d6ea7d62f28a8deaebf83c412597b7e9b \
  CachyOS-Tuning-Audit_Interior.pdf \
  558e76a0ed4f642c53784b1835578d15363e970ff0a8b083619c53a3d27c7a30 \
  CachyOS-Tuning-Audit_Hardcover.pdf | sha256sum --check --strict
```

</details>

[interior]: ./CachyOS-Tuning-Audit_Interior.pdf
[hardcover]: ./CachyOS-Tuning-Audit_Hardcover.pdf
[install]: https://github.com/ryanmusante/ry-install/tree/82d7513c05cd9b9bd527f99461a3b078e2c1503b
[verify]: https://github.com/ryanmusante/ry-verify/tree/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359
[analyzer]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/663a1856e2df57debcbb368f89ee6177eb168fde
[bios]: https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/b371e772a89245dfcc54bef5e1958848ed281415
[iso]: https://github.com/ryanmusante/cachyos-gtr9-iso/tree/eec5804cbc15d136fc105981e168574e12a04e92
[liveiso]: https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[kvm]: https://github.com/ryanmusante/cachyos-kvm-configuration/tree/7ddbe8337e4c558c00c2282390a55ffe041d91a4
[dashboard]: https://github.com/ryanmusante/ry-dashboard/tree/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b
[setup]: https://mixam.com/support/hardcoversetup
[proof]: https://mixam.com/support/proof
