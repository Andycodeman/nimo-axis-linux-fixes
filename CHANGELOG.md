# Changelog

## 1.6.1 (2026-12-29)

- **The battery charge limit survives a reboot.** The laptop's firmware goes back to "no limit" every time it restarts, so a limit such as "stop at 80 %, start again below 75 %" was lost. The app now saves it in `charge.conf` and sets it again when you log in, as it does with the lighting.
- A limit that is already set when you update is picked up by itself. If a reboot has already cleared it, set it once more on the Power Mode page.
- A limit set in KDE's settings while the app is running is remembered too. To turn the limit off for good, use the switch in the app: turned off in KDE, it comes back at the next login, because the app can't tell that from the firmware forgetting it.
- **The app starts at login again on laptops where it had stopped.** Running the install one-liner over a from-source install on top of the package deleted the package's login entry, and package upgrades never put it back, so neither the lighting nor the charge limit was set at login. The one-liner now restores it.
- Tested with a simulated battery, not yet across a real reboot of the laptop.

## 1.6.0 (2026-12-06)

- **On/off switches for each keyboard zone and light bar.** A row under the keyboard on the Lighting page has six switches: Left bar, Zone 1 to Zone 4 and Right bar. The keyboard has 4 zones (zone 4 is the number pad and the keys above it). A switched-off zone or bar is sent as black and drawn dark in the keyboard picture; its colour is kept, so switching it back on brings the colour back.
- The switches are remembered apart from the overall "Keyboard light" switch: turning the light off and on again keeps the zones you had switched off. They are saved in `lighting.conf`, re-applied at login, and kept after sleep.
- **Presets save the zone and bar switches** (not the overall switch, as before). Presets saved by older versions turn every zone on. **Default** turns every switch back on; the colour presets (Rainbow, Ocean…) and painting a colour leave them alone.
- **The switches work only with Always.** The keyboard runs an effect as one mode for all of it, so under any other effect (Breath included) a switched-off zone lit up again, and with Zone 1 off Breath went completely dark. Under an effect all six switches now show on and are greyed out, and every zone and bar gets its real colour. The switches you set are kept, and come back as soon as you choose Always again.
- The Lighting page still fits at 200 % scaling (1280 x 720) without scrolling: the keyboard picture is a little smaller there.
- Tested on the laptop: switches in Always, and that Breath and other effects ignored them (hence the change above). Not yet tested on the laptop: the greyed-out switches under effects, going from Always with a zone off to an effect and back, and a switched-off zone staying dark after sleep.

## 1.5.3 (2026-12-05)

- **The Lighting page fits at 200 % scaling without scrolling sideways.** It needed about 1450 px of width and a maximised window at 200 % has 1280, so "Light bar Right" and "Save as preset" were cut off. In a window narrower than 1460 px the page now tightens up: narrower light-bar buttons, smaller gaps, a narrower label column, colour-number boxes and "Keyboard sleep time" list, and slightly narrower effect buttons. It now needs about 1250 px. This also removes a 6 px sideways scroll the page had in the normal 1440 px window at 100 %. At 100 % it looks almost the same as before.
- A page can still scroll a little while the "update available" banner is showing at 200 %.
- Tested in a 200 % KDE Plasma desktop on a virtual screen.

## 1.5.2 (2026-12-05)

- **No more scrolling up and down at 200 % scaling.** 1.5.1 made the window fit the screen, but the pages still needed up to about 70 px more height than a maximised window has at 200 % (1280 x 800, less the panel and the title bar), so they scrolled a little. A window shorter than 800 px now uses tighter spacing, a smaller top margin, and drops the empty status line at the bottom, so every page fits. At normal sizes nothing changes.
- At 200 % the Lighting page still scrolls sideways a little, and a page can still scroll a little while the "update available" banner is showing.
- Tested in a 200 % KDE Plasma desktop on a virtual screen.

## 1.5.1 (2026-12-04)

