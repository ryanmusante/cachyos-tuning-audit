# CachyOS Tuning Audit — Beelink GTR9 Pro (gfx1151)

Pinned to the **`ry-install.fish` + `ry-verify.fish` pair at 7.302.0**. Actionable items only,
ordered by implementation safety. **§3 is the standing hunt for gaming and performance
headroom** — the queue being empty of defects is not evidence the box is at its ceiling. This
edition is a **re-pin across eighty-three minor versions that moved no performance scalar**:
7.219.0 → 7.302.0 rewrote five of the seventeen generated bodies and added an eighteenth, moved
six oracle counts, removed ry-verify's HTML report layer, and closed one of this brief's own
findings (T2-8); the governor, EPP, DPM and all fifteen cmdline tokens held. Upstream moved
further — Linux 7.3 shipped and linux-cachyos builds it, and linux-firmware shipped another GC
11.5.1 update. The unpublished `7.219.0 r2` errata are folded in, each one re-verified rather
than copied.

---

## 0. Provenance

Every value below was re-derived by live evaluation of the two GitHub `main` trees, cloned
2026-11-22 (ry-install `0f7218a`, ry-verify `ef17ed7`, both pushed 2026-11-21). The harness was
proven first: rendering the 7.219.0 commits (`fcbaedb`, `0feab1e` — the pin §0 of the last
edition hashed) reproduced all seventeen of its fences byte-exact and both of its digests. All
eighteen generator bodies were then rendered from **both** 7.302.0 scripts and diffed against
those fences: **five changed, one is new, twelve came back byte-identical.** The two scripts
still render every body byte-identically to each other — the cross-script equality invariant
held across eighty-three minor versions, an eighteenth managed file and a 101,689 B growth of
ry-install.

```
║ ARTIFACT             ║ SHA256    ║ SIZE                ║
║──────────────────────║───────────║─────────────────────║
║ ry-install main      ║ 0f7218a   ║ commit, 4 files     ║
║ ry-install-main.zip  ║ fcd33c48  ║ 102,187 B           ║
║ ry-install.fish      ║ 39a5e513  ║ 3,962 L / 319,934 B ║
║ ry-install README.md ║ bd053f66  ║ 298 L / 26,386 B    ║
║ ry-install CHANGELOG ║ 1eb3f11e  ║ 327 L / 17,990 B    ║
║ ry-verify main       ║ ef17ed7   ║ commit, 4 files     ║
║ ry-verify-main.zip   ║ a92e4e55  ║ 71,170 B            ║
║ ry-verify.fish       ║ 183091c1  ║ 2,881 L / 220,442 B ║
║ ry-verify README.md  ║ 2c0a5db6  ║ 122 L / 10,682 B    ║
║ ry-verify CHANGELOG  ║ 665e8a37  ║ 266 L / 13,577 B    ║
║ LICENSE (both repos) ║ 2e1e7c8a  ║ 21 L / 1,069 B      ║
```

Audited from `git clone` of both `main` branches, then confirmed against the owner's two GitHub
`main` zips, uploaded mid-rebase on 2026-11-21 (local): each zip's comment is the full commit ID
(`0f7218ab…`, `ef17ed70…`), its entry times are the commit times in UTC, and all eight members
match the clones by SHA256. codeload.github.com answered 403 to this session, so those uploads
are the only archive anchors; both are DOS-attribute zips that store no Unix modes. All six
version-bearing members self-report `7.302.0` (LICENSE carries none). **No release zip was
supplied this rebase, so no release anchors are recorded**; do not reconstruct them. Repacking
from `main` must re-apply 0755 to each script: git still tracks both 100644, the zips carry no
mode at all, and both READMEs still run `chmod +x` in Quick Start before the first invocation.
The uploads were this brief's own `main` zip (`07c838d`, the 7.219.0 edition) and the 2026-11-21
GitHub account-audit archive, which carries an unpublished `7.219.0 r2` of this brief and the
companion releases — neither carried the pair, so it was fetched fresh, and the two repo zips
that followed confirmed the fetch rather than changing it.

**Disambiguate by commit, zip, README or CHANGELOG hash — never by `--version`, and never by
script hash alone.** Both repos carry the same version string at all times by the lockstep rule,
so `--version` cannot even tell the two scripts' releases apart, let alone two revisions of one.

Upstream reference points. **Every row was re-fetched on 2026-11-22** except the two GitHub
issue rows: github.com answered 403 and api.github.com refused the fetch, so both states are
carried from their last reading and marked `source_unreachable`. The PR row was settled from
code instead — systemd `main` carries no `dmem` controller. Eleven rows moved: mainline, stable,
linux-cachyos, both Mesa rows, proton-cachyos, cachyos-settings, linux-firmware and its GC
11.5.1 head, gamescope and mkinitcpio; GTK was re-read at 4.24.1 and MangoHud 0.8.4 held.

```
║ COMPONENT          ║ AT AUDIT                ║ VERIFIED ║ SOURCE                      ║
║────────────────────║─────────────────────────║──────────║─────────────────────────────║
║ Linux mainline     ║ 7.4.0-rc3               ║ 26-11-22 ║ torvalds/linux Makefile +   ║
║                    ║                         ║          ║ tags                        ║
║ Linux stable       ║ 7.3.5 (7.2 line:        ║ 26-11-22 ║ stable/linux tags           ║
║                    ║ 7.2.15)                 ║          ║ (ls-remote)                 ║
║ linux-cachyos      ║ 7.3.5-2 (PKGBUILD,      ║ 26-11-22 ║ PKGBUILD _major/_minor;     ║
║                    ║ x86_64 and v4 mirrors)  ║          ║ mirror listings             ║
║ Mesa main          ║ 27.0.0-devel            ║ 26-11-22 ║ mesa VERSION (gitlab raw)   ║
║ Mesa release line  ║ 26.3.1 (CachyOS         ║ 26-11-22 ║ docs.mesa3d.org relnotes;   ║
║                    ║ 3:26.3.1-5)             ║          ║ mirror listing              ║
║ proton-cachyos     ║ 11.0-20261015 (slr and  ║ 26-11-22 ║ git tags; mirror            ║
║                    ║ native)                 ║          ║ 1:11.0.20261015-1           ║
║ cachyos-settings   ║ 1:1.4.5-1               ║ 26-11-22 ║ mirror package payload      ║
║ linux-firmware     ║ 20261019 tag (CachyOS   ║ 26-11-22 ║ gitlab tags API; mirror     ║
║                    ║ 1:20261019-1)           ║          ║ listing                     ║
║ GC 11.5.1 (MES)    ║ updated 2026-10-16      ║ 26-11-22 ║ gitlab commit feed,         ║
║                    ║                         ║          ║ gc_11_5_1_mes_2.bin         ║
║ gamescope          ║ 3.17.0-1                ║ 26-11-22 ║ git tags; mirror listing    ║
║ MangoHud           ║ 0.8.4 (latest release;  ║ 26-11-22 ║ git tags; master            ║
║                    ║ master 199227b)         ║          ║ src/gl/shim.c               ║
║ MangoHud #1794     ║ OPEN at its last        ║ 26-09-27 ║ source_unreachable 26-11-22 ║
║                    ║ reading                 ║          ║ (403); no master commit     ║
║                    ║                         ║          ║ names it                    ║
║ systemd #33579     ║ OPEN at its last        ║ 26-09-27 ║ source_unreachable 26-11-22 ║
║                    ║ reading                 ║          ║ (403)                       ║
║ systemd PR #37079  ║ UNMERGED (no dmem in    ║ 26-11-22 ║ git log + cgroup.c at main  ║
║                    ║ main)                   ║          ║ 5371d8f                     ║
║ mkinitcpio (Arch)  ║ 42.2-1 (core)           ║ 26-11-22 ║ package payload             ║
║ GTK (renderer set) ║ 4.24.1 docs             ║ 26-11-22 ║ docs.gtk.org/gtk4/running   ║
```

**Four upstream movements fall out of that table and are binding.** (1) **Linux 7.3 shipped and
linux-cachyos builds it** (7.3.5-2), so the 7.3 facts this brief carried as dated — the removed
`dynamic_epp` file, the per-CPU `dynamic` EPP value, the second gfx pipe, VRAM-only dmem
eviction — are now the distribution kernel's behavior; the host's own `uname -r` is unrecorded,
so each stays conditional on that one read (§11 rule 12). Mainline 7.4-rc3 finally drops
`amd_dynamic_epp=` from `kernel-parameters.txt` and gives amd-pstate per-SoC EPP tables for
hybrid parts only; a non-hybrid Strix Halo keeps the legacy values. (2) linux-firmware updated
GC 11.5.1 MES again on **2026-10-16**, first shipped in tag **20261019** (CachyOS 1:20261019-1)
— A4 re-targets. (3) **cachyos-settings 1:1.4.5-1** still ships twelve sysctl keys and the same
`30-zram.rules`, but the twelve changed: the three dirty-writeback keys became
`vm.dirty_ratio=10` and `vm.dirty_background_ratio=3`, and `kernel.sysrq=1` joined (§8c) — no
key the profile sets or this brief relies on moved. (4) Mesa's release line is **26.3.1**;
`nggc` and `nircache` are still parsed by `radv_instance.c` at mesa-26.3.1, and their
`RADV_PERFTEST` wording is unchanged.

---

## 1. Delta vs the 7.219.0 edition

### 1a. What moved

**No performance scalar moved in eighty-three minor versions.** Governor `powersave`, EPP
`performance`, DPM `high`, driver `amd-pstate-epp` and all fifteen `KERNEL_PARAMS` tokens are
byte-identical to the 7.219.0 pin in both scripts, and twelve of the seventeen old bodies came
back unchanged. What moved is the input and audio surface, one session variable, the HUD's look,
and ry-verify's scope: it lost `--report` and gained fourteen subs.

```
║ AREA           ║ 7.219.0     ║ 7.302.0     ║ NOTE                                           ║
║────────────────║─────────────║─────────────║────────────────────────────────────────────────║
║ artifact       ║ 2 scripts 2 ║ 2 scripts 2 ║ ry-install.fish + ry-verify.fish, one version  ║
║                ║ repos       ║ repos       ║ string, lockstep; unchanged                    ║
║ script bytes   ║ 426,563 B   ║ 540,376 B   ║ 319,934 + 220,442; +101,689 install / +12,124  ║
║                ║ 6,578 L     ║ 6,843 L     ║ verify; 3,962 + 2,881 lines                    ║
║ functions      ║ 209 / 232   ║ 255 / 193   ║ 81 shared names, 59 byte-identical + 22        ║
║                ║             ║             ║ differing; the _rpt_* layer (57, then 60 by    ║
║                ║             ║             ║ 7.262.0) left with --report                    ║
║ validators     ║ 5 / 3       ║ 5 / 3       ║ all rc 0 unshadowed, stderr visible, both      ║
║                ║             ║             ║ scripts                                        ║
║ oracle keys    ║ 21 union    ║ 22 union    ║ tripwires 20 -> 22 install, 18 verify; six     ║
║                ║             ║             ║ counts moved (§8a)                             ║
║ generators     ║ 17          ║ 18          ║ Sigma 5,599 -> 6,229 B; 5 bodies changed, 1    ║
║                ║             ║             ║ new, 12 byte-identical; identical across the   ║
║                ║             ║             ║ pair                                           ║
║ verify surface ║ 69 fns      ║ 80 fns      ║ 12 orchestrators + 68 subs; 14 in, 3 out (two  ║
║                ║             ║             ║ renamed); two _vt_ tally helpers sit outside   ║
║ harness cut    ║ L3350 /     ║ L3837 /     ║ ALWAYS locate the banner; its title is now     ║
║                ║ L3010       ║ L2798       ║ MAIN: ARGPARSE + MODE SELECTION                ║
║ READMEs        ║ 296 / 135 L ║ 298 / 122 L ║ ry-verify's Report section left with --report; ║
║                ║             ║             ║ ry-install's Embedded Values are KEY = value   ║
║                ║             ║             ║ lists                                          ║
║ CHANGELOGs     ║ 169 / 155 L ║ 327 / 266 L ║ newest 7.302.0 over folded ranges whose        ║
║                ║             ║             ║ bullets name versions                          ║
║ deps           ║ 37 + 9      ║ 41 + 8      ║ install-only; bootctl moved to required, ln,   ║
║                ║             ║             ║ readlink and uname joined                      ║
║ perf scalars   ║ governor    ║ governor    ║ EPP performance, DPM high, driver              ║
║                ║ powersave   ║ powersave   ║ amd-pstate-epp unchanged                       ║
```

**Five generated bodies changed, one is new, and twelve are byte-identical** — `loader.conf`,
the cmdline, `sdboot-manage.conf`, `mkinitcpio.conf`, the resolved, logind and dispatcher
drop-ins, `iw-regdomain`, BlueZ `main.conf`, nftables, cpupower and sysctl did not move a byte.
The value moves, release by release:

```
║ RELEASE  ║ CHANGE                                         ║ COUNT / BODY EFFECT              ║
║──────────║────────────────────────────────────────────────║──────────────────────────────────║
║ 7.220.0  ║ NetworkManager leaves the Wi-Fi P2P device     ║ NM body +54 B ([device-no-p2p])  ║
║          ║ unmanaged                                      ║                                  ║
║ 7.220.0  ║ SDL_GAMECONTROLLER_IGNORE_DEVICES added        ║ ENV_VARS 11 -> 12                ║
║          ║ (Keychron K2 HE + Link receiver)               ║                                  ║
║ 7.220.0  ║ pipewire-jack added                            ║ PKGS_ADD 17 -> 18                ║
║ 7.220.0  ║ WirePlumber POROSVOC soft-mixer rule added     ║ managed files 17 -> 18           ║
║ 7.229.0  ║ soft-mixer rule dropped; MangoHud comments out ║ managed files 18 -> 17; HUD 19   ║
║          ║ text_outline, adds no_small_font and alpha=0.8 ║ -> 20 directives                 ║
║ 7.232.0  ║ MangoHud text_outline=0                        ║ HUD 20 -> 21; body 495 -> 521 B  ║
║          ║                                                ║ across both                      ║
║ 7.248.0  ║ SDL ignore list gains 0x3434/0x0b00 (Keychron  ║ env +14 B; udev +222 B with its  ║
║          ║ Q0 HE); libinput ignores the Xbox Wireless     ║ header                           ║
║          ║ Controller                                     ║                                  ║
║ 7.251.0  ║ modprobe header reads "module blacklist"       ║ modprobe -10 B                   ║
║ 7.256.0  ║ WP_BLUEZ_ROLES -> 51-ry-bluez-roles.conf (A2DP ║ managed files 17 -> 18;          ║
║          ║ + LE roles, no HFP/HSP)                        ║ USER_DESTINATIONS 2 -> 3         ║
║ 7.257.1  ║ -Syu also installs EXPECTED_VULKAN_PKGS        ║ install tripwire gains           ║
║          ║                                                ║ EXPECTED_VULKAN_PKGS:2           ║
║ 7.264.0  ║ ry-verify --report removed by owner order      ║ verify _RY_ARGPARSE_SPEC 6 -> 5  ║
```

**Two CHANGELOG gaps — INFO, docs only:** the fix to the live ping assert (T2-8, first in the
7.233.0 upload; the never-uploaded 7.232.0 cannot be ruled out, §10) and the 7.251.0 modprobe
header have no bullet in either CHANGELOG; git main's upload history is their only date. **The
7.219.0 edition's governor gap is closed:** ry-install's folded `7.190.0 - 7.216.0` block now
reads `7.204.0 governor performance -> powersave; 7.211.0 performance again`, so both CHANGELOGs
carry all three flips.

Everything else that moved is code, gates and docs:

```
║ CHANGE                                    ║ SCRIPT  ║ RELEASE  ║ CONSEQUENCE FOR THIS BRIEF     ║
║───────────────────────────────────────────║─────────║──────────║────────────────────────────────║
║ list unmanaged files beside every managed ║ verify  ║ 7.229.0  ║ _vsc_strays; §9                ║
║ destination (INFO)                        ║         ║          ║                                ║
║ the live ping assert matches the IPv4     ║ verify  ║ 7.233.0  ║ T2-8 CLOSED by the artifact    ║
║ rule line alone                           ║         ║          ║ (§1b)                          ║
║ a run that stops before Finalize records  ║ install ║ 7.233.0  ║ §8g                            ║
║ the restarts it owes in                   ║         ║          ║                                ║
║ ~/ry-install/pending-apply                ║         ║          ║                                ║
║ HOOKS ordering checks leave ry-verify; it ║ verify  ║ 7.234.0  ║ _vmh_order_checks is           ║
║ checks existence only                     ║         ║          ║ install-only (§9)              ║
║ firewall posture row: ufw unit state +    ║ verify  ║ 7.234.0  ║ _vrsv_fw_posture, INFO only    ║
║ live nft rule count                       ║         ║          ║                                ║
║ ufw masked with nftables down prints a    ║ install ║ 7.243.0  ║ T4-4                           ║
║ loud SECURITY warning                     ║         ║          ║                                ║
║ mkinitcpio.conf.d drop-ins and a preset   ║ verify  ║ 7.243.0, ║ T4-3, T4-5                     ║
║ _config warn as overrides                 ║         ║ 7.250.0  ║                                ║
║ inherited internal state erased; a        ║ both    ║ 7.250.0  ║ §10 harness: run with a clean  ║
║ shadowing universal exits 3               ║         ║          ║ config                         ║
║ bluez5.roles checked in the file, swept   ║ verify  ║ 7.256.0  ║ _vsu_wireplumber,              ║
║ across WirePlumber config and read back   ║         ║          ║ _vre_bluez_roles               ║
║ via pactl                                 ║         ║          ║                                ║
║ each linux entry's kernel and initrd must ║ both    ║ 7.257.0, ║ _vsb_entry_images; boot sanity ║
║ exist non-empty in $BOOT                  ║         ║ 7.260.0  ║                                ║
║ ESP at /boot with $BOOT on it (no         ║ both    ║ 7.260.0  ║ _vsb_esp_layout                ║
║ XBOOTLDR) — refused by install, FAILed by ║         ║          ║                                ║
║ verify                                    ║         ║          ║                                ║
║ amd_pstate status is read back against    ║ verify  ║ 7.260.0  ║ a third efficacy path (§9)     ║
║ KERNEL_PARAMS                             ║         ║          ║                                ║
║ --report removed; exit 1 no longer means  ║ verify  ║ 7.264.0  ║ §7, §8g                        ║
║ an unwritten report                       ║         ║          ║                                ║
║ processor.max_cstate read back as root    ║ verify  ║ 7.266.0  ║ all eight module tokens now    ║
║ (0400 node)                               ║         ║          ║ (§9)                           ║
║ a symlinked lock directory is refused as  ║ install ║ 7.276.0  ║ §8g                            ║
║ a symlink                                 ║         ║          ║                                ║
```

**The count tripwires moved with their arrays and stayed in sync.** `_ir_validate_counts`
carries 22 literals in ry-install and 18 in ry-verify, each matching the live array
(`ENV_VARS:12`, `PKGS_ADD:18`, `WP_BLUEZ_ROLES:4`, `USER_DESTINATIONS:3`, ry-install's
`_RY_POST_HOOKS:18` and `_RY_TMPDIR_GLOBS:4`, ry-verify's `_RY_ARGPARSE_SPEC:5`), and all
validators return rc 0 unshadowed with stderr visible — five in ry-install, three in ry-verify.
A skewed `ENV_VARS` makes both refuse (`count drift: got=13 expected=12`).

**Cross-script generator equality held across eighty-three minor versions.** All eighteen bodies
render byte-identically from both scripts, Sigma 6,229 B on each side, 3/3 deterministic. A
lockstep break would show here first and nowhere else.

**One of the queue's own findings was closed by the artifact** (T2-8, at 7.233.0) — the audit
working as intended. One new WATCH, T4-9, records the systemd-boot-manager 22+ entry format,
which the CachyOS repository has not yet shipped.

### 1b. Retired questions — do not re-derive from a stale source

Each of these is a **closed question**, not an open item. A brief or recommendation that raises
one is reading a stale artifact.

```
║ REMOVED / CLOSED               ║ AT         ║ CONSEQUENCE                                    ║
║────────────────────────────────║────────────║────────────────────────────────────────────────║
║ RY_REMOTE_PLAY_PORTS + port    ║ 7.137.0    ║ nftables body is single-form. No port set to   ║
║ sets                           ║            ║ open. The 5353/udp mDNS finding is retired     ║
║ Preemption-model advisory      ║ 7.139.0 r2 ║ the profile never pinned preempt=. Do NOT      ║
║                                ║            ║ report a missing preempt check                 ║
║ Redundant -T0 compression flag ║ 7.140.0    ║ do NOT report it as a lost threading option    ║
║ RESOLVED_DNS_SERVERS, NM       ║ 7.147.0    ║ the host pins NO upstream. A missing DNS= line ║
║ [global-dns-domain-*]          ║            ║ is by design — the router is authoritative     ║
║ RESOLVED_DOT, RESOLVED_DNSSEC  ║ 7.148.0    ║ both were redundant pins; do NOT report them   ║
║                                ║            ║ missing                                        ║
║ PROTON_ENABLE_WAYLAND=1        ║ 7.156.0    ║ T1-2 closed BY THE ARTIFACT. Per-game use      ║
║                                ║            ║ survives (§3c); global scope does not          ║
║ --check stale-drop-in sweep    ║ 7.156.0    ║ T4-6 WITHDRAWN as a misreading: the sweep ran  ║
║ "below the sudo bail"          ║            ║ first from 7.156.0 on, before the 7.158.0      ║
║                                ║            ║ edition raised it (§5)                         ║
║ both net.core.netdev_budget    ║ 7.157.0    ║ T2-1 closed on measurement. An absent key      ║
║ keys                           ║            ║ leaves the kernel default — not a regression   ║
║ COMPRESSION_OPTIONS -1 -> -3   ║ 7.158.0    ║ T4-2 shipped at zero byte delta                ║
║ missing icmpv6 accept (a gap)  ║ 7.159.0    ║ RFC 4890 host-minimum accept SHIPPED. T4-7     ║
║                                ║            ║ closed. Do NOT call the ruleset IPv6-unsafe    ║
║ clearcpuid=umip                ║ 7.160.0    ║ T3-2 closed, boot untainted. Re-add trigger is ║
║                                ║            ║ a NAMED title regressing                       ║
║ amd_iommu=on                   ║ 7.164.0    ║ T3-5 SHIPPED. iommu=pt is the load-bearing     ║
║                                ║            ║ half                                           ║
║ autoconnect-retries-default    ║ 7.164.0    ║ T2-6 SHIPPED. _vss_nm asserts it FIRST, in     ║
║ unasserted                     ║            ║ emission order                                 ║
║ the /boot/* post-hook glob     ║ 7.169.0    ║ T4-8 CLOSED. Entry 1 keys on the exact path    ║
║                                ║            ║ /boot/loader/loader.conf; unmatched paths WARN ║
║ vm.swappiness=150 (the         ║ 7.171.0    ║ the vendor governs — 150 live via              ║
║ profile's own key)             ║            ║ 30-zram.rules (§5); do NOT report a missing    ║
║                                ║            ║ key (G-3)                                      ║
║ the .ry.orig first-adoption    ║ 7.176.0    ║ T1-4 VOID. Install carries ZERO .ry.orig       ║
║ preserve                       ║            ║ references; only a legacy verify scan remains  ║
║ FSR4_WATERMARK, then           ║ 7.181.0,   ║ T1-3 stays closed and NO FSR4 variable ships.  ║
║ PROTON_FSR4_INDICATOR          ║ 7.195.0    ║ Do NOT report one missing or cite one          ║
║ MangoHud cpu_stats commented   ║ 7.195.0    ║ REVERSED — cpu_stats ships ACTIVE. T1-1's old  ║
║                                ║            ║ direction is void                              ║
║ fsck.mode=auto                 ║ 7.195.0    ║ REVERSED to force. T3-3's 7.158.0 result no    ║
║                                ║            ║ longer describes the artifact                  ║
║ nmi_watchdog module-param      ║ 7.195.1    ║ the module-param row is GONE; the sysctl check ║
║ duplicate                      ║            ║ remains. Do NOT report a lost assertion        ║
║ --check stderr on bootstrap    ║ 7.195.1,   ║ silent rc 3 past the argv peek is the DESIGN,  ║
║ gates                          ║ 7.195.2    ║ tripwire included. Read the JSONL              ║
║ ufw flush+mask on an           ║ 7.197.0    ║ REPLACED by withholding the mask. Do NOT       ║
║ unconfirmed nftables unit      ║            ║ describe the gate as flush-then-mask (T4-4)    ║
║ T1-5 — HUD asserted by 7 of 19 ║ 7.198.0    ║ CLOSED BY THE ARTIFACT. Every directive        ║
║ literals                       ║            ║ asserted, in emission order — 21 since 7.232.0 ║
║ T2-7 — module-param readback 3 ║ 7.198.0    ║ CLOSED BY THE ARTIFACT. Seven tokens read back ║
║ of 7                           ║            ║ via _vrkm_param_assert, the eighth since       ║
║                                ║            ║ 7.266.0; nowatchdog via kernel.watchdog        ║
║ dmemcg-booster +               ║ 7.198.0 -> ║ REVERTED. Reopen only on a GTT dmem region     ║
║ plasma-foreground-booster      ║ 7.200.0    ║ (G-25)                                         ║
║ ttm.pages_limit=20971520       ║ 7.199.0 -> ║ DROPPED by owner order; GTT at the kernel      ║
║                                ║ 7.217.0    ║ default (G-2)                                  ║
║ nowatchdog "removed and        ║ 7.204.0    ║ RE-ADDED. Do NOT report it missing or list it  ║
║ absent"                        ║            ║ as removed (T3-7)                              ║
║ governor performance           ║ 7.204.0,   ║ powersave since 7.217.0. A brief quoting       ║
║                                ║ 7.211.0,   ║ performance as shipped is stale                ║
║                                ║ 7.217.0    ║                                                ║
║ the "clock-floor" comment text ║ 7.211.0    ║ GONE from both scripts; the old do-not-edit    ║
║                                ║            ║ instruction is void                            ║
║ G-6 / G-10 as open candidates  ║ 7.212.1,   ║ ADOPTED — nggc then nircache;                  ║
║                                ║ 7.217.0    ║ MANGOHUD_DLSYM=1. Not candidates               ║
║ transparent_hugepage=madvise   ║ 2026-09-25 ║ tried and withdrawn by owner order; never in a ║
║                                ║            ║ published release. G-11 DECIDED                ║
║ the WirePlumber POROSVOC       ║ 7.220.0 -> ║ ADDED AND DROPPED. The 18th managed file today ║
║ soft-mixer rule                ║ 7.229.0    ║ is the BlueZ roles drop-in (7.256.0)           ║
║ bare text_outline in the HUD   ║ 7.229.0,   ║ REPLACED by text_outline=0; no_small_font and  ║
║                                ║ 7.232.0    ║ alpha=0.8 joined                               ║
║ T2-8 — live ping assert        ║ 7.233.0    ║ CLOSED BY THE ARTIFACT. A per-line regex       ║
║ satisfied by the ICMPv6 line   ║            ║ anchors it to the IPv4 rule                    ║
║ HOOKS ordering checks in       ║ 7.234.0    ║ MOVED install-only. ry-verify checks HOOKS     ║
║ ry-verify                      ║            ║ existence; do NOT report the lost ordering     ║
║                                ║            ║ check                                          ║
║ --report and its 60 _rpt_*     ║ 7.264.0    ║ REMOVED by owner order. --report exits 2; exit ║
║ functions                      ║            ║ 1 no longer means an unwritten report          ║
║ processor.max_cstate outside   ║ 7.266.0    ║ READ BACK as root. All eight module tokens are ║
║ the readback                   ║            ║ read back                                      ║
```

**The five release bounds earlier editions called unrecoverable are recoverable — never guess,
read the history.** Git `main`'s upload history carries a commit per uploaded release, and the
7.302.0 CHANGELOG now names two of the five outright: `PROTON_ENABLE_WAYLAND` left at
**7.156.0** and `vm.swappiness=150` at **7.171.0**. The other three come from the commits alone:
the MangoHud `cpu_stats` line was commented at **7.159.0** (main went 7.158.0 → 7.159.0), the
`/boot/*` post-hook glob was replaced at `> 7.167.0, <= 7.169.0` (no 7.168.0 upload exists), and
the `--check` stale-drop-in sweep sat ahead of the sudo gate from **7.156.0** — which withdraws
T4-6 rather than dating it (§5).

**Twelve of the queue's own items are closed by the artifact** — T1-2, T1-3, T1-5, T2-1, T2-6,
T2-7, T2-8, T3-2, T3-5, T4-2, T4-7, T4-8 — **two were reversed by it** (T1-1, T3-3), **one was
voided** (T1-4) **and one was withdrawn as a misreading** (T4-6). Re-render the archives before
carrying any open item forward.

---

## 2. Action queue — ordered by implementation safety

Tiers ascend by blast radius: T0 changes nothing, T5 must not be touched. Every recommendation
carries a tier. §3 candidates inherit these tiers. **Every tunable exists twice** — the lockstep
rule means a value edit that touches one script and not the other makes the verifier assert a
value the installer no longer deploys, so every T2/T3 value item below is a two-file edit unless
it says otherwise.

### T0 — RETURNED. Results, not actions.

All eight gates returned at the 7.158.0 edition and the results stand; §7 carries their
regression forms. **A gate result is history, not an action.**

```
║ ID   ║ OBSERVATION                ║ RESULT                                              ║
║──────║────────────────────────────║─────────────────────────────────────────────────────║
║ T0-1 ║ turbostat idle floor       ║ 21.33 / 21.69 W package, 3.93 / 4.20 W core at      ║
║      ║                            ║ Busy% 0.13 / 0.24                                   ║
║ T0-2 ║ lspci LnkCtl ASPM per link ║ EVERY link reads "ASPM Disabled", including links   ║
║      ║                            ║ advertising L0s/L1 and L1SubCap                     ║
║ T0-3 ║ root FS type               ║ ext4 — NOT Btrfs. Now the cost side of T3-3         ║
║ T0-4 ║ k10temp hwmon + energy_uj  ║ ONE labelled sensor, Tctl -> temp1_input. No Tdie,  ║
║      ║                            ║ no Tccd. energy_uj mode 400 = root-only             ║
║ T0-5 ║ softnet_stat squeezed      ║ 0 on all 32 CPUs, twice at ~2x traffic apart;       ║
║      ║                            ║ dropped also 0                                      ║
║ T0-6 ║ amd_pstate dynamic_epp     ║ disabled; EPP reads performance. The FILE it read   ║
║      ║                            ║ is REMOVED at 7.3 — see the note below              ║
║ T0-7 ║ .ry.bak / .ry.orig         ║ 4 .ry.bak + 2 .ry.orig — the .ry.orig pair is now a ║
║      ║ inventory                  ║ LEGACY artifact; 7.176.0 removed the preserve       ║
║ T0-8 ║ resolvectl + routing       ║ resolv.conf mode FOREIGN. Both 10 GbE links DOWN;   ║
║      ║                            ║ wlan0 is the default route                          ║
```

Three results still bind and are cited rather than re-argued: **T0-1** is the only power figure
any `max_cstate` argument may use; **T0-2** is what makes the ASPM pair evidence-backed rather
than assumed; **T0-8** retires the "dual 10 GbE" premise for everything except §3's G-8.

**T0-7 is historical three times over.** The two `.ry.orig` files it found were a live mechanism
at 7.163.0 and have been dead weight since 7.176.0 removed the preserve. The 7.203.0 deploy
(2026-09-17) left **zero** `.ry.bak` copies and one stray
`/etc/sysctl.d/95-ry-overrides.conf.ry.orig`; the owner's 2026-10-02 sweep of `/etc` found no
`.ry.orig` at all, and no `.ry.bak` of any boot file existed before the 7.255.0 deploy. Any run
that rewrites a boot file or the fstab creates one — re-check rather than carry the zero.
`_vsc_backups` reports zero copies as INFO and FAILs only an empty copy, and since 7.229.0
`_vsc_strays` lists any other unmanaged file beside a destination. Neither result is evidence of
a working or a broken backup.

**T0-6 is now a live question on the distribution kernel, not a dated one.** The gate read
`/sys/devices/system/cpu/amd_pstate/dynamic_epp` and got `disabled`. Linux 7.3 **removes that
file and the `amd_dynamic_epp=` early parameter** (commit 32692fcf; no `early_param` for it at
v7.3 or 7.4-rc3) and re-expresses the feature as the per-CPU EPP value `dynamic` (b7294b62), and
linux-cachyos now builds 7.3 (7.3.5-2). At v7.3 and 7.4-rc3 the store rejects `dynamic` with
-EBUSY **only under the performance policy** — so under the `powersave` governor this pin ships,
`dynamic` is *selectable*. The profile never selects it: udev writes `performance` on every
`add|change`, and `_RY_EPP_LEVELS` excludes it (T5). ry-verify asserts `dynamic_epp` reads
`disabled` where the file exists; where it is absent `_chk_sysfs_eq` prints no row and logs
`CHECK_SYSFS_ABSENT`, so a 7.3 kernel produces no FAIL here. §7 carries both forms. The
`_RY_EPP_LEVELS` line's comment now reads "7.1-7.2 dynamic_epp blocks it" in both scripts — the
dating the previous edition asked for. One dated detail remains: on 7.3 the store's `dynamic`
path still has to succeed in `amd_pstate_set_dynamic_epp`.

Advisory reads: **A1** (lspci ASPM audit) satisfied by T0-2. **A2** — the installed
proton-cachyos build — stays open, and it now has something to find: the head moved to
**11.0-20261015** (§3 G-14). **A3 answered, then reopened twice:** the 7.203.0 deploy (rebooted
2026-09-17) measured **295 OK (211 static + 84 runtime), 0 FAIL / WARN / GEN_FAIL**, 17/17
checksums and 0 parser rejections; the owner replaced it with **7.255.0** (reported 2026-10-27)
and recorded no `--verify` baseline, and the pair now ships 7.302.0 — re-baseline after the next
deploy (§8g). **A4 re-targets:** after the 2026-08-14 capture (MES 0x91 / KIQ 0x75) the owner
read MES **0x92** on 2026-09-30 against an unrecorded package; GC 11.5.1 MES moved again on
2026-10-16, so re-read `mes_fw_version` after the next `-Syu` and record it against
linux-firmware **1:20261019-1**, the first package carrying that head (§4).

### T1 — User/session scope. No root, no reboot, reversible by editing one file.

**T1-2, T1-3 and T1-5 are closed by the artifact** and are defined once in the §1b roster along
with T2-1, T2-6, T2-7, T2-8, T3-2, T3-5, T4-2, T4-7 and T4-8; T4-6 is withdrawn there. They are
not restated as items here.

- **T1-1 · REVERSED, and the reversal is the finding.** The MangoHud body shipped `cpu_stats`
  commented from 7.159.0 and ships it **active** since 7.195.0; `cpu_temp` stays commented, and
  both explanatory notes survive. The HUD is **21 active directives** since 7.232.0 — 7.229.0
  commented out `text_outline` and added `no_small_font` and `alpha=0.8`, 7.232.0 set
  `text_outline=0` — and the `grep -c '^cpu_stats'` regression form in §7 still expects 1. These
  are maintainer decisions, correctly recorded in the CHANGELOG; the audit's job is to carry the
  new number, not to re-argue the old one. **The interaction to respect:** MangoHud #1794
  (`cpu_power` reads 0 when `cpu_temp` is active) was OPEN at its last reading (2026-09-27;
  unreadable this session), and the shipped combination — `cpu_stats` on, `cpu_temp` off,
  `cpu_power` on — is exactly the combination the issue does *not* affect. Do not "complete" the
  pair by enabling `cpu_temp`.
- **T1-4 · VOID — the first-adoption preserve no longer exists.** 7.176.0 removed `.ry.orig`
  entirely. The three user files — `10-environment.conf`, `MangoHud.conf` and, since 7.256.0,
  the WirePlumber `51-ry-bluez-roles.conf` — are overwritten wholesale on every deploy with no
  user-scope backup of any kind, and that is the documented design. **Any brief still describing
  a one-time `.ry.orig` for a user file is describing 7.175.x.** The operative advice changes
  with it: a hand-edit to any user file is lost on the next deploy with nothing to recover from,
  so per-user overrides belong in a *different* file that the profile does not manage.
- **Lockstep remainder, still open:** the installer's HUD body moved at 7.229.0 and 7.232.0 (521
  B) and is asserted directive-by-directive from a 21-literal list in `_verify_static_user` that
  must move with the generator. The owner's standalone MangoHud profile reconciles toward the
  installer; **re-diff before assuming either direction**, and note that §3 G-9 would touch the
  generator in both scripts *and* that literal list.

