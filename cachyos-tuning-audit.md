# CachyOS tuning audit for the Beelink GTR9 Pro

**7.310.0 r2** · 13 December 2026 · Ryzen AI Max+ 395 · Radeon 8060S · gfx1151 · systemd-boot

**PASS-WITH-FIXES [high] for this documentation review.** Both scripts produced the same 18 files. The two changed comments explain a possible content mismatch after an upgrade from 7.302.0. No tuning value needs to change on that evidence. Hardware health, bootability and gaming gains remain unmeasured on this revision.

> **Before a kernel upgrade or any entry regeneration**, check the installed boot manager, boot files, recovery copies and root device in §§7a–b and 7f. Under the shipped settings, manager 24-1 can remove hand-added entries and write the 15 profile options twice. The verifier can accept those duplicates. Its success also cannot establish that the selected entry has the right root. Do not reboot with an unresolved boot-file error. A failed single-file write or readback can return 1 before the rebuild hook, even when restoration fails (§8g).

| If you need to… | Start here |
|---|---|
| Review the change since the uploaded edition | [Source pins](#provenance) and [release changes](#changes) |
| Decide what to do on this computer | [Action queue](#queue), [exposure](#exposure) and [host checks](#host) |
| Test a game without changing the profile | [All 26 candidates and measurement protocol](#gaming) |
| Check a disputed claim | [Upstream evidence](#upstream), [corrections](#corrections) and [sources](#source-register) |
| Compare files or explain a verifier result | [Generated files](#reference), [coverage](#coverage) and [reproduction](#reproduction) |
| Maintain the next release | [Review contract](#contract) and [changelog](CHANGELOG.md) |

<a id="provenance"></a>

## 0. Provenance

### 0a. Scope and assumptions

- **Target [medium]** · The supplied brief describes a Zen 5 mini PC with 16 cores, 32 threads, 128 GB LPDDR5X-8000 unified memory, dual M.2 NVMe, two RTL8127 Ethernet links, MT7925 Wi-Fi, an XDNA 2 NPU, a 32 GiB graphics reservation, an 85 W BIOS policy with a 90 °C temperature limit as assumed by both companion READMEs and a BenQ PD3420Q at 3440 × 1440 and fixed 60 Hz. Keep the display and power settings fixed when comparing runs. One refresh takes 16.67 ms.
- **Last deployment evidence [medium]** · The owner last reported 7.255.0 on 27 October 2026. Plain ext4, the Wi-Fi default route, two idle 10 GbE links and the router DNS policy belong to the supplied record. Each can change independently. Neither a new script on GitHub nor a current mirror establishes what is running.
- **Evidence boundary [high]** · This review used the three uploaded Markdown files, first-party GitHub files, public documentation, package contents and isolated fixtures. No profile installation, firmware flash, game benchmark, live verifier run or remote repository edit was performed. The supplied ZIP is preserved. The changelog records past editions in their own time.
- **Confidence** · [high] identifies a reproducible source result, direct measurement or primary reference. [medium] marks a deployment assumption, conditional inference or owner report. [low] marks weak or disputed evidence. UNCERTAIN means the available evidence cannot settle a question. A source can establish a mechanism without predicting its effect on a game.

### 0b. Immutable inputs

The supplied `cachyos-tuning-audit-main.zip` has SHA-256 `5bb217d205e7f7ee951ee169044815aa68495b4cf8e83df337189db4c6583e5a`. Its ZIP comment and the fetched [audit main commit](https://github.com/ryanmusante/cachyos-tuning-audit/tree/65282b43b88d0a2ffe2eaec6a8f9db73e3da5f84) agree. All three files match the GitHub blobs byte for byte. Total input was **4,276 lines and 325,047 bytes**.

| Input | Lines | Bytes | SHA-256 |
|---|---:|---:|---|
| CHANGELOG.md | 640 | 34,746 | `671ae87f400950b0009748c118550256e04a37c2ac3e8759e6cb12f1fb23448b` |
| README.md | 204 | 14,611 | `13661c8f1093dd05b7ebb310c9c5b372c81fa4675a6d65573fa18d5d4ae5d2b8` |
| cachyos-tuning-audit.md | 3,432 | 275,690 | `da3cbd504fed68b81e47863ec791dca078e9031b44e7b683e527fc3923152a61` |

**Companion repositories [high]** · Both main branches resolved to uploads on 9 December 2026. Files were fetched by full commit ID. Their Git blob IDs were independently recomputed. The source files and docs identify 7.310.0. Neither a release asset nor a codeload ZIP is the basis for these hashes.

| Source | Current commit | Previous commit |
|---|---|---|
| ry-install | [2256d2295892c5ae8ea0cb03c17a36ceceb96ee8](https://github.com/ryanmusante/ry-install/tree/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8) | [0f7218ab](https://github.com/ryanmusante/ry-install/tree/0f7218ab2189949f54ff254bf3e6399e49fdf086) |
| ry-verify | [57c98411021caf0a59b699b1b350b20488fec06e](https://github.com/ryanmusante/ry-verify/tree/57c98411021caf0a59b699b1b350b20488fec06e) | [ef17ed70](https://github.com/ryanmusante/ry-verify/tree/ef17ed7091ba57e3bbf43dca729912cd35d06be9) |

| 7.310.0 file | Lines | Bytes | SHA-256 |
|---|---:|---:|---|
| [ry-install / ry-install.fish](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish) | 4,115 | 339,631 | `e58b577aafa2ecd48ab529658b0cf9fd5d256a81ad97400f5ddb5c148fcd8cb0` |
| [ry-install / README.md](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/README.md) | 309 | 33,264 | `abb9dfe8bcb54b5c459fc385429255b75171793bde280be8c0b65acc892b73fb` |
| [ry-install / CHANGELOG.md](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/CHANGELOG.md) | 563 | 32,780 | `821e5ba020f4f842213b24af3a8b2d64d10052845d29c2bae82b7f6aab36f98f` |
| [ry-install / LICENSE](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/LICENSE) | 21 | 1,069 | `2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64` |
| [ry-verify / ry-verify.fish](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish) | 3,025 | 240,855 | `a196ab77c6b7bf100d9bbe4b3a357284e4459748b10b550de042de2beaa086d8` |
| [ry-verify / README.md](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/README.md) | 123 | 11,921 | `e0cffcaf6657d32b41f70fc2763e14d2b0dee19df73d95e961e8807f937bbaa3` |
| [ry-verify / CHANGELOG.md](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/CHANGELOG.md) | 451 | 25,129 | `b05ea4c4c7e981d0081cc42589360c68412a79ae9ef7352e135cef25eafae904` |
| [ry-verify / LICENSE](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/LICENSE) | 21 | 1,069 | `2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64` |

Line references I and V in this edition identify the pinned installer and verifier. The local scripts can be checked with §7h. Use `git -C ~/src/ry-install rev-parse HEAD` and `git -C ~/src/ry-verify rev-parse HEAD` in fish to identify checkouts as well. A matching commit alone does not check local edits.

### 0c. Package evidence

[high] Package archives were fetched from the [CachyOS x86_64 directory](https://mirror.cachyos.org/repo/x86_64/cachyos/) and Arch mirrors and read without executing their programs. These SHA-256 values identify the captures. The six detached signatures were checked using GnuPG and independently published fingerprints. The archives were not installed. Verify the installed package and any overrides on the target.

| Package payload | SHA-256 | Inspected material |
|---|---|---|
| [systemd-boot-manager 24-1](https://mirror.cachyos.org/repo/x86_64/cachyos/systemd-boot-manager-24-1-any.pkg.tar.zst) | `c95ef4496edf7182e0c6267cf7aade182bbf300df780af8c4165fadf545a281b` | `usr/bin/sdboot-manage` and kernel update hook |
| [cachyos-settings 1:1.4.9-1](https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-settings-1%3A1.4.9-1-any.pkg.tar.zst) | `7d8f81e9b46e05e4aa111b195fb9994579fa341983d0bfbe1123ab24cc80f02c` | sysctl, zram generator, zram and I/O scheduler rules |
| [cachyos-gaming-applications 1.0.0-4](https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-gaming-applications-1.0.0-4-any.pkg.tar.zst) | `fbd5958c24fb94ab56c64f207c83e15f7312aa38387e59b0a8872a91f8ce7ec9` | `.PKGINFO` directly requires gamescope, MangoHud, its 32-bit package, Steam and the gaming meta package |
| [linux-firmware-amdgpu 1:20261019-1](https://mirror.cachyos.org/repo/x86_64/cachyos/linux-firmware-amdgpu-1%3A20261019-1-any.pkg.tar.zst) | `8c9a55e18580d611247208702c98f569aeb9e139b5818419908a0e1aad2d531c` | Package version, decompressed GC 11.5.1 MES and KIQ images (§5b) |
| [cachyos-gaming-meta 1:1.0.0-9](https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-gaming-meta-1%3A1.0.0-9-any.pkg.tar.zst) | `8bf3c710afb4e830db40f681f041ec59b0d28a90a8588e388a31d6a18a0608c1` | `.PKGINFO` and `99-splitlock.conf` |
| [mkinitcpio 42.2-1](https://geo.mirror.pkgbuild.com/core/os/x86_64/mkinitcpio-42.2-1-any.pkg.tar.zst) | `7c412bc5f45a145e11794d85d0c7945f038452a29655af4d4d433db1ae9db972` | Main config and `hook.preset` template |

**Signature evidence [high]** · All six detached signatures returned `VALIDSIG` for the package bytes listed above. The five CachyOS packages matched [CachyOS’s published fingerprint](https://wiki.cachyos.org/cachyos_basic/download/) `882DCFE48E2051D48E2562ABF3B607488DB35A47`. For [mkinitcpio](https://archlinux.org/packages/core/any/mkinitcpio/) the signer matched [Lukas Fleischer in the Arch directory](https://archlinux.org/people/developers/) at `2E36D8620221482FC45CB7F2A91764759326B440`. Keys came from the CachyOS and Arch keyrings. An isolated key store had no local owner trust. The result establishes matching signatures with these pinned keys, without certifying the machine's package trust policy or proving freshness. See `signatures/packages.tsv` and `verify-packages.py` in the evidence archive for the exact signature URLs and an offline replay.

The [znver4 repository](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/) listed `linux-cachyos 7.3.8-1` and `mesa`, `lib32-mesa`, `vulkan-radeon` and `lib32-vulkan-radeon` at `3:26.3.2-1`. A build recipe ahead of a mirror, a different architecture directory and a running kernel provide different information. Check repository ordering with `pacman-conf --repo-list` and the installed inventory with §7a. An online index can roll forward after publication.

### 0d. Upstream snapshot on 2026-12-13

[high] **Boot entries need review before regeneration.** The public CachyOS index now lists
`systemd-boot-manager 24-1`. On the regular-entry path, the pair supplies the same 15 parameters
through both inputs. Version 24 appends the second list to the first. It can also remove unrelated
entries before it verifies the replacement images. See T4-9 and §4a.

These are observations at access time. A source recipe, a file listed on a mirror, a candidate
in a local sync database and a booted version answer different questions. This table compares
source recipes and directory listings. §0c distinguishes the packages examined directly. No package transaction or local hardware measurement is implied.

| Component | Previous brief → evidence now | Source and qualification |
|---|---|---|
| Linux | 7.4-rc3 → **7.4-rc6** mainline and 7.3.5 → **7.3.8** stable | [Kernel archives](https://www.kernel.org/) list both on 2026-12-06. [Stable tree](https://github.com/gregkh/linux/blob/v7.3.8/Makefile) and [release candidate](https://github.com/torvalds/linux/blob/v7.4-rc6/Makefile) agree. |
| linux-cachyos | 7.3.5-2 → **7.3.7-2** generic, **7.3.8-1** v3, v4 and znver4, **7.3.8-2** recipe | [x86_64](https://mirror.cachyos.org/repo/x86_64/cachyos/), [v3](https://mirror.cachyos.org/repo/x86_64_v3/cachyos-v3/), [v4](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-v4/) and [PKGBUILD](https://github.com/CachyOS/linux-cachyos/blob/5f922635992f7f31b954f0f4b48eb0fb0a52f650/linux-cachyos/PKGBUILD#L183-L189) diverge. |
| Mesa and RADV | 26.3.1 → **26.3.2** upstream. Generic `mesa` and `vulkan-radeon` both **3:26.3.1-5**, v3 and znver4 both **3:26.3.2-1** | [Release notes](https://docs.mesa3d.org/relnotes.html) and mirror listings above. [Upstream development VERSION](https://gitlab.freedesktop.org/mesa/mesa/-/raw/main/VERSION) reads 27.0.0-devel. |
| Firmware | Tag 20261019 → **20261124**. Generic `linux-firmware` and `linux-firmware-amdgpu` both **1:20261019-1** | [Upstream tags](https://gitlab.com/kernel-firmware/linux-firmware/-/tags) and generic mirror. **Same GC 11.5.1 MES image** across these two tags. A4 remains open. |
| Boot components | 21-1 → **24-1** on generic mirror. Arch core **mkinitcpio 42.2-1** unchanged | [Boot recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/systemd-boot-manager/PKGBUILD) and [Arch package](https://archlinux.org/packages/core/any/mkinitcpio/). Check the installed helper hash as well as its version. |
| cachyos-settings | 1:1.4.5-1 → **1:1.4.9-1** | Generic mirror and [recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/cachyos-settings/PKGBUILD). Tagged source retains 12 vendor sysctls and the zram event rule. |
| Gaming packages | `cachyos-gaming-applications` **1.0.0-4**, `cachyos-gaming-meta` **1:1.0.0-9**, `gamescope` **3.17.0-1** generic, **3.17.1-1** on [znver4](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/) | Generic index for both metapackages. The [meta recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/cachyos-gaming-meta/PKGBUILD) is already **1:1.0.0-10**. |
| proton-cachyos | Native and SLR **1:11.0.20261015-1** on the generic index | [SLR implementation](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261015-slr/proton) and [changelog](https://github.com/CachyOS/proton-cachyos/blob/ac1b63b65ab42662fc3af47bd2ff06148d84cc7a/CHANGELOG.md#L1-L57). Pending changes are under `next`. |
| MangoHud and GTK | MangoHud **0.8.4** remains the listed release. GTK documentation 4.24.1 → **4.25.2** | [MangoHud release](https://github.com/flightlessmango/MangoHud/releases/tag/v0.8.4) and [GTK manual](https://docs.gtk.org/gtk4/running.html). Documentation versions do not establish installed builds. |
| Trackers | [MangoHud #1794](https://github.com/flightlessmango/MangoHud/issues/1794) and [systemd #33579](https://github.com/systemd/systemd/issues/33579) open. [systemd #37079](https://github.com/systemd/systemd/pull/37079) draft, open, unmerged | Direct status checks supersede the two earlier unreachable results. [systemd #33973](https://github.com/systemd/systemd/issues/33973) and [ROCm #6165](https://github.com/ROCm/legacy-rocm-build/issues/6165) closed. Issue status alone says little about this machine. |

Compare the running kernel, installed packages and **already cached** repository metadata in fish.
A missing local package, unavailable sync database or a different architecture priority can change
the result. These commands neither refresh databases nor install packages.

```fish
uname -r
set -l audit_packages linux-cachyos mesa vulkan-radeon lib32-vulkan-radeon linux-firmware-amdgpu systemd-boot-manager mkinitcpio cachyos-settings cachyos-gaming-applications cachyos-gaming-meta proton-cachyos-slr gamescope mangohud gtk4
pacman --query $audit_packages
env LC_ALL=C pacman --sync --info $audit_packages | string match -r '^(Repository|Name|Version)\s+.*'
```

<a id="changes"></a>

## 1. Changes from 7.302.0

### 1a. What changed across the pair

[high] Eight minor steps separate the two pins. Eleven installer and ten verifier snapshots cover the interval including both endpoints. Each was checked against its Git blob ID and evaluated in fish. A duplicate upload can preserve a script even when the repository changes.

| Measure | 7.302.0 | 7.310.0 | Significance |
|---|---:|---:|---|
| Source lines, install / verify | 3,962 / 2,881 | 4,115 / 3,025 | +153 / +144 |
| Source bytes, combined | 540,376 | 580,486 | +40,110 |
| Function declarations | 255 / 193 | 260 / 199 | Five and six new names respectively. No names removed. |
| Shared function names | 81 | 82 | Exact definition spans under §10. See the method correction in §5. |
| Verification function group | 80 | 83 | Adds swap, Wi-Fi power save and live service configuration. Additional helpers sit outside the group. |
| Length checks | 22 / 18 | 22 / 18 | Same 22 distinct keys. The installer changed a post-hook tag without changing its length. |
| Managed files | 15 + 3 | 15 + 3 | Same order and destination paths |
| Generated bytes | 6,229 | 6,258 | nftables +11 and udev +18. All other files unchanged. |
| User environment / sysctl / kernel tokens | 12 / 9 / 15 | 12 / 9 / 15 | Same ordered values, including all three Keychron IDs |
| Governor / EPP / DPM | `powersave` / `performance` / `high` | Same | Policy intent only. Measure effective state in §7. |
| Full installer dependencies | 41 required + 8 optional | 42 required + 7 optional | Adds `sync` and drops `pkill` |
| Main argument banner | 3,837 / 2,798 | 3,992 / 2,944 | Historical locator only. It is unsafe to use the old line-deletion recipe. |

### 1b. Upload history

[high] The link in each cell identifies the script checked. Dates in the scripts can differ from the UTC upload date. A release change is assigned to the first inspected upload carrying it.

| Release | Installer | Verifier | Operational change or evidence |
|---|---|---|---|
| 7.302.0 | [0f7218ab](https://github.com/ryanmusante/ry-install/blob/0f7218ab2189949f54ff254bf3e6399e49fdf086/ry-install.fish) | [ef17ed70](https://github.com/ryanmusante/ry-verify/blob/ef17ed7091ba57e3bbf43dca729912cd35d06be9/ry-verify.fish) | Pair cited by the supplied brief. |
| 7.303.0 | [6768c019](https://github.com/ryanmusante/ry-install/blob/6768c0191f0dd5b3e69f05890e62c3512d09020f/ry-install.fish) | [df777897](https://github.com/ryanmusante/ry-verify/blob/df7778970bb8c12b6b86b8bb4755f40012d2d26b/ry-verify.fish) | I surfaces missing iw and adjusts restart messages. V follows the release. |
| 7.304.0 | [04fdcb71](https://github.com/ryanmusante/ry-install/blob/04fdcb718b5eecb8e83191ab5340977da946e072/ry-install.fish) | [c71ad352](https://github.com/ryanmusante/ry-verify/blob/c71ad352d1e5bf4b9f156f3f9532f39596c71141/ry-verify.fish) | V warns about the missing regulatory-domain tool. I adjusts two messages. |
| 7.305.0 | [7ce63fb2](https://github.com/ryanmusante/ry-install/blob/7ce63fb27db7240e75fe5d3419f9da871d413f22/ry-install.fish) | [16cee75a](https://github.com/ryanmusante/ry-verify/blob/16cee75a9c92685fc371f243dddd1b67b529f8d7/ry-verify.fish) | Both revise remediation hints. I also changes package and final summary text. |
| 7.306.0 | [3e7fdff2](https://github.com/ryanmusante/ry-install/blob/3e7fdff2e7d2db457bb7b949743f9a81bcb9eee3/ry-install.fish), [eec9267d](https://github.com/ryanmusante/ry-install/blob/eec9267d7cb7c7b6f5c59e1fc9d87120d38a5e43/ry-install.fish) | [67a74cbc](https://github.com/ryanmusante/ry-verify/blob/67a74cbc45abefdf40aee0057ea2c3fb92e369f3/ry-verify.fish), [9ba2052e](https://github.com/ryanmusante/ry-verify/blob/9ba2052eb835ab5d7ee0a0fe32dd2793db9fbe05/ry-verify.fish) | V adds the live swap check. Duplicate uploads preserve each script. |
| 7.307.0 | [4bb6ec7f](https://github.com/ryanmusante/ry-install/blob/4bb6ec7f5aacfa20bc86d6c4aedc8254af560f07/ry-install.fish) | [2e375a06](https://github.com/ryanmusante/ry-verify/blob/2e375a06d7d1db0411d05abf5c5975feb2c9aa17/ry-verify.fish) | V revises the Vulkan package hint. I has no function-body change. |
| 7.308.0 | [d8bb6842](https://github.com/ryanmusante/ry-install/blob/d8bb6842911822d5770355fdafb10df66624577a/ry-install.fish) | [4265ab28](https://github.com/ryanmusante/ry-verify/blob/4265ab283916cad8a64c8fcd7faac6b2c4a9f32b/ry-verify.fish) | V adds live bus and Wi-Fi power checks. I follows the release. |
| 7.309.0 | [bbbb37e4](https://github.com/ryanmusante/ry-install/blob/bbbb37e4e087f1f4f27384d9691a67b4265b059d/ry-install.fish), [72389257](https://github.com/ryanmusante/ry-install/blob/72389257f3cfd604e6fa9fac1d21f36bb1002561/ry-install.fish) | [39caf404](https://github.com/ryanmusante/ry-verify/blob/39caf4042bb16fd809f4f6ac4b010eb63b87f3b4/ry-verify.fish) | Copies, flushes, timeout and post-hook routing change. I was uploaded twice with identical script bytes. |
| 7.310.0 | [2256d229](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish) | [57c98411](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish) | Root-layout policy, recovery warnings, stricter inputs and verifier changes. Two generated comments change. |

**7.309.0 [high]** · A first recovery copy or an absence marker can now accompany the rolling backup. Temp-file flush precedes replacement. Directory sync trouble is logged separately. A stale claim can be reclaimed to a bounded depth. Timeouts distinguish pacman from other commands. The third `_RY_POST_HOOKS` entry moves from `boot` to `loader`. A single-file update of `/etc/sdboot-manage.conf` can regenerate entries without rebuilding initramfs. See §8f–g before assuming rollback is possible.

**7.310.0 [high]** · I checks supported root layouts for the affected targets. V warns on detected exceptions under `--verify`. The silent mode omits that layout probe. Both validate more embedded strings, reject sourcing or piping before option parsing, handle non-regular destinations more defensively and restrict cleanup to their own work. A symlink at the installer lock directory is a gate error. I preserves mode and POSIX ACL during an ext4 fstab rewrite and normally targets only missing add-list packages explicitly. V revises kernel complaint matching, preset selection, Wi-Fi device choice, backup interpretation, package database fallback, bus timeouts and audio probing. See §§8–9 for exact limits and exceptions.

**Generated differences [high]** · I and V both corrected the ICMPv6 comment and the NVMe scheduler comment. The old 7.302.0 text and the current rendered files match after removing only those two comment lines. Neither a change in packet handling nor a scheduler change follows from that diff. Neither expected discrepancy should be suppressed until the rest of the file has been compared.

### 1c. Retired questions and reversals

[medium] The dates before 7.302.0 below identify the history recorded in the [previous edition](https://github.com/ryanmusante/cachyos-tuning-audit/blob/65282b43b88d0a2ffe2eaec6a8f9db73e3da5f84/cachyos-tuning-audit.md) and the two companion changelogs. The current state was checked against the new sources. Earlier owner decisions are preserved without treating earlier benchmarks as current tests.

| Area | Historical point | Disposition at the current pin |
|---|---|---|
| Firewall and DNS | 7.137.0, 7.147.0–7.148.0 | No Remote Play port set, host DNS server list, forced DoT or DNSSEC policy. mDNS and LLMNR are disabled. Verify actual routing separately. |
| Preemption and compression | 7.139.0 r2, 7.140.0, 7.158.0 | No required `preempt=` token. Explicit zstd option `-3`. The former `-T0` entry and the earlier `-1` do not ship. |
| Wayland and FSR4 | 7.156.0, 7.181.0, 7.195.0 | Neither a global forced Wayland path nor global FSR4 overrides ship. Proton can have its own defaults. |
| Network budgets | 7.157.0 | Both overrides retired. Other writers can change defaults. Check counter deltas under load. |
| IPv6 and UMIP | 7.159.0–7.160.0 | The ICMPv6 set exists. The profile disables IPv6 at boot. No `clearcpuid=umip` or blanket assurance of dual-stack service reachability. |
| IOMMU and Wi-Fi | 7.164.0 | `amd_iommu=on` absent, `iommu=pt` present, NetworkManager retry value asserted. These are independent settings. |
| Hook routing | By 7.169.0 | The exact loader path replaces a broad boot glob. Check the current mirror order even if the count passes. |
| zram | 7.171.0 | No profile swappiness override. Check vendor rules and the actual runtime value. |
| Recovery | 7.176.0 → 7.309.0 | The old side-by-side preservation mechanism ended. A central first-copy mechanism returned for four boot paths and fstab only. |
| HUD and fsck | 7.195.0, 7.198.0, 7.232.0 | CPU stats on, CPU temperature commented, 21 directives, `fsck.mode=force`. |
| Verifier and firewall | 7.195.1–7.198.0 | NMI watchdog tracked via sysctl. Silent check has separate drift rules. UFW handoff is gated. Module readbacks expanded further in 7.266.0. |
| GPU memory, CPU and watchdog | 7.198.0–7.217.0 | Boosters and explicit TTM limit retired. `nowatchdog` restored. After governor reversals the value remains `powersave`. |
| Session | 7.212.1–7.217.0 | Both RADV flags and `MANGOHUD_DLSYM=1` are present. Deployment does not establish a reader or a performance effect. |
| Input and audio | 7.220.0–7.256.0 | Keychron list, P2P exclusion, JACK provider, Xbox rule and four Bluetooth roles survive. Soft-mixer file retired. |
| Detection | 7.233.0–7.266.0 | IPv4 ping assertion narrowed. Hook ordering moved to I. V has no `--report`. Retain the current module and AMD P-State checks. |
| T4-6 | Withdrawn previously | The modprobe scan and the mask scan run at different points. Treat their evidence separately. |

The historical deployment notes include 295 OK at 7.203.0 on 17 September, a reported MES 0x92 on 30 September, removal of a stray original by 2 October and a 7.255.0 deployment with no new baseline recorded. The old 17-file comparison and the absence of backup copies at that time do not specify expected results today.

<a id="queue"></a>

## 2. Action queue and findings

**Check the boot path before the next kernel transaction.** The CachyOS mirror now lists
systemd-boot-manager 24-1. With the two unmodified 7.310.0 inputs, a regular entry produced
by that version without overrides gets **32 fields**, including **two copies of each of the
15 profile tokens**. Regeneration can also delete hand-written entries. First identify the
installed manager, the root device and the files that would be replaced. Then inspect the
recovery copies. See T4-3 and T4-9 through T4-11 before relying on any recovery plan.

### Findings matrix

Impact rates the consequence of getting the finding wrong. Risk rates the proposed **read,
preservation step or documentation correction**. Editing boot inputs, reloading a firewall
and testing a reboot have much higher consequences and are outside those ratings.
[high] denotes direct source evidence. [medium] covers historical observations or a result
conditional on local state. [low] would require stronger evidence before action.
All links in §§2 and 6 were consulted on 2026-12-13 unless expressly identified as historical.

I and V identify line numbers in
[ry-install 7.310.0](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish)
and [ry-verify 7.310.0](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish).
The host checks in §7 distinguish deployed state from these sources.

```text
┌──────────┬────────────────┬───────────┬───────────────────────┬────────┬──────┬───────────┐
│ ITEM     │ CURRENT        │ CALL      │ RECOMMENDED           │ IMPACT │ RISK │ EVIDENCE  │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T0-1–8   │ Earlier host   │ KEEP      │ Retain dated readings │ Med    │ Low  │ T0 table  │
│ A1       │ ASPM read      │ KEEP      │ Use as history        │ Low    │ Low  │ T0-2      │
│ A2       │ Proton unknown │ UNCERTAIN │ Match build to game   │ Med    │ Low  │ G-14      │
│ A3       │ 7.203.0 only   │ UNCERTAIN │ Collect fresh result  │ High   │ Low  │ §7, §9    │
│ A4       │ MES 0x92       │ UNCERTAIN │ Pair with package     │ Med    │ Low  │ §4, §7    │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T1-1     │ HUD 21 active  │ KEEP      │ Check live telemetry  │ Low    │ Low  │ V1591     │
│ T1-2,3,5 │ Closed         │ KEEP      │ No global additions   │ Low    │ Low  │ V450,1591 │
│ T1-4     │ No user copy   │ KEEP      │ Save custom files     │ High   │ Low  │ I2092     │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T2-1,6–8 │ Closed         │ KEEP      │ Preserve scope        │ Med    │ Low  │ §9        │
│ T2-2     │ Invalid first  │ KEEP      │ Inspect full ruleset  │ Med    │ Low  │ V1534     │
│ T2-3     │ RAPL private   │ KEEP      │ Keep mode restricted  │ Med    │ Low  │ T0-4      │
│ T2-4     │ P-State active │ KEEP      │ Check runtime state   │ Med    │ Low  │ V2118     │
│ T2-5     │ Vendor zram    │ UNCERTAIN │ Read live sysctl      │ Med    │ Low  │ V2643     │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T3-1     │ C-state cap 1  │ KEEP      │ Check idle driver     │ Med    │ Low  │ T0-1      │
│ T3-2,5   │ Closed         │ KEEP      │ Leave absent          │ Med    │ Low  │ I612      │
│ T3-3     │ force + yes    │ KEEP      │ Read fsck journal     │ High   │ Low  │ T0-3      │
│ T3-4     │ ASPM controls  │ KEEP      │ Read link state       │ Med    │ Low  │ T0-2      │
│ T3-6     │ 15 parameters  │ KEEP      │ Compare both inputs   │ High   │ Low  │ T4-9      │
│ T3-7     │ nowatchdog     │ KEEP      │ Check both detectors  │ Med    │ Low  │ V2167     │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T4-1     │ Legacy entry   │ UNCERTAIN │ Inventory actual BLS  │ High   │ Low  │ V1395     │
│ T4-2,7,8 │ Closed         │ KEEP      │ Retain checks         │ Med    │ Low  │ §8, §9    │
│ T4-3     │ Entry cleanup  │ KEEP      │ Protect other entries │ High   │ Low  │ I611      │
│ T4-4     │ Policy probe   │ UNCERTAIN │ Check handoff live    │ High   │ Low  │ I2864     │
│ T4-5     │ Six sweeps     │ KEEP      │ Review WARN and INFO  │ Med    │ Low  │ V2005     │
│ T4-6     │ Withdrawn      │ KEEP      │ Check log order       │ Low    │ Low  │ V2007     │
│ T4-9     │ Manager 24-1   │ FIX       │ Update boot guidance  │ High   │ Low  │ I3755     │
│ T4-10    │ Layout test    │ UNCERTAIN │ Confirm root stack    │ High   │ Low  │ I680      │
│ T4-11    │ 5 copy targets │ FIX       │ Update recovery map   │ High   │ Low  │ I1969     │
├──────────┼────────────────┼───────────┼───────────────────────┼────────┼──────┼───────────┤
│ T5       │ Owner choices  │ KEEP      │ Respect scope         │ High   │ Low  │ I610–653  │
└──────────┴────────────────┴───────────┴───────────────────────┴────────┴──────┴───────────┘
```

**Overall documentation verdict — PASS-WITH-FIXES.** Both FIX rows apply to the brief.
They change zero configuration values, array lengths, count assertions, generators or
managed bytes in either script. The §8d–e reference bytes remain the shipped baseline.
No performance change is justified by these findings. The host has no verdict for 7.310.0.

### T0 — Historical measurements and open reads · PASS

All eight T0 observations came back by the 7.158.0 edition. The table preserves the
measurements as supplied [medium]. The right column identifies what each can establish.

| ID | Returned observation | Evidence limit |
|---|---|---|
| T0-1 | Two idle samples. Package 21.33 / 21.69 W, cores 3.93 / 4.20 W, Busy% 0.13 / 0.24. | Reference for matched idle tests only. Neither sample isolates one setting. |
| T0-2 | Every inspected PCIe link showed `ASPM Disabled`, including links advertising L0s/L1 and L1 substate capability. | Confirms link state at capture. The incremental effect of each ASPM control is unmeasured. |
| T0-3 | Root filesystem was ext4. | An ext4 filesystem can sit above encryption, LVM or RAID. Confirm its backing device for T4-10. |
| T0-4 | One labelled k10temp channel, Tctl on `temp1_input`. No Tdie or Tccd label. `energy_uj` mode 0400. | A mode or label says little about the source of a HUD metric. |
| T0-5 | Two reads at roughly twofold traffic separation. Zero drops and squeezes on all 32 CPUs. | No measured pressure then. Reassess only on representative load, especially after a route change. |
| T0-6 | Global `dynamic_epp` read disabled, per-CPU EPP read `performance`. | The global node is version-dependent. Check exposed preference attributes. |
| T0-7 | Four `.ry.bak` and two `.ry.orig` files. | Historical inventory. The current naming and recovery rules changed twice. |
| T0-8 | Foreign `resolv.conf` mode, both 10 GbE links down, default route through `wlan0`. | Use Wi-Fi for the historical baseline. Re-read the route for any comparison with G-8. |

**T0-6 [high].** Linux 7.3.8 expresses dynamic EPP as a preference. The
[driver](https://github.com/gregkh/linux/blob/v7.3.8/drivers/cpufreq/amd-pstate.c#L1385-L1453)
rejects the literal `custom` and rejects `dynamic` under the performance policy.
Under `powersave` dynamic selection still depends on successful setup. Both scripts
limit `_RY_EPP_LEVELS` to five named choices. V2118–2146 checks the exposed driver,
governor and EPP values and also tries the older 7.1–7.2 global switch. If that path
is absent, `_chk_sysfs_eq` logs `CHECK_SYSFS_ABSENT` and prints no comparison.
An absent switch provides no affirmative result.

**T0-7 [medium].** The 2026-09-17 run left no `.ry.bak` and one sibling
`/etc/sysctl.d/95-ry-overrides.conf.ry.orig`. The 2026-10-02 sweep found no
`.ry.orig` in `/etc`. No boot-file `.ry.bak` was reported before the 7.255.0 deploy.
These observations predate the 7.309.0 recovery design in T4-11.

| Advisory | Status | Next useful evidence |
|---|---|---|
| A1 | Answered by T0-2 | Revisit if firmware, kernel or PCI topology changes. |
| A2 | Open | Record the installed proton-cachyos build and the compatibility tool actually selected for the title. See G-14. |
| A3 | Open for this pair | The 7.203.0 run on 2026-09-17 returned 295 OK (211 static + 84 runtime), zero FAIL, WARN and GEN_FAIL, 17/17 matches and zero reported parser rejections. The last reported deploy was 7.255.0 on 2026-10-27 with no follow-up baseline. Collect a new result after the intended deploy, reboot and graphical login. |
| A4 | Open | MES 0x91 and KIQ 0x75 on 2026-08-14, then MES 0x92 on 2026-09-30 with no package record. Compare the next reading with the running kernel, AMD firmware package and boot date. The GC 11.5.1 images examined in §4 encode 0x96 at both tags 20261019 and 20261124. Only a live reading can identify the loaded version. |

For A3, retain both commit IDs, the startup and section counts, combined line, exit
status, unread or skipped checks, JSONL and all 18 file results. A warning-only run
can exit 0. The 7.310.0 comments alone can produce mismatches on older udev and nftables
files. Diff those two files before attributing the result to a policy change.

### T1 — User session · PASS

- **T1-1 [high].** Keep 21 active MangoHud directives. `cpu_stats` was commented in
  7.159.0 and restored in 7.195.0. `no_small_font` and `alpha=0.8` arrived in 7.229.0,
  then `text_outline=0` in 7.232.0. `cpu_power` remains on and `cpu_temp` commented.
  [MangoHud #1794](https://github.com/flightlessmango/MangoHud/issues/1794) was open when
  checked. Its report concerns a 9800X3D and discrete RX 7900 XT. Applicability to this
  APU remains uncertain. Compare the separate HUD profile before reconciling it. A HUD
  change requires both generators and V1591–1605's literal list. See G-9 for logging.
- **T1-4 [high].** The old universal first-adoption preserve ended in 7.176.0. The narrower
  recovery scheme in T4-11 excludes all three user files. `10-environment.conf`,
  `MangoHud.conf` and `51-ry-bluez-roles.conf` can be replaced in full when bytes differ.
  Keep custom content independently. Use a separate supported override only after checking
  its precedence and the running application. Reapplying identical bytes can still repair
  metadata.
- **Closed [high].** T1-2 removed the global Proton Wayland request in 7.156.0. T1-3
  retired the remaining FSR4 switches by 7.195.0. T1-5 has covered every active HUD
  directive since 7.198.0. Directive presence and byte comparison do not establish that
  a game loaded this file.

### T2 — Managed configuration · PASS

A successful full-file replacement reconciles the file itself. Service reloads, external
overrides and per-connection settings can still change effective behavior. Section 8f maps
which state persists.

- **T2-2 [high].** Keep invalid-state drop before established/related and loopback.
  This intentionally drops an invalid packet even on loopback. The
  [nftables workstation examples](https://wiki.nftables.org/wiki-nftables/index.php/Simple_ruleset_for_a_workstation)
  vary in their first accept rule. The project's [IPv6 example](https://wiki.nftables.org/wiki-nftables/index.php/Quick_reference-nftables_in_10_minutes)
  drops invalid traffic before accepting loopback. The Gentoo and ArchWiki examples differ on this order, as shown in §4e.
  [Netfilter verdict semantics](https://wiki.nftables.org/wiki-nftables/index.php/Configuring_chains)
  and the actual ordered rules govern. V1534 checks individual statements. A pure
  reordering is caught by the full-file comparison. No loopback regression was supplied.
- **T2-3 [high].** Keep access to `energy_uj` restricted. No new udev destination.
  [MangoHud 0.8.4](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/cpu.cpp#L732-L797)
  tries hwmon, then positive AMD APU power telemetry before falling back to RAPL.
  The actual data source is unverified on this boot. See §6 for the permission trade-off.
- **T2-4 [high].** Keep `amd_pstate=active` explicit. The
  [CachyOS 7.3 configuration](https://github.com/CachyOS/linux-cachyos/blob/5f922635992f7f31b954f0f4b48eb0fb0a52f650/linux-cachyos/config#L778-L780)
  selects mode 3, [Active/EPP](https://github.com/gregkh/linux/blob/v7.3.8/drivers/cpufreq/Kconfig.x86#L55-L67).
  V2142 reads the effective mode. An explicit token can mask a change in the build default,
  so this check cannot detect a changed build default by itself. Changing the token would
  be T3 work.
- **T2-5 [high] for source, [medium] for expected runtime.** The vendor
  [70-cachyos-settings.conf](https://github.com/CachyOS/CachyOS-Settings/blob/984681c7d143641944ab7caf50817017bcd2af8d/usr/lib/sysctl.d/70-cachyos-settings.conf)
  sets swappiness 100, page-cluster 0 and `kernel.nmi_watchdog=0`.
  The profile's 95 file repeats the watchdog value and sets the two watermark keys.
  [30-zram.rules](https://github.com/CachyOS/CachyOS-Settings/blob/984681c7d143641944ab7caf50817017bcd2af8d/usr/lib/udev/rules.d/30-zram.rules#L13-L14)
  writes swappiness 150 and requests zswap off on a `change` event for initialized
  `zram0`. A later write can win. Treat the ArchWiki value 180 as a candidate
  under G-3. Read the live value and identify the last writer before diagnosing drift.
  V2643–2662 reports zram as OK, other active swap as INFO and no active swap as WARN.
  An unreadable inventory or xswap with zswap off also warns. A disk-only swap setup can
  lack zram without triggering the no-swap warning.
- **Closed [high].** T2-1 left both netdev budget settings out after T0-5. T2-6 covers
  `autoconnect-retries-default=0`. T2-7 covers the eight readable module parameters
  listed under T3. T2-8 now requires an IPv4 ICMP line in the live ping probe. Static
  absence fails, live absence warns when the live policy probe runs. See T4-4 for what can still go unchecked.

### T3 — Kernel command line · PASS

**Where to look [high].** Both scripts validate `KERNEL_PARAMS:15` and restrict the
tokens to letters, digits and `._,=-`. Both render the parameter list twice. Only
ry-install writes it. V1258 and V1312 check the source files. V1395 looks for these tokens
across all `options` lines of each non-fallback Linux entry. V2027 and silent V1905
look for each token plus `rw` in `/proc/cmdline`. The static cmdline check also tests
the detected `root=UUID=` when available. No equivalent root identity assertion runs
against the entry options or live command line. An expected token can coexist with a
conflicting token. Check sources, generated entries, current boot and readbacks separately.

V2044's current-boot journal scan falls back to the kernel ring buffer. It filters for
single-line records and known rejection formats. V2167 covers eight module settings
plus `kernel.watchdog`. V2142 checks the AMD P-State mode. A clean parser scan alone
cannot prove that a setting took effect.

- **T3-1 [high].** Retain `processor.max_cstate=1` by decision. It limits
  [acpi_idle state indices](https://docs.kernel.org/admin-guide/pm/cpuidle.html)
  when that driver is active. Check the driver and exposed states. A module parameter
  value alone cannot establish actual residency, power or exit latency. Keep T0-1 as
  the historical reference with the reported 85 W firmware ceiling and GPU DPM level.
- **T3-3 [high].** Keep `fsck.mode=force`, restored in 7.195.0 after the earlier switch
  to `auto`, and `fsck.repair=yes`. [systemd-fsck(8)](https://man.archlinux.org/man/systemd-fsck.8.en)
  requests a full check and affirmative answers to repair prompts **when the checker
  runs**. Check the initrd, filesystem type, mount policy and fstab pass number. A root
  check in the initrd can suppress the later root service. Use its actual journal and
  duration for any cost estimate. The kernel parser cannot certify userspace repairs.
- **T3-4 [high].** Keep `pcie_aspm.policy=performance` and `mt7925e.disable_aspm=1`.
  The [Linux PCIe policy](https://github.com/gregkh/linux/blob/v7.3.8/drivers/pci/pcie/aspm.c#L291-L318)
  requests ASPM and clock power management off on links Linux controls. The
  [MT7925 endpoint path](https://github.com/gregkh/linux/blob/v7.3.8/drivers/net/wireless/mediatek/mt76/mt7925/pci.c#L598-L601)
  uses the module option or a separate MT7927 hardware condition.
  [`pcie_aspm=off`](https://docs.kernel.org/admin-guide/kernel-parameters.html)
  leaves firmware settings alone. T0-2 confirms the earlier result with both settings.
- **T3-6 [high].** The source cmdline has 17 fields, including `rw` and `root=UUID=…`.
  Historical counts went 14 → 15 after `ttm.pages_limit` in 7.199.0 → 16 after
  `nowatchdog` in 7.204.0 → 15 after the TTM override left in 7.217.0. Count the
  rendered entry separately under T4-9.
- **T3-7 [high].** Keep `nowatchdog`. It disables both software lockup detectors where
  supported. With `kernel.nmi_watchdog=0` already specified, the incremental diagnostic
  loss includes the soft-lockup detector. Read the aggregate and individual controls.
  This setting says nothing about a separate hardware watchdog.
- **Closed [high].** T3-2 left `clearcpuid=umip` out in 7.160.0. T3-5 retired
  `amd_iommu=on` in 7.164.0. The
  [7.3.8 AMD parser](https://github.com/gregkh/linux/blob/v7.3.8/drivers/iommu/amd/init.c#L3802-L3839)
  has no `on` branch. See §6 for the effect of the retained `iommu=pt`.

### T4 — Boot, recovery and firewall · PASS-WITH-FIXES

**T4-9 · FIX in this brief [high].** Replace “wait for version 22” with “identify
the installed manager and inspect its generated entries now”. The
[CachyOS mirror](https://mirror.cachyos.org/repo/x86_64/cachyos/) listed
`systemd-boot-manager-24-1-any.pkg.tar.zst` dated 2026-12-07. The
packaged [regular entry generator](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-manage#L277-L360)
matches Git blob `925844b16f03e8513d22325d660b39a44e8f772e`. The newer Git tree
skips `linux-cachyos-eac` without a version bump. The option and entry removal logic
agree. Neither source establishes which helper last generated this machine's entries.

| Installed helper | Inspect first | Cross-check |
|---|---|---|
| [21-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/c6824106f29a58a94a3862e839ddffa80b287ad3/systemd-boot-manager/sdboot-manage#L190-L212) | `LINUX_OPTIONS` | Derived root, surviving fallbacks and their images |
| [22-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/d9699555fb1c294b9e6d1b943437dbc0cc1b5576/systemd-boot-manager/sdboot-manage#L298-L347) | Populated `/etc/kernel/cmdline` | Entries should have one token set with this input |
| [23-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/b096d39725c06dc0caf1f76d2f7ba8ab3b5bb8fc/systemd-boot-manager/sdboot-manage#L298-L349) and both 24-1 revisions | Populated cmdline followed by `LINUX_OPTIONS` | Compare 17 + 15 fields, including both values of every repeated token |
| Unknown build | Inspect installed generator and entries | I3755–3767 gives 23-and-later advice as a hint only |

With a missing or empty cmdline, 24 derives root options and appends `LINUX_OPTIONS`.
This fallback path does not create another entry. The
[CachyOS boot guide](https://wiki.cachyos.org/configuration/boot_manager_configuration/)
mentions `LINUX_OPTIONS`. For version 24 prefer the implementation above and check
both inputs plus drop-ins, first under `/usr/lib` then `/etc`. See §§4a and 7a–b.

**Decision rule.** Keep the two-script 7.310.0 baseline for an exact repeated set.
No supplied evidence establishes a performance loss from those duplicates. A conflicting
value, unexpected root, stale drop-in or missing entry requires investigation before
reboot. Presence checks can pass when both a good and a stale value occur. Avoid
one-sided edits. A single-file run on either source can regenerate entries with the other
source still stale. A passing `--check` does not inspect the generated entry set.

**Compatibility calculation, conditional only.** A future profile that deliberately
drops 21 support could keep the complete 342-byte cmdline and emit `LINUX_OPTIONS=""`.
Using the §8e baseline, emptying the quoted 291-byte payload yields 211 B. Removing the
obsolete fallback assignment too yields **502 → 180 B** for `/etc/sdboot-manage.conf`
(SHA-256 `f62b00c971ed987953a8ce91170b9a9645cd836f477b5325a7c1e74791802531`).
This is a text calculation for that exact variant, outside the shipped manifest. Both
`_content__etc_sdboot-manage.conf` definitions, installer `_grep_kv` and hook guidance,
verifier `_vsb_sdboot` and `_vsb_entry_options` guidance, and both READMEs would need
coordination. It is a class 1 source change with class 3 live boot state (§8f).
`KERNEL_PARAMS:15` in both scripts, all other count assertions and all performance
values remain unchanged. On 21 or when the full cmdline is absent this variant could lose
the tuned tokens. **Do not apply it to this pair.**

**T4-1 · Legacy fallback [medium].** Retire the assumption that every deployment has a
fallback. The [21-1 helper](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/423e8a07f1138a1a00da03d842e7baf071892cae/systemd-boot-manager/sdboot-manage#L181-L213)
enumerates an ESP kernel as `/vmlinuz-linux-cachyos`. It derives an empty directory prefix
and tests `/initramfs-linux-cachyos-fallback.img` at the host root. A fallback under
`/boot` alone cannot pass that test with this ESP layout. The entry itself would resolve
the path on the ESP. Inspect any surviving entry and image. Do not create a root-level
copy to work around that historical test. A 21-style
`LINUX_FALLBACK_OPTIONS="quiet"` keeps **one** of the 15 tokens. The other 14
leave policy to the manager, kernel, firmware and userspace. With the referenced
[CachyOS config](https://github.com/CachyOS/linux-cachyos/blob/5f922635992f7f31b954f0f4b48eb0fb0a52f650/linux-cachyos/config),
expect a translated lazy DMA default, firmware-default ASPM and a possible
zswap-on window until the zram rule runs. The profile would also lose its explicit
IPv6 disable, ACPI idle cap, forced fsck policy and `nowatchdog`. Other writers
can still change these outcomes. V1395 skips filenames ending in `-fallback.conf`
for options. V1421 checks the images of Linux entries, including fallback entries.

**T4-3 · Recovery and entry ownership [high].** Require the ESP mounted at `/boot`
with no separate XBOOTLDR. `DEFAULT_ENTRY=manual` controls the manager.
[`default @saved` and `timeout 0`](https://man.archlinux.org/man/loader.conf.5.en)
control systemd-boot, subject to EFI overrides. Holding a key before it launches can
show the menu. `editor no` disables its command-line editor. On a fresh ESP,
confirm the selected entry instead of assuming a saved choice.

- `SDBOOT_REMOVE_EXISTING=yes` drives deletion of matching `*.conf` files before
  replacement. The [24 removal test](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-manage#L148-L151)
  matches paths under the entries directory even if `PRESERVE_FOREIGN` is set to yes.
  This can remove a hand-written entry for another OS or a memory test. The
  [package hook](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-kernel-update.hook)
  can trigger regeneration during a kernel install or update. Preserve needed entries
  outside that directory first. The installer's five backup targets exclude them.
- Confirm the paths, selected root and nonempty kernel and initrd files for each
  intended entry. V1421 and installer boot sanity test file properties. Neither test
  establishes that the image can mount this root. Keep a known recovery path outside
  the affected ESP. **Stop before reboot on exit 4, a DO NOT REBOOT warning or an unresolved boot-file write or readback.** A single-file failure can return 1 even when restoration fails (§8g). Inspect package operations, hook output, recovery copies and the
  actual regenerated entries in that order.
- A third-party [mkinitcpio configuration](https://man.archlinux.org/man/mkinitcpio.8.en)
  can override the managed settings. Presets explicitly passing a configuration can
  bypass the drop-in directory even when they name the standard file. For changes to
  module policy, remember that an existing image can contain an earlier copy (§8f).

**T4-10 · New root-layout check [high].** Full install and the cmdline target reject
a detected Btrfs subvolume with non-root `FSROOT`. They and the mkinitcpio target
reject detected ZFS, device-mapper and md roots. The UUID check can stop earlier.
The shipped cmdline lacks subvolume and encryption parameters, and the hooks lack
the matching storage setup. V488–503 warns during `--verify` only. These are
partial tests. A failed source lookup, unresolved device or missing `realpath` can
leave the topology unknown. A loader-only or sdboot-only operation can regenerate
entries without that check. Confirm the device chain under §7 and use the mode table
in §8g. The CPU override does not address storage compatibility.

**T4-11 · FIX in this brief [high].** Replace the blanket “`.ry.orig` is legacy”
claim with a per-path recovery map. Since 7.309.0, I1949–2010 attempts an original
and a rolling copy in `~/ry-install/backups/` for the four boot files and a rewritten
`/etc/fstab`. A previously absent boot file can get `.ry.absent` instead.
An older sibling original can seed a central original. An upgrade cannot reconstruct
the pre-install bytes if all earlier copies were lost. Check age, name, contents and
previous installer logs before relying on any copy.

- V1783–1816 reports zero copies as INFO. An empty original and a corresponding
  empty rolling copy can represent an originally empty file. Other empty copies and
  directories at expected copy paths warn. An absence marker is listed separately.
- A failed copy can warn while a write proceeds. Four boot files have conditional
  readback and restoration. The fstab path has separate validation. The remaining
  14 destinations have no routine recovery copy. See §8g.
- These five targets already existed. Both `_RY_BACKUP_TARGETS:4` assertions refer
  to the four boot files. Fstab is handled separately. The change concerns copy
  semantics and creates no new managed destination.

**T4-4 · Firewall handoff [high] for control flow, [medium] for host outcome.**
I2864–2940 takes the following steps when `ufw.service` is in `MASK`.

1. `_csm_enable_nftables_first` requires `nftables.service` in `EXPECTED_SERVICES`.
   It accepts an existing `inet filter input` base chain with `policy drop` or tries
   to enable and start nftables and probes again. An expired sudo cache can leave the
   result unknown. Check `NFT_PRE_ENABLE_SKIP`, `NFT_PRE_ENABLE_OK`,
   `NFT_PRE_ENABLE_FAIL`, `NFT_PRE_ENABLE_LAPSE` or `NFT_PRE_ENABLE_UNMANAGED`.
2. `_csm_prepare_ufw_masking` returns 2 with a prominent warning for an already masked
   ufw unit and an unconfirmed nftables policy. Otherwise a missing ufw binary permits
   the mask path. With the binary present and policy unconfirmed, return 1 withholds
   the mask. With policy confirmed and the unit active, the installer tries to disable
   ufw. Failure or lost privilege also withholds the mask. Both nonzero returns remove
   ufw from this run's mask list and mark the phase WARN.
3. Review `UFW_MASK_DEFERRED`, `UFW_RULE_FLUSH_OK`, `UFW_RULE_FLUSH_FAIL`,
   `UFW_RULE_FLUSH_LAPSE`, `UFW_RULE_FLUSH_SKIP` and `SECURITY_POSTURE` as applicable.
   The posture message precedes the actual mask. A withheld mask cannot guarantee
   preservation of prior rules. Starting nftables can already have loaded the file
   containing `flush ruleset`. A failed disable can also leave uncertain state.

**Verification boundary.** V1685 and V2456 check masks and unit state. V2271 probes the
live input policy even on the inactive oneshot path when it can. V2263 separately warns on a
missing IPv4 ping accept. V2391 provides context. A matching drop policy can coexist with
an earlier broad accept, and the rules can differ from the file. I3491–3514 can still
reach service configuration after a file deployment failure. Review the entire ruleset
and the deployment result. A real transition from active ufw, including the failure
paths, remains untested on this host. The installer changes services. The verifier
observes them.

**T4-5 · Severity [high].** Keep the six advisory sweeps at their current levels. A
second install cannot reliably resolve them. Review them even when `--check` exits 0.

| Verifier function | Full verification when found | Silent check evidence |
|---|---|---|
| `_vss_modprobe` | WARN on unmanaged `60-ry-*.conf` | `MODPROBE_STALE_DROPIN` before cached sudo is required |
| `_vssv_orphan_masks` | INFO on selected masks outside `MASK` | `MASK_ORPHAN` after sudo and systemctl gates |
| `_vsb_sdboot_dropins` | WARN on possible overriding configuration | None |
| `_vsb_mkinitcpio_dropins` | WARN on drop-ins or another preset configuration, INFO when the preset explicitly selects the main file | None |
| `_vsu_wireplumber` | WARN on other role setters or property overrides | None |
| `_vsc_strays` | INFO for identified extra files beside managed paths | None |

V2005–2024 gives precedence to previously confirmed drift over a later inconclusive probe.
These six observations do not independently set exit 10. A later promotion to drift would
need an attributable owner and a reliable way to clear the condition.

**Closed [high] for current behavior.** T4-2 retained zstd `-3`. T4-7 added the ICMPv6
base accept in 7.159.0. T4-8 narrowed the first post-hook to the exact loader path.
T4-6 remains withdrawn. The stale modprobe sweep precedes the cached-sudo gate, while
the orphan mask sweep follows it.

### T5 — Protected decisions · PASS

**Apply these boundaries to §3.** Shipped settings are [high] confidence. Dates of
earlier owner decisions and historical machine behavior are [medium]. A measured change
or an explicit new decision would be needed to reopen them.

| Area | Keep | Interpretation |
|---|---|---|
| CPU | `CPUPOWER_GOVERNOR=powersave` and `EPP_PREFERENCE=performance` | The governor moved to powersave in 7.204.0, back to performance in 7.211.0 and to powersave again in 7.217.0 on 2026-09-25. The [policy floor](https://github.com/gregkh/linux/blob/v7.3.8/drivers/cpufreq/amd-pstate.c#L674-L715) and [firmware preference](https://docs.kernel.org/admin-guide/pm/amd-pstate.html) are different controls. Neither guarantees maximum frequency. |
| EPP | Five named choices only | Udev writes the preference on CPU add and change. `dynamic` delegates to another policy and `custom` denotes the numeric interface. Neither belongs in the allowed set. |
| GPU | `GPU_DPM_LEVEL=high` | The [driver](https://docs.kernel.org/gpu/amdgpu/thermal.html) requests the highest power state. The profiling modes also disable gating. V2099 reads the selected level, with no claim about sustained clocks under the reported ceiling. DRM uses an add event. |
| Platform | `BLACKLIST_AMDXDNA=false` with `iommu=pt`, ACPI idle cap, 32 GiB carveout, no new THP or sched_ext policy | An unblocked NPU can still fail to operate. Keep the historical owner choices distinct from measured benefits. |
| Resolver | No upstream server, DoT or DNSSEC pin in the profile | Keep the reported router design. Requiring DoT to a plaintext-only LAN resolver could interrupt name resolution. See §6. |
| Audio | BlueZ auto-enable and three reconnect attempts, A2DP and BAP sink/source roles, no HFP/HSP | LE Audio stays off by the 2026-10-27 decision. The managed file omits `Experimental` and `KernelExperimental`. Confirm daemon arguments and the selected transport under §7g. A four-role list is insufficient evidence of the active transport. |
| Packages | Keep the gaming meta package, `lib32-mesa`, `MODULES=(amdgpu)`, Wi-Fi backend and `WINEDEBUG=-all` | Continue with no kernel or Mesa floor. Checking modules against installed kernels serves a separate purpose. |
| Persistence | No new package-state ledger or report mode | Removing a name from `PKGS_ADD` leaves an installed package in place. The two boosters introduced in 7.198.0 and dropped in 7.200.0 were removed manually on 2026-09-19. `--report` was removed in 7.264.0. |

**Retirement checks.** Check absence in the effective arrays and managed files.
References in help, comments, validators and history can be legitimate.

- Kernel settings remain free of `tsc=reliable`, `8250.nr_uarts=0`, both UMIP
  clearing forms (`clearcpuid=umip` and `clearcpuid=514`), `amd_iommu=on`, `amd_iommu=off`,
  `ttm.pages_limit` and `pcie_aspm=off`. The MT7925 endpoint control returned in
  7.129.0, forced fsck in 7.195.0 and `nowatchdog` in 7.204.0.
- No global `AMD_VULKAN_ICD`, `DXVK_LOG_PATH`, `VKD3D_CONFIG`,
  `PROTON_ENABLE_WAYLAND`, `PROTON_FSR4_RDNA3_UPGRADE`, `FSR4_UPGRADE`,
  `PROTON_FSR4_UPGRADE`, `FSR4_WATERMARK` or `PROTON_FSR4_INDICATOR`.
- No declared additions of `ddcutil`, `git-delta`, `archlinux-contrib`,
  `dmemcg-booster` or `plasma-foreground-booster`. No ModemManager mask, netdev
  budget pins, swappiness pin, dedicated soft-mixer drop-in, `RY_REMOTE_PLAY_PORTS`,
  preemption advisory, explicit `-T0` option or legacy floor and NTP bypasses
  (`RY_INSTALL_SKIP_KERNEL_FLOOR_CHECK` and `RY_NO_NTP_REMEDIATION`).
- The old `60-ry-blacklist-amdxdna.conf` and `60-ry-mt7925e.conf` remain candidates
  for the stale-file sweep. Preserve the IPv4 ping and ICMPv6 accepts, all five sleep
  target masks and the single-header sysctl layout. Interpret UMA memory by pool.
  A small HUD VRAM figure alone does not establish memory exhaustion.

<a id="gaming"></a>

## 3. Gaming and performance

**First verify that a title can record usable frametimes.** The shipped HUD has no explicit
logging settings. MangoHud 0.8.4 supplies defaults, so the first test costs no profile change
(G-9). **Then check the game's shader-cache environment.** A Proton launch can already select
a cache that ignores the configured 16G limit (G-12).

This review covers all 26 candidates. It found no new frame traces. All effect sizes remain
`not_determinable`, including for settings already adopted or retired on source evidence.
The order of work in §3e reflects test cost and symptoms. The evidence cannot support a ranking
by expected FPS gain.

### 3a. Test conditions and ownership

**Assumptions [medium].** Use the owner's GTR9 Pro profile, 85 W firmware setting, 32 GiB UMA
reservation and BenQ PD3420Q running at 3440×1440, fixed 60 Hz with no adaptive sync.
These are historical inputs. Confirm the actual mode, route and power telemetry before a run.
At 60.000 Hz each refresh takes 16.667 ms. Recalculate from the active mode at a fractional
rate. Finishing a frame slightly sooner can make a refresh deadline or reduce queuing.
A rate above 60 cannot produce more than 60 complete, tear-free refreshes per second here.

**Profile [high].** Compare the [installer values](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L612-L649)
and [verifier expectations](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L427-L466).
The following boundaries matter when interpreting a successful check.

| Area | 7.310.0 configuration | What still needs observation |
|---|---|---|
| CPU | `amd_pstate=active`, `CPUPOWER_GOVERNOR=powersave`, `EPP_PREFERENCE=performance`. Governor decision at 7.217.0. | `_vrk_cpu_state` reads policy state. EPP biases selection. It cannot guarantee sustained clocks. G-23 covers a separate priority feature. |
| GPU | `GPU_DPM_LEVEL=high`. Both scripts expect RADV packages for native and 32-bit clients. | `_vrk_gpu_state` reads DPM. The client must identify its GPU and Vulkan driver. Verify clocks and thermal behavior separately. |
| Idle and I/O | The profile sets CPU idle, PCIe policy, MT7925, NVMe latency and USB/Bluetooth parameters. The udev rule requests scheduler `none` for NVMe. | A module readback shows a parameter value. Confirm actual idle driver, link state and active scheduler where relevant. |
| Reclaim | `vm.max_map_count=2147483642`, `vm.compaction_proactiveness=0` and two watermark settings. | G-3 and G-11 require activity during the workload. The mapping limit alone gives no frame result. |
| Authority | `power-profiles-daemon.service` and `ananicy-cpp.service` in `MASK`. | Check other policy writers and the actual launch wrapper. |
| Session | Twelve `ENV_VARS` entries include the RADV flags, both cache settings, HUD switches and reduced Wine, DXVK and VKD3D logging. | `_vre_envvars` reads the systemd user manager. Steam can have older values. Launchers can replace them. |
| Wine synchronization | `_vre_ntsync` checks module or device state. | A usable `/dev/ntsync` does not establish a game's selected sync path. Check the actual Proton build and launch options, including `PROTON_NO_NTSYNC`. |

### 3b. Gaming uplift matrix

T0 means observation. T1 covers a reversible title or user override. T2 covers managed system
configuration. T3 requires a kernel command-line change. T5 records a protected decision.
Hardware and upstream items stay outside the installer. The tier describes the possible
intervention. No row authorizes a change to either script.

| ID | Lever | Gate state | Measured effect | Tier | Next step |
|---|---|---|---|---|---|
| G-1 | 85 W power budget | Open | `not_determinable` | T0 / BIOS | Trend power, clocks and temperatures during the same ten-minute scene. |
| G-2 | UMA reservation and GTT | Decided | `not_determinable` | T5 | Read both pools under load. Retain the 32 GiB reservation and no TTM override. |
| G-3 | zram and swappiness | Narrowed | `not_determinable` | T0 → T2 | Check swap deltas, memory pressure and coincident stalls. |
| G-4 | `mitigations=off` | Blocked pending risk acceptance | `not_determinable` | T3 | Keep protections. Review exposure in §6 before any reconsideration. |
| G-5 | `pp_power_profile_mode` | Blocked by DPM decision | `not_determinable` | T5 | Retain `high`. |
| G-6 | `RADV_PERFTEST=nggc,nircache` | Adopted, unmeasured | `not_determinable` | T1 | Compare each flag separately against the shipped pair. |
| G-7 | Vulkan presentation | Open | `not_determinable` | T1 | Record the actual mode, then compare FIFO with the existing mode. |
| G-8 | Wired versus wireless | Open | `not_determinable` | T0 / host | Verify route and compare latency distribution and loss. |
| G-9 | Frametime logging | Narrowed to live capture | `not_determinable` | T0 / T1 | Test the default hotkey and inspect the raw CSV. |
| G-10 | `MANGOHUD_DLSYM=1` | Adopted, retired as a lever | `not_determinable` | T1 | Verify OpenGL injection independently of the inert variable. |
| G-11 | Transparent huge pages | Decided | `not_determinable` | T5 | Read the current policy. Keep the owner's withdrawal of `madvise`. |
| G-12 | Mesa shader-cache backend | Conditional interaction | `not_determinable` | T0 / T1 | Inspect the launch environment before relying on a size limit. |
| G-13 | PipeWire quantum | Symptom-gated | `not_determinable` | T1 → T2 | Correlate audible trouble with driver quantum and new errors. |
| G-14 | Proton-CachyOS version | Open, A2 | `not_determinable` | T0 / host | Record the installed package and Steam's per-title selection. |
| G-15 | Gamescope and scaling | Open | `not_determinable` | T1 | Measure wrapper overhead at native resolution before upscaling. |
| G-16 | Core locality | Open | `not_determinable` | T1 | Identify real L3 groups and SMT siblings before an affinity test. |
| G-17 | `amdgpu.ppfeaturemask` | UNCERTAIN | `not_determinable` | T5 | No mask proposed. |
| G-18 | One 60 Hz limiter | Open | `not_determinable` | T1 | Test one limiter with V-Sync held constant. |
| G-19 | Per-application Mesa options | Standing scope rule | `not_determinable` | T1 | Check whether the driver exposes a matching drirc option. |
| G-20 | `amdgpu.sg_display=0` | Symptom-gated | `not_determinable` | T3 | Require repeatable flicker or corruption under pressure. |
| G-21 | `amd_pstate.epp_boost` | Monitor only | `not_determinable` | Upstream | Recheck the matching driver source before treating it as available. |
| G-22 | RADV RT Wave32 | Retired, default | `not_determinable` | Upstream | No override. |
| G-23 | CPPC floor priority | UNCERTAIN | `not_determinable` | T0 / T2 | Read both per-policy floor attributes first. |
| G-24 | Second graphics pipe | Kernel support conditional | `not_determinable` | T0 / kernel | Check the actual rings, then measure compositor pacing separately. |
| G-25 | Device-memory boosters | Reverted | `not_determinable` | T5 / T2 | Reopen only if AMDGPU registers GTT for device-memory control. |
| G-26 | Forced variable-rate shading | Quality-gated | `not_determinable` | T1 | Compare frame tails and matching captures of motion, text and UI. |

#### Power, memory and protection

**G-1 [medium].** The prior BIOS record lists SPL, Fast PPT and Slow PPT at 85,000 mW. The [installer’s BIOS notes](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/README.md#L279) also specify STAPM Boost Override 1, STAPM Boost 0 and a 90 °C limit. Treat those settings as assumptions. The
roughly 21.5 W idle reading describes another workload. The [processor specification](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html)
lists 55 W default TDP and 45–120 W configurable TDP. Neither figure measures this machine's
power limit. Keep fan mode, placement and warm-up constant. If `PkgWatt` is available, identify
its domain before comparing it with firmware limits. The [AMDGPU hwmon documentation](https://docs.kernel.org/gpu/amdgpu/thermal.html)
includes the CPU in APU SoC power. Adding a CPU reading can double-count it. A plateau near 85 W
supports the power-limit hypothesis. Confirm changes in clocks, utilization, temperature and
missed frames. Lower rendering cost can still help under a power cap.

**G-2 [high for code, medium for host history].** The owner chose 32 GiB UMA on 2026-09-06.
`ttm.pages_limit=20971520` shipped at 7.199.0 and left at 7.217.0. At 4 KiB per page that value
represents 80 GiB. [TTM](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/ttm/ttm_tt.c#L386-L393)
uses a page threshold in its swap-out path. A page limit is no guarantee of a contiguous,
resident game allocation. The [AMDGPU driver](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L296-L303)
marks `amdgpu.gttsize` deprecated. Keep both parameters absent. The 2026-08-14 observation of
47 GiB GTT is historical. Read [VRAM and GTT totals and usage in bytes](https://docs.kernel.org/gpu/amdgpu/driver-misc.html)
on the same GPU during play. [MangoHud reads distinct counters](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/amdgpu.cpp#L525-L528).
The shipped `vram` field alone cannot characterize the unified pool. Avoid forcing
`nogttspill`, which removes an allocation fallback.

**G-3 [high for defaults].** The [CachyOS sysctl file](https://github.com/CachyOS/CachyOS-Settings/blob/984681c7d143641944ab7caf50817017bcd2af8d/usr/lib/sysctl.d/70-cachyos-settings.conf)
sets `vm.page-cluster=0` and `vm.swappiness=100`. Its [zram rule](https://github.com/CachyOS/CachyOS-Settings/blob/984681c7d143641944ab7caf50817017bcd2af8d/usr/lib/udev/rules.d/30-zram.rules)
requests 150 on a matching change event for initialized zram0. Another writer can change it.
The pair owns `vm.watermark_boost_factor=0` and `vm.watermark_scale_factor=125`.
The [ArchWiki recipe](https://wiki.archlinux.org/title/Zram) suggests 180. That recommendation is separate from the vendor event and the live state.
[Linux VM guidance](https://docs.kernel.org/admin-guide/sysctl/vm.html) bases swappiness on
relative I/O cost. Compare start and end `pswpin` and `pswpout` counters and memory pressure
during the test. A nonzero lifetime count cannot implicate that scene. Without concurrent
pressure and stutter, leave the vendor value alone.

**G-4 [high for risk].** The [kernel parameter reference](https://docs.kernel.org/admin-guide/kernel-parameters.html)
describes `mitigations=off` as disabling optional CPU mitigations on supported builds.
The existing split-lock setting covers a different mechanism. Its presence grants no approval
for this change. No GTR9 data establishes an uplift or rank. Record the running vulnerability
status in §7. There is no mitigation-off experiment in the shortlist.

**G-5 [high].** [AMDGPU power control](https://docs.kernel.org/gpu/amdgpu/thermal.html)
requires `manual` before adjusting `pp_power_profile_mode`. A `3D_FULL_SCREEN` choice would
replace the existing policy, if available. Profiling modes such as `profile_peak` disable clock
and power gating. Keep both outside this profile.

#### Graphics, logging and the network path

**G-6 [high for parsing].** The historical adoptions were `nggc` at 7.212.1 and `nircache` at
7.217.0. [Mesa](https://docs.mesa3d.org/envvars.html) associates them with NGG culling on
GFX11+ and per-stage graphics NIR caching. Both occur in the RADV parser in the
[26.3.1](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.1/src/amd/vulkan/radv_instance.c#L132-L138)
and [26.3.2](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.2/src/amd/vulkan/radv_instance.c#L132-L138)
source mirror. Both files have the same Git blob. Distro patches and the actual selected ICD
remain host checks. A launch option replaces the entire `RADV_PERFTEST` string.
Use the shipped pair as A. To isolate culling, retain only `nircache` in B. In a **separate**
comparison isolate the cache by retaining only `nggc` in B. Keep cache warmth matched and
confirm the title uses RADV. Leave `sam`, `nosam`, `dmashaders` and `nogttspill` out.

**G-7 and G-18 [high for behavior].** [Vulkan presentation rules](https://docs.vulkan.org/refpages/latest/refpages/source/VkPresentModeKHR.html)
distinguish waiting for vertical blank with a queue (FIFO), replacing a pending image
(mailbox), and presenting without waiting (immediate, which can tear). Their timing differences
can matter below the refresh rate too. [Mesa's WSI override](https://docs.mesa3d.org/envvars.html)
accepts `fifo`, `relaxed`, `mailbox` and `immediate`. Start with the game's own synchronization
control. Measure a limiter separately with FIFO held constant. A cap does not synchronize
scanout or guarantee steady clocks. If comparing limiters, choose one of the game,
[DXVK](https://github.com/doitsujin/dxvk/blob/167f9de161a4f1b71a5e53f6202ac3d241952ae1/dxvk.conf#L94-L96)
(`dxgi.maxFrameRate` or `d3d9.maxFrameRate` as appropriate), MangoHud `fps_limit` or Gamescope
`-r`. Record tearing, controller response and missed deadlines separately from rendering time.

Check inherited frame caps before labeling a run uncapped. The [SLR launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261015-slr/proton#L2584-L2587) calls a [frame-rate helper](https://github.com/loathingKernel/umu-protonfixes/blob/8698fcf34c233773a26aba4412295c530f881fb6/utilities.py#L69-L80). It takes the first defined value in the order `DXVK_FRAME_RATE`, `VKD3D_FRAME_RATE`, `PROTON_FRAME_RATE` and adds both DXVK settings to `DXVK_CONFIG`. Inspect the effective configuration privately. The presence of a variable does not establish the limiter a game used.

**G-8 [medium].** The T0-8 record showed `wlan0` carrying the default route and both 10 GbE
links down. Verify the route to the actual destination. Compare Wi-Fi and Ethernet at the same
endpoint and load, measuring median and p95 round-trip time, jitter and loss. Link speed alone
cannot predict game latency. The reported 04:05 router/modem reboot affects a shared upstream
path. Exclude that window. [NetworkManager's retry default](https://www.networkmanager.dev/docs/api/latest/NetworkManager.conf.html)
applies only to eligible auto-connect profiles that inherit it. A local frame trace cannot
measure packet loss. Keep BBR and `fq` fixed across the comparison.

**G-9 [high for upstream behavior, unverified on host].** The
[installer generator](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L999-L1025)
and [verifier generator](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L763-L789)
emit 21 active directives. [`_verify_static_user`](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L1591-L1604)
checks each literal. Those checks do not run a game or capture frames.

The [0.8.4 README](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/README.md#L523-L529)
calls a configured output folder required. The code resolves that conflict for this tag.

- The [logger constructor](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L246-L271)
  falls back to the process's `HOME` when the configured folder is empty.
- The [Linux defaults](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay_params.cpp#L914-L984)
  select `log_interval=0` and **Left Shift + F2**. The [hotkey handler](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/keybinds.cpp#L34-L43)
  toggles capture. **Right Shift + F12** toggles display.
- The [per-frame path](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay.cpp#L258-L305)
  attempts a sample with zero interval. [Recording](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L316-L330)
  requires active logging and valid data. Missing samples are possible.

Test a short capture before timing anything. Confirm the overlay belongs to the intended
process. Toggle logging on and off, then verify a new nonempty, timestamped CSV in the game's
writable home or configured directory. Look for [frame records](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L190-L234)
with `frametime` in milliseconds and `elapsed` in nanoseconds on this tag. Exclude
`_summary.csv`. A container, hotkey interception or per-title config may change the outcome.
If needed, test a game-specific configuration outside the managed file. A permanent HUD edit
would involve both generators and the verifier literal list. No such edit is needed to try
this test. Keep `cpu_temp` off per owner choice. [Issue 1794](https://github.com/flightlessmango/MangoHud/issues/1794)
was open when checked. It does not establish the accuracy of this host's power data.

**G-10 [high].** `MANGOHUD_DLSYM=1` entered at 7.212.1. The direct lookup remains commented
in [0.8.4](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/gl/shim.c#L263-L269)
and [upstream commit 9977416](https://github.com/flightlessmango/MangoHud/blob/9977416f8c48e57a46a9e2891df6bee5a9149797/src/gl/shim.c#L294-L299).
The [wrapper](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/bin/mangohud.in#L25-L28)
also treats `--dlsym` as a no-op. The similarly named fix switches have separate readers.
Retire this variable as an optimization on the evidence of implementation. A source inspection
cannot produce a measured zero. Leave the owner's environment intact.

#### Memory, audio and per-title experiments

**G-11 [medium for the host].** The owner withdrew `transparent_hugepage=madvise` on
2026-09-25. Neither script selects a THP mode. Read the [top-level and per-size policies](https://docs.kernel.org/admin-guide/mm/transhuge.html) starting at
`/sys/kernel/mm/transparent_hugepage/enabled` before recording the historical `always` as live.
[Linux VM controls](https://docs.kernel.org/admin-guide/sysctl/vm.html) distinguish proactive
compaction from compaction attempted on demand. Zero proactive effort does not disable THP.

**G-12 [high for the tagged launch path].** The [installer README](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/README.md#L209-L215)
flags an interaction the prior audit treated as hypothetical.

1. Both scripts set `PROTON_LOCAL_SHADER_CACHE=1` and `MESA_SHADER_CACHE_MAX_SIZE=16G`.
2. [Proton-CachyOS 11.0-20261015 SLR](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261015-slr/proton#L2584-L2591)
   maps the switch to `localshadercache` and calls its pinned
   [protonfixes helper](https://github.com/loathingKernel/umu-protonfixes/blob/8698fcf34c233773a26aba4412295c530f881fb6/utilities.py#L84-L127).
   The helper returns early without the flag or a nonempty `STEAM_COMPAT_SHADER_PATH`.
3. Otherwise `setdefault` supplies `MESA_DISK_CACHE_SINGLE_FILE=1` when absent. An inherited
   16G string survives its 10G default. An explicit `MESA_DISK_CACHE_SINGLE_FILE=0` also survives.
4. [Mesa's Fossilize single-file backend](https://docs.mesa3d.org/envvars.html) ignores that
   size limit. A successful systemd environment check can therefore coexist with an
   unenforced size limit for the title. Measure actual cache growth before proposing a remedy.

[Mesa 26.3.2 selects](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.2/src/util/disk_cache.c#L228-L242) single-file before database, then multi-file. An inherited `MESA_DISK_CACHE_DATABASE=1` alone cannot prevent the helper’s single-file switch from taking priority. A [read-only Fossilize cache](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.2/src/util/disk_cache.c#L296-L312) can coexist with another writable backend. The presence of a `.foz` file does not identify the active writer.

For your own running game, enter the rendering process PID. This fish check prints only
selected, simple values from its [initial environment](https://man7.org/linux/man-pages/man5/proc_pid_environ.5.html).
It omits paths and unrelated variables. No output is inconclusive. An environment snapshot
alone cannot prove which cache files the driver opened.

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

**G-13 [high for scope].** `rtkit`, `realtime-privileges` and `pipewire-jack` appear in
`PKGS_ADD`. Their presence alone cannot prove scheduling priority. The WirePlumber file
configures Bluetooth roles. Neither script pins the PipeWire quantum. In [`pw-top`](https://docs.pipewire.org/page_man_pw-top_1.html)
compare driver `QUANT / RATE` in seconds and changes in `ERR` during audio problems. A shorter
period can increase underruns. It measures only one part of end-to-end latency. Keep any
experiment local. Adding a separate managed drop-in would increase the file count from 18 to
19 and require the §8 reconciliation and validation work.

**G-14 [high for the reference build].** The [upstream SLR release](https://github.com/CachyOS/proton-cachyos/releases/tag/cachyos-11.0-20261015-slr)
remained 11.0-20261015. The [CachyOS x86_64 listing](https://mirror.cachyos.org/repo/x86_64/cachyos/)
showed `proton-cachyos-slr` and `proton-cachyos-native` at `1:11.0.20261015-1`. The
[gaming meta-package recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/cachyos-gaming-meta/PKGBUILD)
selects SLR. Steam can choose a custom tool for a title regardless of the installed package.
Record both before deciding whether an update is relevant.

**G-15 [high for package source].** The [gaming applications recipe](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/cachyos-gaming-applications/PKGBUILD)
pulls in Gamescope, MangoHud, its 32-bit build and Steam. [CachyOS x86_64](https://mirror.cachyos.org/repo/x86_64/cachyos/)
listed Gamescope 3.17.0-1. Both [CachyOS znver4](https://mirror.cachyos.org/repo/x86_64_v4/cachyos-znver4/) and [Arch Extra](https://archlinux.org/packages/extra/x86_64/gamescope/)
listed 3.17.1-1. Use the installed binary's help. [Gamescope](https://github.com/ValveSoftware/gamescope)
supports nested composition, limiting, FSR 1.0 and NIS. Compare native rendering first with
and without the wrapper. In a second test hold the wrapper and output resolution fixed, then
reduce internal resolution with the same aspect ratio. Inspect UI and motion for quality loss.
A CPU-bound title may gain nothing.

**G-16 [medium].** Use [actual L3 sharing groups](https://man7.org/linux/man-pages/man1/lscpu.1.html) as a locality check on this 16-core,
32-thread system. Do not infer chiplet boundaries from consecutive CPU IDs. Keep SMT siblings
together. Compare unrestricted scheduling with one verified group using
[`taskset`](https://man7.org/linux/man-pages/man1/taskset.1.html) for the individual launch
only. Record the resulting allowed CPUs. Reducing scheduling freedom can worsen long frames.

**G-17 and G-20 [high for interfaces].** The [power mask](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L494-L500)
overrides driver power features. A safe mask and OverDrive support on this system remain
**UNCERTAIN**. The [scatter/gather display parameter](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L968-L976)
defaults to automatic selection. Investigate reproducible display corruption under memory
pressure first. Neither setting belongs in a routine performance test.

**G-19 [high].** [Mesa reads the user's `.drirc`](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.2/src/util/xmlconfig.c#L1518-L1524).
Use only a documented, supported option for the matched application. A Mesa environment switch
does not automatically have an XML equivalent. Otherwise keep the override in that game's
launch configuration. The existing global `GSK_RENDERER` and `RADV_PERFTEST` decisions stand.

#### Driver and kernel gates

**G-21 and G-23 [high for the two source tags].** The exact string `epp_boost` occurs zero
times in `drivers/cpufreq/amd-pstate.c` in both [Linux 7.3.8](https://github.com/gregkh/linux/blob/v7.3.8/drivers/cpufreq/amd-pstate.c)
and [7.4-rc6](https://github.com/torvalds/linux/blob/v7.4-rc6/drivers/cpufreq/amd-pstate.c).
This bounds the search to those files. Keep the proposed control out of the profile and do
not build a custom kernel to test it.

The [driver's policy minimum](https://github.com/gregkh/linux/blob/v7.3.8/drivers/cpufreq/amd-pstate.c#L682-L711)
under `powersave` derives from `policy->min`. The separate
[CPPC Performance Priority attributes](https://docs.kernel.org/admin-guide/pm/amd-pstate.html)
communicate a preferred point for throttling under power or thermal constraints. Firmware can
throttle further. [Visibility](https://github.com/gregkh/linux/blob/v7.3.8/drivers/cpufreq/amd-pstate.c#L1575-L1591)
depends on `X86_FEATURE_CPPC_PERF_PRIO`. Check `amd_pstate_floor_freq` **and**
`amd_pstate_floor_count` across policies. A nonzero count bounds the number of distinct
floor values. If absent, close the experiment for that boot. The processor feature remains
**UNCERTAIN** without host evidence. A visible file alone cannot justify raising the floor.

**G-22 [high].** The [Mesa 26.0 notes](https://docs.mesa3d.org/relnotes/26.0.0.html)
record RT Wave32 on GFX11+. The [26.3.2 implementation](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.2/src/amd/vulkan/radv_physical_device.c#L2840-L2861)
also selects 32 on this family absent a Wave64 override. This concerns ray-tracing shaders
only. It says nothing about a title's use of ray tracing.

**G-24 [high for code, unverified on host].** For GC 11.5.1, the two source versions differ.

| Source | When the driver selects one graphics pipe | What to check |
|---|---|---|
| [Linux 7.3.8](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1622-L1635) | `rs64_enable` is true. | Review the firmware message and exposed rings. |
| [Linux 7.4-rc6](https://github.com/torvalds/linux/blob/v7.4-rc6/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1677-L1694) | Either `rs64_enable` or `gmc.tmz_enabled` is true. | Check Trusted Memory Zone too. [This IP defaults to experimental TMZ disabled](https://github.com/torvalds/linux/blob/v7.4-rc6/drivers/gpu/drm/amd/amdgpu/amdgpu_gmc.c#L1077-L1096). |

The [7.3.8 priority test](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_gfx.c#L149-L191)
also requires asynchronous graphics rings, multiple pipes and multiple active rings.
Pipe 1, queue 0 is the high-priority candidate. Match the correct device to the
[debugfs ring name](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_ring.c#L764-L780)
`amdgpu_ring_gfx_0.1.0` in §7. A matching file demonstrates exposure only. Neither a version
number nor a missing log message proves that a compositor requested or used the queue. No
profile switch is proposed.

In [Gamescope 3.17.1](https://github.com/ValveSoftware/gamescope/blob/3.17.1/src/rendervulkan.cpp#L543-L567) a real-time priority request depends on `HasCapSysNice()`. A permission error can cause a [retry at regular priority](https://github.com/ValveSoftware/gamescope/blob/3.17.1/src/rendervulkan.cpp#L688-L702) for the general queue and then all queues. Review existing startup diagnostics and compare compositor pacing at matched GPU saturation. Keep process privileges unchanged. A successful request alone cannot identify the physical ring.

**G-25 [high for code].** The two boosters entered at 7.198.0 and left at 7.200.0, with manual
removal reported 2026-09-19. Compare the [VRAM manager](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_vram_mgr.c#L968-L976)
and [GTT manager](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_gtt_mgr.c).
The former registers a device-memory region. The latter has no `dmem` or `cgroup` references.
Both files match their respective 7.4-rc6 blobs. [Cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
documents `dmem.capacity` for visible regions. [systemd PR 37079](https://github.com/systemd/systemd/pull/37079)
was an open draft. Its status cannot create a missing kernel region. Keep the reversal.
If a GTT region appears, verify delegation and foreground selection before testing a game
alongside a competing memory-heavy workload. No evidence here establishes how much game
memory occupies either pool.

**G-26 [high for hardware scope].** [Mesa's test override](https://docs.mesa3d.org/envvars.html)
allows `RADV_FORCE_VRS` rates `2x2`, `1x2`, `2x1` and `1x1` on GFX10.3 and newer.
[Pipeline checks](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.2/src/amd/vulkan/radv_pipeline_graphics.c#L1765-L1774)
can prevent forcing the rate. Explicit VRS and flat shading limit applicability.
The [driver restricts `RADV_FORCE_VRS_CONFIG_FILE`](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.2/src/amd/vulkan/radv_device.c#L1521-L1543)
to GFX10.3 devices without dedicated VRAM. That excludes gfx1151. If testing the direct
override per title, compare fixed-camera details and motion at identical settings. Reject
visible degradation or inconclusive timing. Never add either variable to `ENV_VARS`.

### 3c. Session and per-game launch checks

Use the game's own launch-options field for title-specific tests. Record the original value
and restore it after each comparison. A fresh graphical login and Steam restart help separate
the managed session from a stale process environment.

- **Wayland and input.** The [tagged SLR launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261015-slr/proton#L2038-L2045)
  maps `PROTON_ENABLE_WAYLAND` and `PROTON_USE_WAYLAND` to `wayland`. With `WAYLAND_DISPLAY`,
  [the input branch](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261015-slr/proton#L2301-L2337)
  defaults `PROTON_NO_STEAMINPUT` to 1 and deletes `SDL_GAMECONTROLLER_IGNORE_DEVICES`
  when that switch is nonzero. An explicit 0 avoids that deletion there. The `sdlinput` branch
  deletes the list independently. Check controller detection and Keychron joystick exposure.
  No universal Steam startup flag or global Wayland override follows from this code.
- **Proton diagnostics.** `PROTON_LOG=1` alone can leave the profile's four logging suppressions in place. The [SLR code](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261015-slr/proton#L1981-L1996) supplies defaults for unset values. For a separate diagnostic run consult the [installer’s title-specific settings](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/README.md#L201-L205) for `WINEDEBUG`, `DXVK_LOG_LEVEL`, `VKD3D_DEBUG` and `VKD3D_SHADER_DEBUG`. Restore the original launch settings before collecting benchmark data.
- **OpenGL and Gamescope.** [MangoHud's launch guidance](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/README.md#L270-L296)
  uses `mangohud %command%` for OpenGL in Steam. The plain `MANGOHUD=1` switch enables the
  Vulkan layer. For Gamescope the supported route uses MangoApp and `--mangoapp`. Verify
  local availability and identify the stream being captured. A compositor trace and an
  application trace answer different questions.
- **CachyOS wrapper.** [`game-performance`](https://github.com/CachyOS/CachyOS-Settings/blob/984681c7d143641944ab7caf50817017bcd2af8d/usr/bin/game-performance)
  prefers `powerprofilesctl` and then `tlpctl`. With neither executable it exits 1 before
  starting the game. With no listed performance profile it executes the game directly.
  A masked service alone cannot predict which branch executes.
- **FSR 4.** The audit history records five previous names, `PROTON_FSR4_RDNA3_UPGRADE`,
  `FSR4_UPGRADE`, `PROTON_FSR4_UPGRADE`, `FSR4_WATERMARK` and `PROTON_FSR4_INDICATOR`.
  The prior audit places their respective last appearances or removals at 7.105.9, 7.123.0,
  7.154.0, 7.181.0 and 7.195.0. These dates are historical. None appears in this pair's
  `ENV_VARS`. The [SLR launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261015-slr/proton#L2588-L2595)
  adds `fsr4` before checking the override. Its
  [helper](https://github.com/loathingKernel/umu-protonfixes/blob/8698fcf34c233773a26aba4412295c530f881fb6/upscalers.py#L55-L67)
  searches a manifest by substring and can fall back to its last eligible entry. Treat the
  [installer README's version example](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/README.md#L252-L255)
  as a request. Verify the loaded version and in-game behavior independently.
  [The indicator](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261015-slr/proton#L2426-L2429)
  requests watermarks. It cannot quantify an improvement on RDNA 3.5. Test upscaling with
  frame generation fixed and disclose whether measured frames include generated images.

**Optional checks during an active game and audio session.** Confirm the program names and
inspect the cache-sharing IDs before selecting any CPUs. The file search covers the ordinary
home directory only. Frequent logging can add overhead. Use the same approach in both runs.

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

**Suggested protocol [medium].** Use the same capture path on both sides. Refuse a numerical
verdict if either side lacks a valid trace.

1. Record game build, scene, graphics settings, output and render resolution, refresh, cap,
   presentation mode, kernel, firmware, Mesa and Proton. Keep the 85 W setting, fan mode and
   background workload fixed. Capture a ten-minute power trace for G-1 when available.
2. Warm the title consistently. Analyze cold shader compilation separately from repeat runs.
   Keep the benchmark route, camera and duration fixed. Change a single variable. Alternate
   the order of A and B, using at least three paired runs as an initial screen.
3. Inspect the raw timeline for gaps, invalid frames, loading screens and mismatched durations.
   Define exclusions before testing. Keep raw files. Count valid frames and use the same
   aggregation method on both sides.
4. For each run report median, p99 and p99.9 frametime in milliseconds and the fraction over
   the refresh interval. Use the ordinary median and the ascending nearest rank `ceil(p × N)` for p99 and p99.9, with p equal to 0.99 and 0.999. Flag large spikes separately. App-frame overruns are a proxy for
   pacing. Only a display-side trace establishes actual missed refreshes.
5. Define the 1% low here as 1,000 divided by the arithmetic mean in milliseconds of the
   slowest `ceil(0.01 × N)` valid frames. Use `ceil(0.001 × N)` for the 0.1% low. Keep these
   separate from reciprocal percentile values. Report the tail sample count. At 60 frames/s
   a ten-minute capture gives roughly 36,000 frames and only 36 frames in the slowest 0.1%.
6. Compare paired differences and show their spread. Decide the smallest meaningful gain in
   advance. Repeat if direction varies or the effect is comparable to run-to-run noise.
   Mark such a result inconclusive. A repeatable measured null retires the tested combination.
   Preserve its title, versions and conditions so it cannot be mistaken for a universal result.

**Use the raw CSV [high].** MangoHud 0.8.4's [summary writer](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp#L106-L117) uses [a selected rank](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/fps_metrics.h#L53-L86) for its percentage lows. These differ from the slow-tail means above. The optional offline calculator in the evidence directory implements this audit's definitions. Substitute the actual refresh rate and a reviewed raw capture. A successful calculation cannot establish that sampling was complete.

```fish
python3 frametimes/frametimes.py --hz 60 /path/to/raw.csv
```

Record each comparison in this form. Keep units with every value.

| Candidate and run | A / B change | Valid frames and duration | Median / p99 / p99.9 ms | 1% / 0.1% lows | Over budget | Power and quality | Verdict |
|---|---|---|---|---|---|---|---|
| No capture supplied | — | — | — | — | — | — | `not_determinable` |

### 3e. Shortlist by effort and symptom

1. Check G-14, G-9 and G-12 before a benchmark. Confirm the right build, capture and cache.
2. Establish G-1 and the active refresh mode. If pacing is already stable, define a specific
   remaining problem such as latency, power or isolated stutters before testing a change.
3. For uneven presentation, separate G-7 from G-18. For a GPU-bound title missing deadlines,
   test G-15 and then G-6. G-26 requires a separate visual comparison.
4. For online stalls, run G-8 separately from local rendering tests. For audio glitches use
   G-13. For pressure-related stalls start with G-2 and G-3 observations.
5. For suspected CPU locality issues, verify topology for G-16. Record G-23 and G-24 as
   capabilities only. No host read in this list authorizes a protected setting change.

### 3f. Protected decisions

- Keep the 7.217.0 governor choice, EPP `performance` and DPM `high`. Do not add `dynamic`
  or `custom` to `_RY_EPP_LEVELS`. Do not restore `profile_peak` or a manual profile.
- Keep the 32 GiB reservation, absence of TTM overrides, THP decision and withdrawn boosters.
- Respect the 2026-08-15 rejection of `scx-tools`, `scx-scheds` and `scx_loader.service`.
  Leave `preempt=` and both removed `net.core.netdev_budget` controls outside the profile.
- Leave `vm.page-cluster` with the vendor. Avoid per-key annotation churn. Retain the HUD
  `vram` field and interpret it alongside GTT.
- Preserve the existing PCIe policy. `pcie_aspm=off` has different semantics. Keep host DNS,
  LE Audio and headset-role decisions in §2. No adaptive-sync or BIOS change is proposed.

The upstream links in §3 were checked on 2026-12-13. The Mesa source links use a third-party
mirror cross-checked against Mesa's own documentation. The ArchWiki recipe was rechecked in §4. Owner measurements retain their historical dates. Use §7 for host readings and §8 for generated values.

<a id="upstream"></a>

## 4. Upstream evidence and decisions

The source checks below are dated **2026-12-13**. [high] marks the behavior of the linked
revisions. [medium] marks conditional inferences. Local observations in T0 retain
their original dates.
An interface can exist even when this machine does not expose it. §7 contains the host probes.

### 4a. Boot manager, presets and command-line ownership

[high] **T4-9 applies to the listed package.** Both 7.310.0 generators put all 15
`KERNEL_PARAMS` in `/etc/kernel/cmdline` and in `LINUX_OPTIONS`. The former also includes
`rw` and `root=UUID=…`. Compare
[ry-install L884–893](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L884-L893)
and [ry-verify L648–658](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L648-L658).
The following assumes regular entries, both files current, a nonempty cmdline and no overrides.
Each source script's SHA-512 matched its revision's first PKGBUILD checksum. Prefixes below aid
identification. They do not authenticate a local installation.

| Package recipe | Source SHA-512 prefix | How the regular entry gets its options | Fallback consequence |
|---|---|---|---|
| [21-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/423e8a07f1138a1a00da03d842e7baf071892cae/systemd-boot-manager/sdboot-manage#L173-L212) | `4376edb889cb` | Generated boot options plus `LINUX_OPTIONS`. | The [fallback existence test](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/423e8a07f1138a1a00da03d842e7baf071892cae/systemd-boot-manager/sdboot-manage#L181-L213) omits the ESP prefix. See T4-1 for the distinction between the host root and the loader path. If generated, the dedicated fallback list contains only `quiet`. |
| [22-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/d9699555fb1c294b9e6d1b943437dbc0cc1b5576/systemd-boot-manager/sdboot-manage#L298-L347) | `16b23c4c7304` | A populated cmdline is used directly. An absent or empty input takes the generation path. | No separate fallback entry on this path. |
| [23-1](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/b096d39725c06dc0caf1f76d2f7ba8ab3b5bb8fc/systemd-boot-manager/sdboot-manage#L298-L349) | `8f5b22e0141b` | Appends `LINUX_OPTIONS` to a populated cmdline. | Same fallback limitation. |
| [24-1, matches §0c package](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-manage#L291-L360) | `76c0f0b67664` | Same append behavior. | A fallback file alone does not produce a fallback entry. |
| [24-1, December Git tree](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/systemd-boot-manager/sdboot-manage#L300-L372) | `9bee37a2aa6f` | Same append behavior. [A change on December 7](https://github.com/CachyOS/CachyOS-PKGBUILDS/commit/4319674eb456b0cf2986f9533f703e295f688582) skips `linux-cachyos-eac` without changing the package version. | Inspect the helper and all entries on this particular host. |

**Four separate checks matter before relying on the next boot.**

1. **Entry survival.** With `REMOVE_EXISTING=yes`, both checked 24-1 revisions enumerate regular
   `*.conf` files recursively under the entry directory and remove them before checking the new images. A backup subdirectory within that tree is exposed too.
   The [removal test](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-manage#L149-L151)
   accepts paths inside that directory even with `PRESERVE_FOREIGN=yes`. A hand-written recovery
   or other OS entry can disappear. Inventory entries and secure an independent recovery route
   before regeneration. A successful post-check can cover the remaining entries while missing a
   deleted one. No deletion on the owner's host has been established.
2. **Actual option sequence.** With 23 or either checked 24, expect **32 argument words** in the
   ordinary generated line, excluding the `options` key. That is two root/mount words and two
   copies of 15 profile tokens. This is a source-derived prediction. Equal duplicates alone do
   not establish a failed boot. If one input is stale, a conflicting value or removed token can
   survive. Inspect both sources and the [later drop-ins](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/systemd-boot-manager/sdboot-manage#L57-L80).
   Avoid assuming a universal first-value or last-value rule across different parsers.
3. **Correct root and usable image.** [ry-verify's entry check](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L1395-L1421)
   joins repeated options lines and searches for each expected token. It skips fallback entries
   and entries without a Linux key. This test cannot reject an extra conflicting token or
   guarantee the intended root UUID. The [runtime test](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L2027-L2043)
   checks membership and `rw`. Compare each entry with the mounted root separately.
   [ry-install's root-layout gate](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L680-L710)
   checks selected unsupported layouts. It cannot prove the generated image can mount this root.
4. **Complete kernel inventory.** The [24-1 regular-entry path](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/2d24d58d6ba3213fc2c03dc89326131823ab5155/systemd-boot-manager/sdboot-manage#L309-L370) can skip a kernel if either image is missing or empty. Its final directory test uses `ls -A`. A subdirectory, unrelated file or another kernel's entry can satisfy it. The companion checks filter entries more strictly, but cannot reconstruct which kernels the owner intended to retain. Reconcile the installed `pkgbase` files, expected kernels, images and usable entries one by one. On finding the manager’s UKI override markers, pause before any regeneration. This path can strip a marked preset block and invoke the mkinitcpio install helper when images are missing, even when ry-install did not request a direct image rebuild.

[high] Arch's [mkinitcpio manual](https://man.archlinux.org/man/mkinitcpio.8.en) defines
`--allpresets` in terms of actual preset files. The [42.2-1 package](https://geo.mirror.pkgbuild.com/core/os/x86_64/mkinitcpio-42.2-1-any.pkg.tar.zst)
ships only `default` in `usr/share/mkinitcpio/hook.preset`. Its `etc/mkinitcpio.conf` uses
the pair's 11 hooks in the same order, with an empty `MODULES` array where the pair adds
`amdgpu`. Check installed presets, drop-ins, images and boot entries as separate layers.

```fish
pacman --query systemd-boot-manager mkinitcpio
sha512sum /usr/bin/sdboot-manage
findmnt --noheadings --output SOURCE,FSTYPE,FSROOT,UUID --target /
findmnt --noheadings --output SOURCE,FSTYPE,TARGET --mountpoint /boot
sudo bootctl --no-pager list
sudo find /etc/mkinitcpio.d -maxdepth 1 -type f -name '*.preset' -exec grep -HE '^[[:space:]]*(export[[:space:]]+)?(PRESETS[+]?|[[:alnum:]_]+_(image|config))=' '{}' +
```

Run this read-only inspection only on the specified `/boot` layout. The privileged `find`
handles listings on restricted mounts. Redact UUIDs and sensitive options before sharing.

```fish
sudo find /boot/loader/entries -maxdepth 1 -type f -iname '*.conf' -exec grep -HE '^[[:space:]]*(title|linux|initrd|options)[[:space:]]' '{}' +
```

### 4b. Kernel releases, EPP and idle controls

[high] The [CachyOS configuration](https://github.com/CachyOS/linux-cachyos/blob/5f922635992f7f31b954f0f4b48eb0fb0a52f650/linux-cachyos/config)
sets `X86_AMD_PSTATE_DEFAULT_MODE=3` ([active](https://github.com/gregkh/linux/blob/v7.3.8/drivers/cpufreq/Kconfig.x86#L55-L67)),
`PCIEASPM_DEFAULT=y`, `IOMMU_DEFAULT_DMA_LAZY=y`, `TRANSPARENT_HUGEPAGE_ALWAYS=y`,
`ZSWAP_DEFAULT_ON=y`, `CGROUP_DMEM=y`, `DRM_ACCEL_AMDXDNA=m` and `NTSYNC=m`. Both lockup
detectors are compiled in. Compare the exact running flavor before treating these as its defaults.

| Source | Driver behavior | Consequence for this profile |
|---|---|---|
| [v7.2](https://github.com/torvalds/linux/blob/v7.2/drivers/cpufreq/amd-pstate.c#L1398-L1432) | A separate dynamic EPP switch can block manual writes. The driver registers `amd_dynamic_epp`. | The old T0-6 reading applies to that interface alone. |
| [v7.3.8 EPP writer](https://github.com/gregkh/linux/blob/v7.3.8/drivers/cpufreq/amd-pstate.c#L1398-L1496) | The driver accepts a per-policy `dynamic` preference, subject to policy and platform support. The literal `custom` is refused. Raw numeric input is a separate case. The performance policy refuses dynamic and positive EPP values. | The five choices in both scripts are deliberately narrower. The deployed intent is `powersave` with `performance` EPP. A missing old switch alone cannot prove this setting. Inspect every policy. |
| [v7.3.8 limits](https://github.com/gregkh/linux/blob/v7.3.8/drivers/cpufreq/amd-pstate.c#L680-L712) | The performance policy uses a BIOS minimum if supplied, otherwise nominal performance, bounded by the maximum. Other policies derive the minimum from the policy frequency limit. | EPP preference and the governor's minimum are separate controls. Neither guarantees a sustained clock or an FPS result. |
| [v7.4-rc6](https://github.com/torvalds/linux/blob/v7.4-rc6/drivers/cpufreq/amd-pstate.c#L1470-L1522) | The performance policy makes an exception for the selected performance EPP value. [Tables](https://github.com/torvalds/linux/blob/v7.4-rc6/drivers/cpufreq/amd-pstate.h#L173-L205) still list seven names. | Release-candidate evidence only. The shipped governor remains `powersave`. |
| [Floor visibility](https://github.com/gregkh/linux/blob/v7.3.8/drivers/cpufreq/amd-pstate.c#L1576-L1591) | `amd_pstate_floor_freq` depends on `X86_FEATURE_CPPC_PERF_PRIO`. | G-23 stays UNCERTAIN until the actual policy files are inspected. |

**Documentation lag resolved within the stable series.** The [v7.3 parameter list](https://github.com/torvalds/linux/blob/v7.3/Documentation/admin-guide/kernel-parameters.txt#L504)
still listed `amd_dynamic_epp=`. The [v7.3.8 list](https://github.com/gregkh/linux/blob/v7.3.8/Documentation/admin-guide/kernel-parameters.txt)
already omits it, as does [v7.4-rc6](https://github.com/torvalds/linux/blob/v7.4-rc6/Documentation/admin-guide/kernel-parameters.txt).
The [v7.3.8 driver](https://github.com/gregkh/linux/blob/v7.3.8/drivers/cpufreq/amd-pstate.c#L2380-L2381)
registers `amd_pstate` and `amd_prefcore` there. No `epp_boost` implementation was found in
either checked 7.3.8 or 7.4-rc6 amd-pstate driver. Keep G-21 deferred. A downstream patch
would need its own evidence.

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

[high] The following modes are **source declarations** in Linux v7.3.8. Attributes can be absent
on an unloaded or differently built driver. Access may also require privilege. A matching value
verifies the current parameter at the time of reading. It cannot demonstrate a change in latency.

| Token or key | Type and mode | How to interpret it |
|---|---|---|
| [`processor.max_cstate`](https://github.com/gregkh/linux/blob/v7.3.8/drivers/acpi/processor_idle.c#L43) | uint, 0400 | Requires privileged readback. Check the actual idle driver and available states separately. |
| [`pcie_aspm.policy`](https://github.com/gregkh/linux/blob/v7.3.8/drivers/pci/pcie/aspm.c#L1682-L1683) | callback, 0644 | The selected value is bracketed. [Performance policy](https://github.com/gregkh/linux/blob/v7.3.8/drivers/pci/pcie/Kconfig#L110-L114) requests L0s/L1 off. [`pcie_aspm=off`](https://github.com/gregkh/linux/blob/v7.3.8/Documentation/admin-guide/kernel-parameters.txt#L5308-L5313) leaves firmware programming alone. Check negotiated links. |
| [`mt7925e.disable_aspm`](https://github.com/gregkh/linux/blob/v7.3.8/drivers/net/wireless/mediatek/mt76/mt7925/pci.c#L595-L652) | bool, 0644 | Probe requests ASPM disable for the explicit flag or MT7927 hardware. The latter is not a reason to remove the MT7925 setting. |
| [`nvme_core.default_ps_max_latency_us`](https://github.com/gregkh/linux/blob/v7.3.8/drivers/nvme/host/core.c#L77) | ulong, 0644 | The default latency budget does not measure current power state on either drive. |
| [`usbcore.autosuspend`](https://github.com/gregkh/linux/blob/v7.3.8/drivers/usb/core/usb.c#L69) | int, 0644 | A default delay does not establish every device's runtime PM state. |
| [`btusb.enable_autosuspend`](https://github.com/gregkh/linux/blob/v7.3.8/drivers/bluetooth/btusb_main.c#L4858) | bool, 0644 | The declaration is in `btusb_main.c` for this release. |
| [`ipv6.disable`](https://github.com/gregkh/linux/blob/v7.3.8/net/ipv6/af_inet6.c#L82) | int, 0444 | The module option and interface-specific sysctls have different scope. |
| [`zswap.enabled`](https://github.com/gregkh/linux/blob/v7.3.8/mm/zswap.c#L97) | callback, 0644 | Both a boot token and a later vendor rule can yield the disabled state. |

- [`nowatchdog`](https://github.com/gregkh/linux/blob/v7.3.8/Documentation/admin-guide/kernel-parameters.txt#L4712-L4714)
  disables the soft and hard lockup detectors. [`kernel.nmi_watchdog`](https://docs.kernel.org/admin-guide/sysctl/kernel.html#nmi-watchdog)
  controls the hard detector on x86. The aggregate `kernel.watchdog` readback has a different scope.
- [`iommu=pt`](https://github.com/gregkh/linux/blob/v7.3.8/Documentation/admin-guide/kernel-parameters.txt#L2615-L2622)
  requests default passthrough. Individual devices can use other domains. The
  [AMD parser](https://github.com/gregkh/linux/blob/v7.3.8/drivers/iommu/amd/init.c#L3802-L3836)
  has no `on` branch. Keep the refusal of explicit IOMMU disablement with XDNA enabled.
  An [absent group](https://github.com/gregkh/linux/blob/v7.3.8/drivers/accel/amdxdna/amdxdna_iommu.c#L177-L184)
  can return success during initialization. [Client open](https://github.com/gregkh/linux/blob/v7.3.8/drivers/accel/amdxdna/amdxdna_pci_drv.c#L77-L141)
  can still fail on SVA/PASID, with a driver-specific carveout exception. Module loading alone
  cannot establish NPU usability. Neither the owner’s graphics carveout nor passthrough proves it.
- [`clearcpuid`](https://github.com/gregkh/linux/blob/v7.3.8/arch/x86/kernel/cpu/common.c#L1772-L1782)
  remains test-only and can taint the kernel. Keep it removed. The documented `mitigations=`
  and `transparent_hugepage=` controls are separate decisions in G-4 and G-11.
- [systemd-fsck](https://www.freedesktop.org/software/systemd/man/latest/systemd-fsck@.service.html)
  consumes `fsck.mode=force` and `fsck.repair=yes`. For an eligible check these request a full
  check and affirmative repair answers. A matching token cannot prove a check ran or completed.
  Keep the T3-3 trade-off visible.

### 4d. GPU memory, firmware and scheduling

**A4 [high] · The scheduler image has a readable revision.** The 2025-11-19 firmware change
was [reverted on December 1](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/c092c7487eb7c3d58697f490ff605bc38f4cc947).
A [February 25 update](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/dea4e8a3376c7370d0e98dd726854fd425f347e6)
preceded the 20260309 tag. Later images changed on
[May 7](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/62dfb617c8f699b27fd6705f28718ffbc4f99a94),
[August 10](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/385ed4e463c28bc6b2a9faf24f438854db2ae576),
[September 11](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/617fe7d035e7cbf7055804864a9d269a480becb5)
and [October 16](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/commit/7a4a30b05a998a54e98a6019b9741c7f7c0b8521).
The Git blob for `amdgpu/gc_11_5_1_mes_2.bin` is
`333d7d54e4814248d887c1365296dce4ddeb087b` at that last commit, at
[20261019](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/blob/20261019/amdgpu/gc_11_5_1_mes_2.bin),
at [20261124](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/blob/20261124/amdgpu/gc_11_5_1_mes_2.bin)
and at the [December 12 tree](https://github.com/kernelorg-mirror/linux_kernel_git_firmware_linux-firmware/blob/7d1d3d659ed51dc821c846aefa2fff66e988dca2/amdgpu/gc_11_5_1_mes_2.bin).

The common header's version is zero. Linux v7.3.8 instead reads a
[little-endian word](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c#L775-L818)
at byte **352** of the decompressed image, calculated as the
[256-byte header](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.h#L440-L471)
plus 24 four-byte words, then applies the [12-bit mask](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.h#L40).
The sampled March, May, August, September, October and November release images respectively
gave `0x86`, `0x88`, `0x91`, `0x92`, `0x96` and `0x96`. See §5 for the image comparison.
The driver can use an alternate image and [checks for differences](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c#L852-L861)
against the [hardware register](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c#L1230-L1254).
A4 therefore still requires same-boot evidence. [ROCm #6165](https://github.com/ROCm/legacy-rocm-build/issues/6165)
describes a compute workload. Its closure establishes neither a safe minimum nor a diagnosis
for a specific game.

| Item | Source result [high] | Decision |
|---|---|---|
| TTM and UMA | [TTM](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/ttm/ttm_tt.c#L475-L485) uses the supplied page count when its limit is zero. [AMD ROCm 10.2](https://rocm.docs.amd.com/en/docs-10.2.0/reference/system-optimization/rdna3-5.html) discusses small reservations and an increased limit for compute. The cited [kernel change](https://github.com/torvalds/linux/commit/759e764f7d587283b4e0b01ff930faca64370e59) is in amdkfd. | G-2 remains closed by the owner. A compute allocation rule cannot predict a Vulkan game's residency or frame time. |
| GTT size, power masks and display | [`gttsize`](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L297-L303) is deprecated. [`ppfeaturemask`](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L495-L500) exists, with no validated safe mask for this machine. [`sg_display`](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L969-L976) defaults to automatic. | No GTT override. G-17 remains UNCERTAIN. G-20 requires a matching display symptom. |
| GPU power profile | [Profile selection](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/pm/amdgpu_pm.c#L1355-L1369) requires manual mode. | Preserve the owner's `high` policy. It does not guarantee a fixed observed frequency under power or temperature limits. |
| Graphics pipe count | [Stable 7.3.8](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1623-L1635) selects one pipe for GC 11.5.1 with RS64 enabled, two otherwise. [7.4-rc6](https://github.com/torvalds/linux/blob/v7.4-rc6/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1681-L1693) adds enabled TMZ as a second reason to use one. | G-24 needs actual topology evidence. An absent log message cannot establish two usable pipes. |
| dmem | The [VRAM manager](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_vram_mgr.c#L910-L982) registers a region with reclaim. The [GTT manager](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_gtt_mgr.c) lacks equivalent registration. The same distinction held in 7.4-rc6. | Do not extrapolate VRAM protection to GTT. [systemd #37079](https://github.com/systemd/systemd/pull/37079) remains a draft. Test actual cgroup exposure before revisiting G-25. |
| Power envelope | [AMD](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) rates the processor at 55 W default, 45–120 W configurable, with a 100 °C maximum operating temperature. [Beelink](https://www.bee-link.com/products/beelink-gtr9-pro-amd-ryzen-ai-max-395) lists 120 W default and advertises 140 W peak on its product page. | These describe different reference points. Retain the 85 W owner setting as a test assumption [medium]. The two project READMEs assume a 90 °C firmware limit. Confirm both settings locally. |

### 4e. Memory, vendor packages and network policy

- **Swappiness [high].** The tagged
  [vendor sysctl file](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/sysctl.d/70-cachyos-settings.conf)
  sets 100, `vm.page-cluster=0`, dirty ratios 10/3, `kernel.nmi_watchdog=0` and
  `kernel.sysrq=1` among its 12 settings. The
  [zram rule](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/udev/rules.d/30-zram.rules#L13-L14)
  requests 150 and disables zswap on a change event for initialized `zram0`. Its
  [generator](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/systemd/zram-generator.conf)
  requests zstd, logical size equal to RAM and swap priority 100. [File ordering](https://man.archlinux.org/man/sysctl.d.5.en)
  puts the pair's `95-` after `70-`. It cannot order later udev or manual writes.
  The two watermark values come from the pair. The [kernel guidance](https://docs.kernel.org/admin-guide/sysctl/vm.html#swappiness)
  allows values above 100 for fast swap. The [ArchWiki recipe](https://wiki.archlinux.org/title/Zram)
  suggests 180, watermark boost 0, scale 125 and page cluster 0. This profile and vendor
  defaults cover the last three by design. Neither 150 nor 180 is a universal optimum.
- **Map count [high].** [Linux v7.3.8](https://github.com/gregkh/linux/blob/v7.3.8/mm/mmap.c#L1498-L1504)
  uses an integer handler with lower bound zero and no smaller explicit upper bound.
  `2147483642` is five below the signed 32-bit maximum. This limit gives no assurance that
  enough memory exists to create that many mappings.
- **Gaming dependencies [high].** [Applications 1.0.0-4](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/f5d5d1df523cbacd45de2d30329e02c460a066d8/cachyos-gaming-applications/PKGBUILD)
  directly requires Gamescope, both MangoHud packages, Steam and the gaming meta package.
  [Meta 1:1.0.0-9](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/e1a3f78a07cbd9f028956da03aaa1c7d7b88d031/cachyos-gaming-meta/PKGBUILD)
  requires Proton SLR, umu-launcher, protontricks, Wine and winetricks. Its
  [`99-splitlock.conf`](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/e1a3f78a07cbd9f028956da03aaa1c7d7b88d031/cachyos-gaming-meta/99-splitlock.conf)
  sets `kernel.split_lock_mitigate=0`. [Trap mitigation](https://github.com/gregkh/linux/blob/v7.3.8/arch/x86/kernel/cpu/bus_lock.c#L248-L276)
  and `split_lock_detect=off` are different controls. Do not infer the host's CPU capability
  from either setting.
- **Network budget [high].** [Red Hat](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/tuning-the-network-performance_monitoring-and-managing-system-status-and-performance)
  illustrates 600 packets and 4000 microseconds after examining processing pressure.
  [ESnet](https://fasterdata.es.net/host-tuning/linux/100g-tuning/other-tuning/) also lists
  600/4000, together with a much larger backlog for some WAN workloads. It describes both gains
  and regressions. This corrects the earlier exclusive attribution. Keep the two budget keys
  absent. The old T0-5 result showed no reason to raise them.
- **Ethernet [high].** Compare the [v6.15](https://github.com/torvalds/linux/blob/v6.15/drivers/net/ethernet/realtek/r8169_main.c)
  and [v6.16 PCI tables](https://github.com/torvalds/linux/blob/v6.16/drivers/net/ethernet/realtek/r8169_main.c#L226-L231).
  The latter includes RTL8127, as does [v7.3.8](https://github.com/gregkh/linux/blob/v7.3.8/drivers/net/ethernet/realtek/r8169_main.c#L247).
  Driver support cannot establish the active route. Keep G-8 conditional.
- **Firewall [high].** In the [nftables quick reference](https://wiki.nftables.org/wiki-nftables/index.php/Quick_reference-nftables_in_10_minutes),
  the IPv6 example drops invalid connections before accepting loopback. The adjacent IPv4
  example omits an explicit invalid rule. The [workstation example](https://wiki.nftables.org/wiki-nftables/index.php/Simple_ruleset_for_a_workstation)
  accepts loopback. [Gentoo examples](https://wiki.gentoo.org/wiki/Nftables/Examples)
  place the invalid drop first. [ArchWiki examples](https://wiki.archlinux.org/title/Nftables)
  put loopback first. These examples establish no universal order. Preserve the existing order
  and check the active chains.
- **DNS [high].** [systemd-resolved](https://man.archlinux.org/man/systemd-resolved.8)
  selects the best matching routing domain. Equal matches may fan out. Unmatched queries
  can use both default-route links and global servers. A route-only root domain catches
  less-specific traffic but cannot override a more-specific match. Withdraw the claim that
  per-link DHCP always wins. T0-8's foreign `resolv.conf` alone does not establish how every
  application resolves names. Keep upstream DNS selection outside this profile.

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
| Keep `RADV_PERFTEST=nggc,nircache` pending measurements | [Mesa's reference](https://docs.mesa3d.org/envvars.html) documents both flags. The [26.3.1](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.1/src/amd/vulkan/radv_instance.c#L130-L140) and [26.3.2](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.2/src/amd/vulkan/radv_instance.c#L130-L140) parsers contain both [high]. The [culling path](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.2/src/amd/vulkan/radv_physical_device.c#L2819-L2828) checks the opt-in on GFX11+ and honors `nonggc`. The [cache switch](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.2/src/amd/vulkan/radv_device.c#L1310) reaches [graphics compilation](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.2/src/amd/vulkan/radv_pipeline_graphics.c#L2456-L2480). Neither establishes an uplift. |
| Check actual Vulkan capability | The [device code](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.3.2/src/amd/vulkan/radv_physical_device.c#L851) gates `EXT_descriptor_heap` on the absence of the debug disable flag. Compare the selected ICD's advertised extensions. Present-mode overrides can request FIFO, relaxed, mailbox or immediate. Availability depends on the surface. |
| G-12 remains conditional | [Proton SLR](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261015-slr/proton#L2586-L2595) calls the [cache helper](https://github.com/loathingKernel/umu-protonfixes/blob/8698fcf34c233773a26aba4412295c530f881fb6/utilities.py#L83-L127). When local caching and a Steam shader path are present, defaults can enable Fossilize while preserving the inherited `16G` string. [Mesa](https://docs.mesa3d.org/envvars.html#envvar-MESA_DISK_CACHE_SINGLE_FILE) documents that backend's lack of size-limit support. Check the game process. |
| Leave Proton choices per title | The [SLR code](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261015-slr/proton#L2039-L2045) maps both Wayland variables to the same compatibility flag. It adds `fsr4` before applying upscaler logic. A successful in-game upgrade still requires evidence. The [documented NTsync opt-out](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261015-slr/README.md#L328) and [vendor module-load request](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/modules-load.d/ntsync.conf) cannot establish actual use by one prefix. |
| G-10 remains retired on 0.8.4 | The [OpenGL shim](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/gl/shim.c#L263-L269) comments out the `MANGOHUD_DLSYM` read. Its [wrapper](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/bin/mangohud.in#L25-L28) treats `--dlsym` as redundant. [Git head sampled here](https://github.com/flightlessmango/MangoHud/blob/9977416f8c48e57a46a9e2891df6bee5a9149797/src/gl/shim.c#L294-L299) agrees. The environment string's presence in both scripts does not prove a functional switch. |
| Preserve the HUD and RAPL permissions | MangoHud 0.8.4 [can take APU temperature first](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/cpu.cpp#L295-L311). [Power sampling](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/cpu.cpp#L732-L800) checks supported hwmon sources, then a positive AMD APU value, then powercap. Withdraw the assertion that RAPL can never be reached. Keep [restricted energy access](https://github.com/torvalds/linux/commit/949dd0104c496fa7c14991a23c03c62e44637e71). The disabled `cpu_temp` avoids the reported trigger in #1794 without guaranteeing valid telemetry. |
| Keep `GSK_RENDERER=gl` and `POWERDEVIL_NO_DDCUTIL=1` | [GTK's documented renderer set](https://docs.gtk.org/gtk4/running.html#gsk_renderer) includes `gl`. [4.17.4](https://github.com/GNOME/gtk/blob/4.24.1/NEWS#L3186-L3217) removed the old renderer and [4.19.1](https://github.com/GNOME/gtk/blob/4.24.1/NEWS#L2555-L2585) accepted `gl` for the current one. [KDE](https://github.com/KDE/powerdevil/blob/8c0c5855636c23356442326a0330389978618e50/daemon/controllers/ddcutildetector.cpp#L86) checks a positive integer. The relevant processes must actually inherit these settings. |
| Preserve variable scope in probes | [fish `set --local`](https://fishshell.com/docs/current/cmds/set.html) ends at the innermost block boundary. Declare a value outside a conditional if it must survive either branch. |

[high] The [26.3.1 parser](https://gitlab.freedesktop.org/mesa/mesa/-/raw/mesa-26.3.1/src/amd/vulkan/radv_instance.c)
and [26.3.2 parser](https://gitlab.freedesktop.org/mesa/mesa/-/raw/mesa-26.3.2/src/amd/vulkan/radv_instance.c)
from Mesa GitLab have the same Git blob ID, `ea450f1f0c772711d2027bfb12b5d17f43f04004`.
The linked mirror provides line references. For 26.3.2 the parser, physical device, device and
graphics pipeline source files all matched their corresponding GitLab blobs. A packaged build
can carry additional patches.

<a id="corrections"></a>

## 5. Corrections and limits

### 5a. Corrections to the previous brief

[high] The following interpretations supersede the historical paragraphs. They preserve the profile and change what the reader should infer.

| Earlier inference | Correct interpretation | Decisive evidence |
|---|---|---|
| Manager 22 was a future change | 24-1 is listed and its package was inspected. A populated cmdline and the option mirror both contribute. Inventory recovery entries before an upgrade. | §§0c, 2 T4-9, 4a, 7b |
| An intact entry list follows from verification | V examines what remains. A missing foreign entry is invisible to a membership check of the surviving Linux entries. | I boot sanity, V1395–1454, §10 fixtures |
| A fallback definitely exists or will return | The 21-1 fallback test omits the ESP prefix. Its fallback options retain `quiet`. A 24-1 regular-entry run creates no fallback even if a fallback image survives. | §4a |
| Exit 4 identifies all dangerous boot failures | A single-file write or post-write comparison can fail with 1, even without a successful restore. Check the actual files, logs and intended entry list. | I2011–2049, I3700–3717 and §8g |
| A full entries directory proves a complete rebuild | The manager's final directory test needs just one item. An expected kernel may have been skipped. | §4a and §7b |
| An ext4 root clears the storage check | Device-mapper and md can back ext4. The new guard depends on detection, the requested target and device resolution. | I680–709, V488–503, §8g |
| All originals are legacy or five reliable restore points exist | The central original and absent marker are current. Only five paths participate. Copies are best effort. The boot entries themselves are excluded. | T4-11, §8g |
| Full verification SHA-256 compares every managed file | `_vsc_check_one` compares captured content and size. `_vsc_mismatch` logs hashes when possible. A missing UUID can trigger a qualified same-file comparison. | V1716–1781, §9d |
| A clean silent check proves the profile is fully active | It can miss live power settings, user state, package omissions, extra entries, an unsupported root and deferred work. | §9c |
| Removing line 3 makes a safe evaluation copy | Line 3 now carries a license identifier. The source/pipe guard is at line 5 and exits before options. Do not bypass the guard or load the entire preamble. | I1–9, V1–9, §10 |
| Old shared-function split was directly comparable | Under the defined span convention, 7.302.0 gives 61 equal and 20 different, out of 81. Now 62 equal and 20 different, out of 82. The earlier 59/22 result used a different or undocumented boundary. | §10 and function inventory |
| Mirrors reflect the recipe or local machine | The generic, optimized and git versions diverge. The installed helper can even differ under the same version label. | §0c, §4a |
| Vendor swappiness is necessarily active | 100 is in sysctl configuration. The zram event can change it to 150. Observe the effective value and swap activity. | §§4, 7e, 8c |
| One kernel version check proves two graphics pipes | Kernel support, ring configuration, device conditions and actual utilization are separate. | G-24, §7d |
| No HUD logging options means no capture is possible | Check the tagged code's defaults and make a short capture. The HUD itself does not establish trace validity. | G-9 |
| A 16G variable enforces a universal limit | The cache backend can make the limit ineffective. Verify the target process and launcher path. | G-12 |
| G-10 has a measured zero effect | Absence of a consumer retires the proposed mechanism on the checked code. No numerical measurement follows. | G-10 |
| A large CPU/GPU power reading isolates the GPU | APU telemetry can include CPU power. Use separate channels and identical loads. | G-1 and §7d |
| A newer firmware tag implies a newer scheduler | Compare exact images. Live firmware remains a separate observation. | §5b and A4 |

### 5b. Firmware cross-check

[high] At firmware tag [20261124](https://gitlab.com/kernel-firmware/linux-firmware/-/tree/20261124/amdgpu), the two GC 11.5.1 files below were decoded independently. The scheduler image is unchanged from 20261019. For these files, Linux reads a little-endian word at byte 352 and masks the version field. The zeros in the generic header do not settle the MES version. The reference applies to the specific firmware layout in [amdgpu_mes.c](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.c#L785-L818).

| Uncompressed image | Bytes | SHA-256 | Masked field |
|---|---:|---|---:|
| `gc_11_5_1_mes_2.bin` | 267,232 | `588c11015b4bfdd81ff814c96d059552d204942f1beb772aeb5d46d006e35945` | `0x96` |
| `gc_11_5_1_mes1.bin` | 238,720 | `02edbd9fe20ff73977046c5159a92187447dd5e9cb11b0a7be6343e2df40db20` | `0x75` |

The [CachyOS package in §0c](#provenance) identifies itself as `1:20261019-1`. Both packaged images matched the uncompressed hashes above. Compare the installed files before relating them to live results. Skip a pipeline result if either exit status is nonzero. A missing compressed file may indicate a different layout or compression format.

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

The [live sysfs attributes](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.c#L800-L801) report the scheduler and KIQ fields. **A4 stays open.** Check the device, kernel, package, image provenance and sysfs readings from the same boot. A difference can justify inspecting an old initramfs or another firmware source. It does not by itself diagnose a driver failure.

### 5c. What remains uncertain

- **A2–A4** · The selected Proton tool, matching post-login results, and live firmware are unavailable. No published issue or package timestamp fills those gaps.
- **G-17 and G-23** · The supported feature-mask choice and this CPU's exposed CPPC floor controls cannot be settled from a generic capability list.
- **T4-4 and T4-11** · An examined branch is weaker evidence than a successful firewall transition or an independently tested recovery. No live state is inferred here.
- **Gaming** · No original frametime traces accompanied the archive. Neither a protected decision nor an adopted flag counts as an A/B result. §3d specifies the comparison.

<a id="exposure"></a>

## 6. Security, integrity and recovery

**Exposure order for the reported home desktop.** This assessment assumes a trusted home
LAN, third-party software including games, and no deliberate inbound application service.
The configured policy is supported by source [high]. Live enforcement on the machine
remains unverified. No change to the owner's security policy is included.

### 6a. Network access and device isolation

1. **Firewall ownership and handoff · T4-4.** The managed nftables file sets input and
   forward to drop and output to accept. Its leading `flush ruleset` affects every
   table in the same network namespace. Container, virtualization, VPN or custom rules
   can disappear during a successful load. The profile provides no inbound exception for
   a new SSH or Remote Play session. Do not count on a remote management path surviving
   a reload. The [nft manual](https://man.archlinux.org/man/nft.8.en) defines the scope
   of the flush. An inactive oneshot and a matching policy line each tell only part of
   the story. Review enablement, all base chains and their rules before and after a
   change (§7f).
2. **ufw state · T4-4.** The installer can disable active ufw before masking its
   service. The package stays installed if present. Unmasking alone does not undo a
   persistent disable. During recovery, confirm the intended replacement firewall
   actually filters traffic before relying on it. The
   [uninstall notes](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/README.md#uninstall)
   cover restoration of the previous ufw policy. The verifier performs no handoff.
3. **DMA isolation and XDNA · T3-5, T5.** [`iommu=pt`](https://docs.kernel.org/admin-guide/kernel-parameters.html)
   requests default DMA bypass. Devices using identity domains lose the isolation
   that translated mappings provide. Do not infer the same domain for every NVMe,
   NIC or externally connected device. [Linux 7.3.8](https://github.com/gregkh/linux/blob/v7.3.8/drivers/iommu/iommu.c#L1898-L1936)
   requires a translated DMA domain for groups containing a PCI device marked
   untrusted and can reject a conflicting driver request. Check the group type
   and boot log. Interrupt remapping, assignment to a guest, NPU usability and
   any performance benefit each need separate evidence.
4. **NPU evidence boundary · T5.** The pair keeps `BLACKLIST_AMDXDNA=false` and
   rejects explicit `iommu=off` or `amd_iommu=off` alongside it. The NPU driver loaded
   in the earlier host report. Linux 7.3.8's
   [XDNA IOMMU initialization](https://github.com/gregkh/linux/blob/v7.3.8/drivers/accel/amdxdna/amdxdna_iommu.c#L177-L190)
   can return success without a group. [Opening a client](https://github.com/gregkh/linux/blob/v7.3.8/drivers/accel/amdxdna/amdxdna_pci_drv.c#L77-L141)
   can separately require shared virtual addressing and a valid PASID, with
   device-specific alternatives. Avoid a universal probe-error prediction.
   Verify driver binding, device node and an actual workload separately (§7c).
5. **DNS trust · T0-8, T5.** The owner reported plaintext DNS between host and router,
   with DoT to AdGuard and DNSSEC validation beyond the host. That leaves the LAN
   exchange and router trust boundary exposed. The pair configures neither DNS
   servers nor DoT nor DNSSEC. The absence of those settings cannot establish the
   mode other software uses. In [foreign mode](https://man.archlinux.org/man/systemd-resolved.8.en)
   another component manages `resolv.conf`. Check effective per-link settings and
   [resolved policy](https://man.archlinux.org/man/resolved.conf.5.en). Host output
   alone cannot verify the router's upstream encryption or validation.
6. **Reachability and discovery · T2-8, T4-7.** IPv4 echo requests are explicitly
   allowed without an interface or subnet restriction. The profile has no explicit
   ICMP rate limit. The ICMPv6 set covers key neighbor discovery, multicast query
   and error traffic on IPv6-enabled boots. Check [RFC 4890](https://www.rfc-editor.org/rfc/rfc4890)
   against actual dual-stack needs before making a broader claim. The normal entry
   requests `ipv6.disable=1`. Avahi's service and socket are masked. The managed
   resolved drop-in disables mDNS and LLMNR. V2480 checks those live properties
   when possible and warns on differences. Other applications can implement
   their own discovery.

### 6b. Local execution, telemetry and privacy

7. **CPU mitigations · G-4.** The pair does not ship `mitigations=off`. That
   option would disable optional CPU protections system-wide on a supported kernel,
   with implications for browsers and untrusted native and Wine workloads.
   Keep the current posture and retain the live vulnerability report from §7c.
   `split_lock_detect=off` is a separate owner choice. On hardware supporting
   split-lock or bus-lock detection, a problematic workload can disrupt other
   work without the normal detection response. Hardware support and local
   performance benefit are unverified. See the
   [kernel parameter reference](https://docs.kernel.org/admin-guide/kernel-parameters.html).
8. **Energy and CPU metadata · T2-3, T3-2.** The prior capture showed `energy_uj` at
   0400. [PLATYPUS](https://platypusattack.com/) established a power side-channel
   risk on Intel. That research supports restricting access but does not prove the
   same result on this APU. The profile also leaves UMIP available to the kernel.
   Removing one CPU-feature override cannot establish the current
   [taint state](https://docs.kernel.org/admin-guide/tainted-kernels.html).
9. **Wi-Fi Direct and connectivity probes · T0-8.** The
   [NetworkManager](https://man.archlinux.org/man/NetworkManager.conf.5.en)
   device section sets `managed=0` for Wi-Fi P2P. A separate manager or runtime
   override remains possible. V2417 checks one derived P2P device and can report
   it absent. Connectivity checking is disabled, avoiding that periodic endpoint
   request and losing its portal and route-quality signal. V2404 reads power save
   on a connected adapter when available. A mismatch warns. It does not measure
   latency or packet loss.
10. **Bluetooth profiles · T1, T5.** The
    [WirePlumber roles](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/bluetooth.html)
    selected by the pair omit HFP/HSP. This excludes the classic headset microphone path.
    It cannot establish that every audio capture path is closed. V2696 checks
    connected cards through an already active audio server. A missing card, a
    skipped check and an observed absence of headset profiles have different
    meanings. A reachable headset profile warns.
11. **Session access and delegation · T5, G-25.** Five sleep targets are masked
    and eight logind key actions are set to ignore. Confirm screen-lock policy
    independently on an always-on desktop. V2480 reads logind properties with
    bounded system-bus requests. The two GPU-related boosters were withdrawn,
    so the pair no longer requests delegation through them. Their current absence
    on disk would require a package inventory.

### 6c. Availability and data integrity

12. **Boot selection and recovery · T4-1, T4-3, T4-9–11.** A custom BLS file can
    disappear during regeneration. A loader menu timeout of zero can hide the
    choice. Drop-ins or preset configuration can change the result even when the
    managed file matches. The four boot inputs receive conditional recovery
    protection. Boot entries and images fall outside those copies. Check for failed or skipped readback and failed restoration on a single-file attempt even if exit 4 never appeared (§8g).
13. **Filesystem writes · T3-3.** The installer also rewrites eligible ext4 fstab
    rows with `noatime,lazytime,commit=10`. This increases the default
    [journal transaction age](https://docs.kernel.org/admin-guide/ext4.html) from
    five to ten seconds when the prior mount used the default. Delayed allocation
    can expose older unsynced data to sudden power loss. [Lazytime](https://man.archlinux.org/man/mount.8.en)
    can defer timestamp-only updates until another writeback condition or about
    24 hours. `fsck.repair=yes` authorizes automatic repairs when invoked. Check
    every affected ext4 mount and the boot journal.
14. **Overwrites · T1-4, T4-11.** Eleven non-boot system destinations and three
    user destinations have no routine original or rolling backup. The previous
    `.ry.orig` issue across 7.109.0–7.135.0, corrected in 7.135.1 before removal
    in 7.176.0, is a historical example of why an implemented guard still needs
    a recovery test. The later 7.309.0 mechanism has narrower scope. An INFO
    or OK inventory cannot certify that the contents predate the first deploy.
15. **Freeze diagnostics · T3-7.** `nowatchdog` suppresses hard- and soft-lockup
    reporting where available. A missing lockup report therefore does not clear
    a CPU hang or establish a GPU firmware fault. The
    [aggregate watchdog value](https://docs.kernel.org/admin-guide/sysctl/kernel.html)
    reads the logical OR of the two detector switches. Keep the firmware reading
    in A4 alongside any crash evidence.

**Supplementary read-only checks [high].** Run alongside §7c. The
[IOMMU group attribute](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-kernel-iommu_groups)
reports a group's default domain. `identity` indicates bypass. `DMA` and `DMA-FQ`
indicate translation with different invalidation behavior. Missing or inaccessible
attributes leave this question open. The three watchdog values should read 0 when
the policy is effective. Interpret any nonzero taint mask independently.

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

**Scope [high]** · Commands reviewed on 2026-12-13 against the [installer](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish) and [verifier](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish) at 7.310.0.
Run individual blocks in an ordinary **fish 3.6+ desktop session** on the target. Use the post-reboot session for A3. The commands make no profile changes. Privileged reads use `sudo` explicitly. Authentication can refresh the sudo cache, queries can wake hardware, and the A3 verifier writes private logs. No host readings were collected for this edition.

- **Evidence [high]** · Record the kernel, package versions, date, script hashes, exit codes and every warning. The expected values below describe the pin or a dated observation. A missing tool, empty glob, unreadable attribute, failed pipeline stage or unavailable service leaves its result **unverified**.
- **Interpretation [high]** · Immediately after a pipeline, `echo $pipestatus` prints the status of each stage. For ordinary [GNU grep](https://man7.org/linux/man-pages/man1/grep.1.html), 0 means a match, 1 means none and 2 means an error. `grep -c` prints a matching-line count. A printed zero normally accompanies status 1. [Fish](https://fishshell.com/docs/3.6/language.html#wildcards-globbing) allows zero matches in `for` and `set`. A loop that printed nothing proves nothing.
- **Privacy** · Review output locally. Redact host names, UUIDs, network identifiers, connection names, paths and addresses before sharing. Do not publish full journals, manager environments, keyfiles or JSONL logs. Skip any unfamiliar or non-regular configuration file pending inspection.

### 7a. Host, versions and root layout · T0-3, A2, T4-9

`uname` identifies the booted kernel. [pacman](https://man.archlinux.org/man/pacman.8.en) queries the installed database. A pending reboot, alternate kernel or Steam library can make those records differ from the running software. The Steam inventory covers common native paths only. For G-14, record the exact compatibility tool selected for the tested game. For G-25, look for either booster even though earlier owner reports recorded their removal.

```fish
date --iso-8601=seconds
uname -r
fish --version
pacman --query | grep -Ei '^(linux-cachyos[^ ]*|linux-firmware[^ ]*|amd-ucode|cachyos-settings|systemd|systemd-boot-manager|mkinitcpio|fish|mesa|lib32-mesa|vulkan-radeon|lib32-vulkan-radeon|gamescope|mangohud|lib32-mangohud|[^ ]*proton[^ ]*|wireplumber|pipewire|dmemcg-booster|plasma-foreground-booster) '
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
findmnt --target /boot --output SOURCE,FSTYPE,TARGET
sudo bootctl --print-esp-path
sudo bootctl --print-boot-path
```

**Expected [high]** · The recorded host used a plain ext4 root. Check live ext4 options for `noatime,lazytime,commit=10`. Both [bootctl](https://man.archlinux.org/man/bootctl.1) paths should resolve to the same ESP at `/boot`. [findmnt](https://man.archlinux.org/man/findmnt.8) with `--target` can return the parent filesystem. A result of `/` for `/boot` requires investigation.

**Stop before deployment** on an unexpected root or boot layout. The installer checks a Btrfs subvolume when rendering `/etc/kernel/cmdline` and checks ZFS, device-mapper and md RAID when rendering that file or `mkinitcpio.conf`. The UUID check can fail first. An unresolved device or an empty probe does not certify support. The verifier's layout warning does not block its comparisons. See installer L655–709 and verifier L488–503, L1237–1253.

### 7b. Boot entries, active arguments and parser diagnostics · T3, T4

**Local checks [high]** · Inspect the installed generator, drop-ins, active presets and available space. Identify which entry actually booted. A preset-specific configuration can change what mkinitcpio uses. Check `HOOKS`, `MODULES` and compression against §8e. A file listing alone cannot validate the images. Check each intended `pkgbase` against its kernel, initramfs and loader entry. An obsolete module directory may also contain a `pkgbase`. For 21-1, compare both fallback locations (§4a). A preset with the manager’s override markers needs separate review before regeneration. The recursive inventory shows regular files matched by the manager’s deletion pattern, including backups inside the tree. Store recovery copies outside that tree. The fsck unit journal can omit checks performed in the initramfs.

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

**Check for missing, repeated or conflicting values [high]** · Both `_vsb_entry_options` and `_vrk_cmdline` check presence. An expected token can coexist with a conflicting value or occur twice. This supplemental screen compares all 15 managed arguments, `rw` and the current root UUID. It scans the running command line first and then regular top-level Linux entries on the expected ESP, including fallbacks. The filename filter mirrors V1454. It accepts mixed-case extensions and excludes hidden files and `auto-*`. Repeated `options` lines accumulate. The screen uses GNU awk-compatible record separation to handle [CR, LF and CRLF endings](https://github.com/systemd/systemd/blob/v261/src/boot/efi-string.c#L446-L475). The scan omits values from its diagnostics.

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

**Read the results [medium]** · The generated `/etc/kernel/cmdline` has 17 fields for this root shape. A generator concatenating both full option sources could emit 32 fields, including 15 repeats. Count and inspect the actual entries. A duplicate alone cannot establish which value the kernel used. Extra fields can be legitimate. Older fallback entries can differ deliberately. No entry rows means incomplete evidence. This is a [whitespace-based diagnostic](https://docs.kernel.org/admin-guide/kernel-parameters.html) for this profile's simple arguments. Review quoting, aliases, empty or linked entries and nonstandard layouts separately. The block prints findings and does not set an aggregate pass/fail exit code.

```fish
sudo journalctl --kernel --boot=0 --no-pager --no-hostname --output=short-monotonic | grep -Ei 'unknown (option|parameter|kernel command line)|malformed early option|invalid (option|parameter)|(invalid|too large) for parameter|default domain type|CP RS64 enable'
echo $pipestatus
sudo dmesg | grep -Ei 'default domain type|CP RS64 enable|AMD-Vi|amdxdna'
echo $pipestatus
```

**Classifier [high]** · The grep is for triage. At verifier L2044–2098, `_vrk_param_rejects` looks for the boot marker and can fall back to privileged `dmesg`. It filters multiline records and filesystem option complaints. Recognized kernel diagnostics naming a managed parameter can FAIL. A looser key or quoted-value hit can WARN. Older raw-read `split_lock_detect` listings have special handling. An empty or rotated log leaves boot acceptance unverified. [systemd-analyze](https://man.archlinux.org/man/systemd-analyze.1.en) shows activation durations. Its `blame` output cannot quantify the incremental cost of forced fsck by itself.

### 7c. CPU policies, PCIe, module values and XDNA · T0-2, T0-6, T2-7

**Targets [high]** · Compare every readable CPU policy with `amd-pstate-epp`, `powersave` and EPP `performance`. Check the global status for `active`, preferred cores for `enabled` and boost for `1`. Enumerate the [available AMD P-State attributes](https://docs.kernel.org/admin-guide/pm/amd-pstate.html) separately from the chosen preference. The optional global `dynamic_epp` should read `disabled` where exposed. For G-21 and G-23, absence of a visible control limits testing on that kernel. It cannot establish a CPU feature bit or prove a patch never landed.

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
sudo lspci -Dvv | awk '/^[[:xdigit:]]+:/ {dev=$0} /LnkCtl:.*ASPM/ {print dev; print}'
echo $pipestatus
```

**Interpretation [high]** · The previous capture showed disabled ASPM on the readable links. Compare [lspci](https://man.archlinux.org/man/lspci.8.en) `LnkCtl` with that history. A capability line advertises support only. Expect `[none]` on NVMe namespaces. Idle-state names show exposed states. They do not measure residence time. Keep the vulnerability rows with the G-4 baseline.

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

**Expected in read order [high]** · `-1`, `0`, `N/0`, `N/0`, `Y/1`, `[performance]` in the policy list, `1`, `1` and `0`. Verifier L2152–2174 reads these values. A missing attribute can appear only as a log entry. The managed modprobe file has zero blacklist directives. On the reported `1022:17f0` NPU, look for `Kernel driver in use: amdxdna` and the matching acceleration device. The module list, `iommu=pt` and a nonzero group count each provide partial evidence. None verifies a successful NPU workload. `/dev/ntsync` is a separate interface.

### 7d. Power, sensors, GPU firmware and memory · T0-1, T0-4, A4

**Optional active probe [high]** · Skip all `turbostat` invocations if runtime module activation or a change in the probe’s own cgroup is undesirable. In Linux 7.3.8 the [startup path](https://github.com/gregkh/linux/blob/v7.3.8/tools/power/x86/turbostat/turbostat.c#L11692-L11732) attempts to move the probe into the root cgroup and initializes before returning column names. Even `--list` can reach the [MSR module check](https://github.com/gregkh/linux/blob/v7.3.8/tools/power/x86/turbostat/turbostat.c#L6984-L6994). It may request a module load. A listed column still needs a valid reading.

**Idle [medium]** · Allow the desktop to settle. The 7.158.0 comparison samples were 21.33 and 21.69 W package at 0.13% and 0.24% busy. Inspect the supported [turbostat](https://man.archlinux.org/man/turbostat.8) columns first. Leave unsupported columns unreported. [AMDGPU](https://docs.kernel.org/gpu/amdgpu/thermal.html) reports `power1_average` in microwatts for the SoC, **including the CPU on APUs**. Adding this to package power double-counts overlapping measurements.

```fish
sudo turbostat --list
sudo turbostat --quiet --Summary --interval 5 --num_iterations 12
```

Use the following sensor reads independently of the optional probe.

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

**Under load [medium]** · Use this separate ten-minute G-1 window during a repeatable scene. Sustained near-ceiling readings warrant correlation with clocks, temperatures and frametimes. A wattage alone cannot identify the bottleneck. Keep sensor permissions unchanged.

```fish
sudo turbostat --quiet --Summary --interval 10 --num_iterations 60
```

**Firmware and GPU [high]** · For A4, pair kernel and package versions with both live [MES firmware values](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.c#L800-L801) from the same boot. Capture the card's PCI path so cards cannot be confused. If the attributes are absent, leave A4 open or use the optional [debugfs](https://docs.kernel.org/gpu/amdgpu/debugfs.html) check. No installation timestamp can substitute for this reading.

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

**Optional privileged checks [medium]** · Use only an already mounted debugfs. Check the [graphics ring setting](https://docs.kernel.org/gpu/amdgpu/module-parameters.html), ring file names, driver messages and device identity together for G-24. The existence of `amdgpu_ring_gfx_0.1.0` shows an exposed ring. It cannot show whether a particular game uses it. A missing RS64 message cannot establish a second pipe. Read firmware metadata only, never binary ring contents. Compare the second value, the hexadecimal [firmware version](https://github.com/gregkh/linux/blob/v7.3.8/drivers/gpu/drm/amd/amdgpu/amdgpu_kms.c#L1993-L2007). The first is the feature version.

```fish
if findmnt --mountpoint /sys/kernel/debug --types debugfs
    sudo find /sys/kernel/debug/dri -maxdepth 2 -type f -name 'amdgpu_ring_gfx_*' -print
    sudo find /sys/kernel/debug/dri -maxdepth 2 -type f -name amdgpu_firmware_info -exec grep -HE 'MES(_KIQ)? feature version' '{}' +
end
sudo journalctl --kernel --boot=0 --no-pager | grep -Ei 'CP RS64|Trusted Memory Zone|ring gfx_0\.'
echo $pipestatus
```

For G-2, compare [VRAM and GTT byte counters](https://docs.kernel.org/gpu/amdgpu/driver-misc.html) before and during the scene. Shared memory and mapping limits make a sum of their totals unsuitable as a physical capacity figure. For G-5, `high` is the DPM target. A clock table is only a snapshot.

### 7e. Memory pressure and networking · T0-5, T0-8, G-3, G-8

**Before and after the same interval [high]** · Repeat the first block around the workload. Compare counter deltas within one boot. For [`softnet_stat`](https://github.com/torvalds/linux/blob/master/net/core/net-procfs.c), columns 2 and 3 are hexadecimal drops and time-squeeze counters on the target kernel family. Compare per row with an unchanged online CPU set. The baseline had zero in both columns. Swap counters are system-wide and cumulative. Correlate changes with the devices actually in use and with frame spikes.

```fish
date --iso-8601=seconds
cat /sys/devices/system/cpu/online
awk '{print "row", NR, "cpu_hex", $13, "drop", $2, "time_squeeze", $3}' /proc/net/softnet_stat
grep -E '^(pswpin|pswpout) ' /proc/vmstat
cat /proc/pressure/memory
swapon --show
zramctl
```

**Live policy [high]** · Compare the nine managed keys against §8c. Read `vm.swappiness`, `vm.page-cluster` and the netdev budget separately. Record any [swappiness](https://docs.kernel.org/admin-guide/sysctl/vm.html) differences between the merged sysctl configuration, udev rules and live value. Only the final read describes the current setting.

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

**Network [high]** · Recheck the historic Wi-Fi default route and both Ethernet links before assigning any wireless effect. Use [nmcli](https://man.archlinux.org/man/nmcli.1.en) on connected adapters and [resolvectl](https://man.archlinux.org/man/resolvectl.1.en) for active resolver settings. A DHCP address alone cannot establish what protocol the router uses upstream.

```fish
ip -brief link show
ip -4 route show default
if systemctl is-active --quiet NetworkManager.service
    env LC_ALL=C nmcli --terse --fields TYPE,STATE,DEVICE device status
    for iface in (env LC_ALL=C nmcli --terse --fields TYPE,STATE,DEVICE device status | string match --regex --groups-only '^wifi:connected:(.+)$')
        printf '%s ' "$iface"
        iw dev "$iface" get power_save
    end
end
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

**Expected [high]** · Check `wpa_supplicant`, `wifi.powersave=2` with power save off on the connected adapter, an unmanaged Wi-Fi P2P device where listed, connectivity checking off, retries default 0 and the recorded US regulatory setting. A missing P2P row is informational in verifier L2417–2455. NetworkManager keyfiles should show `600 root:root`. No names or contents are needed for that inventory. Correlate link events with router timestamps. A timeout count alone cannot establish a cause.

### 7f. Firewall, units and recovery · T0-7, T2-8, T4

**Privileged inspection [high]** · [nft --check](https://man.archlinux.org/man/nft.8.en) validates a ruleset without applying it. Retain `--check` because the generated file contains `flush ruleset`. Inspect all live base chains, then the managed table. Keep the full ruleset private. Expect input/forward drop and output accept. Check invalid-drop, established/related accept, loopback, IPv4 ICMP and ICMPv6 in that order. A separate IPv4 echo-request accept matters even when the ICMPv6 line mentions the same type. Other tables or hooks can still affect reachability.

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

The first 11 named units should be persistently masked when installed and inactive. Missing inactive units are informational. A removed unit still running can fail. The final five are enable targets. Check service-specific exceptions in §9, especially nftables oneshot behavior and a missing Bluetooth controller. The total count of system masks may exceed 11.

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

**Recovery [high]** · Check the four boot files and fstab individually. `.ry.bak` is the latest copy, `.ry.orig` the retained original and `.ry.absent` a marker that the regular-file probe did not find a regular file. A dangling link can produce the same marker. Check file type and provenance independently. In verifier L1783–1816, an empty original and accompanying empty backup can represent an originally empty file. Other empty copies warn. A pre-7.309.0 deployment can lack reliable original-state evidence. A directory at a copy path can prevent backup. An earlier sibling can be the only remaining copy. No count or mode demonstrates restorability. The pending-apply ledger records deferred work separately from drift.

**Read the write outcome [high]** · In a local installer log look for `INSTALL_FILE_WRITE_FAIL`, `POSTWRITE_VERIFY_FAIL`, `POSTWRITE_VERIFY_SKIP` and the related `POSTWRITE_RESTORE_` records. Confirm which target and invocation each belongs to. A failed single-file write returns 1 before its post-hook. A recorded restore does not turn that attempt into a successful rebuild. An unverifiable boot file or missing intended entry requires resolution before reboot regardless of exit code.

### 7g. Session and graphics · T1, G-6, G-7, G-9, G-10

**Desktop user only [high]** · Compare the managed files with §8e. Inspect only selected keys from [systemctl show-environment](https://man.archlinux.org/man/systemctl.1). This describes the user manager. A launched game may have inherited older values or per-game overrides. `_vre_envvars` warns for absent expected keys and fails for wrong values, including a present empty value. It does not search for every retired key. Use a fresh session when recording A3.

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

- **Profile [high]** · Expect 12 assignments, including `GSK_RENDERER=gl`, `RADV_PERFTEST=nggc,nircache`, `MANGOHUD_DLSYM=1` and the three Keychron IDs in §8e. No forced present mode or FSR4 key ships here. A variable's presence cannot prove that a driver or HUD consumes it.
- **HUD [high]** · Expect 21 active directives, `cpu_stats` enabled, `cpu_temp` commented, `text_outline=0`, `no_small_font` and `alpha=0.8`. The absence of logging overrides leaves defaults in play. Confirm a usable frametime capture before drawing a performance conclusion.
- **Input and audio [high]** · Check the Xbox libinput rule and four A2DP/BAP roles. Use the A3 Bluetooth row with a connected card and running audio server. A skipped check, missing socket or unreadable profile list leaves headset availability unverified. Avoid a bare `pactl` probe on an idle session because it can start services or create a cookie. Role configuration alone cannot establish a negotiated transport. BlueZ 5.88 accepts [startup overrides](https://github.com/bluez/bluez/blob/5.88/src/main.c#L1622-L1632) and has separate [experimental profile](https://github.com/bluez/bluez/blob/5.88/src/profile.c#L838-L842) and [BAP capability](https://github.com/bluez/bluez/blob/5.88/profiles/audio/bap.c#L4160-L4174) gates. Check the daemon configuration and actual card. V2699–2704 honors inherited, nonempty `PULSE_SERVER` and `PULSE_COOKIE`. A server override can point the probe elsewhere. Inspect locally without disclosing either value.
- **Optional graphics probe [medium]** · Initializing the Vulkan loader may load layers, wake the GPU or create cache state. Run outside idle measurements. Check for RADV on the 8060S. The enumerated devices do not identify the game’s selected device.

```fish
if command --query vulkaninfo
    vulkaninfo --summary | grep -E 'deviceName|driverName|driverInfo'
    echo $pipestatus
else
    echo 'Vulkan device enumeration unavailable'
end
```

### 7h. Version-locked verification · A3

**Assumption [high]** · The two trusted checkouts follow the projects' Quick Start paths under `~/src`. The block stops before either script runs if a source is missing, linked or fails its SHA-256 check. It runs only `--version` on the installer. Run as the desktop user. Never source or pipe either script. [fish --no-config](https://fishshell.com/docs/3.6/cmds/fish.html) skips startup files. In the isolated tests, this also hid stored universal names. Run this block in a normal desktop fish session so its initial checks can see your usual variables. The block tests the pair's reserved names and the session's `regex-easyesc` flag before starting either child. A version response alone precedes this gate. Record that child startup was isolated. The scripts require a regular file, so no executable-bit change is needed with this invocation.

**Side effects [high]** · `sudo -v` may prompt. Both verifier modes normally create `0600` JSONL logs under `~/ry-install/logs/YYYY-MM-DD/` and can create or secure the log tree. Only `--verify` prints normal results, on stderr. No installer deployment or service restart is requested. A comparison against an older deployment measures differences from the new pin. It cannot serve as the new deployment's baseline.

```fish
begin
    set -l installer "$HOME/src/ry-install/ry-install.fish"
    set -l verifier "$HOME/src/ry-verify/ry-verify.fish"
    set -l ih e58b577aafa2ecd48ab529658b0cf9fd5d256a81ad97400f5ddb5c148fcd8cb0
    set -l vh a196ab77c6b7bf100d9bbe4b3a357284e4459748b10b550de042de2beaa086d8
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
| Version | Expect `v7.310.0` twice. The files' digests establish identity. |
| Full verification | 0 can include warnings. 1 includes mismatches or a failed run. 3 means a gate prevented completion. An earlier static failure can retain 1 after a runtime gate fails. |
| Silent check | 0 means no drift detected in its subset. 10 means drift was found, even if a later probe failed. 3 means a gate or incomplete probe without confirmed drift. This mode cannot prompt for sudo. |
| Both | 2 indicates usage or root misuse, with a valid root `--check` returning 3. A source or pipe refusal exits 1 before option parsing. A handled signal can return 128 plus its number. |

**A3 evidence [high]** · Record both section summaries, the Combined line including any startup warnings, the 18 managed comparisons, generation failures, skipped probes, both exit codes and the tested deployment version. A missing summary or failed log write requires a qualification. Compare with a complete run on this pin. The old 295 OK count is historical. [Verifier usage and exits](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/README.md#usage) and verifier L2005–2024, L2852–2874, L2944–3025 define the two modes.

<a id="reference"></a>

## 8. Reference data

[high] The values below came from the [installer](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L597-L653) and [verifier](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L412-L467) at 7.310.0. Both were evaluated separately in fish. §10 defines the fixture, the comparison and the limits of the measurements.

### 8a. Array sizes and validation

The two `_ir_validate_counts` functions use the following literals at I730–758 and V512–536. A number is both the expected and observed length for that script. A dash indicates no corresponding assertion. The installer met each of its 22 assertions and the verifier met its 18 at both pins. Update the applicable `NAME:n` literals whenever array lengths change.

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

The list of destinations totals 18 independently of the per-list checks. Boot files are the first four system destinations. The installer keeps six phases and 18 single-file hook rows in destination order. Those rows use 17 distinct tags. Rows 1 and 3 both use `loader` (I3629–3634). The third row changed in 7.309.0 while all counts stayed fixed. The four cleanup globs include process IDs. The two argument specifications are intentionally different.

| Scope | Members |
|---|---|
| I · `_RY_ARGPARSE_SPEC` | `h/help v/version install-file=+` |
| V · `_RY_ARGPARSE_SPEC` | `--exclusive=verify,check h/help v/version verify check` |
| I and V · `_RY_EPP_LEVELS` | `default performance balance_performance balance_power power` |
| I and V · `_RY_DPM_LEVELS` | `auto low high manual profile_standard profile_min_sclk profile_min_mclk profile_peak perf_determinism` |
| I and V · `_RY_BLUEZ_ROLES` | `hsp_hs hsp_ag hfp_hf hfp_ag a2dp_sink a2dp_source bap_sink bap_source bap_bcast_sink bap_bcast_source asha_sink` |

The last three lists define accepted names. Their lengths are unpinned. Hardware or the installed software may support a different subset. For example, a driver exposing `dynamic` does not make it an accepted profile EPP value. An extra `ENV_VARS` member was rejected in both probes. A value-only error needs a different test.

### 8b. Performance settings and the fifteen review sites

| Global | Value in I and V unless marked | What to establish on the host |
|---|---|---|
| `CPUPOWER_GOVERNOR` | `powersave` | Check each policy's governor, scaling limits and driver. The governor name does not fix CPU frequency. |
| `EPP_PREFERENCE` | `performance` | Read per-policy preferences and available names. A request cannot establish the firmware response. |
| `GPU_DPM_LEVEL` | `high` | Read each AMD card's forced level. Measure frequency and temperature under a fixed load. |
| `EXPECTED_SCALING_DRIVER` | V only · `amd-pstate-epp` | A verifier expectation. This variable sets no policy. |
| `BLACKLIST_AMDXDNA` | `false` | No blacklist directive is generated. Verify binding and availability independently. |

If a future proposal changes the first three settings, review **all 15 sites**. This release changes none of them. The first six are declarations with nearby value-specific comments, the next seven are documentation and the last two record publication.

| Sites | Source | Required review |
|---|---|---|
| 1–2 | I624 and V439 | Governor and the explanation of the CPPC floor |
| 3–4 | I628 and V443 | DPM and the claim about clock behavior |
| 5–6 | I630 and V445 | EPP, accepted values and kernel caveats |
| 7–8 | [Installer README L95–97](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/README.md#L95-L97) | cpupower and udev summaries |
| 9–11 | [Installer README L190–196](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/README.md#L190-L196) | Three service-key rows |
| 12 | Installer README L180 | Governor and EPP explanation |
| 13 | Installer README L255 | `game-performance` note |
| 14–15 | Both companion changelogs | New release entry for each repository |

V's README describes check scope and the expected driver. It does not supply the three settings. Regenerate the cpupower and udev files and inspect `_verify_static_system`, `_vss_udev`, `_vrk_cpu_state` and `_vrk_gpu_state`. The current files are 124 and 851 bytes. A change to I or V alone creates a disagreement even if all lengths still match.

**Size controls [high]** · To check the old arithmetic without applying either change, the fixture replaced the two occurrences of `high` in file 14 with `profile_peak`. The 851-byte file became 867 B. Substituting `performance` for `powersave` in file 12 produced 126 B from 124 B. Neither text-only substitution changes an array length. These controls stay outside the deployment manifest. They establish no performance improvement.

### 8c. Configured values and ownership

The exact spellings and order of all emitted settings appear in §8e. This index covers non-file inputs and details a byte comparison cannot decide.

| Control | Exact inputs and interpretation |
|---|---|
| CPU and disk gates | `EXPECTED_CPU_MATCH` = `Ryzen AI Max`. I critical / warning thresholds are 200 / 500 MiB for boot and 2 / 5 GiB for root. No kernel or Mesa version minimum. |
| Kernel | `KERNEL_PARAMS` has 15 entries. Only the cmdline generator adds `rw` and `root=UUID=…`. The sdboot generator puts the 15 alone into `LINUX_OPTIONS` and writes a separate legacy fallback value. Reconcile both sources, the entries and the booted line. |
| Initramfs | `MODULES` contains `amdgpu`. Empty `BINARIES` and `FILES`. Eleven hooks, zstd and `-3`. I1621–1643 checks eight ordered pairs plus leading base, no duplicates and trailing fsck when present. It emits an error **count**. Hook existence is a separate check. |
| Runtime policy | Both use `RESOLVED_MDNS`, `RESOLVED_LLMNR`, `NM_DISPATCHER_LOGLEVELMAX`, `COUNTRY`, `LOGIND_IGNORE_KEYS`, `NM_WIFI_BACKEND`, `NM_WIFI_POWERSAVE`, `NM_LOG_LEVEL`, `CPUPOWER_GOVERNOR`, `BT_AUTO_ENABLE`, `BT_FAST_CONNECTABLE`, `BT_RECONNECT_ATTEMPTS`, `WP_BLUEZ_ROLES`, `GPU_DPM_LEVEL`, `EPP_PREFERENCE` and `BLACKLIST_AMDXDNA`. V adds the expected driver. |
| Network | `COUNTRY=US` is a profile assumption. Confirm the actual jurisdiction. Wi-Fi powersave 2 requests disabled. Connection profiles and the effective driver setting remain separate. The resolver drop-in changes only multicast and local name resolution. |
| Audio | `WP_BLUEZ_ROLES` selects four A2DP/BAP roles. HFP/HSP are omitted. Actual LE Audio availability also depends on separate settings and peer support. A user policy to keep it off is not an enforcement check. |
| Input | The libinput rule matches the device name. The SDL value lists three vendor/product pairs. A direct reader, Steam Input or a launcher can bypass these mechanisms. |
| HUD and environment | 21 active display directives and 12 assignments. Count noncomment lines. V compares the user manager and files. Check the title process separately before interpreting cache, HUD or Proton behavior. |
| Sysctl | Nine `key=value` members render with spaces around the equals sign. The vendor and the profile both set `kernel.nmi_watchdog=0`. The profile adds the two watermark settings. A name missing from this file may have another writer. |
| Filesystem | A separate fstab edit targets ext4 options `noatime,lazytime,commit=10`. No fstab is generated among the 18 bodies. Validate the mounted options separately. |

**Package and unit sets [high]** · Entries are in source order. They describe intent. Presence, dependency resolution and each unit's live state are distinct checks.

- **`PKGS_ADD`** (18) · `nvme-cli`, `cachyos-gaming-meta`, `cachyos-gaming-applications`, `cachyos-benchmarker`, `lib32-mesa`, `mkinitcpio-firmware`, `fd`, `sd`, `dust`, `procs`, `bottom`, `htop`, `lm_sensors`, `rtkit`, `realtime-privileges`, `pipewire-jack`, `nftables`, `pacman-contrib`
- **`EXPECTED_VULKAN_PKGS`** (2) · `vulkan-radeon`, `lib32-vulkan-radeon`
- **`PKGS_DEL`** (9) · `plymouth`, `cachyos-plymouth-bootanimation`, `cachyos-plymouth-theme`, `breeze-plymouth`, `plymouth-kcm`, `micro`, `cachyos-micro-settings`, `cachy-update`, `kdeconnect`
- **`MASK`** (11) · `ananicy-cpp.service`, `power-profiles-daemon.service`, `NetworkManager-wait-online.service`, `avahi-daemon.service`, `avahi-daemon.socket`, `ufw.service`, `sleep.target`, `suspend.target`, `hibernate.target`, `hybrid-sleep.target`, `suspend-then-hibernate.target`
- **`EXPECTED_SERVICES`** (5) · `fstrim.timer`, `NetworkManager.service`, `cpupower.service`, `nftables.service`, `bluetooth.service`
- **`_RY_PKG_MANAGED_SERVICES`** (1) · `NetworkManager.service`

Neither `bluez` nor `cpupower` is an explicit add target. I's documentation expects them as prerequisites. Check package availability in the enabled repositories, including multilib. An exact package name is different from a virtual provider. Do not assume all names resolved merely because a previous install succeeded.

**Vendor comparison [high]** · The captured 1:1.4.9-1 payload gives the following values. This is a reference table, never a suggested drop-in.

| Input | Values or rule |
|---|---|
| `70-cachyos-settings.conf` · memory | `vm.swappiness=100`, `vm.vfs_cache_pressure=50`, `vm.dirty_ratio=10`, `vm.page-cluster=0`, `vm.dirty_background_ratio=3` |
| Same · kernel | `kernel.nmi_watchdog=0`, `kernel.unprivileged_userns_clone=1`, `kernel.printk=3 3 3 3`, `kernel.kptr_restrict=2`, `kernel.sysrq=1` |
| Same · network and files | `net.core.netdev_max_backlog=4096` and `fs.file-max=2097152` |
| `zram-generator.conf` | zram0, zstd, size expression `ram`, priority 100, type swap |
| `30-zram.rules` | A change event for initialized zram0 requests swappiness 150 and disables zswap. Later writes can supersede it. |
| `60-ioschedulers.rules` | The vendor already selects `none` for matching nonrotational NVMe. The profile's device match differs. Check the bracketed live scheduler. |

### 8d. Generated sizes and SHA-256

[high] Same fixture UUID throughout. Sizes include the final LF. Prefixes below identify the current bodies. The audit evidence includes full old and new hashes. A different real root UUID normally changes the cmdline hash.

| # | Destination | 7.302.0 B | 7.310.0 B | Δ B | SHA-256 prefix |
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
| 11 | `/etc/nftables.conf` | 1038 | 1049 | +11 | `c44f28dec8a411b1` |
| 12 | `/etc/default/cpupower-service.conf` | 124 | 124 | 0 | `e97fc4ed038af6fa` |
| 13 | `/etc/sysctl.d/95-ry-overrides.conf` | 411 | 411 | 0 | `ea7b5203a88c4a77` |
| 14 | `/etc/udev/rules.d/99-ry-perf.rules` | 833 | 851 | +18 | `3625dee195c65c6f` |
| 15 | `/etc/modprobe.d/60-ry-modules.conf` | 167 | 167 | 0 | `807a12d985a6655c` |
| 16 | `~/.config/environment.d/10-environment.conf` | 428 | 428 | 0 | `b681ef7a26c32bef` |
| 17 | `~/.config/MangoHud/MangoHud.conf` | 521 | 521 | 0 | `a2451dbb7b31d044` |
| 18 | `~/.config/wireplumber/wireplumber.conf.d/51-ry-bluez-roles.conf` | 262 | 262 | 0 | `3247be3f5eee75a8` |
| | **All files** | **6,229** | **6,258** | **+29** | See §10 |

### 8e. All 18 generated bodies

**Reference only.** These blocks preserve the pinned comments and exact bytes, including text that §5 qualifies. The UUID is synthetic. The firewall body contains `flush ruleset`. Do not run a block or copy it onto the machine. Read the hash and the matching destination together.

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

#### 11 · `/etc/nftables.conf` · 1,049 B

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
        # ICMPv6: NDP, MLD, and error/PMTUD types (RFC 4890 host minimum); live on a boot without ipv6.disable=1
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

[high] These classes describe what persists after a successful deployment. They are independent of the T0–T5 action tiers in §2. A file can be correct while a running process or the boot image still uses an old value.

| Class | Change | What the next deployment does | What ry-verify can establish |
|---|---|---|---|
| 1 | Change a value in an existing generated file | Replaces the complete file when its content differs. Unchanged bytes can still lead to mode or owner repair. | Both modes compare the managed text and size. Only `--verify` runs the detailed assertions in §9. |
| 1 | Change a shared array, scalar or generator | Requires matching source edits in both repositories. Update each applicable count literal in §8a and recompute §§8d–e. | Each script checks its **own** counts. Neither compares the two repositories. Same-length value changes can pass both count checks. |
| 1 | Add a destination | Coordinate both destination lists, their count literals and `_RY_MANAGED_FILE_COUNT`, both generators, install validation and the install-only ordered post-hook list. Review boot, backup and restart sets. | Generic content checks follow the destination lists. A diagnosis specific to one key or a live readback requires an explicit check. |
| 1 → 3 | Change `KERNEL_PARAMS` | Rewrites two source files. The entries need regeneration and the running kernel needs a subsequent boot. A one-file run updates only one source. | Presence in the two files, non-fallback Linux entries and the running command line are distinct checks. Duplicated or conflicting tokens can coexist with every expected token. |
| 2 | Remove a unit from `MASK` | Leaves an existing mask in place. | `_vssv_orphan_masks` gives INFO for matching administrator masks. Both modes can log `MASK_ORPHAN`. Vendor masks and selected aliases are filtered. |
| 2 | Leave an old `60-ry-*.conf` in modprobe.d | Keeps the extra file. | `_vss_modprobe` warns. Both modes can log `MODPROBE_STALE_DROPIN`. |
| 2 | Retire a managed path | Stops writing it. No automatic deletion. | `_vsc_strays` reports candidates beside **remaining** managed paths. A retired sole path, or an unrelated name in a shared directory, can escape the scan. Check the old path directly. |
| 2 | External boot-manager or mkinitcpio overrides | Leaves the other files intact. | `--verify` can log `SDBOOT_DROPIN_PRESENT`, `MKINITCPIO_DROPIN_PRESENT` or `MKINITCPIO_PRESET_CONFIG`. Explicit use of the main mkinitcpio config alone is INFO. An alternative config is WARN. |
| 2 | Another WirePlumber role setter or property override | Leaves it intact. Lists can merge and a later property override can replace the managed list. | `_vsu_wireplumber` warns per candidate and logs `WP_ROLES_SWEEP`. The scan covers fixed paths. The result is conditional on the actual search path and readability. |
| 3 | Drop a package from either package list, or remove a service from `EXPECTED_SERVICES` | Does not reverse an earlier install, removal, conflict swap, enable or start. | No historical inventory is reconciled. Current required names are checked. A listed removal still present is WARN. |
| 3 | Add, change or drop an environment variable | Updates the file. The user manager may reload it. A running client can keep its inherited values. | `_vre_envvars` checks currently declared names in the user manager. Missing is WARN, different is FAIL and a removed name is no longer queried. No per-game environment is read. |
| 3 | Edit any of the 11 non-boot system files or 3 user files by hand | Can replace the edited bytes without a recovery copy. | A pre-deploy comparison can expose drift. After overwrite, the old bytes cannot be recovered by verification. |
| 3 | Delete a key from a sysctl or udev generator | Removes it from the managed file. An already applied setting may persist until another writer, a device event or a reboot. | A removed key has no automatic reverse check. Inspect the live value and other sources before closing a finding. |

Class 2 observations alone do not set exit 10. They can coexist with actual drift. `--check` records the mask and modprobe findings when their probes run. It does not run the boot override, preset, stray-file or WirePlumber sweeps. The old soft-mixer drop-in is an example of a retired path. A historical `jack2` removal or conflict swap is a separate package-history question.

**Apply boundaries.** [high] See [install L3356–3479](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L3356-L3479) and [install L3629–3985](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L3629-L3985). The following describes the single-file hooks. A full install has its own sequence.

| Target | Hook behavior on changed content | Limit to check |
|---|---|---|
| Four boot files | A successful file step dispatches the boot hook even on unchanged bytes. Of the four single-file targets, only mkinitcpio.conf requests a direct image rebuild. A failed file step skips the hook. | Check the gate, both sources and every intended entry. A marked preset can trigger an indirect image rebuild in the manager (§4a). |
| resolved, logind, dispatcher, NetworkManager | Restarts resolved, reports when logind settings apply, reloads system unit definitions for the dispatcher and attempts a NetworkManager restart unless deferred. | Wi-Fi route detection relies on `ip` and a route heuristic. Verify connectivity locally. |
| Regulatory domain, BlueZ, cpupower, nftables | Attempts the domain change, tries a Bluetooth restart, restarts cpupower and validates then restarts nftables as applicable. | Missing tools, disabled units, failed service operations or deferred work can leave file and live state different. |
| sysctl, udev | Loads system-wide sysctl configuration. The udev path can reload rules and retrigger block and CPU devices. | Other sysctl files participate. The trigger does not replay DRM or input device addition. |
| modprobe | Prints guidance only. | The shipped file contains comments only. If policy changes later, the `modconf` hook can carry the old file in an existing image. Treat early loading separately. |
| Environment, MangoHud, WirePlumber | Reloads the user manager and tries PowerDevil again, reports next application launch for the HUD, and tries to restart WirePlumber. | Existing clients may need relaunch. The manager environment is separate from the environment Steam already inherited. |

**Conditional correction.** [high] The statement in `_post_modprobe` at install L3984 that no rebuild is needed is too broad. The [mkinitcpio hook list](https://wiki.archlinux.org/title/mkinitcpio#Hook_list) includes modprobe configuration in `modconf`. A future edit intended for early userspace must also reach the image. A file listing proves inclusion only. Neither verifier mode compares the embedded copy. This is a documentation correction with no change to `BLACKLIST_AMDXDNA=false`, either generator, counts or byte anchors. See also [lsinitcpio(1)](https://man.archlinux.org/man/lsinitcpio.1.en) and [environment.d(5)](https://man.archlinux.org/man/environment.d.5.en), checked 2026-12-13.

The installer records outstanding applies under `~/ry-install/pending-apply`, stamped with the boot ID. Its four paths correspond to resolved, NetworkManager, environment.d and WirePlumber. A following full run can retry on the same boot. Finalize normally clears the marker even if an operation is left to login or reboot. It retains a deferred Wi-Fi NetworkManager restart. A stale boot marker is ignored. This file neither certifies success nor triggers drift.

### 8g. Gates, exits and recovery

**Startup and mode selection.** [high] The line numbers below refer to [ry-install.fish](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish) and [ry-verify.fish](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish) at 7.310.0. Both guard against sourcing and piping at L5. Run a regular file as a normal user. Help and version precede the root-usage check, but follow that entry guard. Both check fish ≥3.6 with `regex-easyesc`, clear inherited internal globals and reject colliding internal universal names.

| Check | ry-install | ry-verify |
|---|---|---|
| Arguments | Running without arguments starts an unattended, system-changing install. `--install-file` takes one absolute managed path. Invalid or repeated targets are usage errors before the CPU gate. | Default is `--verify`. `--check` is exclusive. Neither script has a report option or accepts positionals. Use full spellings. |
| Explicit startup command checks | `id true test timeout find stat date` plus capability tests including a temporary rename in `/tmp` (L111–195). | `id true test find stat date findmnt` plus capability tests including a temporary rename inside the log tree (L119–242). |
| Root UUID | Required for full install and the cmdline target (L655–679). Other single targets can continue. | Unknown UUID stops `--check` with 3. `--verify` warns and uses the limited fallback in §9 (L469–487). |
| Root layout | See below. Runs before the CPU comparison. | `--verify` warns on detected unsupported layouts. `--check` omits that warning probe (L488–503, L600). |
| CPU | Case-insensitive substring `Ryzen AI Max`. Unreadable or different model normally exits 3 in both install modes (L831–868). | Same match. Full verification warns and continues. The silent check normally exits 3 (L601–632). |
| Privilege | Full install and system targets use sudo. Interactive refresh requires both stdin and stderr to be terminals. A user-file target needs no sudo. | Full verification checks sudo at each section boundary. It can prompt with terminals on both stdin and stderr. Silent mode only probes the cache. |
| Lock | Both modes take `~/ry-install/.lock` after initialization. PID, boot ID, start time and claim checks govern reclamation (L291–412, L4096–4100). | No deployment lock. A simultaneous install can yield observations from different stages. |

`RY_INSTALL_SKIP_HARDWARE_CHECK=1` bypasses only the CPU decision. It does not change the root or boot requirements. `NO_COLOR` must be nonempty to disable color. `TERM=dumb` also disables it. Profile values are embedded. The install-only `RY_RUN_TIMEOUT` controls wrapped commands (L1381–1402, L1447–1501). Its default is 3,600 s, zero disables it and the long operations have a 7,200 s minimum when enabled. Pacman receives INT with a 600 s grace, other commands TERM with 10 s. When sudo is the wrapper, a final KILL of sudo does not establish that every child has stopped. The installer checks `/var/lib/pacman/db.lck` before proceeding and at retry points (I2183, I2372–2403). On a custom database path compare `pacman-conf DBPath` with that default separately. The verifier’s database discovery does not redirect these installer probes.

**Root and boot boundaries.** [high] [Install L680–709](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L680-L709) tests detected layouts, without an ext4-only allowlist.

| Requested operation | Btrfs where FSROOT is known and differs from `/` | ZFS, resolved dm or md device | Direct image build |
|---|---|---|---|
| Full deploy | Refuse | Refuse | Yes, if boot gates pass |
| Cmdline alone | Refuse | Refuse | No |
| mkinitcpio.conf alone | No subvolume-specific refusal | Refuse | Yes |
| loader.conf or sdboot-manage.conf alone | Layout check skipped | Layout check skipped | No direct image build. The hook can still regenerate entries |
| Other single file | Layout check skipped | Layout check skipped | No |

An unresolved source can evade this particular check. For dm/md the code requires a `/dev/` source, optional `realpath` and a resolved name beginning with `/dev/dm-` or `/dev/md`. It does not walk the whole storage stack. Confirm the layout independently before a boot change. The script uses [findmnt(8)](https://man.archlinux.org/man/findmnt.8.en) with `--nofsroot` for that device-name read. An unsupported layout remains unsuitable even if a single-file path reaches its hook.

**Validation.** [high] See install L730–878 and L3635–3649, verify L512–642.

1. Both call `_ir_validate_counts` (22 install, 18 verify), `_ir_validate_keys` and `_ir_validate_sets`. Both also check the independent managed total of 18. Field checks include the three NetworkManager words, letters-only logind key names and the verify-only driver word. These constrain spelling without proving a daemon accepts every possible value.
2. With `BLACKLIST_AMDXDNA=false`, either exact token `amd_iommu=off` or `iommu=off` is refused. Neither ships. Absence of `ipv6.disable=1` with managed nftables generates a warning. Neither check measures the running kernel.
3. The forbidden intersections in both files are `PKGS_ADD` or `EXPECTED_VULKAN_PKGS` against `PKGS_DEL`, and `EXPECTED_SERVICES` against `MASK`. Install also checks `_RY_PKG_MANAGED_SERVICES` against `MASK`. These exact-name checks do not resolve package conflicts or aliases.
4. Install alone calls `_ir_validate_post_hooks` and `_ir_validate_change_keys`. It checks handler existence and the ordered 18-entry mirror, the four paths that drive restarts and membership of each critical file in the system list. Both scripts reject a backup target under sysctl.d or environment.d and a package name beginning with a dash.
5. The full install additionally runs `_ry_check_deps` (L1503–1516). Its **42 required** commands include `sync`. The **seven optional** commands are `modinfo pgrep tput ping realpath ip kill`. GNU df output and systemd ≥250 are checked here. The helper returns 1 on failure and its caller turns that into process exit 3. Verification has no matching full dependency phase.
6. Full preflight checks disk capacity, ESP at `/boot` without XBOOTLDR, the pacman lock, connectivity and embedded formats. Time sync is advisory. The four single boot targets run dependency and ESP gates. Only the mkinitcpio target also runs the hook, module and space checks (install L3673–3718). The installer owns HOOKS ordering. Module availability checks use installed kernels with pkgbase files and otherwise fall back to the running kernel. Missing modinfo skips that probe with a warning (install L1660–1681).

**Execution.** The six install phases are Preflight → Packages → Configuration → Services → Boot → Finalize. Services handles fstab, resolved, removals, masks, enables and regulatory domain in order (L3055–3065). The package step seeds mkinitcpio.conf and has its own temporary snapshot and rollback path. The installer may still mark already present `PKGS_ADD` packages explicit after a failed upgrade (I2424–2441). A package failure can leave Configuration and Services running. A failed seed rollback skips both phases (I3492–3514). Inspect each phase before inferring what changed. Boot includes image and entry checks. A boot-critical result skips Finalize (L3607–3626). Individual renames are atomic. The six phases do not form a single rollback transaction.

**Inventory edge case.** [high] The normal missing-only package targeting assumes a readable local inventory. At install L2474 a failed query treats the two Vulkan names as present for candidate selection. At L2378 a separate failed query treats the candidate list as missing. L2444–2454 checks the selected list after the transaction. The verifier independently checks both Vulkan names and retries with a resolved database path (L1669–1677). If an inventory read fails, resolve it before relying on hold preservation. This is a conditional source finding. No local downgrade or package loss was observed.

| Exit | Interpretation |
|---|---|
| 0 | Success, possibly with warnings. In `--check` the subset reported no drift. |
| 1 | Ordinary install failure, **including a failed single-file boot write or readback**, full verification failure including a generator failure, rejected source or pipe, or failed help/version output. |
| 2 | Usage error or root misuse, except for a valid root `--check`. |
| 3 | Preflight refusal or inconclusive check before drift. Includes a valid root `--check`, unusable state paths, a symlinked install lock directory and lock creation failures. |
| 4 | Install only. A boot-critical operation failed, was blocked, or failed sanity checks. **Do not reboot until resolved.** |
| 5 | Install only. Lock held, being reclaimed or ambiguous. Inspect ownership before any intervention. |
| 10 | Only `ry-verify --check`. Confirmed drift wins over a later inconclusive probe. |
| 128 + signal number | Handled signals include HUP 129, INT 130, ABRT 134 and TERM 143. An interrupted package or boot phase needs inspection. |

The two scripts declare 14 distinct exit constants including internal returns (13 install, 10 verify). Both use 11–14 for generator conditions and 250 for misuse of `_as`. Install adds 251 and 255 for `_run` conditions. These are internal, outside the process-exit table. The source guard runs before ordinary argument handling. A silent bootstrap failure can predate log creation.

**Boot stop condition [high]** · In `--install-file` a mismatch or failed readback can cause `_awf_postwrite_verify_restore` to return 1 whether the restore succeeds, fails or has no eligible copy. The [file writer](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L2098-L2108) propagates that failure. The [single-file path](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L3700-L3717) returns 1 before dispatch, so the boot gate, rebuild and sanity checks may never run. A failure after entering the [boot hook](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L3740-L3752) can instead return 4. Resolve any `POSTWRITE_VERIFY_FAIL` or uncertain restoration before reboot. A `POSTWRITE_VERIFY_SKIP` leaves the result unverified even on success.

**Recovery copies.** [high] [Install L1949–2050](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L1949-L2050), [L2091–2109](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L2091-L2109) and [L2604–2677](https://github.com/ryanmusante/ry-install/blob/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8/ry-install.fish#L2604-L2677) distinguish three cases.

| Scope | Before replacement | After replacement |
|---|---|---|
| Four boot files | Best-effort first and rolling copies for existing regular files. An originally absent file can get an absence marker. | Compare regenerated text and byte length. A mismatch or unreadable file can trigger restoration from a copy made **this run**. A failed generator rerun or lost sudo can skip verification with a warning. |
| `/etc/fstab` | Separate ext4 transformation. Preserves mode and POSIX ACL through the mode copy, restores owner, runs `findmnt --verify` on the candidate, tolerates identified pre-existing errors and attempts the same backup procedure. | Sync and atomic rename. No boot-file post-write restore. A symlink requiring rewrite fails. An already conforming symlink needs no rewrite. |
| Remaining 14 destinations | No routine original or rolling backup. | Future drift can be detected. Prior content is lost unless independently preserved. |

Since 7.309.0 the backup directory is used for both the first copy and the rolling copy. It is `~/ry-install/backups/` with slash-encoded names such as `_etc_fstab.ry.bak`. The seed order for `.ry.orig` is legacy sibling original, legacy sibling backup, earlier central backup, then current file. Eligible earlier copies must be nonempty regular files and not symlinks. The first successful original is retained. An existing `.ry.absent` prevents writing an original. A copy or marker failure can leave the rewrite in place without a reliable recovery source. A pre-7.309.0 creation can therefore be mistaken for an original on a later run. Check provenance before restoring.

**Path type matters [high]** · I1957–1979 can mark a destination absent if the regular-file test fails, sudo still works and there is no blocking copy. A dangling symlink is one such case. I2128 treats a managed symlink as a replacement candidate. V1787–1791 follows links to regular backup files, ignores dangling links in those tests and flags real directories at copy names. Inspect the link and target independently. A marker alone does not establish that the path never existed or that deletion is appropriate.

Temporary copies are flushed before rename. A failure to sync the parent afterward is logged as `FSYNC_DIR_FAIL`. [Verify L1783–1816](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L1783-L1816) counts recovery files. No copies, absence markers and an empty original are informational. An empty rolling copy alongside an empty original is tolerated. Other empty copies or directories at backup names warn. Legacy siblings are listed. The sweep cannot establish completeness, original provenance or bootability.

**Read-only cross-checks.** Use a normal account on the target. Check the table against the mounted source, the package inventory and any recovery copies. An empty directory listing is insufficient evidence that no prior rewrite occurred.

```fish
findmnt --noheadings --output SOURCE,FSTYPE,FSROOT,UUID /
lsblk --output NAME,TYPE,FSTYPE,MOUNTPOINTS
pacman -Qq >/dev/null
printf 'pacman inventory exit %s\n' $status
if test -d "$HOME/ry-install/backups"
    find "$HOME/ry-install/backups" -maxdepth 1 -printf '%y %m %u:%g %s %f\n'
end
```

Both modes of each tool normally log to `~/ry-install/logs/YYYY-MM-DD/MODE-YYYYMMDD-HHMMSS±ZZZZ-PID.jsonl` at 0600. Files may be absent on early exits, incomplete after write failures or retain a preflight name on rename failure. Help and version use stdout. Progress, diagnostics and summaries use stderr. The valid silent probe suppresses its own routine output. Fish can emit startup diagnostics independently.

<a id="coverage"></a>

## 9. What ry-verify checks

[high] The two modes answer different questions. **Use `--verify` to establish A3 after a matching deploy, reboot and graphical login.** A clean `--check` establishes only that its narrower probes found no drift. Neither mode establishes a performance improvement, firmware revision, power limit or successful recovery.

All line references here use the [7.310.0 verifier](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish). Of 199 source functions, **83** fall under the same naming convention as the previous edition. Twelve start with `_verify_` (seven static groups, four runtime groups and one summary). The other 71 break down as follows.

| Helper prefix | Count | Helper prefix | Count | Helper prefix | Count |
|---|---:|---|---:|---|---:|
| `_vsb_` | 13 | `_vss_` | 9 | `_vsu_` | 1 |
| `_vsp_` | 3 | `_vssv_` | 1 | `_vsc_` | 5 |
| `_vmh_` | 1 | `_vrk_` | 5 | `_vrkm_` | 6 |
| `_vrsv_` | 13 | `_vre_` | 8 | `_vrs_` | 5 |
| `_vpd_` | 1 | | | | |

The same count was 80 at 7.302.0. The three additions inside this convention are `_vre_swap`, `_vrsv_live_conf` and `_vrsv_wifi_powersave`. Three other additions are `_bus_prop`, `_ir_warn_root_layout` and `_dc_own_kids`. No previous function name disappeared. The count excludes, among others, mode drivers, `_vt_reset`, `_vt_fold`, generic check helpers and silent-mode functions. A function count is neither a check count nor the number of expected OK rows.

### 9a. Full static checks

[`_ry_verify_static`, L1865–1873](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L1865-L1873) checks the sudo cache, resets the section counters and runs the groups in this order. An ordinary missing expected value is a FAIL unless a different outcome is indicated. Read errors, missing tools and lost sudo have their own branches.

| Group | Responsible code | Evidence and limits |
|---|---|---|
| `_verify_static_boot` L1237–1475 | `_vsb_loader` → `_vsb_esp_layout`, `_vsb_sdboot`, `_vsb_cmdline` | ESP layout and four loader keys. Last matching `LINUX_OPTIONS` assignment, which must be properly quoted, with a warning on duplicates, the fallback setting and four management keys. The cmdline file must carry the 15 tokens, `rw` and the exact detected `root=UUID=…`. If the UUID is unknown it still requires a nonempty UUID field. |
| Boot overrides | `_vsb_sdboot_dropins`, `_vsb_mkinitcpio_dropins` → `_vsb_dropins`, `_vsb_preset_configs` | Warns on discovered overrides. For recognized `PRESETS`, checks each selected preset's config before `ALL_config`. It also recognizes exports. If it cannot identify a preset list it examines all captured config assignments. This is a text scan, without evaluating arbitrary preset code. |
| Initramfs configuration | `_vsb_mkinitcpio`, `_ry_mkinitcpio_array`, `_vsb_mki_unread` | Checks module and hook tokens, empty BINARIES and FILES, compression and options. Joins supported continuations. The live file is the input. The built image is not unpacked. |
| Entry generation | `_vsb_entries` → `_vsb_entry_options`, `_vsb_entry_images` | Enumerates regular BLS configuration files excluding hidden and auto entries. The options check needs at least one candidate. It joins options lines and requires all 15 tokens in each readable non-fallback Linux entry. It skips the case-sensitive suffix `-fallback.conf`. The separate image check includes fallbacks, checks the last nonempty `linux` value and all captured `initrd` values, rejects `..` path components, checks symlink escapes when `realpath` is available and tests for nonempty regular files. It cannot prove image validity or the next selected entry. |
| `_verify_static_system` L1478–1566 | Inline resolved and cpupower, `_vss_logind`, `_vss_nmdispatch`, `_vss_nm` | Checks mDNS and LLMNR, governor, eight ignored keys and dispatcher log maximum. The seven NetworkManager checks cover default retries, backend, P2P match, P2P management, power save, log level and connectivity checking. |
| System and device policy | `_vss_regdom`, `_vss_bluetooth`, `_vss_sysctl`, `_vss_udev`, `_vss_modprobe` | First COUNTRY assignment, three BlueZ settings and nine sysctls. Five checks cover four udev rules (NVMe, EPP, DPM and its card scope, Xbox ignore). The blacklist assertion activates only with `BLACKLIST_AMDXDNA=true`. The stale-file scan is separate. |
| Firewall | `_vss_nft` L1534–1546 | Ten text checks cover flush, table, three policies, invalid traffic, established/related, loopback and IPv4/IPv6 ICMP. They do not evaluate actual packet traversal. A missing expected line fails. |
| `_verify_static_user` L1569–1604 | Inline environment and HUD, `_vsu_wireplumber` | Iterates 12 environment assignments. Compares a separate list of 21 HUD literals. A new directive therefore requires both generators and this literal list. Checks the BlueZ properties block and the line built from four roles. Surveys the first matching main file and drop-ins deduplicated by filename across five search roots. |
| `_verify_static_packages` L1607–1678 | `_vsp_required`, `_vsp_removed`, `_vsp_pacman_conf` | Checks names, without a version or provider guarantee. Missing required or Vulkan package is FAIL. A removal still present is WARN. Reports IgnorePkg and ParallelDownloads. On a failed inventory read it can obtain DBPath with privileged pacman-conf and retry pacman unprivileged. An unavailable inventory can skip the package assertions with WARN. |
| `_verify_static_services` L1679–1700 | Inline masks, `_vssv_orphan_masks` | Checks the 11 declared file states for persistent masking. An absent unit is INFO, unavailable state WARN. The reverse scan finds literal administrator links to `/dev/null` under /etc or /run and filters aliases of declared masks. |
| `_verify_static_syntax` L1701–1713 | `_ry_validate_mkinitcpio_hooks` → `_vmh_existence_only`, plus `_vsb_mki_unread` | Looks for live hook implementations. Empty HOOKS fails. An unparsed HOOKS assignment warns here. Only ry-install runs `_vmh_order_checks`. Any textual change to the managed config can still fail the content comparison. |
| `_verify_static_checksum` L1716–1864 | `_vsc_check_one` → `_vsc_uuid_fallback`, `_vsc_mismatch`, followed by `_vsc_backups` and `_vsc_strays` | Compares system and user destinations, then surveys copies and neighboring files. See §8f–g for filters, severities and limits. |

**Content comparison.** [high] The section title says checksum. The actual equality test at [L1716–1779](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L1716-L1779) compares captured strings with trailing newlines retained, then checks byte length against `stat`. It rejects destination symlinks. Missing or unreadable files fail. The reader accepts only regular files. A generator error can count as GEN_FAIL. A sudo lapse can skip the remaining system files with a warning while user-file comparisons continue.

- SHA-256 is computed for mismatch diagnostics. It hashes the captured strings. An added NUL suffix can leave both reported hashes identical while the size check still fails. Use a direct file hash when collecting external evidence.
- If the real root UUID cannot be read, the fallback can borrow one from the installed cmdline and compare everything else. A match leaves that UUID unverified. If the installed file also lacks a UUID this comparison warns and skips. The separate static token test can still fail.
- An unasserted literal can still be exposed by a changed managed file. A changed **external** override, incorrect generated default, stale boot image or old application environment needs separate evidence. Identical generators cannot establish that a shared default is correct.

### 9b. Runtime checks and kernel readbacks

[`_ry_verify_runtime`, L2844–2851](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L2844-L2851) checks sudo again. A usable file, a recognized parameter and a running setting are different evidence.

**Kernel command line.** `_verify_runtime_kparams` (L2027–2245) calls `_vrk_cmdline`, `_vrk_param_rejects`, `_vrk_gpu_state`, `_vrk_cpu_state` and `_vrk_module_state`.

| Evidence | Source | What can fail |
|---|---|---|
| Presence | `_vrk_cmdline` | Missing token or missing `rw`. The word “active” in the output denotes a text match. Unreadable cmdline warns. There is no unique-key, last-writer or live root UUID comparison here. |
| Parser evidence | `_vrk_param_rejects` L2044–2098 | Reads this boot's kernel journal with dmesg fallback. Requires recognized, single-record rejection forms for FAIL. A looser name, module or quoted-value match can WARN. An unreadable log or absent boot marker weakens coverage. See `KPARAM_REJECT_LINE`, `KPARAM_REJECTED`, `KPARAM_REJECT_VALUE_MATCH` and `KPARAM_REJECT_SCAN_PARTIAL`. |
| Raw-read exception | Same parser | An older-kernel unknown-parameter list containing `split_lock_detect` can yield `KPARAM_RAW_READ` INFO. Other words in that list are still considered. The scan filters filesystem-style complaints. Silence does not prove that every option took effect. |
| Four exact module values | `_vrkm_module_params` → `_vrkm_param_assert` | `usbcore.autosuspend=-1`, `nvme_core.default_ps_max_latency_us=0`, `ipv6.disable=1` and `processor.max_cstate=1`. Checks the parameter values. No per-device power-state or idle-residency measurement. |
| Three boolean module values | Same dispatch | `zswap.enabled=0` and `btusb.enable_autosuspend=n` accept N or 0. `mt7925e.disable_aspm=1` accepts Y or 1. |
| One selected policy | Same dispatch | `pcie_aspm.policy=performance` looks for a bracketed selection. This cannot establish the negotiated state of each PCIe link. |
| Watchdog | `_vrkm_module_params` L2173 | `nowatchdog` expects zero in `/proc/sys/kernel/watchdog`. The independent `kernel.nmi_watchdog` check belongs to the sysctl loop. |
| AMD P-State | `_vrk_cpu_state` L2142 | Compares `amd_pstate/status` to the value from `KERNEL_PARAMS`. Both this path and the module loop call `_vrkm_kp_value`, which takes the first configured value for a key. |

The parser plus the module/watchdog and AMD P-State paths are the three kernel-parameter checks beyond presence. The latter two target **10 of 15** shipped tokens. The five without dedicated state readbacks are `fsck.mode`, `fsck.repair`, `iommu`, `quiet` and `split_lock_detect`. The boot log can still provide independent evidence. In [L1018–1037](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L1018-L1037), an absent sysfs/proc path yields only a `CHECK_SYSFS_ABSENT` log record. An unreadable node can warn. A readable mismatch fails. Count actual observations before claiming coverage.

- `_vrk_gpu_state` compares every discovered DPM selector against `high`. No selectors or an unreadable selector can warn. There is no per-card completeness check. It does not read clocks, wattage or temperatures.
- `_vrk_cpu_state` compares readable per-CPU cpufreq paths for driver, governor and EPP. Check the numerator and denominator. Shared policies can appear more than once and missing attributes can be skipped. Prefcore, dynamic EPP and boost checks run where their nodes exist.
- `_vrk_module_state` checks selected NVMe schedulers. `_vrkm_amdgpu` and `_vrkm_blacklist` have no matching amdgpu or module_blacklist token in this profile. `_vrkm_blacklist_modprobe` scans generated directives. The comment-only file supplies none. Successful NPU initialization and IOMMU domain selection remain outside these checks.

**Services and networking.** [Runtime service group, L2248–2525](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L2248-L2525).

| Caller or helper | Interpretation |
|---|---|
| `_verify_runtime_services` → `_vrsv_sys_units` | Evaluates `EXPECTED_SERVICES` and implied systemd-resolved. `_vrsv_chk_active_enabled` usually fails an inactive expected service, warns if absent or active without persistent enablement. Bluetooth has an exception for an enabled, inactive service without the controller class. |
| `_vrsv_chk_resolved`, `_vrsv_chk_cpupower` | Active resolved accepts enabled or static and depends on the managed drop-in. Active cpupower expects enabled. Its service state alone does not establish the governor. |
| `_vrsv_chk_nftables` → `_nft_input_drop_live`, `_vrsv_nft_assert_ping` | Can accept an enabled inactive oneshot with the named input chain live. A failed live policy test with privileges available fails. An active unit with missing nft can warn. Ping matching requires an IPv4 ICMP echo-request accept on one line. Absence warns. Neither probe walks the entire ruleset or sends traffic. |
| `_vrsv_fw_posture`, `_vrsv_masked_inactive` | UFW state and an approximate rule count are INFO. A declared masked unit still running can fail even after its unit file disappears. Static verification owns the separate persistent-mask test. |
| `_vrsv_live_conf` → `_bus_prop` | Uses non-activating system bus reads with a three-second timeout per call. Tests eight logind properties and, for active resolved, global MulticastDNS and LLMNR. Differences WARN. Inaccessible properties yield INFO. Failure to read the first logind key marks the set unverified. |
| `_vrsv_user_units` | Failed plasma-powerdevil is FAIL. An unreachable user manager or other failed units can warn. A missing PowerDevil unit skips the health check. |
| `_vrsv_wifi` → `_vrsv_wifi_nm_backend` | Examines interface, radio, connectivity and P2P device state. Reads the first backend setting in NetworkManager's printed config with an empty internal-config path. A mismatch or failed config parse with working sudo can fail. A listed P2P device expected to be unmanaged can fail. This is separate from route selection. |
| `_vrsv_wifi_powersave` | For a recognized connected Wi-Fi device and explicit value 2 or 3, queries `iw`. The shipped value 2 expects off. A mismatch warns. Missing tool or no state is INFO. The caller first examines the first Wi-Fi state returned by nmcli. It does not test every adapter. |

The new bus probes report manager properties, independent of physical button behavior or per-link DNS. See [login1](https://man.archlinux.org/man/org.freedesktop.login1.5.en) and [resolve1](https://man.archlinux.org/man/org.freedesktop.resolve1.5.en), checked 2026-12-13.

**Environment and permissions.** [Runtime environment and session groups, L2528–2842](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L2528-L2842).

| Responsible code | Evidence and limits |
|---|---|
| `_verify_runtime_env` → `_vre_envvars`, `_sysd_env_value` | Reads the user manager's exported environment. An unavailable bus or failed query warns. See §8f for additions and removals. |
| `_vre_sysctl_runtime` | Compares nine normalized `/proc/sys` values. Missing or unreadable warns, differing fails. Selecting BBR and fq here does not prove either is active on a particular socket or interface. |
| `_vre_fstab`, `_vre_fstab_live` | The on-disk check fails absent options, known conflicts and duplicate commit settings on applicable ext4 rows. Malformed rows warn. The live check compares only listed ext4 mounts and target options already present in fstab. A pending remount warns. |
| `_vre_swap` | Reports active zram as OK and other swap as INFO. No active swap or unreadable `/proc/swaps` warns. A non-zram device alone does **not** trigger the no-swap warning. An xswap directory plus zswap value N triggers a separate warning. `SWAP_RUNTIME` records total and zram counts. This is no check of swappiness, compression algorithm or pressure. |
| `_vre_ntsync`, `_vre_regdom` | Examines ntsync module/device state and matching country output. Missing ntsync can yield INFO. Missing iw or an unexpected country warns. Neither proves a game used ntsync or a specific radio adopted every limit. |
| `_vre_bluez_roles` | With headset roles excluded, an available pactl, user bus and running audio service, looks for headset profiles on BlueZ cards. An offered headset profile warns. Absent audio server or device can skip. It does not establish LE Audio availability or negotiated codec. |
| `_verify_runtime_session` → `_vrs_nm_perms` | Tests regular connection-directory files for 0600 and root:root. The narrower connection *count* filters hidden and backup-like names, certificate suffixes and temporary names. |
| `_vrs_installed_file_perms`, `_vrs_parent_dirs` → `_vpd_dir_perm_check` | System files normally require 0644 root:root. User files require 0600 and the invoking user, without a fixed group. Immediate parent directories are checked for ownership and group/other write bits, following directory symlinks. `_vrs_vfat_skip` handles vfat or unknown boot types and `_vrs_note` records exceptions. |

### 9c. Silent drift, omissions and A3

[`_ry_do_check`, L1876–2024](https://github.com/ryanmusante/ry-verify/blob/57c98411021caf0a59b699b1b350b20488fec06e/ry-verify.fish#L1876-L2024) uses three phases. It never requests a password.

1. `_check_phase_files` checks managed bytes, size, symlinks, modes and system-file ownership. Its mode and owner helpers skip `/boot/*`. Missing or unreadable content is drift. A generator failure or privilege lapse can leave the probe inconclusive.
2. `_check_phase_cmdline` checks the 15 tokens plus `rw`. It omits both the parser scan and dedicated parameter readbacks.
3. `_check_phase_units` and `_svc_chk_expected` check expected units, masks and the live input drop policy. A missing implied resolved unit is skipped. Enabled and static are accepted for that unit, another enablement state is log-only and its active state is ignored here. For an expected unit that is absent, the package-name match after removing the unit suffix succeeds only for `nftables.service` in this profile. Other absent expected units are logged without that drift finding (V1916–1935, V1997–2002). An absent nft executable on the probed nftables path is drift. Live ping is outside this subset.

Confirmed drift prevails over a later probe error. Search the JSONL for `CHECK_DRIFT_CONFIRMED_BEFORE_PREFLIGHT` when interpreting exit 10. A clean result does not exclude package changes, pending applies, external overrides, changed live sysctl or DPM, stale boot entries, user environment drift or a warning in a full run.

There is no dedicated check for a kernel or Mesa version floor, preemption mode, clocksource, THP, KSM, TTM limits, drirc, Baloo, endpoint DMA protection, benchmark effect or game-specific overrides. Swap inventory now exists. It does not restore the retired zram tuning checks. The current TCP checks are the managed sysctl loop. The former HTML report and install post-hooks are absent from the verifier.

**Silent service results in isolation [high]** · These results use identical supplied states in both service probes. Only the indicated service branch is scored. Other static and package checks can independently affect the complete program.

| Example | Silent service result | Full service finding |
|---|---|---|
| Implied resolved enabled but inactive | 0 | FAIL |
| NetworkManager unit absent | 0 with a log record | WARN |
| nftables unit absent | 10 | WARN |
| nftables enabled but failed, live input drop and IPv4 ping present | 0 | WARN |
| Live input drop present but IPv4 ping missing | 0 | WARN |
| nftables input probe loses sudo | 3 without earlier drift | WARN |

**A3 remains open.** `_verify_summary` (L996–1010) reports each section. `_ry_verify_all` (L2852–2874) combines the counts and includes startup observations when applicable. WARN alone returns 0. A lost sudo cache before runtime can stop the run before a combined result, preserving a previous static failure. Record the exact pair, boot, static and runtime rows, all warnings, failures, generator failures, skipped probes and final exit. The historical **295 OK** (211 static and 84 runtime at 7.203.0) is unsuitable as a threshold. The supplied 7.255.0 host report also provides no matching baseline.

### 9d. Isolated verification cases

[high] Thirty unique synthetic cases passed under fish 3.6.0, 4.0.2 and 4.9.3. All three runs produced the same results. The checks used the pinned function bodies in memory with controlled inputs, simplified message collectors and stand-ins for external readers or phases. The test did not dispatch a normal verification, contact services, write managed paths or observe the target host. The evidence bundle includes the hash-gated runner and expected results in `verify-fixtures/`.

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

[high] The old and new files were obtained directly by commit and matched their Git blob IDs. The intermediate uploads are linked in §1b. Every script passed a fish syntax check. The evidence archive includes `snapshots.tsv`, the fixture drivers and observed results. The project ZIP contains only the three project documents.

1. Work as a normal user. Use a private empty directory, a clean environment and fish with startup configuration disabled. Confirm the exact SHA-256 of the **copy being read** against the reviewed list. A different revision requires fresh review before extracting any functions.
2. Extract only the reviewed declarations, destination lists, validation functions, content generators, key/dispatch helpers, hook declarations and hook-order checker. Do not source the whole script, strip its guard, emulate a full deployment or shadow `exit`. The fixture replaces error reporting and teardown with a visible diagnostic and the requested exit code. It never calls the deployment hooks.
3. Set `_ROOT_UUID` globally to `12345678-1234-1234-1234-123456789abc` in the isolated process. It is a reproducibility fixture. No actual disk UUID was collected. Invoke the five installer or three verifier invariants unchanged. Inspect stderr. Normal validations return 0.
4. Evaluate the values as fish arrays. Keep declaration order, spelling and array lengths. Normalize only the temporary home prefix and process IDs in cleanup globs. The evidence tracks 53 installer and 46 verifier names, with 45 shared names. Of those, 44 match and `_RY_ARGPARSE_SPEC` differs by design. This sample comprises the count table, profile values, accepted sets and thresholds. It excludes transient run state.
5. Iterate `SYSTEM_DESTINATIONS` then `USER_DESTINATIONS`. Resolve each generator with `_content_fn_for` and render with `_ry_get_file_content` into a file. Record nonzero status before doing anything else. Reject missing, empty or duplicate files. Include user generators and periods in the names. A command substitution that trims trailing newlines invalidates a byte comparison.
6. Compare each installer body against its verifier counterpart, all 18 old bodies against the old §8e blocks and all new ones against this edition's blocks. Compare **content**, even when the size matches. Three independent runs per current script per interpreter yielded identical outputs.

| Digest method | 7.302.0 | 7.310.0 |
|---|---|---|
| SHA-256 of the sorted manifest | `b30d856bfa0582a2a3e749e79dead57fcf8b374e25d3a6f806210ce5bddfb52f` | `efa35485bd920440d8c459da9608dc2ec3292e837709521d97782a0be390a420` |
| SHA-256 of the deployment-order byte stream | `9964a414979aaa65387540d47a3ec27c77e141b7fd00781efa475ed47e510051` | `48326246ebd711abaad92f615bed41c5d84bb3eaf945494d41b41240496e1019` |

The manifest sorts **generator names** under the C locale, hashes each file with its bare name, and joins lowercase hex, two spaces, the name and LF. The byte stream has no extra separators. Every downloaded snapshot through 7.309.0 reproduced the earlier digest pair. The 7.310.0 comments account for the full 29-byte delta.

### 10b. Reproduction commands

Run from the separate evidence directory with trusted local clones at the paths below. The pinned objects must exist locally. No branch switch, upload, installation, privileged operation or live verifier run is needed. The two render probes each print a new private directory, the total size and both digests. Compare with the 7.310.0 column above.

```fish
begin
    set -l t (mktemp --directory)
    and git -C "$HOME/src/ry-install" show 2256d2295892c5ae8ea0cb03c17a36ceceb96ee8:ry-install.fish > "$t/i.fish"
    and git -C "$HOME/src/ry-verify" show 57c98411021caf0a59b699b1b350b20488fec06e:ry-verify.fish > "$t/v.fish"
    and fish --no-config reproduce.fish "$t/i.fish"
    and fish --no-config reproduce.fish "$t/v.fish"
    and fish --no-config boot-tests.fish "$t/i.fish" "$t/v.fish"
    and python3 verify-fixtures/run.py "$t/v.fish" --fish (status fish-path) > "$t/results.tsv"
    and diff --unified verify-fixtures/expected.tsv "$t/results.tsv"
    and python3 exit-fixtures/run.py "$t/i.fish" "$t/v.fish" --fish (status fish-path) > "$t/exits.tsv"
    and diff --unified exit-fixtures/expected.tsv "$t/exits.tsv"
end
```

Both comparisons should print no difference. A nonzero result requires inspection. The evidence harness writes scratch fixtures under `/tmp`. See its README for controls and prerequisites. The audit can also be checked from an independently unpacked copy by hashing just the three Markdown files.

### 10c. Test inventory and exceptions

| Scope | Observed evidence on fish 3.6.0, 4.0.2 and 4.9.3 | Excluded from the result |
|---|---|---|
| Each interpreter | 21 revision probes plus four repeat renders, each producing 18 files. 450 generated file instances per interpreter. | Production preflight, actual system writes and signal cleanup |
| Negative controls | For each script, one extra environment member, an overlapping package and an invalid NetworkManager word produced 3. Missing fixture UUID produced generator return 12. | The fixture replaces the error/teardown route. No real log or full process claim. |
| Hook ordering | I emitted 0 for shipped, 2 for moving sd-vconsole before systemd and 4 for swapping their positions. | Hook installation and generated initramfs contents |
| Root-layout fixtures | Seven layouts × six calls = 42. Full, four single-file paths and the V warning helper. Unresolved device case produced no layout refusal. | Other gates, including a missing UUID which can stop earlier |
| Entry membership fixtures | Seven cases. Ordinary, duplicated, conflicting, wrong-root and no-root examples passed the **specific** V options check. Missing managed token and fallback-only failed it. | File ownership, image integrity, actual selection and boot success |
| Supplemental §7b screen | 20 synthetic entry files, including CR, LF, CRLF, uppercase extensions, split option lines, fallback, missing or conflicting roots, repeated options and excluded files. The test used local paths and a simulated mounted root. | This additional diagnostic is outside the verifier. It cannot identify the actual selected entry. |
| Single-file installer paths | 30 cases across unchanged destinations, preflight refusals, writes, skipped readback, unsuccessful verification, recovery and boot-hook failures. Failures before hook dispatch returned 1. | Synthetic file and operation results. No actual write to system paths or boot regeneration. |
| Service probes | 24 paired scenarios compared silent returns with full service diagnostics. See §9c. | Other verifier phases, actual service changes and privileges. |
| Other verifier fixtures | Thirty cases with supplied readers or phase outcomes. See §9d. | Real services, privileges, live reads and a complete verifier run |

The 49 boot and entry cases, 30 verifier cases and 54 additional installer and service cases total **133 per interpreter**. The supplemental diagnostic, render battery and frametime calculator have separate tests. Fish 4.9.3 used the Debian executable with its library search path set to the matching bundled PCRE2 runtime for isolated child processes. No script source was changed for that interpreter.

Use `^function ` at column zero to count definitions. For shared names, compare the exact text including the header, description and comments within the definition, ending at its inline terminator or matching column-zero `end`. Exclude surrounding banners, blank lines and following declarations. The function inventory records start, end and SHA-256. The 83-function subset in §9 uses its own explicit naming rule. A count is no substitute for checking calls and return handling.

### 10d. Publication checks

Check headings outside fenced blocks, every local target, the complete identifier lists, command syntax, table column counts and the integrity of every generated body. Compare metadata and version references across the three documents. Verify each archived file against the working tree, and test the patch against an untouched extraction. Distinguish a historical release heading from a statement about the current pin.

<a id="contract"></a>

## 11. Scope and review contract

**Verdict for 7.310.0 [high]** · PASS-WITH-FIXES for the audit. The T4 findings required changes to entry and recovery guidance. T0, T1, T2, T3 and T5 pass within the evidence limits in §2. The verdict does not apply to a running deployment. A3 and A4 require a matching machine and A2 depends on a selected game.

### 11a. Boundaries

The product is a reference and a set of verification procedures. It covers the Beelink GTR9 Pro profile described in §0, including the three managed user paths, the boot path, independent recovery requirements, the installer/verifier pair and title-specific test gates. Unrelated dotfiles, editors, credentials, general backup strategy, other operating systems, multi-user deployments, laptops, UKIs and firmware flashing are outside scope. No BIOS adjustment is prescribed.

Keep deliberate decisions visible, including the 85 W policy, UMA reservation, 60 Hz display, governor, EPP, DPM, THP, no host DNS pins, no forced version floors, NPU path, LE Audio preference and removal of HTML reporting from the verifier. Change a decision only when the owner revises it or directly relevant evidence warrants a separate proposal. Preserve closed questions with the reason and evidence that could reopen them.

### 11b. What every revision must deliver

1. Establish the full commit IDs, source and archive hashes where available, version strings, relevant source dates and actual local evidence. Separate current observations, historical reports and unresolved items. Inspect each script and both sets of docs. Prefer an upload over a folded release range for the behavior actually visible in that upload.
2. Return the findings matrix grouped by T0–T5 with item, current state, call, recommendation, impact, risk and evidence. Use KEEP, TUNE, FIX or UNCERTAIN. Rate impact and risk independently. Preserve the ordered exposure review and a verdict per tier plus overall. FAIL means a demonstrated blocking defect. Do not claim deployment success from a documentation review.
3. For every FIX or TUNE identify before and after, both owners, global or function, operational tier, reconciliation class, verifier coverage and the residual gap. Include the count literal in every affected script and byte consequences even when zero. For performance settings revisit all 15 sites. For a new path include its mode, scope, backup, apply and removal behavior.
4. Re-evaluate counts and ordered arrays under fish, render both sides and compare complete content. Exercise controls with visible diagnostics. Check both full and silent verification paths wherever applicable. A match of a generated file cannot exclude overrides in another source. A readback is stronger than membership but can still fall short of measuring the desired outcome.
5. Return the complete gaming matrix. Cover the mechanism, source, gate, effect or `not_determinable`, tier and next measurement. Use the fixed refresh and the current route. Record raw evidence, frametime tails and 1% lows. Treat a measured null as scoped to the tested conditions. A source finding can retire a mechanism without producing a benchmark.
6. Maintain the knowledge record. Track differing upstream versions by channel and date. Contemporary source takes precedence over an older issue report for code behavior. Local measurement takes precedence over either for deployment state. Correct the current brief and preserve the historical changelog.
7. Repeat the review after assembly. Run syntax and fixture checks, inspect rendered tables and references and confirm that the exported patch reproduces every published file byte for byte.

### 11c. Change accounting for this edition

| Finding | Previous guidance → current guidance | Script and verifier implications | Count and generated-byte effect of this documentation change |
|---|---|---|---|
| T4-9 | Wait for a future manager → inspect both sources, the root, actual entries and independent recovery before regeneration. | I and V keep `KERNEL_PARAMS:15` and `SDBOOT_REMOVE_EXISTING=yes`. V checks membership only. Inspect entries separately under §7b. | No profile edit, no count change, 0 B. The §2 compatibility calculation is outside the recommendation. |
| T4-11 | Treat originals as obsolete → distinguish first, rolling and absent states by path and provenance. | I attempts recovery copies. V inventories them. Both keep `_RY_BACKUP_TARGETS:4`. Fstab is separate. | No profile edit, no count change, 0 B. No managed destination added. |
| Interpretation and verification | Treat config, version or package presence as conclusive → check the effective state and keep unavailable measurements open. | §5 and §8f qualify the two READMEs, early modprobe application, firmware, cache policy and telemetry. | No global, validation or body change. All §8e bytes remain those of GitHub. |

No deployment or reconciliation operation follows from the documentation corrections. The only class 1 byte changes **already shipped by the pair** are the two comments described in §1. They account for +29 B, with no configuration directive change. The post-hook routing change is installer code and contributes zero body bytes.

<a id="source-register"></a>

## Sources

The primary evidence is linked beside each claim. Online checks are dated **13 December 2026** unless the text specifies a historical date. Full source hashes are in §0. The historic record in the [uploaded edition](https://github.com/ryanmusante/cachyos-tuning-audit/tree/65282b43b88d0a2ffe2eaec6a8f9db73e3da5f84) is the sole evidence for the owner's prior observations and decisions. No unstated machine measurements are assumed.

| Question | Evidence to use | Verification |
|---|---|---|
| What changed on GitHub? | [Installer history](https://github.com/ryanmusante/ry-install/commits/main/) and [verifier history](https://github.com/ryanmusante/ry-verify/commits/main/). The immutable upload links in §1 control the comparison. | Match §0 hashes, then §10. |
| How are entries produced? | The package in §0c, its hook and the version-specific source links in §4a. [systemd-boot](https://man.archlinux.org/man/systemd-boot.7.en) defines what the loader reads. | Identify the installed helper, effective options, selected entry and files under §7a–b. |
| Which kernel and graphics behavior applies? | [Stable releases](https://www.kernel.org/), exact driver sources in §§3–4 and [Mesa release notes](https://docs.mesa3d.org/relnotes.html). Mirrors of upstream code are identified where used. | Distinguish the built, installed and running versions. Use §§7c–e. |
| Are packages, service policy and networking effective? | Package members listed in §0c and manuals cited in §§4–9. A general tuning guide cannot identify active configuration. | Inspect the live interfaces, routing, rules and units in §7. |
| Is a game faster? | Only matched local measurements meeting §3d can answer. Upstream work and issue status inform test selection. | Record the selected game, build, scene, frame times, run order, temperatures and valid frame count. |

For an independently downloaded source, compare the full commit and file digests before applying the line references. For the target machine, finish with the version-locked run in §7h and retain both exit codes and all warnings.