- **The window fits the screen at high display scaling.** At 200 % scaling a 2560 x 1600 screen is 1280 x 800, and the window opened at 1440 x 900 and couldn't be made smaller than 1120 x 760, so it ran off the screen. When its normal size doesn't fit, it now opens maximised (inside the panels). It can also be made much smaller (down to 860 x 480); a page that doesn't fit scrolls instead of being cut off. Mouse drags still go to the sliders and the keyboard, not to scrolling.
- At 200 % the Lighting page is still a little wider than the screen, so its right-hand buttons need a sideways scroll (Shift + mouse wheel).
- Tested in a 200 % KDE Plasma desktop on a virtual screen, not yet on the laptop's own screen.

## 1.5.0 (2026-11-29)

- **SSD temperature.** System Information has a new SSD Temperature row, next to Storage, and the Dashboard's Overview has an SSD thermometer. With two drives, System Information lists both and the Dashboard shows the hotter one. The drive is only asked for its temperature while one of those two pages is on screen (not from the tray, another page, or a minimized window on X11), because each reading wakes it up.
- **Temperatures turn orange, then red, when they run hot**: the Dashboard's CPU, GPU and SSD thermometers and the System Information bars. The gear at the top right of either page sets where, for each of the three, from 30 to 110 °C. The defaults are orange above 90 °C and red above 98 °C for the CPU and GPU (the chip slows itself down at about 100 °C), and orange above 70 °C and red above 80 °C for the SSD. They're saved in `temps.conf`.
- System Information's rows moved a little to make room: Storage sits beside SSD Temperature, Network card beside Display, and Audio card has a row of its own.
- New Dashboard and System Information screenshots in the README.
- Not yet tested on the laptop: the temperature colours being kept after the app restarts.

## 1.4.1 (2026-11-28)

