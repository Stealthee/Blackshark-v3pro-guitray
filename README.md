# Blackshark-v3pro-guitray

> ## ⚠️ This project is no longer maintained. Use **[Lynapse2](https://github.com/Stealthee/Lynapse2)** instead.
>
> Lynapse2 replaces this tray app for the Razer BlackShark V3 / V3 Pro on Linux. It does everything
> this project did (EQ, mic EQ, sidetone, THX Spatial Audio, ANC, ULL, game/chat mix, power settings),
> and it can run the headset without the openrazer `razerkraken` kernel driver.
>
> **→ https://github.com/Stealthee/Lynapse2**
>
> This repository is archived and kept read-only for reference. Please open new issues and
> pull requests on Lynapse2.

---

GTK4 control panel + system tray for the **Razer BlackShark V3 / V3 Pro** headsets on
Linux. Controls the openrazer `razerkraken` driver's sysfs attributes — headphone EQ
(5 profile slots, 10 bands), mic EQ with 4 presets, sidetone, THX Spatial Audio, ANC /
Ambient mode, Ultra-Low-Latency mode, game/chat balance, in-call mix, audio prompts,
power-save timeout, and the audio function button mode.

THX Spatial Audio needs a one-time extra setup step (a PipeWire HRTF convolver, not
Razer's proprietary Windows DSP) — see [THX_SETUP.md](THX_SETUP.md).

Supports all four PIDs:
- `1532:0579` (BlackShark V3, wired)
- `1532:057a` (BlackShark V3, 2.4GHz dongle)
- `1532:0576` (BlackShark V3 Pro, wired)
- `1532:0577` (BlackShark V3 Pro, 2.4GHz dongle)

## Requirements

- Linux with an openrazer `razerkraken` driver that supports these devices. V3 Pro
  support isn't upstream yet — use
  [mehmetbayoglu/openrazer, branch `blackshark-v3-pro`](https://github.com/mehmetbayoglu/openrazer/tree/blackshark-v3-pro)
  until the upstream PR lands.
- Python 3.9+, GTK 4, PyGObject
- User in the `openrazer` group (added automatically when installing `openrazer-meta`)

## Install

### Quick install / update (any distro)

One command, safe to paste anywhere and re-run any time — clones and installs if you
don't have it yet, or pulls the latest and reinstalls if you do (same directory each
time):

```sh
if [ -d Blackshark-v3pro-guitray ]; then cd Blackshark-v3pro-guitray && git pull; else git clone https://github.com/Stealthee/Blackshark-v3pro-guitray.git && cd Blackshark-v3pro-guitray; fi && ./install.sh
```

Append `--user` to install to `~/.local` instead of system-wide (no sudo needed).

### Universal (any distro)

The same thing spelled out as separate steps, if you'd rather:

```sh
git clone https://github.com/Stealthee/Blackshark-v3pro-guitray.git
cd Blackshark-v3pro-guitray
./install.sh           # system-wide (uses sudo)
./install.sh --user    # ~/.local install, no sudo
```

The script detects missing GTK4/PyGObject and prints the install command for your distro.

### Arch / CachyOS / Manjaro

```sh
cd packaging/arch
makepkg -si
```

### Debian / Ubuntu

```sh
sudo apt install devscripts debhelper dh-python python3-all python3-setuptools
ln -s packaging/debian debian
debuild -us -uc -b
sudo dpkg -i ../lynapse_*.deb
```

### Fedora / RHEL

```sh
sudo dnf install rpm-build python3-devel python3-setuptools python3-pip python3-wheel
rpmbuild -bb --define "_sourcedir $PWD/.." packaging/rpm/lynapse.spec
sudo dnf install ~/rpmbuild/RPMS/noarch/lynapse-*.rpm
```

### Uninstall

```sh
./install.sh --uninstall    # for the universal installer
# or your distro's package manager
```

## Updating

The tray icon checks GitHub on startup and shows an **"Update available: vX.Y.Z"**
item at the top of its menu when a newer release exists. Clicking it opens this repo
in your browser.

To actually install the update, from inside your cloned directory:

```sh
./bsupdate.sh           # same install mode as install.sh (sudo, /usr/local)
./bsupdate.sh --user    # if you installed with --user
```

(This is equivalent to just re-running the [Quick install / update](#quick-install--update-any-distro)
one-liner above from the same directory.)

This pulls the latest source, reinstalls, and restarts lynapse if it's
currently running.

## Autostart (tray icon on login)

The app starts hidden — it never pops up a window on launch — so adding it to your
session's autostart gives you a persistent battery + quick-settings tray icon with
nothing visible until you click it.

```sh
./install.sh --autostart
```

This installs `data/lynapse-autostart.desktop` to
`~/.config/autostart/lynapse.desktop`. To remove it again:

```sh
rm ~/.config/autostart/lynapse.desktop
```

## Usage

Launch from your application menu (entry: **Lynapse**) or run:

```sh
lynapse
```

The status bar shows the detected device PID. If it says "Device not found", the driver isn't loaded or the device isn't bound — see the openrazer fork's setup notes.

### Tabs

- **Sound** — THX toggle, 5-slot headphone EQ (Default / Game / Movie / Music / Esports), 10-band sliders with auto-apply, "Reset to Default Values" button
- **Enhancement** — Ultra-Low Latency toggle (currently uses an unverified command byte)
- **Mic** — Sidetone slider (0–15), Mic EQ presets, 10-band Mic EQ sliders with reset, audio function button mode (Sidetone Save / Footsteps Scaling)
- **Power** — Wireless power save + timeout (currently uses an unverified command byte)

Mic volume is **not** controlled here — it's standard USB Audio Class 2, use `pavucontrol` / your normal audio mixer.

Per-slot custom EQ values persist in `~/.config/lynapse.json`.

## PipeWire: separate Game / Chat audio channels

The headset's hardware **Game/Chat balance** control (Sound tab / tray menu) mixes
two separate audio streams that the V3 Pro presents over USB — "Game" and "Chat".
By default, PipeWire's ALSA Card Profile (ACP) module doesn't know to split these
into separate sinks for the V3 Pro's USB IDs, so you get one combined sink and the
balance slider has nothing useful to mix.

A udev rule fixes this by pointing ACP at the `usb-gaming-headset.conf` profile-set
(already shipped by `alsa-card-profile`, used for other gaming headsets):

```sh
sudo cp udev/91-pipewire-blackshark-v3pro.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Unplug and replug the headset/dongle (or reboot). You should then see two sinks plus
a chat mic input:

```sh
wpctl status | grep -i blackshark
# or
pactl list sinks short | grep -i blackshark
```

- **BlackShark V3 Pro Game** — set this as the output for games / desktop audio
- **BlackShark V3 Pro Chat** — set this as the output for Discord / voice chat
- **BlackShark V3 Pro Chat** (input) — the headset mic

Set each app's output device in `pavucontrol` (Playback tab) or your DE's volume
mixer. The headset then mixes the two streams according to the **Game/Chat balance**
slider — fully toward "Game" mutes chat, fully toward "Chat" mutes game, center is
50/50.

### Recommended: disable USB autosuspend on the dongle

If the wireless dongle drops out after sitting idle, USB autosuspend is usually why:

```sh
sudo cp udev/50-razer-blackshark-power.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## Optional: THX Spatial Audio

**Entirely optional** — Lynapse and every other feature above work fully without
this. The **THX SPATIAL AUDIO** toggle on the Sound tab needs a one-time extra
component to actually do anything (a PipeWire HRTF convolver, since real Windows
THX is a licensed Windows-only DSP); until it's set up, clicking the toggle just
tells you it's missing rather than silently doing nothing.

Full setup steps, including exactly which file to download and where to put it,
are in [THX_SETUP.md](THX_SETUP.md).

## Releasing (maintainer note)

The tray's "Update available" notice (see [Updating](#updating)) works by comparing
the locally installed version against the `version` field in this repo's
`pyproject.toml` on the `main` branch. **Bump `version` in `pyproject.toml` on every
change you want users to be notified about** — without a bump, the notice won't
appear (or won't go away) correctly.

`pyproject.toml`'s `version` is the single source of truth. When you bump it, also
update the matching version strings in:

- `packaging/arch/PKGBUILD` (`pkgver=`)
- `packaging/rpm/lynapse.spec` (`Version:` + add a `%changelog` entry)
- `packaging/debian/changelog` (new entry at the top)

## Credits

This project started as a fork of
[mehmetbayoglu/blackshark-control](https://github.com/mehmetbayoglu/blackshark-control) —
thanks for the original groundwork that made this possible.

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).
