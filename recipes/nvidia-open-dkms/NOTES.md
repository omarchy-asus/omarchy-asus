# nvidia-open-dkms 620.85.02-7.101

**Base:** Omarchy's own `nvidia-open-dkms` 620.85.02-7 (omacom/omarchy-pkgs,
`pkgbuilds/nvidia-open-dkms`). Omarchy's repo serves it ahead of Arch's `extra` (Arch's
packaging git stops at 620.85.02-1), in step with Omarchy's `nvidia-utils` 620.85.02-2 and the
prebuilt `linux-omarchy-nvidia-open` modules. Up to 615.78.08 this recipe was Arch's
`nvidia-utils` PKGBUILD trimmed to the DKMS split (a template); since 620.85.02 it is an overlay
on Omarchy's PKGBUILD, so Omarchy's own NVIDIA patches (0011-0018 on x86_64: the flip-event
deadlock, DSC tables, DMA mapping order and the rest) ship in ours too.

**Our changes to Omarchy's PKGBUILD** (`pkgbuild-asus-patches.diff`): `(omarchy-asus build)` in
`pkgdesc`, and our patches applied after Omarchy's x86_64 patches, just before its
`[[ $CARCH == aarch64 ]] || return 0` (anything appended at the end of `prepare()` would never
run on x86_64). `pkgrel` is upstream's + `.101`.

**Patches** (regenerated on 620.85.02 + Omarchy's patches without line offsets, so `patch`
leaves no `*.orig` backups in the package; their `+`/`-` lines are unchanged):

| patch | fix | upstream |
|---|---|---|
| 0001 | after a hibernation image is written, `nv_pci_shutdown()` skips the teardown while the GPU is still suspended, so power-off no longer hangs on a black screen | NVIDIA/open-gpu-kernel-modules#1412 (open) |
| 0002 | NVPCF notifications are coalesced while the GPU is runtime-suspended and replayed on resume, so the RTX no longer wakes from D3cold on every 1 % battery change (both PR commits squashed, the refcount-underflow fix included) | NVIDIA/open-gpu-kernel-modules#1299 (open) |
| 0004 | nvidia-drm reports an HDMI connector disconnected when RM says connected but no EDID can be read (stale connect state after hibernate resume: a phantom output that kept the dGPU awake); a forced connector or an EDID override still counts | ours, not submitted (#213) |

**Dropped on 620.85.02:** 0003 (nvidia-modeset frees the semaphore-surface callback record when
RM reports the waiter already signalled; NVIDIA/open-gpu-kernel-modules#1368): NVIDIA's 620.85.02
release has the same `nvKmsKapiFree(cb)` in the `NVOS_STATUS_ERROR_ALREADY_SIGNALLED` case of
`nvkms-kapi-sync.c` (the PR itself is still open; NVIDIA lands fixes through releases).

`linux-omarchy-modules` applies the same patches to its prebuilt `linux-omarchy-nvidia-open` modules
(`recipes/linux-omarchy-modules/nvidia-000N-*.patch`); keep the two in step.

`INSTALL.md` is the historical local-install note from before the repo existed.
