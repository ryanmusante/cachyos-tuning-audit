# CachyOS Tuning Audit

**Ryan Musante · 7.313.0 · 31 December 2026 · Cover 12**  
Beelink GTR9 Pro v2.2 · CachyOS · 208 pages · **Work in progress**

[Read the book][interior] · [View the hardcover][hardcover] · [Print setup](#print-setup) · [Verify the PDFs](#verify-the-pdfs) · [Changelog](./CHANGELOG.md) · [License](./LICENSE)

The installer can leave all 18 managed files unchanged and still rebuild the images that start the machine. Follow a setting from the installer to the active system, then check which failures can escape a successful verification.

The book follows three results that can look reassuring at first. The expected root UUID may appear beside a conflicting value (pages 30 and 38). A boot entry can contain every expected key and still lack an initrd (pages 108–109). A new report PDF can sit beside an older JSON summary after a write failure (pages 151–152 and 188). Each example shows what to check next.

**Before restarting**, read the decision table on page 189 and the checklist on page 208. If the installer reports exit 4 or a boot step remains unresolved, stay in the working session. Compare the package record, module tree, mounted boot partition, kernel image and boot entries. Preserve any custom entries before regeneration.

**Audit paused.** This checkpoint is for reading and resuming the review. Page 60 compares five per-game choices, including a quieter 30 fps trial and an uncapped throughput test. These are experiments for the target system. No performance gain has been measured on the workstation.

**Hold printing.** Final content review, PDF/X-4 validation, ink measurements and alignment checks against the Mixam template remain open. See the [checkpoint record](./CHANGELOG.md#unreleased) for the work still required.

For a symptom, start with the 14 worked cases on page 7. For the release changes, see pages 20–23 and the [change record](./CHANGELOG.md#unreleased). The 23 December workstation results on pages 153–162 predate the releases reviewed here.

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
| 163–174 | Reproduce the profile trials and track changes across companion projects. |
| 175–191 | Identify the firmware branch, plan a live ISO recovery, check the KVM baseline and read telemetry. |
| 192–204 | Find a command, setting, file or symbol in the index. |
| 205–208 | Check print dimensions and type specimens, review the evidence and decide whether to reboot. |

## Reference platform

The owner reports a v2.2 workstation with a Ryzen AI Max+ 395, Radeon 8060S graphics, an XDNA 2 NPU and 128 GB of LPDDR5X-8000 memory. The recorded network devices are two Realtek RTL8127 Ethernet controllers and a MediaTek MT7925 wireless adapter. The 32 GiB graphics reservation and 85 W power profile are owner selections. Confirm the values in firmware setup before interpreting memory or power readings. The cover and the drawings on pages 1, 175, 179, 183 and 186 are illustrations. Do not use them to locate components. Use the board identifiers on page 175 to confirm the hardware before maintenance.

### Pinned sources

Each project link identifies the commit used in the book. For a reproducible comparison, select the commit even if a release tag has the same version number.

| Project | Version and commit | Evidence |
| --- | --- | --- |
| [ry-install][install] | 7.313.0 · `9c9cd124` | Installer, generated files and hooks |
| [ry-verify][verify] | 7.313.0 · `74695d31` | Expected files, static checks and runtime checks |
| [gtr9-postboot-log-analysis][analyzer] | 7.43.0 · `443a1f28` | Input requirements and report comparisons |
| [gtr9-pro-bios-reference][bios] | 1.13.0 · `b371e772` | Firmware tables, board branches and the 100-page manual |
| [cachyos-gtr9-iso][iso] | 7.312.0 · `eec5804c` | ISO preparation and recovery |
| [CachyOS-Live-ISO][upstream] | `8881bd4b` | Upstream build tree used by the setup script. The [companion fork][liveiso] also contains this commit. |
| [cachyos-kvm-configuration][kvm] | 7.3.0 · `7ddbe833` | Offline baseline, disposable restore and optional proxy |
| [ry-dashboard][dashboard] | 1.9.0 · `7a587f9b` | Interactive panels and recorded telemetry |

The first three projects supply the software baseline for this edition. All 16 supplied files matched Git objects at the pinned commits on 31 December 2026. Compare the principal file hashes on page 12 before running a local copy. The other projects have independent versions. In particular, the recovery ISO remains at 7.312.0.

The firmware chapter cites BIOS guide 1.13.0 so that page numbers and hashes refer to a single edition. The guide and installed firmware identifier `GTRPRPI1001C` serve different purposes. An earlier review also compared [guide 1.14.0](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/d8aed5cf553e49c7b742979f107043b0f0a1e875). Confirm the board branch and vendor instructions before considering an update.

Edition 18 reported that the [archived setting catalog](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/427d10061d1fd48dfbab573d04f07697d919a900/GTR9Pro_Audit.html) and both guides agreed on 918 prompt, type and option sequences. A matching entry cannot establish which options a specific board exposes. For graphics memory, page 44 follows the [Linux 7.4 parameter declaration](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L309) and [driver code](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.c#L2212-L2216). That driver version accepts `amdgpu.gttsize` with a deprecation warning, despite the removal claim on page 98 of guide 1.14.0.

## Print setup

The supplied seven-page Mixam US template for this order is the dimensional reference. The earlier order setup records 28 December 2026, a quote for 10 copies, **Professional Photo Quality Books** and **Adhesive Casebound**. This review used the template locally. No artwork was submitted.

| Setting | Template and supplied artwork |
| --- | --- |
| Book block | Left-bound US Letter, 8.5 × 11 in portrait. Print 208 pages in color on both sides of 104 leaves of 80 lb Satin Text. |
| [Interior][interior] | 16,134,584 bytes. Supply 208 single pages in reading order. Page 1 goes on the right, page 208 on the left. |
| Interior bleed | 0.125 in per side. The file is 8.75 × 11.25 in. The template displays 0.13 in after rounding. Its body pages measure 630 × 810 pt. |
| Interior clear space | The template asks for 0.50 in at the binding edge and 0.25 in elsewhere. The book requires at least 60 pt (0.83 in) and 36 pt (0.50 in) from trim respectively. |
| Case | Full-color printed case, matte lamination, unprinted stock white endpapers and no dust jacket. |
| [Hardcover][hardcover] | 8,104,292 bytes. One continuous spread, back on the left and front on the right. Use the outer spread on template page 6 to check alignment. |
| Spine and hinges | The span before wrapping is 8.50 + 0.20 + 0.62 + 0.20 + 8.50 = 18.02 in. Each 0.20 in hinge sits outside the 0.62 in spine. |
| Wrap and clear space | A 0.80 in wrap on all four outer edges brings the file to 19.62 × 12.60 in. Keep panel text at least 0.60 in from the spine and 0.25 in from outer trim. |
| Type and images | Atkinson Hyperlegible Next main text at 10 pt, Atkinson Hyperlegible Mono for code and Source Serif 4 headings. The smallest interior labels are 7 pt. The minimum picture resolutions are 309 ppi inside and 307 ppi on the case. |

Both PDFs declare PDF/X-4 and retain the embedded GRACoL2006_Coated1v2 CMYK profile. The assembly drawing on page 1 and the case now uses 1,800 × 2,400 pixels, about 411 ppi. Resampling reduced the original detail. The new image and its mask use lossless Flate compression. Other placed pictures retain their original streams.

The project limits total ink to 240%. In earlier tests, converting to a different press profile raised peak coverage to 293.73% inside and 294.12% on the case. Those measurements describe a conversion. Confirm the intended output profile and separations with Mixam before approving any processing.

The [Mixam US upload guide][upload] recommends PDF/X-4. The optional [Adobe preset](https://d1e8vjamx1ssze.cloudfront.net/joboptions/mixam-single-pages-color.joboptions) linked from [file setup](https://mixam.com/support/filesetup) specifies PDF/X-1a:2001 and disables transparency. Do not apply that preset to these PDFs. Confirm acceptance for this exact job and repeat preflight for any transformed files.

| Check on these files | Interior | Hardcover |
| --- | --- | --- |
| Page inventory | PASS · 208 pages | PASS · one spread |
| Final Mixam geometry and clearances | UNVERIFIED | UNVERIFIED |
| Final profile-preserving ink checks | UNVERIFIED | UNVERIFIED |
| PDF/X-4 with proof-pdf and PDF Oxide | UNVERIFIED | UNVERIFIED |
| Printer approval and physical proof | UNVERIFIED | UNVERIFIED |

The earlier files had separate preflight reports. After the audit resumes, repeat the digital checks on the final PDF hashes and again on the extracted archive.

### Before approving a print run

1. Recreate the order in the [calculator][quote]. Download the [template for the final specifications][upload]. If the spine, binding or trim differs, stop and adjust the artwork. Keep the template out of the print files.
2. Supply the interior and the [outside cover spread][setup] separately at 100% scale. Check that the cover spans both boards and the spine. Avoid adding a second bleed, printer marks or blank pages.
3. Review all 208 pages and the cover in the [Mixam proof][proof]. Inspect spine centering, hinge alignment, the back panel, QR code, page order and any upload warnings.
4. For a bound sample, measure the 1 in and 50 mm scales on page 205. Read the type samples on page 206 at actual size. Inspect diagrams, pale rules, shadow detail and small reversed text under normal reading light.
5. Keep the [license and notices](./LICENSE) with each copy. Supply them separately to preserve the 208-page count.

## Verification record

### 31 December checkpoint

The installer and verifier tests used isolated functions and disposable fixtures. Each of eight Fish and Awk combinations ran 1,373 program and fixture cases plus 12 repeat controls. The 11,080 observations include cases where a known failure escaped detection. The tests did not run a full installer or change the workstation.

The 144 dpi comparison of the 208 pages and the case found no differences outside the recorded edit areas. The navigation scan counted 274 bookmarks. The new reference from page 142 to page 87 still needs manual review. A separate review of sources, printed commands and final preflight remains open.

### Earlier test record · 30 December 2026

The following results and package comparisons describe the earlier book. They provide a baseline for checking the current files.

The tests used isolated functions, disposable files and synthetic logs. The portable runs used Fish 3.6.0 and 4.0.2 with mawk. A rootless container used files from the [CachyOS Distrobox image](https://github.com/CachyOS/docker) with GNU Awk 5.4.2. The container ran the image’s Fish 4.9.3 and, separately, a signed Arch build of Fish 4.10.0. Both shared the test host’s kernel.

The source image was `cachyos/distrobox` for Linux x86-64. Its manifest digest was `sha256:4536f16b7f6b59e336e4893a55f8c9c346291cd4c103842f2292c47c03495a8b`. The container used a subset of the image with read-only system files. These runs did not boot CachyOS, run the full installer or exercise the workstation’s hardware.

| Test | Earlier evidence |
| --- | --- |
| Software | The Fish pair grew from 7,914 to 8,120 lines. The installer has 303 functions and the verifier has 222. All 42 shared configuration constants agree. |
| Configuration | The installer and verifier generated the same 18 default files in 7.312.0 and 7.313.0, totaling 6,314 bytes per tree. Each shell passed 432 file comparisons in 24 trials. All 18 printed reference blocks matched after restoring wraps and blank lines. |
| Failure handling | The four shells each ran 82 validation controls, 216 file checks and 40 boot-entry cases. Two shells also ran 45 cases each for ext4, wireless state, CPU boost and recovery copies. Page 144 explains why the ext4 success message can be misleading. |
| Reproduction | The 57 printed lines on pages 164–165 reproduced both digests on all four shells. Each shell accepted the valid input and stopped on nine simulated faults. The earlier pair passed the same tests with its own source digests. |
| Fish | MuPDF and Poppler recovered the same 46 listings and 792 lines after normalizing leading indentation. All 368 syntax checks passed across four Fish versions. Only selected commands were executed in isolation. |
| Frame times | Each shell accepted 172 valid traces and rejected 151 invalid inputs, for 1,292 cases across both awk implementations. The 6,228 runs on page 165 belong to Edition 16. These synthetic cases test arithmetic and input handling. |
| Analysis | Analyzer 7.43.0 passed 67 reader cases. Synthetic logs yielded 14 matches for two inputs and 21 or 22 for three. A separate example matched 13 of 13 with a timing check still open. Read stderr and the findings before relying on exit 0. Use `--no-attach` and inspect text and metadata before sharing. |
| Navigation | 208 pages, 274 bookmarks, 14 worked cases, 35 numbered figures, 22 engineering details and 34 numbered comparison tables. The QR code resolves to the printed [author URL](https://ryanmusante.com/). |

### What the extra tests found

| Where to look | Result and next check |
| --- | --- |
| Paths and pressure · 47, 67 | Four Fish versions ran 80 cache comparisons and 60 pressure samples in total. Missing or empty paths give `Unknown`. `Same` compares the strings only. If a pressure input fails, the block now returns a nonzero status even when the last file is readable. Read `$status` immediately. |
| Mounts and boot entries · 23, 30, 38, 108–109, 139 | In 156 cases across two shells, the tests covered fstab diagnostics, kernel options, silent permission probes and the printed scanner. Repeated diagnostic text can conceal an extra mount fault. A UUID anywhere in the source can satisfy the presence check. Compare the active device with the final root before `--`. Check the image paths separately. |
| Kernel images and masks · 142–143 | In 40 additional cases, the verifier missed a changed byte at offset 511 and detected one at 512. It also accepted a matching prefix with an extra trailing byte. Compare the whole file and its length. If the unit query fails, an empty mask list proves nothing. |
| Log selection · 150–152, 188 | Nine report builds exercised the comparisons. The page 188 filters ran through 200 jq evaluations and 12 paired Fish tests. A valid header and footer establish the shape of a run. Check the machine, boot, timestamps and findings separately. If a write fails, compare both output files with the intended inputs before sharing. |
| Recovery and telemetry · 183–187 | The KVM self-test parsed 75 listings under each of two Fish versions. A late restore failure can leave a guest registered. Check the domain list before trying again. Twelve dashboard writer tests distinguished absent readings from zero and checked CSV and JSONL output. |

These are controlled cases. A passing test can reproduce a missed diagnostic. It does not establish that the next boot, restore or recording will succeed.

### Rechecking the earlier editions

- **Recovery media.** The ISO at `eec5804c` accepts the exact 7.312.0 pair at `82d7513c` and `b179ac76`. Its version check rejected 7.313.0 and both mixed pairs in the fixtures. Use separate checkouts for pages 120 and 180. The hashes on page 189 identify three independent files.
- **Kernel checks.** A fallback can count toward entry coverage while the full verifier still requires a non-fallback Linux entry. An unreadable entry can suppress the coverage test. Compare the actual boot path to the packaged kernel. A damaged nested copy can escape the boot-root comparison on page 142.
- **Firmware.** The 30 December check matched six unpacked files from the [CachyOS AMDGPU](https://cdn77.cachyos.org/repo/x86_64/cachyos/linux-firmware-amdgpu-1:20261224-3-any.pkg.tar.zst) and [MediaTek](https://cdn77.cachyos.org/repo/x86_64/cachyos/linux-firmware-mediatek-1:20261224-3-any.pkg.tar.zst) packages at `1:20261224-3` to upstream tag `20261224`. The same six matched Arch `20261224-1` and `-2`. The Ethernet comparison on page 97 comes from a separate check. Identify loaded firmware on the target.
- **Radeon.** On 30 December the [generic 32-bit driver](https://cdn77.cachyos.org/repo/x86_64/cachyos/lib32-vulkan-radeon-3:26.3.3-1-x86_64.pkg.tar.zst) at `3:26.3.3-1` required `libdisplay-info.so.4`. Its package SHA-256 was `fc7166d4a44ea433567e7c4c67159458996cccb91cfdb814a9c867114e3d5c22`. The earlier `3:26.3.1-1` example on page 63 records a requirement for `.so.3`. That package was no longer on the checked mirror. Compare the runtime used by the game before diagnosing a mismatch. Never link the two library versions to each other.
- **Dashboard.** Check the first and last timestamps and look for gaps. On the pinned build, logging can stop while the display keeps updating. A normal exit and one valid JSON row do not establish full coverage. The fan speed and GPU cap may be unavailable on this platform.
- **Historical sources.** Both the 107-page and 128-page proofs embed the same 353,540-byte manuscript. It matches the supplied historical Markdown. Independent patch reversals agreed on the 7.302.0 files. The comparison tracked all 208 pages from Edition 12 through Edition 20. One incomplete duplicate archive was excluded.

### Signed kernel packages · page 95

On 30 December 2026, five distinct standard and EAC builds matched all 18 settings. Each of the three LTS builds matched 17. The missing setting, `CONFIG_SCHED_CACHE`, was absent from all three LTS configurations. The v3 and v4 EAC entries had the same archive digest and count once. Page 95 preserves its original nine-image comparison and adds the newer znver4 EAC result below it.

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

### Reference type samples

Edition 18 reconfirmed all twelve figure and table locations. Edition 20 repeated the measurement of 1,133 lowercase x glyphs in five freshly downloaded manuals. The five sets of measurements matched page 206 at the displayed precision. An earlier review could read the Red Hat manual through the publisher’s web viewer. The underlying PDF could not be retrieved for font measurement. Its type values remain historical.

In Edition 16 the six manuals on page 206 were remeasured from the publisher links preserved on [page 190 of the earlier edition](https://github.com/ryanmusante/cachyos-tuning-audit/blob/8f9f1560bf843a7a969500c193696d009d0bebb2/CachyOS-Tuning-Audit_Interior.pdf#page=190). The dominant body fonts, modal baseline gaps and median x-heights matched the table at its displayed precision. The comparison measured 1,379 lowercase x glyphs at 1,728 dpi using a 50% ink threshold and checked all 12 figure and table pages. Publisher files can change. Their original file hashes were unavailable.

[RHEL 9.0](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/pdf/monitoring_and_managing_system_status_and_performance/red_hat_enterprise_linux-9-monitoring_and_managing_system_status_and_performance-en-us.pdf) · [SLES 15 SP7](https://documentation.suse.com/sles/15-SP7/pdf/book-tuning_en.pdf) · [Lenovo Press LP2210](https://lenovopress.lenovo.com/lp2210.pdf) · [CUDA 13.5](https://docs.nvidia.com/cuda/pdf/CUDA_C_Best_Practices_Guide.pdf) · [FreeBSD Handbook](https://download.freebsd.org/doc/en/books/handbook/handbook_en.pdf) · [PostgreSQL 18.7](https://www.postgresql.org/files/documentation/pdf/18/postgresql-18-US.pdf)

### Historical comparisons

The following historical measurements come from Edition 16. The first four rows below correspond to four repository commits and three distinct interiors. Their PDF digests matched the accompanying release guides. The cover was unchanged across those commits. Counts compare text with the previous row, excluding whitespace and running edition stamps. Extractor reading order can affect the count. For example, Poppler also rearranges labels on page 45 in the comparison ending at `296cb062`. The 25-page count uses MuPDF order for that comparison. Counts for Editions 13–15 come from the earlier record. For Edition 16 the count includes every interior page whose content stream changed beyond the date and running edition stamp, including adjustments to letter spacing, labels and rules.

| Edition or commit | Changed pages | Evidence |
| --- | ---: | --- |
| [`8f9f1560`](https://github.com/ryanmusante/cachyos-tuning-audit/commit/8f9f1560bf843a7a969500c193696d009d0bebb2) | — | Earliest available hardcover reissue, with 262 bookmarks |
| [`770c70b4`](https://github.com/ryanmusante/cachyos-tuning-audit/commit/770c70b485e6006b0c08a827d33f7adf0eb480c2) | 0 | README update with both PDFs unchanged |
| [`b324e679`](https://github.com/ryanmusante/cachyos-tuning-audit/commit/b324e679a8967ad72dec257575be3e51ab9834a9) | 58 | Intermediate platform integration |
| [`296cb062`](https://github.com/ryanmusante/cachyos-tuning-audit/commit/296cb06223ab11461ebada6a6eaaf7a7f9942da1) | 25 | Edition 12.3, with 271 bookmarks |
| Edition 13 | 32 | First local edition compared with the repository |
| Edition 14 | 45 | Host replay and navigation corrections |
| Edition 15 | 29 | [Corrections by subject and page](./CHANGELOG.md#73120rev15---2026-12-28) |
| Edition 16 | 67 | [Technical, navigation and print corrections](./CHANGELOG.md#73120rev16---2026-12-29) |

The earliest installer source examined in Edition 16 was [3.5.0](https://github.com/ryanmusante/ry-install/commit/03e46cccbe00f5098edf610633fa5a82dbfa3d22). Its changelog mentions 3.0.0. The installer produced 17 files at [7.70.0](https://github.com/ryanmusante/ry-install/commit/44dbdc2ae0b9aef163ccfb5bf47b7b6a39f11e56) and 18 again by 7.73.0. The tools split in [7.177.0](https://github.com/ryanmusante/ry-install/commit/32530928c61cae0dd0b1c6440b07f5690d663450) before [ry-verify moved to a separate repository](https://github.com/ryanmusante/ry-verify/commit/90caa587a3b7d4a40b820d6fbfb97d46450bf3b8) at 7.190.0. A [source comparison](https://github.com/ryanmusante/ry-install/compare/bbaa218710ee20e1a04471ebc7dbc691d0a5c4b6...5c14c52da61f9c9e08b3d6ea0bfaaea322b5cf91) dates the blacklist header change on page 29 to 7.251.0.

Edition 16 checked 74 distinct script snapshots covering 58 version labels at 72 commits. Default and missing-UUID tests on three Fish versions gave 444 executions. This includes the 21 snapshots selected for the first Edition 16 pass. It is a new matrix. The original 34 scenarios were unavailable. The four manifest and four deployment digests on page 164 matched. Between 7.219.0 and 7.302.0, 17 files totaling 5,599 bytes became 18 totaling 6,229. Twelve files stayed identical, five changed and one was added.

**The following four notes record what Edition 15 reported.** Some earlier inputs were unavailable for the current review.

- **7.302.0 to 7.310.0** — Reversing each of two saved patches independently restored the 7.302.0 README, changelog and manuscript byte for byte. Reapplying the patches restored the respective 7.310.0 and 7.310.0 r2 releases. The release and document digests matched the accompanying records.
- **21 script snapshots** — The archived file hashes, sizes and line counts agreed with the installer and verifier sources. All 34 recorded scenarios reproduced their expected outcomes on each of three Fish versions, including the expected failures. That is 102 runs.
- **7.311.0 and 7.312.0** — With the source digests set for each release, the printed procedure reproduced 72 outputs per Fish version across the two tools and two releases. Each of six missing-UUID checks returned 12. Neither full installer nor full verifier ran on the host.
- **23 December capture** — The input manifest embedded in the separate *CachyOS Systems Audit* Edition 19 confirmed the recovered verifier log and bug report by size and SHA-256. That publication has its own numbering system.

### Limits of the evidence

The seven-page template and the 353,540-byte historical manuscript were available. The 23 December raw host logs, original firmware export and benchmark captures were unavailable. Retain the earlier findings as dated evidence. Check the running kernel, firmware, devices, services and game behavior on the target before applying those conclusions to another session.

The older 7.311.0 r2 input bundle listed on page 11 was unavailable for independent hashing. Some older commit references no longer resolved at the original GitHub locations. Their historical claims and unavailable measurements remain attributed to the archived editions. The supplied template establishes the order geometry. Final color conversion, Mixam acceptance, the digital proof and a bound sample remain **unverified**.

### Recommended follow-up

| Action | Priority and pages | Reason and acceptance check |
| --- | --- | --- |
| Add | High · 30, 38, 108–109, 208 | Record the boot ID, selected entry, root device, loaded kernel and exact script hashes with each sanitized log. Compare those values after a planned reboot to catch a stale entry. |
| Add | High · 151–152, 188 | Give each analyzer output pair a shared run identifier. Simulate failure of the second write and verify that a stale summary cannot be mistaken for the current report. |
| Modify | High · 139–145 | Compare mount findings by target and count. Report the effective package database, distinguish journaled and unjournaled ext4 mounts, and flag missing ownership data. Repeat the same-message and unavailable-probe cases. |
| Modify | Medium · 186–187 | Report capture duration, missing readings and the longest gap. Verify the first and last timestamps against the requested interval. |
| Remove | Medium · 63–64, 151–154 | Retire fixed comparison totals and old driver requirements as acceptance criteria. Keep the dated examples. Verify the actual input set and the libraries loaded by the game. |

## Verify the PDFs

In the extracted `cachyos-tuning-audit-main` directory, run this Fish command with GNU coreutils. Both filenames should print `OK`. A mismatch means the local bytes differ from this edition. The check assumes that this README came from a trusted copy.

```fish
printf '%s *%s\n' \
  8ccaac2c85997f54d72a10b5090fe4419dd00b6050e20f6831265951bb387be0 \
  CachyOS-Tuning-Audit_Interior.pdf \
  b1559af06f9789dbf7903c70c5f60b1da336f499bf17c79f9a3fea2bcf41cab3 \
  CachyOS-Tuning-Audit_Hardcover.pdf | sha256sum --check --strict
and test "$pipestatus" = "0 0"
```

## Selected technical sources

These sources supplement the [pinned projects](#pinned-sources). The three software links track the 30 December releases. Other links document historical observations or independently versioned projects. Some references could not be retrieved again. A current package listing cannot establish what an earlier machine loaded. Index entries refer back to the subject pages.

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
| 89–95, 112–116, 125–127 | CPU frequency policy, memory tuning and vendor storage rules | [AMD P-State](https://github.com/torvalds/linux/blob/v7.4/Documentation/admin-guide/pm/amd-pstate.rst) · [CachyOS 1.4.9 sysctls](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/sysctl.d/70-cachyos-settings.conf) · [Device rules](https://github.com/CachyOS/CachyOS-Settings/tree/1.4.9/usr/lib/udev/rules.d) |
| 90, 96–99 | AMD GPU scheduler, CPU microcode, Ethernet and MT7925 firmware comparisons | [Linux MES driver](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c) · [Firmware 20261124](https://gitlab.com/kernel-firmware/linux-firmware/-/tree/20261124) · [Firmware 20261224](https://gitlab.com/kernel-firmware/linux-firmware/-/tree/20261224) |
| 100–104, 117–118 | Device isolation, NPU driver support and firewall rules | [Linux IOMMU](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/iommu.c) · [AMD XDNA driver](https://github.com/torvalds/linux/blob/v7.4/drivers/accel/amdxdna/amdxdna_pci_drv.c) · [nftables](https://netfilter.org/projects/nftables/manpage.html) |
| 118–133 | Fish syntax and the 18 managed system and user files | [User manager environment](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html#show-environment) · [Fish syntax](https://fishshell.com/docs/current/language.html) · [Installer destinations](https://github.com/ryanmusante/ry-install/blob/9c9cd1249624798d75278c1069dc09367beeb4ca/ry-install.fish#L626-L682) · [Verifier destinations](https://github.com/ryanmusante/ry-verify/blob/74695d315b97d65085fd13b9a2ccc3016edea7ee/ry-verify.fish#L429-L484) |
| 134–148 | Pending changes, boot recovery hints and runtime checks | [Pending changes](https://github.com/ryanmusante/ry-install/blob/9c9cd1249624798d75278c1069dc09367beeb4ca/ry-install.fish#L3850-L3884) · [Boot checks](https://github.com/ryanmusante/ry-verify/blob/74695d315b97d65085fd13b9a2ccc3016edea7ee/ry-verify.fish#L1537-L1737) · [Runtime checks](https://github.com/ryanmusante/ry-verify/blob/74695d315b97d65085fd13b9a2ccc3016edea7ee/ry-verify.fish#L3226-L3241) |
| 23, 149–162, 188 | Analyzer input and comparison logic. The archived replay used 7.42.0 | [Log reader](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/443a1f280e2c5224d2a868e360cdb74a2fd6b051/build_report.py#L518-L553) · [Boot token comparison](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/443a1f280e2c5224d2a868e360cdb74a2fd6b051/build_report.py#L2556-L2575) · [Input requirements](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/443a1f280e2c5224d2a868e360cdb74a2fd6b051/README.md) · [Comparison logic](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/443a1f280e2c5224d2a868e360cdb74a2fd6b051/build_report.py#L8435-L8581) |
| 163–172, 195–196 | Fish syntax checks, generator output and checksum verification | [Fish options](https://fishshell.com/docs/4.0/cmds/fish.html) · [Fish language](https://fishshell.com/docs/4.0/language.html) · [sha256sum](https://man.archlinux.org/man/sha256sum.1.en) |
| 173–178, 197–198, 203 | CPU power policy, board specifications and saved boot entries | [AMD P-State](https://docs.kernel.org/admin-guide/pm/amd-pstate.html) · [Beelink GTR9 Pro](https://www.bee-link.com/products/beelink-gtr9-pro-amd-ryzen-ai-max-395) · [loader.conf](https://www.freedesktop.org/software/systemd/man/latest/loader.conf.html) |
| 175–178, 203 | Firmware identity, errata and update paths | [Board records](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/427d10061d1fd48dfbab573d04f07697d919a900/GTR9Pro_Audit.html) · [lspci](https://man7.org/linux/man-pages/man8/lspci.8.html) · [Beelink branch notes](https://www.bee-link.com/blogs/all/bios-update-summary-for-q1-2026) · [AMD-SB-7055](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7055.html) · [AMD-SB-7073](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7073.html) |
| 179–182, 199 | Live ISO boot test, read-only disk inspection and chroot recovery | [Payload manifest](https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/setup.fish) · [ISO digest format](https://github.com/CachyOS/CachyOS-Live-ISO/blob/8881bd4bea1f00efdfc27152e2ad44307de808df/util.sh#L81-L85) · [QEMU options](https://www.qemu.org/docs/master/system/invocation.html) · [ext4 journal replay](https://docs.kernel.org/admin-guide/ext4.html) · [e2fsck](https://man7.org/linux/man-pages/man8/e2fsck.8.html) · [Unmounting](https://man7.org/linux/man-pages/man8/umount.8.html) · [fsck.fat](https://man.archlinux.org/man/fsck.fat.8.en) · [arch-chroot](https://man.archlinux.org/man/arch-chroot.8.en) |
| 183–185, 189 | KVM kernel fixes, VM network interfaces and proxy rules | [CVE-2026-99312](https://lists.openwall.net/linux-cve-announce/2026/11/18/2) · [libvirt domain XML](https://libvirt.org/formatdomain.html) · [Squid ACLs](https://www.squid-cache.org/Doc/config/acl/) |
| 186–187, 189 | CPU temperature, APU package power and sensor availability | [APU overlay](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/hud_elements.cpp#L650-L653) · [Sensor selection](https://github.com/ryanmusante/ry-dashboard/blob/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b/ry-dashboard.bash#L758-L768) · [k10temp](https://docs.kernel.org/hwmon/k10temp.html) · [AMDGPU thermals](https://docs.kernel.org/gpu/amdgpu/thermal.html) · [hwmon attributes](https://docs.kernel.org/hwmon/sysfs-interface.html) |
| 187–190, 201 | Log selection, PDF attachment checks and direct printer setup | [Power label test](https://github.com/ryanmusante/ry-dashboard/blob/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b/ry-dashboard.bash#L1440-L1447) · [Fish read](https://fishshell.com/docs/4.0/cmds/read.html) · [pdfdetach](https://man.archlinux.org/man/pdfdetach.1.en) · [CUPS lpadmin](https://openprinting.github.io/cups/doc/man-lpadmin.html) |
| 205–208 | Trim, cover dimensions, proofing and final boot check | [Mixam hardcover setup][setup] · [File preparation][upload] · [Review a proof][proof] · [bootctl](https://www.freedesktop.org/software/systemd/man/latest/bootctl.html) |

[interior]: ./CachyOS-Tuning-Audit_Interior.pdf
[hardcover]: ./CachyOS-Tuning-Audit_Hardcover.pdf
[install]: https://github.com/ryanmusante/ry-install/tree/9c9cd1249624798d75278c1069dc09367beeb4ca
[verify]: https://github.com/ryanmusante/ry-verify/tree/74695d315b97d65085fd13b9a2ccc3016edea7ee
[analyzer]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/443a1f280e2c5224d2a868e360cdb74a2fd6b051
[bios]: https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/b371e772a89245dfcc54bef5e1958848ed281415
[iso]: https://github.com/ryanmusante/cachyos-gtr9-iso/tree/eec5804cbc15d136fc105981e168574e12a04e92
[liveiso]: https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[kvm]: https://github.com/ryanmusante/cachyos-kvm-configuration/tree/7ddbe8337e4c558c00c2282390a55ffe041d91a4
[dashboard]: https://github.com/ryanmusante/ry-dashboard/tree/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b
[setup]: https://mixam.com/support/hardcoversetup
[proof]: https://mixam.com/support/proof
[upstream]: https://github.com/CachyOS/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[quote]: https://mixam.com/hardcoverbooks
[upload]: https://mixam.com/support/file-upload-guide
