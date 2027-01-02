# CachyOS Tuning Audit

**Ryan Musante** · Beelink GTR9 Pro v2.2 · **7.313.0+rev.25** · Cover 16 · 1 January 2027

[Read the 208-page book][interior] · [View the hardcover][hardcover] · [Contents](#contents) · [Verify the PDFs](#verify-the-pdfs) · [Changelog](./CHANGELOG.md) · [License](./LICENSE)

[Check a copied listing](#check-a-copied-listing) · [Examples](#working-with-the-examples) · [Replay C07](#replay-the-frame-example) · [Dashboard log](#check-a-dashboard-capture) · [Field tests](#five-field-tests) · [Software commits](#pinned-sources) · [Field addendum](#field-addendum) · [Verification record](#verification-record) · [Print setup](#print-setup) · [Sources](#selected-technical-sources)

A configuration can match all 18 expected files while the next boot still points to an unusable image. This guide follows each setting from its source, through installation and verification, to what the running machine can actually show.

> [!WARNING]
> **Before a routine reboot, check pages 189 and 208.** Do not restart if the installer exits with status 4, a boot image is missing, root settings conflict or you cannot verify recovery. Keep the current session available while safe. A thermal or electrical hazard takes priority. Never paste a retry command without checking its scope. Bare `ry-install` starts a full unattended installation.
>
> Keep a local console available and save the live firewall rules first. The profile can remove VPN or container rules and block new inbound SSH sessions (pp. 100, 104, 117 and 131).

| If you need to… | Start here | What decides the next step |
| --- | --- | --- |
| Recover an installation | 36–38, 106–109, 136–140, 181–182 | Match the mounted root, intended entry, kernel, initrds and independent recovery copy. |
| Fix a failed game launch | 35, 47, 54, 63–65, 71 | Confirm the process, graphics stack and first failure before timing a game. |
| Compare performance and noise | 39–40, 52–60, 67–85 | Use the same scene and paired runs. Report timing, input response, power and sound together. |
| Interpret a clean report | 145–162, 187–189 | Match the host and boot. Check exits, missing samples, excluded devices and the raw private evidence. |
| Prepare a test deployment | 117, 173–174, 204 | Require working recovery and a clean control paired with a safe response to a controlled failure. |

**What the book covers.** Follow ry-install and ry-verify **7.313.0** from profile generation through post-boot checks, then interpret gtr9-postboot-log-analysis **7.43.0**. The 23 December workstation record predates these builds. Use the [exact source commits](#pinned-sources) and the [verification record](#verification-record) to separate current behavior from historical results.

**Digital proof.** Both PDFs passed local PDF/X-4 checks. Mixam approval and a bound sample remain outstanding. This publication contains no installer, workstation logs or live benchmark results for this machine.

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
| 163–174 | Reproduce the profile trials, document a retest and check deployment readiness. |
| 175–191 | Identify the firmware branch, plan a live ISO recovery, check the KVM baseline and read telemetry. |
| 192–204 | Find a command, setting, file or symbol. Page 204 also indexes the [field addendum](#field-addendum). |
| 205–208 | Check print dimensions and type specimens, review the evidence and decide whether to reboot. |

## Reference platform

The owner reports a v2.2 workstation with a Ryzen AI Max+ 395, Radeon 8060S graphics, an XDNA 2 NPU and 128 GB of LPDDR5X-8000 memory. The recorded network devices are two Realtek RTL8127 Ethernet controllers and a MediaTek MT7925 wireless adapter. The 32 GiB graphics reservation and 85 W power profile are owner selections. Confirm the values in firmware setup before interpreting memory or power readings. The cover and the drawings on pages 1, 175, 179, 183 and 186 are illustrations. Do not use them to locate components. Use the board identifiers on page 175 to confirm the hardware before maintenance.

### Pinned sources

Use the commit in each link. Two copies can report the same version and still generate different files.

| Project | Version and commit | Evidence |
| --- | --- | --- |
| [ry-install][install] | 7.313.0 · `acadbc40` | Installer, generated files and hooks |
| [ry-verify][verify] | 7.313.0 · `b0182fec` | Expected files, static checks and runtime checks |
| [gtr9-postboot-log-analysis][analyzer] | 7.43.0 · `4614cd0b` | Input requirements and report comparisons |
| [gtr9-pro-bios-reference][bios] | 1.14.6 · `d642e574` | Firmware tables, board branches and the 100-page manual |
| [cachyos-gtr9-iso][iso] | 7.312.0 · `eec5804c` | ISO preparation and recovery |
| [CachyOS-Live-ISO][upstream] | `8881bd4b` | Upstream build tree used by the setup script. The [companion fork][liveiso] also contains this commit. |
| [cachyos-kvm-configuration][kvm] | 7.3.0 · `7ddbe833` | Offline baseline, disposable restore and optional proxy |
| [ry-dashboard][dashboard] | 1.9.0 · `c8fe69ed` | Current 7.313.0 profile checks, panels and recorded telemetry |
| [reconnect-middleton-ii][middleton] | 2.4.0 · `5619ee8c` | Selected bearer, pairing and transport on page 161 |

Pages 11–12 use **I** for `ry-install.fish`, **V** for `ry-verify.fish` and **R** for `build_report.py`. Their line numbers refer to the 31 December UTC trees above except where an earlier comparison is identified. Table 02 identifies the core projects. The dashboard and speaker updates are pinned separately here. Table 03 lists hashes for 14 software files and the BIOS guide README. Two license files share a digest, giving 14 distinct hashes in 15 rows. The three software licenses have identical bytes. The analyzer license and `ruff.toml` complete the 16-file software inventory.

**Recovery boundary.** The live ISO and KVM material retain the 7.312.0 pair. Use the [earlier installer](https://github.com/ryanmusante/ry-install/tree/82d7513c05cd9b9bd527f99461a3b078e2c1503b) and [earlier verifier](https://github.com/ryanmusante/ry-verify/tree/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359) for that comparison. The ISO check rejected 7.313.0 and both mixed pairs. File 17 in the older profile is 521 B. The [full generator](#reproduce-the-default-profiles) for page 164 produces a 533 B file 17. Keep separate checkouts for pages 120 and 180.

**Board boundary.** Guide 1.14.6 catalogs 918 settings for `GTRPRPI1001C`. It marks 900 compiled defaults. Neither count establishes what a specific machine exposes or currently uses. Confirm the board branch, firmware build and setup screen. Leave update media disconnected until Beelink confirms the board and image. USB flashing can start automatically. Never use GTRP1XX on v2.2 (p. 175). Page 44 follows the [Linux 7.4 declaration](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.c#L309) and [driver code](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.c#L2212-L2216) for `amdgpu.gttsize`. That driver still accepts the deprecated parameter and warns.

<details>
<summary>Compare the 30 and 31 December software snapshots, file by file</summary>

On 1 January, all 32 entries matched the Git objects and the sizes and SHA-256 values below. The 16 supplied files also matched the 31 December sources byte for byte. Twelve files changed between the two dates while all three version labels stayed the same. The three licenses and the analyzer configuration were unchanged.

| Project | UTC date | Full commit |
| --- | --- | --- |
| ry-install | 30 Dec | [`9c9cd1249624798d75278c1069dc09367beeb4ca`](https://github.com/ryanmusante/ry-install/tree/9c9cd1249624798d75278c1069dc09367beeb4ca) |
| ry-install | 31 Dec | [`acadbc40ec3d939348342c45335f5e2348079c91`](https://github.com/ryanmusante/ry-install/tree/acadbc40ec3d939348342c45335f5e2348079c91) |
| ry-verify | 30 Dec | [`74695d315b97d65085fd13b9a2ccc3016edea7ee`](https://github.com/ryanmusante/ry-verify/tree/74695d315b97d65085fd13b9a2ccc3016edea7ee) |
| ry-verify | 31 Dec | [`b0182fec8079ea48c673cbf899b2df82d0ca8b38`](https://github.com/ryanmusante/ry-verify/tree/b0182fec8079ea48c673cbf899b2df82d0ca8b38) |
| gtr9-postboot-log-analysis | 30 Dec | [`443a1f280e2c5224d2a868e360cdb74a2fd6b051`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/443a1f280e2c5224d2a868e360cdb74a2fd6b051) |
| gtr9-postboot-log-analysis | 31 Dec | [`4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc`](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc) |

The dates below identify the two source snapshots. A row marked **Both** applies to the same file on both dates.

**ry-install**

| File | Date | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `CHANGELOG.md` | 30 Dec | 64,700 | `fa095fca1bf0defddef6df72faaa015ab53eb75488607f7297abf9231c24067c` |
| `CHANGELOG.md` | 31 Dec | 59,026 | `1d02a02270b81003e24bf764c39a674d54ef3c264ec3f2f0db2aeef53efab366` |
| `LICENSE` | Both | 1,069 | `2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64` |
| `README.md` | 30 Dec | 59,443 | `91b21c7ec0b8ba24f049915c73625f508ddc43ac6c0c42534ddddcd918f779f1` |
| `README.md` | 31 Dec | 45,653 | `b75e31c6035d9c3b0834eb61b32bfeb238e4b6c74176d312b3af6a8c0eb6f610` |
| `README.pdf` | 30 Dec | 328,999 | `ff8911a2c08cc44506b13ea849b77caf8753730f2130dd41939bd1078cac4f68` |
| `README.pdf` | 31 Dec | 280,140 | `11f15881c455884e744508e82c6b6c1fedac6ef9c57f07a62ecd39335583f736` |
| `ry-install.fish` | 30 Dec | 439,307 | `8ea8a174e20699e492336f79d08f4c0475a7f7123137da02e5b0f819657a285c` |
| `ry-install.fish` | 31 Dec | 442,603 | `f494ee8e83bff3410318719374af671199f3407bb84e991e3d122866c3af682e` |

**ry-verify**

| File | Date | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `CHANGELOG.md` | 30 Dec | 55,491 | `79e5d91ecb2a79f87074c88fc868727c00c0cbc42857407ee83d63af72df1c2d` |
| `CHANGELOG.md` | 31 Dec | 50,546 | `c2dfe1001c4e1fc77f2e8e7453db935364d03131f82c48e1e4b60816f107407c` |
| `LICENSE` | Both | 1,069 | `2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64` |
| `README.md` | 30 Dec | 26,559 | `9b46fc63b47aafd0a1a433480e2181f706022de73ab50fc44beca9698c5f5532` |
| `README.md` | 31 Dec | 17,076 | `299df0284d4bb63ba7de5720d29805b4897f799e39ae9814e79fc263d872376c` |
| `README.pdf` | 30 Dec | 277,187 | `23bbf09c2de4e9124087649f600d57a5dc713f35a96ba59597e5612446aa7c6b` |
| `README.pdf` | 31 Dec | 238,875 | `22c5d6e6f3c254ef986739ee57245c41b1a1ce4f2863feaf248dbaa12217f601` |
| `ry-verify.fish` | 30 Dec | 311,794 | `dcb31510783cd1a176c44c1779d693d60a2cfbdf3e418e9784887c103aa0a9fe` |
| `ry-verify.fish` | 31 Dec | 316,351 | `2489e13ca5879595bac18b458273de0c85004b499552efcf42cd07be178ffe15` |

**gtr9-postboot-log-analysis**

| File | Date | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `CHANGELOG.md` | 30 Dec | 63,249 | `5aeee7abd20c4929fea64e8157f53f365f4dbb5866538694d6e322a43be60252` |
| `CHANGELOG.md` | 31 Dec | 58,305 | `cfe44bfc3db5adac610602b14efa22f08210622fd45b9470be29059a8a916ad7` |
| `LICENSE` | Both | 1,069 | `2e1e7c8ad19f6acb5fa4e539b07da85ca741c4c9ab90130277d1ad78bc71ee64` |
| `README.md` | 30 Dec | 55,403 | `64174a29bde500d580af107d8ad50defd269403242c96bbf7371375ab3e688fa` |
| `README.md` | 31 Dec | 39,953 | `dc7bf883b07410d305d16508b928b2066b5893ad72e510738932d7f49cda4c82` |
| `README.pdf` | 30 Dec | 322,176 | `060dbbd0073cb5ccf11a74f7ed8a7f0e0af86e9c1b7fb70272fe0ddfd4a3eba0` |
| `README.pdf` | 31 Dec | 271,526 | `5befc0a4f8f913684aa700feb51dca2f8a6b155da13f18cc6a6aabd71da45a4e` |
| `build_report.py` | 30 Dec | 554,064 | `a08013989a024e605d37b9a38797b49929baae94ba29692782819f9dae22fc13` |
| `build_report.py` | 31 Dec | 555,660 | `e2abaddea19766727cd7c6be4e4139badc2908f3684cbe3ab6da82662bde380e` |
| `ruff.toml` | Both | 1,912 | `c0099d293490addafd84d718a850b935b2e7ea4023188a46a6c0473b5e982c83` |

The later Fish sources contain 4,728 and 3,443 lines. The analyzer contains 9,484. The 30 December sources contain 4,702, 3,418 and 9,460 respectively. Compare [installer history][ilog], [verifier history][vlog] and [analyzer history][rlog] with the script at the same commit. A proposed change or documentation update alone establishes no runtime behavior.

</details>

## Verify the PDFs

Run this Fish block with GNU coreutils in the extracted `cachyos-tuning-audit-main` directory. Use a trusted copy of this README. Keep other writers out of the directory. The check requires two regular files and rejects symbolic links. Require `OK` for each file and a final status of 0. A failed test can stop the block without a message.

```fish
test -f ./CachyOS-Tuning-Audit_Interior.pdf
and not test -L ./CachyOS-Tuning-Audit_Interior.pdf
and test -f ./CachyOS-Tuning-Audit_Hardcover.pdf
and not test -L ./CachyOS-Tuning-Audit_Hardcover.pdf
and printf '%s *%s\n' \
  e0647e4cb9f807d3e5ccd1ee6c0267d4cbf098ceb15ed37aadd87c70d1f69c61 \
  CachyOS-Tuning-Audit_Interior.pdf \
  d9374ee0a015e02437d510d48a13b374bdb5de59f1381fd0fb89e12f2460cfdc \
  CachyOS-Tuning-Audit_Hardcover.pdf | sha256sum --check --strict
and test "$pipestatus" = "0 0"
```

## Working with the examples

[Copy a listing](#check-a-copied-listing) · [Compare a renderer](#extended-probe) · [Build the two profiles](#reproduce-the-default-profiles) · [Check a verifier log](#check-a-verifier-log) · [P9 routes](#p9-checklist) · [Replay C07](#replay-the-frame-example) · [Dashboard log](#check-a-dashboard-capture) · [Five field tests](#five-field-tests)

Read the surrounding instructions first. Select a single complete example and compare it in a plain-text editor. Check paths, quotation marks, leading comment signs, literal backslashes, pipes, redirections and any command following `and` or `or`. PDF readers can join lines, drop a character or insert a page number. A syntactically valid edit can change a destination.

**Run prompts from a file.** A multiline paste can feed the next command to `read` as your answer. On pages 181, 185 and 188 and in the log readers below, keep each `begin` through its matching `end`. Save one complete listing in a private, trusted directory. [Verify the printed text](#check-a-copied-listing) before replacing placeholders. Review the edited copy and run `fish --no-config --no-execute ./copied.fish`. Only after the checks for that procedure pass, run `fish --no-config ./copied.fish` from a terminal. Keep standard input connected to the terminal. Never pipe a prompt-driven example into Fish or paste it at the shell prompt.

**At a prompt**, enter the absolute path as plain text without surrounding quotes, shell escapes or line breaks. Use trusted local directories. Do not change files during a check. The digest tests on pages 178, 180, 184, 185, 187 and 188 can stop silently. Run `echo $status` immediately after the whole block. Stop on a nonzero result. A successful last command cannot establish that every earlier query worked. Review each result and stderr.

| Pages | What can change | How to contain it |
| --- | --- | --- |
| 18, 47, 55–57, 67, 89–119 | Queries can wake devices, refresh credentials or produce private output. Some require a privileged reader. | Work from a normal user session. Check the exact interface, PID and user. Retain all pipeline statuses and stderr. |
| 120–122 | Both verifier modes can tighten the log directory permissions and create JSONL files. The bug report requires root and offers to upload the log. | Check both hashes. Use the installer only with the explicit `--version` option shown. Never source either script. Answer `N` at the bug report upload prompt. |
| 164–165 | The full generator creates a temporary directory, copies the source files and writes two sets of generated files. | Use a separate script and a private test directory. The shorter printed check reads an existing clean fixture. |
| 180–182 | A VM can open an image, mounting changes the live session, and a backup writes an archive and checksum. | Inspect trusted paths first. Use unmounted devices and an empty mount point for the read-only recovery example. Keep repair commands commented until the operator has verified the backup, root and ESP. |
| 184–185 | Sourcing a helper runs code in the current shell. Network probes can contact other systems. | Check the pinned digest in a disposable recovery environment. Keep the baseline offline. Switch to the disposable guest before the [P9 test](#p9-checklist). |
| 187–188 | Recording and report generation create private files. Excerpts, summaries and PDF properties can disclose identifiers. | Use a new owner-only folder. Keep inputs separate from outputs. Stop at an existing name, broken link, failed check, partial capture or incompatible schema. |

<details>
<summary>Before a write, recovery mount or report build</summary>

For the private files on pages 164, 182, 185, 187 and 188, start a fresh `fish --no-config` process with a trusted PATH and run `set -g umask 077`. This sets the mask for that session and its children. Use a fresh, local, owner-only directory (0700). Check inherited ACLs. Verify the directory and keep other writers out. Verify the final paths, owners and permissions even if an example stops early. A failed run can leave partial output with broader permissions. Preserve it privately and retry in a new directory.

- **Verifier, p. 120.** Use a UTF-8 locale and the same trusted Fish build for the desktop shell and its child processes. Confirm that `HOME` is exported and names your real, absolute home directory. Use unmodified sources in directories only you can write. A line break can split a checksum record. With a missing or unusable `HOME`, the scripts can fall back to the account database and create or tighten permissions on a different log directory (p. 124). The example stops before launch on an unexported path or Unicode category C characters, including controls and private-use characters.
- **Capture, p. 121.** In `cachyos-settings` `1:1.5.0-1`, `/usr/bin/cachyos-bugreport.sh` can move a previous log to `cachyos-bugreport.log.old`. Use a new private directory and clear `LOG_FILENAME` as shown. Use a terminal and type `N` when offered an upload. Closing standard input can leave the prompt repeating. Inspect stderr and every required section. Blank command output can survive exit 0. Keep private copies of the boot ID, root UUID and offset before capture. The redaction pass can replace a UUID and leave other identifying details. Restrict access to the root-owned file and all working copies.
- **Installed versions.** The script uses the first available local tier database in the order `cachyos-v4`, `cachyos-v3`, `cachyos-znver4`. A search for literal `[installed]` can miss a version difference. Compare `pacman --query` and the matching repository entry separately. Check the configured repository order on page 106.
- **ISO test, p. 180.** Work in a disposable environment on an authorized KVM host. Use GNU coreutils and findutils, `cmp` from diffutils, QEMU for x86-64 and the matching `edk2-ovmf` files. Use a trusted, locally built tree with fixed paths and no other writers. The test requires exactly one desktop ISO, its original `.sha256` file and the pinned payload manifest. Each must be a nonempty regular file with one link. GNU `stat` reports empty files separately in the C locale. The payload directory must contain 27 regular files including the manifest. An extra file, symbolic link or named pipe in that directory or its subdirectories stops the check. The inventory ignores extra empty directories. Verify the parent path separately. The count alone cannot establish identity. Require all 26 entries to pass the digest check. The ISO checksum line must match the generated line exactly. A matching local digest cannot authenticate a download or prove which files went into the image. The VM has no network and uses a temporary copy of firmware variables. Check the boot and shut down the guest before handling USB media.
- **Rescue media, p. 181.** The [November CachyOS release](https://cachyos.org/blog/2611-november-release) introduced a recovery image. Its [snapshot tools](https://github.com/CachyOS/cachyos-recovery/blob/94fb720615708065be0a56244c7f6c3ee2e5bb33/README.md#L27-L32) restore Btrfs snapshots. For the ext4 installation here, keep tested live media and separate backups of root and the EFI system partition (ESP).
- **Identify the disks, p. 181.** This procedure assumes a live terminal, an ext4 root and a VFAT ESP mounted directly at `/boot`. Replace both UUIDs. Keep serial numbers private. After `udevadm settle`, match each [`lsblk` record](https://man7.org/linux/man-pages/man8/lsblk.8.html) to its parent disk by `PKNAME`, size and serial. Check both resolved paths in order, root first. **Stop if either [UUID is duplicated](https://man7.org/linux/man-pages/man8/mount.8.html), a device is uncertain or a path changes.** A clone can share both filesystem and partition UUIDs. A [device link](https://man7.org/linux/man-pages/man7/udev.7.html) can resolve to either copy even when both commands succeed.
- **Mount and recover, pp. 181–182.** Type `READY` yourself only after identifying both devices, verifying that neither is mounted and checking that `/mnt` is a real, empty, unused directory. The prompt rejects redirected input. Keep the drives connected in the same configuration.
- **Journal check, p. 181.** Read the full output of `e2fsck -fn`. In a test with the ext4 `needs_recovery` flag set, e2fsck 1.47.4 printed a warning on standard output, skipped journal recovery and returned 0. A `ro,noload` mount can show stale data. **Stop if recovery was skipped or either filesystem check reports a problem.** After any failure, check for mounts left behind. Unmount the ESP before the root. Leave repairs commented out until you have verified the filesystems, entries and independent backup. Repeat the identity checks before any writable mount.
- **Boot entries, p. 181.** After leaving the chroot and before the second listing, run [`findmnt -R -M /mnt`](https://man7.org/linux/man-pages/man8/findmnt.8.html). Require exit 0 and exactly two data rows, the expected ext4 root at `/mnt` and its VFAT ESP at `/mnt/boot`. Stop on any extra or stacked mount. Checking the ESP alone can miss another filesystem mounted over the root. The listing searches the ESP recursively. Immediately afterward, run `echo $status` and require 0. Check for nested backups under `loader/entries` (p. 107) and compare the files with `bootctl list`. Manager 26-1 removes regular files with a lowercase `.conf` suffix when `REMOVE_EXISTING="yes"`. This can delete the EAC entry even though the manager never rebuilds it. Check mixed-case suffixes and `auto-*` names manually (p. 108). A successful query can still show empty entries or refer to a missing image.
- **Backup, p. 182.** Check the effective home and `~/.config` paths first. The example stops if `HOME` is relative or contains a line break. Fish splits unquoted command substitutions at newlines. A line break in the path can turn one directory name into several words. Use a normal, private local home and a clean shell. The command clears `TAR_OPTIONS` for this invocation. Inspect any skipped paths. A symbolic link is archived as a link, so save any needed targets separately. Check the modes of `user.tar` and `user.sha256`, inspect the member list, copy both files off the device, verify the checksum there and test extraction in a new directory.
- **Virtual machines, pp. 178 and 184–185.** The [review VM](https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/README.md#L32) has Secure Boot off. On another guest, [check its configuration](https://libvirt.org/kbase/secureboot.html) and the enrolled keys. Check the host kernel requirement on page 183. Both examples verify the helper before sourcing it. For P8, work offline with the 7.3 backup including `firmware.sha256` and an independently trusted manifest. For the optional network test, switch to the restored guest and follow the [P9 checklist](#p9-checklist).
- **Telemetry, p. 187.** Use a local home directory that only you can write. Run as your login user. The first listing checks the script, invokes it through Bash and creates a new log under `HOME`. It clears `tlog` before starting. After success, copy the path from `echo "$tlog"` in the same shell. Check the [full capture](#check-a-dashboard-capture) before the second listing. A failed summary can leave a useful private file for diagnosis. A zero exit and an empty filter result can also mean that the sensors were missing.
- **Analyzer, p. 188.** Work as a regular user with readable copies of the bug report (BR), verifier log (VJ) and [pinned builder][analyzer]. Confirm all three hashes. Match BR and VJ by machine, boot and time. Use separate, nonempty regular files with one link each. Run the [single-run check](#check-a-verifier-log). The shorter printed filter screens for missing phases. It cannot reconcile every count or detect every malformed input. Check `command -s jq` and `command -s pdfdetach` separately. Use `jq --version` to confirm 1.7 or later. On Arch, `poppler` supplies `pdfdetach`.
- **Dry run.** Check the dependencies and nine IBM Plex fonts on page 121. From the private folder, substitute the actual verifier path in `python3 ./build_report.py --bugreport ./cachyos-bugreport.log --verify /absolute/path/to/verify.jsonl --check`. Read stderr even on exit 0. The optional installer log (IJ) is outside this example.
- **Output.** The default build embeds raw logs. Keep `--no-attach` on the separate build command, never on `--check`. Use unique paths for the PDF, `--json` and any `--compare` input. Use `SOURCE_DATE_EPOCH` to set the PDF time when reproducing a build. The builder replaces the PDF and JSON separately. If it stops between writes, the PDF can be new while the summary is missing or stale. Preserve the files privately, exclude the pair from review and retry in a fresh directory. After success, confirm mode 0600 on both outputs. The second listing expects `0 embedded files` in the C locale, one schema-1 JSON summary, `verify` mode and no installer result. Compare both files with your private originals. Check the text and metadata for identifiers before sharing anything.
- **Read the two statuses, p. 188.** The last listing screens the attachment list and selected summary fields after the single-run check. `saved_exit` belongs to the verifier. It must be 0 for `PASS` or `PASS-WITH-WARNINGS` and 1 for `FAIL` in this example. **The listing itself can exit 0 and display `FAIL`.** Investigate every warning or failure. Stop on missing output, an unfamiliar Poppler message or a nonzero listing status. Reject duplicate JSON keys before using jq, which can keep only the last value. Compare the counts in `ry_verify.totals` with the original footer and match each `inputs` name, byte count and SHA-256 with BR and VJ. A plausible pair of fields cannot establish that the PDF and JSON came from the same run.

</details>

### Check a copied listing

<details>
<summary>Verify any of the 46 printed Fish examples without running the example</summary>

Save just the code as `copied.fish` in a private directory. Include the comments. For a continued example, join the panels in order, preserving one line break between them. Leave out page labels, headers, footers, `FISH` and continuation labels. On page 180 stop the first block before “FIRST-BOOT BACKUP MARKERS”. On page 185 keep the en dash in the second block. Use UTF-8 without a byte-order mark. Listings `057-1`, `108-1`, `110-2` and `120-2` continue on the next page. Count only newly starting blocks on each page.

Use Fish 3.6 or later with GNU coreutils and Python 3.9 or later. The check accepts a regular file from 1 to 65,536 bytes and rejects symbolic links. Fish parses the file without executing it. Python prints the line count and SHA-256. Require a successful exit and compare both fields with the table below.

The calculation converts CRLF to LF, allows an omitted final newline and removes only leading ASCII spaces and tabs on each line. It preserves blank lines, punctuation, interior spaces and trailing spaces. A nonbreaking space changes the digest. Inspect indentation inside quoted strings separately. If either field differs, try a fresh selection or a different reader.

```fish
test -f ./copied.fish; and not test -L ./copied.fish
and set -lu size (stat --printf %s -- ./copied.fish)
and test "$size" -gt 0; and test "$size" -le 65536
and fish --no-config --no-execute ./copied.fish
and python3 -I -B -c '
import hashlib, sys
raw = sys.stdin.buffer.read(65537)
if not 0 < len(raw) <= 65536:
    raise SystemExit("Stop. Copy one listing of at most 64 KiB.")
s = raw.decode("utf-8").replace("\r\n", "\n")
lines = s.removesuffix("\n").split("\n")
body = "".join(line.lstrip(" \t") + "\n" for line in lines)
print(len(lines), hashlib.sha256(body.encode("utf-8")).hexdigest())
' < ./copied.fish
```

A match identifies the copied text under that normalization. Review its effects separately before running anything. Compare the digest against a trusted copy of this README. A changed README and changed PDF can agree with one another.

| Page and block | Lines | SHA-256 of normalized text |
| --- | ---: | --- |
| `018-1` | 8 | `7e77075d99e23948aebbb4ea06870641538d01cac9f9f61a2843726531165d8d` |
| `047-1` | 15 | `287c955918082224ce7f825e1938f25eec23ccfc91f045b297a2b950503b9684` |
| `055-1` | 15 | `9877646dbf565b3db1516cea4a14d22eeb434930aae91bf51d1ce2f1208cb1e7` |
| `057-1` | 50 | `103b09b8997e294c3edfb3b8fc48764f6100fdc523cce485645d0f8f23d8db05` |
| `067-1` | 19 | `683f6ec8d337b84cee0b4374c650af0eaa12e07cee145ccb07cfb9a84a32d777` |
| `089-1` | 7 | `7f4d934236ab11ea088f3c7a824691e3ca6ef88e86ec217be0c1f840bdacc9aa` |
| `097-1` | 10 | `139d286a075b0d8d56d924de4de92ffdadf19b74cb6b4b1a7a5bbe392b7e1381` |
| `103-1` | 8 | `68a5a304def9b9a88d54c49fa07daca0c5cef833bf83caef4977f5d3297638e1` |
| `106-1` | 30 | `1f808b5ea4bd89fce88462b77714c0897c2ae41ed4dc58a8d3997e4f465f6947` |
| `107-1` | 32 | `126dfa4cf99e7553bb09b36f09874f21f6615e173be5a4f4ff5d1d37a82cc151` |
| `108-1` | 83 | `c69df5b9c57f8c4d8b07f3edd41daca16fc23d343105754d78f2c8d22aba48a6` |
| `110-1` | 7 | `e941df07d9451c3b903a3b90ce38dfdc832eff95b5e3d5a9821e9cdd2c9c3a1d` |
| `110-2` | 40 | `e78226e8731953e519c99f95f1974e9acb8c98a77c8847a2d3cc89424493ab08` |
| `111-1` | 20 | `d5a757fe52166beb5956e9e514f9ec74ce6eb2c885692159dd627bb8da18a124` |
| `112-1` | 2 | `fbd974de60ec26d077952ff8c21e84d0e1d8e6b36464795fbde4c65dbe4689fe` |
| `113-1` | 13 | `296ff3cbf774bde1bafdddbe633a9502492f11b7e30283bef811f808c8d6fc39` |
| `113-2` | 2 | `132a1e9391e5f740bb604b7bf71aa7366171a47748668a64ab07a55eaeaca784` |
| `113-3` | 24 | `053c988728c63cb8a32e91bc8437a2d79306fad542bd33c42d849e2f42574e3a` |
| `114-1` | 12 | `92611abb8bff0f5a170734c87d64957b53509933e952c73ff265cbfc89583b20` |
| `115-1` | 14 | `f00a960da2e09dc03932ad51cc18c6894ca7abdae502a521c031154bd3b905ed` |
| `115-2` | 13 | `03ff0227d2bdac9c4f587de1a3b81257b50f5a100f3b6bcc0eaf22cd15a5c40e` |
| `116-1` | 23 | `9958b0f4898a9da16e74360b227b3064694f569e03bf0f9dca2189b223bc08be` |
| `117-1` | 13 | `3a3162f13ee44820efddd5a5b13be6cb1f7bfeea5a09f7b8608f4a03e4198041` |
| `118-1` | 25 | `e12db3a22001c8bb86f37ec48940b3c9fb751d7c857618255cc01863bddb0941` |
| `119-1` | 18 | `6926d9017c74fa95bdec7ee9f0dd9b6670446c1786370c13873fe2b826e38d33` |
| `120-1` | 9 | `fabd1a4147558f38da0fbbb2aab0a26644fe2d412ac78dc5cb1eb485f1a974e0` |
| `120-2` | 41 | `7f6e14d13c061c7513f28e4228092c1b0ca17a00371812061f92548543890864` |
| `164-1` | 12 | `e1c050f2696c94ad6e177ab98eb439ad2b5bec70540907d0bc74aa674677e44c` |
| `175-1` | 5 | `5c7b4ac5a7a4800931ee8b93341bbceeb4de26af368ff7d7f56b557a5c4edad5` |
| `177-1` | 5 | `864a9c481b94f77cb9c2470c4cbb272f3993bff70af8825eb447b2b150fccaac` |
| `178-1` | 8 | `88a38abee652c4f08470d297fc86d8211797b17acf45aa4aa075c2231ab7c2b3` |
| `178-2` | 4 | `929d558fc8154e398d5cebd794cb24034d1beb42d2c4ccfce80962dc1e025ab9` |
| `180-1` | 11 | `0ec485fc0996816aa8ad24c81f706133c965089416c9289a1ddd1e27bb184941` |
| `180-2` | 5 | `a1824567b6bedcf184951be1a75d9516324f05a49b0afa20661b4352976f0245` |
| `181-1` | 22 | `833e7a3cef1174987615d35f1768642c519f8eb3180803ac72c39ae634cce9b5` |
| `181-2` | 3 | `92ccd1a33059926fa2f9e37a09caa72cce41b55b6b7e1a5e40ef15dacdf91bb6` |
| `182-1` | 12 | `94438e07c0450f60093101e2b410b07754ce3b599daeee3e9f4881c6df61d2c3` |
| `182-2` | 6 | `aa5242c55599c30406f3e4db4ba8bb150eabbdf18fb8ef8ec400624780c673e9` |
| `184-1` | 5 | `9ce6fafb36a5e101675e13b99b1dd159600f1446d8d1208010c45835be733282` |
| `185-1` | 9 | `fb93d43c6a1203dd5a0720198b66d1ececf7bc8078d0d3e8c6006885d6eefb31` |
| `185-2` | 8 | `3698b3a56b8f3fd7a50c7f51c9642f73d04d06a560801d9dac5628aad4497c41` |
| `187-1` | 12 | `fc5b0de7a09bc5571c7a6a1532ce1e50176cc2829a18e033ddd4810cc584c47e` |
| `187-2` | 3 | `1006a5e2cce91ba71182612ff4e9e654b38eb8844c216b34bc5c8601c3798c2d` |
| `188-1` | 20 | `a0f4baead1a388a397655ef8fa6ea3ae2cbe54952157c7b1fd317ce2e01d74d3` |
| `188-2` | 4 | `fe05dc40d1094a9f34e5d1067076c6c41375ba115b41bedc312a9da9702a04e4` |
| `189-1` | 7 | `382738ad89e9d83265a442600c73a86eee68b0389f335cdeaa44a58a5a8a366c` |

</details>

### Extended probe

<details>
<summary>Page 47 · Compare selected options in the rendering process</summary>

Use Fish 3.6 or later, GNU grep, GNU find and your own live process. Enter its numeric PID only. Repeat for `wineserver` when investigating synchronization. The executable that launches a game can have different settings from the renderer. Preserve the process start time to guard against PID reuse. This reads the initial environment, the main thread’s allowed CPUs and open `/dev/ntsync` descriptors. It does not set options.

```fish
begin
    set -lu game_pid
    set -lu s
    set -lu m
    set -l tag Unknown
    set -l ok 0
    set -lu item
    if read -P 'PID > ' game_pid; and string match -rq '^[1-9][0-9]*\z' -- "$game_pid"
        set -l names PROTON_LOCAL_SHADER_CACHE MESA_DISK_CACHE_SINGLE_FILE RADV_PERFTEST \
            MESA_DISK_CACHE_DATABASE MESA_DISK_CACHE_MULTI_FILE WINE_CPU_TOPOLOGY \
            MESA_DISK_CACHE_COMBINE_RW_WITH_RO_FOZ MESA_SHADER_CACHE_MAX_SIZE \
            MESA_SHADER_CACHE_DISABLE MESA_VK_WSI_PRESENT_MODE PROTON_NO_NTSYNC \
            DXVK_FRAME_RATE VKD3D_FRAME_RATE PROTON_FRAME_RATE MANGOHUD_FPS_LIMIT \
            PROTON_FSR4_UPGRADE PROTON_FSR4_MODEL PROTON_FSR4_INDICATOR FSR4_UPGRADE \
            FSR4_MODEL FSR_WATERMARK FSR_FG_WATERMARK PROTON_CPU_TOPOLOGY RADV_DEBUG \
            PROTON_USE_PIPEWIRE WINE_AUDIO_DRIVER MANGOHUD DISABLE_MANGOHUD VKD3D_CONFIG \
            PROTON_ENABLE_WAYLAND PROTON_USE_WAYLAND PROTON_NO_STEAMINPUT \
            PROTON_PREFER_SDL PROTON_USE_SDL 'SDL_GAMECONTROLLER_IGNORE_DEVICES(_EXCEPT)?'
        set -l pattern (string join '|' $names)
        set -l cap '^ *(dxvk|dxgi|d3d9)\.maxFrameRate *= *[-+]?[0-9]+([.][0-9]+)? *$'
        set -l keys "^($pattern|STEAM_COMPAT_SHADER_PATH|MESA_SHADER_CACHE_DIR|DXVK_CONFIG)="
        set -lu rows (grep -zE "$keys" "/proc/$game_pid/environ" | string split0)
        set -l state $pipestatus
        if contains -- "$state" '0 0' '1 1'
            set ok 1
        else
            set rows
            echo "Initial environment unreadable. Status $state" >&2
        end
        for item in $rows
            set -lu kv (string split -m1 -- = "$item")
            test "$kv[1]" = STEAM_COMPAT_SHADER_PATH; and set -a s "$kv[2]"
            test "$kv[1]" = MESA_SHADER_CACHE_DIR; and set -a m "$kv[2]"
            if string match -rq "^($pattern)=[a-zA-Z0-9_,.:;/+-]*\z" -- "$item"
                printf '%s\n' "$item"
            else if string match -rq '^DXVK_CONFIG=[^\r\n]*\z' -- "$item"
                string split -- ';' "$kv[2]" | grep -E "$cap"
                test "$pipestatus[2]" -lt 2; or set ok 0
            end
        end
        if test "$state" = "0 0"; and test (count $s) = 1; and test (count $m) = 1
            if test -n "$s"; and test -n "$m"
                set tag Different
                test "$s" = "$m"; and set tag Same
            end
        end
        echo "Cache: $tag"
        grep -E '^Cpus_allowed_list:' "/proc/$game_pid/status"; or set ok 0
        find "/proc/$game_pid/fd" -maxdepth 1 -lname /dev/ntsync -printf 'ntsync %p\n'
        or set ok 0
    end
    test "$ok" = 1
end
```

**Same** requires one nonempty value for each of the two cache variables. **Different** compares strings, so two paths can still resolve to the same directory. **Unknown** includes missing, empty, repeated or unreadable entries. A successful read says nothing about actual disk writes. For Table 17 on page 66, the filter can show `RADV_DEBUG`, `RADV_PERFTEST` and selected numeric `maxFrameRate` assignments from `DXVK_CONFIG`. It omits other settings and unfamiliar syntax. Check stderr and compare the game’s own configuration before drawing a conclusion. Keep the output private.

</details>

### Reproduce the default profiles

<details>
<summary>Pages 163–165 · Full isolated generator for the pinned 7.313.0 pair</summary>

Save this complete block as `profiles.fish` in a private directory. Use an unprivileged account with trusted source files at `~/src/ry-install/ry-install.fish` and `~/src/ry-verify/ry-verify.fish` from the [pinned commits](#pinned-sources). Use a trusted PATH, a UTF-8 locale, Fish 3.6 or later, awk, GNU coreutils, GNU diffutils and GNU findutils. Use private absolute paths for `HOME` and any explicit `TMPDIR`. Avoid the root directory, ASCII control characters and backslashes. Spaces and UTF-8 names work. Use a fresh test account or container free of conflicting universal variables.

Inspect the script first. Check it with `fish --no-config --no-execute ./profiles.fish`, then run `fish --no-config ./profiles.fish` as a separate process. It uses `exit` and changes the process umask. Keep it out of a live interactive shell. It checks that each source is a regular file of the expected size, rejects symbolic links and checks the digest of the private copy. Only then does it extract the generator functions and call them with the example UUID. Never substitute the complete installer in the `source` line.

```fish
set -g umask 077; or exit 1
set -l plain '^/[^\x00-\x1f\x5c\x7f]+\z'
string match -rq "$plain" -- "$HOME"; or exit 1
if set -q TMPDIR
    string match -rq "$plain" -- "$TMPDIR"; or exit 1
end
set -lu work "$(mktemp -d)"; or exit 1
string match -qr '^/.' -- $work; and test -d "$work"; and not test -L "$work"; or exit 1
echo "Fixture directory: $work"
set digests \
    f494ee8e83bff3410318719374af671199f3407bb84e991e3d122866c3af682e \
    2489e13ca5879595bac18b458273de0c85004b499552efcf42cd07be178ffe15
set projects ry-install ry-verify
set -l sizes 442603 316351
set take '
fn { print; if (/^end/) fn = 0; next }
/^# ── EMBEDDED CONFIG: DESTINATIONS/ { region = 1 }
/^# ── RUNTIME INIT/ { region = 0 }
/^set -g (VERSION|EXIT_GEN_NOFN) / || more || (region && /^set -g /) {
    print; more=/\\\\$/; next }
/^function _content_(_|HOME)/ { print; fn = !/; end( #.*)?$/ }'
set render '
set -g HOME /home/fixture
set -g _ROOT_UUID 12345678-1234-1234-1234-123456789abc
source "$argv[1]"; or exit 1
mkdir "$argv[2]"; or exit 1
cd "$argv[2]"; or exit 1
set names
for dst in $SYSTEM_DESTINATIONS $USER_DESTINATIONS
    set key (string replace -a / _ (string replace "$HOME" HOME "$dst"))
    set gen _content_$key
    $gen > "$gen"; or exit 1
    set -a names "$gen"
end
test (count $names) -eq 18; or exit 1
set base "$argv[2]"
cat $names > "$base.bin"; or exit 1
printf "%s\\n" $names > "$base.list"; or exit 1
env LC_ALL=C sort "$base.list" > "$base.sorted"; or exit 1
set ordered (cat "$base.sorted"); or exit 1
test (count $ordered) -eq 18; or exit 1
sha256sum $ordered > "$base.manifest"; or exit 1
set n (wc -c < "$base.bin"); or exit 1
set m (sha256sum < "$base.manifest"); or exit 1
set s (sha256sum < "$base.bin"); or exit 1
printf "Bytes: %s\\nManifest: %s\\nStream: %s\\n" "$n" "$m" "$s"; or exit 1
test "$n" -eq 6326; or exit 1
set manifest b3960fbe1c15af9c9e382178c709be6d9f0d536b8aaaf381da9b148cd820f316
set stream 081eb12e35ff4a9e33028f632c1c80c9bf0e60320d64c6b257029cdc584d0358
test (string split -m1 " " -- "$m")[1] = "$manifest"; or exit 1
test (string split -m1 " " -- "$s")[1] = "$stream"; or exit 1'
for i in 1 2
    set name $projects[$i]
    set src "$HOME/src/$name/$name.fish"
    test -f "$src"; and not test -L "$src"; or exit 1
    set -lu size (stat --printf %s -- "$src"); or exit 1
    test "$size" = "$sizes[$i]"; or exit 1
    cp "$src" "$work/$name.raw"; or exit 1
    printf '%s *%s\n' "$digests[$i]" "$work/$name.raw" > "$work/check"; or exit 1
    sha256sum -c "$work/check"; or exit 1
    awk "$take" "$work/$name.raw" > "$work/$name.fish"; or exit 1
    fish --no-config -c "$render" "$work/$name.fish" "$work/$name"
    or exit 1
end
diff -r "$work/ry-install" "$work/ry-verify"
or exit 1
echo 'The two generated trees match.'
```

Expect the final message `The two generated trees match.` and exit 0. Each tree contains 18 files totaling 6,326 bytes. Save the full path after `Fixture directory`. To reproduce the printed check, work inside that private directory and use the snippet on page 164. The printed check requires each tree to contain exactly 18 regular files. It also expects four regular summary files. Keep this trusted fixture separate from altered test copies. Remove temporary material only after checking the exact path and retaining any evidence you need.

| Output | SHA-256 for each project |
| --- | --- |
| Sorted file manifest | `b3960fbe1c15af9c9e382178c709be6d9f0d536b8aaaf381da9b148cd820f316` |
| Deployment-order byte stream | `081eb12e35ff4a9e33028f632c1c80c9bf0e60320d64c6b257029cdc584d0358` |

A matching byte stream can hide a path or file-boundary change. An equal manifest can miss an extra file. Compare both directories as well. A fixture cannot establish ownership, permissions, the files actually deployed or which kernel will boot.

</details>

### Check a verifier log

<details>
<summary>Check one full ry-verify log before replay (pages 121–122, 150–151 and 188)</summary>

Work on a private copy of a completed log on Linux. Record its SHA-256. In Fish with Python 3.12 or later, enter an absolute path in printable UTF-8 without quotes or line breaks. Use a trusted directory and a single-link regular file you own with mode `0400` or `0600`. The reader takes a nonblocking shared lock and checks the file identity before and after the read. The example accepts up to 8 MiB. Keep larger inputs intact for separate review.

Use this example for the stock `gtr9_pro` profile in 7.312.0 or 7.313.0, with no option or just `--verify`. Compare the scripts and generated profiles separately. The log cannot prove their identity.

The reader requires UTF-8, one JSON object per line, unique keys, a final newline, integer counters and timestamps with offsets in nondecreasing order. It expects one known kernel release (1–64 visible ASCII characters) before the first phase, a successful sudo check at the start of each phase and one summary for each. It compares counted messages with the printed and machine-readable summaries. Startup warnings affect the combined result.

On page 151, count a [static generator failure](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L2024-L2065) once as `GEN_FAIL`. The next row must identify the same destination and return code. If the generator used the adopted root UUID, the detail must also say `phase=nouuid_fallback`. Stop on a mismatch even if the totals agree.

Preserve unfamiliar records, preflight exits, interruptions, clock reversals or cleanup trailers for manual review. This reader checks consistency within a single stock run. It cannot authenticate the machine or prove that all expected probes ran.

```fish
begin
read -luP 'Full verifier JSONL path: ' vj
and builtin printf '%s\0' "$vj" | python3 -I -B -c '
import fcntl, io, json, os, re, stat, sys
from collections import Counter
from datetime import datetime

def need(ok, why):
    if not ok:
        raise SystemExit("Stop. Check " + why)

def unique(pairs):
    need(len(dict(pairs)) == len(pairs), f"duplicate key on line {n}")
    return dict(pairs)

def identity(s):
    need(stat.S_ISREG(s.st_mode) and stat.S_IMODE(s.st_mode) in (0o400, 0o600)
         and s.st_uid == os.geteuid() and s.st_nlink == 1, "private file")
    return s.st_dev, s.st_ino, s.st_size, s.st_mtime_ns, s.st_ctime_ns

try:
    raw = sys.stdin.buffer.read(4097)
    need(raw.endswith(b"\0") and len(raw) <= 4096, "path length")
    path = raw[:-1]
    need(os.path.isabs(path), "absolute path")
    before = identity(os.lstat(path))
    need(0 < before[2] <= 8 * 1024**2, "file size (up to 8 MiB)")
    flags = os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK | os.O_NOCTTY
    with os.fdopen(os.open(path, flags), "rb") as f:
        fd = f.fileno()
        fcntl.flock(fd, fcntl.LOCK_SH | fcntl.LOCK_NB)
        need(identity(os.fstat(fd)) == before, "file change")
        data = f.read(before[2] + 1)
        need(len(data) == before[2], "file size")
        need(identity(os.fstat(fd)) == before == identity(os.lstat(path)), "file change")
except (OSError, ValueError):
    raise SystemExit("Stop. Check the path, lock and file.") from None

rows, last = [], None
for n, line in enumerate(io.BytesIO(data), 1):
    try:
        r = json.loads(line.decode("utf-8"), object_pairs_hook=unique)
        stamp = r["ts"]
        date = datetime.strptime(stamp, "%Y-%m-%dT%H:%M:%S.%f%z")
    except (ValueError, TypeError, KeyError, RecursionError):
        sys.exit(f"Stop. Check JSON or timestamp on line {n}")
    need(line.endswith(b"\n") and re.fullmatch(r"\d{4}(-\d\d){2}T(\d\d:){2}\d\d\.\d{3}[+-]\d{4}", stamp, re.ASCII)
         and (last is None or date >= last), f"line ending or clock on line {n}")
    rows.append(r)
    last = date

need(len(rows) >= 3, "record count")
h, *body, f = rows
need(set(h) == set("ts event mode version profile verbose argv".split()) and h["event"] == "header"
     and h["version"] in ("7.312.0", "7.313.0") and h["profile"] == "gtr9_pro" and h["verbose"] is True
     and isinstance(h["argv"], list) and h["argv"] and all(isinstance(a, str) and a.strip() for a in h["argv"])
     and h["argv"][1:] in ([], ["--verify"]), "header")
keys = "pass fail warn gen_fail exit_code".split()
need(set(f) == {"ts", "event", "mode", *keys} and f["event"] == "footer" and h["mode"] == f["mode"] == "verify"
     and all(type(f[k]) is int and 0 <= f[k] < 10**9 for k in keys), "footer, mode or number type")
need(all(set(r) == {"ts", "event", "data"} and r["event"] == "log"
         and isinstance(r["data"], str) and r["data"].strip() for r in body), "log rows")
d = [r["data"] for r in body]
need(not any(re.search(r"[\x00\ud800-\udfff]", t) for t in h["argv"] + d), "NUL or surrogate")
need(all(re.match(r"(?:=== |SUDO_CACHE_|[A-Z][A-Z0-9_]*: )", t) for t in d), "log prefixes")
marks = [i for i, t in enumerate(d) if t.startswith(("===", "VERIFY_RESULT"))]
need(len(marks) == 7, "phase markers")
a, b, c, x, y, z, end = marks
kernel = [i for i, t in enumerate(d) if t.startswith("KERNEL_RELEASE")]
need(len(kernel) == 1 and kernel[0] < a
     and re.fullmatch(r"KERNEL_RELEASE: (?!(?i:unknown)$)[!-~]{1,64}", d[kernel[0]]), "single startup kernel")
need([i for i, t in enumerate(d) if t.startswith("SUDO_CACHE_")] == [a+1, a+2, x+1, x+2],
     "two complete sudo gates")
need(d.count("ECHO: VERIFICATION SUMMARY") == 2, "summary headings")
need(x == c+1 and end == z+2 and end == len(d)-1, "phase order and trailer")

def file_failure(text, detail):
    # A home directory can itself contain a diagnostic message.
    path, sep, why = text.removeprefix("FAIL:   ").rpartition(": ")
    if not (text.startswith("FAIL:   /") and sep):
        return False
    if why == "symlink — a managed destination must be a regular file":
        return detail == f"VERIFY_STATIC_SYMLINK: dst={path}"
    if why in ("missing", "unreadable", "missing or unreadable (sudo cache lapsed)"):
        return detail == f"VERIFY_STATIC_READ_FAIL: dst={path} reason={why}"
    rc = re.fullmatch(r"unexpected read rc=([1-9][0-9]{0,2})", why)
    if rc:
        return 2 < int(rc[1]) < 256 and detail == f"VERIFY_STATIC_READ_UNEXPECTED: dst={path} rc={rc[1]}"
    why = why.removesuffix(" (compared under the file\x27s own root UUID)")
    if why in ("MISMATCH", "MISMATCH (bytes after a NUL)", "MISMATCH (size unreadable)"):
        tag, _, fields = detail.rpartition(" expected_content_sha=")
        digest = r"(?:[0-9a-f]{64}|ERR)"
        return tag == f"VERIFY_STATIC_MISMATCH: dst={path}" and re.fullmatch(
            digest + " actual_content_sha=" + digest + r" expected_chars=[0-9]+ actual_chars=[0-9]+"
            r"( expected_bytes=[0-9]+ actual_bytes=[0-9]+)?", fields)
    return False

def count(lines, phase="startup"):
    out, generators = Counter(), set()
    sysctl = "/etc/sysctl.d/95-ry-overrides.conf"
    envd = "/.config/environment.d/10-environment.conf"
    extra = " — malformed entries: "
    for i, t in enumerate(lines):
        if t.startswith("VERIFY_STATIC_GEN_FAIL"):
            pair = re.fullmatch(
                r"VERIFY_STATIC_GEN_FAIL: dst=(/[^\x00-\x1f\x7f-\x9f]+) "
                r"rc=([1-9][0-9]{0,2})( phase=nouuid_fallback)?", t)
            need(phase == "static" and i and pair and int(pair[2]) <= 255, "static generator detail")
            dst, rc, adopted = pair.groups()
            note = " under the adopted root UUID" if adopted else ""
            result = f"FAIL:   {dst}: generator failed{note} (rc={rc})"
            listed = (rc == "13" and dst == sysctl) or (rc == "14" and dst.endswith(envd))
            prev, prefix = lines[i-1], result + extra
            need(prev == result or (listed and not adopted and prev.startswith(prefix)
                 and prev[len(prefix):].strip()), "preceding generator failure")
            generators.add(i-1)
    for i, t in enumerate(lines):
        tag, _, msg = t.partition(": ")
        if tag in ("OK", "WARN", "FAIL", "ERR"):
            need(msg.strip(), "empty result")
            if tag == "FAIL" and i not in generators:
                suspect = (re.search(r": generator failed( under the adopted root UUID)? \(rc=[^)]*\)\Z", t)
                           or t.startswith(f"FAIL:   {sysctl}: generator failed (rc=13)" + extra)
                           or f"{envd}: generator failed (rc=14)" + extra in t)
                if suspect:
                    need(phase == "static" and i+1 < len(lines)
                         and file_failure(t, lines[i+1]), "missing generator detail")
            out["GEN_FAIL" if i in generators else "FAIL" if tag == "ERR" else tag] += 1
    return out

def summary(q, title, scope=""):
    state = "FAIL" if q["FAIL"] or q["GEN_FAIL"] else "WARN" if q["WARN"] else "OK"
    text = ", ".join(f"{q[k]} {k}" for k in ("OK", "WARN", "FAIL", "GEN_FAIL") if q[k] or k == "OK")
    prefix = f"VERIFY_RESULT: scope={scope} status={state.lower()}" if scope else "VERIFY_RESULT_COMBINED:"
    fields = "".join(f" {k.lower()}={q[k]}" for k in ("OK", "FAIL", "WARN", "GEN_FAIL"))
    return [f"{state}: {title}: {text}", prefix + fields]

total = count(d[:a])
title = "Combined (" + ("startup + " if total else "") + "static + runtime)"
for phase, start, stop, recap in (("static", a, b, c), ("runtime", x, y, z)):
    label = "=== " + phase.upper() + " VERIFICATION "
    need(d[start] == label + "START ===" and d[stop] == label + "END ===", phase + " boundaries")
    need(d[start+1:start+3] == ["SUDO_CACHE_START", "SUDO_CACHE_OK"], phase + " gate")
    q = count(d[start+1:stop], phase)
    need(q and d[stop+1:recap+1] == ["ECHO: VERIFICATION SUMMARY", *summary(q, "Results", phase)], phase + " counts")
    total.update(q)
need(d[z+1:] == summary(total, title), "combined totals")
kinds = ("OK", "FAIL", "WARN", "GEN_FAIL")
exit_code = int(bool(total["FAIL"] or total["GEN_FAIL"]))
need([f[k] for k in keys] == [*(total[k] for k in kinds), exit_code], "footer totals or exit")
print("Rows and totals agree", h["version"], {k: f[k] for k in keys})
'
and test "$pipestatus" = "0 0"
end
```

**Check the reader first.** Run `echo $status` immediately and require 0. The printed `exit_code` belongs to the verifier run. Read that value and its counts separately. Agreement can include failed checks. Review skipped tests and original rows. An omitted informational message or a consistently rewritten file can escape detection. Confirm the host, boot ID, root, kernel and capture times independently. Compare the input digest again before building. The installer log has a different schema.

See [counter handling](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L994-L1044) and [combined totals](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L3252-L3274).

</details>

### Replay the frame example

<details>
<summary>Try the calculator on four synthetic traces without writing a CSV (pp. 57–58 and 83)</summary>

First [check the copied listing](#check-a-copied-listing) for `057-1`. Save a separate copy as `c07.fish` in a private working directory. Change only `set -l csv '/path/to/raw.csv'` to `set -l csv '/dev/stdin'`. Keep `hz` at 60. It sets the late-frame threshold. It does not cap the generator at 60 fps. Review that single change. Use Fish 3.6 or later on Linux with Python 3.9 or later and GNU awk or mawk. Run the entire block in a clean session.

The example reads at most 65,537 bytes, requires a regular file no larger than 64 KiB and refuses symbolic links. It checks the normalized digest **after** the path edit and runs that checked text from memory. The original listing checksum applies before the edit. A missing file or failed check can stop the block silently. Require all four results and status 0.

The generator sends 1,000 synthetic rows at a time directly to the calculator. The 13 unrelated numeric columns contain zero placeholders. These are teaching examples. Keep them out of your measured results.

```fish
test -f ./c07.fish; and not test -L ./c07.fish
and set -lu calc (python3 -I -B -c '
import hashlib, os, stat, sys
flags = os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK | os.O_NOCTTY
with os.fdopen(os.open("./c07.fish", flags), "rb") as f:
    if not stat.S_ISREG(os.fstat(f.fileno()).st_mode):
        raise SystemExit("Stop. Use a regular file.")
    raw = f.read(65537)
lines = raw.replace(b"\r\n", b"\n").removesuffix(b"\n").split(b"\n")
code = b"".join(line.lstrip(b" \t") + b"\n" for line in lines)
pin = "5dfbfceae91941cc5c50d3a2f6a95a92e534c8a1ffbfd47011b612af40653c04"
if len(raw) > 65536 or hashlib.sha256(code).hexdigest() != pin:
    raise SystemExit("Stop. Check the edited copy.")
sys.stdout.buffer.write(code)
' | string collect -N)
and test "$pipestatus" = "0 0"; and test -n "$calc"
and begin
    set -lu passed
    for model in A B C D
        printf '\nC07 synthetic %s\n' "$model"
        env LC_ALL=C awk -v model="$model" '
        BEGIN {
            head="fps,frametime,cpu_load,cpu_power,gpu_load,cpu_temp,gpu_temp,"
            head=head "gpu_core_clock,gpu_mem_clock,gpu_vram_used,gpu_power,"
            print head "ram_used,swap_used,process_rss,cpu_mhz,elapsed"
            for (i=1; i<=1000; i++) {
                ms=16
                if (model=="B" || model=="C") {
                    if (i>=991 && i<=999) ms=25
                    if (i==(model=="B" ? 1000 : 101)) ms=100
                }
                t+=ms*1000000
                if (model=="D" && i==501) t+=100000000
                printf "%.9f,%d",1000/ms,ms
                for (j=3; j<=15; j++) printf ",0"
                printf ",%.0f\n",t
            }
        }' | fish --no-config -c "$calc"
        set -l rc $pipestatus
        if test "$rc" != "0 0"
            printf 'Stop at %s. Generator and calculator exits were %s\n' "$model" "$rc" >&2
            break
        end
        set -a passed "$model"
    end
    test "$passed" = "A B C D"
end
```

All four traces should report 1,000 frames, median 16 ms and p99 16 ms. Require all four outputs and both commands to succeed in each pass. Compare the two clocks separately.

| Trace | p99.9 (ms) | 1% low (fps) | 0.1% low (fps) | Over 25 ms | Timestamp span (s) | Sum after first frame (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 16 | 62.50 | 62.50 | 0 | 15.984 | 15.984 |
| B | 25 | 30.77 | 10.00 | 1 | 16.149 | 16.149 |
| C | 25 | 30.77 | 10.00 | 1 | 16.149 | 16.149 |
| D | 16 | 62.50 | 62.50 | 0 | 16.084 | 15.984 |

**A and B reproduce case C07.** Nine frames land exactly on the boundary in B. Only the 100 ms frame is late. **C moves the stall** from frame 1,000 to frame 101. Every summary above stays the same. Keep the original order to find an event. **D moves the clock** by 100 ms at frame 501 while keeping A’s frame times. The calculator accepts increasing timestamps. The mismatch is a reason to check timing and capture boundaries before interpreting the result. A real mismatch alone cannot identify a cause.

</details>

### P9 checklist

**Change machines between the two examples on page 185.** The first runs on the host for P8. The second belongs only in the disposable P9 restored guest. Keep the baseline offline. Use the [pinned KVM helper][kvm] on a network you control and authorize. The optional helper makes real requests. Use a terminal in the restored guest and type `GO` yourself after the checks below. The prompt rejects a pipe or a file.

1. On the host, identify the restored guest and proxy by UUID. The host listing on page 185 shows only domains configured to start automatically. Use `virsh -c qemu:///system list --all --uuid` for the full inventory. Check each domain’s state and interfaces. Keep the original guest shut down. Confirm the isolated loopback endpoints, owners of ports 27940 and 27941 and the live forwarding policy. Verify that neither guest can reach the LAN. Stop on an unrecognized interface, bridge, policy rule or port owner.
2. In the restored guest, inspect **both** route tables. Expect the private link from `192.168.248.2/30` to the proxy at `192.168.248.1:3128`. Check for an unexpected default route, other egress or external DNS. The first two queries must succeed. Review the [ten possible requests](https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.fish#L1285-L1325). Type `GO` only if you have verified isolation and intend to run them.
3. The helper repeats both queries. It can continue after a failed query. Compare both listings again. Stop the review on a missing or changed route table, even if the final status is zero. Check both IP families and correlate denials with the proxy log.

| Request | Expected result |
| --- | --- |
| Two allowed HTTPS origins | curl succeeds. The tunnel opens with 200. The origin status can range from 200 through 599. An application error can still prove network reachability. |
| Five denied HTTPS destinations | curl fails. The proxy returns 403 for CONNECT. The origin status is 000. |
| Plain HTTP through the proxy | curl succeeds with tunnel code 000 and HTTP 403. |
| Two direct HTTPS destinations | A route lookup fails with `Network is unreachable`. A direct curl attempt exits 7 with HTTP 000. |

These tests cover only the named destinations. Recheck isolation before enabling any client. Return to the offline baseline when finished.

### Check a dashboard capture

<details>
<summary>Check a private one-second ry-dashboard log before aligning it with a game (pp. 186–187)</summary>

**Why 3% can hide a busy CPU (p. 187).** Open panel 1 (`-p 1`) and [press `d`](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L1763-L1777) to see each logical CPU. In the example, one CPU is at 100% and the other 31 are idle. The mean is 3.125%. The log shows `cpu_load: 3`.

The [per-CPU calculation](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L845-L879) counts I/O wait as idle and drops fractional percentages. The [average](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L1576-L1585) skips missing readings and drops the fraction again. If only the busy CPU reports, the same workload can show 100%. With no usable readings, JSONL records `null`. Check the individual rows before drawing conclusions from a low average.

**Read the filter separately from the colors.** Page 187 uses `--no-color` and selects rows at 85 °C CPU temperature or 76 W power and above. With colors on, the [profile](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L50-L51) and [display rules](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L1602-L1614) turn CPU temperature yellow at 70 °C and red at 90 °C. On this APU’s PPT channel, power turns yellow at 76 W and red at 90 W. The [comparisons](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L1522-L1528) include each boundary. Check for throttling independently.

**Double-check panel 5 on page 186.** The [unit and mask counts](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L1240-L1279) normally refresh every fifth sample. In a controlled test, the failed-unit list succeeded but the [unit query timed out](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L1392-L1396). The screen kept 5/5 expected units and 11/11 masks with zero unverified. The [five units](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L53-L54) include four services and `fstrim.timer`. The next successful query showed 4/5. An inactive [runtime mask](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L1353-L1361) can also count here while [the verifier](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L2321-L2326) expects a persistent mask.

For any disputed unit on page 126, check `LoadState`, `ActiveState` and `UnitFileState` with `systemctl show`. Confirm the command succeeded. The [journal query](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L1232-L1238) can fail and still leave the [no visible errors message](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L1888-L1895). In the same account, run `journalctl -b 0 -p err --since "5 minutes ago" -n 5 --no-pager`. Check stderr, the exit status and journal permissions. Compare promptly because that window moves.

A 65-second timer limits how long the recorder runs. It cannot guarantee 65 samples. A write error can stop recording while the panels keep updating. Save the start and stop times independently, watch stderr and keep the log path from page 187. Stop recording before reading the file. Keep the original private.

Use this check for **one unmodified JSONL capture** from [the pinned 1.9.0 build][dashlog] at `-i 1`. Run as the recording user in Fish with Python 3.12 or later on Linux. Enter the **absolute path** in printable UTF-8 without quotes or line breaks. Use a 0600 file. Use a local directory you own and control. Each parent must be trusted. The check opens only a private, single-link regular file, takes a nonblocking shared lock and accepts up to 2,048 bytes per row, including the final LF. It expects integer readings within signed 64-bit range or null. It rejects other formats, including a CSV, a pretty-printed copy or a later schema.

```fish
begin
read -luP 'Dashboard JSONL path: ' capture
and builtin printf '%s\0' "$capture" | python3 -I -B -c '
import fcntl, hashlib, json, os, stat, sys
from datetime import datetime

def need(ok, reason):
    if not ok:
        raise SystemExit(f"Stop at row {n}. Check {reason}.")

def identity(s):
    need(stat.S_ISREG(s.st_mode) and stat.S_IMODE(s.st_mode) == 0o600
         and s.st_uid == os.geteuid() and s.st_nlink == 1, "private file")
    return s.st_dev, s.st_ino, s.st_size, s.st_mtime_ns, s.st_ctime_ns

keys = ("timestamp cpu_freq_avg cpu_temp cpu_load gpu_sclk gpu_temp gpu_busy "
        "gpu_power net_rx_rate net_tx_rate stor_root_pct sys_failed "
        "therm_package therm_fan therm_tdp").split()
n = gaps = longest = end_row = 0
seen = dict.fromkeys(keys[1:], 0)
digest = hashlib.sha256()
try:
    raw_path = sys.stdin.buffer.read(4097)
    need(raw_path.endswith(b"\0") and len(raw_path) <= 4096, "path length")
    path = raw_path[:-1]
    need(os.path.isabs(path), "absolute path")
    initial = identity(os.lstat(path))
    flags = os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK | os.O_NOCTTY
    with os.fdopen(os.open(path, flags), "rb") as f:
        fd = f.fileno()
        fcntl.flock(fd, fcntl.LOCK_SH | fcntl.LOCK_NB)
        need(identity(os.fstat(fd)) == initial, "file change")
        while raw := f.readline(2049):
            n += 1
            need(len(raw) <= 2048 and raw.endswith(b"\n"), "row length or final LF")
            row = json.loads(raw.decode("ascii"))
            need(type(row) is dict and list(row) == keys, "field names and order")
            stamp = row["timestamp"]
            need(type(stamp) is str and len(stamp) == 25, "timestamp format")
            now = datetime.fromisoformat(stamp)
            need(now.tzinfo is not None and now.isoformat(timespec="seconds") == stamp,
                 "local timestamp and numeric offset")
            for key in seen:
                v = row[key]
                need(v is None or (type(v) is int and -2**63 <= v < 2**63), key)
                seen[key] += v is not None
            need(row["therm_package"] == row["cpu_temp"], "CPU temperature alias")
            wire = json.dumps(row, separators=(",", ":")).encode("ascii")
            need(raw == wire + b"\n", "duplicate keys or changed representation")
            if n == 1:
                first = now
            else:
                step = int((now - last).total_seconds())
                need(step > 0, "equal or reversed timestamps")
                gaps += step > 1
                if step > longest:
                    longest, end_row = step, n
            last = now
            digest.update(raw)
        need(n >= 2 and f.tell() == initial[2], "two or more complete rows")
        need(identity(os.fstat(fd)) == initial == identity(os.lstat(path)), "file change")
except (OSError, ValueError, OverflowError, RecursionError):
    raise SystemExit(f"Stop at row {n}. Check path, lock, JSON and date.") from None

print("rows", n, "first", first.isoformat(), "last", last.isoformat())
print("span_s", int((last - first).total_seconds()), "steps_over_1s", gaps)
print("longest_s", longest, "between_rows", end_row - 1, end_row)
for key in seen:
    print(key, "read", seen[key], "missing", n - seen[key])
print("sha256", digest.hexdigest())
'
and test "$pipestatus" = "0 0"
end
```

**Check the reader first.** Run `echo $status` immediately and require 0. Compare the SHA-256 with the private original.

**Read the gaps before the values.** For example, three rows at 0, 1 and 4 seconds have a four-second span and one long step, from row 2 to row 3. That step spans three seconds. It does not establish that two records were lost. The wall clock has one-second resolution. Scheduler delay, collection time, suspension and clock adjustments can all affect it. A repeated timestamp stops this comparison even if both samples are genuine. A stop at row 0 means the file could not be checked.

Only use a metric over the interval that actually has readings. A numeric zero counts as a reading. A null does not. The package temperature is a second copy of the CPU reading in this build. It provides no independent temperature check. An intact stream can still join two sessions, omit the end of a run or describe the wrong device. Record the boot, PCI identity, sensor labels, network interface and workload boundaries separately. [Interface selection](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L932-L957) tries a usable IPv4 default before IPv6, then falls back to a carrier link or another non-loopback interface. Check the route to the actual peer on page 116. Inspect missing rows around the event itself. A one-second sample cannot locate a 25 ms stall.

</details>

## Field addendum

Page 204 points here from the book’s index. Revision 21 drew on the 125-page *CachyOS Systems Audit* by Ryan Musante, dated 26 December 2026. The field checks adapt its recovery, evidence and fault-handling guidance to this software. The 52 acceptance cases and 27 probe notes retain separate identifiers. All page ranges below refer to the **Tuning Audit**.

### How to compare a game

The protected profile uses 3440 × 1440 at fixed 60 Hz, a 32 GiB graphics reservation, 85 W and 90 °C. Confirm the real configuration and both fans before testing. These are owner choices. A maximum chip specification or a published review of a different unit does not authorize changing them.

| Objective | Matched comparison | Record before choosing |
| --- | --- | --- |
| Consistent play | Start with one 60 fps cap and FIFO. For a GPU-bound scene, compare native rendering with 85% scale at the same output size. | Track the 99th percentile frame time, the share above 25 ms, input response and image detail. |
| Peak throughput | Use an offline scene, no frame generation and an uncapped baseline. Lower only shadow quality one step. | Compare FPS and slow frames. A 60 Hz display still refreshes 60 times per second. |
| Quiet operation | Compare one cap at 60 with one at 30 fps. Keep the seat, microphone, room noise, airflow and fan control fixed. | Use 33.33 ms as the 30 fps frame budget. Record background sound, average and peak dBA, response and any tonal fan changes. Treat an uncalibrated phone as a relative indicator. |
| Sustained power | Keep the selected firmware limits. Log package power, clocks and temperatures alongside frame times for ten minutes. | Distinguish wall input from processor power. Stop on a stalled fan, loss of cooling, abnormal heat, machine errors or resets. |
| Streamed play | Establish local play first. Compare wired and wireless paths with the same host, client, codec, bitrate and display mode. | Record render, encode and decode times separately. Match gateway and remote intervals. Reset the comparison if routes or counters change. |

Warm the scene to a stable temperature. Match starting conditions and duration, alternate both orders, and keep cold and warm cache runs separate. Preserve the unmodified launch field and restore it after each comparison. A diagnostic run with extra logging belongs outside the timing set. The experiments in the book are grouped on pages 59, 60 and 66.

The [ComputerBase test of 3 January 2026](https://www.computerbase.de/artikel/prozessoren/amd-ryzen-ai-max-395-test.95300/) used an earlier GTR9 Pro with Intel networking. The game charts on page 52 show 83.4% to 96.4% of the 120 W mean FPS retained at 85 W. The reviewer also saw two games progress less than expected during fixed 20-second runs. Keep the ending position as well as the elapsed time. The published first percentile and the reciprocal of a slow-frame mean are different measurements.

Use **one change at a time**. Check what the game received before adding another scheduler, power manager or limiter. The profile already sets processor, graphics and session policy. Compare pages 21, 47, 110–112 and 119 with the process and hardware actually running. A smoother graph alone cannot establish lower input latency.

### Evidence to retain

- **Storage recovery** — Identify source and destination by physical device, capacity and filesystem. Stop repeated reads on unstable media. On healthy media, keep an independent copy, check file counts, byte totals, exclusions and digests, then reconnect and open a restored file in its application.
- **Networking** — Compare the same wired and remote endpoints over the same interval. Preserve link state, route, packet counts and loss separately from latency. Verify the actual management path before any reload, including the VPN and rules owned by other services.
- **Privacy** — Keep raw logs and the hosts they identify private. An attachment-free report can still disclose paths, account details, identifiers and application data. Inspect the exact PDF, metadata and exported JSON. Keep access limited and set a retention date.
- **Verification** — Distinguish missing observations from zero values. Record stdout, stderr and immediate status separately. Preserve both successful and failed controls, including inconclusive probes and skipped checks. Repeat on the same builds before claiming a fix.

See the [recovery guidance from NIST](https://csrc.nist.gov/pubs/sp/800/184/final), [incident response guidance](https://csrc.nist.gov/pubs/sp/800/61/r3/final), [Linux USB4 and Thunderbolt documentation](https://docs.kernel.org/admin-guide/thunderbolt.html) and [nftables manual](https://netfilter.org/projects/nftables/manpage.html).

### Acceptance tests

**Proposed checks, with no hardware sign-off.** The IDs preserve the 52 test cases of the separate Systems Audit. Each row identifies where to look and what to verify. The rows do not claim that every current program meets the criterion. Use disposable fixtures for failures. Reserve physical trials for a matching test system with local access, verified recovery and board-specific approval.

Keep the test ID, build, owner, UTC interval, boot, expected outcome, immediate status, observed result, private evidence digest, rollback and next review date together. A critical omission keeps the corresponding check open. Retest across the same restart, reconnect or login boundary that exposed the problem.

<details>
<summary>AT01–AT52 · Source identity, boot, storage, devices, networking and recovery</summary>

#### Source identity and logs

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT01 | 20, 123, 163–169 | Pin both scripts. Compare constants, dispatch and all generated bytes. Alter one renderer in a fixture. Identify its producer and retain both manifests. |
| AT02 | 139–143, 170–171 | Test all 18 destinations with changed bytes, missing files, denied reads, links, directories and FIFOs. Reject special files before reading. Separate a lost sudo ticket from drift. |
| AT03 | 120–121, 145–146 | Capture both streams and the immediate `--check` status. Expect silence, 0 when clean, 3 if blocked before confirming drift and 10 for confirmed drift even after a later block. |
| AT04 | 121, 139, 151 | Reconcile startup, static, runtime and footer counts. Expect 0 for warnings alone, 1 for a static or runtime `FAIL` or a static `GEN_FAIL` and 3 for a preflight block. A static failure keeps 1 across a later runtime gate. |
| AT05 | 120–122, 140, 152 | Check ownership, 0700 on new `~/ry-install` and log directories, and 0600 on logs. Test existing parents separately. Simulate a write failure and check early cleanup, stale logs and preflight names. |
| AT06 | 121–122, 149, 153 | Link a complete, successful full installation to the next boot on the same host. Match each later capture to that boot. Reject stale, ambiguous, single-file or same-boot installation records. |

#### Boot and storage

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT07 | 86–87, 106–109, 156 | Compare default, one-shot and actual boot selections. Preserve token order and duplicate roots. Match the running kernel and mounted root. Distinguish later disk updates from boot evidence. |
| AT08 | 36, 107–109, 181 | Test stale, missing, empty and corrupt nonempty images. Resolve every path and link within the boot tree. Verify fallback, custom entries and an independent rescue boot after regeneration. |
| AT09 | 106–107, 137, 145 | Distinguish restricted access from an absent EFI partition. Verify the exact mount, supported links and effective FAT masks. Hold deployment on an unsupported layout. |
| AT10 | 106, 137–139 | Discover supported columns in `lsblk` and `findmnt` separately. Flag omitted fields. A failed query leaves the affected observation open even when some output looks valid. |
| AT11 | 106–107, 126, 137 | Trace the mounted root to the intended device. Separate a new filesystem error, an actual read-only remount and the configured `errors=remount-ro` policy. |
| AT12 | 102, 107, 129, 157 | Identify the boot, device and checker in the initrd or host. Preserve raw status bits for repairs, reboot requests and failures even if the service wrapper reports success. |

#### Runtime evidence

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT13 | 117, 143–145, 162 | Distinguish a completed inactive oneshot from a failed unit. Test a missing user bus and timeouts in both unit queries. A missing PowerDevil service must leave other failed units visible. |
| AT14 | 113–114, 157–159 | Separate I/O incidents and recovered GPU resets from routine session messages. Match device, boot and time. Keep severity, recurrence, recovery and any truncation visible. |
| AT15 | 114, 122, 162 | Compare adjacent boots. Record journal access, retention and filters. Keep older incidents dated. A gap cannot clear them, and a current failure needs current evidence. |
| AT16 | 122, 144, 160 | Match SMART fields to each drive. Decode warning bits, spare thresholds and wear. Keep large counts exact. Omit one drive’s data and require an unknown result even when another drive passes. |
| AT17 | 115–116, 160 | Compare ordered readings on the same controller with matching units and scope. Start a new baseline after replacement, a counter reset or an incompatible firmware change. |

#### Processor and device paths

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT18 | 100, 110–112 | Run an approved accelerator workload as the intended user. Distinguish failed binding or firmware initialization from missing tools, denied access and unsupported hardware. |
| AT19 | 19, 110–112 | Trace PCI ID `1022:17f0` to `amdxdna`, its IOMMU group and accelerator node. Renumber the fixture with a second accelerator present. Confirm identity, access and execution separately. |
| AT20 | 95, 100, 112, 132 | For a deliberately disabled accelerator, confirm the policy and actual binding before marking its workload inapplicable. A second device can keep the driver loaded. |
| AT21 | 100, 102–103, 110 | Compare requested DMA policy and group defaults. Distinguish denied access from a missing group. Check each client’s binding and active domain before claiming isolation. |
| AT22 | 110–111, 144, 158 | Map online CPUs to distinct policies. Compare driver, governor, limits and exposed preferences. Preserve valid differences. Flag invalid ranges, missed targets and absent readings separately. |
| AT23 | 47, 54, 63–64, 114, 119 | Run a known application for each required Vulkan architecture. Confirm the bound GPU, libraries, display state and completed work. Separate a reset from a benign headless diagnostic. |

#### Networking and sessions

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT24 | 100, 104, 117, 131 | Vary input and forward drops, rule order, hook priority and dormancy in a fixture. Match bound sockets to policy. Test required and denied traffic with local recovery. Preserve unrelated tables. |
| AT25 | 101, 115–117, 138 | Check expected DNS answers and NXDOMAIN, clock sync, link, route and service separately. A sync flag gives no offset. The disabled connectivity probe cannot certify the route. |
| AT26 | 69, 116, 136, 138 | Model filtered ICMP with working routes and DNS. Check the actual interface, destination and service. A timeout alone cannot establish an outage or a silent-check mismatch. |
| AT27 | 117–119, 144, 188 | Distinguish a headless session, missing user bus, idle audio service, absent camera and disconnected headset. Skip only affected checks. Leave stopped services and client files unchanged. |

#### Package integrity and probe safety

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT28 | 117–118, 143–145 | Tie a changed mode, group or ACL to the installed build, exact path and effective tmpfiles rule or access policy. Limit each exception to the field it explains. |
| AT29 | 117, 143, 171 | Check altered executable content against the authenticated package of the same build. Use the recorded digest algorithm. A legitimate mode change cannot excuse changed bytes. |
| AT30 | 106, 118, 139 | Revisit package warnings by version and path. Separate stale cache, branding, timestamp, permission and content differences. Account for FAT metadata derived from mount options. |
| AT31 | 21–22, 143–146 | Omit an optional tool, then a required one. Keep unaffected checks usable. Identify each lost observation and apply the selected mode’s prerequisite and exit rules. |
| AT32 | 121–122, 152–153 | Use synthetic identifiers to check console output and log excerpts. Verify the shareable PDF contains no attachments. Inspect its text, metadata and separate JSON before sharing. |
| AT33 | 22, 137, 143–145 | Simulate partial output, slow reads, FIFOs and traversal loops. Bound time, depth and output. Preserve each producer’s status and any truncation. Test the overall deadline separately. |
| AT34 | 119, 137–140, 144 | Track successful, failed and interrupted verification in a disposable session. Allow approved log writes only. Flag new client files, network configuration writes and idle audio activation. |

#### Repeatability and failure handling

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT35 | 163–166, 207 | Run separate syntax and behavior checks in clean Fish sessions at the minimum and target versions. Keep `regex-easyesc` enabled. Record exact Fish and Awk builds. |
| AT36 | 20–23, 123–134 | Compare 18 paths, 15 boot tokens, ordered arrays, dispatch and output trees. Identify each deliberate profile edit. Changing only the fixture root UUID should affect file 02 alone. |
| AT37 | 135–136, 145–146 | Model a deferred restart alone and then add a file mismatch. Deferral alone should leave a clean `--check` at 0. Independent confirmed drift must give 10. Recheck after activation. |
| AT38 | 136–140, 151, 181 | Distinguish a preflight block (3), a single-file write or readback failure (1) and a boot-critical rebuild failure (4). Pair exit 4 with a conflicting PASS. Preserve recovery copies and do not reboot. |
| AT39 | 106, 137–139, 160 | Trace every storage parent, including device-mapper, RAID and multipath where present. Keep diagnostics separate from deployment support. Hold deployment on an ambiguous mapping. |
| AT40 | 22, 137–138, 143 | Identify the effective package database, transaction and lock holder. Separate dependency or ownership faults from blocked inspection. Preserve the evidence without a refresh or repair. |
| AT41 | 121–122, 151, 166 | Replay the same events through compatible readers. Compare phase counts, skipped rows, process exits, PDF and JSON results. Keep new metadata versioned. A skip cannot add a pass. |

#### Hardware and recovery

| Case | Pages | Acceptance check |
| --- | --- | --- |
| AT42 | 91, 115, 127, 144, 160 | Expect OK for each active zram device, INFO for other swap and WARN for none. With xswap present and zswap off, expect a separate warning. An unreadable swap list warns and skips that check. |
| AT43 | 106, 126, 138, 160 | Check free bytes and ext4 inodes separately. A missing FAT inode count cannot prove exhaustion. Verify journal state on the mapped device. Distinguish lifetime errors from new ones. |
| AT44 | 89, 117, 160 | Compare requested APST with controller readback and the trim timer with the last service result. Model missing `smartctl` and decode its status bits. Issue no trim, feature write or self-test. |
| AT45 | 44, 52–53, 112–114 | Match sensor channels to devices and verify both fans. Preserve typed values. Separate zero, missing and invalid readings from configured limits. Check sustained behavior across the run. |
| AT46 | 44, 102, 158, 175–177 | Distinguish loaded microcode from proof of a boot-time update. Check kernel mitigation status and persistent taint flags. Confirm board applicability with the manufacturer. |
| AT47 | 69, 116, 161, 175 | Match controllers, radios and routes. Restart counts after a reset or replacement. Separate radio blocking, capability, negotiated rate and throughput. Check both ports after cold and warm starts. |
| AT48 | 36, 118, 138–140 | Trace original, latest and volatile copies through interrupted writes or failed flushes. Keep valid empty originals. Reject linked or ambiguous markers. Prove restoration from this run. |
| AT49 | 104, 116–117, 136 | Map VPNs, management paths, boot consumers of `network-online.target` and the actual readiness provider. Allow documented offline operation. Defer changes on an uncertain required path. |
| AT50 | 100, 102–103, 161 | Trace the dock to its USB4 controller, authorization, DMA protection and driver after renumbering. Distinguish denied inspection from an unauthorized device. Keep bindings unchanged. |
| AT51 | 34–35, 139–140 | Treat longer retention and new diagnostics as proposals pending approval. Specify compatible limits, restore selection, rollback and side effects before counting any new coverage. |
| AT52 | 114, 117, 162 | Match unit, executable, session, boot and symptom. Check system and user journals. Distinguish no visible crash from a denied, failed or wrong-boot query. Exclude core contents. |

</details>

### Interpreting a probe

An empty answer can mean a successful search with no matches, a missing prerequisite or a failed request. Keep the diagnostic and the exit status with the result. Match the device and boot before comparing two samples.

<details>
<summary>T01–T27 · How to interpret partial, empty or conflicting output</summary>

| Probe | Pages | Interpretation |
| --- | --- | --- |
| T01 | 183–185 | For virtualization detection, distinguish a negative result from a probe failure. Save the returned name, diagnostics and status together. |
| T02 | 137, 143 | An empty orphan or foreign query may exit 1. Check DBPath and package-database access. Foreign classification also depends on the available sync metadata. |
| T03 | 114, 117, 162 | A nonzero coredump query may simply mean no matches. Check boot selection, journal visibility and the diagnostic before closing the case. |
| T04 | 117, 160 | For oneshot units inspect the last result and actual effect. Check persistent and live firewall policy separately. A scheduled trim need not have completed. |
| T05 | 117–119, 145 | A headless session or a deliberate sleep mask can be valid. List each observation lost when the user manager is unavailable. |
| T06 | 106, 145, 155 | Confirm the mounted ESP and effective FAT masks. Compare bytes separately from synthesized owner, group and mode. |
| T07 | 28, 106, 137 | Track usable space and image growth. Zero or unavailable FAT inode totals alone cannot establish exhaustion. |
| T08 | 106–107, 137 | Use only authorized reads. Distinguish an expired ticket or denied path from a missing file. |
| T09 | 106–107, 137, 179 | Resolve both boot paths. The host profile can use a supported link to the ESP. The live ISO installer requires a direct mount at `/boot`. Neither profile supports a separate XBOOTLDR here. |
| T10 | 106, 126, 137 | Discover `lsblk` and `findmnt` fields independently. Record unsupported fields and failed queries, even where partial rows parse. |
| T11 | 107, 140–143, 170 | Bound traversal depth, duration and output. Do not follow directory links recursively. Exclude FIFOs and unexpected file types before reading. Record failed walks. |
| T12 | 19, 110–112, 160–161 | Bind CPU policies, disks, graphics nodes, interfaces and accelerator paths to stable identities. Repeat after device renumbering. |
| T13 | 110–111, 144 | An empty enumeration can be valid or incomplete. Capture the producer’s status and expected device count. A diagnostic such as “No devices found” is not a path. |
| T14 | 95, 110–112, 132 | Compare a module dry run with loaded modules, PCI driver binding and the device node. Never change binding to prove it. |
| T15 | 86–87, 106–109, 142–144 | Resolve conflicts in boot-token order and inspect both sides of `--`. Check the applicable runtime value independently. |
| T16 | 116, 138 | Use an authorized, bounded probe to a selected destination. A filtered ICMP reply cannot establish a host outage. A fallback HTTPS response cannot certify the intended service. |
| T17 | 116, 138 | NetworkManager connectivity tests are disabled in this profile. Confirm link, route and application response independently of the connectivity label. |
| T18 | 116, 144 | Check resolver settings at each responsible component. Host settings alone cannot establish router validation or upstream encryption. |
| T19 | 106–107, 175–178 | Document Secure Boot and TPM requirements, the active trust chain and recovery access. A single firmware flag proves only that setting. |
| T20 | 114, 122, 153, 162 | Keep the selected boot, device, unit, timestamp, recurrence, recovery and omitted ranges with each incident. Confirm attribution anew. |
| T21 | 115, 160 | Compare compatible readings on one physical controller. Lifetime counters have no inherent event date. A reboot may leave power-cycle counts unchanged. |
| T22 | 52–58, 78–81, 112–114 | Use repeatable scenes, matched limits, frame times and uncertainty. A frequency or utilization sample is insufficient to quantify a gain. |
| T23 | 30, 93, 107, 157 | Match the boot and device. Decode the actual checker status bitmask, then read the service result separately. |
| T24 | 114, 158 | Decode taint against the running kernel and retain the raw value. A bit can persist after module removal. Historical `clearcpuid` examples do not define this profile. |
| T25 | 120–122, 139, 145–146 | Store stdout, stderr and status separately. The silent verifier and analyzer check modes have different contracts. Capture help to a private regular file. |
| T26 | 117–118, 139, 143–145 | Tie a mode or ACL exception to the installed build, exact path, field and applicable policy. A second discrepancy needs its own explanation. |
| T27 | 21–22, 143–146 | List checks lost to missing optional tools. Apply required dependencies and exits for the selected mode. A skipped probe supplies no evidence of drift. |

</details>

## Verification record

**Book 7.313.0+rev.25 · Cover 16 · 1 January 2027**

The 2 January recheck covers the corrected interior and the original Cover 16. Use the [PDF checksums](#verify-the-pdfs) to identify the pair.

A pass means the observation matched the stated prediction. Some successful tests reproduce missed faults. A parser can handle its test set and still miss a failure on an unfamiliar host.

| Check | Result | Evidence and limit |
| --- | --- | --- |
| Source identity | PASS | Revision 25 began with the five verified Revision 24 files. The correction began with all five verified Revision 25 files. In a separate comparison, the five Revision 21 files and all 16 companion files matched their public Git objects. The 15 rows in Table 03 cover the BIOS guide README and 14 companion files. |
| Default profile | PASS | The pair agreed on 42 shared settings and all 18 files. Each Fish version checked 432 file comparisons in 24 trials. The default split is 15 system files (5,103 B) and three user files (1,223 B). |
| Printed programs | PASS | Four readers recovered 46 Fish listings totaling 714 lines each. MuPDF and Poppler agreed on the code, including indentation, and passed 368 syntax checks across four shells. PDF.js and PDFium agreed on the normalized [listing checksums](#check-a-copied-listing). |
| Generated bytes | PASS | Two comments in file 17 explain the entire 12-byte change. The 21 active MangoHud directives and 17 other files were unchanged. The 7.312.0 and 30 December 7.313.0 fixtures total 6,314 B. The 31 December pair gives 6,326 B. |
| Package verification | LIMITED | All 76 distinct package archives examined had valid signatures under the selected keyrings. Of the 45 dated digests on pages 13–16 and 64–65, 40 matched and five older archives could not be retrieved. |
| Recorded workstation | LIMITED | Analyzer 7.43.0 reproduced 14 of 14 checks from the available 23 December verifier log and bug report. See [what this establishes](#limits-of-the-evidence). |
| Navigation | PASS | 208 pages, 102 contents entries, 287 bookmarks, 219 index rows with 901 page references, 14 worked cases, 35 numbered figures, 22 engineering details and 34 numbered tables. All 14 cases have subject index entries. Each field test has a bookmark. |
| Local prepress | PASS | Two PDF/X-4 profiles, a third structural checker, independent rendering and measurements against the [Mixam template](#template-measurements). |
| Deployment and manufacture | OPEN | Live host measurements, a new installation, Mixam’s processed proof and a bound sample require separate checks. |

**Page area.** Across 208 trimmed pages, type occupies **21.1566%** and visual content **18.2766%**. Tables account for 10.4341% and other visuals for 7.8425% of trim. The remaining 60.5668% includes open paper (an estimated 49.0199%) and layout marks (11.5469%). The two estimates round independently. Within the narrower safe margins the figures for type and visuals are 24.3089% and 20.9998%. Both measures stay within the 79% and 21% ceilings.

<details>
<summary>How the page areas were measured</summary>

The calculation excludes the case and bleed. It counts all 109 table panels, including the data cells, as visuals along with figures, diagrams, pictures, charts and icons. Each panel includes its labels and padding. Outside those panels the calculation counts the area of text spans, including headings, code, captions and running text. Two independent calculations checked overlaps on every page. A 144 dpi rendering estimates how much of the remaining area is blank.

A separate reading-layout comparison counts table entries, notes, exterior captions and code as type. It includes labels inside the illustrations and leaves out page furniture, table fills, rules and open space. Of the area occupied by these two categories, 79.00% is type and 21.00% is illustration, rounded to two decimals. The full-page figures above use whole tables and establish the limits.

</details>

### Findings that change a decision

- **Recovery, pages 36, 136–140 and 208.** Verify the intended boot chain before acting on a summary. A rollback copy under `/run/ry-install` can disappear at shutdown. Confirm the path and preserve any usable copy off the affected device. A single-file failure can prompt a bare installer command. Do not execute it as a retry.
- **Missing settings, pp. 146–147.** If a known-good config looks empty, [check the awk implementation](#when-a-correct-boot-file-looks-empty) before editing any boot files. A silent pass can miss this problem.
- **Conflicting status, pages 149–152.** In a synthetic log with a PASS matrix, exit 4 and no explicit error banner, analyzer 7.43.0 omitted the boot-critical HIGH finding. If the installer exits with status 4, do not reboot. The analyzer’s `--check` mode can exit 0 with unresolved checks.
- **Storage, page 160.** The analyzer could count duplicate health fields from one drive while a second drive lacked data. A previous failure could appear resolved. Match the drive, scope and sample time independently. A controller replacement begins a new baseline.
- **Graphs and traces, pages 52, 56–58 and 77–81.** The six published game comparisons are distinct from the synthetic frame examples. Run 1A has 3,547 intervals. Eight exceed 25 ms and two equal 25 ms. The 12 runs in the paired example account for 42,651 intervals. Compare shares when counts differ.
- **Permission and privacy, pages 117, 152 and 185.** Verify port ownership on the loopback proxy. Inspect both route listings even after a successful guest probe. Use an empty private report directory. Reusing an output name can leave a new PDF beside an older JSON file after a late failure. Use fresh names as on page 188. Verify both files and their timestamps.
- **Boot order, pages 22, 30 and 108–109.** A matching UUID in one argument cannot establish the last root in the selected Linux entry. Inspect repeated keys, any later `ro`, the `--` boundary, all initrds and the loaded command line. A matching prefix can conceal trailing bytes. Check the entire installed image.
- **Measures of success, pages 139–146 and 187–188.** An extra mount failure can repeat an existing message. A failed unit query can still produce rows. Confirm producer status, error count and mount identity. Read raw CPU policies, swap and disk results. Preserve empty observations and check both ends of a telemetry interval.

<details>
<summary>Repeatable tests and their limits</summary>

Fish 3.6.0 and 4.0.2 ran locally. Fish 4.9.3 and 4.10.0 ran in an unprivileged, read-only [CachyOS userspace](https://github.com/CachyOS/docker) with no network access, no Linux capabilities, read-only inputs and temporary working storage. The image was `cachyos/distrobox@sha256:b4dd8ce8bfa8f6f2b0ce8b4ae5246e2d26f8d43e942e91181e533bb2cffb7d7e`. The container shares its host kernel. No full unattended installation, host remount, firmware change or guest deployment ran.

| Test | What was exercised |
| --- | --- |
| Page 167 validators | 102 controls per shell. Eight stock, 64 deliberate rejections, four permitted variants, four UUID checks, ten hook-order checks and 12 additional controls. Every hook call exited 0, including six that reported ordering errors. |
| Page 57 calculator | 869 traces per combination. Two readers × four Fish versions × two awk engines gave 16 runs. Each accepted 395 inputs and rejected 474. The 82,160 reported numbers matched independent calculations at the printed precision. |
| Cache and pressure | Each of the 16 combinations also covered 191 extended cache cases and 132 pressure cases. The short cache probe on page 47 had its own 681-case matrix per reader and shell. |
| Recovery and output | The full profile recipe stopped on all nine generator faults per combination. The page 164 check rejected all 122 output faults per reader and shell. A second set of 11 included three repeated scenarios, four symbolic links, three matching additions and a simulated `find` failure after a complete inventory. That gives 130 distinct fault scenarios. Boot and rescue steps used isolated fixtures and mocked operations. |
| Recovery and capture | Mocked recovery and P9 prompts rejected redirected input across four Fish versions. Cloned disks with the same UUIDs yielded successful path lookups. A second mount over the target root escaped the ESP-only check. The full-tree check exposed it. No live disk repair or network test ran. |
| Audio and telemetry | 105 simulated Middleton probes per shell. In two 65-second terminal tests with simulated sensors, Fish 3.6.0 and 4.0.2 each recorded 58 rows over 64 seconds. Each log had seven two-second gaps. Page 11 uses a separate run. A path or mode change can interrupt writes even on exit 0. |
| README exercises | The C07 exercise matched all four expected results on each of eight Fish and awk combinations. A missing calculator stopped the block before the first pipeline. The edited calculator check passed 304 trials covering equivalent copies, invalid inputs and pipeline errors. Across four shells the dashboard reader accepted 20 valid examples and stopped on 532 deliberately incompatible files, streams or paths. |

The test sets overlap. A count of observed outcomes includes repeated inputs and deliberately rejected examples. Independent frame checks used Rust 1.101.0, integer time values and plot coordinates. The two local Fish builds used mawk 1.3.4 and GNU Awk 5.2.1. The container used mawk 1.3.4 and GNU Awk 5.4.2. The new parser test used Debian BusyBox 1.37.0. Older results are dated separately.

**Why the timing examples cannot recover the original recording.** The source CSVs were unavailable. For each of the 12 runs, two different synthetic sequences in integer nanoseconds reproduced the printed summaries and event times. The pairwise changes, 240 quarter-second maxima for run 1A and all 22 published game rates were checked independently. There are 51 late frames in A and 56 in B. Another 24 equal the 25 ms boundary and do not count as late. The median *paired* late-share change is +0.027 percentage points. The published hardware benchmark, the teaching model and a measured result on a reader’s PC have different uses.

</details>

### When a correct boot file looks empty

Check the program that reads it **before changing the file or reinstalling**. In a standard CachyOS session check `/usr/bin/awk --version`, `readlink -f /usr/bin/awk` and `pacman -Qo /usr/bin/awk`. Confirm GNU Awk and the owning package. Check for another `awk` earlier in [the verifier’s search order](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L127-L133). The script prepends system directories. A shell alias cannot select an interpreter for it.

**Page 146, D19.** A new test used the same distribution of 78 checks as the diagram. The rows below give results per Fish version, with systemd and file contents supplied by the test. This is a separate reconstruction of the cases described on pages 146–147. It cannot identify what the bootloader loaded.

| Interpreter | 7.312.0 | 7.313.0 |
| --- | --- | --- |
| GNU Awk 5.2.1 locally or 5.4.2 in CachyOS | 78/78 | 78/78 |
| mawk 1.3.4 | 78/78 | 78/78 |
| Debian BusyBox awk 1.37.0 | 78/78 | 70/78 |

On this BusyBox build, a literal opening brace in the verifier’s [assignment reader](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L1146-L1173) caused an awk syntax error. The function suppresses stderr from awk and returns the status of the first pipeline command. All eight populated assignment tests lost their values. Even exit 0 can accompany an empty result.

With unmodified files 03 and 04, the full checks could report missing settings or skip a hook check. The silent dispatcher bypasses this parser. On a rescue image, confirm the interpreter inside the target environment. Repeat full verification with GNU Awk and compare the actual bytes, settings and boot entry before deciding whether to repair anything. This finding concerns the verifier. The installer uses a different path.

**Page 147, Table 32.** A second exercise grouped the 36 cases as printed. It ran the pinned verifier functions for both releases under all four Fish versions, with mawk locally and GNU Awk in CachyOS. The expected outcomes agreed in all eight combinations, including the extra byte on page 171. The exercise used controlled service, privilege, device and log responses. Three further inputs distinguished the versions.

| Test input | 7.312.0 | 7.313.0 |
| --- | --- | --- |
| A boot entry with both `linux` and `efi-next-boot` under a simulated systemd 263 | The reader classifies it as Linux. | It reports a mixed entry. Review before booting. |
| A synthetic kernel notice lists `iommu=off` as unknown while the profile requests `iommu=pt`. | The rejection check reports FAIL for this key. | The value differs. The reader issues a WARN for inspection. |
| A second `usbcore.autosuspend=3` follows `usbcore.autosuspend=-1` in the test array. | The module helper selects the first value, `-1`. | It selects the last, `3`. Check the live value separately. |

The last input isolates the helper. Keep the shipped array intact. See the [entry reader](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L1511-L1521), [kernel log check](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L2374-L2429) and [module helper](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L2484-L2486).

### Limits of the evidence

**23 December 2026.** The 539-line verifier log and 1,969-line bug report produced a 13-page report. Six verifier checks, four cross-file checks and four bug-report checks matched. The 335 result rows contain 237 static passes, 90 runtime passes and eight informational rows. The kernel’s Transient Scheduler Attack warning remains material. Recheck `/sys/devices/system/cpu/vulnerabilities/tsa` on the current kernel. Record the board firmware and active microcode (p. 158). An analyzer action count of zero cannot clear this issue.

**Missing installer evidence.** The 7.42.0 three-input comparison on pages 153–162 remains a historical 15-page report with 21 checks. The original installer JSONL file was unavailable. Its seven checks are outside the 7.43.0 two-input total. Preserve the supplied files privately. A new three-input comparison needs a matching unedited installer log, including its header, events, counters and footer. Match it to the deployment, host, root, version and profile. Installation can precede a reboot. Check that it ended before verification. Pair the verifier log and bug report from the same boot.

**Hardware and history.** The original benchmark traces, a contemporaneous board settings export and five older kernel packages remain unavailable. Record the exact software hashes, selected image, boot ID and original capture times for each new comparison.

### Recommended follow-up

These are proposals for the companion projects. The book documents existing behavior. None of these suggestions changes an installed program.

| Action | Priority and pages | Reason and acceptance check |
| --- | --- | --- |
| Add | High · 30, 38, 108–109, 208 | Keep the boot ID, selected entry, root device, loaded kernel and script hashes in a private record for each run. Compare after a planned reboot to catch a stale entry. Use neutral labels in shared copies. |
| Add | High · 151–152, 188 | Give each analyzer output pair a shared run identifier. Simulate failure of the second write and verify that a stale summary cannot be mistaken for the current report. |
| Modify | High · 139–145 | Compare mount findings by target and count. Report the effective package database, distinguish journaled and unjournaled ext4 mounts, and flag missing ownership data. Repeat the same-message and unavailable-probe cases. |
| Modify | Medium · 186–187 | Report capture duration, missing readings and the longest gap. Verify the first and last timestamps against the requested interval. |
| Remove | Medium · 63–64, 151–154 | Retire fixed comparison totals and old driver requirements as acceptance criteria. Keep the dated examples. Verify the actual input set and the libraries loaded by the game. |
| Add | High · 151, 160, 174 | Give an installer exit of 4 precedence over the PASS matrix. Require a matching health record for every expected drive. Retest the conflicting summary and duplicate-drive fixtures. |
| Modify | High · 36, 104, 136 | Hold dependent actions when the recovery copy or management route cannot be confirmed. Simulate a failed lookup and require a safe stop with the original session intact. |
| Remove | High · 136, 208 | Suppress unscoped installer retry suggestions. Model a single-file failure and require a non-executable warning until the operator verifies the target and recovery path. |

### Source checks for this edition

- **Packages, pages 13–17 and 64–65.** The 31 December record reported 45 matching digests. On 1 January, 28 of the first 33 and all 12 graphics archives matched again. The five missing znver4 archives are the standard kernel and headers for 7.4.0-4 and 7.4.0-5, plus EAC 7.4.0-3. Their printed identities remain historical. No retrieved package had a conflicting digest. GnuPG and Sequoia (`sqv`) verified all 78 package and signature pairs. Two EAC archives repeat across v3 and v4. That leaves 76 distinct payloads in D02, 46 from CachyOS and 30 from Arch. The 1 January indexes still listed 53 of those payloads with the same signatures in the same repositories. The other 23 are earlier builds. Public keys came from distribution keyrings whose authenticity is assumed.
- **Kernel configurations, page 95.** [Eight distinct image and header pairs](#signed-kernel-packages--page-95) agreed on all 78,803 configuration assignments. The extra v3 standard 7.4.0-5 pair added 9,969, bringing the total to 88,772 across nine distinct pairs. The 10,814 option names on page 16 include disabled options. A name in a comment is outside the assignment count.
- **Repository order, pages 64 and 106.** For a package available from several configured repositories, the [first matching repository](https://pacman.archlinux.page/pacman.conf.5.html) normally takes priority. Version ordering is a separate question. On 1 January, CachyOS `linux-firmware-amdgpu` and `amd-ucode` at `1:20261224-3` ranked above Arch `20261224-3` because of the epoch. The [optimized repositories](https://wiki.cachyos.org/features/optimized_repos/) for v3, v4 and znver4 listed BlueZ `5.88-1.1`. Arch extra listed `5.88-1`. Record installed versions and the order from `pacman-conf --repo-list` before a comparison. Keep the dated tables tied to their capture dates.
- **Graphics pipes, pp. 17 and 49.** The standard kernel [recipe on 25 December](https://github.com/CachyOS/linux-cachyos/blob/c023f701fc068f20cefc6999a256844134ba8639/linux-cachyos/PKGBUILD#L187-L189) used source revision 4 for package release 5. The [26 December recipe](https://github.com/CachyOS/linux-cachyos/blob/b98f8d1bdaaa2bcac228b7693ae7a4b985dfb709/linux-cachyos/PKGBUILD#L187-L189) used source revision 5 for release 6. All five CachyOS 7.4.0 source tags from [1](https://github.com/CachyOS/linux/blob/cachyos-7.4.0-1/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1681-L1694) through [5](https://github.com/CachyOS/linux/blob/cachyos-7.4.0-5/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c#L1681-L1694) have the same driver file. For GC 11.5.1 it specifies one graphics pipe. Confirm the active kernel and rings on the host.
- **Display driver dependencies, pages 63–65.** The dated generic 32-bit `3:26.3.1-1` RADV archive was recovered and verified. It requires `libdisplay-info.so.3`. In the later ten-package sample, all required `.so.4`, including generic 32-bit `3:26.3.3-1`. Confirm both user-space architectures and the libraries loaded by the game. Never symlink one ABI to the other.
- **Proton builds, pp. 18 and 54.** On 1 January, the generic repository listed `proton-cachyos-slr` at `1:11.0.20261204-1`. The separate `cachyos-11.0-20261221-nightly` tag moved from the [31 December build](https://github.com/CachyOS/proton-cachyos/commit/c080ae57b1b196a8be46510843b4e7dd9019e434) to the [1 January build](https://github.com/CachyOS/proton-cachyos/commit/58afd9770178a57107a5bd3e53df7eb97172286b) without a change of name. Record the full commit and archive digest for each test. Keep the game, prefix, driver and launch options fixed.
- **System settings, pages 44, 89–95 and 125–127.** The signed `1:1.5.0-1` settings package changes the vendor SysRq value from 1 to 176 and the transparent huge page defrag setting from `defer+madvise` to `madvise`. Compare the package, local overrides and live settings separately. Do not reapply a vendor setting over a managed file. The user-slice monitoring defaults on page 44 match in `1:1.4.9-1` and `1:1.5.0-1`. Check the effective drop-ins and the live service before attributing an exit to memory pressure.
- **Microcode during recovery, pages 28, 129 and 166.** With [autodetect before microcode](https://wiki.archlinux.org/title/Microcode#mkinitcpio), the hook in `mkinitcpio 42.2-1` looks for the build CPU’s patch file. If it cannot find that file, the hook returns before the fallback that extracts a prebuilt image. This matters when building for another machine. Check the exact boot entry and use `lsinitcpio --early` with the selected initramfs path to inspect its early archive. For a separate microcode image, verify that the loader reads it before the main initramfs. Confirm the running revision and the kernel’s reported mitigations after boot (p. 158).
- **Firmware and advisories, pages 44, 96–99 and 175–178.** All 54 extracted-file comparisons across 24 signed firmware packages matched the selected upstream files. Check the version a machine loaded separately. Review the Ryzen AI Max 300 entries in [AMD-SB-7073](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7073.html) and [AMD-SB-7072](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7072.html). AMD-SB-7073 lists StrixHalo `PI-FP11_1.0.0.2d` and also requires an operating system update. AMD-SB-7072 lists `PI-FP11_1.0.0.2e` or the EDK II patch. Ask Beelink which fixes the exact board build includes.
- **Board branch, page 175.** For the Zen 5 RDSEED erratum, [AMD-SB-7055](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7055.html) lists `StrixHaloPI-FP11_1.0.0.2a` for the Ryzen AI Max 300 series. GTRP112 belongs to the Intel E610 version 1 branch. Never install that image on a Realtek v2.2 board. Ask Beelink to confirm the fix for the exact board and ROM. Check the kernel’s TSA report separately (p. 158). A firmware label alone cannot establish the active mitigation.
- **Integrated graphics, pp. 63–65.** For Ryzen AI Max 300, [AMD-SB-4028](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-4028.html) lists Radeon Software for Linux 26.12, 26.13 or 26.14 depending on the issue. These are AMD release numbers. Check the affected component and the fix in the distribution build before deciding whether a kernel or Mesa update addresses a specific advisory.
- **CPU and network load, pp. 115 and 125.** The recorded boot showed one NUMA node despite two L3 groups (BR 503, 543–550 and 681). ACPI interrupt routing and AMD-Vi remapping (BR 946 and 1127) cannot establish per-CPU load. Compare changes in [interrupt counters](https://docs.kernel.org/filesystems/proc.html) and `/proc/net/softnet_stat` over the same interval with the route and CPU set fixed. Leave affinity unchanged for that test.
- **Queue policy, pp. 61 and 93.** The nine kernel builds default to `fq_codel` and `cubic`. The profile sets `fq` and `bbr`. The two sysctls matched at capture (VJ 502–503). Check the active interface queues and a new TCP connection separately. BBR and BBRv3 have separate modules in these builds.
- **Trackers, page 18.** The six GitHub records and 17 Freedesktop records retained their reported states. The [older ROCm issue](https://github.com/ROCm/legacy-rocm-build/issues/6165) is now under the legacy build project. A forum observation can identify a test worth repeating. Use the build, fixes and symptoms on the actual device to decide whether it applies.
- **Frame estimates, pages 52 and 85.** Verify the six published 85 W to 120 W ratios against the earlier hardware test. The 3440 × 1440 native surface contains 4,953,600 pixels. Input at 75% on each axis contains 2,786,400. With a 1.5× upscale the rounded 2293 × 960 input contains 2,201,280. Pixel area alone cannot predict the change in frame rate.
- **GPU budget, p. 85.** C09 uses a model. Add 8 ms of fixed work to 12 ms multiplied by the fraction of native pixels. Add 2.50 ms for reconstruction only at reduced sizes. Of 20.00, 17.25 and 15.83 ms, only the last falls below 1,000/60 ms. Use actual frame times for a decision. Measure CPU and GPU limits separately.
- **Upscaling, pp. 53–54.** [AMD’s full INT8 example](https://gpuopen.com/amd-fsr-upscaling/) uses an 8060S with LPDDR5X-8000. Its approximately 3.0 ms figure at 2560 × 1440 covers upscaling alone. AMD lists Windows 10 and 11 for this SDK. Verify the model and measure the actual Linux and Proton path.
- **Presentation, pp. 49, 53 and 159.** Gamescope 3.17.4 can [request real-time priority](https://github.com/ValveSoftware/gamescope/blob/3.17.4/src/rendervulkan.cpp#L545-L565) and [retry after a denial](https://github.com/ValveSoftware/gamescope/blob/3.17.4/src/rendervulkan.cpp#L688-L701). Separately, KWin 6.8.4 distinguishes [using overlay planes](https://github.com/KDE/kwin/blob/v6.8.4/src/compositor.cpp#L930-L934) from [checking direct scanout](https://github.com/KDE/kwin/blob/v6.8.4/src/backends/drm/drm_egl_layer.cpp#L87-L103). Confirm both in the session that ran the game.
- **Temperature, pp. 44 and 165.** [MangoHud 0.8.4](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/cpu.cpp#L295-L307) can take an APU temperature of zero. The [0.8.5-rc2 preview](https://github.com/flightlessmango/MangoHud/blob/v0.8.5-rc2/src/cpu.cpp#L330-L342) tries the CPU sensor file if the APU reading is nonpositive. Check the installed build and compare the actual sensor (p. 113).
- **Type and navigation, page 206.** The printed metrics retain the dated comparison of six manuals. The design review also consulted [Chapter 1](https://lwn.net/images/pdf/LDD3/ch01.pdf) and [Chapter 5](https://lwn.net/images/pdf/LDD3/ch05.pdf) of O’Reilly’s *Linux Device Drivers*, third edition, for the separation of explanations, listings and figures. Use current kernel documentation for behavior. The artwork and examples in this book were developed separately.

[RHEL 9.0](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/pdf/monitoring_and_managing_system_status_and_performance/red_hat_enterprise_linux-9-monitoring_and_managing_system_status_and_performance-en-us.pdf) · [SLES 15 SP7](https://documentation.suse.com/sles/15-SP7/pdf/book-tuning_en.pdf) · [Lenovo Press LP2210](https://lenovopress.lenovo.com/lp2210.pdf) · [CUDA 13.5](https://docs.nvidia.com/cuda/pdf/CUDA_C_Best_Practices_Guide.pdf) · [FreeBSD Handbook](https://download.freebsd.org/doc/en/books/handbook/handbook_en.pdf) · [PostgreSQL 18.7](https://www.postgresql.org/files/documentation/pdf/18/postgresql-18-US.pdf)

### Signed kernel packages · page 95

The 1 January check repeated the comparison of 30–31 December. Nine repository entries represented eight distinct pairs because both EAC packages and their headers were identical across v3 and v4. Of the eight, five matched 18 settings. The three LTS variants lacked `CONFIG_SCHED_CACHE`. The separate, earlier v3 build at the bottom of this table brings the total to nine distinct pairs. Its 300,371-byte embedded configuration was identical to that of v3 7.4.0-6. Their signed packages differ. The original nine images at the top of page 95 are a different selection.

Each download matched the repository SHA-256. The current check used sqv to verify the nine distinct kernel package signatures against key `882DCFE48E2051D48E2562ABF3B607488DB35A47` from the [CachyOS keyring](https://cdn77.cachyos.org/repo/x86_64/cachyos/cachyos-keyring-20240331-1-any.pkg.tar.zst). The comparison used the distribution keyring in the isolated CachyOS image and assumes its authenticity. The links identify the packages tested and can expire as the repository rolls forward. The configuration digest covers the decompressed configuration embedded in the packaged kernel.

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
| v3 standard, archived (p. 16) | 7.4.0-5 | 300,371 | `506c7a79f4d4932e` | 18/18 |

<details>
<summary>Full SHA-256 values for the nine packages and their embedded configurations</summary>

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

**v3 standard · 7.4.0-5 · earlier build in Table 07**

- Package `b11dbf6205a25e2d111b1b9d6db37b0a7ab0bf77e2bfe65e06c310d5e7440523`
- Headers `d564c528168c4b23385faf26d488c78f945f4b80f7c73b7b9b8fc59a83d4abce`
- Configuration `506c7a79f4d4932e7c403f983ea9fb6114cd9953be8f94e653634596ee3ae7ae`

Keyring package SHA-256 `a0df7a06ddd0f315b46ca9353886f786922083d0a4a4502e440473005a20d6a4`

</details>

To identify the running kernel, use `uname -r` and compare its release with the intended boot entry. A packaged setting alone cannot show which image booted or which modules loaded.

### Historical comparisons

The book revision and the software version can change independently. Revision 25 builds on Revision 24, both for 7.313.0. Use the [PDF checksums](#verify-the-pdfs) to identify this pair. The last [public Revision 21](https://github.com/ryanmusante/cachyos-tuning-audit/tree/d9f7c8fa3789eb5a0f5928688f974a5bdb6c7953) was the third upload with that label. The first two used the 30 December scripts and BIOS guide 1.13.0. The third used the 31 December scripts and guide 1.14.6.

**Choose the right comparison.** For current script line numbers, use the [pinned software commits](#pinned-sources). Keep the 7.312.0 scripts with the rescue ISO and original P5 guest. Compare the generated files individually. A 12-byte change to two comments in the default MangoHud file accounts for the difference between the 7.312.0 and 7.313.0 totals. A change to another file needs an explanation.

The dated tests in the [changelog](./CHANGELOG.md) describe the software and evidence available at the time. Compare results only when the inputs and test conditions match.

<details>
<summary>Earlier software comparisons</summary>

The earlier software review traced the installer back to [3.5.0](https://github.com/ryanmusante/ry-install/commit/03e46cccbe00f5098edf610633fa5a82dbfa3d22). Its changelog mentions 3.0.0. The installer produced 17 files at [7.70.0](https://github.com/ryanmusante/ry-install/commit/44dbdc2ae0b9aef163ccfb5bf47b7b6a39f11e56) and 18 again by 7.73.0. The tools split in [7.177.0](https://github.com/ryanmusante/ry-install/commit/32530928c61cae0dd0b1c6440b07f5690d663450) before [ry-verify moved to a separate repository](https://github.com/ryanmusante/ry-verify/commit/90caa587a3b7d4a40b820d6fbfb97d46450bf3b8) at 7.190.0. A [source comparison](https://github.com/ryanmusante/ry-install/compare/bbaa218710ee20e1a04471ebc7dbc691d0a5c4b6...5c14c52da61f9c9e08b3d6ea0bfaaea322b5cf91) dates the blacklist header change on page 29 to 7.251.0.

The earlier review recorded 74 script snapshots at 72 commits under 58 version labels. Its default and missing-UUID trials gave 444 observations across three Fish versions. Between 7.219.0 and 7.302.0, 17 files totaling 5,599 B became 18 totaling 6,229 B. Twelve files stayed identical, five changed and one was added. The reported patch reversals, earlier proofs and capture replays remain historical results.

**Reproducing Table 34 (pp. 163–166).** The 2 January check regenerated the default files in isolation. The 7.219.0 samples also reproduced the earlier 17-file total. For all four releases on page 164, both printed digests and the byte counts matched. The extra 7.311.0 run tests the comparison on page 166.

| Historical sample | ry-install | ry-verify | Bytes | Change from the row above |
| --- | --- | --- | ---: | --- |
| 7.302.0 | [`0f7218ab21`](https://github.com/ryanmusante/ry-install/commit/0f7218ab2189949f54ff254bf3e6399e49fdf086) | [`ef17ed7091`](https://github.com/ryanmusante/ry-verify/commit/ef17ed7091ba57e3bbf43dca729912cd35d06be9) | 6,229 | Starting point for Table 34 |
| 7.310.0 | [`2256d22958`](https://github.com/ryanmusante/ry-install/commit/2256d2295892c5ae8ea0cb03c17a36ceceb96ee8) | [`57c9841102`](https://github.com/ryanmusante/ry-verify/commit/57c98411021caf0a59b699b1b350b20488fec06e) | 6,258 | Files 11 and 14 |
| 7.311.0 | [`484f3d1645`](https://github.com/ryanmusante/ry-install/commit/484f3d16459c77a0d9546f2469a4f93037932c33) | [`373f440c1b`](https://github.com/ryanmusante/ry-verify/commit/373f440c1b13bb6f45f3b322ec27a4906115c5b5) | 6,314 | File 11 |

Both 7.312.0 profiles matched 7.311.0 byte for byte. Only file 17 changed in the 31 December 7.313.0 pair. All ten generators stopped with status 12 when the root UUID was omitted from the kernel command line test. These were isolated generator calls. Use the [current recipe](#reproduce-the-default-profiles) only with the pinned 7.313.0 files.

</details>

### Public project review

The [project index](https://ryanmusante.github.io/) dated 31 December lists 24 projects in six categories. The 2 January recheck also covered the profile, site source and upstream ISO fork. The 27 branch tips below account for 257 files, including 20 PDFs with 865 pages. File counts include images and supporting files checked against Git object IDs. Text extraction and technical review focused on the material relevant to this workstation. Each repository listed one branch. No public tags or GitHub releases were listed. The commit IDs identify the reviewed files. Use the running host to check what is installed.

**Updates since the project list.** The [dated index][site] still points to the earlier dashboard baseline, Middleton 2.3.0 and Crostini 9.0.1. The Crostini 9.0.3 update concerns ARM64 devices running ChromeOS. The [unreleased dashboard changes][dashchanges] keep the displayed version at 1.9.0 while aligning the default checks with 7.313.0. Its Bash file now has 2,251 lines and 89,936 bytes. Match its SHA-256 to page 186. [Middleton 2.4.0][middleton] adds separate diagnostics for Classic and LE pairing. Its Fish script has 792 lines and 34,549 bytes. The live ISO and KVM baselines remain 7.312.0.

| File at the reviewed commit | SHA-256 |
| --- | --- |
| `ry-dashboard.bash` | `a6b6c16e530188690f4aab885405ec546374e7c1d3420a9e40b78c36e6f14beb` |
| `reconnect-middleton-ii.fish` | `cd371b28ff1225054d8a12ef7a6fb192dac77f6db8dea91c408f6de4ef640e27` |

Both scripts were stored without execute permission. Verify each file in a trusted working directory. The example on page 187 starts Bash 5 or later explicitly. The speaker examples start Fish. Neither script needs its execute bit changed.

### Five field tests

| Test | What to observe | What to preserve |
| --- | --- | --- |
| **01 · Input, p. 63** | Compare [SDL controller filtering][joy] and [Keychron device access][key]. Confirm the game ID and keyboard prompts. For USB access see the check below. | The working Steam Input layout, user permissions and both SDL exception lists. |
| **02 · Saves, p. 65** | [Vox Populi][vox] depends on its game environment. [Zero Hour Reforged][zero] uses a native profile. Locate the active save directory before a test. | Close the game. Copy the working saves, record the launch environment and test a restore in a separate location. |
| **03 · Streaming, p. 69** | [Steam Link][stream] requests 2560 × 1440 at 60 fps in SDR with a 40 Mbit/s cap. Check the [host resolution setting](https://store.steampowered.com/news/app/593110/view/678517573151623452). Record the actual game size and frame times separately from the client’s decoded size and cadence. | Repeat one three-minute route twice. A 4K output signal by itself says nothing about stream resolution. |
| **04 · Roaming, p. 116** | In the [RT-BE92U study][wifi], a change of access point and a route change are distinct events. Correlate BSSID, local replies and the actual call or stream. | Keep the Ethernet control, link identity, loss and timestamps. A capture that ends during a gap gives only a lower bound. |
| **05 · Audio, p. 161** | Check the [Middleton transport][middleton] for the saved identity and bearer. A Classic-only pairing cannot pass an LE check. An idle transport can pass without sound. | Test in the [active desktop session](https://github.com/PipeWire/wireplumber/blob/0.5.21/docs/rst/daemon/configuration/bluetooth.rst#L22-L39). Save the output and profile. Play a quiet clip and verify the selected speaker. Keep the host’s managed roles unchanged. |

**Reading the dashboard, pp. 186–187.** Use Bash 5 or newer and a terminal of at least 60 × 20 cells with alternate-screen support. The page 187 example needs jq 1.7 or newer. A timeout status of 124 can leave a usable log without covering the intended interval. Use [the capture check](#check-a-dashboard-capture) before filtering or comparing timestamps.

On an ext4 root, check both the [stored options and the live mount][dashroot]. The dashboard treats `noload`, `norecovery` or a sysfs `journal_task` of `<none>` as evidence that journaling is inactive. Those flags alone do not identify the on-disk feature set. Confirm with a successful superblock query. It expects `noatime,lazytime`. Without one of those signs it also checks for `commit=10`, even when the journal state is unknown. A partial or failed scan leaves the answer open. Check the [temperature fallback][dashcpu] before attributing a zero to the hardware.

**Which GPU supplied the sample?** With several AMD cards, [discovery][dashgpu] prefers `1002:1586`. If that ID cannot be read and no other match is found, the dashboard can select the lowest-numbered AMD card it recognizes. The 15 log fields omit the PCI address. In a simulated three-card test, the selected reading went from 81 W to 98 W and back to 81 W when the ID disappeared and returned. The log passed the format checks. Match the PCI address, sensor and power label (pp. 113, 186–187). If the source changes or becomes uncertain, discard the comparison and start a new capture.

Use a fresh, private log. A command-line logging setup failure exits 1. Later recording can stop with a normal program exit. Inspect the footer notice, stderr and the entire capture. [The logger][dashlog] checks the start and end of an existing file before appending. Check the names and types of **all 15 fields** in every row, plus null counts, expected cadence, time order, gaps and alignment with the workload. The query on page 187 summarizes four sensor fields and checks the structure. It cannot establish the device identity or detect every malformed row. A color threshold is a display rule. Confirm the 85 W policy independently.

**Restoring a campaign.** Without a modpack, use [MODS and NEXT](https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/README.md#L41-L45) to open a Vox Populi save on the matching series. The [Zero Hour guide][zero] uses v6.0.1. Upstream published [v6.1.1](https://github.com/olcayseygan/CnCGeneralsZH-Reforged/releases/tag/v6.1.1) on 1 January. Since [v6.1.0](https://github.com/olcayseygan/CnCGeneralsZH-Reforged/releases/tag/v6.1.0), the game can warn of missing mods or a different load order. Record the game build, mods, order and profile path with the backup. Keep the known working copy untouched during a test.

**Keychron access.** Run `--verify` as the person using the keyboard, with the USB cable connected. It checks access to the matched device nodes. A Bluetooth-only session can return 5. If access fails, confirm the active local session and use `getfacl` on the named node before reinstalling. The [diagnostic hint](https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/keychron-udev.fish#L675-L684) can say an access control list is missing even when it exists. GNU `stat -c %A` omits the trailing `+` that this hint expects.

**What the power number means.** The [power reader](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L909-L916) tries `power1_average` before `power1_input`. These are the average and instantaneous [SoC readings](https://docs.kernel.org/gpu/amdgpu/thermal.html). On this APU both include the CPU. Do not add RAPL power. The code divides the nonnegative reading in microwatts by 1,000,000 with integer arithmetic. For example, 85.9 W appears as 85 W. The logger polls sensors in sequence and records wall time to the second. Mark the start and end of both captures separately (p. 82).

**Fan and cap fields.** The [Linux 7.4 driver](https://github.com/torvalds/linux/blob/87b69755cfd30f028f8f8822a7f1ea88036f7d88/drivers/gpu/drm/amd/pm/amdgpu_pm.c#L3788-L3845) normally hides `fan1_input` and `power1_cap` on this gfx1151 APU. An empty value is expected on that path. A missing sensor cannot diagnose a stopped fan. If a driver exposes the value, check the hardware monitor name and the measurement unit first. Compare both power files and the label with the snapshot on page 113.

**Read-only audio check.** As your login user, run `fish --no-config ./reconnect-middleton-ii.fish --list`. A renamed speaker may be missing. Compare `bluetoothctl devices Paired` and inspect each paired address with `bluetoothctl info ADDRESS`. A Classic audio connection needs the Audio Sink service. An LE pairing can expose controls alone. Check `wpctl status` for the output in the active session. The [ArchWiki guide](https://wiki.archlinux.org/title/Bluetooth_headset) explains the differences between playback profiles.

Use `fish --no-config ./reconnect-middleton-ii.fish --status` only with an address configured. The default mode is LE. A missing address can return 2. Selecting LE for a Classic-only bond can return 5. To inspect an existing Classic identity without changing saved settings, use `env RECONNECT_MIDDLETON_II_MODE=a2dp fish --no-config ./reconnect-middleton-ii.fish --status`. That override keeps the stored address. If Classic has a different paired address, supply `RECONNECT_MIDDLETON_II_MAC` in the same invocation.

A successful `--check` can report an idle transport. Confirm the intended speaker with quiet playback. See the [2.4.0 playback guide][speakerbook] before switching profiles. Stop before changing a pairing, restarting Bluetooth or altering the host policy.

<details>
<summary>Version differences and outside evidence</summary>

- The [controller guide](https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/README.md#L593-L602) cites an older pair. The same three IDs appear at [I667](https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/ry-install.fish#L667) and [V471](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L471). Compare the actual game environment before changing any override. The [keyboard rules](https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/README.md#L108-L130) govern access to different device nodes.
- The [streaming trial](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/README.md#L11-L21) requests 2560 × 1440 at 60 fps with a 40 Mbit/s cap. Verify the decoded stream. A TV mode or saved request cannot establish delivered frame rate. The [troubleshooting row](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/README.md#L79) includes TCP 27037. [Valve’s Remote Play list](https://help.steampowered.com/en/faqs/view/2EA8-4D75-DA21-31EB) specifies UDP 27031–27036 and TCP 27036. Inspect effective host and forwarding policy before any change.
- The [router report](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#L102) discusses waiting for 7.4 after a [multi-link Wi-Fi stall](https://discuss.cachyos.org/t/mt7925-wifi-7-mlo-breaks-connectivity-on-7-1-x-mt76-regression/31972). The [7.3.6 changelog](https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.6) already records backport `3eea7a990506` of [the MT7925 link-add fix](https://github.com/torvalds/linux/commit/dd3f17ef69ed6d0085cd94a15b9dec227b4ebfb1). Confirm the distribution build, firmware and affected path. A single patch cannot settle every disconnect.

</details>

<details>
<summary>All 27 public repositories at the reviewed commits</summary>

| Project | Commit | Files checked | Relevance |
| --- | --- | ---: | --- |
| [ry-install](https://github.com/ryanmusante/ry-install/tree/acadbc40ec3d939348342c45335f5e2348079c91) | `acadbc40` | 5 | Before reboot. Files, hooks and recovery on pages 123–140. |
| [ry-verify](https://github.com/ryanmusante/ry-verify/tree/b0182fec8079ea48c673cbf899b2df82d0ca8b38) | `b0182fec` | 5 | After reboot. Static and runtime evidence on pages 141–148. |
| [gtr9-postboot-log-analysis](https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc) | `4614cd0b` | 6 | Report selection, confidence, hidden attachments and exit handling on pages 149–162 and 188. |
| [gtr9-pro-bios-reference](https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/d642e574ad9566a2d6db4fa83c08df953d00d92c) | `d642e574` | 4 | Use the board branch and the 100-page guide on pages 175–178. |
| [cachyos-gtr9-iso](https://github.com/ryanmusante/cachyos-gtr9-iso/tree/eec5804cbc15d136fc105981e168574e12a04e92) | `eec5804c` | 8 | Recovery media. Keep the 7.312.0 pair for the payload on page 180. |
| [CachyOS-Live-ISO](https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df) | `8881bd4b` | 118 | Upstream ISO fork. Separate its base tree from the GTR9 payload. |
| [cachyos-kvm-configuration](https://github.com/ryanmusante/cachyos-kvm-configuration/tree/7ddbe8337e4c558c00c2282390a55ffe041d91a4) | `7ddbe833` | 5 | Guest restore. Check the offline pair before enabling a proxy on pages 183–185. |
| [ry-dashboard](https://github.com/ryanmusante/ry-dashboard/tree/c8fe69ede57f1917b5542f397663606e98398e0d) | `c8fe69ed` | 4 | Pages 186–187. Confirm the source hash, active device, logging status and timestamps. |
| [cachyos-tuning-audit](https://github.com/ryanmusante/cachyos-tuning-audit/tree/d9f7c8fa3789eb5a0f5928688f974a5bdb6c7953) | `d9f7c8fa` | 5 | Public Revision 21 comparison. Use the PDF checksums above for this new edition. |
| [ryanmusante](https://github.com/ryanmusante/ryanmusante/tree/225f23de8f4cce49f39270c370461591d0185e02) | `225f23de` | 3 | Profile and project navigation. Check current revisions at each destination. |
| [ryanmusante.github.io](https://github.com/ryanmusante/ryanmusante.github.io/tree/6f4e758691470c11f910915ae7d12305ff7930e7) | `6f4e7586` | 10 | Six-category project index. Compare the dashboard, speaker and Crostini entries with the commits in this table. |
| [joystick-ignore-check](https://github.com/ryanmusante/joystick-ignore-check/tree/513b781671f6a42b1b82a4edb9d0b75c14d43774) | `513b7816` | 5 | Pages 63 and 119. Compare the game ID and the effective SDL filters. |
| [keychron-udev](https://github.com/ryanmusante/keychron-udev/tree/914237086b28cd3379ac16b6f0fcfeec0bc304f9) | `91423708` | 4 | Separate USB and HID access rules from controller filtering. |
| [pc-to-tv-game-streaming-1440p](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/tree/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4) | `a6a96ef1` | 4 | Measure the delivered stream and the host separately on pages 69 and 104. |
| [rt-be92u-ssh-audit](https://github.com/ryanmusante/rt-be92u-ssh-audit/tree/ab20794662c1c7d3428ef79d959a4224afcaeb88) | `ab207946` | 4 | Router-side observations. Host services and firewall policy need separate checks. |
| [rt-be92u-wifi-expansion-report](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/tree/94e3bc50a7e3277210ec2558f855e7f279eb2f09) | `94e3bc50` | 4 | Page 116. Correlate the handoff with time, loss, interface and firmware. |
| [retroarch-appletv4k](https://github.com/ryanmusante/retroarch-appletv4k/tree/df0be8643c7271ca8b3837eb3b50da851c4fff60) | `df0be864` | 5 | Client setup and recovery. Keep client timing apart from Linux render times. |
| [retroarch-configs](https://github.com/ryanmusante/retroarch-configs/tree/da2c7f7f6a1d05c4d6b61d21c9770586457046ad) | `da2c7f7f` | 19 | Core profiles. Per-core overrides can differ from the global client settings. |
| [vox-populi-linux-guide](https://github.com/ryanmusante/vox-populi-linux-guide/tree/860dbb6c4640094beb96a0c09a3ad3802720590c) | `860dbb6c` | 4 | Page 65. Keep the mod set, compatibility environment and saves together. |
| [zero-hour-reforged-linux-guide](https://github.com/ryanmusante/zero-hour-reforged-linux-guide/tree/53afa5c4caeb7242db51e67f773543f0a70e6a1e) | `53afa5c4` | 5 | Page 65. Preserve the native profile and verify an independent restore. |
| [ry-crostini](https://github.com/ryanmusante/ry-crostini/tree/5f6c3e7121ccca55e1c747a25753f0c3c6444794) | `5f6c3e71` | 4 | 9.0.3 targets ARM64 Debian on ChromeOS (Crostini or a Baguette VM). Outside the GTR9 host profile. |
| [kenwood-ddx57-firmware-update-guide](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/tree/0cdff5efbb00c073e7749535b32f7df7b11e2c1e) | `0cdff5ef` | 4 | Vehicle receiver firmware. Its update procedure does not apply to this board. |
| [mechanical-keyboards-and-accessories](https://github.com/ryanmusante/mechanical-keyboards-and-accessories/tree/57f53738242d456a9b50aca621fbf7db4d071799) | `57f53738` | 4 | Accessory inventory. A product listing cannot establish the connected USB ID. |
| [pbtfans-blush-buying-guide](https://github.com/ryanmusante/pbtfans-blush-buying-guide/tree/0c01394882d274a4855b70fd2567f83b91b4b6af) | `0c013948` | 4 | Keycap selection. No input latency or device binding evidence. |
| [print-plan-and-collectors-guide](https://github.com/ryanmusante/print-plan-and-collectors-guide/tree/44745297dbb185f6bedc4222e86c47f544a0b2ec) | `44745297` | 4 | Proofing practice only. Use this book’s own hardcover template for dimensions. |
| [reading-collecting-horror-rome-comics](https://github.com/ryanmusante/reading-collecting-horror-rome-comics/tree/9f9fd1483b9815048b7a1e53af1f4234be6ae267) | `9f9fd148` | 4 | Collection guide. No platform or order settings transferred. |
| [reconnect-middleton-ii](https://github.com/ryanmusante/reconnect-middleton-ii/tree/5619ee8cade584ee407d713e962776e10beca345) | `5619ee8c` | 6 | Page 161. Verify the paired bearer and playback transport independently. |

</details>

## Print setup

**Digital preflight passed. Production approval remains open.** The seven-page Mixam template fixes the geometry of this 208-page US Letter hardcover. The working order uses **Professional Photo Quality Books** and **Adhesive Casebound** binding. The [US product table][quote] lists 20–700 pages for this paper and binding. The 80 lb Satin Text stock, matte lamination, unprinted white endpapers and absence of a jacket are order selections. The dimension sheet by itself cannot confirm them. Match the order-generated template to the measurements below before submitting either PDF. No artwork was uploaded.

| Setting | Template and supplied artwork |
| --- | --- |
| Book block | Left-bound US Letter, 8.5 × 11 in portrait. Print 208 pages in color on both sides of 104 leaves of 80 lb Satin Text. |
| [Interior][interior] | 16,428,398 bytes. Supply 208 single pages in reading order. Page 1 goes on the right, page 208 on the left. |
| Interior bleed | 0.125 in per side. The file is 8.75 × 11.25 in. The template displays 0.13 in after rounding. Its body pages measure 630 × 810 pt. |
| Interior clear space | The template asks for 0.50 in at the binding edge and 0.25 in elsewhere. At 144 dpi the rendered pages clear those edges by at least 60 pt (0.83 in) and 36 pt (0.50 in) respectively. |
| Case | Full-color printed case, matte lamination, unprinted stock white endpapers and no dust jacket. |
| [Hardcover][hardcover] | 2,691,833 bytes. One continuous spread, back on the left and front on the right. Use the outer spread on template page 6 to check alignment. |
| Spine and hinges | The span before wrapping is 8.50 + 0.20 + 0.62 + 0.20 + 8.50 = 18.02 in. Each 0.20 in hinge sits outside the 0.62 in spine. |
| Wrap and clear space | A 0.80 in wrap on all four outer edges brings the file to 19.62 × 12.60 in. Panel text clears the 0.60 in spine-side and 0.25 in outer quiet areas. |
| Type and images | Atkinson Hyperlegible Next main text at 10 pt, Atkinson Hyperlegible Mono for code and Source Serif 4 headings. The smallest interior labels are 7 pt. All six picture placements measure 300 ppi on both axes. |

### Template measurements

The [hardcover instructions][setup], [file setup](https://mixam.com/support/filesetup), [bleed guide](https://mixam.com/support/bleed) and [upload checklist][upload] were rechecked on 2 January 2027. At 100% scale, 72 pt equal one inch. The back panel sits on the left of the outside spread. Because each 8.70 in side already includes a hinge, the 0.20 in hinge is counted once on each side.

| Template pages | Required geometry | Measured in the supplied PDFs |
| --- | --- | --- |
| 1 and 2 · Front and back | Each panel 612 × 792 pt. Keep 43.2 pt clear from each spine edge, including the hinge, and 18 pt elsewhere. | PASS · Panel text is at least 133.1 pt from the spine on the front and 78.7 pt on the back. It clears the other edges by at least 62.6 pt. |
| 3 · Spine | 44.64 × 792 pt before wrap. Text runs top to bottom. | PASS · Left and right clearances of 13.053 and 13.136 pt. The smaller clearance remains 7.293 pt after 0.08 in lateral movement. |
| 4 and 5 · Left and right pages | Each sheet 630 × 810 pt. Trim 612 × 792 pt inset 9 pt. Quiet area 36 pt at the binding and 18 pt elsewhere. | PASS · All 104 even and 104 odd pages. Box deviation 0.000 pt. All text clears trim by at least 63.9 pt at the binding and 39.9 pt elsewhere. Bleed remains white. |
| 6 · Full spread | 1,297.44 × 792 pt before wrap and 1,412.64 × 907.20 pt after wrap. | PASS · Trim inset 57.6 pt on each side. Box deviation 0.000 pt. Both 14.4 pt hinges flank the spine. Continuous artwork crosses the folds. |
| 7 · Preparation | Follow the job and bleed links. Omit construction artwork, printer marks and template pages. | PASS · No guides, imposition or extra sheets. Page 205 retains the 1 in and 50 mm scales. |

All 33 reference regions agreed with the seven-page template to within 0.0001 pt. The source template is a measurement reference. Keep it separate from the two production files.

**Spine and material.** The 0.62 in spine comes directly from the supplied 208-page template. The template marks up to 0.25 in of board overhang, a 0.10 in board edge and about 0.25 in of visible inside wrap within the existing allowance. These are already included. The template does not give a measured sheet thickness. Confirm the stock, board and spine against the template for the actual order. If it changes, revise the case before approving the job.

The [binding movement guidance](https://mixam.com/support/filesetup) allows ±0.08 in horizontally and ±0.125 in vertically. Combining both shifts leaves at least 55.45 pt of vertical spine clearance. Mixam’s generic setup describes 0.125–0.20 in of overlap. Recheck actual folds and visible wrap on a bound copy. The QR symbol decoded to [the author’s site](https://ryanmusante.com/) in all 16 raster trials.

**Proof at actual size.** Select separate interior and case files. Leave the 208 pages in order and include no additional endpapers. Check pages 1 and 208 in the processed preview. Measure the two scales on page 205 and check the pale rules, fine lettering, reverse type and small colored labels under normal reading light. Use page 206 to compare type and inspect the bound gutter. Scan the QR code again on the printed copy.

### PDF/X-4 verification

Both PDFs identify [ISO 15930-7:2010](https://www.iso.org/standard/55843.html) PDF/X-4, PDF 1.6, with the complete `GRACoL2006_Coated1v2` CMYK output profile embedded. The following checks apply to the exact files in [Verify the PDFs](#verify-the-pdfs).

| Local test | Interior | Hardcover |
| --- | --- | --- |
| Pages and fonts | 208 single pages, 287 outline entries and eight embedded subsets | One spread and six embedded subsets |
| Picture placements | Five. The GPU time example on page 85 is vector artwork | One author portrait. The processor engraving, frame chart and QR symbol are vectors |
| [Recommended 300 ppi](https://mixam.com/support/resolution) | 300 ppi on both axes | 300 ppi on both axes |
| proof-pdf 0.7.0 · PDF/X-4 and job rules | 157 passed, no reported findings | 157 passed, no reported findings |
| PDF Oxide 0.3.83 · PDF/X-4 | Valid, no reported warnings or errors | Valid, no reported warnings or errors |
| Separate box, color, text, metadata and font checks | Passed | Passed |
| Processing at Mixam and bound sample | Open | Open |

**Picture quality.** Type, diagrams and charts remain native, including the frame budget on page 85. The surface on the case is a stylized illustration. The back chart plots the synthetic example from page 45. The four platform illustrations use CMYK JPEG with full 4:4:4 sampling. The [upload guide][upload] advises against image compression. The picture streams were retained without another lossy pass. Avoid downsampling or resaving before proofing. Verify colors, fine detail and the author portrait on the bound sample.

**Ink and conversion.** The project ceiling is 240% total area coverage. [Mixam’s ink guidance](https://mixam.com/support/ink) recommends 150–250% for the darkest colors. The maximum vector coverage was 240%. The highest decoded image sample was 238.43%. Ghostscript and MuPDF rendered all 209 surfaces at 72, 144 and 300 dpi with the output condition preserved. No pixel exceeded 240%. A separate relative-colorimetric test with Artifex SWOP reached **295.29%** at 300 dpi. That exercise models a different printing condition. Preserve the supplied CMYK values. The [ICC registry](https://registry.color.org/profile-registry/GRACoL2006_Coated1v2) lists a 310% ink limit for new separations with this profile. A fresh conversion can exceed the project ceiling. If the printer converts the files, request a new ink check and proof.

**Export settings.** Mixam’s upload checklist recommends PDF/X-4. Its optional [Adobe preset](https://d1e8vjamx1ssze.cloudfront.net/joboptions/mixam-single-pages-color.joboptions) specifies PDF/X-1a:2001 and disables live transparency. Keep the supplied files intact and repeat preflight after any conversion.

<details>
<summary>What the local tests checked</summary>

The independent review covered cross-references and streams, page boxes, both file IDs, Info and XMP agreement, trapping metadata, glyph maps, fonts, soft masks, color spaces, rendered coverage and template alignment. The two files contain 592,664 mapped glyphs. All 449 replacement-text groups match the visible characters. Tests also used pdfx4-check 0.1.1, strict pdfcpu 0.16.4 and pypdf 6.21.4.

Seven single-fault copies of each PDF tested the controls. The separate structural checks detected all 14 changes. The proof-pdf controls passed a file with its trapping declaration removed in each set. PDF Oxide and pdfx4-check missed a conflicting title. The two production files passed the combined review. Additional tests caught 50 single changes in memory and a conflict between two font subsets. Local tools provide evidence for preflight. Only the printer can confirm the job it processes.

| Record | SHA-256 |
| --- | --- |
| Seven-page Mixam dimensional reference | `cf377fb52de0fbb9a925c0a1a0b57482ee88a2db011f826c6ae12d269ba1cf05` |
| Embedded ICC profile | `7f822b354f3f4081e3b1dadd381c9f16d583257d1574e583be7d0e3433a6b45b` |

The [verification command](#verify-the-pdfs) checks both finished PDFs. Recheck file size, page geometry and ink after any conversion.

</details>

### Before approving a print run

1. Select the final specifications and download the template below the [Instant Quote Calculator][quote]. Follow the [download instructions][upload]. If the spine, binding or trim differs, stop and adjust the artwork. Keep the template out of the print files.
2. Supply the interior and the [outside cover spread][setup] separately at 100% scale. Check that the cover spans both boards and the spine. Avoid adding a second bleed, printer marks or blank pages.
3. Review all 208 pages and the cover in the [downloaded Mixam proof][proof] with Overprint Preview enabled. Inspect spine centering, hinge alignment, the back panel, QR code, page order and any upload warnings.
4. For a bound sample, measure the 1 in and 50 mm scales on page 205. Read the type samples on page 206 at actual size. Inspect diagrams, pale rules, shadow detail and small reversed text under normal reading light.
5. Keep the [license and notices](./LICENSE) with each copy. Supply them separately to preserve the 208-page count.

## Selected technical sources

The book’s page ranges lead to the corresponding procedures and qualifications. The [software commits](#pinned-sources) control the line references. Dated packages and earlier documentation retain their own versions. Links were reviewed on 31 December 2026. A mirror can replace or retire a package.

<details>
<summary>Manuals and source code by page</summary>

| Pages | What to check | Primary references |
| --- | --- | --- |
| 1–10, 19, 44, 52–53 | Processor specifications, board power modes and panel timing | [AMD Ryzen AI Max+ 395](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html) · [Beelink power profiles](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9-pro-TFn) · [BenQ PD3420Q](https://www.benq.com/en-us/monitor/creative-pro/pd3420q/spec.html) |
| 13–18, 63–65 | Kernel release dates and package changes | [Kernel archives](https://www.kernel.org/) · [Arch mkinitcpio](https://archlinux.org/packages/core/any/mkinitcpio/) · [Arch compiler library transition](https://archlinux.org/news/gcc-libs-to-be-replaced-by-libgcc-libstdc-etc-by-next-gcc-release/) |
| 27–38, 86–87 | Boot selection, generated options, entry replacement and the `--` separator | [CachyOS boot guide](https://wiki.cachyos.org/configuration/boot_manager_configuration/) · [Manager 26-1 source](https://github.com/CachyOS/CachyOS-PKGBUILDS/blob/a4b99d76fd7de191c4fff078cec393512a6f2775/systemd-boot-manager/sdboot-manage) · [bootctl](https://www.freedesktop.org/software/systemd/man/latest/bootctl.html) · [Linux parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html) |
| 27, 48–49, 52 | Graphics pipe selection and IOMMU state | [Mainline fix](https://github.com/torvalds/linux/commit/8125240b6d69c975c3112c56f1c4704215c4f19b) · [Stable backport](https://github.com/gregkh/linux/commit/5c211b91c85c4e1defc4034ac01152bed0a4045d) · [Linux 7.4 AMD IOMMU](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/amd/iommu.c) |
| 41–55, 59–66 | RADV, per-game overrides and compatibility layers | [Mesa options](https://docs.mesa3d.org/envvars.html) · [Mesa 26.3.3 fixes](https://docs.mesa3d.org/relnotes/26.3.3.html) · [Proton-CachyOS launcher](https://github.com/CachyOS/proton-cachyos/blob/cachyos-11.0-20261204-slr/proton) · [DXVK 3.2.1](https://github.com/doitsujin/dxvk/blob/v3.2.1/dxvk.conf) · [vkd3d-proton 3.2](https://github.com/HansKristian-Work/vkd3d-proton/blob/v3.2/README.md) |
| 44, 53, 74, 203 | Graphics memory thresholds and upscaling measurements | [TTM defaults](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/ttm/ttm_device.c#L91-L100) · [TTM reclaim](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/ttm/ttm_tt.c#L388-L397) · [AMD timings](https://gpuopen.com/amd-fsr-upscaling/) |
| 46–47, 56–58, 70–85, 187 | Logging hotkeys, elapsed timestamps, CSV layout and paired experiments | [0.8.5-rc2 CSV writer](https://github.com/flightlessmango/MangoHud/blob/v0.8.5-rc2/src/logging.cpp#L178-L221) · [CSV data types](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.h#L16-L34) · [MangoHud defaults](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/overlay_params.cpp) · [CSV writer](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/logging.cpp) · [NIST blocking designs](https://www.itl.nist.gov/div898/handbook/pri/section3/pri332.htm) |
| 67–69 | Pressure stalls, audio quantum and network timing | [Linux PSI](https://docs.kernel.org/accounting/psi.html) · [PipeWire pw-top](https://pipewire.pages.freedesktop.org/pipewire/page_man_pw-top_1.html) · [RFC 2681](https://www.rfc-editor.org/rfc/rfc2681.html) · [RFC 3393](https://www.rfc-editor.org/rfc/rfc3393.html) |
| 86–89, 105–111 | Boot manager history, filesystem checks and NVMe power policy | [CachyOS manager history](https://github.com/CachyOS/CachyOS-PKGBUILDS/commits/master/systemd-boot-manager/sdboot-manage) · [systemd 263 fsck](https://github.com/systemd/systemd/blob/v263/src/fsck/fsck.c) · [Linux 7.4 NVMe](https://github.com/torvalds/linux/blob/v7.4/drivers/nvme/host/core.c) |
| 89–95, 112–116, 125–127 | CPU frequency policy, memory tuning and vendor storage rules | [AMD P-State](https://github.com/torvalds/linux/blob/v7.4/Documentation/admin-guide/pm/amd-pstate.rst) · [CachyOS 1.4.9 sysctls](https://github.com/CachyOS/CachyOS-Settings/blob/1.4.9/usr/lib/sysctl.d/70-cachyos-settings.conf) · [1.5.0 sysctls](https://github.com/CachyOS/CachyOS-Settings/blob/1.5.0/usr/lib/sysctl.d/70-cachyos-settings.conf) · [1.5.0 device rules](https://github.com/CachyOS/CachyOS-Settings/tree/1.5.0/usr/lib/udev/rules.d) · [THP](https://github.com/CachyOS/CachyOS-Settings/blob/1.5.0/usr/lib/tmpfiles.d/thp.conf) · [Mount limits](https://github.com/CachyOS/CachyOS-Settings/blob/1.5.0/usr/lib/systemd/system.conf.d/20-mount-ratelimit.conf) |
| 90, 96–99 | AMD GPU scheduler, CPU microcode, Ethernet and MT7925 firmware comparisons | [Linux MES driver](https://github.com/torvalds/linux/blob/v7.4/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c) · [WHENCE 20261124](https://gitlab.com/kernel-firmware/linux-firmware/-/raw/20261124/WHENCE) · [WHENCE 20261224](https://gitlab.com/kernel-firmware/linux-firmware/-/raw/20261224/WHENCE) |
| 100–104, 117–118 | Device isolation, NPU driver support and firewall rules | [Linux IOMMU](https://github.com/torvalds/linux/blob/v7.4/drivers/iommu/iommu.c) · [AMD XDNA driver](https://github.com/torvalds/linux/blob/v7.4/drivers/accel/amdxdna/amdxdna_pci_drv.c) · [nftables](https://netfilter.org/projects/nftables/manpage.html) |
| 118–133 | Fish syntax and the 18 managed system and user files | [User manager environment](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html#show-environment) · [Fish 4.10 syntax](https://fishshell.com/docs/4.10/language.html) · [Installer destinations](https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/ry-install.fish#L629-L639) · [Verifier destinations](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L432-L442) |
| 134–148 | Pending changes, boot recovery hints and runtime checks | [Pending changes](https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/ry-install.fish#L3860-L3894) · [Boot checks](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L1511-L1759) · [Runtime checks](https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish#L3244-L3274) |
| 23, 149–162, 188 | Analyzer input and comparison logic. The archived replay used 7.42.0 | [Log reader](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/build_report.py#L525-L553) · [Boot token comparison](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/build_report.py#L2557-L2576) · [Input requirements](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/README.md) · [Comparison logic](https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/build_report.py#L8455-L8596) |
| 163–172, 195–196 | Fish syntax checks, generator output and checksum verification | [Fish 4.10 options](https://fishshell.com/docs/4.10/cmds/fish.html) · [Fish 4.0 language](https://fishshell.com/docs/4.0/language.html) · [sha256sum](https://manpages.debian.org/trixie/coreutils/sha256sum.1.en.html) |
| 173–178, 197–198, 203 | CPU power policy, board specifications and saved boot entries | [AMD P-State](https://docs.kernel.org/admin-guide/pm/amd-pstate.html) · [Beelink GTR9 Pro](https://www.bee-link.com/products/beelink-gtr9-pro-amd-ryzen-ai-max-395) · [loader.conf](https://www.freedesktop.org/software/systemd/man/latest/loader.conf.html) |
| 175–178, 203 | Firmware identity, errata and update paths | [Board history 1.14.6](https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#L273-L315) · [Archived catalog 1.11.1, HTML source](https://raw.githubusercontent.com/ryanmusante/gtr9-pro-bios-reference/427d10061d1fd48dfbab573d04f07697d919a900/GTR9Pro_Audit.html) · [lspci](https://man7.org/linux/man-pages/man8/lspci.8.html) · [Beelink branch notes](https://www.bee-link.com/blogs/all/bios-update-summary-for-q1-2026) · [AMD-SB-7055](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7055.html) · [AMD-SB-7073](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7073.html) |
| 179–182, 199 | Live ISO boot test, read-only disk inspection and chroot recovery | [Payload manifest](https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/setup.fish) · [ISO digest format](https://github.com/CachyOS/CachyOS-Live-ISO/blob/8881bd4bea1f00efdfc27152e2ad44307de808df/util.sh#L81-L85) · [QEMU options](https://www.qemu.org/docs/master/system/invocation.html) · [ext4 journal replay](https://docs.kernel.org/admin-guide/ext4.html) · [e2fsck](https://man7.org/linux/man-pages/man8/e2fsck.8.html) · [Unmounting](https://man7.org/linux/man-pages/man8/umount.8.html) · [fsck.fat](https://manpages.debian.org/trixie/dosfstools/fsck.fat.8.en.html) · [arch-chroot](https://manpages.debian.org/trixie/arch-install-scripts/arch-chroot.8.en.html) |
| 183–185, 189 | KVM kernel fixes, VM network interfaces and proxy rules | [CVE-2026-99312](https://lists.openwall.net/linux-cve-announce/2026/11/18/2) · [libvirt domain XML](https://libvirt.org/formatdomain.html) · [Squid ACLs](https://www.squid-cache.org/Doc/config/acl/) |
| 186–187, 189 | CPU temperature, APU package power and sensor availability | [APU overlay](https://github.com/flightlessmango/MangoHud/blob/v0.8.4/src/hud_elements.cpp#L650-L653) · [Sensor selection](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L831-L842) · [k10temp](https://docs.kernel.org/hwmon/k10temp.html) · [AMDGPU thermals](https://docs.kernel.org/gpu/amdgpu/thermal.html) · [hwmon attributes](https://docs.kernel.org/hwmon/sysfs-interface.html) |
| 187–190, 201 | Log selection, PDF attachment checks and direct printer setup | [Power label test](https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L1606-L1614) · [Fish 4.10 read](https://fishshell.com/docs/4.10/cmds/read.html) · [pdfdetach](https://manpages.debian.org/trixie/poppler-utils/pdfdetach.1.en.html) · [CUPS lpadmin](https://openprinting.github.io/cups/doc/man-lpadmin.html) |
| 205–208 | Trim, cover dimensions, proofing and final boot check | [Mixam hardcover setup][setup] · [File preparation][upload] · [Review a proof][proof] · [bootctl](https://www.freedesktop.org/software/systemd/man/latest/bootctl.html) |

</details>

### How the outside evidence was used

The 1 January review retained the dated comparisons below and gave priority to shipped code, signed packages, vendor instructions and upstream documentation. Independent reviews supply comparisons. Forum reports help identify conditions worth reproducing. The forum review retrieved all 405 visible post identifiers across 41 selected topics, including 402 posts with text. The twelve discussions below illustrate specific decisions. None is a substitute for a controlled result on this workstation.

<details>
<summary>Official guidance, reviews, technical blogs and community reports</summary>

| Source | Date and locator | Implication for this book |
| --- | --- | --- |
| [CachyOS year-end report](https://cachyos.org/blog/2026-christmas-new-year/) | 2026-12-23 · Gaming | Check the per-game EAC agreement, Steam Linux Runtime and the native Proton build before switching runners. |
| [CachyOS gaming guide](https://wiki.cachyos.org/configuration/gaming/) | Checked 2026-12-31 · Do Not Combine gamemode and ananicy-cpp | GameMode and ananicy-cpp can both adjust niceness. Identify the active policy owner first. |
| [CachyOS EAC requirements](https://wiki.cachyos.org/configuration/easy_anti_cheat/) | Checked 2026-12-31 · Requirements and Setup | Check Secure Boot, kernel trust, TPM 2.0, IOMMU and the chosen boot manager. Title acceptance remains external. |
| [Beelink fan control](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9pro) | Checked 2026-12-31 · Automatic Mode and startup PWM | The example for automatic startup uses at least 65 decimal. It supplies no universal manual fan setting. |
| [Beelink power settings](https://doc.bee-link.com.cn/books/gtr9-pro-bios/page/gtr9-pro-TFn) | Checked 2026-12-31 · Balance and Performance profiles | Compare the board profile with the specific package limit. Record their units separately. |
| [ComputerBase · GTR9 Pro](https://www.computerbase.de/artikel/prozessoren/amd-ryzen-ai-max-395-test.95300/) | 2026-01-03 · Editor’s warning and chart series | The earlier Intel-networked unit yielded the 22 game values on page 52. Two scene-progress discrepancies limit interpretation. |
| [ServeTheHome · acoustics](https://www.servethehome.com/beelink-gtr9-pro-review-amd-ryzen-ai-max-395-system-with-128gb-and-dual-10gbe/4/) | 2025-10-11 · Page 4, Beelink GTR9 Pro Power Consumption | Windows idle and AI noise measurements cannot predict Linux gameplay at a different listening position. |
| [Phoronix · Radeon 8060S](https://www.phoronix.com/review/amd-radeon-8060s-linux) | 2025-05-12 · Review, pages 1–8, Introduction and conclusion | The GPU is comparable. The test configuration limits the use of those results for this workstation. |
| [Phoronix · sustained power](https://www.phoronix.com/review/framework-desktop-power) | 2025-08-18 · Review, pages 1–5, cooling, package power, clocks | Cooling differs between cases. Repeat the sustained load and thermal test in the actual enclosure. |
| [Phoronix · kernel comparison](https://www.phoronix.com/news/Linux-7.3-Strix-Halo) | 2026-09-22 · Ubuntu 26.10 on Framework Desktop, test system paragraph | The Ubuntu and Framework Desktop sample leaves CachyOS behavior open. Record userspace as well as the kernel. |
| [Phoronix · IOMMU PerfOpt](https://www.phoronix.com/news/AMD-PerfOpt-Linux-7.4) | 2026-09-28 · IOMMU PerfOpt discussion | A feature preview cannot establish activation. Check the running kernel, domain and reported errors. |
| [GameGPU · C-state claim](https://en.gamegpu.com/news/zhelezo/otklyuchenie-global-c-state-control-na-amd-ryzen-7000-i-9000-povyshaet-pokazatel-1-low-fps-na-5-10) | 2026-11-21 · Headline and Ryzen 7000 / 9000 scope | A result for Ryzen 7000 and 9000 desktop CPUs gives no expected percentage for the Max+ 395. |
| [SkatterBencher · boost limits](https://skatterbencher.com/2022/10/26/update-on-ryzen-7000-c-state-boost-limit/) | 2022-10-26 · February update on 7950X3D and AGESA | A different processor and AGESA build limit the scope of the result. |
| [SkatterBencher · Threadripper](https://skatterbencher.com/2023/11/21/9-new-things-about-overclocking-ryzen-threadripper-7000/) | 2023-11-21 · Threadripper 7000, C-state boost discussion | Keep Threadripper boost observations separate from Strix Halo firmware decisions. |
| [Forum 39917 · niceness](https://discuss.cachyos.org/t/ananicy-gamemode-niceness-and-paranoia/39917/8) | 2026-12-06 · Public posts 1, 8 | The official gaming guide confirms the overlap. The thread supplies no controlled gain. |
| [Forum 40481 · Vulkan rebuild](https://discuss.cachyos.org/t/package-rebuild-vulkan-broken-after-libdisplay-info-0-4-0-update-znver4/40481/8) | 2026-12-20 to 2026-12-21 · Public posts 1, 5, 8 | A rebuild resolved one library mismatch. Check both architectures and the loaded libraries after a coherent upgrade. |
| [Forum 40540 · EFI detection](https://discuss.cachyos.org/t/eac-setup-could-not-find-efi-partition/40540/17) | 2026-12-21 to 2026-12-23 · Public posts 1, 17 | The partition lookup was referred for investigation. Verify the actual ESP before setup. |
| [Forum 40750 · GPU hang](https://discuss.cachyos.org/t/framework-desktop-strix-halo-radeon-8060s-gpu-hangs-with-mes-failures-on-linux-cachyos-7-3-gone-on-linux-cachyos-lts-6-18/40750/1) | 2026-12-26 · Public post 1 | A Framework Desktop behaved differently with 7.3.5 and LTS 6.18. Repeat comparable trials on the target before attributing a cause. |
| [Forum 40790 · Proton builds](https://discuss.cachyos.org/t/give-the-information-about-proton-cachyos-variants/40790/5) | 2026-12-27 to 2026-12-28 · Public posts 1, 4, 5 | Confirm the selected runtime and its installed files before diagnosing launch behavior. |
| [Forum 40849 · stutter](https://discuss.cachyos.org/t/strange-vrchat-stutter-performance-issue/40849/3) | 2026-12-29 to 2026-12-31 · Public posts 1, 3 | The original poster withdrew a kernel explanation when first-session lag disappeared. Separate warm-up from recorded trials. |
| [Forum 39377 · IOMMU bypass](https://discuss.cachyos.org/t/eac-fail-iommu-is-bypassed-by-000000-1/39377/7) | 2026-11-22 to 2026-12-15 · Public posts 1, 7 | One launch result cannot settle EAC policy. Check the shipped helper and current requirements. |
| [Forum 40896 · boot manager](https://discuss.cachyos.org/t/booting-the-eac-kernel-directly-from-limine-once-limine-13-is-out/40896/3) | 2026-12-30 to 2026-12-31 · Public posts 1, 3 | The discussion concerned future Limine 13 support. Keep the documented signed boot path. |
| [Forum 40735 · modules](https://discuss.cachyos.org/t/question-signing-third-party-kernel-modules-for-cachyos-eac-kernel/40735/5) | 2026-12-26 to 2026-12-28 · Public posts 1, 5 | Third-party signing requirements are independent of whether a game starts. Check the supported kernel configuration. |
| [Forum 40544 · Bluetooth](https://discuss.cachyos.org/t/mediatek-mt7925-rz717-bluetooth-adapter-disappears-kernel-7-3-10-1-and-7-4-rc7-1/40544/1) | 2026-12-21 · Public post 1 | A radio disappeared under two kernels on one machine. Check enumeration and service state separately. |
| [Forum 40877 · memory](https://discuss.cachyos.org/t/gta-v-enhanced-and-rocket-league-vram-shortages/40877/3) | 2026-12-29 to 2026-12-30 · Public posts 1, 3 | The example used a discrete 6 GB card. Measure pressure on the unified-memory platform before drawing a parallel. |
| [Forum 40902 · heavy load](https://discuss.cachyos.org/t/crashes-freezes-visual-glitches-while-gaming-under-heavy-load/40902/4) | 2026-12-30 to 2026-12-31 · Public posts 1, 4 | The report remained unresolved. Preserve the incident record and do not present a suggested reset as a remedy. |

</details>

[interior]: ./CachyOS-Tuning-Audit_Interior.pdf
[hardcover]: ./CachyOS-Tuning-Audit_Hardcover.pdf
[install]: https://github.com/ryanmusante/ry-install/tree/acadbc40ec3d939348342c45335f5e2348079c91
[verify]: https://github.com/ryanmusante/ry-verify/tree/b0182fec8079ea48c673cbf899b2df82d0ca8b38
[analyzer]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/tree/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc
[bios]: https://github.com/ryanmusante/gtr9-pro-bios-reference/tree/d642e574ad9566a2d6db4fa83c08df953d00d92c
[iso]: https://github.com/ryanmusante/cachyos-gtr9-iso/tree/eec5804cbc15d136fc105981e168574e12a04e92
[liveiso]: https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[kvm]: https://github.com/ryanmusante/cachyos-kvm-configuration/tree/7ddbe8337e4c558c00c2282390a55ffe041d91a4
[dashboard]: https://github.com/ryanmusante/ry-dashboard/tree/c8fe69ede57f1917b5542f397663606e98398e0d
[setup]: https://mixam.com/support/hardcoversetup
[proof]: https://mixam.com/support/proof
[upstream]: https://github.com/CachyOS/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[quote]: https://mixam.com/hardcoverbooks
[upload]: https://mixam.com/support/file-upload-guide
[ilog]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/CHANGELOG.md
[vlog]: https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/CHANGELOG.md
[rlog]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/CHANGELOG.md
[middleton]: https://github.com/ryanmusante/reconnect-middleton-ii/tree/5619ee8cade584ee407d713e962776e10beca345
[joy]: https://github.com/ryanmusante/joystick-ignore-check/tree/513b781671f6a42b1b82a4edb9d0b75c14d43774
[key]: https://github.com/ryanmusante/keychron-udev/tree/914237086b28cd3379ac16b6f0fcfeec0bc304f9
[vox]: https://github.com/ryanmusante/vox-populi-linux-guide/tree/860dbb6c4640094beb96a0c09a3ad3802720590c
[zero]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/tree/53afa5c4caeb7242db51e67f773543f0a70e6a1e
[wifi]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/tree/94e3bc50a7e3277210ec2558f855e7f279eb2f09
[stream]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/tree/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4
[site]: https://github.com/ryanmusante/ryanmusante.github.io/blob/6f4e758691470c11f910915ae7d12305ff7930e7/README.md
[speakerbook]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/5619ee8cade584ee407d713e962776e10beca345/Marshall-Middleton-II-Bluetooth-LE-Audio-LC3-on-CachyOS.pdf
[dashchanges]: https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/CHANGELOG.md#unreleased
[dashgpu]: https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L714-L744
[dashcpu]: https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L831-L842
[dashroot]: https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L1087-L1147
[dashlog]: https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash#L530-L592
