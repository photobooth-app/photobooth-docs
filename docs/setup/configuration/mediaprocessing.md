# Post-Processing Captures

When all captures of the action (like normal capture, collage, animations, etc) have been completed, the media is post-processed. Every action offers additional settings to adjust the post-processing to your needs. During finalization, the app applies all steps consecutively to a copy of the captures and finally the item is presented to the user. This way, the original capture always remains intact so it can be downloaded from the photobooth after the event.

## Pipelines

Each action has a predefined post-processing pipeline consisting of several predefined steps. The steps can be enabled or disabled and offer additional settings like colors, texts, fonts, etc.
The post-processing is configured per action in the admin center. Since each action has its own settings, you can have multiple collages each themed with a different frame.

When a pixel coordinate needs to be given, the coordinate origin is top/left, so (0/0) refers to the top-left edge of an image.

## Layout Editor

Image, collage and animation actions have a layout editor, so you don't need to work out pixel coordinates by hand. In **Configuration → App → Actions**, press **Open layout editor** on an action.

In the editor you set up the canvas, place captures, images and texts with the mouse or by touch, order the layers, fill the layout with sample photos from your camera and render a preview with filters applied. Press the apply button to take over the layout, then **Save** the configuration to keep it.

<figure>
  <img data-zoomable src="/assets/screenshots/layout_editor.png" width="500">
  <figcaption>Layout editor of a collage action</figcaption>
</figure>

### Single Image

The single image pipeline runs steps in the following sequence:

