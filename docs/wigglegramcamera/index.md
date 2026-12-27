# Wigglegram Camera

[![current release](https://img.shields.io/pypi/v/wigglecam)](https://pypi.org/project/wigglecam/)

A wigglegram is a short animation that gives a still scene a 3D effect. Several cameras take a photo at the same instant from slightly different angles. The app plays the shots back and forth.

Photobooth-App has supported wigglegrams since v8.5. Each camera connects to a [wigglecam node](https://github.com/photobooth-app/wigglecam), and the nodes work together as a camera array.

<figure>
  <img alt="Animated wigglegram example" src="./assets/wigglegram-demo1.webp" width="400" >
  <figcaption>Wigglegram taken with 2 cameras and interpolated using AI</figcaption>
</figure>

<figure>
  <img alt="3D-printed camera array" src="./assets/photobooth-3dprint-camera-array.webp" width="400">
  <figcaption>Camera array with 4 Raspberry Pi Camera Module 3 units to capture wigglegrams and an Insta Link 2C Pro to capture high-quality photos.</figcaption>
</figure>

Browse through the other documents to learn how to build and set up the camera array to create wigglegrams.

:::info

This is in development. It works, but things are likely to change until everything stabilizes.

:::

## 😍 Features

- 💨 **Reference Setup to start**

    Use the reference setup to get started quickly. You can always add more cameras later.

    [→ Build the hardware](./build.md)

- 🤖 **Orchestrate using Ansible**

    Although each camera in the array uses a dedicated Pi Zero, Ansible simplifies maintenance by keeping all nodes up to date.

    [→ Installation](./install-nodes.md)

- 📸 **Raspberry Pi Camera supported**

    For now, the nodes support Raspberry Pi cameras. The system is designed to be extendable, so a DSLR could be added in the future.

- 🎇 **Virtual Mode**

    Use the built-in image generator to test your setup before you have all the hardware.

- 🪝 **Hook up with your photobooth-app**

    After installing the wigglecam software on each camera node, users can create awesome wigglegrams using the app.

    [→ Setup in the app](./setup-photobooth.md)

## More on wigglegrams

- [Have a look at our examples](wigglegrams.md)
- [See what redditors come up with in r/wigglegrams](https://www.reddit.com/r/wigglegrams/)
- [Stereoscopy Blog](https://stereoscopy.blog/2020/06/21/making-wigglegrams-using-photoshop-tutorial/)

## Find more information

- [photobooth-app/wigglecam GitHub Repository](https://github.com/photobooth-app/wigglecam/)
- [3D-printable case](https://github.com/photobooth-app/wigglecam-3d)
- [Issues](https://github.com/photobooth-app/wigglecam/issues)
- [Discussions](https://github.com/photobooth-app/photobooth-app/discussions)
