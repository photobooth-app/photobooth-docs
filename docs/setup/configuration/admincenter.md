# Admin Center

The admin center is the central place to configure the photobooth software. You can also use it to upload and download files to the device.

On the photobooth device browse to the admin center to configure your photobooth app:
<http://localhost:8000/#/admin>. From other devices you need to replace `localhost` with the hostname of the device running the photobooth-app. Port `8000` is a default and usually not changed.

::: info
The default password to log in to the admin center is `0000`.
:::

## Dashboard

<figure>
  <img src="/assets/screenshots/admin_dashboard.png" width="500">
  <figcaption>The photobooth-app's admin dashboard</figcaption>
</figure>

### Server Control

- Shutdown or reboot the host computer.
- Service Controls (Linux only):
    - Restart the service: If the photobooth is installed as a systemd service, you can trigger a restart.
    - Reload service gracefully reloads all resources and backends.
    - Install service: Install the systemd service automatically.
    - Uninstall service: If the service should not start on boot, uninstall the service. The webfrontend is not accessible until manually started again or the service is installed like described in the installation.

### Language

The app supports several languages, many of these are translated automatically using AI.
If the translation is off and you want to improve it, [you are very much invited 🤝](https://github.com/photobooth-app/photobooth-app/blob/main/CONTRIBUTING.md#help-to-translate-the-app)

### Media Database

- Delete all media files. Take care to back up your data first!

### Usage and Limit counter

The app counts how many images, collages and so on were taken. You can reset the counter manually.
The limit counter would limit the amount of shares/prints that are allowed for an event.

### Other Information panels

The other panels show information about the backends and some diagnostic data about the system.

## Configuration

The configuration is divided in logical sections. After changing the config use the buttons to

- `SAVE`: Send configuration to server and persist it to disk. With the **Apply** switch turned on, the app reloads its services so the changes take effect, which might take some time. Without it, the changes take effect after the next restart.
- `RELOAD`: Reload the current config from disk to revert changes made.
- `RESET`: Revert to default settings and delete config file from the disk.

All configuration elements have a description that should be helpful. You'll find more details on [actions and triggers](./actions.md), [camera setup](./camera_setup.md) and more on the other pages of this chapter.

## Files

Manage your files in one place - the filebrowser. Useful to download captured images or upload custom files that can be used in pipeline stages like frames or background images.

The filebrowser allows you to

- create new folders
- upload files
- download zip files containing selected files and folders and
- delete selected files and folders.

<figure>
  <img src="/assets/screenshots/admin_filebrowser.png" width="500">
  <figcaption>Manage files in the filebrowser.</figcaption>
</figure>

## Help

Collection of links that might be helpful to get started. Open the menu (arrow next to `Logs`) to find the help page, the REST-API documentation and the link to this website.

The [REST-API documentation](../../reference/api.md) is available at <http://localhost:8000/api/doc>. It's interactive, so you can test the REST-API right in your browser.

<figure>
  <img src="/assets/screenshots/admincenter-help.jpg" width="500">
  <figcaption>Some links on help page you might find useful.</figcaption>
</figure>
