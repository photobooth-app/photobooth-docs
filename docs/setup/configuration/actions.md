# Actions and Triggers

For a basic booth, keep the built-in **Image** action and its button. You can [hide the other buttons](#ui-buttons) without deleting any actions. To offer a new capture mode, create an action and give guests a way to trigger it.

- An **action** defines what the booth captures, how long it counts down and how it processes the result. Choose a single image, collage, animation, video or multicamera 3D wigglegram.
- A **trigger** starts the action from an on-screen button, a keyboard shortcut or a GPIO pin.

For example, you can offer two collage layouts by creating two actions with different frames and assigning each its own button. You can also start any action through the [REST API](../../reference/api.md).

## Actions

1. In the Admin Center, go to **Configuration → App → Actions**.
2. Add an action and give it a name. The editor shows its unique ID, which you can copy for API requests.
3. Add a [trigger](#triggers) so guests can start the action.

### Single Images

A single image is a still photo captured in one shot.

The default **Image** action demonstrates background replacement, a frame and a text overlay. For a plain photo:

1. Open **Configuration → App → Actions** and select the existing **Image** action.
2. In its processing settings, turn off **Remove Background**, **Use Background Image** and **Enable Texts and Images**. In **Frame Overlay**, turn off **Enable**.
3. Save, take a new photo and check it in the gallery. Previously captured photos keep their original appearance.

For a custom design, use the [layout editor](./mediaprocessing.md#layout-editor). Here is an example with a frame and text.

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

![wigglegram taken with the app, example](../../wigglegramcamera/assets/wigglegram-demo1.webp)

This unique feature captures a scene from multiple cameras at the same time. The result is a wigglegram. See the [separate section for more details](../../wigglegramcamera/index.md).

### Retakes and countdowns

For a collage or animation, open the action's job controls under **Configuration → App → Actions**.

1. Set **Countdown** for the first photo and **Countdown (Following Captures)** for the rest. Try three seconds for guests to get into position and one second between poses.
2. Turn on **Ask Approval Each Capture** to let guests keep or retake each shot. Leave it off for an uninterrupted sequence.
3. Set **Approve Autoconfirm Timeout** in seconds. If nobody responds, the app accepts the shot and continues. The default is 15 seconds.

Save and try a two-shot collage. Reject the first shot, retake it and let the next approval time out. You can also use [GPIO job controls](./gpio.md#default-pins) to confirm, reject or abort.

### Show individual shots in the gallery

For collages, animations and wigglegrams, turn on **Show Individual Captures In Gallery** to give guests access to the individual shots alongside the finished result. Leave it off to keep the gallery focused on the finished items.

The app still stores hidden captures in the [data folder](../../reference/datastorage.md). Changing this setting affects future captures only.

## Triggers

All triggers are configured in one place: **Configuration → App → Triggers**. Each trigger points to an action. An action can have several triggers. Besides capture actions, triggers can also start [share and print actions](./share_print.md).

The default configuration already contains triggers for the default actions.

<figure>
  <img alt="Capture action settings in the Admin Center" data-zoomable src="/assets/screenshots/admin_config_triggers.png" width="500">
  <figcaption>Triggers in the configuration</figcaption>
</figure>

### UI buttons

For a photo-only booth, open **Configuration → App → Triggers → UI buttons**. Leave **Image** enabled and turn off **Enabled** for the other capture buttons. Save and check the home screen. You can turn the buttons back on later. The same list holds the [share and print buttons](./share_print.md) of the gallery, which do nothing useful until you set them up.

To add a button for a new action, add an entry under **UI buttons**, select the **Action**, enter a **Title** and save. Test the button and check that it starts the intended countdown.

Buttons for capture actions appear on the home screen, and buttons for share actions appear in the gallery. Both follow the order of the list. Give each button a title, an icon or both. The icon can be any [Material icon](https://fonts.google.com/icons) name. A button can have its own color.

### Keyboard shortcuts

Turn on **Enable keyboard shortcuts**, then add a shortcut with the action and the key. The key is the case-sensitive value the browser reports, for example, `i`, `Enter` or a single space. The browser triggers the action when you release the key. Keep the main booth page, its gallery or the standby slideshow open. Shortcuts don't run in the Admin Center, on standalone displays or while you're editing a text field.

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

## Next steps

Try [local QR downloads](./qrshareservice.md#option-c-your-custom-solution), [set up printing](./share_print.md#example-setup-to-print) or go straight to the [event checklist](./admincenter.md#before-the-event).

## Questions remain?

Reach out in a [discussion](https://github.com/photobooth-app/photobooth-app/discussions).