### T2 — Managed config values. Root, no reboot, self-heals on the next deploy.

Everything here is Tier-1 under §8f: the generator rewrites the file wholesale, so a bad value
cannot orphan. **All of it is a two-script edit.** T2-8 is closed by the artifact (§1b).

- **T2-2 · nftables rule order — KEEP, settled.** The profile places `ct state invalid drop`
  before `iif "lo" accept`. Gentoo's reference workstation ruleset uses that order; nftables.org
  and the ArchWiki put loopback first. **There is no upstream rule either way**, and no
  documented case of legitimate loopback traffic classified `invalid` on a host doing neither
  NAT nor policy routing. If a FIX is argued it is a pure order swap, `nft -c` gated,
  re-validated by `_post_nft`, and since 7.258.0 `_vss_nft` asserts every rule line of the body
  — so the swap moves no assertion. IMPACT Low · RISK Low.
- **T2-3 · `energy_uj` permission drop-in — DECLINED, do not re-offer.** T0-4 returned mode 400.
  The fix would be a **19th managed file**, moving oracle counts on both scripts, and it
  re-opens the **PLATYPUS** RAPL side channel. It is also pointless: MangoHud reads `cpu_power`
  from the APU `gpu_metrics` metric on this box, never from RAPL (§4). **A recommendation to add
  the drop-in must address PLATYPUS explicitly.**
- **T2-4 · `amd_pstate=active` restates the CachyOS compiled default**
  (`X86_AMD_PSTATE_DEFAULT_MODE=3` = Active/EPP; linux-cachyos 7.3 config re-read 2026-11-22),
  so the token changes nothing on this kernel. **KEEP** — the profile does not own the kernel
  package and a rebuild could flip the default. Belt-and-braces, not load-bearing; contrast
  `pcie_aspm.policy=performance` and `iommu=pt`, where the config option is unset and the token
  is what switches the behavior. Since 7.260.0 ry-verify reads `amd_pstate/status` back against
  the token, so a flipped default would surface.
- **T2-5 · the vendor owns two sysctl paths, and the second one wins for swappiness.**
  `95-ry-overrides.conf` loads after CachyOS's `70-cachyos-settings.conf` (twelve keys in
  `cachyos-settings 1:1.4.5-1`, a different twelve from 1:1.4.1-1 — §8c). The vendor file still
  sets `vm.swappiness=100`, `vm.page-cluster=0` and `kernel.nmi_watchdog=0`; the profile
  re-asserts `nmi_watchdog=0` at priority 95 and adds both watermark keys, which the vendor does
  not set. **The same package ships `/usr/lib/udev/rules.d/30-zram.rules`, which sets
  `SYSCTL{vm.swappiness}="150"` and writes `N` to `/sys/module/zswap/parameters/enabled` when
  zram0 initializes** (zram-generator: `zram-size = ram`, zstd, priority 100). The live
  swappiness on this host is therefore **150**, not 100. Consequences: G-3's residue is 150
  against the wiki's 180, and T4-1's fallback-entry zswap window closes at zram init. No action;
  recorded so the next pass neither adds a key the vendor owns nor reports 150 as drift.

### T3 — Kernel command line. Root + reboot. Reversible, but costs a boot cycle.

The cmdline is charset-gated (`^[A-Za-z0-9._,=-]+$`) and count-asserted at **15** in both
scripts. It is emitted **twice** (`/etc/kernel/cmdline` and `LINUX_OPTIONS` in
`/etc/sdboot-manage.conf`) and verified **four times** — both static blocks, runtime
`/proc/cmdline`, and `_vrk_param_rejects` reading the boot ring buffer — **plus two readbacks**:
`_vrkm_module_params` reads back all eight sysfs-readable module tokens (seven since 7.198.0,
`processor.max_cstate` as root since 7.266.0) and `nowatchdog` through
`/proc/sys/kernel/watchdog`, and since 7.260.0 `_vrk_cpu_state` compares `amd_pstate/status`
against `amd_pstate=`. A one-token change is never +/-1 anywhere. `_vsb_entry_options` asserts
every non-fallback `linux` entry carries every token (efi and chainload entries skipped since
7.247.0); `_vsb_sdboot_dropins` WARNs when a packaged drop-in could override `LINUX_OPTIONS`.

- **T3-1 · `processor.max_cstate=1` — measured (T0-1), then retired to KEEP by maintainer
  decision.** It blocks deep CPU idle and compounds with DPM pinned `high`; the owner accepted
  that cost against idle-exit latency. **Do not re-propose removal on power grounds without a
  measurement that beats T0-1.** The 85 W PPT caps peak regardless, so the metric is idle, not
  the load ceiling. **The floor framing follows the governor:** at this pin the governor is
  `powersave`, so the CPPC floor is `scaling_min_freq` (`policy->min`) and EPP 0 steers boost;
  under `performance` the floor would be nominal (commit 0c411b39; `bios_min_perf ?:
  nominal_perf` at v7.3 and 7.4-rc3). Either way the profile does not "pin the CPU at max clock"
  — it removes deep idle exits and hands the boost decision to firmware. Describe it that way.
- **T3-3 · `fsck.mode` REVERSED to `force` at 7.195.0 — quantify, do not re-litigate.** The
  7.158.0 edition recorded `force -> auto` as a shipped TUNE on the grounds that the root FS is
  ext4 (T0-3) and `force` therefore ran a full `e2fsck` every boot. The maintainer has reversed
  that decision. **The cost is unchanged and is what the audit must keep on the record:** with
  `fsck.mode=force` and `fsck.repair=yes`, every boot runs a full check of an ext4 root rather
  than the mount-count/interval-driven check `auto` allows, and boot time scales with the
  filesystem, not with the workload. `fsck.mode=` is **systemd-side, not in
  `kernel-parameters.txt`** — cite `systemd-fsck(8)`, and note the §7 regression form now
  expects `force`. This is a recorded decision under rule 8: argue against it explicitly with a
  boot-time measurement, or leave it alone.
- **T3-4 · The ASPM pair — CONFIRMED load-bearing by T0-2**, which measured every link `ASPM
  Disabled`. The pair is **complementary, not redundant**: the global policy governs link state,
  the module option disables at the MT7925 endpoint. **`pcie_aspm=off` means "don't touch ASPM
  at all" and does NOT disable it — never propose it as an equivalent.** Both halves are read
  back since 7.198.0 — `pcie_aspm.policy` by bracket match, `mt7925e.disable_aspm` as a bool
  (§9). Mechanism and citations in §4; the mt7925 probe force-disables ASPM for MT7927 hardware
  only, so it does not cover this MT7925.
- **T3-6 · the cmdline is fifteen tokens and the fallback still strips all of them.** The
  arithmetic every downstream claim depends on: emitted cmdline = **15 tokens + `rw` +
  `root=UUID=`**, seventeen fields, and ry-install's README says "plus the 15 kernel tokens"
  correctly. `KERNEL_PARAMS` went 14 → 15 (7.199.0, `ttm.pages_limit`) → 16 (7.204.0,
  `nowatchdog`) → 15 (7.217.0) and has held at 15 through 7.302.0 — a round trip the count alone
  cannot see. No action — this is the anchor row, not a finding.
- **T3-7 · `nowatchdog` returned at 7.204.0 — KEEP, recorded.** kernel-parameters.txt (v7.3 and
  7.4-rc3): "Disable both lockup detectors, i.e. soft-lockup and NMI watchdog (hard-lockup)".
  linux-cachyos builds `SOFTLOCKUP_DETECTOR=y` and `HARDLOCKUP_DETECTOR=y`, so the token has
  something to turn off; with `kernel.nmi_watchdog=0` already set twice (profile and vendor),
  its net new effect is the **soft-lockup detector**. ry-install's README calls it the CachyOS
  `sdboot-manage.conf` default, and ry-verify reads it back as `/proc/sys/kernel/watchdog` = 0.
  Cost side, costed in §6: a hung CPU no longer produces a lockup splat.

### T4 — Boot chain, firewall handoff, detector severity. Reboot + recovery exposure.

- **T4-1 · Fallback-entry exposure — open, and now conditional on an image existing.**
  `LINUX_FALLBACK_OPTIONS="quiet"` strips all 15 params from any fallback entry, but
  systemd-boot-manager 21-1 writes that entry **only when a fallback initramfs image exists**,
  and mkinitcpio 42.2's preset template builds `PRESETS=('default')` alone — a fallback image
  appears only where a preset was created from an older template or edited by hand (ry-install's
  README records the same). Gate it first: a `*-fallback.img` in `/boot` and `fallback` in the
  preset's `PRESETS` (§7). Where it exists, the fallback differs on: IOMMU **translated
  DMA-lazy** rather than passthrough (more isolation, more overhead — the *inverse* of the tuned
  entry); IPv6 enabled, behind a ruleset that handles it; ASPM at firmware default with the
  endpoint option absent — **the only boot path here where ASPM is not disabled**; no C-state
  cap; the soft-lockup detector back on (sysctl.d keeps the NMI watchdog off with
  `kernel.nmi_watchdog=0`); **default fsck keys**, so the fallback checks *less* aggressively
  than the tuned entry; and `zswap` back on — **but only until zram0 initializes**, when the
  vendor's `30-zram.rules` writes `N` to it on every entry (T2-5), so the stacked-compression
  concern shrinks to the early-boot window. Confirm the window is accepted or flag it. **Verify
  will never surface it** — `_vsb_entry_options` skips `*-fallback.conf` by design (§9). T4-9
  removes the entry altogether once systemd-boot-manager 22 ships.
- **T4-3 · `timeout 0` + `DEFAULT_ENTRY manual` + `REMOVE_EXISTING=yes`** wipes foreign BLS
  entries (EFI-resident loaders untouched). Recovery is live-USB -> chroot. With `timeout 0` and
  no saved EFI variable, a fresh ESP falls back to sd-boot's own sort order until the menu is
  used once. UKI is out of scope. Since 7.260.0 both scripts require the ESP at `/boot` with
  `$BOOT` on it — ry-install refuses XBOOTLDR at preflight and `_vsb_esp_layout` FAILs it.
  **Adjacency:** a packaged drop-in under `/usr/lib/sdboot-manage.conf.d` or
  `/etc/sdboot-manage.conf.d` would silently outrank the managed `LINUX_OPTIONS`, and
  `_vsb_sdboot_dropins`' WARN is the only signal; since 7.243.0 and 7.250.0
  `_vsb_mkinitcpio_dropins` WARNs the same way for `/etc/mkinitcpio.conf.d` and for a preset
  `_config` that bypasses `mkinitcpio.conf`.
- **T4-4 · ufw masked, not removed — the nftables-first gate.** `_configure_services_mask` runs
  the gate only when `ufw.service` is in `$MASK`: `_csm_enable_nftables_first` — returning 1
  with `NFT_PRE_ENABLE_UNMANAGED` when `nftables.service` is not an `EXPECTED_SERVICES` member
  ("the default-deny cannot be confirmed live before the ufw flush") — otherwise skips if
  `_nft_input_drop_live` already sees a default-deny input chain, else enables `nftables.service
  --now` and re-checks, a lapsed sudo reading `NFT_PRE_ENABLE_LAPSE`; then
  `_csm_prepare_ufw_masking $_nft_live`, which returns 0 when the `ufw` binary is absent
  (nothing to flush, the mask proceeds), returns 1 with `UFW_MASK_DEFERRED` when the ruleset is
  unconfirmed — **a WARN since 7.203.0** — and otherwise runs `ufw --force disable` on an active
  ufw before the mask (`UFW_RULE_FLUSH_OK|FAIL|LAPSE|SKIP`, then `SECURITY_POSTURE`). Since
  7.243.0 a `ufw.service` that is **already masked** while nftables is down or unprobed returns
  2 behind a loud `SECURITY:` warning that names the fix. The closing SECURITY note is a WARN on
  the first masking run and **INFO once `ufw.service` is already masked** (7.206.0). A return of
  1 removes `ufw.service` from that run's safe-mask set, leaving ufw's rules in place. Rationale
  unchanged: `mask --now` plus `ufw-init stop` flushes ufw's rules, so masking first would open
  an unfirewalled window. The oneshot question stays answered in code: the script judges by live
  policy-drop, and its own OK text says "oneshot: unit state reads inactive". Keys:
  `NFT_PRE_ENABLE_SKIP|OK|FAIL|LAPSE|UNMANAGED`, `UFW_MASK_DEFERRED`,
  `UFW_RULE_FLUSH_OK|FAIL|LAPSE|SKIP`, `SECURITY_POSTURE`. **Still to validate on a live host:**
  a host where ufw is installed *and* active, and that a withheld mask leaves ufw's rules intact
  rather than half-flushed. **Split note:** the whole mechanism is install-side; ry-verify only
  observes the outcome — a withheld mask shows up on the next `--verify` as
  `_verify_static_services` failing `ufw.service` with `expected: masked` (INFO only when the
  unit is not installed at all), `_vrsv_chk_nftables` judges the ruleset by live policy-drop
  just as the installer does, and since 7.234.0 `_vrsv_fw_posture` prints the ufw unit state
  beside the live nft rule count as INFO.
- **T4-5 · Orphan-detector severity — a design question, not a gap.** Six detectors ship and
  none sets DRIFT: `_vss_modprobe` WARNs on unmanaged `60-ry-*.conf`, `_vssv_orphan_masks` INFOs
  on masked units absent from `$MASK`, `_vsb_sdboot_dropins` and `_vsb_mkinitcpio_dropins` WARN
  on drop-ins that outrank a managed conf, `_vsu_wireplumber` WARNs on other WirePlumber config
  that sets `bluez5.roles`, and `_vsc_strays` INFOs on unmanaged files beside a destination.
  **`--check` records only `MODPROBE_STALE_DROPIN` and `MASK_ORPHAN`, to JSONL; the other keys —
  `SDBOOT_DROPIN_PRESENT`, `MKINITCPIO_DROPIN_PRESENT`, `WP_ROLES_SWEEP`, `STRAY_SWEEP` — are
  `--verify` output only** (the previous edition listed `SDBOOT_DROPIN_PRESENT` as a `--check`
  record; it never was — §5). Reasoning on file: a re-run cannot clear any of them, so exit 10
  would go permanently non-zero and train the operator to ignore it; mask ownership is genuinely
  **unattributable**, which is why it is `_info`. **Counter-argument to test: an INFO in a long
  run is easy to miss and JSONL is only read deliberately.** Any promotion to DRIFT must address
  desensitization *and* name which detector it applies to. **All six live in ry-verify alone** —
  the detector severity question has no installer half.
- **T4-9 · NEW · WATCH — systemd-boot-manager 22+ changes the entry format.** The cachyos repo
  ships **21-1** (mirror listing, 2026-11-22), while CachyOS-PKGBUILDS master is at **24**: its
  `sdboot-manage` builds a regular entry's `options` from `/etc/kernel/cmdline` plus
  `LINUX_OPTIONS` (from 23; 22 ignored `LINUX_OPTIONS`), and writes no fallback entry. Against
  this profile that means **every managed token twice** — harmless, both copies carry the same
  value — and **no fallback entry**, which retires T4-1. ry-verify's entry and cmdline checks
  are presence-only, so a doubled line still reads "all 15 kernel parameters present", and
  `--check` compares `/etc/kernel/cmdline` bytes, which do not change. **Do not act before the
  repo ships ≥ 22**; then the clean shape is tokens in `/etc/kernel/cmdline` only, an empty
  `LINUX_OPTIONS`, a matching ry-verify sdboot check, and `LINUX_FALLBACK_OPTIONS` retired — a
  two-script edit that moves the sdboot body and its §8e fence. ry-install's README already
  documents both version steps. IMPACT Low · RISK Low.

### T5 — Closed and protected. Do not recommend changing these.

Flag a direct upstream contradiction as a **note**; never as a FIX.

- **DNS — three layers, and the profile owns none of them.** The host pins **nothing**: no
  `DNS=`, no `DNSOverTLS=`, no `DNSSEC=`, no NetworkManager `[global-dns]` — it takes per-link
  DHCP DNS from the router in plaintext, by design, and the router forwards to AdGuard over
  **DoT** with DNSSEC validated there. **Do not propose host-side DoT:** the router's DNS
  Privacy Protocol is WAN-side only, so `DNSOverTLS=yes` would TLS-handshake a plaintext-only
  resolver and, failing closed, take DNS down. In foreign mode (T0-8) the drop-in binds only
  resolved-routed queries anyway. Quantify the residual in §6 and stop.
- **`GPU_DPM_LEVEL=high`, not `profile_peak`.** `high` forces the highest power state with clock
  and power gating still active — the shipped comment says exactly that ("high pins clocks,
  gating stays active"); the `profile_*` modes disable gating and are scoped by the kernel docs
  to profiling work (`amdgpu_pm.c` at v7.3). Evaluate `high` vs `auto` on frametime evidence
  only (§3d), and see §3b G-5 for why `manual` is not a free upgrade. The udev comment
  interpolates the level, so the `profile_peak` variant now measures udev **849 B** (+16, two
  substitutions, against the 833 B body) — recorded so it is never re-measured.
- **`CPUPOWER_GOVERNOR=powersave` is an owner decision (7.217.0, 2026-09-25) — the third flip in
  thirteen minor versions, and unchanged through 7.302.0.** 7.204.0 powersave, 7.211.0 back to
  performance after a reported loss of performance, 7.217.0 powersave again with the comment
  "CPPC floor at min; EPP performance steers the firmware". No frametime measurement exists on
  record for either direction. **Argue against it only with a §3d A/B** (1% lows, same scene,
  PkgWatt framed) — never with "the performance governor is the maximum", which describes the
  floor, not the boost path EPP 0 already requests.
- **The udev EPP write is the operative CPU performance control** (mechanism in §4, re-verified
  at v7.3 and 7.4-rc3). Under the `performance` governor it was a redundant no-op — EPP was
  forced to 0 and any `epp > 0` write returned -EBUSY. Under the shipped `powersave` governor
  EPP writes are live, and `performance` (EPP 0) is what steers the firmware toward boost.
  Hotplug-safe by construction: the rule fires on `add|change`.
- **Neither `dynamic` nor `custom` is an `EPP_PREFERENCE` value, and neither may become one.**
  At v7.3 and 7.4-rc3 `energy_perf_strings[]` holds seven entries — `default performance
  balance_performance balance_power power custom dynamic` (7.4-rc3 moves the array into
  `amd-pstate.h`). `custom` names raw numeric values and is rejected with -EINVAL as a written
  string; `dynamic` hands EPP to platform-profile-driven selection and is rejected with -EBUSY
  only under the performance policy — **so under the shipped powersave governor it is reachable
  on 7.3**. `_RY_EPP_LEVELS` (5 members) excludes both by standing rule: the profile pins EPP,
  and a level list that "catches up" with the kernel would hand EPP to a policy the profile does
  not verify.
- **`processor.max_cstate=1` is protected by maintainer decision**, not by absence of evidence
  (T3-1). `clearcpuid=umip` shows the other outcome: the maintainer reversed his own KEEP at
  7.160.0 — and `fsck.mode` (7.195.0), the governor (three flips), `ttm.pages_limit` and the
  boosters show reversals running both ways. **A recorded decision is closed, not permanent.**
- **No cuts from either script.** `WINEDEBUG=-all`, BlueZ `AutoEnable`, NM `wifi.backend`,
  `cachyos-gaming-meta`, `MODULES=(amdgpu)`, `lib32-mesa` all stay.
- **BlueZ LE Audio stays off (owner order, 2026-10-27).** The managed `main.conf` carries no
  `Experimental` or `KernelExperimental`, so the two `bap_*` roles in `WP_BLUEZ_ROLES` idle
  until BlueZ enables LE Audio; ry-install's README documents that. HFP/HSP are left out of the
  roles by design, with a documented per-host opt-in (README). Neither is a candidate.
- **The PKGS_ADD orphan is not to be "fixed" with a state file.** A package dropped from
  `PKGS_ADD` stays installed forever and nothing can see it — the 7.198.0 → 7.200.0 booster
  round trip is the live example: both packages stayed on the host until they were removed by
  hand on 2026-09-19. Detection needs a persisted manifest, which adds its own drift surface.
  Documented rather than built.
- **No version gates, by design.** No kernel floor, no Mesa floor, no advisory comment — nothing
  in either script gates on a kernel version, and the MODULES check against each *installed*
  kernel (7.219.0) is a consistency check, not a floor. Treat it as a posture to evaluate, not
  an oversight.
- **Removed and still absent — each is a validation question, never a candidate:**
  `tsc=reliable`, `8250.nr_uarts=0`, `clearcpuid=umip`, `amd_iommu=on`, `amd_iommu=off`,
  `ttm.pages_limit` (cmdline); `AMD_VULKAN_ICD`, `DXVK_LOG_PATH`, `VKD3D_CONFIG`,
  `PROTON_ENABLE_WAYLAND`, `PROTON_FSR4_RDNA3_UPGRADE`, `FSR4_UPGRADE`, `PROTON_FSR4_UPGRADE`,
  `FSR4_WATERMARK`, `PROTON_FSR4_INDICATOR` (env); `ddcutil`, `git-delta`, `dmemcg-booster`,
  `plasma-foreground-booster` (packages); `modemmanager.service` (mask); both
  `net.core.netdev_budget` keys and `vm.swappiness` (sysctl); the WirePlumber soft-mixer drop-in
  (7.229.0); ry-verify's `--report` (7.264.0); `RY_REMOTE_PLAY_PORTS`; the preemption advisory;
  `-T0`; `pcie_aspm=off`; `RY_INSTALL_SKIP_KERNEL_FLOOR_CHECK`; `RY_NO_NTP_REMEDIATION`;
  `clearcpuid=514`; `archlinux-contrib`; the standalone `60-ry-blacklist-amdxdna.conf` and
  `60-ry-mt7925e.conf` drop-ins (both filenames are actively swept for). **Precedent:**
  `mt7925e.disable_aspm=1` was removed at 7.102.x and re-added at 7.129.0, `fsck.mode=force`
  returned at 7.195.0 and `nowatchdog` at 7.204.0 — removals are not permanent, but a re-add
  needs the same evidence bar as a FIX.
- **Do not** remove the ICMPv6 base accept as dead code under `ipv6.disable=1` (it exists for
  the fallback entry); do not flag the inbound-ping accept (`_vss_nft` hard-fails on its
  absence); do not propose sleep-hook re-assert workarounds (all five sleep targets are masked,
  so there is no resume path and the udev `ACTION=="add"` rule is the only event that matters);
  do not flag a low MangoHud `vram` reading on UMA (it reports the BIOS carveout only — `ram`
  carries the shared pool); do not propose per-key sysctl annotation (the generator emits one
  header comment and one `key = value` line per entry, and never did otherwise).

---

## 3. Gaming and performance — the standing hunt

The action queue closes items faster than it opens them, and that is a property of the
artifact, not evidence that the box is at its ceiling. This section is the **open candidate
space**: what could still move frametimes on this hardware, what each lever costs, and what
evidence would settle it.

**Nothing here is a recommendation until its gate returns.** Every row carries a gate, a tier
from §2 and a source. Rows without a documented mechanism are marked UNCERTAIN and stay that way
— an invented flag is worse than an empty section. **§11 rule 10 requires every G-item to come
back each rebase with its gate state**; this edition returns all twenty-six and adds none. **No
row changed state because the owner acted** — the first rebase with no adoption, decision or
revert. Four rows moved because upstream did: G-24's kernel is the distribution's now, so its
gate shrinks to one `uname -r`; G-14's head moved, so A2 has something to find; G-15's gamescope
and G-6's Mesa moved a release line each. G-9's HUD grew two directives and stayed unable to
log. **Adopted is not measured** (§11 rule 13): no row below carries a frametime result, and
that absence is itself the finding G-9 exists to fix.

### 3a. Already at maximum, or decided — no headroom to argue on these axes

Do not re-propose anything in this table as an improvement. A DECIDED row is closed by a
recorded owner decision (§11 rule 8), not by a maximum.

```
║ AXIS                ║ STATE          ║ WHY THERE IS NOTHING LEFT                          ║
║─────────────────────║────────────────║────────────────────────────────────────────────────║
║ Display pacing      ║ fixed 60 Hz,   ║ BenQ PD3420Q, 3440x1440, no adaptive sync: a       ║
║                     ║ no VRR         ║ frametime gain under one 16.7 ms frame is          ║
║                     ║                ║ invisible; a stable 60 cap with V-Sync is the      ║
║                     ║                ║ frame (G-7, G-18)                                  ║
║ CPU governor        ║ powersave      ║ owner order 7.217.0, third flip, unchanged through ║
║                     ║ (DECIDED)      ║ 7.302.0; the CPPC floor sits at scaling_min_freq   ║
║                     ║                ║ and EPP carries the performance bias. Argue only   ║
║                     ║                ║ with a §3d A/B                                     ║
║ CPU EPP             ║ performance    ║ the maximum EPP bias; LIVE under powersave — the   ║
║                     ║ (EPP 0)        ║ udev write is the operative control (re-verified   ║
║                     ║                ║ v7.3 and 7.4-rc3)                                  ║
║ CPU floor perf      ║ policy->min,   ║ powersave floors at scaling_min_freq ("CPPC floor  ║
║                     ║ by design      ║ at min"); raising it is G-23's question, and       ║
║                     ║                ║ upstream argues against a high floor on            ║
║                     ║                ║ power-limited parts (0c411b39)                     ║
║ EPP dynamic (7.3)   ║ reachable, not ║ selectable under powersave on 7.3, the             ║
║                     ║ selected       ║ linux-cachyos line now; udev pins performance on   ║
║                     ║                ║ add|change and _RY_EPP_LEVELS excludes it (T5)     ║
║ GPU DPM             ║ high           ║ only profile_peak is above it, and that is a T5    ║
║                     ║                ║ decision, not an untried option                    ║
║ Idle / link latency ║ pinned         ║ max_cstate=1, ASPM disabled globally and at the    ║
║                     ║                ║ MT7925 endpoint, NVMe PS latency 0, USB and BT     ║
║                     ║                ║ autosuspend off — all six module tokens among them ║
║                     ║                ║ read back, max_cstate as root since 7.266.0        ║
║ Memory map ceiling  ║ 2147483642     ║ vm.max_map_count is INT_MAX - 5, the practical     ║
║                     ║                ║ ceiling (the sysctl accepts up to INT_MAX)         ║
║ Swap-in readahead   ║ page-cluster 0 ║ the vendor file sets it; the profile does not need ║
║                     ║ (vendor)       ║ to and should not restate it                       ║
║ Reclaim watermarks  ║ boost 0 /      ║ both ArchWiki zram watermark keys ship; the        ║
║                     ║ scale 125      ║ profile owns both                                  ║
║ THP policy          ║ always         ║ CachyOS default (TRANSPARENT_HUGEPAGE_ALWAYS=y);   ║
║                     ║ (DECIDED)      ║ madvise tried and withdrawn by owner order         ║
║                     ║                ║ 2026-09-25 (G-11)                                  ║
║ Shader cache        ║ 16 G + local   ║ MESA_SHADER_CACHE_MAX_SIZE=16G and                 ║
║                     ║                ║ PROTON_LOCAL_SHADER_CACHE=1 both set               ║
║ RADV perftest       ║ nggc,nircache  ║ owner order 7.212.1 / 7.217.0; both flags parsed   ║
║                     ║ (ADOPTED)      ║ by Mesa 26.3.1; unmeasured (G-6)                   ║
║ HUD OpenGL hook     ║ dlsym, default ║ MangoHud 0.8.4 hooks dlsym by default and never    ║
║                     ║                ║ reads MANGOHUD_DLSYM (master 199227b too); the     ║
║                     ║                ║ shipped =1 adds nothing (G-10)                     ║
║ Governor authority  ║ exclusive      ║ power-profiles-daemon and ananicy-cpp masked, so   ║
║                     ║                ║ nothing competes for the policy — and CachyOS      ║
║                     ║                ║ game-performance runs games unchanged (§3c)        ║
║ Vulkan stack        ║ RADV, unpinned ║ vulkan-radeon + lib32 via chwd, no ICD pin;        ║
║                     ║                ║ VK_EXT_descriptor_heap is default-on               ║
║ Wine sync           ║ ntsync         ║ CONFIG_NTSYNC=m and proton-cachyos defaults to it  ║
║                     ║                ║ (PROTON_NO_NTSYNC is the opt-out); the profile     ║
║                     ║                ║ verifies rather than sets it                       ║
║ Storage queue       ║ none           ║ NVMe scheduler none outranks the CachyOS kyber     ║
║                     ║                ║ vendor rule                                        ║
║ Log noise           ║ silenced       ║ WINEDEBUG, DXVK_LOG_LEVEL, VKD3D_DEBUG and         ║
║                     ║                ║ VKD3D_SHADER_DEBUG all off                         ║
```

**No axis entered or left this table this rebase** — nothing was spent, pre-empted or decided in
eighty-three minor versions, and three rows only re-dated their evidence. The previous edition's
count is corrected in §5: four axes entered at 7.219.0 (display, THP, RADV, HUD hook) and none
from upstream; the governor row was already here and only changed meaning, from "nothing ranks
above it" to "decided, unmeasured". When a candidate is spent, the row does not disappear; it
changes sections.

### 3b. Open candidates, ranked by expected frametime effect

```
║ ID   ║ LEVER                    ║ TIER   ║ GATE STATE — what would settle it             ║
║──────║──────────────────────────║────────║───────────────────────────────────────────────║
║ G-1  ║ 85 W PPT ceiling (BIOS)  ║ BIOS   ║ OPEN. PkgWatt pinned at 85 W under a 10-min   ║
║      ║                          ║        ║ game load => the box is power-bound and every ║
║      ║                          ║        ║ software lever below returns little           ║
║ G-2  ║ GTT / VRAM budget        ║ T5 /   ║ DECIDED. 32 GiB carveout permanent (owner,    ║
║      ║                          ║ owner  ║ 2026-09-06); ttm.pages_limit shipped 7.199.0, ║
║      ║                          ║        ║ dropped 7.217.0 — GTT at the kernel default.  ║
║      ║                          ║        ║ Reopen only by name                           ║
║ G-3  ║ zram sysctl recipe       ║ T2     ║ NARROWED to swappiness — live 150 via vendor  ║
║      ║                          ║        ║ 30-zram.rules, wiki 180 (re-read 26-11-22).   ║
║      ║                          ║        ║ Gate: pswpin/pswpout                          ║
║ G-4  ║ mitigations=off          ║ T3     ║ OPEN. a CPU-bound title measured both ways,   ║
║      ║                          ║        ║ plus an explicit §6 acceptance of exposure    ║
║ G-5  ║ pp_power_profile_mode    ║ T5     ║ BLOCKED. requires DPM manual — blocked until  ║
║      ║ 3D_FULL_SCREEN           ║ gated  ║ T5 reopens; recorded so it is not re-derived  ║
║ G-6  ║ RADV_PERFTEST=           ║ T1     ║ ADOPTED 7.212.1 / 7.217.0, UNMEASURED. A      ║
║      ║ nggc,nircache            ║        ║ per-title RADV_PERFTEST= replaces the global  ║
║      ║                          ║        ║ value — restate both flags                    ║
║ G-7  ║ MESA_VK_WSI_PRESENT_MODE ║ T1     ║ OPEN, reframed. fixed 60 Hz, no VRR: fifo is  ║
║      ║                          ║        ║ the pacing mode; mailbox / immediate only     ║
║      ║                          ║        ║ matter above 60                               ║
║ G-8  ║ bring a 10 GbE link up   ║ host   ║ OPEN. none — this is a cable; it removes the  ║
║      ║                          ║        ║ Wi-Fi latency and jitter class, not the       ║
║      ║                          ║        ║ scheduled router-reboot drop                  ║
║ G-9  ║ MangoHud frametime       ║ T2     ║ OPEN, still. none — it is the instrument      ║
║      ║ logging                  ║        ║ every other gate needs; a three-place edit    ║
║      ║                          ║        ║ against 21 literals (§3b)                     ║
║ G-10 ║ MANGOHUD_DLSYM=1         ║ T1     ║ ADOPTED 7.212.1, INERT. 0.8.4 never reads it. ║
║      ║                          ║        ║ RETIRED as a lever; OpenGL needs the mangohud ║
║      ║                          ║        ║ wrapper (§3c)                                 ║
║ G-11 ║ transparent_hugepage=    ║ T3     ║ DECIDED. madvise tried and withdrawn          ║
║      ║                          ║        ║ 2026-09-25 by owner order; THP stays always.  ║
║      ║                          ║        ║ Never re-offer                                ║
║ G-12 ║ shader-cache shape       ║ T1     ║ TRAP. none — this is a trap to avoid, not a   ║
║      ║                          ║        ║ change to make                                ║
║ G-13 ║ PipeWire quantum         ║ T2 +   ║ OPEN. audible crackle or measured audio       ║
║      ║                          ║ scope  ║ latency under load; a 19th managed file       ║
║ G-14 ║ proton-cachyos build     ║ host   ║ OPEN, LIVE. installed build vs 11.0-20261015  ║
║      ║ currency (A2)            ║        ║ — the head MOVED from 11.0-20260703 (re-read  ║
║      ║                          ║        ║ 26-11-22)                                     ║
║ G-15 ║ gamescope session        ║ per-   ║ OPEN. any title that misses the frame budget  ║
║      ║                          ║ game   ║ at native resolution; mirror 3.17.0-1         ║
║ G-16 ║ CCD-aware core pinning   ║ per-   ║ OPEN. a title whose 1% lows improve when      ║
║      ║                          ║ game   ║ confined to one CCD                           ║
║ G-17 ║ amdgpu.ppfeaturemask     ║ UNCER- ║ UNCERTAIN. do not propose a value — the safe  ║
║      ║                          ║ TAIN   ║ set is undocumented and APU OverDrive on      ║
║      ║                          ║        ║ gfx1151 is not established                    ║
║ G-18 ║ cap the frame rate at    ║ per-   ║ OPEN, PROMOTED. a stable 60 with V-Sync is    ║
║      ║ the panel                ║ game   ║ the target on this panel; a cap also holds    ║
║      ║                          ║        ║ clocks under the 85 W wall                    ║
║ G-19 ║ per-app drirc instead of ║ T1 /   ║ STANDING RULE. any per-title Mesa workaround  ║
║      ║ global env vars          ║ scope  ║ that is currently an ENV_VARS candidate       ║
║ G-20 ║ amdgpu.sg_display=0      ║ T3     ║ OPEN, symptom-gated. observed display flicker ║
║      ║                          ║        ║ or corruption only; never prophylactic        ║
║ G-21 ║ amd_pstate.epp_boost     ║ MONI-  ║ NOT MERGED. 0 occurrences at v7.3 AND at      ║
║      ║                          ║ TOR    ║ 7.4-rc3. Monitor only; never build a kernel   ║
║ G-22 ║ RADV RT Wave32           ║ RET-   ║ RETIRED. default on GFX11+ since Mesa 26.0;   ║
║      ║                          ║ IRED   ║ the release line is 26.3. Nothing to set      ║
║ G-23 ║ amd_pstate_floor_freq    ║ UNCER- ║ GATE FIRST: does the sysfs attribute exist?   ║
║      ║ (CPPC perf priority)     ║ TAIN   ║ Hidden unless X86_FEATURE_CPPC_PERF_PRIO. The ║
║      ║                          ║        ║ only floor lever left under powersave;        ║
║      ║                          ║        ║ upstream argues against a high floor on a     ║
║      ║                          ║        ║ power-limited part                            ║
║ G-24 ║ gfx pipe1 high-priority  ║ kernel ║ KERNEL-DELIVERED, no knob. 7.3 shipped and    ║
║      ║ queue (Linux 7.3)        ║        ║ linux-cachyos builds it. Gate: uname -r on    ║
║      ║                          ║        ║ 7.3+ and no "CP RS64 enable"; measure         ║
║      ║                          ║        ║ compositor pacing, not game FPS               ║
║ G-25 ║ dmemcg-booster +         ║ T2 +   ║ REVERTED 7.200.0 (shipped 7.198.0). amdgpu    ║
║      ║ plasma-foreground-       ║ scope  ║ registers a dmem region for VRAM only (v7.3,  ║
║      ║ booster                  ║        ║ 7.4-rc3); reopen on a GTT region in           ║
║      ║                          ║        ║ amdgpu_gtt_mgr.c                              ║
║ G-26 ║ RADV_FORCE_VRS=2x2       ║ per-   ║ OPEN, image-quality-gated. Mesa: "only for    ║
║      ║                          ║ game   ║ testing purposes"; a frametime gain must      ║
║      ║                          ║        ║ survive a side-by-side image check            ║
```

**G-1 · The 85 W ceiling is the frame of every other row, and the panel is the frame of the
frame.** AMD rates the part 45–120 W (55 W default TDP), Beelink's chassis ceiling is 140 W, and
the BIOS holds a flat 85 W — SPL, Fast PPT and Slow PPT at 85000 mW with STAPM Boost 0 under its
override and TjMax at the default 90 °C, per the BIOS reference companion (1.7.11). T0-1
measured the idle floor at ~21.5 W package; the headroom between that and 85 W is what every
remaining candidate competes for. Owned by the BIOS reference repo, not by this profile — but
any candidate that raises sustained draw is spending the *same* budget, so measure PkgWatt
before and after every one of them. Sustained clocks on a mini-PC are also thermally bound: the
fan profile and the box's placement are real, free, non-software variables. **The display adds a
second ceiling:** a fixed 60 Hz panel with no adaptive sync, so any title that already holds a
stable 60 has no visible headroom left to buy — rank every row below by whether it rescues a
title that *misses* 60.

**G-2 · The GTT / VRAM budget is DECIDED, in both halves.** The owner fixed the BIOS UMA
carveout at **32 GiB permanently** (2026-09-06), declining AMD's small-carveout + large-GTT
recipe; `ttm.pages_limit=20971520` (an 80 GiB GTT ceiling) shipped at 7.199.0 and was **dropped
by owner order at 7.217.0**. The host's 7.255.0 deploy (reported 2026-10-27) carries no
`ttm.pages_limit`, so GTT is back at the kernel default once that boot ran — AMD documents the
default as ~50 % of RAM, and the 2026-08-14 capture measured 47 GiB at this carve; read
`mem_info_gtt_total` once to retire the inference (§7). **Do not re-offer either half**; reopen
only if the owner names it. What stays binding from the research:

- `amdgpu.gttsize` — `amdgpu_drv.c`, `int`, **0600**, and the source comment still reads "This
  parameter is deprecated and will be removed in the future" at v7.3 and 7.4-rc3. **Never
  propose it**; it stays out of `KERNEL_PARAMS`.
- `ttm.pages_limit` — `ttm_tt.c`, `ulong`, **0644**, "Limit for the allocated pages", unchanged
  at v7.3 and 7.4-rc3 — remains the supported knob if the decision is ever reopened, via the
  existing modprobe drop-in or the cmdline, with `_vrkm_module_params`-style readback. AMD's
  RDNA 3.5 page is written for compute, and its GTT-backed-VRAM clause cites an **amdkfd**
  commit (759e764), not the graphics path.
- MangoHud's `vram` readout shows the carveout only — read `gtt` beside it or the picture is
  wrong (T5 prohibition). `RADV_PERFTEST=nogttspill` converts an eviction into an allocation
  failure on a unified part — **never set it** (§3f).

**G-3 · NARROWED to swappiness, and the vendor number was wrong in earlier editions.** The
ArchWiki Zram recipe — re-read 2026-11-22 — is `vm.swappiness=180`,
`vm.watermark_boost_factor=0`, `vm.watermark_scale_factor=125` and `vm.page-cluster=0`. State of
the four on this host:

```
║ KEY                       ║ WANTED ║ SHIPPED BY            ║ STATE                          ║
║───────────────────────────║────────║───────────────────────║────────────────────────────────║
║ vm.page-cluster           ║ 0      ║ vendor 70-cachyos     ║ SATISFIED — do not restate it  ║
║ vm.watermark_boost_factor ║ 0      ║ profile 95-ry         ║ SATISFIED                      ║
║ vm.watermark_scale_factor ║ 125    ║ profile 95-ry         ║ SATISFIED — since 7.195.0      ║
║ vm.swappiness             ║ 180    ║ vendor 30-zram.rules  ║ 150 at zram0 init — the        ║
║                           ║        ║                       ║ residue                        ║
```

The vendor's sysctl file sets 100, but its udev rule sets **150** the moment zram0 initializes,
and that is the value the running box holds (T2-5). So the residual question is **150 against a
wiki recommendation of 180** — narrower and weaker than the 100-vs-180 gap earlier editions
described. Gate it exactly as before: if the session never swaps, swappiness is inert and the
profile should not re-acquire a key it chose to drop. Check `pswpin`/`pswpout` first (§7).
IMPACT Low · RISK Low.

**G-4 · `mitigations=off` is the largest remaining CPU-side lever and a genuine security
regression.** Documented in `kernel-parameters.txt` (present at v7.3 and 7.4-rc3) as a curated
aggregation of the arch-specific mitigation switches. Syscall-heavy and I/O-heavy paths — which
is what a Wine process tree is — pay the most for mitigations, so this is the one cmdline token
that could plausibly move 1% lows on this box. It is also the only candidate here that widens
the attack surface rather than the power envelope. **Quantify only; §6 owns the exposure and it
needs an explicit acceptance, not a benchmark alone.** Note the interaction with
`split_lock_detect=off`, already shipped: the profile has precedent for trading a protection for
latency, so the argument is about degree.

**G-5 · `pp_power_profile_mode` does not compose with the DPM decision.** The amdgpu docs are
explicit: the profile mode is adjustable when `power_dpm_force_performance_level` is `manual`,
and `manual` also hands sclk/mclk level selection to userspace via `pp_dpm_sclk` / `pp_dpm_mclk`
/ `pp_dpm_pcie`. The shipped `high` gives a clock floor with gating still active; `manual` gives
neither unless every level is pinned by hand, and the profiling modes above it disable gating
outright. **So this is not "DPM high plus a gaming profile" — it is a different power model.**
Blocked behind a T5 reopen; recorded here so the next reader does not re-derive it from the
sysfs docs and mistake it for free.

**G-6 · `RADV_PERFTEST=nggc,nircache` — ADOPTED, not measured.** The owner shipped `nggc` at
7.212.1 (2026-09-22) and added `nircache` at 7.217.0 (2026-09-25). Mesa documents `nggc` as NGG
culling for GFX11+ (gfx1151 is GFX11.5) and `nircache` as "cache per-stage NIR for graphics
pipelines"; both are parsed by the 26.3.1 driver (`radv_instance.c`: `RADV_PERFTEST_NGGC`,
`RADV_PERFTEST_NIR_CACHE`), as they were at 26.2.3. Both are `PERFTEST` flags — non-default by
driver decision — and no A/B is on record, so treat the uplift as unproven, not as absent. **The
practical trap:** an environment variable is replaced, not merged, so a per-title
`RADV_PERFTEST=…` launch option silently drops both shipped flags — ry-install's own README says
so. Restate `nggc,nircache` in any per-title value. Still *not* to set: `nosam` (disables the
all-VRAM-visible optimizations — the wrong direction on a unified part), `sam` (spends the
carveout on driver objects), `dmashaders` (non-resizable-BAR systems) and `nogttspill` (G-2).
`rtwave64` is the listed opt-out that confirms G-22.

