# Post-Processing Captures

After a capture finishes, the app processes a copy and shows the result to the guest. The original stays available for download after the event.

## Pipelines

A pipeline is the sequence of processing steps for an action. In the Admin Center, you can turn individual steps on or off and choose colors, text and fonts. Each action has its own settings, so two collage actions can use different frames.

If you enter pixel coordinates manually, `(0, 0)` is the top-left corner of the image.

## Output quality and file formats

Open **Configuration → App → Media Processing** for settings shared by all actions. The camera resolution controls what you capture. These settings control how the app sizes and encodes the results.

| Setting | Default | When to change it |
| --- | --- | --- |
| Full Still Length | 1500 px | Sets the maximum long edge of a full-size still. Smaller photos keep their size. Increase it if you need more pixels for printing. |
| Full Image Quality | 90 | Adjust JPEG, WebP and AVIF quality for full-size output. Higher values generally produce larger files. |
| Full Resampling Method | bicubic | Compare bilinear, bicubic and Lanczos on fine details such as hair or lettering. |
| Preview Still Length / Thumbnail Still Length | 1200 / 400 px | Adjust the size of gallery previews and thumbnails independently of print output. |
| Display Image Quality / Display Resampling Method | 85 / fast | Tune gallery loading speed and detail. The fast method uses JPEG decoder scaling or bilinear resizing. |

For a 6 × 4 inch print at 300 pixels per inch, aim for 1800 × 1200 pixels after cropping. Set **Full Still Length** to at least 1800 and check the canvas size for a collage. Print a [test photo](../../extras/printerexample.md) with the actual printer and paper. Compare new captures after changing settings because existing previews may still be cached.

### Video and animation formats

**Video Bitrate** defaults to 3000 kbit/s. Try a higher value if movement looks blocky and check the resulting file size. Leave **Video Compatibility Mode** on for playback on iOS and Firefox. It uses the `yuv420p` pixel format.

Choose **Animation File Format** and **Wigglegram File Format** separately. WebP is the animation default and MP4 is the wigglegram default. Both settings also support AVIF and GIF. GIF limits colors to 256 per frame. Test the file on the phones and messaging apps guests will use before choosing a format.

## Layout Editor

For single images, collages and animations, use the layout editor to position elements visually.

1. Go to **Configuration → App → Actions** and select **Open layout editor** for the action.
2. Set the canvas size. Use a mouse or touchscreen to place captures, images and text, then arrange the layers.
3. Fill the layout with sample photos from your camera and preview the result with filters applied.
4. Apply the layout, then select **Save** to keep your changes.

<figure>
  <img data-zoomable src="/assets/screenshots/layout_editor.png" width="640" alt="Collage editor with capture positions and a layout preview">
  <figcaption>Layout editor of a collage action</figcaption>
</figure>

### Align photos and check the final layout

Try a two-photo collage with a date below each shot.

1. Place the first capture and turn on **Keep aspect ratio** in the toolbar settings. Drag a corner to resize it. Turn on **Snap** to help align the second capture.
2. Add a text element containing `{date}`. Use **Duplicate** to create the second label with the same font and color. Move it under the second photo.
3. With an element selected, use the arrow keys to move it one pixel at a time. Hold Shift to move ten pixels. Use **Undo** and **Redo** to compare positions.
4. Toggle **Outlines**, **Overlay**, **Elements** or **Watermark** to see which layer covers a face. These controls affect the editor view. Turn the layers back on and use **Preview only** to inspect the design without editing handles.
5. Render a preview with sample captures. Check the edges of the frame, then apply and save the layout.

## Processing by action

### Single Image

The single-image pipeline runs steps in the following sequence:

1. Use AI to remove the background (including green screens) and replace it with transparency
2. Apply a [pilgram2 filter (Instagram-like filters)](https://github.com/mgineer85/pilgram2)
3. Fill the background with a solid color
4. Add a background image. This is useful only if no solid color was added earlier.
5. Overlay a frame with transparent areas. The captured image is mounted to cover the transparent area while keeping the aspect ratio. If required, the capture will be cropped to match the transparent area. Use PNGs with transparency.
6. Place optional text and image overlays.
7. Apply the optional watermark to the final image.

### Collage

The collage pipeline runs steps in the following sequence:

1. Run the single-image steps (background removal, pilgram2, etc.).
2. Merge captured images and predefined images on one canvas. In this step, an additional media item is generated.
3. Fill the canvas background with a solid color
4. Add a background image to the canvas. This is useful only if no solid color was added earlier.
5. Place a PNG image on top. Captured images are visible in the transparent areas of the PNG.
6. Place optional text and image overlays.
7. Apply the optional watermark to the final collage, not the individual captures.

![collage pipeline example](../../assets/mediaprocessing/collage_pipeline_example.png)

### Animations

The animation pipeline runs steps in the following sequence:

1. Run the single-image steps (background removal, pilgram2, etc.).
2. Build a sequence of the captures and predefined images to create an animation. The animations can be exported in several file formats like MP4, GIF, WebP and AVIF. In this step, an additional media item is generated.

### Videos

Videos are recorded with the camera that is assigned to **Video and live preview**. The options of a video action are:

1. **Video Duration**: the maximum length. Users can stop earlier.
2. **Boomerang**: append the video in reverse. It is off by default. **Boomerang Speed** speeds up the result.
3. **Video Frame Rate**.
4. **Record Audio** (new in v10). Boomerang videos have no sound.

The preconfigured **Video** action of a new installation records sound. For actions you add yourself and video actions configured with an earlier version, turn **Record Audio** on.

#### Audio (New in v10)

The photobooth records with the default microphone of the system. Choose it in the sound settings of your operating system. The system must allow the app to use the microphone (privacy settings on Windows and macOS). On Linux, the PortAudio library is required (`libportaudio2`).

Videos start muted on the photobooth screen and in the gallery. A button turns the sound on. The slideshow is always muted. Downloaded and shared videos have sound.

If there is no microphone or it delivers only silence, for example because it is muted, the video is saved anyway and a warning is shown.

The warning appears only when the microphone records complete silence. Most microphones pick up some background noise even in a quiet room. A microphone with noise suppression, such as the one in the Insta360 Link 2C Pro, may filter out all that noise. If you see the warning, record another video while speaking.

**Audio Delay** applies to video recordings and is measured in milliseconds. It defaults to `0` and accepts values from `-500` to `1000`.

- If you hear the sound before you see the action, increase the delay.
- If the sound comes after the action, decrease the delay. Negative values are allowed.

#### Calibrate the audio delay with a phone

1. In **Configuration → App → Cameras**, save any changes first. The test uses the saved video camera settings and the system's default microphone.
2. Under **Audio Delay**, select **Calibrate audio delay with a phone**. Scan the QR code with a phone connected to the internet to open the [test video](./audio_delay_calibration).
3. On the photobooth, select **Continue** to show the live preview. Play the video through the phone's speaker and hold the whole screen in view, then select **Start recording**. The app records eight seconds of video and compares the flashes with the sound. Allow about ten seconds in total. The test clip stays out of the gallery.
4. Select **Apply** to put the suggested value in **Audio Delay**, then **Save** the camera settings. The suggested value replaces the old one.

If the app can't measure the delay reliably, follow the message and select **Record again**. Repeat calibration after changing the camera or microphone.

### 3D Wigglegram-Pipeline in Multicamera Setups

The wigglegram pipeline runs steps in the following sequence:

1. Run the single-image steps (Pilgram2 filter currently only).
2. Build a sequence of the captures to create the wigglegram animation. The sequence for a 4-camera array is 1-2-3-4-3-2 and then repeats. The wigglegram can be exported in several file formats like MP4, GIF, WebP and AVIF. In this step, an additional media item is generated.

## Steps

### Background Removal

In v8, the previous chroma keying/green screen removal was replaced by a more universal AI background removal tool.
It removes background parts from captured images and makes them transparent. The now transparent areas can be filled with solid colors or other background images in subsequent steps.

#### Choose a model before going offline

Choose **Configuration → App → Media Processing → Remove Background Model**, then enable background removal in each action that needs it.

| Model | Availability | When to try it |
| --- | --- | --- |
| `modnet` | Bundled, selected by default | Start here for portraits. |
| `u2netp` | Bundled | Try this smaller model if guests wait too long for results. |
| `u2net` | Downloaded and cached on first use | Test this alternative while you still have internet access. |

Take a photo with the selected model on the booth itself. Check hair and clothing edges against the replacement background. If the event is offline, disconnect from the internet and repeat the test before leaving.

![Example of a replacement background in the photobooth](../../assets/tour/background.jpg)

### Color-Filter

Use [Pilgram2](https://github.com/mgineer85/pilgram2) to apply color effects locally. You can set a filter for an action and choose which filters guests see in the gallery.

To offer a short list of filters, open **Configuration → Pilgram2 Filter**, turn on **Offer to Users** and choose **Selectable Filters**. For example, start with `clarendon`, `inkwell` and `valencia`. Save and open a photo in the gallery. **Show Filters in Gallery** must also be on under **App → User Interface**.

To give every photo from a single-image action the same look, set **Image Filter** in that action. Removing a filter from **Selectable Filters** leaves it available in the action editor. Turn off **Offer to Users** to hide all Pilgram2 choices while keeping your action settings.

![Choosing a filter for a photo in the gallery](../../assets/tour/filter.jpg)

### AI Restyler

Restyle a photo with an AI provider while aiming to preserve the people and composition. Under **Configuration → AI Style Filter** choose the provider (Replicate, fal.ai, Runware or a local ComfyUI), the model and the styles. A style can have reference images to copy their look, if the model supports it. Users can choose the offered styles in the gallery, or you can set a style in an action.

Cloud providers send images to an external service and may charge per request, so inform your guests. Time and price depend on the model and provider.

Follow the [AI Restyler setup guide](../plugins/ai-restyler.md) to connect a provider, configure a local ComfyUI workflow or create a custom style.

### Fill Background using a Solid Color

The background removal step leaves the background transparent. This step fills the transparent area with a solid color.

### Fill Background using an Image

The background removal step leaves the background transparent. This step fills the transparent area with an image.

### Frame Image Overlay

Images captured can be overlaid by a frame. For this step, provide a PNG with a transparent area. The captured image will be mounted to the frame covering the transparent area while keeping the aspect ratio. The transparent area is automatically detected by the app. If the aspect ratios of the captured image and the transparent area are very different, large parts of the captured image are cropped.

### Text and Image Elements

Texts and images like logos or smileys can be overlaid on the finished image. Use these elements to easily individualize the images without having to create a new background image into which the picture would be inserted.
Elements are drawn in list order, later elements on top. Each element is placed by the pixel position of its top-left corner and can be rotated around its center.

- **Text**: Custom fonts and colors are supported. Use `{date}` and `{time}` in the text to add dynamic content.
- **Image**: Select an image from `userdata`. Transparent PNGs are supported. The image is fit into the given width and height while keeping its aspect ratio. The opacity can be adjusted.

Since v9.2, you can place images as well as text. Text settings from previous versions are migrated automatically.

### Watermark

Image and collage actions can overlay a watermark as the final processing step. Select an image from `userdata`, preferably a PNG with transparency. The watermark is centered and scaled to the final image while preserving its aspect ratio: **cover** fills the image and may crop the watermark, while **contain** shows the entire watermark and may leave space around it. The original capture remains unchanged.