1. Background removal using AI (removes any background, including green screens) replacing it with transparency
2. Apply [pilgram2 filter (Instagram-like filters)](https://github.com/mgineer85/pilgram2)
3. Fill the background with a solid color
4. Add a background image. This is useful only if no solid color was added prior.
5. Overlay a frame with transparent areas. The captured image is mounted to cover the transparent area while keeping the aspect ratio. If required the capture will be cropped to match the transparent area. Use PNGs with transparency.
6. Place optional text and image overlays.
7. Apply the optional watermark to the final image.

### Collage

The collage pipeline runs steps in the following sequence:

1. Run single image steps (background removal, pilgram2, etc).
2. Merge captured images and predefined images on one canvas. In this step an additional mediaitem is generated.
3. Fill the canvas background with a solid color
4. Add a background image to the canvas. This is useful only if no solid color was added prior.
5. Place a PNG image on top. Captured images are visible in the transparent areas of the PNG.
6. Place optional text and image overlays.
7. Apply the optional watermark to the final collage, not the individual captures.

![collage pipeline example](../../assets/mediaprocessing/collage_pipeline_example.png)

### Animations

The animation pipeline runs steps in the following sequence:

1. Run single image steps (background removal, pilgram2, etc).
2. Build a sequence of the captures and predefined images to create an animation. The animations can be exported in several file formats like MP4, GIF, WebP, AVIF. In this step an additional mediaitem is generated.

### Videos

Videos are recorded with the camera that is assigned to **Video and live preview**. The options of a video action are:

1. **Video Duration**: the maximum length. Users can stop earlier.
2. **Boomerang**: append the video in reverse. It is off by default. **Boomerang Speed** speeds up the result.
3. **Video Frame Rate**.
4. **Record Audio** (new in v10). Boomerang videos have no sound.

The preconfigured **Video** action of a new installation records sound. For actions you add yourself and video actions configured with an earlier version, turn **Record Audio** on.

#### Audio (New in v10)

The photobooth records with the default microphone of the system, choose it in the sound settings of your operating system. The system must allow the app to use the microphone (privacy settings on Windows and macOS). On Linux the PortAudio library is required (`libportaudio2`).

Videos start muted on the photobooth screen and in the gallery, a button turns the sound on. The slideshow is always muted. Downloaded and shared videos have sound.

If there is no microphone or it delivers only silence, for example because it is muted, the video is saved anyway and a warning is shown.

Only complete silence counts. A normal microphone always picks up a little noise, so a quiet room does not trigger the warning. Some microphones have a noise suppression that removes all of it, for example the Insta360 Link 2C Pro webcam. With such a microphone the warning also appears if no speech was detected during a video, although the microphone works. To test it, say something while the video is recorded.

**Audio Delay** in the camera settings shifts the sound against the picture, in both directions:

- You hear something before you see it: increase the value. Cameras often deliver their pictures later than the microphone delivers the sound.
- You hear something only after you see it: use a negative value. The Insta360 Link 2C Pro on a Linux PC needs about -145, for example.

How much is needed differs from camera to camera.

#### Calibrate the audio delay with a phone

Instead of trying out values, let the photobooth measure it with any smartphone:

1. Open the camera settings in the admin center, save pending changes and press **Calibrate audio delay with a phone** below Audio Delay.
2. Scan the QR code with the phone, it opens the [test video](./audio_delay_calibration) (needs internet). Start the video and turn up the volume of the phone.
3. Hold the screen of the phone in front of the camera and press **Start recording**. It takes about ten seconds.
4. Apply the suggested value and save.

The screen flashes while a voice says "ta", the photobooth compares when it sees and hears it. If the measurement is doubtful, you get the reason instead of a value. Calibrate again after changing the camera or the microphone.

### 3D Wigglegram-Pipeline in Multicamera Setups

The wigglegram pipeline runs steps in the following sequence:

1. Run single image steps (Pilgram2 filter currently only).
2. Build a sequence of the captures to create the wigglegram animation. The sequence for a 4 camera array is 1-2-3-4-3-2 and then repeats. The wigglegram can be exported in several file formats like MP4, GIF, WebP, AVIF. In this step an additional mediaitem is generated.

## Steps

### Background Removal

In v8 the previous chromakeying/greenscreen removal was replaced by a more universal AI background removal tool.
It removes background parts from captured images and makes them transparent. The now transparent areas can be filled with solid colors or other background images in subsequent steps.

### Color-Filter

Apply a default color filter. Choose from [pilgram2's available filters](https://github.com/mgineer85/pilgram2).
There is also the option for the user to change the filter in the gallery.

### AI Restyler

Restyle a photo with an AI provider while aiming to preserve the people and composition. Under **Configuration → AI Style Filter** choose the provider (Replicate, fal.ai, Runware or a local ComfyUI), the model and the styles. A style can have reference images to copy their look, if the model supports it. Users can choose the offered styles in the gallery, or you set a style in an action.

Cloud providers send images to an external service and may charge per request, so inform your guests. Time and price depend on the model and provider.

### Fill Background using a Solid Color

When using the background removal step, the removed background is empty and transparent. Applying this step, the transparent area is filled with a solid color.

### Fill Background using an Image

When using the background removal step, the removed background is empty and transparent. Applying this step, the transparent area is filled with an image.

### Frame Image Overlay

Images captured can be overlaid by a frame. For this step you provide a PNG with transparent area. The captured image will be mounted to the frame covering the transparent area while keeping the aspect ratio. The transparent area is automatically detected by the app. If the aspect ratio of the captured image and the transparent area are very different, large parts of the captured image are cropped.

### Text and Image Elements

Texts and images like logos or smileys can be overlaid on the finished image. Use it to easily individualize the images without having to create a new background image into which the picture would be inserted.
Elements are drawn in list order, later elements on top. Each element is placed by the pixel position of its top-left corner and can be rotated around its center.

- **Text**: Custom fonts and colors are supported. Use `{date}` and `{time}` in the text to add dynamic content.
- **Image**: Select an image from `userdata`, transparent PNGs are supported. The image is fit into the given width/height keeping its aspect ratio. The opacity can be adjusted.

Since v9.2 images can be placed in addition to texts. Text settings from previous versions are migrated automatically.

### Watermark

Image and collage actions can overlay a watermark as the final processing step. Select an image from `userdata`, preferably a PNG with transparency. The watermark is centered and scaled to the final image while preserving its aspect ratio: **cover** fills the image and may crop the watermark, while **contain** shows the entire watermark and may leave space around it. The original capture remains unchanged.
