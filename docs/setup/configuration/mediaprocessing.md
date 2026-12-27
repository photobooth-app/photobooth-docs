# Post-Processing Captures

After a capture finishes, the app processes a copy and shows the result to the guest. The original stays available for download after the event.

## Pipelines

A pipeline is the sequence of processing steps for an action. In the Admin Center, you can turn individual steps on or off and choose colors, text and fonts. Each action has its own settings, so two collage actions can use different frames.

If you enter pixel coordinates manually, `(0, 0)` is the top-left corner of the image.

## Layout Editor

For single images, collages and animations, use the layout editor to position elements visually.

1. Go to **Configuration → App → Actions** and select **Open layout editor** for the action.
2. Set the canvas size. Use a mouse or touchscreen to place captures, images and text, then arrange the layers.
3. Fill the layout with sample photos from your camera and preview the result with filters applied.
4. Apply the layout, then select **Save** to keep your changes.

<figure>
  <img data-zoomable src="/assets/screenshots/layout_editor.png" width="500">
  <figcaption>Layout editor of a collage action</figcaption>
</figure>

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

**Audio Delay** in the camera settings shifts the sound against the picture, in both directions:

- You hear something before you see it: increase the value. Cameras often deliver their pictures later than the microphone delivers the sound.
- You hear something only after you see it: use a negative value. The Insta360 Link 2C Pro on a Linux PC needs about -145, for example.

How much is needed differs from camera to camera.

#### Calibrate the audio delay with a phone

Instead of trying out values, let the photobooth measure the delay with any smartphone:

1. Open the camera settings in the Admin Center, save pending changes and press **Calibrate audio delay with a phone** below Audio Delay.
2. Scan the QR code with the phone to open the [test video](./audio_delay_calibration) (needs internet). Start the video and turn up the volume of the phone.
3. Hold the screen of the phone in front of the camera and press **Start recording**. It takes about ten seconds.
4. Apply the suggested value and save.

The screen flashes while a voice says "ta." The photobooth compares the timing of the flash with that of the sound. If the measurement is doubtful, you get the reason instead of a value. Calibrate again after changing the camera or the microphone.

### 3D Wigglegram-Pipeline in Multicamera Setups

The wigglegram pipeline runs steps in the following sequence:

1. Run the single-image steps (Pilgram2 filter currently only).
2. Build a sequence of the captures to create the wigglegram animation. The sequence for a 4-camera array is 1-2-3-4-3-2 and then repeats. The wigglegram can be exported in several file formats like MP4, GIF, WebP and AVIF. In this step, an additional media item is generated.

## Steps

### Background Removal

In v8, the previous chroma keying/green screen removal was replaced by a more universal AI background removal tool.
It removes background parts from captured images and makes them transparent. The now transparent areas can be filled with solid colors or other background images in subsequent steps.

### Color-Filter

Apply a default color filter. Choose from [pilgram2's available filters](https://github.com/mgineer85/pilgram2).
There is also the option for the user to change the filter in the gallery.

### AI Restyler

Restyle a photo with an AI provider while aiming to preserve the people and composition. Under **Configuration → AI Style Filter** choose the provider (Replicate, fal.ai, Runware or a local ComfyUI), the model and the styles. A style can have reference images to copy their look, if the model supports it. Users can choose the offered styles in the gallery, or you can set a style in an action.

Cloud providers send images to an external service and may charge per request, so inform your guests. Time and price depend on the model and provider.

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
