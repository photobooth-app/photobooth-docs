# Setup in the Photobooth-App

Before you start, [install the software on all nodes](./install-nodes.md) and make sure the [nodes are reachable](./troubleshooting.md) from the computer running the photobooth-app.

## Add the Camera Backend

1. In the admin center, go to **Configuration → App → Cameras**.
2. Add an entry to **Camera Backends** and choose **Wigglecam** under **Backend Settings**.
3. Add one entry per node to **Devices**:
    - **Address**: hostname or IP address of the node
    - **Base Port**: `5550` unless you changed it

    The order matters: the first entry is device ID 0, the second is device ID 1 and so on. The list is prefilled for four nodes named `wiggle0` to `wiggle3`.

4. Use **Photo Camera Node** and **Video Camera Node** to choose which node captures still photos and which one provides live preview and video.
5. Select the Wigglecam backend for **Multicam**. If you want the array to take your photos or deliver the live preview too, select it for **Photos** or **Video and live preview** as well.
6. **Save** the configuration.

## Calibration

Even cameras of the same model differ slightly in optics and alignment. A calibration aligns them, which makes the wigglegrams smooth.

![Wigglegram without calibration](./assets/wigglegram-example-charuco-not-calibrated.webp){ width="300" }
![Wigglegram with calibration](./assets/wigglegram-example-charuco-calibrated.webp){ width="300" }

Open **Multicamera** in the admin center and follow the steps:

1. **Set your calibration target**: you need a ChArUco board. Generate one with the button, print it and mount it on something rigid and flat. Enter the dimensions of the printed board.
2. **Preflight check**: check that all nodes show a picture and are in the right order.
3. **Capture images**: place the board near the center of the picture, about 2 m from the camera array, well lit and in focus, and press **Capture**. Don't move the board during the capture. Remove pictures that don't look good.
4. **Calculate** the calibration data. It is saved and the services are reloaded.
5. **Confirm the result**: capture a wigglegram. If it doesn't look good, start over.

Calibrate again after you move or replace a camera, change the nodes or change the orientation of the cameras. **Delete calibration data** removes the calibration.

::: warning
The calibration is not applied to cameras with an orientation of 90° or 270°. The result shown in the last step is only reliable at 0°.
:::

## Take a Wigglegram

Trigger the Wigglegram action using its button on the front page. It can also be triggered by [GPIO or keyboard](../setup/configuration/actions.md#triggers), by default GPIO 12 or the key `w`.
