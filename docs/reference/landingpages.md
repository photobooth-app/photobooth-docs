# Landing Pages

For a second screen, choose the standalone gallery or slideshow. Neither includes a button to return to the front page. In the URLs below, replace `IP` with the photobooth's IP address. The `localhost` examples work on the photobooth itself.

## Standalone Gallery

Use the gallery when guests want to browse photos themselves.

<video controls playsinline muted preload="metadata" aria-label="Standalone gallery demo">
  <source src="./assets/landingpage-standalone-gallery.mp4" type="video/mp4" />
</video>

→ `http://IP:8000/#/standalone/gallery`, example <http://localhost:8000/#/standalone/gallery>

## Standalone Slideshow

Use the slideshow to display photos in random order without guest input.

<video controls playsinline muted preload="metadata" aria-label="Standalone slideshow demo">
  <source src="./assets/landingpage-standalone-slideshow.mp4" type="video/mp4" />
</video>

→ `http://IP:8000/#/standalone/slideshow`, example <http://localhost:8000/#/standalone/slideshow>

## Slideshow on Inactivity

When the gallery contains at least one item, the home screen can start a random slideshow after a period of inactivity. Under **Configuration → App → User Interface**, **Enable Automatic Slideshow** is on by default and **Slideshow Delay (s)** defaults to 300 seconds. Guests can stop it to use the booth again.

The slideshow doesn't request a live preview. If **Standby When Inactive** is enabled and no other device requests a preview, the app tries to put the camera in standby after **Standby Delay (s)** (30 seconds by default).

![landing page standby slideshow random images display](./assets/landingpage-standby-slideshow-random.png)

→ `http://IP:8000/#/standby/slideshow/random`, example <http://localhost:8000/#/standby/slideshow/random>
