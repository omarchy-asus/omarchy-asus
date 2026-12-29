# hyprland 0.57.2-12.101

**Base:** Omarchy's own `hyprland` 0.57.2-12.1, which pkgs.omarchy.org/stable serves ahead of Arch's
`extra` (Arch's packaging git stops at 0.57.2-6, Arch's `extra` at 0.57.2-2). Its recipe is
omacom/omarchy-pkgs `pkgbuilds/hyprland`. 0.57.2-12.1 is no commit there: Omarchy's one-shot hotfix
workflow (omarchy-pkgs `425b4eea`, retired in `fd7fbbcd`, omacom/omarchy-pkgs#5089) built master's
`pkgbuilds/hyprland` as it stood on 2026-12-09, the tree of `f77e2af5` ("hyprland 0.57.2-17"),
with its pkgrel set to 12.1, for rc and stable. That tree is what this recipe carries. Omarchy's
PKGBUILD is Arch's split (`hyprland` + `hyprpm`) plus eight patches of its own, applied with
`--fuzz=0` in `prepare()`: `nvidia-egl-teardown`, `wl-output-global-grace`, `monitor-rule-vrr`,
`held-pointer-without-keyboard-focus`, `hypr-monitor-added-zoom`, `hypr-startup-hold`,
`hypr-startup-cursor`, `modeless-monitor-blur-refresh` (described in omarchy-pkgs'
`pkgbuilds/hyprland/README.md`). It needs `aquamarine>=0.16.0-1.2`, which Omarchy's repo serves.

**pkgrel 12.101, not 12.1.101:** makepkg allows one dot in pkgrel, so upstream's 12.1 can't take our
`.101`. `0.57.2-12.101` sorts above Omarchy's `0.57.2-12.1` (and below its next integer pkgrel).
`bin/rebase-recipe` can't fetch 12.1 either (no omarchy-pkgs commit has that pkgrel), so this rebase was
run against a local copy of `f77e2af5`'s `pkgbuilds/hyprland` with pkgrel 12, which gives the tool's
`12.101`. Until Omarchy's stable moves to a master pkgrel again, `bin/check-upstream` reads our base as
0.57.2-12 and keeps offering the rebase to 12.1; the next stable promotion (an integer pkgrel) rebases
normally.

**Our changes to Omarchy's PKGBUILD:** `pkgrel=12.101`, `(omarchy-asus build)` appended to both
`pkgdesc`s (`pkgbuild-pkgdesc-label.diff`), plus `reconnect-render-offset.patch`,
`seat-leave-on-capability-loss.patch`, `output-defunct-global-unprivileged.patch` and
`xwayland-no-focus-window.patch` added to `source`/`sha256sums` and applied, in that order, at the end
of `prepare()`, after Omarchy's patches. Our pkgrel is upstream's pkgrel + `.101` and up on main's one
line (#411); earlier 0.56.2 builds went up to 4.106.

**Dropped on 0.57.2:** `output-late-bind-inert.patch` (backport of `c7932c6ef` + `5b6b75ac5`; both in
0.57.2, the patch reverse-applies), `session-lock-removed-output.patch` (hyprwm/Hyprland#16784,
`8b6f4329`, released in 0.57.1), and `output-global-destroy-delay.patch`, whose delayed destroy of removed
wl_output globals Omarchy now carries as `wl-output-global-grace.patch` (5 s, as wlroots; upstream's
version taken over ours). The one piece of ours Omarchy's patch lacks, `isGlobalPrivileged()` also
looking in `defunctOutputs`, stays as `output-defunct-global-unprivileged.patch`.

**No `hyprland-debug`:** the release workflow publishes no `-debug` packages; only `hyprland` and
`hyprpm` are released.

**Patch:** `reconnect-render-offset.patch` (`src/output/Monitor.cpp`, `CMonitor::onConnect`). After an HDMI
replug, the monitor gets its remembered workspace back through an internal `changeWorkspace()`.
That call never animates the workspace in, so it keeps the slide-out offset it was given while it sat
hidden on the backup monitor, and its windows render off-screen. The patch runs the workspace's
"in" animation (instant, `ANIMATION_TYPE_IN, true, true`) on the active workspace at the end of
`onConnect()`. It applies cleanly to 0.57.2 (offset only).

**Upstream status (checked 2026-12-29):** 0.57.2 has hyprwm/Hyprland#16140 (`e9e2f64c`): `onConnect()`
no longer calls `changeWorkspace()` itself, and the workspace lifecycle
(`src/state/workspace/LifecyclePolicyAdapter.cpp`, `finishLifecycleTransition()`) starts the same
instant IN animation. The patch still applies and only repeats that animation, so it is kept until an
HDMI replug on the G16 without it shows the bug is gone (docs/deltas.md#hyprland-reconnect-render-offset).

**Patch:** `seat-leave-on-capability-loss.patch` (`src/protocols/core/Seat.cpp`,
`CWLSeatProtocol::updateCapabilities`). When the last keyboard goes away (libinput removes the
keyboards across suspend), Hyprland sends `wl_seat.capabilities` without the keyboard bit but no
`wl_keyboard.leave`, because `CWLKeyboardResource::sendLeave()` is a no-op once `m_currentCaps` lacks the
keyboard bit, and `updateCapabilities()` updates it first. The focused client never learns it lost
focus; when the keyboard comes back, it gets `enter` on the same surface. Qt does not re-activate the
window on that enter (#298), so the lock screen ignores typing after resume until it is clicked (#295).
The patch sends `leave` to the keyboard resources, and `leave` plus `frame` to the focused pointer resources
(`frame` is gated on `m_currentCaps` too, hence the `friend class CWLSeatProtocol` in `Seat.hpp`), before the
capability is dropped, as wlroots does (`wlr_seat_set_capabilities`). Hyprland's own keyboard focus is kept, so a re-added
keyboard's new `wl_keyboard` gets `enter` on the same surface as before. wl_touch has no leave
event, and wlroots doesn't cancel touches here either, so touch is unchanged.

**Upstream status (checked 2026-12-29):** not fixed in 0.57.2, nor in Omarchy's patches; `updateCapabilities()` is unchanged.
Not submitted (hyprwm/Hyprland#16178, the same symptom, was closed because reports go to
Discussions). Drop the patch once a release sends leave before dropping the capability.

**Patch:** `output-defunct-global-unprivileged.patch` (`src/managers/ProtocolManager.cpp`,
`CProtocolManager::isGlobalPrivileged`). Ours, the rest of the earlier `output-global-destroy-delay.patch`:
Omarchy's `wl-output-global-grace.patch` keeps a removed wl_output global bindable for 5 s, but
`isGlobalPrivileged()` only looks at the live `PROTO::outputs`, so for a sandboxed (security-context,
e.g. Flatpak) client the retired global in `PROTO::defunctOutputs` is filtered as privileged and its
in-flight bind still ends in `global wl_output (N) is unavailable`. The patch looks in `defunctOutputs`
too. Not submitted (Omarchy's patch isn't upstream either); drop it once the grace period upstream or in
Omarchy covers sandboxed clients.

**Patch:** `xwayland-no-focus-window.patch` (`src/xwayland/XWM.cpp`/`XWM.hpp`, `CXWM::activateSurface`,
`CXWM::focusWindow`, new `CXWM::createNoFocusWindow`). When focus moves from an X11 window to a Wayland
window, Hyprland set `_NET_ACTIVE_WINDOW` and the X input focus to None. Wine (10.x and later, Proton
too) takes the foreground from `_NET_ACTIVE_WINDOW` and reads None as a transient state, so the game
stays in the foreground: it keeps its sound with "sound in background" off, doesn't pause, keeps the
mouse (#424). The patch does what wlroots, KWin and Weston do: a mapped, 1x1, off-screen,
override-redirect "no focus" window, created with the WM window, is named as `_NET_ACTIVE_WINDOW` and
gets the X input focus whenever no X11 window is focused. Wine maps a window it doesn't own to the
desktop, so the game is deactivated. `isWMWindow()` lists it, so it never becomes a managed surface.
The patch also covers focus going to no window at all (an empty workspace), where 0.56.2 re-named the
old X11 window as active. On 0.57.2 only the X11 test changed (`window()->backend().isX11()`, was `m_isX11`).

**Upstream status (checked 2026-12-29):** not fixed in 0.57.2 (`activateSurface` still sets
`XCB_WINDOW_NONE`), not submitted. The same change is in wlroots (MR 5076), KWin (MR 7664) and Weston
(MR 1761); Wine reverted its own None-means-desktop fix (wine MR 8108, reverted by 8117) in favour of
them. Drop the patch once a Hyprland release no longer sets None when a Wayland window is focused.

**Rebase when Omarchy moves:** `bin/auto-update` does this from `DELTA`
(`bin/rebase-recipe hyprland --version <ver> --out <dir> --verify` by hand). On a new pkgver:
check whether the release's `CWLSeatProtocol::updateCapabilities()` sends `leave` before dropping a
capability (if so, test without `seat-leave-on-capability-loss.patch`: lock, suspend, resume, type);
whether `CXWM::activateSurface` still sets `XCB_WINDOW_NONE` for a Wayland focus (if not, run #424's test
without `xwayland-no-focus-window.patch`); whether Omarchy dropped or changed `wl-output-global-grace.patch`
(`output-defunct-global-unprivileged.patch` builds on it). Only when no patch is left,
`bin/unpublish hyprland hyprpm` and delete this recipe. Then `bin/check-upstream` and
`bin/build-pkg recipes/hyprland`.
