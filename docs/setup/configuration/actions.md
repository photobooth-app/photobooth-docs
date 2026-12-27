# Actions and Triggers

The photobooth-app offers different capture modes:

- Single images,
- Collages,
- Animations,
- Videos and
- Multicamera 3D wigglegrams.

The configuration has two parts:

- **Actions** define _what_ happens: how many pictures are taken, the countdown and the post-processing.
- **Triggers** define _how_ an action is started: a button on the screen, a key or a GPIO pin.

In addition, every action can be started via the [REST API](../../reference/api.md).

## Actions

Configure actions in the admin center under **Configuration → App → Actions**. You can have several actions of each type, for example, two collages with different frames. Every action has a name and a unique ID, which you can copy in the editor.

A new action has no trigger yet. Add a [trigger](#triggers) for it. Otherwise, users can't start it.

### Single Images

A single image is a still photo captured in one shot.

You can modify the image. For example, add a new frame on top of the image and some custom text like in the example below.
Also, the background can be removed using an AI algorithm and replaced with an image.

![image demo](../../assets/mediaprocessing/image_demo.jpg)

### Collages

Collages are compiled from several images. These can be a mix of captured images from the camera and predefined images.
You can modify each capture. For example, remove the background and fill it with a solid color before merging it into the collage.
Here is an example of a collage with two captures (left/right) and a predefined image in the center.

![collage demo](../../assets/mediaprocessing/collage_demo.jpg)

### Animations

Animations are burst captures of several images, replayed like a GIF. It's also possible to use predefined images that are embedded in every animation instead of a capture. You can apply a frame and add texts to the final image as well as color filters.

### Videos

Videos are recorded with the camera that delivers the live preview, with [sound](./mediaprocessing.md#videos) if you like. You can also turn them into boomerang videos.

### Multicamera 3D Wigglegrams

![wigglegram taken with the photobooth-app, example](../../wigglegramcamera/assets/wigglegram-demo1.webp)

This unique feature captures a scene from multiple cameras at the same time. The result is a wigglegram. See the [separate section for more details](../../wigglegramcamera/index.md).

## Triggers

All triggers are configured in one place: **Configuration → App → Triggers**. Each trigger points to an action. An action can have several triggers. Besides capture actions, triggers can also start [share and print actions](./share_print.md).

The default configuration already contains triggers for the default actions.

<figure>
  <img data-zoomable src="/assets/screenshots/admin_config_triggers.png" width="500">
  <figcaption>Triggers in the configuration</figcaption>
</figure>

### UI buttons

Buttons for capture actions appear on the home screen, and buttons for share actions appear in the gallery. Both follow the order of the list. Give each button a title, an icon or both. The icon can be any [Material icon](https://fonts.google.com/icons) name. A button can have its own color.

### Keyboard shortcuts

Turn on **Enable keyboard shortcuts**, then add a shortcut with the action and the key. The key is the case-sensitive value the browser reports, for example, `i`, `Enter` or a single space. The keys are read by the browser, so the app's page needs to be open on the device the keyboard is connected to.

Share actions started by a key use the latest media item and the default parameters without a dialog.

The following default keys take effect once shortcuts are enabled:

| Action       | Key |
| ------------ | --- |
| Image        | `i` |
| Collage      | `c` |
| Animation    | `g` |
| Video        | `v` |
| Wigglegram   | `w` |
| Direct Print | `p` |

### GPIO

Turn on **Enable GPIO bindings**, then add a binding with the action, the pin and the moment it triggers: on press, on release or after a long press. [See the GPIO section for the default pins and how to wire the buttons](./gpio.md).

## Operate the app with few buttons

Turn on **Keyboard Navigation Enabled** under **Configuration → App → User Interface** to use the start page, gallery, slideshow and dialogs with the arrow keys and Enter. Left, right and Enter are enough, for example, on a booth with three buttons. Keys that are assigned to keyboard shortcuts take precedence. The admin pages are not affected.

## Questions remain?

Reach out in a [discussion](https://github.com/photobooth-app/photobooth-app/discussions).
