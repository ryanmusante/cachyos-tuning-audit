# Changelog

Changes to *CachyOS Tuning Audit* appear newest first. Entries describe the book and its test results at the indicated dates. The source files, test conditions and page numbers can change between editions. The [verification record](./README.md#verification-record) and [evidence limits](./README.md#limits-of-the-evidence) apply to the current files.

The book uses [Semantic Versioning build metadata](https://semver.org/#semantic-versioning-specification-semver) for print revisions and follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). A new book revision does not change the version of a companion program.

[Release guide](./README.md) · [Revision 25](#73130rev25---2027-01-01) · [Revision 24](#73130rev24---2027-01-01) · [Revision 23](#73130rev23---2027-01-01) · [Revision 22](#73130rev22---2027-01-01) · [Revision 21](#73130rev21---2026-12-31) · [Revision 20](#73130rev20---2026-12-30) · [Revision 19](#73130rev19---2026-12-30) · [Revision 18](#73130rev18---2026-12-30) · [Revision 17](#73130rev17---2026-12-30) · [Revision 16](#73120rev16---2026-12-29) · [Revision 15](#73120rev15---2026-12-28) · [Revision 14](#73120rev14---2026-12-28) · [Revision 13](#73120rev13---2026-12-28) · [Platform integration](#73120rev123---2026-12-27) · [Hardcover reissue](#73120rev122---2026-12-27) · [Four-file release](#73120rev121---2026-12-27) · [Revision 12](#73120rev12---2026-12-27) · [First hardcover interior](#73120rev4---2026-12-26) · [Original draft](#original-draft---2026-12-25)

## [Unreleased]

No unreleased changes.

## 7.313.0+rev.25 - 2027-01-01

**Revision 25 · Cover 16 · Ryan Musante · 208 pages · 287 bookmarks**

The 2 January 2027 correction keeps this edition number and case. Use the [current interior checksum](./README.md#verify-the-pdfs) to distinguish the corrected copy.

### Fixed

- The [verifier log reader](./README.md#check-a-verifier-log) checks a static generator failure against its adjacent detail row. The destination, return code and any fallback designation must agree. Page 151 shows how to count the pair once.
- Page 120 stops before launch when `HOME` is unexported or contains control characters. Page 124 explains how an invalid home can redirect log writes.
- The recovery and guest prompts on pages 181 and 185 use local, unexported variables and require a terminal. The recovery example now lists disk identities and resolves both UUID links before prompting. Pages 204 and 208 flag duplicate UUIDs. The mount check covers the full target tree.
- The examples on pages 181, 185 and 188 and both README log readers group each prompt with its checks. An unbracketed paste could feed part of the program to `read` and skip a safety check. Use a reviewed file with a terminal for replies.
- Page 188 checks the saved verifier status against its result and prints both. A successful read can still report a failed verification.
- Page 110 explains why the AMD-Vi capability flag alone cannot establish that PerfOpt is active. Page 178 identifies the particular virtual machine with Secure Boot disabled.
- Four symptom labels on page 66 now keep their tuning IDs together. Pages 205 and 207 distinguish text margins from the page rules.

### Changed

- Page 187 shows why a fully occupied logical CPU can appear as 3% load in a 32-CPU average. The index on page 203 points to the example. The [dashboard guide](./README.md#check-a-dashboard-capture) explains missing readings and the difference between display colors and the capture filter.
- Page 187 and the [dashboard guide](./README.md#five-field-tests) explain why a complete record can come from a different AMD card. The [source comparison](./README.md#historical-comparisons) now identifies the intermediate profiles behind Table 34.
- Separated touching serif letters in 48 text runs. Page 205 distinguishes the schematic case from the two physical reference scales.
- Updated the paired [PDF checksums](./README.md#verify-the-pdfs) and the verification record. The software baseline stays at 7.313.0. The book retains the same trim, spine and page order.

## 7.313.0+rev.24 - 2027-01-01

**Revision 24 · Cover 15 · Ryan Musante · 208 pages · 287 bookmarks**

### Fixed

- Ten printed Fish examples now check their inputs more closely. Page 120 rejects a home path that could split a checksum record. Page 180 checks for unexpected files, links and named pipes before reading the ISO payload. Page 184 stops if a memory or zram query fails.
- The dashboard example on page 187 starts the checked script through Bash. A read-only copy needs no change to its execute permission.
- The verifier reader now checks for a single kernel release, the order of the privilege checks and the agreement of phase summaries with the counted messages. Page 188 explains how a failed build can leave the PDF and summary out of sync.
- Page 153 separates three labels that some readers joined when copying. Cover 15 keeps the engineering line legible in both print and text selection.

### Changed

- Page 68 quantifies camera sampling error and shows how a pressure counter can change while the slowest frames still need investigation.
- The subject index now reaches all 14 worked cases and adds direct paths to the frame calculator and dashboard checks. Its 219 entries contain 900 page references.
- The README checks copied listings before parsing them, verifies generator inputs before copying and runs the C07 example from the verified text. It distinguishes a paired Bluetooth device from an active output.
- The software baseline remains 7.313.0. The paired PDFs retain the 208-page case dimensions and GRACoL output condition.

## 7.313.0+rev.23 - 2027-01-01

**Revision 23 · Cover 14 · Ryan Musante · 208 pages · 287 bookmarks**

The software version remains 7.313.0. Use the [current checksums](./README.md#verify-the-pdfs) for the two PDFs in this edition.

### Added

- Replaced the page 85 landscape with a vector chart of GPU time per frame. It explains when reconstruction can consume the time saved by shading fewer pixels.
- Added a [frame-time exercise](./README.md#replay-the-frame-example) for case C07. Move a single stall, compare the slowest frames and check elapsed time against the sum of the frame durations.
- Explained why the dashboard can retain a previous unit count, how a failed query can resemble a quiet journal and when a runtime mask changes the verdict. Clarified the speaker address, keyboard access hint and save-game checks.
- Added a [dashboard log check](./README.md#check-a-dashboard-capture) for the 15-field JSONL format. It reports gaps and missing readings before a reader filters the capture or compares it with a game.
- Added 13 bookmarks for terminology, five field tests, diagnostic capture, live recovery, backup provenance, P9 networking, telemetry and triage. Added entries for acronyms, the recovery ISO and KVM to the [subject index](./README.md#contents).

### Changed

- Redesigned the case around an original vector illustration of a processor and a landscape of timing peaks. The back plots the 240 intervals from the synthetic run on page 45. The labeled hardware view opens the book. The spine diagram on page 205 uses the case colors and diamond mark.
- Adjusted line breaks to keep measurements, device names and page references together. The Fish listings retain their original line breaks.
- Replaced old manuscript checksums with a timed dashboard example and four checks for misleading results. Pages 12–13 show how to compare the actual scripts with Table 03.
- Updated D02 to count the 76 distinct archives checked on 1 January. The printed digest comparison remains separate. Updated the public project review with the new ChromeOS release.
- The UMA examples on pages 176–189 separate the recorded 32G configuration from the memory budget at 96G. The second configuration has a nominal 32 GiB left before other reservations.
- Distinguished the rolling Proton build from the stable package on page 18. Updated the January EAC comparison and the memory pressure settings. Marked the older source line numbers on pages 96, 166 and 173. Page 165 now shows how to check a boot-entry parser with a known failure.
- Both README log readers check the file type, ownership, permissions, link count, lock and file identity before interpreting private data. They pass the entered path through a pipe.
- Separated the December signature record from the January retrieval on page 16. Updated the firmware comparison on page 64, explained the eight distinct pairs on page 95 and identified the board-specific question to ask about AMD-SB-7055 on page 175.
- Marked both the start time and duration of the longest frame on Cover 14. Retained the [208-page print geometry](./README.md#template-measurements) and the five remaining interior pictures.
- Clarified the limits of a successful bug-report capture, a timed telemetry run and a two-log replay. A valid summary can report a failed verification. No installation or print order is implied.

### Fixed

- Identified a [parser compatibility problem](./README.md#when-a-correct-boot-file-looks-empty) with BusyBox awk 1.37.0 and the current verifier. Repeated the 78 checks in D19 and the 36 cases in Table 32 with new fixtures. Corrected the 7.312.0 single-quote explanation and the reading references on pages 146–147.
- The hardware probe on page 113 now checks the power label, average and instantaneous reading used to interpret the dashboard on page 187.
- Page 180 stops before launching a VM if the ISO or a checksum file is empty, linked or inconsistent. It checks the digest producer as well as the comparison.
- Page 182 stops on a home path containing a line break and clears inherited tar options for the archive command. Page 187 quotes the temporary filename and clears the previous capture path before use.
- Page 185 keeps the P8 backup and manifest prompts local to Fish. Both route queries and explicit consent now precede the optional P9 requests in the guest.
- Page 181 explains why regeneration can delete the EAC entry without recreating it. Its second listing now includes nested backups on the system partition and preserves a failed boot menu query even when the disk scan succeeds. Page 188 checks the input metadata command, attachment count, summary shape and verifier mode. Updated the [listing checksums](./README.md#check-a-copied-listing) for all ten revised examples.
- The [copy check](./README.md#check-a-copied-listing) now ignores only ASCII spaces and tabs at the start of each line. Nonbreaking spaces copied into a command change its checksum.
- Preserved indentation during text extraction, aligned two chart labels and corrected lookup cues for the G-35 continuation and the reset diagram.
- Page 10 attributes the ZIP and ROM hashes to the BIOS guide. In D01, both release ranges now use the same scale. D07 has wider gaps between its 240 bars to keep individual intervals distinct in print.

## 7.313.0+rev.22 - 2027-01-01

**Revision 22 · Cover 13 · Ryan Musante · 208 pages · 274 bookmarks**

The base software version stays at 7.313.0. Page 12 identifies the previous interior. For the new files use the [PDF checksums](./README.md#verify-the-pdfs) and [order settings](./README.md#print-setup).

### Added

- Added five practical checks for input devices, save files, Steam Link delivery, Wi-Fi handoff and Bluetooth playback. Page 190 directs readers to pages 63, 65, 69, 116 and 161. The [project review](./README.md#public-project-review) records 27 source trees.
- Distinguished the three Revision 21 PDF pairs in the Revision 22 release guide. Identified the source of the older manuscript checksums and license statement.
- Added a [copy check](./README.md#check-a-copied-listing) for all 46 printed Fish listings, a separate profile generator and a stricter single-run verifier-log check. Page 105 calls out line breaks, code selection and write destinations.
- Added a worked comparison on page 165 showing how two comment edits added 2 and 10 bytes to the MangoHud file while retaining all 21 active directives. Page 179 distinguishes the 17 staged ISO files from the installed profile.

### Changed

- Replaced the page 85 road graphic with a new panoramic illustration, scaled input rectangles, exact pixel counts and aligned comparisons. Redrew the power scale, firmware timing and the two-report chart on pages 52, 90 and 188. Moved 31 captions below their figures. Added direct triage and reboot references to the running footer.
- Shortened four printed procedures. Pages 47 and 164 now pair focused snippets with full [README examples](./README.md#working-with-the-examples). Pages 116 and 119 favor route choice, key names and separate service outcomes. The command reference uses version checks where a live action would create logs or start a probe.
- Updated the dashboard source and checksum on pages 174, 186–187 and 190. Its display version remains 1.9.0 but the selected build follows 7.313.0. Page 161 uses Middleton 2.4.0 and separates transport readiness from audible playback.
- Revised the outside case, threshold legend, type and author panel. Preserved the full spread, orientation, QR destination, portrait and template dimensions. Recorded the current BIOS reference in the [license notices](./LICENSE).

### Fixed

- Distinguished the current two-input 14/14 comparison from the earlier three-input 21/21 report on pages 11, 153, 157, 188 and 207. The original installer log is missing. The CPU vulnerability still requires a host check.
- Corrected the firmware time spacing, systemd version boundary, journal detection caveat, firewall status checks, service query interpretation and recovery search scope. Separated dashboard logging failures from application exit status.
- Reconciled visible and copied code, the chart outline, source anchors and the test inventory. Simplified spacing in six Fish examples so PDF.js and PDFium preserve the same text as MuPDF and Poppler after indentation is removed. Pages 13, 18, 81, 95, 98 and 207 now identify the evidence available for this review, including five unavailable historical packages.
- Indexed the five field tests and added a dedicated ry-dashboard entry. On page 200, moved the literal `--` inside the line so readers that remove hyphens at line breaks preserve both characters. The quick-reference commands use Bash explicitly for dashboard checkouts without execute permission.
- Corrected the GPU, input, save, renderer and boot image references on pages 49, 63, 65–66, 125 and 142. Page 121 now identifies the packaged capture command, root requirement and package-list limitation.
- Strengthened the fixture and recovery checks on pages 164, 181–182 and 185. Page 188 now uses only the two available inputs. The examples check file types, protect private outputs and verify the KVM source before loading it.
- Brought the hardcover below 5 MB and kept the interior below 20 MB with native type and 300 ppi pictures. Rechecked the final geometry, ink, font embedding and PDF/X-4 output condition. Mixam processing and a bound proof remain open.

## 7.313.0+rev.21 - 2026-12-31

**Revision 21 · Cover 12 · Ryan Musante · 31 December 2026**

This digital proof retains 208 interior pages, 274 bookmarks and one continuous outside spread. Production approval remains open. Refer to [the PDF verification command](./README.md#verify-the-pdfs) and [Mixam setup](./README.md#print-setup).

### Added

- Integrated the *CachyOS Systems Audit* material on title-specific launch failures, snapshot recovery, filesystem status, device identity, USB4 authorization, firewall ordering, restart boundaries and evidence retention. Pages 4 and 204 lead to the [field addendum](./README.md#field-addendum) with 52 acceptance tests and 27 notes on probe results.
- Added an 85 W versus 120 W comparison on page 52. It gives six games, mean frame rates, available first percentiles and the share retained at 85 W. The source used earlier hardware. The text keeps its wall-power and simulation-progress caveats.
- Added an explicit change record on page 173 and four checks before deployment on page 174. The examples distinguish a useful baseline from a host result still requiring a controlled measurement.
- Added per-file comparisons for both sets of 16 software files and a [review of the 26 public projects](./README.md#public-project-review). The current book and the older recovery payload have different source requirements.

### Changed

- Consolidated repeated material to retain the chapter sequence, 14 worked cases, 35 figures, 22 engineering details and 34 numbered tables. Reconciled the main contents, table guide, captions, addendum, outline and index. Retained the native type specimens on page 206 and both physical scales on page 205.
- Separated fixed-refresh play, uncapped throughput, quieter operation, sustained power and streaming tests. Kept the experimental material on pages 59, 60 and 66. Rechecked the launch controls, frame statistics, audio, pressure and network examples on pages 35 and 39–85.
- Updated the firmware chapter for guide 1.14.6, the live ISO recovery boundary, offline KVM restore checks and telemetry handling. Preserved the 23 December observations as historical results and distinguished the October journal.
- Updated title matter, running stamps, the outside case, PDF Info and XMP, and the publication record on page 207. Preserved the author credit and license. Retained the history from the Revision 20 heading below without changing any of its bytes.

### Fixed

- On pages 11–12 and 207, distinguished the full 16-file software inventory from the 14 software rows and one BIOS guide row in Table 03. Page 12 gives the SHA-256 of the original Revision 20 interior.
- Clarified conflicting root options, the kernel argument boundary, repeated mount diagnostics, partial service output and recovery after an unsuccessful boot-image rebuild. Pages 136–146 and 208 distinguish pending changes from verified running state.
- On pages 151, 152, 160 and 174, documented a conflicting PASS and exit 4, an unscoped retry suggestion and duplicate health data from a single drive. Corrected the shutdown range to BR 1819–1904 on page 162.
- On pages 187–188, distinguished missing samples from measured zero and JSON object selection from whole-run validation. Preserved the check for integer exit values. Clarified output privacy and failures that leave a new PDF beside older JSON.
- Corrected text clearance on pages 38 and 163 and reviewed rule ends on pages 108, 109 and 135. Aligned the notes and brackets on pages 115, 140 and 183. Updated labels, chart dimensions, source ranges and checksum examples.

### Software reviewed

No companion code is distributed or modified in this publication.

- **ry-install and ry-verify 7.313.0.** The original 30 December UTC commits `9c9cd124` and `74695d31` remain comparison points. The book uses the 31 December trees `acadbc40` and `b0182fec` for current procedures. The later scripts contain 305 and 224 functions. They agree on 42 shared settings and 18 generated files. Two comments in file 17 account for the change from 6,314 B to 6,326 B.
- **gtr9-postboot-log-analysis 7.43.0.** Compared `443a1f28` with `4614cd0b`. Rechecked storage events, boot identity, time boundaries, missing fields, comparison totals and output handling. The earlier 7.42.0 report remains attributed to its original inputs.
- **Companion projects.** Confirmed BIOS reference 1.14.6 at `d642e574`, recovery ISO 7.312.0 at `eec5804c`, KVM guide 7.3.0 at `7ddbe833` and dashboard 1.9.0 at `7a587f9b`. The ISO continues to require the earlier 7.312.0 Fish pair.

### Print and distribution

- Resampled the original artwork to 300 ppi on each axis across all eight placements. Encoded the new samples and transparency mask with lossless Flate compression. The lower sample count removes some fine detail. Text and diagrams remain native.
- Reduced cyan on the small back-cover portrait rim from 89% to 88.8%. Preserved the GRACoL output profile, the 0.62 in spine, the two 0.20 in hinges, the 0.80 in wrap and the 0.125 in interior bleed.
- Kept a single five-file project root. The interior is 19,668,421 bytes and the hardcover is 5,307,986 bytes. The complete ZIP is below 25,000,000 bytes. Occupied text area measures 77.81% inside and 77.20% with the case included.

### Verification

- Verified the 45 printed archive digests and the detached signatures for 53 distinct signed archives. Kept the nine historical kernel images separate from the [eight-package comparison](./README.md#signed-kernel-packages--page-95). Rechecked the older 32-bit RADV dependency and the later library transition.
- Compared the final book and case to Revision 20. Two readers recovered 46 listings and 793 lines. Four Fish versions passed 368 syntax checks. The [verification record](./README.md#verification-record) gives case counts, repeated observations and remaining hardware limits.
- Both files passed explicit PDF/X-4 checks in proof-pdf 0.7.0 and PDF Oxide 0.3.82, independent object checks and the seven-page Mixam job template review. Repeated the release checks from a fresh ZIP extraction. The printer’s color conversion and bound proof remain unverified.

## 7.313.0+rev.20 - 2026-12-30

**Review draft · Cover 11 · 208 pages**

The software baseline remains ry-install and ry-verify 7.313.0 with gtr9-postboot-log-analysis 7.43.0. The four reference sources, the seven-page Mixam template and the license are unchanged.

### Fixed

- Corrected the analyzer page reference on page 5 and identified the Revision 19 interior by its full digest on page 12.
- Distinguished an absent shader-cache path from a different path on page 47. Clarified the timestamp limit and rounding on page 57. Made incomplete pressure samples return a nonzero status on page 67.
- Explained how repeated fstab errors and conflicting root options can escape individual checks. Distinguished source presence, boot-entry order and live checks on pages 23, 30, 38 and 139–145.
- Clarified scanner limits on pages 108–109 and 147, including hidden entries, quoted options, repeated keys and missing images. Documented the boot-file hooks that can run on unchanged bytes on page 135.
- Specified the image comparison boundary and the limits of service-mask and permission checks on pages 142–145.
- Tightened the log selection example on page 188 and described interrupted logs, partially updated outputs and exit status on pages 150–152. Corrected the dashboard format on page 174. Distinguished missing sensor values from zero and clarified the restore and connectivity checks on pages 183–187.
- Repositioned text on pages 38, 45 and 127 and removed obsolete underline strokes on pages 108, 109 and 135.

### Added

- Recorded the znver4 EAC 7.4.0-6 configuration on page 95. The [kernel comparison](./README.md#signed-kernel-packages--page-95) gives the package and embedded configuration digests for eight distinct signed archives.
- Added reproducible failure cases to the [verification record](./README.md#verification-record) and prioritized follow-up checks for boot records, analyzer outputs, verifier diagnostics and telemetry.

### Verification

The two PDF readers recovered the same 46 Fish listings. All 368 syntax checks passed across four Fish versions. The interior and case passed the local template comparison and two independent PDF/X-4 validators. The [release guide](./README.md#print-setup) records the alternate color-conversion result. A live workstation check, Mixam confirmation and physical proof remain outstanding.

## 7.313.0+rev.19 - 2026-12-30

**Review draft · Cover 10 · 208 pages**

This edition uses ry-install and ry-verify 7.313.0 with gtr9-postboot-log-analysis 7.43.0. The four reference sources, the seven-page Mixam template and the project license are unchanged.

### Fixed

- Distinguished the 23 December host capture from the 30 December source checks. Corrected the release that changed the optional XDNA comment to 7.312.0 on page 29.
- Dated the older 32-bit Radeon dependency on pages 17, 63–64 and 71. Added the newer build and its library requirement. Updated the EAC and firmware comparisons on pages 87 and 97–98.
- Explained when policy boost disables the global check, which wireless readings may go unchecked and how an unavailable disk affects the ext4 result. Clarified the package database path, free-space checks and backup precedence.
- Corrected capture and rescue references. Distinguished the ISO’s pinned 7.312.0 pair from the current scripts and clarified when the static payload digest is checked.
- Revised the guidance on log selection, partial dashboard captures, analyzer comparisons and the KVM restore procedure. Preserved dated examples and corrected related index entries.
- Removed 57 stray underlines, shortened four reference underlines and aligned the affected captions. Adjusted light row tints on page 190. Preserved the illustrations, cover design and page order.

### Verified

- Matched all 16 supplied software files to the pinned Git objects. Compared the eight 208-page editions from Revision 12 through Revision 19 and checked the two earlier embedded manuscripts.
- Repeated the generator, configuration, recipe and frame-time tests on four Fish versions. Two used an isolated CachyOS userspace. Both PDF readers recovered the same 46 Fish listings after indentation normalization.
- Checked the interior and hardcover against the supplied template and ran two local PDF/X-4 validators on each file. See the [print record](./README.md#print-setup) for ink coverage and the [verification record](./README.md#verification-record) for test limits.

## 7.313.0+rev.18 - 2026-12-30

**Review draft · Cover 9 · 208 pages**  
The software baseline remains ry-install and ry-verify 7.313.0 with the post-boot analyzer at 7.43.0. This edition separates tests made on these versions from prior host observations and older companion requirements.

### Fixed

- Corrected verifier references on pages 62, 116 and 122. Restored the distinction between a failed Vulkan inventory and a failed package-candidate inventory on page 138.
- Clarified fallback entry coverage, unreadable entries, empty UKI assignments and the limits of comparing a boot-root image to its package on pages 32 and 142–143.
- Expanded the preset inspection on page 107. Corrected the ISO preview on page 180 to use separate 7.312.0 sources. Updated the user-file backup example on page 182 to handle absent files and symbolic links.
- Replaced a fixed analyzer comparison ceiling with observed counts. Updated source references, the reader chart, joined-log cases and platform examples. Preserved the earlier 23 December host record.
- Converted small dark mixed-ink labels to K only on 22 pages. Preserved the illustrations, typefaces, cover layout, trim size and page order.

### Added

- Repeated the historical patch comparison and checked both early PDF attachments against the source manuscript. Compared text and numerical changes across seven 208-page editions.
- Compared selected Arch firmware packages against upstream images and rechecked the six manual citations on page 206. Five manuals were available for fresh type measurements.
- Added fixture tests for log parsing, boot-entry limits, ISO pairing and the revised commands. Rechecked all printed Fish listings with two readers and two Fish versions.
- Ran two PDF/X-4 validators on the interior and case spread independently. The evidence package records each result. Final printer conversion, digital proof and physical copy remain pending.

## 7.313.0+rev.17 - 2026-12-30

**208 pages · 274 bookmarks · Cover 8 · Review draft**

### Added

- Pages 20–23 and 138 explain how an interrupted package replacement can leave an incomplete record or a missing successor. The recovery sequence checks the installed package before repairing the boot entry.
- Pages 32 and 141–146 distinguish entry coverage, image consistency, failed probes and silent drift. The new guidance covers kernel trees, image comparison limits, Wi-Fi adapters and resolver state.
- Pages 23 and 188 distinguish a successful analyzer exit from agreement, an open comparison from a match and brief output from removal of attached logs.

### Changed

- Pages 1–13, 20–23, 120–126, 163–166, 174 and 188–190 align release numbers, source locations, file hashes, charts and reproduction commands with the three audited archives. The recovery ISO retains its independent version.
- Pages 101, 106 and 123–146 clarify driver choices, filesystem journals, single-file hooks, startup tools, missing package files and service checks. The default 18-file output remains 6,314 bytes.
- Pages 152–162 retain the earlier workstation capture. Pages 163–174 and 207 identify which checks were repeated. The subject index, page stamps, outline, print record, panels, spine and metadata now use the new edition where applicable.

### Removed

- Replaced superseded script digests in visible listings and their copyable text. Retained earlier identifiers where they identify historical evidence.
- Removed the implication that a clean narrow probe establishes kernel image integrity or that a brief report is safe to distribute.

### Verification

- Two readers and two Fish versions passed the listing checks. Isolated generator and analyzer tests, digital geometry and color measurements are documented in the accompanying evidence package.
- Dedicated PDF/X-4 preflight remains outstanding for each PDF. Confirm the printer workflow and review a physical proof before approving production.

## 7.312.0+rev.16 - 2026-12-29

**208 pages · 274 bookmarks · Cover 7 · Software baseline 7.312.0**

### Corrected edition

- Pages 10–12 clarify the graphics reservation, script names and manuscript evidence. Page 12 identifies the preceding Revision 15 interior by its SHA-256. Pages 18, 29 and 33 correct query status checks, the blacklist history and the distinction between a failed command lookup and a successful installer helper.
- Pages 41–67 distinguish the wireless firmware update, identify the correct CPPC discussion, exclude future-dated cache entries and align the 25 ms rule and 60 Hz callout. Page 57 validates the version and separator lines, normalizes borderline products and uses a timestamp limit compatible with BusyBox awk. Page 67 rejects duplicate pressure totals and malformed uptime fields.
- Pages 61, 64 and 93 clarify when network tuning applies, what a package query can establish and which settings belong to the selected profile. Page 106 explicitly selects the external `realpath` for compatibility across Fish installations. Pages 108, 118 and 120–121 discard failed lookups and distinguish the user service manager from the system manager. Pages 136, 164 and 166–167 explain the limits of shared validation and tighten temporary-directory checks.
- Pages 148 and 188 distinguish pairing, parser success and report agreement. The command on page 188 now checks the sequence of events and the operating mode in both logs before invoking the analyzer. A combined log could previously produce an apparently clean report. Pages 165, 170, 199 and 207 separate the current test counts from earlier results.
- Pages 176–180 distinguish firmware fields and defaults, explain the effects of `--force` and require the complete 26-entry payload manifest. Page 182 checks the three managed user paths before archiving and preserves links even when the environment requests dereferencing.
- Pages 183–185 separate offline and restored VM networking, correct the scope of backup permissions, improve the memory chart and check for a separate trusted manifest. Check guest resources independently. A proxy can check a CONNECT destination without seeing the encrypted request.
- Pages 186–190 address executable permissions, stale capture paths, numeric telemetry, report options, reset timing and command failures. The engineering detail guide now follows the working-directory note.
- The cover identifies the assembly as an illustration. Pages 11, 44, 52, 125 and 205 correct displaced citation rules. Pages 101, 113, 181, 186 and 187 separate touching characters. Pages 162 and 188 refine chart labels. The bookmarks for G-23, Figure 32 and the engineering detail guide follow the printed material. The index and reading shortcuts now point more directly to the relevant tests.
- Pages 205–207 clarify print scaling, the PDF declaration, the type measurements and the limits of the verification record. The [release guide](./README.md#verification-record) documents the package, software, historical and production checks.

### Initial Revision 16 changes

- Page 57 reads the refresh rate without awk escape conversion. It rejects a repeated system header, blank system data and a malformed version line. Pages 165 and 207 give the new synthetic test counts.
- Page 180 checks the name and digest of the ISO selected for QEMU. The previous command could validate a different file named by the sidecar. Page 181 uses one field separator in the file inventory for consistent copying.
- Pages 187–188 verify script hashes before execution, check capture status and guard existing report outputs. Page 187 uses a neutral power label because the log alone cannot identify a PPT channel.
- Pages 155–156 explain how a skipped CPU probe is recorded and why a token set can miss a boot option placed after the double dash. Page 207 attributes the two-log replay to the earlier edition.
- Page 164 sets the Fish umask variable directly, stops on error and explains the generator’s limited UUID check.
- Page 176 distinguishes automatic power controls from the manual thermal setting and 90 °C default. Page 184 uses GiB consistently in the VM memory chart.
- The case and page 1 label the cooling fins without inferring an exhaust direction. Page 186 clarifies the schematic and sensor labels. The outline titles for pages 184 and 186 follow the revised captions.
- Figure 08 on page 41 points to the G-20 explanation on page 48. Page 205 specifies when the 240% ink target applies.

### Verification

- Rechecked the four publication commits, pinned sources and historical generator output. Reproduced the 24 profile trials and expanded the unprivileged file comparisons to 216 cases.
- Checked code extraction, syntax, synthetic inputs, page geometry, rendered differences and the supplied Mixam spread. The [release guide](./README.md#verification-record) separates these results from historical records and lists the remaining proof requirements.

## 7.312.0+rev.15 - 2026-12-28

**Historical verification and corrections · 208 pages · 274 bookmarks · Cover 6**

### Fixed

- Pages 2, 11–12, 162 and 207 identify three skipped probes, distinguish both early drafts, record the Revision 14 interior digest and clarify which bug report lines continue earlier entries.
- Pages 44, 74 and 203 distinguish the fixed graphics reservation from the TTM threshold that triggers memory reclaim. Page 53 gives the resolution and FSR version used for AMD’s timing estimate.
- Pages 57 and 165 add numeric checks for telemetry columns 3–15 and report valid and malformed inputs separately. A trace with invalid telemetry could previously pass the frame-time test.
- Pages 86, 107–108 and 121 clarify the search path for boot images, pipeline exit codes, Linux boot entry selection and failed prerequisites.
- Pages 124–125 clarify how the installer handles repeated path options and correct source line references. On page 127, 502 of 6,314 bytes rounds to 8.0% at one decimal place.
- Page 164 includes the exit constants in the extracted generator code. Without them a missing UUID could return success. The revised fixture returns 12.
- Pages 174–178 and 189 identify both obsolete repository links and distinguish board revisions and firmware branches. Page 175 gives the number of indexed forms and documented inputs. Page 178 shows why a control’s numeric ID alone cannot identify its function across firmware versions. Removed the unsupported port diagnosis and reset instructions.
- Pages 182 and 184–185 clarify where to find recovery copies and how to preserve symlink targets. The 7.3 restore example requires a firmware manifest. An older 7.0 backup may pass with a warning.
- Page 187 documents the dashboard’s fallback order and distinguishes MangoHud’s combined APU display from its VRAM-only log field.

### Verified

- Compared all four available repository commits with the local editions. Recovered two earlier drafts, reversed and reapplied both archived patches, and replayed historical generator tests. See the [historical comparisons](./README.md#historical-comparisons) for the earlier generator results.
- Rendered all 208 pages and the case spread. Checked the revised layouts against the preceding edition, including margins, embedded type, charts, bookmarks, copied code and print dimensions. Refreshed the PDF digests in the [release guide](./README.md#verify-the-pdfs).
- Corrected the historical count of boot comparisons and removed links that sent readers from old revision headings to the current PDFs. The original five archive paths and license text remain unchanged.

## 7.312.0+rev.14 - 2026-12-28

**Replaying the host audit and checking the printed commands · 208 pages · 274 bookmarks**

### Evidence and interpretation

- Matched the 353,540-byte manuscript to the digest on page 11 and verified the length of the 128-page draft. Page 12 identifies the previous interior by its SHA-256 digest.
- Replayed the recovered verifier log and bug report with analyzer 7.42.0. All 14 available comparisons agreed. The seven installer comparisons still require the missing installation log. Pages 153, 155, 188 and 207 distinguish the two runs.
- Reconciled the 330 OK records with the 327 passes and the 335 result rows. Clarified how the analyzer checks CPU vendors and how truncation beyond 4,096 characters can hide missing boot options.
- Limited the backup finding to the five targets checked. Distinguished observed timestamps from the inferred reboot.

### Commands and practical checks

- Compared Steam and Mesa cache paths without printing either value. Expanded the manager environment checks and clarified how version mismatches affect the package report.
- Checked the frame log header, rejected malformed preambles and added an upper bound for exact integer timestamps. Kept the original calculator results separate from tests of the revised code.
- Tightened the profile reproduction and ISO payload checks. Added read-only filesystem checks before recovery, reviewed saved boot entries and specified the order for unmounting the EFI partition and root.
- Corrected firmware setting names and defaults, the VM loopback ports, sensor fallbacks and telemetry examples. Required a nonempty recording before summarizing samples.

### Layout and production

- Added Figures 32–35 to the illustration guide and bookmarks for all three Chapter 12 charts. Identified conceptual drawings and removed unverified component pointers from Figure 32.
- Rebuilt the companion command table with larger type and separate rows for multi-line examples. Rechecked all bookmarks, text extraction, page margins and the cover QR code.
- Compared the two PDFs with the US Mixam hardcover template for the specified case and paper. The [verification record](./README.md#verification-record) lists reproducible results and remaining limits.

## 7.312.0+rev.13 - 2026-12-28

**Technical corrections and hardcover proofing · 208 pages · 271 bookmarks**

The software baseline remains 7.312.0. The following results describe Revision 13. The [verification record](./README.md#verification-record) describes the latest edition.

### Technical corrections

- Pages 10–11, 44 and 53 distinguish processor specifications, the owner’s power profile and historical source records. The board illustration now separates the two CPU chiplets from the shared memory pool.
- Pages 78–81 make the paired render-scale results easier to read. The run 1B peak rounds to 62.0 ms, consistent with the 61.958 ms value in the run table.
- Pages 89, 126, 153, 156 and 168 clarify NVMe permissions, use `SYSCTL_VALUES`, distinguish the 16-token set from the analyzer’s 21 comparisons and correct the trial description.
- Pages 174–178 and the index separate the 1.13.0 guide revision from the firmware identifier. The fan chart distinguishes CPU thresholds from hidden channels. The new reset guidance identifies which values still require a check in Setup.
- Pages 179–182 identify the pinned upstream ISO tree, correct the checksum and VM boot examples, and start recovery with read-only checks. The repair sequence preserves the package lock and warns about boot entries that may be removed during regeneration.
- Pages 183–190 distinguish the offline KVM baseline from the optional P9 restore. The memory graphic uses proportional segments. The troubleshooting table separates QEMU transport from the HTTP proxy. Telemetry and report examples use the fields and options in the pinned scripts.
- Pages 191 and 202 update the reference guides. Pages 205–207 separate the tests rerun for this edition from earlier findings.

### Typography, artwork and printing

- Set the main body style at 10 pt on its existing baselines. Raised the smallest labels to at least 7 pt. Adjusted chart spacing and the contrast of hardware callouts and sensor labels.
- Redrew the processor, fan and report diagrams as vector artwork. Preserved the embedded CMYK illustrations, existing page order, bookmarks and mirrored margins.
- Updated the PDF revision metadata, running dates, selected bookmark titles and text used by PDF readers for copying commands.
- Compared both files with the Mixam US template for 208 Letter pages on 80 lb Satin Text, adhesive case binding and a printed matte case. The template confirms a 0.62 in spine and a 19.62 × 12.60 in outer spread with wrap.
- Refreshed both [PDF checksums](./README.md#verify-the-pdfs) and added a [source table](./README.md#selected-technical-sources). The five original paths and the license text are unchanged.

### Verification limits

The review used pinned source files, upstream references, isolated fixtures, page rendering and PDF structure checks. It did not reproduce the reference computer’s historical state. The archive contains neither the original host logs nor the historical firmware export. A physical proof and printer acceptance remain separate steps.

## 7.312.0+rev.12.3 - 2026-12-27

**Platform integration and hardcover artwork · 208 pages · 271 bookmarks**

### Added

- Replaced the bibliography on pages 175–190 with an operations and recovery guide. The chapter draws on [gtr9-pro-bios-reference](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/b371e772a89245dfcc54bef5e1958848ed281415) `1.13.0`, [cachyos-gtr9-iso](https://github.com/ryanmusante/cachyos-gtr9-iso/tree/eec5804cbc15d136fc105981e168574e12a04e92) `7.312.0`, [cachyos-kvm-configuration](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/7ddbe8337e4c558c00c2282390a55ffe041d91a4) `7.3.0` and [ry-dashboard](https://github.com/ryanmusante/ry-dashboard/tree/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b) `1.9.0`.
- Added four CMYK illustrations of the hardware, three charts, a map of seven repositories and eight Fish listings. The diagrams are illustrative. Confirm component locations on the actual board.
- Expanded the outline to include the operations sections and Figures 32–35. Set page labels to match the printed numbers.

### Changed

- Revised the chart scales, labels and line contrast. Corrected CMYK image polarity in Figures 32–35. Updated the software notices in the license.
- Revised guidance on backup paths, boot entries, command exit codes, installer hooks and the analyzer. Later revisions correct the sysctl variable name, boot comparison count, firmware coverage and recovery sequence.

### Historical clarification

The original entry described a contrast target. Its measurements do not establish WCAG conformance. The [current verification record](./README.md#verification-record) identifies the checks performed on the supplied files.

## 7.312.0+rev.12.2 - 2026-12-27

**Hardcover reissue · Revision 12 · Cover 3 · Five files**

### Added

- Restored the hardcover spread as `CachyOS-Tuning-Audit_Hardcover.pdf`. The back cover, spine and front cover form one continuous sheet.
- Added a [two-file checksum test](./README.md#verify-the-pdfs) and revised the [print instructions](./README.md#print-setup) to cover page count, spread placement, spine width and proof review.

### Changed

- Renamed the 208-page interior from `CachyOS-Tuning-Audit.pdf` to `CachyOS-Tuning-Audit_Interior.pdf`. That reissue preserved the corrected four-file interior prior to the platform integration update above.
- Reorganized the README around reading, reproducing a check, verifying the files and printing the book. Expanded this history back to the original 128-page draft.
- Kept `README.md`, `CHANGELOG.md` and `LICENSE` alongside the two PDFs. The separate production audit log remains outside the archive.

## 7.312.0+rev.12.1 - 2026-12-27

**Four-file release · Revision 12 · Corrections on 14 pages**

### Added

- Introduced the GitHub reading guide, a changelog and a license with separate notices for the companion software and BIOS reference.

### Changed

- Distinguished the 26 December package snapshot from the 27 December mirror update. The later `znver4` listing showed EAC kernel 7.4.0-6. Pages 17 and 175 preserve the earlier 7.4.0-3 result alongside the update.
- Clarified the refresh-rate input to the CSV validator on page 57. Used a visible `*` before each filename in the checksum examples on pages 120 and 165.
- Described the 21 comparisons in the post-boot report. A later source review established that the 16 boot tokens form one set comparison. Rebuilding the report reused the same boot evidence (page 153).

### Removed

- Omitted the separate hardcover spread and production audit log from this release. The single PDF was named `CachyOS-Tuning-Audit.pdf`.

### Fixed

- Directed readers to Table 03 on page 12 for script digests and section 7h on page 120 for the procedure. Corrected the references on pages 58 and 89 to match Table 08 on page 16.
- Corrected searches that could skip a linked home directory, kernel module tree, preset, configuration file or module configuration directory (pages 55, 107 and 111).
- Matched the copied text to the printed Fish expression and checksum commands on pages 107, 120 and 165.
- Distinguished the first wireless interface used for the peer-to-peer check from the first Wi-Fi row used for the power-saving check (page 144).
- Kept the SSD capacity and unit together and identified `none` as the I/O scheduler value (page 160).

## 7.312.0+rev.12 - 2026-12-27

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

**107-page proof and 128-page draft**

### Added

- Established the audit of CachyOS on the Beelink GTR9 Pro v2.2, including the installer, verifier, 40 gaming candidates and 18 managed configuration files.
- The 107-page proof has 108 bookmarks. The 128-page draft has 117 bookmarks and eight full-page figures. Both embed the identical 353,540-byte manuscript and contain 84 text fields and seven checkboxes.

---

**Historical sources**

The earlier entries summarize saved layouts, revision notes, release archives and reports. The saved layout and the checksum on page 11 of Revision 2 document the 154-page edition. The original 154-page PDF was unavailable for a fresh comparison.

[Unreleased]: https://github.com/ryanmusante/cachyos-tuning-audit/commits/main
