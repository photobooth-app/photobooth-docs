# Customize the Theme

To customize the visual appearance of the photobooth app, add your rules to the `./userdata/private.css` file.
The css file is served from `http://IP:8000/private.css` and the user interface will automatically load it when it exists.

To customize, you can use the browser's developer tools and inspect the page.

## Example: Adjust the Buttons' Size on the Front Page {#example-adjust-the-buttons-size-on-the-frontpage}

Depending on your screen, you might want to reduce the size of the buttons on the front page. The first rule changes the text size, and the second changes the icon size.

::: code-group

```css [private.css]
.action-button {
    font-size: 1rem;
}
.action-button * > .q-icon {
    font-size: 4.5rem;
}
```

:::

## Adjust the font-size of the countdown

::: code-group

```css [private.css]
#countdown-circular-progress {
    font-size: 50vh !important;
    font-weight: normal !important;
}
```

:::

## Example: Colorize the Buttons on the Front Page {#example-colorize-the-buttons-on-the-frontpage}

::: info
For single colors, you don't need CSS: turn on the custom color of a button under [**Triggers**](../setup/configuration/actions.md#ui-buttons).
:::

With CSS, individual colors can be applied too. The first button is -0. `.action-button` selects all buttons.

::: code-group

```css [private.css]
.action-buttons {
    .action-button {
        background-color: grey !important;
    }

    .action-button-0 {
        background-color: red !important;
    }
    .action-button-1 {
        background-color: blue !important;
    }
    .action-button-2 {
        background-color: green !important;
    }
}
```

:::

## Adjust the Livestream

You may want to change the preview video element to cover the full screen and zoom in a bit. Zooming in is useful in a two-camera setup to adjust the image window of the live preview (needs to capture a larger scene) to the camera capturing the still images.

While the livestream looks nicer if it covers the full screen, some parts of the livestream can be cropped.
Thus, the resulting photo shows a different aspect ratio and might not match the end user's intention.
So the default is to `contain` the background. If you want to change to `cover`, add the following rule to `private.css`.

::: code-group

```css [private.css]
#canvas-stream {
    object-fit: cover !important; /* default: contain to avoid cropping */
    transform: scale(
        1.5
    ); /* default: 1.0 to apply no zoom. 1.5 zooms in, smaller values than 1.0 usually make no sense */
}
```

:::

## Add a frame to the front page {#add-a-frame-to-the-frontpage}

To display a custom frame with transparency above the livestream, use the built-in **Livestream Frame Overlay** setting in the user interface settings of the admin center. Place the frame in the userdata, for example in `./userdata/frames/`.

![add frame above live preview](../assets/reference/frame_livepreview.png)

## Contribute, add your examples here

Reach out in a [discussion](https://github.com/photobooth-app/photobooth-app/discussions) to add your rules here so others can benefit from your work 🙏.
