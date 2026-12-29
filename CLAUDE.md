# Working on nimo-axis-linux-fixes

Linux support for the NIMO AXIS 395 (N161L): the `nimo-wmi` kernel driver (`driver/`) and NIMO Control Center (`app/`, Rust + Slint + ksni). The public repo is github.com/Andycodeman/nimo-axis-linux-fixes.

## Never

- **Commit secrets or personal data:** keys, passwords, tokens, product keys, serial numbers, real names or emails, home-network addresses, raw captures (USB captures contain keystrokes), registry dumps or decompiled NIMO code. Raw data stays outside the repo.
- **Ship NIMO's artwork or code.** The keycap icons (`app/ui/keys/`) and the app icon are original. Only the key *positions* in `app/src/keyboard.rs` come from Control Center's key map.
- **Point CI at a self-hosted runner.** The repo is public; fork pull requests could run code on it. GitHub's own runners are free for public repos.

## Layout

| Path | What |
|---|---|
| `driver/nimo-wmi.c` | The driver. Keyboard via WMI method `WMDA` (GUID 8600ACCE-…); fans and charge limit straight from the EC; power modes through `\_SB.EWMI.NPWR`. |
| `driver/aml/wmcc-fixed.asl` → `driver/wmcc-fixed.h` | Fixed copy of the firmware's power-mode method, loaded as an SSDT. Regenerate with `driver/aml/build.sh` (needs acpica-tools). |
| `driver/udev/` | Rule + script giving the `nimo` group write access to the driver's files. |
| `app/src/hw.rs` | Driver sysfs and power-profiles-daemon (D-Bus); lighting and presets storage. |
| `app/src/sysinfo.rs` | Dashboard and System Information readings (/proc, /sys, wpctl, KWin touchpad). |
| `app/src/main.rs` | UI wiring. Hardware writes go through one background queue (`hardware_queue`), so the window never waits for the firmware. |
| `app/ui/app.slint` | The whole UI. |
| `packaging/` | `build-deb.sh` and the .deb's maintainer scripts. |
| `install.sh` / `uninstall.sh` | One-liners: the .deb on Ubuntu/Debian, a source install elsewhere (pacman installs the build deps on Arch/CachyOS) or from a clone. |
| `notes/control-center-protocol.md` | The decoded Control Center / ACPI protocol. Read it before changing the driver. |

## Firmware facts that bit us

