# CachyOS tuning audit for the Beelink GTR9 Pro

**7.311.0** · 22 December 2026 · Ryzen AI Max+ 395 · Radeon 8060S · gfx1151 · systemd-boot

**PASS-WITH-FIXES [high] for this documentation review.** Both scripts produce the same 18 files. Only the nftables ICMPv6 comment changed, so a firewall file deployed by 7.310.0 or earlier reads MISMATCH until it is re-deployed. No tuning value changed. Two host questions come before any tuning. Kernels 7.3.0 to 7.3.10 can hang this GPU (A5), and an open report has this chip resetting when every display powers off (A6). The review also adds seven gaming candidates and a source rating for every managed setting (§4g). Hardware health, bootability and gaming gains remain unmeasured.

> **Before any kernel change (A5 included) or entry regeneration**, check the installed boot manager, boot files, recovery copies and root device in §§7a–b and 7f. The CachyOS mirror now ships systemd-boot-manager **25-1**. Like 24-1, it can remove hand-added entries and writes the 15 profile options twice. The verifier accepts those duplicates and cannot confirm that the selected entry has the right root. Do not reboot with an unresolved boot-file error, whatever the exit code (T4-3, §8g).

| If you need to… | Start here |
|---|---|
| Review the change since the uploaded edition | [Source pins](#provenance) and [release changes](#changes) |
| Decide what to do on this computer | [Action queue](#queue), [exposure](#exposure) and [host checks](#host) |
| Test a game without changing the profile | [All 33 candidates and measurement protocol](#gaming) |
| Check a disputed claim | [Upstream evidence](#upstream), [corrections](#corrections) and [sources](#source-register) |
| Compare files or explain a verifier result | [Generated files](#reference), [coverage](#coverage) and [reproduction](#reproduction) |
| Maintain the next release | [Review contract](#contract) and [changelog](CHANGELOG.md) |

<a id="provenance"></a>

## 0. Provenance

### 0a. Scope and assumptions

- **Target [medium]** · The supplied brief describes a Zen 5 mini PC with 16 cores, 32 threads, 128 GB LPDDR5X-8000 unified memory, dual M.2 NVMe, two RTL8127 Ethernet links, MT7925 Wi-Fi, an XDNA 2 NPU, a 32 GiB graphics reservation, an 85 W BIOS policy with a 90 °C temperature limit as assumed by both companion READMEs and a BenQ PD3420Q at 3440 × 1440 and fixed 60 Hz.
- **Last deployment evidence [medium]** · The owner last reported 7.255.0 on 27 October 2026. Plain ext4, the Wi-Fi default route, two idle 10 GbE links and the router DNS policy belong to the supplied record. Each can change independently.
- **Evidence boundary [high]** · This review used the three uploaded Markdown files, the two uploaded companion archives, first-party GitHub files fetched by commit, public documentation, package contents and isolated fixtures under five fish versions (§10c). No profile installation, firmware flash, game benchmark, live verifier run or repository edit was performed.
- **Evidence rule [high]** · A configuration value, file presence, version label, generated-file match or passing check establishes only that state. An effect on behavior, latency, power or frame time needs the measurement the relevant section names. Later sections state this only where a specific trap applies.
- **Confidence** · [high] identifies a reproducible source result, direct measurement or primary reference. [medium] marks a deployment assumption, conditional inference or owner report. [low] marks weak or disputed evidence. UNCERTAIN means the available evidence cannot settle a question.

### 0b. Immutable inputs

The supplied `cachyos-tuning-audit-main.zip` (117,753 B, SHA-256 `dd597d3ac864d111d1659b87fb0fe0feb605e3fa1ad008d50bca08f72ba2e543`) carries the ZIP comment [6360cb00](https://github.com/ryanmusante/cachyos-tuning-audit/tree/6360cb000e7518cd27c9184d2d5533a8bbfcbec9), the 7.310.0 r2 edition. All three files match that commit byte for byte.

| Input | Lines | Bytes | SHA-256 |
|---|---:|---:|---|
| CHANGELOG.md | 641 | 38,725 | `7938fc49806d41a153a6f31223a751b37b93bb42abef0556ecb339e9ae809d35` |
| README.md | 91 | 9,124 | `d91ddfc9030798e16650f980725f4088fa1e48326b1f9bc07490c71cfb99d6e0` |
| cachyos-tuning-audit.md | 2,741 | 266,882 | `4245a332535989f5c3f043c30bab1be0da478598e088272b3cd5c4dbcddc0b36` |

**Companion repositories [high]** · The uploaded `ry-install-main.zip` (SHA-256 `5556145ede06d37f0920d762f15217e1bc3dd223560bebe970bcc4ff6ce5b4b4`) and `ry-verify-main.zip` (`d4943dc27264a73687da62635fcf4ed2b9f8e7b05d5fe463fbc75ec109d3c389`) carry the commits below. On 22 December 2026 both `main` branches still resolved to them. Each file was also fetched by full commit ID and matched the upload byte for byte.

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

Each archive also holds a `README.pdf` rendering of its README (ry-install 186,711 B, `153158fad9ebb512ebd984958f26955599418a38c17bd5f07f75c7f4cfddccf2`; ry-verify 89,731 B, `3bdbb47cb12ac000874ff9610024da3f0b2fb2699f9ab9273cf48b33b13c7f59`). The PDFs were not reviewed.

To recognize an older checkout, the 7.310.0 scripts are `e58b577aafa2ecd48ab529658b0cf9fd5d256a81ad97400f5ddb5c148fcd8cb0` (installer, 4,115 lines) and `a196ab77c6b7bf100d9bbe4b3a357284e4459748b10b550de042de2beaa086d8` (verifier, 3,025 lines).

I and V mark line numbers in the pinned installer and verifier. Check the local scripts with §7h. `git -C ~/src/ry-install rev-parse HEAD` and `git -C ~/src/ry-verify rev-parse HEAD` identify the checkouts but miss local edits.

### 0c. Package evidence

[high] Package archives were fetched from the [CachyOS x86_64 directory](https://mirror.cachyos.org/repo/x86_64/cachyos/) and Arch mirrors and read without installing them or executing their programs. The mirror no longer serves the two replaced packages. Their links now point to the [CachyOS archive](https://archive.cachyos.org/archive/cachyos/), whose copies match the recorded hashes.

| Package payload | Captured | SHA-256 | Inspected material |
|---|---|---|---|
| [systemd-boot-manager 25-1](https://mirror.cachyos.org/repo/x86_64/cachyos/systemd-boot-manager-25-1-any.pkg.tar.zst) | 2026-12-18 | `58f5c0e2d366813e14053e1fcfe38a3e0f6d69ec8eec4da1b6f378c6a4a6dacd` | `usr/bin/sdboot-manage` (SHA-512 prefix `b2604fba8b80`) and three hooks |
| [linux-firmware-amdgpu 1:20261124-1](https://mirror.cachyos.org/repo/x86_64/cachyos/linux-firmware-amdgpu-1%3A20261124-1-any.pkg.tar.zst) | 2026-12-18 | `ea3f6d9557ae7a7132e2c5438593a9cb02c9622961e39e21be2db7122e01a0ee` | Decompressed GC 11.5.1 images for the GPU scheduler (MES) and its kernel queue (KIQ) (§5b), and the `gc_11_5_1_pfp.bin` header (G-24) |
| [systemd-boot-manager 24-1](https://archive.cachyos.org/archive/cachyos/systemd-boot-manager-24-1-any.pkg.tar.zst) | 2026-12-13 | `c95ef4496edf7182e0c6267cf7aade182bbf300df780af8c4165fadf545a281b` | Replaced on the mirror by 25-1 |
| [cachyos-settings 1:1.4.9-1](https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-settings-1%3A1.4.9-1-any.pkg.tar.zst) | 2026-12-13 | `7d8f81e9b46e05e4aa111b195fb9994579fa341983d0bfbe1123ab24cc80f02c` | sysctl, zram generator, zram and I/O scheduler rules |
| [cachyos-gaming-applications 1.0.0-4](https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-gaming-applications-1.0.0-4-any.pkg.tar.zst) | 2026-12-13 | `fbd5958c24fb94ab56c64f207c83e15f7312aa38387e59b0a8872a91f8ce7ec9` | `.PKGINFO` directly requires gamescope, MangoHud, its 32-bit package, Steam and the gaming meta package |
| [linux-firmware-amdgpu 1:20261019-1](https://archive.cachyos.org/archive/cachyos/linux-firmware-amdgpu-1%3A20261019-1-any.pkg.tar.zst) | 2026-12-13 | `8c9a55e18580d611247208702c98f569aeb9e139b5818419908a0e1aad2d531c` | Replaced on the mirror by 1:20261124-1. Same MES and KIQ images. |
| [cachyos-gaming-meta 1:1.0.0-9](https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-gaming-meta-1%3A1.0.0-9-any.pkg.tar.zst) | 2026-12-13 | `8bf3c710afb4e830db40f681f041ec59b0d28a90a8588e388a31d6a18a0608c1` | `.PKGINFO` and `99-splitlock.conf` |
| [mkinitcpio 42.2-1](https://geo.mirror.pkgbuild.com/core/os/x86_64/mkinitcpio-42.2-1-any.pkg.tar.zst) | 2026-12-13 | `7c412bc5f45a145e11794d85d0c7945f038452a29655af4d4d433db1ae9db972` | Main config and `hook.preset` template |

**Signature evidence [high]** · The two 2026-12-18 captures returned `VALIDSIG` for [CachyOS's published fingerprint](https://wiki.cachyos.org/cachyos_basic/download/) `882DCFE48E2051D48E2562ABF3B607488DB35A47`, with the key taken from a public keyserver into an isolated key store. The six 2026-12-13 captures returned `VALIDSIG` in the previous edition: the five CachyOS packages for the same fingerprint and [mkinitcpio](https://archlinux.org/packages/core/any/mkinitcpio/) for [Lukas Fleischer in the Arch directory](https://archlinux.org/people/developers/) at `2E36D8620221482FC45CB7F2A91764759326B440`. A matching signature with a pinned key neither certifies the machine's package trust policy nor proves freshness.

### 0d. Upstream snapshot on 2026-12-22

[high] The table compares source recipes and directory listings at access time. A recipe, a mirror listing, a cached database and a booted version can all differ.

| Component | 2026-12-13 → 2026-12-22 | Source and consequence |
|---|---|---|
| Linux | 7.4-rc6 → **7.4** mainline (2026-12-20), 7.3.8 → **7.3.10** stable, **6.18.70** long-term | [Kernel archives](https://www.kernel.org/), [stable tree](https://github.com/gregkh/linux/blob/v7.3.10/Makefile), [mainline](https://github.com/torvalds/linux/blob/v7.4/Makefile). 7.4 removes the second graphics pipe that 7.3 enabled (A5). |
| linux-cachyos | 7.3.7-2 → **7.3.9-1** generic, 7.3.8-1 → **7.3.9-1** v3 and v4, 7.3.8-1 → **7.3.10-1** znver4, 7.3.8-2 → **7.4.0-1** recipe | [x86_64](https://mirror.cachyos.org/repo/x86_64/cachyos/), [v3](https://mirror.cachyos.org/repo/x86_64_v3/cachyos-v3/), [v4](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-v4/), [znver4](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/) and [PKGBUILD](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/PKGBUILD#L182-L188). 7.4.0 is on no mirror yet. Every packaged 7.3 build and `linux-cachyos-rc` 7.4.rc7-1 (7.4.rc5-2 generic) still have the pipe. `linux-cachyos-lts` 6.18.68-1, 6.18.69-1 on znver4, does not. |
| Mesa and RADV | 26.3.2 → **26.3.3** upstream (2026-12-21). `mesa` and `vulkan-radeon` **3:26.3.2-3** in all four directories, `lib32` packages 3:26.3.1-1 generic and 3:26.3.2-2 on v3 and znver4 | [Tag](https://gitlab.freedesktop.org/mesa/mesa/-/tags/mesa-26.3.3), [release notes](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/docs/relnotes/26.3.3.rst) and the listings above. [Development VERSION](https://gitlab.freedesktop.org/mesa/mesa/-/raw/main/VERSION) reads 27.0.0-devel. 26.3.3 fixes the Anti-Lag pacer (G-27). The generic `lib32-vulkan-radeon` still links a library that current repositories no longer ship (§7g). |
| Firmware | Tag **20261124** unchanged. Generic `linux-firmware-amdgpu` 1:20261019-1 → **1:20261124-1** | [Upstream tags](https://gitlab.com/kernel-firmware/linux-firmware/-/tags) and generic mirror. Same GC 11.5.1 MES image (A4). The tag replaced the MT7925 build questioned in G-8. |
| Boot components | 24-1 → **25-1**. Arch core **mkinitcpio 42.2-1** unchanged, **systemd 262.3-1** | [Boot recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/PKGBUILD), [mkinitcpio](https://archlinux.org/packages/core/any/mkinitcpio/) and [systemd](https://archlinux.org/packages/core/x86_64/systemd/). See T4-9. Upstream tagged [systemd 263](https://github.com/systemd/systemd/blob/v263/NEWS) on 17 December. Its notes change no setting the profile writes. |
| cachyos-settings | **1:1.4.9-1** unchanged | Generic mirror and [recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/cachyos-settings/PKGBUILD). |
| Gaming packages | `cachyos-gaming-applications` **1.0.0-4** and `cachyos-gaming-meta` **1:1.0.0-9** unchanged. `gamescope` **3.17.0-1**, znver4 3.17.1-1 → **3.17.3-2** | Generic index for both metapackages. The [meta recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/cachyos-gaming-meta/PKGBUILD) is **1:1.0.0-10**. |
| proton-cachyos | Native and SLR 1:11.0.20261015-1 → **1:11.0.20261204-1** | [SLR implementation](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton) and [changelog](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/CHANGELOG.md#L1-L7). |
| Runtime libraries | DXVK **3.2.1**, vkd3d-proton **3.2**, MangoHud **0.8.4**, GTK 4.24.1 → **4.24.2** | [DXVK](https://github.com/doitsujin/dxvk/releases/tag/v3.2.1), [vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton/releases/tag/v3.2), [MangoHud](https://github.com/flightlessmango/MangoHud/releases/tag/v0.8.4) with [0.8.5-rc1](https://github.com/flightlessmango/MangoHud/releases/tag/v0.8.5-rc1) tagged, [GTK](https://archlinux.org/packages/extra/x86_64/gtk4/). |
| Trackers read directly | drm/amd [#6107](https://gitlab.freedesktop.org/drm/amd/-/work_items/6107) closed. [#6342](https://gitlab.freedesktop.org/drm/amd/-/work_items/6342), [#6293](https://gitlab.freedesktop.org/drm/amd/-/work_items/6293), [#6089](https://gitlab.freedesktop.org/drm/amd/-/work_items/6089), [#6299](https://gitlab.freedesktop.org/drm/amd/-/work_items/6299), [#6143](https://gitlab.freedesktop.org/drm/amd/-/work_items/6143), [#6164](https://gitlab.freedesktop.org/drm/amd/-/work_items/6164), [#4867](https://gitlab.freedesktop.org/drm/amd/-/work_items/4867), [#5481](https://gitlab.freedesktop.org/drm/amd/-/work_items/5481) open. Mesa [#16943](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16943), [#17321](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17321), [#17243](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17243), [#16492](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16492) open | All 44 open drm/amd issues labelled Strix Halo were listed. A5, A6, T5, §3 and §7d cite the ones used. #6143 shows the A5 log on 7.3.3. |
| Trackers last read on 2026-12-13 | [MangoHud #1794](https://github.com/flightlessmango/MangoHud/issues/1794) and [systemd #33579](https://github.com/systemd/systemd/issues/33579) open, [systemd #37079](https://github.com/systemd/systemd/pull/37079) a draft, [systemd #33973](https://github.com/systemd/systemd/issues/33973) and [ROCm #6165](https://github.com/ROCm/legacy-rocm-build/issues/6165) closed | The merge reference of #37079 still exists, so it is unmerged. |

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

[high] All five fish versions in §10c evaluated both 7.311.0 scripts. The 7.310.0 pair reproduced every figure the previous edition published.

| Measure | 7.310.0 | 7.311.0 | Significance |
|---|---:|---:|---|
| Source lines, install / verify | 4,115 / 3,025 | 4,147 / 3,065 | +32 / +40 |
| Source bytes, combined | 580,486 | 599,229 | +18,743 |
| Function declarations | 260 / 199 | 261 / 201 | Both add `sudo`. V adds `_ry_bounded`. No names removed. 51 bodies changed in each script. |
| Shared function names | 82 | 83 | 62 equal and 21 different. `sudo` is identical. `_dc_kill_children` now differs. |
| Verification function group | 83 | 83 | Same names and prefix counts (§9). |
| Length checks | 22 / 18 | 22 / 18 | Same literals. |
| Managed files | 15 + 3 | 15 + 3 | Same order and destination paths |
| Generated bytes | 6,258 | 6,314 | nftables +56. All other files unchanged. |
| User environment / sysctl / kernel tokens | 12 / 9 / 15 | 12 / 9 / 15 | Same ordered values |
| Governor / EPP / DPM | `powersave` / `performance` / `high` | Same | Policy intent only. |
| Full installer dependencies | 42 required + 7 optional | Same | V now also needs `timeout` (§1b). |
| Main argument banner | 3,992 / 2,944 | 4,024 / 2,984 | Historical locator only. |

The upload-by-upload history for 7.302.0 → 7.310.0 stays in the [previous edition](https://github.com/ryanmusante/cachyos-tuning-audit/blob/6360cb000e7518cd27c9184d2d5533a8bbfcbec9/cachyos-tuning-audit.md#changes) and the [changelog](CHANGELOG.md).

### 1b. Operational changes in 7.311.0

[high] Each row was confirmed in the 7.311.0 source, and the layout, value, copy, owed-apply and enablement rows were also run on both releases (§10c). The [installer changelog](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/CHANGELOG.md) and [verifier changelog](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/CHANGELOG.md) list the rest, mostly messages, README text and log keys.

| Change | Script | New behavior | See also |
|---|---|---|---|
| Entry guard | I, V | A top-level `eval` from another fish file exits 1. An inherited short `fish_read_limit` no longer defeats the guard (L5). | §8g |
| Privilege | I, V | Every privileged call runs sudo(8), never a user function or alias (I112, V121). | §8g |
| State directory | I, V | A `~/ry-install` owned or linked by another user exits 3 (I212, V219). A `HOME` that ends in a space no longer moves the state tree or exits 3 (I206, V211). | §8g |
| Profile values | I, V | An empty or malformed `ENV_VARS` value exits 3. A control character there or in `SYSCTL_VALUES` is refused at startup and named (I802–807, V579–584). ry-install already exited 3 on one later in the run. | §8a |
| Root layout | I, V | A dm or md source that `realpath` cannot resolve, or a `/dev/mapper` node that is no symlink, is judged by its name. I refuses with 3, V warns (I687–718, V494–511). | T4-10, §8g |
| ESP lookup | I, V | `bootctl` runs without exported `SYSTEMD_ESP_PATH` and related overrides, so a stale variable cannot satisfy the gate (I3093, V2943). | T4-3 |
| Colored output | I, V | `SYSTEMD_COLORS` is pinned to 0 (I185, V195). An inherited 1 made the installer exit 3 on an unreadable systemd version. In V it hid some orphan masks and read single-quoted loader values as MISSING. | — |
| Preflight verdict | I | Low disk, a missing expected tool or an unknown module now shows as WARN and PASS-WITH-WARNINGS. A missing `amdgpu` module still exits 3 (I1690–1694). | — |
| Failed download | I | Three more pacman download errors count as nothing committed (I2361). If a `-Syyu` retry then passes, the `-Syu` row reads PASS instead of WARN, though one warning is still printed and counted (I2417, I2433). A failed retry still ends with DO NOT REBOOT and exit 4. | §8g |
| Failed seed | I | Without a snapshot, `mkinitcpio.conf` is held for that run and `DEPLOY_HELD` names it (I2490, I2521). | §8g |
| Package removal | I | `PKGS_DEL` removal waits for a confirmed explicit mark and logs `PKG_REMOVE_HELD_EXPLICIT` (I2761). | §8g |
| Recovery copy | I | A failed `.ry.orig` seed keeps the older `.ry.bak` and logs `BACKUP_KEPT` (I2019). A failed restore counts once. | T4-11 |
| Single-file runs | I | `--install-file` re-runs a recorded apply on unchanged bytes (I3734). A sudo lapse at the ESP gate has its own log key, `INSTALL_FILE_ESP_LAYOUT_LAPSE` (I3719). | §§8f, 8g |
| Interrupted steps | I | A `sysctl --system` cut short reads `did not run or finish` and logs `POST_SYSCTL_APPLY_NORUN` (I3852). After a udev check without a verdict, the retry hint adds the rule reload and device trigger (I3986). | — |
| Time limits | I, V | V needs `timeout` with `--foreground` and `--kill-after`, else exit 3 (V202). Its user-manager, `pactl` and `nmcli` calls stop after 5 s (V2925), as does I's user-bus probe (I2181). `RY_RUN_TIMEOUT` is capped only above 2,147,483,647 (I1402). | §§8g, 9b |
| Cleanup and locks | I | The exit sweep spares untracked temporary files in system directories until ten minutes after their last change (I283–294). Taking over a dead lock claim is now logged as `LOCK_CLAIM_SUPERSEDE` (I392). | — |
| Service enablement | V | An expected service that is active but not enabled is FAIL and exit 1, matching `--check` (V2290, V2340, V2344, V2372). An active resolved in another enablement state still only warns (V2361). | §9b |
| mkinitcpio arrays | V | An array bash would read otherwise is FAIL (V1349). | §9a |
| Stale kernel entry | V | The hint is now `sudo sdboot-manage gen` (V1456). It also deletes hand-written entries. | §9a, T4-3 |
| Recovery hints | I, V | In V a masked nftables gets unmask plus `enable --now` (V2301, V2335), a new logind file gets `systemctl kill -s HUP` instead of a reboot (V2530), and missing kernel tokens point to `/etc/kernel/cmdline` before `LINUX_OPTIONS` (V1430). In I the log's manual step after a FAIL that is not boot-critical says to re-run before the reboot (I3620). | — |
| Copy names | V | A symlink is no copy and warns (V1824). | T4-11 |
| Stray files | V | `Package ownership unread` warns when no owner can be read (V1875). A link to a directory is no longer listed (V1861). | T4-5 |
| Unreadable inputs | V | A FIFO or directory at `/etc/fstab` warns `not a regular file` (V2613–2620, V2645–2650). The FAIL for a non-regular NetworkManager file now covers hidden `conf.d` names and a FIFO at `nm-system-settings.conf` (V2409–2414). An unanswered radio query warns. | §9b |
| resolved and sysctl rows | V | Without `resolved.conf.d` a lapsed sudo cache no longer warns (V2351). A leading `-` on a sysctl key is ignored, as sysctl.d does (V1521, V2594). | §§9a, 9b |
| User units | V | A missing PowerDevil unit skips only its own row (V2554). | §9b |
| Bluetooth audio | V | If `is-active` gives no verdict on the audio service, the row warns. Only exported `PULSE_*` values count (V2742). | §§7g, 9b |
| vfat boot directory | V | `/boot/loader` gets the parent check, and a failure names the fstab options (V2862). | §§7a, 9b |

**Generated difference [high]** · Both scripts reword the ICMPv6 comment in `/etc/nftables.conf`. The accepted ICMPv6 and IPv4 type sets are unchanged. A file deployed by 7.310.0 or earlier reads MISMATCH under 7.311.0 ry-verify until it is re-deployed. Diff that file before attributing a mismatch to a policy change. To clear only that, first bring both checkouts to 7.311.0 and check them with §7h. Then run `fish --no-config ~/src/ry-install/ry-install.fish --install-file /etc/nftables.conf`, which restarts nftables and flushes the live ruleset (§6a). A run without arguments also runs `pacman -Syu` and regenerates every boot entry, so settle A5 and T4-3 before one.

### 1c. Retired questions and reversals

[medium] Dates before 7.302.0 come from earlier editions and the two companion changelogs. Each disposition was rechecked against the 7.311.0 sources. Other closed questions are listed under their IDs in §§2 and 3.

| Area | Historical point | Disposition at the current pin |
|---|---|---|
| Firewall and DNS | 7.137.0, 7.147.0–7.148.0 | No Remote Play port set, host DNS server list, forced DoT or DNSSEC policy. mDNS and LLMNR disabled. |
| Preemption and compression | 7.139.0 r2, 7.140.0, 7.158.0 | No `preempt=` token. Explicit zstd `-3`. Neither `-T0` nor `-1` ships. |
| zram | 7.171.0 | No profile swappiness override. |
| HUD and fsck | 7.195.0, 7.198.0, 7.232.0 | CPU stats on, CPU temperature commented, 21 directives, `fsck.mode=force`. |
| Verifier and firewall | 7.195.1–7.198.0 | NMI watchdog tracked via sysctl. Silent check has separate drift rules. UFW handoff gated. |
| Input and audio | 7.220.0–7.256.0 | Keychron list, P2P exclusion, JACK provider, Xbox rule and four Bluetooth roles survive. Soft-mixer file retired. |
| Detection | 7.233.0–7.266.0 | IPv4 ping assertion narrowed. Hook ordering in I. V has no `--report`. |

<a id="queue"></a>

## 2. Action queue and findings

**Read the running kernel and check the boot path before anything else.** Kernels 7.3.0 to 7.3.10 can hang this GPU (A5). An open report also has this chip resetting when every display powers off (A6). With the two unmodified 7.311.0 inputs and a matching root UUID, systemd-boot-manager 25-1 gives a regular entry **32 fields**, including **two copies of each of the 15 profile tokens**. Regeneration can also delete hand-written entries. Identify the installed manager, the root device and the files that would be replaced, then inspect the recovery copies (T4-3, T4-9 to T4-11).

### Findings matrix

Impact rates the consequence of getting the finding wrong. Risk rates the proposed **read, preservation step or documentation correction**. Boot edits, firewall reloads and reboot tests have much higher consequences and are not rated. A5 is the exception, because its action is a kernel change.

I and V identify line numbers in [ry-install 7.311.0](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish) and [ry-verify 7.311.0](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish).

```text
┌──────────┬────────────────┬───────────┬───────────────────────┬────────┬──────┬───────────┐
│ ITEM     │ CURRENT        │ CALL      │ RECOMMENDED           │ IMPACT │ RISK │ EVIDENCE  │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T0-1–8   │ Earlier host   │ KEEP      │ Retain dated readings │ Med    │ Low  │ T0 table  │
│ A1       │ ASPM read      │ KEEP      │ Use as history        │ Low    │ Low  │ T0-2      │
│ A2       │ Proton unknown │ UNCERTAIN │ Match build to game   │ Med    │ Low  │ G-14      │
│ A3       │ 7.203.0 only   │ UNCERTAIN │ Collect fresh result  │ High   │ Low  │ §7, §9    │
│ A4       │ MES 0x92       │ UNCERTAIN │ Pair with package     │ Med    │ Low  │ §4, §7    │
│ A5       │ 7.3 gfx pipe 1 │ FIX       │ Move off 7.3.0–7.3.10 │ High   │ High │ G-24, §7d │
│ A6       │ Display sleep  │ UNCERTAIN │ Check reset reason    │ High   │ Low  │ §7d       │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T1-1     │ HUD 21 active  │ KEEP      │ Check live telemetry  │ Low    │ Low  │ V1611     │
│ T1-2,3,5 │ Closed         │ KEEP      │ No global additions   │ Low    │ Low  │ V456,1611 │
│ T1-4     │ No user copy   │ KEEP      │ Save custom files     │ High   │ Low  │ I2111     │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T2-1,6–8 │ Closed         │ KEEP      │ Preserve scope        │ Med    │ Low  │ §9        │
│ T2-2     │ Invalid first  │ KEEP      │ Inspect full ruleset  │ Med    │ Low  │ V1554     │
│ T2-3     │ RAPL private   │ KEEP      │ Keep mode restricted  │ Med    │ Low  │ T0-4      │
│ T2-4     │ P-State active │ KEEP      │ Check runtime state   │ Med    │ Low  │ V2151     │
│ T2-5     │ Vendor zram    │ UNCERTAIN │ Read live sysctl      │ Med    │ Low  │ V2684     │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T3-1     │ C-state cap 1  │ KEEP      │ Check idle driver     │ Med    │ Low  │ T0-1      │
│ T3-2,5   │ Closed         │ KEEP      │ Leave absent          │ Med    │ Low  │ I619      │
│ T3-3     │ force + yes    │ KEEP      │ Read fsck journal     │ High   │ Low  │ T0-3      │
│ T3-4     │ ASPM controls  │ KEEP      │ Read link state       │ Med    │ Low  │ T0-2      │
│ T3-6     │ 15 parameters  │ KEEP      │ Compare both inputs   │ High   │ Low  │ T4-9      │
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
│ T5       │ Owner choices  │ KEEP      │ Respect scope         │ High   │ Low  │ I617–660  │
└──────────┴────────────────┴───────────┴───────────────────────┴────────┴──────┴───────────┘
```

**Overall documentation verdict — PASS-WITH-FIXES.** The three FIX rows change zero configuration values, array lengths, count assertions, generators or managed bytes in either script. No tuning value needs to change on these findings. The host has no verdict for 7.311.0.

### T0 — Historical measurements and open reads · PASS-WITH-FIXES

Eight observations from the 7.158.0 edition, as supplied [medium].

| ID | Returned observation | Evidence limit |
|---|---|---|
| T0-1 | Two idle samples. Package 21.33 / 21.69 W, cores 3.93 / 4.20 W, Busy% 0.13 / 0.24. | Reference for matched idle tests only. |
| T0-2 | Every inspected PCIe link showed `ASPM Disabled`, including links advertising L0s/L1 and L1 substate capability. | Confirms link state at capture. The incremental effect of each ASPM control is unmeasured. |
| T0-3 | Root filesystem was ext4. | An ext4 filesystem can sit above encryption, LVM or RAID. Confirm its backing device for T4-10. |
| T0-4 | One labelled k10temp channel, Tctl on `temp1_input`. No Tdie or Tccd label. `energy_uj` mode 0400. | Identify the source of each HUD metric separately. |
| T0-5 | Two reads at roughly twofold traffic separation. Zero drops and squeezes on all 32 CPUs. | Reassess only on representative load, especially after a route change. |
| T0-6 | Global `dynamic_epp` read disabled, per-CPU EPP read `performance`. | The global node is version-dependent. |
| T0-7 | Four `.ry.bak` and two `.ry.orig` files. | The 2026-09-17 run left no `.ry.bak`, and no `.ry.orig` remained in `/etc` by 2026-10-02. |
| T0-8 | Foreign `resolv.conf` mode, both 10 GbE links down, default route through `wlan0`. | Re-read the route for any comparison with G-8. |

**T0-6 [high].** Linux 7.3.10 expresses dynamic EPP as a preference (§4b). V2151–2179 checks the exposed driver, governor and EPP values and also tries the older 7.1–7.2 global switch. Linux 7.4 adds per-SoC EPP numbers for [five Zen 6 client models](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.c#L169-L198) only. On this CPU `performance` still programs 0.

| Advisory | Status | Next useful evidence |
|---|---|---|
| A1 | Answered by T0-2 | Revisit if firmware, kernel or PCI topology changes. |
| A2 | Open | Record the installed proton-cachyos build and the compatibility tool actually selected for the title. See G-14. |
| A3 | Open for this pair | The 7.203.0 run on 2026-09-17 returned 295 OK (211 static + 84 runtime), zero FAIL, WARN and GEN_FAIL, 17/17 matches and zero reported parser rejections. The last reported deploy was 7.255.0 on 2026-10-27 with no follow-up baseline. Collect a new result after the intended deploy, reboot and graphical login. |
| A4 | Open | MES 0x91 and KIQ 0x75 on 2026-08-14, then MES 0x92 on 2026-09-30 with no package record. Take the next reading as §7d describes. The current GC 11.5.1 MES image encodes 0x96 (§5b). |
| A5 | Open | Linux 7.3 enabled a second graphics pipe on GFX11 APUs. On this same GPU, users report `ring gfx_0.x.0 timeout`, an unresponsive MES and a MODE2 reset in games and KWin ([drm/amd #6107](https://gitlab.freedesktop.org/drm/amd/-/work_items/6107), closed by the fix). Linux 7.4 [removes the pipe](https://git.kernel.org/linus/8125240b6d69c975c3112c56f1c4704215c4f19b). 7.3.10 still enables it. The [7.3.11-rc1 review patch](https://cdn.kernel.org/pub/linux/kernel/v7.x/stable-review/patch-7.3.11-rc1.xz) of 21 December carries the fix. Move to 7.4.0 or later, or to 7.3.11 once it is released and packaged. 6.18 LTS never enabled the pipe, but it is not proven free of this hang. The same log was reported on [6.18.4](https://gitlab.freedesktop.org/drm/amd/-/work_items/4867) and on [7.1.3 with MES `0x88`](https://gitlab.freedesktop.org/drm/amd/-/work_items/5481). 6.18 LTS also lacks the L3-aware scheduling added in 7.2 (G-16). [#6164](https://gitlab.freedesktop.org/drm/amd/-/work_items/6164) hung with MES `0x88`, `0x92` and `0x96` and with the GPU level at `high`, so neither a firmware update nor this profile prevents it. Follow the steps below even without a hang. Classify one that has already happened by kernel and firmware (§7d, G-24). |
| A6 | Open | [drm/amd #6342](https://gitlab.freedesktop.org/drm/amd/-/work_items/6342), opened on 2026-12-21, has an AI Max+ 395 desktop hard-resetting about two seconds after every display powers off, on 7.3.6 to 7.3.10. The next boot logs reset reason `0x08000800`. Linux allows the deepest display idle state on this engine [only while no display is enabled](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_dmub.c#L451-L470), the same from 6.18 to 7.4. With sleep masked by the pair, a blanked screen is this machine's idle state. Search every recorded boot for that reset reason with the last command in §7d. If it appears and the screen had blanked just before that reset, set KDE's Turn off screen option to Never and avoid every other way of switching all displays off. A longer delay is not enough, because a [locked session](https://github.com/KDE/powerdevil/blob/v6.8.4/PowerDevilProfileSettings.kcfg#L64-L66) still blanks after 60 seconds by default. The reported workaround `amdgpu.dcdebugmask=0x800` would be a 16th kernel parameter in both scripts and is not proposed without that evidence. The report also cites the same symptom and workaround on an AI Max 385. Its author used two displays and has not tested one. [#5581](https://gitlab.freedesktop.org/drm/amd/-/work_items/5581) uses the same switch against a different freeze. |

**A5 step by step [high for the loader's behavior].** These steps apply if `uname -r` shows 7.3.0 to 7.3.10 or a 7.4 release candidate. On 2026-12-22 `linux-cachyos-lts` is the only maintained CachyOS kernel package without the second pipe. Its 6.18 source supports this machine's Wi-Fi, Ethernet and NPU and every kernel option in the profile. When `linux-cachyos` 7.4.0 reaches your repository, a normal upgrade also fixes this, but it leaves no older kernel to fall back on.

1. Run §7a, §7b and the recovery-copy list in §7f. Copy hand-written entries from `/boot/loader/entries` to your home directory. `/boot` needs at least 200 MiB free, the installer's own stop limit (§8c).
2. Leave `linux-cachyos` installed, close games and run `sudo pacman -Syu linux-cachyos-lts`, best from a text console (Ctrl+Alt+F3), because a KWin hang can end the desktop session and its terminal. Keep the screen on until it finishes (A6), because the package hook deletes and rewrites the boot entries. The same upgrade can move `linux-cachyos` to a newer 7.3 build, so the fallback may be one you have not booted yet.
3. Repeat the first two §7b blocks. The first lists each kernel and initramfs image with its size, the second compares each entry's options and root. Do not reboot until both entries have the right root and nonempty images. Then copy the hand-written entries back, and run `sudo eac-setup` if you use the Easy Anti-Cheat entry (§4a).
4. The loader still starts the saved `linux-cachyos` entry. Run `sudo bootctl set-oneshot linux-cachyos-lts.conf` and reboot to start the new kernel once. If it fails, the next power-on returns to `linux-cachyos`. If it works, hold Space at the next power-on and choose it in the menu. systemd-boot [remembers a menu choice but not a one-time boot](https://github.com/systemd/systemd/blob/v262.3/src/boot/boot.c#L3231-L3254).
5. Confirm the kernel with `uname -r` and repeat the §7d log check after some hours of use.
6. The loader then keeps starting LTS. When a fixed `linux-cachyos` is installed, choose its entry in the menu once.

For A3, keep both commit IDs, the JSONL logs and the evidence listed in §7h. An nftables file deployed before 7.311.0 reads MISMATCH on its comment alone. So does a udev file deployed before 7.310.0. A machine last deployed at 7.255.0 also fails on file 18, the WirePlumber roles file that 7.256.0 added. Diff them before blaming a policy change.

### T1 — User session · PASS

- **T1-1 [high].** Keep 21 active MangoHud directives. `cpu_power` remains on and `cpu_temp` commented. On Strix Halo, 0.8.4 reads CPU temperature as 0 °C. [0.8.5-rc1 falls back to the k10temp value](https://github.com/flightlessmango/MangoHud/commit/4f75139fc36d5ced2b6fb861038376232c78c056). The older [MangoHud #1794](https://github.com/flightlessmango/MangoHud/issues/1794) has a zero `cpu_power` with `cpu_temp` on, but on a 9800X3D with a discrete card. A HUD change requires both generators and V1611–1625's literal list. See G-9 for logging.
- **T1-4 [high].** The T4-11 copies exclude the user files `10-environment.conf`, `MangoHud.conf` and `51-ry-bluez-roles.conf`, which can be replaced in full when bytes differ. Keep custom content independently.
- **Closed [high].** T1-2 removed the global Proton Wayland request in 7.156.0. T1-3 retired the remaining FSR4 switches by 7.195.0. T1-5 has covered every active HUD directive since 7.198.0.

### T2 — Managed configuration · PASS

Service reloads, external overrides and per-connection settings can still change effective behavior (§8f).

- **T2-2 [high].** Keep invalid-state drop before established/related and loopback. This intentionally drops an invalid packet even on loopback. Upstream examples differ on this order (§4e). V1554 checks individual statements. A pure reordering is caught by the full-file comparison.
- **T2-3 [high].** Keep access to `energy_uj` restricted. [MangoHud 0.8.4](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/cpu.cpp#L732-L797) tries hwmon, then positive AMD APU power telemetry before falling back to RAPL. See §6 for the permission trade-off.
- **T2-4 [high].** Keep `amd_pstate=active` explicit. The [CachyOS configuration](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/config#L808-L810) selects mode 3, [Active/EPP](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/Kconfig.x86#L55-L67). V2175 reads the effective mode. `passive` or `guided` would also need `EXPECTED_SCALING_DRIVER` (V452) set to `amd-pstate` (§8b).
- **T2-5 [high] for source, [medium] for expected runtime.** The vendor sets swappiness 100, and its zram rule requests 150 (§4e). Read the live value and identify the last writer before diagnosing drift. §9b lists how V2684–2703 reports swap.
- **Closed [high].** T2-1 left both netdev budget settings (retired in 7.157.0) out after T0-5. T2-6 covers `autoconnect-retries-default=0`. T2-7 covers the eight readable module parameters (§4c). T2-8 now requires an IPv4 ICMP line in the live ping probe.

### T3 — Kernel command line · PASS

**Where to look [high].** Both scripts validate `KERNEL_PARAMS:15` and restrict the tokens to letters, digits and `._,=-`. Both render the parameter list twice. Only ry-install writes it. V1273 and V1327 check the source files. V1410 looks for these tokens across all `options` lines of each non-fallback Linux entry. V2060 and silent V1938 look for each token plus `rw` in `/proc/cmdline`. Of these, only the static cmdline check tests the detected `root=UUID=`, when available.

- **T3-1 [high].** Retain `processor.max_cstate=1` by decision. It limits [acpi_idle state indices](https://docs.kernel.org/admin-guide/pm/cpuidle.html) when that driver is active. Sources disagree about its net benefit. SkatterBencher and GameGPU both report lower boost clocks with C-states disabled (G-33).
- **T3-3 [high].** Keep `fsck.mode=force`, restored in 7.195.0 after the earlier switch to `auto`, and `fsck.repair=yes`. [systemd-fsck(8)](https://man.archlinux.org/man/systemd-fsck.8.en) requests a full check and affirmative answers to repair prompts **when the checker runs**. Check the initrd, filesystem type, mount policy and fstab pass number. A root check in the initrd can suppress the later root service.
- **T3-4 [high].** Keep `pcie_aspm.policy=performance` and `mt7925e.disable_aspm=1`. The [Linux PCIe policy](https://github.com/gregkh/linux/blob/v7.3.10/drivers/pci/pcie/aspm.c#L291-L318) requests ASPM and clock power management off on links Linux controls. [`pcie_aspm=off`](https://docs.kernel.org/admin-guide/kernel-parameters.html) leaves firmware settings alone. T0-2 confirms the earlier result with both settings.
- **T3-6 [high].** The source cmdline has 17 fields, including `rw` and `root=UUID=…`. Count the rendered entry separately under T4-9.
- **T3-7 [high].** Keep `nowatchdog`. With `kernel.nmi_watchdog=0` already specified, the incremental diagnostic loss includes the soft-lockup detector.
- **Closed [high].** T3-2 left `clearcpuid=umip` out in 7.160.0. T3-5 retired `amd_iommu=on` in 7.164.0. The [AMD parser](https://github.com/gregkh/linux/blob/v7.3.10/drivers/iommu/amd/init.c#L3802-L3839) has no `on` branch in 7.3.10 or 7.4. See §6 for the effect of the retained `iommu=pt`.

### T4 — Boot, recovery and firewall · PASS-WITH-FIXES

**T4-9 · FIX in this brief [high].** Identify the installed manager and inspect its generated entries now. The [CachyOS mirror](https://mirror.cachyos.org/repo/x86_64/cachyos/) lists `systemd-boot-manager-25-1-any.pkg.tar.zst` dated 2026-12-15. 25 still [appends `LINUX_OPTIONS`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L225-L316) to a populated `/etc/kernel/cmdline` and still clears the entries directory first. New in 25, it compares the file's `root=` with the mounted root's UUID, PARTUUID and device. If none matches, it appends the detected `root=UUID=`, so a stale file yields two `root=` values.

| Installed helper | Inspect first | Cross-check |
|---|---|---|
| [21-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/c6824106f29a58a94a3862e839ddffa80b287ad3/systemd-boot-manager/sdboot-manage#L190-L212) | `LINUX_OPTIONS` | Derived root, surviving fallbacks and their images |
| [22-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/d9699555fb1c294b9e6d1b943437dbc0cc1b5576/systemd-boot-manager/sdboot-manage#L298-L347) | Populated `/etc/kernel/cmdline` | Entries should have one token set with this input |
| [23-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/b096d39725c06dc0caf1f76d2f7ba8ab3b5bb8fc/systemd-boot-manager/sdboot-manage#L298-L349) and both 24-1 revisions | Populated cmdline followed by `LINUX_OPTIONS` | Compare 17 + 15 fields |
| [25-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L225-L316) | Populated cmdline followed by `LINUX_OPTIONS` | Compare 17 + 15 fields. Look for a second `root=` |
| Unknown build | Inspect installed generator and entries | I3786–3798 gives 23-and-later advice as a hint only |

With a missing or empty cmdline, 25 emits the detected `root=UUID=` and `LINUX_OPTIONS` without `rw` on this layout. 24 also emitted `rw`. The [CachyOS boot guide](https://wiki.cachyos.org/configuration/boot_manager_configuration/) covers only `LINUX_OPTIONS`. The helper reads both files, so check both, plus the drop-ins, first under `/usr/lib` then `/etc`.

**Decision rule.** If every option appears twice with the same value, leave both files alone, because no supplied evidence shows a performance loss. A conflicting value, unexpected root, stale drop-in or missing entry requires investigation before reboot. Avoid one-sided edits. A single-file run on either source can regenerate entries with the other source still stale.

**Compatibility calculation, conditional only.** A future profile that drops 21 support could keep the complete 342-byte cmdline and emit `LINUX_OPTIONS=""`, which would remove the repeats. Removing the obsolete fallback assignment too yields **502 → 180 B** for `/etc/sdboot-manage.conf` (SHA-256 `f62b00c971ed987953a8ce91170b9a9645cd836f477b5325a7c1e74791802531`). It would touch both generators, the installer's key check (I1707), the verifier's sdboot-manage checks (V1289–1292), the guidance in both scripts and both READMEs. On 21 or when the full cmdline is absent this variant could lose the tuned tokens. **Do not apply it to this pair.**

**T4-1 · Legacy fallback [medium].** Do not assume every deployment has a fallback. Manager 22 and later write no fallback entry. The 21-1 helper looked for `/initramfs-linux-cachyos-fallback.img` at the host root, not under `/boot` (§4a). A 21-style `LINUX_FALLBACK_OPTIONS="quiet"` keeps **one** of the 15 tokens. With the referenced [CachyOS config](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/config), expect a translated lazy DMA default, firmware-default ASPM and a possible zswap-on window until the zram rule runs. The profile would also lose its explicit IPv6 disable, ACPI idle cap, forced fsck policy and `nowatchdog`.

**T4-3 · Recovery and entry ownership [high].** Require the ESP mounted at `/boot`, or `/boot` linked to its mount point, with no separate XBOOTLDR. `DEFAULT_ENTRY=manual` controls the manager. [`default @saved` and `timeout 0`](https://man.archlinux.org/man/loader.conf.5.en) control systemd-boot, subject to EFI overrides. Holding a key before it launches can show the menu. `editor no` disables its command-line editor. Without a `LoaderEntryLastBooted` EFI variable, as on the first boot under `@saved` or after an NVRAM reset, confirm the selected entry.

- `REMOVE_EXISTING="yes"` in `/etc/sdboot-manage.conf` (`SDBOOT_REMOVE_EXISTING` in the scripts) deletes the matching `*.conf` files before replacement. In 25-1 the deletion [ignores `PRESERVE_FOREIGN=yes`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L153-L156) under the entries directory. This can remove a hand-written entry for another OS or a memory test, and the Easy Anti-Cheat entry (§4a). The [package hook](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-kernel-update.hook) triggers regeneration on a kernel install or update. Preserve needed entries outside that directory first. The installer's five backup targets exclude them.
- Confirm the paths, selected root and nonempty kernel and initrd files for each intended entry. ry-verify checks only the entries that remain, so a deleted one goes unnoticed. Its image check shows only that the files exist and are not empty. Keep a live USB. The installer README's [boot-failure steps](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L285) rebuild images and entries from a chroot, with the ESP mounted at the link's target if `/boot` is a symlink. **Stop before reboot on exit 4, a DO NOT REBOOT warning or an unresolved boot-file write or readback.** A single-file failure can return 1 even when restoration fails (§8g). Inspect package operations, hook output, recovery copies and the actual regenerated entries in that order.
- A third-party [mkinitcpio configuration](https://man.archlinux.org/man/mkinitcpio.8.en) can override the managed settings. Presets explicitly passing a configuration can bypass the drop-in directory even when they name the standard file.

**T4-10 · Root-layout check [high].** Full install and the cmdline target reject a detected Btrfs subvolume with non-root `FSROOT`. They and the mkinitcpio target reject detected ZFS, device-mapper and md roots. The shipped cmdline lacks subvolume and encryption parameters, and the hooks lack the matching storage setup. A failed source lookup, an LVM `/dev/<vg>/<lv>` link without a working `realpath` or a source outside `/dev` still leaves the topology unknown. A loader-only or sdboot-only operation can regenerate entries without that check. Confirm the device chain under §7 and use the mode table in §8g.

**T4-11 · FIX in this brief [high].** Check where each copy came from before restoring it. Since 7.309.0, I1966–2029 attempts an original and a rolling copy in `~/ry-install/backups/` for the four boot files and a rewritten `/etc/fstab`. Releases 7.176.0 to 7.308.x kept only the rolling `.ry.bak`. Where they rewrote a file more than once, that copy and any `.ry.orig` seeded from it hold ry-install's own content ([README](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L127)). Compare its contents with §8e. `mt7925e.disable_aspm=1` among its options or a first line starting with `# ry-install:` means it is ry-install's own output, not a recovery source. Their absence proves nothing. Before 7.203.0 `loader.conf` began with `# systemd-boot loader configuration` and `mkinitcpio.conf` with `# mkinitcpio configuration`. In an fstab copy the mark is `lazytime` with `commit=10` on the ext4 rows, because `noatime` can be stock. [Uninstall step 3](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L301) says what to do per file. No `.ry.bak` was left after the 2026-09-17 run, so a boot-file copy on this machine is probably of that kind.

- A directory or, since 7.311.0, any symlink at a copy name warns (V1824).
- A failed copy can warn while the write proceeds (§8g).

**T4-4 · Firewall handoff [high] for control flow, [medium] for host outcome.** I2888–2964 takes the following steps when `ufw.service` is in `MASK`. Work at the machine itself, because the new ruleset accepts no new SSH or Remote Play connection (§6a).

1. `_csm_enable_nftables_first` requires `nftables.service` in `EXPECTED_SERVICES`. It accepts an existing `inet filter input` base chain with `policy drop` or tries to enable and start nftables and probes again. An expired sudo cache can leave the result unknown. Look in the run's JSONL log (§8g) for `NFT_PRE_ENABLE_SKIP`, `NFT_PRE_ENABLE_OK`, `NFT_PRE_ENABLE_FAIL`, `NFT_PRE_ENABLE_LAPSE` or `NFT_PRE_ENABLE_UNMANAGED`.
2. `_csm_prepare_ufw_masking` returns 2 with a prominent warning for an already masked ufw unit and an unconfirmed nftables policy. Otherwise a missing ufw binary permits the mask path. With the binary present and policy unconfirmed, return 1 withholds the mask. With policy confirmed and the unit active, the installer tries to disable ufw. Failure or lost privilege also withholds the mask. Both nonzero returns remove ufw from this run's mask list and mark the phase WARN.
3. In the same log, look for `UFW_MASK_DEFERRED`, `UFW_RULE_FLUSH_OK`, `UFW_RULE_FLUSH_FAIL`, `UFW_RULE_FLUSH_LAPSE`, `UFW_RULE_FLUSH_SKIP` and `SECURITY_POSTURE`. The posture message precedes the actual mask. Starting nftables can already have loaded the file containing `flush ruleset`. A full run's `enable --now` re-runs the oneshot (I3041), so deploying the reworded 7.311.0 comment also flushes and reloads the live ruleset.

**Verification boundary.** V1705 and V2496 check masks and unit state, V2305 the live input policy and V2296 the IPv4 ping accept (§§9a–b). I3516–3538 can still reach service configuration after a file deployment failure. A real transition from active ufw, including the failure paths, remains untested on this host.

**T4-5 · Severity [high].** Keep the six advisory sweeps at their current levels. Review them even when `--check` exits 0.

| Verifier function | Full verification when found | Silent check evidence |
|---|---|---|
| `_vss_modprobe` | WARN on unmanaged `60-ry-*.conf` | `MODPROBE_STALE_DROPIN` before cached sudo is required |
| `_vssv_orphan_masks` | INFO on selected masks outside `MASK` | `MASK_ORPHAN` after sudo and systemctl gates |
| `_vsb_sdboot_dropins` | WARN on possible overriding configuration | None |
| `_vsb_mkinitcpio_dropins` | WARN on drop-ins or another preset configuration, INFO when the preset explicitly selects the main file | None |
| `_vsu_wireplumber` | WARN on other role setters or property overrides | None |
| `_vsc_strays` | INFO for identified extra files beside managed paths. WARN `Package ownership unread` when `pacman -Qo` cannot be read (V1875), and package files then list as strays too | None |

**Closed [high] for current behavior.** T4-2 retained zstd `-3`. T4-7 added the ICMPv6 base accept in 7.159.0. T4-8 narrowed the first post-hook from a broad boot glob to the exact loader path by 7.169.0. T4-6 remains withdrawn (sweep order in the table above).

### T5 — Protected decisions · PASS

**Apply these boundaries to §3.** Only a measured change or an explicit new decision reopens them.

| Area | Keep | Interpretation |
|---|---|---|
| CPU | `CPUPOWER_GOVERNOR=powersave` and `EPP_PREFERENCE=performance` | The governor moved to powersave in 7.204.0, back to performance in 7.211.0 and to powersave again in 7.217.0 on 2026-09-25. The [policy floor](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c#L674-L715) and [firmware preference](https://docs.kernel.org/admin-guide/pm/amd-pstate.html) are different controls. An [AMD P-State proposal](https://ratatoskr.run/lkml/2026/07/17328179) measured both controls on a Steam Deck APU in Civilization VI. EPP `performance` instead of `balance_performance` cut p99.9 frame time by about 40%. Raising the busy core's minimum to nominal, as the `performance` governor does on every core, made it 13–21% worse. The author [attributes the frequency drop to that chip's firmware](https://ratatoskr.run/lkml/2026/07/17339260), so the size of the gain may not transfer. The [CachyOS guide](https://wiki.cachyos.org/configuration/general_system_tweaks/) also recommends `powersave` plus an EPP preference. |
| EPP | Five named choices only | Udev writes the preference on CPU add and change. `dynamic` delegates to another policy and `custom` denotes the numeric interface. Neither belongs in the allowed set. |
| GPU | `GPU_DPM_LEVEL=high` | The [driver](https://docs.kernel.org/gpu/amdgpu/thermal.html) requests the highest power state. V2132 reads the selected level. `high` does not prevent the A5 hang. Pinning `low` or `high` stopped a laptop's hang at AC plug-in ([#6089](https://gitlab.freedesktop.org/drm/amd/-/work_items/6089)), but [#6164](https://gitlab.freedesktop.org/drm/amd/-/work_items/6164) still hung at `high` on 7.3.4 and 7.3.5. The udev rule sets the level when the card is added, so a later trigger with a change event does not reapply it. |
| Platform | `BLACKLIST_AMDXDNA=false` with `iommu=pt`, ACPI idle cap, 32 GiB carveout, no new THP or sched_ext policy | The NPU driver can load without a working NPU (§6a). The rest are owner decisions. |
| Resolver | No upstream server, DoT or DNSSEC pin in the profile | Keep the reported router design. Requiring DoT to a plaintext-only LAN resolver could interrupt name resolution. |
| Audio | BlueZ auto-enable and three reconnect attempts, A2DP and BAP sink/source roles, no HFP/HSP | LE Audio stays off by the 2026-10-27 decision. The managed file omits `Experimental` and `KernelExperimental`. |
| Packages | Keep the gaming meta package, `lib32-mesa`, `MODULES=(amdgpu)`, Wi-Fi backend and `WINEDEBUG=-all` | Continue with no kernel or Mesa floor. A5 is host guidance, not a new floor. |
| Persistence | No new package-state ledger or report mode | Removing a name from `PKGS_ADD` leaves an installed package in place. `--report` was removed in 7.264.0. |

**Retirement checks.** Check absence in the effective arrays and managed files.

- Kernel settings remain free of `tsc=reliable`, `8250.nr_uarts=0`, both UMIP clearing forms (`clearcpuid=umip` and `clearcpuid=514`), `amd_iommu=on`, `amd_iommu=off`, `ttm.pages_limit` and `pcie_aspm=off`. The MT7925 endpoint control returned in 7.129.0, forced fsck in 7.195.0 and `nowatchdog` in 7.204.0.
- No global `AMD_VULKAN_ICD`, `DXVK_LOG_PATH`, `VKD3D_CONFIG`, `PROTON_ENABLE_WAYLAND`, `PROTON_FSR4_RDNA3_UPGRADE`, `FSR4_UPGRADE`, `PROTON_FSR4_UPGRADE`, `FSR4_WATERMARK` or `PROTON_FSR4_INDICATOR`.
- No declared additions of `ddcutil`, `git-delta`, `archlinux-contrib`, `dmemcg-booster` or `plasma-foreground-booster`. No ModemManager mask, netdev budget pins, swappiness pin, dedicated soft-mixer drop-in, `RY_REMOTE_PLAY_PORTS`, preemption advisory, explicit `-T0` option or legacy floor and NTP bypasses (`RY_INSTALL_SKIP_KERNEL_FLOOR_CHECK` and `RY_NO_NTP_REMEDIATION`).
- The old `60-ry-blacklist-amdxdna.conf` and `60-ry-mt7925e.conf` remain candidates for the stale-file sweep. Preserve the IPv4 ping and ICMPv6 accepts, all five sleep target masks and the single-header sysctl layout.

<a id="gaming"></a>

## 3. Gaming and performance

**Confirm the kernel first (A5). Then verify that a title can record usable frametimes (G-9) and check its shader-cache environment (G-12).** The last two checks do not change the profile.

This review covers 33 candidates, seven of them new (G-27 to G-33). It found no new frame traces, so every effect size stays `not_determinable`.

### 3a. Test conditions and ownership

**Assumptions [medium].** Use the machine in §0a with its 85 W firmware setting, 32 GiB UMA reservation and fixed 60 Hz display without adaptive sync. At 60.000 Hz each refresh takes 16.667 ms. This screen shows at most 60 complete, tear-free refreshes per second, so the gains available are steadier frame times, lower input latency and fewer stalls.

**Profile [high].** Compare the [installer values](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L619-L656) and [verifier expectations](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L433-L472).

| Area | 7.311.0 configuration | What still needs observation |
|---|---|---|
| CPU | `amd_pstate=active`, `CPUPOWER_GOVERNOR=powersave`, `EPP_PREFERENCE=performance`. | `_vrk_cpu_state` reads policy state. |
| GPU | `GPU_DPM_LEVEL=high`. | `_vrk_gpu_state` reads DPM. |
| Idle and I/O | CPU idle, PCIe policy, MT7925, NVMe latency and USB/Bluetooth parameters. | Actual idle driver, PCIe link state and active I/O scheduler (§7c). |
| Reclaim | `vm.max_map_count=2147483642`, `vm.compaction_proactiveness=0` and two watermark settings. | Swap and reclaim activity during the workload (G-3, G-11). |
| Authority | `power-profiles-daemon.service` and `ananicy-cpp.service` in `MASK`. | Check other policy writers and the actual launch wrapper. |
| Session | Twelve `ENV_VARS` entries, including the RADV, cache and HUD settings and reduced logging (§8e). | `_vre_envvars` reads the systemd user manager. Steam can have older values. |
| Wine synchronization | `_vre_ntsync` checks module or device state. | Check the actual Proton build and launch options, including `PROTON_NO_NTSYNC`. |

### 3b. Gaming uplift matrix

Source ratings use the terms in §4g. New marks a candidate added in this edition, and Host fact one that only the machine can settle. T0 means observation. T1 covers a reversible title or user override. T2 covers managed system configuration. T3 requires a kernel command-line change. T5 records a protected decision. No row authorizes a change to either script.

| ID | Lever | Gate state | Source, 2026-12-22 | Tier | Next step |
|---|---|---|---|---|---|
| G-1 | 85 W power budget | Open | Current, see G-29 | T0 / BIOS | Read the platform profile (G-29), then trend power, clocks and temperatures during the same ten-minute scene. |
| G-2 | UMA reservation and GTT | Decided | Current | T5 | Read both pools under load. |
| G-3 | zram and swappiness | Narrowed | Disputed, 100 to 180 | T0 → T2 | Check swap deltas, memory pressure, `node_unreclaimable` and coincident stalls. |
| G-4 | `mitigations=off` | Blocked pending risk acceptance | Current | T3 | Keep protections. Review exposure in §6 before any reconsideration. |
| G-5 | `pp_power_profile_mode` | Blocked by DPM decision | Current | T5 | Retain `high`. |
| G-6 | `RADV_PERFTEST=nggc,nircache` | Adopted, unmeasured | Disputed upstream | T1 | Drop one flag at a time and compare with the shipped pair. |
| G-7 | Vulkan presentation | Open | Current | T1 | Record the actual mode, then compare FIFO with the existing mode. |
| G-8 | Wired versus wireless | Open | Host fact | T0 / host | Verify route and compare latency distribution and loss. |
| G-9 | Frametime logging | Narrowed to live capture | Current | T0 / T1 | Test the default hotkey and inspect the raw CSV. |
| G-10 | `MANGOHUD_DLSYM=1` | Adopted, retired as a lever | Superseded | T1 | Verify OpenGL injection independently of the inert variable. |
| G-11 | Transparent huge pages | Decided | Disputed, ArchWiki says `never` | T5 | Read the current policy. |
| G-12 | Mesa shader-cache backend | Conditional interaction | Limit contradicted | T0 / T1 | Hold Steam's pre-caching state fixed, then inspect the launch environment. |
| G-13 | PipeWire quantum | Symptom-gated | Current | T1 → T2 | Correlate audible trouble with driver quantum and new errors. |
| G-14 | Proton-CachyOS version | Open, A2 | Current, 11.0-20261204 | T0 / host | Record the installed package and Steam's per-title selection. |
| G-15 | Gamescope and scaling | Open | Current, 3.17.3 | T1 | Measure wrapper overhead at native resolution before upscaling. |
| G-16 | Core locality and L3-aware balancing | Open | Current, changed in Linux 7.2 | T1 | Compare the scheduler's L3 switch on and off before any affinity test. |
| G-17 | `amdgpu.ppfeaturemask` | UNCERTAIN | Current | T5 | No mask proposed. |
| G-18 | One 60 Hz limiter | Open | DXVK limiter superseded | T1 | Test one limiter with V-Sync held constant. |
| G-19 | Per-application Mesa options | Standing scope rule | Current | T1 | Check whether the driver exposes a matching drirc option. |
| G-20 | `amdgpu.sg_display=0` | Symptom-gated | Current | T3 | Require repeatable flicker or corruption under pressure. |
| G-21 | `amd_pstate.epp_boost` | Monitor only | Current, still absent | Upstream | Recheck the matching driver source before treating it as available. |
| G-22 | RADV RT Wave32 | Retired, default | Current | Upstream | No override. |
| G-23 | CPPC floor priority | UNCERTAIN | Current | T0 / T2 | Read both per-policy floor attributes first. |
| G-24 | Second graphics pipe | Withdrawn upstream | Superseded by Linux 7.4 | T0 / kernel | Move off 7.3.0–7.3.10 (A5). |
| G-25 | Device-memory boosters | Reverted | Current | T5 / T2 | Reopen only if AMDGPU registers GTT for device-memory control. |
| G-26 | Forced variable-rate shading | Quality-gated | Current | T1 | Compare frame tails and matching captures of motion, text and UI. |
| G-27 | Input latency path | Open | New | T1 | Try in-game Anti-Lag 2 on Mesa 26.3.3 or later, then a queue-depth limit. |
| G-28 | Package architecture and kernel build | Open | New | T0 / host | Read the repository order and package architecture tags. |
| G-29 | ACPI platform profile | Host-gated | New | T0 | Read name, profile and choices before trusting the 85 W policy. |
| G-30 | Clocksource | Open | New | T0 | Confirm that `tsc` is current. |
| G-31 | Per-title scheduler slice | Open | New | T1 | Compare `chrt -o -T 500000` under CPU contention. |
| G-32 | GFX power-gating delay | Monitor only | New | Upstream | Watch drm/amd #6293. |
| G-33 | C-state cap versus peak boost | Decided, T3-1 | New, disputed | T5 | Only if the owner reopens T3-1, compare single-thread clocks, package power and 1 % lows. |

#### Power, memory and protection

**G-1 [medium].** The prior BIOS record lists SPL, Fast PPT and Slow PPT at 85,000 mW. The [installer’s BIOS notes](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L281) also specify STAPM Boost Override 1, STAPM Boost 0 and a 90 °C limit. Treat those settings as assumptions. The processor has a 55 W base and a 45–120 W configurable TDP ([AMD](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html), unreadable on 2026-12-22, and [Tom's Hardware](https://www.tomshardware.com/pc-components/cpus/amds-beastly-strix-halo-ryzen-ai-max-debuts-with-radical-new-memory-tech-to-feed-rdna-3-5-graphics-and-zen-5-cpu-cores)). If `PkgWatt` is available, identify its domain before comparing it with firmware limits. A plateau near 85 W supports the power-limit hypothesis. Lower rendering cost can still help under a power cap.

**G-2 [high for code, medium for host history].** The owner chose 32 GiB UMA on 2026-09-06. `ttm.pages_limit=20971520` (80 GiB) shipped at 7.199.0 and left at 7.217.0. The [AMDGPU driver](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L296-L303) marks `amdgpu.gttsize` deprecated. Keep both parameters absent. Read VRAM and GTT use during play (§7d). [MangoHud reads distinct counters](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/amdgpu.cpp#L525-L528). Avoid forcing `nogttspill`, which removes an allocation fallback.

**G-3 [high for defaults].** The [CachyOS sysctl file](https://github.com/CachyOS/CachyOS-Settings/blob/984681c7d143641944ab7caf50817017bcd2af8d/usr/lib/sysctl.d/70-cachyos-settings.conf) sets `vm.swappiness=100`, its [zram rule](https://github.com/CachyOS/CachyOS-Settings/blob/984681c7d143641944ab7caf50817017bcd2af8d/usr/lib/udev/rules.d/30-zram.rules) requests 150 on a change event for initialized zram0 and the [ArchWiki recipe](https://wiki.archlinux.org/title/Zram) suggests 180. [Linux VM guidance](https://docs.kernel.org/admin-guide/sysctl/vm.html) bases swappiness on relative I/O cost. Since Linux 7.0 a `kswapd` that gave up on a node resumes [only once that node is balanced again](https://github.com/gregkh/linux/blob/v7.3.10/mm/vmscan.c#L7642-L7654). The [ArchWiki](https://wiki.archlinux.org/title/Gaming) warns that single-node desktops can stay locked out once swap fills, with stalls and very slow file reads. `node_unreclaimable` 1 shows that state (§7e). A game that vanishes under pressure may have been ended by systemd-oomd. Package 1.4.9 [makes every slice of the user manager](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/systemd/user-generators/cachyos-oomd-generator#L19-L34) a candidate and [enables the service on new installs](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/cachyos-settings/cachyos-settings.install#L1). Its [exception for the session slice](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/systemd/user/session.slice.d/10-ignore-session-slice.conf) does not reach KWin or the Plasma shell inside it, because systemd [does not apply that preference to child groups](https://man.archlinux.org/man/systemd.resource-control.5.en). The service acts when memory and swap use both pass [90%](https://man.archlinux.org/man/oomd.conf.5.en), or when a slice stays above 80% memory pressure for 30 seconds. Without concurrent pressure and stutter, leave the vendor value alone.

**G-4 [high for risk].** `mitigations=off` [disables optional CPU mitigations](https://docs.kernel.org/admin-guide/kernel-parameters.html) on supported builds (§6b).

**G-5 [high].** [AMDGPU power control](https://docs.kernel.org/gpu/amdgpu/thermal.html) requires `manual` before adjusting `pp_power_profile_mode`. Profiling modes such as `profile_peak` disable clock and power gating.

#### Graphics, logging and the network path

**G-6 [high for parsing].** `nggc` entered at 7.212.1 and `nircache` at 7.217.0. [Mesa](https://docs.mesa3d.org/envvars.html) associates them with NGG culling on GFX11+ and per-stage graphics NIR caching. The [26.3.3 RADV parser](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_instance.c#L132-L138) reads both. Upstream still marks GFX11 culling [to be investigated](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L2823) and has an open question on [enabling it](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16492). Mesa 26.3.0 [fixed `nircache` enablement](https://docs.mesa3d.org/relnotes/26.3.0.html), so compare that flag only on 26.3.0 or later. A launch option replaces the entire `RADV_PERFTEST` string. Confirm the title uses RADV. Leave `sam`, `nosam`, `dmashaders` and `nogttspill` out.

**G-7 and G-18 [high for behavior].** The [Vulkan specification](https://github.com/KhronosGroup/Vulkan-Docs/blob/v1.4.372/chapters/VK_KHR_surface/wsi.adoc#L4428-L4474) defines FIFO (queue, wait for vertical blank), mailbox (replace the pending image) and immediate (no wait, can tear). [Mesa's WSI override](https://docs.mesa3d.org/envvars.html) accepts `fifo`, `relaxed`, `mailbox` and `immediate`. On Wayland, Mesa offers `immediate` only with compositor [tearing control](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/vulkan/wsi/wsi_common_wayland.c#L2014-L2019). KWin 6.8.4 [allows tearing by default](https://github.com/KDE/kwin/blob/v6.8.4/src/kwin.kcfg#L271-L273). Start with the game's own synchronization control. Test one limiter at a time, from the game, MangoHud `fps_limit`, Gamescope `-r` or [DXVK](https://github.com/doitsujin/dxvk/blob/167f9de161a4f1b71a5e53f6202ac3d241952ae1/dxvk.conf#L94-L96) (`dxgi.maxFrameRate` or `d3d9.maxFrameRate`). DXVK's own file [advises against its limiter](https://github.com/doitsujin/dxvk/blob/v3.2.1/dxvk.conf#L75-L80) when MangoHud's or Gamescope's is available.

Check inherited frame caps before labeling a run uncapped. The [SLR launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2606-L2609) calls a [frame-rate helper](https://github.com/loathingKernel/umu-protonfixes/blob/f346a31a540d1708bf26ee8f5c44519acfb03a29/utilities.py#L59-L70). It takes the first defined value in the order `DXVK_FRAME_RATE`, `VKD3D_FRAME_RATE`, `PROTON_FRAME_RATE` and adds both DXVK settings to `DXVK_CONFIG`.

**G-8 [medium].** Verify the route to the actual destination first (T0-8). Owners disagree about this model's Realtek ports. [One](https://bbs.bee-link.com/d/7762-gtr-9-pro-ethernet-malfunction-under-load?page=27) lost them until a full power-off under both Windows and Ubuntu, another on the same page had no failure. Compare Wi-Fi and Ethernet at the same endpoint and load, measuring median and p95 round-trip time, jitter and loss. The reported 04:05 router/modem reboot affects a shared upstream path. Exclude that window. [NetworkManager's retry default](https://www.networkmanager.dev/docs/api/latest/NetworkManager.conf.html) applies only to eligible auto-connect profiles that inherit it.

Rule out two reported MT7925 faults before comparing routes. On kernels 7.1 to 7.3.5 a multi-link connection on 5 and 6 GHz could [stop passing traffic within minutes](https://ratatoskr.run/regressions/2026/08/17413014/t) while the link still looked healthy. The [fix](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.6) is in 7.3.6 and 7.4, and 6.18 never had the fault. Firmware build `20260813113118`, shipped in linux-firmware 20260910 to 20261019, has [one report](https://ratatoskr.run/linux-wireless/2026/09/17508975/t) of 23–29% packet loss at about −70 dBm. A second tester could not reproduce it. Tag 20261124 ships build `20261016233029`. §7e reads the link count and the loaded build.

**G-9 [high for upstream behavior, unverified on host].** The [installer generator](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L1014-L1040) and [verifier generator](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L777-L803) emit 21 active directives.

The [0.8.4 README](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/README.md#L523-L529) calls a configured output folder required. At this tag the code does not need one.

- The [logger constructor](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L246-L271) falls back to the process's `HOME` when the configured folder is empty.
- The [Linux defaults](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay_params.cpp#L914-L984) select `log_interval=0` and **Left Shift + F2**. The [hotkey handler](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/keybinds.cpp#L34-L43) toggles capture. **Right Shift + F12** toggles display.
- The [per-frame path](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay.cpp#L258-L305) attempts a sample with zero interval. [Recording](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L316-L330) requires active logging and valid data.

Confirm the overlay belongs to the intended process. Toggle logging on and off, then verify a new nonempty, timestamped CSV in the game's writable home or configured directory. Look for [frame records](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L190-L234) with `frametime` in milliseconds and `elapsed` in nanoseconds on this tag. Exclude `_summary.csv`. 0.8.5-rc1 keeps the same logging defaults and hotkeys.

**G-10 [high].** `MANGOHUD_DLSYM=1` entered at 7.212.1. The direct lookup remains commented in [0.8.4](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/gl/shim.c#L263-L269) and [0.8.5-rc1](https://github.com/flightlessmango/MangoHud/blob/v0.8.5-rc1/src/gl/shim.c#L294-L299). The [wrapper](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/bin/mangohud.in#L25-L28) also treats `--dlsym` as a no-op. Leave the owner's environment intact.

#### Memory, audio and per-title experiments

**G-11 [medium for the host].** The owner withdrew `transparent_hugepage=madvise` on 2026-09-25. Read the [top-level and per-size policies](https://docs.kernel.org/admin-guide/mm/transhuge.html) starting at `/sys/kernel/mm/transparent_hugepage/enabled` before recording the historical `always` as live. `vm.compaction_proactiveness=0` stops only [proactive compaction](https://docs.kernel.org/admin-guide/sysctl/vm.html), not compaction on demand or THP.

**G-12 [high for the tagged launch path].** The [installer README](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L211-L217) notes that the per-game cache has no size cap.

1. Both scripts set `PROTON_LOCAL_SHADER_CACHE=1` and `MESA_SHADER_CACHE_MAX_SIZE=16G`.
2. [Proton-CachyOS 11.0-20261204 SLR](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2606-L2613) maps the switch to `localshadercache` and calls its pinned [protonfixes helper](https://github.com/loathingKernel/umu-protonfixes/blob/f346a31a540d1708bf26ee8f5c44519acfb03a29/utilities.py#L74-L117). The helper returns early without the flag or a nonempty `STEAM_COMPAT_SHADER_PATH`.
3. Otherwise `setdefault` supplies `MESA_DISK_CACHE_SINGLE_FILE=1` when absent. An inherited 16G string survives its 10G default. An explicit `MESA_DISK_CACHE_SINGLE_FILE=0` also survives.
4. [Mesa's Fossilize single-file backend](https://docs.mesa3d.org/envvars.html) ignores that size limit. The systemd environment check can pass anyway.
5. The [Proton README](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L137) says the switch keeps a per-game cache even with Steam's shader pre-caching off. CachyOS [advises turning pre-caching off](https://wiki.cachyos.org/configuration/gaming/) for its Proton builds and raising the cache limit.

[Mesa selects](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/util/disk_cache.c#L228-L242) single-file before database, then multi-file. A [read-only Fossilize cache](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/util/disk_cache.c#L296-L312) can coexist with another writable backend.

For your own running game, enter the rendering process PID. This fish check prints only selected, simple values from its [initial environment](https://man7.org/linux/man-pages/man5/proc_pid_environ.5.html). No output is inconclusive.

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

**G-13 [high for scope].** Neither script pins the PipeWire quantum. In [`pw-top`](https://docs.pipewire.org/page_man_pw-top_1.html) compare driver `QUANT / RATE` in seconds and changes in `ERR` during audio problems. A shorter period can increase underruns. For one session, `pw-metadata -n settings 0 clock.force-quantum 256` [lowers the quantum](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L179-L182) and `0` restores automatic selection. The 20261204 build uses PulseAudio output unless `PROTON_USE_PIPEWIRE=1` [selects its native driver](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2069-L2070).

**G-14 [high for the reference build].** The current release of `proton-cachyos-slr` and `proton-cachyos-native` is 11.0-20261204, a [bugfix build](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/CHANGELOG.md#L1-L7) on 11.0-20261203. Steam can choose a custom tool for a title regardless of the installed package.

**G-15 [high for package source].** The [gaming applications recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/cachyos-gaming-applications/PKGBUILD) pulls in Gamescope, MangoHud, its 32-bit build and Steam. [CachyOS x86_64](https://mirror.cachyos.org/repo/x86_64/cachyos/), v3 and v4 list Gamescope 3.17.0-1. [CachyOS znver4](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/) lists 3.17.3-2 and [Arch Extra](https://archlinux.org/packages/extra/x86_64/gamescope/) 3.17.3-1. [Gamescope](https://github.com/ValveSoftware/gamescope) supports nested composition, limiting, FSR 1.0 and NIS. For the upscaling test, hold the wrapper and output resolution fixed and lower the internal resolution at the same aspect ratio.

**G-16 [high for the scheduler code, unverified on host].** Since Linux 7.2 the scheduler [tries to keep one process on one L3 group](https://github.com/gregkh/linux/blob/v7.3.10/init/Kconfig#L1039-L1048). CachyOS [builds this in](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/config#L264), and it is [on by default](https://github.com/gregkh/linux/blob/v7.3.10/kernel/sched/topology.c#L857) where a chip has more than one group. 6.18 LTS lacks it. For a group of 16 hardware threads it [acts only while about six or fewer threads of the process run at once](https://github.com/gregkh/linux/blob/v7.3.10/kernel/sched/fair.c#L1531-L1550). `/sys/kernel/debug/sched/llc_balancing/enabled` takes 0 or 1 without a reboot, so one title can be compared both ways. No published game result for such a chip was found. For a manual test, read the [actual L3 sharing groups](https://man7.org/linux/man-pages/man1/lscpu.1.html) instead of guessing from CPU IDs. Keep SMT siblings together. Compare one verified group with unrestricted scheduling through [`taskset`](https://man7.org/linux/man-pages/man1/taskset.1.html) for that launch only.

**G-17 and G-20 [high for interfaces].** The [power mask](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L494-L500) overrides driver power features. A safe mask and OverDrive support on this system remain **UNCERTAIN**. The [scatter/gather display parameter](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L968-L976) defaults to automatic selection.

**G-19 [high].** [Mesa reads the user's `.drirc`](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/util/xmlconfig.c#L1519-L1525). Use only a documented, supported option for the matched application.

#### Driver and kernel gates

**G-21 and G-23 [high for the source tags].** `epp_boost` is absent from `drivers/cpufreq/amd-pstate.c` in both [Linux 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c) and [7.4](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.c). The [proposal](https://ratatoskr.run/lkml/2026/07/17328179) is unmerged. It raises EPP to `performance` on busy cores and restores the policy value when they go idle. This profile already sets `performance` on every core, so the option alone would change nothing here (T5). It matters only with a lower EPP value. In the author's runs it then raised 1% lows by 31.8%, against about 16% for `performance` on every core, but left p99.9 unchanged.

For G-23, the [CPPC Performance Priority attributes](https://docs.kernel.org/admin-guide/pm/amd-pstate.html) communicate a preferred point for throttling under power or thermal constraints. [Visibility](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c#L1575-L1591) depends on `X86_FEATURE_CPPC_PERF_PRIO`. Check `amd_pstate_floor_freq` **and** `amd_pstate_floor_count` across policies.

**G-22 [high].** The [Mesa 26.0 notes](https://docs.mesa3d.org/relnotes/26.0.0.html) record RT Wave32 on GFX11+. The [26.3.3 implementation](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L2840-L2861) also selects 32 for ray-tracing shaders on this family absent a Wave64 override.

**G-24 [high for code, unverified on host].** Linux 7.3 [enabled pipe 1](https://git.kernel.org/linus/fec62b5e14254a7ce545f7a098c0b4aff88c6732) for GFX11 APUs. Linux 7.4 withdrew it.

| Source | When the driver selects one graphics pipe | What to check |
|---|---|---|
| [Linux 7.3.0–7.3.9](https://github.com/gregkh/linux/blob/v7.3.9/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1623-L1635) | `rs64_enable` is true. | The GC 11.5.1 image of the command prefetch parser in the §0c package (`gc_11_5_1_pfp.bin`) has a v1.0 header, not the v2.0 that sets `rs64_enable`, so two pipes are active. |
| [Linux 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1638-L1652) | Either `rs64_enable` or `gmc.tmz_enabled` is true. | Two pipes stay active with default Trusted Memory Zone settings. [This IP defaults to experimental TMZ disabled](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/amdgpu_gmc.c#L1077-L1096). |
| [Linux 7.4](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1677-L1690) | Always. | Only `gfx_0.0.0` should exist. |

The [7.4 change](https://git.kernel.org/linus/8125240b6d69c975c3112c56f1c4704215c4f19b) cites user problems with pipe 1 and notes that other operating systems do not use it. CachyOS tag [7.3.10-1](https://github.com/CachyOS/linux/blob/cachyos-7.3.10-1/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1638-L1652) still builds two pipes. [7.4.0-1](https://github.com/CachyOS/linux/blob/cachyos-7.4.0-1/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1677-L1690) builds one. The report behind the change ([#6107](https://gitlab.freedesktop.org/drm/amd/-/work_items/6107)) reproduces the hang on an AI Max+ 395 with MES `0x96`, in native Vulkan, DXVK and vkd3d-proton games and in `kwin_wayland`. Disabling GFXOFF or CWSR did not help there.

The [priority test](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_gfx.c#L149-L191) reserves pipe 1, queue 0 for high-priority contexts, which fits the reports of KWin failing on `gfx_0.1.0`. §7d looks for that pipe's [debugfs ring](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_ring.c#L773-L789) `amdgpu_ring_gfx_0.1.0`.

In [Gamescope 3.17.3](https://github.com/ValveSoftware/gamescope/blob/3.17.3/src/rendervulkan.cpp#L543-L567) a real-time priority request depends on `HasCapSysNice()`. A permission error can cause a [retry at regular priority](https://github.com/ValveSoftware/gamescope/blob/3.17.3/src/rendervulkan.cpp#L688-L702) for the general queue and then all queues.

**G-25 [high for code].** The two boosters entered at 7.198.0 and left at 7.200.0, with manual removal reported 2026-09-19. The [VRAM manager](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_vram_mgr.c#L968-L976) registers a device-memory region, while the [GTT manager](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_gtt_mgr.c) has no `dmem` or `cgroup` references. Both files are unchanged in 7.4. [Cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) documents `dmem.capacity` for visible regions. [systemd PR 37079](https://github.com/systemd/systemd/pull/37079) is still unmerged.

**G-26 [high for hardware scope].** [Mesa's test override](https://docs.mesa3d.org/envvars.html) allows `RADV_FORCE_VRS` rates `2x2`, `1x2`, `2x1` and `1x1` on GFX10.3 and newer. [Pipeline checks](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_pipeline_graphics.c#L1766-L1775) can prevent forcing the rate. Explicit VRS and flat shading limit applicability. The [driver restricts `RADV_FORCE_VRS_CONFIG_FILE`](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_device.c#L1521-L1543) to GFX10.3 devices without dedicated VRAM. That excludes gfx1151. Never add either variable to `ENV_VARS`.

#### Added on 2026-12-22

| ID | Expected gain | Risk | Measurement gate | fish read |
|---|---|---|---|---|
| G-27 | Less input delay. No frame-rate gain. | Lower frame rate on Mesa before 26.3.3. Possible ban where libraries are replaced online. | §3d plus an external latency tool | §0d Mesa version |
| G-28 | CachyOS claims 5–20 % for v3 over baseline, without game data. | Replaces most packages at once. | Same title before and after, §3d | §7a repositories and architecture |
| G-29 | Restores the intended power budget if a profile overrides it. | None for the read. | G-1 power trace | §7c platform profile |
| G-30 | Unmeasured, and only if the TSC was rejected. | None for the read. | Repeat the title after fixing the cause | §7c clocksource |
| G-31 | Steadier frame times under CPU contention. | Can slow the other work. | §3d with one fixed background load | §7c slice test |
| G-32 | Shorter bursts on the 8060S, at 50.9 W instead of 37.7 W of graphics power. | A hand-written register value can hang the GPU. | None until upstream changes | §7d GPU clocks |
| G-33 | Unknown direction. | Less predictable wake latency. | One boot each way, §3d | §7c idle states |

**G-27 [high for code, unverified on host].** Start with the least invasive option.

1. **In-game Anti-Lag 2.** Mesa 26.3 [implements `VK_AMD_anti_lag` in RADV](https://docs.mesa3d.org/relnotes/26.3.0.html), and vkd3d-proton 3.2 [exposes it to Direct3D 12 titles](https://github.com/HansKristian-Work/vkd3d-proton/blob/v3.2/libs/vkd3d/device.c#L3856-L3866). No variable is needed. Before 26.3.3 its pacer could run away. [One report](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16959) has 60 fps falling to 20 for 20–50 s. The [fix](https://gitlab.freedesktop.org/mesa/mesa/-/commit/095f9492aad7da4311a91f5dd1750e6d6a8dc9cd) is in 26.3.3, and the repositories still list 26.3.2-3.
2. **Presentation mode.** Where a title renders well above 60 fps, compare mailbox with FIFO (G-7). Mailbox queues less and costs GPU power.
3. **Queue depth.** DXVK's [`dxgi.maxFrameLatency` and `d3d9.maxFrameLatency`](https://github.com/doitsujin/dxvk/blob/v3.2.1/dxvk.conf#L65-L72) cap queued frames per title through `DXVK_CONFIG`.
4. **Low-latency builds.** Proton-CachyOS accepts [`PROTON_DXVK_LOWLATENCY` and `PROTON_VKD3D_LOWLATENCY`](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2028-L2029) ([README](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L110-L111)). Both work at a fixed refresh rate. Variable refresh is an optional mode of the [DXVK fork](https://github.com/netborg-afps/dxvk-low-latency/blob/f0d10fa2e84c06e832b8f008ed203f88a4fd7215/README.md#L34-L36) only. The [vkd3d fork](https://github.com/netborg-afps/vkd3d-low-latency/blob/a578981e184166d0f151c12f373eb2e735a10d7e/README.md#L5) acts only in titles that use Reflex or waitable swapchains, without Anti-Lag 2 or frame generation. The opt-in [`LOW_LATENCY_LAYER`](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2079-L2081) overlaps native Anti-Lag. DXVK [warns about bans](https://github.com/doitsujin/dxvk/blob/v3.2.1/README.md#online-multi-player-games) when online games see replaced graphics libraries.

**G-28 [high for packaging, unverified on host].** CachyOS publishes [x86-64-v3, v4 and Zen 4/5 repositories](https://wiki.cachyos.org/features/optimized_repos/). The [default kernel](https://wiki.cachyos.org/features/kernel/) uses Clang ThinLTO, an AutoFDO profile and a 1000 Hz tick. Its [recipe](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/PKGBUILD#L53-L74) defaults to `-O3` and full preemption on every tier, so the generic and znver4 kernels differ only in their CPU target. On a baseline or v3 tier, moving to znver4 is the broadest software change available. Finish the T4 boot checks first and follow the wiki's migration steps.

**G-29 [high for code, medium for this board].** Linux's AMD PMF driver can own the same limits as the BIOS policy. Where firmware exposes the static slider, it [starts in `balanced` and applies that profile](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmf/sps.c#L424-L448), which writes [SPL, fPPT and sPPT](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmf/sps.c#L208-L226) on interface version 1 or a [combined limit pair](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmf/sps.c#L193-L206) on version 2. Its [ID table](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmf/core.c#L280-L287) covers the root IDs that AMD's sibling driver [also uses for model 70h](https://github.com/gregkh/linux/blob/v7.3.10/drivers/platform/x86/amd/pmc/pmc.c#L241-L246). With `power-profiles-daemon` masked, nothing moves the profile afterwards. If `amd-pmf` is not listed (§7c), the row closes for that boot.

**G-30 [high for mechanism].** Games read the clock constantly. The [ArchWiki](https://wiki.archlinux.org/title/Gaming) reports about 50 times higher `tsc` throughput than `hpet` or `acpi_pm` on a Zen 3 system. Expect `tsc`. On any other value, read the kernel log for the reason. Do not restore `tsc=reliable`, which [disables the stability checks](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L7963-L7969).

**G-31 [high for the interface].** Since Linux 6.12 an ordinary task can request its own EEVDF slice through [`chrt`](https://man.archlinux.org/man/chrt.1.en). The [ArchWiki](https://wiki.archlinux.org/title/Gaming) suggests the launch option `chrt -o -T 500000 %command%` for a 0.5 ms slice that child threads inherit. Leaving out the priority argument needs util-linux 2.42 or later.

**G-32 [high for the report, open upstream].** [drm/amd #6293](https://gitlab.freedesktop.org/drm/amd/-/work_items/6293) measures bursty GPU work on an 8060S. With 1.5 ms of work and a 1.5 ms gap, the average clock fell from 2,725 to 2,416 MHz and each burst took 1.94 ms instead of 1.46 ms. The reporter traced it to `RLC_PG_DELAY_3`, which Linux 7.3.10 and 7.4 [set to `0x1388`](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L5830) and Windows to `0xffffffff`. The runs used DPM `auto`, so the effect under this profile's `high` is unknown.

**G-33 [high for the conflict, low for this APU].** Sources disagree about capping C-states (T3-1). [Lenovo's Zen 5 server guide](https://lenovopress.lenovo.com/lp2210-tuning-uefi-settings-5th-gen-amd-epyc-processor-servers) recommends leaving them on except for low-jitter work. [SkatterBencher](https://skatterbencher.com/2022/10/26/update-on-ryzen-7000-c-state-boost-limit/) measured lower clocks on a Ryzen 9 7950X with them off until about eight cores were busy, on two 2022 AGESA versions. The larger loss came from a boost limiter that the author later found absent on one newer AGESA but [active again on Threadripper 7000](https://skatterbencher.com/2023/11/21/9-new-things-about-overclocking-ryzen-threadripper-7000/). [GameGPU](https://en.gamegpu.com/news/zhelezo/otklyuchenie-global-c-state-control-na-amd-ryzen-7000-i-9000-povyshaet-pokazatel-1-low-fps-na-5-10) reports 5–10 % better 1 % lows on desktop Ryzen without naming its benchmarks, and a 50–150 MHz lower single-thread boost on some models. All three describe the BIOS switch, not this kernel limit, and none covers this APU.

### 3c. Session and per-game launch checks

Use the game's own launch-options field for title-specific tests. Record the original value and restore it after each comparison.

- **Wayland and input.** The [tagged SLR launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2032-L2033) maps `PROTON_ENABLE_WAYLAND` and `PROTON_USE_WAYLAND` to `wayland`. With `WAYLAND_DISPLAY`, [the input branch](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2296-L2321) defaults `PROTON_NO_STEAMINPUT` to 1 and deletes `SDL_GAMECONTROLLER_IGNORE_DEVICES` when that switch is nonzero. An explicit 0 avoids that deletion there. The `sdlinput` branch deletes the list independently.
- **Proton diagnostics.** `PROTON_LOG=1` alone can leave the profile's four logging suppressions in place. The [SLR code](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L1974-L1989) supplies defaults for unset values. For a separate diagnostic run consult the [installer’s title-specific settings](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L203-L207) for `WINEDEBUG`, `DXVK_LOG_LEVEL`, `VKD3D_DEBUG` and `VKD3D_SHADER_DEBUG`.
- **OpenGL and Gamescope.** [MangoHud's launch guidance](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/README.md#L270-L296) uses `mangohud %command%` for OpenGL in Steam. The plain `MANGOHUD=1` switch enables the Vulkan layer. For Gamescope the supported route uses MangoApp and `--mangoapp`.
- **CachyOS wrapper.** [`game-performance`](https://github.com/CachyOS/CachyOS-Settings/blob/984681c7d143641944ab7caf50817017bcd2af8d/usr/bin/game-performance) prefers `powerprofilesctl` and then `tlpctl`. With neither executable it exits 1 before starting the game. With no listed performance profile it executes the game directly.
- **FSR 4.** The profile retired five global names, `PROTON_FSR4_RDNA3_UPGRADE`, `FSR4_UPGRADE`, `PROTON_FSR4_UPGRADE`, `FSR4_WATERMARK` and `PROTON_FSR4_INDICATOR`, between 7.105.9 and 7.195.0. The [SLR launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2612-L2618) adds `fsr4` before checking the override. Its [helper](https://github.com/loathingKernel/umu-protonfixes/blob/f346a31a540d1708bf26ee8f5c44519acfb03a29/upscalers.py#L55-L66) searches a manifest by substring and can fall back to its last eligible entry. `PROTON_FSR4_MODEL` [selects the model](https://github.com/CachyOS/proton-cachyos/blob/368e7abcaf0f03109161ad311d3b4b49d6a035f8/README.md#L114). `fp8` and `int8` need FSR 4.1.1 or later, `int8_lite` and `int8_rdna2` need 4.1.2. No source names the fastest choice for gfx1151, so compare quality and frame time per title. Treat the [installer README's version example](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#L254-L257) as a request. [The indicator](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton#L2435-L2438) requests watermarks.
- **Steam recording.** CachyOS documents `LD_PRELOAD="" %command%` for [stutter caused by Steam's Game Recorder](https://wiki.cachyos.org/configuration/gaming/). It also stops the Steam overlay. Turning recording off tests the same cause without that side effect.
- **Mesa 26.3 regressions.** [#17243](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17243) has War Thunder's minimum falling from 126–164 to under 50 fps between 26.2.7 and 26.3.2 on an RDNA 2 card. No gfx1151 report was found. If a title slowed after that update, rule this out before tuning.
- **Open RADV hangs on gfx1151.** Two reports are independent of the kernel in A5. [#16943](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/16943) needs a partial clear of a compressed color target. [#17321](https://gitlab.freedesktop.org/mesa/mesa/-/work_items/17321) hangs 3DMark Time Spy in 16 of 16 runs on 6.18, 7.3.9 and 7.4-rc7. `RADV_DEBUG=nodcc` cleared the first reproducer. `RADV_DEBUG=syncshaders` cleared the second at roughly half the score. Use either only for a title that hangs, after classifying the failure with §7d.

**Optional checks during an active game and audio session.** The file search covers the ordinary home directory only.

```fish
type --all gamescope mangoapp mangohud powerprofilesctl tlpctl
lscpu --extended=CPU,CORE,SOCKET,CACHE,ONLINE
if command --query pw-top
    pw-top --batch-mode --iterations=3
end
find "$HOME" -maxdepth 1 -type f -name '*.csv' -not -name '*_summary.csv' -size +0c -mmin -10 -print
for attr in /sys/kernel/mm/transparent_hugepage/enabled /sys/kernel/mm/transparent_hugepage/hugepages-*/enabled /sys/devices/system/cpu/cpufreq/policy*/amd_pstate_floor_count /sys/fs/cgroup/dmem.capacity
    if test -r "$attr"
        printf '%s\n' "$attr"
        cat "$attr"
    end
end
```

### 3d. Reproducible measurement method

**Suggested protocol [medium].** Refuse a numerical verdict if either side lacks a valid trace.

1. Record game build, scene, graphics settings, output and render resolution, refresh, cap, presentation mode, kernel, firmware, Mesa and Proton. Keep the 85 W setting, fan mode, placement and background workload fixed. Keep frame generation off, or identical on both sides, and say whether the capture includes generated frames.
2. Warm the title consistently. Analyze cold shader compilation separately from repeat runs. Keep the benchmark route, camera and duration fixed. Change a single variable. Alternate the order of A and B, using at least three paired runs as an initial screen.
3. Inspect the raw timeline for gaps, invalid frames, loading screens and mismatched durations. Define exclusions before testing. Keep raw files. Count valid frames and use the same aggregation method on both sides.
4. For each run report median, p99 and p99.9 frametime in milliseconds and the share of late frames, longer than 1.5 refresh intervals. At a cap equal to the refresh rate, about half of a perfect run measures slightly over one interval. Use the ordinary median and the ascending nearest ranks `ceil(0.99 × N)` and `ceil(0.999 × N)`. App-frame overruns are a proxy for pacing. Only a display-side trace establishes actual missed refreshes.
5. Define the 1% low here as 1,000 divided by the arithmetic mean in milliseconds of the slowest `ceil(0.01 × N)` valid frames. Use `ceil(0.001 × N)` for the 0.1% low. Report the tail sample count. At 60 frames/s a ten-minute capture gives roughly 36,000 frames and only 36 frames in the slowest 0.1%.
6. Compare paired differences and show their spread. Decide the smallest meaningful gain in advance. Repeat if direction varies or the effect is comparable to run-to-run noise. Mark such a result inconclusive. A repeatable measured null retires the tested combination.

**Use the raw CSV [high].** MangoHud 0.8.4's [summary writer](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L106-L117) uses [a selected rank](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/fps_metrics.h#L53-L86) for its percentage lows. These differ from the slow-tail means above. This calculator implements these definitions. It returned the expected values on 40 synthetic captures. Substitute the active refresh rate and a reviewed raw capture.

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
        printf "1%% low %.2f fps  0.1%% low %.2f fps  late frames %.2f%%\n", low(0.01), low(0.001), 100 * late / NR
    }'
```

Record each comparison in this form.

| Candidate and run | A / B change | Valid frames and duration | Median / p99 / p99.9 ms | 1% / 0.1% lows | Late frames | Power and quality | Verdict |
|---|---|---|---|---|---|---|---|
| No capture supplied | — | — | — | — | — | — | `not_determinable` |

### 3e. Shortlist by effort and symptom

1. Confirm a kernel outside 7.3.0–7.3.10 (A5), then check G-14, G-9 and G-12 before a benchmark.
2. Establish G-1 and the active refresh mode.
3. For uneven presentation, separate G-7 from G-18. For a GPU-bound title missing deadlines, test G-15 and then G-6.
4. For online stalls, run G-8 separately from local rendering tests. For audio glitches use G-13. For input latency use G-27. For pressure-related stalls start with G-2 and G-3 observations.
5. For suspected CPU locality issues, verify topology for G-16. Record G-23 as a capability only.
6. Read G-28, G-29 and G-30 once per installation. Try G-31 only under CPU contention.

### 3f. Protected decisions

- Keep the 7.217.0 governor choice, EPP `performance` and DPM `high`. Do not restore `profile_peak` or a manual profile.
- Keep the 32 GiB reservation, absence of TTM overrides, THP decision and withdrawn boosters.
- Respect the 2026-08-15 rejection of `scx-tools`, `scx-scheds` and `scx_loader.service`. Leave `preempt=` and both removed `net.core.netdev_budget` controls outside the profile.
- Leave `vm.page-cluster` with the vendor. Retain the HUD `vram` field and interpret it alongside GTT.
- Keep the PCIe, host DNS, LE Audio and headset-role decisions in §2. No adaptive-sync or BIOS change is proposed.

### 3g. Levers reviewed on 2026-12-22 and not added

| Lever | Current source | Why it stays out |
|---|---|---|
| `tsc=reliable` | [ArchWiki Gaming](https://wiki.archlinux.org/title/Gaming) | Disables the checks that catch a bad TSC. |
| `vm.swappiness=10` with zswap | Same page | Written for disk swap. The [kernel documentation](https://docs.kernel.org/admin-guide/sysctl/vm.html#swappiness) allows values beyond 100 for in-memory swap. |
| `vm.watermark_boost_factor=1` and `vm.watermark_scale_factor=500` | Same page | The profile's 0 and 125 follow the [zram recipe](https://wiki.archlinux.org/title/Zram). |
| `vm.page_lock_unfairness=1` | [Kernel documentation](https://docs.kernel.org/admin-guide/sysctl/vm.html#page-lock-unfairness) | Documented, default 5, no result for this host. It would be a tenth sysctl in both scripts. |
| MGLRU `5`, `nr_migrate=8`, `sched_cfs_bandwidth_slice_us=3000` | ArchWiki Gaming | Boot-time sysfs, debugfs and sysctl writes nobody here has measured. |
| THP `never` | ArchWiki Gaming | Owner decision (G-11). The page itself states a performance cost. |
| SMT off | ArchWiki Gaming | BIOS change, outside the scope. |
| `scx_lavd`, `scx_cosmos` | ArchWiki Gaming | sched_ext was rejected on 2026-08-15. |
| Real-time kernel | [CachyOS kernel FAQ](https://wiki.cachyos.org/features/kernel/) | The FAQ says it does not improve gaming performance. |
| ADIOS for NVMe | [CachyOS tweaks](https://wiki.cachyos.org/configuration/general_system_tweaks/) | The kernel includes it. The profile pins `none`. Revisit only with measured storage latency under mixed load. |
| BBRv3 | [CachyOS kernel features](https://wiki.cachyos.org/features/kernel/) | A separate `bbr3` module beside the `bbr` the profile selects. It shapes TCP throughput and queueing, not frame time. |
| `bpftune-gaming` | [Tuner guide](https://github.com/KyleGospo/bpftune/blob/f562f776aac16478a2eeae1bf4871a66dd0070c3/docs/bpftune-gaming.rst), packaged by CachyOS since September 2026 | Rewrites socket limits and NAPI budgets while a game sends steady UDP. That reverses the netdev-budget decision (§3f), and the guide gives no measurements. |
| `gpu_sched.sched_policy=2` | [GPU scheduler, 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/scheduler/sched_main.c#L87-L94) | The new fair policy [helps short jobs beside heavy GPU clients](https://ratatoskr.run/dri-devel/2026/03/9271478/t). The kernel marks it experimental and keeps FIFO. It would be a 16th kernel parameter. |

The Mesa source links use a third-party mirror cross-checked against Mesa's own documentation.

<a id="upstream"></a>

## 4. Upstream evidence and decisions

The source checks below are dated **2026-12-22**. Pages that could not be re-read are listed in [Sources](#source-register).

### 4a. Boot manager, presets and command-line ownership

[high] **T4-9 applies to the listed package.** Both generators put all 15 `KERNEL_PARAMS` in `/etc/kernel/cmdline` and in `LINUX_OPTIONS`. The former also includes `rw` and `root=UUID=…`. Compare [ry-install L899–908](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L899-L908) and [ry-verify L662–672](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L662-L672). The following assumes regular entries, both files current, a nonempty cmdline and no overrides. Each source script's SHA-512 matched its revision's first PKGBUILD checksum.

| Package recipe | Source SHA-512 prefix | How the regular entry gets its options | Fallback consequence |
|---|---|---|---|
| [21-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/423e8a07f1138a1a00da03d842e7baf071892cae/systemd-boot-manager/sdboot-manage#L173-L212) | `4376edb889cb` | Generated boot options plus `LINUX_OPTIONS`. | The [fallback existence test](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/423e8a07f1138a1a00da03d842e7baf071892cae/systemd-boot-manager/sdboot-manage#L181-L213) omits the ESP prefix. If generated, the dedicated fallback list contains only `quiet`. |
| [22-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/d9699555fb1c294b9e6d1b943437dbc0cc1b5576/systemd-boot-manager/sdboot-manage#L298-L347) | `16b23c4c7304` | A populated cmdline is used directly. An absent or empty input takes the generation path. | No separate fallback entry on this path. |
| [23-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/b096d39725c06dc0caf1f76d2f7ba8ab3b5bb8fc/systemd-boot-manager/sdboot-manage#L298-L349) | `8f5b22e0141b` | Appends `LINUX_OPTIONS` to a populated cmdline. | Same fallback limitation. |
| [24-1, package captured 2026-12-13](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-manage#L291-L360) | `76c0f0b67664` | Same append behavior. | A fallback file alone does not produce a fallback entry. |
| [24-1, December 7 recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/systemd-boot-manager/sdboot-manage#L300-L372) | `9bee37a2aa6f` | Same append behavior. [A change on December 7](https://github.com/CachyOS/CachyOS-PKGBUILDS/commit/4319674eb456b0cf2986f9533f703e295f688582) skips `linux-cachyos-eac` without changing the package version. | Same as the packaged 24-1. |
| [25-1, matches §0c package](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L225-L316) | `b2604fba8b80` | Same append behavior. A stale, missing or empty file is handled differently (T4-9). | None. The `linux-cachyos-eac` skip is now packaged. |

**Four separate checks matter before relying on the next boot.**

1. **Entry survival.** With `REMOVE_EXISTING=yes`, 24-1 and [25-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L383-L387) remove every regular `*.conf` file below the entry directory, backup subdirectories included, before checking the new images. `PRESERVE_FOREIGN=yes` does not protect them ([24-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-manage#L149-L151), [unchanged in 25-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L153-L156)). The deleted files include the `cachyos-eac.conf` entry that [`eac-setup`](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/bin/eac-setup#L616-L648) writes for [Easy Anti-Cheat titles](https://wiki.cachyos.org/configuration/easy_anti_cheat/). The manager then [skips that kernel](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L93-L96), so run `sudo eac-setup` after each regeneration. Its entry appends `iommu.passthrough=0`, which overrides this profile's `iommu=pt` for that boot. The packaged `linux-cachyos-eac` is 7.3.9-1, so A5 applies to it too.
2. **Actual option sequence.** With 23 or later, an ordinary generated line has **32 argument words** after `options` (§7b). If one input is stale, a conflicting value or removed token can survive. Inspect both sources and the [later drop-ins](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L72-L80).
3. **Correct root and usable image.** [ry-verify's entry check](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L1410-L1436) searches for each expected token but cannot reject an extra conflicting one or guarantee the intended root UUID.
4. **Complete kernel inventory.** The [regular-entry path](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-manage#L309-L370), [also in 25-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/fee2620ddfaf7af1f4e07b2d2df8e4d225e72eee/systemd-boot-manager/sdboot-manage#L368-L457), can skip a kernel if either image is missing or empty. Its final directory test uses `ls -A`. A subdirectory, unrelated file or another kernel's entry can satisfy it. On finding the manager’s UKI override markers, pause before any regeneration. This path can strip a marked preset block and invoke the mkinitcpio install helper when images are missing, even when ry-install did not request a direct image rebuild.

[high] Arch's [mkinitcpio manual](https://man.archlinux.org/man/mkinitcpio.8.en) defines `--allpresets` in terms of actual preset files. The [42.2-1 package](https://geo.mirror.pkgbuild.com/core/os/x86_64/mkinitcpio-42.2-1-any.pkg.tar.zst) ships only `default` in `usr/share/mkinitcpio/hook.preset`. Its `etc/mkinitcpio.conf` uses the pair's 11 hooks in the same order, with an empty `MODULES` array where the pair adds `amdgpu`.

```fish
pacman --query systemd-boot-manager mkinitcpio
sha512sum /usr/bin/sdboot-manage
findmnt --noheadings --output SOURCE,FSTYPE,FSROOT,UUID --target /
findmnt --noheadings --output SOURCE,FSTYPE,TARGET --mountpoint /boot
sudo bootctl --no-pager list
sudo find /etc/mkinitcpio.d -maxdepth 1 -type f -name '*.preset' -exec grep -HE '^[[:space:]]*(export[[:space:]]+)?(PRESETS[+]?|[[:alnum:]_]+_(image|config))=' '{}' +
```

Run this read-only inspection only on the specified `/boot` layout. Redact UUIDs and sensitive options before sharing.

```fish
sudo find /boot/loader/entries -maxdepth 1 -type f -iname '*.conf' -exec grep -HE '^[[:space:]]*(title|linux|initrd|options)[[:space:]]' '{}' +
```

### 4b. Kernel releases, EPP and idle controls

[high] The [CachyOS configuration](https://github.com/CachyOS/linux-cachyos/blob/681a96e8ab7f6c15b96b690a8d1fb7f78d5830e5/linux-cachyos/config) sets `X86_AMD_PSTATE_DEFAULT_MODE=3` ([active](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/Kconfig.x86#L55-L67)), `PCIEASPM_DEFAULT=y`, `IOMMU_DEFAULT_DMA_LAZY=y`, `TRANSPARENT_HUGEPAGE_ALWAYS=y`, `ZSWAP_DEFAULT_ON=y`, `CGROUP_DMEM=y`, `DRM_ACCEL_AMDXDNA=m` and `NTSYNC=m`. Both lockup detectors are compiled in.

| Source | Driver behavior | Consequence for this profile |
|---|---|---|
| [v7.2](https://github.com/torvalds/linux/blob/v7.2/drivers/cpufreq/amd-pstate.c#L1398-L1432) | A separate dynamic EPP switch can block manual writes. The driver registers `amd_dynamic_epp`. | The old T0-6 reading applies to that interface alone. |
| [v7.3.10 EPP writer](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c#L1398-L1496) | The driver accepts a per-policy `dynamic` preference, subject to policy and platform support. The literal `custom` is refused. The performance policy refuses dynamic and positive EPP values. | The five choices in both scripts are deliberately narrower. |
| [v7.3.10 limits](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c#L680-L712) | The performance policy uses a BIOS minimum if supplied, otherwise nominal performance, bounded by the maximum. Other policies derive the minimum from the policy frequency limit. | The EPP preference and the governor's minimum are separate controls. |
| [v7.4](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.c#L1470-L1522) | The performance policy makes an exception for the selected performance EPP value. [Tables](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.h#L173-L205) still list seven names. | [Per-SoC values](https://github.com/torvalds/linux/blob/v7.4/drivers/cpufreq/amd-pstate.c#L169-L198) cover Zen 6 clients only. |

**`amd_dynamic_epp=` is gone.** The [v7.3 parameter list](https://github.com/torvalds/linux/blob/v7.3/Documentation/admin-guide/kernel-parameters.txt#L504) still had it. The [v7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt) and [v7.4](https://github.com/torvalds/linux/blob/v7.4/Documentation/admin-guide/kernel-parameters.txt) lists omit it. The [v7.3.10 driver](https://github.com/gregkh/linux/blob/v7.3.10/drivers/cpufreq/amd-pstate.c#L2380-L2381) registers only `amd_pstate` and `amd_prefcore`.

```fish
if test -r /proc/config.gz
    zgrep -E '^CONFIG_(X86_AMD_PSTATE_DEFAULT_MODE|PCIEASPM_DEFAULT|IOMMU_DEFAULT_[A-Z_]+|TRANSPARENT_HUGEPAGE_ALWAYS|ZSWAP_DEFAULT_ON|CGROUP_DMEM|DRM_ACCEL_AMDXDNA|NTSYNC|SOFTLOCKUP_DETECTOR|HARDLOCKUP_DETECTOR)=' /proc/config.gz
end
for policy in /sys/devices/system/cpu/cpufreq/policy*
    grep -H . $policy/scaling_driver $policy/scaling_governor $policy/scaling_min_freq $policy/energy_performance_preference $policy/energy_performance_available_preferences
    if test -e $policy/amd_pstate_floor_freq
        grep -H . $policy/amd_pstate_floor_freq
    end
end
```

### 4c. Parameter meaning and readback

[high] Modes are **source declarations** in Linux v7.3.10.

| Token or key | Type and mode | How to interpret it |
|---|---|---|
| [`processor.max_cstate`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/acpi/processor_idle.c#L43) | uint, 0400 | Requires privileged readback. |
| [`pcie_aspm.policy`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/pci/pcie/aspm.c#L1682-L1683) | callback, 0644 | The selected value is bracketed. [Performance policy](https://github.com/gregkh/linux/blob/v7.3.10/drivers/pci/pcie/Kconfig#L110-L114) requests L0s/L1 off. |
| [`mt7925e.disable_aspm`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/net/wireless/mediatek/mt76/mt7925/pci.c#L595-L652) | bool, 0644 | Probe requests ASPM disable for the explicit flag or MT7927 hardware. The latter is not a reason to remove the MT7925 setting. |
| [`nvme_core.default_ps_max_latency_us`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/nvme/host/core.c#L77) | ulong, 0644 | The default latency budget does not measure current power state on either drive. |
| [`usbcore.autosuspend`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/usb/core/usb.c#L69) | int, 0644 | A default delay does not establish every device's runtime PM state. |
| [`btusb.enable_autosuspend`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/bluetooth/btusb_main.c#L4858) | bool, 0644 | The declaration is in `btusb_main.c` for this release. |
| [`ipv6.disable`](https://github.com/gregkh/linux/blob/v7.3.10/net/ipv6/af_inet6.c#L82) | int, 0444 | The module option and interface-specific sysctls have different scope. |
| [`zswap.enabled`](https://github.com/gregkh/linux/blob/v7.3.10/mm/zswap.c#L97) | callback, 0644 | Both a boot token and a later vendor rule can yield the disabled state. |

- [`nowatchdog`](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L4712-L4714) disables the soft and hard lockup detectors. [`kernel.nmi_watchdog`](https://docs.kernel.org/admin-guide/sysctl/kernel.html#nmi-watchdog) controls the hard detector on x86.
- [`clearcpuid`](https://github.com/gregkh/linux/blob/v7.3.10/arch/x86/kernel/cpu/common.c#L1772-L1782) remains test-only and can taint the kernel.

### 4d. GPU memory, firmware and scheduling

**A4 [high] · The scheduler image has a readable revision.** GC 11.5.1 images changed on [May 7](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/62dfb617c8f699b27fd6705f28718ffbc4f99a94), [August 10](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/385ed4e463c28bc6b2a9faf24f438854db2ae576), [September 11](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/617fe7d035e7cbf7055804864a9d269a480becb5) and [October 16](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/7a4a30b05a998a54e98a6019b9741c7f7c0b8521). The Git blob for `amdgpu/gc_11_5_1_mes_2.bin` is `333d7d54e4814248d887c1365296dce4ddeb087b` at that last commit, at [20261019](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/blob/20261019/amdgpu/gc_11_5_1_mes_2.bin) and at [20261124](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/blob/20261124/amdgpu/gc_11_5_1_mes_2.bin), the newest tag.

The common header's version is zero. Linux v7.3.10 instead reads the [little-endian word](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c#L775-L818) at byte **352** of the decompressed image ([256-byte header](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.h#L440-L471) plus 24 four-byte words) and applies the [12-bit mask](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.h#L40). The sampled March, May, August, September, October and November release images respectively gave `0x86`, `0x88`, `0x91`, `0x92`, `0x96` and `0x96`. The driver can use an alternate image and [checks for differences](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c#L852-L861) against the [hardware register](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c#L1238-L1262). [ROCm #6165](https://github.com/ROCm/legacy-rocm-build/issues/6165), closed when last readable on 2026-12-13, concerns a compute workload and sets no safe minimum for games.

| Item | Source result [high] | Decision |
|---|---|---|
| TTM and UMA | [TTM](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/ttm/ttm_tt.c#L475-L485) uses the supplied page count when its limit is zero. [AMD ROCm 10.2](https://rocm.docs.amd.com/en/docs-10.2.0/reference/system-optimization/rdna3-5.html) discusses small reservations and an increased limit for compute. | G-2 remains closed by the owner. |
| Power envelope | [AMD](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) rated the processor at 55 W default, 45–120 W configurable and 100 °C maximum when last readable on 2026-12-13. G-1 gives a second source for the power figures. [Beelink](https://www.bee-link.com/products/beelink-gtr9-pro-amd-ryzen-ai-max-395) lists 120 W default and advertises 140 W peak on its product page. | Retain the 85 W owner setting as a test assumption [medium]. The two project READMEs assume a 90 °C firmware limit. Confirm both settings locally and read G-29. |

### 4e. Memory, vendor packages and network policy

- **Swappiness [high].** The tagged [vendor sysctl file](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/sysctl.d/70-cachyos-settings.conf) sets 100 and the [zram rule](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/udev/rules.d/30-zram.rules#L13-L14) requests 150. The unreleased head of that repository changes only `kernel.sysrq`, to 176. §8c lists all 12 tagged sysctls and the [generator](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/systemd/zram-generator.conf) settings. [File ordering](https://man.archlinux.org/man/sysctl.d.5.en) puts the pair's `95-` after `70-`. The [ArchWiki recipe](https://wiki.archlinux.org/title/Zram) suggests 180, watermark boost 0, scale 125 and page cluster 0.
- **Map count [high].** [Linux v7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/mm/mmap.c#L1498-L1504) uses an integer handler with lower bound zero and no smaller explicit upper bound. `2147483642` is five below the signed 32-bit maximum.
- **Gaming dependencies [high].** [`cachyos-gaming-meta` 1:1.0.0-9](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/e1a3f78a07cbd9f028956da03aaa1c7d7b88d031/cachyos-gaming-meta/PKGBUILD) requires Proton SLR, umu-launcher, protontricks, Wine and winetricks. Its [`99-splitlock.conf`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/e1a3f78a07cbd9f028956da03aaa1c7d7b88d031/cachyos-gaming-meta/99-splitlock.conf) sets `kernel.split_lock_mitigate=0`. [Trap mitigation](https://github.com/gregkh/linux/blob/v7.3.10/arch/x86/kernel/cpu/bus_lock.c#L248-L276) and `split_lock_detect=off` are different controls. CachyOS kernels already [turn the split-lock delay off by default](https://github.com/CachyOS/linux/blob/cachyos-7.3.10-1/arch/x86/kernel/cpu/bus_lock.c#L50-L54).
- **Network budget [high].** [Red Hat](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/tuning-the-network-performance_monitoring-and-managing-system-status-and-performance) illustrates 600 packets and 4000 microseconds after examining processing pressure. [ESnet](https://fasterdata.es.net/host-tuning/linux/100g-tuning/other-tuning/) also lists 600/4000, together with a much larger backlog for some WAN workloads. Keep the two budget keys absent.
- **Ethernet [high].** Compare the [v6.15](https://github.com/torvalds/linux/blob/v6.15/drivers/net/ethernet/realtek/r8169_main.c) and [v6.16 PCI tables](https://github.com/torvalds/linux/blob/v6.16/drivers/net/ethernet/realtek/r8169_main.c#L226-L231). The latter includes RTL8127, as does [v7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/net/ethernet/realtek/r8169_main.c#L247).
- **Firewall [high].** [Gentoo's workstation examples](https://wiki.gentoo.org/wiki/Nftables/Examples) drop invalid packets before accepting loopback, and two of the three accept established traffic first. [ArchWiki examples](https://wiki.archlinux.org/title/Nftables) put loopback first. The nftables wiki's [quick reference](https://wiki.nftables.org/wiki-nftables/index.php/Quick_reference-nftables_in_10_minutes) and [workstation example](https://wiki.nftables.org/wiki-nftables/index.php/Simple_ruleset_for_a_workstation), unread this time, also differed in the previous edition. No universal order follows.
- **DNS [high].** [systemd-resolved](https://man.archlinux.org/man/systemd-resolved.8) selects the best matching routing domain. Equal matches may fan out. Unmatched queries can use both default-route links and global servers. A route-only root domain catches less-specific traffic but cannot override a more-specific match. Keep upstream DNS selection outside this profile.
- **Congestion control [high].** Upstream's `bbr`, version 1, [can use `fq`, and otherwise paces with one timer per socket](https://github.com/gregkh/linux/blob/v7.3.10/net/ipv4/tcp_bbr.c#L56-L58), which may cost more.

```fish
sysctl vm.swappiness vm.page-cluster vm.watermark_boost_factor vm.watermark_scale_factor vm.max_map_count
sysctl kernel.watchdog kernel.nmi_watchdog net.core.netdev_budget net.core.netdev_budget_usecs
zramctl
ip -4 route show default
readlink -f /etc/resolv.conf
resolvectl status
```

### 4f. Graphics stack, game runtime and desktop

| Decision | Checked implementation and boundary |
|---|---|
| Keep `RADV_PERFTEST=nggc,nircache` pending measurements | The [culling path](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L2819-L2828) checks the opt-in on GFX11+ and honors `nonggc`. The [cache switch](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_device.c#L1310) reaches [graphics compilation](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_pipeline_graphics.c#L2457-L2481). |
| Check actual Vulkan capability | The [device code](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.3/src/amd/vulkan/radv_physical_device.c#L851) gates `EXT_descriptor_heap` on the absence of the debug disable flag. Compare the selected ICD's advertised extensions. |
| Leave Proton choices per title | The [documented NTsync opt-out](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/README.md#L328) and [vendor module-load request](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/modules-load.d/ntsync.conf) cannot establish actual use by one prefix. |
| Preserve the HUD and RAPL permissions | MangoHud 0.8.4 [can take APU temperature first](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/cpu.cpp#L295-L311). Keep [restricted energy access](https://github.com/torvalds/linux/commit/949dd0104c496fa7c14991a23c03c62e44637e71). Leaving `cpu_temp` off also avoids the 0 °C reading in T1-1. |
| Keep `GSK_RENDERER=gl` and `POWERDEVIL_NO_DDCUTIL=1` | [GTK's documented renderer set](https://docs.gtk.org/gtk4/running.html#gsk_renderer) includes `gl`. [4.17.4](https://github.com/GNOME/gtk/blob/4.24.2/NEWS#L3281-L3312) removed the old renderer and [4.19.1](https://github.com/GNOME/gtk/blob/4.24.2/NEWS#L2650-L2680) accepted `gl` for the current one. [KDE](https://github.com/KDE/powerdevil/blob/v6.8.4/daemon/controllers/ddcutildetector.cpp#L86) checks a positive integer. |

[high] The [26.3.2](https://gitlab.freedesktop.org/mesa/mesa/-/raw/mesa-26.3.2/src/amd/vulkan/radv_instance.c) and [26.3.3](https://gitlab.freedesktop.org/mesa/mesa/-/raw/mesa-26.3.3/src/amd/vulkan/radv_instance.c) RADV parsers on Mesa GitLab share one Git blob, `ea450f1f0c772711d2027bfb12b5d17f43f04004`, so packaged 26.3.2 and upstream 26.3.3 parse `nggc` and `nircache` identically.

### 4g. Source rating of every managed setting

Rated on 2026-12-22 against Linux 7.3.10 and 7.4, the packages in §0d and the vendor guides. **Current** means the setting still exists and does what the profile assumes. **Disputed** means credible sources disagree about the benefit. **Contradicted** means a source shows it failing its purpose in a named case. **Superseded** means nothing reads it any more. A rating is not a measured gain.

| Setting | Rating | Source | Limit or conflict |
|---|---|---|---|
| `amd_pstate=active` | Current | [Parameter list](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L476-L498) | Same as the CachyOS default (T2-4). |
| Governor `powersave`, EPP `performance` | Current | [amd-pstate](https://docs.kernel.org/admin-guide/pm/amd-pstate.html), [CachyOS guide](https://wiki.cachyos.org/configuration/general_system_tweaks/), [frame times on another AMD APU](https://ratatoskr.run/lkml/2026/07/17328179) (T5) | CachyOS's [`game-performance` wrapper](https://wiki.cachyos.org/configuration/gaming/) switches to the `performance` governor during a game. Masking power-profiles-daemon disables that here (§3c). |
| GPU level `high` | Current | [AMDGPU](https://docs.kernel.org/gpu/amdgpu/thermal.html) | It does not prevent the A5 hang (T5). One [compute report](https://github.com/ROCm/TheRock/issues/10703), seen only through a search index, has page faults above about 2.1 GHz. |
| `processor.max_cstate=1` | Disputed | [cpuidle](https://docs.kernel.org/admin-guide/pm/cpuidle.html) | Wake latency against peak boost (G-33). |
| `pcie_aspm.policy=performance`, `mt7925e.disable_aspm=1` | Current | §4c | Linux 7.4 [honors a driver's ASPM-off request](https://github.com/torvalds/linux/blob/v7.4/drivers/pci/pcie/aspm.c#L1509-L1523) even without OS control. |
| `nvme_core.default_ps_max_latency_us=0`, `usbcore.autosuspend=-1`, `btusb.enable_autosuspend=n` | Current | §4c | Wake-latency choices with no frame-time evidence. |
| `iommu=pt` | Current | [Parameter list](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L2615-L2622) | Trades DMA isolation (§6a). |
| `ipv6.disable=1`, `zswap.enabled=0` | Current | §4c | The vendor zram rule also turns zswap off. |
| `nowatchdog`, `kernel.nmi_watchdog=0` | Current | §4c | The sysctl repeats the vendor value. |
| `split_lock_detect=off` | Current | [Parameter list](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L7260-L7297) | Matters only where the CPU supports detection. CachyOS already skips the penalty (§4e). |
| `fsck.mode=force`, `fsck.repair=yes`, `quiet` | Current | T3-3, [parameter list](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/kernel-parameters.txt#L5578) | Boot time and messages. `fsck.repair=yes` also accepts every repair prompt, not only the safe ones (§6c). |
| `net.core.default_qdisc=fq`, `net.ipv4.tcp_congestion_control=bbr` | Current | [tcp_bbr.c](https://github.com/gregkh/linux/blob/v7.3.10/net/ipv4/tcp_bbr.c#L56-L58) | Selects upstream BBR, not CachyOS's separate BBRv3 module (§3g). |
| `net.ipv4.tcp_notsent_lowat=16384`, `net.ipv4.tcp_slow_start_after_idle=0` | Current | [ip-sysctl, lowat](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/networking/ip-sysctl.rst#L1245-L1256) and [idle](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/networking/ip-sysctl.rst#L932-L943) | Affect only data this host sends. |
| `vm.compaction_proactiveness=0` | Current | [vm.rst](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/sysctl/vm.rst#L119-L132) | The same page warns that compaction can cause latency spikes. |
| `vm.max_map_count=2147483642` | Current | [vm.rst](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/sysctl/vm.rst#L461-L473) | Application compatibility, not speed. |
| `vm.watermark_boost_factor=0`, `vm.watermark_scale_factor=125` | Disputed | [vm.rst](https://github.com/gregkh/linux/blob/v7.3.10/Documentation/admin-guide/sysctl/vm.rst#L1155-L1190), [zram recipe](https://wiki.archlinux.org/title/Zram) | ArchWiki Gaming suggests 1 and 500 (§3g). |
| `RADV_PERFTEST=nggc,nircache` | Disputed | G-6 | Upstream has not settled GFX11 culling. |
| `MESA_SHADER_CACHE_MAX_SIZE=16G` | Contradicted for Proton's per-game cache | G-12 | The single-file backend ignores the limit. |
| `PROTON_LOCAL_SHADER_CACHE=1` | Current | G-12 | Hold Steam's pre-caching state fixed. |
| `MANGOHUD=1` and 21 HUD directives | Current | [0.8.4 parameters](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay_params.h#L40-L191) | Every name also exists in 0.8.5-rc1. |
| `MANGOHUD_DLSYM=1` | Superseded | G-10 | Harmless. |
| `DXVK_LOG_LEVEL`, `VKD3D_DEBUG`, `VKD3D_SHADER_DEBUG`, `WINEDEBUG` | Current | [DXVK](https://github.com/doitsujin/dxvk/blob/v3.2.1/README.md#L87), [vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton/blob/v3.2/README.md#L217-L220) | Hide diagnostics (§3c). |
| `GSK_RENDERER`, `POWERDEVIL_NO_DDCUTIL`, `SDL_GAMECONTROLLER_IGNORE_DEVICES` | Current | §4f, [SDL 3.4](https://github.com/libsdl-org/SDL/blob/release-3.4.0/include/SDL3/SDL_hints.h#L960) | Desktop and input behavior only. |
| udev rules, mkinitcpio, sdboot-manage | Current | §§4a, 8c | NVMe `none` repeats the vendor rule and the hooks match Arch's default. CachyOS's installer [left `kms` out from November 2026](https://cachyos.org/blog/2611-november-release) and waits for the driver instead. |
| NetworkManager, resolved, logind, loader | Current | [NetworkManager](https://www.networkmanager.dev/docs/api/latest/NetworkManager.conf.html), [resolved](https://man.archlinux.org/man/resolved.conf.5.en), [loader](https://man.archlinux.org/man/loader.conf.5.en) | `wpa_supplicant` is already the default backend. |
| BlueZ and WirePlumber | Current | [BlueZ 5.88](https://github.com/bluez/bluez/blob/5.88/src/main.conf#L406-L417), [WirePlumber](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/bluetooth.html) | `AutoEnable=true` is already the default. `ReconnectAttempts=3` is below BlueZ's 7. |
| Regulatory domain `US`, dispatcher log level | Current | [Linux wireless](https://wireless.docs.kernel.org/en/latest/en/developers/regulatory.html), [systemd.exec](https://man.archlinux.org/man/systemd.exec.5.en) | The domain must match the real country (§8c). The log level is housekeeping. |
| nftables | Current | §4e | Rule order is a choice, not a speed setting. |
| fstab `noatime,lazytime,commit=10` | Current | [ext4](https://docs.kernel.org/admin-guide/ext4.html) | Up to ten seconds of metadata can be lost, and older file data through delayed allocation (§6c). |

<a id="corrections"></a>

## 5. Corrections and limits

### 5a. Corrections to the previous brief

[high] Earlier corrections are now part of the sections they affect. This edition corrects the following.

| 7.310.0 r2 said | Correct now | Evidence |
|---|---|---|
| systemd-boot-manager 24-1 is the listed package | 25-1 since 2026-12-15. Same repeated tokens, different handling of a stale or missing root. | T4-9, §4a |
| Measure whether a second graphics pipe improves compositor pacing | Upstream removed that pipe after hangs on this GPU. | A5, G-24 |
| An unresolved dm or md source evades the root check | 7.311.0 judges `/dev/mapper/*`, `/dev/dm-*` and `/dev/md*` by the reported name. Other names still evade it. | T4-10, §8g |
| The ESP must be mounted at `/boot` | A `/boot` symlink to the ESP's mount point also passes, in 7.310.0 too. | T4-3, §7a |
| A symlink at a recovery-copy name is followed and counted | 7.311.0 warns that it is no copy. | T4-11, §8g |
| An expected service that is active but not enabled warns | 7.311.0 fails it, as `--check` already did. | §9b |
| A missing PowerDevil unit skips the user-unit check | It skips only its own row. Other failed units still warn. | §9b |
| The vfat `/boot/loader` directory is skipped | 7.311.0 checks its owner and write bits. | §9b |
| `--check` misses package changes, live DPM and user environment drift | It also misses fstab and the mounted ext4 options. | §9c |
| The nine DPM names are everything the driver accepts | The write parser also takes `profile_exit`, which both scripts exclude on purpose. | §8a |
| `journalctl --kernel` reads the kernel log | No such option exists, so both log checks showed an `unrecognized option` error and no log lines. They now use `--dmesg`. Repeat any earlier reading taken with them. | §§7b, 7d |
| Frames longer than one refresh interval are over budget | At a 60 fps cap that counts about half of a perfect run. The limit is now 1.5 intervals. | §3d |

### 5b. Firmware cross-check

[high] At firmware tag [20261124](https://gitlab.com/kernel-firmware/linux-firmware/-/tree/20261124/amdgpu), the two GC 11.5.1 files below were decoded independently.

| Uncompressed image | Bytes | SHA-256 | Masked field |
|---|---:|---|---:|
| `gc_11_5_1_mes_2.bin` | 267,232 | `588c11015b4bfdd81ff814c96d059552d204942f1beb772aeb5d46d006e35945` | `0x96` |
| `gc_11_5_1_mes1.bin` | 238,720 | `02edbd9fe20ff73977046c5159a92187447dd5e9cb11b0a7be6343e2df40db20` | `0x75` |

Both images in the [CachyOS package in §0c](#provenance), `1:20261124-1`, match these hashes. Skip a pipeline result if either exit status is nonzero.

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

The [live sysfs attributes](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.c#L800-L801) report the scheduler and KIQ fields (§7d). **A4 stays open.** A difference from the table can justify inspecting an old initramfs or another firmware source.

### 5c. What remains uncertain

- **A2–A6** · The selected Proton tool, matching post-login results, live firmware, running kernel and past reset reasons are unavailable.
- **G-17 and G-23** · The supported feature-mask choice and this CPU's exposed CPPC floor controls cannot be settled from a generic capability list.
- **G-29 and G-33** · Whether firmware exposes the AMD power slider, and what the C-state cap costs this APU's boost, need host readings.
- **T4-4 and T4-11** · An examined branch is weaker evidence than a successful firewall transition or an independently tested recovery.
- **Gaming** · No original frametime traces accompanied the archive.

<a id="exposure"></a>

## 6. Security, integrity and recovery

**Exposure order for the reported home desktop.** This assessment assumes a trusted home LAN, third-party software including games, and no deliberate inbound application service.

### 6a. Network access and device isolation

1. **Firewall ownership and handoff · T4-4.** The managed nftables file sets input and forward to drop and output to accept. Its leading `flush ruleset` affects [every table in the same network namespace except those another process owns](https://man.archlinux.org/man/nft.8.en). Container, virtualization, VPN or custom rules can disappear during a successful load. The profile provides no inbound exception for a new SSH or Remote Play session. Every full installer run restarts the oneshot and repeats that flush (T4-4). Review enablement, all base chains and their rules before and after a change (§7f).
2. **ufw state · T4-4.** The installer can disable active ufw before masking its service. The package stays installed if present. Unmasking alone does not undo a persistent disable. During recovery, confirm that the replacement firewall filters traffic. The [uninstall notes](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/README.md#uninstall) cover restoration of the previous ufw policy.
3. **DMA isolation and XDNA · T3-5, T5.** [`iommu=pt`](https://docs.kernel.org/admin-guide/kernel-parameters.html) requests default DMA bypass. Devices using identity domains lose the isolation that translated mappings provide. Do not infer the same domain for every NVMe, NIC or externally connected device. [Linux 7.3.10](https://github.com/gregkh/linux/blob/v7.3.10/drivers/iommu/iommu.c#L1898-L1936) requires a translated DMA domain for groups containing a PCI device marked untrusted and can reject a conflicting driver request.
4. **NPU evidence boundary · T5.** The pair keeps `BLACKLIST_AMDXDNA=false` and rejects explicit `iommu=off` or `amd_iommu=off` alongside it. The NPU driver loaded in the earlier host report. Linux 7.3.10's [XDNA IOMMU initialization](https://github.com/gregkh/linux/blob/v7.3.10/drivers/accel/amdxdna/amdxdna_iommu.c#L177-L190) can return success without a group. [Opening a client](https://github.com/gregkh/linux/blob/v7.3.10/drivers/accel/amdxdna/amdxdna_pci_drv.c#L77-L141) can separately require shared virtual addressing and a valid PASID, with device-specific alternatives. Verify driver binding, device node and an actual workload separately (§7c).
5. **DNS trust · T0-8, T5.** The owner reported plaintext DNS between host and router, with DoT to AdGuard and DNSSEC validation beyond the host. That leaves the LAN exchange and router trust boundary exposed. The pair configures neither DNS servers nor DoT nor DNSSEC. In [foreign mode](https://man.archlinux.org/man/systemd-resolved.8.en) another component manages `resolv.conf`.
6. **Reachability and discovery · T2-8, T4-7.** IPv4 echo requests are explicitly allowed without an interface or subnet restriction. The profile has no explicit ICMP rate limit. The ICMPv6 set covers neighbor discovery, multicast query, error traffic and inbound ping on IPv6-enabled boots. All its types appear in [RFC 4890](https://www.rfc-editor.org/rfc/rfc4890) section 4.4.1. The set is a desktop subset, not a host minimum. The normal entry requests `ipv6.disable=1`. Avahi's service and socket are masked. The managed resolved drop-in disables mDNS and LLMNR. V2520 checks both live (§9b).

### 6b. Local execution, telemetry and privacy

7. **CPU mitigations · G-4.** The pair does not ship `mitigations=off`. That option would [disable optional CPU protections](https://docs.kernel.org/admin-guide/kernel-parameters.html) system-wide on a supported kernel, with implications for browsers and untrusted native and Wine workloads. [`split_lock_detect=off`](https://docs.kernel.org/admin-guide/kernel-parameters.html) is a separate owner choice. On hardware supporting split-lock or bus-lock detection, a problematic workload can disrupt other work without the normal detection response.
8. **Energy counter · T2-3.** The prior capture showed `energy_uj` at mode `0400`. [PLATYPUS](https://platypusattack.com/) established a power side-channel risk on Intel. That research supports restricting access but does not prove the same result on this APU.
9. **Wi-Fi Direct and connectivity probes · T0-8.** The [NetworkManager](https://man.archlinux.org/man/NetworkManager.conf.5.en) device section sets `managed=0` for Wi-Fi P2P. Connectivity checking is disabled, avoiding that periodic endpoint request and losing its portal and route-quality signal. V checks one derived P2P device (V2456) and the connected adapter's power save (V2443, §9b).
10. **Bluetooth profiles · T1, T5.** The [WirePlumber roles](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/bluetooth.html) selected by the pair omit HFP/HSP. This excludes the classic headset microphone path. V2737 checks connected cards (§9b).
11. **Session access and delegation · T5, G-25.** Five sleep targets are masked and eight logind key actions are set to ignore. Confirm screen-lock policy independently on an always-on desktop. The two GPU-related boosters were withdrawn, so the pair no longer requests delegation through them.

### 6c. Availability and data integrity

12. **Boot selection and recovery · T4-1, T4-3, T4-9–11.** A custom boot entry can disappear during regeneration. A loader menu timeout of zero can hide the choice. Drop-ins or preset configuration can change the result even when the managed file matches. The conditional recovery copies cover the four boot inputs, not boot entries or images. A failed single-file attempt can skip the rebuild and the boot checks entirely (§8g).
13. **Filesystem writes · T3-3.** The installer also rewrites eligible ext4 fstab rows with `noatime,lazytime,commit=10`. Where the default applied, this raises the [journal transaction age](https://docs.kernel.org/admin-guide/ext4.html) from five to ten seconds. Delayed allocation can expose older unsynced data to sudden power loss. [Lazytime](https://man.archlinux.org/man/mount.8.en) can defer timestamp-only updates until another writeback condition or about 24 hours. `fsck.repair=yes` authorizes automatic repairs when invoked.
14. **Overwrites · T1-4, T4-11.** Eleven non-boot system destinations and three user destinations have no routine original or rolling backup. An earlier `.ry.orig` defect in 7.109.0–7.135.0 shows why an implemented guard still needs a recovery test. An INFO or OK inventory cannot certify that the contents predate the first deploy.
15. **Freeze diagnostics · T3-7.** `nowatchdog` suppresses hard- and soft-lockup reporting where available. A missing lockup report therefore does not clear a CPU hang or establish a GPU firmware fault. The [aggregate watchdog value](https://docs.kernel.org/admin-guide/sysctl/kernel.html) reads the logical OR of the two detector switches. Classify a freeze or reset with the log table in §7d (A5, A6) and keep the A4 firmware reading beside the evidence.

**Supplementary read-only checks [high].** Run alongside §7c. The [IOMMU group attribute](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-kernel-iommu_groups) reports a group's default domain. `identity` indicates bypass. `DMA` and `DMA-FQ` indicate translation with different invalidation behavior. The three watchdog values should read 0 when the policy is effective. Interpret any nonzero [taint mask](https://docs.kernel.org/admin-guide/tainted-kernels.html) independently.

```fish
for group_type in /sys/kernel/iommu_groups/*/type
    printf '%s ' "$group_type"
    cat -- "$group_type"
end
sysctl kernel.watchdog kernel.soft_watchdog kernel.nmi_watchdog kernel.tainted
cat /sys/devices/system/cpu/cpuidle/current_driver
```

<a id="host"></a>

## 7. Verify the deployed host

**Scope [high]** · Commands reviewed on 2026-12-22 against the [installer](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish) and [verifier](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish) at 7.311.0. Run individual blocks in an ordinary **fish 3.6+ desktop session** on the target. Use the post-reboot session for A3. The commands make no profile changes. Authentication can refresh the sudo cache and queries can wake hardware. No host readings were collected for this edition.

- **Evidence [high]** · Record the kernel, package versions, date, script hashes, exit codes and every warning. The expected values below describe the pin or a dated observation. A missing tool, empty glob, unreadable attribute, failed pipeline stage or unavailable service leaves its result **unverified**.
- **Interpretation [high]** · Immediately after a pipeline, `echo $pipestatus` prints the status of each stage. For ordinary [GNU grep](https://man7.org/linux/man-pages/man1/grep.1.html), 0 means a match, 1 means none and 2 means an error. [Fish](https://fishshell.com/docs/3.6/language.html#wildcards-globbing) allows zero matches in `for` and `set`.
- **Privacy** · Review output locally. Redact host names, UUIDs, network identifiers, connection names, paths and addresses before sharing. Do not publish full journals, manager environments, keyfiles or JSONL logs.

### 7a. Host, versions and root layout · T0-3, A2, T4-9

Record the exact compatibility tool selected for the tested game (G-14), either booster if [pacman](https://man.archlinux.org/man/pacman.8.en) lists it (G-25), the repository order and the two architecture tags (G-28). `x86_64_v4` from a `znver4` repository is the most specific build.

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
findmnt --mountpoint / --output SOURCE,FSTYPE,FSROOT,OPTIONS
findmnt --types ext4 --output TARGET,OPTIONS
lsblk --output NAME,TYPE,FSTYPE,MOUNTPOINTS
findmnt --target /boot --output SOURCE,FSTYPE,TARGET,OPTIONS
sudo bootctl --print-esp-path
sudo bootctl --print-boot-path
```

**Expected [high]** · The recorded host used a plain ext4 root. Check live ext4 options for `noatime,lazytime,commit=10`. Both [bootctl](https://man.archlinux.org/man/bootctl.1) paths should resolve to the same ESP at `/boot`, or at the mount point a `/boot` symlink names. [findmnt](https://man.archlinux.org/man/findmnt.8) with `--target` can return the parent filesystem. A result of `/` for `/boot` requires investigation. On vfat, 7.311.0 fails a mount whose options leave `/boot/loader` group- or world-writable or not owned by `root:root` (V2862).

**Stop before deployment** on an unexpected root or boot layout. Some single-file targets skip the root-layout check (§8g). See installer L662–718 and verifier L494–511, L1252–1268.

### 7b. Boot entries, active arguments and parser diagnostics · T3, T4

**Local checks [high]** · Inspect the installed generator, drop-ins, active presets and available space. Identify which entry actually booted. Check `HOOKS`, `MODULES` and compression against §8e. Check each intended `pkgbase` against its kernel, initramfs and loader entry. A preset with the manager’s override markers needs separate review before regeneration. The recursive inventory shows regular files matched by the manager’s deletion pattern, including backups inside the tree. The fsck unit journal can omit checks performed in the initramfs.

```fish
sudo bootctl --no-pager status
sudo bootctl --no-pager list
find /usr/lib/modules -mindepth 2 -maxdepth 2 -type f -name pkgbase -exec grep -H . '{}' +
sudo find -H /boot -maxdepth 1 -type f '(' -name 'vmlinuz-*' -o -name 'initramfs-*.img' ')' -printf '%s %p\n'
sudo find / -maxdepth 1 -name 'initramfs-*-fallback.img' -print
sudo find /etc/mkinitcpio.d -maxdepth 1 -type f -name '*.preset' -exec grep -nHE '^## ATTENTION! (START|END) OF SYSTEMD-BOOT-MANAGER GENERATED OVERRIDE' '{}' +
sudo find -H /boot/loader/entries -type f -name '*.conf' -print
df --human-readable /boot
sudo find -H /boot -maxdepth 1 -type f -name '*-fallback.img' -print
for d in /usr/lib/sdboot-manage.conf.d /etc/sdboot-manage.conf.d /etc/mkinitcpio.conf.d
    if sudo test -d "$d"
        sudo find -H "$d" -maxdepth 1 -name '*.conf' -print
    else
        printf '%s missing or inaccessible\n' "$d"
    end
end
sudo find /etc/mkinitcpio.d -maxdepth 1 -type f -name '*.preset' -exec grep -HE '^[[:space:]]*(export[[:space:]]+)?(PRESETS[+]?|[[:alnum:]_]+_config)=' '{}' +
sudo find /etc -maxdepth 1 -type f -name mkinitcpio.conf -exec grep -E '^(MODULES|HOOKS|COMPRESSION|COMPRESSION_OPTIONS)=' '{}' +
for tool in (command --search sdboot-manage)
    grep -nE '/etc/kernel/cmdline|LINUX(_FALLBACK)?_OPTIONS' "$tool"
end
sudo journalctl --boot=0 --no-pager --unit='systemd-fsck*'
systemd-analyze --no-pager blame | grep -i fsck
echo $pipestatus
```

**Check for missing, repeated or conflicting values [high]** · Both `_vsb_entry_options` and `_vrk_cmdline` check presence. This supplemental screen compares all 15 managed arguments, `rw` and the current root UUID. It scans the running command line first and then regular top-level Linux entries on the expected ESP, including fallbacks. Like V1475, it accepts mixed-case extensions and excludes hidden files and `auto-*`. Repeated `options` lines accumulate. The screen handles [CR, LF and CRLF endings](https://github.com/systemd/systemd/blob/v262.3/src/boot/efi-string.c#L446-L475).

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

**Read the results [medium]** · Manager 23 or later concatenates both sources, so expect 32 fields with 15 repeats in each entry file. The running line has 33, because systemd-boot [adds `initrd=`](https://github.com/systemd/systemd/blob/v262.3/src/boot/boot.c#L2658-L2683), shown under `other fields`. A second root shows as `repeated root`. No entry rows means the entries were not checked. A duplicate alone cannot establish which value the kernel used. Older fallback entries can differ deliberately. This is a [whitespace-based diagnostic](https://docs.kernel.org/admin-guide/kernel-parameters.html) for this profile's simple arguments. Review quoting, aliases, empty or linked entries and nonstandard layouts separately. The block sets no overall pass/fail exit code.

```fish
sudo journalctl --dmesg --boot=0 --no-pager --no-hostname --output=short-monotonic | grep -Ei 'unknown (option|parameter|kernel command line)|malformed early option|invalid (option|parameter)|(invalid|too large) for parameter|default domain type|CP RS64 enable'
echo $pipestatus
sudo dmesg | grep -Ei 'default domain type|CP RS64 enable|AMD-Vi|amdxdna'
echo $pipestatus
```

**Classifier [high]** · The grep is for triage. §9b gives the rules of the verifier's own scan (L2077–2131), including its privileged `dmesg` fallback. [systemd-analyze](https://man.archlinux.org/man/systemd-analyze.1.en) shows activation durations.

### 7c. CPU policies, PCIe, module values and XDNA · T0-2, T0-6, T2-7

**Targets [high]** · Compare every readable CPU policy with `amd-pstate-epp`, `powersave` and EPP `performance`. Globally expect status `active`, preferred cores `enabled`, boost `1` and, where exposed, `dynamic_epp` `disabled`. For G-21 and G-23, absence of a visible control closes the test on that kernel. Expect `tsc` as the clocksource (G-30) and 0 from the slice test (G-31). On 7.2 or later the L3 balancing switch should read 1 (G-16). Record any platform-profile name, value and choices for G-29.

```fish
for policy in /sys/devices/system/cpu/cpufreq/policy*
    test -d "$policy"; or continue
    echo "$policy"
    for attr in scaling_driver scaling_governor energy_performance_preference energy_performance_available_preferences scaling_min_freq amd_pstate_floor_freq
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
for f in /sys/devices/system/cpu/cpu0/cpuidle/state*/name /sys/block/nvme*n*/queue/scheduler /sys/devices/system/cpu/vulnerabilities/*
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

**Interpretation [high]** · Compare [lspci](https://man.archlinux.org/man/lspci.8.en) `LnkCtl` with T0-2, which showed ASPM disabled. Expect `[none]` on NVMe namespaces. Idle-state names show exposed states. Keep the vulnerability rows with the G-4 baseline.

```fish
for f in /sys/module/usbcore/parameters/autosuspend /sys/module/nvme_core/parameters/default_ps_max_latency_us \
        /sys/module/zswap/parameters/enabled /sys/module/btusb/parameters/enable_autosuspend \
        /sys/module/mt7925e/parameters/disable_aspm /sys/module/pcie_aspm/parameters/policy \
        /sys/module/ipv6/parameters/disable /sys/module/processor/parameters/max_cstate /proc/sys/kernel/watchdog
    printf '%s ' "$f"
    sudo cat -- "$f"
end
find /sys/kernel/iommu_groups -mindepth 1 -maxdepth 1 -type d -printf '.\n' | wc -l
echo $pipestatus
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

**Expected in read order [high]** · `-1`, `0`, `N/0`, `N/0`, `Y/1`, `[performance]` in the policy list, `1`, `1` and `0`. Verifier L2185–2207 reads these values. The managed modprobe file has zero blacklist directives. On the reported `1022:17f0` NPU, look for `Kernel driver in use: amdxdna` and the matching acceleration device. None verifies a successful NPU workload.

### 7d. Power, sensors, GPU firmware and memory · T0-1, T0-4, A4, A5, A6

**Optional active probe [high]** · Skip all `turbostat` invocations if runtime module activation or a change in the probe’s own cgroup is undesirable. In Linux 7.3.10 the [startup path](https://github.com/gregkh/linux/blob/v7.3.10/tools/power/x86/turbostat/turbostat.c#L11692-L11732) attempts to move the probe into the root cgroup and initializes before returning column names. Even `--list` can reach the [MSR module check](https://github.com/gregkh/linux/blob/v7.3.10/tools/power/x86/turbostat/turbostat.c#L6984-L6994).

**Idle [medium]** · Allow the desktop to settle. The 7.158.0 comparison samples are in T0-1. Inspect the supported [turbostat](https://man.archlinux.org/man/turbostat.8) columns first. [AMDGPU](https://docs.kernel.org/gpu/amdgpu/thermal.html) reports `power1_average` in microwatts for the SoC, **including the CPU on APUs**. Adding this to package power double-counts overlapping measurements.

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
for f in /sys/class/powercap/*/energy_uj /sys/class/powercap/*/*/energy_uj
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

**Optional privileged checks [medium]** · Use only an already mounted debugfs. Read the [graphics ring setting](https://docs.kernel.org/gpu/amdgpu/module-parameters.html), ring file names, driver messages and device identity together for A5 and G-24. The existence of `amdgpu_ring_gfx_0.1.0` shows that pipe 1 is exposed. Expect it only on 7.3.0–7.3.10 and the 7.4 release candidates. Read firmware metadata only, never binary ring contents. Compare the second value on each line, the hexadecimal [firmware version](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/amdgpu/amdgpu_kms.c#L1993-L2007), with the A4 readings.

```fish
if findmnt --mountpoint /sys/kernel/debug --types debugfs
    sudo find /sys/kernel/debug/dri -maxdepth 2 -type f -name 'amdgpu_ring_gfx_*' -print
    sudo find /sys/kernel/debug/dri -maxdepth 2 -type f -name amdgpu_firmware_info -exec grep -HE 'MES(_KIQ)? feature version' '{}' +
end
sudo journalctl --dmesg --boot=0 --no-pager | grep -Ei 'CP RS64|Trusted Memory Zone|page fault|ring (gfx_0\.|vpe )|MES failed to respond|MODE2 reset|device wedged|system reset reason'
echo $pipestatus
sudo journalctl --no-pager --output=short-iso --grep='system reset reason' _TRANSPORT=kernel
```

**After a freeze, reset or black screen [high for the log strings]** · Repeat the journal line with `--boot=-1` for the boot that failed. A healthy boot also prints lines here, such as the previous reset reason and one `ring … uses VM inv eng` line for each graphics and VPE ring. A `gfx_0.1.0` ring among them means pipe 1 is active. The signs of a hang are `timeout`, `MES failed` and `MODE2 reset`. The last command above lists the reset reason of every recorded boot. Classify the failure before changing anything.

| Log | Likely family | Next step |
|---|---|---|
| `ring gfx_0.x.0 timeout`, `MES failed to respond to msg=RESET`, `MODE2 reset`, on 7.3.0–7.3.10 or a 7.4 release candidate | A5, the second graphics pipe | Change the kernel (A5). Leave Mesa and the profile alone. |
| The same lines on another kernel | Not the second pipe. Reported on [6.18.4](https://gitlab.freedesktop.org/drm/amd/-/work_items/4867) and [7.1.3](https://gitlab.freedesktop.org/drm/amd/-/work_items/5481) | Compare the live firmware with A4 first. |
| `ring gfx_0.0.0 timeout`, then `Ring gfx_0.0.0 reset succeeded` or `device wedged, but no recovery needed` (`but recovered through reset` on 6.18), without `MES failed` | An open RADV hang (§3c) | Record the title and Mesa version. Test its named workaround for that title only. |
| `ring vpe timeout` during video playback or capture | [drm/amd #6299](https://gitlab.freedesktop.org/drm/amd/-/work_items/6299), hardware video scaling under GPU load | Try that application without hardware video processing. |
| Nothing before the reset, then `system reset reason [0x08000800]` on the next boot | A6 if the screen had just blanked. Otherwise a general data-fabric error | Keep the display on and record what preceded it. |
| A GPU page fault before the timeout | None of these | Keep the full kernel log and search [drm/amd](https://gitlab.freedesktop.org/drm/amd/-/work_items) before testing anything. |

For G-2, compare [VRAM and GTT byte counters](https://docs.kernel.org/gpu/amdgpu/driver-misc.html) before and during the scene. Shared memory and mapping limits make a sum of their totals unsuitable as a physical capacity figure. For G-5, `high` is the DPM target.

### 7e. Memory pressure and networking · T0-5, T0-8, G-3, G-8

**Before and after the same interval [high]** · Repeat the first block around the workload. Compare counter deltas within one boot. For [`softnet_stat`](https://github.com/gregkh/linux/blob/v7.3.10/net/core/net-procfs.c#L123-L157), columns 2 and 3 are hexadecimal drops and time-squeeze counters. Compare per row with an unchanged online CPU set. Swap counters are system-wide and cumulative. `node_unreclaimable: 1`, printed once per memory zone, means `kswapd` has stopped until the node is balanced again (G-3).

```fish
date --iso-8601=seconds
cat /sys/devices/system/cpu/online
awk '{print "row", NR, "cpu_hex", $13, "drop", $2, "time_squeeze", $3}' /proc/net/softnet_stat
grep -E '^(pswpin|pswpout) ' /proc/vmstat
grep node_unreclaimable /proc/zoneinfo
cat /proc/pressure/memory
swapon --show
zramctl
systemctl is-active systemd-oomd.service
sudo journalctl --unit=systemd-oomd.service --boot=0 --no-pager | grep -F 'for killing'
echo $pipestatus
```

**Live policy [high]** · Compare the nine managed keys against file 13 in §8e. Read `vm.swappiness`, `vm.page-cluster` and the netdev budget separately. Record any [swappiness](https://docs.kernel.org/admin-guide/sysctl/vm.html) differences between the merged sysctl configuration, udev rules and live value.

```fish
sysctl kernel.nmi_watchdog net.core.default_qdisc net.ipv4.tcp_congestion_control \
    net.ipv4.tcp_notsent_lowat net.ipv4.tcp_slow_start_after_idle vm.compaction_proactiveness \
    vm.max_map_count vm.watermark_boost_factor vm.watermark_scale_factor
sysctl net.core.netdev_budget net.core.netdev_budget_usecs
sysctl kernel.watchdog kernel.soft_watchdog kernel.nmi_watchdog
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
sudo journalctl --boot=0 --unit=NetworkManager.service --no-pager | grep -ic 'link timed out'
echo $pipestatus
sudo find -H /etc/NetworkManager/system-connections -maxdepth 1 -type f -printf '%m %u:%g\n' | sort | uniq --count
echo $pipestatus
```

**Expected [high]** · Check `wpa_supplicant`, `wifi.powersave=2` with power save off on the connected adapter, an unmanaged Wi-Fi P2P device where listed, connectivity checking off, retries default 0 and the recorded US regulatory setting. The link count is 0 without multi-link. Compare it and the firmware build time with G-8. NetworkManager keyfiles should show `600 root:root`.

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

The first 11 named units should be persistently masked when installed and inactive. Missing inactive units are informational. The final five are enable targets. Check service-specific exceptions in §9, especially nftables oneshot behavior and a missing Bluetooth controller. The total count of system masks may exceed 11.

```fish
if test -d "$HOME/ry-install/backups"
    find "$HOME/ry-install/backups" -maxdepth 1 -name '*.ry.*' -printf '%y %m %s %f\n'
else
    echo 'Backup directory absent or inaccessible'
end
if test -e "$HOME/ry-install/pending-apply"
    stat --format='%F %a %s %y' -- "$HOME/ry-install/pending-apply"
end
sudo find -H /etc /boot -maxdepth 5 '(' -name '*.ry.orig' -o -name '*.ry.bak' -o -name '*.ry.absent' ')' -print
for d in "$HOME/.config/environment.d" "$HOME/.config/MangoHud" "$HOME/.config/wireplumber/wireplumber.conf.d"
    test -d "$d"; and find "$d" -maxdepth 1 -name '*.ry.*' -print
end
```

**Recovery [high]** · Check the four boot files and fstab individually. `.ry.bak` is the latest copy and `.ry.orig` the first one kept, which can be ry-install's own output (T4-11). `.ry.absent` marks that the probe found no regular file. In verifier L1803–1838, an empty original and accompanying empty backup can represent an originally empty file. Other empty copies warn, and so does a symlink or a directory at a copy name. A pre-7.309.0 deployment can lack reliable original-state evidence.

**Read the write outcome [high]** · In a local installer log look for `INSTALL_FILE_WRITE_FAIL`, `POSTWRITE_VERIFY_FAIL`, `POSTWRITE_VERIFY_SKIP` and the related `POSTWRITE_RESTORE_` records. Single-file failures, restores and exit codes follow §8g. An unverifiable boot file or missing intended entry requires resolution before reboot regardless of exit code.

### 7g. Session and graphics · T1, G-6, G-7, G-9, G-10

**Desktop user only [high]** · Compare the managed files with §8e. Inspect only selected keys from [systemctl show-environment](https://man.archlinux.org/man/systemctl.1). A launched game may have inherited older values or per-game overrides. `_vre_envvars` treats a present empty value as wrong, not as missing (§8f).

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

- **Profile [high]** · Expect 12 assignments, including `GSK_RENDERER=gl`, `RADV_PERFTEST=nggc,nircache`, `MANGOHUD_DLSYM=1` and the three Keychron IDs in §8e. No forced present mode or FSR4 key ships here.
- **HUD [high]** · Expect 21 active directives, `cpu_stats` enabled, `cpu_temp` commented, `text_outline=0`, `no_small_font` and `alpha=0.8`.
- **Input and audio [high]** · Check the Xbox libinput rule and four A2DP/BAP roles. Use the A3 Bluetooth row with a connected card and running audio server. Avoid a bare `pactl` probe on an idle session because it can start services or create a cookie. BlueZ 5.88 accepts [startup overrides](https://github.com/bluez/bluez/blob/5.88/src/main.c#L1622-L1632) and has separate [experimental profile](https://github.com/bluez/bluez/blob/5.88/src/profile.c#L838-L842) and [BAP capability](https://github.com/bluez/bluez/blob/5.88/profiles/audio/bap.c#L4160-L4174) gates. Check the daemon configuration and actual card. V2742–2747 honors only exported, nonempty `PULSE_SERVER` and `PULSE_COOKIE`.
- **Driver libraries [high]** · A package check passes even if the driver cannot load. CachyOS drivers built before 2026-12-20 need `libdisplay-info.so.3`, which [version 0.4.0 replaced](https://discuss.cachyos.org/t/40481). The `ldd` line should print nothing.
- **Optional graphics probe [medium]** · Initializing the Vulkan loader may load layers, wake the GPU or create cache state. Run outside idle measurements. Check for RADV on the 8060S.

```fish
ldd /usr/lib/libvulkan_radeon.so /usr/lib32/libvulkan_radeon.so | grep 'not found'
if command --query vulkaninfo
    vulkaninfo --summary | grep -E 'deviceName|driverName|driverInfo'
    echo $pipestatus
else
    echo 'Vulkan device enumeration unavailable'
end
```

### 7h. Version-locked verification · A3

**Assumption [high]** · The two trusted checkouts follow the projects' Quick Start paths under `~/src`. The block stops before either script runs if a source is missing, linked or fails its SHA-256 check. It runs only `--version` on the installer. Never source or pipe either script. [fish --no-config](https://fishshell.com/docs/3.6/cmds/fish.html) skips startup files. Run this block in a normal desktop fish session so its checks of the pair's reserved names and the `regex-easyesc` flag see your usual variables. The scripts need no executable bit with this invocation.

**Side effects [high]** · `sudo -v` may prompt. Both verifier modes normally create `0600` JSONL logs under `~/ry-install/logs/YYYY-MM-DD/` and can create or secure the log tree. Only `--verify` prints normal results, on stderr. A comparison against an older deployment measures differences from the new pin. It cannot serve as the new deployment's baseline.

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

| Mode | Interpret the printed exit code |
|---|---|
| Version | Expect `v7.311.0` twice. The files' digests establish identity. |
| Full verification | 0 can include warnings. 1 means at least one FAIL or GEN_FAIL row, such as a mismatch or an active service that is not enabled, or a failed run. 3 means a gate prevented completion. An earlier static failure can retain 1 after a runtime gate fails. |
| Silent check | 0 means no drift detected in its subset. 10 means drift was found, even if a later probe failed. 3 means a gate or incomplete probe without confirmed drift. This mode cannot prompt for sudo. |
| Both | 2 indicates usage or root misuse, with a valid root `--check` returning 3. §8g lists the other exits. |

**A3 evidence [high]** · Record both section summaries, the Combined line including any startup warnings, the 18 managed comparisons, generation failures, skipped probes, both exit codes and the tested deployment version. [Verifier usage and exits](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/README.md#usage) and verifier L2038–2057, L2891–2913, L2984–3065 define the two modes.

<a id="reference"></a>

## 8. Reference data

[high] The values below came from the [installer](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L604-L660) and [verifier](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L418-L473) at 7.311.0. §10 covers the fixture, the comparison and the measurement limits.

### 8a. Array sizes and validation

The two `_ir_validate_counts` functions assert these lengths (I739–767, V520–544). A dash indicates no corresponding assertion. All 22 installer and 18 verifier assertions held at both pins.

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
| `_RY_PKG_MANAGED_SERVICES` | 1 | — | Units under package management |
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
| I · `_RY_ARGPARSE_SPEC` | `h/help v/version install-file=+` |
| V · `_RY_ARGPARSE_SPEC` | `--exclusive=verify,check h/help v/version verify check` |
| I and V · `_RY_EPP_LEVELS` | `default performance balance_performance balance_power power` |
| I and V · `_RY_DPM_LEVELS` | `auto low high manual profile_standard profile_min_sclk profile_min_mclk profile_peak perf_determinism` |
| I and V · `_RY_BLUEZ_ROLES` | `hsp_hs hsp_ag hfp_hf hfp_ag a2dp_sink a2dp_source bap_sink bap_source bap_bcast_sink bap_bcast_source asha_sink` |

The last three lists define accepted names. The driver's write parser also takes [`profile_exit`](https://github.com/gregkh/linux/blob/v7.3.10/drivers/gpu/drm/amd/pm/amdgpu_pm.c#L393-L425), which only leaves a `profile_*` level. Both scripts exclude it on purpose. Since 7.311.0 both scripts exit 3 on an `ENV_VARS` value that is empty or holds a quote, a backslash, a `$` or an edge blank, and refuse a control character there or in `SYSCTL_VALUES` at startup (I802–807, V579–584). A well-formed wrong value still passes.

### 8b. Performance settings and the fifteen review sites

| Global | Value in I and V unless marked | What to establish on the host |
|---|---|---|
| `CPUPOWER_GOVERNOR` | `powersave` | Check each policy's governor, scaling limits and driver. |
| `EPP_PREFERENCE` | `performance` | Read per-policy preferences and available names. |
| `GPU_DPM_LEVEL` | `high` | Read each AMD card's forced level. |
| `EXPECTED_SCALING_DRIVER` | V only · `amd-pstate-epp` | A verifier expectation. It holds only for `amd_pstate=active` and must read `amd-pstate` under `passive` or `guided`. |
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

Regenerate the cpupower and udev files and inspect `_verify_static_system`, `_vss_udev`, `_vrk_cpu_state` and `_vrk_gpu_state`.

**Size controls [high]** · With DPM `profile_peak` file 14 would be 867 B, not 851 B, and with a `performance` governor file 12 would be 126 B, not 124 B. Neither changes an array length.

### 8c. Configured values and ownership

The exact spellings and order of all emitted settings appear in §8e.

| Control | Exact inputs and interpretation |
|---|---|
| CPU and disk gates | `EXPECTED_CPU_MATCH` = `Ryzen AI Max`. I critical / warning thresholds are 200 / 500 MiB for boot and 2 / 5 GiB for root. |
| Initramfs | I1638–1660 checks eight ordered hook pairs plus leading base, no duplicates and trailing fsck when present. It emits an error **count**. |
| Runtime policy | Both use `RESOLVED_MDNS`, `RESOLVED_LLMNR`, `NM_DISPATCHER_LOGLEVELMAX`, `COUNTRY`, `LOGIND_IGNORE_KEYS`, `NM_WIFI_BACKEND`, `NM_WIFI_POWERSAVE`, `NM_LOG_LEVEL`, `CPUPOWER_GOVERNOR`, `BT_AUTO_ENABLE`, `BT_FAST_CONNECTABLE`, `BT_RECONNECT_ATTEMPTS`, `WP_BLUEZ_ROLES`, `GPU_DPM_LEVEL`, `EPP_PREFERENCE` and `BLACKLIST_AMDXDNA`. |
| Network | `COUNTRY=US` is a profile assumption. Confirm the actual jurisdiction. |
| Input | The libinput rule matches the device name. The SDL value lists three vendor/product pairs. A direct reader, Steam Input or a launcher can bypass these mechanisms. |
| Sysctl | Nine `key=value` members (§8e) render with spaces around the equals sign. |
| Filesystem | A separate fstab edit targets ext4 options `noatime,lazytime,commit=10`. No fstab is generated among the 18 bodies. |

**Package and unit sets [high]** · Entries are in source order.

- **`PKGS_ADD`** (18) · `nvme-cli`, `cachyos-gaming-meta`, `cachyos-gaming-applications`, `cachyos-benchmarker`, `lib32-mesa`, `mkinitcpio-firmware`, `fd`, `sd`, `dust`, `procs`, `bottom`, `htop`, `lm_sensors`, `rtkit`, `realtime-privileges`, `pipewire-jack`, `nftables`, `pacman-contrib`
- **`EXPECTED_VULKAN_PKGS`** (2) · `vulkan-radeon`, `lib32-vulkan-radeon`
- **`PKGS_DEL`** (9) · `plymouth`, `cachyos-plymouth-bootanimation`, `cachyos-plymouth-theme`, `breeze-plymouth`, `plymouth-kcm`, `micro`, `cachyos-micro-settings`, `cachy-update`, `kdeconnect`
- **`MASK`** (11) · `ananicy-cpp.service`, `power-profiles-daemon.service`, `NetworkManager-wait-online.service`, `avahi-daemon.service`, `avahi-daemon.socket`, `ufw.service`, `sleep.target`, `suspend.target`, `hibernate.target`, `hybrid-sleep.target`, `suspend-then-hibernate.target`
- **`EXPECTED_SERVICES`** (5) · `fstrim.timer`, `NetworkManager.service`, `cpupower.service`, `nftables.service`, `bluetooth.service`
- **`_RY_PKG_MANAGED_SERVICES`** (1) · `NetworkManager.service`

`bluez` and `cpupower` are documented prerequisites of I, not explicit add targets.

**Vendor comparison [high]** · Values from the captured 1:1.4.9-1 payload, never a suggested drop-in.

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
|  | **All files** | **6,258** | **6,314** | **+56** | See §10 |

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

[high] Class 1 changes reach the managed files on the next deployment. Class 2 leaves a file or mask behind that ry-verify can report. Class 3 leaves state that neither script undoes. A file can be correct while a running process or the boot image still uses an old value.

| Class | Change | What the next deployment does | What ry-verify can establish |
|---|---|---|---|
| 1 | Change a value in an existing generated file | Replaces the complete file when its content differs. Unchanged bytes can still lead to mode or owner repair. | Both modes compare the managed text and size. Only `--verify` runs the detailed assertions in §9. |
| 1 | Change a shared array, scalar or generator | Requires matching source edits in both repositories. Update each applicable count literal in §8a and recompute §§8d–e. | Each script checks its **own** counts. Same-length value changes can pass both count checks. |
| 1 | Add a destination | Coordinate both destination lists, their count literals and `_RY_MANAGED_FILE_COUNT`, both generators, install validation and the install-only ordered post-hook list. Review boot, backup and restart sets. | Generic content checks follow the destination lists. A key-specific diagnosis or a live readback needs its own check. |
| 1 → 3 | Change `KERNEL_PARAMS` | Rewrites two source files. The entries need regeneration and the running kernel needs a subsequent boot. A one-file run updates only one source. | Presence in the two files, non-fallback Linux entries and the running command line are distinct checks. |
| 2 | Remove a unit from `MASK` | Leaves an existing mask in place. | `_vssv_orphan_masks` gives INFO for matching administrator masks. Both modes can log `MASK_ORPHAN`. |
| 2 | Leave an old `60-ry-*.conf` in modprobe.d | Keeps the extra file. | `_vss_modprobe` warns. Both modes can log `MODPROBE_STALE_DROPIN`. |
| 2 | Retire a managed path | Stops writing it. No automatic deletion. | `_vsc_strays` reports candidates beside **remaining** managed paths. A retired sole path, or an unrelated name in a shared directory, can escape the scan. Check the old path directly. |
| 2 | External boot-manager or mkinitcpio overrides | Leaves the other files intact. | `--verify` can log `SDBOOT_DROPIN_PRESENT`, `MKINITCPIO_DROPIN_PRESENT` or `MKINITCPIO_PRESET_CONFIG` (severities in T4-5). |
| 2 | Another WirePlumber role setter or property override | Leaves it intact. Lists can merge and a later property override can replace the managed list. | `_vsu_wireplumber` warns per candidate and logs `WP_ROLES_SWEEP`. The result is conditional on the actual search path and readability. |
| 3 | Drop a package from either package list, or remove a service from `EXPECTED_SERVICES` | Does not reverse an earlier install, removal, conflict swap, enable or start. | No historical inventory is reconciled. |
| 3 | Add, change or drop an environment variable | Updates the file. The user manager may reload it. Values that `environment.d` would mangle are refused before deployment (§8a). A running client can keep its inherited values. | `_vre_envvars` checks currently declared names in the user manager. Missing is WARN, different is FAIL and a removed name is no longer queried. |
| 3 | Edit any of the 11 non-boot system files or 3 user files by hand | Can replace the edited bytes without a recovery copy. | A pre-deploy comparison can expose drift. |
| 3 | Delete a key from a sysctl or udev generator | Removes it from the managed file. An already applied setting may persist until another writer, a device event or a reboot. | A removed key has no automatic reverse check, so inspect the live value and other sources. |

Class 2 observations alone do not set exit 10. T4-5 shows which sweeps `--check` runs.

**Apply boundaries.** [high] See [install L3380–3503](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L3380-L3503) and [install L3657–4017](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L3657-L4017). A full install has its own sequence and re-runs `nftables.service` even on an unchanged file (I3041).

| Target | Hook behavior on changed content | Limit to check |
|---|---|---|
| Four boot files | A successful file step dispatches the boot hook even on unchanged bytes. | A marked preset can trigger an indirect image rebuild in the manager (§4a). |
| resolved, logind, dispatcher, NetworkManager | Restarts resolved, reports when logind settings apply, reloads system unit definitions for the dispatcher and attempts a NetworkManager restart unless deferred. | Wi-Fi route detection relies on `ip` and a route heuristic. |
| Regulatory domain, BlueZ, cpupower, nftables | Tries the domain change and a Bluetooth restart, restarts cpupower, and validates then restarts nftables. | Missing tools, disabled units, failed service operations or deferred work can leave file and live state different. |
| sysctl, udev | Loads system-wide sysctl configuration. The udev path can reload rules and retrigger block and CPU devices. | Other sysctl files participate. The trigger does not replay DRM or input device addition. |
| modprobe | Prints guidance only. | The shipped file contains comments only. |
| Environment, MangoHud, WirePlumber | Reloads the user manager and tries PowerDevil again, reports next application launch for the HUD, and tries to restart WirePlumber. | Existing clients may need relaunch. |

**Conditional correction.** [high] The statement in `_post_modprobe` at install L4016 that no rebuild is needed is too broad. The [mkinitcpio hook list](https://wiki.archlinux.org/title/mkinitcpio#Hook_list) includes modprobe configuration in `modconf`. A future edit intended for early userspace must also reach the image, and neither verifier mode compares the embedded copy. See also [lsinitcpio(1)](https://man.archlinux.org/man/lsinitcpio.1.en) and [environment.d(5)](https://man.archlinux.org/man/environment.d.5.en).

The installer records outstanding resolved, NetworkManager, environment.d and WirePlumber applies under `~/ry-install/pending-apply`, stamped with the boot ID. A following full run can retry on the same boot. Since 7.311.0 `--install-file` also re-runs an owed apply on unchanged bytes (I3734). Finalize normally clears the marker even if an operation is left to login or reboot. It retains a deferred Wi-Fi NetworkManager restart. A stale boot marker is ignored.

### 8g. Gates, exits and recovery

**Startup and mode selection.** [high] The line numbers below refer to [ry-install.fish](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish) and [ry-verify.fish](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish) at 7.311.0. Both guard against sourcing, piping and, since 7.311.0, a top-level `eval` from another fish file (L5). Run a regular file as a normal user. Help and version precede the root-usage check, but follow that entry guard. Both check fish ≥3.6 with `regex-easyesc`, clear inherited internal globals and reject colliding internal universal names.

| Check | ry-install | ry-verify |
|---|---|---|
| Arguments | Running without arguments starts an unattended, system-changing install. `--install-file` takes one absolute managed path. Invalid or repeated targets are usage errors before the CPU gate. | Default is `--verify`. `--check` is exclusive. Neither script accepts positionals. Use full spellings. |
| Explicit startup command checks | `id true test timeout find stat date` plus capability tests including a temporary rename in `/tmp` (L113–198). | `id true test find stat date timeout findmnt` plus capability tests including a temporary rename inside the log tree (L122–249). `timeout` needs `--foreground` and `--kill-after` (V202). |
| Root UUID | Required only for full install and the cmdline target (L662–686). | Unknown UUID stops `--check` with 3. `--verify` warns and uses the limited fallback in §9 (L475–493). |
| Root layout | See below. Runs before the CPU comparison. | Only `--verify` warns on detected unsupported layouts (L494–511, L614). |
| CPU | Case-insensitive substring `Ryzen AI Max`. Unreadable or different model normally exits 3 in both install modes (L846–883). | Same match. Full verification warns and continues. The silent check normally exits 3 (L615–646). |
| Privilege | Full install and system targets use sudo. Both scripts call sudo(8), never a user function or alias (I112, V121). Interactive refresh requires both stdin and stderr to be terminals. A user-file target needs no sudo. | Full verification checks sudo at each section boundary. It can prompt with terminals on both stdin and stderr. Silent mode only probes the cache. |
| Lock | Both modes take `~/ry-install/.lock` after initialization. PID, boot ID, start time and claim checks govern reclamation (L298–419, L4128–4132). | No deployment lock. A simultaneous install can yield observations from different stages. |

`RY_INSTALL_SKIP_HARDWARE_CHECK=1` bypasses only the CPU decision, not the root or boot requirements. A nonempty `NO_COLOR` or `TERM=dumb` disables color and the installer's progress bar (I66). The install-only `RY_RUN_TIMEOUT` controls wrapped commands (L1397–1419, L1464–1518). Its default is 3,600 s, zero disables it, and otherwise long operations get at least 7,200 s. Pacman receives INT with a 600 s grace, other commands TERM with 10 s. After a timeout the final KILL may reach only sudo. Check that no pacman process is running before removing `db.lck`. The installer checks `/var/lib/pacman/db.lck` before proceeding and at retry points (I2203, I2394–2425). On a custom database path compare `pacman-conf DBPath` with that default separately.

**Root and boot boundaries.** [high] [Install L687–718](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L687-L718) tests detected layouts, without an ext4-only allowlist.

| Requested operation | Btrfs where FSROOT is known and differs from `/` | ZFS, or a dm or md device by resolved or reported name | Direct image build |
|---|---|---|---|
| Full deploy | Refuse | Refuse | Yes, if boot gates pass |
| Cmdline alone | Refuse | Refuse | No |
| mkinitcpio.conf alone | No subvolume-specific refusal | Refuse | Yes |
| loader.conf or sdboot-manage.conf alone | Layout check skipped | Layout check skipped | No, but the hook can still regenerate entries |
| Other single file | Layout check skipped | Layout check skipped | No |

Since 7.311.0 a name that `realpath` cannot resolve is judged as reported, so both scripts recognize `/dev/mapper/*`, `/dev/dm-*` and `/dev/md*` (I687–718, V494–511). The check does not walk the whole storage stack, and T4-10 lists what else evades it. The script uses [findmnt(8)](https://man.archlinux.org/man/findmnt.8.en) with `--nofsroot` for that device-name read.

**Validation.** [high] See install L739–893 and L3663–3677, verify L520–656.

1. Both call `_ir_validate_counts`, `_ir_validate_keys` and `_ir_validate_sets`, and check the independent managed total of 18. Field checks include the three NetworkManager words, letters-only logind key names, the verify-only driver word and the value rules in §8a.
2. With `BLACKLIST_AMDXDNA=false`, either exact token `amd_iommu=off` or `iommu=off` is refused. Absence of `ipv6.disable=1` with managed nftables generates a warning.
3. The forbidden intersections in both files are `PKGS_ADD` or `EXPECTED_VULKAN_PKGS` against `PKGS_DEL`, and `EXPECTED_SERVICES` against `MASK`. Install also checks `_RY_PKG_MANAGED_SERVICES` against `MASK`.
4. Install alone calls `_ir_validate_post_hooks` and `_ir_validate_change_keys`. It checks handler existence and the ordered 18-entry mirror, the four paths that drive restarts and membership of each critical file in the system list. Both scripts reject a backup target under sysctl.d or environment.d and a package name beginning with a dash.
5. The full install additionally runs `_ry_check_deps` (L1520–1533). Its **42 required** commands include `sync`. The **seven optional** commands are `modinfo pgrep tput ping realpath ip kill`. GNU df output and systemd ≥250 are checked here. On failure the helper returns 1 and its caller exits 3.
6. Full preflight checks disk capacity, the ESP at `/boot` or behind a `/boot` link, no separate XBOOTLDR, the pacman lock, connectivity and embedded formats. Time sync is advisory. The four single boot targets run dependency and ESP gates. Only the mkinitcpio target also runs the hook, module and space checks (install L3701–3749). The module check covers installed kernels with pkgbase files, or else the running kernel. Missing modinfo skips that probe with a warning (install L1677–1698).

**Execution.** The six install phases are Preflight → Packages → Configuration → Services → Boot → Finalize. Services handles fstab, resolved, removals, masks, enables and regulatory domain in order (L3079–3089). The package step seeds mkinitcpio.conf and has its own temporary snapshot and rollback path. The installer may still mark already present `PKGS_ADD` packages explicit after a failed upgrade (I2446–2463). If it cannot confirm that mark, it holds the `PKGS_DEL` removal for the next run (I2761). A package failure can leave Configuration and Services running. A failed seed rollback skips both phases (I3516–3538). Since 7.311.0 a failed seed without a snapshot keeps the current `mkinitcpio.conf` for the run (I2490, I2521), and three more download errors count as nothing committed (I2361). If the `-Syyu` retry also fails, the run still ends with DO NOT REBOOT and exit 4. Boot includes image and entry checks. A boot-critical result skips Finalize (L3635–3654). Individual renames are atomic. The six phases do not form a single rollback transaction.

**Inventory edge case.** [high] The normal missing-only package targeting assumes a readable local inventory. At install L2496 a failed query treats the two Vulkan names as present for candidate selection. At L2400 a separate failed query treats the candidate list as missing. L2466–2476 checks the selected list after the transaction. If an inventory read fails, resolve it before relying on hold preservation.

| Exit | Interpretation |
|---|---|
| 0 | Success, possibly with warnings. In `--check` the subset reported no drift. |
| 1 | Ordinary install failure, **including a failed single-file boot write or readback**, any FAIL or generator failure in a full verification, a refused source, pipe or top-level `eval`, or failed help/version output. |
| 2 | Usage error or root misuse, except for a valid root `--check`. |
| 3 | Preflight refusal or inconclusive check before drift. Includes a valid root `--check`, unusable or foreign-owned state paths (I212, V219), refused profile values, a symlinked install lock directory and lock creation failures. |
| 4 | Install only. A boot-critical operation failed, was blocked, or failed sanity checks. **Do not reboot until resolved.** |
| 5 | Install only. Lock held, being reclaimed or ambiguous. Inspect ownership before any intervention. |
| 10 | Only `ry-verify --check`. Confirmed drift wins over a later inconclusive probe. |
| 128 + signal number | Handled signals are HUP 129, INT 130, ABRT 134 and TERM 143. Cleanup starts once the running command ends. Other fatal signals skip it. An interrupted package or boot phase needs inspection. |

The scripts declare 14 distinct exit constants, 13 in install and 10 in verify. Internal returns are 11–14 for generator conditions and 250 for misuse of `_as` in both, plus 251 and 255 for `_run` conditions in install.

**Boot stop condition [high]** · In `--install-file` a mismatch or failed readback can cause `_awf_postwrite_verify_restore` to return 1 whether the restore succeeds, fails or has no eligible copy. The [file writer](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L2117-L2127) propagates that failure. The [single-file path](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L3728-L3748) returns 1 before dispatch, so the boot gate, rebuild and sanity checks may never run. A failure after entering the [boot hook](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L3771-L3783) can instead return 4. Resolve any `POSTWRITE_VERIFY_FAIL` or uncertain restoration before reboot. A `POSTWRITE_VERIFY_SKIP` leaves the result unverified even on success.

**Recovery copies.** [high] [Install L1966–2069](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L1966-L2069), [L2110–2128](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L2110-L2128) and [L2626–2699](https://github.com/ryanmusante/ry-install/blob/484f3d16459c77a0d9546f2469a4f93037932c33/ry-install.fish#L2626-L2699) distinguish three cases.

| Scope | Before replacement | After replacement |
|---|---|---|
| Four boot files | Best-effort first and rolling copies for existing regular files. An originally absent file can get an absence marker. | Compare regenerated text and byte length. A mismatch or unreadable file can trigger restoration from a copy made **this run**. A failed generator rerun or lost sudo can skip verification with a warning. |
| `/etc/fstab` | Separate ext4 transformation. Preserves mode and POSIX ACL through the mode copy, restores owner, runs `findmnt --verify` on the candidate, tolerates identified pre-existing errors and attempts the same backup procedure. | Sync and atomic rename. No boot-file post-write restore. A symlink fails only if it needs a rewrite. |
| Remaining 14 destinations | No routine original or rolling backup. | Prior content is lost unless independently preserved. |

Since 7.309.0 the first and rolling copies both go to `~/ry-install/backups/`, under slash-encoded names such as `_etc_fstab.ry.bak`. The seed order for `.ry.orig` is legacy sibling original, legacy sibling backup, earlier central backup, then current file. Eligible earlier copies must be nonempty regular files and not symlinks. The first successful original is retained. An existing `.ry.absent` prevents writing an original. A copy or marker failure can leave the rewrite in place without a reliable recovery source. Check provenance as described in T4-11.

**Path type matters [high]** · I1974–1995 can mark a destination absent if the regular-file test fails, sudo still works and there is no blocking copy. A dangling symlink is one such case. I2147 treats a managed symlink as a replacement candidate. Since 7.311.0 V warns that a symlink at a copy name is no copy, because a restore would follow it (V1824). Real directories at copy names also warn. A marker alone does not establish that the path never existed or that deletion is appropriate.

Temporary copies are flushed before rename. A failure to sync the parent afterward is logged as `FSYNC_DIR_FAIL`. [Verify L1803–1838](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L1803-L1838) counts recovery files. No copies, absence markers and an empty original are informational. Other empty copies warn. Legacy siblings are listed.

**Read-only cross-checks.** Check the root-layout and recovery-copy tables above against the mounted source, the package inventory and any recovery copies.

```fish
findmnt --noheadings --output SOURCE,FSTYPE,FSROOT,UUID /
lsblk --output NAME,TYPE,FSTYPE,MOUNTPOINTS
pacman -Qq >/dev/null
printf 'pacman inventory exit %s\n' $status
if test -d "$HOME/ry-install/backups"
    find "$HOME/ry-install/backups" -maxdepth 1 -printf '%y %m %u:%g %s %f\n'
end
```

Both modes of each tool normally log to `~/ry-install/logs/YYYY-MM-DD/MODE-YYYYMMDD-HHMMSS±ZZZZ-PID.jsonl` at 0600. Files may be absent on early exits, incomplete after write failures or retain a preflight name on rename failure. Help and version use stdout. Progress, diagnostics and summaries use stderr.

<a id="coverage"></a>

## 9. What ry-verify checks

[high] **Use `--verify` to establish A3 after a matching deploy, reboot and graphical login.** A clean `--check` establishes only that its narrower probes found no drift. Neither mode establishes a performance improvement, firmware revision, power limit or successful recovery.

All line references here use the [7.311.0 verifier](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish). Of 201 source functions, **83** fall under the naming convention used since 7.302.0. Twelve start with `_verify_` (seven static groups, four runtime groups and one summary). The other 71 break down as follows.

| Helper prefix | Count | Helper prefix | Count | Helper prefix | Count |
|---|---:|---|---:|---|---:|
| `_vsb_` | 13 | `_vss_` | 9 | `_vsu_` | 1 |
| `_vsp_` | 3 | `_vssv_` | 1 | `_vsc_` | 5 |
| `_vmh_` | 1 | `_vrk_` | 5 | `_vrkm_` | 6 |
| `_vrsv_` | 13 | `_vre_` | 8 | `_vrs_` | 5 |
| `_vpd_` | 1 |  |  |  |  |

### 9a. Full static checks

[`_ry_verify_static`, L1898–1906](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L1898-L1906) checks the sudo cache, resets the section counters and runs the groups in this order. A missing expected value is a FAIL unless noted. Read errors, missing tools and lost sudo have their own branches.

| Group | Responsible code | Evidence and limits |
|---|---|---|
| `_verify_static_boot` L1252–1495 | `_vsb_loader` → `_vsb_esp_layout`, `_vsb_sdboot`, `_vsb_cmdline` | ESP layout, including a `/boot` link to the ESP, and four loader keys. Last matching `LINUX_OPTIONS` assignment, which must be properly quoted, with a warning on duplicates, the fallback setting and four management keys. The cmdline file must carry the 15 tokens, `rw` and the exact detected `root=UUID=…`. If the UUID is unknown it still requires a nonempty UUID field. |
| Boot overrides | `_vsb_sdboot_dropins`, `_vsb_mkinitcpio_dropins` → `_vsb_dropins`, `_vsb_preset_configs` | Warns on discovered overrides. For recognized `PRESETS`, checks each selected preset's config before `ALL_config`. It also recognizes exports. If it cannot identify a preset list it examines all captured config assignments. |
| Initramfs configuration | `_vsb_mkinitcpio`, `_ry_mkinitcpio_array`, `_vsb_mki_unread` | Checks module and hook tokens, empty BINARIES and FILES, compression and options. Joins supported continuations. Since 7.311.0 an array bash would read otherwise, such as one with a CR line end or text after its closing parenthesis, fails once per section and skips that section's other rows (V1349–1351). The live file is the input. The built image is not unpacked. |
| Entry generation | `_vsb_entries` → `_vsb_entry_options`, `_vsb_entry_images` | Enumerates regular boot-entry files excluding hidden and auto entries. The options check needs at least one candidate. It joins options lines and requires all 15 tokens in each readable non-fallback Linux entry. It skips the case-sensitive suffix `-fallback.conf`. The separate image check includes fallbacks, checks the last nonempty `linux` value and all captured `initrd` values, rejects `..` path components, checks symlink escapes when `realpath` is available and tests for nonempty regular files. For a missing kernel image that no installed package or module directory names, the hint is now `sudo sdboot-manage gen` (V1456–1463). That command also deletes hand-written entries, so preserve them first (T4-3). |
| `_verify_static_system` L1498–1586 | Inline resolved and cpupower, `_vss_logind`, `_vss_nmdispatch`, `_vss_nm` | Checks mDNS and LLMNR, governor, eight ignored keys and dispatcher log maximum. The seven NetworkManager checks cover default retries, backend, P2P match, P2P management, power save, log level and connectivity checking. |
| System and device policy | `_vss_regdom`, `_vss_bluetooth`, `_vss_sysctl`, `_vss_udev`, `_vss_modprobe` | First COUNTRY assignment, three BlueZ settings and nine sysctls. Five checks cover four udev rules (NVMe, EPP, DPM and its card scope, Xbox ignore). The blacklist assertion activates only with `BLACKLIST_AMDXDNA=true`. |
| Firewall | `_vss_nft` L1554–1566 | Ten text checks cover flush, table, three policies, invalid traffic, established/related, loopback and IPv4/IPv6 ICMP. A missing expected line fails. |
| `_verify_static_user` L1589–1624 | Inline environment and HUD, `_vsu_wireplumber` | Iterates 12 environment assignments. Compares a separate list of 21 HUD literals. Checks the BlueZ properties block and the line built from four roles. Surveys the first matching main file and drop-ins deduplicated by filename across five search roots. |
| `_verify_static_packages` L1627–1698 | `_vsp_required`, `_vsp_removed`, `_vsp_pacman_conf` | Checks names, without a version or provider guarantee. Missing required or Vulkan package is FAIL. A removal still present is WARN. Reports IgnorePkg and ParallelDownloads. On a failed inventory read it can obtain DBPath with privileged pacman-conf and retry pacman unprivileged. An unavailable inventory can skip the package assertions with WARN. |
| `_verify_static_services` L1699–1720 | Inline masks, `_vssv_orphan_masks` | Checks the 11 declared file states for persistent masking. An absent unit is INFO, unavailable state WARN. The reverse scan finds literal administrator links to `/dev/null` under /etc or /run and filters aliases of declared masks. |
| `_verify_static_syntax` L1721–1733 | `_ry_validate_mkinitcpio_hooks` → `_vmh_existence_only`, plus `_vsb_mki_unread` | Looks for live hook implementations. Empty HOOKS fails. An unparsed HOOKS assignment warns here, and one bash would read otherwise fails. Only ry-install runs `_vmh_order_checks`. |
| `_verify_static_checksum` L1736–1897 | `_vsc_check_one` → `_vsc_uuid_fallback`, `_vsc_mismatch`, followed by `_vsc_backups` and `_vsc_strays` | Compares system and user destinations, then surveys copies and neighboring files. See §8f–g for filters, severities and limits. |

**Content comparison.** The actual equality test at [L1736–1799](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L1736-L1799) compares captured strings with trailing newlines retained, then checks byte length against `stat`. It rejects destination symlinks. Missing or unreadable files fail. The reader accepts only regular files. A generator error can count as GEN_FAIL. A sudo lapse can skip the remaining system files with a warning while user-file comparisons continue.

- SHA-256 of the captured strings serves mismatch diagnostics. An added NUL suffix can leave both reported hashes identical while the size check still fails. Use a direct file hash when collecting external evidence.
- If the real root UUID cannot be read, the fallback can borrow one from the installed cmdline and compare everything else. A match leaves that UUID unverified. If the installed file also lacks a UUID this comparison warns and skips.

### 9b. Runtime checks and kernel readbacks

[`_ry_verify_runtime`, L2883–2890](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L2883-L2890) checks sudo again.

**Kernel command line.** `_verify_runtime_kparams` (L2060–2278) calls `_vrk_cmdline`, `_vrk_param_rejects`, `_vrk_gpu_state`, `_vrk_cpu_state` and `_vrk_module_state`.

| Evidence | Source | What can fail |
|---|---|---|
| Presence | `_vrk_cmdline` | Missing token or missing `rw`. The word “active” in the output denotes a text match. Unreadable cmdline warns. There is no unique-key, last-writer or live root UUID comparison here. |
| Parser evidence | `_vrk_param_rejects` L2077–2131 | Reads this boot's kernel journal with dmesg fallback. Requires recognized, single-record rejection forms for FAIL. A looser name, module or quoted-value match can WARN. An unreadable log or absent boot marker weakens coverage. See `KPARAM_REJECT_LINE`, `KPARAM_REJECTED`, `KPARAM_REJECT_VALUE_MATCH` and `KPARAM_REJECT_SCAN_PARTIAL`. |
| Raw-read exception | Same parser | An older-kernel unknown-parameter list containing `split_lock_detect` can yield `KPARAM_RAW_READ` INFO. Other words in that list are still considered. The scan filters filesystem-style complaints. |
| Four exact module values | `_vrkm_module_params` → `_vrkm_param_assert` | `usbcore.autosuspend=-1`, `nvme_core.default_ps_max_latency_us=0`, `ipv6.disable=1` and `processor.max_cstate=1`. No per-device power-state or idle-residency measurement. |
| Three boolean module values | Same dispatch | `zswap.enabled=0` and `btusb.enable_autosuspend=n` accept N or 0. `mt7925e.disable_aspm=1` accepts Y or 1. |
| One selected policy | Same dispatch | `pcie_aspm.policy=performance` looks for a bracketed selection. |
| Watchdog | `_vrkm_module_params` L2206 | `nowatchdog` expects zero in `/proc/sys/kernel/watchdog`. |
| AMD P-State | `_vrk_cpu_state` L2175 | Compares `amd_pstate/status` to the value from `KERNEL_PARAMS`. Both this path and the module loop call `_vrkm_kp_value`, which takes the first configured value for a key. |

Beyond presence and the parser scan, the module/watchdog and AMD P-State paths target **10 of 15** shipped tokens. The five without dedicated state readbacks are `fsck.mode`, `fsck.repair`, `iommu`, `quiet` and `split_lock_detect`. In [L1032–1051](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L1032-L1051), an absent sysfs/proc path yields only a `CHECK_SYSFS_ABSENT` log record. A readable mismatch fails.

- `_vrk_gpu_state` compares every discovered DPM selector against `high`. No selectors or an unreadable selector can warn. There is no per-card completeness check.
- `_vrk_cpu_state` compares readable per-CPU cpufreq paths for driver, governor and EPP. Shared policies can appear more than once and missing attributes can be skipped. Prefcore, dynamic EPP and boost checks run where their nodes exist.
- `_vrk_module_state` checks selected NVMe schedulers. `_vrkm_blacklist_modprobe` scans generated directives. The comment-only file supplies none.

**Services and networking.** [Runtime service group, L2281–2566](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L2281-L2566).

| Caller or helper | Interpretation |
|---|---|
| `_verify_runtime_services` → `_vrsv_sys_units` | Evaluates `EXPECTED_SERVICES` and implied systemd-resolved. `_vrsv_chk_active_enabled` fails an inactive expected service and, since 7.311.0, one that is **active but not enabled**. It warns only when the unit is absent or unread (V2281, V2290). Bluetooth has an exception for an enabled, inactive service without the controller class. |
| `_vrsv_chk_resolved`, `_vrsv_chk_cpupower` | Active resolved accepts enabled or static and depends on the managed drop-in. A missing `resolved.conf.d` skips this check (V2351). Any other enablement state warns. Active cpupower that is not enabled fails (V2372). |
| `_vrsv_chk_nftables` → `_nft_input_drop_live`, `_vrsv_nft_assert_ping` | Can accept an enabled inactive oneshot with the named input chain live. A failed live policy test with privileges available fails. A live ruleset whose unit is not enabled also fails, because it will not load at the next boot (V2339–2344). An active unit with missing nft can warn. Ping matching requires an IPv4 ICMP echo-request accept on one line. Absence warns. Neither probe walks the entire ruleset or sends traffic. |
| `_vrsv_fw_posture`, `_vrsv_masked_inactive` | UFW state and an approximate rule count are INFO. A declared masked unit still running can fail even after its unit file disappears. |
| `_vrsv_live_conf` → `_bus_prop` | Uses non-activating system bus reads with a three-second timeout per call. Tests eight logind properties and, for active resolved, global MulticastDNS and LLMNR. Differences WARN. Inaccessible properties yield INFO. Failure to read the first logind key marks the set unverified. |
| `_vrsv_user_units` | Failed plasma-powerdevil is FAIL. An unreachable user manager or other failed units can warn. Each `systemctl --user` call gives up after five seconds (V2925). A missing PowerDevil unit skips only its own row. |
| `_vrsv_wifi` → `_vrsv_wifi_nm_backend` | Examines interface, radio, connectivity and P2P device state. Reads the first backend setting in NetworkManager's printed config with an empty internal-config path. A mismatch or failed config parse with working sudo can fail. A listed P2P device expected to be unmanaged can fail. Since 7.311.0 the failure for a non-regular configuration file also covers hidden `conf.d` names and a FIFO at `nm-system-settings.conf`, which used to hang the run (V2409–2414). A radio query without an answer in five seconds warns that radio, device and P2P are unverified. |
| `_vrsv_wifi_powersave` | For a recognized connected Wi-Fi device and explicit value 2 or 3, queries `iw`. The shipped value 2 expects off. A mismatch warns. Missing tool or no state is INFO. The caller first examines the first Wi-Fi state returned by nmcli. |

The bus probes report manager properties, not physical button behavior or per-link DNS. See [login1](https://man.archlinux.org/man/org.freedesktop.login1.5.en) and [resolve1](https://man.archlinux.org/man/org.freedesktop.resolve1.5.en).

**Environment and permissions.** [Runtime environment and session groups, L2569–2881](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L2569-L2881).

| Responsible code | Evidence and limits |
|---|---|
| `_verify_runtime_env` → `_vre_envvars`, `_sysd_env_value` | Reads the user manager's exported environment. An unavailable bus, a failed query or no answer within five seconds warns. See §8f for additions and removals. |
| `_vre_sysctl_runtime` | Compares nine normalized `/proc/sys` values. Missing or unreadable warns, differing fails. |
| `_vre_fstab`, `_vre_fstab_live` | The on-disk check fails absent options, known conflicts and duplicate commit settings on applicable ext4 rows. Malformed rows warn. A FIFO or directory at `/etc/fstab` warns as not a regular file. The live check compares only listed ext4 mounts and target options already present in fstab. A pending remount warns. |
| `_vre_swap` | Reports active zram as OK and other swap as INFO. No active swap or unreadable `/proc/swaps` warns. An xswap directory plus zswap value N triggers a separate warning. `SWAP_RUNTIME` records total and zram counts. |
| `_vre_ntsync`, `_vre_regdom` | Examines ntsync module/device state and matching country output. Missing ntsync can yield INFO. Missing iw or an unexpected country warns. |
| `_vre_bluez_roles` | With headset roles excluded, an available pactl, user bus and running audio service, looks for headset profiles on BlueZ cards. An offered headset profile warns. Since 7.311.0 only a cleanly inactive or absent audio service skips. Any other `is-active` failure warns that the state is unverified (V2742–2744). |
| `_verify_runtime_session` → `_vrs_nm_perms` | Tests regular connection-directory files for 0600 and root:root. The narrower connection *count* filters hidden and backup-like names, certificate suffixes and temporary names. |
| `_vrs_installed_file_perms`, `_vrs_parent_dirs` → `_vpd_dir_perm_check` | System files normally require 0644 root:root. User files require 0600 and the invoking user, without a fixed group. Immediate parent directories are checked for ownership and group/other write bits, following directory symlinks. Since 7.311.0 `/boot/loader` on vfat gets the parent check too, and a failure names the fstab options to set (V2856–2877). `_vrs_vfat_skip` and `_vrs_note` now serve the installed-file check only. |

### 9c. Silent drift, omissions and A3

[`_ry_do_check`, L1909–2057](https://github.com/ryanmusante/ry-verify/blob/373f440c1b13bb6f45f3b322ec27a4906115c5b5/ry-verify.fish#L1909-L2057) uses three phases.

1. `_check_phase_files` checks managed bytes, size, symlinks, modes and system-file ownership. Its mode and owner helpers skip `/boot/*`. Missing or unreadable content is drift. A generator failure or privilege lapse can leave the probe inconclusive.
2. `_check_phase_cmdline` checks the 15 tokens plus `rw`. It omits both the parser scan and dedicated parameter readbacks.
3. `_check_phase_units` and `_svc_chk_expected` check expected units, masks and the live input drop policy. A missing implied resolved unit is skipped. Enabled and static are accepted for that unit, another enablement state is log-only and its active state is ignored here. If an expected unit is not installed, `--check` reports drift only when the unit is named after a package in `PKGS_ADD`, here only `nftables.service`, and otherwise just logs it (V1949–1968, V2030–2035). An absent nft executable on the probed nftables path is drift.

Search the JSONL for `CHECK_DRIFT_CONFIRMED_BEFORE_PREFLIGHT` when interpreting exit 10. A clean result does not exclude package changes, fstab or mounted ext4 option drift, pending applies, external overrides, changed live sysctl or DPM, stale boot entries, user environment drift or a warning in a full run.

There is no dedicated check for a kernel or Mesa version floor, preemption mode, clocksource, platform profile, package architecture, THP, KSM, TTM limits, drirc, Baloo, endpoint DMA protection, benchmark effect or game-specific overrides.

**Silent service results in isolation [high]** · Re-run on the 7.311.0 bodies with identical supplied states in both service probes (§10c). Only the indicated service branch is scored.

| Example | Silent service result | Full service finding |
|---|---|---|
| Implied resolved enabled but inactive | 0 | FAIL |
| NetworkManager unit absent | 0 with a log record | WARN |
| nftables unit absent | 10 | WARN |
| nftables enabled but failed, live input drop and IPv4 ping present | 0 | WARN |
| Live input drop present but IPv4 ping missing | 0 | WARN |
| nftables input probe loses sudo | 3 without earlier drift | WARN |

**A3 remains open.** `_verify_summary` (L1010–1024) reports each section. `_ry_verify_all` (L2891–2913) combines the counts and includes startup observations when applicable. Record the evidence listed in §7h. The historical **295 OK** at 7.203.0 is unsuitable as a threshold.

### 9d. Isolated verification cases

[high] Thirty synthetic cases, rebuilt from this table, gave these outcomes on both the 7.310.0 and 7.311.0 bodies under the five fish versions in §10c. The checks used the pinned function bodies in memory with controlled inputs, simplified message collectors and stand-ins for external readers or phases.

| Cases | Function and inputs | Observed outcome |
|---:|---|---|
| 1 | `_vrkm_module_params`, shipped array and recording readback helpers | Nine calls. Four exact, three boolean, one bracketed policy and the watchdog. |
| 5 | `_vrk_param_rejects`, synthetic timestamped boot records followed by managed IOMMU rejection, option quoting active, filesystem-style complaint, raw split-lock token with splash, raw token alone | FAIL, WARN, ignored complaint, raw plus unrelated INFO, raw INFO plus clean scan. |
| 3 | `_vre_swap`, empty list, swapfile only, zram only with the xswap branch excluded | WARN, INFO, OK. |
| 3 | `_vre_envvars`, MANGOHUD missing, zero or one | WARN, FAIL, OK. |
| 3 | `_vrsv_wifi_powersave`, no result, off or on with expected value 2 | INFO, OK, WARN. |
| 5 | `_vrsv_live_conf`, logind unreadable, ignore or poweroff, then active resolved with both properties yes or no | INFO, OK, WARN, two WARN, two OK for resolved. |
| 6 | `_vsc_check_one`, matching content, changed content, equal strings with different recorded sizes, sudo lapse, symlink, unreadable | OK, mismatch, mismatch despite equal diagnostic hashes, WARN with helper return 2, FAIL, FAIL. |
| 4 | `_ry_do_check`, supplied file and command-line phase results after bypassing external prerequisites in the test only | Clean 0, inconclusive 3, drift 10, drift followed by failed probe 10. |

<a id="reproduction"></a>

## 10. Reproduction and test boundaries

### 10a. Inputs, isolating the generators and measuring bytes

[high] The 7.310.0 and 7.311.0 files were fetched by commit and matched their Git blob IDs. No evidence archive came with this edition's inputs, so its fixtures were rebuilt from the descriptions in §§9–10. They are not part of this repository. Every script passed a fish syntax check.

1. Work as a normal user. Use a private empty directory, a clean environment and fish with startup configuration disabled. Confirm the exact SHA-256 of the **copy being read** against the reviewed list. A different revision requires fresh review before extracting any functions.
2. Extract only the reviewed declarations, destination lists, validation functions, content generators, key/dispatch helpers, hook declarations and hook-order checker. Do not source the whole script, strip its guard, emulate a full deployment or shadow `exit`. The fixture replaces error reporting and teardown with a visible diagnostic and the requested exit code. It never calls the deployment hooks.
3. Set `_ROOT_UUID` globally to `12345678-1234-1234-1234-123456789abc` in the isolated process. Invoke the five installer or three verifier invariants unchanged. Inspect stderr. Normal validations return 0.
4. Evaluate the values as fish arrays. Keep declaration order, spelling and array lengths. Normalize only the temporary home prefix and process IDs in cleanup globs. Within the embedded configuration the installer holds 47 constants and the verifier 43. All 42 shared ones are equal. Across the whole scripts only `VERSION` changed since 7.310.0, and both added `SYSTEMD_COLORS`.
5. Iterate `SYSTEM_DESTINATIONS` then `USER_DESTINATIONS`. Resolve each generator with `_content_fn_for` and render with `_ry_get_file_content` into a file. Record nonzero status before doing anything else. Reject missing, empty or duplicate files. Include user generators and periods in the names. A command substitution that trims trailing newlines invalidates a byte comparison.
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
| Negative controls | Five cases per script. The shipped arrays returned 0. One extra environment member, an overlapping package and an invalid NetworkManager word produced 3. A missing fixture UUID produced generator return 12. Nine profile-value cases per script. The shipped list and a well-formed wrong value passed. Seven malformed values (§8a) passed this check in 7.310.0 and exit 3 in 7.311.0. | No real log or full process claim. |
| Hook ordering | I emitted 0 for shipped, 2 for moving sd-vconsole before systemd and 4 for swapping their positions. | Hook installation and generated initramfs contents |
| Root-layout fixtures | Nine layouts × six calls = 54 per release: full install, four single-file paths and the V warning helper. 7.311.0 differs only for an unresolved `/dev/mapper` name, now refused or warned. An unresolved LVM link and a source outside `/dev` still pass. | Other gates, including a missing UUID which can stop earlier |
| Entry membership fixtures | Eight cases. Ordinary, duplicated, conflicting, wrong-root, no-root and second-root examples passed the **specific** V options check. Missing managed token and fallback-only failed it. | File ownership, image integrity, actual selection and boot success |
| Supplemental §7b screen | 18 synthetic entry files, including CR, LF, CRLF, uppercase extensions, split option lines, fallback, missing, conflicting or second roots, repeated options and excluded files. Same output under gawk and mawk. The test used local paths and a simulated mounted root. | It is outside the verifier and cannot identify the actual selected entry. |
| Single-file installer paths | 30 cases across unchanged destinations, preflight refusals, writes and boot-hook failures, plus seven of post-write verification and recovery. Before hook dispatch an unmanaged target returned 2, a gate refusal 3 and a write failure 1. 7.311.0 differs in one case, the owed apply (§8f). | No actual write to system paths or boot regeneration. |
| Service probes | 28 paired scenarios compared silent returns with full service diagnostics. Five rows, one per expected service that is active but not enabled, changed from WARN to FAIL. See §9c. | Other verifier phases, actual service changes and privileges. |
| Other verifier fixtures | Thirty cases with supplied readers or phase outcomes (§9d), and six recovery-copy states. 7.311.0 differs only for symlinks at copy names, now a warning. | Real services, privileges, live reads and a complete verifier run |

The interpreters were fish 3.6.0 from Debian (3.6.0-3.1+deb12u1), 3.7.0 from Ubuntu and the project's own builds of 4.0.2, 4.9.3 (Arch's current package) and 4.10.0 (released on 21 December). Those three archives have SHA-256 `ec6d4e8c93baab0904393fe376698554d4ef9b5e5aa2c63538e1185165863813`, `8f643d10ad1abb0ef7072764c01ceb5cf61b2d373fda400cf60f0bad69b7e095` and `32c1128e4d1c1549b2309bce6aeda0019ecb7edb0bd0218073a6e617e094e58f`. The table covers 194 cases per release (10 + 18 + 3 + 54 + 8 + 37 + 28 + 36) besides the renders and the §7b screen.

Use `^function ` at column zero to count definitions. For shared names, compare the exact text including the header, description and comments within the definition, ending at its inline terminator or matching column-zero `end`.

### 10d. Publication checks

Check headings outside fenced blocks, every local target, the complete identifier lists, command syntax, table column counts and the integrity of every generated body. Compare metadata and version references across the three documents. Verify each archived file against the working tree, and test the patch against an untouched extraction.

<a id="contract"></a>

## 11. Scope and review contract

**Verdict for 7.311.0 [high]** · PASS-WITH-FIXES for the audit. The verdict does not apply to a running deployment. A3 to A6 require the machine, and A2 depends on a selected game.

### 11a. Boundaries

This reference and its verification procedures cover the Beelink GTR9 Pro profile in §0, including the three managed user paths, the boot path, independent recovery requirements, the installer/verifier pair and title-specific test gates. Unrelated dotfiles, editors, credentials, general backup strategy, other operating systems, multi-user deployments, laptops, UKIs and firmware flashing are outside scope. No BIOS adjustment is prescribed.

Keep deliberate decisions visible, including the 85 W policy, the 60 Hz display and every decision in T5 and §3f. Change a decision only when the owner revises it or directly relevant evidence warrants a separate proposal. Preserve closed questions with the reason and evidence that could reopen them.

### 11b. What every revision must deliver

1. Record the full commit IDs, available source and archive hashes, version strings, relevant source dates and actual local evidence. Separate current observations, historical reports and unresolved items. Inspect each script and both sets of docs. Prefer an upload over a folded release range for the behavior actually visible in that upload.
2. Return the findings matrix grouped by T0–T5, with the columns used in §2. Use KEEP, TUNE, FIX or UNCERTAIN. Rate impact and risk independently. Preserve the ordered exposure review and a verdict per tier plus overall. FAIL means a demonstrated blocking defect. Do not claim deployment success from a documentation review.
3. For every FIX or TUNE identify before and after, both owners, global or function, operational tier, reconciliation class, verifier coverage and the residual gap. Include the count literal in every affected script and byte consequences even when zero. For a new path include its mode, scope, backup, apply and removal behavior.
4. Re-evaluate counts and ordered arrays under fish, render both sides and compare complete content. Exercise controls with visible diagnostics. Check both full and silent verification paths wherever applicable.
5. Return the complete gaming matrix and rate every managed setting against a current source (§4g). Cover the mechanism, source, gate, effect or `not_determinable`, tier and next measurement. Measure as §3d describes, with the fixed refresh and the current route. A source finding can retire a mechanism without producing a benchmark.
6. Track differing upstream versions by channel and date. For code behavior, contemporary source outranks an older issue report. For deployment state, local measurement outranks both. Correct the current brief and preserve the historical changelog.
7. Repeat the review after assembly. Run the fixtures and the §10d checks, inspect rendered tables and references and confirm that the delivered archive holds every published file.

### 11c. Change accounting for this edition

| Finding | Previous guidance → current guidance | Script and verifier implications | Count and generated-byte effect |
|---|---|---|---|
| A5, G-24 | Measure pacing from a second graphics pipe → move off kernels 7.3.0–7.3.10. | None. Neither script checks a kernel version. | None, 0 B. |
| A6 | Not covered → read the reset reason, and keep the display on if it matches. | The reported workaround would make `KERNEL_PARAMS:16` in both scripts. Not proposed. | None. |
| T4-9 | Inspect for manager 24-1 → also look for a second or missing root under 25-1. | I and V keep `KERNEL_PARAMS:15` and `SDBOOT_REMOVE_EXISTING=yes`. V checks membership only. | None, 0 B. |
| T4-11 | Distinguish first, rolling and absent states → also treat copies from 7.176.0–7.308.x as possibly ry-install's own content. | I attempts recovery copies. V inventories them. Both keep `_RY_BACKUP_TARGETS:4`. | None, 0 B. |
| G-27 to G-33, §4g | Not covered → seven measurements and one rating per managed setting. | None. | None. |
| §§7b, 7d | `journalctl --kernel`, which does not exist → `--dmesg`. | None. The verifier's own scan already used `-k`. | None. |

The only class 1 byte change **shipped by the pair** is the nftables comment described in §1, +56 B with no configuration directive change.

<a id="source-register"></a>

## Sources

The primary evidence is linked beside each claim. Online checks are dated **22 December 2026** unless the text gives another date. The historic record in the [uploaded edition](https://github.com/ryanmusante/cachyos-tuning-audit/tree/6360cb000e7518cd27c9184d2d5533a8bbfcbec9) is the sole evidence for the owner's prior observations and decisions.

**Pages not read this time.**

| Page | Result | What stands in for it |
|---|---|---|
| AMD's Ryzen AI Max+ 395 product page | HTTP 503 or a dropped connection on every route | Tom's Hardware for the power figures (G-1). The 100 °C limit rests on the 2026-12-13 reading. |
| AMD's EPYC 9005 tuning guide | Same failures, and a sign-in on the documentation site | Lenovo's guide for the same generation (G-33) |
| docs.vulkan.org and registry.khronos.org | Access refused | The specification source on Khronos's GitHub (G-7) |
| GitHub issue, pull-request, commit and release pages | Not reachable from the review environment | Files, tags and commits read through git and raw file links, live references and the 2026-12-13 readings (§0d). TheRock #10703 is known only from a search index. |
| Comments on freedesktop.org issues | Require sign-in | Issue descriptions and the linked commits |
| wiki.nftables.org | A bot check instead of the pages | Gentoo and ArchWiki examples, and nft(8) (§4e) |

| Question | Evidence to use | Verification |
|---|---|---|
| What changed on GitHub? | [Installer history](https://github.com/ryanmusante/ry-install/commits/main/) and [verifier history](https://github.com/ryanmusante/ry-verify/commits/main/). | Match §0 hashes, then §10. |
| How are entries produced? | The package in §0c, its hook and the version-specific source links in §4a. [systemd-boot](https://man.archlinux.org/man/systemd-boot.7.en) defines what the loader reads. | Identify the installed helper, effective options, selected entry and files under §7a–b. |
| Which kernel and graphics behavior applies? | [Stable releases](https://www.kernel.org/), exact driver sources in §§3–4 and [Mesa release notes](https://docs.mesa3d.org/relnotes.html). Mirrors of upstream code are identified where used. | Distinguish the built, installed and running versions. Use §§7c–e. |
| Is a game faster? | Only matched local measurements meeting §3d can answer. | Record the selected game, build, scene, frame times, run order, temperatures and valid frame count. |
