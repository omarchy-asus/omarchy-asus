# quickshell 0.3.2.r7.g2b4501a-15.101

**Base:** Omarchy's `quickshell` 0.3.2.r7.g2b4501a-15 packaging, `pkgbuilds/quickshell` at commit
`7c1ffcb8` of omacom/omarchy-pkgs, the build pkgs.omarchy.org/stable serves. Same quickshell
source (`2b4501a`) as -1; Omarchy's `-2` to `-15` rebuild it against updated Qt and add
`quickshell-layershell-cursor.patch` (a cursor for its startup cover). Omarchy's
`load_qtquick_611.patch`, `quickshell-layershell-cursor.patch` and `quickshell-check.hook` are
taken as they are.

**Our changes to Omarchy's PKGBUILD:** `pkgrel=15.101` (Omarchy's pkgrel + `.101`),
`(omarchy-asus build)` appended to `pkgdesc` (`pkgbuild-pkgdesc-label.diff`), and
`clock-dst-fall-back.patch` added to `source`/`sha256sums` and applied at the end of `prepare()`
(after Omarchy's two patches). Not on the release path yet (`build/release-path.conf`): it builds in the
build host's chroot like any new recipe until `bin/compare-build-paths` has passed for it.
`NO_DISTCC` keeps its compiles off distcc: its precompiled headers (the `qs-pchset-*` targets)
fail under distcc with conflicting redefinitions in every file that includes one.

**Patch:** `clock-dst-fall-back.patch` (`src/core/clock.cpp`, `SystemClock::setTime` and
`SystemClock::schedule`; plus upstream's QTest `src/core/test/clock.cpp`/`clock.hpp`, built only
with `-D BUILD_TESTING=ON`, which the package doesn't set). In the hour a DST fall-back repeats,
`QDateTime::setTime()` resolves the rounded local time to its first occurrence: the clock shows
the summer-time hour, the next tick is an hour in the past, Qt clamps the delay to 1 ms and the
tick reschedules itself, so the shell logs `QTimer::start: negative intervals aren't allowed`
about a thousand times a second for the whole hour and fills `$XDG_RUNTIME_DIR` with its log.
The patch rounds with elapsed-time arithmetic (`addMSecs`), which keeps the current occurrence,
and keeps `setTime()` where that would cross a partial-hour transition. It is upstream's commit
`7894689c` of quickshell-mirror/quickshell#1385 (Niko Storni), taken as is, less its
`changelog/next.md` line, which doesn't apply at 2b4501a. It applies at fuzz 0 after Omarchy's
`load_qtquick_611.patch` and `quickshell-layershell-cursor.patch`.

**Upstream status (checked 2026-11-01):** quickshell-mirror/quickshell#1385 is an open draft, for
quickshell-mirror/quickshell#329 and #1383; quickshell master is unchanged in `clock.cpp`. Omarchy
has no fix of its own (omacom/omarchy#16677, open). `UPSTREAM_PRS` has #1385 watched.

**Test:** `tests/channel/quickshell-dst-fall-back.sh` (docs/deltas.md#quickshell-clock-dst-fall-back).

**Drop when:** a quickshell Omarchy builds from contains #1385 or another fix for #329; then
`bin/unpublish quickshell` and delete this recipe.