- **17 of the firmware's WMI methods abort on Linux** with `AE_AML_BUFFER_LIMIT` (`CreateField(Local0, 0x20, 0x3F)` on an 8-byte buffer). `WMDA` is fine. Fans and the charge limit therefore use `ec_read`/`ec_write`, and power modes use the SSDT copy `NPWR`.
- `acpi_install_method()` rejects every buffer on Ubuntu's 7.0.0-44 kernel (it reads an `aml_end` it never sets), which is why the fix is loaded with `acpi_load_table()` under a new name instead.
- **Every lighting command takes ~250 ms** inside the firmware. Only send what changed (the driver diffs zones and bars).
- **Zone mask 0x0F with static mode paints all four zones zone 0's colour.** Restore zones one at a time.
- **A light-bar colour command stops a running effect after one pass.** Send the bars first and the effect last; brightness and speed changes re-issue the effect.
- The keyboard has **4 zones, not per-key lighting**. Every effect runs per zone, and the app's preview must too.
- Ripple, Reactive and Rainbow ripple only light keys as they're typed.
- The keyboard forgets its lighting at reboot; the app's tray instance re-applies it at login. It also comes back dark from sleep; the driver re-sends its cached state from a PM notifier (`PM_POST_SUSPEND`), after every device has resumed, as work, and only once something has been set since load.
- The power mode lives in the firmware variable `ECPM` (boots as 3 = Performance), and the firmware re-applies its power limits on every AC plug/unplug.
- **TUXEDO's `ite_829x` (tuxedo-drivers) binds the keyboard's USB id 048d:8910** with no model check and resets the lighting on probe and resume. install.sh offers to block it with `/etc/modprobe.d/nimo-block-ite_829x.conf` (marker comment; uninstall.sh and postrm delete only a marked file). No other tuxedo module matches this laptop.
- **Never hard-code the WMI device path.** Since kernel 6.17 it is `8600ACCE-…-N` (CachyOS, Arch) unless `CONFIG_ACPI_WMI_LEGACY_DEVICE_NAMES=y` (Ubuntu). The app finds it with `hw::find_wmi_dev`.
- **One copy per login.** The app owns the session-bus name `io.github.andycodeman.NimoControlCenter` (`app/src/single.rs`); later launches call its `Activate` and exit. zbus's `Builder::name` queues behind an owner and reports success, so the name is requested with `DoNotQueue`. When `/proc/self/exe` reads `… (deleted)` (an upgrade replaced the file) it re-execs the new file with `--replaced` (skips the start-up re-apply) and `--tray` if hidden. postinst closes pre-1.2.3 copies, which can't do this. Every `pkill`/`pgrep` must allow `( --replaced)?` in the pattern, or it misses a copy that has restarted itself.
- **The update check runs only in the copy that owns the D-Bus name**, never in a `NIMO_CC_PREVIEW` run, on its own thread (never `hardware_queue`). It checks at every launch (60 s after a `--tray` start, 5 s after a window launch, and whenever a later launch calls `Activate`) and otherwise every 24 h. `NIMO_UPDATE_URL=<url>` points it at a test server and checks straight away; `NIMO_CC_PREVIEW_UPDATE=<version>` shows an update on offer in a preview. State is in `update.conf`.
- **The tray's update badge is a pixmap, not an icon name.** KDE draws `IconName` whenever it isn't empty and GNOME's AppIndicator extension doesn't reliably draw overlays, so while an update is on offer `tray.rs` returns an empty `icon_name` and renders `ui/icon.svg` plus a `<circle>` with `resvg` (already in the build through Slint). Never draw it from NIMO's artwork.
- **Arch has no `sg`** (its shadow package leaves it out). `nimo-control-center-launch` falls back to util-linux `newgrp nimo` with the command on stdin (a heredoc) when the session predates the `nimo` group.
- **The firmware forgets the battery charge limit at reboot** (EC 0xBB/0xBC go back to 0). The app saves it in `charge.conf` and re-applies it at login, but only when the laptop reads "no limit"; a limit below 100 % set elsewhere (KDE) is saved instead. "No limit" read back is never saved, except when the app's own switch did it: it looks the same as the firmware forgetting.
- EC 0x58/0x59 follow the Fn+F8/F9 keys, not the driver, so there's no brightness readback.
- **A write to the LED's `brightness` file returns before the driver sees it.** The LED core calls `nimo_led_set` later, on a workqueue, so the app's next sysfs write (`kbd_zone_colors`) can get the driver's lock first. Anything `nimo_led_set` reads from shared state must be read under the lock. Reading the colour before the lock repainted every zone cyan on the first login (fixed in nimo-wmi 0.7).

## Build, test, release

```sh
make -C driver                       # driver (needs kernel headers)
cd app && cargo build --release      # app; app/build-release.sh strips build paths for releases
packaging/build-deb.sh               # .deb into dist/
NIMO_CC_PREVIEW=2 nimo-control-center   # open page 0-3 without touching hardware (screenshots)
```

- Screenshots: run the app on a hidden display (`Xvfb :97`) with `NIMO_CC_PREVIEW=<page>` and a throwaway `XDG_CONFIG_HOME`, then grab it with `xwd`.
- Test the one-liners piped (`sh < install.sh`), with `NIMO_DEB_URL` / `NIMO_SOURCE_URL` / `NIMO_APP_URL` pointing at local `file://` copies before publishing.
- CI (`.github/workflows/ci.yml`) builds the app on Ubuntu 24.04, builds the driver against Ubuntu 26.04 and `linux-cachyos` headers (the latter with `LLVM=1`), and runs shellcheck.
- **Release:** bump `version` in `app/Cargo.toml`, add a `CHANGELOG.md` entry, commit, then `git tag vX.Y.Z && git push origin vX.Y.Z`. `release.yml` builds and publishes the app binary and the .deb, under versioned and stable (`…_amd64.deb`, `…-x86_64`) names.
- Bump `PACKAGE_VERSION` in `driver/dkms.conf` (and `MODULE_VERSION`) when the driver changes.
- Don't kill processes with `pkill -f <name>`: it matches the shell running the command. Use `pkill -x -f '[^ ]*nimo-control-center( --replaced)?( --tray)?'`.
- **Start the real app from a shell with `(setsid systemd-run --user --scope --collect --quiet nimo-control-center-launch --tray >/dev/null 2>&1 &)`**, never `setsid` alone. `setsid` leaves it in the shell's systemd scope, and a coding session's scope is stopped when the session ends, which kills the tray app with it (it vanished twice on 2026-11-27). install.sh's `start_app` does the same.
