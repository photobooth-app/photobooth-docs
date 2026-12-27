# Build the Camera Array

<figure>
  <img alt="Raspberry Pi Zero camera network overview" src="./assets/camera-array-pi-zeros-network-overview.webp" width="400">
  <figcaption>Interior of the photobooth. 4 cameras are used in the reference design, but the number of cameras is not limited.</figcaption>
</figure>

<figure>
  <img alt="Network connections for individual cameras" src="./assets/camera-array-pi-zeros-network-detail.webp" width="400">
  <figcaption>Camera array with 4 Raspberry Pi Camera Module 3 units, each connected to a Pi Zero 2W. The Pi Zeros are connected to Ethernet using USB-Ethernet adapters.</figcaption>
</figure>

## Prepare Components

To capture wigglegrams, you need a camera array. There is a 3D-printed reference design that gives you a starting point.
Download the [Wigglecam box design files](../3dprintedphotobooth/designs/2026_10inch_wigglecam/index.md).

### Bill of Materials (BOM)

The following items should cover most of the parts needed. You might need additional screws or other minor parts not mentioned here. We do not describe how to power the hardware because power requirements usually depend on your setup.

::: info

The wigglecam is a new feature and subject to change. You can help improve it by providing feedback, suggesting updates to the documentation or proposing better network setups.
:::

#### Per System

- 1x Network Switch with at least 5 ports
- 1x Ethernet cable
- 1x Raspberry Pi 4/5 running the app

#### Per Node

Multiply the quantities below by the number of cameras in your array. The standard design uses 4 nodes.

- 1x Raspberry Pi Zero 2W
- 1x Raspberry Pi Camera Module 3 (other cameras should work also, but use original modules)
- 1x CSI cable ~15cm
- 1x Micro-USB Ethernet Adapter
- 1x Ethernet cable

#### Camera Array

- 1x set of 3D-printed parts

## Assembly

![wigglecam nodes wiring diagram](./assets/camera-array-wiring.webp)

## Network Setup

The nodes and the system with the app need to be able to talk reliably with each other. The [playbook that installs the node software](./install-nodes.md) disables Wi-Fi on the nodes, so connect them via Ethernet.

Please note that the nodes should be able to access the internet later so they can receive updated software. It is recommended to use a router in the photobooth during events. If the router also provides internet access, you can use it to update the software when needed.
If not, you can disconnect the photobooth router and connect the photobooth network to your home router for updates.

![wigglecam nodes network diagram](./assets/camera-array-network.webp)
