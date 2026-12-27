# Commander

The commander plugin lets you bind

- HTTP calls and
- local commands

to events.

## Available Events

| Event            | Triggers                                                                                                                                           |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| init             | Once during app initialization.                                                                                                                    |
| start            | When the services are started/restarted. Also triggered when config changes are applied; init is not.                                              |
| stop             | When the services are stopped/restarted. Also triggered when config changes are applied.                                                           |
| counting         | When the countdown for a capture starts.                                                                                                                   |
| capture          | Just before any capture.                                                                                                                           |
| capture_still    | Just before still captures.                                                                                                                        |
| capture_multicam | Just before multicam captures.                                                                                                                     |
| capture_video    | Just before video captures.                                                                                                                        |
| captured         | Just after any capture has been taken.                                                                                                             |
| finished         | When the overall job is finished. For example, when multiple stills are collected for a collage, finished will trigger once all captures are taken. |

## Configuration

The configuration is highly specific to your individual setup. Here is an example of a Shelly device accessible via HTTP.

### Using the presented mediaitem

Command and HTTP parameter values support the `{filepath}` placeholder. It expands to the absolute path of the presented, processed media item for the `finished` event; for other events, it is an empty string. For example, to print presented images or collages with a configured system print command, add a command task for `finished` and set its command to:

```shell
lp "{filepath}"
```

Use the task's media item type filter to select which media types should be printed. The `{event}` and `{mediaitem_type}` placeholders are also available.

<figure>
  <img alt="HTTP command to switch the relay on" src="./assets/commander_video_on.png" width="400">
  <figcaption>Example using an external HTTP device to turn on a relay when a video is captured</figcaption>
</figure>

<figure>
  <img alt="HTTP command to switch the relay off" src="./assets/commander_video_off.png" width="400">
  <figcaption>Example using an external HTTP device to turn off the relay after the video has been captured</figcaption>
</figure>
