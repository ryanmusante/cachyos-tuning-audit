# CachyOS tuning audit for the Beelink GTR9 Pro

**7.311.0 r2** · 22 December 2026 · Ryzen AI Max+ 395 · Radeon 8060S · gfx1151 · systemd-boot

**PASS-WITH-FIXES [high] for this documentation review.** [ry-install](https://github.com/ryanmusante/ry-install/tree/484f3d16459c77a0d9546f2469a4f93037932c33) deploys the CachyOS profile for this computer and [ry-verify](https://github.com/ryanmusante/ry-verify/tree/373f440c1b13bb6f45f3b322ec27a4906115c5b5) checks it. Both scripts produce the same 18 files. In those files only the nftables ICMPv6 comment changed since 7.310.0, so a firewall file deployed by 7.310.0 or earlier reads MISMATCH until it is re-deployed (§1b). No tuning value changed. Two host questions come before any tuning. Kernels 7.3.0 to 7.3.10 and the 7.4 release candidates can hang this GPU. Linux 7.4.0 removes the cause and is now in CachyOS's Zen 4/5 repository (A5). An open report has this chip resetting when every display powers off (A6). The review also adds seven gaming candidates and a source rating for every kernel option, sysctl, variable and configuration file (§4g). Hardware health, bootability and gaming gains remain unmeasured.

> **Before any kernel change (A5 included) or entry regeneration**, check the installed boot manager, boot files, recovery copies and root device in §§7a–b and 7f. The boot manager, now **25-1** on the CachyOS mirror, can delete hand-written entries and writes the 15 kernel options twice (T4-3, T4-9). The verifier accepts those duplicates and cannot confirm that the selected entry has the right root. Do not reboot with an unresolved boot-file error, whatever the exit code (T4-3, §8g).

| If you need to… | Start here |
|---|---|
| Review what changed since 7.310.0 | [Source pins](#provenance) and [release changes](#changes) |
| Decide what to do on this computer | [Action queue](#queue), [exposure](#exposure) and [host checks](#host) |
| Test a game without changing the profile | [All 33 candidates and measurement protocol](#gaming) |
| Check a disputed claim | [Upstream evidence](#upstream), [corrections](#corrections) and [sources](#source-register) |
| Compare files or explain a verifier result | [Generated files](#reference), [coverage](#coverage) and [reproduction](#reproduction) |
| Maintain the next release | [Review contract](#contract) and [changelog](CHANGELOG.md) |

<a id="provenance"></a>

## 0. Provenance

### 0a. Scope and assumptions

- **Target [medium]** · The owner's record describes a Zen 5 mini PC with 16 cores, 32 threads, 128 GB LPDDR5X-8000 unified memory, dual M.2 NVMe, two RTL8127 Ethernet links, MT7925 Wi-Fi and an XDNA 2 NPU. The BIOS reserves 32 GiB for graphics and limits power to 85 W. Both companion READMEs assume that power limit and a 90 °C temperature limit. The display is a BenQ PD3420Q at 3440 × 1440 and fixed 60 Hz.
- **Last deployment evidence [medium]** · The owner last reported 7.255.0 on 2026-10-27. Plain ext4, the Wi-Fi default route, two 10 GbE links that were down and the router DNS policy come from earlier reports (T0-3, T0-8, §6a). Each can change independently.
- **Evidence boundary [high]** · This review used the three uploaded Markdown files, the two uploaded companion archives, first-party GitHub files fetched by commit, public documentation, package contents, isolated fixtures under five fish versions and a test system built from real CachyOS and Arch packages (§10c). Nothing was read from or run on the owner's machine. No firmware flash, game benchmark or repository edit was performed.
- **Evidence rule [high]** · A configuration value, file presence, version label, generated-file match or passing check establishes only that state. An effect on behavior, latency, power or frame time needs the measurement the relevant section names. Later sections state this only where a specific trap applies.
- **Confidence** · [high] identifies a reproducible source result, direct measurement or primary reference. [medium] marks a deployment assumption, conditional inference or owner report. [low] marks weak or disputed evidence. UNCERTAIN means the available evidence cannot settle a question.
- **Names** · The pair is ry-install and ry-verify together, the pin their two commits in §0b and the vendor CachyOS. Full verification is `ry-verify --verify`, the silent check `ry-verify --check`. Strix Halo is AMD's name for this processor. gfx1151 and GC 11.5.1 name its GPU, MES that GPU's scheduler and KIQ its kernel interface queue. EPP is the CPU's energy preference, DPM the GPU performance level, GTT the system memory the GPU can map and ESP the EFI system partition. Findings A1 to A6 and T0 to T5 are in §2, G-1 to G-33 in §3.

### 0b. Immutable inputs

The supplied `cachyos-tuning-audit-main.zip` (117,753 B, SHA-256 `dd597d3ac864d111d1659b87fb0fe0feb605e3fa1ad008d50bca08f72ba2e543`) carries the ZIP comment [6360cb00](https://github.com/ryanmusante/cachyos-tuning-audit/tree/6360cb000e7518cd27c9184d2d5533a8bbfcbec9), the 7.310.0 r2 edition. All three files match that commit byte for byte. The first 7.311.0 edition is commit [c884e8ff](https://github.com/ryanmusante/cachyos-tuning-audit/tree/c884e8ff2c2beee1f4e0602d4b4a3265e62ea256). This r2 corrects it, as the [changelog](CHANGELOG.md) lists.

| Input | Lines | Bytes | SHA-256 |
|---|---:|---:|---|
| CHANGELOG.md | 641 | 38,725 | `7938fc49806d41a153a6f31223a751b37b93bb42abef0556ecb339e9ae809d35` |
| README.md | 91 | 9,124 | `d91ddfc9030798e16650f980725f4088fa1e48326b1f9bc07490c71cfb99d6e0` |
| cachyos-tuning-audit.md | 2,741 | 266,882 | `4245a332535989f5c3f043c30bab1be0da478598e088272b3cd5c4dbcddc0b36` |

**Companion repositories [high]** · The uploaded `ry-install-main.zip` (SHA-256 `5556145ede06d37f0920d762f15217e1bc3dd223560bebe970bcc4ff6ce5b4b4`) and `ry-verify-main.zip` (`d4943dc27264a73687da62635fcf4ed2b9f8e7b05d5fe463fbc75ec109d3c389`) carry the commits below. On 2026-12-22 both `main` branches still resolved to them. Each file was also fetched by full commit ID and matched the upload byte for byte.

| Source | Current commit | Previous commit |
|---|---|---|
| ry-install | [484f3d16459c77a0d9546f2469a4f93037932c33](https://github.com/ryanmusante/ry-install/tree/484f3d16459c77a0d9546f2469a4f93037932c33) | [2256d229](https://github.com/ryanmusante/ry-install/tree/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8) |
| ry-verify | [373f440c1b13bb6f45f3b322ec27a4906115c5b5](https://github.com/ryanmusante/ry-verify/tree/373f440c1b13bb6f45f3b322ec27a4906115c5b5) | [57c98411](https://github.com/ryanmusante/ry-verify/tree/57c98411021caf0a59b699b1b350b20488fec06e) |

| 7.311.0 file | Lines | Bytes | SHA-256 |
|---|---:|---:|---|
| [ry-install / ry-install.fish](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish) | 4,147 | 348,284 | `53f1f62ed17199ccdc93dc61234532a0221fd8b4ae72a0c06b0889226b1d69be` |
| [ry-install / README.md](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md) | 311 | 37,395 | `9956c5efdec4cb3bcd15f1e984c6cdd124b4592f9f216c597fd620cb75660f65` |
| [ry-install / CHANGELOG.md](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/CHANGELOG.md) | 885 | 53,868 | `28a08141e9d18d022f2d749a13055aa3a13ce2dbbf860304d543901cb2f92902` |
| [ry-install / LICENSE](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/LICENSE) | 21 | 1,069 | `2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64` |
| [ry-verify / ry-verify.fish](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish) | 3,065 | 250,945 | `eabfb6a5a6b14456d5cb3d8d36864a3f5c5b8520aabd191d62894357acb81675` |
| [ry-verify / README.md](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/README.md) | 123 | 13,757 | `800a2c70228f2fb0a793d19b907e92aa9c2065fd6ad1fedbadea555f74899964` |
| [ry-verify / CHANGELOG.md](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/CHANGELOG.md) | 706 | 41,649 | `87f29a36afc478d2d84b9c8551589bda2cc05831cb2c3ac4e14e9cc0122eda5b` |
| [ry-verify / LICENSE](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/LICENSE) | 21 | 1,069 | `2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64` |

Each companion archive also holds a `README.pdf` rendering of its README. The ry-install PDF has 186,711 B and SHA-256 `153158fad9ebb512ebd984958f26955599418a38c17bd5f07f75c7f4cfddccf2`. The ry-verify PDF has 89,731 B and SHA-256 `3bdbb47cb12ac000874ff9610024da3f0b2fb2699f9ab9273cf48b33b13c7f59`. Every word of each README appears in its PDF.

To recognize an older checkout, the 7.310.0 scripts have the SHA-256 `e58b577aafa2ecd48ab529658b0cf9fd5d256a81ad97400f5ddb5c148fcd8cb0` (installer) and `a196ab77c6b7bf100d9bbe4b3a357284e4459748b10b550de042de2beaa086d8` (verifier).

I and V stand for the pinned installer and verifier. A number after I or V is a line in that script. Check the local scripts with §7h. `git -C ~/src/ry-install rev-parse HEAD` and `git -C ~/src/ry-verify rev-parse HEAD` identify the checkouts but miss local edits.

### 0c. Package evidence

[high] Package archives were fetched from the CachyOS [x86_64](https://mirror.cachyos.org/repo/x86_64/cachyos/) and [Zen 4/5](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/) directories and from Arch mirrors, and read as files. Only the test system in §10c installed packages and ran their programs. The mirror no longer serves the two replaced packages. Their links now point to the [CachyOS archive](https://archive.cachyos.org/archive/cachyos/), whose copies match the recorded hashes.

| Package payload | Captured | SHA-256 | Inspected material |
|---|---|---|---|
| [linux-cachyos 7.4.0-1](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/linux-cachyos-7.4.0-1-x86_64_v4.pkg.tar.zst) | 2026-12-22 | `06fffbfd3b5208997b8191e0b459004d9b796485a6b375ae36086538b2770463` | Wi-Fi, Ethernet and NPU modules and the module options (A5) |
| [linux-cachyos-headers 7.4.0-1](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/linux-cachyos-headers-7.4.0-1-x86_64_v4.pkg.tar.zst) | 2026-12-22 | `9ac7291dec533041cf815154736ac30953b7cbf252a457c99c0442a05cefe4b4` | Build configuration (§4b) |
| [systemd-boot-manager 25-1](https://mirror.cachyos.org/repo/x86_64/cachyos/systemd-boot-manager-25-1-any.pkg.tar.zst) | 2026-12-18 | `58f5c0e2d366813e14053e1fcfe38a3e0f6d69ec8eec4da1b6f378c6a4a6dacd` | `usr/bin/sdboot-manage` (SHA-512 prefix `b2604fba8b80`) and three hooks |
| [linux-firmware-amdgpu 1:20261124-1](https://mirror.cachyos.org/repo/x86_64/cachyos/linux-firmware-amdgpu-1%3A20261124-1-any.pkg.tar.zst) | 2026-12-18 | `ea3f6d9557ae7a7132e2c5438593a9cb02c9622961e39e21be2db7122e01a0ee` | GC 11.5.1 MES and KIQ images (§5b) and the `gc_11_5_1_pfp.bin` header (G-24) |
| [systemd-boot-manager 24-1](https://archive.cachyos.org/archive/cachyos/systemd-boot-manager-24-1-any.pkg.tar.zst) | 2026-12-13 | `c95ef4496edf7182e0c6267cf7aade182bbf300df780af8c4165fadf545a281b` | `usr/bin/sdboot-manage` (SHA-512 prefix `76c0f0b67664`, §4a). Replaced on the mirror by 25-1 |
| [cachyos-settings 1:1.4.9-1](https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-settings-1%3A1.4.9-1-any.pkg.tar.zst) | 2026-12-13 | `7d8f81e9b46e05e4aa111b195fb9994579fa341983d0bfbe1123ab24cc80f02c` | sysctl, zram generator, zram and I/O scheduler rules |
| [cachyos-gaming-applications 1.0.0-4](https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-gaming-applications-1.0.0-4-any.pkg.tar.zst) | 2026-12-13 | `fbd5958c24fb94ab56c64f207c83e15f7312aa38387e59b0a8872a91f8ce7ec9` | `.PKGINFO` dependency list (G-15) |
| [linux-firmware-amdgpu 1:20261019-1](https://archive.cachyos.org/archive/cachyos/linux-firmware-amdgpu-1%3A20261019-1-any.pkg.tar.zst) | 2026-12-13 | `8c9a55e18580d611247208702c98f569aeb9e139b5818419908a0e1aad2d531c` | GC 11.5.1 MES and KIQ images (§5b). Replaced on the mirror by 1:20261124-1 |
| [cachyos-gaming-meta 1:1.0.0-9](https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-gaming-meta-1%3A1.0.0-9-any.pkg.tar.zst) | 2026-12-13 | `8bf3c710afb4e830db40f681f041ec59b0d28a90a8588e388a31d6a18a0608c1` | `.PKGINFO` and `99-splitlock.conf` |
| [mkinitcpio 42.2-1](https://geo.mirror.pkgbuild.com/core/os/x86_64/mkinitcpio-42.2-1-any.pkg.tar.zst) | 2026-12-13 | `7c412bc5f45a145e11794d85d0c7945f038452a29655af4d4d433db1ae9db972` | Main config and `hook.preset` template |

**Signature evidence [high]** · The two 2026-12-18 and the two 2026-12-22 captures returned `VALIDSIG` for [CachyOS's published fingerprint](https://wiki.cachyos.org/cachyos_basic/download/) `882DCFE48E2051D48E2562ABF3B607488DB35A47`, with the key taken from a public keyserver into an isolated key store. The six 2026-12-13 captures returned `VALIDSIG` in the 7.310.0 r2 edition: the five CachyOS packages for the same fingerprint and [mkinitcpio](https://archlinux.org/packages/core/any/mkinitcpio/) for [Lukas Fleischer in the Arch directory](https://archlinux.org/people/developers/) at `2E36D8620221482FC45CB7F2A91764759326B440`. A matching signature with a pinned key neither certifies the machine's package trust policy nor proves freshness.

### 0d. Upstream snapshot on 2026-12-22

[high] The table compares source recipes and directory listings at access time, for the CachyOS repositories 21:55 UTC. A recipe, a mirror listing, a cached database and a booted version can all differ.

| Component | 2026-12-13 → 2026-12-22 | Source and consequence |
|---|---|---|
| Linux | 7.4-rc6 → **7.4** mainline (2026-12-20), 7.3.8 → **7.3.10** stable, 6.18.67 → **6.18.70** long-term | [Kernel archives](https://www.kernel.org/), [stable tree](https://github.com/gregkh/linux/blob/v7.3.10/Makefile), [mainline](https://github.com/torvalds/linux/blob/v7.4/Makefile). 7.4 removes the second graphics pipe that 7.3 enabled (A5). |
| linux-cachyos | 7.3.7-2 → **7.3.9-1** generic, 7.3.8-1 → **7.3.9-1** v3 and v4, 7.3.8-1 → **7.4.0-1** znver4, 7.3.8-2 → **7.4.0-1** recipe | [x86_64](https://mirror.cachyos.org/repo/x86_64/cachyos/), [v3](https://mirror.cachyos.org/repo/x86_64_v3/cachyos-v3/), [v4](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-v4/), [znver4](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/) and [PKGBUILD](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/PKGBUILD#L182-L188). `linux-cachyos-rc` is 7.4.rc7-1 (7.4.rc5-2 generic) and `linux-cachyos-lts` 6.18.68-1 (6.18.69-1 on znver4). A5 says which of these have the second graphics pipe. |
| Mesa and RADV | 26.3.2 → **26.3.3** upstream (2026-12-21). `mesa` and `vulkan-radeon` 3:26.3.1-5 → **3:26.3.2-3** generic, 3:26.3.2-1 → **3:26.3.3-1** v3 and znver4, **3:26.3.3-1** v4. `lib32` packages 3:26.3.1-1 generic, 3:26.3.2-1 → **3:26.3.3-1** on v3 and znver4, new on v4 at **3:26.3.3-1** | [Tag](https://gitlab.freedesktop.org/mesa/mesa/-/tags/mesa-26.3.3), [release notes](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/docs/relnotes/26.3.3.rst) and the listings above. [Development VERSION](https://gitlab.freedesktop.org/mesa/mesa/-/raw/main/VERSION) reads 27.0.0-devel. 26.3.3 fixes the Anti-Lag pacer (G-27). The generic `lib32-vulkan-radeon` still links a library that current repositories no longer ship (§7g). |
| Firmware | Tag **20261124** unchanged. Generic `linux-firmware-amdgpu` 1:20261019-1 → **1:20261124-1** | [Upstream tags](https://gitlab.com/kernel-firmware/linux-firmware/-/tags) and generic mirror. Same GC 11.5.1 MES image (§5b). The tag replaced the MT7925 build questioned in G-8. |
| Boot components | `systemd-boot-manager` 24-1 → **25-1**. Arch core **mkinitcpio 42.2-1** unchanged, systemd 262.2-1 → **262.3-1** | [Boot recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/PKGBUILD), [mkinitcpio](https://archlinux.org/packages/core/any/mkinitcpio/) and [systemd](https://archlinux.org/packages/core/x86_64/systemd/). See T4-9. Upstream tagged [systemd 263](https://github.com/systemd/systemd/blob/v263/NEWS) on 2026-12-17. Its notes change no setting the profile writes. |
| cachyos-settings | **1:1.4.9-1** unchanged | Generic mirror and [recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/cachyos-settings/PKGBUILD). |
| Gaming packages | `cachyos-gaming-applications` **1.0.0-4** and `cachyos-gaming-meta` **1:1.0.0-9** unchanged. `gamescope` **3.17.0-1** generic, v3 and v4 unchanged, 3.17.1-1 → **3.17.3-2** on znver4 and 3.17.1-1 → **3.17.3-1** in Arch Extra | Generic index for both metapackages, the listings above and [Arch Extra](https://archlinux.org/packages/extra/x86_64/gamescope/) for Gamescope. The [meta recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/cachyos-gaming-meta/PKGBUILD) is **1:1.0.0-10**. |
| proton-cachyos | Native and SLR 1:11.0.20261015-1 → **1:11.0.20261204-1** | [SLR implementation](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton) and [changelog](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/CHANGELOG.md#L1-L7), a bugfix build on 11.0-20261203. |
| Runtime libraries | DXVK **3.2.1**, vkd3d-proton **3.2**, MangoHud **0.8.4** and Arch `gtk4` **4.24.2**, all unchanged | [DXVK](https://github.com/doitsujin/dxvk/releases/tag/v3.2.1), [vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton/releases/tag/v3.2), [MangoHud](https://github.com/flightlessmango/MangoHud/releases/tag/v0.8.4) with [0.8.5-rc1](https://github.com/flightlessmango/MangoHud/releases/tag/v0.8.5-rc1) and [0.8.5-rc2](https://github.com/flightlessmango/MangoHud/releases/tag/v0.8.5-rc2) tagged, [GTK](https://archlinux.org/packages/extra/x86_64/gtk4/). The five GitHub tags were read through git. |
| Trackers read directly | drm/amd [#6107](https://gitlab.freedesktop.org/drm/amd/-/work_items/6107) closed. [#6342](https://gitlab.freedesktop.org/drm/amd/-/work_items/6342), [#6293](https://gitlab.freedesktop.org/drm/amd/-/work_items/6293), [#6075](https://gitlab.freedesktop.org/drm/amd/-/work_items/6075), [#6089](https://gitlab.freedesktop.org/drm/amd/-/work_items/6089), [#6299](https://gitlab.freedesktop.org/drm/amd/-/work_items/6299), [#6143](https://gitlab.freedesktop.org/drm/amd/-/work_items/6143), [#6164](https://gitlab.freedesktop.org/drm/amd/-/work_items/6164), [#4867](https://gitlab.freedesktop.org/drm/amd/-/work_items/4867), [#5481](https://gitlab.freedesktop.org/drm/amd/-/work_items/5481), [#5581](https://gitlab.freedesktop.org/drm/amd/-/work_items/5581) open. Mesa [#16943](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16943), [#17036](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17036), [#17321](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17321), [#17243](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17243), [#16492](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16492) open, [#16959](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16959) closed | The list of all 45 open drm/amd issues labeled Strix Halo was read too. A5, A6, T5, §3 and §7d cite the trackers in this row. #6143 is cited only here and shows the A5 log on 7.3.3. |
| Trackers last read on 2026-12-13 | [MangoHud #1794](https://github.com/flightlessmango/MangoHud/issues/1794) and [systemd #33579](https://github.com/systemd/systemd/issues/33579) open, [systemd #37079](https://github.com/systemd/systemd/pull/37079) a draft, [systemd #33973](https://github.com/systemd/systemd/issues/33973) and [ROCm #6165](https://github.com/ROCm/legacy-rocm-build/issues/6165) closed | T1-1, G-25 and §4d cite #1794, #37079 and #6165. The two systemd issues concern DNS routing between per-link and global servers (§4e). The merge reference of #37079 still exists, so it is unmerged. |

Compare the running kernel, installed packages and **already cached** repository metadata in fish. A missing local package, unavailable sync database or a different architecture priority can change the result.

```fish
uname -r
set -l audit_packages linux-cachyos mesa vulkan-radeon lib32-vulkan-radeon linux-firmware-amdgpu systemd-boot-manager mkinitcpio cachyos-settings cachyos-gaming-applications cachyos-gaming-meta proton-cachyos-slr gamescope mangohud gtk4
pacman --query $audit_packages
env LC_ALL=C pacman --sync --info $audit_packages | string match -r '^(?:Repository|Name|Version)\s+.*'
```

<a id="changes"></a>

## 1. Changes from 7.310.0

### 1a. What changed across the pair

[high] The parts extracted from both 7.311.0 scripts gave identical results under all five fish versions in §10c. The 7.310.0 column below and the 7.310.0 digests in §10a were taken again from the scripts and match the 7.310.0 r2 edition.

| Measure | 7.310.0 | 7.311.0 | Significance |
|---|---:|---:|---|
| Source lines, install / verify | 4,115 / 3,025 | 4,147 / 3,065 | +32 / +40 |
| Source bytes, combined | 580,486 | 599,229 | +18,743 |
| Function declarations | 260 / 199 | 261 / 201 | Both add `sudo`. V adds `_ry_bounded`. No names removed. 51 bodies changed in each script. |
| Shared function names | 82 | 83 | 62 equal and 21 different. `sudo` is identical. `_dc_kill_children` now differs. |
| Verification function group | 83 | 83 | Same names and prefix counts (§9). |
| Length checks | 22 / 18 | 22 / 18 | Same literals. |
| Managed files, system + user | 15 + 3 | 15 + 3 | Same order and destination paths. |
| Generated bytes | 6,258 | 6,314 | nftables +56. All other files unchanged. |
| User environment / sysctl / kernel options | 12 / 9 / 15 | 12 / 9 / 15 | Same ordered values. |
| Governor / EPP / DPM | `powersave` / `performance` / `high` | Same | Policy intent only. |
| Full installer dependencies | 42 required + 7 optional | Same | Same commands (§8g). |

The upload-by-upload history for 7.302.0 → 7.310.0 stays in the [7.310.0 r2 edition](https://github.com/ryanmusante/cachyos-tuning-audit/blob/6360cb000e7518cd27c9184d2d5533a8bbfcbec9/cachyos-tuning-audit.md#changes).

### 1b. Operational changes in 7.311.0

[high] Each row was confirmed in the 7.311.0 source, and the layout, value, copy, pending-apply and enablement rows were also run on both releases (§10c). The [installer changelog](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/CHANGELOG.md) and [verifier changelog](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/CHANGELOG.md) list the rest, mostly messages, README text and log keys. The last column names the section that covers the affected part.

| Change | Script | New behavior | See also |
|---|---|---|---|
| Entry guard | I, V | A top-level `eval` from another fish file is refused. An inherited short `fish_read_limit` no longer defeats the guard (I5, V5). | §8g |
| Privilege | I, V | A user function or alias named `sudo` no longer wraps a privileged call. | §8g |
| State directory | I, V | A `~/ry-install` that belongs to another user is refused. A `HOME` that ends in a space no longer moves the state tree or exits 3 (I206, V211). | §8g |
| Profile values | I, V | `ENV_VARS` values that `environment.d` would mangle, and control characters there or in `SYSCTL_VALUES`, now exit 3 at startup. ry-install already stopped on a control character, but later in the run and without naming the entry. | §8a |
| Root layout | I, V | An unresolved device-mapper or md root source, or a `/dev/mapper` node that is no symlink, no longer passes the layout check. | T4-10, §8g |
| ESP lookup | I, V | `bootctl` runs without exported `SYSTEMD_ESP_PATH` and related overrides, so a stale variable cannot satisfy the gate (I3093, V2943). | T4-3 |
| Colored output | I, V | `SYSTEMD_COLORS` is pinned to 0 (I185, V195). An inherited 1 made the installer exit 3 on an unreadable systemd version. In V it hid some orphan masks and read single-quoted loader values as MISSING. | — |
| Preflight verdict | I | Low disk space, a missing optional tool or an unknown module now shows as WARN and PASS-WITH-WARNINGS. A missing `amdgpu` module still exits 3 (I1690–1694). | — |
| Failed download | I | Three more pacman download errors count as nothing committed (I2361). If a `-Syyu` retry then passes, the `-Syu` row reads PASS instead of WARN, though one warning is still printed and counted (I2417, I2433). | §8g |
| Failed `mkinitcpio.conf` seed | I | Without a snapshot, the run no longer deploys the new `mkinitcpio.conf`. | §8g |
| Package removal | I | `PKGS_DEL` removal now waits for a confirmed explicit mark. | §8g |
| Recovery copy | I | If `.ry.orig` cannot be made from an older `.ry.bak`, that `.ry.bak` is no longer overwritten. A failed restore no longer counts as a second failure. | §8g |
| Single-file runs | I | `--install-file` now runs a pending apply even on unchanged bytes. A sudo lapse at the ESP gate has its own log key, `INSTALL_FILE_ESP_LAYOUT_LAPSE` (I3719). | §§8f, 8g |
| Interrupted single-file hooks | I | A `sysctl --system` cut short reads `did not run or finish` and logs `POST_SYSCTL_APPLY_NORUN` (I3852). After a udev check without a verdict, the retry hint adds the rule reload and device trigger (I3986). | §8f |
| Time limits | I, V | V now needs `timeout`, as the installer already did. The verifier's user-manager, `pactl` and `nmcli` calls (V2925) and the installer's user-bus probe (I2181) now stop after 5 s. `RY_RUN_TIMEOUT` is capped only above 2,147,483,647 (I1402). | §§8g, 9b |
| Cleanup and locks | I | The exit sweep spares untracked temporary files in system directories until ten minutes after their last change (I283–294). Taking over a dead lock claim is now logged as `LOCK_CLAIM_SUPERSEDE` (I392). | — |
| Service enablement | V | Full verification now fails an expected service that is active but not enabled, as `--check` already did. | §9b |
| mkinitcpio arrays | V | An array with a CR line end or a word after its closing parenthesis now fails, because bash reads it differently. | §9a |
| Stale kernel entry | V | For an entry whose kernel is gone, V now suggests `sudo sdboot-manage gen`. | §9a, T4-3 |
| Recovery hints | I, V | In the verifier a masked nftables gets unmask plus `enable --now` (V2301, V2335), a new logind file gets `systemctl kill -s HUP` instead of a reboot (V2530), and missing kernel options point to `/etc/kernel/cmdline` before `LINUX_OPTIONS` (V1430). In the installer the log's manual step after a FAIL that is not boot-critical says to re-run before the reboot, unless the running kernel's nftables modules are gone (I3620). | — |
| Copy names | V | A symlink at a copy name no longer counts as a copy. | §8g |
| Stray files | V | The scan now warns when it cannot read any package owner. A link to a directory is no longer listed (V1861). | T4-5 |
| Unreadable inputs | V | A FIFO or directory at `/etc/fstab` now warns. A FIFO at `nm-system-settings.conf` or at a hidden `conf.d` name now fails and no longer hangs the run. An unanswered radio query warns. | §9b |
| resolved and sysctl rows | V | Without `resolved.conf.d` a lapsed sudo cache no longer warns (V2351). A sysctl key is checked without a leading `-`, which tells [sysctl.d](https://man.archlinux.org/man/sysctl.d.5.en) to tolerate a failed write (V1521, V2594). | §§9a, 9b |
| User units | V | A missing PowerDevil unit no longer skips the other user units. | §9b |
| Bluetooth audio | V | An audio service state that cannot be read now warns instead of skipping. Only exported `PULSE_COOKIE` and `PULSE_SERVER` values count. | §§7g, 9b |
| vfat boot directory | V | `/boot/loader` now gets the same owner and mode check as the other parent directories. | §§7a, 9b |

**Generated difference [high]** · Both scripts reword the ICMPv6 comment in `/etc/nftables.conf`. The accepted ICMPv6 and IPv4 type sets are unchanged. A file deployed by 7.310.0 or earlier reads MISMATCH under 7.311.0 ry-verify until it is re-deployed. Diff that file before replacing it, because the installer keeps no copy of it (§8g). To clear only that mismatch, first bring both checkouts to 7.311.0 and check them with §7h. Then run `fish --no-config ~/src/ry-install/ry-install.fish --install-file /etc/nftables.conf`, which restarts nftables and flushes the live ruleset (§6a). A run without arguments also runs `pacman -Syu` and regenerates every boot entry, so settle A5 and T4-3 before one.

<a id="queue"></a>

## 2. Action queue and findings

**Read the running kernel (A5), look for past resets (A6) and check the boot path (T4-3, T4-9 to T4-11) before anything else.**

### Findings matrix

Impact rates the consequence of getting the finding wrong. Risk rates the proposed **read, preservation step or documentation correction**. Boot edits, firewall reloads and reboot tests have much higher consequences and are not rated. A5 is the exception, because its action is a kernel change. KEEP means that nothing changes. FIX corrects this audit's own guidance or, for A5, the kernel.

```text
┌──────────┬────────────────┬───────────┬───────────────────────┬────────┬──────┬───────────┐
│ ITEM     │ CURRENT        │ CALL      │ RECOMMENDED           │ IMPACT │ RISK │ EVIDENCE  │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T0-1–8   │ Earlier host   │ KEEP      │ Retain dated readings │ Med    │ Low  │ T0 table  │
│ A1       │ ASPM read      │ KEEP      │ Use as history        │ Low    │ Low  │ T0-2      │
│ A2       │ Proton unknown │ UNCERTAIN │ Match build to game   │ Med    │ Low  │ G-14      │
│ A3       │ 7.203.0 only   │ UNCERTAIN │ Collect fresh result  │ High   │ Low  │ §7, §9    │
│ A4       │ MES 0x92       │ UNCERTAIN │ Pair with package     │ Med    │ Low  │ §4, §7    │
│ A5       │ 7.3 gfx pipe 1 │ FIX       │ Kernel without pipe 1 │ High   │ High │ G-24, §7d │
│ A6       │ Display sleep  │ UNCERTAIN │ Check reset reason    │ High   │ Low  │ §7d       │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T1-1     │ HUD 21 active  │ KEEP      │ Check live telemetry  │ Low    │ Low  │ V1618     │
│ T1-2,3,5 │ Closed         │ KEEP      │ No global additions   │ Low    │ Low  │ V456,1618 │
│ T1-4     │ No user copy   │ KEEP      │ Save custom files     │ High   │ Low  │ I2111     │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T2-1,6–8 │ Closed         │ KEEP      │ Preserve scope        │ Med    │ Low  │ §4e, §9   │
│ T2-2     │ Invalid first  │ KEEP      │ Inspect full ruleset  │ Med    │ Low  │ V1554     │
│ T2-3     │ RAPL private   │ KEEP      │ Keep mode restricted  │ Med    │ Low  │ T0-4      │
│ T2-4     │ P-State active │ KEEP      │ Check runtime state   │ Med    │ Low  │ V2151     │
│ T2-5     │ Vendor zram    │ UNCERTAIN │ Read live sysctl      │ Med    │ Low  │ V2684     │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T3-1     │ C-state cap 1  │ KEEP      │ Check idle driver     │ Med    │ Low  │ §7c, G-33 │
│ T3-2,5   │ Closed         │ KEEP      │ Leave absent          │ Med    │ Low  │ I619      │
│ T3-3     │ force + yes    │ KEEP      │ Read fsck journal     │ High   │ Low  │ T0-3      │
│ T3-4     │ ASPM controls  │ KEEP      │ Read link state       │ Med    │ Low  │ T0-2      │
│ T3-6     │ 15 options     │ KEEP      │ Compare both inputs   │ High   │ Low  │ T4-9      │
│ T3-7     │ nowatchdog     │ KEEP      │ Check both detectors  │ Med    │ Low  │ V2200     │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T4-1     │ Legacy entry   │ UNCERTAIN │ List actual entries   │ High   │ Low  │ V1410     │
│ T4-2,7,8 │ Closed         │ KEEP      │ Retain checks         │ Med    │ Low  │ §8, §9    │
│ T4-3     │ Entry cleanup  │ KEEP      │ Protect other entries │ High   │ Low  │ I618      │
│ T4-4     │ Policy probe   │ UNCERTAIN │ Check handoff live    │ High   │ Low  │ I2888     │
│ T4-5     │ Six sweeps     │ KEEP      │ Review WARN and INFO  │ Med    │ Low  │ V2038     │
│ T4-6     │ Withdrawn      │ KEEP      │ Check log order       │ Low    │ Low  │ V2040     │
│ T4-9     │ Manager 25-1   │ FIX       │ Update boot guidance  │ High   │ Low  │ I3786     │
│ T4-10    │ Layout test    │ UNCERTAIN │ Confirm root stack    │ High   │ Low  │ I687      │
│ T4-11    │ 5 copy targets │ FIX       │ Check copy origin     │ High   │ Low  │ I1986     │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T5       │ Owner choices  │ KEEP      │ Respect scope         │ High   │ Low  │ I617–659  │
└──────────┴────────────────┴───────────┴───────────────────────┴────────┴──────┴───────────┘
```

**Overall documentation verdict · PASS-WITH-FIXES.** The three FIX rows change zero configuration values, array lengths, count assertions, generators or managed bytes in either script. No tuning value needs to change on these findings. The host has no verdict for 7.311.0.

### T0 — Historical measurements and advisories A1 to A6 · PASS-WITH-FIXES

[medium] Eight observations from the 7.158.0 edition, as supplied.

| ID | Returned observation | Evidence limit |
|---|---|---|
| T0-1 | Two idle samples. Package 21.33 / 21.69 W, cores 3.93 / 4.20 W, Busy% 0.13 / 0.24. | Reference for matched idle tests only. |
| T0-2 | Every inspected PCIe link showed `ASPM Disabled`, including links advertising L0s/L1 and L1 substate capability. | Confirms link state at capture. The incremental effect of each ASPM control is unmeasured. |
| T0-3 | Root filesystem was ext4. | An ext4 filesystem can sit above encryption, LVM or RAID. Confirm its backing device for T4-10. |
| T0-4 | One labeled k10temp channel, Tctl on `temp1_input`. No Tdie or Tccd label. `energy_uj` mode 0400. | Identify the source of each HUD metric separately. |
| T0-5 | Two reads of `/proc/net/softnet_stat`, the second after about twice as much traffic. Zero drops and squeezes on all 32 CPUs. | Reassess only on representative load, especially after a route change. |
| T0-6 | Global `dynamic_epp` read disabled, per-CPU EPP read `performance`. | The global node exists in 7.1 and 7.2 and, since 6.18.52, [also in 6.18 LTS](https://github.com/gregkh/linux/blob/v6.18.70/drivers/cpufreq/amd-pstate.c#L1751). Linux 7.3 [removed it](https://github.com/torvalds/linux/blob/v7.3/drivers/cpufreq/amd-pstate.c#L1844-L1848) (§4b). |
| T0-7 | Four `.ry.bak` and two `.ry.orig` files. | The 2026-09-17 run left no `.ry.bak`, and no `.ry.orig` remained in `/etc` by 2026-10-02. |
| T0-8 | Foreign `resolv.conf` mode, both 10 GbE links down, default route through `wlan0`. | Re-read the route for any comparison with G-8. |

| Advisory | Status | What is known and what to do next |
|---|---|---|
| A1 | Answered by T0-2 | Revisit if firmware, kernel or PCI topology changes. |
| A2 | Open | Record the installed proton-cachyos build and the compatibility tool actually selected for the title. §7a has the reading and G-14 the reason. |
| A3 | Open for this pair | The 7.203.0 run on 2026-09-17 returned 295 OK (211 static + 84 runtime), zero FAIL, WARN and GEN_FAIL, 17/17 matches and zero reported parser rejections. That count is no threshold for this pair. No baseline followed the last reported deploy (§0a). Collect a new result after the intended deploy, reboot and graphical login. |
| A4 | Open | MES `0x91` and KIQ `0x75` on 2026-08-14, then MES `0x92` on 2026-09-30 with no package record. Take the next reading as §7d describes. The current GC 11.5.1 MES image encodes `0x96` (§5b). |
| A5 | Open | Linux 7.3.0 to 7.3.10 and every 7.4 release candidate run a second graphics pipe that can hang this GPU in games and in KWin (evidence in G-24, log lines in §7d). Linux 7.4 removes it. The [7.3.11-rc1 review patch](https://cdn.kernel.org/pub/linux/kernel/v7.x/stable-review/patch-7.3.11-rc1.xz) of 2026-12-21 carries the fix. Move to 7.4.0 or later, or to 7.3.11 once it is released and packaged. 6.18 LTS [never had the pipe](https://github.com/gregkh/linux/blob/v6.18.70/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L54), but the same log was reported there too (§7d). It also lacks L3-aware scheduling (G-16) and PerfOpt (§6a), and CachyOS [builds it without ThinLTO](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos-lts/PKGBUILD#L91) or an AutoFDO profile. Use LTS as the fallback, or until your repository has a fixed kernel. A laptop with this GPU ([drm/amd #6164](https://gitlab.freedesktop.org/drm/amd/-/work_items/6164)) hung on 7.3.4 and 7.3.5 with MES `0x88`, `0x92` and `0x96` and with the GPU level at `high`, so neither a firmware update nor this profile prevents it. Follow the steps below even without a hang. Classify a hang that has already happened with the log table in §7d. |
| A6 | Open | [drm/amd #6342](https://gitlab.freedesktop.org/drm/amd/-/work_items/6342), opened on 2026-12-21, has an AI Max+ 395 desktop hard-resetting about two seconds after every display powers off, on 7.3.6 to 7.3.10. The next boot logs reset reason `0x08000800`. On this display engine (DCN 3.5.1) Linux allows the deepest idle state [only while no display is enabled](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_dmub.c#L451-L470), the same from 6.18 to 7.4. With sleep masked by the pair, a blanked screen is this machine's idle state. Search for that reset reason with the last command in §7d. If it appears and the screen had blanked just before that reset, set **Turn off screen** to **Never** in KDE's power settings and avoid every other way of switching all displays off. A longer delay is not enough, because a [locked session](https://github.com/KDE/powerdevil/blob/v6.8.4/PowerDevilProfileSettings.kcfg#L64-L66) still blanks after 60 s by default. The reported workaround `amdgpu.dcdebugmask=0x800` would be a 16th kernel option in both scripts and is not proposed without that evidence. The report also cites the same symptom and workaround on an AI Max 385. The reporter has two displays connected and has not tested with only one. [#5581](https://gitlab.freedesktop.org/drm/amd/-/work_items/5581) uses the same workaround against a different freeze on a Strix Point laptop. |

**A5 step by step [high for the loader's behavior].** These steps apply if `uname -r` shows 7.3.0 to 7.3.10 or a 7.4 release candidate. They call the running kernel package `linux-cachyos`. If yours is another build, such as `linux-cachyos-bore`, read that name instead. On 2026-12-22 the Zen 4/5 repository has `linux-cachyos` 7.4.0-1, which lacks the second pipe. The other three still have 7.3.9-1, so there `linux-cachyos-lts` is the only maintained kernel package without it. In all four, `linux-cachyos-eac` is 7.3.9-1 and `linux-cachyos-rc` a 7.4 release candidate. If you run one of these two, add `linux-cachyos` to the command in step 2 and judge that package in step 4. At the reboot in step 4 choose that package's entry in the menu, because the saved entry can be another one. The LTS source supports this machine's [Wi-Fi](https://github.com/gregkh/linux/blob/v6.18.70/drivers/net/wireless/mediatek/mt76/mt7925/pci.c#L13-L23), [Ethernet](https://github.com/gregkh/linux/blob/v6.18.70/drivers/net/ethernet/realtek/r8169_main.c#L227) and [NPU](https://github.com/gregkh/linux/blob/v6.18.70/drivers/accel/amdxdna/amdxdna_pci_drv.c#L39-L54) and every kernel option in the profile. Its [configuration](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos-lts/config) builds all three drivers. The 7.4.0-1 package (§0c) has the same drivers and options. Step 2 installs LTS in every case, because an upgrade to 7.4.0 replaces the old kernel and leaves nothing to fall back on. Step 2, both copy commands, the two §7b blocks and the loader commands of steps 3 to 6 were tested (§10c).

1. Run §7a, §7b and the recovery-copy list in §7f. Copy the entry directory to a new folder with `sudo cp --recursive /boot/loader/entries ~/boot-entries` and list it with `sudo ls ~/boot-entries`. Do not use a wildcard, because your user normally cannot read that partition, and fish then reports no match although entries exist. `/boot` needs at least 200 MiB free, the installer's own stop limit (§8c). Have a live USB ready, because an interruption during step 2 can leave nothing bootable.
2. Leave `linux-cachyos` installed, close games and run `sudo pacman -Syu linux-cachyos-lts`, best from a text console (Ctrl+Alt+F3), because a KWin hang can end the desktop session and its terminal. Keep the screen on until it finishes (A6), because the package hooks delete the old kernel images and the boot entries before they write new ones. The same upgrade moves `linux-cachyos` to the version in your repository. With the generic `lib32-vulkan-radeon` that upgrade can also break 32-bit Vulkan games (§0d), so run the `ldd` check in §7g before you judge the new kernel by such a game.
3. Repeat the first two §7b blocks. The first lists each kernel and initramfs image with its size, the second compares each entry's options and root. Do not reboot until both entries have the right root and nonempty images. Then copy only the hand-written entries back, for example `sudo cp ~/boot-entries/memtest.conf /boot/loader/entries/`, and run `sudo eac-setup` if you use the Easy Anti-Cheat entry (§4a). Last, run `sudo bootctl set-timeout 10`, so that the loader shows its menu for ten seconds at every start. The profile hides that menu, and the key that opens it [can be missed](https://man.archlinux.org/man/systemd-boot.7.en).
4. Read the new version with `pacman -Q linux-cachyos`. **If it is 7.3.11 or later and not a release candidate**, reboot. The loader starts the saved `linux-cachyos` entry, which is now the fixed kernel. If it fails, choose the LTS entry in the menu at the next power-on.
5. **If it is 7.3.10 or older, or a release candidate**, run `sudo bootctl set-oneshot linux-cachyos-lts.conf` and reboot to start LTS once. If LTS fails, the next power-on returns to `linux-cachyos`, which can be a newer 7.3 build than the one you ran before. If LTS works, choose it in the menu at the next start. systemd-boot [remembers a menu choice but not a one-time boot](https://github.com/systemd/systemd/blob/v262.3/src/boot/boot.c#L3231-L3254) and then keeps starting LTS. When a fixed `linux-cachyos` is installed later, hold Space at power-on and choose its entry once.
6. Confirm the kernel with `uname -r`. Repeat the §7d log check after some hours of use, then hide the menu again with `sudo bootctl set-timeout ""`.

For A3, record the evidence listed in §7h. For a deployment from 7.248.0 on, an nftables file older than 7.311.0 (§1b) and a udev file older than 7.310.0 each read MISMATCH on a comment alone. File 18, the WirePlumber roles file, arrived with 7.256.0, so a machine last deployed at 7.255.0 fails the content comparison on exactly these three.

### T1 — User session · PASS

- **T1-1 [high].** Keep 21 active MangoHud directives. `cpu_power` and `vram` remain on and `cpu_temp` commented. On this APU the HUD's `vram` figure already includes GTT (G-2). On Strix Halo, MangoHud 0.8.4 [takes the GPU driver's temperature first](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/cpu.cpp#L295-L310) and shows 0 °C. [0.8.5-rc1 falls back to the k10temp value](https://github.com/flightlessmango/MangoHud/commit/4f75139fc36d5ced2b6fb861038376232c78c056). The older [MangoHud #1794](https://github.com/flightlessmango/MangoHud/issues/1794), last read on 2026-12-13, has a zero `cpu_power` with `cpu_temp` on, but on a 9800X3D with a discrete card. A HUD change requires both generators ([installer](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L1014-L1040), [verifier](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L777-L803)) and the literal list at V1618–1619. See G-9 for logging.
- **T1-4 [high].** No recovery copy covers the user files `10-environment.conf`, `MangoHud.conf` and `51-ry-bluez-roles.conf` (§8g). Keep custom content independently.
- **Closed [high].** T1-2 removed the global Proton Wayland request in 7.156.0. T1-3 retired the remaining FSR 4 switches (T5). T1-5 has covered every active HUD directive since 7.197.1.

### T2 — Managed configuration · PASS

Service reloads and external overrides (§8f) and per-connection settings (G-8) can still change effective behavior.

- **T2-2 [high].** Keep invalid-state drop before established/related and loopback. This intentionally drops an invalid packet even on loopback. Upstream examples differ on this order (§4e). V1554 checks individual statements. A pure reordering is caught by the full-file comparison.
- **T2-3 [high].** Keep access to `energy_uj` [restricted](https://github.com/torvalds/linux/commit/949dd0104c496fa7c14991a23c03c62e44637e71). [MangoHud 0.8.4](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/cpu.cpp#L732-L796) tries hwmon, then positive AMD APU power telemetry before falling back to RAPL, the processor's energy counters. §6b gives the reason for the restriction.
- **T2-4 [high].** Keep `amd_pstate=active` explicit. It is also the CachyOS default (§4b). Another mode would also need another `EXPECTED_SCALING_DRIVER` (§8b).
- **T2-5 [high for source, medium for expected runtime].** The vendor's sysctl file and its zram rule set different swappiness values (§4e). Read the live value and identify its last writer (§7e) before diagnosing drift. §9b lists how V2684–2703 reports swap.
- **Closed [high].** T2-1 left both netdev budget settings (retired in 7.157.0) out after T0-5. T2-6 covers `autoconnect-retries-default=0`. T2-7 covers the eight readable module parameters (§4c). T2-8 covers the IPv4 line in the live ping probe (§9b).

### T3 — Kernel command line · PASS

**Where to look [high].** Both scripts require 15 kernel options (§8a) made of letters, digits and `._,=-`, and render the list twice (§4a). Only ry-install writes the two files, `/etc/kernel/cmdline` and `/etc/sdboot-manage.conf`. V1273 and V1327 check the source files, V1410 the boot entries, and V2060 and silent V1938 the running command line (§9). Of these, only V1327 tests the detected root UUID.

- **T3-1 [high].** Retain `processor.max_cstate=1` by decision. It limits [acpi_idle state indices](https://docs.kernel.org/admin-guide/pm/cpuidle.html) when that driver is active (§7c). Sources disagree about its net benefit (G-33).
- **T3-3 [high].** Keep `fsck.mode=force`, restored in 7.195.0 after the earlier switch to `auto`, and `fsck.repair=yes`. [systemd-fsck(8)](https://man.archlinux.org/man/systemd-fsck.8.en) requests a full check and answers yes to every repair prompt, not only the safe ones, **when the checker runs**. Check the initramfs, filesystem type, mount policy and fstab pass number.
- **T3-4 [high].** Keep `pcie_aspm.policy=performance` and `mt7925e.disable_aspm=1`. The second returned in 7.123.0. The [Linux PCIe policy](https://github.com/gregkh/linux/blob/v7.3.10/drivers/pci/pcie/aspm.c#L291-L318) requests ASPM and clock power management off on links Linux controls. [`pcie_aspm=off`](https://docs.kernel.org/admin-guide/kernel-parameters.html) leaves firmware settings alone. T0-2 showed ASPM disabled on every inspected link while the profile shipped both settings.
- **T3-6 [high].** The source cmdline has 17 fields, the 15 kernel options, `rw` and `root=UUID=…`. Count the rendered entry separately under T4-9.
- **T3-7 [high].** Keep `nowatchdog`, which returned in 7.204.0. `kernel.nmi_watchdog=0` stops only the hard-lockup detector, so this option adds the loss of the soft-lockup detector (§4c).
- **Closed [high].** T3-2 left `clearcpuid=umip` out in 7.160.0. T3-5 retired `amd_iommu=on` in 7.164.0. The [AMD parser](https://github.com/gregkh/linux/blob/v7.3.10/drivers/iommu/amd/init.c#L3802-L3839) has no `on` branch in 7.3.10 or 7.4. See §6a for the effect of the retained `iommu=pt`.

### T4 — Boot, recovery and firewall · PASS-WITH-FIXES

**T4-9 · FIX in this audit [high].** Identify the installed manager and inspect its generated entries now. The [CachyOS mirror](https://mirror.cachyos.org/repo/x86_64/cachyos/) lists `systemd-boot-manager-25-1-any.pkg.tar.zst` dated 2026-12-15. Version 25 still [appends `LINUX_OPTIONS`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L225-L316) to a populated `/etc/kernel/cmdline` and still clears the entries first (T4-3). With both 7.311.0 inputs unmodified and a matching root UUID, a regular entry has **32 fields**, the 17 of the cmdline (T3-6) and a second copy of the 15 kernel options. New in 25, the manager compares the file's `root=` with the mounted root's UUID, PARTUUID and device. If none matches, it appends the detected `root=UUID=`, so a stale file yields two `root=` values.

**By installed version.** §4a shows what each manager version writes. Under 21, check the derived root, surviving fallback entries and their images. Under 22, expect each option once. From 23 on, expect the 32 fields, and under 25 also look for a second `root=`. For an unknown build, inspect the installed manager and its entries. The installer then prints the 23-and-later advice as a hint only (I3786–3799).

With a missing or empty cmdline, version 25 emits the detected `root=UUID=` and `LINUX_OPTIONS` without `rw` on this layout. Version 24 also emitted `rw`. The [CachyOS boot guide](https://wiki.cachyos.org/configuration/boot_manager_configuration/) covers only `LINUX_OPTIONS`. The manager also reads `/etc/kernel/cmdline`, so check that file, `/etc/sdboot-manage.conf` and the drop-ins (§4a).

**Decision rule.** If every option appears twice with the same value, leave both files alone, because no supplied evidence shows a performance loss. A conflicting value, unexpected root, stale drop-in or missing entry requires investigation before reboot. Avoid one-sided edits. A single-file run on either source can regenerate entries with the other source still stale.

**Compatibility calculation, conditional only.** A future profile that drops 21 support could keep the complete 342-byte cmdline and emit `LINUX_OPTIONS=""`, which would remove the repeats. Removing the obsolete fallback assignment too yields **502 → 180 B** for `/etc/sdboot-manage.conf` (SHA-256 `f62b00c971ed987953a8ce91170b9a9645cd836f477b5325a7c1e74791802531`). It would touch both generators, the installer's key check (I1707), the verifier's sdboot-manage checks (V1289–1292), the guidance in both scripts and the installer README. On 21 or when the full cmdline is absent this variant could lose the tuned kernel options. **Do not apply it to this pair.**

**T4-1 · Legacy fallback [medium].** Do not assume every deployment has a fallback. Manager 22 and later write no fallback entry, and 21-1 misses a fallback image under `/boot` (§4a). A 21-style `LINUX_FALLBACK_OPTIONS="quiet"` keeps **one** of the 15 kernel options. With the referenced [CachyOS config](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/config), a boot from such an entry gets a translated lazy DMA default, firmware-default ASPM and a possible zswap-on window until the zram rule runs. It also lacks the explicit IPv6 disable, the C-state cap, the forced fsck policy and `nowatchdog`.

**T4-3 · Recovery and entry ownership [high].** Require the ESP mounted at `/boot`, or `/boot` linked to its mount point, with no separate XBOOTLDR. `DEFAULT_ENTRY=manual` has no effect, because managers 21 to 25 never act on it. [`default @saved` and `timeout 0`](https://man.archlinux.org/man/loader.conf.5.en) control systemd-boot, subject to EFI overrides. Holding a key before it launches can show the menu. `editor no` disables its command-line editor. Confirm the selected entry when the `LoaderEntryLastBooted` EFI variable is missing, as on the first boot under `@saved` or after an NVRAM reset, or names a deleted entry.

- `REMOVE_EXISTING="yes"` in `/etc/sdboot-manage.conf` (`SDBOOT_REMOVE_EXISTING` in the scripts) makes every regeneration delete all entries first, hand-written and Easy Anti-Cheat ones included (§4a). The [package hook](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-kernel-update.hook) triggers regeneration on a kernel install or update. The 25-1 hook ignores `linux-cachyos-eac`, the [packaged 24-1 hook](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-kernel-update.hook) does not. First copy needed entries out of `/boot/loader/entries`, as in step 1 of A5. The T4-11 copies exclude them.
- Confirm the paths, selected root and nonempty kernel and initramfs files for each intended entry. ry-verify checks only the entries that remain, so a deleted one goes unnoticed. Its image check shows only that the files exist and are not empty. Keep a live USB. The installer README's [boot-failure steps](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L285) rebuild images and entries from a chroot, with the ESP mounted at the link's target if `/boot` is a symlink. **Stop before reboot on exit 4, a DO NOT REBOOT warning, an unresolved boot-file write or readback, or a missing intended entry, whatever the exit code (§8g).** Inspect package operations, hook output, recovery copies and the actual regenerated entries in that order.
- A third-party [mkinitcpio configuration](https://man.archlinux.org/man/mkinitcpio.8.en) can override the managed settings. Presets explicitly passing a configuration can bypass the drop-in directory even when they name the standard file.

**T4-10 · Root-layout check [high].** The installer refuses a detected Btrfs subvolume, ZFS, device-mapper or md root, depending on the target (table under Root and boot boundaries in §8g). The shipped cmdline lacks subvolume and encryption options, and the hooks lack the matching storage setup. A failed source lookup, an LVM `/dev/<vg>/<lv>` link without a working `realpath` or a source outside `/dev` still leaves the topology unknown. Confirm the device chain with §7a.

**T4-11 · FIX in this audit [high].** Check where each copy came from before restoring it. Since 7.309.0 the installer attempts an original and a rolling copy of the four boot files and of a rewritten `/etc/fstab` (§8g). Releases 7.176.0 to 7.308.x kept only the rolling `.ry.bak`. Where they rewrote a file more than once, that copy and any `.ry.orig` seeded from it hold ry-install's own content ([README](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L127)). Compare each copy with §8e. `mt7925e.disable_aspm=1` among its options or a first line starting with `# ry-install:` means it is ry-install's own output, not a recovery source. Their absence proves nothing. Before 7.203.0 `loader.conf` began with `# systemd-boot loader configuration` and `mkinitcpio.conf` with `# mkinitcpio configuration`. In an fstab copy the mark is `lazytime` with `commit=10` on the ext4 rows, because `noatime` can be stock. [Uninstall step 3](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L301) says what to do per file. No `.ry.bak` was left after the 2026-09-17 run (T0-7), so a boot-file copy on this machine probably holds ry-install's own content.

**T4-4 · Firewall handoff [high for control flow, medium for host outcome].** I2888–2977 takes the following steps when `ufw.service` is in `MASK`. Work at the machine itself, because the new ruleset accepts no new SSH or Remote Play connection (§6a).

1. `_csm_enable_nftables_first` requires `nftables.service` in `EXPECTED_SERVICES`. It accepts an existing `inet filter input` base chain with `policy drop` or tries to enable and start nftables and probes again. An expired sudo cache can leave the result unknown. Look in the run's JSONL log (§8g) for `NFT_PRE_ENABLE_SKIP`, `NFT_PRE_ENABLE_OK`, `NFT_PRE_ENABLE_FAIL`, `NFT_PRE_ENABLE_LAPSE` or `NFT_PRE_ENABLE_UNMANAGED`.
2. `_csm_prepare_ufw_masking` returns 2 with a prominent warning for an already masked ufw unit and an unconfirmed nftables policy. Otherwise a missing ufw binary permits the mask path. With the binary present and policy unconfirmed, return 1 withholds the mask. With policy confirmed and the unit active, the installer tries to disable ufw. Failure or lost privilege also withholds the mask. Both nonzero returns remove ufw from this run's mask list and mark the phase WARN.
3. In the same log, look for `UFW_MASK_DEFERRED`, `UFW_RULE_FLUSH_OK`, `UFW_RULE_FLUSH_FAIL`, `UFW_RULE_FLUSH_LAPSE`, `UFW_RULE_FLUSH_SKIP` and `SECURITY_POSTURE`. The posture message precedes the actual mask. Starting nftables can already have loaded the file containing `flush ruleset`. A full run's `enable --now` re-runs the oneshot (I3041), which flushes and reloads the live ruleset even when the file is unchanged.

**Verification boundary.** V1705 and V2496 check masks and unit state, V2305 the live input policy and V2296 the IPv4 ping accept (§§9a–b). A failed file deployment can still reach the service phase (§8g).

**T4-5 · Severity [high].** Keep the six advisory sweeps at their current levels. Review them even when `--check` exits 0. Full verification logs the same keys as the silent check.

| Verifier function | Full verification when found | Silent check evidence |
|---|---|---|
| `_vss_modprobe` | WARN on unmanaged `60-ry-*.conf` | `MODPROBE_STALE_DROPIN` before cached sudo is required |
| `_vssv_orphan_masks` | INFO on administrator masks outside `MASK` | `MASK_ORPHAN` after sudo and systemctl gates |
| `_vsb_sdboot_dropins` | WARN on possible overriding configuration | None |
| `_vsb_mkinitcpio_dropins` | WARN on drop-ins or another preset configuration, INFO when the preset explicitly selects the main file | None |
| `_vsu_wireplumber` | WARN on other role setters or property overrides | None |
| `_vsc_strays` | INFO for identified extra files beside managed paths. WARN `Package ownership unread` when `pacman -Qo` cannot be read (V1875), and package files then list as strays too | None |

**Closed [high for current behavior].** T4-2 retained zstd `-3`, which replaced `-1` in 7.158.0. T4-7 added the ICMPv6 base accept in 7.159.0. T4-8 narrowed the first post-hook from a broad boot glob to the exact loader path by 7.169.0. T4-6, a misreading of the `--check` sweep order, remains withdrawn (order in the table above).

### T5 — Protected decisions · PASS

**Apply these boundaries to §3.** Only a measured change or an explicit new decision reopens them.

| Area | Keep | Interpretation |
|---|---|---|
| CPU | `CPUPOWER_GOVERNOR=powersave` and `EPP_PREFERENCE=performance` | The governor moved to `powersave` in 7.204.0, back to `performance` in 7.209.0 and to `powersave` again in 7.217.0 on 2026-09-25. An [AMD P-State proposal](https://ratatoskr.run/lkml/2026/07/17328179) measured the EPP preference and the policy minimum, two separate controls (§4b), on a Steam Deck APU in Civilization VI. EPP `performance` instead of `balance_performance` cut p99.9 frame time by about 40%. Raising the busy core's minimum to nominal, as the `performance` governor does on every core, made it 13–21% worse. The author [attributes the frequency drop to that chip's firmware](https://ratatoskr.run/lkml/2026/07/17339260), so the size of the gain may not transfer. The [CachyOS guide](https://wiki.cachyos.org/configuration/general_system_tweaks/) also recommends `powersave` plus an EPP preference. |
| EPP | Five named choices only | `dynamic` lets the driver change the EPP with the platform profile and power source, and `custom` stands for a raw number. Neither belongs in the allowed set. |
| GPU | `GPU_DPM_LEVEL=high`, never `profile_peak` or a manual profile | The [AMDGPU documentation](https://docs.kernel.org/gpu/amdgpu/thermal.html) says that `high` forces the clocks to the highest power state. Pinning the level stopped a laptop's hang at AC plug-in ([#6089](https://gitlab.freedesktop.org/drm/amd/-/work_items/6089)) but does not prevent the hang in A5. |
| Platform | `BLACKLIST_AMDXDNA=false` with `iommu=pt`, C-state cap (T3-1), ASPM controls (T3-4), CPU mitigations (G-4), 32 GiB UMA reservation, no new THP policy | The NPU driver can load without a working NPU (§6a). The rest are owner decisions. |
| Display and BIOS | Fixed 60 Hz without adaptive sync, current BIOS settings | Owner decisions. No change is proposed. |
| Resolver | No upstream server, DoT or DNSSEC pin in the profile since 7.148.0 | Keep the reported router design. Requiring DoT to a plaintext-only LAN resolver could interrupt name resolution. |
| Audio | BlueZ auto-enable and three reconnect attempts, A2DP and BAP sink/source roles, no HFP/HSP | LE Audio stays off by the 2026-10-27 decision. The managed BlueZ file omits `Experimental` and `KernelExperimental`, so the two BAP roles [stay idle](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L262). |
| Packages | Keep the gaming meta package, `lib32-mesa`, `MODULES=(amdgpu)`, Wi-Fi backend and `WINEDEBUG=-all` | Continue with no kernel or Mesa floor. A5 is host guidance, not a new floor. |
| Persistence | No new package-state ledger or report mode | A name removed from `PKGS_ADD` stays installed (§8f). `--report` was removed in 7.264.0. |

**Retirement checks.** Check absence in the effective arrays and managed files.

- The kernel options stay free of `tsc=reliable`, `8250.nr_uarts=0`, both UMIP clearing forms (`clearcpuid=umip` and `clearcpuid=514`), `amd_iommu=on`, `amd_iommu=off`, `ttm.pages_limit`, `amdgpu.gttsize`, `pcie_aspm=off` and `preempt=`.
- No global `AMD_VULKAN_ICD`, `DXVK_LOG_PATH`, `VKD3D_CONFIG`, `PROTON_ENABLE_WAYLAND`, `PROTON_FSR4_RDNA3_UPGRADE`, `FSR4_UPGRADE`, `PROTON_FSR4_UPGRADE`, `FSR4_WATERMARK` or `PROTON_FSR4_INDICATOR`. The five FSR 4 names left between 7.105.10 and 7.195.0.
- No declared additions of `ddcutil`, `git-delta`, `archlinux-contrib`, `dmemcg-booster`, `plasma-foreground-booster`, `scx-tools` or `scx-scheds`, and no `scx_loader.service`. The owner rejected sched_ext on 2026-08-15. No ModemManager mask, netdev budget pins (T2-1), `vm.swappiness` pin (removed in 7.171.0), `vm.page-cluster` pin, dedicated soft-mixer drop-in (7.229.0), `RY_REMOTE_PLAY_PORTS` (7.137.0), preemption advisory (7.139.0 r2), explicit `-T0` option (7.140.0) or legacy floor and NTP bypasses (`RY_INSTALL_SKIP_KERNEL_FLOOR_CHECK` and `RY_NO_NTP_REMEDIATION`).
- The old `60-ry-blacklist-amdxdna.conf` and `60-ry-mt7925e.conf` remain candidates for the stale-file sweep. Preserve the IPv4 ping and ICMPv6 accepts, all five sleep target masks and the single-header sysctl layout.

<a id="gaming"></a>

## 3. Gaming and performance

**Follow the order in §3e, which starts with the kernel (A5).** Its first checks change nothing in the profile.

This review covers 33 candidates, seven of them new (G-27 to G-33). It found no new frame traces, so every effect size stays `not_determinable`.

### 3a. Test conditions

**Assumptions [medium].** Use the machine in §0a, whose 60 Hz display runs without adaptive sync. At 60.000 Hz each refresh takes 16.667 ms. This screen shows at most 60 complete, tear-free refreshes per second, so the gains available are steadier frame times, lower input latency and fewer stalls.

The configured values are in §8e, their ratings in §4g and the live reads in §§7b–g.

### 3b. Gaming uplift matrix

Source ratings use the terms in §4g, and G-21 and G-24 give the kernel status instead. New marks a candidate added on 2026-12-22. Host fact marks one that only the machine can settle. T0 means observation. T1 covers a reversible title or user override. T2 covers managed system configuration. T3 requires a kernel command-line change. T5 records a protected decision. BIOS, host, kernel and Upstream name work outside both scripts. No row authorizes a change to either script.

| ID | Lever | Gate state | Source rating, 2026-12-22 | Tier | Next step |
|---|---|---|---|---|---|
| G-1 | 85 W power budget | Open | Current, see G-29 | T0 / BIOS | Read the platform profile (G-29), then trend power, clocks and temperatures during the same ten-minute scene. |
| G-2 | UMA reservation and GTT | Decided | Disputed, AMD advises a small reservation | T5 | Read both pools under load. |
| G-3 | zram and swappiness | Narrowed | Disputed, 100 to 180 | T0 → T2 | Check swap deltas, memory pressure, `node_unreclaimable` and coincident stalls. |
| G-4 | `mitigations=off` | Blocked pending risk acceptance | Current | T5 | Keep protections. Review the exposure in §6b before any reconsideration. |
| G-5 | `pp_power_profile_mode` | Blocked by DPM decision | Current | T5 | Retain `high`. |
| G-6 | `RADV_PERFTEST=nggc,nircache` | Adopted, unmeasured | Disputed upstream for `nggc` | T1 | Drop one flag at a time and compare with the shipped pair. |
| G-7 | Vulkan presentation | Open | Current | T1 | Record the actual mode, then compare FIFO with the existing mode. |
| G-8 | Wired versus wireless | Open | Host fact | T0 / host | Verify route and compare latency distribution and loss. |
| G-9 | Frame-time logging | Narrowed to live capture | Current | T0 / T1 | Test the default hotkey and inspect the raw CSV. |
| G-10 | `MANGOHUD_DLSYM=1` | Adopted, retired as a lever | Superseded | T1 | Verify OpenGL injection through the wrapper (§3c), not through this inert variable. |
| G-11 | Transparent huge pages | Decided | Disputed, ArchWiki says `never` | T5 | Read the current policy. |
| G-12 | Mesa shader-cache backend | Conditional interaction | Limit contradicted | T0 / T1 | Hold Steam's pre-caching state fixed, then inspect the launch environment. |
| G-13 | PipeWire quantum | Symptom-gated | Current | T1 → T2 | Correlate audible trouble with driver quantum and new errors. |
| G-14 | Proton-CachyOS version | Open, A2 | Current, 11.0-20261204 | T0 / host | Take the reading A2 asks for. |
| G-15 | Gamescope and scaling | Open | Current, 3.17.3 | T1 | Measure wrapper overhead at native resolution before upscaling. |
| G-16 | Core locality and L3-aware balancing | Open | Current, changed in Linux 7.2 | T1 | Compare the scheduler's L3 switch on and off before any affinity test. |
| G-17 | `amdgpu.ppfeaturemask` | UNCERTAIN | Current | T3 | No mask proposed. |
| G-18 | One 60 Hz limiter | Open | Current, DXVK advises against its own limiter | T1 | Test one limiter with V-Sync held constant. |
| G-19 | Per-application Mesa options | Standing scope rule | Current | T1 | Check whether the driver exposes a matching drirc option. |
| G-20 | `amdgpu.sg_display=0` | Symptom-gated | Current | T3 | Require repeatable flicker or corruption under pressure. |
| G-21 | `amd_pstate.epp_boost` | Monitor only | Absent, proposal unmerged | Upstream | Recheck the matching driver source before treating it as available. |
| G-22 | RADV RT Wave32 | Retired, default | Current | Upstream | No override. |
| G-23 | CPPC floor priority | UNCERTAIN | Current | T0 / T2 | Read both per-policy floor attributes first. |
| G-24 | Second graphics pipe | Withdrawn upstream | Active in 7.3.0–7.3.10 and the 7.4 release candidates, removed in Linux 7.4 | T0 / kernel | Move to a kernel without this pipe (A5). |
| G-25 | Device-memory boosters | Reverted | Current | T5 / T2 | Reopen only if AMDGPU registers GTT for device-memory control. |
| G-26 | Forced variable-rate shading | Quality-gated | Current | T1 | Compare frame tails and matching captures of motion, text and UI. |
| G-27 | Input latency path | Open | New | T1 | Follow the order in G-27, starting with in-game Anti-Lag 2 on Mesa 26.3.3 or later. |
| G-28 | Package architecture and kernel build | Open | New | T0 / host | Read the repository order and package architecture tags. |
| G-29 | ACPI platform profile | Host-gated | New | T0 | Read name, profile and choices before trusting the 85 W policy. |
| G-30 | Clocksource | Open | New | T0 | Confirm that `tsc` is current. |
| G-31 | Per-title scheduler slice | Open | New | T1 | Compare `chrt -o -T 500000` under CPU contention. |
| G-32 | GFX power-gating delay | Monitor only | New | Upstream | Watch drm/amd #6293. |
| G-33 | C-state cap versus peak boost | Decided, T3-1 | New, disputed | T5 | Only if the owner reopens T3-1, compare single-thread clocks, package power and 1% lows. |

#### Power, memory and protection

**G-1 [medium].** The prior BIOS record lists the sustained, fast and slow power limits (SPL, fPPT and sPPT) at 85,000 mW. The [installer's BIOS notes](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L281) also specify STAPM Boost Override 1, STAPM Boost 0 and a 90 °C limit. Treat those settings as assumptions. The processor has a 55 W default TDP, configurable from 45 to 120 W ([Tom's Hardware](https://www.tomshardware.com/pc-components/cpus/amds-beastly-strix-halo-ryzen-ai-max-debuts-with-radical-new-memory-tech-to-feed-rdna-3-5-graphics-and-zen-5-cpu-cores), and [AMD](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) when last readable on 2026-12-13). AMD gives a 100 °C maximum. [Beelink](https://www.bee-link.com/products/beelink-gtr9-pro-amd-ryzen-ai-max-395) lists 120 W default and advertises 140 W peak. If `PkgWatt` is available, identify its domain before comparing it with firmware limits. A plateau near 85 W supports the power-limit hypothesis. Lower rendering cost can still help under a power cap.

**G-2 [high for code, medium for host history].** The owner chose 32 GiB UMA on 2026-09-06. `ttm.pages_limit=20971520` (80 GiB) shipped at 7.199.0 and left at 7.217.0. The [AMDGPU driver](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L296-L303) marks `amdgpu.gttsize` deprecated. Without `ttm.pages_limit`, [TTM](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/ttm/ttm_tt.c#L480-L481) limits itself to [about half of system memory](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/ttm/ttm_device.c#L88-L100). [AMD's ROCm 10.2 guide](https://rocm.docs.amd.com/en/docs-10.2.0/reference/system-optimization/rdna3-5.html) recommends the opposite for these APUs, a small BIOS reservation such as 0.5 GB and a higher TTM limit. It sees little benefit in reserved memory for most workloads. T5 keeps `ttm.pages_limit` and `amdgpu.gttsize` absent. Read VRAM and GTT use during play (§7d). MangoHud [reads both counters](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/amdgpu.cpp#L525-L528), but on an APU its `vram` figure [is their sum](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/hud_elements.cpp#L650-L654). The `gpu_vram_used` column of its log [holds VRAM alone](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay.cpp#L147).

**G-3 [high for defaults].** The vendor's sysctl file, its zram rule and the ArchWiki recipe give three different swappiness values (§4e). [Linux VM guidance](https://docs.kernel.org/admin-guide/sysctl/vm.html) bases swappiness on relative I/O cost. Since Linux 7.0 a `kswapd` that gave up on a node resumes [only once that node is balanced again](https://github.com/gregkh/linux/blob/v7.3.10/mm/vmscan.c#L7642-L7654). The [ArchWiki](https://wiki.archlinux.org/title/Gaming) warns that single-node desktops can stay locked out once swap fills, with stalls and very slow file reads. `node_unreclaimable` 1 shows that state (§7e). A game that vanishes under pressure may have been ended by systemd-oomd (§7e). `cachyos-settings` 1.4.9 [has it watch every slice of the user manager](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/systemd/user-generators/cachyos-oomd-generator#L19-L34) and [enables the service](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/cachyos-settings/cachyos-settings.install#L1) [on new installs](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/cachyos-settings/cachyos-settings.install#L23-L27). Its [exception for the session slice](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/systemd/user/session.slice.d/10-ignore-session-slice.conf) does not reach KWin or the Plasma shell inside it, because systemd [does not apply that preference to child groups](https://man.archlinux.org/man/systemd.resource-control.5.en). The service acts when memory and swap use both pass 90% ([oomd.conf](https://man.archlinux.org/man/oomd.conf.5.en)), or when a slice stays above 80% memory pressure for 30 s. Without concurrent pressure and stutter, leave the vendor's swappiness alone.

**G-5 [high].** [AMDGPU power control](https://docs.kernel.org/gpu/amdgpu/thermal.html) requires `manual` before adjusting `pp_power_profile_mode`. Profiling modes such as `profile_peak` disable clock and power gating.

#### Graphics, logging and the network path

**G-6 [high for parsing].** `nggc` entered at 7.212.1 and `nircache` at 7.217.0. [Mesa](https://docs.mesa3d.org/envvars.html) associates them with NGG culling on GFX11+ and per-stage graphics NIR caching. The [parser](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_instance.c#L132-L138) reads both, and its [26.3.2](https://gitlab.freedesktop.org/mesa/mesa/-/raw/mesa-26.3.2/src/amd/vulkan/radv_instance.c) and [26.3.3](https://gitlab.freedesktop.org/mesa/mesa/-/raw/mesa-26.3.3/src/amd/vulkan/radv_instance.c) versions are the same Git blob, `ea450f1f0c772711d2027bfb12b5d17f43f04004`. The [culling path](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L2819-L2828) checks the opt-in on GFX11+, honors `RADV_DEBUG=nonggc` and is still marked as to be investigated for GFX11. Upstream also has an open question on [enabling it](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16492). The [cache switch](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_device.c#L1310) reaches [graphics compilation](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_pipeline_graphics.c#L2457-L2481). A launch option replaces the entire `RADV_PERFTEST` string. Confirm the title uses RADV. Leave `sam`, `nosam`, `dmashaders` and `nogttspill` out. The last one removes an allocation fallback.

**G-7 and G-18 [high for behavior].** The [Vulkan specification](https://github.com/KhronosGroup/Vulkan-Docs/blob/v1.4.372/chapters/VK_KHR_surface/wsi.adoc#L4428-L4474) defines FIFO (queue, wait for vertical blank), mailbox (replace the pending image) and immediate (no wait, can tear). [Mesa's `MESA_VK_WSI_PRESENT_MODE` override](https://docs.mesa3d.org/envvars.html) accepts `fifo`, `relaxed`, `mailbox` and `immediate`. In a native Wayland window, Mesa offers `immediate` only with compositor [tearing control](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/vulkan/wsi/wsi_common_wayland.c#L2014-L2019) and never offers `relaxed`. It [ignores an unsupported override](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/vulkan/wsi/wsi_common.c#L645-L658) and keeps the game's own mode. KWin 6.8.4 [allows tearing by default](https://github.com/KDE/kwin/blob/v6.8.4/src/kwin.kcfg#L271-L273). Start with the game's own synchronization control. Test one limiter at a time, from the game, MangoHud `fps_limit`, Gamescope `-r` or [DXVK](https://github.com/doitsujin/dxvk/blob/v3.2.1/dxvk.conf#L94-L96), whose `dxvk.maxFrameRate` overrides [`dxgi.maxFrameRate`](https://github.com/doitsujin/dxvk/blob/v3.2.1/src/dxgi/dxgi_options.cpp#L215-L216) and [`d3d9.maxFrameRate`](https://github.com/doitsujin/dxvk/blob/v3.2.1/src/d3d9/d3d9_options.cpp#L45-L46). DXVK's own file [advises against its limiter](https://github.com/doitsujin/dxvk/blob/v3.2.1/dxvk.conf#L75-L80) when MangoHud's or Gamescope's is available.

Check inherited frame caps before labeling a run uncapped. The [SLR launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2606-L2609) calls a [frame-rate helper](https://github.com/loathingKernel/umu-protonfixes/blob/f346a31a540d1708bf26ee8f5c44519acfb03a29/utilities.py#L59-L70). It takes the first defined value in the order `DXVK_FRAME_RATE`, `VKD3D_FRAME_RATE`, `PROTON_FRAME_RATE` and adds `dxgi.maxFrameRate` and `d3d9.maxFrameRate` to `DXVK_CONFIG`.

**G-8 [medium].** Verify the route to the actual destination first (T0-8). Owners disagree about this model's Realtek ports. [One owner](https://bbs.bee-link.com/d/7762-gtr-9-pro-ethernet-malfunction-under-load?page=27) lost them under both Windows and Ubuntu until the machine had been switched off and unplugged for 30 s. Another on the same page had no failure. Compare Wi-Fi and Ethernet at the same endpoint and load, measuring median and p95 round-trip time, jitter and loss. The reported 04:05 router/modem reboot affects a shared upstream path. Exclude that window. The profile's [`autoconnect-retries-default=0`](https://www.networkmanager.dev/docs/api/latest/NetworkManager.conf.html) applies only to connections that can auto-connect and set no retry count of their own.

Rule out two reported MT7925 faults before comparing routes. On kernels 7.1 to 7.3.5 a multi-link connection on 5 and 6 GHz could [stop passing traffic within minutes](https://ratatoskr.run/regressions/2026/08/17413014/t) while the link still looked healthy. The fix is in 7.3.6, whose [changelog](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.6) lists it as `mt7925: keep MLD membership consistent during link add`, and in 7.4. Linux 6.18 never had the fault. Firmware build `20260813113118`, shipped in linux-firmware 20260910 to 20261019, has [one report](https://ratatoskr.run/linux-wireless/2026/09/17508975/t) of 23–29% packet loss at about −70 dBm. A second tester could not reproduce it. Tag 20261124 ships build `20261016233029`. §7e reads the link count and the loaded build.

**G-9 [high for upstream behavior, unverified on host].** None of the 21 directives in the profile's MangoHud file sets a logging option (file 17 in §8e). The [MangoHud 0.8.4 README](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/README.md#L523-L529) calls a configured output folder required, but the code at this tag does not need one.

- The [logger constructor](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L246-L271) falls back to the process's `HOME` when the configured folder is empty.
- The [Linux defaults](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay_params.cpp#L914-L984) select `log_interval=0` and **Left Shift + F2**. The [hotkey handler](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/keybinds.cpp#L34-L43) toggles capture. **Right Shift + F12** toggles display.
- The [per-frame path](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay.cpp#L258-L305) attempts a sample with zero interval. [Recording](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L316-L330) requires active logging and valid data.

Confirm the overlay belongs to the intended process. Toggle logging on and off, then verify a new nonempty, timestamped CSV in the game's writable home or configured directory. Look for [frame records](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L190-L234) with `frametime` in milliseconds and `elapsed` in nanoseconds on this tag. Exclude `_summary.csv`. 0.8.5-rc1 keeps the same logging defaults and hotkeys.

**G-10 [high].** `MANGOHUD_DLSYM=1` entered at 7.212.1. MangoHud no longer reads it, because the lookup is commented out in [0.8.4](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/gl/shim.c#L263-L269) and [0.8.5-rc1](https://github.com/flightlessmango/MangoHud/blob/v0.8.5-rc1/src/gl/shim.c#L294-L299). The [wrapper](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/bin/mangohud.in#L25-L28) also treats `--dlsym` as a no-op. The variable does nothing, so leave it set.

#### Memory, audio and per-title experiments

**G-11 [medium for the host].** The owner withdrew `transparent_hugepage=madvise` on 2026-09-25. CachyOS kernels default to `always` (§4b). Read the [top-level and per-size policies](https://docs.kernel.org/admin-guide/mm/transhuge.html), starting at `/sys/kernel/mm/transparent_hugepage/enabled`, before recording that as live. `vm.compaction_proactiveness=0` stops only [proactive compaction](https://docs.kernel.org/admin-guide/sysctl/vm.html), not compaction on demand or THP.

**G-12 [high for the tagged launch path].** The [installer README](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L211-L217) notes that the per-game cache has no size cap.

1. Both scripts set `PROTON_LOCAL_SHADER_CACHE=1` and `MESA_SHADER_CACHE_MAX_SIZE=16G`.
2. [Proton-CachyOS 11.0-20261204 SLR](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2606-L2613) maps the switch to `localshadercache` and calls its pinned [protonfixes helper](https://github.com/loathingKernel/umu-protonfixes/blob/f346a31a540d1708bf26ee8f5c44519acfb03a29/utilities.py#L74-L117). The helper returns early without the flag or a nonempty `STEAM_COMPAT_SHADER_PATH`.
3. Otherwise `setdefault` supplies `MESA_DISK_CACHE_SINGLE_FILE=1` when absent. An inherited 16G string survives its 10G default. An explicit `MESA_DISK_CACHE_SINGLE_FILE=0` also survives.
4. [Mesa's Fossilize single-file backend](https://docs.mesa3d.org/envvars.html) ignores that size limit. ry-verify's environment check can pass anyway, because it compares only the variable's value.
5. The [Proton README](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L137) says the switch keeps a per-game cache even with Steam's shader pre-caching off. CachyOS [advises turning pre-caching off](https://wiki.cachyos.org/configuration/gaming/) for its Proton builds and raising the cache limit.

[Mesa selects](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/util/disk_cache.c#L228-L242) single-file before database, then multi-file. A [read-only Fossilize cache](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/util/disk_cache.c#L296-L312) can coexist with another writable backend.

For your own running game, enter the rendering process PID. This fish check prints only selected, simple values from its [initial environment](https://man7.org/linux/man-pages/man5/proc_pid_environ.5.html). An empty result is inconclusive.

```fish
begin
    set --local game_pid
    if read --prompt-str 'Game PID > ' game_pid
        if string match --quiet --regex '^[1-9][0-9]*\z' -- "$game_pid"
            grep --null-data --extended-regexp '^(PROTON_LOCAL_SHADER_CACHE|MESA_DISK_CACHE_SINGLE_FILE|MESA_DISK_CACHE_DATABASE|MESA_DISK_CACHE_MULTI_FILE|MESA_DISK_CACHE_COMBINE_RW_WITH_RO_FOZ|MESA_SHADER_CACHE_MAX_SIZE|DXVK_FRAME_RATE|VKD3D_FRAME_RATE|PROTON_FRAME_RATE|RADV_PERFTEST)=[a-zA-Z0-9_,.-]*$' "/proc/$game_pid/environ" | tr '\0' '\n'
        end
    end
end
```

**G-13 [high for scope].** Neither script pins the PipeWire quantum. In [`pw-top`](https://docs.pipewire.org/page_man_pw-top_1.html) compare driver `QUANT / RATE` in seconds and changes in `ERR` during audio problems. A shorter period can increase underruns. For one session, `pw-metadata -n settings 0 clock.force-quantum 256` [lowers the quantum](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L179-L182) and `0` restores automatic selection. Proton-CachyOS 11.0-20261204 [uses its native PipeWire driver by default](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L1619). `PROTON_USE_PIPEWIRE=0` [switches it to PulseAudio](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2069-L2070).

**G-14 [high for the reference build].** §0d gives the current Proton-CachyOS release. Steam can choose a custom tool for a title regardless of the installed package.

**G-15 [high for package source].** The [gaming applications recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/cachyos-gaming-applications/PKGBUILD) pulls in Gamescope, MangoHud, its 32-bit build, Steam and the gaming meta package. §0d lists the packaged Gamescope versions. [Gamescope](https://github.com/ValveSoftware/gamescope/blob/3.17.3/README.md) supports nested composition, limiting, FSR 1.0 and NIS. For the upscaling test, hold the wrapper and output resolution fixed and lower the internal resolution at the same aspect ratio.

**G-16 [high for the scheduler code, unverified on host].** Since Linux 7.2 the scheduler [tries to keep one process on one L3 group](https://github.com/gregkh/linux/blob/v7.3.10/init/Kconfig#L1039-L1048). CachyOS [builds this in](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/config#L264), and it is [on by default](https://github.com/gregkh/linux/blob/v7.3.10/kernel/sched/topology.c#L857) where a chip has more than one group. For a group of 16 hardware threads it [acts only while about six or fewer threads of the process run at once](https://github.com/gregkh/linux/blob/v7.3.10/kernel/sched/fair.c#L1531-L1549). [`/sys/kernel/debug/sched/llc_balancing/enabled`](https://github.com/gregkh/linux/blob/v7.3.10/kernel/sched/debug.c#L747-L750) takes 0 or 1 without a reboot, so one title can be compared both ways. No published game result for such a chip was found. For a manual test, read the [actual L3 sharing groups](https://man7.org/linux/man-pages/man1/lscpu.1.html) instead of guessing from CPU IDs. Keep SMT siblings together. Compare one verified group with unrestricted scheduling through [`taskset`](https://man7.org/linux/man-pages/man1/taskset.1.html) for that launch only.

**G-17 and G-20 [high for interfaces].** The [power mask](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L494-L500) overrides driver power features. A safe mask and OverDrive support on this system remain **UNCERTAIN**. The [scatter/gather display parameter](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L968-L976) defaults to automatic selection.

**G-19 [high].** [Mesa reads the user's `.drirc`](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/util/xmlconfig.c#L1520-L1525). Use only a documented, supported option for the matched application.

#### Driver and kernel gates

**G-21 and G-23 [high for the source tags].** `epp_boost` is absent from `drivers/cpufreq/amd-pstate.c` in both [Linux 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c) and [7.4](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.c). The [proposal](https://ratatoskr.run/lkml/2026/07/17328179) is unmerged. It raises EPP to `performance` on busy cores and restores the policy value when they go idle. This profile already sets `performance` on every core, so the option alone would change nothing here (T5). From a lower EPP value it raised 1% lows by 31.8% in the author's Steam Deck runs, against about 16% for `performance` on every core, but left p99.9 unchanged.

For G-23, the [CPPC Performance Priority attributes](https://docs.kernel.org/admin-guide/pm/amd-pstate.html) communicate a preferred point for throttling under power or thermal constraints. [Visibility](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c#L1575-L1591) depends on `X86_FEATURE_CPPC_PERF_PRIO`. Both attributes [came with Linux 7.1](https://github.com/torvalds/linux/blob/v7.1/drivers/cpufreq/amd-pstate.c#L1525-L1526), so 6.18 LTS shows them on no CPU. Check `amd_pstate_floor_freq` **and** `amd_pstate_floor_count` across policies (§7c).

**G-22 [high].** The [Mesa 26.0 notes](https://docs.mesa3d.org/relnotes/26.0.0.html) record RT Wave32 on GFX11+. The [26.3.3 implementation](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L2840-L2861) also selects 32 for ray-tracing shaders on this family absent a Wave64 override.

**G-24 [high for code, unverified on host].** A5 describes the hang and names the kernels to use. The second pipe came with [this Linux 7.3 commit](https://git.kernel.org/linus/fec62b5e14254a7ce545f7a098c0b4aff88c6732).

| Source | When the driver selects one graphics pipe | Result on this GPU |
|---|---|---|
| [Linux 7.3.0–7.3.9](https://github.com/gregkh/linux/blob/v7.3.9/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1623-L1635) and 7.4-rc1 to [7.4-rc5](https://github.com/torvalds/linux/blob/v7.4-rc5/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1681-L1693) | `rs64_enable` is true. | The GC 11.5.1 image of the command prefetch parser in the §0c package (`gc_11_5_1_pfp.bin`) has a v1.0 header, not the v2.0 that sets `rs64_enable`, so two pipes are active. |
| [Linux 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1638-L1652), 7.4-rc6 and [7.4-rc7](https://github.com/torvalds/linux/blob/v7.4-rc7/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1680-L1694) | Either `rs64_enable` or `gmc.tmz_enabled` is true. | Two pipes stay active with default Trusted Memory Zone settings. On GC 11.5.1 that feature is [experimental and off by default](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_gmc.c#L964-L983). |
| [Linux 7.4](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1677-L1690) | Always. | Only `gfx_0.0.0` should exist. |

The [7.4 change](https://git.kernel.org/linus/8125240b6d69c975c3112c56f1c4704215c4f19b) cites user problems with pipe 1 and notes that other operating systems do not use it. CachyOS tag [7.3.10-1](https://github.com/CachyOS/linux/blob/cachyos-7.3.10-1/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1638-L1652) still builds two pipes. [7.4.0-1](https://github.com/CachyOS/linux/blob/cachyos-7.4.0-1/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1677-L1690) builds one. The 7.4 change closes three reports. In [#6107](https://gitlab.freedesktop.org/drm/amd/-/work_items/6107) an AI Max+ 395 like this one hung with MES `0x96` in native Vulkan, DXVK and vkd3d-proton games and in `kwin_wayland`. Disabling GFXOFF or CWSR did not help there. [#6075](https://gitlab.freedesktop.org/drm/amd/-/work_items/6075) has the same log on CachyOS with 7.3.1.

The [priority test](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_gfx.c#L149-L190) reserves pipe 1, queue 0 for high-priority contexts, which fits the reports of KWin failing on `gfx_0.1.0`. §7d looks for that ring.

Gamescope can request the same priority. In [3.17.3](https://github.com/ValveSoftware/gamescope/blob/3.17.3/src/rendervulkan.cpp#L543-L567) that request depends on `HasCapSysNice()`. A permission error can cause a [retry at regular priority](https://github.com/ValveSoftware/gamescope/blob/3.17.3/src/rendervulkan.cpp#L688-L702) for the general queue and then all queues.

**G-25 [high for code].** `dmemcg-booster` and `plasma-foreground-booster` entered at 7.198.0 and left at 7.200.0, with manual removal reported 2026-09-19. The [VRAM manager](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_vram_mgr.c#L968-L976) registers a device-memory region, while the [GTT manager](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_gtt_mgr.c) has no `dmem` or `cgroup` references. Both files are unchanged in 7.4. [Cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) documents `dmem.capacity` for visible regions. The systemd patches that would set device-memory limits for units, [PR 37079](https://github.com/systemd/systemd/pull/37079), are unmerged (§0d).

**G-26 [high for hardware scope].** [Mesa's test override](https://docs.mesa3d.org/envvars.html) allows `RADV_FORCE_VRS` rates `2x2`, `1x2`, `2x1` and `1x1` on GFX10.3 and newer. [Pipeline checks](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_pipeline_graphics.c#L1767-L1774) can prevent forcing the rate. Explicit VRS and flat shading limit applicability. The [driver restricts `RADV_FORCE_VRS_CONFIG_FILE`](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_device.c#L1521-L1543) to GFX10.3 devices without dedicated VRAM. That excludes gfx1151. Never add either variable to `ENV_VARS`.

#### Added on 2026-12-22

| ID | Expected gain | Risk | Measurement gate | fish read |
|---|---|---|---|---|
| G-27 | Less input delay. No frame-rate gain. | Lower frame rate on Mesa before 26.3.3. Possible ban where libraries are replaced online. | §3d plus an external latency tool | §0d Mesa version |
| G-28 | CachyOS claims 5–20% for v3 over the generic build, without game data. | Replaces most packages at once. | Same title before and after, §3d | §7a repositories and architecture |
| G-29 | Restores the intended power budget if a profile overrides it. | None for the read. | G-1 power trace | §7c platform profile |
| G-30 | Unmeasured, and only if the TSC was rejected. | None for the read. | Repeat the title after fixing the cause | §7c clocksource |
| G-31 | Steadier frame times under CPU contention. | Can slow the other work. | §3d with one fixed background load | §7c slice test |
| G-32 | Shorter bursts on the 8060S, at 50.9 W instead of 37.7 W of graphics power. | A hand-written register value can hang the GPU. | None until upstream changes | §7d GPU clocks |
| G-33 | Unknown direction. | Less predictable wake latency. | Alternating boots with and without the cap, §3d | §7c idle states |

**G-27 [high for code, unverified on host].** Start with the least invasive option.

1. **In-game Anti-Lag 2.** Mesa 26.3 [implements `VK_AMD_anti_lag` in RADV](https://docs.mesa3d.org/relnotes/26.3.0.html), and vkd3d-proton 3.2 [exposes it to Direct3D 12 titles](https://github.com/HansKristian-Work/vkd3d-proton/blob/v3.2/libs/vkd3d/device.c#L3856-L3866). No variable is needed. Before 26.3.3 the delay that RADV's Anti-Lag adds could keep growing after a sudden load change. [One report](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16959) has 60 fps falling to 20 for 20–50 s. The [fix](https://gitlab.freedesktop.org/mesa/mesa/-/commit/095f9492aad7da4311a91f5dd1750e6d6a8dc9cd) is in 26.3.3, which every repository except the generic one now has (§0d).
2. **Presentation mode.** Where a title renders well above 60 fps, compare mailbox with FIFO (G-7). Mailbox queues less and costs GPU power.
3. **Queue depth.** DXVK's [`dxgi.maxFrameLatency` and `d3d9.maxFrameLatency`](https://github.com/doitsujin/dxvk/blob/v3.2.1/dxvk.conf#L65-L72) cap queued frames per title through `DXVK_CONFIG`.
4. **Low-latency builds.** Proton-CachyOS accepts [`PROTON_DXVK_LOWLATENCY` and `PROTON_VKD3D_LOWLATENCY`](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2028-L2029) ([README](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L110-L111)). Both work at a fixed refresh rate. Variable refresh is an optional mode of the [DXVK fork](https://github.com/netborg-afps/dxvk-low-latency/blob/f0d10fa2e84c06e832b8f008ed203f88a4fd7215/README.md#L34-L36) only. The [vkd3d fork](https://github.com/netborg-afps/vkd3d-low-latency/blob/a578981e184166d0f151c12f373eb2e735a10d7e/README.md#L5) acts only in titles that use Reflex or waitable swapchains. It [supports neither Anti-Lag 2 nor frame generation](https://github.com/netborg-afps/vkd3d-low-latency/blob/a578981e184166d0f151c12f373eb2e735a10d7e/README.md#L66-L70). The opt-in [`LOW_LATENCY_LAYER`](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2079-L2081) [adds its own `VK_AMD_anti_lag`](https://github.com/Korthos-Software/low_latency_layer/blob/3138b14ebd059cd540444771dd184fbf7ead2a12/README.md#L41) on top of RADV's. DXVK [warns about bans](https://github.com/doitsujin/dxvk/blob/v3.2.1/README.md#online-multi-player-games) when online games see replaced graphics libraries.

**G-28 [high for packaging, unverified on host].** CachyOS publishes [x86-64-v3, v4 and Zen 4/5 repositories](https://wiki.cachyos.org/features/optimized_repos/). The [default kernel](https://wiki.cachyos.org/features/kernel/) uses Clang ThinLTO, an AutoFDO profile and a 1,000 Hz tick. Its [recipe](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/PKGBUILD#L53-L74) defaults to `-O3` and full preemption on every tier, so at the same version the generic and znver4 kernels differ only in their CPU target. On a generic or v3 tier, moving to znver4 is the broadest software change available. Finish the T4 boot checks first and follow the wiki's migration steps.

**G-29 [high for code, medium for this board].** Linux's AMD Platform Management Framework (PMF) driver can own the same limits as the BIOS policy. Where firmware exposes the static slider, it [starts in `balanced` and applies that profile](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmf/sps.c#L424-L448), which writes [SPL, fPPT and sPPT](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmf/sps.c#L208-L226) on interface version 1 or a [combined limit pair](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmf/sps.c#L193-L206) on version 2. Its [ID table](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmf/core.c#L280-L287) covers the root IDs that AMD's sibling driver [also uses for model 70h](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmc/pmc.c#L241-L246), which is this processor. With `power-profiles-daemon` masked, nothing moves the profile afterwards. If `amd-pmf` is not listed (§7c), the row closes for that boot.

**G-30 [high for mechanism].** Games read the clock constantly. The [ArchWiki](https://wiki.archlinux.org/title/Gaming) reports about 50 times higher `tsc` throughput than `hpet` or `acpi_pm` on a Zen 3 system. If §7c shows another clocksource than `tsc`, read the kernel log for the reason. Do not restore `tsc=reliable`, which [disables the stability checks](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L7963-L7969).

**G-31 [high for the interface].** Since Linux 6.12 an ordinary task can request its own EEVDF slice through [`chrt`](https://man.archlinux.org/man/chrt.1.en). The [ArchWiki](https://wiki.archlinux.org/title/Gaming) suggests the launch option `chrt -o -T 500000 %command%` for a 0.5 ms slice that child threads inherit. Leaving out the priority argument needs util-linux 2.42 or later.

**G-32 [high for the report, open upstream].** [drm/amd #6293](https://gitlab.freedesktop.org/drm/amd/-/work_items/6293) measures bursty GPU work on an 8060S. The reporter traced lower clocks to the register `RLC_PG_DELAY_3`, which Linux 7.3.10 and 7.4 [set](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L5830) to [`0x1388`](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L58) and Windows to `0xffffffff`. With 1.5 ms of work and a 1.5 ms gap, the Linux value averaged 2,416 MHz and 1.94 ms per burst. The Windows value, set on the same Linux system, averaged 2,725 MHz and 1.46 ms. The runs used DPM `auto`, so the effect under this profile's `high` is unknown.

**G-33 [high for the conflict, low for this APU].** Sources disagree about capping C-states (T3-1). [Lenovo's Zen 5 server guide](https://lenovopress.lenovo.com/lp2210-tuning-uefi-settings-5th-gen-amd-epyc-processor-servers) recommends leaving them on except for low-jitter work. [SkatterBencher](https://skatterbencher.com/2022/10/26/update-on-ryzen-7000-c-state-boost-limit/) measured lower clocks on a Ryzen 9 7950X with them off until about eight cores were busy, on two 2022 versions of AMD's AGESA firmware. The larger loss came from a boost limiter that the author later found absent on one newer AGESA but [active again on Threadripper 7000](https://skatterbencher.com/2023/11/21/9-new-things-about-overclocking-ryzen-threadripper-7000/). [GameGPU](https://en.gamegpu.com/news/zhelezo/otklyuchenie-global-c-state-control-na-amd-ryzen-7000-i-9000-povyshaet-pokazatel-1-low-fps-na-5-10) reports 5–10% better 1% lows on desktop Ryzen without naming its benchmarks, and a 50–150 MHz lower single-thread boost on some models. All three describe the BIOS switch, not this kernel limit, and none covers this APU.

### 3c. Session, launch checks and open driver bugs

Use the game's own launch-options field for title-specific tests. Record the original value and restore it after each comparison.

- **Wayland and input.** The [tagged SLR launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2032-L2033) maps `PROTON_ENABLE_WAYLAND` and `PROTON_USE_WAYLAND` to `wayland`. With `WAYLAND_DISPLAY`, [the input branch](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2296-L2321) defaults `PROTON_NO_STEAMINPUT` to 1 and deletes `SDL_GAMECONTROLLER_IGNORE_DEVICES` when that switch is nonzero. An explicit 0 avoids that deletion there. `PROTON_PREFER_SDL=1` and its alias `PROTON_USE_SDL=1` [always delete `SDL_GAMECONTROLLER_IGNORE_DEVICES`](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2327-L2331). Once it is deleted, SDL games see the three Keychron joystick interfaces again.
- **Proton diagnostics.** `PROTON_LOG=1` alone can leave the profile's four logging suppressions in place. The [SLR code](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L1974-L1989) supplies defaults for unset values. For a separate diagnostic run consult the [installer's title-specific settings](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L203-L207) for `WINEDEBUG`, `DXVK_LOG_LEVEL`, `VKD3D_DEBUG` and `VKD3D_SHADER_DEBUG`.
- **OpenGL and Gamescope.** [MangoHud's launch guidance](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/README.md#L270-L296) uses `mangohud %command%` for OpenGL in Steam. The plain `MANGOHUD=1` switch enables the Vulkan layer. For Gamescope the supported route is `gamescope --mangoapp`, whose separate MangoApp process draws the HUD. The profile's `MANGOHUD=1` still reaches the game there, so a Vulkan, DXVK or vkd3d-proton title [draws a second HUD of its own](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/vulkan.cpp#L1737-L1751). Start such a title with `MANGOHUD=0 gamescope --mangoapp -- %command%`, which switches off only the HUD inside the game.
- **CachyOS wrapper.** [`game-performance`](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/bin/game-performance) [sets the `performance` governor](https://wiki.cachyos.org/configuration/gaming/) while a game runs, through `powerprofilesctl` or else `tlpctl`. With neither executable it exits 1 before starting the game. With no listed performance profile it starts the game directly. That is the case here, because `power-profiles-daemon` is masked ([installer README](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L257)).
- **FSR 4.** The profile sets none of the five FSR 4 names in T5. The [SLR launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2612-L2618) installs the FSR 4 file for every title, but this Proton build [leaves the upgrade off on integrated GPUs](https://github.com/CachyOS/wine-cachyos/blob/deb9b85fce70bf6198128499891cea28a2641978/dlls/win32u/d3dkmt.c#L836-L839). [`PROTON_FSR4_UPGRADE=1`](https://github.com/loathingKernel/umu-protonfixes/blob/f346a31a540d1708bf26ee8f5c44519acfb03a29/upscalers.py#L798-L802) in a title's launch options turns it on. Proton then [reports a gfx11 card](https://github.com/CachyOS/wine-cachyos/blob/deb9b85fce70bf6198128499891cea28a2641978/dlls/win32u/d3dkmt.c#L867-L871), so FSR 4.1.1 runs its `int8` model. AMD [uses the same full model on the 8060S](https://gpuopen.com/amd-fsr-upscaling/) and gives about 3.0 ms per frame at 2560 × 1440. A version number instead of 1 is only a request, because the [helper](https://github.com/loathingKernel/umu-protonfixes/blob/f346a31a540d1708bf26ee8f5c44519acfb03a29/upscalers.py#L55-L66) matches it against a [manifest](https://loathingkernel.github.io/proton-upscalers/manifest.json) and otherwise takes the last entry, 4.1.1 on 2026-12-22. The [installer README's example](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L255), 4.0.0, fails here by default. Proton [refuses that file](https://github.com/CachyOS/wine-cachyos/blob/deb9b85fce70bf6198128499891cea28a2641978/dlls/amdxc64/main.c#L257-L262) without native FP8, which RADV offers [only from GFX11.7](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L926). `PROTON_FSR4_MODEL` [selects another model](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L114). The lighter `int8_lite`, which Proton's [patch](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/patches/wine/fsr4-model-select.patch#L32-L35) labels gfx11.5, needs FSR 4.1.2 from [your own copy of the file](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/CHANGELOG.md#L61). AMD gives no figure for it on this GPU, so compare quality and frame time per title. `PROTON_FSR4_INDICATOR=1` [requests watermarks](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2435-L2437).
- **Steam recording.** CachyOS documents `LD_PRELOAD="" %command%` for [stutter caused by Steam's Game Recorder](https://wiki.cachyos.org/configuration/gaming/). It also stops the Steam overlay. Turning recording off tests the same cause without that side effect.
- **Mesa 26.3 regressions.** [#17243](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17243) has War Thunder's minimum falling from 126–164 to under 50 fps between 26.2.7 and 26.3.2 on an RDNA 2 card. No gfx1151 report was found. If a title slowed after that update, rule this out before tuning.
- **Open RADV hangs on gfx1151.** Three reports do not depend on the second pipe (A5). [#16943](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16943) needs a partial clear of a compressed color target. [#17321](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17321) hangs 3DMark Time Spy in 16 of 16 runs on 6.18, 7.3.9 and 7.4-rc7. [#17036](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17036) hangs a CARLA build on Unreal Engine 5.8 within 20 windowed frames, on Mesa 26.0.8 and kernel 7.0. No RADV switch tried there helped. `RADV_DEBUG=nodcc` cleared the first reproducer. `RADV_DEBUG=syncshaders` cleared the second at roughly half the score. Use either only for a title that hangs, after classifying the failure with §7d.

**Optional checks during an active game and audio session.** The file search lists only nonempty CSV captures at the top level of your home directory that changed in the last ten minutes. The reads serve G-9, G-11, G-13, G-15, G-16 and G-25.

```fish
type --all gamescope mangoapp mangohud powerprofilesctl tlpctl
lscpu --extended=CPU,CORE,SOCKET,CACHE,ONLINE
if command --query pw-top
    pw-top --batch-mode --iterations=3
end
find "$HOME" -maxdepth 1 -type f -name '*.csv' -not -name '*_summary.csv' -size +0c -mmin -10 -print
for attr in /sys/kernel/mm/transparent_hugepage/enabled /sys/kernel/mm/transparent_hugepage/hugepages-*/enabled /sys/fs/cgroup/dmem.capacity
    if test -r "$attr"
        printf '%s\n' "$attr"
        cat "$attr"
    end
end
```

### 3d. Reproducible measurement method

**Suggested protocol [medium].** Refuse a numerical verdict if either side lacks a valid trace.

1. Record game build, scene, graphics settings, output and render resolution, refresh, cap, presentation mode, kernel, firmware, Mesa and Proton. Keep the 85 W setting, fan mode, placement and background workload fixed. Keep frame generation off, or identical on both sides, and say whether the capture includes generated frames.
2. Warm the title consistently. Analyze cold shader compilation separately from repeat runs. Keep the benchmark route, camera and duration fixed. Change a single variable. Alternate the order of A and B, using at least three paired runs as an initial screen. Record the run order and the temperatures.
3. Inspect the raw timeline for gaps, invalid frames, loading screens and mismatched durations. Define exclusions before testing. Keep raw files. Count valid frames and use the same aggregation method on both sides.
4. For each run report median, p99 and p99.9 frame time in milliseconds and the share of late frames, longer than 1.5 refresh intervals. At a cap equal to the refresh rate, about half of a perfect run measures slightly over one interval. Use the ordinary median and the ascending nearest ranks `ceil(0.99 × N)` and `ceil(0.999 × N)`. App-frame overruns are a proxy for pacing. Only a display-side trace establishes actual missed refreshes.
5. Define the 1% low here as 1,000 divided by the arithmetic mean in milliseconds of the slowest `ceil(0.01 × N)` valid frames. Use `ceil(0.001 × N)` for the 0.1% low. Report N, which sets both tail sample counts. At 60 fps a ten-minute capture gives roughly 36,000 frames and only 36 frames in the slowest 0.1%.
6. Compare paired differences and show their spread. Decide the smallest meaningful gain in advance. Repeat if direction varies or the effect is comparable to run-to-run noise. Mark such a result inconclusive. A repeatable measured null retires the tested combination.

**Use the raw CSV [high].** MangoHud 0.8.4's [summary writer](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L106-L116) uses [a selected rank](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/fps_metrics.h#L53-L86) for its percentage lows. These differ from the slow-tail means above. The calculator below implements steps 4 and 5. It returned the expected values on 40 synthetic captures. Set `hz` to the active refresh rate and `csv` to a reviewed raw capture.

```fish
set -l csv /path/to/raw.csv
set -l hz 60
awk -F, 'c {if ($c + 0 > 0) print $c + 0; next} {for (i = 1; i <= NF; i++) if ($i == "frametime") c = i}' "$csv" | sort --general-numeric-sort | awk -v hz="$hz" '
    function up(x) { return x == int(x) ? x : int(x) + 1 }
    function low(p,   k, i, s) { k = up(p * NR); for (i = NR - k + 1; i <= NR; i++) s += v[i]; return 1000 * k / s }
    { v[NR] = $1; if ($1 > 1500 / hz) late++ }
    END {
        if (!NR) { print "no valid frames"; exit 1 }
        median = NR % 2 ? v[(NR + 1) / 2] : (v[NR / 2] + v[NR / 2 + 1]) / 2
        printf "frames %d  median %.3f ms  p99 %.3f ms  p99.9 %.3f ms\n", NR, median, v[up(0.99 * NR)], v[up(0.999 * NR)]
        printf "1%% low %.2f fps (%d frames)  0.1%% low %.2f fps (%d frames)  late frames %.2f%%\n", low(0.01), up(0.01 * NR), low(0.001), up(0.001 * NR), 100 * late / NR
    }'
```

Record each comparison in this form.

| Candidate and run | A / B change | Valid frames and duration | Median / p99 / p99.9 ms | 1% / 0.1% lows | Late frames | Power and quality | Verdict |
|---|---|---|---|---|---|---|---|
| No capture supplied | — | — | — | — | — | — | `not_determinable` |

### 3e. Shortlist by effort and symptom

1. Settle A5, then check the Proton build (G-14), frame-time logging (G-9) and the shader-cache environment (G-12) before a benchmark.
2. Read G-28, G-29 and G-30, then establish G-1 and the active refresh mode. Repeat G-29 and G-30 after a kernel or firmware change.
3. For uneven presentation, separate G-7 from G-18. For a GPU-bound title missing deadlines, test G-15 and then G-6.
4. For online stalls, run G-8 separately from local rendering tests. For audio glitches use G-13. For input latency use G-27. For pressure-related stalls start with G-2 and G-3 observations.
5. For suspected CPU locality issues, compare the L3 switch first and verify topology only for an affinity test (G-16). Record G-23 as a capability only.
6. Try G-31 only under CPU contention.

### 3f. Protected decisions

T5 in §2 lists the protected decisions, including those that bind this section.

### 3g. Levers reviewed on 2026-12-22 and not added

| Lever | Current source | Why it stays out |
|---|---|---|
| `tsc=reliable` | [ArchWiki Gaming](https://wiki.archlinux.org/title/Gaming) | Turns off the TSC stability checks (G-30). |
| `vm.swappiness=10` with zswap | ArchWiki Gaming | Written for disk swap. The [kernel documentation](https://docs.kernel.org/admin-guide/sysctl/vm.html#swappiness) allows values beyond 100 for in-memory swap. |
| `vm.watermark_boost_factor=1` and `vm.watermark_scale_factor=500` | ArchWiki Gaming | The profile's 0 and 125 follow the zram recipe (§4e). |
| `vm.page_lock_unfairness=1` | ArchWiki Gaming, [kernel documentation](https://docs.kernel.org/admin-guide/sysctl/vm.html#page-lock-unfairness) | Documented, default 5, no result for this host. It would be a tenth sysctl in both scripts. |
| Multi-Gen LRU `5`, `nr_migrate=8`, `sched_cfs_bandwidth_slice_us=3000` | ArchWiki Gaming | Boot-time sysfs, debugfs and sysctl writes without a result for this host. |
| THP `never` | ArchWiki Gaming | Owner decision (G-11). The page itself states a performance cost. |
| SMT off | ArchWiki Gaming | BIOS change (T5). |
| `scx_lavd`, `scx_cosmos` | ArchWiki Gaming | The owner rejected sched_ext (T5). |
| Real-time kernel | [CachyOS kernel FAQ](https://wiki.cachyos.org/features/kernel/) | The FAQ says it does not improve gaming performance. |
| ADIOS I/O scheduler for NVMe | [CachyOS tweaks](https://wiki.cachyos.org/configuration/general_system_tweaks/) | The kernel includes it, but CachyOS does not call it stable enough as a default and warns of lockups in edge cases. The profile pins `none`. Revisit only with measured storage latency under mixed load. |
| BBRv3 | [CachyOS kernel features](https://wiki.cachyos.org/features/kernel/) | A separate algorithm, `bbr3`, in its own module beside the `bbr` the profile selects. It shapes TCP throughput and queueing, not frame time. |
| `bpftune-gaming` | [Tuner guide](https://github.com/KyleGospo/bpftune/blob/f562f776aac16478a2eeae1bf4871a66dd0070c3/docs/bpftune-gaming.rst), [packaged by CachyOS](https://mirror.cachyos.org/repo/x86_64/cachyos/) since September 2026 | Rewrites socket limits and NAPI budgets while a game sends steady UDP. That reverses the netdev-budget decision (T2-1), and the guide gives no measurements. |
| `gpu_sched.sched_policy=2` | [GPU scheduler, 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/scheduler/sched_main.c#L87-L94) | The new fair policy [helps short jobs beside heavy GPU clients](https://ratatoskr.run/dri-devel/2026/03/9271478/t). The kernel marks it experimental and keeps FIFO. It would be a 16th kernel option. |

<a id="upstream"></a>

## 4. Upstream evidence and decisions

[Sources](#source-register) gives the check date and the pages that could not be re-read.

### 4a. Boot manager, presets and command-line ownership

[high] **Source evidence for T4-9.** Both generators put all 15 `KERNEL_PARAMS` in `/etc/kernel/cmdline` and in `LINUX_OPTIONS`. Compare [I899–909](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L899-L909) and [V662–672](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L662-L672). The following assumes regular entries, both files current, a nonempty cmdline and no overrides. Each source script's SHA-512 matched its revision's first PKGBUILD checksum.

| Package recipe | Source SHA-512 prefix | How the regular entry gets its options | Fallback entry |
|---|---|---|---|
| [21-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/423e8a07f1138a1a00da03d842e7baf071892cae/systemd-boot-manager/sdboot-manage#L173-L212) | `4376edb889cb` | Generated boot options plus `LINUX_OPTIONS`. | The [fallback existence test](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/423e8a07f1138a1a00da03d842e7baf071892cae/systemd-boot-manager/sdboot-manage#L181-L213) omits the ESP prefix, so it looks for `/initramfs-linux-cachyos-fallback.img` at the host root. T4-1 lists what such an entry loses. |
| [22-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/d9699555fb1c294b9e6d1b943437dbc0cc1b5576/systemd-boot-manager/sdboot-manage#L298-L347) | `16b23c4c7304` | A populated cmdline is used directly. An absent or empty input takes the generation path. | None |
| [23-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/b096d39725c06dc0caf1f76d2f7ba8ab3b5bb8fc/systemd-boot-manager/sdboot-manage#L298-L349) | `8f5b22e0141b` | Appends `LINUX_OPTIONS` to a populated cmdline. | None |
| [24-1, package captured 2026-12-13](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-manage#L291-L359) | `76c0f0b67664` | Same append behavior. | None |
| [24-1, recipe of 2026-12-07](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/systemd-boot-manager/sdboot-manage#L300-L372) | `9bee37a2aa6f` | Same append behavior. [A change on 2026-12-07](https://github.com/CachyOS/CachyOS-PKGBUILDS/commit/4319674eb456b0cf2986f9533f703e295f688582) skips `linux-cachyos-eac` without changing the package version. | None |
| [25-1, matches §0c package](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L225-L316) | `b2604fba8b80` | Same append behavior. A stale, missing or empty file is handled differently (T4-9). | None |

**Four separate checks matter before relying on the next boot.**

1. **Entry survival.** With `REMOVE_EXISTING=yes`, 24-1 and [25-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L383-L387) remove every regular `*.conf` file below the entry directory, backup subdirectories included, before checking the new images. `PRESERVE_FOREIGN=yes` does not protect them ([24-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-manage#L149-L151), [unchanged in 25-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L153-L156)). The deleted files include hand-written entries, such as one for another OS or a memory test, and the `cachyos-eac.conf` entry that [`eac-setup`](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/bin/eac-setup#L616-L648) writes for [Easy Anti-Cheat titles](https://wiki.cachyos.org/configuration/easy_anti_cheat/). Neither version writes `cachyos-eac.conf` back, so run `sudo eac-setup` after each regeneration. 25-1 [skips `linux-cachyos-eac`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L93-L96), and the packaged 24-1 gives that kernel an ordinary entry without the Easy Anti-Cheat options. `eac-setup` copies the options of the running system, so [reboot first](https://wiki.cachyos.org/configuration/easy_anti_cheat/) if they changed. The Easy Anti-Cheat entry adds [six options](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/bin/eac-setup#L17), and one of them, `iommu.passthrough=0`, overrides this profile's `iommu=pt` for that boot. The packaged `linux-cachyos-eac` still has the second graphics pipe (A5).
2. **Actual option sequence.** With 23 or later both inputs reach the `options` line (T4-9). If one is stale, a conflicting value or a removed kernel option can survive. Inspect both sources and the [drop-ins](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L73-L80), which load after the main file, first from `/usr/lib/sdboot-manage.conf.d` and then from `/etc/sdboot-manage.conf.d`.
3. **Correct root and usable image.** ry-verify's entry check cannot confirm the root or reject an extra value (§9a), and its image check proves only nonempty files (T4-3). Run the screen in §7b.
4. **Complete kernel inventory.** The [regular-entry path](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-manage#L309-L370), [also in 25-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L368-L457), can skip a kernel if either image is missing or empty. Its final directory test uses `ls -A`. A subdirectory, unrelated file or another kernel's entry can satisfy it. In a test run a leftover subfolder let 25-1 report success with no entry at all (§10c). If a preset holds the manager's UKI override markers, this path strips the marked block and invokes the mkinitcpio install helper when images are missing, even when ry-install did not request a direct image rebuild.

[high] The installer rebuilds images with `mkinitcpio -P` (I3332, I3761), which [processes every preset](https://man.archlinux.org/man/mkinitcpio.8.en) in `/etc/mkinitcpio.d`. The [42.2-1 package](https://geo.mirror.pkgbuild.com/core/os/x86_64/mkinitcpio-42.2-1-any.pkg.tar.zst) ships only `default` in `usr/share/mkinitcpio/hook.preset`. Its `etc/mkinitcpio.conf` uses the pair's 11 hooks in the same order, with an empty `MODULES` array where the pair adds `amdgpu`.

§7a reads the packages, the root and the mounts. §7b prints the manager's SHA-512 for the prefix column above, the presets and every entry.

### 4b. CachyOS kernel defaults and EPP by release

[high] The [CachyOS configuration for 7.4.0-1](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/config) sets `X86_AMD_PSTATE_DEFAULT_MODE=3` ([active](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/Kconfig.x86#L55-L67)), `PCIEASPM_DEFAULT=y`, `IOMMU_DEFAULT_DMA_LAZY=y`, `TRANSPARENT_HUGEPAGE_ALWAYS=y`, `ZSWAP_DEFAULT_ON=y`, `CGROUP_DMEM=y`, `DRM_ACCEL_AMDXDNA=m` and `NTSYNC=m`. Both lockup detectors are compiled in. The built 7.4.0-1 package (§0c) and the recipes of 7.3.9-1, 7.3.10-1 and LTS have the same values.

| Source | Driver behavior | Consequence for this profile |
|---|---|---|
| [v7.2](https://github.com/torvalds/linux/blob/v7.2/drivers/cpufreq/amd-pstate.c#L1398-L1432) | A separate dynamic EPP switch can block manual writes. The driver [registers `amd_dynamic_epp`](https://github.com/torvalds/linux/blob/v7.2/drivers/cpufreq/amd-pstate.c#L2357), which [7.1](https://github.com/torvalds/linux/blob/v7.1/drivers/cpufreq/amd-pstate.c#L2358) introduced. 6.18 LTS [has the same switch](https://github.com/gregkh/linux/blob/v6.18.70/drivers/cpufreq/amd-pstate.c#L1341-L1352) since 6.18.52, without that boot option and off by default. | The old T0-6 reading applies to that interface alone. |
| [v7.3.10 EPP writer](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c#L1398-L1496) | The driver accepts a per-policy `dynamic` preference, subject to policy and platform support. The literal `custom` is refused. The performance policy refuses dynamic and positive EPP values. | Both scripts deliberately allow fewer names (T5). |
| [v7.3.10 limits](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c#L680-L711) | The performance policy uses a BIOS minimum if supplied, otherwise nominal performance, bounded by the maximum. Other policies derive the minimum from the policy frequency limit. | The shipped `powersave` governor is one of these, so its minimum and the EPP preference are separate controls. |
| [v7.4](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.c#L1470-L1522) | The performance policy refuses positive EPP values, except the number that `performance` stands for on the CPU in use. [Tables](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.h#L173-L205) still list seven names. | [Per-SoC values](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.c#L169-L197) cover five Zen 6 client models only. On this CPU `performance` still programs 0. |

**Linux 7.3 removed `amd_dynamic_epp=`.** Its [driver](https://github.com/torvalds/linux/blob/v7.3/drivers/cpufreq/amd-pstate.c#L2364-L2365) registers only `amd_pstate` and `amd_prefcore`, but the [v7.3 parameter list](https://github.com/torvalds/linux/blob/v7.3/Documentation/admin-guide/kernel-parameters.txt#L504) still named the option. The [v7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt) and [v7.4](https://github.com/torvalds/linux/blob/v7.4/Documentation/admin-guide/kernel-parameters.txt) lists omit it.

This command prints the build options from the first paragraph of §4b for the running kernel. §7c reads the live CPU policies.

```fish
if test -r /proc/config.gz
    zgrep -E '^CONFIG_(X86_AMD_PSTATE_DEFAULT_MODE|PCIEASPM_DEFAULT|IOMMU_DEFAULT_[A-Z_]+|TRANSPARENT_HUGEPAGE_ALWAYS|ZSWAP_DEFAULT_ON|CGROUP_DMEM|DRM_ACCEL_AMDXDNA|NTSYNC|SOFTLOCKUP_DETECTOR|HARDLOCKUP_DETECTOR)=' /proc/config.gz
end
```

### 4c. Parameter meaning and readback

[high] Modes are **source declarations** in Linux 7.3.10.

| Kernel option | Type and mode | How to interpret it |
|---|---|---|
| [`processor.max_cstate`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/acpi/processor_idle.c#L43) | uint, 0400 | Requires privileged readback. |
| [`pcie_aspm.policy`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/pci/pcie/aspm.c#L1682-L1683) | callback, 0644 | The selected value is bracketed. |
| [`mt7925e.disable_aspm`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/net/wireless/mediatek/mt76/mt7925/pci.c#L33) | bool, 0644 | [Probe](https://github.com/gregkh/linux/blob/v7.3.10/drivers/net/wireless/mediatek/mt76/mt7925/pci.c#L598-L600) requests ASPM disable for the explicit flag or MT7927 hardware. The latter is not a reason to remove the MT7925 setting. |
| [`nvme_core.default_ps_max_latency_us`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/nvme/host/core.c#L77) | ulong, 0644 | The default latency budget does not measure current power state on either drive. |
| [`usbcore.autosuspend`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/usb/core/usb.c#L69) | int, 0644 | A default delay does not establish every device's runtime PM state. |
| [`btusb.enable_autosuspend`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/bluetooth/btusb_main.c#L4858) | bool, 0644 | `N` only stops the driver from [enabling autosuspend at probe](https://github.com/gregkh/linux/blob/v7.3.10/drivers/bluetooth/btusb_main.c#L4551-L4552). |
| [`ipv6.disable`](https://github.com/gregkh/linux/blob/v7.3.10/net/ipv6/af_inet6.c#L82) | int, 0444 | The module option and interface-specific sysctls have different scope. |
| [`zswap.enabled`](https://github.com/gregkh/linux/blob/v7.3.10/mm/zswap.c#L97) | callback, 0644 | The disabled state can also come from the vendor zram rule (§8c). |

- [`nowatchdog`](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L4712-L4713) disables the soft and hard lockup detectors. [`kernel.nmi_watchdog`](https://docs.kernel.org/admin-guide/sysctl/kernel.html#nmi-watchdog) controls the hard detector on x86.
- [`clearcpuid`](https://github.com/gregkh/linux/blob/v7.3.10/arch/x86/kernel/cpu/common.c#L1772-L1782) remains test-only and can taint the kernel, so the profile leaves it out (T3-2).

### 4d. GPU scheduler firmware

**A4 [high] · The scheduler image has a readable revision.** Since the March release (tag 20260309), GC 11.5.1 images changed on [2026-05-07](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/62dfb617c8f699b27fd6705f28718ffbc4f99a94), [2026-08-10](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/385ed4e463c28bc6b2a9faf24f438854db2ae576), [2026-09-11](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/617fe7d035e7cbf7055804864a9d269a480becb5) and [2026-10-16](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/7a4a30b05a998a54e98a6019b9741c7f7c0b8521). The Git blob for `amdgpu/gc_11_5_1_mes_2.bin` is `333d7d54e4814248d887c1365296dce4ddeb087b` at that last commit, at [20261019](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/blob/20261019/amdgpu/gc_11_5_1_mes_2.bin) and at [20261124](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/blob/20261124/amdgpu/gc_11_5_1_mes_2.bin), the newest tag.

The common header's `ucode_version` field is zero. Linux 7.3.10 instead reads the [little-endian word](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c#L775-L818) at byte **352** of the decompressed image ([256-byte header](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.h#L440-L471) plus 24 four-byte words) and applies the [12-bit mask](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.h#L40). The images in release tags 20260309, 20260519, 20260810, 20260916, 20261019 and 20261124 gave `0x86`, `0x88`, `0x91`, `0x92`, `0x96` and `0x96`, in that order. Tag 20260910 still gave `0x91`. The driver can use an alternate image and [checks for differences](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c#L852-L861) against the [hardware register](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c#L1238-L1262). [ROCm #6165](https://github.com/ROCm/legacy-rocm-build/issues/6165) (§0d) concerns a compute workload and sets no safe minimum MES revision for games.

### 4e. Memory, vendor packages and network policy

- **Swappiness [high].** The tagged [vendor sysctl file](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/sysctl.d/70-cachyos-settings.conf) sets 100 and the [zram rule](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/udev/rules.d/30-zram.rules#L13-L14) requests 150. The [unreleased head](https://github.com/CachyOS/CachyOS-Settings/blob/323f895aa3896bc9f073865df855e6cf05affe37/usr/lib/sysctl.d/70-cachyos-settings.conf#L47) of that repository changes only `kernel.sysrq`, to 176. §8c lists all 12 tagged sysctls and the [generator](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/systemd/zram-generator.conf) settings. The pair's `95-ry-overrides.conf` [sorts after the vendor's `70-` file](https://man.archlinux.org/man/sysctl.d.5.en) and sets no swappiness. The [ArchWiki recipe](https://wiki.archlinux.org/title/Zram) suggests 180, watermark boost 0, scale 125 and page cluster 0.
- **Map count [high].** [Linux 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/mm/mmap.c#L1498-L1504) uses an integer handler with lower bound zero and no upper bound of its own. `2147483642` is five below the signed 32-bit maximum.
- **Gaming dependencies [high].** [`cachyos-gaming-meta` 1:1.0.0-9](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/e1a3f78a07cbd9f028956da03aaa1c7d7b88d031/cachyos-gaming-meta/PKGBUILD) requires 23 packages, among them Proton SLR, umu-launcher, protontricks, Wine and winetricks. Its [`99-splitlock.conf`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/e1a3f78a07cbd9f028956da03aaa1c7d7b88d031/cachyos-gaming-meta/99-splitlock.conf) sets `kernel.split_lock_mitigate=0`. [Trap mitigation](https://github.com/gregkh/linux/blob/v7.3.10/arch/x86/kernel/cpu/bus_lock.c#L248-L276) and `split_lock_detect=off` are different controls. CachyOS kernels already [turn the split-lock delay off by default](https://github.com/CachyOS/linux/blob/cachyos-7.3.10-1/arch/x86/kernel/cpu/bus_lock.c#L50-L54).
- **Network budget [high].** [Red Hat](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/tuning-the-network-performance_monitoring-and-managing-system-status-and-performance) illustrates 600 packets and 4,000 µs after examining processing pressure. [ESnet](https://fasterdata.es.net/host-tuning/linux/100g-tuning/other-tuning/) lists the same values with a much larger backlog for some WAN hosts, warns that such changes can cut throughput considerably and recommends the defaults. The two budget keys stay absent (T2-1).
- **Ethernet [high].** Compare the [v6.15](https://github.com/torvalds/linux/blob/v6.15/drivers/net/ethernet/realtek/r8169_main.c) and [v6.16 PCI tables](https://github.com/torvalds/linux/blob/v6.16/drivers/net/ethernet/realtek/r8169_main.c#L226-L231). The latter includes RTL8127, as does [v7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/net/ethernet/realtek/r8169_main.c#L247).
- **Firewall [high].** [Gentoo's two workstation examples](https://wiki.gentoo.org/wiki/Nftables/Examples) drop invalid packets before accepting loopback, and two of their three input chains accept established traffic first. [ArchWiki's examples](https://wiki.archlinux.org/title/Nftables) accept loopback before dropping invalid packets. The nftables wiki's [quick reference](https://wiki.nftables.org/wiki-nftables/index.php/Quick_reference-nftables_in_10_minutes) and [workstation example](https://wiki.nftables.org/wiki-nftables/index.php/Simple_ruleset_for_a_workstation), unread this time, differed from each other when read for the 7.310.0 r2 edition. No universal order follows.
- **DNS [high].** [systemd-resolved](https://man.archlinux.org/man/systemd-resolved.8.en) selects the best matching routing domain. Equal matches may fan out. Unmatched queries can use both default-route links and global servers. A route-only root domain catches less-specific traffic but cannot override a more-specific match. Upstream DNS selection stays outside this profile (T5).
- **Congestion control [high].** Upstream's `bbr`, version 1, [can use `fq`, and otherwise paces with one timer per socket](https://github.com/gregkh/linux/blob/v7.3.10/net/ipv4/tcp_bbr.c#L56-L58), which may cost more.

§7e reads the memory, network and DNS values on the machine, and §7f the firewall rules.

### 4f. Graphics stack, game runtime and desktop

| Decision | Checked implementation and boundary |
|---|---|
| Check actual Vulkan capability | RADV [offers `VK_EXT_descriptor_heap`](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L851) unless `RADV_DEBUG=noheap` is set. Compare the extensions that the selected Vulkan driver advertises. |
| Leave Proton choices per title | The [documented ntsync opt-out](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/README.md#L328) `PROTON_NO_NTSYNC` and [vendor module-load request](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/modules-load.d/ntsync.conf) cannot establish actual use by one prefix. |
| Keep `GSK_RENDERER=gl` and `POWERDEVIL_NO_DDCUTIL=1` | [GTK's documented renderer set](https://docs.gtk.org/gtk4/running.html#gsk_renderer) includes `gl`. [4.17.4](https://github.com/GNOME/gtk/blob/4.24.2/NEWS#L3281-L3312) removed the old renderer and [4.19.1](https://github.com/GNOME/gtk/blob/4.24.2/NEWS#L2650-L2680) accepted `gl` for the current one. [KDE](https://github.com/KDE/powerdevil/blob/v6.8.4/daemon/controllers/ddcutildetector.cpp#L86) checks a positive integer. |

### 4g. Source ratings of the managed settings

Rated on 2026-12-22 against Linux 7.3.10 and 7.4, the packages in §0d and the vendor guides. **Current** means the setting still exists and does what the profile assumes. **Disputed** means credible sources disagree about the benefit. **Contradicted** means a source shows it failing its purpose in a named case. **Superseded** means nothing reads it any more. A rating is not a measured gain. The package, mask and service lists in §8c have no rating.

| Setting | Rating | Source | Limit or conflict |
|---|---|---|---|
| `amd_pstate=active` | Current | [Parameter list](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L476-L497) | Same as the CachyOS default (§4b). |
| Governor `powersave`, EPP `performance` | Current | [amd-pstate](https://docs.kernel.org/admin-guide/pm/amd-pstate.html), [CachyOS guide](https://wiki.cachyos.org/configuration/general_system_tweaks/), [frame times on another AMD APU](https://ratatoskr.run/lkml/2026/07/17328179) (T5) | CachyOS's `game-performance` wrapper has no effect here (§3c). |
| GPU level `high` | Current | [AMDGPU](https://docs.kernel.org/gpu/amdgpu/thermal.html) | One [compute report](https://github.com/ROCm/TheRock/issues/10703), seen only through a search index, has page faults above about 2.1 GHz [low]. |
| `processor.max_cstate=1` | Disputed | [cpuidle](https://docs.kernel.org/admin-guide/pm/cpuidle.html) | Wake latency against peak boost (G-33). |
| `pcie_aspm.policy=performance`, `mt7925e.disable_aspm=1` | Current | T3-4, §4c | If Linux does not control ASPM, `mt7925e.disable_aspm=1` still clears the link bits, in 7.3.10 through the [driver itself](https://github.com/gregkh/linux/blob/v7.3.10/drivers/net/wireless/mediatek/mt76/pci.c#L40-L51) and in 7.4 through the [PCI core](https://github.com/torvalds/linux/blob/v7.4/drivers/pci/pcie/aspm.c#L1506-L1529). |
| `nvme_core.default_ps_max_latency_us=0`, `usbcore.autosuspend=-1`, `btusb.enable_autosuspend=n` | Current | §4c | Wake-latency choices with no frame-time evidence. |
| `iommu=pt` | Current | [Parameter list](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L2616-L2622) | Trades DMA isolation (§6a). |
| `BLACKLIST_AMDXDNA=false` | Current | [NPU driver](https://github.com/gregkh/linux/blob/v7.3.10/drivers/accel/amdxdna/amdxdna_pci_drv.c#L53-L69) | The modprobe file holds comments only, so the driver stays eligible to load. A loaded driver proves no NPU workload (§6a). |
| `ipv6.disable=1`, `zswap.enabled=0` | Current | §4c | The vendor zram rule also turns zswap off (§8c). |
| `nowatchdog`, `kernel.nmi_watchdog=0` | Current | §4c | The sysctl repeats the vendor value (§8c). |
| `split_lock_detect=off` | Current | [Parameter list](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L7260-L7297) | Matters only where the CPU supports detection (§6b). CachyOS already skips the penalty (§4e). |
| `fsck.mode=force`, `fsck.repair=yes`, `quiet` | Current | T3-3, [parameter list](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L5578) | Boot time and messages. |
| `net.core.default_qdisc=fq`, `net.ipv4.tcp_congestion_control=bbr` | Current | [tcp_bbr.c](https://github.com/gregkh/linux/blob/v7.3.10/net/ipv4/tcp_bbr.c#L56-L58) | Selects upstream BBR, not CachyOS's separate BBRv3 module (§3g). |
| `net.ipv4.tcp_notsent_lowat=16384`, `net.ipv4.tcp_slow_start_after_idle=0` | Current | [ip-sysctl, lowat](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/networking/ip-sysctl.rst#L1245-L1256) and [idle](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/networking/ip-sysctl.rst#L932-L943) | Affect only data this host sends. |
| `vm.compaction_proactiveness=0` | Current | [vm.rst](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/sysctl/vm.rst#L119-L131) | The same page warns that compaction can cause latency spikes. |
| `vm.max_map_count=2147483642` | Current | [vm.rst](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/sysctl/vm.rst#L461-L473) | It only raises a limit, so a game that stays under Arch's default gains nothing. [ArchWiki](https://wiki.archlinux.org/title/Gaming) calls that default of 1,048,576 likely sufficient and warns that high values, that default included, can break old core-dump readers. |
| `vm.watermark_boost_factor=0`, `vm.watermark_scale_factor=125` | Disputed | [vm.rst](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/sysctl/vm.rst#L1155-L1190), [zram recipe](https://wiki.archlinux.org/title/Zram) | ArchWiki Gaming suggests 1 and 500 (§3g). |
| `RADV_PERFTEST=nggc,nircache` | Disputed for `nggc`, current for `nircache` | G-6 | Upstream has not settled GFX11 culling. |
| `MESA_SHADER_CACHE_MAX_SIZE=16G` | Contradicted for Proton's per-game cache | G-12 | The single-file backend ignores the limit. |
| `PROTON_LOCAL_SHADER_CACHE=1` | Current | G-12 | — |
| `MANGOHUD=1` and 21 HUD directives | Current | [0.8.4 parameters](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay_params.h#L40-L191), [launch guidance](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/README.md#L270-L296) | Every name also exists in 0.8.5-rc1. |
| `MANGOHUD_DLSYM=1` | Superseded | G-10 | Harmless. |
| `DXVK_LOG_LEVEL`, `VKD3D_DEBUG`, `VKD3D_SHADER_DEBUG`, `WINEDEBUG` | Current | [DXVK](https://github.com/doitsujin/dxvk/blob/v3.2.1/README.md#L87), [vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton/blob/v3.2/README.md#L217-L220), [Proton for `WINEDEBUG`](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L1985-L1989) | Hide diagnostics (§3c). |
| `GSK_RENDERER`, `POWERDEVIL_NO_DDCUTIL`, `SDL_GAMECONTROLLER_IGNORE_DEVICES` | Current | §4f, [SDL 3.4](https://github.com/libsdl-org/SDL/blob/release-3.4.0/include/SDL3/SDL_hints.h#L960) | Desktop and input behavior only. |
| udev rules, mkinitcpio, sdboot-manage | Current, two keys Superseded | §§4a, 8c | NVMe `none` repeats the vendor rule and the hooks match Arch's default. Since November 2026 CachyOS's own installer [leaves `kms` out](https://cachyos.org/blog/2611-november-release), and `cachyos-drm-awaiter` waits for the GPU driver instead. Manager 25-1 ignores `DEFAULT_ENTRY` and `LINUX_FALLBACK_OPTIONS` (T4-1, T4-3). |
| NetworkManager, resolved, logind, loader | Current | [NetworkManager](https://www.networkmanager.dev/docs/api/latest/NetworkManager.conf.html), [resolved](https://man.archlinux.org/man/resolved.conf.5.en), [logind](https://man.archlinux.org/man/logind.conf.5.en), [loader](https://man.archlinux.org/man/loader.conf.5.en) | `wpa_supplicant` is already the default backend. |
| BlueZ and WirePlumber | Current | BlueZ 5.88 [reconnect policy](https://github.com/bluez/bluez/blob/5.88/src/main.conf#L404-L417) and [fast connection](https://github.com/bluez/bluez/blob/5.88/src/main.conf#L65-L70), [WirePlumber](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/bluetooth.html) | `AutoEnable=true` is already the default. `ReconnectAttempts=3` is below BlueZ's 7. |
| Regulatory domain `US`, dispatcher log level | Current | [Vendor script](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/iw-set-regdomain#L40-L48), [Linux wireless](https://wireless.docs.kernel.org/en/latest/en/developers/regulatory.html), [systemd.exec](https://man.archlinux.org/man/systemd.exec.5.en) | The domain must match the real country (§8c). The log level is housekeeping. |
| nftables | Current | §4e | Rule order is a choice, not a speed setting. |
| fstab `noatime,lazytime,commit=10` | Current | [ext4](https://docs.kernel.org/admin-guide/ext4.html), [mount](https://man.archlinux.org/man/mount.8.en) | Raises what a power cut can lose (§6c). |

<a id="corrections"></a>

## 5. Corrections and limits

### 5a. Corrections to earlier statements

[high] These statements in 7.310.0 r2 were wrong or incomplete. The [changelog](CHANGELOG.md) lists those of the first 7.311.0 edition, §1b what changed in the scripts and §11c the changed guidance. Older ones are in [§5 of the 7.310.0 r2 edition](https://github.com/ryanmusante/cachyos-tuning-audit/blob/6360cb000e7518cd27c9184d2d5533a8bbfcbec9/cachyos-tuning-audit.md#corrections).

| 7.310.0 r2 said | Correct now | Evidence |
|---|---|---|
| The ESP must be mounted at `/boot` | A `/boot` symlink to the ESP's mount point also passes, in 7.310.0 too. | T4-3, §7a |
| `--check` misses package changes, live DPM and user environment drift | It also misses fstab and the mounted ext4 options. | §9c |
| `journalctl --kernel` reads the kernel log | No such option exists, so both log checks showed an `unrecognized option` error and no log lines. They now use `--dmesg`. The verifier's own scan already used `-k`. Repeat any reading taken with the 7.310.0 r2 commands. | §§7b, 7d |
| Frames longer than one refresh interval are over budget | The limit is now 1.5 intervals. | §3d |

### 5b. Firmware cross-check

[high] At firmware tag [20261124](https://gitlab.com/kernel-firmware/linux-firmware/-/tree/20261124/amdgpu), the scheduler and KIQ images for GC 11.5.1 carry these values. §4d shows how the version is read.

| Uncompressed image | Bytes | SHA-256 | Version field |
|---|---:|---|---:|
| `gc_11_5_1_mes_2.bin`, scheduler | 267,232 | `588c11015b4bfdd81ff814c96d059552d204942f1beb772aeb5d46d006e35945` | `0x96` |
| `gc_11_5_1_mes1.bin`, KIQ | 238,720 | `02edbd9fe20ff73977046c5159a92187447dd5e9cb11b0a7be6343e2df40db20` | `0x75` |

Both images in the CachyOS packages `1:20261019-1` and `1:20261124-1` ([§0c](#provenance)) match these hashes. Skip a pipeline result if either exit status is nonzero.

```fish
for name in gc_11_5_1_mes_2.bin gc_11_5_1_mes1.bin
    set -l image "/usr/lib/firmware/amdgpu/$name.zst"
    echo "$name"
    if test -f "$image"; and test -r "$image"
        zstd --decompress --stdout -- "$image" | sha256sum
        echo $pipestatus
    else
        echo 'Compressed image unavailable'
    end
end
```

A [live reading](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.c#L800-L801) (§7d) that differs from this table can justify inspecting an old initramfs or another firmware source. **A4 stays open.**

### 5c. What remains uncertain

- **A2–A6** · The selected Proton tool, matching post-login results, live firmware, running kernel and past reset reasons are unavailable.
- **G-17 and G-23** · The supported feature-mask choice and this CPU's exposed CPPC floor controls cannot be settled from a generic capability list.
- **G-29 and G-33** · Whether firmware exposes the AMD power slider, and what the C-state cap costs this APU's boost, need host readings.
- **T2-5, T4-1 and T4-10** · The live swappiness, the boot entries on disk and the storage under the root need host readings.
- **T4-4 and T4-11** · The firewall handoff was only read in the source, the restore only run on fixtures (§10c). No test of either on this host is recorded.
- **Gaming** · No effect size can be given without frame traces (§3).

<a id="exposure"></a>

## 6. Security, integrity and recovery

**Exposure order for the reported home desktop.** This assessment assumes a trusted home LAN, third-party software including games, and no deliberate inbound application service.

### 6a. Network access and device isolation

1. **Firewall ownership and handoff · T4-4.** The managed nftables file sets input and forward to drop and output to accept. Its leading `flush ruleset` affects [every table in the same network namespace except those another process owns](https://man.archlinux.org/man/nft.8.en). Container, virtualization, VPN or custom rules can disappear during a successful load. The profile provides no inbound exception for a new SSH or Remote Play session. Every full installer run restarts the oneshot and repeats that flush (T4-4). Review enablement, all base chains and their rules before and after a change (§7f).
2. **ufw state · T4-4.** The installer can disable active ufw before masking its service. The package stays installed if present. Unmasking alone does not undo a persistent disable. During recovery, confirm that the replacement firewall filters traffic. The [uninstall notes](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#uninstall) cover restoration of the previous ufw policy.
3. **DMA isolation · T3-5, T5.** [`iommu=pt`](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L2616-L2622) requests default DMA bypass. Devices using identity domains lose the isolation that translated mappings provide. Do not infer the same domain for every NVMe, NIC or externally connected device. [Linux 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/iommu/iommu.c#L1898-L1936) requires a translated DMA domain for groups containing a PCI device marked untrusted and can reject a conflicting driver request. On Linux 7.4 an integrated GPU in an identity domain also [gets PerfOpt](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/amd/iommu.c#L2990-L3010) if the IOMMU supports it. Its accesses to system memory then bypass the IOMMU. That kernel [chooses an identity domain for the GPU of an APU](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/amd/iommu.c#L3208-L3262) even without `iommu=pt` and has no switch for PerfOpt. A [community guide](https://github.com/hogeheer499-commits/strix-halo-guide/blob/8555085a88cbab70f088761ee436c03f1d76d86f/STRIX_HALO_LOCAL_LLM_SETUP.md#L105) quotes a Phoronix test with a gain of 2 to 4% in language models on this chip. The switch it names, `amdgpu.iommu_perfopt`, was dropped in 7.4-rc2. No game measurement was found.
4. **NPU evidence boundary · T5.** The pair keeps `BLACKLIST_AMDXDNA=false` and refuses an IOMMU-off option beside it (§8g). The NPU driver loaded in the earlier host report. Linux 7.3.10 [stops the driver if the NPU has no IOMMU group](https://github.com/gregkh/linux/blob/v7.3.10/drivers/accel/amdxdna/aie2_pci.c#L494-L497). [Opening a client](https://github.com/gregkh/linux/blob/v7.3.10/drivers/accel/amdxdna/amdxdna_pci_drv.c#L77-L141) needs shared virtual addressing and a valid process address space ID (PASID), unless the `force_iova` option or a debugfs carveout is in use. Verify driver binding and device node with §7c, and an actual workload separately.
5. **DNS trust · T0-8, T5.** The owner reported plaintext DNS between host and router, with DoT to AdGuard and DNSSEC validation beyond the host. That leaves the LAN exchange and router trust boundary exposed. The pair does not touch upstream DNS (T5). In [foreign mode](https://man.archlinux.org/man/systemd-resolved.8.en) another component manages `resolv.conf`.
6. **Reachability and discovery · T2-8, T4-7.** IPv4 echo requests are explicitly allowed without an interface or subnet restriction. The profile has no explicit ICMP rate limit. The ICMPv6 set covers neighbor discovery, multicast query, error traffic and inbound ping on IPv6-enabled boots. All its types appear in [RFC 4890](https://www.rfc-editor.org/rfc/rfc4890) section 4.4.1, which lists more, such as multicast listener reports. The normal entry requests `ipv6.disable=1`. Avahi's service and socket are masked. The managed resolved drop-in disables mDNS and LLMNR. V2520 checks both live (§9b).

### 6b. Local execution, telemetry and privacy

7. **CPU mitigations · G-4.** The pair does not ship `mitigations=off`. That option would [disable optional CPU protections](https://docs.kernel.org/admin-guide/kernel-parameters.html) system-wide on a supported kernel, with implications for browsers and untrusted native and Wine workloads. [`split_lock_detect=off`](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L7260-L7297) is a separate owner choice. On hardware supporting split-lock or bus-lock detection, a problematic workload can disrupt other work without the normal detection response.
8. **Energy counter · T0-4, T2-3.** [PLATYPUS](https://platypusattack.com/) established a power side-channel risk on Intel. That research supports restricting access but does not prove the same result on this APU.
9. **Wi-Fi Direct and connectivity probes · T0-8.** The [NetworkManager](https://man.archlinux.org/man/NetworkManager.conf.5.en) device section sets `managed=0` for Wi-Fi Direct (P2P) devices. Connectivity checking is off. That avoids a periodic request to a test server but loses the captive-portal and route-quality signal. V checks one derived P2P device (V2456) and the connected adapter's power save (V2443, §9b).
10. **Bluetooth profiles · T1, T5.** Leaving out the HFP and HSP [WirePlumber roles](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/bluetooth.html) (T5) also removes the classic headset microphone path. V2737 checks connected cards (§9b).
11. **Session access · T5.** Five sleep targets are masked and eight logind key actions are set to ignore. Confirm screen-lock policy independently on an always-on desktop.

### 6c. Availability and data integrity

12. **Boot selection and recovery · T4-1, T4-3, T4-9–11.** A hand-written boot entry can disappear during regeneration. A loader menu timeout of zero can hide the choice. Drop-ins or preset configuration can change the result even when the managed file matches. The recovery copies cover neither boot entries nor images (T4-3). A failed single-file attempt can skip the rebuild and the boot checks entirely (§8g).
13. **Filesystem writes · T3-3.** The fstab edit (§8c) raises the [journal transaction age](https://docs.kernel.org/admin-guide/ext4.html) from five to ten seconds where the default applied. Delayed allocation can expose older unsynced data to sudden power loss. [Lazytime](https://man.archlinux.org/man/mount.8.en) can defer timestamp-only updates until another writeback condition or about 24 h. `fsck.repair=yes` accepts every repair prompt (T3-3).
14. **Overwrites · T1-4, T4-11.** The 14 managed files outside the boot set, all three user files among them, are replaced without a copy (§8g). An earlier `.ry.orig` defect in 7.109.0–7.135.0 shows why an implemented guard still needs a recovery test. An INFO or OK inventory cannot certify that the contents predate the first deploy.
15. **Freeze diagnostics · T3-7.** With both lockup detectors off (§4c), a missing lockup report does not clear a CPU hang or establish a GPU firmware fault. The [aggregate watchdog value](https://docs.kernel.org/admin-guide/sysctl/kernel.html) reads the logical OR of the two detector switches. Classify a freeze or reset with the log table in §7d (A5, A6) and keep the A4 firmware reading beside the evidence.

**Supplementary read-only checks [high].** Run alongside §7c. The [IOMMU group attribute](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-kernel-iommu_groups) reports a group's default domain. `identity` indicates bypass. `DMA` and `DMA-FQ` indicate translation with different invalidation behavior. The three watchdog values should read 0 when the policy is effective. Interpret any nonzero [taint mask](https://docs.kernel.org/admin-guide/tainted-kernels.html) independently.

```fish
for group_type in /sys/kernel/iommu_groups/*/type
    printf '%s ' "$group_type"
    cat -- "$group_type"
end
sysctl kernel.watchdog kernel.soft_watchdog kernel.nmi_watchdog kernel.tainted
```

<a id="host"></a>

## 7. Verify the deployed host

**Scope [high]** · Commands reviewed on 2026-12-22 against the [installer](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish) and [verifier](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish) at 7.311.0. Run individual blocks in an ordinary **fish 3.6+ desktop session** on the target. Use the post-reboot session for A3. The commands make no profile changes. Authentication can refresh the sudo cache and queries can wake hardware.

- **Evidence [high]** · Record the kernel, package versions, date, script hashes, exit codes and every warning. The expected values below describe the pin or a dated observation. A missing tool, empty glob, unreadable attribute, failed pipeline stage or unavailable service leaves its result **unverified**.
- **Interpretation [high]** · Immediately after a pipeline, `echo $pipestatus` prints the status of each stage. For ordinary [GNU grep](https://man7.org/linux/man-pages/man1/grep.1.html), 0 means a match, 1 means none and 2 means an error. [Fish](https://fishshell.com/docs/3.6/language.html#wildcards-globbing) allows zero matches in `for` and `set`.
- **Privacy** · Review output locally. Redact host names, UUIDs, network identifiers, connection names, paths and addresses before sharing. Do not publish full journals, manager environments, keyfiles or JSONL logs.

### 7a. Host, versions and root layout · T0-3, A2, T4-9, T4-10, G-25, G-28

In Steam, note the exact compatibility tool selected for the tested game (G-14), because the block lists only installed tools. From the output record either booster if [pacman](https://man.archlinux.org/man/pacman.8.en) lists it (G-25), the repository order and the two architecture tags (G-28). `x86_64_v4` from a `znver4` repository is the most specific build.

```fish
date --iso-8601=seconds
uname -r
fish --version
pacman --query | grep -Ei '^(linux-cachyos[^ ]*|linux-firmware[^ ]*|amd-ucode|cachyos-settings|systemd|systemd-boot-manager|mkinitcpio|fish|mesa|lib32-mesa|vulkan-radeon|lib32-vulkan-radeon|gamescope|mangohud|lib32-mangohud|[^ ]*proton[^ ]*|wireplumber|pipewire|dmemcg-booster|plasma-foreground-booster) '
echo $pipestatus
pacman-conf --repo-list
env LC_ALL=C pacman --query --info linux-cachyos mesa | grep -E '^(Name|Version|Architecture) '
echo $pipestatus
for steam in "$HOME/.steam/root" "$HOME/.local/share/Steam"
    if test -d "$steam"
        realpath -- "$steam"
        for dir in "$steam/compatibilitytools.d"/* "$steam/steamapps/common"/Proton*
            test -d "$dir"; and string escape -- "$dir"
        end
    end
end
findmnt --mountpoint / --output SOURCE,UUID,FSTYPE,FSROOT,OPTIONS
findmnt --types ext4 --output TARGET,OPTIONS
lsblk --output NAME,TYPE,FSTYPE,MOUNTPOINTS
findmnt --target /boot --output SOURCE,FSTYPE,TARGET,OPTIONS
sudo bootctl --print-esp-path
sudo bootctl --print-boot-path
```

**Expected [high]** · A plain ext4 root, as in T0-3. Check live ext4 options for `noatime,lazytime,commit=10`. Both [bootctl](https://man.archlinux.org/man/bootctl.1.en) paths should resolve to the same ESP at `/boot`, or at the mount point a `/boot` symlink names. [findmnt](https://man.archlinux.org/man/findmnt.8.en) with `--target` can return the parent filesystem. A result of `/` for `/boot` requires investigation. On vfat the `/boot` mount options must leave `/boot/loader` owned by `root:root` and closed to group and other writes (§9b).

**Stop before deployment** on an unexpected root or boot layout. Some single-file targets skip the root-layout check (§8g). See I662–718 for the root and I3140–3150 for the boot layout, and V494–511 and V1252–1268.

### 7b. Boot entries, active kernel options and parser diagnostics · T3, T4

**Local checks [high]** · Inspect the installed manager, drop-ins, active presets and available space. Identify which entry actually booted. Check `HOOKS`, `MODULES` and compression against §8e. Check each intended `pkgbase` against its kernel, initramfs and boot entry. If a preset holds the manager's override markers, read §4a before any regeneration. The recursive inventory shows regular files matched by the manager's deletion pattern (§4a), including backups inside the tree. In the initramfs systemd [writes its own `systemd-fsck-root.service`](https://github.com/systemd/systemd/blob/v262.3/src/shared/generator.c#L346-L352) to check the root, and the installed unit of that name [does not repeat the check](https://man.archlinux.org/man/systemd-fsck@.service.8.en). [systemd-analyze](https://man.archlinux.org/man/systemd-analyze.1.en) shows how long each fsck unit took to start.

```fish
sudo bootctl --no-pager status
sudo bootctl --no-pager list
find /usr/lib/modules -mindepth 2 -maxdepth 2 -type f -name pkgbase -exec grep -H . '{}' +
sudo find -H /boot -maxdepth 1 -type f '(' -name 'vmlinuz-*' -o -name 'initramfs-*.img' ')' -printf '%s %p\n'
sudo find / -maxdepth 1 -name 'initramfs-*-fallback.img' -print
sudo find /etc/mkinitcpio.d -maxdepth 1 -type f -name '*.preset' -exec grep -nHE '^## ATTENTION! (START|END) OF SYSTEMD-BOOT-MANAGER GENERATED OVERRIDE' '{}' +
sudo find -H /boot/loader/entries -type f -name '*.conf' -print
sudo find -H /boot/loader/entries -maxdepth 1 -type f -iname '*.conf' -exec grep -HE '^[[:space:]]*(title|linux|initrd|options)[[:space:]]' '{}' +
df --human-readable /boot
for d in /usr/lib/sdboot-manage.conf.d /etc/sdboot-manage.conf.d /etc/mkinitcpio.conf.d
    if sudo test -d "$d"
        sudo find -H "$d" -maxdepth 1 -name '*.conf' -print
    else
        printf '%s missing or inaccessible\n' "$d"
    end
end
sudo find /etc/mkinitcpio.d -maxdepth 1 -type f -name '*.preset' -exec grep -HE '^[[:space:]]*(export[[:space:]]+)?(PRESETS[+]?|[[:alnum:]_]+_(image|config))=' '{}' +
sudo find /etc -maxdepth 1 -type f -name mkinitcpio.conf -exec grep -E '^(MODULES|HOOKS|COMPRESSION|COMPRESSION_OPTIONS)=' '{}' +
for tool in (command --search sdboot-manage)
    sha512sum -- "$tool"
    grep -nE '/etc/kernel/cmdline|LINUX(_FALLBACK)?_OPTIONS' "$tool"
end
sudo journalctl --boot=0 --no-pager --unit='systemd-fsck*'
systemd-analyze --no-pager blame | grep -i fsck
echo $pipestatus
```

**Check for missing, repeated or conflicting values [high]** · ry-verify checks presence only (§§9a–b). This supplemental screen compares all 15 kernel options, `rw` and the current root UUID. It scans the running command line first and then regular top-level Linux entries on the expected ESP, including fallbacks. Like V1475, it accepts mixed-case extensions and excludes hidden files and `auto-*`. Repeated `options` lines accumulate. The screen handles [CR, LF and CRLF endings](https://github.com/systemd/systemd/blob/v262.3/src/boot/efi-string.c#L446-L475).

```fish
begin
    set -l uuid (findmnt --first-only --noheadings --output UUID --mountpoint /)
    set -l esp (sudo bootctl --print-esp-path)
    set -l boot (sudo bootctl --print-boot-path)
    set -l target (realpath -- /boot)
    set -l args amd_pstate=active btusb.enable_autosuspend=n fsck.mode=force fsck.repair=yes \
        iommu=pt ipv6.disable=1 mt7925e.disable_aspm=1 nowatchdog nvme_core.default_ps_max_latency_us=0 \
        pcie_aspm.policy=performance processor.max_cstate=1 quiet split_lock_detect=off usbcore.autosuspend=-1 zswap.enabled=0
    set -l scan '
        function key(t) { sub(/=.*/, "", t); gsub(/-/, "_", t); return t }
        BEGIN {
            RS = "[\r\n]+"
            n = split(want, a)
            for (i=1; i<=n; i++) expected[key(a[i])] = a[i]
        }
        function report(   i,k,s) {
            if (!linux_entry) return
            s = file
            gsub(/[[:cntrl:]]/, "?", s)
            print s, "fields=" total
            for (i=1; i<=n; i++) {
                k = key(a[i])
                if (!seen[k]) print "  missing", k
                if (seen[k] > 1) print "  repeated", k, seen[k]
                if (wrong[k]) print "  unexpected value or spelling", k
            }
            if (extra) print "  other fields", extra, review
            if (stop) print "  review arguments after -- separately"
        }
        FNR==1 {
            report()
            file=FILENAME
            linux_entry=(file=="/proc/cmdline")
            delete seen
            delete wrong
            total=extra=stop=0
            review=""
        }
        file!="/proc/cmdline" && $1=="linux" { linux_entry=1; next }
        file!="/proc/cmdline" && $1!="options" { next }
        {
            for (i=(file=="/proc/cmdline" ? 1 : 2); i<=NF; i++) {
                if ($i=="--") stop=1
                if (stop) break
                total++
                k=key($i)
                if (k in expected) {
                    seen[k]++
                    if ($i!=expected[k]) wrong[k]++
                } else {
                    extra++
                    if (k ~ /^(ro|amd_iommu|amd_dynamic_epp|clearcpuid|ttm\.pages_limit|tsc|8250\.nr_uarts|preempt|mitigations|transparent_hugepage)$/)
                        review=review " " k
                }
            }
        }
        END { report() }'
    if string match --quiet --regex '^[a-fA-F0-9]{8}(-[a-fA-F0-9]{4}){3}-[a-fA-F0-9]{12}$' -- "$uuid"
        set -l want (string join ' ' -- rw "root=UUID=$uuid" $args)
        awk -v want="$want" "$scan" /proc/cmdline
        if test -n "$target"; and test "$esp" = "$target"; and test "$boot" = "$target"
            sudo find -H /boot/loader/entries -maxdepth 1 -type f -iname '*.conf' -not -name '.*' -not -iname 'auto-*' -exec awk -v want="$want" "$scan" '{}' +
        else
            echo 'BLS comparison skipped. Check ESP and boot paths.'
        end
    else
        echo 'Comparison skipped. Root UUID unresolved.'
    end
end
```

**Read the results [medium]** · With manager 23 or later expect 32 fields with 15 repeats in each entry it writes (T4-9). An Easy Anti-Cheat entry has six more fields (§4a). The running line has 33, because systemd-boot [adds `initrd=`](https://github.com/systemd/systemd/blob/v262.3/src/boot/boot.c#L2658-L2683), counted under `other fields`. A second root shows as `repeated root`, a wrong one as `unexpected value or spelling root` and a missing one as `missing root`. If no entry row, skip message or error appears, the directory holds no regular Linux entry. Resolve that before any reboot (T4-3). A duplicate alone cannot establish which value the kernel used. Older fallback entries can differ deliberately. This diagnostic splits on whitespace, which suits this profile's simple options but not the quoted values that the [kernel syntax](https://docs.kernel.org/admin-guide/kernel-parameters.html) allows. Review quoting, aliases, empty or linked entries and nonstandard layouts separately. The block sets no overall pass/fail exit code.

```fish
sudo journalctl --dmesg --boot=0 --no-pager --no-hostname --output=short-monotonic | grep -Ei 'unknown (option|parameter|kernel command line)|malformed early option|invalid (option|parameter)|(invalid|too large) for parameter'
echo $pipestatus
sudo dmesg | grep -Ei 'default domain type|AMD-Vi|amdxdna'
echo $pipestatus
```

**Classifier [high]** · The first grep is for triage of parser complaints. On 6.18 LTS it also prints an `Unknown kernel command line parameters` line that names `split_lock_detect=off`. That kernel [reads the option straight from the command line](https://github.com/gregkh/linux/blob/v6.18.70/arch/x86/kernel/cpu/bus_lock.c#L121-L122), so this is no rejection. §9b gives the rules of the verifier's own scan (V2077–2131), including its privileged `dmesg` fallback. The second grep shows the default IOMMU domain type, `Passthrough` under `iommu=pt`, and the NPU driver's messages (§6a). On 7.4 the `AMD-Vi` features line in it also names [`PerfOpt`](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/amd/init.c#L2395-L2396) if the IOMMU supports that (§6a).

### 7c. CPU policies, PCIe, clocksource, module values and XDNA · T0-2, T0-6, T2-7, T3-1, G-4, G-16, G-21, G-23, G-29 to G-31, G-33

**Targets [high]** · Compare every readable CPU policy with `amd-pstate-epp`, `powersave` and EPP `performance`. Globally expect status `active`, preferred cores `enabled`, boost `1` and, where exposed, `dynamic_epp` `disabled`. For G-21 and G-23, absence of a visible control closes the test on that kernel. Expect `tsc` as the clocksource (G-30) and 0 from the slice test (G-31). On 7.2 or later the L3 balancing switch should read 1 (G-16). Record any platform-profile name, value and choices for G-29.

```fish
for policy in /sys/devices/system/cpu/cpufreq/policy*
    test -d "$policy"; or continue
    echo "$policy"
    for attr in scaling_driver scaling_governor energy_performance_preference energy_performance_available_preferences scaling_min_freq amd_pstate_floor_freq amd_pstate_floor_count
        if test -r "$policy/$attr"
            printf '  %s ' "$attr"
            cat "$policy/$attr"
        else
            printf '  %s unavailable\n' "$attr"
        end
    end
end
for f in /sys/devices/system/cpu/amd_pstate/{status,prefcore,dynamic_epp} /sys/devices/system/cpu/cpufreq/boost /sys/module/amd_pstate/parameters/epp_boost
    printf '%s ' "$f"
    if test -r "$f"
        cat "$f"
    else
        echo unavailable
    end
end
for f in /sys/devices/system/cpu/cpuidle/current_driver /sys/devices/system/cpu/cpu0/cpuidle/state*/name /sys/block/nvme*n*/queue/scheduler /sys/devices/system/cpu/vulnerabilities/*
    printf '%s ' "$f"
    cat "$f"
end
for f in /sys/class/platform-profile/platform-profile-*/{name,profile,choices} /sys/devices/system/clocksource/clocksource0/{current,available}_clocksource
    printf '%s ' "$f"
    cat "$f"
end
chrt -o -T 500000 true
printf 'slice test exit %s\n' "$status"
printf 'L3 balancing '
sudo cat /sys/kernel/debug/sched/llc_balancing/enabled
sudo lspci -Dvv | awk '/^[[:xdigit:]]+:/ {dev=$0} /LnkCtl:.*ASPM/ {print dev; print}'
echo $pipestatus
```

**Interpretation [high]** · Compare [lspci](https://man.archlinux.org/man/lspci.8.en) `LnkCtl` with T0-2. Expect `[none]` on NVMe namespaces. The C-state cap acts only when the idle driver reads `acpi_idle` (T3-1), and the state names show what it leaves exposed. Keep the vulnerability rows as the baseline for G-4.

```fish
for f in /sys/module/usbcore/parameters/autosuspend /sys/module/nvme_core/parameters/default_ps_max_latency_us \
        /sys/module/zswap/parameters/enabled /sys/module/btusb/parameters/enable_autosuspend \
        /sys/module/mt7925e/parameters/disable_aspm /sys/module/pcie_aspm/parameters/policy \
        /sys/module/ipv6/parameters/disable /sys/module/processor/parameters/max_cstate /proc/sys/kernel/watchdog
    printf '%s ' "$f"
    sudo cat -- "$f"
end
lspci -Dnnk -d 1022:17f0
for d in /sys/class/accel/accel*
    realpath -- "$d/device/driver"
end
for node in /dev/accel/accel* /dev/ntsync
    stat --format='%a %U:%G %n' -- "$node"
end
find /etc/modprobe.d -maxdepth 1 -name '60-ry-*' -print
test -f /etc/modprobe.d/60-ry-modules.conf; and grep -Ec '^[[:space:]]*blacklist[[:space:]]+' /etc/modprobe.d/60-ry-modules.conf
```

**Expected in read order [high]** · `-1`, `0`, `N/0`, `N/0`, `Y/1`, `[performance]` in the policy list, `1`, `1` and `0`. V2185–2207 reads these values. The last line counts blacklist directives and should read 0. On the reported `1022:17f0` NPU, look for `Kernel driver in use: amdxdna` and the matching acceleration device. None of these reads proves a working NPU (§6a).

### 7d. Power, sensors, GPU firmware and memory · T0-1, T0-4, A4 to A6, G-1, G-2, G-5, G-24, G-32

**Optional active probe [high]** · Skip all `turbostat` invocations if runtime module activation or a change in the probe's own cgroup is undesirable. In Linux 7.3.10 the [startup path](https://github.com/gregkh/linux/blob/v7.3.10/tools/power/x86/turbostat/turbostat.c#L11692-L11732) attempts to move the probe into the root cgroup and initializes before returning column names. Even `--list` can reach the [MSR module check](https://github.com/gregkh/linux/blob/v7.3.10/tools/power/x86/turbostat/turbostat.c#L6984-L6994).

**Idle [medium]** · Allow the desktop to settle. The 7.158.0 comparison samples are in T0-1. Inspect the supported [turbostat](https://man.archlinux.org/man/turbostat.8.en) columns first. [AMDGPU](https://docs.kernel.org/gpu/amdgpu/thermal.html) reports `power1_average` in microwatts for the SoC, **including the CPU on APUs**. Adding this to package power double-counts overlapping measurements.

```fish
sudo turbostat --list
sudo turbostat --quiet --Summary --interval 5 --num_iterations 12
```

```fish
for d in /sys/class/hwmon/hwmon*
    printf '%s ' "$d"
    cat "$d/name"
    for f in "$d"/temp*_label "$d"/power1_average
        test -r "$f"; or continue
        printf '  %s ' "$f"
        cat "$f"
    end
end
for f in /sys/class/powercap/*/energy_uj
    stat --format='%a %U:%G %n' -- "$f"
end
command --query sensors; and sensors
```

**Under load [medium]** · Use this separate ten-minute G-1 window during a repeatable scene. Keep sensor permissions unchanged.

```fish
sudo turbostat --quiet --Summary --interval 10 --num_iterations 60
```

**Firmware and GPU [high]** · For A4, pair kernel and package versions with both live [MES firmware values](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.c#L800-L801) from the same boot. If the attributes are absent, leave A4 open or use the optional [debugfs](https://docs.kernel.org/gpu/amdgpu/debugfs.html) check.

```fish
uname -r
pacman --query linux-firmware linux-firmware-amdgpu
for card in /sys/class/drm/card*
    string match --quiet --regex '/card[0-9]+$' -- "$card"; or continue
    set -l dev "$card/device"
    test -L "$dev/driver"; or continue
    string match --quiet -- '*/amdgpu' (realpath "$dev/driver"); or continue
    echo "$card" (realpath "$dev")
    for item in fw_version/mes_fw_version fw_version/mes_kiq_fw_version power_dpm_force_performance_level \
            mem_info_vram_total mem_info_vram_used mem_info_gtt_total mem_info_gtt_used pp_power_profile_mode pp_dpm_sclk
        printf '  %s ' "$item"
        if test -r "$dev/$item"
            cat "$dev/$item"
        else
            echo unavailable
        end
    end
end
for f in /sys/module/ttm/parameters/pages_limit /sys/module/amdgpu/parameters/async_gfx_ring
    printf '%s ' "$f"
    sudo cat -- "$f"
end
```

**Optional privileged checks [medium]** · Use only an already mounted debugfs. Read the [graphics ring setting](https://docs.kernel.org/gpu/amdgpu/module-parameters.html), ring file names, driver messages and device identity together for A5 and G-24. A [ring named `gfx_0.1.0`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_ring.c#L773-L789), as the file `amdgpu_ring_gfx_0.1.0` or in the journal, means pipe 1 is active. Expect it only on the kernels that A5 lists as affected. Read firmware metadata only, never binary ring contents. Compare the second value on each line, the hexadecimal [firmware version](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_kms.c#L1993-L2007), with the A4 readings.

```fish
if findmnt --mountpoint /sys/kernel/debug --types debugfs
    sudo find /sys/kernel/debug/dri -maxdepth 2 -type f -name 'amdgpu_ring_gfx_*' -print
    sudo find /sys/kernel/debug/dri -maxdepth 2 -type f -name amdgpu_firmware_info -exec grep -HE 'MES(_KIQ)? feature version' '{}' +
end
sudo journalctl --dmesg --boot=0 --no-pager | grep -Ei 'CP RS64|Trusted Memory Zone|page fault|ring (gfx_0\.|vpe )|MES failed to respond|MODE2 reset|device wedged|system reset reason'
echo $pipestatus
sudo journalctl --no-pager --output=short-iso --grep='system reset reason' _TRANSPORT=kernel
```

**After a freeze, reset or black screen [high for the log strings]** · Repeat the `--dmesg` line above with `--boot=-1` for the boot that failed. A healthy boot also prints lines here, such as the previous reset reason and one `ring … uses VM inv eng` line for each graphics and video processing (VPE) ring. The last command above lists the reset reason of every recorded boot. CachyOS [limits the journal to `SystemMaxUse=50M`](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/systemd/journald.conf.d/00-journal-size.conf), so an empty result does not rule out an older reset. Classify the failure before changing anything.

| Log | Likely family | Next step |
|---|---|---|
| [`ring gfx_0.x.0 timeout`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_job.c#L122-L151), [`MES failed to respond to msg=RESET`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c#L269-L277), [`MODE2 reset`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/soc21.c#L434-L436), on 7.3.0–7.3.10 or a 7.4 release candidate | A5, the second graphics pipe | Change the kernel (A5). Leave Mesa and the profile alone. |
| The same lines on another kernel | Not the second pipe. Reported on [6.18.4](https://gitlab.freedesktop.org/drm/amd/-/work_items/4867) and [7.1.3 with MES `0x88`](https://gitlab.freedesktop.org/drm/amd/-/work_items/5481) | Compare the live firmware with A4 first. |
| `ring gfx_0.0.0 timeout`, then `Ring gfx_0.0.0 reset succeeded` or [`device wedged, but no recovery needed`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/drm_drv.c#L599-L600) ([`but recovered through reset`](https://github.com/gregkh/linux/blob/v6.18.70/drivers/gpu/drm/drm_drv.c#L596-L597) on 6.18), without `MES failed` | An open RADV hang (§3c) | Record the title and Mesa version. Test its named workaround for that title only. |
| `ring vpe timeout` during video playback or capture | [drm/amd #6299](https://gitlab.freedesktop.org/drm/amd/-/work_items/6299), hardware video scaling under GPU load | Try that application without hardware video processing. |
| Nothing before the reset, then `system reset reason [0x08000800]` on the next boot | A6 if the screen had just blanked. Otherwise a general [data-fabric error](https://github.com/gregkh/linux/blob/v7.3.10/arch/x86/kernel/cpu/amd.c#L1353-L1398) | Follow A6 and record what preceded the reset. |
| A GPU page fault before the timeout | None of these | Keep the full kernel log and search [drm/amd](https://gitlab.freedesktop.org/drm/amd/-/work_items) before testing anything. |

For G-2, compare [VRAM and GTT byte counters](https://docs.kernel.org/gpu/amdgpu/driver-misc.html) before and during the scene. Shared memory and mapping limits make a sum of their totals unsuitable as a physical capacity figure. For G-5, `power_dpm_force_performance_level` should read `high`.

### 7e. Memory pressure and networking · T0-5, T0-8, T2-5, G-3, G-8

**Before and after the same interval [high]** · Repeat the first block around the workload. Compare counter deltas within one boot. For [`softnet_stat`](https://github.com/gregkh/linux/blob/v7.3.10/net/core/net-procfs.c#L123-L157), columns 2 and 3 are hexadecimal drops and time-squeeze counters. Compare per row with an unchanged online CPU set. Swap counters are system-wide and cumulative. `node_unreclaimable` prints one line per zone that holds memory. G-3 explains a 1. A `Marked … for killing` line names the group that systemd-oomd chose to end.

```fish
date --iso-8601=seconds
cat /sys/devices/system/cpu/online
awk '{print "row", NR, "cpu_hex", $13, "drop", $2, "time_squeeze", $3}' /proc/net/softnet_stat
grep -E '^(pswpin|pswpout) ' /proc/vmstat
grep node_unreclaimable /proc/zoneinfo
cat /proc/pressure/memory
swapon --show
zramctl
printf 'systemd-oomd '
systemctl is-active systemd-oomd.service
sudo journalctl --unit=systemd-oomd.service --boot=0 --no-pager | grep -E 'Marked .+ for killing'
echo $pipestatus
```

**Live policy [high]** · Compare the nine managed keys against file 13 in §8e. Read `vm.swappiness`, `vm.page-cluster` and the netdev budget separately. Record any [swappiness](https://docs.kernel.org/admin-guide/sysctl/vm.html) differences between the merged sysctl configuration, udev rules and live value.

```fish
sysctl kernel.nmi_watchdog net.core.default_qdisc net.ipv4.tcp_congestion_control \
    net.ipv4.tcp_notsent_lowat net.ipv4.tcp_slow_start_after_idle vm.compaction_proactiveness \
    vm.max_map_count vm.watermark_boost_factor vm.watermark_scale_factor
sysctl net.core.netdev_budget net.core.netdev_budget_usecs
systemd-analyze --no-pager cat-config sysctl.d | grep -nE 'nmi_watchdog|page-cluster|swappiness|watermark'
echo $pipestatus
for d in /usr/lib/udev/rules.d /run/udev/rules.d /etc/udev/rules.d
    test -d "$d"; and find "$d" -maxdepth 1 -type f -name '*.rules' -exec grep -H 'swappiness' '{}' +
end
sysctl vm.swappiness vm.page-cluster
```

**Network [high]** · Recheck the historic Wi-Fi default route and both Ethernet links before assigning any wireless effect. Use [nmcli](https://man.archlinux.org/man/nmcli.1.en) on connected adapters and [resolvectl](https://man.archlinux.org/man/resolvectl.1.en) for active resolver settings.

```fish
ip -brief link show
ip -4 route show default
if systemctl is-active --quiet NetworkManager.service
    env LC_ALL=C nmcli --terse --fields TYPE,STATE,DEVICE device status
    for iface in (env LC_ALL=C nmcli --terse --fields TYPE,STATE,DEVICE device status | string match --regex --groups-only '^wifi:connected:(.+)$')
        printf '%s ' "$iface"
        iw dev "$iface" get power_save
        printf 'links '
        iw dev "$iface" link | grep -cE '^[[:space:]]*Link [0-9]+ BSSID'
    end
end
sudo journalctl --dmesg --boot=0 --no-pager | grep -F 'WM Firmware Version'
echo $pipestatus
iw reg get | grep -i country
if systemctl is-active --quiet systemd-resolved.service
    resolvectl --no-pager status
end
realpath -- /etc/resolv.conf
test -f /etc/resolv.conf; and grep -E '^[[:space:]]*nameserver[[:space:]]' /etc/resolv.conf
if test -f /etc/NetworkManager/conf.d/99-cachyos-nm.conf
    grep -E '^\[|^(wifi\.backend|wifi\.powersave|autoconnect-retries-default|match-device|managed|enabled)=' /etc/NetworkManager/conf.d/99-cachyos-nm.conf
end
printf 'link timeouts '
sudo journalctl --boot=0 --unit=NetworkManager.service --no-pager | grep -ic 'link timed out'
echo $pipestatus
sudo find -H /etc/NetworkManager/system-connections -maxdepth 1 -type f -printf '%m %u:%g\n' | sort | uniq --count
echo $pipestatus
```

**Expected [high]** · Check `wpa_supplicant`, `wifi.powersave=2` with power save off on the connected adapter, an unmanaged Wi-Fi P2P device where listed, connectivity checking off, retries default 0 and the recorded US regulatory setting. The link count is 0 on an ordinary connection, 1 on a Wi-Fi 7 connection with one link and 2 or more with multi-link. Compare it and the firmware build time with G-8. `link timeouts` counts NetworkManager's `link timed out` warnings in this boot, which do not show a cause. NetworkManager keyfiles should show `600 root:root`.

### 7f. Firewall, units and recovery · T0-7, T2-8, T4

**Privileged inspection [high]** · [nft --check](https://man.archlinux.org/man/nft.8.en) validates a ruleset without applying it. Retain `--check` because the generated file contains `flush ruleset`. Inspect all live base chains, then the managed table. Keep the full ruleset private. Expect input/forward drop and output accept. Check invalid-drop, established/related accept, loopback, IPv4 ICMP and ICMPv6 in that order. A separate IPv4 echo-request accept matters even when the ICMPv6 line mentions the same type.

```fish
sudo nft list ruleset
sudo nft list table inet filter
if sudo test -f /etc/nftables.conf; and sudo test '!' -L /etc/nftables.conf
    sudo nft --check --file /etc/nftables.conf
    printf 'nft validation exit %s\n' "$status"
end
systemctl --no-pager show --property=Id,LoadState,UnitFileState,ActiveState \
    ananicy-cpp.service power-profiles-daemon.service NetworkManager-wait-online.service \
    avahi-daemon.service avahi-daemon.socket ufw.service sleep.target suspend.target \
    hibernate.target hybrid-sleep.target suspend-then-hibernate.target \
    fstrim.timer NetworkManager.service cpupower.service nftables.service bluetooth.service
systemctl --no-pager list-unit-files --state=masked,masked-runtime --no-legend --plain
systemctl --user --no-pager --failed --plain --no-legend
```

The first 11 named units should be inactive and, when installed, persistently masked. Missing inactive units are informational. The final five are enable targets. Check service-specific exceptions in §9b, especially nftables oneshot behavior and a missing Bluetooth controller. The total count of system masks may exceed 11.

```fish
if test -d "$HOME/ry-install/backups"
    find "$HOME/ry-install/backups" -maxdepth 1 -name '*.ry.*' -printf '%y %m %u:%g %s %f\n'
else
    echo 'Backup directory absent or inaccessible'
end
if test -e "$HOME/ry-install/pending-apply"
    stat --format='%F %a %s %y %n' -- "$HOME/ry-install/pending-apply"
end
sudo find -H /etc /boot -maxdepth 5 '(' -name '*.ry.orig' -o -name '*.ry.bak' -o -name '*.ry.absent' ')' -print
for d in "$HOME/.config/environment.d" "$HOME/.config/MangoHud" "$HOME/.config/wireplumber/wireplumber.conf.d"
    test -d "$d"; and find "$d" -maxdepth 1 -name '*.ry.*' -print
end
```

**Recovery [high]** · Check the four boot files and fstab individually. `.ry.bak` is the latest copy and `.ry.orig` the first one kept, which can be ry-install's own output (T4-11). §8g explains absence markers and empty copies, links and directories at these names. `pending-apply` lists applies still due in the boot that wrote it, so a file dated before the last boot means nothing is due (§8f).

**Read the write outcome [high]** · In a local installer log look for `INSTALL_FILE_WRITE_FAIL`, `POSTWRITE_VERIFY_FAIL`, `POSTWRITE_VERIFY_SKIP` and the related `POSTWRITE_RESTORE_` records. T4-3 has the stop rule and §8g the exit codes.

### 7g. Session and graphics · T1, G-6, G-7, G-9, G-10

**Desktop user only [high]** · Compare the managed files with §8e. Inspect only selected keys from [systemctl show-environment](https://man.archlinux.org/man/systemctl.1.en). A launched game may have inherited older values or per-game overrides.

```fish
begin
    set -l keys '^(DXVK_LOG_LEVEL|GSK_RENDERER|MANGOHUD|MANGOHUD_DLSYM|MESA_SHADER_CACHE_MAX_SIZE|POWERDEVIL_NO_DDCUTIL|PROTON_LOCAL_SHADER_CACHE|RADV_PERFTEST|SDL_GAMECONTROLLER_IGNORE_DEVICES|VKD3D_DEBUG|VKD3D_SHADER_DEBUG|WINEDEBUG|MESA_VK_WSI_PRESENT_MODE|[A-Z0-9_]*FSR4[A-Z0-9_]*)='
    set -l envfile "$HOME/.config/environment.d/10-environment.conf"
    set -l hud "$HOME/.config/MangoHud/MangoHud.conf"
    set -l wp "$HOME/.config/wireplumber/wireplumber.conf.d/51-ry-bluez-roles.conf"
    if test -f "$envfile"; and not test -L "$envfile"
        grep -Ec '^[A-Z][A-Z0-9_]*=' "$envfile"
        grep -E "$keys" "$envfile"
    end
    systemctl --user show-environment | grep -E "$keys"
    echo $pipestatus
    if test -f "$hud"; and not test -L "$hud"
        grep -Ec '^[a-z]' "$hud"
        grep -E '^(cpu_stats|cpu_temp|text_outline|no_small_font|alpha|output_folder|log_duration|log_interval|toggle_logging)(=|$)' "$hud"
    end
    test -f "$wp"; and not test -L "$wp"; and grep -F 'bluez5.roles' "$wp"
end
test -f /etc/udev/rules.d/99-ry-perf.rules; and grep -F 'LIBINPUT_IGNORE_DEVICE' /etc/udev/rules.d/99-ry-perf.rules
systemctl --user --no-pager is-active wireplumber.service pipewire-pulse.service pulseaudio.service
systemctl --no-pager show --property=ExecStart,DropInPaths bluetooth.service
```

- **Profile [high]** · Expect 12 assignments that match file 16 in §8e. No forced presentation mode or FSR 4 variable ships here.
- **HUD [high]** · Expect 21 active directives that match file 17 in §8e.
- **Input and audio [high]** · Check the Xbox libinput rule and four A2DP/BAP roles. With a connected card and a running audio server, read ry-verify's rows under `Bluetooth audio roles` (§9b). Avoid a bare `pactl` probe on an idle session because it can start services or create a cookie. BlueZ 5.88 accepts [startup overrides](https://github.com/bluez/bluez/blob/5.88/src/main.c#L1622-L1632) and gates BAP twice, as an [experimental profile](https://github.com/bluez/bluez/blob/5.88/src/profile.c#L838-L842) and through the kernel's [ISO socket](https://github.com/bluez/bluez/blob/5.88/profiles/audio/bap.c#L4100-L4103). Check the daemon configuration and actual card. V2745–2747 honors only exported, nonempty `PULSE_SERVER` and `PULSE_COOKIE`.
- **Driver libraries [high]** · A package check passes even if the driver cannot load. CachyOS drivers built before 2026-12-20 need `libdisplay-info.so.3`, which [version 0.4.0 replaced](https://discuss.cachyos.org/t/40481). The `ldd` line should print nothing. A hit names the affected driver file.
- **Optional graphics probe [medium]** · Initializing the Vulkan loader may load layers, wake the GPU or create cache state. Run outside idle measurements. Check for RADV on the 8060S.

```fish
ldd /usr/lib/libvulkan_radeon.so /usr/lib32/libvulkan_radeon.so | awk '/^\// {file=$0} /not found/ {print file, $0}'
if command --query vulkaninfo
    vulkaninfo --summary | grep -E 'deviceName|driverName|driverInfo'
    echo $pipestatus
else
    echo 'Vulkan device enumeration unavailable'
end
```

### 7h. Version-locked verification · A3

**Assumption [high]** · The two trusted checkouts follow the projects' Quick Start paths under `~/src`. The block stops before either script runs if a source is missing, linked or fails its SHA-256 check. It runs only `--version` on the installer. Never source or pipe either script. [fish --no-config](https://fishshell.com/docs/3.6/cmds/fish.html) skips startup files. Run this block in a normal desktop fish session so its checks of the pair's reserved names and the `regex-easyesc` flag see your usual variables. The scripts need no executable bit with this invocation.

**Side effects [high]** · `sudo --validate` may prompt. Both verifier modes normally write a JSONL log (§8g) and can create or secure the log tree. Only `--verify` prints normal results, on stderr. A comparison against an older deployment measures differences from the new pin. It cannot serve as the new deployment's baseline.

```fish
begin
    set -l installer "$HOME/src/ry-install/ry-install.fish"
    set -l verifier "$HOME/src/ry-verify/ry-verify.fish"
    set -l ih 53f1f62ed17199ccdc93dc61234532a0221fd8b4ae72a0c06b0889226b1d69be
    set -l vh eabfb6a5a6b14456d5cb3d8d36864a3f5c5b8520aabd191d62894357acb81675
    if test (id -u) -eq 0; or set -q RY_INSTALL_SKIP_HARDWARE_CHECK
        echo 'Skipped. Use a normal desktop user with no hardware bypass.'
    else if not status test-feature regex-easyesc
        echo 'Skipped. This session has regex-easyesc disabled.'
    else if set --universal --names | string match --quiet --regex '^_(?:(?:RY|PROG|KCONFIG)_[A-Z0-9_]*|flag_[A-Za-z0-9_]+|CLEANUP_DONE|FOOTER_WRITTEN|INTENDED_EXIT_CODE|TRACKED_TMPFILES|SYS_TMP_DIRS|USR_TMP_DIRS|ROOT_UUID|MY_UID|ORIG_ARGV)$'
        echo 'Skipped. An internal universal variable name conflicts with the pair.'
    else if not test -f "$installer"; or test -L "$installer"; or not test -f "$verifier"; or test -L "$verifier"
        echo 'Skipped. Expected both regular files under ~/src.'
    else if printf '%s  %s\n' "$ih" "$installer" "$vh" "$verifier" | sha256sum --check --strict -
        if command fish --no-config "$installer" --version; and command fish --no-config "$verifier" --version; and sudo --validate
            command fish --no-config "$verifier" --verify
            set -l verify_rc $status
            printf 'verify exit %s\n' "$verify_rc"
            if contains -- "$verify_rc" 0 1
                command fish --no-config "$verifier" --check
                printf 'check exit %s\n' "$status"
            end
        end
    else
        echo 'Skipped. The pair does not match the audited bytes.'
    end
end
```

**Read the exit codes [high]** · Expect `v7.311.0` twice, although only the digests prove which files ran. §8g explains the two exit codes. After a 3 from `--verify` the block skips the silent check.

**A3 evidence [high]** · Record both commit IDs, the JSONL logs, both section summaries, the Combined line including any startup warnings, the 18 managed comparisons, generation failures, skipped probes, both exit codes and the tested deployment version. [Verifier usage and exits](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/README.md#usage), V2038–2057, V2891–2913 and V2984–3065 define the two modes.

<a id="reference"></a>

## 8. Reference data

[high] The values below came from the [installer](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L604-L659) and [verifier](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L418-L472) at 7.311.0. §10 covers the fixture, the comparison and the measurement limits.

### 8a. Array sizes and validation

The two `_ir_validate_counts` functions assert these lengths (I739–767, V520–544). A dash indicates no corresponding assertion. All 22 installer and 18 verifier assertions held in 7.310.0 and 7.311.0.

| Array | Installer | Verifier | Purpose |
|---|---:|---:|---|
| `KERNEL_PARAMS` | 15 | 15 | Entries in each option source |
| `MKINITCPIO_HOOKS` | 11 | 11 | Initramfs hooks |
| `MKINITCPIO_MODULES` | 1 | 1 | Early kernel modules |
| `LOGIND_IGNORE_KEYS` | 8 | 8 | Power and long-press handlers |
| `WP_BLUEZ_ROLES` | 4 | 4 | Bluetooth audio roles |
| `ENV_VARS` | 12 | 12 | User environment assignments |
| `SYSCTL_VALUES` | 9 | 9 | Runtime sysctl keys |
| `PKGS_ADD` | 18 | 18 | Explicit package targets |
| `PKGS_DEL` | 9 | 9 | Removal candidates |
| `MASK` | 11 | 11 | Units to mask |
| `EXPECTED_VULKAN_PKGS` | 2 | 2 | Vulkan driver names |
| `EXPECTED_SERVICES` | 5 | 5 | Enable targets |
| `_RY_PKG_MANAGED_SERVICES` | 1 | — | Units left as is when already enabled |
| `_RY_POST_HOOKS` | 18 | — | Ordered target and handler map |
| `_RY_ARGPARSE_SPEC` | 3 | 5 | CLI grammar |
| `_RY_BOOT_CRITICAL_DSTS` | 4 | 4 | Boot files subject to readback |
| `_RY_PHASE_NAMES` | 6 | — | Full installer phases |
| `_RY_BACKUP_TARGETS` | 4 | 4 | Four files plus fstab handled separately |
| `_RY_TMPDIR_GLOBS` | 4 | — | Process-specific cleanup patterns |
| `SYSTEM_DESTINATIONS` | 15 | 15 | Non-user managed files |
| `USER_DESTINATIONS` | 3 | 3 | Per-user managed files |
| `MKINITCPIO_COMPRESSION_OPTIONS` | 1 | 1 | zstd options |

Boot files are the first four system destinations. The installer's 18 single-file hook rows follow destination order and use 17 distinct tags, because rows 1 and 3 share `loader` (I3657–3662).

| Scope | Members |
|---|---|
| I · `_RY_ARGPARSE_SPEC` (I20) | `h/help v/version install-file=+` |
| V · `_RY_ARGPARSE_SPEC` (V17) | `--exclusive=verify,check h/help v/version verify check` |
| I and V · `_RY_EPP_LEVELS` | `default performance balance_performance balance_power power` |
| I and V · `_RY_DPM_LEVELS` | `auto low high manual profile_standard profile_min_sclk profile_min_mclk profile_peak perf_determinism` |
| I and V · `_RY_BLUEZ_ROLES` | `hsp_hs hsp_ag hfp_hf hfp_ag a2dp_sink a2dp_source bap_sink bap_source bap_bcast_sink bap_bcast_source asha_sink` |

The last three lists define accepted names. For the DPM level, amdgpu's write parser also takes [`profile_exit`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/pm/amdgpu_pm.c#L393-L425), which only leaves a `profile_*` level. Both scripts exclude it on purpose. At startup they exit 3 on a control character in `ENV_VARS` or `SYSCTL_VALUES`, and on an `ENV_VARS` value that is empty or holds a quote, a backslash, a `$` or a leading or trailing blank (I802–807, V579–584). The message names the entry. A well-formed wrong value still passes.

### 8b. Performance settings and the fifteen review sites

| Global | Value in I and V unless marked | Host read or limit |
|---|---|---|
| `CPUPOWER_GOVERNOR` | `powersave` | §7c |
| `EPP_PREFERENCE` | `performance` | §7c |
| `GPU_DPM_LEVEL` | `high` | §7d |
| `EXPECTED_SCALING_DRIVER` | V only (V452) · `amd-pstate-epp` | A verifier expectation. It holds only for `amd_pstate=active` and must read `amd-pstate` under [`passive` or `guided`](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L153). |
| `BLACKLIST_AMDXDNA` | `false` | No blacklist directive is generated. |

If a future proposal changes the first three settings, review **all 15 sites**.

| Sites | Source | Required review |
|---|---|---|
| 1–2 | I631 and V445 | Governor and the explanation of the CPPC floor |
| 3–4 | I635 and V449 | DPM and the claim about clock behavior |
| 5–6 | I637 and V451 | EPP, accepted values and kernel caveats |
| 7–8 | [Installer README L95–97](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L95-L97) | cpupower and udev summaries |
| 9–11 | [Installer README L190–196](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L190-L196) | Three service-key rows |
| 12 | Installer README L180 | Governor and EPP explanation |
| 13 | Installer README L257 | `game-performance` note |
| 14–15 | Both companion changelogs | New release entry for each repository |

Regenerate the cpupower and udev files, and the installer's `README.pdf`, which repeats sites 7–13. Then inspect `_verify_static_system`, `_vss_udev`, `_vrk_cpu_state` and `_vrk_gpu_state`.

**Size controls [high]** · With DPM `profile_peak` file 14 would be 867 B, not 851 B, and with a `performance` governor file 12 would be 126 B, not 124 B. Neither changes an array length.

### 8c. Configured values and ownership

The exact spellings and order of all emitted settings appear in §8e.

| Control | Exact inputs and interpretation |
|---|---|
| CPU and disk gates | `EXPECTED_CPU_MATCH` = `Ryzen AI Max`. The installer's critical / warning thresholds are 200 / 500 MiB for boot and 2 / 5 GiB for root. |
| Initramfs | I1638–1660 checks eight ordered hook pairs plus leading base, no duplicates and trailing fsck when present. It emits an error **count**. |
| Runtime policy | Both scripts use `RESOLVED_MDNS`, `RESOLVED_LLMNR`, `NM_DISPATCHER_LOGLEVELMAX`, `COUNTRY`, `LOGIND_IGNORE_KEYS`, `NM_WIFI_BACKEND`, `NM_WIFI_POWERSAVE`, `NM_LOG_LEVEL`, `CPUPOWER_GOVERNOR`, `BT_AUTO_ENABLE`, `BT_FAST_CONNECTABLE`, `BT_RECONNECT_ATTEMPTS`, `WP_BLUEZ_ROLES`, `GPU_DPM_LEVEL`, `EPP_PREFERENCE` and `BLACKLIST_AMDXDNA`. |
| Network | `COUNTRY=US` is a profile assumption. Confirm the actual jurisdiction. |
| Input | The libinput rule matches the device name. The SDL value lists three vendor/product pairs. A direct reader, Steam Input or a launcher can bypass these mechanisms. |
| Sysctl | Nine `key=value` members (§8e) render with spaces around the equals sign. |
| Filesystem | A separate edit writes `noatime,lazytime,commit=10` to every well-formed ext4 row of `/etc/fstab` (I2540–2699). §6c gives the consequences. No fstab is generated among the 18 bodies. |

**Package and unit sets [high]** · Entries are in source order.

- **`PKGS_ADD`** (18) · `nvme-cli`, `cachyos-gaming-meta`, `cachyos-gaming-applications`, `cachyos-benchmarker`, `lib32-mesa`, `mkinitcpio-firmware`, `fd`, `sd`, `dust`, `procs`, `bottom`, `htop`, `lm_sensors`, `rtkit`, `realtime-privileges`, `pipewire-jack`, `nftables`, `pacman-contrib`
- **`EXPECTED_VULKAN_PKGS`** (2) · `vulkan-radeon`, `lib32-vulkan-radeon`
- **`PKGS_DEL`** (9) · `plymouth`, `cachyos-plymouth-bootanimation`, `cachyos-plymouth-theme`, `breeze-plymouth`, `plymouth-kcm`, `micro`, `cachyos-micro-settings`, `cachy-update`, `kdeconnect`
- **`MASK`** (11) · `ananicy-cpp.service`, `power-profiles-daemon.service`, `NetworkManager-wait-online.service`, `avahi-daemon.service`, `avahi-daemon.socket`, `ufw.service`, `sleep.target`, `suspend.target`, `hibernate.target`, `hybrid-sleep.target`, `suspend-then-hibernate.target`
- **`EXPECTED_SERVICES`** (5) · `fstrim.timer`, `NetworkManager.service`, `cpupower.service`, `nftables.service`, `bluetooth.service`
- **`_RY_PKG_MANAGED_SERVICES`** (1) · `NetworkManager.service`

`bluez` and `cpupower` are documented prerequisites of ry-install, not explicit add targets.

**Vendor comparison [high]** · Values from the captured `cachyos-settings` 1:1.4.9-1 package (§0c), never a suggested drop-in.

| Input | Values or rule |
|---|---|
| `70-cachyos-settings.conf` · memory | `vm.swappiness=100`, `vm.vfs_cache_pressure=50`, `vm.dirty_ratio=10`, `vm.page-cluster=0`, `vm.dirty_background_ratio=3` |
| Same · kernel | `kernel.nmi_watchdog=0`, `kernel.unprivileged_userns_clone=1`, `kernel.printk=3 3 3 3`, `kernel.kptr_restrict=2`, `kernel.sysrq=1` |
| Same · network and files | `net.core.netdev_max_backlog=4096` and `fs.file-max=2097152` |
| `zram-generator.conf` | zram0, zstd, size expression `ram`, priority 100, type swap |
| `30-zram.rules` | A change event for initialized zram0 requests swappiness 150 and disables zswap. Later writes can supersede it. |
| `60-ioschedulers.rules` | The vendor already selects `none` for matching nonrotational NVMe. |

### 8d. Generated sizes and SHA-256

[high] Same fixture UUID throughout. Sizes include the final LF. Prefixes below identify the current bodies. A different real root UUID normally changes the cmdline hash.

| # | Destination | 7.310.0 B | 7.311.0 B | Δ B | SHA-256 prefix |
|---:|---|---:|---:|---:|---|
| 1 | `/boot/loader/loader.conf` | 130 | 130 | 0 | `8e1c5fcf66e63eff` |
| 2 | `/etc/kernel/cmdline` | 342 | 342 | 0 | `318b36e9e4a4a665` |
| 3 | `/etc/sdboot-manage.conf` | 502 | 502 | 0 | `95f7308dc751719e` |
| 4 | `/etc/mkinitcpio.conf` | 248 | 248 | 0 | `7e9482d9a0756a87` |
| 5 | `/etc/systemd/resolved.conf.d/99-cachyos-resolved.conf` | 130 | 130 | 0 | `96ffafcf642b45e2` |
| 6 | `/etc/systemd/logind.conf.d/99-cachyos-logind.conf` | 331 | 331 | 0 | `750adcc68e69fd1a` |
| 7 | `/etc/systemd/system/NetworkManager-dispatcher.service.d/logging.conf` | 219 | 219 | 0 | `cc62451d216080dd` |
| 8 | `/etc/NetworkManager/conf.d/99-cachyos-nm.conf` | 308 | 308 | 0 | `a1a6d43a9412e76c` |
| 9 | `/etc/iw-regdomain` | 88 | 88 | 0 | `ca8389254ea1c4e9` |
| 10 | `/etc/bluetooth/main.conf` | 147 | 147 | 0 | `90a09de2aaffadc9` |
| 11 | `/etc/nftables.conf` | 1,049 | 1,105 | +56 | `349ab7be16791947` |
| 12 | `/etc/default/cpupower-service.conf` | 124 | 124 | 0 | `e97fc4ed038af6fa` |
| 13 | `/etc/sysctl.d/95-ry-overrides.conf` | 411 | 411 | 0 | `ea7b5203a88c4a77` |
| 14 | `/etc/udev/rules.d/99-ry-perf.rules` | 851 | 851 | 0 | `3625dee195c65c6f` |
| 15 | `/etc/modprobe.d/60-ry-modules.conf` | 167 | 167 | 0 | `807a12d985a6655c` |
| 16 | `~/.config/environment.d/10-environment.conf` | 428 | 428 | 0 | `b681ef7a26c32bef` |
| 17 | `~/.config/MangoHud/MangoHud.conf` | 521 | 521 | 0 | `a2451dbb7b31d044` |
| 18 | `~/.config/wireplumber/wireplumber.conf.d/51-ry-bluez-roles.conf` | 262 | 262 | 0 | `3247be3f5eee75a8` |
|  | **All files** | **6,258** | **6,314** | **+56** | See §10a |

### 8e. All 18 generated bodies

**Reference only.** These blocks preserve the pinned comments and exact bytes. The UUID is synthetic. The firewall body contains `flush ruleset`. Do not run a block or copy it onto the machine.

#### 01 · `/boot/loader/loader.conf` · 130 B

```ini
# ry-install: systemd-boot loader config (managed file, do not edit by hand)
default @saved
timeout 0
console-mode keep
editor no
```

#### 02 · `/etc/kernel/cmdline` · 342 B

```text
rw root=UUID=12345678-1234-1234-1234-123456789abc amd_pstate=active btusb.enable_autosuspend=n fsck.mode=force fsck.repair=yes iommu=pt ipv6.disable=1 mt7925e.disable_aspm=1 nowatchdog nvme_core.default_ps_max_latency_us=0 pcie_aspm.policy=performance processor.max_cstate=1 quiet split_lock_detect=off usbcore.autosuspend=-1 zswap.enabled=0
```

#### 03 · `/etc/sdboot-manage.conf` · 502 B

```ini
# ry-install: sdboot-manage config (managed file, do not edit by hand)
LINUX_OPTIONS="amd_pstate=active btusb.enable_autosuspend=n fsck.mode=force fsck.repair=yes iommu=pt ipv6.disable=1 mt7925e.disable_aspm=1 nowatchdog nvme_core.default_ps_max_latency_us=0 pcie_aspm.policy=performance processor.max_cstate=1 quiet split_lock_detect=off usbcore.autosuspend=-1 zswap.enabled=0"
LINUX_FALLBACK_OPTIONS="quiet"
DEFAULT_ENTRY="manual"
REMOVE_EXISTING="yes"
OVERWRITE_EXISTING="yes"
REMOVE_OBSOLETE="yes"
```

#### 04 · `/etc/mkinitcpio.conf` · 248 B

```conf
# ry-install: mkinitcpio config (managed file, do not edit by hand)
MODULES=(amdgpu)
BINARIES=()
FILES=()
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block filesystems fsck)
COMPRESSION="zstd"
COMPRESSION_OPTIONS=(-3)
```

#### 05 · `/etc/systemd/resolved.conf.d/99-cachyos-resolved.conf` · 130 B

```ini
# ry-install: systemd-resolved drop-in, link DNS from DHCP (managed file, do not edit by hand)
[Resolve]
MulticastDNS=no
LLMNR=no
```

#### 06 · `/etc/systemd/logind.conf.d/99-cachyos-logind.conf` · 331 B

```ini
# ry-install: systemd-logind drop-in, desktop power handling (managed file, do not edit by hand)
[Login]
HandlePowerKey=ignore
HandlePowerKeyLongPress=ignore
HandleSuspendKey=ignore
HandleSuspendKeyLongPress=ignore
HandleHibernateKey=ignore
HandleHibernateKeyLongPress=ignore
HandleRebootKey=ignore
HandleRebootKeyLongPress=ignore
```

#### 07 · `/etc/systemd/system/NetworkManager-dispatcher.service.d/logging.conf` · 219 B

```ini
# ry-install: NetworkManager-dispatcher logging drop-in (managed file, do not edit by hand)
# LogLevelMax drops info-level dispatcher lines (journald-logged; StandardError=null ineffective)
[Service]
LogLevelMax=notice
```

#### 08 · `/etc/NetworkManager/conf.d/99-cachyos-nm.conf` · 308 B

```ini
# ry-install: NetworkManager config, wpa_supplicant backend (managed file, do not edit by hand)
[main]
autoconnect-retries-default=0

[device]
wifi.backend=wpa_supplicant

[device-no-p2p]
match-device=type:wifi-p2p
managed=0

[connection]
wifi.powersave=2

[logging]
level=WARN

[connectivity]
enabled=false
```

#### 09 · `/etc/iw-regdomain` · 88 B

```ini
# ry-install: wireless regulatory domain (managed file, do not edit by hand)
COUNTRY=US
```

#### 10 · `/etc/bluetooth/main.conf` · 147 B

```ini
# ry-install: BlueZ daemon config (managed file, do not edit by hand)
[General]
FastConnectable=true

[Policy]
AutoEnable=true
ReconnectAttempts=3
```

#### 11 · `/etc/nftables.conf` · 1,105 B

```nftables
#!/usr/bin/nft -f
# ry-install: default-deny-inbound ruleset, ufw masked (managed file, do not edit by hand)
flush ruleset
table inet filter {
    chain input {
        type filter hook input priority filter; policy drop;
        ct state invalid drop # early drop of invalid connections
        ct state established,related accept
        iif "lo" accept
        # IPv4 ICMP: inbound ping (echo-request) + error/PMTUD types (replies match ct established)
        icmp type { echo-request, destination-unreachable, time-exceeded, parameter-problem } accept
        # ICMPv6: inbound ping (echo-request) + NDP, MLD query, and error/PMTUD types (a desktop host's subset of RFC 4890 4.4.1); live on a boot without ipv6.disable=1
        icmpv6 type { echo-request, destination-unreachable, packet-too-big, time-exceeded, parameter-problem, nd-router-solicit, nd-router-advert, nd-neighbor-solicit, nd-neighbor-advert, mld-listener-query } accept
    }
    chain forward { type filter hook forward priority filter; policy drop; }
    chain output { type filter hook output priority filter; policy accept; }
}
```

#### 12 · `/etc/default/cpupower-service.conf` · 124 B

```ini
# ry-install: cpupower.service governor, read via EnvironmentFile= (managed file, do not edit by hand)
GOVERNOR='powersave'
```

#### 13 · `/etc/sysctl.d/95-ry-overrides.conf` · 411 B

```ini
# ry-install: sysctl tunables, priority 95 loads after vendor 70-cachyos-settings.conf (managed file, do not edit by hand)
kernel.nmi_watchdog = 0
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_notsent_lowat = 16384
net.ipv4.tcp_slow_start_after_idle = 0
vm.compaction_proactiveness = 0
vm.max_map_count = 2147483642
vm.watermark_boost_factor = 0
vm.watermark_scale_factor = 125
```

#### 14 · `/etc/udev/rules.d/99-ry-perf.rules` · 851 B

```udev
# ry-install: udev performance and input rules (managed file, do not edit by hand)
# NVMe scheduler none (lowest tail latency; pins what cachyos-settings 60-ioschedulers.rules sets)
ACTION=="add|change", KERNEL=="nvme[0-9]*n[0-9]*", ENV{DEVTYPE}=="disk", ATTR{queue/scheduler}="none"
# AMD P-State EPP performance (CPPC hint)
ACTION=="add|change", SUBSYSTEM=="cpu", KERNEL=="cpu[0-9]*", ATTR{cpufreq/energy_performance_preference}="performance"
# GPU performance level high (gfx1151)
ACTION=="add", KERNEL=="card[0-9]*", SUBSYSTEM=="drm", ENV{DEVTYPE}=="drm_minor", DRIVERS=="amdgpu", ATTR{device/power_dpm_force_performance_level}="high"
# Xbox Wireless Controller ignored by libinput (games still read it directly)
ACTION!="remove", SUBSYSTEM=="input", KERNEL=="event[0-9]*", ATTRS{name}=="Xbox Wireless Controller", ENV{LIBINPUT_IGNORE_DEVICE}="1"
```

#### 15 · `/etc/modprobe.d/60-ry-modules.conf` · 167 B

```conf
# ry-install: module blacklist (managed file, do not edit by hand)
# no directives: BLACKLIST_AMDXDNA=false (NPU path); MT7925 ASPM handled on the kernel command line
```

#### 16 · `~/.config/environment.d/10-environment.conf` · 428 B

```ini
# ry-install: session environment for systemd --user services and graphical sessions (managed file, do not edit by hand)
DXVK_LOG_LEVEL=none
GSK_RENDERER=gl
MANGOHUD=1
MANGOHUD_DLSYM=1
MESA_SHADER_CACHE_MAX_SIZE=16G
POWERDEVIL_NO_DDCUTIL=1
PROTON_LOCAL_SHADER_CACHE=1
RADV_PERFTEST=nggc,nircache
SDL_GAMECONTROLLER_IGNORE_DEVICES=0x3434/0x0e20,0x3434/0xd030,0x3434/0x0b00
VKD3D_DEBUG=none
VKD3D_SHADER_DEBUG=none
WINEDEBUG=-all
```

#### 17 · `~/.config/MangoHud/MangoHud.conf` · 521 B

```ini
# ry-install: MangoHud readout-only HUD (managed file, do not edit by hand)
horizontal
legacy_layout=0
position=top-left
toggle_hud=Shift_R+F12
fps
frametime
frame_timing
gpu_stats
gpu_temp
gpu_core_clock
gpu_power
cpu_stats
# cpu_temp intentionally disabled — enable if you want CPU temperature in the HUD
# cpu_custom_temp_sensor is inert here — MangoHud reads apu_cpu_temp from gpu_metrics before any hwmon lookup
cpu_mhz
cpu_power
vram
ram
font_size=20
text_outline=0
no_small_font
alpha=0.8
background_alpha=0.4
```

#### 18 · `~/.config/wireplumber/wireplumber.conf.d/51-ry-bluez-roles.conf` · 262 B

```conf
# ry-install: WirePlumber Bluetooth audio roles (managed file, do not edit by hand)
# no hfp_*/hsp_* role: no headset profile to drop to when an app opens a microphone
monitor.bluez.properties = {
  bluez5.roles = [ a2dp_sink a2dp_source bap_sink bap_source ]
}
```

### 8f. Reconciliation after an addition, change or removal

[high] Class 1 changes reach the managed files on the next deployment. Class 2 leaves a file or mask behind that ry-verify can report. Class 3 leaves state that neither script undoes, or loses an edit that neither can restore. A file can be correct while a running process or the boot image still uses an old value.

| Class | Change | What the next deployment does | What ry-verify can establish |
|---|---|---|---|
| 1 | Change a value in an existing generated file | Replaces the complete file when its content differs. Unchanged bytes can still lead to mode or owner repair. | Both modes compare the managed text and size. Only `--verify` runs the detailed assertions in §9. |
| 1 | Change a shared array, scalar or generator | Requires matching source edits in both repositories. Update each applicable count literal in §8a and recompute §§8d–e. | Each script checks its **own** counts. Same-length value changes can pass both count checks. |
| 1 | Add a destination | Coordinate both destination lists, their count literals and `_RY_MANAGED_FILE_COUNT`, both generators, install validation and the install-only ordered post-hook list. Review boot, backup and restart sets. | Generic content checks follow the destination lists. A key-specific diagnosis or a live readback needs its own check. |
| 1 → 3 | Change `KERNEL_PARAMS` | Rewrites two source files. The entries need regeneration and the running kernel needs a subsequent boot. A one-file run updates only one source. | Each place has its own check (T3). |
| 2 | Remove a unit from `MASK` | Leaves an existing mask in place. | `_vssv_orphan_masks` reports matching administrator masks (T4-5). |
| 2 | Leave an old `60-ry-*.conf` in `modprobe.d` | Keeps the extra file. | `_vss_modprobe` reports it (T4-5). |
| 2 | Retire a managed path | Stops writing it. No automatic deletion. | `_vsc_strays` reports candidates beside **remaining** managed paths. A retired sole path, or an unrelated name in a shared directory, can escape the scan. Check the old path directly. |
| 2 | External boot-manager or mkinitcpio overrides | Leaves the other files intact. | `--verify` can log `SDBOOT_DROPIN_PRESENT`, `MKINITCPIO_DROPIN_PRESENT` or `MKINITCPIO_PRESET_CONFIG` (severities in T4-5). |
| 2 | Another WirePlumber role setter or property override | Leaves it intact. Lists [merge across files](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/conf_file.html), and a later section with the [`override.` prefix](https://gitlab.freedesktop.org/pipewire/wireplumber/-/blob/0.5.21/lib/wp/conf.c#L445-L476) replaces the managed list. | `_vsu_wireplumber` reports each candidate and logs `WP_ROLES_SWEEP` (T4-5). The result is conditional on the actual search path and readability. |
| 3 | Drop a package from either package list, or remove a service from `EXPECTED_SERVICES` | Does not reverse an earlier install, removal, conflict swap, enable or start. | No historical inventory is reconciled. |
| 3 | Add, change or drop an environment variable | Updates the file. The user manager may reload it. Values that [`environment.d`](https://man.archlinux.org/man/environment.d.5.en) would mangle are refused before deployment (§8a). A running client can keep its inherited values. | `_vre_envvars` reads the user manager (§9b). Missing is WARN, different or empty is FAIL and a removed name is no longer queried. |
| 3 | Edit one of the 14 files without recovery copies (§8g) by hand | Can replace the edited bytes. | A pre-deploy comparison can expose drift. |
| 3 | Delete a key from a sysctl or udev generator | Removes it from the managed file. An already applied setting may persist until another writer, a device event or a reboot. | A removed key has no automatic reverse check, so inspect the live value and other sources. |

Class 2 observations alone do not set exit 10. T4-5 shows which sweeps `--check` runs.

**Apply boundaries [high].** See [I3380–3503](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L3380-L3503) and [I3657–4017](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L3657-L4017). The table covers only the hooks of `--install-file`. A full install has its own sequence (§8g) and re-runs the nftables oneshot every time (T4-4).

| Target | Hook behavior on changed content | Limit to check |
|---|---|---|
| Four boot files | A successful file step dispatches the boot hook even on unchanged bytes. | A marked preset can trigger an indirect image rebuild in the manager (§4a). |
| resolved, logind, dispatcher, NetworkManager | Restarts resolved, reports when logind settings apply, reloads system unit definitions for the dispatcher and attempts a NetworkManager restart unless deferred. | Wi-Fi route detection relies on `ip` and a route heuristic. |
| Regulatory domain, BlueZ, cpupower, nftables | Tries the domain change and a Bluetooth restart, restarts cpupower, and validates then restarts nftables. | Missing tools, disabled units, failed service operations or deferred work can leave file and live state different. |
| sysctl, udev | Loads system-wide sysctl configuration. The udev path can reload rules and retrigger block and CPU devices. | Other sysctl files participate. The trigger does not replay DRM or input device addition, so a changed GPU level or input rule waits for a reboot or reconnect. |
| modprobe | Prints guidance only. | The shipped file has no directive (§8b). |
| Environment, MangoHud, WirePlumber | Reloads the user manager and tries to restart PowerDevil for the environment file, only reports the next application launch for the HUD, and tries to restart WirePlumber for its roles file. | Existing clients may need relaunch. |

**Conditional correction [high].** The statement in `_post_modprobe` at I4016 that no rebuild is needed is too broad. The [`modconf` hook](https://wiki.archlinux.org/title/mkinitcpio#Hook_list) copies modprobe configuration into the image. A future edit intended for early userspace must also reach the image, and neither verifier mode compares the embedded copy. [lsinitcpio(1)](https://man.archlinux.org/man/lsinitcpio.1.en) lists or extracts the image.

An apply is the restart or reload that puts a changed file into effect. The installer records pending applies of resolved, NetworkManager, `environment.d` and WirePlumber in `~/ry-install/pending-apply`, stamped with the boot ID. A following full run can retry on the same boot. `--install-file` also runs a pending apply on unchanged bytes (I3734). Finalize normally removes the file, even if an operation is left to login or reboot. It keeps the entry of a NetworkManager restart that was deferred over Wi-Fi. A file from an earlier boot is ignored.

### 8g. Gates, exits and recovery

**Startup and mode selection [high].** Both scripts guard against sourcing, piping and a top-level `eval` from another fish file (I5, V5). Run a regular file as a normal user. Help and version precede the root-usage check, but follow that entry guard. Both check fish ≥3.6 with `regex-easyesc`, clear inherited internal globals and reject colliding internal universal names.

| Check | ry-install | ry-verify |
|---|---|---|
| Arguments | Running without arguments starts an unattended, system-changing install. `--install-file` takes one absolute managed path. Invalid or repeated targets are usage errors before the CPU gate. | Default is `--verify`. `--check` and `--verify` exclude each other. Neither script accepts positionals. Use full spellings. |
| Explicit startup command checks | `id true test timeout find stat date` plus capability tests including a temporary rename in `/tmp` (I113–198). | `id true test find stat date timeout findmnt` plus capability tests including a temporary rename inside the log tree (V122–249). Both scripts need `timeout` with `--foreground` and `--kill-after` (I189, V202). |
| Root UUID | Required only for full install and the cmdline target (I662–686). | Unknown UUID stops `--check` with 3. `--verify` warns and uses the limited fallback in §9a (V475–493). |
| Root layout | See the table under Root and boot boundaries. Runs before the CPU comparison. | Only `--verify` warns on detected unsupported layouts (V494–511, V614). |
| CPU | Case-insensitive substring `Ryzen AI Max`. Unreadable or different model normally exits 3 in both install modes (I846–883). | Same match. Full verification warns and continues. The silent check normally exits 3 (V615–646). |
| Privilege | Full install and system targets use sudo. Both scripts call sudo(8), never a user function or alias (I112, V121). Both prompt only when stdin and stderr are terminals. A user-file target needs no sudo. | Full verification checks sudo at each section boundary. Silent mode only probes the cache. |
| Lock | Both modes take `~/ry-install/.lock` after initialization. PID, boot ID, start time and claim checks govern reclamation (I298–419, I4128–4132). | No deployment lock. A simultaneous install can yield observations from different stages. |

`RY_INSTALL_SKIP_HARDWARE_CHECK=1` bypasses only the CPU decision, not the root or boot requirements. A nonempty `NO_COLOR` or `TERM=dumb` disables color and the installer's progress bar (I169–170, I1328, V179–180). The install-only `RY_RUN_TIMEOUT` controls wrapped commands (I1397–1419, I1464–1517). Its default is 3,600 s, zero disables it, and otherwise long operations get at least 7,200 s. Pacman receives INT with a 600 s grace, other commands TERM with 10 s. After a timeout the final KILL may reach only sudo. Check that no pacman process is running before removing `db.lck`. The installer checks `/var/lib/pacman/db.lck` before proceeding and at retry points (I2203, I2394–2424). On a custom database path compare `pacman-conf DBPath` with that default separately.

**Root and boot boundaries [high].** [I687–718](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L687-L718) tests detected layouts, without an ext4-only allowlist.

| Requested operation | Btrfs where `FSROOT` is known and differs from `/` | ZFS, or a device-mapper or md device by resolved or reported name | Direct image build |
|---|---|---|---|
| Full deploy | Refuse | Refuse | Yes, if boot gates pass |
| Cmdline alone | Refuse | Refuse | No, but the hook regenerates entries |
| `mkinitcpio.conf` alone | No subvolume-specific refusal | Refuse | Yes |
| `loader.conf` or `sdboot-manage.conf` alone | Layout check skipped | Layout check skipped | No, but the hook can still regenerate entries |
| Other single file | Layout check skipped | Layout check skipped | No |

If `realpath` cannot resolve the source, or the source is a `/dev/mapper` node that is no symlink, both scripts judge it by the reported name and recognize `/dev/mapper/*`, `/dev/dm-*` and `/dev/md*` (I687–718, V494–511). The check does not walk the whole storage stack, and T4-10 lists what else evades it. Both scripts read that name with [findmnt(8)](https://man.archlinux.org/man/findmnt.8.en) and its `--nofsroot` option.

**Validation [high].** See I739–893, I3663–3677 and V520–656.

1. Both scripts call `_ir_validate_counts`, `_ir_validate_keys` and `_ir_validate_sets`, and check the independent managed total of 18. Field checks include the three NetworkManager words, letters-only logind key names, the verify-only driver word and the value rules in §8a.
2. With `BLACKLIST_AMDXDNA=false`, the exact kernel option `amd_iommu=off` or `iommu=off` is refused. Absence of `ipv6.disable=1` with managed nftables generates a warning.
3. The forbidden intersections in both scripts are `PKGS_ADD` or `EXPECTED_VULKAN_PKGS` against `PKGS_DEL`, and `EXPECTED_SERVICES` against `MASK`. Install also checks `_RY_PKG_MANAGED_SERVICES` against `MASK`.
4. Install alone calls `_ir_validate_post_hooks` and `_ir_validate_change_keys`. They check that every post-hook has a handler, that the 18 hook rows follow the destination order, that the four paths that drive restarts are managed destinations and that each boot-critical file is in the system list. Both scripts reject a backup target under `sysctl.d` or `environment.d` and a package name beginning with a dash.
5. The full install and the four single boot targets also run `_ry_check_deps` (I1520–1533, I3715). Its **42 required** commands include `sync`. The **seven optional** commands are `modinfo pgrep tput ping realpath ip kill`. GNU df output and systemd ≥250 are checked here. On failure the helper returns 1 and its caller exits 3.
6. Full preflight checks disk capacity, the ESP layout in T4-3, the pacman lock, connectivity and embedded formats. Time sync is advisory. The four single boot targets also run the ESP gate. Only the mkinitcpio target also runs the hook, module and space checks (I3701–3749). The module check covers installed kernels with pkgbase files, or else the running kernel. Missing `modinfo` skips that probe with a warning (I1677–1697).

**Execution.** The six install phases are Preflight → Packages → Configuration → Services → Boot → Finalize. Services handles fstab, resolved, removals, masks, enables and regulatory domain in order (I3079–3088). The package step seeds `mkinitcpio.conf` and has its own temporary snapshot and rollback path. The installer may still mark already present `PKGS_ADD` packages explicit after a failed upgrade (I2446–2463). If it cannot confirm that mark, it holds the `PKGS_DEL` removal for the next run and logs `PKG_REMOVE_HELD_EXPLICIT` (I2761), or `PKG_REMOVE_BATCH_LAPSE` if the sudo cache expired (I2760). A failed package step does not stop Configuration or Services, and a failed Configuration does not stop Services. A failed package step always holds the `PKGS_DEL` removal (I2803–2806). A failed seed rollback skips Configuration and Services (I3516–3539). A failed seed without a snapshot keeps the current `mkinitcpio.conf` for the run, and `DEPLOY_HELD` names it (I2490, I2521). If `-Syu` and its `-Syyu` retry both fail, the run ends with DO NOT REBOOT and exit 4. Boot includes image and entry checks. A boot-critical result skips Finalize (I3635–3654). Individual renames are atomic. The six phases do not form a single rollback transaction.

**Inventory edge case [high].** The installer names only missing packages to pacman, which assumes a readable local inventory. At I2496 a failed query treats the two Vulkan names as present for candidate selection. At I2400 a separate failed query treats the candidate list as missing. I2466–2476 checks the selected list after the transaction. If an inventory read fails, resolve it first, because naming an installed package overrides `IgnorePkg` and can downgrade a newer version (I2400). `pacman -Qq >/dev/null; echo $status` prints 0 when pacman can read the inventory.

| Exit | Interpretation |
|---|---|
| 0 | Success, possibly with warnings. In `--check` the subset reported no drift. |
| 1 | Ordinary install failure, **including a failed single-file boot write or readback**, any FAIL or generator failure in a full verification, a refused source, pipe or top-level `eval`, or failed help/version output. In a full verification an earlier static failure keeps 1 when a runtime gate then fails. |
| 2 | Usage error or a run as root, except for a valid `--check` run as root. |
| 3 | Preflight refusal or inconclusive check before drift. Includes a valid `--check` run as root, unusable state paths, a `~/ry-install` where another user owns the directory, the link or its target (I212, V219), refused profile values, a symlinked install lock directory and lock creation failures. |
| 4 | Install only. A boot-critical operation failed, was blocked, or failed sanity checks. **Do not reboot until resolved.** |
| 5 | Install only. Lock held, being reclaimed or ambiguous. Inspect ownership before any intervention. |
| 10 | Only `ry-verify --check`. Confirmed drift wins over a later inconclusive probe. |
| 128 + signal number | Handled signals are HUP 129, INT 130, ABRT 134 and TERM 143. Cleanup starts once the running command ends. Other fatal signals skip it. An interrupted package or boot phase needs inspection. |

The scripts declare 14 distinct exit constants, 13 in install and 10 in verify. Internal returns are 11–14 for generator conditions and 250 for misuse of `_as` in both, plus 251 and 255 for `_run` conditions in install.

**Boot stop condition [high].** In `--install-file` a mismatch or failed readback can cause `_awf_postwrite_verify_restore` to return 1 whether the restore succeeds, fails or has no eligible copy. The [file writer](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L2117-L2127) propagates that failure. The [single-file path](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L3728-L3748) returns 1 before dispatch, so the boot gate, rebuild and sanity checks may never run. A failure after entering the [boot hook](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L3771-L3784) can instead return 4. Resolve any `POSTWRITE_VERIFY_FAIL` or uncertain restoration before reboot. A `POSTWRITE_VERIFY_SKIP` leaves the result unverified even on success.

**Recovery copies [high].** [I1966–2069](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L1966-L2069), [I2110–2128](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L2110-L2128) and [I2626–2699](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L2626-L2699) distinguish three cases.

| Scope | Before replacement | After replacement |
|---|---|---|
| Four boot files | Best-effort first and rolling copies for existing regular files. An originally absent file can get an absence marker, `.ry.absent`. | Compare regenerated text and byte length. A mismatch or unreadable file can trigger restoration from a copy made **this run**. A failed generator re-run or lost sudo can skip verification with a warning. |
| `/etc/fstab` | Separate ext4 transformation. A symlink fails only if it needs a rewrite. Preserves mode and POSIX ACL through the mode copy, restores owner, runs `findmnt --verify` on the candidate, tolerates identified pre-existing errors and attempts the same backup procedure. | No boot-file post-write restore. |
| Remaining 14 destinations | No routine original or rolling backup. | Prior content is lost unless independently preserved. |

Both copies go to `~/ry-install/backups/`, under slash-encoded names such as `_etc_fstab.ry.bak`. The seed order for `.ry.orig` is legacy sibling original, legacy sibling backup, earlier central backup, then current file. Eligible earlier copies must be nonempty regular files and not symlinks. The first successful original is retained. If copying the earlier central backup to `.ry.orig` fails, the installer keeps that backup and logs `BACKUP_KEPT` (I2015–2019). An existing `.ry.absent` prevents writing an original. A copy or marker failure can warn while the rewrite proceeds without a reliable recovery source. Check provenance as described in T4-11.

**Path type matters [high].** I1974–1995 can mark a destination absent if the regular-file test fails, sudo still works and there is no blocking copy. A dangling symlink is one such case. I2147 treats a managed symlink as a replacement candidate. ry-verify warns about a symlink at a copy name and does not count it, because a restore would follow it (V1824). Real directories at copy names also warn. A marker alone does not establish that the path never existed or that deletion is appropriate.

Temporary copies are flushed before rename. A failure to sync the parent afterward is logged as `FSYNC_DIR_FAIL`. [V1803–1838](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L1803-L1838) counts recovery files. Finding no copies, an absence marker or an empty original is informational. So is an empty backup beside an empty original, and other empty copies warn. Legacy siblings are listed.

Both modes of each tool normally log to `~/ry-install/logs/YYYY-MM-DD/MODE-YYYYMMDD-HHMMSS±ZZZZ-PID.jsonl` at 0600. Files may be absent on early exits, incomplete after write failures or retain a preflight name on rename failure. Help and version use stdout. Progress, diagnostics and summaries use stderr.

<a id="coverage"></a>

## 9. What ry-verify checks

**Use `--verify` for the A3 result (§7h) [high].** A clean `--check` covers a narrower set (§9c).

Of the verifier's 201 source functions, **83** carry one of 14 group prefixes. Twelve start with `_verify_` (seven static groups, four runtime groups and one summary). The other 71 break down as follows.

| Helper prefix | Count | Helper prefix | Count | Helper prefix | Count |
|---|---:|---|---:|---|---:|
| `_vsb_` | 13 | `_vss_` | 9 | `_vsu_` | 1 |
| `_vsp_` | 3 | `_vssv_` | 1 | `_vsc_` | 5 |
| `_vmh_` | 1 | `_vrk_` | 5 | `_vrkm_` | 6 |
| `_vrsv_` | 13 | `_vre_` | 8 | `_vrs_` | 5 |
| `_vpd_` | 1 |  |  |  |  |

### 9a. Full static checks

[`_ry_verify_static`, V1898–1906](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L1898-L1906) runs the groups in this order. A missing expected value is a FAIL unless noted. Read errors, missing tools and lost sudo have their own branches.

| Group | Responsible code | Evidence and limits |
|---|---|---|
| `_verify_static_boot` V1252–1495 | `_vsb_loader` → `_vsb_esp_layout`, followed by `_vsb_sdboot` and `_vsb_cmdline` | The ESP layout in T4-3 and four loader keys. The last `LINUX_OPTIONS` assignment must be one quoted string with the 15 kernel options. Duplicate assignments warn. The fallback setting and four management keys must match. The cmdline file must carry the same 15 options, `rw` and the exact detected `root=UUID=…`. If the UUID is unknown it still requires a nonempty UUID field. |
| Boot overrides | `_vsb_sdboot_dropins`, `_vsb_mkinitcpio_dropins` → `_vsb_dropins`, `_vsb_preset_configs` | Warns on discovered overrides. For recognized `PRESETS`, checks each selected preset's config before `ALL_config`. It also recognizes exports. If it cannot identify a preset list it examines all captured config assignments. |
| Initramfs configuration | `_vsb_mkinitcpio`, `_ry_mkinitcpio_array`, `_vsb_mki_unread` | Checks module and hook names, empty `BINARIES` and `FILES`, compression and options. Joins supported continuations. An array that bash reads differently, such as one with a CR line end or a word after its closing parenthesis, fails once per section and skips the rest of that section (V1228, V1349–1351). The live file is the input. The built image is not unpacked. |
| Boot entries | `_vsb_entries` → `_vsb_entry_options`, `_vsb_entry_images` | Enumerates regular boot-entry files excluding hidden and auto entries. The options check needs at least one candidate. It joins options lines and requires all 15 kernel options in each readable non-fallback Linux entry. It skips the case-sensitive suffix `-fallback.conf`. The [options check](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L1410-L1435) cannot reject an extra conflicting value or confirm the root UUID. The separate image check includes fallbacks, checks the last nonempty `linux` value and all captured `initrd` values, rejects `..` path components, checks symlink escapes when `realpath` is available and tests for nonempty regular files. For a missing kernel image that no installed package or module directory names, the hint is `sudo sdboot-manage gen` (V1456–1463). That command also deletes hand-written entries, so preserve them first (T4-3). |
| `_verify_static_system` V1498–1586 | Inline resolved and cpupower, `_vss_logind`, `_vss_nmdispatch`, `_vss_nm` | Checks mDNS and LLMNR, the governor, the eight logind keys that must read `ignore` and the dispatcher's log maximum. The seven NetworkManager checks cover default retries, backend, P2P match, P2P management, power save, log level and connectivity checking. |
| System and device policy | `_vss_regdom`, `_vss_bluetooth`, `_vss_sysctl`, `_vss_udev`, `_vss_modprobe` | First `COUNTRY` assignment, three BlueZ settings and nine sysctls. Five checks cover four udev rules (NVMe, EPP, DPM and its card scope, Xbox ignore). The blacklist assertion activates only with `BLACKLIST_AMDXDNA=true`. |
| Firewall | `_vss_nft` V1554–1566 | Ten text checks cover flush, table, three policies, invalid traffic, established/related, loopback and IPv4/IPv6 ICMP. |
| `_verify_static_user` V1589–1624 | Inline environment and HUD, `_vsu_wireplumber` | Iterates 12 environment assignments. Compares a separate list of 21 HUD literals. Checks the BlueZ properties block and the line built from four roles. Surveys the first matching main file and drop-ins deduplicated by filename across five search roots. |
| `_verify_static_packages` V1627–1698 | `_vsp_required`, `_vsp_removed`, `_vsp_pacman_conf` | Checks names, without a version or provider guarantee. Missing required or Vulkan package is FAIL. A removal still present is WARN. Reports `IgnorePkg` and `ParallelDownloads`. On a failed inventory read it can obtain `DBPath` with a privileged `pacman-conf` and retry pacman unprivileged. An unavailable inventory can skip the package assertions with WARN. |
| `_verify_static_services` V1699–1720 | Inline masks, `_vssv_orphan_masks` | Checks the 11 declared file states for persistent masking. An absent unit is INFO, unavailable state WARN. The reverse scan finds literal administrator links to `/dev/null` under /etc or /run and filters aliases of declared masks. |
| `_verify_static_syntax` V1721–1733 | `_ry_validate_mkinitcpio_hooks` → `_vmh_existence_only`, plus `_vsb_mki_unread` | Looks for live hook implementations. Empty `HOOKS` fails. An unparsed `HOOKS` assignment warns here, and one that bash reads differently fails. Only ry-install runs `_vmh_order_checks`. |
| `_verify_static_checksum` V1736–1897 | `_vsc_check_one` → `_vsc_uuid_fallback`, `_vsc_mismatch`, followed by `_vsc_backups` and `_vsc_strays` | Compares system and user destinations, then surveys copies and neighboring files. §8g grades the copies. §8f has the filters of the stray scan and T4-5 its severities. |

**Content comparison.** The actual equality test at [V1736–1800](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L1736-L1800) compares captured strings with trailing newlines retained, then checks byte length against `stat`. It rejects destination symlinks. Missing or unreadable files fail. The reader accepts only regular files. A generator error can count as GEN_FAIL. A sudo lapse can skip the remaining system files with a warning while user-file comparisons continue.

- SHA-256 of the captured strings serves mismatch diagnostics. An added NUL suffix can leave both reported hashes identical while the size check still fails. Use a direct file hash when collecting external evidence.
- If the real root UUID cannot be read, the fallback can borrow one from the installed cmdline and compare everything else. A match leaves that UUID unverified. If the installed file also lacks a UUID this comparison warns and skips.

### 9b. Runtime checks and kernel readbacks

[`_ry_verify_runtime`, V2883–2890](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L2883-L2890) runs the groups below. Every user-manager, `pactl` and `nmcli` call stops after 5 s (V2925).

**Kernel command line.** `_verify_runtime_kparams` (V2060–2278) calls `_vrk_cmdline`, `_vrk_param_rejects`, `_vrk_gpu_state`, `_vrk_cpu_state` and `_vrk_module_state`.

| Evidence | Source | What can fail |
|---|---|---|
| Presence | `_vrk_cmdline` | Missing kernel option or missing `rw`. The word `active` in the output denotes a text match. Unreadable cmdline warns. There is no unique-key, last-writer or live root UUID comparison here. |
| Parser evidence | `_vrk_param_rejects` V2077–2131 | Reads this boot's kernel journal with dmesg fallback. Requires recognized, single-record rejection forms for FAIL. A looser name, module or quoted-value match can WARN. An unreadable log, or one without the kernel's `Kernel command line:` record, warns that rejections are unverified (V2085, V2088). See `KPARAM_REJECT_LINE`, `KPARAM_REJECTED`, `KPARAM_REJECT_VALUE_MATCH` and `KPARAM_REJECT_SCAN_PARTIAL`. |
| Raw-read exception | Same parser | Linux registers `split_lock_detect` with its parser [since 7.1](https://github.com/torvalds/linux/blob/v7.1/arch/x86/kernel/cpu/bus_lock.c#L135-L139). Older kernels list it as unknown (§7b), which yields `KPARAM_RAW_READ` INFO. Other words in that list are still considered. The scan filters filesystem-style complaints. |
| Four exact module values | `_vrkm_module_params` → `_vrkm_param_assert` | `usbcore.autosuspend=-1`, `nvme_core.default_ps_max_latency_us=0`, `ipv6.disable=1` and `processor.max_cstate=1`. No per-device power-state or idle-residency measurement. |
| Three boolean module values | Same dispatch | `zswap.enabled=0` and `btusb.enable_autosuspend=n` accept N or 0. `mt7925e.disable_aspm=1` accepts Y or 1. |
| One selected policy | Same dispatch | `pcie_aspm.policy=performance` looks for a bracketed selection. |
| Watchdog | `_vrkm_module_params` V2206 | `nowatchdog` expects zero in `/proc/sys/kernel/watchdog`. |
| AMD P-State | `_vrk_cpu_state` V2175 | Compares `amd_pstate/status` to the value from `KERNEL_PARAMS`. Both this path and the module loop call `_vrkm_kp_value`, which takes the first configured value for a key. |

Beyond presence and the parser scan, the module/watchdog and AMD P-State paths target **10 of the 15** kernel options. The five without dedicated state readbacks are `fsck.mode`, `fsck.repair`, `iommu`, `quiet` and `split_lock_detect`. In [V1032–1051](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L1032-L1051), an absent sysfs/proc path yields only a `CHECK_SYSFS_ABSENT` log record. A readable mismatch fails.

- `_vrk_gpu_state` (V2132) compares every discovered DPM selector against `high`. Finding no selector or an unreadable one can warn. There is no per-card completeness check.
- `_vrk_cpu_state` (V2151–2179) compares readable per-CPU cpufreq paths for driver, governor and EPP. Shared policies can appear more than once and missing attributes can be skipped. Prefcore, dynamic EPP and boost checks run where their nodes exist.
- `_vrk_module_state` requires scheduler `none` on every NVMe disk (V2269–2273). `_vrkm_blacklist_modprobe` scans generated directives, and this profile has none (§8b).

**Services and networking.** [Runtime service group, V2281–2566](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L2281-L2566).

| Caller or helper | Interpretation |
|---|---|
| `_verify_runtime_services` → `_vrsv_sys_units` | Evaluates `EXPECTED_SERVICES` and implied systemd-resolved. `_vrsv_chk_active_enabled` fails an expected service that is inactive or **active but not enabled** (V2290, V2293). It warns only when the unit is absent or unread (V2283, V2285). Without a Bluetooth controller, an enabled but inactive `bluetooth.service` only warns (V2392–2399). |
| `_vrsv_chk_resolved`, `_vrsv_chk_cpupower` | systemd-resolved passes when it is active and enabled or static, warns when it is active in any other enablement state and fails when it is not active (V2356–2362). Without the managed drop-in this check is skipped with a log record (V2350–2353). Active cpupower that is not enabled fails (V2372). |
| `_vrsv_chk_nftables` → `_nft_input_drop_live`, `_vrsv_nft_assert_ping` | Can accept an enabled inactive oneshot with the named input chain live. A failed live policy test with privileges available fails. A live ruleset whose unit is not enabled also fails, because it will not load at the next boot (V2339–2344). Without nft, an absent, unread or active unit warns and any other state fails (V2307–2308, V2313, V2327). Ping matching requires an IPv4 ICMP echo-request accept on one line. Absence warns. Neither probe walks the entire ruleset or sends traffic. |
| `_vrsv_fw_posture`, `_vrsv_masked_inactive` | The ufw state and an approximate rule count are INFO. A declared masked unit still running can fail even after its unit file disappears. |
| `_vrsv_live_conf` → `_bus_prop` | Uses non-activating system bus reads with a three-second timeout per call. Tests eight logind properties and, for active resolved, global MulticastDNS and LLMNR. Differences WARN. Inaccessible properties yield INFO. Failure to read the first logind key marks the set unverified. |
| `_vrsv_user_units` | Failed plasma-powerdevil is FAIL. An unreachable user manager or other failed units can warn. A missing PowerDevil unit skips only its own row (V2554). |
| `_vrsv_wifi` → `_vrsv_wifi_nm_backend` | Examines interface, radio, connection and P2P device state. Reads the first backend setting in NetworkManager's printed config with an empty internal-config path. A mismatch or failed config parse with working sudo can fail. A listed P2P device expected to be unmanaged can fail. A NetworkManager configuration file that is not a regular file fails, including a hidden `conf.d` name and a FIFO at `nm-system-settings.conf` (V2409–2414). A radio query without an answer warns that radio, device and P2P are unverified. |
| `_vrsv_wifi_powersave` | For a recognized connected Wi-Fi device and explicit value 2 or 3, queries `iw`. The shipped value 2 expects off. A mismatch warns. Missing tool or no state is INFO. The caller first examines the first Wi-Fi state returned by `nmcli`. |

The bus probes report manager properties, not physical button behavior or per-link DNS. See [login1](https://man.archlinux.org/man/org.freedesktop.login1.5.en) and [resolve1](https://man.archlinux.org/man/org.freedesktop.resolve1.5.en).

**Environment and permissions.** [Runtime environment and session groups, V2569–2880](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L2569-L2880).

| Responsible code | Evidence and limits |
|---|---|
| `_verify_runtime_env` → `_vre_envvars` → `_sysd_env_value` | Reads the user manager's exported environment. An unavailable bus, a failed query or no answer warns. See §8f for additions and removals. |
| `_vre_sysctl_runtime` | Compares nine normalized `/proc/sys` values. Missing or unreadable warns, differing fails. |
| `_vre_fstab`, `_vre_fstab_live` | The on-disk check fails absent options, known conflicts and duplicate commit settings on applicable ext4 rows. Malformed rows warn. A FIFO or directory at `/etc/fstab` warns as `not a regular file` (V2613–2620, V2645–2650). The live check compares only listed ext4 mounts and target options already present in fstab. A pending remount warns. |
| `_vre_swap` | Reports active zram as OK and other swap as INFO. No active swap or unreadable `/proc/swaps` warns. An xswap directory plus zswap value N triggers a separate warning. `SWAP_RUNTIME` records total and zram counts. |
| `_vre_ntsync`, `_vre_regdom` | Examines ntsync module/device state and matching country output. Missing ntsync can yield INFO. Missing iw or an unexpected country warns. |
| `_vre_bluez_roles` | With headset roles excluded, an available `pactl`, user bus and running audio service, looks for headset profiles on BlueZ cards. An offered headset profile warns. Only a cleanly inactive or absent audio service skips. Any other `is-active` failure warns that the state is unverified (V2742–2744). |
| `_verify_runtime_session` → `_vrs_nm_perms` | Tests regular connection-directory files for 0600 and root:root. The narrower connection *count* filters hidden and backup-like names, certificate suffixes and temporary names. |
| `_vrs_installed_file_perms`, `_vrs_parent_dirs` → `_vpd_dir_perm_check` | System files normally require 0644 root:root. User files require 0600 and the invoking user, without a fixed group. Immediate parent directories are checked for ownership and group/other write bits, following directory symlinks. On vfat `/boot/loader` gets this check too, and a failure names the fstab options to set (V2856–2877). The installed-file check still skips `loader.conf` on vfat or an unknown filesystem (`_vrs_vfat_skip`). `_vrs_note` reports that skip and any symlinked file as INFO. |

### 9c. Silent drift, omissions and A3

[`_ry_do_check`, V1909–2057](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L1909-L2057) uses three phases.

1. `_check_phase_files` checks managed bytes, size, symlinks, modes and system-file ownership. Its mode and owner helpers skip `/boot/*`. Missing or unreadable content is drift. A generator failure or privilege lapse can leave the probe inconclusive.
2. `_check_phase_cmdline` checks the 15 kernel options plus `rw`. It omits both the parser scan and dedicated parameter readbacks.
3. `_check_phase_units` and `_svc_chk_expected` check expected units, masks and the live input drop policy. A missing implied resolved unit is skipped. Enabled and static are accepted for that unit, another enablement state is log-only and its active state is ignored here (V2030–2035). If an expected unit is not installed, `--check` reports drift only when the unit is named after a package in `PKGS_ADD`, here only `nftables.service`, and otherwise just logs it (V1949–1954). An absent nft executable on the probed nftables path is drift.

Search the JSONL for `CHECK_DRIFT_CONFIRMED_BEFORE_PREFLIGHT` when interpreting exit 10. A clean result does not exclude package changes, fstab or mounted ext4 option drift, pending applies, external overrides, changed live sysctl or DPM, stale boot entries, user environment drift or a warning in a full run.

There is no dedicated check for a kernel or Mesa version floor, firmware revision, power limit, preemption mode, clocksource, platform profile, package architecture, THP, KSM, TTM limits, drirc, Baloo, endpoint DMA protection, benchmark effect, successful recovery or game-specific overrides.

**Silent service results in isolation [high].** Re-run on the 7.311.0 bodies with identical supplied states in both service probes (§10c). Only the indicated service branch is scored.

| Example | Silent service result | Full service finding |
|---|---|---|
| Implied resolved enabled but inactive | 0 | FAIL |
| NetworkManager unit absent | 0 with a log record | WARN |
| nftables unit absent | 10 | WARN |
| nftables enabled but failed, live input drop and IPv4 ping present | 0 | WARN |
| Live input drop present but IPv4 ping missing | 0 | WARN |
| nftables input probe loses sudo | 3 without earlier drift | WARN |

**Totals for A3.** `_verify_summary` (V1010–1022) reports each section. `_ry_verify_all` (V2891–2913) combines the counts and includes startup observations when applicable.

### 9d. Isolated verification cases

[high] Thirty synthetic cases gave these outcomes on both the 7.310.0 and 7.311.0 bodies under the five fish versions in §10c. The checks used the pinned function bodies in memory with controlled inputs, simplified message collectors and stand-ins for external readers or phases.

| Cases | Function and inputs | Observed outcome |
|---:|---|---|
| 1 | `_vrkm_module_params`, shipped array and recording readback helpers | Nine calls. Four exact, three boolean, one bracketed policy and the watchdog. |
| 5 | `_vrk_param_rejects`, synthetic timestamped boot records followed by managed IOMMU rejection, option quoting active, filesystem-style complaint, raw split-lock option with splash, raw option alone | FAIL, WARN, ignored complaint, raw plus unrelated INFO, raw INFO plus clean scan. |
| 3 | `_vre_swap`, empty list, swapfile only, zram only with the xswap branch excluded | WARN, INFO, OK. |
| 3 | `_vre_envvars`, `MANGOHUD` missing, zero or one | WARN, FAIL, OK. |
| 3 | `_vrsv_wifi_powersave`, no result, off or on with expected value 2 | INFO, OK, WARN. |
| 5 | `_vrsv_live_conf`, logind unreadable, ignore or poweroff, then active resolved with both properties yes or no | INFO, OK, WARN, two WARN, two OK for resolved. |
| 6 | `_vsc_check_one`, matching content, changed content, equal strings with different recorded sizes, sudo lapse, symlink, unreadable | OK, mismatch, mismatch despite equal diagnostic hashes, WARN with helper return 2, FAIL, FAIL. |
| 4 | `_ry_do_check`, supplied file and command-line phase results after bypassing external prerequisites in the test only | Clean 0, inconclusive 3, drift 10, drift followed by failed probe 10. |

<a id="reproduction"></a>

## 10. Reproduction and test boundaries

### 10a. Inputs, isolating the generators and measuring bytes

[high] The 7.310.0 and 7.311.0 files were fetched by commit and matched their Git blob IDs. No evidence archive came with this edition's inputs, so its fixtures were rebuilt from the descriptions in §§9–10. They are not part of this repository. Every script passed a fish syntax check.

1. Work as a normal user. Use a private empty directory, a clean environment and fish with startup configuration disabled. Confirm the exact SHA-256 of the **copy being read** against §0b. A different revision requires fresh review before extracting any functions.
2. Extract only the reviewed declarations, destination lists, validation functions, content generators, key/dispatch helpers, hook declarations and hook-order checker. Do not source the whole script, strip its guard, emulate a full deployment or shadow `exit`. The fixture replaces error reporting and teardown with a visible diagnostic and the requested exit code. It never calls the deployment hooks.
3. Set `_ROOT_UUID` globally to `12345678-1234-1234-1234-123456789abc` in the isolated process. Call the installer's five or the verifier's three `_ir_validate_*` functions unchanged. Inspect stderr. Normal validations return 0.
4. Evaluate the values as fish arrays. Keep declaration order, spelling and array lengths. Normalize only the temporary home prefix and process IDs in cleanup globs. Within the embedded configuration the installer holds 47 constants and the verifier 43. All 42 shared ones are equal. Among all top-level constants only `VERSION` changed since 7.310.0, and both scripts added `SYSTEMD_COLORS`.
5. Iterate `SYSTEM_DESTINATIONS` then `USER_DESTINATIONS`. Resolve each generator with `_content_fn_for` and render with `_ry_get_file_content` into a file. Record nonzero status before doing anything else. Reject missing, empty or duplicate files. Name each file exactly after its generator, such as `_content_HOME_.config_MangoHud_MangoHud.conf`, because the manifest digest covers the names. A command substitution that trims trailing newlines invalidates a byte comparison.
6. Compare each installer body against its verifier counterpart, all 18 old bodies against the old §8e blocks and all new ones against this edition's blocks. Compare **content**, even when the size matches.

| Digest method | 7.302.0 | 7.310.0 | 7.311.0 |
|---|---|---|---|
| SHA-256 of the sorted manifest | `b30d856bfa0582a2a3e749e79dead57fcf8b374e25d3a6f806210ce5bddfb52f` | `efa35485bd920440d8c459da9608dc2ec3292e837709521d97782a0be390a420` | `7fef0e02680e825f7ab9a733aa03e60db347380f13f55639f03631fa09e5c579` |
| SHA-256 of the deployment-order byte stream | `9964a414979aaa65387540d47a3ec27c77e141b7fd00781efa475ed47e510051` | `48326246ebd711abaad92f615bed41c5d84bb3eaf945494d41b41240496e1019` | `89ac55f0584dcf7e199c6992565c47a7d9bec1ec19dab7c9cb64a183ff85888f` |

The manifest sorts **generator names** under the C locale, hashes each file with its bare name, and joins lowercase hex, two spaces, the name and LF. The byte stream has no extra separators.

### 10b. Reproduction commands

This block needs only the two trusted local clones at the paths below. The pinned objects must exist locally. It copies the profile constants and content generators out of each pinned script, renders the 18 files with the fixture UUID and prints both digests. No branch switch, upload, installation, privileged operation or live verifier run is needed. It creates one private temporary directory. Compare with the 7.311.0 column above. With the 7.310.0 commits the same block prints the 7.310.0 column.

```fish
begin
    set -l work (mktemp --directory)
    set -l take '
        fn { print; if (/^end/) fn = 0; next }
        /^# ── EMBEDDED CONFIG: DESTINATIONS/ { region = 1 }
        /^# ── RUNTIME INIT/ { region = 0 }
        more || /^set -g EXIT_/ || (region && /^set -g /) { print; more = /\\\\$/; next }
        /^function (_content_[^ ]*|_ry_get_file_content|_dst_key|_json_str|_jsonl_write|_log) / { print; fn = !/; end( #.*)?$/ }'
    set -l render '
        set -g HOME /home/fixture
        set -g _ROOT_UUID 12345678-1234-1234-1234-123456789abc
        source $argv[1]; and mkdir $argv[2]; or exit 1
        for dst in $SYSTEM_DESTINATIONS $USER_DESTINATIONS
            set -a names (_content_fn_for $dst)
            _ry_get_file_content $dst > $argv[2]/$names[-1]; or exit 1
        end
        cd $argv[2]
        printf "%s files, %s bytes\n" (count $names) (cat $names | wc -c | string trim)
        printf "manifest %s\n" (sha256sum (printf "%s\n" $names | env LC_ALL=C sort) | sha256sum | string sub --length 64)
        printf "stream   %s\n" (cat $names | sha256sum | string sub --length 64)'
    for pin in ry-install:484f3d16459c77a0d9546f2469a4f93037932c33 ry-verify:373f440c1b13bb6f45f3b322ec27a4906115c5b5
        set -l p (string split : $pin)
        git -C "$HOME/src/$p[1]" show $p[2]:$p[1].fish | awk "$take" > "$work/$p[1].fish"
        echo "$p[1] $pipestatus"
        fish --no-config -c "$render" "$work/$p[1].fish" "$work/$p[1]"
    end
    diff --recursive "$work/ry-install" "$work/ry-verify"; and echo 'both scripts render the same files'
end
```

Inspect any difference or nonzero result from the final comparison.

### 10c. Test inventory and exceptions

| Scope | Result for both releases, identical under all five fish versions | Excluded from the result |
|---|---|---|
| Each interpreter | 18 files from each script, plus the §10b block from fresh clones. All digests match §10a. | Production preflight, actual system writes and signal cleanup |
| Negative controls | Five cases per script. The shipped arrays returned 0. One extra environment member, an overlapping package and an invalid NetworkManager word produced 3. A missing fixture UUID produced generator return 12. Nine profile-value cases per script. The shipped list and a well-formed wrong value passed. Seven malformed values (§8a) passed this check in 7.310.0 and exit 3 in 7.311.0. | Real logs and the full process |
| Hook ordering | The installer's check counted 0 errors for the shipped order, 2 with `sd-vconsole` moved before `systemd` and 4 with the two swapped. | Hook installation and generated initramfs contents |
| Root-layout fixtures | Nine layouts × six calls = 54 per release: full install, four single-file paths and the V warning helper. 7.311.0 differs only for an unresolved `/dev/mapper` name, now refused or warned. An unresolved LVM link and a source outside `/dev` still pass. | Other gates, including a missing UUID which can stop earlier |
| Entry membership fixtures | Eight cases. Ordinary, duplicated, conflicting, wrong-root, no-root and second-root examples passed the **specific** V options check. A missing kernel option and a set with only fallback entries failed it. | File ownership, image integrity, actual selection and boot success |
| Supplemental §7b screen | 18 synthetic entry files, including CR, LF, CRLF, uppercase extensions, split option lines, fallback, missing, conflicting or second roots, repeated options and excluded files. Same output under gawk and mawk. The test used local paths and a simulated mounted root. | It is outside the verifier and cannot identify the actual selected entry. |
| Single-file installer paths | 30 cases across unchanged destinations, preflight refusals, writes and hook failures, plus seven of post-write verification and recovery. Before hook dispatch an unmanaged target returned 2, a gate refusal 3 and a write failure 1. 7.311.0 differs in one case, the pending apply (§8f). | Actual writes to system paths and boot regeneration |
| Service probes | 28 paired scenarios compared silent returns with full service diagnostics. Five of them, one per expected service, changed from WARN to FAIL (§9b). See §9c. | Other verifier phases, actual service changes and privileges |
| Other verifier fixtures | Thirty cases with supplied readers or phase outcomes (§9d), and six recovery-copy states. 7.311.0 differs only for symlinks at copy names, now a warning. | Real services, privileges, live reads and a complete verifier run |

The interpreters were fish 3.6.0 from Debian (3.6.0-3.1+deb12u1), 3.7.0 from Ubuntu and the fish project's own builds of 4.0.2, 4.9.3 (the version Arch shipped until 2026-12-22) and 4.10.0 (released on 2026-12-21). Those three archives have SHA-256 `ec6d4e8c93baab0904393fe376698554d4ef9b5e5aa2c63538e1185165863813`, `8f643d10ad1abb0ef7072764c01ceb5cf61b2d373fda400cf60f0bad69b7e095` and `32c1128e4d1c1549b2309bce6aeda0019ecb7edb0bd0218073a6e617e094e58f`. The table above covers 194 cases per release (10 + 18 + 3 + 54 + 8 + 37 + 28 + 36) besides the renders and the §7b screen.

**Test system [high for the behavior listed].** Both scripts at 7.311.0 also ran in a container built on 2026-12-22 from the real CachyOS and Arch packages, with systemd 262.3 and fish 4.9.3. It has no AMD GPU, Wi-Fi, vfat boot partition or desktop session, and it never booted a kernel. The 18 files were put in place by a test script, not by ry-install, and no full install ran. Its CPU name, kernel command line and root UUID were simulated, so none of this is evidence for A3. The systemd-boot row comes from a separate virtual machine, which has EFI firmware and a vfat boot partition and did start the two kernels named there. No test started Linux 7.4.0.

| Run | Result |
|---|---|
| The shipped `/etc/kernel/cmdline` and `/etc/sdboot-manage.conf` under managers 21-1, 22-1, 23-1, both 24-1 revisions and 25-1 | 17, 17, 32, 32, 32 and 32 fields per regular entry. A stale root and an empty cmdline gave the results in T4-9. |
| 25-1 with hand-written entries, missing images and a leftover subfolder | Every regeneration deleted all entries first, also with `PRESERVE_FOREIGN=yes`. A kernel without its initramfs got no entry. With every initramfs missing the manager wrote no entry and returned 1, or 0 when a leftover subfolder was present. |
| `pacman -Syu linux-cachyos-lts` beside `linux-cachyos` 7.3.9-1 | The package hook deleted four hand-written entries and wrote one 32-field entry per kernel, as A5 expects. Both copy commands of A5 worked on a directory that only root can read. |
| The same command with `linux-cachyos` 7.4.0-1 and LTS 6.18.69-1 in the repository | 7.4.0-1 replaced 7.3.9-1 and LTS was added. Each got its images and one 32-field entry. The hand-written entries were deleted again. |
| systemd-boot 262.3 with EFI firmware, the profile's `loader.conf` and the generic builds of `linux-cachyos` 7.3.9-1 and LTS 6.18.68-1 | The menu stayed hidden until `bootctl set-timeout 10`, then showed at every start until `bootctl set-timeout ""`. A one-time boot of LTS returned to `linux-cachyos`. A choice in the menu was remembered. Space opened the hidden menu. When the initramfs of `linux-cachyos` was damaged, the menu led back to LTS. |
| Both scripts in 28 usage, entry-guard and gate cases | The exit codes in §8g |
| ry-verify on one deployment | `--check` returned 0 while `--verify` counted nine FAILs. An active but disabled unit and a changed file each made `--check` return 10. |
| `ry-install.fish --install-file /etc/nftables.conf` over the 7.310.0 file | Exit 0, matching bytes and an unrelated live table gone (§6a) |
| Every command block from §0d to §7h | The packaged tools accept every option, and each block also ends cleanly without the hardware. The container does not let `turbostat` run. |

Use `^function ` at column zero to count definitions. For shared names, compare the exact text including the header, description and comments within the definition, ending at its inline terminator or matching column-zero `end`.

### 10d. Publication checks

Check headings outside fenced blocks, every local target, the complete identifier lists, command syntax, table column counts and the integrity of every generated body. Compare metadata and version references across the three documents. Confirm that the archive holds every published file and that each one matches the working tree.

<a id="contract"></a>

## 11. Scope and review contract

### 11a. Boundaries

This audit and its verification procedures cover the Beelink GTR9 Pro profile in §0, including the three managed user paths, the boot path, independent recovery requirements, the installer/verifier pair and title-specific test gates. Unrelated dotfiles, editors, credentials, general backup strategy, other operating systems, multi-user deployments, laptops, UKIs and firmware flashing are outside scope.

Keep the deliberate decisions in T5 visible. Preserve closed questions with the reason and evidence that could reopen them.

### 11b. What every revision must deliver

1. Record the full commit IDs, available source and archive hashes, version strings, relevant source dates and actual local evidence. Separate current observations, historical reports and unresolved items. Inspect each script and both sets of docs. Date a change by the upload that shows it, not by a changelog entry that covers several releases.
2. Return the findings matrix grouped by T0–T5, with the columns used in §2. Use KEEP, TUNE, FIX or UNCERTAIN. Rate impact and risk independently. Preserve the ordered exposure review and a verdict per tier plus overall. FAIL means a demonstrated blocking defect. Do not claim deployment success from a documentation review.
3. For every FIX or TUNE identify the values before and after, the owning code in both scripts, global or function, operational tier, reconciliation class, verifier coverage and the residual gap. Include the count literal in every affected script and byte consequences even when zero. For a new path include its mode, scope, backup, apply and removal behavior.
4. Re-evaluate counts and ordered arrays under fish, render both sides and compare complete content. Exercise controls with visible diagnostics. Check both full and silent verification paths wherever applicable.
5. Return the complete gaming matrix and rate every kernel option, sysctl, variable and configuration file against a current source (§4g). Cover the mechanism, source, gate, effect or `not_determinable`, tier and next measurement. Measure as §3d describes, with the fixed refresh and the current route. A source finding can retire a mechanism without producing a benchmark.
6. Track differing upstream versions by channel and date. For code behavior, contemporary source outranks an older issue report. For deployment state, local measurement outranks both. Correct the current edition and preserve the historical changelog.
7. Repeat the review after assembly. Run the fixtures and the §10d checks, and inspect the rendered tables and references.

### 11c. Change accounting for this edition

| Finding | Guidance in 7.310.0 r2 → current guidance | Script and verifier implications | Count and generated-byte effect |
|---|---|---|---|
| A5, G-24 | Measure pacing from a second graphics pipe → move to a kernel without it. | None. Neither script checks a kernel version. | None, 0 B. |
| T4-9 | Inspect for manager 24-1 → also look for a second root under 25-1. | I and V keep `KERNEL_PARAMS:15` and `SDBOOT_REMOVE_EXISTING=yes`. V checks membership only. | None, 0 B. |
| T4-11 | Distinguish first, rolling and absent states → also treat copies from 7.176.0–7.308.x as possibly ry-install's own content. | ry-install attempts recovery copies. ry-verify inventories them. Both keep `_RY_BACKUP_TARGETS:4`. | None, 0 B. |

The only class 1 byte change **shipped by the pair** is the nftables comment described in §1b, +56 B with no configuration directive change.

**For the next companion release [high].** These defects are recorded only. None needs a change on the machine.

- Both scripts render and require `DEFAULT_ENTRY="manual"`, which no manager from 21 to 25 acts on (I618, I1707, V1293, T4-3).
- ry-verify prints `ESP at /boot` also when `/boot` is a link to the ESP's mount point (V1265). The verdict is right.
- `_post_modprobe` understates when an image rebuild is needed (I4016, §8f).
- The installer README offers `PROTON_FSR4_UPGRADE=4.0.0`, which fails on this GPU by default (§3c). Its claim that other versions need OptiScaler is out of date (§3c).
- Both companion changelogs date the governor's return to `performance` to 7.211.0. The 7.209.0 upload already carried it (T5). They also date governor and EPP `performance` and DPM `high` to 7.130.0–7.131.1. The 7.128.0 upload already had all three.
- The comments at I637, V451 and V2177 and the ry-verify README tie the global `dynamic_epp` node to 7.1 and 7.2. 6.18 LTS has it too since 6.18.52 (T0-6).

<a id="source-register"></a>

## Sources

The primary evidence is linked beside each claim. Online checks are dated **2026-12-22** unless the text gives another date. The only evidence for the owner's earlier host observations is the record in earlier editions, such as the [7.310.0 r2 edition](https://github.com/ryanmusante/cachyos-tuning-audit/tree/6360cb000e7518cd27c9184d2d5533a8bbfcbec9). Profile decisions also appear in the companion changelogs.

**Pages not read this time.**

| Page | Result | What stands in for it |
|---|---|---|
| AMD's Ryzen AI Max+ 395 product page | HTTP 503 or a dropped connection on every route | Tom's Hardware for the power figures (G-1). The 100 °C limit rests on the 2026-12-13 reading. |
| AMD's EPYC 9005 tuning guide | Same failures, and a sign-in on the documentation site | Lenovo's guide for the same generation (G-33) |
| docs.vulkan.org and registry.khronos.org | Access refused | The specification source on Khronos's GitHub (G-7) |
| GitHub issue, pull-request, commit, release and repository pages | Not reachable from the review environment | Files, tags, commits and pull-request references read through git and raw file links, and the 2026-12-13 readings (§0d). TheRock #10703 is known only from a search index. |
| Comments on freedesktop.org issues | Require sign-in | Issue descriptions and the linked commits |
| wiki.nftables.org | A bot check instead of the pages | Gentoo and ArchWiki examples (§4e), and nft(8) (§6a) |

| Question | Evidence to use | Verification |
|---|---|---|
| What changed on GitHub? | [Installer history](https://github.com/ryanmusante/ry-install/commits/main/) and [verifier history](https://github.com/ryanmusante/ry-verify/commits/main/). | Match §0b hashes, then §10b. |
| How are entries produced? | The package in §0c, its hook and the version-specific source links in §4a. [systemd-boot](https://man.archlinux.org/man/systemd-boot.7.en) defines what the loader reads. | Identify the installed manager, effective options, selected entry and files under §§7a–b. |
| Which kernel and graphics behavior applies? | [Stable releases](https://www.kernel.org/), exact driver sources in §§3–4 and [Mesa release notes](https://docs.mesa3d.org/relnotes.html). Mesa line links use the third-party mirror `chaotic-cx/mesa-mirror`, whose cited 26.3.3 files are identical to Mesa's GitLab. The firmware links in §4d use the third-party mirror `kernelorg-mirror`, whose MES image equals the packaged one (§5b). | Distinguish the built, installed and running versions. Use §§7a, 7c–d and 7g. |
| Is a game faster? | Only matched local measurements meeting §3d can answer. | Record what §3d lists. |
