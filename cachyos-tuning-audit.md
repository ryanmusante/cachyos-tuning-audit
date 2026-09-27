# CachyOS Tuning Audit — Beelink GTR9 Pro (gfx1151)

Pinned to the **`ry-install.fish` + `ry-verify.fish` pair at 7.219.0**. Actionable items only,
ordered by implementation safety. **§3 is the standing hunt for gaming and performance
headroom** — the queue being empty of defects is not evidence the box is at its ceiling. This
edition is a **value-moving re-pin across twenty-two minor versions**: 7.197.0 → 7.219.0 rewrote
thirteen of seventeen generated bodies, moved three oracle counts and the CPU governor, gave
ry-verify an HTML report layer, and closed two of this brief's own findings. Upstream moved too
— mainline reached 7.3-rc4 and linux-firmware shipped another GC 11.5.1 update.

---

## 0. Provenance

Every value below was re-derived by live evaluation of the two GitHub `main` archives, fetched
2026-09-27. All seventeen generator bodies were re-rendered from **both** scripts and diffed
against the 7.197.0 fences: **thirteen changed, four came back byte-identical.** The two scripts
still render all seventeen byte-identically to each other — the cross-script equality invariant
held across twenty-two minor versions and a 48 KB growth of ry-verify.

```
║ ARTIFACT             ║ SHA256   ║ SIZE                ║
║──────────────────────║──────────║─────────────────────║
║ ry-install-main.zip  ║ 8945a7c8 ║ 68,517 B (Deflated) ║
║ ry-install.fish      ║ 7a90a4c9 ║ 3,479 L / 218,245 B ║
║ ry-install README.md ║ f3e8d862 ║ 296 L / 18,382 B    ║
║ ry-install CHANGELOG ║ 0ebf4f2a ║ 169 L / 6,068 B     ║
║ ry-verify-main.zip   ║ e75fdb50 ║ 64,589 B (Deflated) ║
║ ry-verify.fish       ║ d208f2f8 ║ 3,099 L / 208,318 B ║
║ ry-verify README.md  ║ b5e4374c ║ 135 L / 9,090 B     ║
║ ry-verify CHANGELOG  ║ 649b7a45 ║ 155 L / 5,616 B     ║
║ LICENSE (both repos) ║ 2e1e7c8a ║ 21 L / 1,069 B      ║
```

Audited from the two GitHub `main` archives — git-archive form, topdirs `ry-install-main` and
`ry-verify-main`, 5 entries each, no mode bits. All six version-bearing members self-report
`7.219.0` (LICENSE carries none). **No release zip was supplied this rebase, so no release
anchors are recorded**; do not reconstruct them. Repacking from `main` must re-apply 0755 to
each script: git tracks both 0644, and both READMEs still run `chmod +x` in Quick Start before
the first invocation. The upload itself was this brief's own `main` archive at the 7.197.0
edition — the pair was fetched fresh, not taken from it.

**Disambiguate by zip, README or CHANGELOG hash — never by `--version`, and never by script hash
alone.** Both repos carry the same version string at all times by the lockstep rule, so
`--version` cannot even tell the two scripts' releases apart, let alone two revisions of one.

