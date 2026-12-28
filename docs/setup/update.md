# Update

[![current release](https://img.shields.io/pypi/v/photobooth-app)](https://pypi.org/project/photobooth-app/)

::: info

Stop the booth and back up your data before updating. Only upgrades from the previous major version to the current one (v9 to v10) have been tested.

Choose the method you used to install the app: [pipx](#update-with-pipx) (Linux and macOS), [a global installation](#upgrade-global) (Windows) or [a virtual environment](#upgrade-in-virtual-environment) you created yourself.
:::

## Stop the booth

If you started the app in a terminal or PowerShell, press **Ctrl+C** there. Only run the following command if you use the Linux service.

```sh
systemctl --user stop photobooth-app.service
```

## Backup

Copy the entire working directory to preserve your photos, settings and other app data. If you followed the installation guide, this directory is `~/photobooth-data/`.

On Linux or macOS, copy the folder to a timestamped backup in your home directory. This works even if the terminal is still in `photobooth-data`.

```sh
cp -R ~/photobooth-data ~/photobooth-data_backup_$(date +%Y-%m-%d_%H-%M-%S)
```

Or zip the photobooth-data directory:

```sh
(cd ~ && zip -r photobooth-data_backup_$(date +%Y-%m-%d_%H-%M-%S).zip photobooth-data)
```

On Windows, copy the folder with PowerShell:

```powershell
Copy-Item -Recurse "$HOME\photobooth-data" "$HOME\photobooth-data_backup_$(Get-Date -Format yyyy-MM-dd_HH-mm-ss)"
```

Check that the backup contains your `database`, `config` and `media` folders. If you're already on v10, skip to the update instructions for [pipx](#update-with-pipx), [Windows](#upgrade-global) or [your own virtual environment](#upgrade-in-virtual-environment).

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

[Restart the booth](#start-the-booth-again) after the upgrade.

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

[Restart the booth](#start-the-booth-again) after the upgrade.

## Upgrade global

This is how the [Windows installation](./installation.md#windows) works. To upgrade to the latest release, use pip in PowerShell:

```powershell
py -m pip install --upgrade --prefer-binary photobooth-app
```

## Start the booth again

If you normally [start the app by hand](./installation.md#stop-and-restart), use the same commands as before. For the Linux service, run the following command.

```sh
systemctl --user start photobooth-app.service
```

Open the gallery to check that your photos are there, then take a test photo. If the app doesn't show up again, check the [troubleshooting](../help/troubleshooting.md) page.

## Try a prerelease

For a test installation, choose a published version from the [PyPI release history](https://pypi.org/project/photobooth-app/#history). In the [installation commands](./installation.md), replace just the package name `photobooth-app` with the exact version, for example `photobooth-app==10.0.0b5`. Keep the other options for your platform.

Use a separate computer or Python environment and an empty data folder for the test. Starting a newer version in your event folder can migrate its settings and database. Check the version in the terminal at startup and read the [release notes](https://github.com/photobooth-app/photobooth-app/releases) for known limitations.

## Update to development versions

Stable releases are usually published on [PyPI](https://pypi.org/project/photobooth-app/). Only update to development versions if asked to, or if you know what you are doing.

To test the latest development version, update directly from git:

Example if installed via pip or pipx

```sh
pip install --upgrade --force-reinstall git+https://github.com/photobooth-app/photobooth-app.git@main
```

```sh
pipx install --force --system-site-packages git+https://github.com/photobooth-app/photobooth-app.git@main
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
