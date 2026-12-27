# Update

[![current release](https://img.shields.io/pypi/v/photobooth-app)](https://pypi.org/project/photobooth-app/)

::: info

Depending on your installation method, select the update method.

Updates are tested only from the last major version to the current one (v9->v10).

Backing up your data before an update is highly recommended.
:::

## Backup

Backing up your data is as easy as copying the working directory of the app.
All data the app creates/uses is stored within the working directory - if you back up this directory, everything is covered.
If you installed the app according to the installation guide, the working directory is `~/photobooth-data/`.

On Linux, you can create a backup, for example, with the following command:

```sh
cp -r ~/photobooth-data photobooth-data_backup_$(date +%Y-%m-%d_%H-%M-%S)
```

Or zip the photobooth-data directory:

```sh
zip -r photobooth-data_backup_$(date +%Y-%m-%d_%H-%M-%S).zip ~/photobooth-data
```

## From v9 to v10

Back up your data first, then update as described below. Your configuration is migrated automatically when v10 loads it.

On Linux, install the PortAudio library to avoid silent videos:

```sh
sudo apt -y install libportaudio2
```

Check the following after the update:

- **Cameras and triggers**: cameras and actions are now identified by IDs, and buttons, keyboard keys and GPIO pins moved to their own [Triggers](./configuration/actions.md#triggers) section. Review your camera assignments and triggers, especially with custom GPIO settings.
- **Counters**: usage statistics and share limits are reset.
- **Camera orientation**: the 90° and 270° options had their "mirrored" labels the wrong way around. Your setting is migrated and pictures look as before, but a different label is shown.
- **Videos**: turn on **Record Audio** in your video actions to [record sound](./configuration/mediaprocessing.md#videos).
- **AI Restyler**: the model is now selected from a list. Check the provider settings and styles.
- **Wigglecam**: the app and camera nodes need wigglecam 0.5. [Update the nodes](../wigglegramcamera/install-nodes.md#update-the-nodes).
- **Browsers**: Safari and iOS 16.4 or newer are required. Check older iPads used as kiosk or remote screens.
- **Scripts using the REST API**: camera and action endpoints use IDs instead of positions, and several admin functions moved to `/api/admin/` and require a login. See the [API documentation](../reference/api.md).

## Update with pipx

```sh
pipx upgrade photobooth-app
```

Dependencies may need to be reinstalled in some versions. If you encounter any module errors, you should use the following command to update instead.

```sh
pipx reinstall photobooth-app
```

## Upgrade in virtual environment

To upgrade to the latest release, use pip:

Activate the local venv before updating:

```sh
source ~/photobooth-app/.venv/bin/activate
```

Start the upgrade:

```sh
pip install --upgrade photobooth-app
```

## Upgrade global

To upgrade to the latest release, use pip:

```sh
pip install --upgrade photobooth-app
```

Afterwards, restart the photobooth.
If the app doesn't show up again, check the [troubleshooting](../help/troubleshooting.md) page.

## Update to development versions

Stable releases are usually published on [PyPI](https://pypi.org/project/photobooth-app/). Only update to development versions if asked to, or if you know what you are doing.

To test the latest development version, update directly from git:

Example if installed via pip or pipx

```sh
pip install --force git+https://github.com/photobooth-app/photobooth-app.git@main
```

```sh
pipx install --force --system-site-packages git+https://github.com/photobooth-app/photobooth-app.git@main
```

Or to install a specific version using pipx:

```sh
pipx install --force --system-site-packages photobooth-app==10.0.0
```

Or, if installed in a venv, activate it first:

```sh
source ~/photobooth-app/.venv/bin/activate
```

Upgrade to main-branch

```sh
pip install --upgrade --force-reinstall --no-deps git+https://github.com/photobooth-app/photobooth-app.git@main
```

Or upgrade to dev-branch

```sh
pip install --upgrade --force-reinstall --no-deps git+https://github.com/photobooth-app/photobooth-app.git@dev
```

::: info

If the dependencies have changed, remove `--no-deps` from the above commands to also update pip packages the app relies on.
:::