Upstream reference points. **Every row was re-fetched on 2026-09-27** except the GTK row, which
is carried from 2026-08-29. Seven moved (mainline, stable, linux-cachyos, the Mesa release line,
linux-firmware with the GC 11.5.1 head, cachyos-settings, gamescope), two rows are new (systemd
PR #37079 and the Arch mkinitcpio package), the rest held.

```
║ COMPONENT          ║ AT AUDIT                ║ VERIFIED ║ SOURCE                      ║
║────────────────────║─────────────────────────║──────────║─────────────────────────────║
║ Linux mainline     ║ 7.3.0-rc4               ║ 26-09-27 ║ torvalds/linux Makefile +   ║
║                    ║                         ║          ║ tags                        ║
║ Linux stable       ║ 7.2.8                   ║ 26-09-27 ║ stable/linux tags           ║
║                    ║                         ║          ║ (ls-remote)                 ║
║ linux-cachyos      ║ 7.2.8-1 (PKGBUILD and   ║ 26-09-27 ║ PKGBUILD _major/_minor;     ║
║                    ║ v4 mirror); 7.2.7-1     ║          ║ mirror listings             ║
║                    ║ (x86_64)                ║          ║                             ║
║ Mesa main          ║ 26.3.0-devel            ║ 26-09-27 ║ mesa VERSION (gitlab raw)   ║
║ Mesa release line  ║ 26.2.3 (CachyOS         ║ 26-09-27 ║ docs.mesa3d.org relnotes;   ║
║                    ║ 3:26.2.3-1)             ║          ║ mirror listing              ║
║ proton-cachyos     ║ 11.0-20260703           ║ 26-09-27 ║ releases/latest redirect    ║
║ cachyos-settings   ║ 1:1.4.1-1               ║ 26-09-27 ║ mirror package payload      ║
║ linux-firmware     ║ 20260916 tag (CachyOS   ║ 26-09-27 ║ gitlab tags API; mirror     ║
║                    ║ 1:20260916-1)           ║          ║ listing                     ║
║ GC 11.5.1 (MES)    ║ updated 2026-09-11      ║ 26-09-27 ║ gitlab commit feed,         ║
║                    ║                         ║          ║ gc_11_5_1_mes_2.bin         ║
║ gamescope          ║ 3.16.30-1               ║ 26-09-27 ║ mirror listing              ║
║ MangoHud           ║ 0.8.4 (latest release)  ║ 26-09-27 ║ releases/latest; v0.8.4     ║
║                    ║                         ║          ║ source                      ║
║ MangoHud #1794     ║ OPEN                    ║ 26-09-27 ║ issue page                  ║
║ systemd #33579     ║ OPEN                    ║ 26-09-27 ║ issue page                  ║
║ systemd PR #37079  ║ DRAFT (native dmem)     ║ 26-09-27 ║ PR page                     ║
║ mkinitcpio (Arch)  ║ 42-1 (core)             ║ 26-09-27 ║ package payload             ║
║ GTK (renderer set) ║ 4.23.3 docs             ║ 26-08-29 ║ docs.gtk.org/gtk4/running   ║
```

**Four upstream movements fall out of that table and are binding.** (1) Mainline is at
**7.3.0-rc4** and every 7.3 fact this brief cites held from rc1 to rc4 — but two of the previous
edition's readings of that code were wrong and are corrected in §5: the EPP string set is seven,
not six (`custom` was always in it), and the `bios_min_perf ?: nominal_perf` performance-policy
floor is 7.3 code, not v7.2. The host stays on the 7.2 line (linux-cachyos 7.2.8-1), so every
7.3 consequence is still dated, never current (§11 rule 12). (2) linux-firmware updated GC
11.5.1 MES again on **2026-09-11**, first shipped in tag **20260916** (CachyOS 1:20260916-1) —
the 2026-08-10 commit is no longer the head and A4 re-targets. (3) **cachyos-settings
1:1.4.1-1** keeps the same twelve sysctl keys and ships `30-zram.rules`, which sets
`vm.swappiness=150` and turns zswap off when zram0 initializes — the payload read behind two
corrections (§5). (4) Mesa's release line is **26.2.3**, and both RADV flags the profile now
ships (`nggc`, `nircache`) are parsed by that release's `radv_instance.c`.

---

## 1. Delta vs the 7.197.0 edition

### 1a. What moved

**The CPU governor moved three times since the last edition and reads `powersave` at this pin**
— 7.204.0 powersave, 7.211.0 performance again (owner order, after a reported loss of
performance since 7.204.0), 7.217.0 powersave again (owner order). EPP `performance`, DPM `high`
and driver `amd-pstate-epp` did not move. The 7.197.0 edition's "no performance value has
changed since 7.130.0" is withdrawn (§5).

```
║ AREA           ║ 7.197.0     ║ 7.219.0     ║ NOTE                                           ║
║────────────────║─────────────║─────────────║────────────────────────────────────────────────║
║ artifact       ║ 2 scripts 2 ║ 2 scripts 2 ║ ry-install.fish + ry-verify.fish, one version  ║
║                ║ repos       ║ repos       ║ string, lockstep; unchanged                    ║
║ script bytes   ║ 373,005 B   ║ 426,563 B   ║ 218,245 + 208,318; +5,350 install / +48,208    ║
║                ║ 6,019 L     ║ 6,578 L     ║ verify; 3,479 + 3,099 lines                    ║
║ functions      ║ 208 / 172   ║ 209 / 232   ║ 80 shared names, 62 byte-identical + 18        ║
║                ║             ║             ║ variants; 57 _rpt_* (--report) and             ║
║                ║             ║             ║ _vrkm_param_assert account for 58 of the +60   ║
║                ║             ║             ║ verify-side                                    ║
║ validators     ║ 5 / 3       ║ 5 / 3       ║ all rc 0 unshadowed, stderr visible, both      ║
║                ║             ║             ║ scripts                                        ║
║ oracle keys    ║ 21 union    ║ 21 union    ║ tripwires still 20 install / 18 verify;        ║
║                ║             ║             ║ KERNEL_PARAMS 14 -> 15, ENV_VARS 9 -> 11,      ║
║                ║             ║             ║ verify _RY_ARGPARSE_SPEC 5 -> 6                ║
║ generators     ║ 17          ║ 17          ║ Sigma 5,303 -> 5,599 B; 13 bodies changed, 4   ║
║                ║             ║             ║ byte-identical; identical across the pair      ║
║ verify surface ║ 68 fns      ║ 69 fns      ║ 12 orchestrators + 57 subs; _vrkm 5 -> 6. The  ║
║                ║             ║             ║ report layer sits outside it                   ║
║ harness cut    ║ L3304 /     ║ L3350 /     ║ ALWAYS locate the banner; both moved           ║
║                ║ L2506       ║ L3010       ║                                                ║
║ READMEs        ║ 299 / 122 L ║ 296 / 135 L ║ ry-verify gains a Report section; ry-install   ║
║                ║             ║             ║ tables restate the new values                  ║
║ CHANGELOGs     ║ 158 / 117 L ║ 169 / 155 L ║ newest singles 7.217.0-7.219.0 over a folded   ║
║                ║             ║             ║ 7.190.0 - 7.216.0 range whose bullets name     ║
║                ║             ║             ║ versions                                       ║
║ deps           ║ 37 + 9      ║ 37 + 9      ║ install-only, unchanged; ry-verify runs no     ║
║                ║             ║             ║ dependency phase                               ║
║ perf scalars   ║ governor    ║ governor    ║ EPP performance, DPM high, driver              ║
║                ║ performance ║ powersave   ║ amd-pstate-epp unchanged                       ║
```

**Thirteen generated bodies changed and four are byte-identical** (`iw-regdomain`, BlueZ
`main.conf`, the modprobe drop-in and the MangoHud HUD). Most of the byte movement is
presentation: 7.203.0 gave every managed file except `/etc/kernel/cmdline` the same `#
ry-install: … (managed file, do not edit by hand)` header, 7.205.0 and 7.211.0 reworded two of
them again. The value moves, release by release:

```
║ RELEASE  ║ CHANGE                                       ║ COUNT / BODY EFFECT            ║
║──────────║──────────────────────────────────────────────║────────────────────────────────║
║ 7.198.0  ║ dmemcg-booster + plasma-foreground-booster   ║ PKGS_ADD 17 -> 19 (G-25)       ║
║          ║ added                                        ║                                ║
║ 7.199.0  ║ ttm.pages_limit=20971520 added               ║ KERNEL_PARAMS 14 -> 15 (G-2)   ║
║ 7.200.0  ║ boosters dropped; NM [connectivity]          ║ PKGS_ADD 19 -> 17; NM body +3  ║
║          ║ enabled=false                                ║ lines                          ║
║ 7.203.0  ║ one managed-file header per file; the        ║ header lines only              ║
║          ║ nftables header drops its "Add inbound ports ║                                ║
║          ║ below." invite                               ║                                ║
║ 7.204.0  ║ nowatchdog added; governor performance ->    ║ KERNEL_PARAMS 15 -> 16;        ║
║          ║ powersave                                    ║ cpupower value                 ║
║ 7.211.0  ║ governor powersave -> performance; udev      ║ udev -28 B (comments)          ║
║          ║ comments print the set EPP and DPM levels    ║                                ║
║ 7.212.1  ║ MANGOHUD_DLSYM=1 and RADV_PERFTEST=nggc      ║ ENV_VARS 9 -> 11 (G-6, G-10)   ║
║          ║ added                                        ║                                ║
║ 7.217.0  ║ ttm.pages_limit dropped; governor            ║ KERNEL_PARAMS 16 -> 15;        ║
║          ║ performance -> powersave; RADV_PERFTEST=nggc ║ cpupower -2 B                  ║
║          ║ -> nggc,nircache                             ║                                ║
```

**One CHANGELOG gap — INFO, docs only:** ry-install's CHANGELOG never records the 7.204.0 move
to `powersave`. Its only governor lines are 7.211.0 (`powersave -> performance`) and 7.217.0
(`performance -> powersave`); ry-verify's carries the missing step as "7.204.0 expect governor
powersave with EPP performance". The script values agree across the pair — only the install-side
history is one line short.

Everything else that moved is code, gates and docs:

```
║ CHANGE                                    ║ SCRIPT  ║ RELEASE  ║ CONSEQUENCE FOR THIS BRIEF     ║
║───────────────────────────────────────────║─────────║──────────║────────────────────────────────║
║ every sysfs-readable managed module token ║ verify  ║ 7.198.0  ║ T2-7 and T1-5 CLOSED by the    ║
║ read back (_vrkm_param_assert); all 19    ║         ║          ║ artifact (§1b)                 ║
║ HUD directives asserted                   ║         ║          ║                                ║
║ NM connectivity-disabled assertion        ║ verify  ║ 7.200.0  ║ _vss_nm asserts five values    ║
║ CHECK_*_DRIFT keys carry their cause      ║ verify  ║ 7.200.1  ║ read the JSONL, not only the   ║
║                                           ║         ║          ║ rc                             ║
║ symlinked destination: install replaces   ║ both    ║ 7.201.0, ║ §9 checksum row                ║
║ it with a regular file; verify FAILs it   ║         ║ 7.202.0  ║                                ║
║ first; --check records                    ║         ║          ║                                ║
║ CHECK_SYMLINK_DRIFT                       ║         ║          ║                                ║
║ withheld ufw mask is a WARN; the SECURITY ║ install ║ 7.203.0, ║ T4-4                           ║
║ note is INFO once masked                  ║         ║ 7.206.0  ║                                ║
║ mask/enable skip units is-enabled reports ║ install ║ 7.207.0  ║ grep the new suffixes          ║
║ not-found; log suffixes _FAIL / _SKIP /   ║         ║          ║                                ║
║ _LAPSE                                    ║         ║          ║                                ║
║ glued short flags take only h and v;      ║ both    ║ 7.211.0  ║ §8g argument parsing; §7       ║
║ active-but-not-enabled units warn; an     ║         ║          ║                                ║
║ unset ENV_VARS member names systemctl     ║         ║          ║                                ║
║ --user daemon-reload                      ║         ║          ║                                ║
║ --report: a self-contained HTML report    ║ verify  ║ 7.214.0, ║ 57 _rpt_* functions, none an   ║
║ (0600) beside the JSONL; a failed write   ║         ║ 7.215.0  ║ assertion (§9)                 ║
║ turns exit 0 into 1                       ║         ║          ║                                ║
║ a repeated or unmanaged --install-file    ║ install ║ 7.218.0  ║ §8g argument parsing           ║
║ exits 2 (spec install-file=+)             ║         ║          ║                                ║
║ a sysctl or environment.d generator       ║ verify  ║ 7.218.0  ║ GEN_FAIL is diagnosable        ║
║ failure names its malformed entries       ║         ║          ║                                ║
║ enable-units verdict judged by            ║ install ║ 7.218.0, ║ a oneshot nftables no longer   ║
║ is-enabled; MODULES checked per installed ║         ║ 7.219.0  ║ reads newly enabled each run   ║
║ kernel                                    ║         ║          ║                                ║
║ static nftables checks match their own    ║ verify  ║ 7.219.0  ║ T2-8: the live ping assert was ║
║ rules; an unreadable expected unit WARNs  ║         ║          ║ left out                       ║
```

**The count tripwires moved with their arrays and stayed in sync.** `_ir_validate_counts` still
carries 20 literals in ry-install and 18 in ry-verify; `KERNEL_PARAMS:15`, `ENV_VARS:11` and
ry-verify's `_RY_ARGPARSE_SPEC:6` each match the live array, and all validators return rc 0
unshadowed with stderr visible on the extracted archives — five in ry-install, three in
ry-verify.

**Cross-script generator equality held across twenty-two minor versions.** All seventeen bodies
render byte-identically from both scripts, Sigma 5,599 B on each side, 3/3 deterministic. A
lockstep break would show here first and nowhere else.

**Two of the queue's own findings were closed by the artifact** (T1-5 and T2-7, both at 7.198.0)
— the audit working as intended. One new INFO, T2-8, sits in the gap the 7.219.0 nftables fix
left, and T3-7 records the returned `nowatchdog` token.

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
║ PROTON_ENABLE_WAYLAND=1        ║ after      ║ T1-2 closed BY THE ARTIFACT. Per-game use      ║
║                                ║ 7.155.0    ║ survives (§3c); global scope does not          ║
║ both net.core.netdev_budget    ║ 7.157.0    ║ T2-1 closed on measurement. An absent key      ║
║ keys                           ║            ║ leaves the kernel default — not a regression   ║
║ COMPRESSION_OPTIONS -1 -> -3   ║ 7.158.0    ║ T4-2 shipped at zero byte delta                ║
║ missing icmpv6 accept (a gap)  ║ 7.159.0    ║ RFC 4890 host-minimum accept SHIPPED. T4-7     ║
║                                ║            ║ closed. Do NOT call the ruleset IPv6-unsafe    ║
║ clearcpuid=umip                ║ 7.160.0    ║ T3-2 closed, boot untainted. Re-add trigger is ║
║                                ║            ║ a NAMED title regressing                       ║
║ --check stale-drop-in sweep    ║ <= 7.162.1 ║ T4-6 closed — the privilege-free sweep now     ║
║ below the sudo bail            ║            ║ runs first                                     ║
║ the /boot/* post-hook glob     ║ <= 7.185.0 ║ T4-8 CLOSED. Entry 1 keys on the exact path    ║
║                                ║            ║ /boot/loader/loader.conf; unmatched paths WARN ║
║ the .ry.orig first-adoption    ║ 7.176.0    ║ T1-4 VOID. Install carries ZERO .ry.orig       ║
║ preserve                       ║            ║ references; only a legacy verify scan remains  ║
║ vm.swappiness=150 (the         ║ <= 7.189.0 ║ bound tightened from <= 7.191.0 by the         ║
║ profile's own key)             ║            ║ CHANGELOG refold. The vendor governs — 150     ║
║                                ║            ║ live via 30-zram.rules (§5); do NOT report a   ║
║                                ║            ║ missing key (G-3)                              ║
║ amd_iommu=on                   ║ 7.164.0    ║ T3-5 SHIPPED. iommu=pt is the load-bearing     ║
║                                ║            ║ half                                           ║
║ autoconnect-retries-default    ║ 7.164.0    ║ T2-6 SHIPPED. _vss_nm asserts it FIRST, in     ║
║ unasserted                     ║            ║ emission order                                 ║
║ FSR4_WATERMARK, then           ║ 7.185.0,   ║ T1-3 stays closed and NO FSR4 variable ships.  ║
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
║ T1-5 — HUD asserted by 7 of 19 ║ 7.198.0    ║ CLOSED BY THE ARTIFACT. All 19 directives      ║
║ literals                       ║            ║ asserted, in emission order                    ║
║ T2-7 — module-param readback 3 ║ 7.198.0    ║ CLOSED BY THE ARTIFACT. Seven tokens read back ║
║ of 7                           ║            ║ via _vrkm_param_assert; nowatchdog via         ║
║                                ║            ║ kernel.watchdog since 7.204.0                  ║
║ dmemcg-booster +               ║ 7.198.0 -> ║ REVERTED. Reopen only on a GTT dmem region     ║
║ plasma-foreground-booster      ║ 7.200.0    ║ (G-25)                                         ║
║ ttm.pages_limit=20971520       ║ 7.199.0 -> ║ DROPPED by owner order; GTT at the kernel      ║
║                                ║ 7.217.0    ║ default (G-2)                                  ║
║ nowatchdog "removed and        ║ 7.204.0    ║ RE-ADDED. Do NOT report it missing or list it  ║
║ absent"                        ║            ║ as removed (T3-7)                              ║
║ governor performance           ║ 7.204.0,   ║ powersave at this pin. A brief quoting         ║
║                                ║ 7.211.0,   ║ performance as shipped is stale                ║
║                                ║ 7.217.0    ║                                                ║
║ the "clock-floor" comment text ║ 7.211.0    ║ GONE from both scripts; the old do-not-edit    ║
║                                ║            ║ instruction is void                            ║
║ G-6 / G-10 as open candidates  ║ 7.212.1,   ║ ADOPTED — nggc then nircache;                  ║
║                                ║ 7.217.0    ║ MANGOHUD_DLSYM=1. Not candidates               ║
║ transparent_hugepage=madvise   ║ 2026-09-25 ║ tried and withdrawn by owner order; never in a ║
║                                ║            ║ published release. G-11 DECIDED                ║
```

**Five releases are not recoverable from the shipped artifact and must never be guessed:** the
removal of `PROTON_ENABLE_WAYLAND` (`> 7.155.0`, `<= 7.157.0`), the commenting of the MangoHud
CPU keys (`> 7.158.0`, `<= 7.160.0`), the `--check` sweep hoist (`> 7.158.0`, `<= 7.162.1`), the
replacement of the `/boot/*` post-hook glob and the drop of `vm.swappiness=150` — all five sit
in the unversioned bullets of the folded `7.139.0 - 7.189.0` range. **No bound joined them this
rebase:** both CHANGELOGs now fold `7.190.0 - 7.216.0` into one range, but every bullet in it
names its version — and one bound tightened: the older fold now ends at 7.189.0, not 7.191.0, so
the swappiness drop is `<= 7.189.0`.

**Twelve of the queue's own items are closed by the artifact** — T1-2, T1-3, T1-5, T2-1, T2-6,
T2-7, T3-2, T3-5, T4-2, T4-6, T4-7, T4-8 — **two were reversed by it** (T1-1, T3-3) **and one
was voided outright** (T1-4). Re-render the archives before carrying any open item forward.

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

**T0-7 is historical twice over.** The two `.ry.orig` files it found were a live mechanism at
7.163.0 and have been dead weight since 7.176.0 removed the preserve. The host deployed at
7.203.0 (2026-09-17) carries **zero** `.ry.bak` copies and one stray
`/etc/sysctl.d/95-ry-overrides.conf.ry.orig`, whose INFO a single `rm` clears; `_vsc_backups`
reports zero copies as INFO and FAILs only an empty copy. Neither result is evidence of a
working or a broken backup.

**T0-6 needs re-reading at the 7.3 boundary, and the governor change sharpened it.** The gate
read `/sys/devices/system/cpu/amd_pstate/dynamic_epp` and got `disabled`. Linux 7.3 **removes
that file and the `amd_dynamic_epp=` early parameter** (commit 32692fcf; no `early_param` for it
at 7.3-rc4) and re-expresses the feature as the per-CPU EPP value `dynamic` (b7294b62). At
7.3-rc4 the store rejects `dynamic` with -EBUSY **only under the performance policy** — so under
the `powersave` governor this pin ships, `dynamic` is *selectable* on a 7.3 kernel. The profile
never selects it: udev writes `performance` on every `add|change`, and `_RY_EPP_LEVELS` excludes
it (T5). ry-verify asserts `dynamic_epp` reads `disabled` where the file exists and is silent
where it is absent (`_chk_sysfs_eq` skips a missing path), so a 7.3 kernel produces no FAIL
here. §7 carries both forms. Two dated details: on 7.3 the store's `dynamic` path still has to
succeed in `amd_pstate_set_dynamic_epp`, and the `_RY_EPP_LEVELS` line's comment ("blocked if
dynamic_epp on") describes the v7.2 switch — accurate on the running kernel, dated on 7.3.

Advisory reads: **A1** (lspci ASPM audit) satisfied by T0-2. **A2** — the installed
proton-cachyos build — stays open, and §3 G-14 is why it matters. **A3 answered, then
reopened:** the 7.203.0 deploy (rebooted 2026-09-17) measured **295 OK (211 static + 84
runtime), 0 FAIL / WARN / GEN_FAIL**, 17/17 checksums and 0 parser rejections — but the pair now
ships 7.219.0, sixteen minor versions later, and the host still runs the `performance` governor
and the 80 GiB `ttm.pages_limit` that 7.217.0 removed; re-baseline after the next deploy (§8g).
**A4 re-targets:** the MES capture (0x91 / KIQ 0x75, 2026-08-14) predates two GC 11.5.1 updates;
re-read `mes_fw_version` after the next `-Syu` and record it against linux-firmware
**1:20260916-1**, the first package carrying the 2026-09-11 head (§4).

### T1 — User/session scope. No root, no reboot, reversible by editing one file.

**T1-2, T1-3 and T1-5 are closed by the artifact** and are defined once in the §1b roster along
with T2-1, T2-6, T2-7, T3-2, T3-5, T4-2, T4-6, T4-7 and T4-8. They are not restated as items
here.

- **T1-1 · REVERSED, and the reversal is the finding.** The MangoHud body shipped `cpu_stats`
  commented from `<= 7.160.0` and ships it **active** since 7.195.0; `cpu_temp` stays commented,
  and both explanatory notes survive. The HUD is now **19 active directives, not 18**, and the
  `grep -c '^cpu_stats'` regression form in §7 flips from an expected 0 to an expected 1. This
  is a maintainer decision, correctly recorded in the CHANGELOG; the audit's job is to carry the
  new number, not to re-argue the old one. **The interaction to respect:** MangoHud #1794
  (`cpu_power` reads 0 when `cpu_temp` is active) is still OPEN, and the shipped combination —
  `cpu_stats` on, `cpu_temp` off, `cpu_power` on — is exactly the combination the issue does
  *not* affect. Do not "complete" the pair by enabling `cpu_temp`.
- **T1-4 · VOID — the first-adoption preserve no longer exists.** 7.176.0 removed `.ry.orig`
  entirely. The two user files are overwritten wholesale on every deploy with no user-scope
  backup of any kind, and that is now the documented design. **Any brief still describing a
  one-time `.ry.orig` for `10-environment.conf` and `MangoHud.conf` is describing 7.175.x.**
  The operative advice changes with it: a hand-edit to either user file is lost on the next
  deploy with nothing to recover from, so per-user overrides belong in a *different* file that
  the profile does not manage.
- **Lockstep remainder, still open:** the installer's HUD body is byte-identical since 7.195.0
  (495 B) and is now asserted directive-by-directive from a literal list in
  `_verify_static_user` that must move with the generator. The standalone `mangohud-gtr9-pro`
  companion reconciles toward the installer; **re-diff before assuming either direction**, and
  note that §3 G-9 would touch the generator in both scripts *and* that literal list.

### T2 — Managed config values. Root, no reboot, self-heals on the next deploy.

Everything here is Tier-1 under §8f: the generator rewrites the file wholesale, so a bad value
cannot orphan. **All of it is a two-script edit.**

- **T2-2 · nftables rule order — KEEP, settled.** The profile places `ct state invalid drop`
  before `iif "lo" accept`. Gentoo's reference workstation ruleset uses that order;
  nftables.org and the ArchWiki put loopback first. **There is no upstream rule either way**,
  and no documented case of legitimate loopback traffic classified `invalid` on a host doing
  neither NAT nor policy routing. If a FIX is argued it is a pure order swap, `nft -c` gated,
  re-validated by `_post_nft`. IMPACT Low · RISK Low.
- **T2-3 · `energy_uj` permission drop-in — DECLINED, do not re-offer.** T0-4 returned mode
  400. The fix would be an **18th managed file**, moving oracle counts on both scripts, and it
  re-opens the **PLATYPUS** RAPL side channel. It is also pointless: MangoHud reads `cpu_power`
  from the APU `gpu_metrics` metric on this box, never from RAPL (§4). **A recommendation to
  add the drop-in must address PLATYPUS explicitly.**
- **T2-4 · `amd_pstate=active` restates the CachyOS compiled default**
  (`X86_AMD_PSTATE_DEFAULT_MODE=3` = Active/EPP; linux-cachyos config re-read 2026-09-27), so
  the token changes nothing on this kernel. **KEEP** — the profile does not own the kernel
  package and a rebuild could flip the default. Belt-and-braces, not load-bearing; contrast
  `pcie_aspm.policy=performance` and `iommu=pt`, where the config option is unset and the token
  is what switches the behavior.
- **T2-5 · the vendor owns two sysctl paths, and the second one wins for swappiness.**
  `95-ry-overrides.conf` loads after CachyOS's `70-cachyos-settings.conf` (twelve keys, the same
  set in `cachyos-settings 1:1.4.1-1` as in 1:1.4.0-1). The vendor file sets
  `vm.swappiness=100`, `vm.page-cluster=0` and `kernel.nmi_watchdog=0`; the profile re-asserts
  `nmi_watchdog=0` at priority 95 and adds both watermark keys, which the vendor does not set.
  **The same package ships `/usr/lib/udev/rules.d/30-zram.rules`, which sets
  `SYSCTL{vm.swappiness}="150"` and writes `N` to `/sys/module/zswap/parameters/enabled` when
  zram0 initializes** (zram-generator: `zram-size = ram`, zstd, priority 100). The live
  swappiness on this host is therefore **150**, not 100. Consequences: G-3's residue is 150
  against the wiki's 180, and T4-1's fallback-entry zswap window closes at zram init. No action;
  recorded so the next pass neither adds a key the vendor owns nor reports 150 as drift.
- **T2-8 · NEW · INFO · the live ping assert cannot fail while the ICMPv6 base accept is
  loaded.** 7.219.0 made the *static* nftables checks match their own rules: `_vss_nft` now
  greps `hook input priority filter; policy drop` and `icmp type { echo-request`, so neither the
  forward chain nor the ICMPv6 line can satisfy them. The *live* sibling was left out:
  `_vrsv_nft_assert_ping` lists `inet filter input` and matches `*echo-request*` against the
  whole chain, and the shipped ICMPv6 rule itself begins `icmpv6 type { echo-request, …` — so
  the WARN cannot fire while that rule is loaded, whatever happened to the IPv4 rule. **Severity
  INFO, not FAIL:** the path is WARN-only, `_vss_nft` hard-fails the file, the file is
  SHA256-compared, and nftables loads that file at boot — a live divergence needs a hand `nft`
  edit after load. Remedy if taken: match `*icmp type {*echo-request*` (no `icmp type` substring
  exists in `icmpv6 type`). Verify-only, so a **one-script edit**. IMPACT Low · RISK Low.

### T3 — Kernel command line. Root + reboot. Reversible, but costs a boot cycle.

The cmdline is charset-gated (`^[A-Za-z0-9._,=-]+$`) and count-asserted at **15** in both
scripts. It is emitted **twice** (`/etc/kernel/cmdline` and `LINUX_OPTIONS` in
`/etc/sdboot-manage.conf`) and verified **four times** — both static blocks, runtime
`/proc/cmdline`, and `_vrk_param_rejects` reading the boot ring buffer — **plus a fifth, sysfs
readback**: since 7.198.0 `_vrkm_module_params` reads back all seven sysfs-readable module
tokens, and since 7.204.0 `nowatchdog` through `/proc/sys/kernel/watchdog`. A one-token change
is never +/-1 anywhere. `_vsb_entry_options` asserts every non-fallback BLS entry carries every
token; `_vsb_sdboot_dropins` WARNs when a packaged drop-in could override `LINUX_OPTIONS`.

- **T3-1 · `processor.max_cstate=1` — measured (T0-1), then retired to KEEP by maintainer
  decision.** It blocks deep CPU idle and compounds with DPM pinned `high`; the owner accepted
  that cost against idle-exit latency. **Do not re-propose removal on power grounds without a
  measurement that beats T0-1.** The 85 W PPT caps peak regardless, so the metric is idle, not
  the load ceiling. **The floor framing moved with the governor:** at this pin the governor is
  `powersave`, so the CPPC floor is `scaling_min_freq` (`policy->min`) and EPP 0 steers boost;
  under `performance` the floor would be nominal (commit 0c411b39; `bios_min_perf ?:
  nominal_perf` at 7.3-rc4). Either way the profile does not "pin the CPU at max clock" — it
  removes deep idle exits and hands the boost decision to firmware. Describe it that way.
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
  (§9). Mechanism and citations in §4; mt76's MT7927 force-disable quirk does not cover MT7925.
- **T3-6 · the cmdline is fifteen tokens and the fallback still strips all of them.** The
  arithmetic every downstream claim depends on: emitted cmdline = **15 tokens + `rw` +
  `root=UUID=`**, seventeen fields, and ry-install's README says "plus the 15 kernel tokens"
  correctly. `KERNEL_PARAMS` went 14 → 15 (7.199.0, `ttm.pages_limit`) → 16 (7.204.0,
  `nowatchdog`) → 15 (7.217.0) — a round trip the count alone cannot see. No action — this is
  the anchor row, not a finding.
- **T3-7 · NEW · `nowatchdog` returned at 7.204.0 — KEEP, recorded.** kernel-parameters.txt
  (v7.2 and 7.3-rc4): "Disable both lockup detectors, i.e. soft-lockup and NMI watchdog
  (hard-lockup)". linux-cachyos builds `SOFTLOCKUP_DETECTOR=y` and `HARDLOCKUP_DETECTOR=y`, so
  the token has something to turn off; with `kernel.nmi_watchdog=0` already set twice (profile
  and vendor), its net new effect is the **soft-lockup detector**. ry-install's README calls it
  the CachyOS `sdboot-manage.conf` default, and ry-verify reads it back as
  `/proc/sys/kernel/watchdog` = 0. Cost side, costed in §6: a hung CPU no longer produces a
  lockup splat. It was on this brief's removed-and-absent list until this edition (§1b).

### T4 — Boot chain, firewall handoff, detector severity. Reboot + recovery exposure.

- **T4-1 · Fallback-entry exposure — open.** `LINUX_FALLBACK_OPTIONS="quiet"` strips all 15
  params. The fallback differs on: IOMMU **translated DMA-lazy** rather than passthrough (more
  isolation, more overhead — the *inverse* of the tuned entry); IPv6 enabled, behind a ruleset
  that handles it; ASPM at firmware default with the endpoint option absent — **the only boot
  path here where ASPM is not disabled**; no C-state cap; lockup detectors back on; **default
  fsck keys**, so the fallback checks *less* aggressively than the tuned entry; and `zswap` back
  on — **but only until zram0 initializes**, when the vendor's `30-zram.rules` writes `N` to it
  on every entry (T2-5), so the stacked-compression concern shrinks to the early-boot window.
  Confirm the window is accepted or flag it. **Verify will never surface it** —
  `_vsb_entry_options` skips `*-fallback.conf` by design (§9).
- **T4-3 · `timeout 0` + `DEFAULT_ENTRY manual` + `REMOVE_EXISTING=yes`** wipes foreign BLS
  entries (EFI-resident loaders untouched). Recovery is live-USB -> chroot. With `timeout 0`
  and no saved EFI variable, a fresh ESP falls back to sd-boot's own sort order until the menu
  is used once. UKI is out of scope. **Adjacency:** a packaged drop-in under
  `/usr/lib/sdboot-manage.conf.d` or `/etc/sdboot-manage.conf.d` would silently outrank the
  managed `LINUX_OPTIONS`, and `_vsb_sdboot_dropins`' WARN is the only signal.
- **T4-4 · ufw masked, not removed — the nftables-first gate.** `_configure_services_mask` runs
  the gate only when `ufw.service` is in `$MASK`: `_csm_enable_nftables_first` — returning 1
  immediately when `nftables.service` is not an `EXPECTED_SERVICES` member ("not a managed unit:
  ruleset cannot be confirmed live", since 7.197.0) — otherwise skips if `_nft_input_drop_live`
  already sees a default-deny input chain, else enables `nftables.service --now` and re-checks;
  then `_csm_prepare_ufw_masking $_nft_live`, which returns 0 when the `ufw` binary is absent
  (nothing to flush, the mask proceeds), returns 1 with `UFW_MASK_DEFERRED` when the ruleset is
  unconfirmed — **a WARN since 7.203.0** — and otherwise runs `ufw --force disable` on an active
  ufw before the mask (`UFW_RULE_FLUSH_OK|FAIL|SKIP`, then `SECURITY_POSTURE`). The closing
  SECURITY note is a WARN on the first masking run and **INFO once `ufw.service` is already
  masked** (7.206.0). A return of 1 removes `ufw.service` from that run's safe-mask set, leaving
  ufw's rules in place. Rationale unchanged: `mask --now` plus `ufw-init stop` flushes ufw's
  rules, so masking first would open an unfirewalled window. The oneshot question stays answered
  in code: the script judges by live policy-drop, and its own OK text says "oneshot: unit state
  reads inactive". **Adjacent, 7.207.0 – 7.219.0:** mask and enable skip units `is-enabled`
  reports `not-found`, and the enable-units verdict judges prior state by `is-enabled`, so the
  oneshot `nftables.service` no longer reads as newly enabled on every run. Keys:
  `NFT_PRE_ENABLE_SKIP|OK|FAIL`, `UFW_MASK_DEFERRED`, `UFW_RULE_FLUSH_OK|FAIL|SKIP`,
  `SECURITY_POSTURE`. **Still to validate on a live host:** a host where ufw is installed *and*
  active, and that a withheld mask leaves ufw's rules intact rather than half-flushed. **Split
  note:** the whole mechanism is install-side; ry-verify only observes the outcome — a withheld
  mask shows up on the next `--verify` as `_verify_static_services` failing `ufw.service` with
  `expected: masked` (INFO only when the unit is not installed at all), and `_vrsv_chk_nftables`
  judges the ruleset by live policy-drop just as the installer does.
- **T4-5 · Orphan-detector severity — a design question, not a gap.** Three detectors ship and
  none sets DRIFT: `_vss_modprobe` WARNs on unmanaged `60-ry-*.conf`, `_vss_orphan_masks` INFOs
  on masked units absent from `$MASK`, `_vsb_sdboot_dropins` WARNs on sdboot-manage drop-ins.
  `--check` records `MODPROBE_STALE_DROPIN` / `MASK_ORPHAN` / `SDBOOT_DROPIN_PRESENT` to JSONL
  only. Reasoning on file: a re-run cannot clear any of them, so exit 10 would go permanently
  non-zero and train the operator to ignore it; mask ownership is genuinely **unattributable**,
  which is why it is `_info`. **Counter-argument to test: an INFO in a long run is easy to miss
  and JSONL is only read deliberately.** Any promotion to DRIFT must address desensitization
  *and* name which of the three it applies to. **All three now live in ry-verify alone** — the
  detector severity question no longer has an installer half.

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
  and power gating still active — the shipped comment now says exactly that ("high pins clocks,
  gating stays active"); the `profile_*` modes disable gating and are scoped by the kernel docs
  to profiling work. Evaluate `high` vs `auto` on frametime evidence only (§3d), and see §3b G-5
  for why `manual` is not a free upgrade. Since 7.211.0 the udev comment interpolates the level,
  so the `profile_peak` variant now measures udev **627 B** (+16, two substitutions) — recorded
  so it is never re-measured.
- **`CPUPOWER_GOVERNOR=powersave` is an owner decision (7.217.0, 2026-09-25) — the third flip in
  thirteen minor versions.** 7.204.0 powersave, 7.211.0 back to performance after a reported
  loss of performance, 7.217.0 powersave again with the comment "CPPC floor at min; EPP
  performance steers the firmware". No frametime measurement exists on record for either
  direction. **Argue against it only with a §3d A/B** (1% lows, same scene, PkgWatt framed) —
  never with "the performance governor is the maximum", which describes the floor, not the boost
  path EPP 0 already requests.
- **The udev EPP write is now the operative CPU performance control** (mechanism in §4,
  re-verified at 7.3-rc4). Under the `performance` governor it was a redundant no-op — EPP was
  forced to 0 and any `epp > 0` write returned -EBUSY. Under the shipped `powersave` governor
  EPP writes are live, and `performance` (EPP 0) is what steers the firmware toward boost.
  Hotplug-safe by construction: the rule fires on `add|change`.
- **Neither `dynamic` nor `custom` is an `EPP_PREFERENCE` value, and neither may become one.**
  At 7.3-rc4 `energy_perf_strings[]` holds seven entries — `default performance
  balance_performance balance_power power custom dynamic`. `custom` names raw numeric values and
  is rejected with -EINVAL as a written string; `dynamic` hands EPP to platform-profile-driven
  selection and is rejected with -EBUSY only under the performance policy — **so under the
  shipped powersave governor it is reachable on 7.3**. `_RY_EPP_LEVELS` (5 members) excludes
  both by standing rule: the profile pins EPP, and a level list that "catches up" with the
  kernel would hand EPP to a policy the profile does not verify.
- **`processor.max_cstate=1` is protected by maintainer decision**, not by absence of evidence
  (T3-1). `clearcpuid=umip` shows the other outcome: the maintainer reversed his own KEEP at
  7.160.0 — and `fsck.mode` (7.195.0), the governor (three flips), `ttm.pages_limit` and the
  boosters show reversals running both ways. **A recorded decision is closed, not permanent.**
- **No cuts from either script.** `WINEDEBUG=-all`, BlueZ `AutoEnable`, NM `wifi.backend`,
  `cachyos-gaming-meta`, `MODULES=(amdgpu)`, `lib32-mesa` all stay.
- **The PKGS_ADD orphan is not to be "fixed" with a state file.** A package dropped from
  `PKGS_ADD` stays installed forever and nothing can see it — the 7.198.0 → 7.200.0 booster
  round trip is the live example: both packages stayed on the host until they were removed by
  hand on 2026-09-19. Detection needs a persisted manifest, which adds its own drift surface.
  Documented rather than built.
- **No version gates, by design.** No kernel floor, no Mesa floor, no advisory comment — nothing
  in either script gates on a kernel version, and 7.219.0's MODULES check against each
  *installed* kernel is a consistency check, not a floor. Treat it as a posture to evaluate, not
  an oversight.
- **Removed and still absent — each is a validation question, never a candidate:**
  `tsc=reliable`, `8250.nr_uarts=0`, `clearcpuid=umip`, `amd_iommu=on`, `amd_iommu=off`,
  `ttm.pages_limit` (cmdline); `AMD_VULKAN_ICD`, `DXVK_LOG_PATH`, `VKD3D_CONFIG`,
  `PROTON_ENABLE_WAYLAND`, `FSR4_WATERMARK`, `PROTON_FSR4_UPGRADE`, `PROTON_FSR4_INDICATOR`
  (env); `ddcutil`, `git-delta`, `dmemcg-booster`, `plasma-foreground-booster` (packages);
  `modemmanager.service` (mask); both `net.core.netdev_budget` keys and `vm.swappiness`
  (sysctl); `RY_REMOTE_PLAY_PORTS`; the preemption advisory; `-T0`; `pcie_aspm=off`;
  `RY_INSTALL_SKIP_KERNEL_FLOOR_CHECK`; `RY_NO_NTP_REMEDIATION`; `clearcpuid=514`;
  `archlinux-contrib`; the standalone `60-ry-blacklist-amdxdna.conf` and `60-ry-mt7925e.conf`
  drop-ins (both filenames are actively swept for). **Precedent:** `mt7925e.disable_aspm=1` was
  removed at 7.102.x and re-added at 7.129.0, `fsck.mode=force` returned at 7.195.0 and
  `nowatchdog` at 7.204.0 — removals are not permanent, but a re-add needs the same evidence bar
  as a FIX.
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
back each rebase with its gate state**; this edition returns all twenty-six and adds none. Five
rows changed state because the owner acted — G-6 and G-10 **adopted**, G-2 and G-11 **decided**,
G-25 **reverted** — one because a vendor payload was read (G-3), and two because of a hardware
fact earlier editions never carried: **the display is a fixed 60 Hz panel with no adaptive
sync** (G-7, G-18). **Adopted is not measured** (§11 rule 13): no row below carries a frametime
result, and that absence is itself the finding G-9 exists to fix.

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
║ CPU governor        ║ powersave      ║ owner order 7.217.0, third flip; the CPPC floor    ║
║                     ║ (DECIDED)      ║ sits at scaling_min_freq and EPP carries the       ║
║                     ║                ║ performance bias. Argue only with a §3d A/B        ║
║ CPU EPP             ║ performance    ║ the maximum EPP bias; LIVE under powersave — the   ║
║                     ║ (EPP 0)        ║ udev write is the operative control (re-verified   ║
║                     ║                ║ 7.3-rc4)                                           ║
║ CPU floor perf      ║ policy->min,   ║ powersave floors at scaling_min_freq ("CPPC floor  ║
║                     ║ by design      ║ at min"); raising it is G-23's question, and       ║
║                     ║                ║ upstream argues against a high floor on            ║
║                     ║                ║ power-limited parts (0c411b39)                     ║
║ EPP dynamic (7.3)   ║ reachable, not ║ selectable under powersave on 7.3; udev pins       ║
║                     ║ selected       ║ performance on add|change and _RY_EPP_LEVELS       ║
║                     ║                ║ excludes it (T5)                                   ║
║ GPU DPM             ║ high           ║ only profile_peak is above it, and that is a T5    ║
║                     ║                ║ decision, not an untried option                    ║
║ Idle / link latency ║ pinned         ║ max_cstate=1, ASPM disabled globally and at the    ║
║                     ║                ║ MT7925 endpoint, NVMe PS latency 0, USB and BT     ║
║                     ║                ║ autosuspend off — the five module tokens among     ║
║                     ║                ║ them read back since 7.198.0                       ║
║ Memory map ceiling  ║ 2147483642     ║ vm.max_map_count is at the kernel maximum          ║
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
║                     ║ (ADOPTED)      ║ by Mesa 26.2.3; unmeasured (G-6)                   ║
║ HUD OpenGL hook     ║ dlsym, default ║ MangoHud 0.8.4 hooks dlsym by default and never    ║
║                     ║                ║ reads MANGOHUD_DLSYM; the shipped =1 adds nothing  ║
║                     ║                ║ (G-10)                                             ║
║ Governor authority  ║ exclusive      ║ power-profiles-daemon and ananicy-cpp masked, so   ║
║                     ║                ║ nothing competes for the policy — and CachyOS      ║
║                     ║                ║ game-performance runs games unchanged (§3c)        ║
║ Vulkan stack        ║ RADV, unpinned ║ vulkan-radeon + lib32 via chwd, no ICD pin;        ║
║                     ║                ║ VK_EXT_descriptor_heap is default-on               ║
║ Wine sync           ║ ntsync         ║ CONFIG_NTSYNC=m and proton-cachyos defaults to it; ║
║                     ║                ║ the profile verifies rather than sets it           ║
║ Storage queue       ║ none           ║ NVMe scheduler none outranks the CachyOS kyber     ║
║                     ║                ║ vendor rule                                        ║
║ Log noise           ║ silenced       ║ WINEDEBUG, DXVK_LOG_LEVEL, VKD3D_DEBUG and         ║
║                     ║                ║ VKD3D_SHADER_DEBUG all off                         ║
```

**Five axes entered this table this rebase, and only one of them from upstream.** The display
row is a hardware fact; the governor, THP, RADV and HUD-hook rows are owner decisions or
adoptions from §3b. That is what a candidate looks like when it is spent, pre-empted or decided:
the row does not disappear, it changes sections — and the governor row changed meaning, from
"nothing ranks above it" to "decided, unmeasured".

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
║      ║                          ║        ║ 30-zram.rules, wiki 180. Gate: pswpin/pswpout ║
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
║      ║ logging                  ║        ║ every other gate needs; now a three-place     ║
║      ║                          ║        ║ edit (§3b)                                    ║
║ G-10 ║ MANGOHUD_DLSYM=1         ║ T1     ║ ADOPTED 7.212.1, INERT. 0.8.4 never reads it. ║
║      ║                          ║        ║ RETIRED as a lever; OpenGL needs the mangohud ║
║      ║                          ║        ║ wrapper (§3c)                                 ║
║ G-11 ║ transparent_hugepage=    ║ T3     ║ DECIDED. madvise tried and withdrawn          ║
║      ║                          ║        ║ 2026-09-25 by owner order; THP stays always.  ║
║      ║                          ║        ║ Never re-offer                                ║
║ G-12 ║ shader-cache shape       ║ T1     ║ TRAP. none — this is a trap to avoid, not a   ║
║      ║                          ║        ║ change to make                                ║
║ G-13 ║ PipeWire quantum         ║ T2 +   ║ OPEN. audible crackle or measured audio       ║
║      ║                          ║ scope  ║ latency under load                            ║
║ G-14 ║ proton-cachyos build     ║ host   ║ OPEN. installed build vs 11.0-20260703 — head ║
║      ║ currency (A2)            ║        ║ UNCHANGED, re-read 26-09-27 (twelve weeks)    ║
║ G-15 ║ gamescope session        ║ per-   ║ OPEN. any title that misses the frame budget  ║
║      ║                          ║ game   ║ at native resolution; mirror 3.16.30-1        ║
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
║ G-21 ║ amd_pstate.epp_boost     ║ MONI-  ║ NOT MERGED. 0 occurrences at v7.2 AND at      ║
║      ║                          ║ TOR    ║ 7.3-rc4. Monitor only; never build a kernel   ║
║ G-22 ║ RADV RT Wave32           ║ RET-   ║ RETIRED. default on GFX11+ since Mesa 26.0;   ║
║      ║                          ║ IRED   ║ host runs the 26.x line. Nothing to set       ║
║ G-23 ║ amd_pstate_floor_freq    ║ UNCER- ║ GATE FIRST: does the sysfs attribute exist?   ║
║      ║ (CPPC perf priority)     ║ TAIN   ║ Hidden unless X86_FEATURE_CPPC_PERF_PRIO. The ║
║      ║                          ║        ║ only floor lever left under powersave;        ║
║      ║                          ║        ║ upstream argues against a high floor on a     ║
║      ║                          ║        ║ power-limited part                            ║
║ G-24 ║ gfx pipe1 high-priority  ║ kernel ║ KERNEL-DELIVERED, no knob. Unchanged at       ║
║      ║ queue (Linux 7.3)        ║        ║ 7.3-rc4. Gate: 7.3 on the host and no "CP     ║
║      ║                          ║        ║ RS64 enable"; measure compositor pacing, not  ║
║      ║                          ║        ║ game FPS                                      ║
║ G-25 ║ dmemcg-booster +         ║ T2 +   ║ REVERTED 7.200.0 (shipped 7.198.0). amdgpu    ║
║      ║ plasma-foreground-       ║ scope  ║ registers a dmem region for VRAM only; reopen ║
║      ║ booster                  ║        ║ on a GTT region in amdgpu_gtt_mgr.c           ║
║ G-26 ║ RADV_FORCE_VRS=2x2       ║ per-   ║ OPEN, image-quality-gated. Mesa: "only for    ║
║      ║                          ║ game   ║ testing purposes"; a frametime gain must      ║
║      ║                          ║        ║ survive a side-by-side image check            ║
```

**G-1 · The 85 W ceiling is the frame of every other row, and the panel is the frame of the
frame.** The part is rated to 140 W and the BIOS holds a flat 85 W. T0-1 measured the idle floor
at ~21.5 W package; the headroom between that and 85 W is what every remaining candidate
competes for. Owned by the BIOS reference repo, not by this profile — but any candidate that
raises sustained draw is spending the *same* budget, so measure PkgWatt before and after every
one of them. Sustained clocks on a mini-PC are also thermally bound: the fan profile and the
box's placement are real, free, non-software variables. **The display adds a second ceiling this
brief never carried:** a fixed 60 Hz panel with no adaptive sync, so any title that already
holds a stable 60 has no visible headroom left to buy — rank every row below by whether it
rescues a title that *misses* 60.

**G-2 · The GTT / VRAM budget is DECIDED, in both halves.** The owner fixed the BIOS UMA
carveout at **32 GiB permanently** (2026-09-06), declining AMD's small-carveout + large-GTT
recipe; `ttm.pages_limit=20971520` (an 80 GiB GTT ceiling) shipped at 7.199.0 and was **dropped
by owner order at 7.217.0**, so GTT returns to the kernel default after the next deploy and
reboot — AMD documents that default as ~50 % of RAM, and the 2026-08-14 host capture measured 47
GiB at this carve. The host still runs the 80 GiB cap until then (A3). **Do not re-offer either
half**; reopen only if the owner names it. What stays binding from the research:

- `amdgpu.gttsize` — `amdgpu_drv.c`, `int`, **0600**, and the source comment still reads "This
  parameter is deprecated and will be removed in the future" at 7.3-rc4. **Never propose it**;
  it stays out of `KERNEL_PARAMS`.
- `ttm.pages_limit` — `ttm_tt.c`, `ulong`, **0644**, "Limit for the allocated pages", unchanged
  at 7.3-rc4 — remains the supported knob if the decision is ever reopened, via the existing
  modprobe drop-in or the cmdline, with `_vrkm_module_params`-style readback. AMD's RDNA 3.5
  page is written for compute, and its GTT-backed-VRAM clause cites an **amdkfd** commit
  (759e764), not the graphics path.
- MangoHud's `vram` readout shows the carveout only — read `gtt` beside it or the picture is
  wrong (T5 prohibition). `RADV_PERFTEST=nogttspill` converts an eviction into an allocation
  failure on a unified part — **never set it** (§3f).

**G-3 · NARROWED to swappiness, and the vendor number was wrong in earlier editions.** The
ArchWiki Zram recipe — re-read 2026-09-27 — is `vm.swappiness=180`,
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
regression.** Documented in `kernel-parameters.txt` (re-confirmed present at `v7.2`) as a
curated aggregation of the arch-specific mitigation switches. Syscall-heavy and I/O-heavy paths
— which is what a Wine process tree is — pay the most for mitigations, so this is the one
cmdline token that could plausibly move 1% lows on this box. It is also the only candidate here
that widens the attack surface rather than the power envelope. **Quantify only; §6 owns the
exposure and it needs an explicit acceptance, not a benchmark alone.** Note the interaction with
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
pipelines"; both are parsed by the 26.2.3 driver (`radv_instance.c`: `RADV_PERFTEST_NGGC`,
`RADV_PERFTEST_NIR_CACHE`). Both are `PERFTEST` flags — non-default by driver decision — and no
A/B is on record, so treat the uplift as unproven, not as absent. **The practical trap:** an
environment variable is replaced, not merged, so a per-title `RADV_PERFTEST=…` launch option
silently drops both shipped flags — ry-install's own README says so. Restate `nggc,nircache` in
any per-title value. Still *not* to set: `nosam` (disables the all-VRAM-visible optimizations —
the wrong direction on a unified part), `sam` (spends the carveout on driver objects),
`dmashaders` (non-resizable-BAR systems) and `nogttspill` (G-2). `rtwave64` is the listed
opt-out that confirms G-22.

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

**G-9 · The profile's HUD still cannot produce evidence, and every "adopted" row above now needs
it.** The body is byte-identical since 7.195.0: **19 active directives, no `output_folder`, no
`log_duration`, no `toggle_logging`.** Every "evaluate on frametime evidence only" gate — DPM
`high` vs `auto`, the governor decision, G-4, G-6, G-15 — needs logging. **The edit got more
expensive at 7.198.0:** ry-verify now asserts every HUD directive from a hardcoded literal list
in emission order, so a logging block is a **three-place edit** — the generator in both scripts
plus that list — or a per-user override the profile does not manage. With no user-file backup
(T1-4), a hand-added block in the managed file dies on the next deploy, so the per-user route is
the only non-installer route that survives. Still the highest-leverage row in the section,
because it unblocks the others.

**G-10 · `MANGOHUD_DLSYM=1` — ADOPTED, then found INERT at the source.** It shipped at 7.212.1
to cover OpenGL titles. In MangoHud **v0.8.4** the only reader is commented out
(`src/gl/shim.c`: `// const char* dlsym_enabled = getenv("MANGOHUD_DLSYM");`), `bin/mangohud.in`
treats `--dlsym` as a no-op ("dlsym enabled by default"), and ry-install's own README already
records "0.8.4 never reads it". The upstream README and man page still describe the variable —
stale docs, not a reader. **The OpenGL gap it was meant to close is still open:** `MANGOHUD=1`
enables only the Vulkan implicit layer (`enable_environment: MANGOHUD=1`; "Vulkan only" in the
upstream README), so an OpenGL title needs the `mangohud` wrapper in its launch options.
**RETIRED as a lever** — a source read is a measured null, and it retires the row permanently
(§3d). Removing the member is a cosmetic Tier-1 edit with no frametime effect either way; it is
the owner's call, not a recommendation.

**G-11 · THP policy — DECIDED.** `transparent_hugepage=` is documented with
`always|madvise|never` (present at v7.2 and 7.3-rc4), and linux-cachyos builds
`TRANSPARENT_HUGEPAGE_ALWAYS=y`. The owner tried `madvise` and withdrew it on 2026-09-25, and it
never reached a published release; THP stays at the CachyOS default `always`. **Never
re-offer.** The mechanism note stays for context only: khugepaged compaction is the work
`vm.compaction_proactiveness=0` suppresses, so the two levers argue with each other.

**G-12 · A shader-cache trap to avoid, not a change to make.** Mesa documents that
`MESA_DISK_CACHE_SINGLE_FILE=1` selects the Fossilize DB implementation and that **this
implementation does not support size limits via `MESA_SHADER_CACHE_MAX_SIZE`** — so any future
"use Steam's precompiled Fossilize caches" suggestion would silently void the profile's 16 G
pin. Record it; do not act on it.

**G-13 · Audio latency has the packages but no configuration.** `rtkit` and
`realtime-privileges` are both in `PKGS_ADD`, so the privilege half is done, but nothing
configures the PipeWire quantum. A drop-in would be an **18th managed file** — oracle counts
move on both scripts and the scope-addition argument from T2-3 applies in full. Per-user first;
only promote if it measures.

**G-14 · Proton build currency is the cheapest recurring uplift on the list.** proton-cachyos
carries the FSR4 upgrade path and the Wayland and ntsync work that the profile has stopped
setting variables for. **Head re-checked 2026-09-27: still `cachyos-11.0-20260703-slr`** —
twelve weeks without a build, so the read is cheap and currently returns "nothing to do". This
is advisory read A2 and it should return every rebase.

**G-15 · gamescope buys more on an iGPU-class part than any sysctl in this brief.** A nested
compositor with a fixed render resolution, FSR/NIS upscaling and a frame limiter converts the 85
W ceiling from a hard wall into a dial — and on a 60 Hz panel, a title that misses 60 at
3440x1440 is exactly where upscaling pays. Nothing to install: the mirror ships 3.16.30-1 and
the CachyOS gaming stack in `PKGS_ADD` pulls it in. Per-game launch option, zero profile
surface, fully reversible: the ideal shape for a candidate on this box.

**G-16 · Core placement.** 16C/32T across two CCDs; a few engines lose 1% lows to cross-CCD
traffic. `taskset` in the launch options is the whole mechanism. Per-game, no profile surface,
and it is a measurement before it is a recommendation.

**G-17 · `amdgpu.ppfeaturemask` — UNCERTAIN, and staying that way.** Re-verified at 7.3-rc4: a
real module param (`hexint`, 0444, `amdgpu_drv.c`), which is exactly why it is dangerous — the
safe value set is undocumented, the meaningful bits differ per ASIC generation, and OverDrive
support on an APU of this class is not established. **Do not propose a value.**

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
`v7.2`: `amdgpu_drv.c`, `int`, 0444, "S/G Display (-1 = auto (default), 0 = disable)", and the
source comment recommends disabling it **"if you experience flickering or other issues under
memory pressure"** — upstream's own framing is symptom-gated, which is the framing this brief
already used. Scatter-gather display lets the display engine scan out of system memory, which
on a unified APU is the normal path. **Gate it on an observed symptom.** Shipping it
prophylactically costs a `KERNEL_PARAMS` slot and forces the display engine into carveout
memory for no measured return — the opposite trade from G-2.

**G-21 · `amd_pstate.epp_boost` — NOT MERGED, monitor only.** Re-checked against
`drivers/cpufreq/amd-pstate.c` at `v7.2` **and at 7.3-rc4** (2026-09-27): **zero occurrences in
both.** The RFC posted 2026-07-28 missed the 7.3 merge window, and the only published benchmark
is still Steam Deck / Van Gogh, which does not transfer to gfx1151. `dynamic_epp` — the
machinery it builds on — reads 25 lines at v7.2 and 17 at 7.3-rc4. **Never build a custom kernel
for this.** Re-check the occurrence count each rebase; that one grep is the whole gate.

**G-22 · RADV RT Wave32 — RETIRED.** Default on GFX11+ since Mesa 26.0 and the host runs the
26.x line, so there is nothing to set — and the envvars page at `main` now lists `rtwave64` as
the opt-out, which is the shape a default takes. Recorded once so a future pass does not
rediscover it as a candidate.

**G-23 · `amd_pstate_floor_freq` — gate on presence first; it is now the only floor lever
left.** `drivers/cpufreq/amd-pstate.c` exposes a per-policy `amd_pstate_floor_freq` attribute
(present at `v7.2` and 7.3-rc4) that raises the CPPC floor perf; its visibility callback hides
it unless `X86_FEATURE_CPPC_PERF_PRIO` is set, and whether Strix Halo advertises that feature is
**not determinable from source** — `ls` the cpufreq directory (§7). If the file is absent the
row retires. Under the shipped `powersave` governor the floor sits at `scaling_min_freq` by
design, so this attribute is the one way to lift it without leaving powersave. The argument
against using it is already in the same driver: commit 0c411b39 moved the performance-governor
floor off `highest_perf` *because* pinning it high "causes frequency throttling on power-limited
platforms", and this box is power-limited at 85 W (G-1). Expect a null. Tier if ever shipped: a
udev `ATTR{cpufreq/amd_pstate_floor_freq}` line in the perf rules — a Tier-1 generator edit plus
a `_vss_udev` grep and a `_vrk_cpu_state` readback in ry-verify.

**G-24 · Linux 7.3 gives GFX11 APUs a second graphics pipe, and it arrives as a high-priority
queue.** `gfx_v11_0.c` at 7.3-rc4 still sets `num_pipe_per_me = 2` for the IP 11.0.x / 11.5.x /
11.7.x case list — GC 11.5.1 included — whenever `rs64_enable` is false (commits fec62b5e,
2e216b1e). `rs64_enable` is decided from the PFP firmware header, so `dmesg` prints `CP RS64
enable` when the host is on the other side. **Nothing to configure and nothing the profile can
verify**; the beneficiary is anything that asks for a high-priority gfx queue
(`VK_EXT_global_priority` — gamescope and the compositor). Gate: linux-cachyos on the 7.3 line,
`dmesg | grep -c 'CP RS64 enable'` reading 0, and the ring visible under debugfs. Measure
compositor frame pacing while a title saturates the GPU — not the title's own FPS.

**G-25 · The dmem-cgroup boosters were shipped and reverted — the row is closed until a kernel
fact changes.** `dmemcg-booster` and `plasma-foreground-booster` entered `PKGS_ADD` at 7.198.0
and left at 7.200.0 (both removed from the host by hand on 2026-09-19). The reason is
structural, not measured: amdgpu registers a dmem cgroup region for **VRAM only**
(`dmem_cgroup_register_region` in `amdgpu_vram_mgr.c` at 7.3-rc4), and `amdgpu_gtt_mgr.c`
carries **zero** cgroup or dmem references at 7.3-rc4 — so on this APU the protection can cover
only the 32 GiB carveout, never the GTT pool most of a game's memory lives in. systemd's native
dmem support (PR #37079) is still a draft. **Reopen trigger: a cgroup region registered from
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

- **`PROTON_ENABLE_WAYLAND=1` per-game.** Removed from `ENV_VARS` after 7.155.0 and closed as a
  global-scope item (T1-2), but upstream's framing was always per-game — aliased as
  `PROTON_USE_WAYLAND=1`, and Steam needs `-steamos3` for Steam Input under winewayland. Native
  Wayland skips XWayland's translation layer; it is a per-title decision because input and HDR
  behavior vary.
- **gamescope wrapper** — fixed render resolution plus upscale plus frame limit, applied per
  title (G-15, G-18); the mirror ships 3.16.30-1. **Gotcha worth recording: `MANGOHUD=1` does
  not reach a game running inside gamescope** — the nested compositor needs its own HUD flag, so
  a gamescope-wrapped title silently produces no measurement and no overlay. Check gamescope's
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
- **FSR4 on gfx1151 is a measurement, and the profile no longer helps you take it.** Three FSR4
  variables have now passed through `ENV_VARS` and out: `PROTON_FSR4_UPGRADE` and
  `PROTON_FSR4_RDNA3_UPGRADE` (7.154.0), `FSR4_WATERMARK` (7.185.0) and `PROTON_FSR4_INDICATOR`
  (7.195.0). **Nothing ships today.** The practical consequence: the on-screen watermark that
  used to prove the FSR4 path engaged is gone, so engagement and benefit must both be read off
  the frame graph. RDNA 3.5 is not the architecture FSR4 was built for, so an upgrade that costs
  frametime is not an upgrade. Per-game, via proton-cachyos' own upgrade path.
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
stutter below it. **This rebase's worked examples are the protocol's quieter exits.** G-10 left
§3b on a *source read*: no reader exists, so no benchmark could have found an effect — a null
earned without a run. G-2, G-11 and G-25 left on *owner decisions*, which close a row under §11
rule 8 without a measurement at all. And G-6 shows the trap on the other side: adopted is not
measured, and an unmeasured adoption keeps its uncertainty.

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
║ 3  ║ G-14 — confirm the proton-cachyos    ║ one read; head unchanged since 26-07-03, so    ║
║    ║ build                                ║ the read is nearly free and currently returns  ║
║    ║                                      ║ null                                           ║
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
║ —  ║ G-23 / G-24 — nothing yet            ║ G-23 is one ls; G-24 arrives with the 7.3      ║
║    ║                                      ║ kernel and needs no hand                       ║
```

### 3f. Protected in this space — do not re-propose

- **sched_ext.** `scx-tools`, `scx-scheds` and `scx_loader.service` were **rejected by the
  maintainer by name** (2026-08-15) — out of the profile in full: no `PKGS_ADD` member, no
  `EXPECTED_SERVICES` member, no count movement, no gate. This is a decision, not a gap. Do not
  re-propose a sched_ext scheduler unless it is reopened by name.
- **`profile_peak`** — T5, decided, and G-5 records why the sysfs docs make it look freer than
  it is.
- **`amdgpu.gttsize`** — upstream marks it deprecated and slated for removal (re-confirmed at
  7.3-rc4); if GTT is ever reopened, `ttm.pages_limit` is the supported knob.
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
date the claim was last checked against the live source. Every row whose answer could move with
the kernel was re-read at **v7.2 and 7.3-rc4** on 2026-09-27; every row that is a *release*
rather than a source (Mesa, linux-cachyos, firmware, packages, issues) was re-fetched the same
day. Rows carried with an older date were not re-run and did not need to be.

```
║ CLAIM                          ║ VERDICT / SOURCE                                 ║ VERIFIED ║
║────────────────────────────────║──────────────────────────────────────────────────║──────────║
║ performance governor vs a      ║ REJECTS: epp > 0 && policy ==                    ║ 26-09-27 ║
║ non-max EPP write              ║ CPUFREQ_POLICY_PERFORMANCE returns -EBUSY via    ║          ║
║                                ║ pr_debug (never in default dmesg); "performance" ║          ║
║                                ║ maps to epp 0 and is accepted — so under THAT    ║          ║
║                                ║ governor the udev write is a redundant no-op.    ║          ║
║                                ║ MOOT for the shipped state since 7.217.0: under  ║          ║
║                                ║ powersave EPP writes are live (v7.2 and rc4)     ║          ║
║ dynamic_epp availability       ║ v7.2: 25 lines, default false, blocks ALL manual ║ 26-09-27 ║
║                                ║ EPP writes with -EBUSY; T0-6 read "disabled".    ║          ║
║                                ║ 7.3: the sysfs file is REMOVED (32692fcf; 17     ║          ║
║                                ║ lines at rc1 and rc4) and dynamic EPP is the     ║          ║
║                                ║ per-CPU EPP VALUE "dynamic" (b7294b62) — rc4     ║          ║
║                                ║ rejects it -EBUSY only under the performance     ║          ║
║                                ║ policy, so it is selectable under the shipped    ║          ║
║                                ║ powersave governor                               ║          ║
║ amd_pstate.epp_boost           ║ NOT MERGED. ZERO occurrences in amd-pstate.c at  ║ 26-09-27 ║
║                                ║ v7.2 AND at 7.3-rc4; the RFC missed the 7.3      ║          ║
║                                ║ window. The Steam Deck benchmark does not        ║          ║
║                                ║ transfer to gfx1151. G-21                        ║          ║
║ amd_dynamic_epp= boot param    ║ v7.2: early_param present. 7.3: the CODE dropped ║ 26-09-27 ║
║                                ║ it — rc4 registers only amd_pstate= and          ║          ║
║                                ║ amd_prefcore= — while kernel-parameters.txt at   ║          ║
║                                ║ rc4 still lists it: a doc lag. Never set it; on  ║          ║
║                                ║ 7.3 it is a no-op                                ║          ║
║ CPU floor by governor          ║ performance policy: MinPerf = min(nominal_perf,  ║ 26-09-27 ║
║                                ║ max_limit_perf) at v7.2; bios_min_perf ?:        ║          ║
║                                ║ nominal_perf at 7.3-rc1 and rc4 (0c411b39 —      ║          ║
║                                ║ pinning at highest "causes frequency throttling  ║          ║
║                                ║ on power-limited platforms"). Any other policy — ║          ║
║                                ║ the shipped powersave — sets MinPerf from        ║          ║
║                                ║ policy->min (scaling_min_freq). Basis for §3a,   ║          ║
║                                ║ T3-1, G-23                                       ║          ║
║ amd_pstate_floor_freq          ║ EXISTS at v7.2 and 7.3-rc4 (14 and 16            ║ 26-09-27 ║
║                                ║ occurrences); its visibility callback requires   ║          ║
║                                ║ X86_FEATURE_CPPC_PERF_PRIO, and Strix Halo's     ║          ║
║                                ║ feature bit is NOT determinable from source —    ║          ║
║                                ║ gate on ls. G-23                                 ║          ║
║ EPP string set                 ║ v7.2: SIX — default performance                  ║ 26-09-27 ║
║                                ║ balance_performance balance_power power custom.  ║          ║
║                                ║ 7.3-rc1 and rc4: SEVEN, adding dynamic. custom   ║          ║
║                                ║ returns -EINVAL as a written string (raw values  ║          ║
║                                ║ only). _RY_EPP_LEVELS has FIVE and is correct.   ║          ║
║                                ║ T5                                               ║          ║
║ amd_pstate default mode on     ║ X86_AMD_PSTATE_DEFAULT_MODE=3 = Active (EPP) in  ║ 26-09-27 ║
║ CachyOS                        ║ the linux-cachyos config, so amd_pstate=active   ║          ║
║                                ║ RESTATES the compiled default                    ║          ║
║ pcie_aspm.policy=performance   ║ DISABLES. pcie/Kconfig: PCIEASPM_PERFORMANCE     ║ 26-08-05 ║
║ semantics                      ║ disables L0s and L1 even where the BIOS enabled  ║          ║
║                                ║ them. Cite the Kconfig, not kernelconfig.io      ║          ║
║ is the ASPM token load-bearing ║ YES, and measured. PCIEASPM_DEFAULT=y with       ║ 26-09-27 ║
║ on CachyOS?                    ║ PCIEASPM_PERFORMANCE NOT set (config re-read);   ║          ║
║                                ║ T0-2 read LnkCtl ASPM Disabled on every link     ║          ║
║ pcie_aspm=off semantics        ║ "Don't touch ASPM configuration at all." Does    ║ 26-08-15 ║
║                                ║ NOT disable ASPM                                 ║          ║
║ clearcpuid documentation state ║ ZERO occurrences in kernel-parameters.txt at     ║ 26-08-29 ║
║                                ║ v7.2 while the code still parses it; also sets   ║          ║
║                                ║ TAINT_CPU_OUT_OF_SPEC. Dropped at 7.160.0        ║          ║
║ amd_iommu=on parser status     ║ NOT a parsed value. v7.2                         ║ 26-08-29 ║
║                                ║ parse_amd_iommu_options() accepts exactly nine:  ║          ║
║                                ║ force_enable / force_isolation / fullflush /     ║          ║
║                                ║ irtcachedis / nohugepages / off / pgtbl_v1 /     ║          ║
║                                ║ pgtbl_v2 / v2_pgsizes_only. The token is REMOVED ║          ║
║                                ║ (T3-5)                                           ║          ║
║ iommu=pt semantics on CachyOS  ║ LOAD-BEARING. pt = passthrough default domain,   ║ 26-08-15 ║
║                                ║ equal to iommu.passthrough=1. CachyOS ships      ║          ║
║                                ║ IOMMU_DEFAULT_DMA_LAZY=y with                    ║          ║
║                                ║ IOMMU_DEFAULT_PASSTHROUGH unset.                 ║          ║
║                                ║ DRM_ACCEL_AMDXDNA=m — the NPU driver loads       ║          ║
║ mt7925e.disable_aspm exists    ║ YES. mt76/mt7925/pci.c, perm 0644, calls         ║ 26-08-05 ║
║                                ║ mt76_pci_disable_aspm() at probe and suppresses  ║          ║
║                                ║ aspm_supported. MT7927 is force-disabled by a    ║          ║
║                                ║ separate quirk; MT7925 is not. Read back as a    ║          ║
║                                ║ bool since 7.198.0                               ║          ║
║ mitigations= is documented     ║ YES at v7.2 and 7.3-rc4: a curated,              ║ 26-09-27 ║
║                                ║ arch-independent aggregation of the              ║          ║
║                                ║ arch-specific mitigation options. Basis for G-4  ║          ║
║ transparent_hugepage= and the  ║ Documented [always|madvise|never] at v7.2 and    ║ 26-09-27 ║
║ CachyOS default                ║ 7.3-rc4; linux-cachyos builds                    ║          ║
║                                ║ TRANSPARENT_HUGEPAGE_ALWAYS=y, so the            ║          ║
║                                ║ distribution default is always. Basis for G-11   ║          ║
║ nowatchdog                     ║ [KNL] "Disable both lockup detectors, i.e.       ║ 26-09-27 ║
║                                ║ soft-lockup and NMI watchdog (hard-lockup)" at   ║          ║
║                                ║ v7.2 and 7.3-rc4; linux-cachyos builds           ║          ║
║                                ║ SOFTLOCKUP_DETECTOR=y and HARDLOCKUP_DETECTOR=y; ║          ║
║                                ║ read back as /proc/sys/kernel/watchdog = 0.      ║          ║
║                                ║ Basis for T3-7                                   ║          ║
║ fsck.mode= documentation       ║ ZERO occurrences in kernel-parameters.txt — it   ║ 26-08-29 ║
║                                ║ is a systemd-side option. Cite systemd-fsck(8),  ║          ║
║                                ║ never the kernel doc. Basis for T3-3             ║          ║
║ ttm.pages_limit                ║ ttm_tt.c, ulong, 0644, "Limit for the allocated  ║ 26-09-27 ║
║                                ║ pages" (rc4); unset = the page count the driver  ║          ║
║                                ║ passes at init. Shipped 7.199.0 at 20971520,     ║          ║
║                                ║ dropped 7.217.0 by owner order (G-2)             ║          ║
║ amdgpu.gttsize status          ║ DEPRECATED. amdgpu_drv.c, int, 0600, "-1 =       ║ 26-09-27 ║
║                                ║ auto"; the source comment still says it will be  ║          ║
║                                ║ removed (rc4). DO NOT PROPOSE                    ║          ║
║ amdgpu.ppfeaturemask exists    ║ YES — amdgpu_drv.c, hexint, 0444 (rc4). No       ║ 26-09-27 ║
║                                ║ documented safe value set. G-17 stays UNCERTAIN  ║          ║
║ amdgpu.sg_display              ║ amdgpu_drv.c, int, 0444, "-1 = auto (default), 0 ║ 26-09-27 ║
║                                ║ = disable" (present at rc4). Upstream's own      ║          ║
║                                ║ comment is symptom-gated. Basis for G-20         ║          ║
║ pp_power_profile_mode          ║ Requires                                         ║ 26-08-16 ║
║ precondition                   ║ power_dpm_force_performance_level=manual, which  ║          ║
║                                ║ also hands sclk/mclk/pcie level selection to     ║          ║
║                                ║ userspace; the profiling modes disable clock and ║          ║
║                                ║ power gating. Basis for G-5                      ║          ║
║ RADV_PERFTEST flag set         ║ nggc = NGG culling for GFX11+ (gfx1151 is        ║ 26-09-27 ║
║                                ║ GFX11.5); nircache = "cache per-stage NIR for    ║          ║
║                                ║ graphics pipelines"; both SHIPPED and both       ║          ║
║                                ║ parsed by mesa-26.2.3 radv_instance.c. Adjacent  ║          ║
║                                ║ and NOT to be set: nosam, sam, dmashaders,       ║          ║
║                                ║ nogttspill. rtwave64 is the listed OPT-OUT       ║          ║
║                                ║ (G-22)                                           ║          ║
║ MESA_VK_WSI_PRESENT_MODE       ║ DOCUMENTED override of the client present mode:  ║ 26-09-27 ║
║                                ║ fifo, relaxed, mailbox, immediate (envvars at    ║          ║
║                                ║ main). Basis for G-7                             ║          ║
║ MESA_SHADER_CACHE_MAX_SIZE     ║ number + optional K/M/G, gigabytes assumed, 1 GB ║ 26-08-16 ║
║                                ║ if unset. MESA_DISK_CACHE_SINGLE_FILE=1 switches ║          ║
║                                ║ to the Fossilize DB, which does NOT honour the   ║          ║
║                                ║ size limit — G-12                                ║          ║
║ GSK_RENDERER accepted values   ║ help, broadway, cairo, opengl, gl, vulkan —      ║ 26-08-29 ║
║                                ║ docs.gtk.org at library version 4.23.3. "ngl" is ║          ║
║                                ║ NOT in the documented set; gl selects the OpenGL ║          ║
║                                ║ renderer. The shipped value is correct           ║          ║
║ which GTK release renamed ngl  ║ UNCERTAIN. The old GL renderer was removed in    ║ 26-08-29 ║
║                                ║ the 4.18 series; the exact rename version is NOT ║          ║
║                                ║ verifiable from the docs. Do not assert one      ║          ║
║ RADV descriptor heap           ║ DEFAULT-ON. RADV_DEBUG=noheap disables           ║ 26-08-05 ║
║                                ║ VK_EXT_descriptor_heap; heap is gone from        ║          ║
║                                ║ RADV_EXPERIMENTAL                                ║          ║
║ vm zram sysctl recipe          ║ ArchWiki Zram, re-read: swappiness 180,          ║ 26-09-27 ║
║                                ║ watermark_boost_factor=0,                        ║          ║
║                                ║ watermark_scale_factor=125, page-cluster=0.      ║          ║
║                                ║ Three of the four are satisfied on this host —   ║          ║
║                                ║ G-3                                              ║          ║
║ CachyOS vendor sysctl + zram   ║ cachyos-settings 1:1.4.1-1: TWELVE keys in       ║ 26-09-27 ║
║ payload                        ║ 70-cachyos-settings.conf (swappiness 100,        ║          ║
║                                ║ page-cluster 0, nmi_watchdog 0; NEITHER          ║          ║
║                                ║ watermark key), and 30-zram.rules sets           ║          ║
║                                ║ swappiness 150 and zswap enabled=N when zram0    ║          ║
║                                ║ initializes; zram-generator zram-size = ram,     ║          ║
║                                ║ zstd, priority 100. Live swappiness is 150       ║          ║
║ ntsync currency                ║ CONFIG_NTSYNC=m in linux-cachyos (config         ║ 26-09-27 ║
║                                ║ re-read). ntsync is the default;                 ║          ║
║                                ║ PROTON_NO_NTSYNC=1 is the opt-out. The profile   ║          ║
║                                ║ neither sets nor forces it                       ║          ║
║ PROTON_ENABLE_WAYLAND scope    ║ MOOT at system scope — removed after 7.155.0.    ║ 26-07-27 ║
║                                ║ Upstream framing stands per-game (aliased        ║          ║
║                                ║ PROTON_USE_WAYLAND=1; Steam needs -steamos3 for  ║          ║
║                                ║ Steam Input under winewayland) — §3c             ║          ║
║ MangoHud                       ║ CURRENT as an option, INERT on this box.         ║ 26-08-15 ║
║ cpu_custom_temp_sensor         ║ UpdateCpuTemp() short-circuits to the APU        ║          ║
║                                ║ gpu_metrics value on any APU before a hwmon file ║          ║
║                                ║ is read                                          ║          ║
║ MangoHud cpu_power source      ║ APU metric, not RAPL. InitCpuPowerData() order:  ║ 26-08-15 ║
║                                ║ hwmon -> APU gpu_metrics -> powercap RAPL, and   ║          ║
║                                ║ Zen 5 k10temp exposes no power inputs, so        ║          ║
║                                ║ energy_uj is never consulted and T2-3 costs the  ║          ║
║                                ║ HUD nothing                                      ║          ║
║ MangoHud #1794                 ║ STILL OPEN — cpu_power reads 0 when cpu_temp is  ║ 26-09-27 ║
║                                ║ active, reported on a RAPL-sourced Zen 5         ║          ║
║                                ║ desktop. The shipped pairing — cpu_stats ON,     ║          ║
║                                ║ cpu_temp OFF — is exactly the one the issue does ║          ║
║                                ║ not affect                                       ║          ║
║ MANGOHUD_DLSYM at 0.8.4        ║ NO READER. src/gl/shim.c has the                 ║ 26-09-27 ║
║                                ║ getenv("MANGOHUD_DLSYM") line commented out;     ║          ║
║                                ║ bin/mangohud.in treats --dlsym as a no-op,       ║          ║
║                                ║ "dlsym enabled by default"; the upstream README  ║          ║
║                                ║ and man page still describe it (stale).          ║          ║
║                                ║ MANGOHUD=1 is the Vulkan layer's                 ║          ║
║                                ║ enable_environment and "Vulkan only". Basis for  ║          ║
║                                ║ G-10                                             ║          ║
║ netdev_budget attribution      ║ Kernel defaults 300 / 2000. The 600/4000 pair is ║ 26-07-27 ║
║                                ║ RED HAT's, NOT ESnet's — ESnet recommends the    ║          ║
║                                ║ defaults. Both gate on softnet column 3,         ║          ║
║                                ║ measured 0 by T0-5                               ║          ║
║ nftables                       ║ NO UPSTREAM RULE either way. Gentoo uses the     ║ 26-07-27 ║
║ invalid-before-loopback        ║ profile's order; nftables.org and ArchWiki put   ║          ║
║                                ║ loopback first. KEEP                             ║          ║
║ NM vs resolved DNS precedence  ║ systemd #33973 closed-completed — per-link DHCP  ║ 26-09-27 ║
║                                ║ DNS outranks global DNS=. Domains=~. is NOT the  ║          ║
║                                ║ fix (#33579, still OPEN). The host pins nothing, ║          ║
║                                ║ so the problem has no surface here               ║          ║
║ resolv.conf mode on this host  ║ FOREIGN (T0-8) — not resolved's stub, so the     ║ T0-8     ║
║                                ║ managed drop-in binds only resolved-routed       ║          ║
║                                ║ queries. Low impact, no edit                     ║          ║
║ MES firmware timeline (gfx1151 ║ 2025-11-19 update -> 2025-12-01 REVERT ->        ║ 26-09-27 ║
║ hang)                          ║ 2026-02-25 re-land (=0x86) -> 2026-05-07 update  ║          ║
║                                ║ -> 2026-08-10 update -> 2026-09-11 update, THE   ║          ║
║                                ║ HEAD NOW (first tag 20260916; CachyOS            ║          ║
║                                ║ 1:20260916-1). First tag shipping 0x86 =         ║          ║
║                                ║ 20260309. The bin header version fields read 0x0 ║          ║
║                                ║ — MES version is live-only. UNIT VERIFIED        ║          ║
║                                ║ 2026-08-14: MES 0x91 / KIQ 0x75, package unknown ║          ║
║                                ║ (A4). Advise "newest tag", never a minimum       ║          ║
║ POWERDEVIL_NO_DDCUTIL=1        ║ EXACT variable PowerDevil reads. Not a silent    ║ 26-07-25 ║
║                                ║ no-op                                            ║          ║
║ nmi_watchdog vendor            ║ cachyos-settings 1:1.4.1-1 still sets            ║ 26-09-27 ║
║ interaction                    ║ nmi_watchdog=0 and ships a zram-generator        ║          ║
║                                ║ config. Priority 95 loads after 70 — correct     ║          ║
║                                ║ ORDERING. KEEP the redundancy or the value       ║          ║
║                                ║ depends on a package ry does not own             ║          ║
║ energy_uj readability          ║ MODE 400 on this host (T0-4) — root-only.        ║ T0-4     ║
║                                ║ Post-PLATYPUS kernels restrict RAPL              ║          ║
║                                ║ deliberately; re-opening it re-opens the side    ║          ║
║                                ║ channel                                          ║          ║
║ RTL8127 in r8169               ║ present in mainline r8169_main.c; first landed   ║ 26-07-27 ║
║                                ║ v6.16                                            ║          ║
║ ROCm #6165                     ║ CLOSED (an earlier pass said open)               ║ 26-07-25 ║
║ fish set -l block scoping      ║ documented and stable — erased when the block    ║ 26-07-25 ║
║                                ║ ends; dates to fish 3.3, well below the 3.6      ║          ║
║                                ║ floor                                            ║          ║
║ gfx11 pipe1 (Linux 7.3)        ║ ENABLED for IP 11.0.x / 11.5.x / 11.7.x when     ║ 26-09-27 ║
║                                ║ rs64_enable is false (gfx_v11_0.c at rc4, 11.5.1 ║          ║
║                                ║ in the case list; rs64_enable comes from the PFP ║          ║
║                                ║ firmware header, dmesg prints "CP RS64 enable"   ║          ║
║                                ║ when true); pipe1 is set up as a high-priority   ║          ║
║                                ║ queue (fec62b5e, 2e216b1e). Basis for G-24       ║          ║
║ dmem-cgroup TTM eviction       ║ MERGED for 7.3 (Vock, Valve). amdgpu registers a ║ 26-09-27 ║
║                                ║ dmem region for VRAM only                        ║          ║
║                                ║ (dmem_cgroup_register_region in                  ║          ║
║                                ║ amdgpu_vram_mgr.c at rc4); amdgpu_gtt_mgr.c has  ║          ║
║                                ║ ZERO cgroup or dmem references at rc4, so        ║          ║
║                                ║ protection covers the carveout, not GTT. systemd ║          ║
║                                ║ native dmem (PR #37079) is still a DRAFT. Basis  ║          ║
║                                ║ for G-25's revert and its reopen trigger         ║          ║
║ AMD RDNA3.5 system             ║ FIRST-PARTY (ROCm docs): keep BIOS VRAM small    ║ 26-09-05 ║
║ optimization                   ║ (0.5 GB example), raise ttm.pages_limit via      ║          ║
║                                ║ /etc/modprobe.d/ttm.conf, amd-ttm helper in      ║          ║
║                                ║ amd-debug-tools; GTT default ~50 % of RAM. Its   ║          ║
║                                ║ GTT-backed-VRAM clause cites 759e764, which is   ║          ║
║                                ║ amdkfd (compute), not the graphics path.         ║          ║
║                                ║ Declined by owner decision (G-2)                 ║          ║
║ Mesa release line              ║ 26.2.3 is the newest point release (relnotes     ║ 26-09-27 ║
║                                ║ index); main is 26.3.0-devel; CachyOS packages   ║          ║
║                                ║ 3:26.2.3-1                                       ║          ║
║ module-param permissions of    ║ usbcore.autosuspend int 0644 ·                   ║ 26-09-05 ║
║ managed tokens                 ║ nvme_core.default_ps_max_latency_us ulong 0644 · ║          ║
║                                ║ zswap.enabled cb 0644 · btusb.enable_autosuspend ║          ║
║                                ║ bool 0644 · mt7925e.disable_aspm bool 0644 ·     ║          ║
║                                ║ pcie_aspm.policy 0644 (bracketed list) ·         ║          ║
║                                ║ ipv6.disable int 0444 · processor.max_cstate     ║          ║
║                                ║ uint 0400. All seven readable ones are asserted  ║          ║
║                                ║ since 7.198.0                                    ║          ║
║ linux-cachyos vs mirror        ║ PKGBUILD master and the x86_64_v4 mirror both    ║ 26-09-27 ║
║                                ║ read 7.2.8-1; the generic x86_64 listing served  ║          ║
║                                ║ 7.2.7-1. Quote the PKGBUILD as intent and the    ║          ║
║                                ║ mirror as what a -Syu delivers                   ║          ║
║ Arch mkinitcpio default HOOKS  ║ mkinitcpio 42-1 (core) ships HOOKS=(base systemd ║ 26-09-27 ║
║                                ║ autodetect microcode modconf kms keyboard        ║          ║
║                                ║ sd-vconsole block filesystems fsck) — identical  ║          ║
║                                ║ to MKINITCPIO_HOOKS, as 41.1 was                 ║          ║
```

**Known-stale sources — do not cite:** `wireless.docs.kernel.org` for `pcie_aspm` semantics
(pre-6.9 text; Helgaas's v6.9 fix, commit 2e0239d47d75, is the correction); kernelconfig.io for
Kconfig introduction versions; any source attributing the 600/4000 netdev pairing to ESnet; any
pre-4.18 GTK page for the `GSK_RENDERER` value set; **any 7.2-era text that reads
`/sys/devices/system/cpu/amd_pstate/dynamic_epp` on a 7.3 kernel**; kernel-parameters.txt at 7.3
for `amd_dynamic_epp=` (the code dropped it, the doc lags at rc4); MangoHud's README and man
page for `MANGOHUD_DLSYM` (no reader at 0.8.4); `70-cachyos-settings.conf` alone for the live
swappiness (`30-zram.rules` overrides it); and any statement that the 2026-05-07 or 2026-08-10
GC 11.5.1 commit is the MES head.

---

## 5. Corrections this rebase makes

Binding. Do not re-raise anything this list withdraws. The previous edition's corrections stand
except where explicitly reversed here.

1. **The pin is the 7.219.0 PAIR, and it moved values.** Thirteen of seventeen bodies changed,
   Sigma is **5,599 B**, `KERNEL_PARAMS` is **15** (net: `nowatchdog` in, `ttm.pages_limit` in
   and out), `ENV_VARS` is **11**, ry-verify's `_RY_ARGPARSE_SPEC` is **6**, and the tripwires
   are still 20 install / 18 verify. Harness cuts are **L3350 / L3010**; the census is **209 /
   232**.
2. **"No performance value has changed since 7.130.0" is withdrawn.** The governor moved at
   7.204.0, 7.211.0 and 7.217.0 and reads `powersave` at this pin; EPP, DPM and the driver held.
   A brief that quotes governor `performance` as shipped is stale.
3. **The performance-governor framing no longer describes the shipped state.** Under `powersave`
   the CPPC floor is `scaling_min_freq`, EPP writes are live, and the udev EPP write is the
   operative control. "The udev EPP write is a redundant no-op" remains true only of the
   performance governor.
4. **`dynamic` EPP is reachable on 7.3 under the shipped governor.** The previous edition said
   the governor made it unreachable; that was true only while the governor was `performance`. It
   stays excluded from `_RY_EPP_LEVELS` by standing rule, and udev pins `performance`
   regardless.
5. **Two readings of the kernel source were wrong last edition.** The EPP string set is **six at
   v7.2 and seven at 7.3** — `custom` (raw values, -EINVAL as a written string) was always in
   it, and "six at rc1" missed it. And the performance-policy floor is `min(nominal_perf,
   max_limit_perf)` at **v7.2**; `bios_min_perf ?: nominal_perf` is 7.3-rc1+ code, not "v7.2 and
   rc1".
6. **The live swappiness is 150, not 100.** cachyos-settings' `30-zram.rules` sets
   `vm.swappiness=150` when zram0 initializes, overriding its own sysctl file. G-3's residue is
   150 against 180, and the same rule writes `N` to zswap, closing T4-1's fallback zswap window
   at zram init.
7. **The display has no VRR.** It is a fixed 60 Hz 3440x1440 panel (BenQ PD3420Q) without
   adaptive sync. Every VRR-premised line of the previous edition — "judge it together with VRR"
   (G-7), "VRR enabled at the display level" (§3c) — is withdrawn; the frame for §3 is a stable
   60 with V-Sync (G-18).
8. **T1-5 and T2-7 are closed by the artifact (7.198.0).** The HUD is asserted directive by
   directive, all nineteen; the module-parameter readback covers all seven sysfs-readable
   tokens, and `nowatchdog` reads back through `kernel.watchdog` since 7.204.0. "Four readable
   tokens are unasserted" is withdrawn.
9. **`MANGOHUD_DLSYM=1` ships and does nothing on MangoHud 0.8.4.** G-10's premise — that the
   OpenGL path needs the variable — is withdrawn; dlsym hooking is the default and the reader is
   commented out. The OpenGL HUD needs the `mangohud` wrapper, because `MANGOHUD=1` is
   Vulkan-only.
10. **The wlan0 daily drop is not something a cable removes.** It is the router and modem's
    scheduled 04:05 reboot, closed as intentional on 2026-08-18. G-8 keeps its latency argument
    and loses the drop argument.
11. **The MES head moved again:** a 2026-09-11 GC 11.5.1 update, first in tag 20260916 (CachyOS
    1:20260916-1). A4 records the live version against that package, not 20260810.
12. **The OK count moved and is VOID again.** The 7.203.0 deploy measured **295 OK (211 static +
    84 runtime)** on 2026-09-17 — "the host is at 7.165.0" is withdrawn — but 7.219.0 is sixteen
    minor versions later: `ENV_VARS` +2, `KERNEL_PARAMS` net −1 with the `ttm` readback gone,
    and the governor expectation flipped. Re-baseline after the next deploy (§8g, A3).
13. **"clock-floor" no longer exists in either script.** 7.211.0 rewrote the udev comment to
    interpolate the level ("GPU performance level high (gfx1151)"), so the previous edition's
    instruction not to edit that phrase is void. The GPU comment of record is now the global's:
    "high pins clocks, gating stays active".
14. **§9's census is 69, and the report layer is not verify surface.** `_vrkm` is six subs
    (`_vrkm_param_assert` joined at 7.198.0). The 57 `_rpt_*` functions render the run's own
    JSONL into HTML and assert nothing — never count them as checks.
15. **G-2, G-11 and G-25 are closed by the owner, not open.** The 32 GiB carveout (2026-09-06),
    the `ttm.pages_limit` drop (7.217.0), the THP decision (2026-09-25) and the booster revert
    (7.200.0) are recorded decisions; reopen only by name or, for G-25, on its kernel trigger.
16. **The previous edition's "install-side call tokens inside ry-verify" warning is void.** At
    7.219.0 ry-verify contains no `_post_*` body and no `_run` call; the install-side names left
    in it are fix hints in message strings and the `--help` pointer to ry-install (§9).
17. **Upstream moved and the brief moved with it:** mainline 7.3.0-rc4, stable 7.2.8,
    linux-cachyos 7.2.8-1, Mesa 26.2.3 (CachyOS 3:26.2.3-1), gamescope 3.16.30-1,
    cachyos-settings 1:1.4.1-1, linux-firmware 20260916. proton-cachyos, MangoHud 0.8.4 and both
    tracked issues are unchanged; systemd PR #37079 is still a draft.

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
   nor closes the window. The gate withholds the mask whenever the ruleset cannot be confirmed
   (a WARN since 7.203.0); the residual is confined to a host where ufw is installed *and*
   active.
7. **sdboot-manage drop-in override path** — a packaged drop-in can replace `LINUX_OPTIONS`
   entirely. WARN-only (T4-3 / T4-5).
8. **No sleep path** — all five sleep/suspend/hibernate targets masked, so an always-on box
   never gets the "locked on resume" checkpoint. Deliberate.
9. **RAPL stays restricted.** `energy_uj` is mode 400 and the permission drop-in is declined
   (T2-3) — a posture *win*, and doubly moot now that MangoHud sources `cpu_power` from the APU
   metric.
10. **UMIP restored** — `clearcpuid=umip` removed at 7.160.0. The descriptor-table base leak is
    closed and the kernel is untainted.
11. **The user files have no backup at all.** 7.176.0 removed the `.ry.orig` preserve, so
    `10-environment.conf` and `MangoHud.conf` are overwritten wholesale on every deploy with
    nothing retained. A **data-loss** exposure rather than an attack surface — and the reason
    G-9's logging block must not be hand-added to the managed file.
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

**Default-deny-inbound ships and is net positive.** Residual notes: `flush ruleset` blast radius
against docker/libvirt/podman; no ICMP or new-connection rate limit (trusted-LAN assumption —
state it).

---

## 7. Verify block

All commands are reads unless marked. **Every command is self-resolving — no token needs manual
substitution.** A fence that requires the operator to fill in a device node or a path gets
pasted verbatim and fails; that has happened twice.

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
test -e /sys/devices/system/cpu/amd_pstate/dynamic_epp; and cat /sys/devices/system/cpu/amd_pstate/dynamic_epp   # <= 7.2: disabled
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_available_preferences   # powersave on 7.3: all seven listed; never SELECTED
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference   # performance — udev-pinned, never dynamic
grep -c 'amd_dynamic_epp' /proc/cmdline                        # expect 0 — never set; a no-op on 7.3 anyway

# T0-7  backup inventory. .ry.bak lives OUTSIDE the destination tree since 7.176.0
ls -l ~/ry-install/backups/                                    # zero copies at the 7.203.0 deploy — INFO, not FAIL
find /etc /boot -maxdepth 3 -name '*.ry.orig' 2>/dev/null      # 95-ry-overrides.conf.ry.orig: a stray; rm clears its INFO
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
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor                # powersave (performance on a 7.203.0 host)
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference   # performance — the live control under powersave
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_min_freq                # the CPPC floor under powersave (policy->min)
cat /sys/devices/system/cpu/amd_pstate/status                            # active
cat /sys/devices/system/cpu/amd_pstate/prefcore                          # enabled
cat /sys/devices/system/cpu/cpufreq/boost                                # 1
cat /sys/class/drm/card*/device/power_dpm_force_performance_level        # high
cat /sys/block/nvme*n*/queue/scheduler                                   # [none] on every NVMe
```

**Module-parameter readback (T2-7 closed at 7.198.0). All seven are what `_vrkm_module_params`
asserts through `_vrkm_param_assert`, plus `nowatchdog` through `kernel.watchdog`:**

```fish
cat /sys/module/usbcore/parameters/autosuspend                 # -1            asserted (int, exact)
cat /sys/module/nvme_core/parameters/default_ps_max_latency_us # 0             asserted (int, exact)
cat /sys/module/zswap/parameters/enabled                       # N             asserted (bool, Y/N tolerant)
cat /sys/module/btusb/parameters/enable_autosuspend            # N             asserted (bool) since 7.198.0
cat /sys/module/mt7925e/parameters/disable_aspm                # Y             asserted (bool) since 7.198.0
cat /sys/module/pcie_aspm/parameters/policy                    # [performance] asserted (bracket match) since 7.198.0
cat /sys/module/ipv6/parameters/disable                        # 1             asserted (int, exact) since 7.198.0
cat /proc/sys/kernel/watchdog                                  # 0             nowatchdog, asserted since 7.204.0
stat -c '%a' /sys/module/processor/parameters/max_cstate       # 400 — root-only, correctly outside the loop
```

**Gaming measurement (§3d). Frame the run with power first, then A/B one variable — on a title
that misses 60:**

```fish
# G-1  power frame. 85 W sustained means the box is power-bound
sudo turbostat --quiet --show PkgWatt,CorWatt,GFXWatt,Busy%,Bzy_MHz,PkgTmp --interval 10 --num_iterations 60

# G-2  memory budget while a title runs. Read gtt WITH vram — vram is the carveout only
cat /sys/class/drm/card*/device/mem_info_vram_total /sys/class/drm/card*/device/mem_info_vram_used
cat /sys/class/drm/card*/device/mem_info_gtt_total  /sys/class/drm/card*/device/mem_info_gtt_used
cat /sys/module/ttm/parameters/pages_limit                     # 20971520 on a 7.203.0 host; the kernel default after a 7.219.0 deploy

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

# G-14  installed Proton builds (A2). Compare against 11.0-20260703
pacman -Q 2>/dev/null | grep -i proton
ls -1 ~/.steam/root/compatibilitytools.d 2>/dev/null

# G-21  has epp_boost landed in the running kernel? Expect ABSENT
ls /sys/module/amd_pstate/parameters/ 2>/dev/null               # no epp_boost entry expected

# G-23  is the CPPC floor attribute present at all? 0 => the row retires; 1 => read §3b before touching it
ls /sys/devices/system/cpu/cpu0/cpufreq/ | grep -c 'amd_pstate_floor_freq'

# G-24  second gfx pipe (Linux 7.3). RS64 firmware would make pipe1 unavailable
uname -r; sudo dmesg | grep -c 'CP RS64 enable'                # 7.3.x AND 0 => pipe1 applies to this APU
sudo ls /sys/kernel/debug/dri/*/ 2>/dev/null | grep -c 'amdgpu_ring_gfx_0\.1\.'   # >= 1 once pipe1 is live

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
grep -c 'ttm\.pages_limit\|tsc=reliable\|8250\|preempt=\|mitigations=\|transparent_hugepage=' /proc/cmdline   # 0 after a 7.219.0 deploy
awk '{print NF}' /proc/cmdline                        # 17 = 15 managed + rw + root=UUID
find /sys/kernel/iommu_groups -mindepth 1 -maxdepth 1 -type d | wc -l   # NON-zero — IOMMU on
sudo dmesg | grep 'Default domain type'               # Passthrough (set via kernel command line)
sudo journalctl -k -b 0 | grep -i 'unknown option\|invalid parameter'   # expect EMPTY — see below
```

**The last line is what `_vrk_param_rejects` automates.** It greps the boot ring buffer for
parser complaints and matches them against `$KERNEL_PARAMS` in two tiers: FAIL when a complaint
names a managed **key**, WARN when it only quotes a managed **value**. The two-tier match exists
because the kernel often names the value alone — `AMD-Vi: Unknown option - 'on'` contains no
`amd_iommu` at all. That is the exact line that used to prove `amd_iommu=on` inert, and it is
the reason a key-only matcher would have missed it.

**Boot chain:**

```fish
ls /usr/lib/sdboot-manage.conf.d /etc/sdboot-manage.conf.d 2>/dev/null   # expect: absent or empty
grep -rc 'LINUX_OPTIONS' /etc/sdboot-manage.conf.d 2>/dev/null           # any hit outranks the conf
grep -h '^options' /boot/loader/entries/*.conf | grep -v fallback        # 15 tokens + rw + root
grep -h '^options' /boot/loader/entries/*fallback*.conf                  # "quiet" only — T4-1
grep '^COMPRESSION' /etc/mkinitcpio.conf                                 # zstd and (-3)
df -h /boot                                                              # the gate T4-2 never ran
bootctl status | grep -i 'default\|timeout\|entry'
systemd-analyze blame | grep -i fsck                                     # T3-3's cost, per boot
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
sudo nft list chain inet filter input | grep -c 'echo-request'   # 2 — IPv4 AND ICMPv6 lines: why the live assert cannot fail (T2-8)
sudo nft list chain inet filter input | grep -c 'icmp type {'    # 1 — the IPv4 rule alone, what a fixed assert would match
systemctl is-enabled ufw.service        # masked — NOT "not installed"
systemctl is-enabled sleep.target suspend.target hibernate.target \
                     hybrid-sleep.target suspend-then-hibernate.target   # masked x5
systemctl list-unit-files --state=masked,masked-runtime --no-legend --plain  # compare vs MASK 11
systemctl is-enabled avahi-daemon.service avahi-daemon.socket bluetooth.service
systemctl --user --failed --plain --no-legend          # empty
stat -c '%a %U:%G %n' /etc/NetworkManager/system-connections/*   # 0600 root:root
```

**Userspace / HUD:**

```fish
lsmod | grep -c '^amdxdna'                                # >= 1 — the NPU driver loads now
grep -c '^blacklist' /etc/modprobe.d/60-ry-modules.conf   # 0 — comment-only, BLACKLIST false
ls /etc/modprobe.d/60-ry-*.conf                           # ONLY 60-ry-modules.conf
ls -l /dev/ntsync                                         # present (assert-only)
vulkaninfo | grep -i 'driverName\|deviceName'             # RADV / Radeon 8060S, no ICD pin
grep -c '^[A-Z]' ~/.config/environment.d/10-environment.conf   # 11 variables since 7.212.1
grep -c '^RADV_PERFTEST=nggc,nircache$\|^MANGOHUD_DLSYM=1$' ~/.config/environment.d/10-environment.conf   # 2 — G-6, G-10
grep -c '^GSK_RENDERER=gl' ~/.config/environment.d/10-environment.conf   # 1 — ngl -> gl
grep -c 'FSR4\|PROTON_FSR4' ~/.config/environment.d/10-environment.conf  # 0 — none ship
command -q gtk4-demo; and GSK_RENDERER=help gtk4-demo 2>&1 | head -n 12   # accepted value set
grep -c '^cpu_stats' ~/.config/MangoHud/MangoHud.conf     # 1 — ACTIVE since 7.195.0 (T1-1)
grep -c '^cpu_temp' ~/.config/MangoHud/MangoHud.conf      # 0 — still commented (MangoHud #1794)
grep -c '^[a-z]' ~/.config/MangoHud/MangoHud.conf         # 19 active directives, all asserted since 7.198.0
```

**Version and drift, both scripts:**

```fish
./ry-install.fish --version; ./ry-verify.fish --version   # MUST match — lockstep
./ry-verify.fish            # full run; record the OK count as the new baseline (A3)
./ry-verify.fish --report   # the same checks plus a 0600 HTML report beside the JSONL; exit 1 if it cannot be written
./ry-verify.fish --check    # silent; exit 0 clean, 10 drift
```

**`grep -c` exits 1 with no output on zero matches.** Read every zero-hit assertion above as
"exit 1 or `0`", not as a failure. `rg` is equivalent for these, but sandbox rg 14.1.0 carries a
false-negative bug — re-confirm zero-hit results with `grep` or `python3`.

**An added `ENV_VARS` member is absent from a LIVE session, and a removed one persists.**
`systemd --user` neither imports nor drops a variable retroactively: after 7.219.0 is deployed
over the 7.203.0 host, a session started before the deploy lacks `MANGOHUD_DLSYM` and
`RADV_PERFTEST` until the next login — ry-verify WARNs NOT SET and, since 7.211.0, names
`systemctl --user daemon-reload` in the hint. Both directions are §8f Tier-3 — a
session-lifetime question, never drift.

---

## 8. Reference data

All values live-evaluated from the 7.219.0 scripts — **both of them**, with every shared value
cross-checked for equality. **No line numbers appear in this edition except the two harness cuts
in §10, and those are located, not addresses.** Locate a symbol.

### 8a. Count oracle — 21 keys, asserted by two `_ir_validate_counts` tables

The oracle is two lists. `ry-install.fish` carries **20** tripwire literals and `ry-verify.fish`
carries **18**; the union is 21 keys, and the asymmetry is by design — each script asserts only
what it actually owns.

```
║ KEY                            ║ COUNT ║ INSTALL ║ VERIFY ║
║────────────────────────────────║───────║─────────║────────║
║ KERNEL_PARAMS                  ║ 15    ║ yes     ║ yes    ║
║ MKINITCPIO_HOOKS               ║ 11    ║ yes     ║ yes    ║
║ MKINITCPIO_MODULES             ║ 1     ║ yes     ║ yes    ║
║ MKINITCPIO_COMPRESSION_OPTIONS ║ 1     ║ yes     ║ yes    ║
║ LOGIND_IGNORE_KEYS             ║ 8     ║ yes     ║ yes    ║
║ ENV_VARS                       ║ 11    ║ yes     ║ yes    ║
║ SYSCTL_VALUES                  ║ 9     ║ yes     ║ yes    ║
║ PKGS_ADD                       ║ 17    ║ yes     ║ yes    ║
║ PKGS_DEL                       ║ 9     ║ yes     ║ yes    ║
║ MASK                           ║ 11    ║ yes     ║ yes    ║
║ EXPECTED_SERVICES              ║ 5     ║ yes     ║ yes    ║
║ EXPECTED_VULKAN_PKGS           ║ 2     ║ no      ║ yes    ║
║ _RY_PKG_MANAGED_SERVICES       ║ 1     ║ yes     ║ no     ║
║ _RY_POST_HOOKS                 ║ 17    ║ yes     ║ no     ║
║ _RY_PHASE_NAMES                ║ 6     ║ yes     ║ no     ║
║ _RY_BOOT_CRITICAL_DSTS         ║ 4     ║ yes     ║ yes    ║
║ _RY_BACKUP_TARGETS             ║ 4     ║ yes     ║ yes    ║
║ _RY_TMPDIR_GLOBS               ║ 6 / 2 ║ yes     ║ yes    ║
║ SYSTEM_DESTINATIONS            ║ 15    ║ yes     ║ yes    ║
║ USER_DESTINATIONS              ║ 2     ║ yes     ║ yes    ║
║ _RY_ARGPARSE_SPEC              ║ 3 / 6 ║ yes     ║ yes    ║
```

**Two globals legitimately differ across the pair and are declared exceptions:**
`_RY_ARGPARSE_SPEC` (install `h/help v/version install-file=+`; verify
`--exclusive=verify,check,report h/help v/version verify check report`) and `_RY_TMPDIR_GLOBS`.
Anything else diverging is a lockstep failure, not a variation.

**Three keys moved this rebase and every literal moved with them:** `KERNEL_PARAMS` 14 → 15,
`ENV_VARS` 9 → 11, ry-verify's `_RY_ARGPARSE_SPEC` 5 → 6 (`report`). The `KERNEL_PARAMS` path
was 14 → 15 → 16 → 15 across 7.199.0, 7.204.0 and 7.217.0, and `PKGS_ADD` went 17 → 19 → 17 and
ended where it started — two more round trips a count comparison cannot see. **Count parity is
evidence of nothing.** Only the embedded bodies (§8e) catch every class.

`_RY_EPP_LEVELS` (5) and `_RY_DPM_LEVELS` (9) are deliberately not in either oracle — both are
value-bearing, not count invariants. Managed files = 17 (15 system + 2 user), recomputed at
load; a mismatch refuses with exit 3. **Count these by live fish eval, never by text parsing.**

**Standing check, earned the hard way:** every array-count change diffs the
`_ir_validate_counts` literals explicitly — **now in both scripts** — and every certification
runs that function **unshadowed with stderr visible**. 7.162.0 shipped a `KERNEL_PARAMS:14`
literal after the count moved to 15 and every run refused rc 3 until 7.162.1; the certifying
battery missed it because its harness sourced with `2>/dev/null`, which swallows `_err_loud`.
**The split doubles the exposure**: a count change now needs two literal edits, and a
half-applied edit produces a working installer and a refusing verifier.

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
║ BLACKLIST_AMDXDNA       ║ false          ║ boolean; false + amd_iommu=off was a preflight ║
║                         ║                ║ refusal — now unreachable, the token is gone   ║
```

`_RY_EPP_LEVELS`: `default performance balance_performance balance_power power` — five; the
kernel's string set is six at v7.2 (with `custom`) and seven at 7.3 (with `dynamic`), and the
profile adds neither (T5). `_RY_DPM_LEVELS` (9): `auto low high manual profile_standard
profile_min_sclk profile_min_mclk profile_peak perf_determinism`. Domain validation lives in
`_ir_validate_keys` **in both scripts**, with wording that differs on purpose ("refuse to
deploy" vs "refuse to run"). Re-probed at 7.219.0: shipped values rc 0 on both sides, five
install / three verify validators silent. **`_err_loud` exits rather than returns** — run each
negative case in its own subprocess.

**Globals present on one side only, by design:** `EXPECTED_SCALING_DRIVER` and
`EXPECTED_VULKAN_PKGS` (verify); `BOOT_SPACE_CRIT`/`BOOT_SPACE_WARN` and
`ROOT_AVAIL_CRIT`/`ROOT_AVAIL_WARN` (install thresholds), plus each script's own exit constants
(`EXIT_DRIFT` verify-only; `EXIT_BOOT_CRIT`, `EXIT_LOCK`, `EXIT_RUN_TMPFAIL` and
`EXIT_RUN_MISUSE` install-only) and runtime state. 78 top-level globals are shared. A parity
check that expects every global on both sides reports these as false failures.

**A full perf-value change touches 15 sites at this pin, down from 17. Enumerate all of them in
any TUNE.** The four udev-comment sites (two per script) left the list at 7.211.0 when the
comments began interpolating the values; two README sites joined, because ry-install's Service
Keys prose and Gaming Stack bullet now restate the governor.

```
║ #    ║ FILE                 ║ CARRIES                                                  ║
║──────║──────────────────────║──────────────────────────────────────────────────────────║
║ 1-2  ║ both scripts         ║ set -g CPUPOWER_GOVERNOR powersave + its value-specific  ║
║      ║                      ║ comment "CPPC floor at min; EPP performance steers the   ║
║      ║                      ║ firmware"                                                ║
║ 3-4  ║ both scripts         ║ set -g GPU_DPM_LEVEL high + its value-specific comment   ║
║      ║                      ║ "gfx1151 dpm; high pins clocks, gating stays active"     ║
║ 5-6  ║ both scripts         ║ set -g EPP_PREFERENCE performance (line also holds       ║
║      ║                      ║ _RY_EPP_LEVELS; its comment is value-neutral)            ║
║ 7    ║ ry-install README    ║ Managed Files row: cpupower-service.conf, governor       ║
║      ║                      ║ (`powersave`)                                            ║
║ 8    ║ ry-install README    ║ Managed Files row: 99-ry-perf.rules, GPU DPM level       ║
║      ║                      ║ `high`                                                   ║
║ 9    ║ ry-install README    ║ Service Keys row: CPUPOWER_GOVERNOR | powersave          ║
║ 10   ║ ry-install README    ║ Service Keys row: GPU_DPM_LEVEL | high                   ║
║ 11   ║ ry-install README    ║ Service Keys row: EPP_PREFERENCE | performance           ║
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
EPP" as *scope*, and its Verify-only Keys table carries only `EXPECTED_SCALING_DRIVER`
(`amd-pstate-epp`), which tunes nothing. **The previous edition's third NON-site is gone:**
ry-install's README Tuning Notes now restates the governor and EPP once, in its Gaming Stack
`game-performance` bullet — site 13. **The rest follows automatically:** the udev generator
interpolates `$EPP_PREFERENCE` and `$GPU_DPM_LEVEL` into its rules and (since 7.211.0) its
comments, and the cpupower generator interpolates `$CPUPOWER_GOVERNOR`; on the verify side
`_vss_udev` greps the interpolated values, `_verify_static_system` greps
`GOVERNOR='$CPUPOWER_GOVERNOR'` inline, and `_vrk_gpu_state` and `_vrk_cpu_state` compare sysfs
against the globals. Verify by re-rendering, not by reading lines.

**Grep traps:** `powersave` sits on 4 lines in each script (5 occurrences in ry-verify), and
only the governor global is in scope — the rest is `NM_WIFI_POWERSAVE` plumbing.
`balance_performance` has exactly 1 hit per script, the surviving `_RY_EPP_LEVELS` member.
**"clock-floor" has 0 hits in both scripts since 7.211.0** — the previous edition's do-not-edit
instruction is void. `grep -ci 'audit\|spec'` reports false hits from `_RY_ARGPARSE_SPEC`,
"inspect" and ry-verify's README calling the tool a "standalone audit"; references to this brief
are **0** in all shipped files.

**Measured deltas from the last perf change** (7.217.0, governor performance → powersave):
cpupower **126 → 124 B (−2)**, value substitution only; nothing else moved with it. The same
release's other two edits were a −50 B `KERNEL_PARAMS` drop (a 24-character token, emitted
twice) and a +9 B `RADV_PERFTEST` extension. **The 17-file total is now 5,599 B**; predict
against that figure and against an unchanged **611 B** udev body. **On a re-apply use verbatim
strings — never paraphrase edit wording from memory. The acceptance test is reproducing the
predicted SHAs, not a passing functional battery.**

### 8c. Configured values

**KERNEL_PARAMS (15, sorted as emitted):** `amd_pstate=active` `btusb.enable_autosuspend=n`
`fsck.mode=force` `fsck.repair=yes` `iommu=pt` `ipv6.disable=1` `mt7925e.disable_aspm=1`
**`nowatchdog`** `nvme_core.default_ps_max_latency_us=0` `pcie_aspm.policy=performance`
`processor.max_cstate=1` `quiet` `split_lock_detect=off` `usbcore.autosuspend=-1`
`zswap.enabled=0`. Emitted cmdline = these 15 plus `rw` and `root=UUID=` — **seventeen fields.**
`ttm.pages_limit=20971520` is gone (7.217.0), `amd_iommu=on` is gone (T3-5), and `fsck.mode`
reads `force` (T3-3).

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
║ amd_dynamic_epp= (never set)        ║ YES — doc lag at 7.3     ║ amd-pstate.c        ║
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

**ENV_VARS (11, `~/.config/environment.d/10-environment.conf`, 0600):** `DXVK_LOG_LEVEL=none`
**`GSK_RENDERER=gl`** `MANGOHUD=1` **`MANGOHUD_DLSYM=1`** `MESA_SHADER_CACHE_MAX_SIZE=16G`
`POWERDEVIL_NO_DDCUTIL=1` `PROTON_LOCAL_SHADER_CACHE=1` **`RADV_PERFTEST=nggc,nircache`**
`VKD3D_DEBUG=none` `VKD3D_SHADER_DEBUG=none` `WINEDEBUG=-all`. The two additions are 7.212.1's
(`nircache` joined at 7.217.0): `RADV_PERFTEST` is live in Mesa 26.2.3 (G-6), `MANGOHUD_DLSYM`
has no reader in MangoHud 0.8.4 (G-10). `GSK_RENDERER` changed value at 7.195.0, `ngl` → `gl` —
GTK's documented renderer set at library version 4.23.3 is
`help|broadway|cairo|opengl|gl|vulkan`, so the shipped value is the current spelling of the same
workaround (GTK4 off its Vulkan renderer, which aborts on gfx1151). **No FSR4 variable ships.**
No drirc, no ttm/amdgpu module params, no ICD pin. `_vre_envvars` and the static user check both
iterate the array, so a member added or removed here needs **no verifier edit**.

**SYSCTL_VALUES (9, `/etc/sysctl.d/95-ry-overrides.conf`, priority 95):**
`kernel.nmi_watchdog=0` `net.core.default_qdisc=fq` `net.ipv4.tcp_congestion_control=bbr`
`net.ipv4.tcp_notsent_lowat=16384` `net.ipv4.tcp_slow_start_after_idle=0`
`vm.compaction_proactiveness=0` `vm.max_map_count=2147483642` `vm.watermark_boost_factor=0`
**`vm.watermark_scale_factor=125`**. Stored `k=v`, emitted `k = v` — normalize whitespace in any
parity check. **At 7.195.0 `vm.swappiness=150` was removed and `vm.watermark_scale_factor=125`
was added; the count did not move.** Both `netdev_budget` keys were removed at 7.157.0; an
absent key leaves the kernel default. **The generator emits ONE header comment and then exactly
one `key = value` line per entry — it does not annotate individual keys and never did.** **Known
non-defect:** in a non-initial network namespace the `net.*` keys fail ENOENT because those
tables are init_net only — a container signature, not a host fault.

**Vendor interaction, re-measured this rebase:** `cachyos-settings 1:1.4.1-1` ships
`/usr/lib/sysctl.d/70-cachyos-settings.conf` with the same **twelve** keys as 1:1.4.0-1 —
`vm.swappiness=100`, `vm.vfs_cache_pressure=50`, `vm.dirty_bytes`, **`vm.page-cluster=0`**,
`vm.dirty_background_bytes`, `vm.dirty_writeback_centisecs`, **`kernel.nmi_watchdog=0`**,
`kernel.unprivileged_userns_clone=1`, `kernel.printk`, `kernel.kptr_restrict=2`,
`net.core.netdev_max_backlog=4096`, `fs.file-max` — and **neither watermark key**. It also ships
`/usr/lib/udev/rules.d/30-zram.rules`: on `ACTION=="change"` for zram0 with `initstate` 1 it
sets **`SYSCTL{vm.swappiness}="150"`** and writes `N` to zswap's `enabled`, so the live
swappiness is 150 and a `sysctl.d` view that says 100 is stale by design. Priority 95 loads
after 70, so the profile's `nmi_watchdog=0` wins a tie it did not need to contest, and its two
watermark keys are genuinely additive. **Do not add `vm.page-cluster` or `vm.swappiness` — the
vendor owns both.**

**MASK (11):** `ananicy-cpp.service` `power-profiles-daemon.service`
`NetworkManager-wait-online.service` `avahi-daemon.service` `avahi-daemon.socket` `ufw.service`
`sleep.target` `suspend.target` `hibernate.target` `hybrid-sleep.target`
`suspend-then-hibernate.target`. **EXPECTED_SERVICES (5):** `fstrim.timer`
`NetworkManager.service` `cpupower.service` `nftables.service` `bluetooth.service`.
**`_RY_PKG_MANAGED_SERVICES` (1, install-only):** `NetworkManager.service` — in both sets; strip
it before isolating the intersection gates.

**PKGS_ADD (17):** nvme-cli, cachyos-gaming-meta, cachyos-gaming-applications,
**cachyos-benchmarker**, lib32-mesa, mkinitcpio-firmware, fd, sd, dust, procs, bottom, htop,
lm_sensors, rtkit, realtime-privileges, nftables, pacman-contrib. **PKGS_DEL (9, `-Rns`,
rdep-aware via pactree):** plymouth, cachyos-plymouth-bootanimation, cachyos-plymouth-theme,
breeze-plymouth, plymouth-kcm, micro, cachyos-micro-settings, cachy-update, kdeconnect. **AUR:
none** — 13 resolve in Arch extra/multilib/core and 4 in `[cachyos]`. Vulkan via chwd,
verify-only: vulkan-radeon + lib32-vulkan-radeon. `cachyos-gaming-meta` is what puts gamescope
and the rest of the gaming stack on the box (G-15), so nothing in §3c needs installing;
`cachyos-benchmarker` is an opt-in bench suite with no service or config surface.

**LOGIND_IGNORE_KEYS (8):** `HandlePowerKey` `HandlePowerKeyLongPress` `HandleSuspendKey`
`HandleSuspendKeyLongPress` `HandleHibernateKey` `HandleHibernateKeyLongPress` `HandleRebootKey`
`HandleRebootKeyLongPress`, emitted as `<key>=ignore`. The 4 uncovered `Handle*` keys are the 3
lid-switch ones plus `HandleSecureAttentionKey` — correctly out of scope for a mini-PC.

**MKINITCPIO:** `MODULES=(amdgpu)` (early KMS); HOOKS (11) base systemd autodetect microcode
modconf kms keyboard sd-vconsole block filesystems fsck — **identical to Arch mkinitcpio's
shipped default at 42-1 (core, re-read 2026-09-27), as it was at 41.1**; COMPRESSION zstd with
`COMPRESSION_OPTIONS=(-3)`; explicit `BINARIES=()` / `FILES=()`. `_vmh_order_checks` enforces
**eleven** HOOKS constraints; a systemd-after-sd-vconsole swap returns **2**, not 1, because
that permutation breaks two ordered pairs.

**Service keys are 15 install / 16 verify, unchanged.** The block is byte-identical across the
pair except for one line: `EXPECTED_SCALING_DRIVER` exists only in ry-verify. Only two keys
reach their destination under their own name (`COUNTRY`; `LOGIND_IGNORE_KEYS` -> 8
`Handle*Key=ignore` lines); the rest are **renamed on the way out**
(`BT_AUTO_ENABLE`->`AutoEnable`, `EPP_PREFERENCE`->udev
`ATTR{cpufreq/energy_performance_preference}`, `CPUPOWER_GOVERNOR`->`GOVERNOR=`,
`RESOLVED_MDNS`->`MulticastDNS=`), **so grepping a generated file for a script variable name
returns nothing.** `EXPECTED_SCALING_DRIVER` writes nothing at all, and
`BLACKLIST_AMDXDNA=false` emits nothing. **The block declares 17 globals install-side and 18
verify-side; `_RY_DPM_LEVELS` and `_RY_EPP_LEVELS` are internal validation arrays with no README
representation — strip them before any parity comparison, and expect 15 / 16 after the strip.**
**The sdboot generator emits `REMOVE_EXISTING=` before `OVERWRITE_EXISTING=` while the README
table follows declaration order; never "fix" the table to emission order.**

### 8d. Generated-file byte anchors

```
║ FILE                                             ║ 7.197.0 ║ 7.219.0 ║ DELTA ║
║──────────────────────────────────────────────────║─────────║─────────║───────║
║ /boot/loader/loader.conf                         ║ 89      ║ 130     ║ +41   ║
║ /etc/kernel/cmdline                              ║ 331     ║ 342     ║ +11   ║
║ /etc/sdboot-manage.conf                          ║ 523     ║ 502     ║ -21   ║
║ /etc/mkinitcpio.conf                             ║ 276     ║ 248     ║ -28   ║
║ /etc/systemd/resolved.conf.d/99-cachyos-resolved ║ 90      ║ 130     ║ +40   ║
║ /etc/systemd/logind.conf.d/99-cachyos-logind     ║ 292     ║ 331     ║ +39   ║
║ NetworkManager-dispatcher.service.d/logging.conf ║ 127     ║ 219     ║ +92   ║
║ /etc/NetworkManager/conf.d/99-cachyos-nm.conf    ║ 186     ║ 254     ║ +68   ║
║ /etc/iw-regdomain                                ║ 88      ║ 88      ║       ║
║ /etc/bluetooth/main.conf                         ║ 147     ║ 147     ║       ║
║ /etc/nftables.conf                               ║ 1,059   ║ 1,038   ║ -21   ║
║ /etc/default/cpupower-service.conf               ║ 115     ║ 124     ║ +9    ║
║ /etc/sysctl.d/95-ry-overrides.conf               ║ 388     ║ 411     ║ +23   ║
║ /etc/udev/rules.d/99-ry-perf.rules               ║ 639     ║ 611     ║ -28   ║
║ /etc/modprobe.d/60-ry-modules.conf               ║ 177     ║ 177     ║       ║
║ ~/.config/environment.d/10-environment.conf      ║ 281     ║ 352     ║ +71   ║
║ ~/.config/MangoHud/MangoHud.conf                 ║ 495     ║ 495     ║       ║
║──────────────────────────────────────────────────║─────────║─────────║───────║
║ TOTAL (17 managed files)                         ║ 5,303   ║ 5,599   ║ +296  ║
```

The udev rule at **611 B** and the **5,599 B** total are the anchors for any perf-value change.
**The cmdline and sdboot rows no longer move together this edition, and the reason is
instructive:** `KERNEL_PARAMS` moved +11 B in each (`nowatchdog`; the `ttm.pages_limit` round
trip nets to zero), while the sdboot header rewrite moved that row −32 B on its own — so a row
that moves alone still means an edit that is not in the array, and here it is the house header.
**A byte-anchor table cannot represent every change** — `/etc/mkinitcpio.conf` once changed
content at a zero byte delta, and header rewrites dominate this column, which is why §8e exists.
**Measure as written files** (`$fn > tmp; stat -c %s`), never `string collect`.

### 8e. Generated bodies — all seventeen, byte-exact

Rendered from the 7.219.0 generators under the §10 harness, **3/3 deterministic**; sorted
per-file manifest sha `13cc3bd1e5875e5b` and deploy-order concatenation sha `cbb4b29f2da14f23`
(both methods pinned in §10 and re-validated this rebase: applied to the 7.197.0 fences they
reproduce `9c3c3ae09133b8c1` and `342893c838f101ab` exactly). **Every body was also rendered
from `ry-verify.fish` and compared: all seventeen are byte-identical across the pair, Sigma
5,599 B on each side.** All seventeen were diffed against the 7.197.0 fences: **thirteen changed
and carry their 7.197.0 size as "was" in the label; four are byte-identical.** Reproduce before
diffing; do not diff against a prior edition's fences without re-rendering.

**`/boot/loader/loader.conf`** (130 B, was 89 B):

```
# ry-install: systemd-boot loader config (managed file, do not edit by hand)
default @saved
timeout 0
console-mode keep
editor no
```

**`/etc/kernel/cmdline`** (342 B, was 331 B):

```
rw root=UUID=12345678-1234-1234-1234-123456789abc amd_pstate=active btusb.enable_autosuspend=n fsck.mode=force fsck.repair=yes iommu=pt ipv6.disable=1 mt7925e.disable_aspm=1 nowatchdog nvme_core.default_ps_max_latency_us=0 pcie_aspm.policy=performance processor.max_cstate=1 quiet split_lock_detect=off usbcore.autosuspend=-1 zswap.enabled=0
```

**`/etc/sdboot-manage.conf`** (502 B, was 523 B):

```
# ry-install: sdboot-manage config (managed file, do not edit by hand)
LINUX_OPTIONS="amd_pstate=active btusb.enable_autosuspend=n fsck.mode=force fsck.repair=yes iommu=pt ipv6.disable=1 mt7925e.disable_aspm=1 nowatchdog nvme_core.default_ps_max_latency_us=0 pcie_aspm.policy=performance processor.max_cstate=1 quiet split_lock_detect=off usbcore.autosuspend=-1 zswap.enabled=0"
LINUX_FALLBACK_OPTIONS="quiet"
DEFAULT_ENTRY="manual"
REMOVE_EXISTING="yes"
OVERWRITE_EXISTING="yes"
REMOVE_OBSOLETE="yes"
```

**`/etc/mkinitcpio.conf`** (248 B, was 276 B):

```
# ry-install: mkinitcpio config (managed file, do not edit by hand)
MODULES=(amdgpu)
BINARIES=()
FILES=()
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block filesystems fsck)
COMPRESSION="zstd"
COMPRESSION_OPTIONS=(-3)
```

**`/etc/systemd/resolved.conf.d/99-cachyos-resolved.conf`** (130 B, was 90 B):

```
# ry-install: systemd-resolved drop-in, link DNS from DHCP (managed file, do not edit by hand)
[Resolve]
MulticastDNS=no
LLMNR=no
```

**`/etc/systemd/logind.conf.d/99-cachyos-logind.conf`** (331 B, was 292 B):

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

**`/etc/systemd/system/NetworkManager-dispatcher.service.d/logging.conf`** (219 B, was 127 B):

```
# ry-install: NetworkManager-dispatcher logging drop-in (managed file, do not edit by hand)
# LogLevelMax drops info-level dispatcher lines (journald-logged; StandardError=null ineffective)
[Service]
LogLevelMax=notice
```

**`/etc/NetworkManager/conf.d/99-cachyos-nm.conf`** (254 B, was 186 B):

```
# ry-install: NetworkManager config, wpa_supplicant backend (managed file, do not edit by hand)
[main]
autoconnect-retries-default=0

[device]
wifi.backend=wpa_supplicant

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

**`/etc/nftables.conf`** (1038 B, was 1059 B):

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

**`/etc/default/cpupower-service.conf`** (124 B, was 115 B):

```
# ry-install: cpupower.service governor, read via EnvironmentFile= (managed file, do not edit by hand)
GOVERNOR='powersave'
```

**`/etc/sysctl.d/95-ry-overrides.conf`** (411 B, was 388 B):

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

**`/etc/udev/rules.d/99-ry-perf.rules`** (611 B, was 639 B):

```
# ry-install: udev performance rules (managed file, do not edit by hand)
# NVMe scheduler none (lowest tail latency; diverges from CachyOS kyber default)
ACTION=="add|change", KERNEL=="nvme[0-9]*n[0-9]*", ENV{DEVTYPE}=="disk", ATTR{queue/scheduler}="none"
# AMD P-State EPP performance (CPPC hint)
ACTION=="add|change", SUBSYSTEM=="cpu", KERNEL=="cpu[0-9]*", ATTR{cpufreq/energy_performance_preference}="performance"
# GPU performance level high (gfx1151)
ACTION=="add", KERNEL=="card[0-9]*", SUBSYSTEM=="drm", ENV{DEVTYPE}=="drm_minor", DRIVERS=="amdgpu", ATTR{device/power_dpm_force_performance_level}="high"
```

**`/etc/modprobe.d/60-ry-modules.conf`** (177 B):

```
# ry-install: module options + blacklist (managed file, do not edit by hand)
# no directives: BLACKLIST_AMDXDNA=false (NPU path); MT7925 ASPM handled on the kernel command line
```

**`~/.config/environment.d/10-environment.conf`** (352 B, was 281 B):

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
VKD3D_DEBUG=none
VKD3D_SHADER_DEBUG=none
WINEDEBUG=-all
```

**`~/.config/MangoHud/MangoHud.conf`** (495 B):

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
text_outline
background_alpha=0.4
```

### 8f. Removal and addition reconciliation — state the tier for any change you recommend

```
║ TIER ║ CLASS                          ║ ON CHANGE                ║ DETECTION                 ║
║──────║────────────────────────────────║──────────────────────────║───────────────────────────║
║ 1    ║ value in a generated file      ║ self-heals on the next   ║ n/a — cannot orphan       ║
║      ║ (KERNEL_PARAMS, ENV_VARS,      ║ deploy; the generator    ║                           ║
║      ║ SYSCTL_VALUES, ...)            ║ rewrites wholesale       ║                           ║
║ 1    ║ ANY tunable, either script     ║ self-heals ONLY if BOTH  ║ a one-sided edit makes    ║
║      ║                                ║ scripts are edited       ║ verify assert a value     ║
║      ║                                ║                          ║ install no longer writes  ║
║ 2    ║ masked unit dropped from MASK  ║ stays masked forever     ║ INFO + MASK_ORPHAN        ║
║ 2    ║ stale 60-ry-*.conf drop-in     ║ stays on disk            ║ WARN + MODPROBE_STALE_    ║
║      ║                                ║                          ║ DROPIN                    ║
║ 2    ║ external sdboot-manage drop-in ║ n/a — never ours         ║ WARN + SDBOOT_DROPIN_     ║
║      ║                                ║                          ║ PRESENT                   ║
║ 3    ║ package dropped from PKGS_ADD  ║ stays installed forever  ║ NOT DETECTED — by         ║
║      ║                                ║                          ║ design (T5)               ║
║ 3    ║ env var dropped from ENV_VARS  ║ stays in a LIVE session  ║ NOT DETECTED — the file   ║
║      ║                                ║ until next login         ║ self-heals, the session   ║
║      ║                                ║                          ║ does not                  ║
║ 3    ║ env var ADDED to ENV_VARS      ║ absent from a LIVE       ║ WARN "NOT SET in          ║
║      ║                                ║ session until next login ║ current session"          ║
║ 3    ║ hand-edit to either USER file  ║ destroyed on the next    ║ NOT DETECTED and NOT      ║
║      ║                                ║ deploy, no backup kept   ║ RECOVERABLE since 7.176.0 ║
║ —    ║ value hardcoded in a generator ║ self-heals like Tier 1   ║ UNASSERTED unless a       ║
║      ║ body with no array behind it   ║                          ║ _chk_grep is written by   ║
║      ║                                ║                          ║ hand — the T2-6 shape     ║
```

Tier 2 is reportable but never self-healing and never sets DRIFT — the operator must act by
hand. Tier 3 is invisible in both directions, and **this rebase exercised both**: 7.212.1 and
7.217.0 *added* `MANGOHUD_DLSYM`, `RADV_PERFTEST` and then `nircache` (present in the file at
deploy, in the session only at the next login), and 7.200.0 *dropped* two packages that stayed
installed until removed by hand. Nothing detects either and nothing should. **The user-file row
is the sharpest of the four** — the `.ry.orig` preserve that used to soften it was removed at
7.176.0. **The last row lost its best example at 7.198.0:** the HUD directives are literals with
no array behind them, and they now carry one `_chk_grep` each — which is also why a HUD edit is
a three-place edit (G-9).

### 8g. Gates, exits, backups

- **Preflight validator chain, called from `_init_runtime`: five deep in ry-install, three in
  ry-verify.** `_ir_validate_counts` (20 / 18 tripwires) -> `_ir_validate_keys` (domains and
  charsets; the nftables<->`ipv6.disable` coupling is a WARN) -> `_ir_validate_sets` ->
  `_ir_validate_post_hooks` **(install only — ry-verify has no post-hook table to mirror)** ->
  `_ir_validate_change_keys` **(install only, since 7.197.0: the three change-key literals that
  trigger a resolved restart, a NetworkManager restart and the PowerDevil re-apply must each be
  a managed destination, else `_err_loud` + exit 3)**. All re-probed at 7.219.0 on both
  extracted archives, unshadowed, stderr visible: **rc 0, silent.** **There is no
  `_ry_validate_keys`, `_ry_validate_counts` or `_ry_validate_post_hooks`** — those names return
  rc 127, which looks like a signal and is only an unknown command. Real siblings, and their
  homes: `_ry_validate_mkinitcpio_hooks` (both), `_ry_validate_mkinitcpio_modules`,
  `_rvc_dispatch`, `_ry_validate_configs` (install only).
- **`_ir_validate_sets` refuses three intersections**, each `_err_loud` + exit 3:
  `PKGS_ADD ∩ PKGS_DEL`, `EXPECTED_SERVICES ∩ MASK`, `_RY_PKG_MANAGED_SERVICES ∩ MASK`. All
  three shipped intersections are empty; the third is normally shadowed by the second — a
  forward guard, not a defect. A fourth (`EXPECTED_VULKAN_PKGS ∩ PKGS_DEL`) is deliberately
  uncovered. **Any recommendation that adds a package or unit must be checked against all
  three — a contradiction is a hard deploy refusal, not a silent misbehavior.**
- **The `BLACKLIST_AMDXDNA=false` + `amd_iommu=off` refusal is now unreachable.** It was
  one-directional by design and the token it keyed on left the array at 7.164.0. Do not cite it
  as a live gate; do not remove it either — it is the guard that makes a re-add safe.
- **Phases (6, install only):** Preflight -> Packages -> Configuration -> Services (fstab ->
  resolved -> pkg-remove -> mask -> enable -> regdom) -> Boot -> Finalize, mirrored 1:1 across
  the array, `_progress`, the orchestrator, the log headers and the README. `_PROG_STEPS`
  derives from the array, so phase order cannot drift. **ry-verify has no phase array** — its
  structure is the eleven-plus-one orchestrator list in §9.
- **Hardware gate (both scripts):** CPU model match on `EXPECTED_CPU_MATCH` = `Ryzen AI Max`;
  sole override `RY_INSTALL_SKIP_HARDWARE_CHECK=1` (`SKIP_HW=1` does nothing); fail-closed on an
  unreadable model; `--verify` and `--report` warn (`contains -- "$MODE" verify report`), deploy
  and `--check` exit 3. Since 7.218.0 an unmanaged `--install-file` exits 2 *before* this gate.
- **Runtime env inputs are exactly three:** `RY_RUN_TIMEOUT` (read by ry-install only),
  `RY_INSTALL_SKIP_HARDWARE_CHECK`, `NO_COLOR`. **Every profile toggle is an embedded scalar set
  unconditionally with `set -g`, so an exported env var of the same name is clobbered — opting
  in means editing the script(s).** `NO_COLOR` needs a non-empty value; `RY_RUN_TIMEOUT=0`
  disables the timeout, and package and boot operations floor at 7200 s.
- **Dependencies are INSTALL-ONLY: 37 hard-required commands** (missing any -> rc 1) **+ 9
  warn-only optional tools** (`bootctl modinfo pgrep tput pkill ping realpath ip kill`), plus a
  `df --output` probe and systemd >= 250 — unchanged at 7.219.0. **`ry-verify.fish` runs no
  dependency phase at all** — it guards every optional tool at its call site and its README says
  so. A brief quoting "37 + 16" is quoting a pre-split figure, and one that attributes a
  dependency gate to ry-verify is attributing it to the wrong script. Profile-installed tools
  (`nft`, `pactree`, `paccache`, `sysctl`, `udevadm`, `bluetoothctl`, `timedatectl`, `ufw`,
  `iw`) are call-site `command -q` guarded and deliberately undeclared — **do not "fix" the
  asymmetry.** Since 7.219.0 the MODULES preflight checks each installed kernel rather than the
  running one, so a kernel upgraded before the run no longer blocks install.
- **Exit model, 14 constants across the pair — 13 declared in ry-install, 10 in ry-verify:** 0
  OK · 1 FAIL · 2 USAGE · 3 PREFLIGHT · 4 BOOT_CRIT (install only) · 5 LOCK (install only) · 10
  DRIFT (**verify only**); sentinels 11 GEN_NOFN, 12 GEN_NOUUID, 13 GEN_SYSCTL, 14 GEN_ENVD, 250
  AS_MISUSE (both), 251 RUN_TMPFAIL and 255 RUN_MISUSE (install only) — **function returns only,
  never process exits.** Signals map to 128+N. **No orphan class reaches EXIT_DRIFT.** **Exit 1
  has a second meaning in ry-verify since 7.214.0:** a `--report` run whose HTML cannot be
  written prints `[ERR] Report not written`, logs `REPORT_WRITE_FAIL` and exits 1 even when
  every check passed. Root `--check` -> rc 3 silent, no JSONL; other root modes -> rc 2 loud.
  **Since 7.195.1 / 7.195.2 every `--check` bootstrap refusal past the argv peek is
  stderr-silent** — log-file create gates, the hardware gate, all validators, the managed-file
  count tripwire — so a silent rc 3 is the design, and the JSONL (written first, header keeping
  an empty argv element since 7.197.0) is where the reason lives. Lock dir
  `$HOME/ry-install/.lock`, **install-side only**; `--verify`, `--report` and `--check` are
  lock-free and ry-verify declares no lock globals at all.
- **THE OK COUNT IS VOID FOR 7.219.0 — do not quote one as current.** The last measured figure
  is **295 OK (211 static + 84 runtime)**, 0 FAIL / WARN / GEN_FAIL, on the host deployed at
  **7.203.0** (2026-09-17) — one under the full expectation, because no `.ry.bak` exists and
  `_vsc_backups` reports that as INFO; later kernel, systemd and firmware refreshes moved
  nothing `--verify` sees. The pair now ships 7.219.0, sixteen minor versions later, and the
  delta is not derivable from a literal: `ENV_VARS` +2 adds static and runtime checks, the
  `ttm.pages_limit` readback leaves with its token, `nowatchdog` adds a cmdline token and a
  `kernel.watchdog` readback, and the governor expectation flips. The expected count is
  empirical by construction — re-baseline from a clean post-deploy `--verify` run and record the
  split; until then any OK count in any brief is a historical observation. This is advisory read
  A3.
- **JSONL logs land under `$HOME/ry-install/logs/<YYYY-MM-DD>/<mode>-<timestamp>-<pid>.jsonl`**
  for **both** scripts; ry-verify's `MODE` is `verify`, `check` or `report`, and `--report` adds
  `report-<timestamp>-<pid>.html` (0600) beside its JSONL. ry-verify writes into the ry-install
  tree by design, which is why its `--help` mentions `ry-install/` paths. That is not a split
  relic. A glob that misses the `logs/<date>/` level returns zero hits silently, which reads as
  "the key was never emitted".
- **Argument parsing is per-script.** ry-install: `h/help v/version install-file=+` (3) — since
  7.218.0 a repeated `--install-file` exits 2 instead of deploying only the last path.
  ry-verify: `--exclusive=verify,check,report h/help v/version verify check report` (6). No
  positionals; `--` ends parsing and anything after exits 2. Glued short flags early-intercept
  and, since 7.211.0, take only `h` and `v` (`-Vh` and `-hV` fail like `-V`), first char winning
  (`-hv` -> help); `-h`/`-v` are honored before the root guard. **`--install` is not a flag** —
  install is ry-install's default no-arg mode, and fish's wgetopt abbreviation resolves
  `--install` to `--install-file` while rejecting `--ver` as ambiguous. Documented fish
  behavior; `-S` would break the 3.6 floor. **`--install-file` is an unknown option in ry-verify
  (exit 2) and `--verify`/`--check`/`--report` are unknown in ry-install** — that is the split
  working, not a relic.
- **Backups are ONE guarantee, not two.** The 4 boot-critical destinations plus `/etc/fstab` get
  `.ry.bak` **plus post-write re-read and restore** on a run that rewrites one — the 7.203.0
  host holds zero copies. The other 13 destinations get **nothing**: the `.ry.orig`
  first-adoption preserve was removed at 7.176.0 and the install script contains zero references
  to it. Copies live **outside the destination tree**, in `$HOME/ry-install/backups` (0700),
  under slash-encoded names — `/etc/fstab` becomes `_etc_fstab.ry.bak`. **Do not look for a
  backup beside the managed file, do not describe the 13 as backed up in any form, and do not
  recommend `.ry.orig` for the boot four — it was weaker than what they have and it no longer
  exists.** `_vsc_backups` sweeps the backup dir plus a legacy scan and FAILs only on an EMPTY
  copy; absence is `_info`, and nothing is ever auto-removed or migrated. A symlinked
  destination is replaced by a regular file on install (7.201.0) and FAILed by verify's checksum
  phase first (7.202.0).

---

## 9. Verify-surface ownership

**The entire verify surface lives in `ry-verify.fish`: 69 functions = 12 orchestrators + 57
subs** (`_vsb` 7 · `_vsc` 3 · `_vsp` 3 · `_vss` 10 · `_vrk` 5 · `_vrkm` 6 · `_vrsv` 10 · `_vre`
6 · `_vrs` 4 · `_vpd` 1 · `_vmh` 2). The census grew by one this rebase: `_vrkm_param_assert`
(7.198.0), the shared readback helper `_vrkm_module_params` now calls for every managed module
token. A recommendation that changes a value must state which **sub** asserts it and whether
that sub hard-fails or warns. **Prefix is not ownership:** `_vss_orphan_masks` is called by
`_verify_static_services`, the two `_vmh_*` subs are called by `_ry_validate_mkinitcpio_hooks`
rather than by any orchestrator, and `_vrkm_kp_value` and `_vrkm_param_assert` are called only
by `_vrkm_module_params`. Derive the map from the call sites, never from the name — the map
below was re-derived from call sites at 7.219.0 and every attribution held. **The `--report`
layer is not surface:** its 57 `_rpt_*` functions render the run's own JSONL into HTML and
assert nothing.

```
║ ORCHESTRATOR             ║ SUBS THAT MATTER FOR TUNING FINDINGS                          ║
║──────────────────────────║───────────────────────────────────────────────────────────────║
║ _verify_static_boot      ║ _vsb_loader · _vsb_sdboot · _vsb_sdboot_dropins (WARN) ·      ║
║                          ║ _vsb_cmdline (all 15 tokens + root= + rw) · _vsb_mkinitcpio   ║
║                          ║ (live COMPRESSION/_OPTIONS, multi-line join, last-wins) ·     ║
║                          ║ _vsb_entries -> _vsb_entry_options                            ║
║ _verify_static_system    ║ _vss_logind · _vss_nmdispatch · _vss_nm (FIVE values:         ║
║                          ║ autoconnect-retries FIRST, then backend, powersave, level,    ║
║                          ║ connectivity disabled LAST) · _vss_sysctl (9 keys) ·          ║
║                          ║ _vss_regdom · _vss_bluetooth · _vss_udev (3 rules, EPP + DPM  ║
║                          ║ aware) · _vss_modprobe (blacklist + stale-dropin sweep, WARN) ║
║                          ║ · _vss_nft (HARD-FAILS on a missing input policy drop, IPv4   ║
║                          ║ ping accept or ICMPv6 base accept; the first two anchored to  ║
║                          ║ their own rules since 7.219.0) · inline: the                  ║
║                          ║ cpupower-service.conf GOVERNOR= grep                          ║
║ _verify_static_user      ║ inline, two mechanisms: ENV_VARS (11) is ITERATED; the HUD is ║
║                          ║ a 19-literal loop — every active directive, in emission       ║
║                          ║ order, since 7.198.0                                          ║
║ _verify_static_packages  ║ _vsp_required (PKGS_ADD 17 + Vulkan 2) · _vsp_removed ·       ║
║                          ║ _vsp_pacman_conf                                              ║
║ _verify_static_services  ║ MASK 11 inline + _vss_orphan_masks (INFO, admin-scope /etc    ║
║                          ║ and /run only) — the ONLY sub this orchestrator calls         ║
║ _verify_static_syntax    ║ no subs of its own: it parses live HOOKS and calls            ║
║                          ║ _ry_validate_mkinitcpio_hooks --existence-only, which owns    ║
║                          ║ _vmh_existence_only and _vmh_order_checks                     ║
║ _verify_static_checksum  ║ _vsc_check_one over ALL 17 destinations, user files included  ║
║                          ║ (expected vs installed SHA256; a symlinked destination FAILs  ║
║                          ║ first since 7.202.0) -> _vsc_uuid_fallback (real compare      ║
║                          ║ under the installed file's UUID) · _vsc_backups (zero copies  ║
║                          ║ INFO, an EMPTY copy FAIL, stray .ry.orig INFO)                ║
║ _verify_runtime_kparams  ║ _vrk_cmdline (every token + rw) · _vrk_param_rejects          ║
║                          ║ (EFFICACY, see below) · _vrk_gpu_state (QUOTED compare vs     ║
║                          ║ $GPU_DPM_LEVEL) · _vrk_cpu_state (cpu0 detail + full          ║
║                          ║ cpufreq-policy uniformity sweep) · _vrk_module_state ->       ║
║                          ║ _vrkm_module_params (sysfs READBACK of all 7 readable module  ║
║                          ║ tokens through _vrkm_param_assert, expectations from          ║
║                          ║ KERNEL_PARAMS via _vrkm_kp_value, plus nowatchdog via         ║
║                          ║ kernel.watchdog), _vrkm_amdgpu, NVMe scheduler,               ║
║                          ║ _vrkm_blacklist, _vrkm_blacklist_modprobe                     ║
║ _verify_runtime_services ║ _vrsv_sys_units -> _vrsv_chk_active_enabled,                  ║
║                          ║ _vrsv_chk_nftables (judged by live policy-drop, not unit      ║
║                          ║ state) -> _vrsv_nft_assert_ping (WARN; T2-8),                 ║
║                          ║ _vrsv_chk_resolved, _vrsv_chk_cpupower_governor · _vrsv_wifi  ║
║                          ║ -> _vrsv_wifi_nm_backend · _vrsv_masked_inactive (iterates    ║
║                          ║ $MASK) · _vrsv_user_units                                     ║
║ _verify_runtime_env      ║ _vre_envvars (dynamic over $ENV_VARS — followed the 7.212.1   ║
║                          ║ additions with no edit) · _vre_sysctl_runtime (9 keys,        ║
║                          ║ absent-vs-unreadable split, WARNs on an absent knob) ·        ║
║                          ║ _vre_fstab (every ext4 entry; logs the root-FS type) ·        ║
║                          ║ _vre_fstab_live (WARNs when a fstab-listed ext4 mount lacks   ║
║                          ║ noatime/lazytime/commit=10) · _vre_ntsync · _vre_regdom       ║
║ _verify_runtime_session  ║ _vrs_nm_perms · _vrs_installed_file_perms · _vrs_parent_dirs  ║
║                          ║ -> _vpd_dir_perm_check; _vrs_vfat_skip has BOTH of the last   ║
║                          ║ two as callers                                                ║
║ _verify_summary          ║ pass/fail/warn tally — not an assertion path                  ║
```

**The assertion surface moves with and without census movement.** The sysctl and env verifiers
iterate the profile arrays, so asserts appear and disappear as arrays change: this rebase added
two `ENV_VARS` checks per surface, swapped the `ttm.pages_limit` readback for `nowatchdog`'s,
and grew the HUD from seven literals to nineteen — all while the census moved by one. Every one
of those moves the empirical OK count, and none is visible in a function-list diff alone — which
is why §8g voids the old figure rather than adjusting it.

**Attribution traps:**

- **The checksum path is the backstop under every grep claim in this table.**
  `_verify_static_checksum` runs `_vsc_check_one` over all seventeen destinations — both user
  files included — comparing a full SHA256 of the regenerated bytes against the installed bytes.
  A hand-edit to any managed file therefore fails `--verify` whether or not a `_chk_grep` names
  the value. **State an "unasserted value" finding at that precision:** what a missing grep
  costs is which-value diagnosability in the run output, plus coverage of an override living in
  a *different* file, which no checksum of the managed file can see.
- **`_verify_static_user` is two different mechanisms in one orchestrator.** The environment
  file is checked by iterating `$ENV_VARS`, so it followed the 7.212.1 additions with no edit.
  The HUD is checked by a loop over **nineteen literals hardcoded in the verifier** — every
  active directive, in emission order, commented "lockstep" — since 7.198.0 (T1-5 closed). It is
  still a literal list: a directive added to the generator without a matching literal goes
  unasserted, which is why G-9 is a three-place edit. Do not describe this orchestrator as
  "iterating the MangoHud directives".
- **`_vss_nm` asserts five values and the generator emits five.**
  `autoconnect-retries-default=0` sits **first**, immediately under `_chk_file`, and
  `[connectivity] enabled=false` (7.200.0) sits **last** — a `_vss_*` sub asserts in **emission
  order**, and the generator writes `[main]` first and `[connectivity]` last.
- **Efficacy is tested in two places, both for kernel parameters only.** (1)
  `_vrk_param_rejects` reads the boot ring buffer (`journalctl -k`, `dmesg` fallback), greps for
  parser complaints, and matches them against `$KERNEL_PARAMS` in two tiers: **FAIL** when a
  complaint names a managed key, **WARN** when it only quotes a managed value, INFO when
  unrelated, OK when clean; every hit is logged `KPARAM_REJECT_LINE`. The two-tier match is the
  whole design point — `AMD-Vi: Unknown option - 'on'` names no key at all, so a key-only
  matcher would have missed the very defect that motivated the sub. (2) `_vrkm_module_params`
  derives an expectation for each managed module token from the array through `_vrkm_kp_value`
  and reads `/sys/module/<mod>/parameters/<param>` through `_vrkm_param_assert` — **all seven
  sysfs-readable tokens since 7.198.0** (T2-7 closed): `usbcore.autosuspend`,
  `nvme_core.default_ps_max_latency_us` and `ipv6.disable` as exact ints (`_chk_sysfs_eq`),
  `zswap.enabled`, `btusb.enable_autosuspend` and `mt7925e.disable_aspm` as bools (`^[N0]$` /
  `^[Y1]$`), `pcie_aspm.policy` by a bracketed `_chk_sysfs_match` — **plus `nowatchdog` through
  `/proc/sys/kernel/watchdog` since 7.204.0.** A token the kernel accepted but did not apply
  fails here and nowhere else. `processor.max_cstate` (0400, root-only) is the one managed token
  outside the loop; the three static/runtime `KERNEL_PARAMS` surfaces stay string matches.
- **`_vsc_uuid_fallback` closed a real hole.** The checksum path used to SKIP a destination when
  `_ROOT_UUID` was unresolvable; it now re-renders under the UUID carried by the *installed*
  file and does a real compare. A brief describing a NOUUID skip is pre-7.16x.
- `_vrkm_blacklist_modprobe` is **generator-sourced** — it checks intended content, not on-disk
  extras, and with the comment-only body it returns early. Attribute the drop-in sweep to
  `_vss_modprobe` / `_ry_stale_ry_dropins`, never to it.
- `_vrsv_masked_inactive` asserts every *declared* mask is present and inactive; the reverse
  direction is `_vss_orphan_masks`, which despite its `_vss_` prefix is called by
  **`_verify_static_services`**, not by `_verify_static_system` — it is the only sub that
  orchestrator calls. Do not conflate the two directions, and note `_ry_orphan_masked_units`
  filters to **admin scope only** (`/etc`, `/run`) — vendor masks and `Alias=` cascades are
  deliberately dropped.
- `_vsb_entry_options` is a sub of **`_vsb_entries`**, not of `_verify_static_boot`. It skips
  `*-fallback.conf` by design — which is why T4-1 is invisible to verify.
- **`_vss_nft` hard-fails on any of three greps** — `hook input priority filter; policy drop`,
  `icmp type { echo-request` and `icmpv6 type` — and since 7.219.0 the first two are anchored to
  their own rules, so neither the forward chain nor the ICMPv6 line can satisfy them.
  `_vrsv_nft_assert_ping` only warns, and its match was **not** anchored — it still accepts
  `echo-request` anywhere in the input chain, which the ICMPv6 line satisfies (T2-8). A
  recommendation to drop inbound ping must address the static hard-fail.
- **Install-side names inside ry-verify are hints, not calls.** At 7.219.0 ry-verify contains no
  `_post_*` body and no `_run` call — the previous edition's warning about them is void (§5).
  What remains are strings: boot fix hints that name `sdboot-manage gen`, and the `--help`
  pointer to `ry-install.fish`. A raw name grep finds them; that is not dead code.
- **Removed asserts — do NOT verify:** `_vrkm_iommu`, `_vrk_clocksource`, `_vre_zram`,
  `_vre_tcp` (gone since 7.90.0); kernel-floor and Mesa-floor checks; the preemption advisory;
  the module-parameter `nmi_watchdog` duplicate (dropped 7.195.1 — the sysctl check remains);
  **the `ttm.pages_limit` readback (7.199.0 – 7.216.0), which left with its token.** No THP,
  KSM, `ttm.*`, drirc or baloo assert exists at 7.219.0 — which is what makes G-2 and G-11
  unverifiable as well as decided.
- **Sandbox artifact, not a regression:** `_ry_validate_mkinitcpio_hooks` returns rc 1 and
  `_ry_validate_configs` rc 3 in a container because `/etc/mkinitcpio.conf` is absent; call
  `_vmh_order_checks` directly to test HOOKS ordering. Always A/B a nonzero validator rc against
  the previous release.

**Output-channel invariant — reconciled; do not re-file as drift.** Every leveled user-facing
message funnels through `_msg_print`, honoring QUIET / `_RY_OUTPUT_BROKEN` / `_RY_NO_COLOR` /
isatty(2). Raw `>&2` counts differ by scope and by script and are **all** correct under their
own scoping; the remainder are top-level pre-init preflight writes made before `_msg_print` is
defined. The invariant means "single authority for leveled user-facing output", not "sole writer
to fd 2" — the latter reading generates a false finding every time. stdout carries only `--help`
and `--version`, in both scripts.

---

## 10. Reproduction method and its traps

Recorded so the next rebase does not re-pay these costs. **Everything here is now done twice** —
once per script — and the cross-script comparison is the point, not a formality.

- **Two harnesses.** Cut each script just before its `# ── MAIN: ARGPARSE` banner — **L3350 in
  ry-install.fish and L3010 in ry-verify.fish at 7.219.0** (L3304 / L2506 at 7.197.0; L4790 at
  7.163.0, when there was one script). **Always locate the banner** — across this rebase it
  moved 46 lines in one script and 504 in the other. Then delete the L3 source guard and
  `source` the result as a non-root user with a **writable `$HOME`**:

```fish
sed -n '1,3349p' ry-install.fish | sed '3d' > hi.fish
sed -n '1,3009p' ry-verify.fish  | sed '3d' > hv.fish
```

  Without the L3 deletion the guard fires and every count silently reads 0; without a writable
  `$HOME` the log-directory init aborts the source part-way and counts read 0 the same way —
  different cause, identical symptom. Pre-create `$HOME/.config/fish` and
  `$HOME/.local/share/fish`, and make the worktree **and every parent directory** `a+rX`.
- **Shadow `exit` before sourcing** (`function exit; end`, then `functions -e exit`) so the
  fallen-through top level completes; oracle counts, scalars and all 17 generators then probe in
  ONE shell per script. TRAP: that flow calls `_ry_erase_handlers`, so the live function table
  UNDER-COUNTS handler families — census from `^function ` at column 0 in source (**209 install
  / 232 verify**), never from a `functions --all --names` diff. Second trap: `grep -oP
  '^function \K[A-Za-z0-9_]+'` truncates `_content_*` names at the first dot. Use `[^ ;]+`.
- **Source with stderr visible, and run `_ir_validate_counts` unshadowed in every cert — on both
  scripts.** Sourcing with `2>/dev/null` swallows `_err_loud` refusals — exactly how the 7.162.0
  tripwire escape shipped certified. Independently, WARN/INFO text is invisible in the harness
  even with stderr open: `QUIET` is pinned `true` pre-argparse and flipped only in MAIN, which
  the cut removes. **Assert warn branches by rc and by JSONL, never by watching for text.**
- **`test -w /tmp` bails rc 3 before anything else.** A sandbox reproduction needs a non-root
  user *and* a writable `/tmp` (`chmod 1777 /tmp`), with probe scripts world-readable.
- **Array counts by live fish eval, never text parsing.** `eval echo \$$name` collapses a fish
  array and reports every count as 1 — use `for e in $$name` in a sourced harness. Continuation
  regexes truncate multi-line declarations, `set -g --` evades awk (both scripts declare
  `_RY_ARGPARSE_SPEC` that way), and several service keys share one `set -g` line, which breaks
  any line-anchored `^set -g NAME` scalar extraction — use a non-anchored `finditer`,
  de-duplicate preserving order, strip trailing `;`.
- **Filter generators with `string match -qr '^_content_(_|HOME)'` in a loop.** A bare
  `_content_*` glob also catches the `_content_fn_for` dispatcher and returns 18, and
  `string match -r` with a capture group returns the groups as extra elements — filter, do not
  map. A `_content__*` double-underscore glob silently finds only 15, missing the two
  `$HOME`-rooted user files. Fish function names contain dots, so a `[A-Za-z0-9_-]*` charset
  truncates them and fabricates duplicates. **If a Sigma digest comes back as the empty-input
  sha `e3b0c442…`, nothing was captured** — that is the tell.
- **Set `_ROOT_UUID`** (single underscore, not `_RY_ROOT_UUID`) with any 36-char valid-shape
  UUID, or the cmdline generator returns 12 / `GEN_NOUUID` and `_ry_validate_configs` returns
  rc 3, which reads as a regression. Set it as a **global** and restore it afterwards — fish is
  function-scoped, so a caller's `set -l` is invisible to the generator.
- **Generated bytes must be measured as WRITTEN FILES** (`$fn > tmp; stat -c %s`), never `(cmd |
  string collect)` — collect strips each trailing newline and the 17-file total reads 17 B
  short, a phantom deficit that looks like anchor drift. `string length` counts characters and
  under-reports for the same reason.
- **Render from BOTH scripts and diff body-for-body.** This is a mandatory step and it is cheap:
  17 renders per script, `cmp` each pair. Cross-script equality plus equal Sigma (**5,599 B**)
  is the only check that catches a lockstep break in an embedded value — counts, READMEs and
  CHANGELOGs can all look right while one script's generator drifts.
- **Determinism by SORTED per-file manifest — method now written down.** For each of the 17
  generator functions write the body to a file and `sha256sum` it; emit one line per generator
  as `<sha256><two spaces><generator function name>`, **sorted by function name**; `sha256sum`
  that list and keep the first 16 hex: **`13cc3bd1e5875e5b`** at 7.219.0. Second, method-simple
  digest: concatenate the 17 bodies in deploy order (`SYSTEM_DESTINATIONS` then
  `USER_DESTINATIONS`) and `sha256sum` the stream: **`cbb4b29f2da14f23`**. The r2 figure
  `34b27247cdcccfe9` could not be reproduced under any sort key (name, destination, hash,
  emission order) or line format tried, while every body matched the r2 fences byte-for-byte —
  so it was a method artifact, retired at the 7.197.0 edition. A sha change across *methods* is
  expected, not drift; only compare figures computed the same way, and the fence diff stays the
  authoritative content check. Re-validated at 7.219.0: applied to the 7.197.0 fences, both
  methods reproduce `9c3c3ae09133b8c1` and `342893c838f101ab` exactly.
- **Verify every "before" column against the OLD EDITION'S RENDERED BODY, not memory.** The old
  scripts are not in the archives; only the old brief is. A drift row asserting a change that
  never happened passes every count check and every byte check — only an old-vs-new body diff
  catches it. Extract the previous edition's fences with a **toggle-based** fence walker; a
  naive `re.findall` on triple-backticks consumes alternating pairs and under-reports. Two
  reusable gotchas: the walker inherits the *last seen* bold label, so fences after the final
  body are mis-attributed (take the first fence per label, and do not read the extras as an 18th
  body); and the cmdline fence always "differs" unless the stub UUID matches §8e — compare
  everything after `root=UUID=`.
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
  at all.** The 7.163.0 rebase arrived one release ahead, the 7.195.0 rebase **thirty-two
  releases and one repository split ahead**, the 7.197.0 rebase two ahead — and this rebase's
  upload was not a script archive: it was this brief's own `main` archive at the 7.197.0 edition
  (zip comment `d5af20c3`), so the pair was fetched from GitHub `main` instead, twenty-two minor
  versions ahead of the pin. Hash the archives against §0, read the version in each script
  header, confirm the two match each other, then confirm with the zip/README/CHANGELOG hashes.
  **All 8-hex anchors are `sha256sum | cut -c1-8`, not CRC-32.**
- **Sandbox limits.** Target host paths do not exist, so only sudo-fail and preflight paths are
  exercisable and a full install cannot complete by design. `_err_loud` **exits** rather than
  returns — run each negative test in its own subprocess. fish `count` counts ARGUMENTS, not
  stdin. `find -type d` returns 0 hits for cpufreq because the path is a symlink — use `-xtype
  d` or a glob + `test -d`. `/bin/sh` is dash, so `$'\033'` is NOT expanded — build the byte
  with `printf` first or an ANSI count reads 0 on every axis.
- **Network from the sandbox.** **git.kernel.org cgit `/plain/` now answers with an Anubis
  proof-of-work page instead of the file** — read kernel source from the `torvalds/linux` mirror
  on raw.githubusercontent.com at a tag (`v7.2`, `v7.3-rc4`), and take tags from `git ls-remote`
  against git.kernel.org, which still answers. codeload.github.com serves the two `main` zips;
  gitlab.com's REST API answers linux-firmware tag and per-file commit queries;
  gitlab.freedesktop.org, docs.mesa3d.org, wiki.archlinux.org and mirror.cachyos.org answer
  (package payloads — **prefer extracting the package, `tar --zstd`, over reading a git raw
  path; CachyOS repo layout differs from package layout**); github.com HTML still gives issue
  state (`grep -o 'octicon-issue-[a-z]*'`, the 7.197.0 method), PR identity (the page `<title>`)
  and the `releases/latest` redirect. **api.github.com rate-limits on the shared egress IP.**
  gitlab.freedesktop.org 504'd twice at the 7.163.0 rebase — retry before recording
  `source_unreachable`. pixelcluster.github.io was blocked at the 7.197.0 rebase and was not
  re-tested — read it from its repo on raw.githubusercontent.com.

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
3. Never invent params, flags, keys, options or URLs. Cite a source or mark UNCERTAIN. **Eight
   UNCERTAINs are on the record and must not be resolved by guessing:** the five unrecoverable
   release bounds (§1b), G-17's safe value set, the GTK release that renamed `ngl` to `gl` (the
   *value* is verified from the current docs, the *version attribution* is not), and whether
   Strix Halo advertises `X86_FEATURE_CPPC_PERF_PRIO` (G-23 — settle it with `ls`, never from
   source).
4. Flag every source conflict and name the trusted side. The live conflicts are nftables rule
   order (Gentoo vs nftables.org/ArchWiki) and zram swappiness (ArchWiki 180 vs the CachyOS
   vendor's 150 — set by its `30-zram.rules` udev rule, which overrides the 100 in its own
   sysctl file; the vendor ships the running value). The netdev-budget conflict (Red Hat vs
   ESnet) is preserved in §4 even though the keys are gone, because it is why the measurement
   gate existed.
5. Give exact versions (kernel / Mesa / linux-firmware / proton-cachyos / package) and exact
   before -> after, mapped to the in-script global **and to both scripts**.
6. **Do not carry values forward from any earlier edition.** 7.219.0 moved them: `KERNEL_PARAMS`
   is 15, `ENV_VARS` is 11, `PKGS_ADD` is 17, Sigma is 5,599 B, the cmdline body is 342 B, the
   sysctl body 411 B, the environment body 352 B and the MangoHud body 495 B; the governor is
   `powersave`. A recommendation that quotes governor `performance`, 14 cmdline tokens or nine
   `ENV_VARS` as shipped is a stale-source error; the converse binds equally for everything §1b
   lists as changed.
7. **A gate that has returned is not an action.** All eight T0 items are answered — but T0-7's
   result is historical rather than operative, T0-6's form is version-conditional at the 7.3
   boundary, A3 was answered for 7.203.0 (295 OK) and reopened for 7.219.0, and A4 (MES version
   against linux-firmware 1:20260916-1) is open.
8. A question closed by a code change is closed. A question closed by upstream evidence (§4) is
   closed. A question closed by a recorded maintainer decision (T3-1, T3-3, T2-3, DPM `high`,
   sched_ext, the governor, the carveout, THP) is closed — argue against the decision explicitly
   or leave it alone. **A recorded decision can be reversed by the owner**; the governor's three
   flips, `ttm.pages_limit` and the boosters are this edition's examples, and a reversal updates
   the record rather than reopening the argument.
9. A correction in §5 is binding.
10. **§3 must be returned every rebase, not just when something breaks.** Each G-item comes back
    with its gate state — open, measured, blocked, narrowed or retired — and a measured null
    retires a row permanently. Adding a row requires a documented mechanism and a source; "I
    have seen this recommended" is not one. An empty §3b is a reportable finding about the
    audit, not a clean bill of health for the machine.
11. **Every finding is a two-script finding until proven otherwise.** State which script owns
    each claim. A value lives in both; a verify sub and the report layer live only in ry-verify;
    a deploy gate, the lock, the phase array and the dependency check live only in ry-install. A
    brief that says "the script" without naming which one is ambiguous at best and wrong at
    worst.
12. **A Linux 7.3 consequence is dated, not current.** The host runs the 7.2 line (7.2.8 at this
    edition). Every 7.3 statement in this brief (T0-6's removed file, G-24's second pipe, the
    `dynamic` EPP value and its reachability under powersave, the merged dmem eviction) is
    forward-looking and must be written with its kernel version attached; a finding that treats
    a 7.3 fact as the running state is as stale-source as one that carries a 7.1 fact forward.
13. **NEW — adopted is not measured.** A candidate the owner ships (G-6, G-10) keeps its
    uncertainty until a §3d A/B on this box produces a frametime result; record the adoption
    with its release and "UNMEASURED". A source read can still retire an adopted row outright —
    G-10 had no reader to measure — and that retirement is a measured null under rule 10.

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
  does", and whether the assertion tests **presence or efficacy** — the two efficacy paths are
  `_vrk_param_rejects` (parser complaints) and `_vrkm_module_params` (sysfs readback of all
  seven readable module tokens, plus `nowatchdog` via `kernel.watchdog`), and both cover kernel
  parameters only. **"Nothing does" must be qualified by
  the checksum backstop:** every managed file is SHA256-compared by `_vsc_check_one`, so an
  unasserted value is undiagnosed, not undetected, unless the override lives in another file.
- **Security delta** (§6, ordered).
- **Verdict** per tier plus overall (PASS / PASS-WITH-FIXES / FAIL).
- **Methodology:** source list with access dates and versions; unknowns marked UNCERTAIN.

---

## Sources

**Primary, accessed 2026-09-27:** codeload.github.com `ry-install` and `ry-verify` `main`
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

**Primary, accessed 2026-08-05 and unchanged since:** `drivers/pci/pcie/Kconfig` ·
`drivers/net/wireless/mediatek/mt76/mt7925/pci.c` ·
`drivers/net/ethernet/realtek/r8169_main.c` · docs.redhat.com RHEL 8/9/10 network performance
tuning · fasterdata.es.net 100 G "Other Tuning" · wiki.gentoo.org Nftables/Examples ·
wiki.nftables.org quick reference · wiki.archlinux.org Nftables.

**Artifact measurements, this session:** both `main` archives hashed and extracted; both scripts
harnessed and sourced under `runuser` with the cuts located at L3350 / L3010; 21 oracle keys and
every scalar dumped by live fish eval on each side; five install and three verify validators run
unshadowed with stderr visible; all 17 generators rendered from each script, compared
body-for-body, and rendered three times for determinism (manifest `13cc3bd1e5875e5b`,
concatenation `cbb4b29f2da14f23`, Sigma 5,599 B every run); the 7.197.0 fences extracted with
the toggle walker, used to reproduce both 7.197.0 digests, and diffed against the live renders
(13 changed, 4 identical); the verify-surface call graph re-derived from function spans (69
functions, every 7.197.0 attribution held, one addition).

**Live host measurements**, captured on the deployed GTR9 Pro: T0-1 … T0-8; the 2026-08-14
capture (MES 0x91 / KIQ 0x75, untainted boot, amdxdna loading, VRAM 32 GiB / GTT 47 GiB); the
**7.203.0 deploy of 2026-09-17** — 295 OK (211 static + 84 runtime), 0 FAIL / WARN / GEN_FAIL,
17/17 checksums, 0 parser rejections, `ttm.pages_limit` read back at 20971520, zero `.ry.bak`
and one stray `.ry.orig`; owner decisions and observations: the 32 GiB carveout (2026-09-06),
the boosters removed by hand (2026-09-19), THP madvise withdrawn (2026-09-25), the wlan0 daily
drop closed as the scheduled 04:05 router reboot (2026-08-18), and the display (BenQ PD3420Q,
fixed 60 Hz, no adaptive sync). **The host is deployed at 7.203.0 and the pair ships 7.219.0**,
so every host observation here describes a state sixteen minor versions behind the artifact, and
the MES figure predates two firmware updates (A4). These are observations of one machine, not
upstream claims — re-measure rather than cite them for a different host, and re-baseline the
`--verify` OK count after the next deploy (A3).

**Standing reference:** docs.kernel.org (PCIe/ASPM, amd-pstate, sysctl/vm, sysctl/kernel,
networking, block, ext4, UMIP, AMD-Vi, accel/amdxdna, amdgpu
`power_dpm_force_performance_level`, powercap/RAPL) · docs.mesa3d.org · docs.gtk.org ·
wiki.archlinux.org (AMDGPU, IOMMU, fsck, Gaming, Zram, SSD, Ext4, Sysctl, NetworkManager,
Wireless, Uncomplicated_Firewall, Mkinitcpio, systemd-boot, Bluetooth, CPU_frequency_scaling,
MangoHud, Gamescope, pacman) · wiki.cachyos.org · discuss.cachyos.org · man.archlinux.org ·
invent.kde.org powerdevil · fishshell.com/docs · strixhalo.wiki (Power Modes, C-States) ·
amd.com ROCm · the standalone `mangohud-gtr9-pro` and BIOS reference companion archives.

**Do not cite** wireless.docs.kernel.org for `pcie_aspm` semantics (pre-6.9 text);
kernelconfig.io for Kconfig introduction versions; any source attributing the 600/4000 netdev
pairing to ESnet; any pre-4.18 GTK page for the `GSK_RENDERER` value set; kernel-parameters.txt
at 7.3 for `amd_dynamic_epp=`; MangoHud's README or man page for `MANGOHUD_DLSYM`;
`70-cachyos-settings.conf` alone for the live swappiness; the 2026-05-07 or 2026-08-10 GC 11.5.1
commit as the MES head; git.kernel.org `/plain/` pages fetched from a bot-checked client (they
are the Anubis page, not the file); the AMD RDNA 3.5 page's GTT-backed-VRAM clause as evidence
about a game's allocation path.
