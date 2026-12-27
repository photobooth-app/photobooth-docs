---
outline: [2, 3]
---

# Installation 🔧

[![current release](https://img.shields.io/pypi/v/photobooth-app)](https://pypi.org/project/photobooth-app/)

The application is available as a [PyPI package](https://pypi.org/project/photobooth-app/). Follow this guide to install it.

Still need a box? [Check out the 3D-printed photobooth box!](https://github.com/photobooth-app/photobooth-3d)

Let's go...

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

On a fresh 64-bit Raspberry Pi OS Trixie system, run the following commands:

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
sudo apt -y install chromium
```

If you use a Raspberry Pi camera module, install Picamera2 from Raspberry Pi OS before installing the app.

```sh
sudo apt -y install python3-picamera2
```

#### Tweak system settings

##### Touchscreen

Depending on which display server (X11, Wayland) and compositor (e.g. labwc) are used, you might run into touchscreen issues.
If scrolling doesn't work, consider [switching from mouse emulation back to multitouch](https://github.com/photobooth-app/photobooth-app/issues/559).

##### Wi-Fi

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

Afterwards, confirm that power management is `off` in the `iwconfig` output for the Wi-Fi adapter.

### Install using pipx

Use pipx to install the app in its own virtual environment. This also works on Linux distributions with [externally managed base environments](https://peps.python.org/pep-0668/).

Install pipx and add its applications to your path.

```sh
sudo apt -y install pipx
pipx ensurepath
```

Now check if you can run pipx. If not, you may need to log out and log back in or reboot.

```sh
pipx
```

Install the app with access to system packages so it can import Picamera2 and libcamera when using a Raspberry Pi camera module.

```sh
pipx install --system-site-packages photobooth-app --pip-args='--prefer-binary'
```

### First start

#### Create data folder

Create a dedicated data folder for the app.
The app stores photos, logs and settings here.

```sh
mkdir ~/photobooth-data && cd ~/photobooth-data
```

#### Start the app

Start the app from the data folder. Use the same folder every time so the app can find your photos and settings.

```sh
photobooth
```

Open <http://localhost:8000> on the photobooth.
The app starts with a virtual camera that generates images and streams a demo video.
Next, [set up your cameras](./configuration/camera_setup.md).

::: info
Having trouble accessing the website or seeing error messages during installation and application launch? Check the [troubleshooting guide](../help/troubleshooting.md).
:::

### Setup Kiosk Mode

For kiosk mode, run the app as a service and configure the browser to open automatically at startup. The exact steps may vary with your OS version.

#### Service Setup

##### Automatic Service Setup

1. Start the app on Linux.
2. Go to **Admin Center → Dashboard → Server Control → Install Service**.
3. Confirm the installation. If it fails, follow the manual steps below.

##### Manual Service Setup

Before installing the service manually, check that the app starts from your data folder.
If you installed the application according to the instructions above, the template .service file will work for you.

Create the following file in the specified location:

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

Whether you installed the service automatically or manually, you can start it as follows.

```sh
systemctl --user start photobooth-app.service
```

If you want to check that the service started properly, invoke systemctl with the `status` parameter:

```sh
systemctl --user status photobooth-app.service
```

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

Create the file below if it does not exist yet:

::: code-group

```bash [~/.config/labwc/autostart] {1}
until curl -s http://localhost:8000 >/dev/null; do sleep 1; done; chromium --kiosk --password-store=basic --disable-pinch --disable-features=OverscrollHistoryNavigation --noerrdialogs --disable-infobars --no-first-run --ozone-platform=wayland --enable-features=OverlayScrollbar --start-maximized http://localhost:8000/
```

:::

## Other Debian/Ubuntu Systems

There is no dedicated installation guide.
The process should be similar to installation on a Raspberry Pi, so please use the Pi installation method as a reference.

## macOS

macOS is not officially supported. The current automated test workflow skips macOS. DSLRs via gphoto2 and webcams via PyAV are available as camera backends.
There is no dedicated installation guide. Install Python 3.11 or later, [pipx](https://pipx.pypa.io/) and the system dependencies `ffmpeg`, `libgphoto2` and `jpeg-turbo` (for example using [Homebrew](https://brew.sh/)), then install the app using pipx as described for the Raspberry Pi.

## Windows

Install Python including the development headers (tick the box during the installation).

::: note
digiCamControl is integrated to support DSLR cameras on Windows. It is no longer maintained,
so if it stops working, the backend will be removed from the app. Until then, you can keep using it, but it will not receive new features.

Of course, you can use webcams on Windows at any time.
:::

### System Preparation

- Ensure the system has standby disabled and the monitor is not turned off.
- Consider using [autologin to the Windows desktop](https://learn.microsoft.com/en-us/sysinternals/downloads/autologon).

#### Install system dependencies

To use the photobooth, first install the following system dependencies:

- [Latest stable Python](https://www.python.org/downloads/). Please use the link; the Microsoft Store version is not recommended.
- That's it ✔️

### Install using pip

On Windows, using a global installation is most convenient. The global installation is described below. Of course, you can install the app using pipx or venvs on Windows also.

```sh
pip install --prefer-binary photobooth-app
```

### First start

#### Create data folder

Create a dedicated data folder for the app.
The app stores photos, logs and settings here.

```sh
mkdir ~/photobooth-data && cd ~/photobooth-data
```

#### Start the app

Start the app from the data folder. Use the same folder every time so the app can find your photos and settings.

```sh
photobooth
```

Open <http://localhost:8000> on the photobooth.
The app starts with a virtual camera that generates images and streams a demo video.
Next, [set up your cameras](./configuration/camera_setup.md).

::: info
Having trouble accessing the website or seeing error messages during installation and application launch? Check the [troubleshooting guide](../help/troubleshooting.md).
:::

### Setup Kiosk Mode

There is no dedicated guide for setting up kiosk mode on Windows yet.
