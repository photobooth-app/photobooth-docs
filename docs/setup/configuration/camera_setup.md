# Camera Setup

A backend is the part of the app that talks to a camera. If you haven't taken a [test photo with the virtual camera](../installation.md#take-your-first-photo), try that first. It lets you check the app separately from the hardware.

Connect your camera, close other apps using it and follow the link for your model below. Once you know the device and settings, [assign the camera to its tasks](#add-and-assign-the-cameras).

| Camera                      | Backend                             | Platforms             |
| --------------------------- | ----------------------------------- | --------------------- |
| Raspberry Pi Camera Modules | [`picamera2`](#picamera2)           | Raspberry Pi          |
| DSLR                        | [`gphoto2`](#gphoto2)               | Linux, macOS          |
| DSLR                        | [`digicamcontrol`](#digicamcontrol) | Windows               |
| USB Webcams                 | [`pyav`](#webcam-pyav)              | Windows, Linux, macOS |
| USB Webcams                 | [`v4l2`](#webcam-v4l2)              | Linux                 |
| Olympus/OM System Wi-Fi     | [`olympus`](#olympus-wi-fi)         | Linux                 |
| Wigglegram camera array     | [`wigglecam`](#wigglecam)           | Windows, Linux, macOS |

For a USB webcam, start with **PyAV**. On Linux, **V4l2** also lets you switch to a higher resolution for stills. Choose one backend per webcam.

You can use one camera for all tasks or combine backends. For example, use a DSLR for still photos and a webcam for live preview and video.

## Add and assign the cameras

Open the [Admin Center](./admincenter.md) and go to **Configuration → App → Cameras**. A new installation starts with a [virtual camera](#test-with-a-virtual-camera).

1. In **Camera Backends**, add an entry for each camera. Leave **Load and start backend** on. Give it a **Description** and choose its type under **Backend Settings**.
2. Assign the cameras to their tasks:
    - **Photos** takes still images, including the individual shots of collages and animations.
    - **Video and live preview** delivers the live preview and records videos.
    - **Multicam** captures the views of a wigglegram. If you don't use wigglegrams, select the same camera as for photos.
3. Press **Save**. The app reloads its services and applies the changes right away.

For a single webcam, select its description in all three fields. For a DSLR with a separate webcam, use the DSLR for **Photos** and **Multicam**, and the webcam for **Video and live preview**. You can keep the virtual camera entry for testing. The assignment is kept if you reorder or rename the cameras.

### Check the preview and photo

Return to the [home screen](http://localhost:8000) on the booth. Wave at the camera, tap **Image**, then open the new photo in **Gallery**.

- **Demo video still playing?** Check **Video and live preview**. If only the saved photo comes from the demo, check **Photos**.
- **No preview?** Check **Enable Live Preview** and **Load and start backend**. Close any camera test program, verify the device and resolution, save and check the [logs](./admincenter.md#logs).
- **Both work?** [Choose guest buttons](./actions.md#ui-buttons) and [remove the sample effects](./actions.md#single-images).

### Camera settings

Fields that select a camera suggest the cameras that are connected. You can also type the value by hand, for example, if the camera is not connected yet.

Some settings apply to every camera type:

- **Orientation** rotates or mirrors the pictures.
- **Standby When Inactive** releases the camera if no live preview is requested for a while. It helps to avoid overheating.

And some settings on the same page apply to all captures:

- **Capture Attempts**: how often the app tries to get a picture from the camera before the job fails.
- **Countdown Camera Capture Offset**: trigger the camera this many seconds before the countdown reaches zero, to compensate for the camera's delay.
- **Audio Delay**: see [videos with sound](./mediaprocessing.md#videos).

If you need help setting up a specific camera, first search the web and then [start a new discussion on GitHub](https://github.com/photobooth-app/photobooth-app/discussions).

## Test with a virtual camera

A new installation starts with a **Virtual Camera**. Use it to test the countdown, layout and gallery before connecting hardware.

1. Under **Configuration → App → Cameras**, select the existing virtual camera or add a backend of type **Virtual Camera**.
2. Assign it to **Photos**, **Video and live preview** and **Multicam**. Save.
3. Start an image action to capture a frame from the demo video. Try a collage to check cropping and a wigglegram to check the frame sequence.

<figure>
  <img src="/assets/screenshots/admin_config_backends.png" alt="Virtual Camera tab with frame rate and emulation settings" width="400">
  <figcaption>Virtual camera settings under Backend Settings</figcaption>
</figure>

| Setting | What to test |
| --- | --- |
| **Frame Rate** | The demo defaults to 15 frames per second. Try a lower value if the preview struggles. The range is 5–30. |
| **Emulate Hires Static Still** | Use the same high-resolution photo for each still capture. This makes it easier to compare filters or measure processing time. |
| **Emulate Multicam Capture Devices** | Simulate 2–20 views, with four by default. The views come from the demo source, so this tests processing without a physical camera array. |

Before the event, reassign each task to the intended hardware and save. Check framing, focus and timing with the real cameras.

## Picamera2

Camera modules are supported using picamera2, which is based on the new libcamera stack. Autofocus camera modules are supported.
The app is tested with OEM cameras from the Raspberry Pi Foundation. Alternative modules might also work, but they are untested.

Before you start using a camera in the app, ensure the camera is working properly using the libcamera stack:

```bash
rpicam-hello
```

If the preview opens, the camera works with libcamera. The app also needs the Picamera2 Python package available in its environment.
If errors come up, fix the camera setup before using it.
Find [installation instructions](https://www.raspberrypi.com/documentation/accessories/camera.html#installing-a-raspberry-pi-camera) directly from the Raspberry Pi Foundation or the camera manufacturer.

### Set Up the Camera Module {#setup-the-camera-module}

The latest [Camera Module 3](https://www.raspberrypi.com/products/camera-module-3/) is probably the best camera module to use in the app. It supports fast autofocus and comes with a native driver in Raspberry Pi OS.

The app switches between a high-resolution camera mode for stills and a lower-resolution camera mode for video/live preview.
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

- The still capture shall be made with the highest resolution supported. The whole sensor area is used, so nothing is cropped.
- The video/live preview resolution is chosen to be 2304x1296 because the cropping is the same (0, 0). This way, the captured scene in both modes is exactly the same. The only noticeable difference is the better quality of the final images ✨

Now finish the setup:

- Add a camera backend of type **Picamera2**
- Set the **Camera Number**, usually 0. Use 1 for a second camera attached to the Pi.
- The default resolution values are already optimized for the camera module 3:
    - **Photo Resolution Width** = 4608, sensor resolution for still captures
    - **Photo Resolution Height** = 2592
    - **Video Resolution Width** = 2304, sensor resolution in video mode
    - **Video Resolution Height** = 1296
    - **Live Preview Resolution Width** = 1152, downsampled resolution for the live preview
    - **Live Preview Resolution Height** = 648
- The other settings are usually decent, but depending on your setup, you might increase the frame rates for a smoother live preview or enable **Optimized Lowlight Short Exposure**. It raises the gain before the exposure time gets longer, so moving people don't blur, at the cost of noisier images.
- [Assign the camera to its tasks](#add-and-assign-the-cameras), save and check the preview and photo.

### Other OEM and Third-Party Modules {#other-oem-third-party-modules}

In principle, every camera supported by libcamera / picamera2 would work.
The setup is the same as for the camera module 3 but with different resolutions. See the section above on listing resolutions.

All other camera modules from the Raspberry Pi ecosystem work the same way as the latest camera module 3.
They usually have lower image quality and do not have autofocus. Therefore, other camera modules are not recommended as the main camera. Consider using them only for the live preview.

Third-party camera modules usually are not natively supported by Raspberry Pi OS, so using them could be troublesome. They have not been tested.
Third-party camera modules tend to come with custom drivers which can break during system upgrades. You are on your own going this way.

## Gphoto2

The app is tested with a Canon 1100D. In general, all [gphoto2 supported cameras](http://www.gphoto.org/proj/libgphoto2/support.php) can be used.
If the camera supports live preview, a stream is created and used as the preview in the app.
If the camera does not support live preview, consider setting up the app with two backends: one for stills, the other for preview/video.
The main camera would be the DSLR to take high-quality images, while the live stream is captured from a secondary backend.
A webcam or Raspberry Pi camera module is best suited as the secondary backend.

Before you add the camera, connect it by USB, switch it on and turn off its automatic power-off. To check that Linux finds it, install the gphoto2 command and list the cameras:

```bash
sudo apt -y install gphoto2
gphoto2 --auto-detect
```

Now finish the setup:

- Add a camera backend of type **Gphoto2**
- **Camera Model** is only needed if several cameras are connected. If it is empty, the first camera found is used.
- **Frame Rate** limits how many live preview pictures are requested per second. Lower it if the log reports `Camera Not Ready`.

DSLR cameras from different manufacturers may behave differently. The parameter lists (**on Startup**, **on Standby**, **for Video** and **for Photos**) write settings to the camera when it changes its mode. Adjust them if the autofocus is slow or no preview can be generated.
If adjusting the settings doesn't resolve the issue, [create a new issue in the tracker](https://github.com/photobooth-app/photobooth-app/issues).

::: info
Linux systems automatically mount the camera on connection. This interferes with the photobooth, since the app needs exclusive access.
Check this [guide on how to disable `gvfs-gphoto2-volume-monitor`](../../help/faq.md#gphoto2-camera-found-but-no-access)
:::

If the autofocus fails, the camera can't take the picture. The app tries again, up to the configured **Capture Attempts**.

[Assign the DSLR](#add-and-assign-the-cameras) and test the preview and a still photo.

## Webcam PyAV

Add a **PyAV** backend and look under **Device Identifier** for your webcam. If it appears, skip the terminal commands and choose a supported resolution below.

If the webcam is missing, check the USB connection and camera permissions. The following optional commands list devices and formats. On Debian or Raspberry Pi OS, install missing tools with `sudo apt install usbutils v4l-utils ffmpeg`. On Windows and macOS, the diagnostic commands require `ffmpeg` on your path. Replace `/dev/video0` or `Insta360 Link 2C` with the device you found.

::: code-group

```bash [Linux]
lsusb
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 --list-formats-ext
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

- Choose the camera from the suggestions under **Device Identifier**. If you type it by hand, use the DirectShow device name on Windows, the AVFoundation device name or index on macOS, or an index or device path such as `/dev/video0` on Linux. Prefer the suggestions: device numbers can change if you plug cameras in differently.
- Set **Camera Resolution Width** and **Height** to a resolution the camera supports
- Optionally set **Preview Resolution Reduce Factor** to scale down the live preview and videos, which saves CPU

[Assign the webcam](#add-and-assign-the-cameras), save and check the preview and photo.

## Webcam V4l2

On Linux, check the USB connection (`sudo apt install usbutils` if `lsusb` is missing):

```bash
lsusb
```

`lsusb` lists the connected USB devices.

Now finish the setup:

- Add a camera backend of type **V4l2**
- Choose the camera from the suggestions under **Device Identifier**
- Set **Camera Resolution Width** and **Height** to a low resolution the camera supports. This resolution is used for the live preview and videos
- With **Switch To High Resolution For Stills** the camera changes to the **High-Res Resolution** for photos

[Assign the webcam](#add-and-assign-the-cameras), save and check the preview and photo.

## Olympus Wi-Fi

Wi-Fi-enabled Olympus (OM System) cameras are supported using the [olympus-wifi](https://github.com/joergmlpts/olympus-wifi) library (since v9.1).
The camera's live view is used as a preview, and stills are downloaded from the camera via Wi-Fi after capture.
Check the [olympus-wifi documentation](https://olympus-wifi.readthedocs.io) for cameras known to work.

The camera acts as its own Wi-Fi access point. Connect the photobooth computer to the camera's Wi-Fi network.
On a Raspberry Pi, the built-in Wi-Fi adapter is then used for the camera connection, so consider a second adapter or Ethernet if the photobooth needs network access in addition.

Now finish the setup:

- Add a camera backend of type **Olympus**
- Set the **Device IP** of the camera. The default `192.168.0.10` is the address Olympus cameras usually use.
- The live view is streamed via RTP/UDP to the local port `40000` by default. Allow the port in a firewall if one is active.
- Increase the download timeout if transferring large images via Wi-Fi is slow.

[Assign the camera](#add-and-assign-the-cameras) and test a capture over Wi-Fi.

## Wigglecam

The wigglecam backend connects to an array of camera nodes to capture [3D wigglegrams](../../wigglegramcamera/index.md).
The setup, including calibration, is described in the [wigglegram camera chapter](../../wigglegramcamera/setup-photobooth.md). The nodes need wigglecam 0.5.

## digiCamControl

::: info
This backend is deprecated. digiCamControl has not been actively maintained for a long time. We keep the backend in the app for now but will remove it once digiCamControl stops working.
:::

The app is tested with a webcam in digiCamControl. In general, all [digiCamControl supported cameras](https://digicamcontrol.com/cameras) can be used.
If the camera supports live preview, a stream is created and used as the preview in the app.
If the camera does not support live preview, consider setting up the app with two backends: one for stills, the other for preview/video.
The main camera would be the DSLR to take high-quality images, while the live stream is captured from a secondary backend.
A webcam or Raspberry Pi camera module is best suited as the secondary backend.

### Setup Photobooth-App

- Add a camera backend of type **Digicamcontrol**
- The **Base URL** `http://127.0.0.1:5513` fits if digiCamControl runs on the same computer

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
        - Webcamera support: ✔️ (if you want to test with a webcam, this is helpful)

- Main Window
    - Choose the camera to use

Restart digiCamControl after configuring it.

DSLR cameras from different manufacturers may behave differently. There are some settings that might need to be adjusted if autofocus is slow or a preview cannot be generated.
If adjusting the settings doesn't resolve the issue, [create a new issue in the tracker](https://github.com/photobooth-app/photobooth-app/issues).

After configuring the backend, [assign the camera and take a test photo](#add-and-assign-the-cameras).
