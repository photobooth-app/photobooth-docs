# GPIO

The photobooth supports Raspberry Pi GPIO to trigger actions.

GPIO buttons are off on a new installation. [Wire your buttons](#raspberry-pi-gpio-wiring), then [turn on the bindings](#configure).

## Default Pins

| Action                      | GPIO | Trigger on |
| --------------------------- | ---- | ---------- |
| **Capture actions**         |      |            |
| Image                       | 27   | press      |
| Collage                     | 22   | press      |
| Animation                   | 24   | press      |
| Video                       | 25   | press      |
| Wigglegram                  | 12   | press      |
| **Job control**             |      |            |
| Confirm / continue          | 27   | press      |
| Reject capture              | 22   | press      |
| Abort job                   | 20   | press      |
| **Share actions**           |      |            |
| Print most recent image     | 23   | press      |
| **System**                  |      |            |
| Shut down the host          | 17   | long press |
| Reboot the host             | 18   | long press |

Job control pins are active while a job is running, so they can share a pin with a capture action. Shutdown and reboot need a pin of their own and a long press of two seconds. If a short and a long press are assigned to the same pin, the short press fires on release.

Further pins:

- Lights controlled by the [GPIO Lights plugin](../plugins/gpio-lights.md), default GPIO 2. Enable it under **Configuration → GPIO Lights**.
- Reserved [when using a UPS, controlled by dtoverlays](../../extras/ups.md):
    - Power loss detection, depending on the setup, usually GPIO 6
    - Cut power to the UPS, depending on the setup, usually GPIO 26

Internally, the gpiozero Python library is used.

## Raspberry Pi GPIO wiring

To use the hardware triggers, wire a normally open button from GND to the designated GPIO (active low). The app enables the Raspberry Pi's internal pull-up resistors if not otherwise noted.
Example: To shut down the host, connect a button switch to GND and GPIO 17.

<figure>
  <img src="../../assets/GPIO-Pinout-Diagram-2.png" alt="Raspberry Pi header showing GPIO numbers and ground pins">
  <figcaption>GPIO pinout from the <a href="https://www.raspberrypi.com/documentation/computers/raspberry-pi.html">Raspberry Pi documentation</a>.</figcaption>
</figure>

## Configure

In the Admin Center, go to **Configuration → App → Triggers**, turn on **Enable GPIO bindings** and adjust the list of bindings to your wiring. Pins are given as BCM numbers. The editor warns about conflicting assignments.