**G-7 · `MESA_VK_WSI_PRESENT_MODE` — reframed by the panel.** A documented override of the
client-requested present mode: `fifo`, `relaxed`, `mailbox`, `immediate`. On a fixed 60 Hz panel
with no adaptive sync, **`fifo` (V-Sync) is the pacing mode that matches the display**;
`mailbox` and `immediate` only change anything when a title renders above 60, and `immediate`
tears. The earlier "judge it together with VRR" framing is withdrawn (§5). A frame-pacing tool,
never a throughput tool — judge it on a frametime graph. Per-game.

**G-8 · The box games over Wi-Fi with both 10 GbE links down (T0-8).** For online play this
outranks every software row above it: a wired link removes the whole Wi-Fi latency and jitter
class. **It does not remove the daily drop:** that is the router and modem's scheduled 04:05
reboot (host closure, 2026-08-18) — intentional, and a wired link through the same router goes
down with it. `autoconnect-retries-default=0` makes wlan0 come back on its own afterwards and is
asserted since T2-6 shipped. Cost: a cable. The profile's BBR + `fq` sysctls are downstream of
this choice; do not re-tune the stack around a link that is not in use.

**G-9 · The profile's HUD still cannot produce evidence, and every "adopted" row above needs
it.** The body moved twice since the last edition (7.229.0, 7.232.0) and is now **21 active
directives, still no `output_folder`, no `log_duration`, no `toggle_logging`.** Every "evaluate
on frametime evidence only" gate — DPM `high` vs `auto`, the governor decision, G-4, G-6, G-15 —
needs logging. **The edit is a three-place edit:** ry-verify asserts every HUD directive from a
hardcoded literal list in emission order, so a logging block means the generator in both scripts
plus that list — or a per-user override the profile does not manage. With no user-file backup
(T1-4), a hand-added block in the managed file dies on the next deploy, so the per-user route is
the only non-installer route that survives. Still the highest-leverage row in the section,
because it unblocks the others.

**G-10 · `MANGOHUD_DLSYM=1` — ADOPTED, then found INERT at the source.** It shipped at 7.212.1
to cover OpenGL titles. In MangoHud **v0.8.4** — still the latest release — the only reader is
commented out (`src/gl/shim.c`: `// const char* dlsym_enabled = getenv("MANGOHUD_DLSYM");`,
unchanged at master 199227b on 2026-11-22), `bin/mangohud.in` treats `--dlsym` as a no-op
("dlsym enabled by default"), and ry-install's own README records "0.8.4 never reads it". The
upstream README and man page still describe the variable — stale docs, not a reader. **The
OpenGL gap it was meant to close is still open:** `MANGOHUD=1` enables only the Vulkan implicit
layer (`enable_environment: MANGOHUD=1`; "Vulkan only" in the upstream README), so an OpenGL
title needs the `mangohud` wrapper in its launch options. **RETIRED as a lever** — a source read
is a measured null, and it retires the row permanently (§3d). Removing the member is a cosmetic
Tier-1 edit with no frametime effect either way; it is the owner's call, not a recommendation.

**G-11 · THP policy — DECIDED.** `transparent_hugepage=` is documented with
`always|madvise|never` (present at v7.3 and 7.4-rc3), and linux-cachyos builds
`TRANSPARENT_HUGEPAGE_ALWAYS=y` (7.3 config). The owner tried `madvise` and withdrew it on
2026-09-25, and it never reached a published release; THP stays at the CachyOS default `always`.
**Never re-offer.** The mechanism note stays for context only: kcompactd's proactive compaction,
which keeps 2 MiB blocks free for THP, is the work `vm.compaction_proactiveness=0` suppresses,
so the two levers argue with each other.

**G-12 · A shader-cache trap to avoid, not a change to make.** Mesa documents that
`MESA_DISK_CACHE_SINGLE_FILE=1` selects the Fossilize DB implementation and that **this
implementation does not support size limits via `MESA_SHADER_CACHE_MAX_SIZE`** — so any future
"use Steam's precompiled Fossilize caches" suggestion would silently void the profile's 16 G
pin. Record it; do not act on it.

**G-13 · Audio latency has the packages but no configuration.** `rtkit` and
`realtime-privileges` are both in `PKGS_ADD`, and since 7.220.0 `pipewire-jack` is too, so the
privilege half is done, but nothing configures the PipeWire quantum. A drop-in would be a **19th
managed file** — oracle counts move on both scripts and the scope-addition argument from T2-3
applies in full. The 7.256.0 WirePlumber roles drop-in shows the shape such a file takes now: a
user destination, a try-restart post-hook, a static check and a `pactl` readback. Per-user
first; only promote if it measures.

**G-14 · Proton build currency is the cheapest recurring uplift on the list, and this rebase it
returns something.** proton-cachyos carries the FSR4 upgrade path and the Wayland and ntsync
work that the profile has stopped setting variables for. **Head re-checked 2026-11-22:
`cachyos-11.0-20261015-slr` (and `-native`), the mirror at 1:11.0.20261015-1** — the first move
since 11.0-20260703, so a host that has not updated since July is a build behind. This is
advisory read A2 and it should return every rebase.

**G-15 · gamescope buys more on an iGPU-class part than any sysctl in this brief.** A nested
compositor with a fixed render resolution, FSR/NIS upscaling and a frame limiter converts the 85
W ceiling from a hard wall into a dial — and on a 60 Hz panel, a title that misses 60 at
3440x1440 is exactly where upscaling pays. Nothing to install: the mirror ships 3.17.0-1, and
`cachyos-gaming-applications` in `PKGS_ADD` pulls it in (with `cachyos-gaming-meta`, MangoHud
and Steam). Per-game launch option, zero profile surface, fully reversible: the ideal shape for
a candidate on this box.

**G-16 · Core placement.** 16C/32T across two CCDs; a few engines lose 1% lows to cross-CCD
traffic. `taskset` in the launch options is the whole mechanism. Per-game, no profile surface,
and it is a measurement before it is a recommendation.

**G-17 · `amdgpu.ppfeaturemask` — UNCERTAIN, and staying that way.** Re-verified at v7.3 and
7.4-rc3: a real module param (`hexint`, 0444, `amdgpu_drv.c`), which is exactly why it is
dangerous — the safe value set is undocumented, the meaningful bits differ per ASIC generation,
and OverDrive support on an APU of this class is not established. **Do not propose a value.**

**G-18 · A frame cap at the panel is the primary strategy on this box, not a tweak.** With a
fixed 60 Hz display and no adaptive sync, the target is a **stable 60 with V-Sync**: frames
above 60 are never shown, and the frametime graph under a hard power ceiling shows the
sprint-throttle-recover oscillation that a cap removes. Capping at 60 also holds clocks steady
under the 85 W wall and hands the unused budget back as consistency. Three real mechanisms, in
order of scope: DXVK's `dxgi.maxFrameRate` / `d3d9.maxFrameRate` in a `dxvk.conf`, MangoHud's
`fps_limit`, and gamescope's own limiter (G-15). **Check the flag spelling against the installed
binary's `--help`** rather than copying one from a brief. Per-game, zero profile surface, and it
composes with G-1's measurement.

**G-19 · The profile ships no drirc, and that is the right place for per-title fixes.** Mesa
reads per-application driver overrides from a drirc file; the profile deliberately sets none
(§8c). When a title needs a RADV workaround, the correct home is a per-app drirc entry, **not**
a new global `ENV_VARS` member that applies to every process on the box. G-7 and G-26 are
written per-game first for exactly this reason. Two globals mark the edges of the rule:
`GSK_RENDERER` (7.195.0) is global because the affected surface is *every* GTK4 application, and
G-6 is the owner's global adoption of two performance flags — a decision, not a workaround, so
it does not breach the rule, but it turns every per-title `RADV_PERFTEST` into a replacement
that must restate them (§3c). Scope a fix to the blast radius of the bug.

**G-20 · `amdgpu.sg_display=0` is a stability lever, not a performance one.** Re-verified at
v7.3: `amdgpu_drv.c`, `int`, 0444, "S/G Display (-1 = auto (default), 0 = disable)", and the
source comment recommends disabling it **"if you experience flickering or other issues under
memory pressure"** — upstream's own framing is symptom-gated, which is the framing this brief
already used. Scatter-gather display lets the display engine scan out of system memory, which on
a unified APU is the normal path. **Gate it on an observed symptom.** Shipping it
prophylactically costs a `KERNEL_PARAMS` slot and forces the display engine into carveout memory
for no measured return — the opposite trade from G-2.

**G-21 · `amd_pstate.epp_boost` — NOT MERGED, monitor only.** Re-checked against
`drivers/cpufreq/amd-pstate.c` at v7.3 **and at 7.4-rc3** (2026-11-22): **zero occurrences in
both.** The RFC posted 2026-07-28 missed the 7.3 merge window and is absent from the 7.4 one,
and the only published benchmark is still Steam Deck / Van Gogh, which does not transfer to
gfx1151. `dynamic_epp` — the machinery it builds on — reads 25 lines at v7.2 and 17 at v7.3 and
7.4-rc3. **Never build a custom kernel for this.** Re-check the occurrence count each rebase;
that one grep is the whole gate.

**G-22 · RADV RT Wave32 — RETIRED.** Default on GFX11+ since Mesa 26.0 and the release line is
26.3, so there is nothing to set — and the envvars page at `main` still lists `rtwave64` as the
opt-out, which is the shape a default takes. Recorded once so a future pass does not rediscover
it as a candidate.

**G-23 · `amd_pstate_floor_freq` — gate on presence first; it is the only floor lever left.**
`drivers/cpufreq/amd-pstate.c` exposes a per-policy `amd_pstate_floor_freq` attribute (present
at v7.3 and 7.4-rc3, 16 occurrences) that raises the CPPC floor perf; its visibility callback
hides it unless `X86_FEATURE_CPPC_PERF_PRIO` is set, and whether Strix Halo advertises that
feature is **not determinable from source** — `ls` the cpufreq directory (§7). If the file is
absent the row retires. Under the shipped `powersave` governor the floor sits at
`scaling_min_freq` by design, so this attribute is the one way to lift it without leaving
powersave. The argument against using it is already in the same driver: commit 0c411b39 moved
the performance-governor floor off `highest_perf` *because* pinning it high "causes frequency
throttling on power-limited platforms", and this box is power-limited at 85 W (G-1). Expect a
null. Tier if ever shipped: a udev `ATTR{cpufreq/amd_pstate_floor_freq}` line in the perf rules
— a Tier-1 generator edit plus a `_vss_udev` grep and a `_vrk_cpu_state` readback in ry-verify.

**G-24 · Linux 7.3 gives GFX11 APUs a second graphics pipe, and it arrives as a high-priority
queue — on the distribution kernel now.** `gfx_v11_0.c` at v7.3 (unchanged at 7.4-rc3) sets
`num_pipe_per_me = 2` for the IP 11.0.x / 11.5.x / 11.7.x case list — GC 11.5.1 included —
whenever `rs64_enable` is false (commits fec62b5e, 2e216b1e). `rs64_enable` is decided from the
PFP firmware header, so `dmesg` prints `CP RS64 enable` when the host is on the other side.
**Nothing to configure and nothing the profile can verify**; the beneficiary is anything that
asks for a high-priority gfx queue (`VK_EXT_global_priority` — gamescope and the compositor).
linux-cachyos builds 7.3 (7.3.5-2), so the gate is now three reads: `uname -r` on 7.3 or later,
`dmesg | grep -c 'CP RS64 enable'` reading 0, and the ring visible under debugfs. Measure
compositor frame pacing while a title saturates the GPU — not the title's own FPS.

**G-25 · The dmem-cgroup boosters were shipped and reverted — the row is closed until a kernel
fact changes.** `dmemcg-booster` and `plasma-foreground-booster` entered `PKGS_ADD` at 7.198.0
and left at 7.200.0 (both removed from the host by hand on 2026-09-19). The reason is
structural, not measured: amdgpu registers a dmem cgroup region for **VRAM only**
(`dmem_cgroup_register_region` in `amdgpu_vram_mgr.c` at v7.3 and 7.4-rc3), and
`amdgpu_gtt_mgr.c` carries **zero** cgroup or dmem references at both — so on this APU the
protection can cover only the 32 GiB carveout, never the GTT pool most of a game's memory lives
in. systemd's native dmem support (PR #37079) is still unmerged: `main` (5371d8f, 2026-11-22)
carries no `dmem` controller. **Reopen trigger: a cgroup region registered from
`amdgpu_gtt_mgr.c`.** If it ever fires, the deciding A/B is a loaded LLM plus a game in front,
and the KDE half needs its `kcgroupsrc` autostart key or its protection is inert.

**G-26 · `RADV_FORCE_VRS` is the one image-quality-for-frametime lever Mesa documents, and it
documents it as a test knob.** The envvars page: per-pipeline vertex VRS rates on GFX10.3+,
"only forced for pipelines that don't explicitly use VRS or flat shading", values 2x2, 1x2, 2x1
and 1x1, "only for testing purposes". On an iGPU-class part bound by 85 W that is a trade a
per-game launch option can make and a system-wide profile cannot. Per-game only (G-19); the gate
is a frametime gain that survives a side-by-side image check on the title's own UI and text —
and on this panel, only for a title that misses 60; a per-title `RADV_FORCE_VRS_CONFIG_FILE`
exists if the global rate is too blunt. Never an `ENV_VARS` member.

### 3c. Per-game and session practice — out of profile scope, recorded once

The profile is system-wide by design and §11 keeps per-game tuning secondary. These are the
practices that belong in Steam launch options rather than in any managed file:

- **`PROTON_ENABLE_WAYLAND=1` per-game.** Removed from `ENV_VARS` at 7.156.0 and closed as a
  global-scope item (T1-2), but upstream's framing was always per-game — aliased as
  `PROTON_USE_WAYLAND=1` (both still map to the `wayland` compat flag in proton-cachyos
  11.0-20261015), and Steam needs `-steamos3` for Steam Input under winewayland. Native Wayland
  skips XWayland's translation layer; it is a per-title decision because input and HDR behavior
  vary. **It also interacts with the shipped SDL ignore list (§8c)**, as ry-install's README
  records: under proton-cachyos the `wayland` flag keeps the list only with
  `PROTON_NO_STEAMINPUT=0`, and the `sdlinput` flag always drops it, so a title that runs either
  can read the Keychron boards as joysticks again.
- **gamescope wrapper** — fixed render resolution plus upscale plus frame limit, applied per
  title (G-15, G-18); the mirror ships 3.17.0-1. **Gotcha worth recording: `MANGOHUD=1` does not
  reach a game running inside gamescope** — the nested compositor needs its own HUD flag, so a
  gamescope-wrapped title silently produces no measurement and no overlay. Check gamescope's
  `--help` on the installed build for the flag, and confirm the HUD actually appears before
  trusting any A/B run done under it.
- **`mangohud` wrapper for OpenGL titles** — `mangohud %command%` preloads the OpenGL shim;
  `MANGOHUD=1` reaches only Vulkan, and the shipped `MANGOHUD_DLSYM=1` changes nothing on 0.8.4
  (G-10). An OpenGL title with no HUD is producing no measurement.
- **A per-title `RADV_PERFTEST=` replaces the session value** — restate `nggc,nircache` in it or
  the title silently loses both shipped flags (G-6). The same holds for any variable `ENV_VARS`
  sets.
- **CachyOS `game-performance` does nothing on this profile** — it switches
  `power-profiles-daemon` profiles, and that service is masked, so it runs the game unchanged
  (ry-install README). Do not add it to launch options expecting an effect.
- **CCD pinning** — `taskset` in front of `%command%` (see G-16).
- **FSR4 on gfx1151 is a measurement, and the profile no longer helps you take it.** Five FSR4
  variables have passed through `ENV_VARS` and out (git `main` history):
  `PROTON_FSR4_RDNA3_UPGRADE` (last at 7.105.9), `FSR4_UPGRADE` (7.105.10 → 7.123.0),
  `PROTON_FSR4_UPGRADE` (out at 7.154.0), `FSR4_WATERMARK` (7.154.0 → 7.181.0) and
  `PROTON_FSR4_INDICATOR` (7.181.0 → 7.195.0). **Nothing ships today.** proton-cachyos
  11.0-20261015 adds its `fsr4` compat flag unconditionally, so the upgrade path runs by
  default; per title, `PROTON_FSR4_INDICATOR=1` still draws the on-screen watermark (it sets
  `FSR_WATERMARK` and `FSR_FG_WATERMARK`), and ry-install's README carries the per-title
  `PROTON_FSR4_UPGRADE` version pin. Engagement can be proven per title; benefit must still be
  read off the frame graph. RDNA 3.5 is not the architecture FSR4 was built for, so an upgrade
  that costs frametime is not an upgrade.
- **True fullscreen** for direct scanout, and **V-Sync on** at the panel's fixed 60 Hz — there
  is no VRR to enable on this display, so tearing-free pacing comes from `fifo` or a capped
  limiter (G-7, G-18).

### 3d. Measurement method — how to earn the evidence

Every gate above resolves to the same three-step protocol. Run it once per candidate, never two
candidates at a time.

1. **Establish the power frame first (G-1).** If PkgWatt sits at 85 W for the whole run, the box
   is power-bound and a clock-side candidate cannot help; re-rank accordingly.
2. **A/B one variable, same save, same scene, same duration.** Compare 1% and 0.1% lows and the
   frametime graph — never average FPS, which hides exactly the stutter these levers target.
3. **Record the result against the candidate ID**, including a null result. A measured null is
   what retires a row from §3b permanently; an unmeasured hunch keeps it alive forever.

The commands are in §7 under "Gaming measurement". **On this panel, step 2 has a third exit:** a
title that already holds a locked 60 cannot show a win — measure only titles that miss 60 or
stutter below it. **This rebase's worked example is a gate that moved without a verdict:**
G-24's kernel shipped, so its first condition went from "wait for 7.3" to one `uname -r` — an
upstream release changes what a gate costs, never what it concludes. The quieter exits stand as
recorded: G-10 left §3b on a *source read* (no reader exists, so no benchmark could find an
effect), G-2, G-11 and G-25 on *owner decisions*, and G-6 shows the trap on the other side —
adopted is not measured, and an unmeasured adoption keeps its uncertainty.

### 3e. Shortlist — what to do first, by effort against return

Ordered by return per unit of effort rather than by raw effect. The first four cost nothing and
touch no managed file.

```
║ #  ║ DO                                   ║ WHY IT IS HERE                                 ║
║────║──────────────────────────────────────║────────────────────────────────────────────────║
║ 1  ║ G-18 + G-7 — cap at 60 with V-Sync   ║ the panel is fixed 60 Hz with no VRR; a stable ║
║    ║ (fifo), per title                    ║ 60 is the whole target, and the cap also       ║
║    ║                                      ║ steadies clocks under 85 W                     ║
║ 2  ║ G-8 — plug in a 10 GbE link          ║ a cable removes the Wi-Fi latency and jitter   ║
║    ║                                      ║ class; no profile surface at all               ║
║ 3  ║ G-14 — confirm the proton-cachyos    ║ one read, and it now returns work: the head    ║
║    ║ build                                ║ moved to 11.0-20261015                         ║
║ 4  ║ G-1 — capture PkgWatt under load     ║ decides whether anything below it is worth     ║
║    ║                                      ║ running                                        ║
║ 5  ║ G-9 — give the HUD a logging path    ║ the only item that unblocks every remaining    ║
║    ║                                      ║ gate, including the governor and G-6           ║
║    ║                                      ║ adoptions; per-user override or a three-place  ║
║    ║                                      ║ edit                                           ║
║ 6  ║ G-15 — gamescope on a title that     ║ upscaling at 3440x1440 is where an iGPU-class  ║
║    ║ misses 60                            ║ part recovers frames; per-game, reversible     ║
║ 7  ║ G-6 / G-26 — per-game Mesa A/B       ║ only on a title that misses 60; restate        ║
║    ║                                      ║ nggc,nircache in any per-title RADV_PERFTEST;  ║
║    ║                                      ║ G-26 also needs an image check                 ║
║ 8  ║ G-4 — measure, then cost it in §6    ║ largest CPU-side lever left and the only       ║
║    ║                                      ║ candidate that widens the attack surface       ║
║ 9  ║ G-3 — check pswpin/pswpout first     ║ demoted: 3 of 4 keys are satisfied and the     ║
║    ║                                      ║ residue is 150 against a wiki 180              ║
║ —  ║ G-23 / G-24 — one read each          ║ G-23 is one ls; G-24 is one uname -r plus a    ║
║    ║                                      ║ dmesg count, and needs no hand                 ║
```

### 3f. Protected in this space — do not re-propose

- **sched_ext.** `scx-tools`, `scx-scheds` and `scx_loader.service` were **rejected by the
  maintainer by name** (2026-08-15) — out of the profile in full: no `PKGS_ADD` member, no
  `EXPECTED_SERVICES` member, no count movement, no gate. This is a decision, not a gap. Do not
  re-propose a sched_ext scheduler unless it is reopened by name.
- **`profile_peak`** — T5, decided, and G-5 records why the sysfs docs make it look freer than
  it is.
- **`amdgpu.gttsize`** — upstream marks it deprecated and slated for removal (re-confirmed at
  v7.3 and 7.4-rc3); if GTT is ever reopened, `ttm.pages_limit` is the supported knob.
- **A small BIOS carveout and a `ttm.pages_limit` re-add** — both owner decisions (2026-09-06;
  7.217.0, 2026-09-25). Reopen only by name (G-2).
