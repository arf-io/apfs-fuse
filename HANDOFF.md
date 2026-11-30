# HANDOFF — apfs-fuse (branch `fix/per-volume-keybag-check`)

This handoff covers the userspace reader. The kernel driver and its Catalina write test have a [separate record](../results/2026-11-30-provisioning/APFS-DRIVER.md).

_Updated 2026-11-29. Untracked file — not part of any commit/PR._

## What was done (verified facts)
- **Two-commit split** of the original `1ce45d5`, authored Damien Heiser `<dc@arf.io>`, source files at mode `100644`:
  - `1852032` — *KeyMgmt: fail LoadKeybag explicitly on read, verify and parse errors* (`KeyMgmt.cpp`).
  - `2bcb376` — *Container: tolerate an unreadable keybag and gate encrypted volumes per-volume* (`ApfsContainer.cpp/.h`, `ApfsVolume.cpp`).
- **Forked to `arf-io`** and pushed: `gh repo fork sgan81/apfs-fuse --org arf-io` → `arf-io/apfs-fuse`; branch pushed there. PR-open URL (targets `sgan81`): https://github.com/arf-io/apfs-fuse/pull/new/fix/per-volume-keybag-check
- **Builds and runs** (GCC 16.2.1, CMake 4.5.1). Out-of-source at `…/scratchpad/apfs-fuse-build` (ephemeral). Binaries: `apfs-fuse`, `apfs-dump`, `apfs-dump-quick`, `apfsutil`.
- **RecoveryOS mount verified.** `apfsutil /dev/nvme0n1p3` (on-disk name “Tahoe”, physical p3 selected by the Catalina firmware entry, Preboot build 19H15) volume map (apfs-fuse `-v` indices):
  | -v | Role | FileVault |
  |----|------|-----------|
  | 0 | Data ("Tahoe - Data") | Yes |
  | 1 | Preboot | No |
  | 2 | Recovery | No |
  | 3 | VM | Yes |
  | 4 | System ("Tahoe") | Yes |
  `-v 2` (Recovery) mounts read-only with full content (`BaseSystem.dmg`, `boot.efi`, `immutablekernel.*.im4m`, `SystemVersion.plist` = 10.15.7/19H15). The `CheckVolumeKeybag` patch is what lets it through despite the container keybag failing.

## Uncommitted working-tree change
- `ApfsLib/PList.h`: added `#include <cstdint>` and `#include <string>` — **required** to build on GCC 16 (headers no longer transitively included). Clean, upstreamable portability fix. Committed separately as the GCC 16 header fix.
- Pervasive `100644→100755` mode-noise is cosmetic (`core.fileMode=true`); it is NOT in the commits.

## Build recipe
```
cmake -S /shared/apfs-fuse -B <builddir> -DCMAKE_BUILD_TYPE=Release -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build <builddir> -j
```
(`-DCMAKE_POLICY_VERSION_MINIMUM=3.5` needed because the repo's `cmake_minimum_required` predates CMake 4.)

## Blocker
- Encrypted volumes (Data/VM/System) won't mount via apfs-fuse: `Keybag checksum verification failed` → container keybag unverifiable from Linux, so no VEK. Investigate: multi-block keybag (pre-existing `bag.Init` "one block only" TODO) vs. the T2 media-key layer leaving the keybag block unverifiable. This is the real gate on the password-path for the Data volume.

## Gotchas (this host / `/shared`)
- `/shared` **blocks `.git/config` writes** (`config.lock` chmod → EPERM). So: no `git config`, no `git remote add`, no `git push -u`. Use `git -c core.fileMode=false …` for in-memory mode handling, and `git push <full-url> <branch>` directly.

## Proposed actions at the Nov 29 handoff
1. The GCC 16 header fix was subsequently committed.
2. Open the PR to `sgan81/apfs-fuse` (two-commit split; note the `(fs_flags & 3)` ONEKEY-mask and multi-block-keybag caveats).
3. (Optional) Debug the keybag-checksum failure to unblock the Data volume on the password path.
4. SEP transport + Touch ID cold-boot bring-up, **keybag-free** (sensor endpoint only, not AKS). Interactive-first, reversible; then a **non-blocking** mkinitcpio hook (boot must never depend on SEP init). Pending: which module/endpoint drives the fingerprint sensor. Do **not** wire the staged `t2sep-keybag.service`.

## Artifact pointers
- Repo `/shared/apfs-fuse`, branch `fix/per-volume-keybag-check`; fork `arf-io/apfs-fuse`; upstream `sgan81/apfs-fuse`.
- Companion notes: `/home/hedon/t2-sep-linux` (docs/feasibility.md — warm-handoff analysis, owner-authenticated scope).
