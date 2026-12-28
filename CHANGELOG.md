# Changelog

All notable changes to *CachyOS Tuning Audit* are recorded here, newest first. This history follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

The software under review remains **7.312.0**. The labels below use [Semantic Versioning build metadata](https://semver.org/#semantic-versioning-specification-semver) to distinguish printed revisions. For example, `7.312.0+rev.12` identifies book revision 12. Dates follow the printed editions and package records. Working proofs appear under the edition they informed.

[Release guide](./README.md) · [Platform integration](#73120rev123---2026-12-27) · [Hardcover reissue](#73120rev122---2026-12-27) · [Four-file release](#73120rev121---2026-12-27) · [Revision 12](#73120rev12---2026-12-27) · [First hardcover interior](#73120rev4---2026-12-26) · [Original draft](#original-draft---2026-12-25)

## [Unreleased]

No pending changes.

## [7.312.0+rev.12.3] - 2026-12-27

**Platform integration, Mixam prepress and WCAG 2.2 AAA visual upgrade · Five files · 271 bookmarks**

### Added

- Replaced Chapter 12 with a 16-page platform operations and offline recovery reference (`§12a.1`–`§12a.5`, pages 175–190) integrating [gtr9-pro-bios-reference](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/b371e772a89245dfcc54bef5e1958848ed281415) `1.13.0`, [cachyos-gtr9-iso](https://github.com/ryanmusante/cachyos-gtr9-iso/tree/eec5804cbc15d136fc105981e168574e12a04e92) `7.312.0`, [cachyos-kvm-configuration](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/7ddbe8337e4c558c00c2282390a55ffe041d91a4) `7.3.0` and [ry-dashboard](https://github.com/ryanmusante/ry-dashboard/tree/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b) `1.9.0`.
- Embedded four 309 ppi `GRACoL2006_Coated1v2` CMYK 3D CAD hardware figures (`Figures 32–35` on pages 175, 179, 183 and 186), three quantitative charts (`Smart Fan PWM`, `128 GB unified memory budget` and `21-check log triage`), a seven-repository lockstep schematic on page 174 and eight syntax-verified Fish recovery and telemetry listings.
- Expanded the PDF outline to 271 bookmarks covering `§12a.1`–`§12a.5` and `Figures 32–35` decimal `/PageLabels` (`1–208`) and 15 companion digest and recovery verification blocks across pages 175–189 so informational text exceeds 77% of the allocated content frame while keeping both PDFs under 24 MB.

### Changed

- Upgraded vector schematics and chart scales across `Figure 01` (page 10), `0e` (page 19), `Figure 03` (page 20), `Figure 04` (page 24), `D07` (page 45), `Figure 12` (page 56), `3n.1` (page 78), `3n.4` (page 81), `D15` (page 110), `Figure 26` (page 127) and `9f.2` (page 155).
- Corrected Adobe `APP14` 4:4:4:4 `DeviceCMYK` JPEG polarity on `Figures 32–35` (`2,160 × 885 px`, `309 ppi`, `max TAC <= 238.82%` with `0` pixels `> 240%` verified across PDFium, Poppler and Ghostscript RIPs), losslessly optimized `Figure A` (`/Predictor 2`), upgraded global interior text tokens to WCAG 2.2 AAA (`>= 7.03:1`) and card/table/chart borders to SC 1.4.11 (`>= 3.47:1`), eliminated duplicate statements on pages 2, 23, 44, 53, 62 and 174, balanced `README.md` peer table rows and paragraphs within `<= 1.08x`, and updated `LICENSE` notices (including `CachyOS-Live-ISO` under `GPL-3.0`).

### Removed

- Removed the Chapter 12 bibliography (`12a. Source directory`, formerly pages 175–190) and all cross-references to external URL lists across pages 4, 5, 11, 86, 174, 191, 205, 206 and 207.

### Fixed

- Disambiguated backup paths, boot-journal comparisons, detached `.sig` verification, `v3`/`v4` recipe hashes, `CONFIG_*` counts, 85 W SPL/fPPT/sPPT windows, Type #1/Type #2 boot entries, `ufw` early returns, `realpath -e /boot` symlink checks, `$pipestatus[1]`, `systemctl --user is-active` multi-unit exits, `--verify`/`--check` exit precedence, `KERNEL_SYSCTL` formatting, strict ERE `awk` counts, 21-check analyzer breakdowns and Trial 04 dual-file counts across 24 pages, plus `setup.fish` invocations (pages 179, 180 and 190), `Figure 04` verdict shares (`64.5% / 25.8% / 9.7%` on page 24), `D07` `25 ms threshold` peak separation (page 45), `Figure 12` `60 Hz` threshold contrast (page 56), `CCD 1` label spacing (page 10), `Figure 32` M.2 and 10GbE callout leaders and `1.13.0` firmware errata (`AMD-SB-7055` and CPM `$A26` GPIO `0x13` on page 175), `Form 0x7006` header spacing (page 176), `Chart 12.1` curve contrast and tick spacing (page 177), `Host firewall coexistence` contrast and clause completion (page 183), `Chart 12.2` 60 pt Mixam spine-gutter clearance (page 184), `Figure 35` left-blower callout leader, `Zero-root` badge padding, `Panel P6` / `85 W` alert-bar clearance and bookmark title (page 186), and `Figures 32–35` pixel dimensions (page 205).

## [7.312.0+rev.12.2] - 2026-12-27

**Hardcover reissue · Revision 12 · Cover 3 · Five files**

### Added

- Restored the [hardcover spread][hardcover] as `CachyOS-Tuning-Audit_Hardcover.pdf`. The back cover, spine and front cover form one continuous sheet.
- Added a [two-file checksum test](./README.md#verify-the-pdfs) and revised the [print instructions](./README.md#print-setup) to cover page count, spread placement, spine width and proof review.

### Changed

- Renamed the [208-page interior][interior] from `CachyOS-Tuning-Audit.pdf` to `CachyOS-Tuning-Audit_Interior.pdf`. That reissue preserved the corrected four-file interior prior to the platform integration update above.
- Reorganized the README around reading, reproducing a check, verifying the files and printing the book. Expanded this history back to the original 128-page draft.
- Kept `README.md`, `CHANGELOG.md` and `LICENSE` alongside the two PDFs. The separate production audit log remains outside the archive.

## [7.312.0+rev.12.1] - 2026-12-27

**Four-file release · Revision 12 · Corrections on 14 pages**

### Added

- Introduced the GitHub reading guide, a changelog and a license with separate notices for the companion software and BIOS reference.

### Changed

- Distinguished the 26 December package snapshot from the 27 December mirror update. The later `znver4` listing showed EAC kernel 7.4.0-6. Pages 17 and 175 preserve the earlier 7.4.0-3 result alongside the update.
- Clarified the refresh-rate input to the CSV validator on page 57. Used a visible `*` before each filename in the checksum examples on pages 120 and 165.
- Explained which 21 comparisons the post-boot report made, including 16 command-line checks. Rebuilding the report reused the same boot evidence (page 153).

### Removed

- Omitted the separate hardcover spread and production audit log from this release. The single PDF was named `CachyOS-Tuning-Audit.pdf`.

### Fixed

- Directed readers to Table 03 on page 12 for script digests and section 7h on page 120 for the procedure. Corrected the references on pages 58 and 89 to match Table 08 on page 16.
- Corrected searches that could skip a linked home directory, kernel module tree, preset, configuration file or module configuration directory (pages 55, 107 and 111).
- Matched the copied text to the printed Fish expression and checksum commands on pages 107, 120 and 165.
- Distinguished the first wireless interface used for the peer-to-peer check from the first Wi-Fi row used for the power-saving check (page 144).
- Kept the SSD capacity and unit together and identified `none` as the I/O scheduler value (page 160).

## [7.312.0+rev.12] - 2026-12-27

**208 pages · Boot recovery, performance testing and hardcover production**

### Added

- Added checks that connect each boot entry to its kernel, initramfs and installed module tree. The checklist on page 208 now covers one-shot selections and missing images.
- Introduced a separate hardcover spread and a 52-page production log. The log grew to 54 pages as the artwork evolved.
- Added five index references for process settings, CPU topology, file hooks and boot selection. The index reached 872 references across 211 entries.

### Changed

- Required a continuous capture from one Vulkan swapchain for the documented comparison. The paired test keeps the Gamescope wrapper fixed and records the presentation mode actually used.
- Separated firewall validation from loading live rules. Clarified what a timer or service status can establish and where to keep recovery files before package cleanup.
- Introduced the exploded 3D assembly in Cover 2. Cover 3 and Figure A use the same 600 ppi image at the same size, with two extra component labels inside the book.
- Updated the back cover with the supplied portrait, submarine photograph, author biography and a QR code linking to Ryan Musante’s website.

### Fixed

- Corrected the host timeline. The 113.250-second difference runs from installer exit to verifier start. A clock adjustment prevents using it as a boot duration.
- Distinguished 9.453 seconds of database work from the surrounding time interval. Corrected the verification record to identify which tests ran under each awk implementation.

## 7.312.0+rev.11 - 2026-12-27

**208 pages · Source identity and frame timing**

### Changed

- Pinned both companion scripts to the commits for 7.312.0. The Git tag named `ry-install` selected 7.154.1.
- Distinguished the selected boot entry from the configured default. Explained how text entries can refer to a unified kernel image.
- Added a short capture check for Gamescope and MangoApp. The procedure now verifies the effective frame cap and identifies the process that produced the timing stream.

### Fixed

- Applied the late-frame threshold before rounding. In synthetic run 1A, eight intervals exceeded 25 ms and two equaled it. Counting the ties would have reported ten.
- Rewrapped text on nine pages to preserve 14 hyphens that could disappear when readers copied commands or references.

## 7.312.0+rev.10 - 2026-12-27

**208 pages · Hardware detail and numerical examples**

### Added

- Expanded the assembly drawing from six to ten labels and gave Figure A its own guide entry. Added the internal power supply, intake mesh and storage locations.
- Marked the eight peaks above 25 ms in the synthetic trace and identified its 63.61 ms maximum.

### Changed

- Added a check for the module release inside each initramfs. Explained how a second nonempty `initrd` affects the boot entry.
- Distinguished the installer’s line-count and line-length limits. Added a warning that reusing a JSON output path replaces the previous summary.

### Fixed

- Tied AMD’s timing estimate to the resolution used in its test. The 3440 × 1440 target requires a separate measurement.

## 7.312.0+rev.9 - 2026-12-27

**208 pages · Hardware and evidence diagrams**

### Added

- Replaced the opening system diagram with a six-label cutaway. Added a map of the two CPU chiplets and their shared memory.
- Added two six-frame examples with the same 100 ms total. Only one contains a late frame, illustrating what the average conceals.

### Changed

- Used a common scale for installer and verifier growth. Plotted journal gaps separately from startup duration and grouped identical firmware files across release tags.
- Renamed the ZIP and its PDF to identify the hardware, software and revision. Both Revision 9 archives contain identical PDF bytes.

## 7.312.0+rev.8 - 2026-12-27

**208 pages · Display timing and diagnostic accuracy**

### Changed

- Used the actual refresh rate to calculate the late-frame boundary. At 1.5 refresh periods the threshold is 25 ms at 60 Hz and about 25.025 ms at 59.94 Hz.
- Added guidance on full verification logs, missing mode fields and long command lines. Increased the contrast of small diagram labels on eight pages.

### Fixed

- Distinguished the wireless helper that returned an error from the helper that reads managed file 09. The revised check asks readers to confirm the active regulatory domain.

## 7.312.0+rev.7 - 2026-12-26

**208 pages · Firmware interpretation and recovery**

### Added

- Added boot IDs, complete mount paths, signed EFI backup checks and a check for empty unified kernel images.

### Changed

- Updated the BIOS reference from 1.11.3 to 1.12.0. Explained why two STAPM controls on firmware 1001C can display different choices for the same stored value.
- Identified the machine behind a published GPU clock test. Results from the GMKtec EVO-X2 cannot establish a stable gaming clock for the GTR9 Pro.

### Fixed

- Accounted for a backward clock adjustment in the host journal when comparing the installer and verifier timestamps.

## 7.312.0+rev.6 - 2026-12-26

**208 pages · Reading flow and package evidence**

### Added

- Expanded the package review to 55 records covering 53 distinct signed archives and nine kernel images. The comparison distinguishes packages with identical filenames but different contents.

### Changed

- Converted 40 of 74 numbered tables into explanations or index entries. Kept 34 comparison tables, preserved all 74 destinations in the guide and reduced continuation pages from 35 to 13.
- Rebalanced the layout so prose, commands and other text blocks occupied about 76% of the allocated content area.

### Fixed

- Separated the Beelink reset code `0x00080800` from `0x08000800` in a report about another computer. Clarified why the kernel could still report a CPU mitigation warning after a microcode update.

## 7.312.0+rev.5 - 2026-12-26

**208 pages · Installed packages and live settings**

### Added

- Documented 43 distinct signed archives and six kernel images across 45 package records. Separated package versions, source tags and build recipes.
- Added checks for the machine and boot associated with a verifier log. Explained why hardware counters sampled every 500 ms can repeat across many frames.

### Fixed

- Flagged the case where a standalone `--` places requested options beyond the kernel argument list. Added checks for the regenerated boot image and recovery entry.
- Clarified the precedence of `FSR4_MODEL` over `PROTON_FSR4_MODEL` in the documented launch path.

## 7.312.0+rev.4 - 2026-12-26

**208 pages · Host evidence and the first hardcover interior**

### Added

- Added ten pages of analysis for the 23 December host capture, taking the 198-page proof to 208 pages. The analysis follows installation, verification, boot options, CPU and graphics events, storage, networking and the desktop journal.
- Rebuilt the 15-page post-boot report from three raw inputs. Its embedded copies matched the separate files byte for byte, so the audit counted each input once.
- Credited Ryan Musante as the original audit author on the title page, in the publication record and in PDF metadata.

### Changed

- Tested 192-, 195-, 199- and 198-page layouts before settling on a 9.75 pt body. Selected Atkinson Hyperlegible Next for prose, Atkinson Hyperlegible Mono for commands and Source Serif 4 for major headings.
- Changed the binding plan to US Letter hardcover. Added mirrored 60 pt inner margins, 0.125 in bleed, a GRACoL color profile, a scale check and a type specimen.
- Converted the interactive interior to PDF/X-4. Kept all 262 bookmarks and added printed navigation for offline use.

### Removed

- Removed 5,737 link annotations from the print edition. The source directory retained the addresses needed to locate the references.

## 7.312.0+rev.3 - 2026-12-26

**196 pages · Reproducing the configuration**

### Added

- Added four pages of controlled profile changes. In 24 trials, all 432 installer and verifier file pairs agreed. Ten of the 22 outputs that differed from the default kept the same file length.
- Added 144 comparison cases covering missing files, altered bytes and size changes, including a trailing NUL byte.
- Expanded the log tests to 73 cases. A new example shows how a successful final run can conceal a previous failure when two logs are joined.

### Changed

- Expanded navigation to 241 bookmarks and checked all 46 code and configuration listings across line and page breaks.

## 7.312.0+rev.2 - 2026-12-26

**192 pages · Symptom guide and worked cases**

### Added

- Developed the 184-page working proofs into a 192-page edition with 31 main figures, 22 engineering details, 14 worked cases and 28 Fish listings.
- Added separate tests for frame pacing, input latency, audio scheduling and network delay. Included per-game rollback steps and distinguished 32-bit from 64-bit Vulkan dependencies.
- Added a boot-entry example in which a correct final root identifier can hide an earlier conflicting value.

### Changed

- Stored `CachyOS.pdf` at the root of the ZIP without further compression after a reader reported trouble opening the archive. Added extraction checks with multiple ZIP readers.

## First technical edition - 2026-12-26

**154 pages · Standalone technical book**

### Added

- Introduced a two-page contents list, a guide to the engineering figures, production checks and a final reboot checklist.
- Added raw frame-time validation, nearest-rank percentile calculations and an isolated comparison of the 18 default files generated by both tools for 7.311.0 and 7.312.0.

### Changed

- Identified 85 W as the selected power profile. Distinguished internal rendering resolution from display output and corrected the 3440 × 1440 aspect ratio to 43:18.

### Removed

- Removed the fillable addendum and embedded Markdown manuscript. The technical edition became a single, self-contained PDF.

## Original draft - 2026-12-25

**128 pages · Starting point**

### Added

- Established the audit of CachyOS on the Beelink GTR9 Pro v2.2, including the installer, verifier, 40 gaming candidates and 18 managed configuration files.
- Included eight full-page figures and 117 bookmarks. The original PDF contained an embedded manuscript and two form pages with 84 text fields and seven checkboxes.

---

**Historical sources.** The record draws on the original draft, saved layouts, revision PDFs, release archives and verification reports. The saved layout and the checksum on page 11 of Revision 2 document the 154-page edition. The original 154-page PDF was unavailable for a fresh comparison.

[interior]: ./CachyOS-Tuning-Audit_Interior.pdf
[hardcover]: ./CachyOS-Tuning-Audit_Hardcover.pdf
[Unreleased]: https://github.com/ryanmusante/cachyos-tuning-audit/commits/main
[7.312.0+rev.12.3]: ./CachyOS-Tuning-Audit_Interior.pdf
[7.312.0+rev.12.2]: ./CachyOS-Tuning-Audit_Hardcover.pdf
[7.312.0+rev.12.1]: ./CachyOS-Tuning-Audit_Interior.pdf
[7.312.0+rev.12]: ./CachyOS-Tuning-Audit_Interior.pdf
[7.312.0+rev.4]: ./CachyOS-Tuning-Audit_Interior.pdf
