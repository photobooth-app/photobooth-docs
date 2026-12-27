# Landing Pages

For a second screen, choose the standalone gallery or slideshow. Neither includes a button to return to the front page. In the URLs below, replace `IP` with the photobooth's IP address. The `localhost` examples work on the photobooth itself.

## Standalone Gallery

Use the gallery when guests want to browse photos themselves.

<video controls loop muted autoplay >
  <source src="./assets/landingpage-standalone-gallery.mp4" type="video/mp4" />
</video>

→ `http://IP:8000/#/standalone/gallery`, example <http://localhost:8000/#/standalone/gallery>

## Standalone Slideshow

Use the slideshow to display photos in random order without guest input.

<video controls loop muted autoplay >
  <source src="./assets/landingpage-standalone-slideshow.mp4" type="video/mp4" />
</video>

→ `http://IP:8000/#/standalone/slideshow`, example <http://localhost:8000/#/standalone/slideshow>

## Slideshow on Inactivity

After the inactivity timeout you set, the booth starts a random slideshow. Guests can stop it to use the booth again.

While the slideshow runs, the app stops the live preview and puts the camera in standby to save energy and help prevent overheating.

![landing page standby slideshow random images display](./assets/landingpage-standby-slideshow-random.png)

→ `http://IP:8000/#/standby/slideshow/random`, example <http://localhost:8000/#/standby/slideshow/random>
