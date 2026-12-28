---
outline: [2, 3]
---

# Installation 🔧

Install [Photobooth-App](https://pypi.org/project/photobooth-app/) on the computer that will run the booth. You can try it without a camera, printer or [enclosure](https://github.com/photobooth-app/photobooth-3d).

::: info Which version am I installing?
These instructions describe **Photobooth-App 10**. The commands below install the latest stable version on [PyPI](https://pypi.org/project/photobooth-app/). If PyPI still lists 9.x as stable, the menus and camera settings differ. For a test booth, see [how to choose a v10 prerelease](./update.md#try-a-prerelease).
:::

Choose [Raspberry Pi OS](#raspberry-pi-os-trixie), [Debian or Ubuntu](#other-debian-ubuntu-systems), [Windows](#windows) or [macOS](#macos). If the app is already running, [take your first photo](#take-your-first-photo).

## Prerequisites

- [Python](https://www.python.org/) 3.11 or later. Raspberry Pi OS Trixie (Python 3.13) and Bookworm (Python 3.11) meet this requirement. Older distributions like Ubuntu 22.04 ship with Python 3.10 and require you to install a newer version of Python first.
- System: Raspberry Pi 4 or 5 recommended with the latest 64-bit OS (Raspberry Pi OS Trixie). More powerful hardware running Debian/Ubuntu or Windows works too. Raspberry Pi 3 could work but might be slow.
- Screen: A touchscreen is highly recommended. The recommended minimum resolution is 1024x600.
- Camera: You can use one or two cameras. Using two cameras lets you dedicate one camera to stills and one to live preview/video. Supported cameras:
    - DSLR via [gphoto2](http://www.gphoto.org/proj/libgphoto2/support.php) on Linux and macOS
    - DSLR via [digiCamControl](https://digicamcontrol.com/) on Windows
    - Raspberry Pi [camera modules](https://www.raspberrypi.com/documentation/accessories/camera.html) via [picamera2](https://github.com/raspberrypi/picamera2).
    - USB webcams via [linuxpy](https://github.com/tiagocoutinho/linuxpy) or PyAV/ffmpeg.
    - Wi-Fi-enabled Olympus/OM System cameras via [olympus-wifi](https://github.com/joergmlpts/olympus-wifi) on Linux.
    - A multicamera array to capture [3D wigglegrams](../wigglegramcamera/index.md).

    See the [camera setup](./configuration/camera_setup.md) for all backends and platforms.

## Raspberry Pi OS Trixie

### System Preparation

For a booth with its own screen, use 64-bit Raspberry Pi OS Trixie with the desktop. Open a terminal on the Pi and run these commands as the user who will run the booth. Use `sudo` only where shown.

#### Update System

```sh
sudo apt update
sudo apt upgrade
```

#### Install system dependencies

The following dependencies need to be installed for Raspberry Pi OS 64-bit.
Adjust the list for Debian/Ubuntu. Picamera2 is only available for Raspberry Pi.

```sh
sudo apt -y install ffmpeg libturbojpeg0 libgl1 libgphoto2-dev fonts-noto-color-emoji libportaudio2
sudo apt -y install libexif12 libgphoto2-6t64 libgphoto2-port12t64 libltdl7
sudo apt -y install python3-dev python3-venv python3-pip
sudo apt -y install chromium curl iw
```

If you use a Raspberry Pi camera module, install Picamera2 from Raspberry Pi OS before installing the app.

```sh
sudo apt -y install python3-picamera2
```

### Install using pipx

Use pipx to install the app in its own virtual environment. This also works on Linux distributions with [externally managed base environments](https://peps.python.org/pep-0668/).

Install pipx and add its applications to your path.

```sh
sudo apt -y install pipx
pipx ensurepath
```

Close and reopen the terminal so it picks up the new path. Run `pipx --version` to check the installation.

Install the app with access to system packages so it can import Picamera2 and libcamera when using a Raspberry Pi camera module.

```sh
pipx install --system-site-packages photobooth-app --pip-args='--prefer-binary'
```

### First start

Create a folder for [photos, settings and logs](../reference/datastorage.md). Run these commands together. You can use them again whenever you want to restart the app manually.

```sh
mkdir -p ~/photobooth-data
cd ~/photobooth-data && photobooth
```

Leave the terminal open and [take your first photo](#take-your-first-photo). Once that works, return here if you want to [start the booth automatically](#setup-kiosk-mode).

### Optional display and Wi-Fi settings

#### Touchscreen

Depending on which display server (X11, Wayland) and compositor (e.g. labwc) are used, you might run into touchscreen issues.
If scrolling doesn't work, consider [switching from mouse emulation back to multitouch](https://github.com/photobooth-app/photobooth-app/issues/559).

#### Wi-Fi

By default, Raspberry Pi OS has a power-save mode enabled for the Wi-Fi adapter. This causes Wi-Fi to disconnect after some time and leads to unreliable connectivity.
It's recommended to disable the power-save mode. Create the following service file (needs `sudo`):

::: code-group

```ini [/etc/systemd/system/wifi-powersave-off.service]
[Unit]
Description=Disable WiFi power save mode
After=network.target

[Service]
Type=oneshot
ExecStart=iw dev wlan0 set power_save off
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

:::

Then enable and start it:

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now wifi-powersave-off.service
```

Run `iw dev wlan0 get power_save` to check that power saving is off. If your adapter has a different name, use it in both the service file and the check.

### Setup Kiosk Mode

For kiosk mode, run the app as a service and configure the browser to open automatically at startup. The exact steps may vary with your OS version.

#### Service Setup

##### Automatic Service Setup

1. Start the app from your usual data folder. The installer records that folder in the service file.
2. Open the [Admin Center](./configuration/admincenter.md) and select **Dashboard → Server control → Install systemctl service**.
3. Confirm the installation. This enables the service for future logins. If it succeeds, skip to [starting the service](#start-stop-the-service).

##### Manual Service Setup

Before installing the service manually, check that the app starts from your data folder.
If you installed the application according to the instructions above, the template .service file will work for you.

Run `mkdir -p ~/.local/share/systemd/user`, then create the following file:

::: code-group

```ini [~/.local/share/systemd/user/photobooth-app.service] {9,10}
[Unit]
Description=photobooth-app
After=default.target

[Service]
Type=simple
Restart=always
# you might want to adjust the following lines
WorkingDirectory=%h/photobooth-data/
ExecStart=%h/.local/bin/photobooth

[Install]
WantedBy=default.target
```

:::

Now reload systemctl and enable the service:

```sh
systemctl --user daemon-reload
systemctl --user enable photobooth-app.service
```

##### Start/Stop the Service

Stop the manual copy first. Press **Ctrl+C** in the terminal running `photobooth` and wait for the prompt to return. Then start the service as the same user, without `sudo`.

```sh
systemctl --user start photobooth-app.service
```

If you want to check that the service started properly, invoke systemctl with the `status` parameter:

```sh
systemctl --user status photobooth-app.service
```

Look for `active (running)`, press **Q** to exit the status view and reopen <http://localhost:8000>. To switch back to manual startup, run `systemctl --user stop photobooth-app.service` first.

::: info
Does the app fail to start?
It could be helpful to stop the service and start the app manually.
Check the [troubleshooting guide](/help/troubleshooting.md#manually-start-the-app).
:::

#### Desktop shortcut and autostart

##### Disable Chromium translation

To prevent Chromium's translation popup from appearing in kiosk mode, create a managed policy:

```sh
sudo install -d -m 0755 /etc/chromium/policies/managed
echo '{"TranslateEnabled": false}' | sudo tee /etc/chromium/policies/managed/photobooth-translate.json > /dev/null
sudo chmod 644 /etc/chromium/policies/managed/photobooth-translate.json
```

This disables Chromium translation for all users of the browser, not the application's language selection. Restart Chromium and check `chrome://policy` to confirm that `TranslateEnabled` is set to `false`.

##### Desktop Icon

Create the following file in the specified location:

::: code-group

```ini [~/Desktop/photobooth-app.desktop] {5}
[Desktop Entry]
Terminal=false
Type=Application
Name=Photobooth-App
Exec=chromium --kiosk --password-store=basic --disable-pinch --disable-features=OverscrollHistoryNavigation --noerrdialogs --disable-infobars --no-first-run --ozone-platform=wayland --enable-features=OverlayScrollbar --start-maximized http://localhost:8000/
StartupNotify=false
```

:::

##### Autostart on system startup

The systemd service starts the app. To open the kiosk automatically at desktop login on Raspberry Pi OS Trixie, add the following command to the labwc autostart file. It waits for the app to respond before launching Chromium.

Run `mkdir -p ~/.config/labwc`. Append this line to the file below, keeping any existing commands.

::: code-group

```bash [~/.config/labwc/autostart] {1}
(until curl -s http://localhost:8000 >/dev/null; do sleep 1; done; chromium --kiosk --password-store=basic --disable-pinch --disable-features=OverscrollHistoryNavigation --noerrdialogs --disable-infobars --no-first-run --ozone-platform=wayland --enable-features=OverlayScrollbar --start-maximized http://localhost:8000/) &
```

:::

Restart the Pi and log in to the desktop. For unattended startup, enable desktop auto-login for the same user. Check that the booth opens and your test photo is still in the gallery.

## Other Debian/Ubuntu Systems

Check `python3 --version` first. On a desktop system with Python 3.11 or later, install the dependencies and pipx from your distribution:

```sh
sudo apt update
sudo apt install python3-dev python3-venv pipx ffmpeg libturbojpeg0 libgl1 libgphoto2-dev fonts-noto-color-emoji libportaudio2
pipx ensurepath
```

Reopen the terminal, run `pipx install photobooth-app --pip-args='--prefer-binary'` and follow the [Linux first start steps](#first-start). Use your existing browser and press **F11** for full screen. To start the app automatically, use the [automatic service setup](#automatic-service-setup). The Picamera2 and labwc instructions are specific to the Pi setup.

## macOS

macOS is not officially supported. The current automated test workflow skips macOS. DSLRs via gphoto2 and webcams via PyAV are available as camera backends.
There is no dedicated installation guide. Install Python 3.11 or later, [pipx](https://pipx.pypa.io/) and the system dependencies `ffmpeg`, `libgphoto2` and `jpeg-turbo` (for example using [Homebrew](https://brew.sh/)), then run `pipx install photobooth-app`. Follow the [first start steps](#first-start).

## Windows

Install [Python 3.11 or later](https://www.python.org/downloads/) with pip and the Python launcher (`py`). Open **PowerShell** and check that `py --version` reports the expected version.

### Install using pip

```powershell
py -m pip install --prefer-binary photobooth-app
```

### First start {#windows-first-start}

Create the data folder and start the app. You can reuse these commands each time you open PowerShell.

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\photobooth-data" | Out-Null
Set-Location "$HOME\photobooth-data"
py -m photobooth
```

Leave PowerShell open while the booth is running. If Windows Firewall asks about network access, allow it on private networks so phones and other devices can reach the booth.

For an event, disable sleep and the display timeout and press **F11** in the browser for full screen. There is no guide for starting the app and browser automatically on Windows yet, so start them by hand after a reboot. Try a [USB webcam](./configuration/camera_setup.md#webcam-pyav) first if you have one. The Windows DSLR backend requires [digiCamControl](./configuration/camera_setup.md#digicamcontrol), which is no longer maintained.

## Take your first photo

1. Wait for the app to finish starting. Open <http://localhost:8000> in a browser **on the booth computer**. A moving demo video is the expected preview on a new installation.
2. Tap **Image** and wait for the countdown and processing to finish. The virtual camera takes a frame from the demo video. The default action adds a sample background, frame and text.
3. Return to the home screen and open **Gallery**. Select the new photo. You can also find the finished JPEG in `photobooth-data/media/processed_full/`.
4. Open **Admin** on the home screen or go directly to the [Admin Center](http://localhost:8000/#/admin). Sign in with `0000` on a new installation. [Change the password](./configuration/admincenter.md#admin-access-at-an-event) before giving others access.

**Ready for real photos?** [Connect and assign your camera](./configuration/camera_setup.md). If you’re still experimenting, keep the virtual camera and [choose which buttons guests see](./configuration/actions.md#ui-buttons).

### Stop and restart

Closing the browser leaves the app running. For a manual start, press **Ctrl+C** in the terminal to stop it. Repeat the first start commands for [Linux or macOS](#first-start) or [Windows](#windows-first-start) to start it again. If the gallery or settings look empty, check the `working directory` printed at startup before changing anything.

### If the booth doesn’t open

- **Command not found** on Linux? [Check the installation path](../help/faq.md#photobooth-command-not-found).
- **Browser can’t connect?** Check the terminal for errors and [test the connection locally](../help/faq.md#photobooth-app-website-not-available). On a second device, replace `localhost` with the booth’s IP address.
- **Address already in use?** [Check for a running service](../help/troubleshooting.md#bind-error-during-app-startup) before launching another copy.
