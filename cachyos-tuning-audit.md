# CachyOS Tuning Audit — Beelink GTR9 Pro (gfx1151)

Pinned to the **`ry-install.fish` + `ry-verify.fish` pair at 7.195.0**, edition **r2**.
Actionable items only, ordered by implementation safety. **§3 is the standing hunt for gaming
and performance headroom** — the queue being empty of defects is not evidence the box is at
its ceiling. This edition is a **structural rebase**: the profile is now two repositories, so
every count, every verify-surface attribution and the reproduction method itself had to be
re-derived against two scripts rather than one.

---

## 0. Provenance

Every value below was re-derived by live evaluation of the attached archives. All seventeen
generator bodies were re-rendered from **both** scripts and diffed against the 7.163.0 r2
fences: **five came back different, twelve byte-identical.** The two scripts render all
seventeen byte-identically to each other — that cross-script equality is now an invariant this
brief asserts, not an assumption it inherits.

```
║ ARTIFACT             ║ SHA256   ║ SIZE                ║
║──────────────────────║──────────║─────────────────────║
║ ry-install-main.zip  ║ bc566af6 ║ 66,906 B (Deflated) ║
║ ry-install.fish      ║ 604420a2 ║ 3,413 L / 211,813 B ║
║ ry-install README.md ║ 39837e53 ║ 298 L /  18,605 B   ║
║ ry-install CHANGELOG ║ 6fef1501 ║ 133 L /   4,420 B   ║
║ ry-verify-main.zip   ║ 8b1c383d ║ 48,386 B (Deflated) ║
║ ry-verify.fish       ║ c0d13d60 ║ 2,591 L / 158,531 B ║
║ ry-verify README.md  ║ ec8c1c8a ║ 121 L /   7,115 B   ║
║ ry-verify CHANGELOG  ║ be75eccf ║ 92 L /   3,140 B    ║
║ LICENSE (both repos) ║ 2e1e7c8a ║ 21 L /   1,069 B    ║
```

Audited from the two GitHub `main` archives — git-archive form, topdirs `ry-install-main` and
`ry-verify-main`, 5 entries each, no mode bits. All eight members self-report `7.195.0`. **No
release zip was supplied this rebase, so no release anchors are recorded**; do not reconstruct
them. Repacking from `main` must re-apply 0755 to each script.

**Disambiguate by zip, README or CHANGELOG hash — never by `--version`, and never by script
hash alone.** Both repos carry the same version string at all times by the lockstep rule, so
`--version` cannot even tell the two scripts' releases apart, let alone two revisions of one.

Upstream reference points. **Every row was re-fetched on 2026-08-29.** Two moved and one
recovered.

```
║ COMPONENT          ║ AT AUDIT       ║ VERIFIED ║ SOURCE                    ║
║────────────────────║────────────────║──────────║───────────────────────────║
║ Linux mainline     ║ 7.2.0 (final)  ║ 26-08-29 ║ torvalds/linux Makefile   ║
║ linux-cachyos      ║ 7.2.2-1        ║ 26-08-29 ║ PKGBUILD _major/_minor    ║
║ Mesa main          ║ 26.3.0-devel   ║ 26-08-29 ║ mesa VERSION (HTTP 200)   ║
║ proton-cachyos     ║ 11.0-20260703  ║ 26-08-29 ║ releases/latest redirect  ║
║ cachyos-settings   ║ 1:1.4.0-1      ║ 26-08-29 ║ mirror package payload    ║
║ GTK (renderer set) ║ 4.23.3 docs    ║ 26-08-29 ║ docs.gtk.org/gtk4/running ║
║ linux-firmware MES ║ 2026-05-07 tag ║ 26-08-15 ║ gc_11_5_1_mes_2.bin log   ║
║ MangoHud #1794     ║ OPEN           ║ 26-08-29 ║ issue page                ║
║ systemd #33579     ║ OPEN           ║ 26-08-29 ║ issue page                ║
```

**Three upstream corrections fall out of that table and are binding:** mainline is **7.2.0
final**, not `-rc7`; **linux-cachyos has moved off the 7.1 line to 7.2.2-1**, so every claim in
this brief that was verified against 7.1.8 sources was re-verified against `v7.2` and holds;
and Mesa's `VERSION` **answered this time** — 26.3.0-devel is now a fetched value, not a
carried one, and the `source_unreachable` marker is retired.

---

## 1. Delta vs the 7.163.0 r2 edition

### 1a. What moved

**The four perf scalars are byte-identical across sixty-five releases, 7.130.0 → 7.195.0.**
Governor `performance`, EPP `performance`, DPM `high`, driver `amd-pstate-epp`. A
recommendation asserting that a *perf* value moved in that window is a stale-source error.
Everything else in the profile moved a great deal.

```
║ AREA         ║ 7.163.0 r2 ║ 7.195.0     ║ NOTE                                               ║
║──────────────║────────────║─────────────║────────────────────────────────────────────────────║
║ artifact     ║ 1 script   ║ 2 scripts   ║ ry-install.fish + ry-verify.fish, two repos, one   ║
║              ║ 1 repo     ║ 2 repos     ║ version string, lockstep                           ║
║ script bytes ║ 293,423 B  ║ 370,344 B   ║ 211,813 + 158,531; not comparable to the single-   ║
║              ║ 4,919 L    ║ 6,004 L     ║ script figure — the shared body ships twice        ║
║ functions    ║ 294        ║ 207 / 170   ║ 79 shared names, install-only and verify-only rest ║
║ oracle keys  ║ 21         ║ 21 union    ║ tripwires now 20 install / 18 verify               ║
║ generators   ║ 17         ║ 17          ║ Sigma 5,393 -> 5,303 B; 12 bodies byte-identical,  ║
║              ║            ║             ║ 5 changed; cross-script identical both sides       ║
║ harness cut  ║ L4790      ║ L3293 /     ║ two harnesses now; ALWAYS locate the banner        ║
║              ║            ║ L2502       ║                                                    ║
║ READMEs      ║ 304 L      ║ 298 / 121 L ║ A is deploy voice, B audit voice, B points at A    ║
║ CHANGELOGs   ║ 143 L      ║ 133 / 92 L  ║ one block per repo per release                     ║
║ deps         ║ 37 + 16    ║ 37 + 9      ║ install-only; ry-verify runs NO dependency phase   ║
```

**Five generated bodies changed. Two shrank the profile's surface, three changed values.**

```
║ FILE                     ║ 7.163.0 ║ 7.195.0 ║ CAUSE                                ║
║──────────────────────────║─────────║─────────║──────────────────────────────────────║
║ /etc/kernel/cmdline      ║ 343 B   ║ 331 B   ║ amd_iommu=on removed (T3-5 SHIPPED); ║
║                          ║         ║         ║ fsck.mode auto -> force              ║
║ /etc/sdboot-manage.conf  ║ 535 B   ║ 523 B   ║ same two edits, second emission      ║
║ /etc/sysctl.d/95-ry-     ║ 376 B   ║ 388 B   ║ vm.watermark_scale_factor=125 added  ║
║ overrides.conf           ║         ║         ║ (G-3); swappiness=150 already gone   ║
║ ~/.config/environment.d/ ║ 299 B   ║ 281 B   ║ FSR4 variable dropped, GSK_RENDERER  ║
║ 10-environment.conf      ║         ║         ║ ngl -> gl; ENV_VARS 10 -> 9          ║
║ ~/.config/MangoHud/      ║ 555 B   ║ 495 B   ║ cpu_stats UNCOMMENTED; cpu_temp and  ║
║ MangoHud.conf            ║         ║         ║ its two notes stay commented         ║
║──────────────────────────║─────────║─────────║──────────────────────────────────────║
║ 17-file total            ║ 5,393 B ║ 5,303 B ║ -90 B, none of it a perf scalar      ║
```

**Both of the previous edition's FIX-shaped items shipped.** T2-6 (`autoconnect-retries-
default=0` unasserted) and T3-5 (`amd_iommu=on` inert) are closed by the artifact — the fourth
and fifth queue items to close that way in seven rebases. The audit's own recommendation rate
remains its weakest signal, which is why §3 exists.

**The count tripwires split with the scripts and both sides are in sync.** `_ir_validate_counts`
carries 20 literals in ry-install and 18 in ry-verify; every literal matches its live array on
both sides, and all four validators return rc 0 unshadowed with stderr visible on the extracted
archives (`_ir_validate_post_hooks` is install-only and correctly absent from ry-verify).

**One invariant is new and worth asserting every rebase: cross-script generator equality.** All
seventeen bodies render byte-identically from both scripts, Sigma 5,303 B on each side. A
lockstep break would show here first and nowhere else — the counts, the READMEs and the
CHANGELOGs can all stay plausible while one script's embedded value drifts.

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
║ RESOLVED_DOT, RESOLVED_DNSSEC  ║ 7.148.0    ║ resolved drop-in is 4 lines. Both were         ║
║                                ║            ║ redundant pins; do NOT report them missing     ║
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
║ vm.swappiness=150              ║ <= 7.191.0 ║ vendor 100 governs. Do NOT report a missing    ║
║                                ║            ║ swappiness key as a gap — see G-3              ║
║ amd_iommu=on                   ║ 7.164.0    ║ T3-5 SHIPPED. KERNEL_PARAMS 15 -> 14;          ║
║                                ║            ║ iommu=pt is the load-bearing half              ║
║ autoconnect-retries-default    ║ 7.164.0    ║ T2-6 SHIPPED. _vss_nm asserts it FIRST, under  ║
║ unasserted                     ║            ║ _chk_file, in emission order                   ║
║ FSR4_WATERMARK, then           ║ 7.185.0,   ║ T1-3 stays closed and NO FSR4 variable ships.  ║
║ PROTON_FSR4_INDICATOR          ║ 7.195.0    ║ Do NOT report one missing or cite one          ║
║ MangoHud cpu_stats commented   ║ 7.195.0    ║ REVERSED — cpu_stats now ships ACTIVE.         ║
║                                ║            ║ T1-1's old direction is void                   ║
║ fsck.mode=auto                 ║ 7.195.0    ║ REVERSED to force. T3-3's 7.158.0 result no    ║
║                                ║            ║ longer describes the artifact — see T3-3       ║
```

**Three releases are not recoverable from the shipped artifact and must never be guessed:** the
removal of `PROTON_ENABLE_WAYLAND` (`> 7.155.0`, `<= 7.157.0`), the commenting of the MangoHud
CPU keys (`> 7.158.0`, `<= 7.160.0`), and the `--check` sweep hoist (`> 7.158.0`, `<= 7.162.1`).
Both CHANGELOGs fold history into ranges and none of those bullets carries a version. **Two
more joined them this rebase:** the exact release that replaced the `/boot/*` post-hook glob
with the exact path, and the release that dropped `vm.swappiness=150` — both are named only
inside the folded `7.139.0 - 7.191.0` range.

**Ten of the queue's own items are now closed by the artifact** — T1-2, T1-3, T2-1, T2-6, T3-2,
T3-5, T4-2, T4-6, T4-7, T4-8 — **two more were reversed by it** (T1-1, T3-3) **and one was
voided outright** (T1-4). Re-render the archives before carrying any open item forward.

---

## 2. Action queue — ordered by implementation safety