- **`transparent_hugepage=madvise`** — tried and withdrawn by owner order on 2026-09-25; THP
  stays `always` (G-11).
- **`dmemcg-booster` / `plasma-foreground-booster`** — reverted at 7.200.0; reopen only on the
  kernel trigger in G-25.
- **`RADV_PERFTEST=nogttspill` and `RADV_PERFTEST=sam`** — both documented at Mesa `main`; both
  spend or forbid the wrong pool on a unified part (G-2, G-6).
- **`EPP_PREFERENCE=dynamic` or `custom`** — 7.3 EPP strings; `dynamic` is reachable under the
  shipped powersave governor on 7.3, and neither may enter `_RY_EPP_LEVELS` (T5).
- **BlueZ LE Audio (`Experimental` / `KernelExperimental`)** — off by owner order (2026-10-27);
  the idle `bap_*` roles are documented, not a gap (T5). HFP/HSP roles are a documented per-host
  opt-in, never a profile candidate.
- **A VRR-based recommendation of any kind** — the panel has no adaptive sync (G-7, G-18).
- **`preempt=` pinning** — the advisory was removed at 7.139.0 r2; the profile has never pinned
  it and a "missing preempt check" is not a finding.
- **Both `net.core.netdev_budget` keys** — measured inert by T0-5 and removed at 7.157.0.
- **`vm.page-cluster`** — the vendor file sets it to 0 already; adding it to `SYSCTL_VALUES`
  would buy nothing and make the profile own a value it does not need to.
- **`pcie_aspm=off`** — does not disable ASPM (T3-4); never an equivalent for the policy token.
- **Host-side DoT and any resolver pin** — T5.
- **Per-key sysctl annotation** and **MangoHud `vram` on UMA** — both are recurring false
  findings (T5).

---

## 4. Settled — do not re-research

Confirmed from primary sources. Re-verify only if a citation is challenged. **VERIFIED** is the
date the claim was last checked against the live source. Every kernel row was re-read at
**v7.3** on 2026-11-22, and at **7.4-rc3** wherever the row names it — including the older-dated
ASPM, IOMMU, mt7925e, r8169 and parameter-doc rows the last edition left for this rebase — and
every row that is a *release* rather than a source (Mesa, linux-cachyos, firmware, packages) was
re-fetched the same day. Rows still carrying an older date are user-space or hardware facts that
were not re-run and did not need to be, plus the GitHub issue rows this session could not read.

```
║ CLAIM                          ║ VERDICT / SOURCE                                 ║ VERIFIED ║
║────────────────────────────────║──────────────────────────────────────────────────║──────────║
║ performance governor vs a      ║ REJECTS: epp > 0 under                           ║ 26-11-22 ║
║ non-max EPP write              ║ CPUFREQ_POLICY_PERFORMANCE returns -EBUSY via    ║          ║
║                                ║ pr_debug (never in default dmesg) at v7.3;       ║          ║
║                                ║ 7.4-rc3 exempts the performance value itself,    ║          ║
║                                ║ which is 0 on a non-hybrid part, so nothing      ║          ║
║                                ║ changes here. "performance" maps to epp 0 and is ║          ║
║                                ║ accepted — under THAT governor the udev write is ║          ║
║                                ║ a redundant no-op. MOOT for the shipped state    ║          ║
║                                ║ since 7.217.0: under powersave EPP writes are    ║          ║
║                                ║ live                                             ║          ║
║ dynamic_epp availability       ║ v7.2: 25 lines, default false, blocks ALL manual ║ 26-11-22 ║
║                                ║ EPP writes with -EBUSY; T0-6 read "disabled".    ║          ║
║                                ║ v7.3: the sysfs file is REMOVED (32692fcf; 17    ║          ║
║                                ║ lines at v7.3 and 7.4-rc3) and dynamic EPP is    ║          ║
║                                ║ the per-CPU EPP VALUE "dynamic" (b7294b62) —     ║          ║
║                                ║ rejected -EBUSY only under the performance       ║          ║
║                                ║ policy, so it is selectable under the shipped    ║          ║
║                                ║ powersave governor                               ║          ║
║ amd_pstate.epp_boost           ║ NOT MERGED. ZERO occurrences in amd-pstate.c at  ║ 26-11-22 ║
║                                ║ v7.3 AND at 7.4-rc3; the RFC missed the 7.3      ║          ║
║                                ║ window and is absent from 7.4. The Steam Deck    ║          ║
║                                ║ benchmark does not transfer to gfx1151. G-21     ║          ║
║ amd_dynamic_epp= boot param    ║ v7.2: early_param present. v7.3: the CODE        ║ 26-11-22 ║
║                                ║ dropped it — only amd_pstate= and amd_prefcore=  ║          ║
║                                ║ register — while kernel-parameters.txt still     ║          ║
║                                ║ listed it; 7.4-rc3 drops it from the doc too,    ║          ║
║                                ║ ending the lag. Never set it; on 7.3 and later   ║          ║
║                                ║ it is a no-op                                    ║          ║
║ CPU floor by governor          ║ performance policy: MinPerf = min(nominal_perf,  ║ 26-11-22 ║
║                                ║ max_limit_perf) at v7.2; bios_min_perf ?:        ║          ║
║                                ║ nominal_perf at v7.3 and 7.4-rc3 (0c411b39 —     ║          ║
║                                ║ pinning at highest "causes frequency throttling  ║          ║
║                                ║ on power-limited platforms"). Any other policy — ║          ║
║                                ║ the shipped powersave — sets MinPerf from        ║          ║
║                                ║ policy->min (scaling_min_freq). Basis for §3a,   ║          ║
║                                ║ T3-1, G-23                                       ║          ║
║ amd_pstate_floor_freq          ║ EXISTS at v7.3 and 7.4-rc3 (16 occurrences; 14   ║ 26-11-22 ║
║                                ║ at v7.2); its visibility callback requires       ║          ║
║                                ║ X86_FEATURE_CPPC_PERF_PRIO, and Strix Halo's     ║          ║
║                                ║ feature bit is NOT determinable from source —    ║          ║
║                                ║ gate on ls. G-23                                 ║          ║
║ EPP string set                 ║ v7.2: SIX — default performance                  ║ 26-11-22 ║
║                                ║ balance_performance balance_power power custom.  ║          ║
║                                ║ v7.3 and 7.4-rc3: SEVEN, adding dynamic (7.4-rc3 ║          ║
║                                ║ moves the array into amd-pstate.h). custom       ║          ║
║                                ║ returns -EINVAL as a written string (raw values  ║          ║
║                                ║ only). 7.4-rc3's per-SoC EPP values cover hybrid ║          ║
║                                ║ Zen 6 client parts only. _RY_EPP_LEVELS has FIVE ║          ║
║                                ║ and is correct. T5                               ║          ║
║ amd_pstate default mode on     ║ X86_AMD_PSTATE_DEFAULT_MODE=3 = Active (EPP) in  ║ 26-11-22 ║
║ CachyOS                        ║ the linux-cachyos 7.3 config, so                 ║          ║
║                                ║ amd_pstate=active RESTATES the compiled default; ║          ║
║                                ║ since 7.260.0 ry-verify reads amd_pstate/status  ║          ║
║                                ║ back against the token                           ║          ║
║ pcie_aspm.policy=performance   ║ DISABLES. pcie/Kconfig at v7.3:                  ║ 26-11-22 ║
║ semantics                      ║ PCIEASPM_PERFORMANCE disables L0s and L1 even    ║          ║
║                                ║ where the BIOS enabled them. Cite the Kconfig,   ║          ║
║                                ║ not kernelconfig.io                              ║          ║
║ is the ASPM token load-bearing ║ YES, and measured. PCIEASPM_DEFAULT=y with       ║ 26-11-22 ║
║ on CachyOS?                    ║ PCIEASPM_PERFORMANCE NOT set (7.3 config         ║          ║
║                                ║ re-read); T0-2 read LnkCtl ASPM Disabled on      ║          ║
║                                ║ every link                                       ║          ║
║ pcie_aspm=off semantics        ║ "Don't touch ASPM configuration at all. Leave    ║ 26-11-22 ║
║                                ║ any configuration done by firmware unchanged."   ║          ║
║                                ║ (v7.3). Does NOT disable ASPM                    ║          ║
║ clearcpuid documentation state ║ ZERO occurrences in kernel-parameters.txt at     ║ 26-11-22 ║
║                                ║ v7.3 and 7.4-rc3 while common.c still parses it; ║          ║
║                                ║ also sets TAINT_CPU_OUT_OF_SPEC. Dropped at      ║          ║
║                                ║ 7.160.0                                          ║          ║
║ amd_iommu=on parser status     ║ NOT a parsed value. parse_amd_iommu_options() at ║ 26-11-22 ║
║                                ║ v7.3 and 7.4-rc3 accepts exactly nine: fullflush ║          ║
║                                ║ / force_enable / off / force_isolation /         ║          ║
║                                ║ pgtbl_v1 / pgtbl_v2 / irtcachedis / nohugepages  ║          ║
║                                ║ / v2_pgsizes_only. The token is REMOVED (T3-5)   ║          ║
║ iommu=pt semantics on CachyOS  ║ LOAD-BEARING. pt = passthrough default domain,   ║ 26-11-22 ║
║                                ║ "Equivalent to iommu.passthrough=1" (v7.3). The  ║          ║
║                                ║ linux-cachyos 7.3 config ships                   ║          ║
║                                ║ IOMMU_DEFAULT_DMA_LAZY=y with                    ║          ║
║                                ║ IOMMU_DEFAULT_PASSTHROUGH unset.                 ║          ║
║                                ║ DRM_ACCEL_AMDXDNA=m — the NPU driver loads       ║          ║
║ mt7925e.disable_aspm exists    ║ YES. mt76/mt7925/pci.c at v7.3, bool 0644, calls ║ 26-11-22 ║
║                                ║ mt76_pci_disable_aspm() at probe and suppresses  ║          ║
║                                ║ aspm_supported. The same probe force-disables    ║          ║
║                                ║ ASPM when is_mt7927_hw; an MT7925 is not         ║          ║
║                                ║ covered. Read back as a bool since 7.198.0       ║          ║
║ mitigations= is documented     ║ YES at v7.3 and 7.4-rc3: a curated,              ║ 26-11-22 ║
║                                ║ arch-independent aggregation of the              ║          ║
║                                ║ arch-specific mitigation options. Basis for G-4  ║          ║
║ transparent_hugepage= and the  ║ Documented [always|madvise|never] at v7.3 and    ║ 26-11-22 ║
║ CachyOS default                ║ 7.4-rc3; linux-cachyos builds                    ║          ║
║                                ║ TRANSPARENT_HUGEPAGE_ALWAYS=y (7.3 config), so   ║          ║
║                                ║ the distribution default is always. Basis for    ║          ║
║                                ║ G-11                                             ║          ║
║ nowatchdog                     ║ [KNL] "Disable both lockup detectors, i.e.       ║ 26-11-22 ║
║                                ║ soft-lockup and NMI watchdog (hard-lockup)" at   ║          ║
║                                ║ v7.3 and 7.4-rc3; linux-cachyos builds           ║          ║
║                                ║ SOFTLOCKUP_DETECTOR=y and HARDLOCKUP_DETECTOR=y; ║          ║
║                                ║ read back as /proc/sys/kernel/watchdog = 0.      ║          ║
║                                ║ Basis for T3-7                                   ║          ║
║ fsck.mode= documentation       ║ ZERO occurrences in kernel-parameters.txt at     ║ 26-11-22 ║
║                                ║ v7.3 and 7.4-rc3 — it is a systemd-side option.  ║          ║
║                                ║ Cite systemd-fsck(8), never the kernel doc.      ║          ║
║                                ║ Basis for T3-3                                   ║          ║
║ ttm.pages_limit                ║ ttm_tt.c, ulong, 0644, "Limit for the allocated  ║ 26-11-22 ║
║                                ║ pages" (v7.3, 7.4-rc3); unset = the page count   ║          ║
║                                ║ the driver passes at init. Shipped 7.199.0 at    ║          ║
║                                ║ 20971520, dropped 7.217.0 by owner order (G-2)   ║          ║
║ amdgpu.gttsize status          ║ DEPRECATED. amdgpu_drv.c, int, 0600, "-1 =       ║ 26-11-22 ║
║                                ║ auto"; the source comment still says it will be  ║          ║
║                                ║ removed (v7.3, 7.4-rc3). DO NOT PROPOSE          ║          ║
║ amdgpu.ppfeaturemask exists    ║ YES — amdgpu_drv.c, hexint, 0444 (v7.3,          ║ 26-11-22 ║
║                                ║ 7.4-rc3). No documented safe value set. G-17     ║          ║
║                                ║ stays UNCERTAIN                                  ║          ║
║ amdgpu.sg_display              ║ amdgpu_drv.c, int, 0444, "-1 = auto (default), 0 ║ 26-11-22 ║
║                                ║ = disable" (v7.3). Upstream's own comment is     ║          ║
║                                ║ symptom-gated. Basis for G-20                    ║          ║
║ pp_power_profile_mode          ║ Requires                                         ║ 26-11-22 ║
║ precondition                   ║ power_dpm_force_performance_level=manual, which  ║          ║
║                                ║ also hands sclk/mclk/pcie level selection to     ║          ║
║                                ║ userspace; the profiling modes disable clock and ║          ║
║                                ║ power gating (amdgpu_pm.c DOC blocks at v7.3).   ║          ║
║                                ║ Basis for G-5                                    ║          ║
║ RADV_PERFTEST flag set         ║ nggc = NGG culling for GFX11+ (gfx1151 is        ║ 26-11-22 ║
║                                ║ GFX11.5); nircache = "cache per-stage NIR for    ║          ║
║                                ║ graphics pipelines"; both SHIPPED and both       ║          ║
║                                ║ parsed by mesa-26.3.1 radv_instance.c. Adjacent  ║          ║
║                                ║ and NOT to be set: nosam, sam, dmashaders,       ║          ║
║                                ║ nogttspill. rtwave64 is the listed OPT-OUT       ║          ║
║                                ║ (G-22)                                           ║          ║
║ MESA_VK_WSI_PRESENT_MODE       ║ DOCUMENTED override of the client present mode:  ║ 26-11-22 ║
║                                ║ fifo, relaxed, mailbox, immediate (envvars at    ║          ║
║                                ║ main). Basis for G-7                             ║          ║
║ MESA_SHADER_CACHE_MAX_SIZE     ║ number + optional K/M/G, gigabytes assumed, 1 GB ║ 26-11-22 ║
║                                ║ if unset (envvars at main).                      ║          ║
║                                ║ MESA_DISK_CACHE_SINGLE_FILE=1 switches to the    ║          ║
║                                ║ Fossilize DB, which does NOT honour the size     ║          ║
║                                ║ limit — G-12                                     ║          ║
║ GSK_RENDERER accepted values   ║ help, broadway, cairo, opengl, gl, vulkan —      ║ 26-11-22 ║
║                                ║ docs.gtk.org at library version 4.24.1. "ngl" is ║          ║
║                                ║ NOT in the documented set; gl selects the OpenGL ║          ║
║                                ║ renderer. The shipped value is correct           ║          ║
║ when gl took over the current  ║ SETTLED by GTK NEWS: 4.17.4 (2025-02-01) dropped ║ 26-11-22 ║
║ GL renderer                    ║ the old GL renderer; 4.19.1 (2025-05-02) accepts ║          ║
║                                ║ GSK_RENDERER=gl for the current GL renderer. The ║          ║
║                                ║ previous UNCERTAIN is retired                    ║          ║
║ RADV descriptor heap           ║ DEFAULT-ON. RADV_DEBUG=noheap disables           ║ 26-11-22 ║
║                                ║ VK_EXT_descriptor_heap; heap is absent from      ║          ║
║                                ║ RADV_EXPERIMENTAL (envvars at main)              ║          ║
║ vm zram sysctl recipe          ║ ArchWiki Zram, re-read: swappiness 180,          ║ 26-11-22 ║
║                                ║ watermark_boost_factor=0,                        ║          ║
║                                ║ watermark_scale_factor=125, page-cluster=0.      ║          ║
║                                ║ Three of the four are satisfied on this host —   ║          ║
║                                ║ G-3                                              ║          ║
║ CachyOS vendor sysctl + zram   ║ cachyos-settings 1:1.4.5-1: TWELVE keys in       ║ 26-11-22 ║
║ payload                        ║ 70-cachyos-settings.conf (swappiness 100,        ║          ║
║                                ║ page-cluster 0, nmi_watchdog 0, dirty_ratio 10,  ║          ║
║                                ║ dirty_background_ratio 3, sysrq 1; NEITHER       ║          ║
║                                ║ watermark key), and 30-zram.rules sets           ║          ║
║                                ║ swappiness 150 and zswap enabled=N when zram0    ║          ║
║                                ║ initializes; zram-generator zram-size = ram,     ║          ║
║                                ║ zstd, priority 100. Live swappiness is 150       ║          ║
║ vm.max_map_count bound         ║ mm/mmap.c (v7.3): proc_dointvec_minmax with      ║ 26-11-22 ║
║                                ║ extra1 = SYSCTL_ZERO and no upper bound, so any  ║          ║
║                                ║ int from 0 to INT_MAX; the shipped 2147483642 is ║          ║
║                                ║ INT_MAX - 5, not the kernel maximum              ║          ║
║ ntsync currency                ║ CONFIG_NTSYNC=m in linux-cachyos (7.3 config).   ║ 26-11-22 ║
║                                ║ ntsync is the default; PROTON_NO_NTSYNC is the   ║          ║
║                                ║ documented opt-out (proton-cachyos README at     ║          ║
║                                ║ 11.0-20261015 and Valve's bleeding-edge README). ║          ║
║                                ║ The profile neither sets nor forces it           ║          ║
║ PROTON_ENABLE_WAYLAND scope    ║ MOOT at system scope — removed at 7.156.0.       ║ 26-11-22 ║
║                                ║ Upstream framing stands per-game (aliased        ║          ║
║                                ║ PROTON_USE_WAYLAND=1, both the wayland compat    ║          ║
║                                ║ flag in proton-cachyos 11.0-20261015; Steam      ║          ║
║                                ║ needs -steamos3 for Steam Input under            ║          ║
║                                ║ winewayland, read 26-07-27) — §3c                ║          ║
║ proton-cachyos FSR4 path       ║ 11.0-20261015 adds the fsr4 compat flag          ║ 26-11-22 ║
║                                ║ unconditionally, so the upgrade path runs by     ║          ║
║                                ║ default; PROTON_FSR4_INDICATOR maps to fsr4hud,  ║          ║
║                                ║ which sets FSR_WATERMARK and FSR_FG_WATERMARK —  ║          ║
║                                ║ §3c                                              ║          ║
║ MangoHud                       ║ CURRENT as an option, INERT on this box.         ║ 26-08-15 ║
║ cpu_custom_temp_sensor         ║ UpdateCpuTemp() short-circuits to the APU        ║          ║
║                                ║ gpu_metrics value on any APU before a hwmon file ║          ║
║                                ║ is read                                          ║          ║
║ MangoHud cpu_power source      ║ APU metric, not RAPL. InitCpuPowerData() order:  ║ 26-08-15 ║
║                                ║ hwmon -> APU gpu_metrics -> powercap RAPL, and   ║          ║
║                                ║ Zen 5 k10temp exposes no power inputs, so        ║          ║
║                                ║ energy_uj is never consulted and T2-3 costs the  ║          ║
║                                ║ HUD nothing                                      ║          ║
║ MangoHud #1794                 ║ OPEN at its last reading — cpu_power reads 0     ║ 26-09-27 ║
║                                ║ when cpu_temp is active, reported on a           ║          ║
║                                ║ RAPL-sourced Zen 5 desktop. Unreadable 26-11-22  ║          ║
║                                ║ (github.com 403); no commit on master through    ║          ║
║                                ║ 199227b (2026-11-14) names it. The shipped       ║          ║
║                                ║ pairing — cpu_stats ON, cpu_temp OFF — is        ║          ║
║                                ║ exactly the one the issue does not affect        ║          ║
║ MANGOHUD_DLSYM at 0.8.4        ║ NO READER. src/gl/shim.c has the                 ║ 26-11-22 ║
║                                ║ getenv("MANGOHUD_DLSYM") line commented out      ║          ║
║                                ║ (v0.8.4 and master 199227b); bin/mangohud.in     ║          ║
║                                ║ treats --dlsym as a no-op, "dlsym enabled by     ║          ║
║                                ║ default"; the upstream README and man page still ║          ║
║                                ║ describe it (stale). MANGOHUD=1 is the Vulkan    ║          ║
║                                ║ layer's enable_environment and "Vulkan only".    ║          ║
║                                ║ Basis for G-10                                   ║          ║
║ netdev_budget attribution      ║ Kernel defaults 300 / 2000. The 600/4000 pair is ║ 26-07-27 ║
║                                ║ RED HAT's, NOT ESnet's — ESnet recommends the    ║          ║
║                                ║ defaults. Both gate on softnet column 3,         ║          ║
║                                ║ measured 0 by T0-5                               ║          ║
║ nftables                       ║ NO UPSTREAM RULE either way. Gentoo uses the     ║ 26-07-27 ║
║ invalid-before-loopback        ║ profile's order; nftables.org and ArchWiki put   ║          ║
║                                ║ loopback first. KEEP                             ║          ║
║ NM vs resolved DNS precedence  ║ systemd #33973 closed-completed — per-link DHCP  ║ 26-09-27 ║
║                                ║ DNS outranks global DNS=. Domains=~. is NOT the  ║          ║
║                                ║ fix (#33579, OPEN at its last reading;           ║          ║
║                                ║ unreadable 26-11-22). The host pins nothing, so  ║          ║
║                                ║ the problem has no surface here                  ║          ║
║ resolv.conf mode on this host  ║ FOREIGN (T0-8) — not resolved's stub, so the     ║ T0-8     ║
║                                ║ managed drop-in binds only resolved-routed       ║          ║
║                                ║ queries. Low impact, no edit                     ║          ║
║ MES firmware timeline (gfx1151 ║ 2025-11-19 update -> 2025-12-01 REVERT ->        ║ 26-11-22 ║
║ hang)                          ║ 2026-02-25 re-land (=0x86) -> 2026-05-07 update  ║          ║
║                                ║ -> 2026-08-10 update -> 2026-09-11 update ->     ║          ║
║                                ║ 2026-10-16 update, THE HEAD NOW (first tag       ║          ║
║                                ║ 20261019; CachyOS 1:20261019-1). First tag       ║          ║
║                                ║ shipping 0x86 = 20260309. The bin header version ║          ║
║                                ║ fields read 0x0 — MES version is live-only. UNIT ║          ║
║                                ║ VERIFIED 2026-08-14: MES 0x91 / KIQ 0x75; owner  ║          ║
║                                ║ read 0x92 on 2026-09-30, package unrecorded      ║          ║
║                                ║ (A4). Advise "newest tag", never a minimum       ║          ║
║ POWERDEVIL_NO_DDCUTIL=1        ║ EXACT variable PowerDevil reads. Not a silent    ║ 26-07-25 ║
║                                ║ no-op                                            ║          ║
║ nmi_watchdog vendor            ║ cachyos-settings 1:1.4.5-1 still sets            ║ 26-11-22 ║
║ interaction                    ║ nmi_watchdog=0 and ships a zram-generator        ║          ║
║                                ║ config. Priority 95 loads after 70 — correct     ║          ║
║                                ║ ORDERING. KEEP the redundancy or the value       ║          ║
║                                ║ depends on a package ry does not own             ║          ║
║ energy_uj readability          ║ MODE 400 on this host (T0-4) — root-only.        ║ T0-4     ║
║                                ║ Post-PLATYPUS kernels restrict RAPL              ║          ║
║                                ║ deliberately; re-opening it re-opens the side    ║          ║
║                                ║ channel                                          ║          ║
║ RTL8127 in r8169               ║ present in r8169_main.c at v7.3 and 7.4-rc3;     ║ 26-11-22 ║
║                                ║ first landed v6.16                               ║          ║
║ ROCm #6165                     ║ CLOSED (an earlier pass said open)               ║ 26-07-25 ║
║ fish set -l block scoping      ║ documented and stable — erased when the block    ║ 26-07-25 ║
║                                ║ ends; dates to fish 3.3, well below the 3.6      ║          ║
║                                ║ floor                                            ║          ║
║ gfx11 pipe1 (Linux 7.3)        ║ ENABLED for IP 11.0.x / 11.5.x / 11.7.x when     ║ 26-11-22 ║
║                                ║ rs64_enable is false (gfx_v11_0.c at v7.3 and    ║          ║
║                                ║ 7.4-rc3, 11.5.1 in the case list; rs64_enable    ║          ║
║                                ║ comes from the PFP firmware header, dmesg prints ║          ║
║                                ║ "CP RS64 enable" when true); pipe1 is set up as  ║          ║
║                                ║ a high-priority queue (fec62b5e, 2e216b1e).      ║          ║
║                                ║ Basis for G-24                                   ║          ║
║ dmem-cgroup TTM eviction       ║ MERGED in 7.3 (Vock, Valve). amdgpu registers a  ║ 26-11-22 ║
║                                ║ dmem region for VRAM only                        ║          ║
║                                ║ (dmem_cgroup_register_region in                  ║          ║
║                                ║ amdgpu_vram_mgr.c at v7.3 and 7.4-rc3;           ║          ║
║                                ║ drmm_cgroup_register_region at v7.2);            ║          ║
║                                ║ amdgpu_gtt_mgr.c has ZERO cgroup or dmem         ║          ║
║                                ║ references at both, so protection covers the     ║          ║
║                                ║ carveout, not GTT. systemd main (5371d8f) has no ║          ║
║                                ║ dmem controller — PR #37079 unmerged. Basis for  ║          ║
║                                ║ G-25's revert and its reopen trigger             ║          ║
║ AMD RDNA3.5 system             ║ FIRST-PARTY (ROCm docs): keep BIOS VRAM small    ║ 26-09-05 ║
║ optimization                   ║ (0.5 GB example), raise ttm.pages_limit via      ║          ║
║                                ║ /etc/modprobe.d/ttm.conf, amd-ttm helper in      ║          ║
║                                ║ amd-debug-tools; GTT default ~50 % of RAM. Its   ║          ║
║                                ║ GTT-backed-VRAM clause cites 759e764, which is   ║          ║
║                                ║ amdkfd (compute), not the graphics path.         ║          ║
║                                ║ Declined by owner decision (G-2)                 ║          ║
║ Mesa release line              ║ 26.3.1 is the newest point release (relnotes     ║ 26-11-22 ║
║                                ║ index); main is 27.0.0-devel; CachyOS packages   ║          ║
║                                ║ 3:26.3.1-5                                       ║          ║
║ module-param permissions of    ║ usbcore.autosuspend int 0644 ·                   ║ 26-11-22 ║
║ managed tokens                 ║ nvme_core.default_ps_max_latency_us ulong 0644 · ║          ║
║                                ║ zswap.enabled cb 0644 · btusb.enable_autosuspend ║          ║
║                                ║ bool 0644 · mt7925e.disable_aspm bool 0644 ·     ║          ║
║                                ║ pcie_aspm.policy module_param_call 0644          ║          ║
║                                ║ (bracketed list) · ipv6.disable int 0444 ·       ║          ║
║                                ║ processor.max_cstate uint 0400 (all at v7.3).    ║          ║
║                                ║ All eight are asserted — processor.max_cstate as ║          ║
║                                ║ root since 7.266.0                               ║          ║
║ linux-cachyos vs mirror        ║ PKGBUILD master and both the x86_64 and          ║ 26-11-22 ║
║                                ║ x86_64_v4 mirrors read 7.3.5-2 — PKGBUILD intent ║          ║
║                                ║ and what a -Syu delivers agree                   ║          ║
║ Arch mkinitcpio default HOOKS  ║ mkinitcpio 42.2-1 (core) ships HOOKS=(base       ║ 26-11-22 ║
║                                ║ systemd autodetect microcode modconf kms         ║          ║
║                                ║ keyboard sd-vconsole block filesystems fsck) —   ║          ║
║                                ║ identical to MKINITCPIO_HOOKS, as 41.1 and 42    ║          ║
║                                ║ were; its hook.preset template builds            ║          ║
║                                ║ PRESETS=('default') only (T4-1)                  ║          ║
║ gaming meta packages           ║ cachyos-gaming-applications 1.0.0-4 depends on   ║ 26-11-22 ║
║                                ║ gamescope, mangohud, lib32-mangohud, steam and   ║          ║
║                                ║ cachyos-gaming-meta, which (1:1.0.0-9) brings    ║          ║
║                                ║ proton-cachyos-slr, umu-launcher,                ║          ║
║                                ║ wine-cachyos-opt, protontricks and winetricks    ║          ║
║ systemd-boot-manager entry     ║ cachyos repo 21-1; CachyOS-PKGBUILDS master 24   ║ 26-11-22 ║
║ format                         ║ builds regular entries from /etc/kernel/cmdline  ║          ║
║                                ║ plus LINUX_OPTIONS and writes no fallback entry. ║          ║
║                                ║ Basis for T4-9                                   ║          ║
║ Ryzen AI Max+ 395 power        ║ amd.com: 55 W default TDP, cTDP 45–120 W;        ║ 26-11-22 ║
║ envelope                       ║ Beelink: up to 120 W Balance, 140 W Performance  ║          ║
║                                ║ on this chassis; the BIOS reference holds SPL,   ║          ║
║                                ║ Fast and Slow PPT at 85000 mW. Basis for G-1     ║          ║
```

