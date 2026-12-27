# Customize the user interface

Open **Admin Center → Configuration → App → User Interface**. Change one setting at a time, select **Save** and check the result on the screen guests will use.

<figure>
  <img data-zoomable src="/assets/screenshots/admin_config_ui.png" width="640" alt="User Interface settings with theme, color and home screen controls">
  <figcaption>The first group of settings controls the theme and the buttons on the home screen.</figcaption>
</figure>

## Colors and theme

Choose **system** to follow the browser's light or dark preference. Choose **light** or **dark** to keep the same appearance on every screen. **Primary Color** sets the color of buttons and the title bar. **Secondary Color** sets accents such as the countdown.

To give individual capture buttons different colors, edit their [UI triggers](./actions.md#ui-buttons). For changes to button size or preview framing, see [Customize the Theme](../../reference/customizetheme.md).

## Welcome guests and cue the shot

Use **Home Screen Text** for a welcome message or instructions. The field accepts HTML. For example, paste the following into the field to center a two-line invitation.

```html
<div class="fixed-center text-center text-h3 text-white">
  Welcome to the party!<br>
  Tap a button below to start.
</div>
```

Set **Countdown Message** to a short cue like “Smile!” and **Message Lead Time (s)** to `0.5` to show it half a second before capture. Change the length of the countdown in the [action settings](./actions.md#retakes-and-countdowns).

## Live preview

| What guests should see | Setting |
| --- | --- |
| A welcome screen until they start | Turn off **Enable Live Preview When Idle** and leave **Enable Live Preview When Active** on. |
| A preview while posing and counting down | Turn on both preview settings. The app always shows the preview while recording video. |
| A mirror while posing | Turn on **Live Preview Mirror Effect**. This changes the preview. Use [camera orientation](./camera_setup.md#add-and-assign-the-cameras) to flip captured images. |
| A full screen without cropping the main preview | Turn on **Blurred Background** to fill the margins with a blurred copy. Leave **Blurred Background (High Frame Rate)** off to reduce CPU use. |
| A decorative border while idle | Enable **Live Preview Frame Overlay** and choose a transparent frame from `userdata/`. During the countdown, the app uses the action's frame when available. |

To put a border on the saved photo, add it to the [action's layout](./mediaprocessing.md#frame-image-overlay).

## Gallery and results

<figure>
  <img data-zoomable src="/assets/screenshots/gallery_detail.png" width="560" alt="Gallery detail view with a photo, QR code and action buttons">
  <figcaption>Open a photo in the gallery to check which controls guests can use.</figcaption>
</figure>

- **Show Gallery on Home Screen** controls the gallery shortcut. **Empty Gallery Message** sets the text guests see before the first capture.
- Choose whether to show filters, downloads, deletion, sharing and printing in the gallery. To offer printing, also configure a [share action and its button](./share_print.md).
- Enable **Show QR Code in Gallery** and [configure a share link](./qrshareservice.md). Use **Text Above QR Code** and **Text Below QR Code** for instructions. **Clickable QR Code** helps you test links. Turn it off for an event so a tap won't take guests away from the booth.
- **Show "Repeat Last Action" Button** lets guests repeat the action they started from a home screen button when the new result appears. **Auto-Close New Item Popup (s)** controls how long that result stays open.

## Return to the home screen

**Return to Home Screen (min)** brings guests back from an idle subpage after five minutes by default. **Slideshow Delay (s)** controls a separate timer on the home screen. With automatic slideshows enabled and photos in the gallery, the [standby slideshow](../../reference/landingpages.md#slideshow-on-inactivity) starts after 300 seconds by default.

Before handing the booth to guests, [set up admin access](./admincenter.md#admin-access-at-an-event) and test the controls after signing out.
