# Admin Center

The admin center is the central place to configure the photobooth software. You can also use it to upload files to the device and download files from it.

On the photobooth device, browse to the admin center to configure your photobooth app:
<http://localhost:8000/#/admin>. From other devices, you need to replace `localhost` with the hostname of the device running the photobooth-app. Port `8000` is the default and is usually left unchanged.

::: info
The default password to log in to the admin center is `0000`.
:::

## Dashboard

<figure>
  <img src="/assets/screenshots/admin_dashboard.png" width="500">
  <figcaption>The photobooth-app's admin dashboard</figcaption>
</figure>

### Server Control

- Shut down or reboot the host computer.
- Reload services gracefully reloads all resources and backends.
- Systemd service (Linux only):
    - Install service: Install the systemd service automatically.
    - Restart service: If the photobooth is installed as a systemd service, you can trigger a restart.
    - Uninstall service: If the service should not start on boot, uninstall the service. The web frontend is not accessible until you manually start it again or install the service as described in the installation guide.

### Settings for this Browser

- **Language**: by default, the app follows the language of the browser. The app supports more than 20 languages, many of which are translated automatically using AI. If the translation is off and you want to improve it, [you are very much invited 🤝](https://github.com/photobooth-app/photobooth-app/blob/main/CONTRIBUTING.md#help-translate-the-app)
- **On-screen keyboard**: show a keyboard while typing, for booths without a physical one.

### Media Database

- Delete all media files. Take care to back up your data first!
- Clear the recycle directory, where deleted captures are kept.

### Statistics and Limits

The app counts how often each action was used and shows totals per type of action. You can reset the counters individually or all at once. Renaming or reordering actions keeps their counters.

The limits counter counts shares and prints for actions that have a **Max Shares** limit.

### Other Information panels

The other panels show information about the backends and some diagnostic data about the system.

## Configuration

The tabs at the top select the configuration of the app or of a plugin. The list on the left selects a section. After changing the configuration, use the following buttons.

- **Save**: persist the configuration to disk. The app reloads its services so the changes take effect, which might take some time.
- **Reload**: reload the saved configuration to discard changes you made.
- **Reset**: revert the current tab to the default settings.

Settings that depend on a switch are locked while it is off. List entries can be reordered by dragging. If a setting is invalid, the configuration is not saved and the affected fields are highlighted.

All configuration elements have a description that should be helpful. You'll find more details on [actions and triggers](./actions.md), [camera setup](./camera_setup.md) and more on the other pages of this chapter.

## Files

Manage your files in one place - the filebrowser. Use it to download captured images or upload custom files that can be used in pipeline stages like frames or background images.

The filebrowser allows you to

- create new folders
- upload files
- download single files, or ZIP archives containing selected files and folders and
- delete selected files and folders.

<figure>
  <img src="/assets/screenshots/admin_filebrowser.png" width="500">
  <figcaption>Manage files in the filebrowser.</figcaption>
</figure>

## Multicamera

Tools to calibrate a camera array for [wigglegrams](../../wigglegramcamera/setup-photobooth.md#calibration).

## Logs

View the latest log of the app.

## Help

Open the menu (arrow next to the tabs) to find the first start page with the standalone links, the help page, the REST-API documentation and the link to this website.

The [REST-API documentation](../../reference/api.md) is available at <http://localhost:8000/api/doc>. It's interactive, so you can test the REST-API right in your browser.