Tiers ascend by blast radius: T0 changes nothing, T5 must not be touched. Every recommendation
carries a tier. §3 candidates inherit these tiers. **Every tunable now exists twice** — the
lockstep rule means a value edit that touches one script and not the other makes the verifier
assert a value the installer no longer deploys, so every T2/T3 item below is a two-file edit.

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
║ T0-6 ║ amd_pstate dynamic_epp     ║ disabled; EPP reads performance                     ║
║ T0-7 ║ .ry.bak / .ry.orig         ║ 4 .ry.bak + 2 .ry.orig — the .ry.orig pair is now a ║
║      ║ inventory                  ║ LEGACY artifact; 7.176.0 removed the preserve       ║
║ T0-8 ║ resolvectl + routing       ║ resolv.conf mode FOREIGN. Both 10 GbE links DOWN;   ║
║      ║                            ║ wlan0 is the default route                          ║
```

Three results still bind and are cited rather than re-argued: **T0-1** is the only power figure
any `max_cstate` argument may use; **T0-2** is what makes the ASPM pair evidence-backed rather
than assumed; **T0-8** retires the "dual 10 GbE" premise for everything except §3's G-8.

**T0-7 needs re-reading, not re-running.** The two `.ry.orig` files it found were a live
mechanism at 7.163.0 and are dead weight at 7.195.0: the install script contains **zero**
`.ry.orig` references, and only a legacy scan in `_vsc_backups` still looks for them. They are
not evidence of a working preserve and their absence would not be a defect.

Advisory reads: **A1** (lspci ASPM audit) satisfied by T0-2. **The MES read returned** — MES
0x91 / KIQ 0x75, past the 0x86 gfx1151 hang fix (host capture 2026-08-14). **A2** — the
installed proton-cachyos build — is the one open read, and §3 G-14 is why it matters. **A3 is
new and blocking: the host is deployed at 7.165.0 while the pair ships 7.195.0**, so no OK
count in this brief is current (see §8g).

### T1 — User/session scope. No root, no reboot, reversible by editing one file.

**T1-2 and T1-3 are closed by the artifact** and are defined once in the §1b roster along with
T2-1, T2-6, T3-2, T3-5, T4-2, T4-6, T4-7 and T4-8. They are not restated as items here.

- **T1-1 · REVERSED, and the reversal is the finding.** The MangoHud body shipped `cpu_stats`
  commented from `<= 7.160.0` and ships it **active** at 7.195.0; `cpu_temp` stays commented,
  and both explanatory notes survive. The HUD is now **19 active directives, not 18**, and the
  `grep -c '^cpu_stats\|^cpu_temp'` regression form in §7 flips from an expected 0 to an
  expected 1. This is a maintainer decision, correctly recorded in the CHANGELOG; the audit's
  job is to carry the new number, not to re-argue the old one. **The interaction to respect:**
  MangoHud #1794 (`cpu_power` reads 0 when `cpu_temp` is active) is still OPEN, and the shipped
  combination — `cpu_stats` on, `cpu_temp` off, `cpu_power` on — is exactly the combination the
  issue does *not* affect. Do not "complete" the pair by enabling `cpu_temp`.
- **T1-4 · VOID — the first-adoption preserve no longer exists.** 7.176.0 removed `.ry.orig`
  entirely. The two user files are overwritten wholesale on every deploy with no user-scope
  backup of any kind, and that is now the documented design. **Any brief still describing a
  one-time `.ry.orig` for `10-environment.conf` and `MangoHud.conf` is describing 7.175.x.**
  The operative advice changes with it: a hand-edit to either user file is lost on the next
  deploy with nothing to recover from, so per-user overrides belong in a *different* file that
  the profile does not manage.
- **T1-5 · NEW · the MangoHud grep surface is a hardcoded 7-of-19 subset and did not move when
  `cpu_stats` did.** `_verify_static_user` iterates `$ENV_VARS` for the environment file but
  asserts the HUD with **seven literals written into the verifier**: `horizontal`,
  `legacy_layout=0`, `position=top-left`, `toggle_hud=Shift_R+F12`, `fps`, `font_size=20`,
  `background_alpha=0.4`. The other twelve directives — `frametime`, `frame_timing`, the five
  `gpu_*` keys, `cpu_stats`, `cpu_mhz`, `cpu_power`, `vram`, `ram` — have no `_chk_grep`. This
  is the T2-6 shape a second time, and 7.195.0 walked straight past it: the release activated
  `cpu_stats` and the verifier's literal list was not touched. **Severity is INFO, not FAIL, and
  the reason matters** — `_vsc_check_one` compares a full SHA256 of every one of the seventeen
  destinations, user files included, so a hand-edit to the HUD is still caught. What the missing
  greps cost is **diagnosability** (which directive, by name, in the run output) rather than
  detection. IMPACT Low · RISK Low. Remedy if ever taken: iterate a literal list in the verifier
  the way `$ENV_VARS` is iterated, or accept the checksum as sufficient and say so in the
  README.
- **Lockstep remainder, still open:** the standalone `mangohud-gtr9-pro` archive was divergent
  from the installer generator because the installer shipped `cpu_stats` commented. 7.195.0
  moved the installer toward the companion. **Re-diff before assuming either direction** —
  reconcile is owned by that repo, toward the installer, and §3 G-9 will touch the same body.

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
- **T2-4 · `amd_pstate=active` restates the CachyOS compiled default** (`X86_AMD_PSTATE_
  DEFAULT_MODE=3` = Active/EPP), so the token changes nothing on this kernel. **KEEP** — the
  profile does not own the kernel package and a rebuild could flip the default.
  Belt-and-braces, not load-bearing; contrast `pcie_aspm.policy=performance` and `iommu=pt`,
  where the config option is unset and the token is what switches the behavior. **Re-verified
  against the 7.2 line** after linux-cachyos moved off 7.1.
- **T2-5 · NEW · the sysctl file now carries a key the vendor file also owns a neighbour of,
  and the split is worth stating once.** `95-ry-overrides.conf` loads after CachyOS's
  `70-cachyos-settings.conf` (12 keys, package `cachyos-settings 1:1.4.0-1`). Vendor sets
  `vm.swappiness=100`, `vm.page-cluster=0` and `kernel.nmi_watchdog=0`; the profile re-asserts
  `nmi_watchdog=0` at priority 95 and adds both watermark keys, which the vendor does not set
  at all. **The consequence for G-3: three of the ArchWiki zram recipe's four keys are now
  satisfied on this host — two by the profile, one by the vendor.** Only `swappiness` differs,
  and it differs against a wiki value, not against a kernel default. No action; recorded so the
  next pass does not "add" a key the vendor already sets.

### T3 — Kernel command line. Root + reboot. Reversible, but costs a boot cycle.

The cmdline is charset-gated (`^[A-Za-z0-9._,=-]+$`) and count-asserted at **14** in both
scripts. It is emitted **twice** (`/etc/kernel/cmdline` and `LINUX_OPTIONS` in
`/etc/sdboot-manage.conf`) and verified **four times** now — both static blocks, runtime
`/proc/cmdline`, and `_vrk_param_rejects` reading the boot ring buffer — so a one-token change
is never +/-1 anywhere. `_vsb_entry_options` asserts every non-fallback BLS entry carries every
token; `_vsb_sdboot_dropins` WARNs when a packaged drop-in could override `LINUX_OPTIONS`.

- **T3-1 · `processor.max_cstate=1` — measured (T0-1), then retired to KEEP by maintainer
  decision.** It blocks deep CPU idle and compounds with DPM pinned `high`; the owner accepted
  that cost against idle-exit latency. **Do not re-propose removal on power grounds without a
  measurement that beats T0-1.** The 85 W PPT caps peak regardless, so the metric is idle, not
  the load ceiling.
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
- **T3-4 · The ASPM pair — CONFIRMED load-bearing by T0-2**, which measured every link
  `ASPM Disabled`. The pair is **complementary, not redundant**: the global policy governs link
  state, the module option disables at the MT7925 endpoint. **`pcie_aspm=off` means "don't
  touch ASPM at all" and does NOT disable it — never propose it as an equivalent.** Mechanism
  and citations in §4; mt76's MT7927 force-disable quirk does not cover MT7925.
- **T3-6 · NEW · the cmdline is now fourteen tokens and the fallback still strips all of them.**
  Recorded here because the removal of `amd_iommu=on` changed the arithmetic every downstream
  claim depends on: emitted cmdline = **14 tokens + `rw` + `root=UUID=`**, and any README prose
  counting "the N kernel tokens" must read 14. No action — this is the anchor row, not a
  finding.

### T4 — Boot chain, firewall handoff, detector severity. Reboot + recovery exposure.

- **T4-1 · Fallback-entry exposure — open, and one notch wider than last edition.**
  `LINUX_FALLBACK_OPTIONS="quiet"` strips all 14 params. The fallback differs on: IOMMU
  **translated DMA-lazy** rather than passthrough (more isolation, more overhead — the *inverse*
  of the tuned entry); IPv6 enabled, behind a ruleset that handles it; ASPM at firmware default
  with the endpoint option absent — **the only boot path here where ASPM is not disabled**; no
  C-state cap; `zswap` back on, stacking a second compression layer in front of zram; and
  **default fsck keys, which since 7.195.0 means the fallback checks *less* aggressively than
  the tuned entry rather than more**. Confirm the window is accepted or flag it. **Verify will
  never surface it** — `_vsb_entry_options` skips `*-fallback.conf` by design (§9).
- **T4-3 · `timeout 0` + `DEFAULT_ENTRY manual` + `REMOVE_EXISTING=yes`** wipes foreign BLS
  entries (EFI-resident loaders untouched). Recovery is live-USB -> chroot. With `timeout 0`
  and no saved EFI variable, a fresh ESP falls back to sd-boot's own sort order until the menu
  is used once. UKI is out of scope. **Adjacency:** a packaged drop-in under
  `/usr/lib/sdboot-manage.conf.d` or `/etc/sdboot-manage.conf.d` would silently outrank the
  managed `LINUX_OPTIONS`, and `_vsb_sdboot_dropins`' WARN is the only signal.
- **T4-4 · ufw masked, not removed — confirm the nftables-first gate closes the window.**
  `_csm_enable_nftables_first` confirms a live default-deny ruleset before anything touches
  ufw; on an unconfirmed ruleset `_configure_services_mask` withholds `ufw.service` from that
  run's safe-mask set. Rationale: `mask --now` plus `ufw-init stop` flushes ufw's rules, so
  masking first would open an unfirewalled window. **Three things to validate:** a host where
  ufw is installed *and* active; that a withheld mask leaves ufw's rules intact rather than
  half-flushed; and that `nftables.service` being a oneshot does not defeat the liveness check —
  the script judges by live policy-drop, which is correct but unre-validated against current
  packaging. Keys: `UFW_MASK_DEFERRED`, `UFW_RULE_FLUSH_OK|FAIL|SKIP`, `SECURITY_POSTURE`.
  **Split note: this whole mechanism is install-side; ry-verify only observes the outcome.**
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
- **`GPU_DPM_LEVEL=high`, not `profile_peak`.** `high` forces the highest power state with
  clock and power gating still active; the `profile_*` modes disable gating and are scoped by
  the kernel docs to profiling work. Evaluate `high` vs `auto` on frametime evidence only
  (§3d), and see §3b G-5 for why `manual` is not a free upgrade. The `profile_peak` variant
  measures udev **647 B** (+8) — recorded so it is never re-measured.
- **The udev EPP write is a redundant no-op and that is fine** (mechanism in §4, re-verified
  against `v7.2`). It is a hotplug-safe assertion of a state the governor already imposes.
- **`processor.max_cstate=1` is protected by maintainer decision**, not by absence of evidence
  (T3-1). `clearcpuid=umip` shows the other outcome: the maintainer reversed his own KEEP at
  7.160.0 — and `fsck.mode` at 7.195.0 shows a reversal running the *other* way. **A recorded
  decision is closed, not permanent.**
- **No cuts from either script.** `WINEDEBUG=-all`, BlueZ `AutoEnable`, NM `wifi.backend`,
  `cachyos-gaming-meta`, `MODULES=(amdgpu)`, `lib32-mesa` all stay.
- **The PKGS_ADD orphan is not to be "fixed" with a state file.** A package dropped from
  `PKGS_ADD` stays installed forever and nothing can see it. Detection needs a persisted
  manifest, which adds its own drift surface. Documented rather than built.
- **No version gates, by design.** No kernel floor, no Mesa floor, no advisory comment — and
  the 7.1 -> 7.2 kernel move this rebase confirms the posture costs nothing: nothing in either
  script gates on a kernel version. Treat it as a posture to evaluate, not an oversight.
- **Removed and still absent — each is a validation question, never a candidate:**
  `nowatchdog`, `tsc=reliable`, `8250.nr_uarts=0`, `clearcpuid=umip`, `amd_iommu=on`,
  `amd_iommu=off` (cmdline); `AMD_VULKAN_ICD`, `DXVK_LOG_PATH`, `VKD3D_CONFIG`,
  `PROTON_ENABLE_WAYLAND`, `FSR4_WATERMARK`, `PROTON_FSR4_UPGRADE`, `PROTON_FSR4_INDICATOR`
  (env); `ddcutil`, `git-delta` (packages); `modemmanager.service` (mask); both
  `net.core.netdev_budget` keys and `vm.swappiness` (sysctl); `RY_REMOTE_PLAY_PORTS`; the
  preemption advisory; `-T0`; `pcie_aspm=off`; `RY_INSTALL_SKIP_KERNEL_FLOOR_CHECK`;
  `RY_NO_NTP_REMEDIATION`; `clearcpuid=514`; `archlinux-contrib`; the standalone
  `60-ry-blacklist-amdxdna.conf` and `60-ry-mt7925e.conf` drop-ins (both filenames are actively
  swept for). **Precedent:** `mt7925e.disable_aspm=1` was removed at 7.102.x and re-added at
  7.129.0, and `fsck.mode=force` returned at 7.195.0 — removals are not permanent, but a re-add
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
from §2 and a source. Rows without a documented mechanism are marked UNCERTAIN and stay that
way — an invented flag is worse than an empty section. **§11 rule 10 requires every G-item to
come back each rebase with its gate state**; this edition returns all twenty-two.

### 3a. Already at maximum — no headroom on these axes

Do not re-propose anything in this table as an improvement.

```
║ AXIS                ║ STATE          ║ WHY THERE IS NOTHING LEFT                          ║
║─────────────────────║────────────────║────────────────────────────────────────────────────║
║ CPU governor        ║ performance    ║ validated against ^[a-z][a-z0-9_-]*$; nothing      ║
║                     ║                ║ ranks above it                                     ║
║ CPU EPP             ║ performance    ║ maps to epp 0; any epp > 0 write returns -EBUSY    ║
║                     ║                ║ under this governor (re-verified at v7.2)          ║
║ GPU DPM             ║ high           ║ only profile_peak is above it, and that is a       ║
║                     ║                ║ T5 decision, not an untried option                 ║
║ Idle / link latency ║ pinned         ║ max_cstate=1, ASPM disabled globally and at the    ║
║                     ║                ║ MT7925 endpoint, NVMe PS latency 0, USB and BT     ║
║                     ║                ║ autosuspend off                                    ║
║ Memory map ceiling  ║ 2147483642     ║ vm.max_map_count is at the kernel maximum          ║
║ Swap-in readahead   ║ page-cluster 0 ║ CLOSED THIS REBASE — the vendor file sets it; the  ║
║                     ║ (vendor)       ║ profile does not need to and should not restate it ║
║ Reclaim watermarks  ║ boost 0 /      ║ both ArchWiki zram watermark keys now ship; the    ║
║                     ║ scale 125      ║ profile owns both                                  ║
║ Shader cache        ║ 16 G + local   ║ MESA_SHADER_CACHE_MAX_SIZE=16G and                 ║
║                     ║                ║ PROTON_LOCAL_SHADER_CACHE=1 both set               ║
║ Governor authority  ║ exclusive      ║ power-profiles-daemon and ananicy-cpp masked, so   ║
║                     ║                ║ nothing competes for the policy                    ║
║ Vulkan stack        ║ RADV, unpinned ║ vulkan-radeon + lib32 via chwd, no ICD pin;        ║
║                     ║                ║ VK_EXT_descriptor_heap is default-on               ║
║ Wine sync           ║ ntsync         ║ CONFIG_NTSYNC=m and proton-cachyos defaults to     ║
║                     ║                ║ it; the profile verifies rather than sets it       ║
║ Storage queue       ║ none           ║ NVMe scheduler none outranks the CachyOS kyber     ║
║                     ║                ║ vendor rule                                        ║
║ Log noise           ║ silenced       ║ WINEDEBUG, DXVK_LOG_LEVEL, VKD3D_DEBUG and         ║
║                     ║                ║ VKD3D_SHADER_DEBUG all off                         ║
```

**Two axes moved into this table this rebase**, both from G-3. That is what a candidate looks
like when it is spent: the row does not disappear, it changes sections.

### 3b. Open candidates, ranked by expected frametime effect

```
║ ID   ║ LEVER                    ║ TIER   ║ GATE STATE — what would settle it             ║
║──────║──────────────────────────║────────║───────────────────────────────────────────────║
║ G-1  ║ 85 W PPT ceiling (BIOS)  ║ BIOS   ║ OPEN. PkgWatt pinned at 85 W under a 10-min   ║
║      ║                          ║        ║ game load => the box is power-bound and every ║
║      ║                          ║        ║ software lever below returns little           ║
║ G-2  ║ GTT / VRAM budget        ║ T3 /   ║ OPEN. a title that stutters at high texture   ║
║      ║                          ║ BIOS   ║ settings while MangoHud vram+gtt shows the    ║
║      ║                          ║        ║ carve exhausted                               ║
║ G-3  ║ zram sysctl recipe       ║ T2     ║ NARROWED to swappiness only — 3 of 4 keys     ║
║      ║                          ║        ║ now satisfied. See the note below             ║
║ G-4  ║ mitigations=off          ║ T3     ║ OPEN. a CPU-bound title measured both ways,   ║
║      ║                          ║        ║ plus an explicit §6 acceptance of exposure    ║
║ G-5  ║ pp_power_profile_mode    ║ T5     ║ BLOCKED. requires DPM manual — blocked until  ║
║      ║ 3D_FULL_SCREEN           ║ gated  ║ T5 reopens; recorded so it is not re-derived  ║
║ G-6  ║ RADV_PERFTEST=nggc       ║ T1     ║ OPEN. per-title A/B; the flag is non-default, ║
║      ║                          ║        ║ so the burden is on the uplift                ║
║ G-7  ║ MESA_VK_WSI_PRESENT_MODE ║ T1     ║ OPEN. a title whose chosen present mode       ║
║      ║                          ║        ║ fights VRR; frametime graph, not average FPS  ║
║ G-8  ║ bring a 10 GbE link up   ║ host   ║ OPEN. none — this is a cable, and it removes  ║
║      ║                          ║        ║ an entire latency class plus the wlan0 drop   ║
║ G-9  ║ MangoHud frametime       ║ T2     ║ OPEN, still. none — it is the instrument      ║
║      ║ logging                  ║        ║ every other gate in this section needs        ║
║ G-10 ║ MANGOHUD_DLSYM=1 for     ║ T1     ║ OPEN. any OpenGL title in the library showing ║
║      ║ OpenGL titles            ║        ║ no HUD                                        ║
║ G-11 ║ transparent_hugepage=    ║ T3     ║ OPEN. measured both ways on a stutter-prone   ║
║      ║ always                   ║        ║ title; lean KEEP at the CachyOS default       ║
║ G-12 ║ shader-cache shape       ║ T1     ║ TRAP. none — this is a trap to avoid, not a   ║
║      ║                          ║        ║ change to make                                ║
║ G-13 ║ PipeWire quantum         ║ T2 +   ║ OPEN. audible crackle or measured audio       ║
║      ║                          ║ scope  ║ latency under load                            ║
║ G-14 ║ proton-cachyos build     ║ host   ║ OPEN. installed build vs 11.0-20260703 —      ║
║      ║ currency (A2)            ║        ║ head UNCHANGED since 2026-08-16               ║
║ G-15 ║ gamescope session        ║ per-   ║ OPEN. any title that misses the frame budget  ║
║      ║                          ║ game   ║ at native resolution                          ║
║ G-16 ║ CCD-aware core pinning   ║ per-   ║ OPEN. a title whose 1% lows improve when      ║
║      ║                          ║ game   ║ confined to one CCD                           ║
║ G-17 ║ amdgpu.ppfeaturemask     ║ UNCER- ║ UNCERTAIN. do not propose a value — the safe  ║
║      ║                          ║ TAIN   ║ set is undocumented and APU OverDrive on      ║
║      ║                          ║        ║ gfx1151 is not established                    ║
║ G-18 ║ cap the frame rate below ║ per-   ║ OPEN. PkgWatt at 85 W with frametimes         ║
║      ║ the power wall           ║ game   ║ oscillating; a cap that holds the clock       ║
║      ║                          ║        ║ steady is the fix, not more headroom          ║
║ G-19 ║ per-app drirc instead of ║ T1 /   ║ STANDING RULE. any per-title Mesa workaround  ║
║      ║ global env vars          ║ scope  ║ that is currently an ENV_VARS candidate       ║
║ G-20 ║ amdgpu.sg_display=0      ║ T3     ║ OPEN, symptom-gated. observed display flicker ║
║      ║                          ║        ║ or corruption only; never prophylactic        ║
║ G-21 ║ amd_pstate.epp_boost     ║ MONI-  ║ NOT MERGED. 0 occurrences in v7.2 amd-        ║
║      ║                          ║ TOR    ║ pstate.c. Monitor only; never build a kernel  ║
║ G-22 ║ RADV RT Wave32           ║ RET-   ║ RETIRED. default on GFX11+ since Mesa 26.0;   ║
║      ║                          ║ IRED   ║ host runs the 26.x line. Nothing to set       ║
```

**G-1 · The 85 W ceiling is the frame of every other row.** The part is rated to 140 W and the
BIOS holds a flat 85 W. T0-1 measured the idle floor at ~21.5 W package; the headroom between
that and 85 W is what every remaining candidate competes for. Owned by the BIOS reference repo,
not by this profile — but any candidate that raises sustained draw is spending the *same*
budget, so measure PkgWatt before and after every one of them. Sustained clocks on a mini-PC
are also thermally bound: the fan profile and the box's placement are real, free, non-software
variables and belong in the same measurement.

**G-2 · The GTT / VRAM budget is the most gaming-specific lever on this box.** 128 GB unified,
and the last host capture measured a **32 GiB VRAM carveout with 47 GiB GTT**. Two knobs exist
besides the BIOS UMA setting, and **re-verification against `v7.2` sharpened the choice
between them**:

- `ttm.pages_limit` — `drivers/gpu/drm/ttm/ttm_tt.c`, `ulong`, **0644**, described as "Limit
  for the allocated pages". When unset at init it takes the page count the driver passes, so it
  is a *ceiling the driver already chose*. This is the supported knob.
- `amdgpu.gttsize` — `drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c`, `int`, **0600** (not 0644),
  "Size of the GTT userspace domain in megabytes (-1 = auto)". The source comment above it now
  reads **"This parameter is deprecated and will be removed in the future."** **Do not propose
  `amdgpu.gttsize`.** It is absent from `KERNEL_PARAMS` and must stay absent; a brief that
  offers it is recommending a parameter upstream has scheduled for deletion.

Neither appears in `kernel-parameters.txt` — cite the module sources. Titles that size their
asset budget on reported VRAM behave differently across the carve, and MangoHud's `vram`
readout shows the carveout only, so read `gtt` alongside it or the picture is wrong (T5
prohibition). **Uncertainty to respect:** raising GTT does not raise bandwidth. On a unified
part every byte still crosses the same LPDDR5X, so a bigger budget removes eviction stutter and
buys nothing on a title that already fits.

**G-3 · NARROWED to one key, and the narrowing is the result.** The ArchWiki Zram page's recipe
is `vm.swappiness`, `vm.watermark_boost_factor=0`, `vm.watermark_scale_factor=125` and
`vm.page-cluster=0` — re-read 2026-08-29, where the wiki's swappiness figure is now **180**.
State of the four on this host:

```
║ KEY                       ║ WANTED ║ SHIPPED BY        ║ STATE                         ║
║───────────────────────────║────────║───────────────────║───────────────────────────────║
║ vm.page-cluster           ║ 0      ║ vendor 70-cachyos ║ SATISFIED — do not restate it ║
║ vm.watermark_boost_factor ║ 0      ║ profile 95-ry     ║ SATISFIED                     ║
║ vm.watermark_scale_factor ║ 125    ║ profile 95-ry     ║ SATISFIED — new at 7.195.0    ║
║ vm.swappiness             ║ 180    ║ vendor 70-cachyos ║ 100 — the only residue        ║
```

The profile's own `vm.swappiness=150` was **removed** before this pin, deliberately, leaving
the vendor's 100 to govern. So the residual question is not "add two missing keys" — that
framing is dead — it is narrower and weaker: **whether 100 or 180 is right for zram on this
box, against a wiki recommendation rather than a kernel default.** Gate it exactly as before:
if the session never swaps, swappiness is inert and the profile should not re-acquire a key it
chose to drop. Check `pswpin`/`pswpout` first (§7). IMPACT Low · RISK Low.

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

**G-6 · `RADV_PERFTEST=nggc`.** Mesa documents `nggc` as NGG culling for GFX11+; gfx1151 is
GFX11.5, so it applies. It is a `PERFTEST` flag, meaning non-default by driver decision, so a
candidate must clear a real uplift bar rather than a "does not regress" bar. Two adjacent
entries are worth knowing and *not* setting: `nosam` disables the optimizations that engage when
all VRAM is CPU-visible, which on a unified part is exactly the wrong direction, and
`dmashaders` targets non-resizable-BAR systems, which this is not. Promotion to `ENV_VARS` is
Tier-1 (**9 -> 10**) and free to revert; per-game first, and see G-19.

**G-7 · `MESA_VK_WSI_PRESENT_MODE`.** Documented override of the client-requested present mode:
`fifo`, `relaxed`, `mailbox`, `immediate`. This is a frame-pacing tool, not a throughput tool —
judge it on a frametime graph, never on average FPS, and judge it together with VRR rather than
against it. Per-game.

**G-8 · The box games over Wi-Fi with both 10 GbE links down (T0-8).** For online play this
outranks every software row above it: a wired link removes an entire latency and jitter class,
and it sidesteps the recurring ~24 h `wlan0` reassociation drop that `autoconnect-retries-
default=0` **mitigates rather than fixes** — infinite retries mean the link comes back, not that
it never left. A drop mid-match is still a drop. **The mitigation is now also asserted** (T2-6
shipped), so a silent regression of the mitigation itself is no longer possible; the underlying
drop is unchanged. Cost: a cable. The profile's BBR + `fq` sysctls are downstream of this
choice; do not re-tune the stack around a link that is not in use.

**G-9 · The profile's HUD still cannot produce evidence, and half this brief demands evidence.**
7.195.0 enabled `cpu_stats`, which adds a *readout*, not a *record*. The body is still
readout-only: **19 active directives, no `output_folder`, no `log_duration`, no
`toggle_logging`.** Every "evaluate on frametime evidence only" gate — DPM `high` vs `auto`,
G-4, G-6, G-11, G-15 — needs logging: an output folder, a log duration and the log keybind, or
the equivalent per-user override that leaves the managed body alone. **Sequencing matters, and
it changed:** the installer moved toward the `mangohud-gtr9-pro` companion this release, so
re-diff the two before assuming which is ahead; a logging block must still land in the installer
first and be mirrored. This remains the highest-leverage row in the section precisely because it
unblocks the others. **Sharper now that T1-4 is void:** with no `.ry.orig` preserve, a
hand-added logging block in the managed file is destroyed by the next deploy without trace — so
the per-user-override route is no longer merely tidier, it is the only non-installer route that
survives.

**G-10 · `MANGOHUD=1` covers the Vulkan layer only.** The OpenGL path is a `dlsym` hook, so
older OpenGL titles in the library run with no HUD at all and silently produce no measurement.
Session-scope, reversible, and it costs one `ENV_VARS` slot if promoted (9 -> 10).

**G-11 · THP policy.** `transparent_hugepage=` is documented with `always|madvise|never`
(re-confirmed at `v7.2`). `always` is the classic Wine/Proton lever and the classic stutter
source: khugepaged compaction is exactly the work `vm.compaction_proactiveness=0` was set to
suppress, so the two levers argue with each other. Lean KEEP at the distribution default; if it
is ever measured, measure 1% lows, not averages.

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
setting variables for. **Head re-checked 2026-08-29: still `cachyos-11.0-20260703-slr`** — no
new build in the six weeks since the last edition, so the read is cheap and currently returns
"nothing to do". This is advisory read A2 and it should return every rebase.

**G-15 · gamescope buys more on an iGPU-class part than any sysctl in this brief.** A nested
compositor with a fixed render resolution, FSR/NIS upscaling and a frame limiter converts the
85 W ceiling from a hard wall into a dial. Nothing to install — it is in the CachyOS gaming
stack already in `PKGS_ADD`. Per-game launch option, zero profile surface, fully reversible:
the ideal shape for a candidate on this box.

**G-16 · Core placement.** 16C/32T across two CCDs; a few engines lose 1% lows to cross-CCD
traffic. `taskset` in the launch options is the whole mechanism. Per-game, no profile surface,
and it is a measurement before it is a recommendation.

**G-17 · `amdgpu.ppfeaturemask` — UNCERTAIN, and staying that way.** Re-verified at `v7.2`: a
real module param (`hexint`, 0444, `amdgpu_drv.c`), which is exactly why it is dangerous — the
safe value set is undocumented, the meaningful bits differ per ASIC generation, and OverDrive
support on an APU of this class is not established. **Do not propose a value.** Listed so that a
future pass records the same verdict instead of re-discovering the parameter and guessing.

**G-18 · A frame cap is the cheapest way to spend an 85 W budget well.** Under a hard power
ceiling an uncapped renderer oscillates: it sprints, hits the wall, throttles, recovers — and
the frametime graph shows it even when average FPS looks fine. Capping below the wall keeps
clocks steady and converts wasted headroom into consistency. Three real mechanisms, in order of
scope: DXVK's `dxgi.maxFrameRate` / `d3d9.maxFrameRate` in a `dxvk.conf`, MangoHud's
`fps_limit`, and gamescope's own limiter (G-15). **Check the flag spelling against the installed
binary's `--help`** rather than copying one from a brief. Per-game, zero profile surface, and it
composes with G-1's measurement instead of competing with it.

**G-19 · The profile ships no drirc, and that is the right place for per-title fixes.** Mesa
reads per-application driver overrides from a drirc file; the profile deliberately sets none
(§8c). When a title needs a RADV workaround, the correct home is a per-app drirc entry, **not**
a new global `ENV_VARS` member that applies to every process on the box. G-6 and G-7 are both
written per-game first for exactly this reason. **7.195.0 supplied the counter-example that
proves the rule is not absolute:** `GSK_RENDERER` is a global env var precisely because the
affected surface is *every* GTK4 application, not one title. Scope the fix to the blast radius
of the bug — promoting a per-title workaround to `ENV_VARS` still needs its own argument.

**G-20 · `amdgpu.sg_display=0` is a stability lever, not a performance one.** Re-verified at
`v7.2`: `amdgpu_drv.c`, `int`, 0444, "S/G Display (-1 = auto (default), 0 = disable)", and the
source comment recommends disabling it **"if you experience flickering or other issues under
memory pressure"** — upstream's own framing is symptom-gated, which is the framing this brief
already used. Scatter-gather display lets the display engine scan out of system memory, which
on a unified APU is the normal path. **Gate it on an observed symptom.** Shipping it
prophylactically costs a `KERNEL_PARAMS` slot and forces the display engine into carveout
memory for no measured return — the opposite trade from G-2.

**G-21 · `amd_pstate.epp_boost` — NOT MERGED, monitor only.** Re-checked directly against
`drivers/cpufreq/amd-pstate.c` at `v7.2`: **zero occurrences.** The RFC posted 2026-07-28 is
still unmerged, and the only published benchmark is Steam Deck / Van Gogh, which does not
transfer to gfx1151. `dynamic_epp` — the machinery it builds on — *is* present (25 occurrences)
and kernel-default disabled, matching T0-6. **Never build a custom kernel for this.** Re-check
the occurrence count each rebase; that one grep is the whole gate.

**G-22 · RADV RT Wave32 — RETIRED.** Default on GFX11+ since Mesa 26.0 and the host runs the
26.x line, so there is nothing to set. Recorded once so a future pass does not rediscover it as
a candidate.

### 3c. Per-game and session practice — out of profile scope, recorded once

The profile is system-wide by design and §11 keeps per-game tuning secondary. These are the
practices that belong in Steam launch options rather than in any managed file:

- **`PROTON_ENABLE_WAYLAND=1` per-game.** Removed from `ENV_VARS` after 7.155.0 and closed as a
  global-scope item (T1-2), but upstream's framing was always per-game — aliased as
  `PROTON_USE_WAYLAND=1`, and Steam needs `-steamos3` for Steam Input under winewayland. Native
  Wayland skips XWayland's translation layer; it is a per-title decision because input and HDR
  behavior vary.
- **gamescope wrapper** — fixed render resolution plus upscale plus frame limit, applied per
  title (see G-15 and G-18). **Gotcha worth recording: `MANGOHUD=1` does not reach a game
  running inside gamescope** — the nested compositor needs its own HUD flag, so a
  gamescope-wrapped title silently produces no measurement and no overlay. That interacts
  directly with G-9 and G-10: check gamescope's `--help` on the installed build for the flag,
  and confirm the HUD actually appears before trusting any A/B run done under it.
- **CCD pinning** — `taskset` in front of `%command%` (see G-16).
- **FSR4 on gfx1151 is a measurement, and the profile no longer helps you take it.** Three FSR4
  variables have now passed through `ENV_VARS` and out: `PROTON_FSR4_UPGRADE` and
  `PROTON_FSR4_RDNA3_UPGRADE` (7.154.0), `FSR4_WATERMARK` (7.185.0) and `PROTON_FSR4_INDICATOR`
  (7.195.0). **Nothing ships today.** The practical consequence: the on-screen watermark that
  used to prove the FSR4 path engaged is gone, so engagement and benefit must both be read off
  the frame graph. RDNA 3.5 is not the architecture FSR4 was built for, so an upgrade that costs
  frametime is not an upgrade. Per-game, via proton-cachyos' own upgrade path.
- **True fullscreen** for direct scanout, and VRR enabled at the display level — both are
  compositor-side and cost nothing.

### 3d. Measurement method — how to earn the evidence

Every gate above resolves to the same three-step protocol. Run it once per candidate, never two
candidates at a time.

1. **Establish the power frame first (G-1).** If PkgWatt sits at 85 W for the whole run, the box
   is power-bound and a clock-side candidate cannot help; re-rank accordingly.
2. **A/B one variable, same save, same scene, same duration.** Compare 1% and 0.1% lows and the
   frametime graph — never average FPS, which hides exactly the stutter these levers target.
3. **Record the result against the candidate ID**, including a null result. A measured null is
   what retires a row from §3b permanently; an unmeasured hunch keeps it alive forever.

The commands are in §7 under "Gaming measurement". **G-3 is this rebase's worked example of the
protocol's other exit:** a row can also leave §3b because the artifact moved under it, and when
it does, the surviving fragment gets restated smaller rather than dropped silently.

### 3e. Shortlist — what to do first, by effort against return

Ordered by return per unit of effort rather than by raw effect. The first four cost nothing and
touch no managed file.

```
║ # ║ DO                                   ║ WHY IT IS HERE                                  ║
║───║──────────────────────────────────────║─────────────────────────────────────────────────║
║ 1 ║ G-8 — plug in a 10 GbE link          ║ a cable removes a whole latency class and the   ║
║   ║                                      ║ wlan0 drop; no profile surface at all           ║
║ 2 ║ G-14 — confirm the proton-cachyos    ║ one read; head unchanged since 26-08-16, so the ║
║   ║ build                                ║ read is nearly free and currently returns null  ║
║ 3 ║ G-15 + G-18 — gamescope with a frame ║ converts the 85 W wall from a ceiling into a    ║
║   ║ cap, on one title                    ║ dial; per-game and fully reversible             ║
║ 4 ║ G-1 — capture PkgWatt under load     ║ decides whether anything below it is worth      ║
║   ║                                      ║ running                                         ║
║ 5 ║ G-9 — give the HUD a logging path    ║ the only item that unblocks every remaining     ║
║   ║                                      ║ gate; installer-first, and now the ONLY durable ║
║   ║                                      ║ route is a non-managed override (T1-4 is void)  ║
║ 6 ║ G-2 — read vram AND gtt during a     ║ the most gaming-specific lever on this box, and ║
║   ║ stutter                              ║ the reading itself is free                      ║
║ 7 ║ G-6 / G-7 — per-game Mesa A/B        ║ cheap to test, non-default by driver decision,  ║
║   ║                                      ║ so the burden is on the uplift                  ║
║ 8 ║ G-4 — measure, then cost it in §6    ║ largest CPU-side lever left and the only        ║
║   ║                                      ║ candidate that widens the attack surface        ║
║ 9 ║ G-3 — check pswpin/pswpout first     ║ demoted: 3 of 4 keys are already satisfied and  ║
║   ║                                      ║ the residue argues with a wiki, not a default   ║
```

### 3f. Protected in this space — do not re-propose

- **sched_ext.** `scx-tools`, `scx-scheds` and `scx_loader.service` were **rejected by the
  maintainer by name** (2026-08-15) — out of the profile in full: no `PKGS_ADD` member, no
  `EXPECTED_SERVICES` member, no count movement, no gate. This is a decision, not a gap. Do not
  re-propose a sched_ext scheduler unless it is reopened by name.
- **`profile_peak`** — T5, decided, and G-5 records why the sysfs docs make it look freer than
  it is.
- **`amdgpu.gttsize`** — NEW to this list. Upstream marks it deprecated and slated for removal;
  `ttm.pages_limit` is the supported knob (G-2).
- **`preempt=` pinning** — the advisory was removed at 7.139.0 r2; the profile has never pinned
  it and a "missing preempt check" is not a finding.
- **Both `net.core.netdev_budget` keys** — measured inert by T0-5 and removed at 7.157.0.
- **`vm.page-cluster`** — NEW to this list. The vendor file sets it to 0 already; adding it to
  `SYSCTL_VALUES` would buy nothing and make the profile own a value it does not need to.
- **`pcie_aspm=off`** — does not disable ASPM (T3-4); never an equivalent for the policy token.
- **Host-side DoT and any resolver pin** — T5.
- **Per-key sysctl annotation** and **MangoHud `vram` on UMA** — both are recurring false
  findings (T5).

---
## 4. Settled — do not re-research

Confirmed from primary sources. Re-verify only if a citation is challenged. **VERIFIED** is the
date the claim was last checked against the live source. **Every kernel-source row was
re-checked against the `v7.2` tag this rebase**, because linux-cachyos moved off the 7.1 line;
all of them held.

```
║ CLAIM                          ║ VERDICT / SOURCE                                 ║ VERIFIED ║
║────────────────────────────────║──────────────────────────────────────────────────║──────────║
║ performance governor vs a      ║ REJECTS. epp > 0 && policy == CPUFREQ_POLICY_    ║ 26-08-29 ║
║ non-max EPP write              ║ PERFORMANCE returns -EBUSY, and the rejection is ║          ║
║                                ║ pr_debug — never in default dmesg. Writing       ║          ║
║                                ║ "performance" maps to epp 0 and IS accepted, so  ║          ║
║                                ║ the udev rule is a redundant no-op               ║          ║
║ dynamic_epp availability       ║ CLOSED. 25 occurrences at v7.2; kernel default   ║ 26-08-29 ║
║                                ║ false. When enabled it blocks ALL manual EPP     ║          ║
║                                ║ writes with -EBUSY. T0-6 read "disabled" live    ║          ║
║ amd_pstate.epp_boost           ║ NOT MERGED. ZERO occurrences in v7.2 amd-        ║ 26-08-29 ║
║                                ║ pstate.c. RFC only; the Steam Deck benchmark     ║          ║
║                                ║ does not transfer to gfx1151. G-21               ║          ║
║ amd_dynamic_epp= boot param    ║ DOCUMENTED in kernel-parameters.txt. The profile ║ 26-08-29 ║
║                                ║ does not set it and should not; if a future      ║          ║
║                                ║ default flips, the udev EPP write breaks         ║          ║
║ amd_pstate default mode on     ║ X86_AMD_PSTATE_DEFAULT_MODE=3 = Active (EPP), so ║ 26-08-15 ║
║ CachyOS                        ║ amd_pstate=active RESTATES the compiled default  ║          ║
║ pcie_aspm.policy=performance   ║ DISABLES. pcie/Kconfig: PCIEASPM_PERFORMANCE     ║ 26-08-05 ║
║ semantics                      ║ disables L0s and L1 even where the BIOS enabled  ║          ║
║                                ║ them. Cite the Kconfig, not kernelconfig.io      ║          ║
║ is the ASPM token load-bearing ║ YES, and measured. PCIEASPM_DEFAULT=y with       ║ 26-08-15 ║
║ on CachyOS?                    ║ PCIEASPM_PERFORMANCE NOT set; T0-2 read LnkCtl   ║          ║
║                                ║ ASPM Disabled on every link                      ║          ║
║ pcie_aspm=off semantics        ║ "Don't touch ASPM configuration at all." Does    ║ 26-08-15 ║
║                                ║ NOT disable ASPM                                 ║          ║
║ clearcpuid documentation state ║ ZERO occurrences in kernel-parameters.txt at     ║ 26-08-29 ║
║                                ║ v7.2 while the code still parses it; also sets   ║          ║
║                                ║ TAINT_CPU_OUT_OF_SPEC. Dropped at 7.160.0        ║          ║
║ amd_iommu=on parser status     ║ NOT a parsed value, still. v7.2 parse_amd_iommu_ ║ 26-08-29 ║
║                                ║ options() accepts exactly nine: force_enable /   ║          ║
║                                ║ force_isolation / fullflush / irtcachedis /      ║          ║
║                                ║ nohugepages / off / pgtbl_v1 / pgtbl_v2 /        ║          ║
║                                ║ v2_pgsizes_only. The token is now REMOVED (T3-5) ║          ║
║ iommu=pt semantics on CachyOS  ║ LOAD-BEARING. pt = passthrough default domain,   ║ 26-08-15 ║
║                                ║ equal to iommu.passthrough=1. CachyOS ships      ║          ║
║                                ║ IOMMU_DEFAULT_DMA_LAZY=y with                    ║          ║
║                                ║ IOMMU_DEFAULT_PASSTHROUGH unset.                 ║          ║
║                                ║ DRM_ACCEL_AMDXDNA=m — the NPU driver loads       ║          ║
║ mt7925e.disable_aspm exists    ║ YES. mt76/mt7925/pci.c, perm 0644, calls         ║ 26-08-05 ║
║                                ║ mt76_pci_disable_aspm() at probe and suppresses  ║          ║
║                                ║ aspm_supported. MT7927 is force-disabled by a    ║          ║
║                                ║ separate quirk; MT7925 is not                    ║          ║
║ mitigations= is documented     ║ YES, present at v7.2: a curated, arch-           ║ 26-08-29 ║
║                                ║ independent aggregation of the arch-specific     ║          ║
║                                ║ mitigation options. Basis for G-4                ║          ║
║ transparent_hugepage= is       ║ YES at v7.2. Format [always|madvise|never].      ║ 26-08-29 ║
║ documented                     ║ Basis for G-11                                   ║          ║
║ fsck.mode= documentation       ║ ZERO occurrences in kernel-parameters.txt — it   ║ 26-08-29 ║
║                                ║ is a systemd-side option. Cite systemd-fsck(8),  ║          ║
║                                ║ never the kernel doc. Basis for T3-3             ║          ║
║ ttm.pages_limit                ║ YES at v7.2. ttm_tt.c, ulong, 0644, "Limit for   ║ 26-08-29 ║
║                                ║ the allocated pages"; unset = the page count the ║          ║
║                                ║ driver passes at init. The SUPPORTED GTT knob    ║          ║
║ amdgpu.gttsize status          ║ DEPRECATED. amdgpu_drv.c, int, 0600 (not 0644),  ║ 26-08-29 ║
║                                ║ "-1 = auto"; the source comment states it is     ║          ║
║                                ║ deprecated and will be removed. DO NOT PROPOSE   ║          ║
║ amdgpu.ppfeaturemask exists    ║ YES at v7.2 — amdgpu_drv.c, hexint, 0444. No     ║ 26-08-29 ║
║                                ║ documented safe value set. G-17 stays UNCERTAIN  ║          ║
║ amdgpu.sg_display              ║ YES at v7.2 — amdgpu_drv.c, int, 0444, "-1 =     ║ 26-08-29 ║
║                                ║ auto (default), 0 = disable". Upstream's own     ║          ║
║                                ║ comment is symptom-gated. Basis for G-20         ║          ║
║ pp_power_profile_mode          ║ Requires power_dpm_force_performance_level=      ║ 26-08-16 ║
║ precondition                   ║ manual, which also hands sclk/mclk/pcie level    ║          ║
║                                ║ selection to userspace; the profiling modes      ║          ║
║                                ║ disable clock and power gating. Basis for G-5    ║          ║
║ RADV_PERFTEST flag set         ║ nggc = NGG culling for GFX11+ (gfx1151 is        ║ 26-08-16 ║
║                                ║ GFX11.5). Adjacent and NOT to be set here: nosam ║          ║
║                                ║ disables the all-VRAM-CPU-visible optimizations, ║          ║
║                                ║ dmashaders targets non-resizable-BAR systems     ║          ║
║ MESA_VK_WSI_PRESENT_MODE       ║ DOCUMENTED override of the client present mode:  ║ 26-08-16 ║
║                                ║ fifo, relaxed, mailbox, immediate. Basis for G-7 ║          ║
║ MESA_SHADER_CACHE_MAX_SIZE     ║ number + optional K/M/G, gigabytes assumed, 1 GB ║ 26-08-16 ║
║                                ║ if unset. MESA_DISK_CACHE_SINGLE_FILE=1 switches ║          ║
║                                ║ to the Fossilize DB, which does NOT honour the   ║          ║
║                                ║ size limit — G-12                                ║          ║
║ GSK_RENDERER accepted values   ║ help, broadway, cairo, opengl, gl, vulkan —      ║ 26-08-29 ║
║                                ║ docs.gtk.org at library version 4.23.3. "ngl" is ║          ║
║                                ║ NOT in the documented set; gl selects the        ║          ║
║                                ║ OpenGL renderer. The shipped value is correct    ║          ║
║ which GTK release renamed ngl  ║ UNCERTAIN. The old GL renderer was removed in    ║ 26-08-29 ║
║                                ║ the 4.18 series (apps log "The old GL renderer   ║          ║
║                                ║ has been removed"); the exact rename version is  ║          ║
║                                ║ NOT verifiable from the docs. Do not assert one  ║          ║
║ RADV descriptor heap           ║ DEFAULT-ON. RADV_DEBUG=noheap disables VK_EXT_   ║ 26-08-05 ║
║                                ║ descriptor_heap; heap is gone from               ║          ║
║                                ║ RADV_EXPERIMENTAL                                ║          ║
║ vm zram sysctl recipe          ║ ArchWiki Zram, re-read: swappiness 180,          ║ 26-08-29 ║
║                                ║ watermark_boost_factor=0, watermark_scale_       ║          ║
║                                ║ factor=125, page-cluster=0. Three of the four    ║          ║
║                                ║ are satisfied on this host — G-3                 ║          ║
║ CachyOS vendor sysctl payload  ║ cachyos-settings 1:1.4.0-1 ships TWELVE keys in  ║ 26-08-29 ║
║                                ║ 70-cachyos-settings.conf, including swappiness   ║          ║
║                                ║ 100, page-cluster 0 and nmi_watchdog 0. It sets  ║          ║
║                                ║ NEITHER watermark key                            ║          ║
║ ntsync currency                ║ CONFIG_NTSYNC=m in linux-cachyos. ntsync is the  ║ 26-08-15 ║
║                                ║ default; PROTON_NO_NTSYNC=1 is the opt-out. The  ║          ║
║                                ║ profile neither sets nor forces it, correctly    ║          ║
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
║ MangoHud #1794                 ║ STILL OPEN — cpu_power reads 0 when cpu_temp is  ║ 26-08-29 ║
║                                ║ active, reported on a RAPL-sourced Zen 5         ║          ║
║                                ║ desktop. The shipped combination since 7.195.0   ║          ║
║                                ║ is cpu_stats ON with cpu_temp OFF, which is      ║          ║
║                                ║ exactly the pairing the issue does not affect    ║          ║
║ netdev_budget attribution      ║ Kernel defaults 300 / 2000. The 600/4000 pair is ║ 26-07-27 ║
║                                ║ RED HAT's, NOT ESnet's — ESnet recommends the    ║          ║
║                                ║ defaults. Both gate on softnet column 3,         ║          ║
║                                ║ measured 0 by T0-5                               ║          ║
║ nftables                       ║ NO UPSTREAM RULE either way. Gentoo uses the     ║ 26-07-27 ║
║ invalid-before-loopback        ║ profile's order; nftables.org and ArchWiki put   ║          ║
║                                ║ loopback first. KEEP                             ║          ║
║ NM vs resolved DNS precedence  ║ systemd #33973 closed-completed — per-link DHCP  ║ 26-08-29 ║
║                                ║ DNS outranks global DNS=. Domains=~. is NOT the  ║          ║
║                                ║ fix (#33579, still OPEN). The host pins nothing, ║          ║
║                                ║ so the problem has no surface here               ║          ║
║ resolv.conf mode on this host  ║ FOREIGN (T0-8) — not resolved's stub, so the     ║ T0-8     ║
║                                ║ managed drop-in binds only resolved-routed       ║          ║
║                                ║ queries. Low impact, no edit                     ║          ║
║ MES firmware timeline (gfx1151 ║ 2025-11-19 update -> 2025-12-01 REVERT ->        ║ 26-08-15 ║
║ hang)                          ║ 2026-02-25 re-land (=0x86) -> 2026-05-07 update, ║          ║
║                                ║ still the head. First tag shipping 0x86 =        ║          ║
║                                ║ 20260309. UNIT VERIFIED 2026-08-14: MES 0x91 /   ║          ║
║                                ║ KIQ 0x75. Given the revert precedent, advise     ║          ║
║                                ║ "newest tag", never a minimum                    ║          ║
║ POWERDEVIL_NO_DDCUTIL=1        ║ EXACT variable PowerDevil reads. Not a silent    ║ 26-07-25 ║
║                                ║ no-op                                            ║          ║
║ nmi_watchdog vendor            ║ CachyOS 70-cachyos-settings.conf already sets    ║ 26-08-29 ║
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
```

**Known-stale sources — do not cite:** `wireless.docs.kernel.org` for `pcie_aspm` semantics
(pre-6.9 text; Helgaas's v6.9 fix, commit 2e0239d47d75, is the correction); kernelconfig.io for
Kconfig introduction versions; any source attributing the 600/4000 netdev pairing to ESnet; any
pre-4.18 GTK page for the `GSK_RENDERER` value set.

---

## 5. Corrections this rebase makes

Binding. Do not re-raise anything this list withdraws. The previous edition's corrections stand
except where explicitly reversed here.

1. **The pin is the 7.195.0 PAIR, not a single script.** Every count, every census and every
   verify-surface attribution in a pre-7.177.0 edition describes an artifact that no longer
   exists. `KERNEL_PARAMS` is 14, `ENV_VARS` is 9, `PKGS_ADD` is 17, Sigma is **5,303 B**, and
   the count tripwires are **20 install / 18 verify** rather than one list of 21.
2. **Both of the previous edition's FIX-shaped items shipped, and one of them inverts a
   framing.** T2-6 is closed: `_vss_nm` now asserts `autoconnect-retries-default=0` **first**,
   under `_chk_file`, because a `_vss_*` sub asserts in emission order. The general shape stays
   true — a literal hardcoded in a generator body still needs a hand-written `_chk_grep` — but
   the specific instance is no longer an example of an unasserted value.
3. **`fsck.mode` reversed to `force` at 7.195.0.** The 7.158.0 edition's shipped TUNE has been
   undone by the maintainer. Any brief still reporting `auto` — including the previous
   edition's §7 fence comment "auto since 7.158.0 — NOT force" — is stale. The ext4 cost that
   motivated the original change is unchanged and is recorded at T3-3.
4. **The `.ry.orig` first-adoption preserve is GONE (7.176.0), and T1-4 is void.** Install
   carries zero `.ry.orig` references. Backups are now `.ry.bak` only, for the four
   boot-critical destinations plus `/etc/fstab`, and they live **outside the destination tree**
   in `~/ry-install/backups` under slash-encoded names (`/etc/fstab` -> `_etc_fstab.ry.bak`). A
   brief that describes a one-time user-file preserve, or that looks for `.ry.bak` beside the
   managed file, is describing 7.175.x.
5. **`FSR4_WATERMARK` is not merely "not a performance variable" — it no longer exists.** The
   previous edition's correction 6 said the right thing about the wrong artifact. Three FSR4
   variables have passed through `ENV_VARS` and out; none ships at 7.195.0. Do not report one
   missing, and do not cite one as evidence of anything.
6. **MangoHud `cpu_stats` is ACTIVE.** T1-1 shipped in one direction at `<= 7.160.0` and was
   reversed at 7.195.0. The HUD is 19 active directives. `cpu_temp` remains commented, which is
   the correct side of MangoHud #1794.
7. **`amdgpu.gttsize` is deprecated upstream and must not be proposed.** The previous edition
   listed it beside `ttm.pages_limit` as one of "two real knobs". It is a real knob upstream has
   scheduled for removal, and its permission is 0600, not 0644. `ttm.pages_limit` is the
   supported one (G-2).
8. **G-3 was overstated and is now narrowed.** "The profile carries two of the four" was true of
   the profile in isolation and false of the host: the vendor file supplies `page-cluster=0`,
   and 7.195.0 added `watermark_scale_factor=125`. Three of four are satisfied; only swappiness
   differs, and it differs against a wiki value (180) rather than a kernel default.
9. **The `--verify` OK count in any prior edition is VOID, not stale-by-a-little.** The host is
   deployed at **7.165.0** and the pair ships **7.195.0**; thirty releases separate them,
   including three that moved array counts. The 268 figure describes a host state that no longer
   corresponds to any shipped artifact. **Do not quote an OK count until a post-deploy run
   produces one** (§8g).
10. **The checksum path is a universal content backstop, and every "unasserted value" finding
    must be stated at that precision.** `_verify_static_checksum` runs `_vsc_check_one` over
    **all seventeen destinations, both user files included**, comparing a full SHA256 of the
    regenerated bytes against the installed bytes. So a hand-edit to any managed file fails
    `--verify` whether or not a `_chk_grep` names the value. The previous edition's T2-6 framing
    — "a hand-edit or a competing drop-in that removes it passes `--verify` clean" — was half
    right: the **hand-edit** half was already covered by the checksum, and only the **competing
    drop-in** half was genuinely invisible, because an override in a *different* file cannot
    move the managed file's hash. A missing `_chk_grep` costs diagnosability and
    external-override coverage, not detection. T1-5 is the same shape and carries the same
    qualifier.
11. **The verify surface now tests efficacy in one place, and the blind-spot claim must be
    scoped accordingly.** `_vrk_param_rejects` reads the boot ring buffer and matches kernel
    parser complaints against managed tokens in two tiers — FAIL when a complaint names a
    managed **key**, WARN when it quotes a managed **value**. That is a direct answer to the
    class of gap `amd_iommu=on` exposed. Everything else is still presence-only.
12. **Upstream moved and the brief moved with it:** mainline is 7.2.0 final, linux-cachyos is
    7.2.2-1 (off the 7.1 line entirely), and Mesa's `VERSION` is now a fetched 26.3.0-devel
    rather than a carried one. The `source_unreachable` marker is retired.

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
   window, **and that gate now lives only in ry-install** — running ry-verify alone neither
   opens nor closes the window, which is the correct separation but worth stating.
7. **sdboot-manage drop-in override path** — a packaged drop-in can replace `LINUX_OPTIONS`
   entirely. WARN-only (T4-3 / T4-5).
8. **No sleep path** — all five sleep/suspend/hibernate targets masked, so an always-on box
   never gets the "locked on resume" checkpoint. Deliberate.
9. **RAPL stays restricted.** `energy_uj` is mode 400 and the permission drop-in is declined
   (T2-3) — a posture *win*, and doubly moot now that MangoHud sources `cpu_power` from the APU
   metric.
10. **UMIP restored** — `clearcpuid=umip` removed at 7.160.0. The descriptor-table base leak is
    closed and the kernel is untainted.
11. **NEW — the user files have no backup at all.** 7.176.0 removed the `.ry.orig` preserve, so
    `10-environment.conf` and `MangoHud.conf` are overwritten wholesale on every deploy with
    nothing retained. This is not a security exposure in the attack-surface sense; it is a
    **data-loss** exposure, and it is the reason G-9's logging block must not be hand-added to
    the managed file.
12. **The generalizable lesson from the `.ry.orig` dead-code window** (7.109.0 - 7.135.0, 13 of
    17 destinations overwritten with no backup; fixed at 7.135.1, then the mechanism removed
    outright at 7.176.0): **presence of a guard in source is not evidence the guard runs.** Any
    claim of the form "X is protected because the code does Y" needs a behavioral probe. T0-7
    was that probe — and its own result is now historical.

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
cat /sys/module/mt7925e/parameters/disable_aspm                # Y or 1 — endpoint option live

# T0-3  root FS type. Expect ext4 — this is the cost side of fsck.mode=force (T3-3)
findmnt -no FSTYPE,OPTIONS /
findmnt -no TARGET,OPTIONS -t ext4                             # noatime,lazytime,commit=10

# T0-4  sensors and RAPL permissions
for d in /sys/class/hwmon/hwmon*; echo $d (cat $d/name); end    # resolve by NAME, never index
sensors 2>/dev/null | grep -A2 '^k10temp'                      # expect Tctl only, no Tdie/Tccd
stat -c '%a %n' /sys/class/powercap/*/energy_uj                # expect 400 — root-only (T2-3)

# T0-5  softnet_stat squeezed column. Expect 0 on all 32 CPUs
awk '{print strtonum("0x" $3)}' /proc/net/softnet_stat | sort -n | uniq -c

# T0-6  EPP mechanics
cat /sys/devices/system/cpu/amd_pstate/dynamic_epp             # expect: disabled
grep -c 'amd_dynamic_epp' /proc/cmdline                        # expect 0 — must not be set

# T0-7  backup inventory. .ry.bak lives OUTSIDE the destination tree since 7.176.0
ls -l ~/ry-install/backups/                                    # slash-encoded _etc_fstab.ry.bak etc
find /etc /boot -maxdepth 3 -name '*.ry.orig' 2>/dev/null      # any hit is a LEGACY leftover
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
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor                # performance
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference   # performance
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_available_preferences # performance only
cat /sys/devices/system/cpu/amd_pstate/status                            # active
cat /sys/devices/system/cpu/amd_pstate/prefcore                          # enabled
cat /sys/devices/system/cpu/cpufreq/boost                                # 1
cat /sys/class/drm/card*/device/power_dpm_force_performance_level        # high
cat /sys/block/nvme*n*/queue/scheduler                                   # [none] on every NVMe
```

**Gaming measurement (§3d). Frame the run with power first, then A/B one variable:**

```fish
# G-1  power frame. 85 W sustained means the box is power-bound
sudo turbostat --quiet --show PkgWatt,CorWatt,GFXWatt,Busy%,Bzy_MHz,PkgTmp --interval 10 --num_iterations 60

# G-2  memory budget while a title runs. Read gtt WITH vram — vram is the carveout only
cat /sys/class/drm/card*/device/mem_info_vram_total /sys/class/drm/card*/device/mem_info_vram_used
cat /sys/class/drm/card*/device/mem_info_gtt_total  /sys/class/drm/card*/device/mem_info_gtt_used
cat /sys/module/ttm/parameters/pages_limit                     # ceiling in pages, 4 KiB each

# G-3  is zram ever touched? A never-swapping session makes the swappiness residue inert
swapon --show; zramctl
grep -E '^(pswpin|pswpout)' /proc/vmstat                       # non-zero => the G-3 gate is open
sysctl vm.swappiness vm.page-cluster vm.watermark_scale_factor vm.watermark_boost_factor
systemd-analyze cat-config sysctl.d | grep -nE 'page-cluster|swappiness|watermark'  # who sets what

# G-4  mitigation state, per vulnerability
grep -r . /sys/devices/system/cpu/vulnerabilities/ 2>/dev/null

# G-5  what the DPM decision forecloses. profile_peak/manual are T5-gated
cat /sys/class/drm/card*/device/pp_power_profile_mode          # current mode table
cat /sys/class/drm/card*/device/pp_dpm_sclk                    # levels; * marks active

# G-6/G-7  are the Mesa levers set? Expect NOT SET — they are candidates, not shipped
systemctl --user show-environment | grep -c 'RADV_PERFTEST\|MESA_VK_WSI_PRESENT_MODE'

# G-9  can the HUD produce evidence at all? Expect 0 today — that is the finding
grep -c 'output_folder\|log_duration\|toggle_logging' ~/.config/MangoHud/MangoHud.conf

# G-14  installed Proton builds (A2). Compare against 11.0-20260703
pacman -Q 2>/dev/null | grep -i proton
ls -1 ~/.steam/root/compatibilitytools.d 2>/dev/null

# G-21  has epp_boost landed in the running kernel? Expect ABSENT
ls /sys/module/amd_pstate/parameters/ 2>/dev/null               # no epp_boost entry expected
```

**Cmdline tokens and their removals:**

```fish
grep -o 'fsck\.mode=[a-z]*' /proc/cmdline             # force since 7.195.0 — reversed from auto
grep -o 'iommu=pt\|ipv6\.disable=[^ ]*' /proc/cmdline # pt + 1; amd_iommu= is GONE (T3-5)
grep -c 'amd_iommu\|clearcpuid' /proc/cmdline         # 0 — both removed
grep -o 'pcie_aspm[^ ]*\|mt7925e[^ ]*' /proc/cmdline
grep -o 'processor\.max_cstate=[^ ]*\|amd_pstate=[^ ]*' /proc/cmdline
grep -c 'nowatchdog\|tsc=reliable\|8250\|preempt=\|mitigations=' /proc/cmdline   # 0 — none shipped
awk '{print NF}' /proc/cmdline                        # 16 = 14 managed + rw + root=UUID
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
grep -h '^options' /boot/loader/entries/*.conf | grep -v fallback        # 14 tokens + rw + root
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
grep -c 'global-dns' /etc/NetworkManager/conf.d/99-cachyos-nm.conf   # 0 — removed 7.147.0
journalctl -b -u NetworkManager | grep -c 'link timed out'   # the wlan0 drop G-8 rides on
iw reg get | grep -i country                                 # US
```

**Firewall and units:**

```fish
sudo nft list chain inet filter input   # policy drop; invalid-drop FIRST, then est/rel, then lo
sudo nft -c -f /etc/nftables.conf
grep -c '^ *icmpv6' /etc/nftables.conf  # 1 — the base accept, shipped 7.159.0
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
grep -c '^[A-Z]' ~/.config/environment.d/10-environment.conf   # 9 variables since 7.195.0
grep -c '^GSK_RENDERER=gl' ~/.config/environment.d/10-environment.conf   # 1 — ngl -> gl
grep -c 'FSR4\|PROTON_FSR4' ~/.config/environment.d/10-environment.conf  # 0 — none ship
command -q gtk4-demo; and GSK_RENDERER=help gtk4-demo 2>&1 | head -n 12   # accepted value set
grep -c '^cpu_stats' ~/.config/MangoHud/MangoHud.conf     # 1 — ACTIVE since 7.195.0 (T1-1)
grep -c '^cpu_temp' ~/.config/MangoHud/MangoHud.conf      # 0 — still commented (MangoHud #1794)
grep -c '^[a-z]' ~/.config/MangoHud/MangoHud.conf         # 19 active directives
```

**Version and drift, both scripts:**

```fish
./ry-install.fish --version; ./ry-verify.fish --version   # MUST match — lockstep
./ry-verify.fish            # full run; record the OK count as the new baseline
./ry-verify.fish --check    # silent; exit 0 clean, 10 drift
```

**`grep -c` exits 1 with no output on zero matches.** Read every zero-hit assertion above as
"exit 1 or `0`", not as a failure. `rg` is equivalent for these, but sandbox rg 14.1.0 carries a
false-negative bug — re-confirm zero-hit results with `grep` or `python3`.

**A removed `ENV_VARS` member persists in a LIVE session, and an added one is absent from it.**
`systemd --user` neither imports nor drops a variable retroactively, so after the 7.195.0
deploy an old session still exports `PROTON_FSR4_INDICATOR` and still reports
`GSK_RENDERER=ngl` until the next login. Both directions are §8f Tier-3 — a session-lifetime
question, never drift.

---
## 8. Reference data

All values live-evaluated from the 7.195.0 scripts — **both of them**, with every shared value
cross-checked for equality. **No line numbers appear in this edition.** Locate a symbol.

### 8a. Count oracle — 21 keys, asserted by two `_ir_validate_counts` tables

The oracle is no longer one list. `ry-install.fish` carries **20** tripwire literals and
`ry-verify.fish` carries **18**; the union is 21 keys, and the asymmetry is by design — each
script asserts only what it actually owns.

```
║ KEY                            ║ COUNT ║ INSTALL ║ VERIFY ║
║────────────────────────────────║───────║─────────║────────║
║ KERNEL_PARAMS                  ║ 14    ║ yes     ║ yes    ║
║ MKINITCPIO_HOOKS               ║ 11    ║ yes     ║ yes    ║
║ MKINITCPIO_MODULES             ║ 1     ║ yes     ║ yes    ║
║ MKINITCPIO_COMPRESSION_OPTIONS ║ 1     ║ yes     ║ yes    ║
║ LOGIND_IGNORE_KEYS             ║ 8     ║ yes     ║ yes    ║
║ ENV_VARS                       ║ 9     ║ yes     ║ yes    ║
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
║ _RY_ARGPARSE_SPEC              ║ 3 / 5 ║ yes     ║ yes    ║
```

**Two globals legitimately differ across the pair and are declared exceptions:**
`_RY_ARGPARSE_SPEC` (install `h/help v/version install-file=`; verify
`--exclusive=verify,check h/help v/version verify check`) and `_RY_TMPDIR_GLOBS`. Anything else
diverging is a lockstep failure, not a variation.

**Movement since the last edition:** `KERNEL_PARAMS` 15 -> 14, `ENV_VARS` 10 -> 9, `PKGS_ADD`
16 -> 17, `_RY_ARGPARSE_SPEC` 6 -> 3/5. `SYSCTL_VALUES` reads 9 both editions **and its contents
changed anyway** — `vm.swappiness=150` out, `vm.watermark_scale_factor=125` in. That is the
third recorded instance of the oracle failing to see a real change, after a zero-delta body edit
and a `KERNEL_PARAMS` round-trip. **Count parity is evidence of nothing.** Only the embedded
bodies (§8e) catch every class.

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

### 8b. Perf scalars, maxima, and the seventeen change sites

```
║ GLOBAL                  ║ VALUE          ║ CEILING                                        ║
║─────────────────────────║────────────────║────────────────────────────────────────────────║
║ CPUPOWER_GOVERNOR       ║ performance    ║ AT MAX (regex ^[a-z][a-z0-9_-]*$)              ║
║ GPU_DPM_LEVEL           ║ high           ║ CLOSED at high (T5) — not the same as at max   ║
║ EPP_PREFERENCE          ║ performance    ║ AT MAX (_RY_EPP_LEVELS, 5 members)             ║
║ EXPECTED_SCALING_DRIVER ║ amd-pstate-epp ║ NO MAX — VERIFY-ONLY GLOBAL, absent from ry-   ║
║                         ║                ║ install entirely; tunes NOTHING                ║
║ BLACKLIST_AMDXDNA       ║ false          ║ boolean; false + amd_iommu=off was a preflight ║
║                         ║                ║ refusal — now unreachable, the token is gone   ║
```

`_RY_EPP_LEVELS`: `default performance balance_performance balance_power power`.
`_RY_DPM_LEVELS` (9): `auto low high manual profile_standard profile_min_sclk profile_min_mclk
profile_peak perf_determinism`. Domain validation lives in `_ir_validate_keys` **in both
scripts**, with wording that differs on purpose ("refuse to deploy" vs "refuse to run").
Re-probed at 7.195.0: shipped values rc 0 on both sides, all four validators silent.
**`_err_loud` exits rather than returns** — run each negative case in its own subprocess.

**`EXPECTED_SCALING_DRIVER` moved out of the installer.** It is declared only in
`ry-verify.fish`, alongside `EXPECTED_VULKAN_PKGS`; `BOOT_SPACE_CRIT`/`BOOT_SPACE_WARN` moved
the other way and are install-only. A parity check that expects every global on both sides will
report four false failures.

**A full perf-value change now touches 17 sites, not 11. Enumerate all of them in any TUNE.**

```
║ #    ║ FILE                 ║ CARRIES                                                  ║
║──────║──────────────────────║──────────────────────────────────────────────────────────║
║ 1-2  ║ both scripts         ║ set -g CPUPOWER_GOVERNOR performance                     ║
║ 3-4  ║ both scripts         ║ set -g GPU_DPM_LEVEL high + its trailing comment         ║
║ 5-6  ║ both scripts         ║ set -g EPP_PREFERENCE performance (line also holds       ║
║      ║                      ║ _RY_EPP_LEVELS)                                          ║
║ 7-8  ║ both scripts         ║ udev generator comment "# AMD P-State EPP performance    ║
║      ║                      ║ (maximum CPPC hint)"                                     ║
║ 9-10 ║ both scripts         ║ udev generator comment "# GPU performance level (gfx1151 ║
║      ║                      ║ clock-floor; forced high)"                               ║
║ 11   ║ ry-install README    ║ managed-files row: governor (`performance`)              ║
║ 12   ║ ry-install README    ║ managed-files row: NVMe none, P-State EPP, DPM `high`    ║
║ 13   ║ ry-install README    ║ Service Keys row: CPUPOWER_GOVERNOR | performance        ║
║ 14   ║ ry-install README    ║ Service Keys row: GPU_DPM_LEVEL | high                   ║
║ 15   ║ ry-install README    ║ Service Keys row: EPP_PREFERENCE | performance           ║
║ 16   ║ ry-install CHANGELOG ║ new entry inserted after the preamble                    ║
║ 17   ║ ry-verify CHANGELOG  ║ new entry — the lockstep bump forces one                 ║
```

**Three NON-sites**, recorded so they are neither re-added nor silently lost: the udev
generator's `--description` carries no perf value and is a LOCATE anchor only; ry-install's
README Tuning Notes does not restate values and **must not** be re-enriched; and **ry-verify's
README names the perf axes without carrying a single value** — its Checks table says "GPU DPM
level, CPU governor, EPP" as *scope*, not as data, and editing it during a perf change is wrong.
**Two sites follow automatically:** the udev generator interpolates `$EPP_PREFERENCE` and
`$GPU_DPM_LEVEL`, and `_vss_udev` greps for the interpolated values, so both track any change.
Verify by re-rendering the udev body, not by reading lines.

**Grep traps:** `powersave` has 4 hits and only the governor global is in scope — the rest is
`NM_WIFI_POWERSAVE` plumbing. `balance_performance` has exactly 1 hit, the surviving
`_RY_EPP_LEVELS` member. Do not edit the phrase "clock-floor" — it is accurate under `high` and
consistent across the generator and verify paths in both scripts. `grep -ci 'audit\|spec'`
reports false hits from `_RY_ARGPARSE_SPEC` and "inspect"; real audit refs are **0** in all
shipped files.

**Measured deltas from the last perf change** (7.128.0): udev 657 -> 639 B (-18), cpupower
113 -> 115 B (+2) — the split was value substitution -6 and comment edits -10. A revision
predicting -6 by omitting the comment edits was wrong. **The 17-file total is now 5,303 B**;
predict against that figure and against an unchanged 639 B udev body. **On a re-apply use
verbatim strings — never paraphrase edit wording from memory. The acceptance test is reproducing
the predicted SHAs, not a passing functional battery.**

### 8c. Configured values

**KERNEL_PARAMS (14, sorted as emitted):** `amd_pstate=active` `btusb.enable_autosuspend=n`
`fsck.mode=force` `fsck.repair=yes` `iommu=pt` `ipv6.disable=1` `mt7925e.disable_aspm=1`
`nvme_core.default_ps_max_latency_us=0` `pcie_aspm.policy=performance`
`processor.max_cstate=1` `quiet` `split_lock_detect=off` `usbcore.autosuspend=-1`
`zswap.enabled=0`. Emitted cmdline = these 14 plus `rw` and `root=UUID=` — **sixteen fields.**
`amd_iommu=on` is gone (T3-5) and `fsck.mode` reads `force`, not `auto` (T3-3).

```
║ TOKEN                               ║ IN kernel-parameters.txt ║ CITE INSTEAD        ║
║─────────────────────────────────────║──────────────────────────║─────────────────────║
║ amd_pstate=                         ║ YES                      ║ —                   ║
║ iommu= (the pt half)                ║ YES; pt = passthrough    ║ —                   ║
║ processor.max_cstate=               ║ YES                      ║ —                   ║
║ split_lock_detect=                  ║ YES                      ║ —                   ║
║ usbcore.autosuspend=                ║ YES                      ║ —                   ║
║ pcie_aspm= (policy= is a modparam)  ║ pcie_aspm= only          ║ pcie/Kconfig        ║
║ mitigations= (G-4 candidate)        ║ YES                      ║ —                   ║
║ transparent_hugepage= (G-11)        ║ YES                      ║ —                   ║
║ amd_dynamic_epp= (never set)        ║ YES                      ║ —                   ║
║ fsck.mode= / fsck.repair=           ║ NO — systemd-side        ║ systemd-fsck(8)     ║
║ ipv6.disable=                       ║ NO                       ║ networking docs     ║
║ zswap.enabled=                      ║ NO                       ║ admin-guide/mm      ║
║ nvme_core.default_ps_max_latency_us ║ NO — module param        ║ drivers/nvme        ║
║ btusb.enable_autosuspend=           ║ NO — module param        ║ drivers/bluetooth   ║
║ mt7925e.disable_aspm=               ║ NO — module param        ║ mt76/mt7925/pci.c   ║
║ ttm.pages_limit (G-2)               ║ NO — module param        ║ ttm/ttm_tt.c        ║
║ amdgpu.ppfeaturemask (G-17)         ║ NO — module param        ║ amdgpu/amdgpu_drv.c ║
║ amdgpu.sg_display (G-20)            ║ NO — module param        ║ amdgpu/amdgpu_drv.c ║
║ amdgpu.gttsize (DEPRECATED)         ║ NO — module param        ║ do not propose      ║
```

**ENV_VARS (9, `~/.config/environment.d/10-environment.conf`, 0600):** `DXVK_LOG_LEVEL=none`
**`GSK_RENDERER=gl`** `MANGOHUD=1` `MESA_SHADER_CACHE_MAX_SIZE=16G` `POWERDEVIL_NO_DDCUTIL=1`
`PROTON_LOCAL_SHADER_CACHE=1` `VKD3D_DEBUG=none` `VKD3D_SHADER_DEBUG=none` `WINEDEBUG=-all`.
**`GSK_RENDERER` changed value at 7.195.0, `ngl` -> `gl`** — GTK's documented renderer set at
library version 4.23.3 is `help|broadway|cairo|opengl|gl|vulkan` and no longer contains `ngl`,
so the shipped value is the correct current spelling of the same workaround (GTK4 off its Vulkan
renderer, which aborts on gfx1151). **No FSR4 variable ships** — `PROTON_FSR4_INDICATOR` left at
7.195.0, `FSR4_WATERMARK` at 7.185.0 and the two upgrade variables at 7.154.0.
`PROTON_ENABLE_WAYLAND=1` left after 7.155.0. No drirc, no ttm/amdgpu module params, no ICD pin.
`_vre_envvars` and the static user check both iterate the array, so a member added or removed
here needs **no verifier edit**.

**SYSCTL_VALUES (9, `/etc/sysctl.d/95-ry-overrides.conf`, priority 95):**
`kernel.nmi_watchdog=0` `net.core.default_qdisc=fq` `net.ipv4.tcp_congestion_control=bbr`
`net.ipv4.tcp_notsent_lowat=16384` `net.ipv4.tcp_slow_start_after_idle=0`
`vm.compaction_proactiveness=0` `vm.max_map_count=2147483642` `vm.watermark_boost_factor=0`
**`vm.watermark_scale_factor=125`**. Stored `k=v`, emitted `k = v` — normalize whitespace in any
parity check. **`vm.swappiness=150` was removed and `vm.watermark_scale_factor=125` added; the
count did not move.** Both `netdev_budget` keys were removed at 7.157.0; an absent key leaves
the kernel default. **The generator emits ONE header comment and then exactly one `key = value`
line per entry — it does not annotate individual keys and never did.** **Known non-defect:** in
a non-initial network namespace the `net.*` keys fail ENOENT because those tables are init_net
only — a container signature, not a host fault.

**Vendor interaction, measured this rebase:** `cachyos-settings 1:1.4.0-1` ships
`/usr/lib/sysctl.d/70-cachyos-settings.conf` with **twelve** keys — `vm.swappiness=100`,
`vm.vfs_cache_pressure=50`, `vm.dirty_bytes`, **`vm.page-cluster=0`**,
`vm.dirty_background_bytes`, `vm.dirty_writeback_centisecs`, **`kernel.nmi_watchdog=0`**,
`kernel.unprivileged_userns_clone=1`, `kernel.printk`, `kernel.kptr_restrict=2`,
`net.core.netdev_max_backlog=4096`, `fs.file-max`. It sets **neither watermark key**. Priority
95 loads after 70, so the profile's `nmi_watchdog=0` wins a tie it did not need to contest, and
its two watermark keys are genuinely additive. **Do not add `vm.page-cluster` — the vendor owns
it.**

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
modconf kms keyboard sd-vconsole block filesystems fsck — **byte-identical to Arch mkinitcpio
41.1's shipped default**; COMPRESSION zstd with `COMPRESSION_OPTIONS=(-3)`; explicit
`BINARIES=()` / `FILES=()`. `_vmh_order_checks` enforces **eleven** HOOKS constraints; a
systemd-after-sd-vconsole swap returns **2**, not 1, because that permutation breaks two ordered
pairs.

**Service keys are now 15 install / 16 verify.** The block is byte-identical across the pair
except for one line: `EXPECTED_SCALING_DRIVER` exists only in ry-verify. Only two keys reach
their destination under their own name (`COUNTRY`; `LOGIND_IGNORE_KEYS` -> 8 `Handle*Key=ignore`
lines); the rest are **renamed on the way out** (`BT_AUTO_ENABLE`->`AutoEnable`,
`EPP_PREFERENCE`->udev `ATTR{cpufreq/energy_performance_preference}`,
`CPUPOWER_GOVERNOR`->`GOVERNOR=`, `RESOLVED_MDNS`->`MulticastDNS=`), **so grepping a generated
file for a script variable name returns nothing.** `EXPECTED_SCALING_DRIVER` writes nothing at
all, and `BLACKLIST_AMDXDNA=false` emits nothing. **The block declares 17 globals install-side
and 18 verify-side; `_RY_DPM_LEVELS` and `_RY_EPP_LEVELS` are internal validation arrays with no
README representation — strip them before any parity comparison, and expect 15 / 16 after the
strip.** **The sdboot generator emits `REMOVE_EXISTING=` before `OVERWRITE_EXISTING=` while the
README table follows declaration order; never "fix" the table to emission order.**

### 8d. Generated-file byte anchors

```
║ FILE                                             ║ 7.163.0 ║ 7.195.0 ║ DELTA ║
║──────────────────────────────────────────────────║─────────║─────────║───────║
║ /boot/loader/loader.conf                         ║ 89      ║ 89      ║       ║
║ /etc/kernel/cmdline                              ║ 343     ║ 331     ║ -12   ║
║ /etc/sdboot-manage.conf                          ║ 535     ║ 523     ║ -12   ║
║ /etc/mkinitcpio.conf                             ║ 276     ║ 276     ║       ║
║ /etc/systemd/resolved.conf.d/99-cachyos-resolved ║ 90      ║ 90      ║       ║
║ /etc/systemd/logind.conf.d/99-cachyos-logind     ║ 292     ║ 292     ║       ║
║ NetworkManager-dispatcher.service.d/logging.conf ║ 127     ║ 127     ║       ║
║ /etc/NetworkManager/conf.d/99-cachyos-nm.conf    ║ 186     ║ 186     ║       ║
║ /etc/iw-regdomain                                ║ 88      ║ 88      ║       ║
║ /etc/bluetooth/main.conf                         ║ 147     ║ 147     ║       ║
║ /etc/nftables.conf                               ║ 1,059   ║ 1,059   ║       ║
║ /etc/default/cpupower-service.conf               ║ 115     ║ 115     ║       ║
║ /etc/sysctl.d/95-ry-overrides.conf               ║ 376     ║ 388     ║ +12   ║
║ /etc/udev/rules.d/99-ry-perf.rules               ║ 639     ║ 639     ║       ║
║ /etc/modprobe.d/60-ry-modules.conf               ║ 177     ║ 177     ║       ║
║ ~/.config/environment.d/10-environment.conf      ║ 299     ║ 281     ║ -18   ║
║ ~/.config/MangoHud/MangoHud.conf                 ║ 555     ║ 495     ║ -60   ║
║──────────────────────────────────────────────────║─────────║─────────║───────║
║ TOTAL (17 managed files)                         ║ 5,393   ║ 5,303   ║ -90   ║
```

The udev rule at **639 B** and the **5,303 B** total are the anchors for any perf-value change.
None of the deltas above is perf. **The cmdline and sdboot rows move together by construction**
— `KERNEL_PARAMS` is emitted twice, so a 12-byte token change shows as -12 in each and -24 in
the total; a row that moves alone means an edit that is not in the array. **A byte-anchor table
cannot represent every change** — `/etc/mkinitcpio.conf` once changed content at a zero byte
delta, and `SYSCTL_VALUES` just changed contents at a constant count, which is why §8e exists.
**Measure as written files** (`$fn > tmp; stat -c %s`), never `string collect`.

### 8e. Generated bodies — all seventeen, byte-exact

Rendered from the 7.195.0 generators under the §10 harness, **3/3 deterministic**; sorted
per-file manifest sha `34b27247cdcccfe9` (method in §10 — comparable only across rebases using
the same method). **Every body was also rendered from `ry-verify.fish` and compared: all
seventeen are byte-identical across the pair, Sigma 5,303 B on each side.** All seventeen were
diffed against the 7.163.0 r2 fences; **five came back different and are marked CHANGED.**
Reproduce before diffing; do not diff against a prior edition's fences without re-rendering.

**`/boot/loader/loader.conf`** (89 B):

```
# systemd-boot loader configuration
default @saved
timeout 0
console-mode keep
editor no
```

**`/etc/kernel/cmdline`** (331 B, **CHANGED**):

```
rw root=UUID=12345678-1234-1234-1234-123456789abc amd_pstate=active btusb.enable_autosuspend=n fsck.mode=force fsck.repair=yes iommu=pt ipv6.disable=1 mt7925e.disable_aspm=1 nvme_core.default_ps_max_latency_us=0 pcie_aspm.policy=performance processor.max_cstate=1 quiet split_lock_detect=off usbcore.autosuspend=-1 zswap.enabled=0
```

**`/etc/sdboot-manage.conf`** (523 B, **CHANGED**):

```
# sdboot-manage configuration — changes require: sudo sdboot-manage gen && sudo sdboot-manage update
LINUX_OPTIONS="amd_pstate=active btusb.enable_autosuspend=n fsck.mode=force fsck.repair=yes iommu=pt ipv6.disable=1 mt7925e.disable_aspm=1 nvme_core.default_ps_max_latency_us=0 pcie_aspm.policy=performance processor.max_cstate=1 quiet split_lock_detect=off usbcore.autosuspend=-1 zswap.enabled=0"
LINUX_FALLBACK_OPTIONS="quiet"
DEFAULT_ENTRY="manual"
REMOVE_EXISTING="yes"
OVERWRITE_EXISTING="yes"
REMOVE_OBSOLETE="yes"
```

**`/etc/mkinitcpio.conf`** (276 B):

```
# mkinitcpio configuration — changes require: sudo mkinitcpio -P && sudo sdboot-manage update
MODULES=(amdgpu)
BINARIES=()
FILES=()
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block filesystems fsck)
COMPRESSION="zstd"
COMPRESSION_OPTIONS=(-3)
```

**`/etc/systemd/resolved.conf.d/99-cachyos-resolved.conf`** (90 B):

```
# systemd-resolved: link DNS from DHCP, mDNS/LLMNR off
[Resolve]
MulticastDNS=no
LLMNR=no
```

**`/etc/systemd/logind.conf.d/99-cachyos-logind.conf`** (292 B):

```
# systemd-logind configuration — desktop power handling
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

**`/etc/systemd/system/NetworkManager-dispatcher.service.d/logging.conf`** (127 B):

```
# LogLevelMax drops info-level dispatcher lines (journald-logged; StandardError=null ineffective)
[Service]
LogLevelMax=notice
```

**`/etc/NetworkManager/conf.d/99-cachyos-nm.conf`** (186 B):

```
# NetworkManager configuration — wpa_supplicant backend
[main]
autoconnect-retries-default=0

[device]
wifi.backend=wpa_supplicant

[connection]
wifi.powersave=2

[logging]
level=WARN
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

**`/etc/nftables.conf`** (1059 B):

```
#!/usr/bin/nft -f
# ry-install: default-deny-inbound (ufw masked). ICMPv6 is live on the fallback entry. Add inbound ports below.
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

**`/etc/default/cpupower-service.conf`** (115 B):

```
# cpupower-service.conf — sourced by /usr/lib/systemd/scripts/cpupower (cpupower.service)
GOVERNOR='performance'
```

**`/etc/sysctl.d/95-ry-overrides.conf`** (388 B, **CHANGED**):

```
# ry-install sysctl tunables (priority 95 — loaded after CachyOS vendor 70-cachyos-settings.conf)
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

**`/etc/udev/rules.d/99-ry-perf.rules`** (639 B):

```
# ry-install: udev performance rules (managed file, do not edit by hand)
# NVMe scheduler none (lowest tail latency; diverges from CachyOS kyber default)
ACTION=="add|change", KERNEL=="nvme[0-9]*n[0-9]*", ENV{DEVTYPE}=="disk", ATTR{queue/scheduler}="none"
# AMD P-State EPP performance (maximum CPPC hint)
ACTION=="add|change", SUBSYSTEM=="cpu", KERNEL=="cpu[0-9]*", ATTR{cpufreq/energy_performance_preference}="performance"
# GPU performance level (gfx1151 clock-floor; forced high)
ACTION=="add", KERNEL=="card[0-9]*", SUBSYSTEM=="drm", ENV{DEVTYPE}=="drm_minor", DRIVERS=="amdgpu", ATTR{device/power_dpm_force_performance_level}="high"
```

**`/etc/modprobe.d/60-ry-modules.conf`** (177 B):

```
# ry-install: module options + blacklist (managed file, do not edit by hand)
# no directives: BLACKLIST_AMDXDNA=false (NPU path); MT7925 ASPM handled on the kernel command line
```

**`~/.config/environment.d/10-environment.conf`** (281 B, **CHANGED**):

```
# Environment for systemd --user services and graphical sessions (Plasma, Flatpak, D-Bus apps)
DXVK_LOG_LEVEL=none
GSK_RENDERER=gl
MANGOHUD=1
MESA_SHADER_CACHE_MAX_SIZE=16G
POWERDEVIL_NO_DDCUTIL=1
PROTON_LOCAL_SHADER_CACHE=1
VKD3D_DEBUG=none
VKD3D_SHADER_DEBUG=none
WINEDEBUG=-all
```

**`~/.config/MangoHud/MangoHud.conf`** (495 B, **CHANGED**):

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

Sigma across all seventeen: **5,303 B**. The `/etc/kernel/cmdline` fence carries the
stub UUID `12345678-1234-1234-1234-123456789abc`; on the host that field is the real root
UUID and the byte count is unchanged, because a UUID is a fixed 36 characters. **Compare
everything after `root=UUID=`, never the whole line.**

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
hand. Tier 3 is invisible in both directions, and **7.195.0 exercised both directions at once**:
`PROTON_FSR4_INDICATOR` left the array and `GSK_RENDERER` changed value, so a session predating
the deploy still exports the old variable *and* the old renderer name. Nothing detects that and
nothing should. **The user-file row is new this edition and it is the sharpest of the three** —
the `.ry.orig` preserve that used to soften it was removed at 7.176.0.

### 8g. Gates, exits, backups

- **Preflight validator chain, called from `_init_runtime`: four deep in ry-install, three in
  ry-verify.** `_ir_validate_counts` (20 / 18 tripwires) -> `_ir_validate_keys` (domains and
  charsets; the nftables<->`ipv6.disable` coupling is a WARN) -> `_ir_validate_sets` ->
  `_ir_validate_post_hooks` **(install only — ry-verify has no post-hook table to mirror, and
  its absence is correct, not a gap)**. All re-probed at 7.195.0 on both extracted archives,
  unshadowed, stderr visible: **rc 0, silent.** **There is no `_ry_validate_keys`,
  `_ry_validate_counts` or `_ry_validate_post_hooks`** — those names return rc 127, which looks
  like a signal and is only an unknown command. Real siblings, and their homes:
  `_ry_validate_mkinitcpio_hooks` (both), `_ry_validate_mkinitcpio_modules`, `_rvc_dispatch`,
  `_ry_validate_configs` (install only).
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
  unreadable model; `--verify` warns, deploy and `--check` exit 3.
- **Runtime env inputs are exactly three:** `RY_RUN_TIMEOUT`, `RY_INSTALL_SKIP_HARDWARE_CHECK`,
  `NO_COLOR`. **Every profile toggle is an embedded scalar set unconditionally with `set -g`, so
  an exported env var of the same name is clobbered — opting in means editing the script(s).**
  `NO_COLOR` needs a non-empty value; `RY_RUN_TIMEOUT=0` disables the timeout, and package and
  boot operations floor at 7200 s.
- **Dependencies are INSTALL-ONLY: 37 hard-required commands** (missing any -> rc 1) **+ 9
  warn-only optional tools** (`bootctl modinfo pgrep tput pkill ping realpath ip kill`), plus a
  `df --output` probe and systemd >= 250. **`ry-verify.fish` runs no dependency phase at all** —
  it guards every optional tool at its call site and its README says so. A brief quoting "37 +
  16" is quoting a pre-split figure, and one that attributes a dependency gate to ry-verify is
  attributing it to the wrong script. Profile-installed tools (`nft`, `pactree`, `paccache`,
  `sysctl`, `udevadm`, `bluetoothctl`, `timedatectl`, `ufw`, `iw`) are call-site `command -q`
  guarded and deliberately undeclared — **do not "fix" the asymmetry.**
- **Exit model, 14 constants across the pair — 13 declared in ry-install, 10 in ry-verify:**
  0 OK · 1 FAIL · 2 USAGE · 3 PREFLIGHT · 4 BOOT_CRIT (install only) · 5 LOCK (install only) ·
  10 DRIFT (**verify only**); sentinels 11 GEN_NOFN, 12 GEN_NOUUID, 13 GEN_SYSCTL, 14 GEN_ENVD,
  250 AS_MISUSE (both), 251 RUN_TMPFAIL and 255 RUN_MISUSE (install only) — **function returns
  only, never process exits.** Signals map to 128+N. **No orphan class reaches EXIT_DRIFT.**
  Root `--check` -> rc 3 silent, no JSONL; other root modes -> rc 2 loud. Lock dir
  `$HOME/ry-install/.lock`, **install-side only**; `--verify` and `--check` are lock-free and
  ry-verify declares no lock globals at all.
- **THE OK COUNT IS VOID — do not quote one.** The last measured figure was 269 OK (189 static +
  80 runtime) on a host deployed at **7.165.0**. The pair now ships **7.195.0**, thirty releases
  later, across three array-count moves and a verify-surface that gained four subs. **The
  expected count at 7.195.0 is not known and cannot be derived from a script literal** — it is
  empirical by construction, and the 7.155.0 edition's 278 already died once when the surface
  shrank. Re-baseline from a clean post-deploy `--verify` run and record the split; until then,
  treat any OK count in any brief as a historical observation of a host that no longer matches
  the artifact. This is advisory read A3.
- **JSONL logs land under `$HOME/ry-install/logs/<YYYY-MM-DD>/<mode>-<timestamp>-<pid>.jsonl`**
  for **both** scripts — ry-verify writes into the ry-install tree by design, which is why its
  `--help` mentions `ry-install/` paths. That is not a split relic. A glob that misses the
  `logs/<date>/` level returns zero hits silently, which reads as "the key was never emitted".
- **Argument parsing is per-script now.** ry-install: `h/help v/version install-file=` (3).
  ry-verify: `--exclusive=verify,check h/help v/version verify check` (5). No positionals; `--`
  ends parsing and anything after exits 2. Glued short flags early-intercept, first char winning
  (`-hv` -> help); `-h`/`-v` are honored before the root guard. **`--install` is not a flag** —
  install is ry-install's default no-arg mode, and fish's wgetopt abbreviation resolves
  `--install` to `--install-file` while rejecting `--ver` as ambiguous. Documented fish
  behavior; `-S` would break the 3.6 floor. **`--install-file` is an unknown option in ry-verify
  (exit 2) and `--verify`/`--check` are unknown in ry-install** — that is the split working, not
  a relic.
- **Backups are ONE guarantee now, not two.** The 4 boot-critical destinations plus `/etc/fstab`
  get `.ry.bak` **plus post-write re-read and restore**. The other 13 destinations get
  **nothing**: the `.ry.orig` first-adoption preserve was removed at 7.176.0 and the install
  script contains zero references to it. Copies live **outside the destination tree**, in
  `$HOME/ry-install/backups` (0700), under slash-encoded names — `/etc/fstab` becomes
  `_etc_fstab.ry.bak`. **Do not look for a backup beside the managed file, do not describe the
  13 as backed up in any form, and do not recommend `.ry.orig` for the boot four — it was
  weaker than what they have and it no longer exists.** `_vsc_backups` sweeps the backup dir
  plus a legacy scan and FAILs only on an EMPTY copy; absence is `_info`, and nothing is ever
  auto-removed or migrated.

---

## 9. Verify-surface ownership

**The entire verify surface now lives in `ry-verify.fish`: 66 functions = 12 orchestrators + 54
subs** (`_vsb` 7 · `_vsc` 3 · `_vsp` 3 · `_vss` 10 · `_vrk` 5 · `_vrkm` 3 · `_vrsv` 10 · `_vre`
6 · `_vrs` 4 · `_vpd` 1 · `_vmh` 2). **The census that held "identical prefix-by-prefix across
five rebases" is broken, and the breakage is all growth:** `_vsc` 1 -> 3, `_vrk` 4 -> 5, `_vre`
5 -> 6, `_vmh` gained `_vmh_existence_only`. A recommendation that changes a value must state
which **sub** asserts it and whether that sub hard-fails or warns. **Prefix is not ownership:**
`_vss_orphan_masks` is called by `_verify_static_services`, and the two `_vmh_*` subs are called
by `_ry_validate_mkinitcpio_hooks` rather than by any orchestrator. Derive the map from the call
sites, never from the name.

```
║ ORCHESTRATOR             ║ SUBS THAT MATTER FOR TUNING FINDINGS                          ║
║──────────────────────────║───────────────────────────────────────────────────────────────║
║ _verify_static_boot      ║ _vsb_loader · _vsb_sdboot · _vsb_sdboot_dropins (WARN) ·      ║
║                          ║ _vsb_cmdline (all 14 tokens + root= + rw) · _vsb_mkinitcpio   ║
║                          ║ (live COMPRESSION/_OPTIONS, multi-line join, last-wins) ·     ║
║                          ║ _vsb_entries -> _vsb_entry_options                            ║
║ _verify_static_system    ║ _vss_logind · _vss_nmdispatch · _vss_nm (FOUR values now:     ║
║                          ║ autoconnect-retries FIRST, then backend, powersave, level) ·  ║
║                          ║ _vss_sysctl (9 keys) · _vss_regdom · _vss_bluetooth ·         ║
║                          ║ _vss_udev (3 rules, EPP + DPM aware) · _vss_modprobe          ║
║                          ║ (blacklist + stale-dropin sweep, WARN) · _vss_nft (HARD-FAILS ║
║                          ║ on a missing echo-request or icmpv6-type accept)              ║
║ _verify_static_user      ║ inline, and the two halves differ: ENV_VARS (9) is ITERATED,  ║
║                          ║ the MangoHud HUD is SEVEN hardcoded literals out of 19 — T1-5 ║
║ _verify_static_packages  ║ _vsp_required (PKGS_ADD 17 + Vulkan 2) · _vsp_removed ·       ║
║                          ║ _vsp_pacman_conf                                              ║
║ _verify_static_services  ║ MASK 11 inline + _vss_orphan_masks (INFO, admin-scope /etc    ║
║                          ║ and /run only) — the ONLY sub this orchestrator calls         ║
║ _verify_static_syntax    ║ no subs of its own: it parses live HOOKS and calls            ║
║                          ║ _ry_validate_mkinitcpio_hooks --existence-only, which owns    ║
║                          ║ _vmh_existence_only and _vmh_order_checks                     ║
║ _verify_static_checksum  ║ _vsc_check_one over ALL 17 destinations, user files included  ║
║                          ║ (expected vs installed SHA256) -> _vsc_uuid_fallback (real    ║
║                          ║ compare under the installed file's UUID, replacing the old    ║
║                          ║ NOUUID SKIP) · _vsc_backups                                   ║
║ _verify_runtime_kparams  ║ _vrk_cmdline (every token + rw) · _vrk_param_rejects (NEW —   ║
║                          ║ EFFICACY, see below) · _vrk_gpu_state (QUOTED compare vs      ║
║                          ║ $GPU_DPM_LEVEL) · _vrk_cpu_state (cpu0 detail + full          ║
║                          ║ cpufreq-policy uniformity sweep) · _vrk_module_state ->       ║
║                          ║ _vrkm_amdgpu, _vrkm_blacklist, _vrkm_blacklist_modprobe       ║
║ _verify_runtime_services ║ _vrsv_sys_units -> _vrsv_chk_active_enabled, _vrsv_chk_       ║
║                          ║ nftables (judged by live policy-drop, not unit state) ->      ║
║                          ║ _vrsv_nft_assert_ping (WARN), _vrsv_chk_resolved,             ║
║                          ║ _vrsv_chk_cpupower_governor · _vrsv_wifi ->                   ║
║                          ║ _vrsv_wifi_nm_backend · _vrsv_masked_inactive (iterates       ║
║                          ║ $MASK) · _vrsv_user_units                                     ║
║ _verify_runtime_env      ║ _vre_envvars (dynamic over $ENV_VARS — followed the 7.195.0   ║
║                          ║ removal with no edit) · _vre_sysctl_runtime (9 keys,          ║
║                          ║ absent-vs-unreadable split, WARNs on an absent knob) ·        ║
║                          ║ _vre_fstab (every ext4 entry; logs the root-FS type) ·        ║
║                          ║ _vre_fstab_live (NEW — WARNs when a fstab-listed ext4 mount   ║
║                          ║ lacks noatime/lazytime/commit=10) · _vre_ntsync · _vre_regdom ║
║ _verify_runtime_session  ║ _vrs_nm_perms · _vrs_installed_file_perms · _vrs_parent_dirs  ║
║                          ║ -> _vpd_dir_perm_check; _vrs_vfat_skip has BOTH of the last   ║
║                          ║ two as callers                                                ║
║ _verify_summary          ║ pass/fail/warn tally — not an assertion path                  ║
```

**The assertion surface moves with and without census movement.** The sysctl and env verifiers
iterate the profile arrays, so asserts appear and disappear as arrays change; four new subs
landed on top of that. Both effects move the empirical OK count and neither is visible in a
function-list diff alone — which is why §8g voids the old figure rather than adjusting it.

**Attribution traps:**

- **The checksum path is the backstop under every grep claim in this table.**
  `_verify_static_checksum` runs `_vsc_check_one` over all seventeen destinations — both user
  files included — comparing a full SHA256 of the regenerated bytes against the installed bytes.
  A hand-edit to any managed file therefore fails `--verify` whether or not a `_chk_grep` names
  the value. **State an "unasserted value" finding at that precision:** what a missing grep
  costs is which-value diagnosability in the run output, plus coverage of an override living in
  a *different* file, which no checksum of the managed file can see.
- **`_verify_static_user` is two different mechanisms in one orchestrator.** The environment
  file is checked by iterating `$ENV_VARS`, so it followed the 7.195.0 removal with no edit. The
  HUD is checked against **seven literals hardcoded in the verifier** — `horizontal`,
  `legacy_layout=0`, `position=top-left`, `toggle_hud=Shift_R+F12`, `fps`, `font_size=20`,
  `background_alpha=0.4` — out of nineteen active directives, and that list did not move when
  `cpu_stats` was activated (T1-5). Do not describe this orchestrator as "iterating the MangoHud
  directives".
- **`_vss_nm` now asserts four values and the generator emits four.** T2-6 is closed. The
  `autoconnect-retries-default=0` check sits **first**, immediately under `_chk_file`, because a
  `_vss_*` sub asserts in **emission order** — the generator writes `[main]` before `[device]`.
  Appending it at the end would have been wrong.
- **Efficacy is now tested in exactly one place, and only for kernel parameters.**
  `_vrk_param_rejects` reads the boot ring buffer (`journalctl -k`, `dmesg` fallback), greps for
  parser complaints, and matches them against `$KERNEL_PARAMS` in two tiers: **FAIL** when a
  complaint names a managed key, **WARN** when it only quotes a managed value, INFO when
  unrelated, OK when clean. Every hit is logged `KPARAM_REJECT_LINE`. **The two-tier match is
  the whole design point** — `AMD-Vi: Unknown option - 'on'` names no key at all, so a key-only
  matcher would have missed the very defect that motivated the sub. **Everything else in the
  surface is still presence-only:** the three static/runtime `KERNEL_PARAMS` surfaces are string
  matches, so a token the kernel silently ignores still passes them.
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
- `_vss_nft` hard-fails on a missing inbound echo-request accept; `_vrsv_nft_assert_ping` only
  warns. A recommendation to drop inbound ping must address the hard-fail.
- **Install-side call tokens inside ry-verify are DELIBERATE, not relics.** `_run`, boot and
  network function names appear inside `_post_*` bodies and inside `_err_loud` message strings
  in ry-verify by design. A raw name grep will find them; that is not evidence of dead code.
- **Removed asserts — do NOT verify:** `_vrkm_iommu`, `_vrk_clocksource`, `_vre_zram`,
  `_vre_tcp` (gone since 7.90.0); kernel-floor and Mesa-floor checks; the preemption advisory.
  No THP, KSM, `ttm.*`, drirc or baloo assert exists — which is what makes G-2 and G-11
  unverifiable today as well as unshipped.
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

- **Two harnesses.** Cut each script just before its `# ── MAIN: ARGPARSE` banner — **L3293 in
  ry-install.fish and L2502 in ry-verify.fish at 7.195.0** (L4790 at 7.163.0, when there was one
  script). **Always locate the banner.** Then delete the L3 source guard and `source` the result
  as a non-root user with a **writable `$HOME`**:

```fish
sed -n '1,3292p' ry-install.fish | sed '3d' > hi.fish
sed -n '1,2501p' ry-verify.fish  | sed '3d' > hv.fish
```

  Without the L3 deletion the guard fires and every count silently reads 0; without a writable
  `$HOME` the log-directory init aborts the source part-way and counts read 0 the same way —
  different cause, identical symptom. Pre-create `$HOME/.config/fish` and
  `$HOME/.local/share/fish`, and make the worktree **and every parent directory** `a+rX`.
- **Shadow `exit` before sourcing** (`function exit; end`, then `functions -e exit`) so the
  fallen-through top level completes; oracle counts, scalars and all 17 generators then probe in
  ONE shell per script. TRAP: that flow calls `_ry_erase_handlers`, so the live function table
  UNDER-COUNTS handler families — census from `^function ` at column 0 in source (**207 install
  / 170 verify**), never from a `functions --all --names` diff. Second trap: `grep -oP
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
- **Render from BOTH scripts and diff body-for-body.** This is the new mandatory step and it is
  cheap: 17 renders per script, `cmp` each pair. Cross-script equality plus equal Sigma
  (**5,303 B**) is the only check that catches a lockstep break in an embedded value — counts,
  READMEs and CHANGELOGs can all look right while one script's generator drifts.
- **Determinism by SORTED per-file manifest:** `sha256sum` over the name-sorted per-generator
  `sha256sum` list = **`34b27247cdcccfe9`** at 7.195.0, comparable across future rebases using
  the same method. The 7.163.0 figure was `d9b5b3f3e4bea768`; a sha change across *methods* is
  expected, not drift, so only compare figures computed the same way.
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
- **Verify the upload before trusting it, and expect it to be far ahead.** A fresh upload can be
  *ahead* of the pin — the 7.163.0 rebase arrived one release ahead, this one arrived
  **thirty-two releases and one repository split ahead**. Hash the archives against §0, read
  `VERSION` in each, confirm the two match each other, then confirm with the
  zip/README/CHANGELOG hashes. **All 8-hex anchors are `sha256sum | cut -c1-8`, not CRC-32.**
- **Sandbox limits.** Target host paths do not exist, so only sudo-fail and preflight paths are
  exercisable and a full install cannot complete by design. `_err_loud` **exits** rather than
  returns — run each negative test in its own subprocess. fish `count` counts ARGUMENTS, not
  stdin. `find -type d` returns 0 hits for cpufreq because the path is a symlink — use `-xtype
  d` or a glob + `test -d`. `/bin/sh` is dash, so `$'\033'` is NOT expanded — build the byte
  with `printf` first or an ANSI count reads 0 on every axis.
- **Network from the sandbox.** git.kernel.org cgit `/plain/` (with `?h=vX.Y` tag pinning),
  raw.githubusercontent.com, gitlab.freedesktop.org, docs.mesa3d.org, docs.kernel.org,
  wiki.archlinux.org, mirror.cachyos.org (package payloads — **prefer extracting the package
  over reading a git raw path; CachyOS repo layout differs from package layout**), and
  github.com HTML for issue state (`grep -o 'octicon-issue-[a-z]*'`) and for the latest release
  (follow `releases/latest` and read the redirect target). **api.github.com rate-limits on the
  shared egress IP.** gitlab.freedesktop.org 504'd twice last rebase and answered immediately
  this one — retry before recording `source_unreachable`.

---

## 11. Scope and output contract

**In scope:** recommendations only — do not emit a modified script. Hardware-anchored to gfx1151
/ Zen 5 / RDNA 3.5 / CachyOS / 128 GB unified / dual 10 GbE / 85 W BIOS ceiling. **Both 10 GbE
links are down and wlan0 carries the default route** (T0-8) — a networking recommendation that
assumes the wired links are in use is describing the hardware, not the deployment. That gap is
itself candidate G-8.

**Out of scope:** dotfiles, shells, editors, secrets, backups, multi-user, non-CachyOS, laptops,
UKI, BIOS flashing. Per-game Proton tuning is secondary to system-wide config and lives in §3c;
BIOS *settings* (the 85 W ceiling, the UMA carve) belong to the BIOS reference companion, and §3
names them only because they frame every other candidate.

**Rules:**

1. Respect deliberate trade-offs — flag and quantify, do not auto-FIX. Reserve FIX for
   incorrect, superseded, deprecated, or harmful values.
2. Rate IMPACT × RISK (High/Med/Low). Default KEEP when impact is marginal and risk is
   non-trivial.
3. Never invent params, flags, keys, options or URLs. Cite a source or mark UNCERTAIN. **Six
   UNCERTAINs are on the record and must not be resolved by guessing:** the five unrecoverable
   release bounds (§1b) and G-17's safe value set. The GTK release that renamed `ngl` to `gl` is
   a seventh — the *value* is verified from the current docs, the *version attribution* is not.
4. Flag every source conflict and name the trusted side. The live conflicts are nftables rule
   order (Gentoo vs nftables.org/ArchWiki) and zram swappiness (ArchWiki 180 vs the CachyOS
   vendor file's 100 — the vendor ships the running value). The netdev-budget conflict (Red Hat
   vs ESnet) is preserved in §4 even though the keys are gone, because it is why the measurement
   gate existed.
5. Give exact versions (kernel / Mesa / linux-firmware / proton-cachyos / package) and exact
   before -> after, mapped to the in-script global **and to both scripts**.
6. **Do not carry values forward from any pre-7.195.0 edition.** `KERNEL_PARAMS` is 14,
   `ENV_VARS` is 9, `PKGS_ADD` is 17, Sigma is 5,303 B, the cmdline body is 331 B, the sysctl
   body 388 B, the environment body 281 B and the MangoHud body 495 B. A recommendation
   asserting that a *perf* value changed in the 7.130.0 -> 7.195.0 window is a stale-source
   error; the converse binds equally for everything §1b lists as changed.
7. **A gate that has returned is not an action.** All eight T0 items are answered — but T0-7's
   result is now historical rather than operative, and A3 (a post-deploy OK count) is open.
8. A question closed by a code change is closed. A question closed by upstream evidence (§4) is
   closed. A question closed by a recorded maintainer decision (T3-1, T3-3, T2-3, DPM `high`,
   sched_ext) is closed — argue against the decision explicitly or leave it alone. **A recorded
   decision can be reversed by the owner**; `fsck.mode` is this edition's example, and a
   reversal updates the record rather than reopening the argument.
9. A correction in §5 is binding.
10. **§3 must be returned every rebase, not just when something breaks.** Each G-item comes back
    with its gate state — open, measured, blocked, narrowed or retired — and a measured null
    retires a row permanently. Adding a row requires a documented mechanism and a source; "I
    have seen this recommended" is not one. An empty §3b is a reportable finding about the
    audit, not a clean bill of health for the machine.
11. **NEW — every finding is a two-script finding until proven otherwise.** State which script
    owns each claim. A value lives in both; a verify sub lives only in ry-verify; a deploy gate,
    the lock, the phase array and the dependency check live only in ry-install. A brief that
    says "the script" without naming which one is ambiguous at best and wrong at worst.

**Required output:**

- **Findings matrix** (box-drawn, code-fenced, grouped by tier): ITEM · CURRENT · CALL
  (KEEP/TUNE/FIX/UNCERTAIN) · RECOMMENDED · IMPACT · RISK · EVIDENCE.
- **Gaming uplift matrix** for §3: ID · LEVER · GATE STATE · MEASURED EFFECT (or
  `not_determinable`) · TIER · NEXT STEP. Frametime and 1% lows, never average FPS.
- **Before -> after** for each TUNE/FIX, naming the in-script global, **both scripts**, and —
  for any perf value — all 17 sites from §8b.
- **Tier placement** for every recommendation, and the reconciliation tier (§8f) for any removal
  *or* addition.
- **Oracle delta** for anything that changes an array length, plus the affected byte anchors
  from §8d, **plus the tripwire literal in each script that must move with it.** If a change
  moves no count and no byte anchor, say so explicitly and cite the §8e fence — the
  `mkinitcpio.conf` and `SYSCTL_VALUES` precedents mean silence there is a defect.
- **Verify-surface statement:** which sub asserts the changed value, or an explicit "nothing
  does", and whether the assertion tests **presence or efficacy** — `_vrk_param_rejects` is the
  only efficacy path and it covers kernel parameters only. **"Nothing does" must be qualified by
  the checksum backstop:** every managed file is SHA256-compared by `_vsc_check_one`, so an
  unasserted value is undiagnosed, not undetected, unless the override lives in another file.
- **Security delta** (§6, ordered).
- **Verdict** per tier plus overall (PASS / PASS-WITH-FIXES / FAIL).
- **Methodology:** source list with access dates and versions; unknowns marked UNCERTAIN.

---

## Sources

**Primary, accessed 2026-08-29:** git.kernel.org torvalds/linux `Makefile` (7.2.0 final) ·
`Documentation/admin-guide/kernel-parameters.txt` at `v7.2` (`mitigations=`,
`transparent_hugepage=`, `amd_dynamic_epp=`; zero hits for `clearcpuid` and `fsck.mode`) ·
`drivers/cpufreq/amd-pstate.c` at `v7.2` (`dynamic_epp` 25 hits, `epp_boost` 0 hits, both
`-EBUSY` paths) · `drivers/iommu/amd/init.c` at `v7.2` (`parse_amd_iommu_options()`, nine
options, no `on`) · `drivers/gpu/drm/ttm/ttm_tt.c` at `v7.2` (`pages_limit`, ulong, 0644) ·
`drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c` at `v7.2` (`gttsize` int 0600 **and its deprecation
comment**, `ppfeaturemask` hexint 0444, `sg_display` int 0444) · gitlab.freedesktop.org mesa
`VERSION` (26.3.0-devel, HTTP 200) · raw.githubusercontent.com CachyOS/linux-cachyos PKGBUILD
(7.2.2-1) · github.com CachyOS/proton-cachyos `releases/latest` (cachyos-11.0-20260703-slr,
unchanged) · MangoHud #1794 OPEN, systemd #33579 OPEN, systemd #33973 closed ·
wiki.archlinux.org Zram (swappiness 180, watermark_boost_factor 0, watermark_scale_factor 125,
page-cluster 0) · mirror.cachyos.org `cachyos-settings 1:1.4.0-1` package payload
(`usr/lib/sysctl.d/70-cachyos-settings.conf`, twelve keys) · docs.gtk.org `gtk4/running`
(library version 4.23.3; `GSK_RENDERER` value set).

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
harnessed and sourced under `runuser`; 21 oracle keys and every scalar dumped by live fish eval
on each side; all four validators run unshadowed with stderr visible; all 17 generators rendered
from each script, compared body-for-body, and rendered three times for determinism (manifest
`34b27247cdcccfe9`, Sigma 5,303 B every run); the 7.163.0 r2 fences extracted with a
toggle-based walker and diffed against the live renders (12 identical, 5 changed).

**Live host measurements**, captured on the deployed GTR9 Pro: T0-1 … T0-8; the 2026-08-14
capture (MES 0x91 / KIQ 0x75, untainted boot, amdxdna loading, VRAM 32 GiB / GTT 47 GiB). **The
host is deployed at 7.165.0 and the pair ships 7.195.0**, so every host observation in this
brief describes a state thirty releases behind the artifact. These are observations of one
machine, not upstream claims — re-measure rather than cite them for a different host, and
re-baseline the `--verify` OK count after the next deploy (A3).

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
pairing to ESnet; any pre-4.18 GTK page for the `GSK_RENDERER` value set.
