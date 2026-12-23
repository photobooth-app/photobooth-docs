# Setup in the Photobooth-App

Before you start, [install the software on all nodes](./install-nodes.md) and make sure the [nodes are reachable](./troubleshooting.md) from the computer running the photobooth-app.

## Add the Camera Backend

1. In the admin center, open the camera configuration.
2. Add a backend to the list of camera backends and choose `Wigglecam` as its type.
3. Add one entry per node to `Devices`:
    - `Address`: hostname or IP address of the node
    - `Base Port`: `5550` unless you changed it

    The order matters: the first entry is device ID 0, the second is device ID 1 and so on. The list is prefilled for four nodes named `wiggle0` to `wiggle3`.

4. Choose with `Index Cam Stills` and `Index Cam Video` which node captures still photos and which one provides live preview and video.
5. In the camera settings, set `Index Backend Multicam` to the position of the Wigglecam backend in the list, counted from 0.
6. Turn on `Apply` and save the configuration.

## Take a Wigglegram

Trigger the Wigglegram action using its button on the front page. It can also be triggered by [GPIO or keyboard](../setup/configuration/actions.md), by default GPIO 12 or the key `w`.

## Calibration

::: info
Calibrating the camera array for smooth results is not documented yet.
:::
