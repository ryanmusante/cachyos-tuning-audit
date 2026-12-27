# CachyOS Tuning Audit

**Ryan Musante** · Revision 12 · 27 December 2026

[Read the book (PDF)][interior] · [View the hardcover (PDF)][hardcover] · [Print setup](#print-setup) · [Changelog](./CHANGELOG.md) · [License](./LICENSE)

This 208-page guide covers CachyOS performance tuning, troubleshooting and recovery on the **Beelink GTR9 Pro v2.2**. It explains how `ry-install` writes configuration files and how `ry-verify` checks which settings take effect after boot.

Fourteen worked cases show how to trace a boot entry, interpret frame times and resolve discrepancies in system logs. The interior PDF has 262 bookmarks and the same page numbers as the printed book.

## Contents

| Pages | Topics |
| --- | --- |
| 1–9 | Overview, companion tools, illustrations and worked cases |
| 10–38 | Hardware layout, kernel packages, changes from 7.311.0 to 7.312.0 and configuration priorities |
| 39–85 | Graphics settings, frame pacing, input latency, audio and network delays |
| 86–104 | Kernel defaults, GPU firmware, device isolation and recovery |
| 105–122 | Fish commands for checking boot entries, CPU policies, memory, networking and graphics |
| 123–140 | The 18 managed files, checksums, exit codes and rollback procedures |
| 141–162 | Static checks, runtime checks and post-boot log analysis |
| 163–174 | Configuration comparisons, controlled changes and maintenance |
| 175–191 | Source directory and guides to engineering details and tables |
| 192–204 | Index of topics, parameters, symbols and configuration files |
| 205–208 | Print specifications, type samples, verification record and pre-reboot checklist |

## Reference platform

| Component | Specification |
| --- | --- |
| Processor | AMD Ryzen AI Max+ 395 · 16 Zen 5 cores · 32 threads |
| Graphics | AMD Radeon 8060S · 40 compute units |
| Unified memory | 128 GB LPDDR5X-8000 |
| Configuration tools | [ry-install][install] 7.312.0 and [ry-verify][verify] 7.312.0 |
| Log analysis | [gtr9-postboot-log-analysis][analyzer] 7.42.0 |
| Firmware guide | [gtr9-pro-bios-reference][bios] 1.12.0 |

## Print setup

Both files use PDF/X-4 with embedded fonts and the `GRACoL2006_Coated1v2` CMYK profile. The interior pairs 9.75-point Atkinson Hyperlegible Next body text with Source Serif 4 headings. Commands appear in Atkinson Hyperlegible Mono.

| Specification | Mixam US hardcover |
| --- | --- |
| [Interior][interior] | 208 single pages in reading order · 104 leaves when printed on both sides |
| Trim size | US Letter · 8.5 × 11 in · portrait |
| Interior page with bleed | 8.75 × 11.25 in · 0.125 in bleed on each edge |
| Paper and ink | 80 lb satin text · full color on both sides |
| Binding and finish | Left-bound printed case · matte lamination · white endpapers · no dust jacket |
| [Hardcover][hardcover] | One spread · back cover → spine → front cover |
| Case artwork with wrap | 19.62 × 12.60 in · 0.80 in wrap on each outer edge |
| Spine and hinges | 0.62 in spine · 0.20 in hinge on each side |

Spine width depends on page count, paper and binding. Check the case dimensions against the [Mixam order template][setup] before approving the [proof][proof].

## Verify the PDFs

<details>
<summary>SHA-256 checksums for the interior and hardcover</summary>

Run this command in Fish or Bash from the directory containing both PDFs. Each filename should be followed by `OK`.

```sh
printf '%s *%s\n' \
  fbc442f765038b7cfb48b1cc940533824f722337a507f3d142e03ac29cce2e9f \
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
[bios]: https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/12fa94192a91631a5bc7a86ef6da972d89278749
[setup]: https://mixam.com/support/hardcoversetup
[proof]: https://mixam.com/support/proof
