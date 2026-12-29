# linux-omarchy-modules (omarchy-asus build)

**Base:** Omarchy's `linux-omarchy-modules` 1:7.3.11-2 (omacom/omarchy-pkgs,
`pkgbuilds/linux-omarchy-modules`): the out-of-tree modules for linux-omarchy, which upstream
moved out of the kernel recipe in 7.3.11. One build makes `linux-omarchy-nvidia-open`,
`-nvidia-580xx`, `-ipu7`, `-v4l2loopback`, `-openrazer` and `-xpadneo`.

**Why we build it:** stock's packages are built against stock's `linux-omarchy-headers` (modules
for `7.3.11-2-omarchy`) and each depends on exactly `linux-omarchy=1:7.3.11-2`, so none of them
installs next to our kernel (`1:7.3.11-2.101`). Ours are built against our headers, for our
kernel release, and depend on our kernel.

**Our changes:**

- `pkgrel` is upstream's + `.101`, the same as `recipes/linux-omarchy`: the two recipes must
  carry the same `epoch:pkgver-pkgrel`, and a change to the kernel's pkgrel needs the same bump
  and a rebuild here.
- `pkgbuild-asus-kernel-pin.diff` rewrites each package's `linux-omarchy=...` dependency to
  this recipe's own version, after upstream defines the package functions. Upstream's headers
  check (`want_ver`) reads that same pin, so the build refuses headers of any other version.
- `nvidia-0001`, `nvidia-0002`, `nvidia-0004`: our nvidia-open-dkms fixes
  (`recipes/nvidia-open-dkms/0001`, `0002`, `0004`, byte-identical), applied after Omarchy's own
  NVIDIA patches by upstream's `nvidia-*.patch` loop. Keep them identical to the nvidia-open-dkms
  copies: a change or drop there is made here in the same pull request (docs/deltas.md, NVIDIA
  section).

**Building:** the chroot must have our `linux-omarchy-headers` of the same version, not stock's:
`bin/build-pkg recipes/linux-omarchy-modules -I <stage>/linux-omarchy-headers-1:7.3.11-2.101-x86_64.pkg.tar.zst`
(makechrootpkg installs it before the build). The PR check does the same in its kernel job:
`ci/changed-recipes` never puts this recipe in the matrix; it sets `modules=true` whenever the
kernel builds (and building this recipe builds the kernel), and the kernel job then runs
`ci/build-recipe --with <its linux-omarchy-headers> linux-omarchy-modules`.

**Signing:** like upstream's packages, the modules are not signed at build time (Omarchy signs
its own at publish time with its key, which we don't have). Our kernel has `MODULE_SIG` without
`MODULE_SIG_FORCE`, so they load (the kernel is tainted "module verification failed") unless
lockdown is on (Secure Boot), as with the DKMS build of `nvidia-open-dkms`.