- **The keyboard lights up again after sleep.** It used to come back dark until you opened the app and turned the light on again: the driver sent the fan mode again on wake but not the lighting, and the app only re-applies it at login. The driver now sends the last lighting it set (colours or effect, brightness, speed, light bars, and the keyboard's sleep timer) once the laptop has woken, whether or not the app is running. Until something has been set since the driver loaded, it leaves the keyboard alone.
- **The app checks for an update every time you launch it**, as well as once a day while it runs. Quitting Control Center and opening it again, or opening its window from the menu while it sits in the tray, now looks for a new release a few seconds later (a minute after a login start, so the network is up). It used to check only once a day, so a release could take up to a day to show.
- The installer starts the app in its own session scope, so closing the terminal (or the program) that ran the install no longer closes the app with it.
- nimo-wmi 0.9.
- Not yet tested on the laptop: sleep and wake with the new driver.

## 1.4.0 (2026-11-27)

- **Fan speed Auto / Max.** The Power Mode page has a Fan speed row with **Auto** and **Max (fan 1)**, and the driver has a new `fan_mode` file (`auto` or `max`) in its WMI device's folder. It uses the firmware's own fan-control sequence: command 0x11 into EC 0x30, then the mode into EC 0x32, each read back. Max pins fan 1 at about 4000–4200 rpm; fan 2 stays on the EC's automatic curve, as in the firmware (seen on the laptop). Max isn't saved: every boot starts in Auto.
- The driver sets the fans to Auto when it loads, because the firmware can leave them at Max, and sends the fan mode again after every resume.
- `fan_mode` shows the last mode the driver set. The snowflake key boosts the fans inside the EC without telling Linux, so after a press `fan_mode` and the app can show the wrong mode. The page says so under the row.
- **When charging starts again.** With the charge limit on, a new **Wait before recharging** switch, off by default, unlocks a slider that sets **Start charging again below N %**, from 40 % to 5 below the limit, in steps of 5. Off is the firmware's own behaviour: the app writes the start as one below the limit, so the battery tops up as soon as it slips. The switch has no setting of its own: at start-up it's on when the start reads more than one below the limit, so a change made in KDE shows. Both are greyed out while the limit is off. The driver adds `charge_control_start_threshold` to the battery (20–99, below the end limit; 0 while there's no limit), so **KDE's charge-limit page** (System Settings → Power Management → Advanced) can now show both fields. The firmware itself always sets the start to one below the end, so the driver remembers a lower start, whether it's written before or after the end, and an end write keeps it. The app writes the end first, then the start, and leaves the start alone on a driver older than 0.8.
- Tested on the laptop: the EC waits for the start below the limit. At 80 % on AC, end 85 / start 75 held with no charging for 40 s; start 82 started charging (about 39 W) within 5 s; going back to 80 / 75 stopped it after a short overshoot to 81 %.
- **What the battery is doing**, beside the Battery charge limit heading, every 2 s while the page is open: `On battery · 78 %`, `Charging to 80 % · 39 W`, `Plugged in · holding at 80 % · charges again below 75 %` (just `holding at 80 %` with Wait before recharging off), `Plugged in · 81 % · stopping at 80 %` during the overshoot, `Plugged in · full`. The battery itself says "Charging" while it holds, so the app goes by the charger and the power drawn. It reads the limits from the driver, so a change made in KDE's settings shows too.
- A line under the sliders says what they do: with Wait before recharging on, the battery stays where it is when you plug in between the two numbers and only charges once it's below the lower one; with it off, it charges up to the limit and stays there.
- Uninstalling (the one-liner or removing the .deb) sets the fans back to Auto before it removes the driver.
- **Upgrades load the new driver without a reboot**, through the .deb (apt, Discover, the install one-liner) and a source install. When the old driver is still running and the new build is installed for the running kernel, the installer unloads the old one and loads the new one (compared by `srcversion`, so a same-version rebuild counts too). If the new build isn't installed for this kernel (a failed DKMS build), or the old driver won't unload, it leaves the old one running and says "reboot to finish".
- The keyboard light stays on through the reload: unloading the driver no longer turns it off.
- The app re-applies your lighting when the driver reloads or appears after being missing (a refresh after it shows up, so its files are open to the `nimo` group).
- The same goes for an upgrade that reloads the driver while the app restarts itself. The new copy used to start watching only after the reload had finished, so it missed it and left the keyboard cyan (the driver's default). The old copy now hands the driver build it last saw to the new one, which re-applies the lighting if the build differs or the old copy hadn't seen the driver. After an upgrade from 1.3.x or older, which can't hand it over, the new copy re-applies it once.
- The fan pill follows the driver: a reload sets the fans back to Auto, and the pill now shows that.
- The tray menu has **Fans → Auto / Max (fan 1)**, next to Power mode. It and the window's Fan speed row follow each other within 2 s, and the tooltip adds "fan 1 at Max" while Max is on.
- nimo-wmi 0.8.
- Tested on the laptop: Max spins fan 1 up and Auto brings it back down, and real upgrades through the installer reloaded the driver on their own and restored the lighting.
- Not yet tested on the laptop: the fan mode after suspend and resume, KDE's page, the status line on battery and while charging, and the tray's Fans switch.
- Thanks to [fewtarius/emdoor-wmi](https://github.com/fewtarius/emdoor-wmi) (GPL-2.0-or-later) for the fan-control sequence and the start-threshold idea.

## 1.3.0 (2026-11-27)

- The app checks for a newer release once a day. It asks GitHub's API which release is the latest, sending only `User-Agent: nimo-control-center/<version>` and the reply's ETag from last time (so an unchanged answer doesn't count against GitHub's limit). Offline or any error, it stays quiet and tries again an hour later. What it found, and "Check for updates" on or off, are kept in `~/.config/nimo-control-center/update.conf`. Only the copy that owns the app's D-Bus name checks. `NIMO_UPDATE_URL` points the check at another server for testing.
- When a newer release is out, the window shows a banner with its first note, **Update…** and **Skip this version** (✕ hides it until the next start), and the sidebar says "Update to X available". **Update…** shows what's new, the installer's one-line command with **Copy**, and **Open a terminal**, which runs the installer in the first terminal it finds (`xdg-terminal-exec`, `x-terminal-emulator`, Konsole, GNOME Terminal, Console, Xfce Terminal, foot, kitty, Alacritty). One desktop notification per version offers the same **Update…** and **Skip this version**. System Information has the **Check for updates** switch and when it last checked.
- While an update is on offer, the tray icon gets a dot in its corner (drawn from the app's own icon), its tooltip says "Update to X available", and the tray menu has **Update to X…**, which opens the window at the update panel. Skipping the version or switching the check off removes them.
- README: what the update check sends, and how to turn it off.

## 1.2.3 (2026-11-26)

- Only one copy of NIMO Control Center runs. Every launch from the app menu, the installer or the login autostart used to start another copy with its own tray icon. Now the first copy owns the D-Bus name `io.github.andycodeman.NimoControlCenter`; opening the app again shows that copy's window, and the login `--tray` start leaves it alone.
- The app restarts itself after an upgrade. When apt, Discover, the installer or a source install replaces its file, the running copy checks that the new file runs and switches to it in place, in the tray if its window was hidden, without re-applying the lighting. Upgrading the .deb from an earlier version closes the old copies once and starts the new app in each user's tray (or at their next login).
- On CachyOS and Arch the app starts straight after installing, without logging out first. Until you log out and back in, your session doesn't have the `nimo` group yet, and the launcher used `sg` to add it, but Arch doesn't ship `sg`. So the installer's "start the app" did nothing, and opening it from the app menu failed. The launcher now uses `newgrp` when `sg` is missing, and if that fails too, starts the app anyway.

## 1.2.2 (2026-11-26)

- The installer warns about TUXEDO's `ite_829x` and offers to block it. That module (from `tuxedo-drivers`) also claims this keyboard, USB `048d:8910`, and turns the backlight off and the keys white whenever it loads and after every suspend. When it's installed, the installer explains in plain words what it would block, that only `ite_829x` is affected and the keyboard types as before, which one file it writes and how to undo it, then asks **Block ite_829x? [Y/n]**. Yes writes `/etc/modprobe.d/nimo-block-ite_829x.conf` and unloads the module; with no terminal to ask on, it prints the same explanation and what to do, and changes nothing. The uninstall one-liner and the .deb's purge remove that file again, and only if the installer wrote it. Tested in the CachyOS VM with a stand-in `ite_829x` and a fake 048d:8910 device: not installed, installed, loaded and bound, yes, no, no terminal, a reboot and `mkinitcpio -P`.
- Installer questions no longer end the script when there's no terminal to read from (cron, `setsid`, ssh without `-t`). `/dev/tty` can be there and readable but fail to open; the installer now tries opening it.
- Keyboard colours are right on the first login after a reboot. When the app restored your lighting at login, the four keyboard zones sometimes went back to cyan straight after it set them; the light bars kept their colours. The kernel applies a backlight brightness change a moment later, and when that landed after the zone colours, nimo-wmi took the colour it had read beforehand as a new colour for the whole keyboard. The driver (nimo-wmi 0.7) now reads the colour at the moment it applies the change, and the brightness it reports back is correct as well. Tested over six reboots in a CachyOS VM.

## 1.2.1 (2026-11-26)

- Keyboard controls work on kernels that number WMI devices (CachyOS, Arch, any kernel 6.17+ without legacy names). The app used to look for the driver's files under the bare WMI GUID, so on those kernels it showed "driver not loaded" and colours, effects, speed, the sleep timer and the key switches failed. It now finds the device under either name.
- CI runs the app's unit tests.

## 1.2.0 (2026-11-26)

- CachyOS and Arch: the one-line installer now works on pacman systems. It installs DKMS, the build tools and the headers for the running kernel (plus clang, llvm and lld on clang-built kernels), and stops with a clear message if the kernel was updated without a reboot or the headers don't match it. Tested on CachyOS with `linux-cachyos`, `linux-cachyos-lts` and Arch's `linux` kernel, Secure Boot off.
- Secure Boot on Arch: if the driver doesn't load, the installer explains how to enroll DKMS's key (`/var/lib/dkms/mok.pub`) or what to expect with sbctl.
- CI builds the driver against `linux-cachyos` headers as well as Ubuntu's.

## 1.1.0 (2026-11-26)

- .deb package: install with apt or by double-clicking; remove it the same way.
- Release builds now come from GitHub Actions on Ubuntu 24.04, so the app runs on Ubuntu 24.04 and newer.
- The one-line installer installs the .deb on Ubuntu/Debian.

## 1.0.0 (2026-11-26)

- nimo-wmi 0.6 driver: 4-zone keyboard RGB, side light bars, 9 effects, keyboard sleep timer, Win/Fn/PrtSc key switches, fan speeds, battery charge limit and power modes.
- NIMO Control Center: Dashboard, System Information, Lighting Setting and Power Mode, a tray icon, built-in presets and your own saved presets.
