# Camera Setup

The photobooth-app supports many camera types utilizing different backends:

| Camera                      | Backend                                                    | Platforms           |
| --------------------------- | ---------------------------------------------------------- | ------------------- |
| Raspberry Pi Camera Modules | `picamera2`                                                | Raspberry Pi        |
| DSLR                        | `gphoto2`                                                  | Linux, Mac          |
| DSLR                        | `digicamcontrol` (deprecated, digicamcontrol unmaintained) | Windows             |
| USB Webcams                 | `pyav`                                                     | Windows, Linux, Mac |
| USB Webcams                 | `v4l2`                                                     | Linux               |
| Olympus/OM System Wi-Fi     | `olympus`                                                  | Linux               |
| Wigglegram camera array     | `wigglecam`                                                | Windows, Linux, Mac |

Multiple backends can be used simultaneously. For example, the first backend is used for high quality still images,
the second backend is used to stream video preview only.

If you need help setting up a specific camera, first research the web, then [start a new discussion on GitHub](https://github.com/photobooth-app/photobooth-app/discussions).

## Picamera2

Camera modules are supported using picamera2 based on the new libcamera stack. Autofocus camera modules are supported.
The app is tested with OEM cameras from the Raspberry Pi foundation. Alternative modules might also work, but they are untested.

Before you start using a camera in the photobooth-app, ensure the camera is working properly using the libcamera stack:

```bash
rpicam-hello
```

If it opens the camera properly, the photobooth-app can use it too.
If errors come up, fix the camera setup before using it.
Find [installation instructions](https://www.raspberrypi.com/documentation/accessories/camera.html#installing-a-raspberry-pi-camera) directly at the Raspberry Pi foundation or the camera manufacturer.

### Setup the Camera Module

The latest [Camera Module 3](https://www.raspberrypi.com/products/camera-module-3/) is probably the best camera module to use in the photobooth-app. It supports fast autofocus and comes with native driver in the Raspberry Pi OS.

The photobooth-app switches between a high resolution camera mode for stills and a lower resolution camera mode for video/live preview.
Time to find out which resolutions to use! Run the following command in a terminal:

```bash
rpicam-hello --list-cameras
```

::: code-group

```text [Raspberry Pi Camera Module 3 (imx708)] {4-5}
pi@photobooth:~ $ rpicam-hello --list-cameras
0 : imx708 [4608x2592] (/base/soc/i2c0mux/i2c@1/imx708@1a)
    Modes: 'SRGGB10_CSI2P' : 1536x864 [120.13 fps - (0, 0)/4608x2592 crop]
                             2304x1296 [56.03 fps - (0, 0)/4608x2592 crop]
                             4608x2592 [14.35 fps - (0, 0)/4608x2592 crop]
```

:::

In this case, the last two modes have suitable resolutions:

- The still capture shall be made with the highest resolution supported. The whole sensor area is used, nothing is cropped.
- The video/live preview resolution is chosen to be 2304x1296 because the cropping is the same (0, 0). This way, the captured scene in both modes is exactly the same, nobody will notice that the camera changed its mode - except better quality in final images ✨

Now finish the setup:

- Set the `backend type` to Picamera2
- Set the `camera num`, usually 0. 1 if you have a second camera attached to the Pi.
- The default resolution values are optimized for the camera module 3, already. It's the following values:
    - `Capture Cam Resolution Width` = 4608, sensor resolution set for still capture mode
    - `Capture Cam Resolution Height` = 2592
    - `Preview Cam Resolution Width` = 2304, sensor resolution set in video mode
    - `Preview Cam Resolution Height` = 1296
    - `Liveview Resolution Width` = 1152, downsampled resolution for livestreams
    - `Liveview Resolution Height` = 648
- The other settings are usually decent, but depending on your setup you might increase framerates to achieve a smoother live preview or enable low-light optimization. In low-light mode, the analogue gain is further increased to reduce motion blur at the cost of noisier images.
- Restart the photobooth-app

### Other OEM- / third party-modules

In principle every camera supported by libcamera / picamera2 would work.
The setup is the same as for the camera module 3 but with different resolutions. See the section above on listing resolutions.

All other camera modules from the Raspberry Pi ecosystem work the same way as the latest camera module 3.
They usually have a lower image quality and do not have autofocus. Therefore other camera modules are not recommended as the main camera. Consider using them only for the live preview.

Third-party camera modules usually are not natively supported by Raspberry Pi OS, so using them could be troublesome and it's untested.
Third-party camera modules tend to come with custom drivers which can break during system upgrades. You are on your own going this way.

## Gphoto2

The app is tested with a Canon 1100D. In general all [gphoto2 supported cameras](http://www.gphoto.org/proj/libgphoto2/support.php) can be used.
If the camera supports live preview, a stream is created and used as the preview in the app.
If the camera does not support live preview, consider setting up the app with two backends: one for stills, the other for preview/video.
The main camera would be the DSLR to take high-quality images, while the live stream is captured from a secondary backend.
A webcam or Raspberry Pi camera module is best suited as the secondary backend.

Now finish the setup:

- Set the backend to Gphoto2

DSLR cameras of different manufacturers may behave differently. There are some settings that might need to be adjusted if autofocus is slow or preview cannot be generated.
Tinker with available settings until it works properly. If you run into trouble, [create a new issue in the tracker](https://github.com/photobooth-app/photobooth-app/issues).

::: info
Linux systems automatically mount the camera on connection. This interferes with the photobooth, since the app needs exclusive access.
Check this [guide on how to disable `gvfs-gphoto2-volume-monitor`](../../help/faq.md#gphoto2-camera-found-but-no-access)
:::

## Webcam PyAV

To find which devices are available on your system, check the output of the following commands.
Ensure the camera is recognized on the USB hub using `lsusb`.
Check the devices and get more information about them; here `/dev/video0` is the device endpoint.
To set up the backend you need the device path on Linux and the device name on Windows.

::: code-group

```bash [Linux]
lsusb
v4l2-ctl --list-devices
v4l2-ctl -D -d /dev/video0 --list-formats
ffmpeg -hide_banner -f v4l2 -list_formats all -i /dev/video0
```

```bash [Windows]

ffmpeg -hide_banner -f dshow -list_devices true -i dummy
ffmpeg -hide_banner -f dshow -list_options true -i "video=Insta360 Link 2C"
```

```bash [Mac]

ffmpeg -hide_banner -f avfoundation -list_devices true -i ""

```

:::

Now finish the setup:

- Set the backend to WebcamPyav
- Set the device identifier, there should be a dropdown to choose from
- The identifier is the device name (Windows) or index (Linux, Mac)
- Change the resolution to a supported resolution

## Webcam V4l2

Ensure the camera is recognized on the USB hub:

```bash
lsusb
```

`lsusb` lists the connected USB devices. Pick the camera from the dropdown in the app.

Now finish the setup:

- Set the backend to WebcamV4l
- Set the camera identifier, there should be a dropdown to choose from
- Change the resolution to a supported resolution

## Olympus Wi-Fi

Wi-Fi enabled Olympus (OM System) cameras are supported using the [olympus-wifi](https://github.com/joergmlpts/olympus-wifi) library (since v9.1).
The camera's live view is used as preview and stills are downloaded from the camera via Wi-Fi after capture.
Check the [olympus-wifi documentation](https://olympus-wifi.readthedocs.io) for cameras known to work.

The camera acts as its own Wi-Fi access point. Connect the photobooth computer to the camera's Wi-Fi network.
On a Raspberry Pi the built-in Wi-Fi adapter is then used for the camera connection, so consider a second adapter or Ethernet if the photobooth needs network access in addition.

Now finish the setup:

- Set the backend to Olympus
- Set the device IP of the camera. The default `192.168.0.10` is the address Olympus cameras usually use.
- The live view is streamed via RTP/UDP to the local port `40000` by default. Allow the port in a firewall if one is active.
- Increase the download timeout if transferring large images via Wi-Fi is slow.

## Wigglecam

The wigglecam backend connects to an array of camera nodes to capture [3D wigglegrams](../../wigglegramcamera/index.md).
The setup is described in the [wigglegram camera chapter](../../wigglegramcamera/setup-photobooth.md).

## digiCamControl

::: info
This backend is deprecated. digiCamControl has not been actively maintained for a long time. We keep the backend in the app for now but will remove it once digiCamControl stops working.
:::

The app is tested with a webcam in digiCamControl. In general all [digiCamControl supported cameras](https://digicamcontrol.com/cameras) can be used.
If the camera supports live preview, a stream is created and used as the preview in the app.
If the camera does not support live preview, consider setting up the app with two backends: one for stills, the other for preview/video.
The main camera would be the DSLR to take high-quality images, while the live stream is captured from a secondary backend.
A webcam or Raspberry Pi camera module is best suited as the secondary backend.

### Setup Photobooth-App

- Set the main backend to digiCamControl

### Setup digiCamControl

The following configuration is mandatory. There may be additional settings needed for your specific setup/camera.

- Settings
    - General
        - Main window: Default
        - Minimize to tray icon: ✔️
        - Start minimized: ✔️
        - Start when Windows starts: ✔️
        - Start new session on startup: ✔️
    - Webserver
        - Use web server: ✔️
        - Allow interaction via webserver: ✔️
        - Allow public access: ✔️
    - Devices
        - Set according to your setup
    - Advanced
        - Hide tray bar notifications: ✔️
        - Webcamera support: ✔️ (if you want to test with a webcam this is helpful)

- Main Window
    - Choose the camera to use

Restart digiCamControl after configuring it.

DSLR cameras of different manufacturers may behave differently. There are some settings that might need to be adjusted if autofocus is slow or preview cannot be generated.
Tinker with available settings until it works properly. If you run into trouble, [create a new issue in the tracker](https://github.com/photobooth-app/photobooth-app/issues).