**Known-stale sources — do not cite:** `wireless.docs.kernel.org` for `pcie_aspm` semantics
(pre-6.9 text; Helgaas's v6.9 fix, commit 2e0239d47d75, is the correction); kernelconfig.io for
Kconfig introduction versions; any source attributing the 600/4000 netdev pairing to ESnet; any
pre-4.18 GTK page for the `GSK_RENDERER` value set; **any 7.2-era text that reads
`/sys/devices/system/cpu/amd_pstate/dynamic_epp` on a 7.3 kernel**; kernel-parameters.txt at
v7.3 for `amd_dynamic_epp=` (the code dropped it, the doc lagged until 7.4-rc3); MangoHud's
README and man page for `MANGOHUD_DLSYM` (no reader at 0.8.4); `70-cachyos-settings.conf` alone
for the live swappiness (`30-zram.rules` overrides it); any statement that the 2026-05-07,
2026-08-10 or 2026-09-11 GC 11.5.1 commit is the MES head; and any statement that
`vm.max_map_count=2147483642` is the kernel maximum.

---

## 5. Corrections this rebase makes

Binding. Do not re-raise anything this list withdraws. The previous edition's corrections stand
except where explicitly reversed here.

1. **The pin is the 7.302.0 PAIR, and it moved no performance scalar.** Five of seventeen bodies
   changed and an eighteenth arrived; Sigma is **6,229 B**, `KERNEL_PARAMS` is **15**,
   `ENV_VARS` is **12**, `PKGS_ADD` is **18**, `WP_BLUEZ_ROLES` is **4**, ry-verify's
   `_RY_ARGPARSE_SPEC` is **5**, and the tripwires are **22 install / 18 verify**. Harness cuts
   are **L3837 / L2798**; the census is **255 / 193**.
2. **The `--report` layer is gone** (7.264.0, owner order). Every `--report` line in the
   previous edition — the §7 command, §8g's second meaning of exit 1, the `report-*.html` log,
   `MODE` `report`, the argument spec and §9's 57 `_rpt_*` functions — is withdrawn; `--report`
   now exits 2.
3. **T2-8 is closed by the artifact** (7.233.0). `_vrsv_nft_assert_ping` matches `icmp type`
   rule lines only, so the ICMPv6 line no longer satisfies the IPv4 assert. The unpublished r2's
   remedy text — a regex held inside the set — is moot rather than wrong.
4. **T4-6 is withdrawn as a misreading, and its release bound with it.** Git `main` shows
   `_ry_do_check` recording `MODPROBE_STALE_DROPIN` ahead of the sudo gate from the **7.156.0**
   upload on, and the 7.158.0 edition that raised T4-6 cited `_check_record_orphans` by a line
   number that is that function's definition line in git's 7.158.0 — the same build, by line
   number. `_check_record_orphans` (masked units, which need systemctl) stays after the gate by
   design. The "`> 7.158.0`, `<= 7.162.1`" hoist bound never described a code change.
5. **The other four "unrecoverable" release bounds are recovered.** `PROTON_ENABLE_WAYLAND` left
   at **7.156.0** and `vm.swappiness=150` at **7.171.0** (both named by the 7.302.0 CHANGELOG,
   both confirmed by git `main`); the MangoHud `cpu_stats` line was first commented at
   **7.159.0** and the `/boot/*` post-hook glob was first absent at **7.169.0** (git `main` went
   7.158.0 → 7.159.0 and 7.167.0 → 7.169.0). §11 rule 3's UNCERTAIN list shrinks accordingly.
6. **The GTK renderer-name UNCERTAIN is settled.** GTK's NEWS dates it: 4.17.4 dropped the old
   GL renderer and 4.19.1 made `GSK_RENDERER=gl` select the current one. Two UNCERTAINs remain
   on the record (§11 rule 3).
7. **Five FSR4 variables passed through `ENV_VARS`, not three (7.219.0) or four (the unpublished
   r2).** `FSR4_UPGRADE` (7.105.10 → 7.123.0) was missing from both counts, and `FSR4_WATERMARK`
   left at **7.181.0**, not 7.185.0 — the CHANGELOG reads "7.181.0 FSR4_WATERMARK ->
   PROTON_FSR4_INDICATOR=1". §1b, §3c and T5 carry the corrected history.
8. **The 7.219.0 census line "62 byte-identical + 18 variants" was not a measurement.**
   Re-measured at 7.219.0 by function span, the 80 shared names split **60 identical + 20
   differing** — 18 is the split's declared-variant count. At 7.302.0 it is 81 shared, 59 + 22.
9. **`--check` never recorded `SDBOOT_DROPIN_PRESENT`.** At 7.219.0 as at 7.302.0,
   `_check_record_orphans` logs `MASK_ORPHAN` and `_ry_do_check` logs `MODPROBE_STALE_DROPIN`;
   `SDBOOT_DROPIN_PRESENT` comes from `_vsb_sdboot_dropins` under `--verify` alone (T4-5).
10. **The unpublished `7.219.0 r2` errata are folded in, each re-verified at its source:** G-1's
    wattage (AMD 45–120 W with a 55 W default, Beelink's 140 W chassis ceiling — amd.com and the
    BIOS reference agree); `KERNEL_PARAMS` netting 0 from 7.203.0 to 7.219.0; the fallback entry
    restoring only the soft-lockup detector; four §3a axes entering at 7.219.0, none from
    upstream (the 7.197.0 table re-read); the 7.3 re-read covering only that day's kernel rows;
    `grep -c` printing `0`; fish `count` counting piped newlines (re-probed on fish 3.7.0);
    `vm.max_map_count` at INT_MAX - 5 (`mm/mmap.c` sets no upper bound);
    `cachyos-gaming-applications` pulling in gamescope (its 1.0.0-4 depends); kcompactd as the
    work `vm.compaction_proactiveness=0` suppresses; Tier 3's NOT SET WARN; the HOOKS swap
    counts (2 and 4, re-probed on the 7.302.0 `_vmh_order_checks`); §7's sudo and drop-in forms;
    §10's fence indentation; the Sources date range; and the MangoHud profile named rather than
    its private repository. Its FSR4 count is corrected instead (item 7). r2 never reached
    `main`, so this edition supersedes it — do not apply both.
11. **The governor CHANGELOG gap is closed.** ry-install's folded `7.190.0 - 7.216.0` block now
    records the 7.204.0 move to `powersave`; the previous edition's INFO is withdrawn.
12. **A Linux 7.3 consequence is no longer dated for the distribution.** linux-cachyos builds
    7.3.5-2, so T0-6, G-24, the `dynamic` EPP value and the dmem eviction describe the packaged
    kernel; each stays conditional on the host's unrecorded `uname -r`, and 7.4 consequences are
    the dated ones now (§11 rule 12).
13. **The MES head moved again:** a 2026-10-16 GC 11.5.1 update, first in tag 20261019 (CachyOS
    1:20261019-1). The owner's 0x92 reading of 2026-09-30 is recorded; A4 re-targets to
    1:20261019-1.
14. **The host is at 7.255.0, not 7.203.0** (owner report, 2026-10-27), with no `--verify`
    baseline recorded. "The host still runs the `performance` governor and the 80 GiB
    `ttm.pages_limit`" described 7.203.0 and is withdrawn; the stray `.ry.orig` is gone
    (2026-10-02 sweep).
15. **cachyos-settings' twelve keys are a different twelve.** 1:1.4.5-1 replaces the three
    dirty-writeback keys of 1:1.4.1-1 with `vm.dirty_ratio=10` and `vm.dirty_background_ratio=3`
    and adds `kernel.sysrq=1`; the old list is withdrawn. Nothing the profile owns or relies on
    moved.
16. **The fallback entry exists only where a fallback image does.** mkinitcpio 42.2's preset
    template builds `PRESETS=('default')` alone and systemd-boot-manager 21-1 writes the entry
    only for an existing image, so T4-1 is gated on one `ls`; T4-9 removes the entry outright
    once systemd-boot-manager 22 ships.
17. **Upstream moved and the brief moved with it:** mainline 7.4.0-rc3, stable 7.3.5,
    linux-cachyos 7.3.5-2, Mesa 26.3.1 (CachyOS 3:26.3.1-5), gamescope 3.17.0-1, proton-cachyos
    11.0-20261015, cachyos-settings 1:1.4.5-1, linux-firmware 20261019, mkinitcpio 42.2-1.
    MangoHud 0.8.4 held; both tracked issues were unreadable this session; systemd PR #37079 is
    unmerged by code evidence.
18. **ry-verify does refuse on a missing dependency — at load, not in a phase.** The previous
    edition's "`ry-verify.fish` runs no dependency phase at all — it guards every optional tool
    at its call site" was half a fact: 7.219.0 already gated `id`, `find`, `stat` and `date`
    before argument dispatch, each a loud exit 3, and its README's exit-3 row named a missing
    dependency. At 7.302.0 both scripts gate seven commands this way (§8g); only ry-install has
    `_ry_check_deps`.

---

## 6. Security posture — quantify only, ordered by exposure

No auto-FIX in this section.

1. **IOMMU in passthrough mode** (`iommu=pt` — and **only** that token now) — the IOMMU
   initializes from the hardware default plus IVRS, interrupt remapping is live, VFIO/SR-IOV
   are possible and the XDNA NPU loads. What `pt` trades: the **default domain is identity**, so
   DMA from kernel-owned devices (NVMe, NICs, USB4/TB ingress) is not translated or isolated.
   That is the point of `pt` — near-zero DMA-mapping overhead — and it is the residual to
   quantify. Devices handed to VFIO get translated domains regardless. The fallback entry boots
   the compiled default instead, so **the fallback is the *more* hardened DMA posture** (T4-1).
   **The removal of `amd_iommu=on` changed nothing here** — it never did anything.
2. **DNS: plaintext on the LAN leg only, encrypted and validated beyond the router.**
   Host<->router is plaintext DHCP-supplied DNS with no host-side validation; router<->AdGuard
   is DoT with DNSSEC validated there. Residual: the LAN segment, and trusting the router's
   answer — the AD bit is a bit any in-path party could set and nothing on the host checks it.
   Accepted on file (T5).
3. **`mitigations=off` is NOT shipped, and G-4 proposes evaluating it.** Recorded here so the
   exposure is costed in this section rather than inside a benchmark: it would disable the
   curated set of CPU-vulnerability mitigations system-wide, on a machine that also runs a
   browser and a Wine process tree fed by third-party game content. **A G-4 recommendation is
   incomplete without an explicit acceptance in this list.** Precedent, not permission:
   `split_lock_detect=off` already trades a protection for latency.
4. **IPv6 disabled + inbound IPv4 ping accepted** — net LAN delta is `+ping -mDNS`. Avahi is
   masked (unit *and* socket) and resolved has `MulticastDNS=no`, so multicast discovery is
   fully closed. Ping-accept is an asserted regression guard. Since 7.159.0 the ruleset carries
   the ICMPv6 base accept, inert under `ipv6.disable=1` and live on the fallback, so removing
   the token no longer silently breaks NDP; the residue is that dual-stack service rules would
   need adding by hand, which preflight WARNs about rather than refusing.
5. **`split_lock_detect=off`** — a misbehaving application can degrade the whole system.
6. **ufw masked rather than removed** — the package stays installed and could be unmasked and
   started, at which point two firewall managers contend for the same netfilter tables. The
   nftables-first gate (T4-4) is the only thing between a mis-sequenced run and an unfirewalled
   window, **and that gate lives only in ry-install** — running ry-verify alone neither opens
   nor closes the window, though since 7.234.0 its `_vrsv_fw_posture` row prints the ufw state
   beside the live rule count. The gate withholds the mask whenever the ruleset cannot be
   confirmed (a WARN since 7.203.0), and since 7.243.0 an already-masked ufw over a down or
   unprobed nftables prints a loud `SECURITY:` warning naming the fix; the residual is confined
   to a host where ufw is installed *and* active.
7. **Drop-in override paths** — a packaged sdboot-manage drop-in can replace `LINUX_OPTIONS`
   entirely, and a `mkinitcpio.conf.d` drop-in or a preset `_config` can override `HOOKS` and
   `MODULES`. All WARN-only (T4-3 / T4-5).
8. **No sleep path** — all five sleep/suspend/hibernate targets masked, so an always-on box
   never gets the "locked on resume" checkpoint. Deliberate.
9. **RAPL stays restricted.** `energy_uj` is mode 400 and the permission drop-in is declined
   (T2-3) — a posture *win*, and doubly moot now that MangoHud sources `cpu_power` from the APU
   metric.
10. **UMIP restored** — `clearcpuid=umip` removed at 7.160.0. The descriptor-table base leak is
    closed and the kernel is untainted.
11. **The user files have no backup at all.** 7.176.0 removed the `.ry.orig` preserve, so
    `10-environment.conf`, `MangoHud.conf` and, since 7.256.0, `51-ry-bluez-roles.conf` are
    overwritten wholesale on every deploy with nothing retained. A **data-loss** exposure rather
    than an attack surface — and the reason G-9's logging block must not be hand-added to the
    managed file.
12. **The generalizable lesson from the `.ry.orig` dead-code window** (7.109.0 - 7.135.0, 13 of
    17 destinations overwritten with no backup; fixed at 7.135.1, then the mechanism removed at
    7.176.0): **presence of a guard in source is not evidence the guard runs.** Any claim of the
    form "X is protected because the code does Y" needs a behavioral probe — G-10's inert
    variable is the same lesson from the other direction: presence of a setting is not evidence
    of a reader.
13. **Lockup detectors off (`nowatchdog`, 7.204.0; T3-7).** A soft-locked or hard-locked CPU no
    longer produces a lockup report. A diagnosability cost, not an attack surface — but it
    removes the kernel's own evidence of a CPU hang, worth remembering when triaging a freeze on
    a GPU generation with a tracked firmware-hang history (§4, MES row).
14. **NetworkManager connectivity checking off (7.200.0).** No periodic HTTP probe to a check
    endpoint; a small privacy delta, and NM no longer infers captive-portal or limited states —
    irrelevant on a home LAN behind one router, recorded for completeness.
15. **dmem-cgroup delegation is no longer in play.** The boosters were reverted at 7.200.0 and
    removed from the host on 2026-09-19 (G-25); nothing to cost unless the kernel trigger fires.
16. **Wi-Fi P2P unmanaged (7.220.0).** NetworkManager no longer manages the `p2p-dev-*` device,
    so Wi-Fi Direct is off — a slightly smaller wireless surface, asserted statically
    (`_vss_nm`) and at runtime (`_vrsv_wifi` FAILs a managed P2P device).
17. **No headset profile on Bluetooth audio (7.256.0).** `WP_BLUEZ_ROLES` carries A2DP and LE
    roles only, so no HFP/HSP profile — and no Bluetooth microphone path — is offered; LE Audio
    stays off by owner order (T5). A privacy plus with a functional cost, recorded for
    completeness.

**Default-deny-inbound ships and is net positive.** Residual notes: `flush ruleset` blast radius
against docker/libvirt/podman; no ICMP or new-connection rate limit (trusted-LAN assumption —
state it).

---

## 7. Verify block

All commands are reads unless marked. **Every command is self-resolving — no token needs manual
substitution, and no glob is left for fish to expand against a root-only directory.** A fence
that requires the operator to fill in a device node or a path gets pasted verbatim and fails;
that has happened twice. `/boot`, debugfs and `system-connections` are read through `sudo` with
the path passed as an argument, because ry-verify itself probes `/boot` only as root since
7.260.0.

**T0 regression forms — the gates have returned, so these carry expected values:**

```fish
# T0-1  idle floor. Expect ~21.3-21.7 W package, ~3.9-4.2 W core at Busy% < 0.3
sudo turbostat --quiet --show PkgWatt,CorWatt,Busy%,Bzy_MHz,PkgTmp --interval 5 --num_iterations 12
cat /sys/class/drm/card*/device/hwmon/hwmon*/power1_average    # GPU package draw at idle
cat /sys/devices/system/cpu/cpu0/cpuidle/state*/name           # C-state depth under max_cstate=1

# T0-2  every PCIe link must read "ASPM Disabled"
sudo lspci -vv 2>/dev/null | grep -o 'ASPM [A-Za-z0-9 ]*' | sort | uniq -c
cat /sys/module/mt7925e/parameters/disable_aspm                # Y — endpoint option live, asserted since 7.198.0

# T0-3  root FS type. Expect ext4 — this is the cost side of fsck.mode=force (T3-3)
findmnt -no FSTYPE,OPTIONS /
findmnt -no TARGET,OPTIONS -t ext4                             # noatime,lazytime,commit=10

# T0-4  sensors and RAPL permissions
for d in /sys/class/hwmon/hwmon*; echo $d (cat $d/name); end    # resolve by NAME, never index
sensors 2>/dev/null | grep -A2 '^k10temp'                      # expect Tctl only, no Tdie/Tccd
stat -c '%a %n' /sys/class/powercap/*/energy_uj                # expect 400 — root-only (T2-3)

# T0-5  softnet_stat squeezed column. Expect 0 on all 32 CPUs
awk '{print strtonum("0x" $3)}' /proc/net/softnet_stat | sort -n | uniq -c

# T0-6  EPP mechanics — VERSION-CONDITIONAL: Linux 7.3 removes the dynamic_epp file (32692fcf)
uname -r                                                       # linux-cachyos builds 7.3.x; read before trusting either form below
test -e /sys/devices/system/cpu/amd_pstate/dynamic_epp; and cat /sys/devices/system/cpu/amd_pstate/dynamic_epp   # 7.1-7.2: disabled
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_available_preferences   # powersave on 7.3: all seven listed; never SELECTED
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference   # performance — udev-pinned, never dynamic
grep -c 'amd_dynamic_epp' /proc/cmdline                        # expect 0 — never set; a no-op on 7.3 anyway

# T0-7  backup inventory. .ry.bak lives OUTSIDE the destination tree since 7.176.0
ls -l ~/ry-install/backups/                                    # a copy appears only after a run rewrote a boot file or the fstab
sudo find /etc /boot -maxdepth 3 -name '*.ry.orig'             # expect EMPTY — the 2026-10-02 sweep found none
find "$HOME/.config" -name '*.ry.*' 2>/dev/null                # expect EMPTY — no user-file backup

# T0-8  DNS and routing reality
resolvectl status                                              # per-link DHCP DNS; NO global server
head -n 20 /etc/resolv.conf                                    # foreign mode — not resolved's stub
ip -brief link show                                            # both 10 GbE links DOWN (G-8)
ip route show default                                          # default route is wlan0
```

**CPU / GPU state:**

```fish
cat /proc/cmdline
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver                  # amd-pstate-epp
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor                # powersave
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference   # performance — the live control under powersave
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_min_freq                # the CPPC floor under powersave (policy->min)
cat /sys/devices/system/cpu/amd_pstate/status                            # active — read back against amd_pstate= since 7.260.0
cat /sys/devices/system/cpu/amd_pstate/prefcore                          # enabled
cat /sys/devices/system/cpu/cpufreq/boost                                # 1
cat /sys/class/drm/card*/device/power_dpm_force_performance_level        # high
cat /sys/block/nvme*n*/queue/scheduler                                   # [none] on every NVMe
```

**Module-parameter readback (T2-7 closed at 7.198.0). All eight are what `_vrkm_module_params`
asserts through `_vrkm_param_assert`, plus `nowatchdog` through `kernel.watchdog`:**

```fish
cat /sys/module/usbcore/parameters/autosuspend                 # -1            asserted (int, exact)
cat /sys/module/nvme_core/parameters/default_ps_max_latency_us # 0             asserted (int, exact)
cat /sys/module/zswap/parameters/enabled                       # N             asserted (bool, any kstrtobool spelling)
cat /sys/module/btusb/parameters/enable_autosuspend            # N             asserted (bool) since 7.198.0
cat /sys/module/mt7925e/parameters/disable_aspm                # Y             asserted (bool) since 7.198.0
cat /sys/module/pcie_aspm/parameters/policy                    # [performance] asserted (bracket match) since 7.198.0
cat /sys/module/ipv6/parameters/disable                        # 1             asserted (int, exact) since 7.198.0
sudo cat /sys/module/processor/parameters/max_cstate           # 1             asserted as root (0400) since 7.266.0
cat /proc/sys/kernel/watchdog                                  # 0             nowatchdog, asserted since 7.204.0
```

**Gaming measurement (§3d). Frame the run with power first, then A/B one variable — on a title
that misses 60:**

```fish
# G-1  power frame. 85 W sustained means the box is power-bound
sudo turbostat --quiet --show PkgWatt,CorWatt,GFXWatt,Busy%,Bzy_MHz,PkgTmp --interval 10 --num_iterations 60

# G-2  memory budget while a title runs. Read gtt WITH vram — vram is the carveout only
cat /sys/class/drm/card*/device/mem_info_vram_total /sys/class/drm/card*/device/mem_info_vram_used
cat /sys/class/drm/card*/device/mem_info_gtt_total  /sys/class/drm/card*/device/mem_info_gtt_used
cat /sys/module/ttm/parameters/pages_limit                     # the kernel default since 7.217.0; 20971520 meant a 7.199.0-7.216.0 deploy

# G-3  is zram ever touched? A never-swapping session makes the swappiness residue inert
swapon --show; zramctl
grep -E '^(pswpin|pswpout)' /proc/vmstat                       # non-zero => the G-3 gate is open
sysctl vm.swappiness vm.page-cluster vm.watermark_scale_factor vm.watermark_boost_factor   # swappiness 150 once zram0 is up
systemd-analyze cat-config sysctl.d | grep -nE 'page-cluster|swappiness|watermark'  # the sysctl.d view says 100
grep -h 'swappiness' /usr/lib/udev/rules.d/30-zram.rules       # SYSCTL{vm.swappiness}="150" — the value that wins

# G-4  mitigation state, per vulnerability
grep -r . /sys/devices/system/cpu/vulnerabilities/ 2>/dev/null

# G-5  what the DPM decision forecloses. profile_peak/manual are T5-gated
cat /sys/class/drm/card*/device/pp_power_profile_mode          # current mode table
cat /sys/class/drm/card*/device/pp_dpm_sclk                    # levels; * marks active

# G-6/G-7/G-10  what the session exports. Expect RADV_PERFTEST and MANGOHUD_DLSYM, no present-mode override
systemctl --user show-environment | grep -E '^(RADV_PERFTEST|MANGOHUD_DLSYM|MESA_VK_WSI_PRESENT_MODE)='

# G-9  can the HUD produce evidence at all? Expect 0 today — that is the finding
grep -c 'output_folder\|log_duration\|toggle_logging' ~/.config/MangoHud/MangoHud.conf

# G-14  installed Proton builds (A2). Compare against 11.0-20261015
pacman -Q 2>/dev/null | grep -i proton
ls -1 ~/.steam/root/compatibilitytools.d 2>/dev/null

# G-21  has epp_boost landed in the running kernel? Expect ABSENT
ls /sys/module/amd_pstate/parameters/ 2>/dev/null               # no epp_boost entry expected

# G-23  is the CPPC floor attribute present at all? 0 => the row retires; 1 => read §3b before touching it
ls /sys/devices/system/cpu/cpu0/cpufreq/ | grep -c 'amd_pstate_floor_freq'

# G-24  second gfx pipe (Linux 7.3). RS64 firmware would make pipe1 unavailable
uname -r; sudo dmesg | grep -c 'CP RS64 enable'                # 7.3.x or later AND 0 => pipe1 applies to this APU
sudo find /sys/kernel/debug/dri -maxdepth 2 -name 'amdgpu_ring_gfx_0.1.*' | count   # >= 1 once pipe1 is live

# G-25  reverted at 7.200.0 and removed by hand 2026-09-19 — expect NOT installed
pacman -Q dmemcg-booster plasma-foreground-booster 2>/dev/null
```

**Cmdline tokens and their removals:**

```fish
grep -o 'fsck\.mode=[a-z]*' /proc/cmdline             # force since 7.195.0 — reversed from auto
grep -o 'iommu=pt\|ipv6\.disable=[^ ]*' /proc/cmdline # pt + 1; amd_iommu= is GONE (T3-5)
grep -c 'amd_iommu\|clearcpuid' /proc/cmdline         # 0 — both removed
grep -o 'pcie_aspm[^ ]*\|mt7925e[^ ]*' /proc/cmdline
grep -o 'processor\.max_cstate=[^ ]*\|amd_pstate=[^ ]*' /proc/cmdline
grep -ow 'nowatchdog' /proc/cmdline                   # present since 7.204.0 (T3-7)
grep -c 'ttm\.pages_limit\|tsc=reliable\|8250\|preempt=\|mitigations=\|transparent_hugepage=' /proc/cmdline   # 0 after any 7.217.0+ deploy
awk '{print NF}' /proc/cmdline                        # 17 = 15 managed + rw + root=UUID
find /sys/kernel/iommu_groups -mindepth 1 -maxdepth 1 -type d | wc -l   # NON-zero — IOMMU on
sudo dmesg | grep 'Default domain type'               # Passthrough (set via kernel command line)
sudo journalctl -k -b 0 | grep -i 'unknown option\|invalid parameter'   # expect EMPTY — see below
```

**The last line is what `_vrk_param_rejects` automates.** It greps the boot ring buffer (since
7.255.0 falling back to `dmesg` when the journal lacks the boot lines) for parser complaints and
matches them against `$KERNEL_PARAMS` in two tiers: FAIL when a complaint names a managed
**key**, WARN when it only quotes a managed **value**. The two-tier match exists because the
kernel often names the value alone — `AMD-Vi: Unknown option - 'on'` contains no `amd_iommu` at
all. That is the exact line that used to prove `amd_iommu=on` inert, and it is the reason a
key-only matcher would have missed it.

**Boot chain:**

```fish
sudo find /usr/lib/sdboot-manage.conf.d /etc/sdboot-manage.conf.d /etc/mkinitcpio.conf.d -maxdepth 1 -name '*.conf' 2>/dev/null   # expect: nothing
sudo grep -rc 'LINUX_OPTIONS' /usr/lib/sdboot-manage.conf.d /etc/sdboot-manage.conf.d 2>/dev/null   # any non-zero count outranks the conf
sudo grep -r '^options' /boot/loader/entries | grep -v -- '-fallback.conf:'   # 15 tokens + rw + root (each token twice on systemd-boot-manager >= 23, T4-9)
sudo grep -r '^options' /boot/loader/entries | grep -- '-fallback.conf:'      # "quiet" only, where a fallback entry exists — T4-1
sudo find /boot -maxdepth 1 -name '*-fallback.img'                             # T4-1's gate: empty => no fallback entry
grep -h '^PRESETS' /etc/mkinitcpio.d/*.preset                                 # ('default') on the mkinitcpio 42 template
grep '^COMPRESSION' /etc/mkinitcpio.conf                                      # zstd and (-3)
df -h /boot                                                                    # the gate T4-2 never ran
bootctl status | grep -i 'default\|timeout\|entry'
pacman -Q systemd-boot-manager                                                 # 21-1 on 2026-11-22; >= 22 opens T4-9
systemd-analyze blame | grep -i fsck                                           # T3-3's cost, per boot
```

**Memory, network, DNS:**

```fish
sysctl kernel.nmi_watchdog net.ipv4.tcp_congestion_control net.core.default_qdisc \
       net.ipv4.tcp_notsent_lowat net.ipv4.tcp_slow_start_after_idle \
       vm.max_map_count vm.compaction_proactiveness vm.watermark_boost_factor \
       vm.watermark_scale_factor
sysctl net.core.netdev_budget net.core.netdev_budget_usecs   # 300 / 2000 defaults, unmanaged
grep -c '^[a-z]' /etc/sysctl.d/95-ry-overrides.conf          # 9 keys
systemd-analyze cat-config sysctl.d | grep -n 'nmi_watchdog' # 95-ry wins over vendor 70
resolvectl status | grep -i 'DNS Servers\|DNSSEC\|DNSOverTLS'  # per-link only; no global pin
grep -c 'autoconnect-retries-default=0' /etc/NetworkManager/conf.d/99-cachyos-nm.conf  # 1, asserted
grep -A2 '^\[device-no-p2p\]' /etc/NetworkManager/conf.d/99-cachyos-nm.conf   # match-device=type:wifi-p2p, managed=0 since 7.220.0
nmcli -t -f DEVICE,TYPE,STATE device | grep 'wifi-p2p'      # ...:wifi-p2p:unmanaged — _vrsv_wifi FAILs anything else
grep -A1 '^\[connectivity\]' /etc/NetworkManager/conf.d/99-cachyos-nm.conf   # enabled=false since 7.200.0, asserted
grep -c 'global-dns' /etc/NetworkManager/conf.d/99-cachyos-nm.conf   # 0 — removed 7.147.0
journalctl -b -u NetworkManager | grep -c 'link timed out'   # wlan0 drops — the scheduled 04:05 router reboot (G-8)
iw reg get | grep -i country                                 # US
```

**Firewall and units:**

```fish
sudo nft list chain inet filter input   # policy drop; invalid-drop FIRST, then est/rel, then lo
sudo nft -c -f /etc/nftables.conf
grep -c '^ *icmpv6' /etc/nftables.conf  # 1 — the base accept, shipped 7.159.0
sudo nft list chain inet filter input | grep -c 'echo-request'   # 2 — the IPv4 and ICMPv6 lines both carry it
sudo nft list chain inet filter input | grep -c 'icmp type {'    # 1 — the IPv4 rule the live assert anchors to since 7.233.0 (T2-8)
systemctl is-enabled ufw.service        # masked — NOT "not installed"
systemctl is-enabled sleep.target suspend.target hibernate.target \
                     hybrid-sleep.target suspend-then-hibernate.target   # masked x5
systemctl list-unit-files --state=masked,masked-runtime --no-legend --plain  # compare vs MASK 11
systemctl is-enabled avahi-daemon.service avahi-daemon.socket bluetooth.service
systemctl --user --failed --plain --no-legend          # empty
sudo find /etc/NetworkManager/system-connections -type f -printf '%m %u:%g %p\n'   # 600 root:root
```

**Userspace / HUD:**

```fish
lsmod | grep -c '^amdxdna'                                # >= 1 — the NPU driver loads now
grep -c '^blacklist' /etc/modprobe.d/60-ry-modules.conf   # 0 — comment-only, BLACKLIST false
ls /etc/modprobe.d/60-ry-*.conf                           # ONLY 60-ry-modules.conf
grep -c 'LIBINPUT_IGNORE_DEVICE' /etc/udev/rules.d/99-ry-perf.rules   # 1 — the Xbox Wireless Controller rule, 7.248.0
ls -l /dev/ntsync                                         # present (assert-only)
vulkaninfo | grep -i 'driverName\|deviceName'             # RADV / Radeon 8060S, no ICD pin
grep -c '^[A-Z]' ~/.config/environment.d/10-environment.conf   # 12 variables since 7.220.0
grep -c '^RADV_PERFTEST=nggc,nircache$\|^MANGOHUD_DLSYM=1$' ~/.config/environment.d/10-environment.conf   # 2 — G-6, G-10
grep -c '^SDL_GAMECONTROLLER_IGNORE_DEVICES=0x3434/0x0e20,0x3434/0xd030,0x3434/0x0b00$' ~/.config/environment.d/10-environment.conf   # 1 — three Keychron ids since 7.248.0
grep -c '^GSK_RENDERER=gl' ~/.config/environment.d/10-environment.conf   # 1 — ngl -> gl
grep -c 'FSR4\|PROTON_FSR4' ~/.config/environment.d/10-environment.conf  # 0 — none ship
command -q gtk4-demo; and GSK_RENDERER=help gtk4-demo 2>&1 | head -n 12   # accepted value set
grep -c '^cpu_stats' ~/.config/MangoHud/MangoHud.conf     # 1 — ACTIVE since 7.195.0 (T1-1)
grep -c '^cpu_temp' ~/.config/MangoHud/MangoHud.conf      # 0 — still commented (MangoHud #1794)
grep -c '^text_outline=0$\|^no_small_font$\|^alpha=0.8$' ~/.config/MangoHud/MangoHud.conf   # 3 — the 7.229.0 / 7.232.0 look
grep -c '^[a-z]' ~/.config/MangoHud/MangoHud.conf         # 21 active directives, all asserted
grep -c 'bluez5.roles = \[ a2dp_sink a2dp_source bap_sink bap_source \]' ~/.config/wireplumber/wireplumber.conf.d/51-ry-bluez-roles.conf   # 1 since 7.256.0
pactl list cards | grep -cE '^\s+headset[-_]'             # 0 with a Bluetooth sink connected — no HFP/HSP profile offered
```

**Version and drift, both scripts:**

```fish
./ry-install.fish --version; ./ry-verify.fish --version   # MUST match — lockstep
./ry-verify.fish            # full run; record the OK count as the new baseline (A3)
./ry-verify.fish --check    # silent; exit 0 clean, 10 drift
./ry-verify.fish --report   # exit 2 since 7.264.0 — the flag is gone
```

**`grep -c` prints `0` and exits 1 on zero matches.** Read every zero-hit assertion above as
"`0`, exit 1", not as a failure. `rg` is equivalent for these, but sandbox rg 14.1.0 carries a
false-negative bug — re-confirm zero-hit results with `grep` or `python3`.

**An added `ENV_VARS` member is absent from a LIVE session, and a removed one persists.**
`systemd --user` neither imports nor drops a variable retroactively: a session started before a
deploy that adds a member lacks it until the next login, and ry-verify WARNs NOT SET with
"re-login or systemctl --user daemon-reload" in the hint. A 7.302.0 deploy over the 7.255.0 host
adds no member — `ENV_VARS` last moved at 7.248.0, which that host already runs. Both directions
are §8f Tier-3 — a session-lifetime question, never drift.

---

## 8. Reference data

All values live-evaluated from the 7.302.0 scripts — **both of them**, with every shared value
cross-checked for equality. **No line numbers appear in this edition except the two harness cuts
in §10, and those are located, not addresses.** Locate a symbol.

### 8a. Count oracle — 22 keys, asserted by two `_ir_validate_counts` tables

The oracle is two lists. `ry-install.fish` carries **22** tripwire literals and `ry-verify.fish`
carries **18**; the union is 22 keys, because every verify key is also an install key since
7.257.1 put `EXPECTED_VULKAN_PKGS` on the install side. The asymmetry is by design — each script
asserts only what it actually owns.

```
║ KEY                            ║ COUNT ║ INSTALL ║ VERIFY ║
║────────────────────────────────║───────║─────────║────────║
║ KERNEL_PARAMS                  ║ 15    ║ yes     ║ yes    ║
║ MKINITCPIO_HOOKS               ║ 11    ║ yes     ║ yes    ║
║ MKINITCPIO_MODULES             ║ 1     ║ yes     ║ yes    ║
║ MKINITCPIO_COMPRESSION_OPTIONS ║ 1     ║ yes     ║ yes    ║
║ LOGIND_IGNORE_KEYS             ║ 8     ║ yes     ║ yes    ║
║ WP_BLUEZ_ROLES                 ║ 4     ║ yes     ║ yes    ║
║ ENV_VARS                       ║ 12    ║ yes     ║ yes    ║
║ SYSCTL_VALUES                  ║ 9     ║ yes     ║ yes    ║
║ PKGS_ADD                       ║ 18    ║ yes     ║ yes    ║
║ PKGS_DEL                       ║ 9     ║ yes     ║ yes    ║
║ MASK                           ║ 11    ║ yes     ║ yes    ║
║ EXPECTED_VULKAN_PKGS           ║ 2     ║ yes     ║ yes    ║
║ EXPECTED_SERVICES              ║ 5     ║ yes     ║ yes    ║
║ _RY_PKG_MANAGED_SERVICES       ║ 1     ║ yes     ║ no     ║
║ _RY_POST_HOOKS                 ║ 18    ║ yes     ║ no     ║
║ _RY_PHASE_NAMES                ║ 6     ║ yes     ║ no     ║
║ _RY_BOOT_CRITICAL_DSTS         ║ 4     ║ yes     ║ yes    ║
║ _RY_BACKUP_TARGETS             ║ 4     ║ yes     ║ yes    ║
║ _RY_TMPDIR_GLOBS               ║ 4     ║ yes     ║ no     ║
║ SYSTEM_DESTINATIONS            ║ 15    ║ yes     ║ yes    ║
║ USER_DESTINATIONS              ║ 3     ║ yes     ║ yes    ║
║ _RY_ARGPARSE_SPEC              ║ 3 / 5 ║ yes     ║ yes    ║
```

**One tunable legitimately differs across the pair and is the declared exception:**
`_RY_ARGPARSE_SPEC` (install `h/help v/version install-file=+`; verify `--exclusive=verify,check
h/help v/version verify check`). `_RY_TMPDIR_GLOBS`, the second exception at 7.219.0, is
install-only now: ry-verify's copy was empty by the 7.233.0 upload and left the script at
7.250.0. Run-state globals (`MODE`, `VERIFY_FAIL`, `_RY_BACKUP_DIR`, `_RY_HOME_NEW`,
`_RY_MVPROBE_DIR`) take per-script initial values and are not tunables. Anything else diverging
is a lockstep failure, not a variation.

**Six keys moved this rebase and every literal moved with them:** `ENV_VARS` 11 → 12, `PKGS_ADD`
17 → 18, `_RY_POST_HOOKS` 17 → 18, `USER_DESTINATIONS` 2 → 3, ry-install's `_RY_TMPDIR_GLOBS` 6
→ 4 (one glob gone in each of the 7.233.0 and 7.245.0 uploads) and ry-verify's
`_RY_ARGPARSE_SPEC` 6 → 5 (`report`, 7.264.0); `WP_BLUEZ_ROLES:4` is new in both lists and
`EXPECTED_VULKAN_PKGS:2` joined ry-install's. The managed-file count went 17 → 18 → 17 → 18
across 7.220.0, 7.229.0 and 7.256.0 with a different eighteenth file at each end
(`51-porosvoc-softmixer.conf`, then `51-ry-bluez-roles.conf`), and `PKGS_DEL` went 9 → 10 → 9
across 7.220.0 and 7.223.0 (`jack2`) — two more round trips a count comparison cannot see.
**Count parity is evidence of nothing.** Only the embedded bodies (§8e) catch every class.

`_RY_EPP_LEVELS` (5), `_RY_DPM_LEVELS` (9) and `_RY_BLUEZ_ROLES` (11, since 7.256.0) are
deliberately not in either oracle — all three are accepted-value sets, not count invariants, and
both READMEs say so. Managed files = 18 (15 system + 3 user), recomputed at load; a mismatch
refuses with exit 3. **Count these by live fish eval, never by text parsing.**

**Standing check, earned the hard way:** every array-count change diffs the
`_ir_validate_counts` literals explicitly — **in both scripts** — and every certification runs
that function **unshadowed with stderr visible**. 7.162.0 shipped a `KERNEL_PARAMS:14` literal
after the count moved to 15 and every run refused rc 3 until 7.162.1; the certifying battery
missed it because its harness sourced with `2>/dev/null`, which swallows `_err_loud`. **The
split doubles the exposure**: a count change needs two literal edits, and a half-applied edit
produces a working installer and a refusing verifier. This rebase's negative control: one extra
`ENV_VARS` member makes both scripts refuse with `count drift: got=13 expected=12`.

### 8b. Perf scalars, maxima, and the fifteen change sites

```
║ GLOBAL                  ║ VALUE          ║ CEILING                                        ║
║─────────────────────────║────────────────║────────────────────────────────────────────────║
║ CPUPOWER_GOVERNOR       ║ powersave      ║ DECIDED (owner, 7.217.0) — not a maximum;      ║
║                         ║                ║ regex ^[a-z][a-z0-9_-]*$; CPPC floor at        ║
║                         ║                ║ scaling_min_freq                               ║
║ GPU_DPM_LEVEL           ║ high           ║ CLOSED at high (T5) — not the same as at max   ║
║ EPP_PREFERENCE          ║ performance    ║ AT MAX (_RY_EPP_LEVELS, 5 members); LIVE under ║
║                         ║                ║ powersave                                      ║
║ EXPECTED_SCALING_DRIVER ║ amd-pstate-epp ║ NO MAX — VERIFY-ONLY GLOBAL, absent from       ║
║                         ║                ║ ry-install entirely; tunes NOTHING             ║
║ BLACKLIST_AMDXDNA       ║ false          ║ boolean; false with amd_iommu=off or iommu=off ║
║                         ║                ║ is a preflight refusal — unreachable while     ║
║                         ║                ║ neither token ships                            ║
```

`_RY_EPP_LEVELS`: `default performance balance_performance balance_power power` — five; the
kernel's string set is six at v7.2 (with `custom`) and seven from v7.3 (with `dynamic`), and the
profile adds neither (T5). `_RY_DPM_LEVELS` (9): `auto low high manual profile_standard
profile_min_sclk profile_min_mclk profile_peak perf_determinism`. Domain validation lives in
`_ir_validate_keys` **in both scripts**, with wording that differs on purpose ("refusing to
deploy" vs "refusing to run"). Re-probed at 7.302.0: shipped values rc 0 on both sides, five
install / three verify validators silent. **`_err_loud` exits rather than returns** — run each
negative case in its own subprocess.

**Globals present on one side only, by design:** `EXPECTED_SCALING_DRIVER` (verify);
`BOOT_SPACE_CRIT`/`BOOT_SPACE_WARN` and `ROOT_AVAIL_CRIT`/`ROOT_AVAIL_WARN` (install
thresholds), `LOCK_DIR`/`LOCK_FILE`, `_RY_TMPDIR_GLOBS` and the phase and post-hook arrays
(install), plus each script's own exit constants (`EXIT_DRIFT` verify-only; `EXIT_BOOT_CRIT`,
`EXIT_LOCK`, `EXIT_RUN_TMPFAIL` and `EXIT_RUN_MISUSE` install-only) and runtime state.
`EXPECTED_VULKAN_PKGS` sits on both sides since 7.257.1. 91 top-level globals are shared,
counted as column-0 `set -g` declarations outside function bodies — the method reads 80 at
7.219.0, where the previous edition's unrecorded one read 78. A parity check that expects every
global on both sides reports the one-sided ones as false failures.

**A full perf-value change touches 15 sites at this pin, the same count as 7.219.0; ry-install's
README carries its seven as list items now, not table rows. Enumerate all of them in any TUNE.**

```
║ #    ║ FILE                 ║ CARRIES                                                  ║
║──────║──────────────────────║──────────────────────────────────────────────────────────║
║ 1-2  ║ both scripts         ║ set -g CPUPOWER_GOVERNOR powersave + its value-specific  ║
║      ║                      ║ comment "CPPC floor at min; EPP performance steers the   ║
║      ║                      ║ firmware"                                                ║
║ 3-4  ║ both scripts         ║ set -g GPU_DPM_LEVEL high + its value-specific comment   ║
║      ║                      ║ "gfx1151 DPM; high pins clocks, gating stays active"     ║
║ 5-6  ║ both scripts         ║ set -g EPP_PREFERENCE performance (line also holds       ║
║      ║                      ║ _RY_EPP_LEVELS; its comment is value-neutral)            ║
║ 7    ║ ry-install README    ║ Managed Files item: cpupower-service.conf — governor     ║
║      ║                      ║ (`powersave`)                                            ║
║ 8    ║ ry-install README    ║ Managed Files item: 99-ry-perf.rules — GPU DPM level     ║
║      ║                      ║ `high`                                                   ║
║ 9    ║ ry-install README    ║ Service Keys item: CPUPOWER_GOVERNOR = powersave ->      ║
║      ║                      ║ GOVERNOR=                                                ║
║ 10   ║ ry-install README    ║ Service Keys item: GPU_DPM_LEVEL = high -> udev ATTR     ║
║ 11   ║ ry-install README    ║ Service Keys item: EPP_PREFERENCE = performance -> udev  ║
║      ║                      ║ ATTR                                                     ║
║ 12   ║ ry-install README    ║ Service Keys prose: the CPUPOWER_GOVERNOR /              ║
║      ║                      ║ EPP_PREFERENCE sentence ("the CPPC floor drops to        ║
║      ║                      ║ minimum at idle")                                        ║
║ 13   ║ ry-install README    ║ Gaming Stack bullet: game-performance (the profile pins  ║
║      ║                      ║ the powersave governor with EPP performance instead)     ║
║ 14   ║ ry-install CHANGELOG ║ new entry inserted after the preamble                    ║
║ 15   ║ ry-verify CHANGELOG  ║ new entry — the lockstep bump forces one                 ║
```

**Two NON-sites**, recorded so they are neither re-added nor silently lost: the udev generator's
`--description` carries no perf value and is a LOCATE anchor only; and **ry-verify's README
carries none of the three tuned values** — its Checks table names "GPU DPM level, CPU governor,
EPP" as *scope*, and its Verify-Only Keys list carries only `EXPECTED_SCALING_DRIVER`
(`amd-pstate-epp`), which tunes nothing. **The rest follows automatically:** the udev generator
interpolates `$EPP_PREFERENCE` and `$GPU_DPM_LEVEL` into its rules and comments, and the
cpupower generator interpolates `$CPUPOWER_GOVERNOR`; on the verify side `_vss_udev` greps the
interpolated values, `_verify_static_system` checks `GOVERNOR=$CPUPOWER_GOVERNOR` inline through
`_chk_grep`'s `env` parser, which unwraps the body's single quotes, and `_vrk_gpu_state` and
`_vrk_cpu_state` compare sysfs against the globals. Verify by re-rendering, not by reading
lines.

**Grep traps:** `powersave` sits on 4 lines in each script (5 occurrences in ry-verify), and
only the governor global is in scope — the rest is `NM_WIFI_POWERSAVE` plumbing.
`balance_performance` has exactly 1 hit per script, the surviving `_RY_EPP_LEVELS` member.
**"clock-floor" has 0 hits in both scripts.** `grep -ci 'audit\|spec'` reports false hits from
`_RY_ARGPARSE_SPEC`, "inspect" and ry-verify's README calling the tool a "standalone audit";
references to this brief are **0** in all shipped files.

**Measured deltas from the last perf change** (7.217.0, governor performance → powersave):
cpupower **126 → 124 B (−2)**, value substitution only. **No perf value has moved since**, and
the eighteen-file total is now **6,229 B**; predict against that figure and against an **833 B**
udev body — the Xbox controller rule and its header reword added 222 B at 7.248.0 without
touching a perf value. **On a re-apply use verbatim strings — never paraphrase edit wording from
memory. The acceptance test is reproducing the predicted SHAs, not a passing functional
battery.**

### 8c. Configured values

**KERNEL_PARAMS (15, sorted as emitted, unchanged since 7.217.0):** `amd_pstate=active`
`btusb.enable_autosuspend=n` `fsck.mode=force` `fsck.repair=yes` `iommu=pt` `ipv6.disable=1`
`mt7925e.disable_aspm=1` **`nowatchdog`** `nvme_core.default_ps_max_latency_us=0`
`pcie_aspm.policy=performance` `processor.max_cstate=1` `quiet` `split_lock_detect=off`
`usbcore.autosuspend=-1` `zswap.enabled=0`. Emitted cmdline = these 15 plus `rw` and
`root=UUID=` — **seventeen fields.** `ttm.pages_limit=20971520` is gone (7.217.0),
`amd_iommu=on` is gone (T3-5), and `fsck.mode` reads `force` (T3-3).

```
║ TOKEN                               ║ IN kernel-parameters.txt ║ CITE INSTEAD        ║
║─────────────────────────────────────║──────────────────────────║─────────────────────║
║ amd_pstate=                         ║ YES                      ║ —                   ║
║ iommu= (the pt half)                ║ YES; pt = passthrough    ║ —                   ║
║ processor.max_cstate=               ║ YES                      ║ —                   ║
║ split_lock_detect=                  ║ YES                      ║ —                   ║
║ usbcore.autosuspend=                ║ YES                      ║ —                   ║
║ nowatchdog (T3-7)                   ║ YES — both detectors     ║ —                   ║
║ pcie_aspm= (policy= is a modparam)  ║ pcie_aspm= only          ║ pcie/Kconfig        ║
║ mitigations= (G-4 candidate)        ║ YES                      ║ —                   ║
║ transparent_hugepage= (G-11)        ║ YES                      ║ —                   ║
║ amd_dynamic_epp= (never set)        ║ YES to v7.3 (doc lag);   ║ amd-pstate.c        ║
║                                     ║ gone at 7.4-rc3          ║                     ║
║ fsck.mode= / fsck.repair=           ║ NO — systemd-side        ║ systemd-fsck(8)     ║
║ ipv6.disable=                       ║ NO                       ║ networking docs     ║
║ zswap.enabled=                      ║ NO                       ║ admin-guide/mm      ║
║ nvme_core.default_ps_max_latency_us ║ NO — module param        ║ drivers/nvme        ║
║ btusb.enable_autosuspend=           ║ NO — module param        ║ drivers/bluetooth   ║
║ mt7925e.disable_aspm=               ║ NO — module param        ║ mt76/mt7925/pci.c   ║
║ ttm.pages_limit (G-2, dropped)      ║ NO — module param        ║ ttm/ttm_tt.c        ║
║ amdgpu.ppfeaturemask (G-17)         ║ NO — module param        ║ amdgpu/amdgpu_drv.c ║
║ amdgpu.sg_display (G-20)            ║ NO — module param        ║ amdgpu/amdgpu_drv.c ║
║ amdgpu.gttsize (DEPRECATED)         ║ NO — module param        ║ do not propose      ║
```

**ENV_VARS (12, `~/.config/environment.d/10-environment.conf`, 0600):** `DXVK_LOG_LEVEL=none`
**`GSK_RENDERER=gl`** `MANGOHUD=1` **`MANGOHUD_DLSYM=1`** `MESA_SHADER_CACHE_MAX_SIZE=16G`
`POWERDEVIL_NO_DDCUTIL=1` `PROTON_LOCAL_SHADER_CACHE=1` **`RADV_PERFTEST=nggc,nircache`**
**`SDL_GAMECONTROLLER_IGNORE_DEVICES=0x3434/0x0e20,0x3434/0xd030,0x3434/0x0b00`**
`VKD3D_DEBUG=none` `VKD3D_SHADER_DEBUG=none` `WINEDEBUG=-all`. The newest member is 7.220.0's,
with the third id added at 7.248.0: SDL games skip the Keychron K2 HE, its Link receiver and the
Q0 HE numpad, which they would otherwise read as joysticks. It is a session value with two
per-title catches, both in ry-install's README: it needs Steam Input off for the title, and
under proton-cachyos (11.0-20261015) the `wayland` compat flag keeps the list only with
`PROTON_NO_STEAMINPUT=0` while `sdlinput` always drops it. The two 7.212.1 additions stand
(`nircache` joined at 7.217.0): `RADV_PERFTEST` is live in Mesa 26.3.1 (G-6), `MANGOHUD_DLSYM`
has no reader in MangoHud 0.8.4 (G-10). `GSK_RENDERER` changed value at 7.195.0, `ngl` → `gl` —
GTK's documented renderer set at library version 4.24.1 is
`help|broadway|cairo|opengl|gl|vulkan`, so the shipped value is the current spelling of the same
workaround (GTK4 off its Vulkan renderer, which aborts on gfx1151). **No FSR4 variable ships.**
No drirc, no ttm/amdgpu module params, no ICD pin. `_vre_envvars` and the static user check both
iterate the array, so a member added or removed here needs **no verifier edit**.

**SYSCTL_VALUES (9, `/etc/sysctl.d/95-ry-overrides.conf`, priority 95):**
`kernel.nmi_watchdog=0` `net.core.default_qdisc=fq` `net.ipv4.tcp_congestion_control=bbr`
`net.ipv4.tcp_notsent_lowat=16384` `net.ipv4.tcp_slow_start_after_idle=0`
`vm.compaction_proactiveness=0` `vm.max_map_count=2147483642` `vm.watermark_boost_factor=0`
**`vm.watermark_scale_factor=125`**. Stored `k=v`, emitted `k = v` — normalize whitespace in any
parity check. **`vm.swappiness=150` was dropped at 7.171.0 and `vm.watermark_scale_factor=125`
was added at 7.195.0; the count ended where it started.** Both `netdev_budget` keys were removed
at 7.157.0; an absent key leaves the kernel default. **The generator emits ONE header comment
and then exactly one `key = value` line per entry — it does not annotate individual keys and
never did.** **Known non-defect:** in a non-initial network namespace the `net.*` keys fail
ENOENT because those tables are init_net only — a container signature, not a host fault.

**Vendor interaction, re-measured this rebase:** `cachyos-settings 1:1.4.5-1` ships
`/usr/lib/sysctl.d/70-cachyos-settings.conf` with **twelve** keys — `vm.swappiness=100`,
`vm.vfs_cache_pressure=50`, `vm.dirty_ratio=10`, **`vm.page-cluster=0`**,
`vm.dirty_background_ratio=3`, **`kernel.nmi_watchdog=0`**,
`kernel.unprivileged_userns_clone=1`, `kernel.printk`, `kernel.kptr_restrict=2`,
`net.core.netdev_max_backlog=4096`, `fs.file-max`, `kernel.sysrq=1` — and **neither watermark
key**. Against 1:1.4.1-1's twelve, `vm.dirty_bytes`, `vm.dirty_background_bytes` and
`vm.dirty_writeback_centisecs` gave way to the two ratio keys and `kernel.sysrq`. It also ships
`/usr/lib/udev/rules.d/30-zram.rules`, unchanged: on `ACTION=="change"` for zram0 with
`initstate` 1 it sets **`SYSCTL{vm.swappiness}="150"`** and writes `N` to zswap's `enabled`, so
the live swappiness is 150 and a `sysctl.d` view that says 100 is stale by design. Priority 95
loads after 70, so the profile's `nmi_watchdog=0` wins a tie it did not need to contest, and its
two watermark keys are genuinely additive. **Do not add `vm.page-cluster` or `vm.swappiness` —
the vendor owns both.**

**MASK (11):** `ananicy-cpp.service` `power-profiles-daemon.service`
`NetworkManager-wait-online.service` `avahi-daemon.service` `avahi-daemon.socket` `ufw.service`
`sleep.target` `suspend.target` `hibernate.target` `hybrid-sleep.target`
`suspend-then-hibernate.target`. **EXPECTED_SERVICES (5):** `fstrim.timer`
`NetworkManager.service` `cpupower.service` `nftables.service` `bluetooth.service`.
**`_RY_PKG_MANAGED_SERVICES` (1, install-only):** `NetworkManager.service` — in both sets; strip
it before isolating the intersection gates.

**PKGS_ADD (18):** nvme-cli, cachyos-gaming-meta, cachyos-gaming-applications,
**cachyos-benchmarker**, lib32-mesa, mkinitcpio-firmware, fd, sd, dust, procs, bottom, htop,
lm_sensors, rtkit, realtime-privileges, **pipewire-jack** (7.220.0), nftables, pacman-contrib.
**PKGS_DEL (9, `-Rns`, rdep-aware via pactree):** plymouth, cachyos-plymouth-bootanimation,
cachyos-plymouth-theme, breeze-plymouth, plymouth-kcm, micro, cachyos-micro-settings,
cachy-update, kdeconnect. **AUR: none** — 14 resolve in Arch extra/multilib/core and 4 in
`[cachyos]`. Vulkan via chwd: vulkan-radeon + lib32-vulkan-radeon in `EXPECTED_VULKAN_PKGS` —
asserted by ry-verify and, since 7.257.1, installed by ry-install when missing.
`cachyos-gaming-applications` (which pulls in `cachyos-gaming-meta`) is what puts gamescope,
MangoHud and Steam on the box (G-15), so nothing in §3c needs installing; `cachyos-benchmarker`
is an opt-in bench suite with no service or config surface.

**WP_BLUEZ_ROLES (4, `~/.config/wireplumber/wireplumber.conf.d/51-ry-bluez-roles.conf`, 0600,
7.256.0):** `a2dp_sink` `a2dp_source` `bap_sink` `bap_source`, spliced unquoted into one
`bluez5.roles = [ … ]` list inside `monitor.bluez.properties`. No `hfp_*`/`hsp_*` role, so no
headset profile — and no microphone — is offered; the `bap_*` pair idles while LE Audio stays
off (T5). Entries are validated against `_RY_BLUEZ_ROLES` (11 PipeWire role names), and a change
try-restarts WirePlumber.

**LOGIND_IGNORE_KEYS (8):** `HandlePowerKey` `HandlePowerKeyLongPress` `HandleSuspendKey`
`HandleSuspendKeyLongPress` `HandleHibernateKey` `HandleHibernateKeyLongPress` `HandleRebootKey`
`HandleRebootKeyLongPress`, emitted as `<key>=ignore`. The 4 uncovered `Handle*` keys are the 3
lid-switch ones plus `HandleSecureAttentionKey` — correctly out of scope for a mini-PC.

**MKINITCPIO:** `MODULES=(amdgpu)` (early KMS); HOOKS (11) base systemd autodetect microcode
modconf kms keyboard sd-vconsole block filesystems fsck — **identical to Arch mkinitcpio's
shipped default at 42.2-1 (core, re-read 2026-11-22), as it was at 41.1 and 42**; COMPRESSION
zstd with `COMPRESSION_OPTIONS=(-3)`; explicit `BINARIES=()` / `FILES=()`. ry-install's
`_vmh_order_checks` enforces **eleven** HOOKS constraints (ry-verify checks existence only since
7.234.0); moving `sd-vconsole` ahead of `systemd` returns **2**, not 1, because that permutation
breaks two ordered pairs, and a full position swap breaks four (both re-probed at 7.302.0).

**Service keys are 16 install / 17 verify.** The block is byte-identical across the pair except
for one line: `EXPECTED_SCALING_DRIVER` exists only in ry-verify. Only two keys reach their
destination under their own name (`COUNTRY`; `LOGIND_IGNORE_KEYS` -> 8 `Handle*Key=ignore`
lines); the rest are **renamed on the way out** (`BT_AUTO_ENABLE`->`AutoEnable`,
`EPP_PREFERENCE`->udev `ATTR{cpufreq/energy_performance_preference}`,
`CPUPOWER_GOVERNOR`->`GOVERNOR=`, `RESOLVED_MDNS`->`MulticastDNS=`,
`WP_BLUEZ_ROLES`->`bluez5.roles`), **so grepping a generated file for a script variable name
returns nothing.** `EXPECTED_SCALING_DRIVER` writes nothing at all, and
`BLACKLIST_AMDXDNA=false` emits nothing. **The block declares 19 globals install-side and 20
verify-side; `_RY_DPM_LEVELS`, `_RY_EPP_LEVELS` and `_RY_BLUEZ_ROLES` are internal validation
arrays with no README representation — strip them before any parity comparison, and expect 16 /
17 after the strip** (the previous edition's 15 / 16 plus `WP_BLUEZ_ROLES`). **The sdboot
generator emits `REMOVE_EXISTING=` before `OVERWRITE_EXISTING=` while the README list follows
declaration order; never "fix" the list to emission order.**

### 8d. Generated-file byte anchors

```
║ FILE                                             ║ 7.219.0 ║ 7.302.0 ║ DELTA ║
║──────────────────────────────────────────────────║─────────║─────────║───────║
║ /boot/loader/loader.conf                         ║ 130     ║ 130     ║       ║
║ /etc/kernel/cmdline                              ║ 342     ║ 342     ║       ║
║ /etc/sdboot-manage.conf                          ║ 502     ║ 502     ║       ║
║ /etc/mkinitcpio.conf                             ║ 248     ║ 248     ║       ║
║ /etc/systemd/resolved.conf.d/99-cachyos-resolved ║ 130     ║ 130     ║       ║
║ /etc/systemd/logind.conf.d/99-cachyos-logind     ║ 331     ║ 331     ║       ║
║ NetworkManager-dispatcher.service.d/logging.conf ║ 219     ║ 219     ║       ║
║ /etc/NetworkManager/conf.d/99-cachyos-nm.conf    ║ 254     ║ 308     ║ +54   ║
║ /etc/iw-regdomain                                ║ 88      ║ 88      ║       ║
║ /etc/bluetooth/main.conf                         ║ 147     ║ 147     ║       ║
║ /etc/nftables.conf                               ║ 1,038   ║ 1,038   ║       ║
║ /etc/default/cpupower-service.conf               ║ 124     ║ 124     ║       ║
║ /etc/sysctl.d/95-ry-overrides.conf               ║ 411     ║ 411     ║       ║
║ /etc/udev/rules.d/99-ry-perf.rules               ║ 611     ║ 833     ║ +222  ║
║ /etc/modprobe.d/60-ry-modules.conf               ║ 177     ║ 167     ║ -10   ║
║ ~/.config/environment.d/10-environment.conf      ║ 352     ║ 428     ║ +76   ║
║ ~/.config/MangoHud/MangoHud.conf                 ║ 495     ║ 521     ║ +26   ║
║ ~/.config/wireplumber/…/51-ry-bluez-roles.conf   ║ —       ║ 262     ║ new   ║
║──────────────────────────────────────────────────║─────────║─────────║───────║
║ TOTAL (18 managed files; 17 at 7.219.0)          ║ 5,599   ║ 6,229   ║ +630  ║
```

The udev rule at **833 B** and the **6,229 B** total are the anchors for any perf-value change.
**The cmdline and sdboot rows moved together again, by not moving:** `KERNEL_PARAMS` held, so
both stayed at 342 / 502 B, and every other row that moved did so for an edit no array carries —
a new stanza (NM), a new rule (udev), a header reword (modprobe, udev) or new literals (HUD).
The environment row is the exception that proves the rule: it moved with `ENV_VARS`. **A
byte-anchor table cannot represent every change** — `/etc/mkinitcpio.conf` once changed content
at a zero byte delta, which is why §8e exists. **Measure as written files** (`$fn > tmp; stat -c
%s`), never `string collect`.

### 8e. Generated bodies — all eighteen, byte-exact

Rendered from the 7.302.0 generators under the §10 harness, **3/3 deterministic**; sorted
per-file manifest sha `b30d856bfa0582a2` and deploy-order concatenation sha `9964a414979aaa65`
(both methods pinned in §10 and re-validated this rebase: applied to the 7.219.0 renders they
reproduce `13cc3bd1e5875e5b` and `cbb4b29f2da14f23` exactly). **Every body was also rendered
from `ry-verify.fish` and compared: all eighteen are byte-identical across the pair, Sigma 6,229
B on each side.** All seventeen old bodies were diffed against the 7.219.0 fences: **five
changed and carry their 7.219.0 size as "was" in the label; twelve are byte-identical; the
WirePlumber drop-in is new.** Reproduce before diffing; do not diff against a prior edition's
fences without re-rendering.

**`/boot/loader/loader.conf`** (130 B):

```
# ry-install: systemd-boot loader config (managed file, do not edit by hand)
default @saved
timeout 0
console-mode keep
editor no
```

**`/etc/kernel/cmdline`** (342 B):

```
rw root=UUID=12345678-1234-1234-1234-123456789abc amd_pstate=active btusb.enable_autosuspend=n fsck.mode=force fsck.repair=yes iommu=pt ipv6.disable=1 mt7925e.disable_aspm=1 nowatchdog nvme_core.default_ps_max_latency_us=0 pcie_aspm.policy=performance processor.max_cstate=1 quiet split_lock_detect=off usbcore.autosuspend=-1 zswap.enabled=0
```

**`/etc/sdboot-manage.conf`** (502 B):

```
# ry-install: sdboot-manage config (managed file, do not edit by hand)
LINUX_OPTIONS="amd_pstate=active btusb.enable_autosuspend=n fsck.mode=force fsck.repair=yes iommu=pt ipv6.disable=1 mt7925e.disable_aspm=1 nowatchdog nvme_core.default_ps_max_latency_us=0 pcie_aspm.policy=performance processor.max_cstate=1 quiet split_lock_detect=off usbcore.autosuspend=-1 zswap.enabled=0"
LINUX_FALLBACK_OPTIONS="quiet"
DEFAULT_ENTRY="manual"
REMOVE_EXISTING="yes"
OVERWRITE_EXISTING="yes"
REMOVE_OBSOLETE="yes"
```

**`/etc/mkinitcpio.conf`** (248 B):

```
# ry-install: mkinitcpio config (managed file, do not edit by hand)
MODULES=(amdgpu)
BINARIES=()
FILES=()
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block filesystems fsck)
COMPRESSION="zstd"
COMPRESSION_OPTIONS=(-3)
```

**`/etc/systemd/resolved.conf.d/99-cachyos-resolved.conf`** (130 B):

```
# ry-install: systemd-resolved drop-in, link DNS from DHCP (managed file, do not edit by hand)
[Resolve]
MulticastDNS=no
LLMNR=no
```

**`/etc/systemd/logind.conf.d/99-cachyos-logind.conf`** (331 B):

```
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

**`/etc/systemd/system/NetworkManager-dispatcher.service.d/logging.conf`** (219 B):

```
# ry-install: NetworkManager-dispatcher logging drop-in (managed file, do not edit by hand)
# LogLevelMax drops info-level dispatcher lines (journald-logged; StandardError=null ineffective)
[Service]
LogLevelMax=notice
```

**`/etc/NetworkManager/conf.d/99-cachyos-nm.conf`** (308 B, was 254 B):

```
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

**`/etc/iw-regdomain`** (88 B):

```
# ry-install: wireless regulatory domain (managed file, do not edit by hand)
COUNTRY=US
```

**`/etc/bluetooth/main.conf`** (147 B):

```
# ry-install: BlueZ daemon config (managed file, do not edit by hand)
[General]
FastConnectable=true

[Policy]
AutoEnable=true
ReconnectAttempts=3
```

**`/etc/nftables.conf`** (1038 B):

```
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
        # ICMPv6: NDP, MLD, and error/PMTUD types (RFC 4890 host minimum); live on the fallback entry
        icmpv6 type { echo-request, destination-unreachable, packet-too-big, time-exceeded, parameter-problem, nd-router-solicit, nd-router-advert, nd-neighbor-solicit, nd-neighbor-advert, mld-listener-query } accept
    }
    chain forward { type filter hook forward priority filter; policy drop; }
    chain output { type filter hook output priority filter; policy accept; }
}
```

**`/etc/default/cpupower-service.conf`** (124 B):

```
# ry-install: cpupower.service governor, read via EnvironmentFile= (managed file, do not edit by hand)
GOVERNOR='powersave'
```

**`/etc/sysctl.d/95-ry-overrides.conf`** (411 B):

```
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

**`/etc/udev/rules.d/99-ry-perf.rules`** (833 B, was 611 B):

```
# ry-install: udev performance and input rules (managed file, do not edit by hand)
# NVMe scheduler none (lowest tail latency; diverges from CachyOS kyber default)
ACTION=="add|change", KERNEL=="nvme[0-9]*n[0-9]*", ENV{DEVTYPE}=="disk", ATTR{queue/scheduler}="none"
# AMD P-State EPP performance (CPPC hint)
ACTION=="add|change", SUBSYSTEM=="cpu", KERNEL=="cpu[0-9]*", ATTR{cpufreq/energy_performance_preference}="performance"
# GPU performance level high (gfx1151)
ACTION=="add", KERNEL=="card[0-9]*", SUBSYSTEM=="drm", ENV{DEVTYPE}=="drm_minor", DRIVERS=="amdgpu", ATTR{device/power_dpm_force_performance_level}="high"
# Xbox Wireless Controller ignored by libinput (games still read it directly)
ACTION!="remove", SUBSYSTEM=="input", KERNEL=="event[0-9]*", ATTRS{name}=="Xbox Wireless Controller", ENV{LIBINPUT_IGNORE_DEVICE}="1"
```

**`/etc/modprobe.d/60-ry-modules.conf`** (167 B, was 177 B):

```
# ry-install: module blacklist (managed file, do not edit by hand)
# no directives: BLACKLIST_AMDXDNA=false (NPU path); MT7925 ASPM handled on the kernel command line
```

**`~/.config/environment.d/10-environment.conf`** (428 B, was 352 B):

```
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

**`~/.config/MangoHud/MangoHud.conf`** (521 B, was 495 B):

```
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

**`~/.config/wireplumber/wireplumber.conf.d/51-ry-bluez-roles.conf`** (262 B, new):

```
# ry-install: WirePlumber Bluetooth audio roles (managed file, do not edit by hand)
# no hfp_*/hsp_* role: no headset profile to drop to when an app opens a microphone
monitor.bluez.properties = {
  bluez5.roles = [ a2dp_sink a2dp_source bap_sink bap_source ]
}
```

### 8f. Removal and addition reconciliation — state the tier for any change you recommend

```
║ TIER ║ CLASS                          ║ ON CHANGE                ║ DETECTION                 ║
║──────║────────────────────────────────║──────────────────────────║───────────────────────────║
║ 1    ║ value in a generated file      ║ self-heals on the next   ║ n/a — cannot orphan       ║
║      ║ (KERNEL_PARAMS, ENV_VARS,      ║ deploy; the generator    ║                           ║
║      ║ SYSCTL_VALUES, WP_BLUEZ_ROLES, ║ rewrites wholesale       ║                           ║
║      ║ ...)                           ║                          ║                           ║
║ 1    ║ ANY tunable, either script     ║ self-heals ONLY if BOTH  ║ a one-sided edit makes    ║
║      ║                                ║ scripts are edited       ║ verify assert a value     ║
║      ║                                ║                          ║ install no longer writes  ║
║ 2    ║ masked unit dropped from MASK  ║ stays masked forever     ║ INFO + MASK_ORPHAN        ║
║ 2    ║ stale 60-ry-*.conf drop-in     ║ stays on disk            ║ WARN +                    ║
║      ║                                ║                          ║ MODPROBE_STALE_DROPIN     ║
║ 2    ║ managed file dropped from the  ║ stays on disk            ║ INFO "Stray:" +           ║
║      ║ destinations                   ║                          ║ STRAY_SWEEP (7.229.0)     ║
║ 2    ║ external sdboot-manage drop-in ║ n/a — never ours         ║ WARN +                    ║
║      ║                                ║                          ║ SDBOOT_DROPIN_PRESENT     ║
║ 2    ║ external mkinitcpio.conf.d     ║ n/a — never ours         ║ WARN +                    ║
║      ║ drop-in, or a preset with its  ║                          ║ MKINITCPIO_DROPIN_PRESENT ║
║      ║ own _config                    ║                          ║ /                         ║
║      ║                                ║                          ║ MKINITCPIO_PRESET_CONFIG  ║
║ 2    ║ other WirePlumber config that  ║ n/a — never ours; its    ║ WARN per file +           ║
║      ║ sets bluez5.roles              ║ roles add to ours        ║ WP_ROLES_SWEEP            ║
║ 3    ║ package dropped from PKGS_ADD, ║ stays installed, or      ║ NOT DETECTED — by design  ║
║      ║ or added to PKGS_DEL then      ║ stays removed, forever   ║ (T5)                      ║
║      ║ dropped                        ║                          ║                           ║
║ 3    ║ env var dropped from ENV_VARS  ║ stays in a LIVE session  ║ NOT DETECTED — the file   ║
║      ║                                ║ until next login         ║ self-heals, the session   ║
║      ║                                ║                          ║ does not                  ║
║ 3    ║ env var ADDED to ENV_VARS      ║ absent from a LIVE       ║ WARN "NOT SET in current  ║
║      ║                                ║ session until next login ║ session"                  ║
║ 3    ║ env var VALUE changed in       ║ the old value stays in a ║ FAIL "(expected: ...)"    ║
║      ║ ENV_VARS                       ║ LIVE session until next  ║ until re-login            ║
║      ║                                ║ login                    ║                           ║
║ 3    ║ hand-edit to any of the three  ║ destroyed on the next    ║ NOT DETECTED and NOT      ║
║      ║ USER files                     ║ deploy, no backup kept   ║ RECOVERABLE since 7.176.0 ║
║ —    ║ value hardcoded in a generator ║ self-heals like Tier 1   ║ UNASSERTED unless a       ║
║      ║ body with no array behind it   ║                          ║ _chk_grep is written by   ║
║      ║                                ║                          ║ hand — the T2-6 shape     ║
```

Tier 2 is reportable but never self-healing and never sets DRIFT — the operator must act by
hand; `--check` logs `MODPROBE_STALE_DROPIN` and `MASK_ORPHAN` and nothing else from this tier.
Tier 3 is invisible in both directions except one row, and **this rebase exercised all three
shapes**: 7.220.0 *added* `SDL_GAMECONTROLLER_IGNORE_DEVICES` and `pipewire-jack` (in the file
at deploy, in the session only at the next login); 7.220.0 put `jack2` in `PKGS_DEL` and 7.223.0
took it out again, and a package that run removed does not come back; and 7.248.0 *changed* the
SDL value, which is the one visible Tier-3 case — a session that predates the deploy FAILs
`_vre_envvars` until the next login. **The user-file row is the sharpest** — three files now,
none backed up, and the `.ry.orig` preserve that used to soften it was removed at 7.176.0. **The
stray row is the one this rebase added:** 7.229.0 dropped the WirePlumber soft-mixer rule that
7.220.0 had made managed, and the same release taught ry-verify to list unmanaged files beside
managed destinations as INFO, package-owned files apart. **The last row lost its best example at
7.198.0:** the HUD directives are literals with no array behind them, and they carry one
`_chk_grep` each — which is also why a HUD edit is a three-place edit (G-9).

### 8g. Gates, exits, backups

- **Preflight validator chain, called from `_init_runtime`: five deep in ry-install, three in
  ry-verify.** `_ir_validate_counts` (22 / 18 tripwires) -> `_ir_validate_keys` (domains and
  charsets; the nftables<->`ipv6.disable` coupling is a loud WARN) -> `_ir_validate_sets` ->
  `_ir_validate_post_hooks` **(install only — ry-verify has no post-hook table to mirror)** ->
  `_ir_validate_change_keys` **(install only: the four change-key literals — the resolved and
  NetworkManager drop-ins, the environment.d file that keys the PowerDevil re-apply, and since
  7.256.0 the WirePlumber drop-in — must each be a managed destination, and since 7.274.0 every
  `_RY_BOOT_CRITICAL_DSTS` member must be a managed system destination, else `_err_loud` + exit
  3)**. Two more `_init_runtime` refusals follow in both scripts: a `_RY_BACKUP_TARGETS` member
  under `sysctl.d` or (by the 7.245.0 upload) `environment.d`, whose generator has side effects,
  and a package name that starts with a dash. All re-probed at 7.302.0 on the pinned scripts,
  unshadowed, stderr visible: **rc 0, silent.** **There is no `_ry_validate_keys`,
  `_ry_validate_counts` or `_ry_validate_post_hooks`** — those names return rc 127, which looks
  like a signal and is only an unknown command. Real siblings, and their homes:
  `_ry_validate_mkinitcpio_hooks` (both), `_ry_validate_mkinitcpio_modules`, `_rvc_dispatch`,
  `_ry_validate_configs` (install only).
- **`_ir_validate_sets` refuses four intersections in ry-install and three in ry-verify**, each
  `_err_loud` + exit 3: `PKGS_ADD ∩ PKGS_DEL`, `EXPECTED_VULKAN_PKGS ∩ PKGS_DEL` (both scripts
  since 7.257.1 — the previous edition's "deliberately uncovered" fourth is covered now),
  `EXPECTED_SERVICES ∩ MASK`, and install-only `_RY_PKG_MANAGED_SERVICES ∩ MASK`. All shipped
  intersections are empty; the last is normally shadowed by the third — a forward guard, not a
  defect. **Any recommendation that adds a package or unit must be checked against all four — a
  contradiction is a hard deploy refusal, not a silent misbehavior.**
- **The `BLACKLIST_AMDXDNA=false` refusal is unreachable on the shipped profile.** Since 7.234.0
  in ry-install and 7.240.0 in ry-verify it keys on `amd_iommu=off` **or** `iommu=off` in
  `KERNEL_PARAMS` and says "drop amd_iommu=off / iommu=off; set iommu=pt"; neither token ships.
  Do not cite it as a live gate; do not remove it either — it is the guard that makes a re-add
  safe.
- **Phases (6, install only):** Preflight -> Packages -> Configuration -> Services (fstab ->
  resolved -> pkg-remove -> mask -> enable -> regdom) -> Boot -> Finalize, mirrored 1:1 across
  the array, `_progress`, the orchestrator, the log headers and the README. `_PROG_STEPS`
  derives from the array, so phase order cannot drift. Finalize also keeps the **pending-apply
  ledger** (7.233.0): `$HOME/ry-install/pending-apply` is where a run that stops before Finalize
  records the restarts it still owes, and the next run of the same boot performs them even when
  the drop-in did not change; a marker from an earlier boot is dropped. **ry-verify has no phase
  array** — its structure is the twelve-orchestrator list in §9.
- **Hardware gate (both scripts):** CPU model match on `EXPECTED_CPU_MATCH` = `Ryzen AI Max`;
  sole override `RY_INSTALL_SKIP_HARDWARE_CHECK=1` (`SKIP_HW=1` does nothing); fail-closed on an
  unreadable model; `--verify` warns and continues (`test "$MODE" = verify` since 7.264.0
  retired `--report`), deploy, `--install-file` and `--check` exit 3. Since 7.218.0 an unmanaged
  `--install-file` exits 2 *before* this gate.
- **Runtime env inputs are exactly three:** `RY_RUN_TIMEOUT` (read by ry-install only),
  `RY_INSTALL_SKIP_HARDWARE_CHECK`, `NO_COLOR`. **Every profile toggle is an embedded scalar set
  unconditionally with `set -g`, so an exported env var of the same name is clobbered — opting
  in means editing the script(s).** `NO_COLOR` needs a non-empty value; `RY_RUN_TIMEOUT`
  defaults to 3600 s, `0` disables it, and package, boot and database commands floor at 7200 s.
- **Dependencies: ry-install's `_ry_check_deps` asks for 41 hard-required commands** (missing
  any -> rc 1) **+ 8 warn-only optional tools** (`modinfo pgrep tput pkill ping realpath ip
  kill`), plus a `df --output` probe and systemd >= 250. **7.254.0 moved `bootctl` from optional
  to required and added `ln`, `readlink` and `uname`** — 37 + 9 at 7.219.0. **`ry-verify.fish`
  runs no `_ry_check_deps` phase**, but **both scripts gate seven commands at load, before
  argument dispatch,** each a loud exit 3 that `--check` keeps silent: ry-install `id true test
  timeout find stat date`, ry-verify `id true test find stat date findmnt` (five and four at
  7.219.0). Everything else in ry-verify is guarded at its call site, and its README's exit-3
  row lists a missing dependency first — **the previous edition's "no dependency gate in
  ry-verify" was half a fact.** Profile-installed tools (`nft`, `pactree`, `paccache`, `sysctl`,
  `udevadm`, `bluetoothctl`, `timedatectl`, `ufw`, `iw`) are call-site `command -q` guarded and
  deliberately undeclared — **do not "fix" the asymmetry.** Since 7.219.0 the MODULES preflight
  checks each installed kernel rather than the running one, so a kernel upgraded before the run
  does not block install.
- **Exit model, 14 constants across the pair — 13 declared in ry-install, 10 in ry-verify:** 0
  OK · 1 FAIL · 2 USAGE · 3 PREFLIGHT · 4 BOOT_CRIT (install only) · 5 LOCK (install only) · 10
  DRIFT (**verify only**); sentinels 11 GEN_NOFN, 12 GEN_NOUUID, 13 GEN_SYSCTL, 14 GEN_ENVD, 250
  AS_MISUSE (both), 251 RUN_TMPFAIL and 255 RUN_MISUSE (install only) — **function returns only,
  never process exits.** Signals map to 128+N. **No orphan class reaches EXIT_DRIFT.** **Exit 1
  has a second meaning in both scripts since 7.234.0:** `-h`/`-v` output that could not be
  written. The previous edition's second meaning — a `--report` HTML that could not be written —
  left with `--report` at 7.264.0. Root `--check` -> rc 3 silent, no JSONL; other root modes ->
  rc 2 loud. **Since 7.195.1 / 7.195.2 every `--check` bootstrap refusal past the argv peek is
  stderr-silent** — log-file create gates, the load-time command gates, the hardware gate, all
  validators, the managed-file count tripwire — so a silent rc 3 is the design, and the JSONL
  (written first, header keeping an empty argv element since 7.197.0) is where the reason lives.
  Lock dir `$HOME/ry-install/.lock`, **install-side only**: since 7.233.0 a pidfile from an
  earlier boot or a reused PID is reclaimed, and since 7.276.0 any symlinked lock directory, a
  dangling one included, is refused (7.274.0 first refused one at reclaim). `--verify` and
  `--check` are lock-free and ry-verify declares no lock globals at all.
- **THE OK COUNT IS VOID FOR 7.302.0 — do not quote one as current.** The last measured figure
  is **295 OK (211 static + 84 runtime)**, 0 FAIL / WARN / GEN_FAIL, on the host deployed at
  **7.203.0** (2026-09-17) — one under the full expectation, because no `.ry.bak` existed and
  `_vsc_backups` reports that as INFO. The host has run **7.255.0** since the owner's 2026-10-27
  report, with no `--verify` baseline recorded, and the pair now ships 7.302.0. The delta is not
  derivable from a literal: the SDL member adds a static and a runtime check, the WirePlumber
  drop-in adds a static block and a role sweep, the stray, HOOKS-override and NM-P2P checks are
  new, and `--report` is gone. The expected count is empirical by construction — re-baseline
  from a clean post-deploy `--verify` run and record the split; until then any OK count in any
  brief is a historical observation. This is advisory read A3.
- **JSONL logs land under `$HOME/ry-install/logs/<YYYY-MM-DD>/<mode>-<timestamp>-<pid>.jsonl`**
  for **both** scripts; ry-verify's `MODE` is `verify` or `check`. ry-verify writes into the
  ry-install tree by design, which is why its `--help` mentions `ry-install/` paths. That is not
  a split relic. A glob that misses the `logs/<date>/` level returns zero hits silently, which
  reads as "the key was never emitted".
- **Argument parsing is per-script.** ry-install: `h/help v/version install-file=+` (3) — since
  7.218.0 a repeated `--install-file` exits 2 instead of deploying only the last path.
  ry-verify: `--exclusive=verify,check h/help v/version verify check` (5, since 7.264.0 dropped
  `report`). No positionals; `--` ends parsing and anything after exits 2. Glued short flags
  early-intercept and, since 7.211.0, take only `h` and `v` (`-Vh` and `-hV` fail like `-V`),
  first char winning (`-hv` -> help); `-h`/`-v` are honored before the root guard. **`--install`
  is not a flag** — install is ry-install's default no-arg mode, and fish's wgetopt abbreviation
  resolves `--install` to `--install-file` while rejecting `--ver` in ry-verify (ambiguous
  between `--verify` and `--version`) with exit 2; both re-probed on fish 3.7.0. Documented fish
  behavior; `-S` would break the 3.6 floor. **`--install-file` is an unknown option in ry-verify
  (exit 2), `--verify`/`--check` are unknown in ry-install, and `--report` is unknown in both**
  — that is the split working, not a relic.
- **Backups are ONE guarantee, not two.** The 4 boot-critical destinations plus `/etc/fstab` get
  `.ry.bak` **plus post-write re-read and restore** on a run that rewrites one; the host held
  zero copies before its 7.255.0 deploy (owner, 2026-10-27). The other 14 destinations get
  **nothing**: the `.ry.orig` first-adoption preserve was removed at 7.176.0 and the install
  script contains zero references to it. Copies live **outside the destination tree**, in
  `$HOME/ry-install/backups` (0700), under slash-encoded names — `/etc/fstab` becomes
  `_etc_fstab.ry.bak`. **Do not look for a backup beside the managed file, do not describe the
  14 as backed up in any form, and do not recommend `.ry.orig` for the boot four — it was weaker
  than what they have and it no longer exists.** `_vsc_backups` sweeps the backup dir plus a
  legacy scan and FAILs only on an EMPTY copy; absence is `_info`, a stray `.ry.orig` is
  `_info`, a directory squatting on a backup name WARNs (7.250.0, because the next backup there
  would fail), and nothing is ever auto-removed or migrated. A symlinked destination is replaced
  by a regular file on install (7.201.0) and FAILed by verify's checksum phase first (7.202.0).

---

## 9. Verify-surface ownership

**The entire verify surface lives in `ry-verify.fish`: 80 functions = 12 orchestrators + 68
subs** (`_vsb` 13 · `_vsc` 5 · `_vsp` 3 · `_vss` 9 · `_vssv` 1 · `_vsu` 1 · `_vrk` 5 · `_vrkm` 6
· `_vrsv` 11 · `_vre` 7 · `_vrs` 5 · `_vpd` 1 · `_vmh` 1). **The census moved +14 / −3 this
rebase, and two of the fourteen are renames:** `_vss_orphan_masks` became `_vssv_orphan_masks`
(first in the 7.245.0 upload) and `_vrsv_chk_cpupower_governor` became `_vrsv_chk_cpupower`
(7.260.0). The twelve new subs: `_vsc_strays` (7.229.0); `_vrsv_fw_posture` and `_vrs_note`
(7.234.0); `_vsb_mkinitcpio_dropins` and `_vsb_dropins` (7.243.0, a version never uploaded on
its own — first in the 7.245.0 upload) and `_vsc_mismatch` (first in the same upload);
`_vsb_preset_configs` (7.252.0); `_vsu_wireplumber` and `_vre_bluez_roles` (7.256.0);
`_vsb_entry_images` (7.257.0); `_vsb_esp_layout` and `_vsb_mki_unread` (7.260.0). The one real
departure is `_vmh_order_checks`, which left ry-verify at 7.234.0 — HOOKS order is an
install-side check now. The two `_vt_*` tally helpers (`_vt_fold`, `_vt_reset`) are called from
teardown and the static/runtime drivers and sit outside the census. A recommendation that
changes a value must state which **sub** asserts it and whether that sub hard-fails or warns.
**Prefix is still not ownership:** `_vsb_mki_unread` is called by `_vsb_mkinitcpio` *and* by
`_verify_static_syntax`; `_vsb_dropins` serves both drop-in subs; `_vsc_mismatch` is called by
`_vsc_check_one` and `_vsc_uuid_fallback`; `_vmh_existence_only` is called by
`_ry_validate_mkinitcpio_hooks` rather than by any orchestrator; `_vrkm_param_assert` is called
only by `_vrkm_module_params`; and `_vrkm_kp_value`, module-only at 7.219.0, has a second caller
in `_vrk_cpu_state` since 7.260.0. The previous edition's sharpest prefix trap is gone — the
rename put the orphan-mask sub under the orchestrator that calls it. Derive the map from the
call sites, never from the name — the map below was re-derived from call sites at 7.302.0,
comments stripped, and every attribution held. **The `--report` layer is gone:** its `_rpt_*`
renderers (57 at 7.219.0, 60 by 7.262.0) left with `--report` at 7.264.0, and ry-verify holds
zero `_rpt_*` functions.

```
║ ORCHESTRATOR             ║ SUBS THAT MATTER FOR TUNING FINDINGS                          ║
║──────────────────────────║───────────────────────────────────────────────────────────────║
║ _verify_static_boot      ║ _vsb_loader -> _vsb_esp_layout (ESP at /boot, $BOOT on it, no ║
║                          ║ XBOOTLDR) · _vsb_sdboot · _vsb_sdboot_dropins (WARN) ·        ║
║                          ║ _vsb_cmdline (all 15 tokens + root=UUID + rw) ·               ║
║                          ║ _vsb_mkinitcpio (live MODULES, BINARIES, FILES, HOOKS,        ║
║                          ║ COMPRESSION and _OPTIONS) · _vsb_mkinitcpio_dropins ->        ║
║                          ║ _vsb_dropins, _vsb_preset_configs (WARN on a conf.d drop-in   ║
║                          ║ or a preset _config that outranks the managed conf) ·         ║
║                          ║ _vsb_entries -> _vsb_entry_options, _vsb_entry_images (each   ║
║                          ║ linux entry's kernel and initrd present and non-empty)        ║
║ _verify_static_system    ║ inline: resolved MulticastDNS= / LLMNR= · _vss_logind ·       ║
║                          ║ _vss_nmdispatch · _vss_nm (SEVEN values in emission order:    ║
║                          ║ autoconnect-retries FIRST, backend, the two [device-no-p2p]   ║
║                          ║ keys, powersave, level, connectivity disabled LAST) ·         ║
║                          ║ _vss_regdom · _vss_bluetooth · inline: the                    ║
║                          ║ cpupower-service.conf GOVERNOR= check (env parser) ·          ║
║                          ║ _vss_sysctl (9 keys) · _vss_udev (4 rules, 5 greps:           ║
║                          ║ scheduler, EPP, DPM, card scope, Xbox libinput ignore) ·      ║
║                          ║ _vss_modprobe (blacklist + stale-dropin sweep, WARN) ·        ║
║                          ║ _vss_nft (TEN hard-fail greps since 7.258.0, three at         ║
║                          ║ 7.219.0)                                                      ║
║ _verify_static_user      ║ inline, two mechanisms: ENV_VARS (12) is ITERATED; the HUD is ║
║                          ║ a 21-literal loop — every directive, in emission order ·      ║
║                          ║ _vsu_wireplumber (the bluez5.roles line + a sweep of every    ║
║                          ║ WirePlumber config dir for another roles setter, WARN)        ║
║ _verify_static_packages  ║ _vsp_required (PKGS_ADD 18 + Vulkan 2) · _vsp_removed ·       ║
║                          ║ _vsp_pacman_conf                                              ║
║ _verify_static_services  ║ MASK 11 inline + _vssv_orphan_masks (INFO, admin-scope /etc   ║
║                          ║ and /run only) — the ONLY sub this orchestrator calls         ║
║ _verify_static_syntax    ║ no assertion sub of its own: it parses live HOOKS and calls   ║
║                          ║ _ry_validate_mkinitcpio_hooks --existence-only, which owns    ║
║                          ║ _vmh_existence_only; an unread conf reports through           ║
║                          ║ _vsb_mki_unread                                               ║
║ _verify_static_checksum  ║ _vsc_check_one over ALL 18 destinations, user files included  ║
║                          ║ (expected vs installed SHA256; a symlinked destination FAILs  ║
║                          ║ first since 7.202.0) -> _vsc_uuid_fallback (real compare      ║
║                          ║ under the installed file's UUID), _vsc_mismatch (MISMATCH row ║
║                          ║ + SHA-256 log) · _vsc_backups (zero copies INFO, an EMPTY     ║
║                          ║ copy FAIL, stray .ry.orig INFO, a directory on a backup name  ║
║                          ║ WARN) · _vsc_strays (unmanaged files beside managed ones,     ║
║                          ║ INFO)                                                         ║
║ _verify_runtime_kparams  ║ _vrk_cmdline (every token + rw) · _vrk_param_rejects          ║
║                          ║ (EFFICACY 1) · _vrk_gpu_state (QUOTED compare vs              ║
║                          ║ $GPU_DPM_LEVEL) · _vrk_cpu_state (driver, governor and EPP    ║
║                          ║ uniform across every cpufreq policy; amd_pstate status vs the ║
║                          ║ KERNEL_PARAMS value — EFFICACY 3; prefcore; dynamic_epp where ║
║                          ║ the file exists; boost) · _vrk_module_state ->                ║
║                          ║ _vrkm_module_params (EFFICACY 2: sysfs READBACK of all 8      ║
║                          ║ readable module tokens through _vrkm_param_assert, plus       ║
║                          ║ nowatchdog via kernel.watchdog), _vrkm_amdgpu, NVMe           ║
║                          ║ scheduler, _vrkm_blacklist, _vrkm_blacklist_modprobe          ║
║ _verify_runtime_services ║ _vrsv_sys_units -> _vrsv_chk_active_enabled,                  ║
║                          ║ _vrsv_chk_nftables (judged by a live policy-drop input chain, ║
║                          ║ not unit state) -> _vrsv_nft_assert_ping (WARN),              ║
║                          ║ _vrsv_chk_resolved, _vrsv_chk_cpupower ·                      ║
║                          ║ _vrsv_masked_inactive (iterates $MASK) · _vrsv_user_units ·   ║
║                          ║ _vrsv_fw_posture (ufw state + live nft rule count, INFO only) ║
║                          ║ · _vrsv_wifi -> _vrsv_wifi_nm_backend (Wi-Fi, NM backend, NM  ║
║                          ║ state, P2P device)                                            ║
║ _verify_runtime_env      ║ _vre_envvars (dynamic over $ENV_VARS — followed the SDL       ║
║                          ║ addition with no edit; NOT SET warns, a differing value       ║
║                          ║ FAILs) · _vre_sysctl_runtime (9 keys; absent and unreadable   ║
║                          ║ each WARN, a wrong value FAILs) · _vre_fstab (every ext4      ║
║                          ║ entry; reports the root-FS type) · _vre_fstab_live (WARNs     ║
║                          ║ when a fstab-listed ext4 mount lacks                          ║
║                          ║ noatime/lazytime/commit=10) · _vre_ntsync · _vre_regdom ·     ║
║                          ║ _vre_bluez_roles (no HFP/HSP profile on a connected Bluetooth ║
║                          ║ card, via pactl; WARN)                                        ║
║ _verify_runtime_session  ║ _vrs_nm_perms · _vrs_installed_file_perms · _vrs_parent_dirs  ║
║                          ║ -> _vpd_dir_perm_check; _vrs_vfat_skip and _vrs_note each     ║
║                          ║ have BOTH of the last two as callers                          ║
║ _verify_summary          ║ pass/fail/warn tally — not an assertion path                  ║
```

**The assertion surface moves with and without census movement.** The sysctl and env verifiers
iterate the profile arrays, so asserts appear and disappear as arrays change: this rebase added
one `ENV_VARS` check per surface and a `processor.max_cstate` readback, grew the HUD from
nineteen literals to twenty-one, `_vss_nm` from five greps to seven, `_vss_udev` from three
rules to four and `_vss_nft` from three greps to ten — and the census moved too. Every one of
those moves the empirical OK count, and most are invisible in a function-list diff alone — which
is why §8g voids the old figure rather than adjusting it.

**Attribution traps:**

- **The checksum path is the backstop under every grep claim in this table.**
  `_verify_static_checksum` runs `_vsc_check_one` over all eighteen destinations — all three
  user files included — comparing a full SHA256 of the regenerated bytes against the installed
  bytes. A hand-edit to any managed file therefore fails `--verify` whether or not a `_chk_grep`
  names the value. **State an "unasserted value" finding at that precision:** what a missing
  grep costs is which-value diagnosability in the run output, plus coverage of an override
  living in a *different* file, which no checksum of the managed file can see — the gap the
  drop-in, preset, stray and WirePlumber sweeps now narrow.
- **`_verify_static_user` is two different mechanisms in one orchestrator, plus a sub.** The
  environment file is checked by iterating `$ENV_VARS`, so it followed the 7.220.0 addition with
  no edit. The HUD is checked by a loop over **twenty-one literals hardcoded in the verifier** —
  every directive, in emission order, commented "lockstep". It is still a literal list: a
  directive added to the generator without a matching literal goes unasserted, which is why G-9
  is a three-place edit. Do not describe this orchestrator as "iterating the MangoHud
  directives". `_vsu_wireplumber` checks the roles line as a literal built from
  `$WP_BLUEZ_ROLES`, so a role change needs no verifier edit.
- **`_vss_nm` asserts seven values and the generator emits seven.**
  `autoconnect-retries-default=0` sits **first**, immediately under `_chk_file`, and
  `[connectivity] enabled=false` (7.200.0) sits **last** — a `_vss_*` sub asserts in **emission
  order**, and the generator writes `[main]` first and `[connectivity]` last, with the
  `[device-no-p2p]` pair third and fourth.
- **Efficacy is tested in three places, all for kernel parameters.** (1) `_vrk_param_rejects`
  reads the boot ring buffer (`journalctl -k -b 0`, `dmesg` fallback), greps for parser
  complaints, and matches them against `$KERNEL_PARAMS` in two tiers: **FAIL** when a complaint
  names a managed key, **WARN** when it only quotes a managed value, INFO when unrelated or when
  an older kernel lists a token it reads raw at boot (`KPARAM_RAW_READ`), OK when clean; every
  hit is logged `KPARAM_REJECT_LINE`. The two-tier match is the whole design point — `AMD-Vi:
  Unknown option - 'on'` names no key at all, so a key-only matcher would have missed the very
  defect that motivated the sub. (2) `_vrkm_module_params` derives an expectation for each
  managed module token from the array through `_vrkm_kp_value` and reads
  `/sys/module/<mod>/parameters/<param>` through `_vrkm_param_assert` — **all eight
  sysfs-readable tokens since 7.266.0 put `processor.max_cstate` in the loop**:
  `usbcore.autosuspend`, `nvme_core.default_ps_max_latency_us`, `ipv6.disable` and
  `processor.max_cstate` as exact ints (`_chk_sysfs_eq`), `zswap.enabled`,
  `btusb.enable_autosuspend` and `mt7925e.disable_aspm` as bools (`^[N0]$` / `^[Y1]$`),
  `pcie_aspm.policy` by a bracketed `_chk_sysfs_match` — **plus `nowatchdog` through
  `/proc/sys/kernel/watchdog` since 7.204.0.** (3) Since 7.260.0 `_vrk_cpu_state` takes the
  `amd_pstate/status` expectation from the array the same way, where 7.219.0 compared against a
  hardcoded `active`. A token the kernel accepted but did not apply fails in (2) or (3) and
  nowhere else. **The previous edition's "`processor.max_cstate` is the one managed token
  outside the loop" is void.** The three static/runtime `KERNEL_PARAMS` surfaces stay string
  matches.
- **`_vsc_uuid_fallback` closed a real hole.** The checksum path used to SKIP a destination when
  `_ROOT_UUID` was unresolvable; it re-renders under the UUID carried by the *installed* file
  and does a real compare. A brief describing a NOUUID skip is pre-7.16x.
- `_vrkm_blacklist_modprobe` is **generator-sourced** — it checks intended content, not on-disk
  extras, and with the comment-only body it asserts nothing. Attribute the drop-in sweep to
  `_vss_modprobe` / `_ry_stale_ry_dropins`, never to it.
- `_vrsv_masked_inactive` asserts every *declared* mask is present and inactive; the reverse
  direction is `_vssv_orphan_masks`, called by **`_verify_static_services`** — it is the only
  sub that orchestrator calls. Do not conflate the two directions, and note
  `_ry_orphan_masked_units` filters to **admin scope only** (`/etc`, `/run`) — vendor masks and
  `Alias=` cascades are deliberately dropped.
- `_vsb_entry_options` is a sub of **`_vsb_entries`**, not of `_verify_static_boot`. It skips
  `*-fallback.conf` by design — which is why T4-1 is invisible to verify. Its sibling
  `_vsb_entry_images` checks only that each entry's kernel and initrd exist and are non-empty.
- **`_vss_nft` hard-fails on any of ten greps** — flush, table, the three chain policies,
  invalid drop, established/related, loopback, the IPv4 ping accept and the ICMPv6 base set —
  each a whole-line match except the policy lines. **T2-8 is closed:** since 7.233.0
  `_vrsv_nft_assert_ping` matches the IPv4 `icmp type` rule per line, so the ICMPv6 line's
  `echo-request` no longer satisfies it. It still only warns. A recommendation to drop inbound
  ping must address the static hard-fail.
- **Install-side names inside ry-verify are hints, not calls.** At 7.302.0 ry-verify contains no
  `_post_*` body and no `_run` call. What remains are strings: boot fix hints that name
  `sdboot-manage gen` (seven), and the `--help` pointer to `ry-install.fish`. A raw name grep
  finds them; that is not dead code.
- **Removed asserts — do NOT verify:** `_vrkm_iommu`, `_vrk_clocksource`, `_vre_zram`,
  `_vre_tcp` (gone since 7.90.0); kernel-floor and Mesa-floor checks; the preemption advisory;
  the module-parameter `nmi_watchdog` duplicate (dropped 7.195.1 — the sysctl check remains);
  the `ttm.pages_limit` readback (7.199.0 – 7.216.0), which left with its token; **HOOKS order
  in ry-verify (7.234.0)**; **the soft-mixer checks (7.220.0 – 7.228.0)**. No THP, KSM, `ttm.*`,
  drirc or baloo assert exists at 7.302.0 — which is what makes G-2 and G-11 unverifiable as
  well as decided.
- **Sandbox artifact, not a regression:** ry-install's `_ry_validate_mkinitcpio_hooks` returns
  rc 1 and `_ry_validate_configs` rc 3 in a container because `/etc/mkinitcpio.conf` is absent
  (re-probed at 7.302.0); call ry-install's `_vmh_order_checks` directly to test HOOKS ordering
  — ry-verify no longer carries it, and `_ry_validate_configs` there is rc 127, an unknown
  command. Always A/B a nonzero validator rc against the previous release.

**Output-channel invariant — reconciled; do not re-file as drift.** Every leveled user-facing
message funnels through `_msg_print`, honoring QUIET / `_RY_OUTPUT_BROKEN` / `_RY_NO_COLOR` /
isatty(2). Raw `>&2` counts differ by scope and by script and are **all** correct under their
own scoping; the remainder are top-level pre-init preflight writes made before `_msg_print` is
defined — the load-time command gates of §8g among them. The invariant means "single authority
for leveled user-facing output", not "sole writer to fd 2" — the latter reading generates a
false finding every time. stdout carries only `--help` and `--version`, in both scripts.

---

## 10. Reproduction method and its traps

Recorded so the next rebase does not re-pay these costs. **Everything here is done twice** —
once per script — and the cross-script comparison is the point, not a formality.

- **Two harnesses.** Cut each script just before its `# ── MAIN: ARGPARSE + MODE SELECTION ──`
  banner — **L3837 in ry-install.fish and L2798 in ry-verify.fish at 7.302.0** (L3350 / L3010 at
  7.219.0; L3304 / L2506 at 7.197.0; L4790 at 7.163.0, when there was one script). **Always
  locate the banner** — across this rebase it moved 487 lines down in one script and 212 up in
  the other. Then delete the L3 source guard and `source` the result as a non-root user with a
  **writable `$HOME`**:

  ```fish
  sed -n '1,3836p' ry-install.fish | sed '3d' > hi.fish
  sed -n '1,2797p' ry-verify.fish  | sed '3d' > hv.fish
  ```

  Without the L3 deletion the guard fires and every count silently reads 0; without a writable
  `$HOME` the log-directory init aborts the source part-way and counts read 0 the same way —
  different cause, identical symptom. Pre-create `$HOME/.config/fish` and
  `$HOME/.local/share/fish`, and make the worktree **and every parent directory** `a+rX`.
- **Run the harness from a clean fish state.** Since 7.250.0 both scripts erase, at load, every
  inherited *global* named like internal state (`_RY_*`, `_PROG_*`, `_KCONFIG_*`, `_flag_*`,
  `_ROOT_UUID` and a short list more), and exit 3 on a *universal* of such a name or with fish's
  `regex-easyesc` feature off. A harness that sets `_ROOT_UUID` before `source` loses it
  silently; one whose user carries a stray `set -U _RY_…` refuses outright. Set harness globals
  **after** sourcing, and run with `env -i` and `--no-config`.
- **Shadow `exit` before sourcing** (`function exit; end`, then `functions -e exit`) so the
  fallen-through top level completes; oracle counts, scalars and all 18 generators then probe in
  ONE shell per script. TRAP: that flow calls `_ry_erase_handlers`, so the live function table
  UNDER-COUNTS handler families — census from `^function ` at column 0 in source (**255 install
  / 193 verify** at 7.302.0; 209 / 232 at 7.219.0, before `--report` left), never from a
  `functions --all --names` diff. Second trap: `grep -oP '^function \K[A-Za-z0-9_]+'` truncates
  `_content_*` names at the first dot. Use `[^ ;]+`.
- **Source with stderr visible, and run `_ir_validate_counts` unshadowed in every cert — on both
  scripts.** Sourcing with `2>/dev/null` swallows `_err_loud` refusals — exactly how the 7.162.0
  tripwire escape shipped certified. Independently, WARN/INFO text is invisible in the harness
  even with stderr open: `QUIET` is pinned `true` pre-argparse and flipped only in MAIN, which
  the cut removes. **Assert warn branches by rc and by JSONL, never by watching for text.**
- **`test -w /tmp` bails rc 3 before anything else.** A sandbox reproduction needs a non-root
  user *and* a writable `/tmp` (`chmod 1777 /tmp`), with probe scripts world-readable.
- **Array counts by live fish eval, never text parsing.** `eval echo \$$name` collapses a fish
  array and reports every count as 1 — use `for e in $$name` in a sourced harness. Continuation
  regexes truncate multi-line declarations (`ENV_VARS` spans two lines at 7.302.0), `set -g --`
  evades awk (both scripts declare `_RY_ARGPARSE_SPEC` that way), and several service keys share
  one `set -g` line, which breaks any line-anchored `^set -g NAME` scalar extraction — use a
  non-anchored `finditer`, de-duplicate preserving order, strip trailing `;`.
- **Filter generators with `string match -qr '^_content_(_|HOME)'` in a loop.** A bare
  `_content_*` glob also catches the `_content_fn_for` dispatcher and returns **19**, and
  `string match -r` with a capture group returns the groups as extra elements — filter, do not
  map. A `_content__*` double-underscore glob silently finds only **15**, missing the three
  `$HOME`-rooted user files. Fish function names contain dots, so a `[A-Za-z0-9_-]*` charset
  truncates them and fabricates duplicates. **If a Sigma digest comes back as the empty-input
  sha `e3b0c442…`, nothing was captured** — that is the tell.
- **Set `_ROOT_UUID`** (single underscore, not `_RY_ROOT_UUID`) with any 36-char valid-shape
  UUID, or the cmdline generator returns 12 / `GEN_NOUUID` and `_ry_validate_configs` returns rc
  3, which reads as a regression. Set it as a **global**, after `source` (see above), and
  restore it afterwards — fish is function-scoped, so a caller's `set -l` is invisible to the
  generator. Since 7.251.0 a *universal* `_ROOT_UUID` cannot reach the cmdline at all.
- **Generated bytes must be measured as WRITTEN FILES** (`$fn > tmp; stat -c %s`), never `(cmd |
  string collect)` — collect strips each trailing newline and the 18-file total reads 18 B
  short, a phantom deficit that looks like anchor drift. `string length` counts characters and
  under-reports for the same reason.
- **Render from BOTH scripts and diff body-for-body.** This is a mandatory step and it is cheap:
  18 renders per script, `cmp` each pair. Cross-script equality plus equal Sigma (**6,229 B**)
  is the only check that catches a lockstep break in an embedded value — counts, READMEs and
  CHANGELOGs can all look right while one script's generator drifts.
- **Determinism by SORTED per-file manifest — method written down.** For each of the 18
  generator functions write the body to a file and `sha256sum` it; emit one line per generator
  as `<sha256><two spaces><generator function name>`, **sorted by function name**; `sha256sum`
  that list and keep the first 16 hex: **`b30d856bfa0582a2`** at 7.302.0. Second, method-simple
  digest: concatenate the 18 bodies in deploy order (`SYSTEM_DESTINATIONS` then
  `USER_DESTINATIONS`) and `sha256sum` the stream: **`9964a414979aaa65`**. The r2 figure
  `34b27247cdcccfe9` could not be reproduced under any sort key or line format tried, while
  every body matched its fences byte-for-byte — a method artifact, retired at the 7.197.0
  edition. A sha change across *methods* is expected, not drift; only compare figures computed
  the same way, and the fence diff stays the authoritative content check. Re-validated this
  rebase: applied to bodies rendered from the 7.219.0 commits, both methods reproduce
  `13cc3bd1e5875e5b` and `cbb4b29f2da14f23` exactly.
- **Verify every "before" column against a RENDERED BODY, not memory.** This rebase could render
  the old pin from git (`fcbaedb`, `0feab1e`) — prefer that, and fall back to the previous
  edition's fences only when the old scripts are unavailable. A drift row asserting a change
  that never happened passes every count check and every byte check — only an old-vs-new body
  diff catches it. Extract fences with a **toggle-based** fence walker; a naive `re.findall` on
  triple-backticks consumes alternating pairs and under-reports. Two reusable gotchas: the
  walker inherits the *last seen* bold label, so fences after the final body are mis-attributed
  (take the first fence per label, and do not read the extras as a nineteenth body); and the
  cmdline fence always "differs" unless the stub UUID matches §8e — compare everything after
  `root=UUID=`.
- **Version attribution comes from the commit, not from a folded CHANGELOG range.** Every upload
  to both repos is a commit named "Add files via upload" whose script header carries the
  version, so `git show <commit>:<script>` dates a change exactly. The folded range blocks name
  versions inside their bullets; when the two disagree, the commit wins — the 7.229.0-era fold
  once credited 7.220.0's SDL, P2P, soft-mixer and `pipewire-jack` changes to 7.224.0, and the
  7.302.0 fold corrects it. Four versions the CHANGELOGs name — 7.232.0, 7.235.0, 7.243.0 and
  7.246.0 — were never uploaded as commits of their own, so their bullets are the only date
  their changes have; the code first shows them at the next upload. A change no bullet records
  dates only to its first upload — T2-8's fix is first visible in the 7.233.0 upload, and the
  never-uploaded 7.232.0 (whose only bullet is MangoHud's `text_outline=0`) cannot be ruled out.
- **Fence-aware heading checks are mandatory.** A naive `^# ` scan false-reports H1 violations
  on the `#` comments inside the nft, udev, sysctl and config fences.
- **Byte-vs-character length.** Banner and line-length checks must count CHARACTERS; `awk
  length` under a C locale counts bytes and falsely flags box-drawing content. In box tables `—`
  is ONE character; validate width uniformity per contiguous `^║` block, and **generate the
  tables rather than hand-aligning them** — a small padding helper makes uniformity true by
  construction instead of true by inspection.
- **CRLF and banner false positives.** A byte-level `b'\r' in raw` test reports dozens of hits
  that all sit inside string literals; test `line.endswith(b'\r')` instead. Inside a Python
  heredoc write `b'\r'`, not `b'\\r'` — the escaped form counts literal backslash-r text and
  makes a clean file read CRLF-tainted. A "contains U+2500" banner check flags functions whose
  box characters are in runtime `_echo` output — split the comment and code classes first.
- **Verify the upload before trusting it, and expect it to be ahead — or not to be the artifact
  at all.** The 7.163.0 rebase arrived one release ahead, the 7.195.0 rebase thirty-two releases
  and one repository split ahead, the 7.197.0 rebase two ahead, and the 7.219.0 rebase's upload
  was this brief's own `main` archive. This rebase began the same way — the brief's `main` zip
  plus an account-audit archive, neither carrying the pair — so the pair was cloned from GitHub
  `main`, eighty-three minor versions ahead of the pin; the owner's two repo zips arrived
  mid-rebase and matched the clones member for member. Hash the archives against §0, read the
  zip comment (codeload writes the full commit ID there), read the version in each script
  header, confirm the two match each other, then confirm with the README/CHANGELOG hashes. **All
  8-hex anchors are `sha256sum | cut -c1-8`, not CRC-32.**
- **Sandbox limits.** Target host paths do not exist, so only sudo-fail and preflight paths are
  exercisable and a full install cannot complete by design. `_err_loud` **exits** rather than
  returns — run each negative test in its own subprocess. fish `count` counts its arguments plus
  the newlines piped to it inside fish (`echo -n foo | count` prints 0; re-probed on fish 3.7.0)
  — ry-install's `_has_wireplumber` relies on exactly that. `find -type d` returns 0 hits for
  cpufreq because the path is a symlink — use `-xtype d` or a glob + `test -d`. `/bin/sh` is
  dash, so `$'\033'` is NOT expanded — build the byte with `printf` first or an ANSI count reads
  0 on every axis.
- **Network from the sandbox.** **git.kernel.org cgit `/plain/` answers with an Anubis
  proof-of-work page instead of the file** — read kernel source from the `torvalds/linux` mirror
  on raw.githubusercontent.com at a tag (`v7.2`, `v7.3`, `v7.4-rc3` this rebase), and take tags
  from `git ls-remote` against git.kernel.org, which still answers. **github.com answered 403 to
  this session and api.github.com refused it,** so issue state could not be read (§1a records
  both issues `source_unreachable`), and codeload.github.com refused the `main` zips — `git
  clone` over HTTPS still works and is the fallback. gitlab.com's REST API answers
  linux-firmware tag and per-file commit queries; gitlab.freedesktop.org, docs.mesa3d.org,
  docs.gtk.org, wiki.archlinux.org and mirror.cachyos.org answer (package payloads — **prefer
  extracting the package, `tar --zstd`, over reading a git raw path; CachyOS repo layout differs
  from package layout**). gitlab.freedesktop.org 504'd twice at the 7.163.0 rebase — retry
  before recording `source_unreachable`.

---

## 11. Scope and output contract

**In scope:** recommendations only — do not emit a modified script. Hardware-anchored to gfx1151
/ Zen 5 / RDNA 3.5 / CachyOS / 128 GB unified with a 32 GiB carveout / dual 10 GbE / 85 W BIOS
ceiling / **a fixed 60 Hz 3440x1440 display without adaptive sync**. **Both 10 GbE links are
down and wlan0 carries the default route** (T0-8) — a networking recommendation that assumes the
wired links are in use is describing the hardware, not the deployment. That gap is itself
candidate G-8. **The display is part of the anchor:** a frametime recommendation that assumes
VRR or a refresh above 60 describes a different machine.

**Out of scope:** dotfiles, shells, editors, secrets, backups, multi-user, non-CachyOS, laptops,
UKI, BIOS flashing. Per-game Proton tuning is secondary to system-wide config and lives in §3c;
BIOS *settings* (the 85 W ceiling, the UMA carve) belong to the BIOS reference companion, and §3
names them only because they frame every other candidate.

**Rules:**

1. Respect deliberate trade-offs — flag and quantify, do not auto-FIX. Reserve FIX for
   incorrect, superseded, deprecated, or harmful values.
2. Rate IMPACT × RISK (High/Med/Low). Default KEEP when impact is marginal and risk is
   non-trivial.
3. Never invent params, flags, keys, options or URLs. Cite a source or mark UNCERTAIN. **Two
   UNCERTAINs are on the record and must not be resolved by guessing:** G-17's safe value set,
   and whether Strix Halo advertises `X86_FEATURE_CPPC_PERF_PRIO` (G-23 — settle it with `ls`,
   never from source). The previous edition's other six are closed: four release bounds were
   recovered from git, T4-6's bound was withdrawn with T4-6, and GTK's NEWS dates the `ngl` →
   `gl` rename (§5).
4. Flag every source conflict and name the trusted side. The live conflicts are nftables rule
   order (Gentoo vs nftables.org/ArchWiki) and zram swappiness (ArchWiki 180 vs the CachyOS
   vendor's 150 — set by its `30-zram.rules` udev rule, which overrides the 100 in its own
   sysctl file; the vendor ships the running value). The netdev-budget conflict (Red Hat vs
   ESnet) is preserved in §4 even though the keys are gone, because it is why the measurement
   gate existed. **Inside the artifact, a commit outranks a folded CHANGELOG range** when the
   two date a change differently (§10).
5. Give exact versions (kernel / Mesa / linux-firmware / proton-cachyos / package) and exact
   before -> after, mapped to the in-script global **and to both scripts**.
6. **Do not carry values forward from any earlier edition.** 7.302.0 moved them: `ENV_VARS` is
   12, `PKGS_ADD` is 18, `WP_BLUEZ_ROLES` is 4, the managed files are 18 (3 user), the tripwires
   are 22 / 18, Sigma is 6,229 B, the udev body 833 B, the environment body 428 B, the
   NetworkManager body 308 B, the modprobe body 167 B and the MangoHud body 521 B.
   `KERNEL_PARAMS` is still 15, the cmdline body still 342 B, the sysctl body still 411 B, and
   the governor still `powersave`. A recommendation that quotes 17 managed files, 11 `ENV_VARS`,
   a 611 B udev body or a `--report` mode as shipped is a stale-source error; the converse binds
   equally for everything §1b lists as changed.
7. **A gate that has returned is not an action.** All eight T0 items are answered — but T0-7's
   result is historical rather than operative, T0-6's form is version-conditional at the 7.3
   boundary the distribution kernel has now crossed, A3 was answered for 7.203.0 (295 OK) and
   stays open for 7.302.0 with the host at 7.255.0 and no baseline recorded, and A4 (MES version
   against linux-firmware 1:20261019-1) is open.
8. A question closed by a code change is closed. A question closed by upstream evidence (§4) is
   closed. A question closed by a recorded maintainer decision (T3-1, T3-3, T2-3, DPM `high`,
   sched_ext, the governor, the carveout, THP, LE Audio off, `--report`'s removal) is closed —
   argue against the decision explicitly or leave it alone. **A recorded decision can be
   reversed by the owner**; the governor's three flips, `ttm.pages_limit` and the boosters are
   the standing examples, and a reversal updates the record rather than reopening the argument.
9. A correction in §5 is binding.
10. **§3 must be returned every rebase, not just when something breaks.** Each G-item comes back
    with its gate state — open, measured, blocked, narrowed or retired — and a measured null
    retires a row permanently. Adding a row requires a documented mechanism and a source; "I
    have seen this recommended" is not one. An empty §3b is a reportable finding about the
    audit, not a clean bill of health for the machine.
11. **Every finding is a two-script finding until proven otherwise.** State which script owns
    each claim. A value lives in both; a verify sub lives only in ry-verify; a deploy gate, the
    lock, the phase array, the post-hook table, the pending-apply ledger and `_ry_check_deps`
    live only in ry-install — while the load-time command gates, the validators' first three
    links and the hardware gate live in both, worded per script. A brief that says "the script"
    without naming which one is ambiguous at best and wrong at worst.
12. **A Linux 7.4 consequence is dated, not current; a 7.3 consequence is the distribution's.**
    linux-cachyos builds 7.3.5-2, so T0-6's removed file, G-24's second pipe, the `dynamic` EPP
    value and its reachability under powersave, and the VRAM-only dmem eviction describe the
    packaged kernel — but the host's `uname -r` is unrecorded since the previous edition's
    7.2.8, so each stays conditional on that one read. Every 7.4 statement (the EPP array's move
    into `amd-pstate.h`, the performance-policy exemption for the `performance` value itself,
    `amd_dynamic_epp=` leaving `kernel-parameters.txt`) is forward-looking and must carry its
    kernel version; a finding that treats a 7.4 fact as the running state is as stale-source as
    one that carries a 7.2 fact forward.
13. **Adopted is not measured.** A candidate the owner ships (G-6, G-10) keeps its uncertainty
    until a §3d A/B on this box produces a frametime result; record the adoption with its
    release and "UNMEASURED". A source read can still retire an adopted row outright — G-10 had
    no reader to measure — and that retirement is a measured null under rule 10.

**Required output:**

- **Findings matrix** (box-drawn, code-fenced, grouped by tier): ITEM · CURRENT · CALL
  (KEEP/TUNE/FIX/UNCERTAIN) · RECOMMENDED · IMPACT · RISK · EVIDENCE.
- **Gaming uplift matrix** for §3: ID · LEVER · GATE STATE · MEASURED EFFECT (or
  `not_determinable`) · TIER · NEXT STEP. Frametime and 1% lows, never average FPS.
- **Before -> after** for each TUNE/FIX, naming the in-script global, **both scripts**, and —
  for any perf value — all 15 sites from §8b.
- **Tier placement** for every recommendation, and the reconciliation tier (§8f) for any removal
  *or* addition.
- **Oracle delta** for anything that changes an array length, plus the affected byte anchors
  from §8d, **plus the tripwire literal in each script that must move with it.** If a change
  moves no count and no byte anchor, say so explicitly and cite the §8e fence — the
  `mkinitcpio.conf` and `SYSCTL_VALUES` precedents mean silence there is a defect.
- **Verify-surface statement:** which sub asserts the changed value, or an explicit "nothing
  does", and whether the assertion tests **presence or efficacy** — the three efficacy paths are
  `_vrk_param_rejects` (parser complaints), `_vrkm_module_params` (sysfs readback of all eight
  readable module tokens, plus `nowatchdog` via `kernel.watchdog`) and `_vrk_cpu_state`'s
  `amd_pstate` status read against the array, and all three cover kernel parameters only.
  **"Nothing does" must be qualified by the checksum backstop:** every managed file is
  SHA256-compared by `_vsc_check_one`, so an unasserted value is undiagnosed, not undetected,
  unless the override lives in another file.
- **Security delta** (§6, ordered).
- **Verdict** per tier plus overall (PASS / PASS-WITH-FIXES / FAIL).
- **Methodology:** source list with access dates and versions; unknowns marked UNCERTAIN.

---

## Sources

**Primary, accessed 2026-11-22:** github.com `ryanmusante/ry-install` and
`ryanmusante/ry-verify` `main` by `git clone` (`0f7218a`, `ef17ed7`, both pushed 2026-11-21) and
their histories from the 7.219.0 commits (`fcbaedb`, `0feab1e`), one script header per upload,
for every version attribution · the owner's two `main` zips (uploaded 2026-11-21 local; comments
`0f7218ab…` / `ef17ed70…`; members byte-identical to the clones) · raw.githubusercontent.com
torvalds/linux at `v7.2`, `v7.3` and `v7.4-rc3`: `drivers/cpufreq/amd-pstate.c`
(`energy_perf_strings[]` six at v7.2 incl. `custom`, seven at v7.3 adding `dynamic`, moved to
`amd-pstate.h` at 7.4-rc3; `epp_boost` 0 hits throughout; `dynamic_epp` 25 / 17 / 17 lines;
`early_param` for `amd_dynamic_epp` at v7.2 only; performance-policy MinPerf `bios_min_perf ?:
nominal_perf` at v7.3 and 7.4-rc3; `floor_freq` 14 / 16 / 16 hits),
`Documentation/admin-guide/kernel-parameters.txt` (`amd_dynamic_epp=` listed at v7.2 and v7.3,
gone at 7.4-rc3; `nowatchdog`, `mitigations=`, `transparent_hugepage=` present; 0 hits for
`clearcpuid`, `fsck.mode`, `ttm.pages_limit`), `gfx_v11_0.c` (`num_pipe_per_me = 2` at v7.3 and
7.4-rc3, IP 11.5.1 in the case list), `amdgpu_gtt_mgr.c` (0 cgroup/dmem hits),
`amdgpu_vram_mgr.c` (`dmem_cgroup_register_region` from v7.3), `amdgpu_drv.c` (`gttsize` int
0600 with its deprecation comment, `ppfeaturemask` hexint 0444, `sg_display` int 0444),
`ttm/ttm_tt.c` (`pages_limit` ulong 0644), `drivers/iommu/amd/init.c` (nine options, no `on`),
`r8169_main.c`, `mt7925/pci.c` and `drivers/pci/pcie/Kconfig` · `git ls-remote` git.kernel.org
mainline and stable tags (v7.4-rc3; v7.3.5, v7.2.15) · CachyOS/linux-cachyos PKGBUILD (7.3.5-2)
and `config` (7.3 series: `TRANSPARENT_HUGEPAGE_ALWAYS=y`, `NTSYNC=m`, soft- and hard-lockup
detectors `=y`) · mirror.cachyos.org listings (linux-cachyos 7.3.5-2 x86_64 and v4, mesa
3:26.3.1-5, gamescope 3.17.0-1, linux-firmware 1:20261019-1, proton-cachyos 1:11.0.20261015-1,
systemd-boot-manager 21-1) and package payloads, extracted with `tar --zstd`: `cachyos-settings
1:1.4.5-1` (`70-cachyos-settings.conf`, `30-zram.rules`), `cachyos-gaming-applications 1.0.0-4`
and `cachyos-gaming-meta 1:1.0.0-9` (`.PKGINFO` depends), Arch `mkinitcpio 42.2-1` (core;
`mkinitcpio.conf` HOOKS, `hook.preset`) · CachyOS/CachyOS-PKGBUILDS `master`
systemd-boot-manager (24) · gitlab.freedesktop.org mesa `VERSION` (27.0.0-devel) and
`radv_instance.c` at `mesa-26.3.1` (`nggc`, `nircache`) · docs.mesa3d.org relnotes index
(26.3.1) and `envvars` · docs.gtk.org `gtk4/running` (library version 4.24.1; `GSK_RENDERER`
value set) and GTK `NEWS` (4.17.4, 4.19.1) · flightlessmango/MangoHud tags (v0.8.4) and `master`
199227b `src/gl/shim.c` · gitlab.com kernel-firmware/linux-firmware tags (20261019) and the
commit feed for `amdgpu/gc_11_5_1_mes_2.bin` (2026-10-16 head) · CachyOS/proton-cachyos tags and
README at 11.0-20261015 (`wayland` and `sdlinput` compat flags, `PROTON_NO_NTSYNC`) · systemd
`main` 5371d8f (`git log`, `cgroup.c`: no dmem; PR #37079 unmerged) · amd.com Ryzen AI Max+ 395
specifications (55 W default TDP, cTDP 45–120 W) and Beelink's GTR9 Pro power-mode figures (120
W, 140 W) · MangoHud #1794 and systemd #33579: `source_unreachable` (github.com 403,
api.github.com refused).

**Primary, accessed 2026-09-27 and carried forward:** codeload.github.com `ry-install` and
`ry-verify` `main`
archives (pushed 2026-09-27) · raw.githubusercontent.com torvalds/linux at `v7.2`, `v7.3-rc1`
and `v7.3-rc4`: `drivers/cpufreq/amd-pstate.c` (`energy_perf_strings[]` six at v7.2 incl.
`custom`, seven at rc1/rc4 adding `dynamic`; `epp_boost` 0 hits at v7.2 and rc4; `dynamic_epp`
25 / 17 / 17 lines; `early_param` for `amd_dynamic_epp` at v7.2 only; performance-policy MinPerf
`min(nominal, max_limit)` at v7.2 and `bios_min_perf ?: nominal` at rc1/rc4; `floor_freq` 14 /
16 hits), `Documentation/admin-guide/kernel-parameters.txt` (`nowatchdog`, `mitigations=`,
`transparent_hugepage=`, `amd_dynamic_epp=` still listed at rc4), `gfx_v11_0.c`,
`amdgpu_gtt_mgr.c` (0 cgroup/dmem hits), `amdgpu_vram_mgr.c` (`dmem_cgroup_register_region`),
`amdgpu_drv.c` and `ttm/ttm_tt.c` at rc4 · `git ls-remote` git.kernel.org mainline and stable
tags (v7.3-rc4; v7.2.8) · CachyOS/linux-cachyos PKGBUILD and `config` (7.2.8-1:
`X86_AMD_PSTATE_DEFAULT_MODE=3`, `TRANSPARENT_HUGEPAGE_ALWAYS=y`, `ZSWAP_DEFAULT_ON=y`,
`PCIEASPM_DEFAULT=y`, `NTSYNC=m`, soft- and hard-lockup detectors `=y`) · mirror.cachyos.org
listings (linux-cachyos 7.2.8-1 v4 / 7.2.7-1 x86_64, mesa 3:26.2.3-1, gamescope 3.16.30-1,
linux-firmware 1:20260916-1) and the `cachyos-settings 1:1.4.1-1` payload
(`70-cachyos-settings.conf`, `30-zram.rules`, `zram-generator.conf`) · gitlab.freedesktop.org
mesa `VERSION` (26.3.0-devel) and `radv_instance.c` at `mesa-26.2.3` (`nggc`, `nircache`) ·
docs.mesa3d.org relnotes index (26.2.3) and `envvars` · flightlessmango/MangoHud v0.8.4
`src/gl/shim.c`, `bin/mangohud.in`, `README.md` and the Vulkan layer JSON; `releases/latest`
(v0.8.4) and #1794 OPEN · gitlab.com kernel-firmware/linux-firmware tags (20260916) and the
commit feed for `amdgpu/gc_11_5_1_mes_2.bin` (2026-09-11 head) · CachyOS/proton-cachyos
`releases/latest` (cachyos-11.0-20260703-slr) · systemd #33579 OPEN and PR #37079 draft · Arch
`mkinitcpio 42-1` package payload (core) · wiki.archlinux.org Zram.

**Primary, accessed 2026-09-05 and carried forward:** git.kernel.org torvalds/linux `Makefile`
(7.3.0-rc1) and `refs/tags` (v7.3-rc1 newest; stable v7.2.3) · `drivers/cpufreq/amd-pstate.c` at
`master` (`epp_boost` 0 hits, `dynamic_epp` 17 hits, `energy_perf_strings[]` — seven entries
incl. `custom` and `dynamic`, miscounted as six at the time (§5), `early_param` only for
`amd_pstate` and `amd_prefcore`, `amd_pstate_update_min_max_limit` performance-policy floor,
misattributed to v7.2 at the time (§5), `amd_pstate_floor_freq` + `floor_freq_visibility`) and
at `v7.2` (25 `dynamic_epp` hits, `dynamic_epp_show/store`, `early_param("amd_dynamic_epp")`) ·
commits 32692fcf, b7294b62, d9a3b95f, merge tags `amd-pstate-v7.3-2026-07-22` / `-2026-07-30`,
0c411b39 (performance-policy MinPerf) · `drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c` at `master`
(`num_pipe_per_me = 2` unless `rs64_enable`; IP 11.5.1 in the case list) and commits fec62b5e,
2e216b1e · `amdgpu_drv.c` at `master` (`gttsize` int 0600 + deprecation comment, `ppfeaturemask`
hexint 0444, `sg_display` int 0444) · `ttm/ttm_tt.c` (`pages_limit` ulong 0644) ·
module-parameter declarations in `drivers/bluetooth/btusb.c`, `drivers/pci/pcie/aspm.c`,
`drivers/net/wireless/mediatek/mt76/mt7925/pci.c`, `net/ipv6/af_inet6.c`,
`drivers/acpi/processor_idle.c`, `drivers/usb/core/usb.c`, `drivers/nvme/host/core.c`,
`mm/zswap.c` · `Documentation/admin-guide/kernel-parameters.txt` at `master` (`amd_dynamic_epp=`
still present — doc lag; `mitigations=`, `transparent_hugepage=`, `amd_pstate=`, `amd_prefcore=`
present; 0 hits for `clearcpuid`, `fsck.mode`, `ttm.pages_limit`, `amdgpu.`) · commit 759e764
(`drm/amdkfd: use GTT for VRAM on APUs only if GTT is larger`) · gitlab.freedesktop.org mesa
`VERSION` (26.3.0-devel, HTTP 200) · docs.mesa3d.org `relnotes` index (26.2.2 newest) and
`envvars` at `main` (`RADV_PERFTEST` incl. `nggc nosam sam dmashaders nogttspill rtwave64
nircache`, `RADV_FORCE_VRS`, `MESA_VK_WSI_PRESENT_MODE`, `MESA_SHADER_CACHE_MAX_SIZE`,
`MESA_DISK_CACHE_SINGLE_FILE`) · raw.githubusercontent.com CachyOS/linux-cachyos PKGBUILD
(7.2.3-1) · mirror.cachyos.org `cachyos` and `cachyos-v4` listings (linux-cachyos 7.2.2-1 v4,
mesa 3:26.2.2-2, gamescope 3.16.25-1, linux-firmware 1:20260810-2, cachyos-settings 1:1.4.0-1,
dmemcg-booster 0.1.3-1, plasma-foreground-booster 0.0.dmemcg.experimental-3) · github.com
CachyOS/proton-cachyos `releases/latest` (cachyos-11.0-20260703-slr, unchanged) ·
flightlessmango/MangoHud `releases/latest` (v0.8.4) and #1794 OPEN · systemd #33579 OPEN ·
gitlab.com kernel-firmware/linux-firmware commit log for `amdgpu/gc_11_5_1_mes_2.bin`
(2026-08-10 head), tags (20260810 newest) and the raw `.bin` header (version fields 0x0) ·
rocmdocs.amd.com "AMD RDNA3.5 system optimization" (`ttm.pages_limit`,
`/etc/modprobe.d/ttm.conf`, `amd-ttm`, small-VRAM guidance, GTT ~50 % default) ·
pixelcluster.github.io "Fixing AMDGPU's VRAM management" (2026-04-09; read from the site's repo
source: CachyOS `7.0rc7-2` and 6.19.12 carry the patches, `dmemcg-booster` enables the `dmem`
controller on systemd's cgroups, APU benefit "I don't actually know", newer gamescope requests
protection) · discuss.cachyos.org `plasma-foreground-booster` "Can't open dmem" report and the
"GPU Booster" thread · phoronix.com Linux 7.3 DRM merge, second-gfx-pipe and TTM/DMEMCG coverage
(secondary, dated) · gamingonlinux.com and 9to5linux.com Mesa 26.2.0 release coverage
(secondary, dated).

**Primary, accessed 2026-08-29 and carried forward:** wiki.archlinux.org Zram (swappiness 180,
watermark_boost_factor 0, watermark_scale_factor 125, page-cluster 0) · mirror.cachyos.org
`cachyos-settings 1:1.4.0-1` package payload (`usr/lib/sysctl.d/70-cachyos-settings.conf`,
twelve keys) · docs.gtk.org `gtk4/running` (library version 4.23.3; `GSK_RENDERER` value set) ·
`drivers/iommu/amd/init.c` at `v7.2` (`parse_amd_iommu_options()`, nine options, no `on`) ·
`kernel-parameters.txt` at `v7.2`.

**Primary, accessed 2026-08-16 and carried forward:** docs.mesa3d.org `envvars`
(`RADV_PERFTEST`, `RADV_DEBUG`, `MESA_VK_WSI_PRESENT_MODE`, `MESA_SHADER_CACHE_MAX_SIZE`,
`MESA_DISK_CACHE_SINGLE_FILE`) · docs.kernel.org `gpu/amdgpu/thermal`
(`power_dpm_force_performance_level`, `pp_power_profile_mode`).

**Primary, accessed 2026-08-15 and carried forward:** `Kconfig.x86` ·
`arch/x86/kernel/pci-dma.c` · `drivers/iommu/iommu.c` · linux-cachyos config
(`X86_AMD_PSTATE_DEFAULT_MODE=3`, `PCIEASPM_DEFAULT=y`, `PCIEASPM_PERFORMANCE` unset,
`NTSYNC=m`, `DRM_ACCEL_AMDXDNA=m`, `IOMMU_DEFAULT_DMA_LAZY=y`, `ZSWAP_DEFAULT_ON=y`) · MangoHud
master `src/cpu.cpp` · linux-firmware `amdgpu/gc_11_5_1_mes_2.bin` history.

**Primary, accessed 2026-07-27 to 2026-08-05 and unchanged since:** `drivers/pci/pcie/Kconfig` ·
`drivers/net/wireless/mediatek/mt76/mt7925/pci.c` · `drivers/net/ethernet/realtek/r8169_main.c`
· docs.redhat.com RHEL 8/9/10 network performance tuning · fasterdata.es.net 100 G "Other
Tuning" · wiki.gentoo.org Nftables/Examples · wiki.nftables.org quick reference ·
wiki.archlinux.org Nftables.

**Artifact measurements, this session:** both `main` trees cloned and their 52 uploads each
since 7.219.0 walked one script header at a time; the owner's two `main` zips hashed and
compared member for member; both scripts harnessed and sourced under `runuser` with the cuts
located at L3837 / L2798; 22 / 18 oracle keys and every scalar dumped by live fish eval on each
side; five install and three verify validators run unshadowed with stderr visible, and an extra
`ENV_VARS` member refused rc 3 on both; all 18 generators rendered from each script, compared
body-for-body, and rendered three times for determinism (manifest `b30d856bfa0582a2`,
concatenation `9964a414979aaa65`, Sigma 6,229 B every run); the 7.219.0 commits rendered under
the same harness, reproducing all seventeen of that edition's fences and both of its digests,
then diffed against the live renders (5 changed, 12 identical, 1 new); the census and the 81
shared function spans re-measured; the verify-surface call graph re-derived from function spans
with comments stripped (80 functions, +14 / −3, every attribution held).

**Live host measurements**, captured on the deployed GTR9 Pro: T0-1 … T0-8; the 2026-08-14
capture (MES 0x91 / KIQ 0x75, untainted boot, amdxdna loading, VRAM 32 GiB / GTT 47 GiB); the
**7.203.0 deploy of 2026-09-17** — 295 OK (211 static + 84 runtime), 0 FAIL / WARN / GEN_FAIL,
17/17 checksums, 0 parser rejections, `ttm.pages_limit` read back at 20971520, zero `.ry.bak`
and one stray `.ry.orig`; owner decisions and observations: the 32 GiB carveout (2026-09-06),
the boosters removed by hand (2026-09-19), THP madvise withdrawn (2026-09-25), MES 0x92 against
an unrecorded package (2026-09-30), the stray `.ry.orig` gone (2026-10-02 sweep), the host
deployed at **7.255.0** with no `.ry.bak` of any boot file before that deploy and no `--verify`
baseline after it, and LE Audio kept off (both 2026-10-27), the wlan0 daily drop closed as the
scheduled 04:05 router reboot (2026-08-18), and the display (BenQ PD3420Q, fixed 60 Hz, no
adaptive sync). **The host is deployed at 7.255.0 and the pair ships 7.302.0**, so every host
observation here describes a state forty-seven minor versions behind the artifact. These are
observations of one machine, not upstream claims — re-measure rather than cite them for a
different host, and re-baseline the `--verify` OK count after the next deploy (A3).

**Standing reference:** docs.kernel.org (PCIe/ASPM, amd-pstate, sysctl/vm, sysctl/kernel,
networking, block, ext4, UMIP, AMD-Vi, accel/amdxdna, amdgpu
`power_dpm_force_performance_level`, powercap/RAPL) · docs.mesa3d.org · docs.gtk.org ·
wiki.archlinux.org (AMDGPU, IOMMU, fsck, Gaming, Zram, SSD, Ext4, Sysctl, NetworkManager,
Wireless, Uncomplicated_Firewall, Mkinitcpio, systemd-boot, Bluetooth, CPU_frequency_scaling,
MangoHud, Gamescope, pacman) · wiki.cachyos.org · discuss.cachyos.org · man.archlinux.org ·
invent.kde.org powerdevil · fishshell.com/docs · strixhalo.wiki (Power Modes, C-States) ·
amd.com ROCm · the owner's standalone MangoHud profile and the BIOS reference companion
archives.

**Do not cite** wireless.docs.kernel.org for `pcie_aspm` semantics (pre-6.9 text);
kernelconfig.io for Kconfig introduction versions; any source attributing the 600/4000 netdev
pairing to ESnet; any pre-4.18 GTK page for the `GSK_RENDERER` value set; kernel-parameters.txt
at 7.3 for `amd_dynamic_epp=`; MangoHud's README or man page for `MANGOHUD_DLSYM`;
`70-cachyos-settings.conf` alone for the live swappiness; the 2026-05-07, 2026-08-10 or
2026-09-11 GC 11.5.1
commit as the MES head; git.kernel.org `/plain/` pages fetched from a bot-checked client (they
are the Anubis page, not the file); the AMD RDNA 3.5 page's GTT-backed-VRAM clause as evidence
about a game's allocation path; a folded CHANGELOG range over the upload commit for a version
attribution (§10); a version-attributed change dated by its first upload when a never-uploaded
version lies before it.
