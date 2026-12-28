# GPIO Lights

Use **GPIO Lights** to switch a light on while guests pose and off after the shot. Each light has its own output pin, polarity and list of events. For animated LED effects, see [WLED](wled.md).

## Set up a light

1. Open **Admin Center → Configuration → GPIO Lights**. The plugin is off by default.
2. Under **Lights**, edit the existing entry or add one per output. Give each light a **Description** and a distinct **GPIO Pin** using BCM numbering. The example entry uses GPIO 2. Check the [pin assignments](../configuration/gpio.md#default-pins) for buttons and other hardware before choosing a pin.
3. Match **Active High** to the light controller's input. Turn it on for a controller that activates at a high level. Leave it off for one that activates at a low level.
4. Choose **Events** for each light, turn on the plugin's **Enabled** switch and save.
5. Take a single photo to check the timing. Then test a collage to see what happens between shots.

To skip one light, turn off **Enable** for that entry and save. The plugin keeps the settings but leaves that pin unused. Other enabled lights continue to respond to events. To stop all lights, turn off the plugin's **Enabled** switch and save.

## Choose when the lights switch

| Event                | When it runs                                                  |
| -------------------- | ------------------------------------------------------------- |
| `on@start`           | When the plugin starts, including after a service reload      |
| `on@countdown_start` | At the beginning of each countdown                            |
| `off@after_capture`  | When the app leaves the capture step, including between shots |
| `off@after_finished` | When the whole job reaches the finished state                 |

For a two-shot collage, choose the event pair that matches the effect you want.

| Light     | First countdown and shot | Between shots | Second countdown and shot | Processing | Finished |
| --------- | ------------------------ | ------------- | ------------------------- | ---------- | -------- |
| Per shot  | On                       | Off           | On                        | Off        | Off      |
| Whole job | On                       | On            | On                        | On         | Off      |

- **Per shot** uses the default pair `on@countdown_start` and `off@after_capture`.
- **Whole job** uses `on@countdown_start` and `off@after_finished`. Remove `off@after_capture` from this entry so the light stays on between shots.

For a separate background light, use `on@start` as its only event. The plugin switches outputs off when it stops.
