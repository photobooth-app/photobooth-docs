# FAQ

## Photobooth app website not available

Open <http://localhost:8000> on the photobooth first. The app listens on port `8000` by default.

- **The page opens locally.** On another device, connect to the same network and replace `localhost` with the photobooth's hostname or IP address. If the page still doesn't open, check the network connection.
- **The page doesn't open locally.** The app may have stopped or failed to start. [Start it by hand](./troubleshooting.md#manually-start-the-app) and read the messages in the terminal.
- **Only other devices can't connect to a Windows booth.** Check that Windows Firewall allows Python on your network.

## Photobooth command not found

If you installed the app with pipx, run the following command, then close and reopen the terminal:

```sh
pipx ensurepath
```

On Windows, start the app with `py -m photobooth` instead.

If you installed with pip on Linux and see a warning like the following during pip installation and photobooth doesn't start, check the PATH variable:

```text
The script `photobooth` is installed in '/home/pi/.local/bin' which is not on PATH.
Consider adding this directory to PATH.
```

If your `~/.profile` contains the following, that is fine; you might only need to log in again, because `~/.local/bin` does not exist on a new system.

::: code-group

```sh [~/.profile]
# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/.local/bin" ] ; then
    PATH="$HOME/.local/bin:$PATH"
fi
```

:::

## Gphoto2 camera found but no access

On a fresh Linux installation, there might be services running to detect cameras and allow for easy file transfer.
For the photobooth, these services need to be disabled because the application needs access to the camera.

If you find errors like these in the log, read on.

```text
[    INFO] found camera - 0:  usb:001,009  Canon EOS 1100D (gphoto2.py:303)
[    INFO] (gp_libusb1_open [libusb1.c:437]) 'libusb_claim_interface (port->pl->dh, port->settings.usb.interface)' failed: Resource busy (-6) (port_log.py:89)
[    INFO] (gp_port_set_error [gphoto2-port.c:1190]) Could not claim interface 0 (Success). Make sure no other program (gvfs-gphoto2-volume-monitor) or kernel module (such as sdc2xx, stv680, spca50x) is using the device and you have read/write access to the device. (port_log.py:89)
[CRITICAL] camera failed to initialize. no power? no connection? (gphoto2.py:100)
[   ERROR] [-53] Could not claim the USB device (gphoto2.py:101)
[    INFO] (gp_libusb1_open [libusb1.c:437]) 'libusb_claim_interface (port->pl->dh, port->settings.usb.interface)' failed: Resource busy (-6) (port_log.py:89)
[    INFO] (gp_port_set_error [gphoto2-port.c:1190]) Could not claim interface 0 (Success). Make sure no other program (gvfs-gphoto2-volume-monitor) or kernel module (such as sdc2xx, stv680, spca50x) is using the device and you have read/write access to the device. (port_log.py:89)
```

Check for running processes:

```bash
$ ps ax | grep gphoto2
1074 ?        Ssl    0:00 /usr/libexec/gvfs-gphoto2-volume-monitor
2785 ?        Sl     0:00 /usr/libexec/gvfsd-gphoto2 --spawner :1.7 /org/gtk/gvfs/exec_spaw/2
```

To disable the monitoring services, execute the following commands:

```sh
systemctl --user stop gvfs-gphoto2-volume-monitor
systemctl --user disable gvfs-gphoto2-volume-monitor
systemctl --user mask gvfs-gphoto2-volume-monitor.service

# after a reboot, the gvfs-gphoto2-volume-monitor will be enabled automatically again :(
# permanently disable:
sudo chmod -x /usr/lib/gvfs/gvfs-gphoto2-volume-monitor

reboot
```

After a restart, these processes should no longer be running:

```bash
$ ps ax | grep gphoto2
# nothing to see here...
```

Additional references:

- <https://github.com/gphoto/gphoto2/issues/181>

## Error Failed building wheel for component

```text
ERROR: Failed building wheel for cmake
      Failed to build cmake
      ERROR: Could not build wheels for cmake, which is required to install pyproject.toml-based projects
```

A cmake error can come up during pip installation if not all prerequisites are met.

- Make sure you meet the prerequisites.
- OpenCV-python fails during installation on 32-bit Raspberry Pi OS. Use the 64-bit version.

[Check discussions for further help!](https://github.com/photobooth-app/photobooth-app/discussions)

## Two webcams at the same time fail

It's possible to use two webcams at the same time (one for stills, one for the livestream). USB cameras can put a lot of load on the USB host, and bandwidth might not be sufficient. Use two different USB hosts (for example 2.0 and 3.0) if one of the cameras fails to open or delivers errors.

## Wi-Fi connection issues (Raspberry Pi)

If you have issues with the Wi-Fi connection on a Raspberry Pi, it might be due to the power management settings of the Wi-Fi adapter.
[Disable the power-save mode as described in the installation guide](../setup/installation.md#wi-fi).

Check that power saving is off. If your adapter has a different name, replace `wlan0`.

```bash
iw dev wlan0 get power_save
```
