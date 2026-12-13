# paddle-keys

paddle-keys lets you use the four back paddles (L4, R4, PL, PR) on the 8BitDo Ultimate 2 Wireless while the controller stays in XInput mode, so you keep 16-bit stick resolution.

In XInput mode, games can't see the paddles because XInput has no fields for them. Switching to DInput mode makes them visible to Steam Input, but the sticks drop to 8 bits (255 steps).

paddle-keys is a small tray app that reads the paddles over the controller's vendor HID channel and holds down a keyboard key while each paddle is held. The defaults are F13 to F16, which you can bind in Steam Input, in a game, or anywhere else that accepts keys.

| Paddle | Default key |
|--------|-------------|
| L4     | F13 |
| R4     | F14 |
| PL     | F15 |
| PR     | F16 |

It never opens or changes XInput, so your sticks, triggers and buttons work exactly as before.

There's also an optional Steam Elite mode, which is off by default. It makes Steam Input see the controller as an Xbox Elite Series 2, so the paddles appear in Steam as paddle buttons P1 to P4. See [Steam Elite mode](#steam-elite-mode).

paddle-keys runs on Windows and Linux: [install on Windows](#install-on-windows), [install on Linux](#linux).

## Install on Windows

1. Download `paddle-keys-<version>-windows-x64.zip` from the [latest release](../../releases/latest) and extract it. Windows zips start at 0.3.2; [v0.2.0](../../releases/tag/v0.2.0) is the older one.
2. Keep `paddle-keys.exe` and `paddle_keys_steam.dll` in the same folder. You can check both against `SHA256SUMS.txt`.
3. Close the 8BitDo Ultimate Software. It uses the same channel, and the two programs will fight over the controller's replies.
4. Run `paddle-keys.exe`. A tray icon appears, possibly hidden under the `^` overflow arrow.

The program isn't signed, and it reads a HID device and sends keystrokes, so Windows SmartScreen or your antivirus may warn about it. Releases are built from the source in this repo, and you can [build it yourself](#build) instead.

### Tray menu

- **Paused**: stops sending keys and releases any that are held.
- **Steam Elite mode**: see [Steam Elite mode](#steam-elite-mode).
- **Start with Windows**: adds or removes a per-user Run entry.
- **Open config (restart to apply)**: opens the config file in Notepad.
- **Quit**

## Configuration

The config file is created on first run, at `%APPDATA%\paddle-keys\config.toml` on Windows or `~/.config/paddle-keys/config.toml` on Linux:

```toml
[keys]
L4 = "F13"
R4 = "F14"
PL = "F15"
PR = "F16"
```

Each value is one key, optionally preceded by modifiers joined with `+`, for example `L4 = "Ctrl+Shift+F13"`.

- Keys: `F1` to `F24`, `A` to `Z`, `0` to `9`, `Space`, `Enter`, `Esc`, `Tab`.
- Modifiers: `Ctrl`, `Shift`, `Alt`, `Win` (Super on Linux).

An invalid value falls back to that paddle's default. Restart the app after editing.

## Behavior

- A key stays held for as long as its paddle is held.
- If the controller turns off or is unplugged while a paddle is held, the key is released and the app reconnects on its own within a few seconds.
- Programs running as administrator won't receive the keys unless paddle-keys also runs as administrator.
- Only one copy runs at a time.
- Gyro isn't exposed. The Motion feature in the 8BitDo software runs inside the controller and turns movement into right-stick input, which XInput already carries.

## Steam Elite mode

With Steam Elite mode on, Steam Input sees the controller as an Xbox Elite Series 2. You can bind the paddles as P1 to P4, the same as on a real Elite, and you still get 16-bit sticks, rumble and the Xbox button. It's off by default and works on Windows and Linux.

| Paddle | Elite paddle |
|--------|--------------|
| R4 | P1 (upper right) |
| PR | P2 (lower right) |
| L4 | P3 (upper left) |
| PL | P4 (lower left) |

Linux setup is under [Steam Elite mode on Linux](#steam-elite-mode-on-linux). The rest of this section is about Windows, except [Where the paddles go](#where-the-paddles-go), which applies to both.

### Windows setup

Steam reads Xbox controllers through Valve's Xbox Extended Feature Support driver and its own copy of SDL. paddle-keys loads a small hook, `paddle_keys_steam.dll`, into `steam.exe`. The hook presents the 8BitDo to Steam as an Elite 2, translates its reports and passes on the paddle state. The details are in [docs/STEAM.md](docs/STEAM.md).

Before you start:

1. In Steam, go to **Settings > Controller** and turn on **Enable Steam Input for Xbox controllers**.
2. On the same page, under advanced settings, install **Xbox Extended Feature Support**, then reboot.
3. Put the controller in XInput mode.

To turn it on:

1. In the tray menu, choose **Steam Elite mode > Enabled**.
2. Turn the controller off and on again. Steam picks up controllers within seconds of starting, before the hook is loaded, so you'll also need to do this whenever Steam restarts.
3. The status line in the submenu shows either what's missing or that Steam sees an Elite 2. Once it does, Steam lists a single controller and ignores the 8BitDo's own entries.

### Where the paddles go

These options are in the tray under Steam Elite mode, on Windows and Linux:

| Option | What happens |
|--------|--------------|
| **Steam when active, else keys** (default) | Paddles go to Steam while it has the controller as an Elite 2, and to F13 to F16 otherwise (DInput mode, Steam closed, or the mode only just enabled). |
| **Keys only** | Paddles only press keys. |
| **Steam only** | Paddles only go to Steam. |
| **Keys and Steam at once** | Both, which can double up inputs. |

### Caveats

- On Windows, the hook injects code into the Steam client, the same way Steam skin and plugin loaders do. It doesn't touch games or their anti-cheat, and VAC scans games rather than the Steam client, but Valve has never commented on tools like this. Use it at your own risk.
- Antivirus software may flag a DLL being loaded into another process. The source is in this repo.
- Games with Steam Input turned off get a plain Xbox controller with no paddles. With the default routing the paddles then do nothing, so pick **Keys only** for those games.
- The hook stays loaded until Steam exits. Turning the mode off or quitting paddle-keys stops it taking over newly connected controllers and releases the paddles, but a controller that's already been taken over stays an Elite 2 until you turn it off and on.
- Triggers keep the controller's 8-bit resolution, scaled to the Elite's 10-bit range.
- Only the Ultimate 2 Wireless in XInput mode is supported. To add another controller, see [docs/ADDING-CONTROLLERS.md](docs/ADDING-CONTROLLERS.md).

## Linux

Linux gets the same app and the same Steam Elite mode as Windows. Nothing needs root at runtime.

### Install

There are two ways to install.

#### Arch Linux

This packages the prebuilt release for pacman. Nothing is compiled, so you don't need Rust.

```
mkdir paddle-keys-pkg && cd paddle-keys-pkg
for f in PKGBUILD paddle-keys-bin.install; do
  curl -fsSLO https://raw.githubusercontent.com/xplodingeggo/paddle-keys/main/packaging/arch/$f
done
makepkg -si
```

`makepkg` downloads the release from GitHub and checks its checksum, and `-si` installs it with pacman along with any missing dependencies. The package contains the app, the Steam hooks, the udev rule and the menu entry. To remove it, run `sudo pacman -R paddle-keys-bin`.

#### Any distro

1. Download `paddle-keys-<version>-linux-x86_64.tar.gz` from the [latest release](../../releases/latest) and extract it.
2. Run `./install.sh` in the extracted folder.

The script installs the app to `~/.local/opt/paddle-keys` with the command at `~/.local/bin/paddle-keys`, adds a menu entry, and offers to install the udev rule. `./install.sh --uninstall` removes everything.

You can check the download against `SHA256SUMS.txt`. To build it yourself, see [Build](#build).

You'll need glibc 2.35 or newer, GTK 3 and an AppIndicator library:

| Distro | Packages |
|--------|----------|
| Arch | `gtk3 libayatana-appindicator` |
| Debian / Ubuntu | `libgtk-3-0 libayatana-appindicator3-1` |

### First run

1. Turn the controller off and on once after installing, so the udev rule applies. It must be in XInput mode.
2. Check that it's detected: run `paddle-keys --probe 5` and press the paddles. Their names should print.
3. Start the app with `paddle-keys`. The tray icon needs a StatusNotifier host, such as KDE, GNOME with the AppIndicator extension, or waybar's `tray` module.
4. To start it on login, use "Start on login" in the tray menu, which writes an XDG autostart entry. Hyprland doesn't read those, so on Hyprland add `exec-once = paddle-keys` to your config instead.

If you run the 8BitDo Ultimate Software under Wine, close it first. It uses the same channel, just as on Windows.

#### Controller access

paddle-keys needs read and write access to the pad's vendor `hidraw` node (interface 2) and to `/dev/uinput`. The udev rule `70-paddle-keys.rules` gives both to the logged-in user, and `install.sh` and the Arch package install it for you.

#### Keys on Linux

Keys are sent through a virtual keyboard named `paddle-keys` (uinput). On both X11 and Wayland, F13 to F24 often map to keysyms like `XF86Tools` rather than `F13`. Apps that read raw key codes, such as games and Steam Input, still get the right key. `wev` shows both.

### Steam Elite mode on Linux

As on Windows, Steam sees the controller as an Xbox Elite Series 2 with the paddles as P1 to P4. It's off by default.

To set it up:

1. In Steam, go to **Settings > Controller** and turn on **Enable Steam Input for Xbox controllers**. Linux doesn't need an extra driver.
2. In the tray, choose **Steam Elite mode > Enabled**, then **Install Steam hook (edits steam.sh)**. You can also run `paddle-keys --install-steam-hook`.
3. Quit Steam completely (`steam -shutdown`) and start it again. You don't need to turn the controller off and on.

To undo it, use the same tray item or run `paddle-keys --remove-steam-hook`.

Notes:

- The hook is added to the `LD_AUDIT` line in `~/.steam/steam/steam.sh`, which is also how SLSsteam is loaded. If headcrab's `INJECT_SLS` line exists, the hook goes into it; otherwise a new `export` line is added after the shebang. The original is backed up as `steam.sh.paddle-keys.bak`, and if `steam.sh` was read-only it stays read-only.
- It only changes what Steam's SDL3 sees of the 8BitDo's gamepad node. Games aren't touched.
- If a Steam update replaces `steam.sh`, the line is lost and the tray status tells you to install the hook again.
- Unlike on Windows, nothing is injected into a running Steam. If Steam was already running when you installed the hook, the tray status tells you to restart it.
- Paddle routing works the same as on Windows. See [Where the paddles go](#where-the-paddles-go).

How it works: [docs/STEAM-LINUX.md](docs/STEAM-LINUX.md).

## Tested on

- Windows 11 with an 8BitDo Ultimate 2 Wireless Controller for PC (USB `2DC8:310B`, XInput mode, device release `0x0114`).
- Arch Linux, kernel 7.3, Hyprland, with the November 2026 32-bit Steam client and headcrab/SLSsteam loaded. Tested: paddles as keys, and Steam Elite mode (paddles, buttons, sticks, triggers, guide button and rumble on Steam's test page, power-cycling, and default routing). Paddle release after paddle-keys crashes was checked using a stand-in for Steam's SDL.

That's one controller, and its firmware version is unknown. Other firmware may respond differently. If yours doesn't work, please open an issue with the output of `paddle-keys.exe --probe 10`, run from a terminal while you press each paddle.

## Troubleshooting

`paddle-keys.exe --probe 10` (on Linux, `paddle-keys --probe 10`) runs for 10 seconds, prints the button mask with the paddle names each time it changes, then exits. If nothing prints, either the controller wasn't found or another program is holding the channel.

## How it works

The controller side is documented in [docs/PROTOCOL.md](docs/PROTOCOL.md), and Steam Elite mode in [docs/STEAM.md](docs/STEAM.md). The app sends the controller one read-only command and nothing else. The diagnostic scripts used during research are in [tools/](tools/).

## Build

```
cargo build --release --workspace
```

On Windows this builds `paddle-keys.exe` and the Steam hook `paddle_keys_steam.dll`; keep them in the same folder. It needs Windows x64 and Rust 1.85 or newer (2024 edition).

On Linux the same command builds `paddle-keys` and a 64-bit hook. Steam's client is 32-bit, so you also need the 32-bit hook. Install the 32-bit toolchain first (Arch: `pacman -S lib32-rust-libs`; Debian/Ubuntu: `rustup target add i686-unknown-linux-gnu` plus `gcc-multilib`), then run:

```
cargo build --release --workspace
cargo build --release -p paddle-keys-steam --target i686-unknown-linux-gnu
```

Then either run `target/release/paddle-keys` from there, or copy the hooks next to the binary as `libpaddle_keys_steam32.so` (from `target/i686-unknown-linux-gnu/release/`) and `libpaddle_keys_steam64.so` (from `target/release/`). paddle-keys copies them into `~/.local/share/paddle-keys/`.

## License

MIT, see [LICENSE](LICENSE). The controller icon is [Lucide](https://lucide.dev)'s `gamepad-2` (ISC). Not affiliated with 8BitDo.
