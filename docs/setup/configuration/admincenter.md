# Admin Center

Use the Admin Center to configure the app, manage files and check system status.

- **On the photobooth**, open <http://localhost:8000/#/admin>.
- **On another device**, replace `localhost` with the photobooth's hostname. Keep port `8000` unless you changed it.

::: info
The default password to log in to the Admin Center is `0000`.
:::

## Admin access at an event

1. Go to **Configuration → App → Common**. Change **Admin Password** from the default, save, then sign out and verify the new password. The minimum length is four characters.
2. Bookmark the [Admin Center](http://localhost:8000/#/admin) on the booth before changing the home screen. On another device, use the booth's hostname instead of `localhost`.
3. Under **Configuration → App → User Interface**, choose how you'll return to the Admin Center.

| Access from the home screen | Settings |
| --- | --- |
| Visible button during setup | Turn on **Show Admin on Home Screen** and turn off **Admin Button Invisible**. |
| Hidden shortcut during the event | Leave **Show Admin on Home Screen** on and turn on **Admin Button Invisible**. Tap the button's usual position five times, less than half a second apart. |
| No home screen shortcut | Turn off **Show Admin on Home Screen**. Use the bookmarked address. |

Hiding a button only changes the interface. Anyone who knows the address can still reach the login screen. Sign out before giving guests the booth.

Review the [gallery controls](./userinterface.md#gallery-and-results) and test them as a guest. For example, hide the delete button if only the operator should remove photos from the gallery.

## Before the event

1. Restart the booth as you will at the venue. Check that the home screen opens, the preview shows the real camera and your settings are still there.
2. Try every visible [capture button](./actions.md#ui-buttons) in the event lighting. Open the results in the gallery and check focus, framing and any [sample text or frames](./actions.md#single-images).
3. Test [QR downloads](./qrshareservice.md) on a guest phone using the venue network. If you offer [printing or email](./share_print.md), confirm that a print or message actually arrives. The default commands are examples.
4. Hide unused options under **Configuration → App → User Interface**. Turn off **Show Share and Print in Gallery** if you offer neither, or disable individual [UI buttons](./actions.md#ui-buttons). **Show QR Code in Gallery** is separate.
5. Check free space on the drive containing the [data folder](../../reference/datastorage.md). Sign out, test the booth as a guest and make sure you can still [get back into the Admin Center](#admin-access-at-an-event).

## Dashboard

<figure>
  <img alt="Admin Center dashboard" src="/assets/screenshots/admin_dashboard.png" width="500">
  <figcaption>The app's admin dashboard</figcaption>
</figure>

### Server Control

- Shut down or reboot the host computer.
- Reload services gracefully reloads all resources and backends.
- Systemd service (Linux only):
    - Install systemctl service: [Enable automatic startup](../installation.md#automatic-service-setup) using the current data folder.
    - Restart service: If the photobooth is installed as a systemd service, you can trigger a restart.
    - Uninstall service: If the service should not start on boot, uninstall the service. The web frontend is not accessible until you manually start it again or install the service as described in the installation guide.

### Settings for this Browser

- **Language**: by default, the app follows the language of the browser. The app supports more than 20 languages, many of which are translated automatically using AI. If the translation is off and you want to improve it, [help improve the translation](https://github.com/photobooth-app/photobooth-app/blob/main/CONTRIBUTING.md#help-translate-the-app)
- **On-screen keyboard**: show a keyboard while typing, for booths without a physical one.

### Media Database

- Delete all media files. Take care to back up your data first!
- Clear the recycle directory, where deleted captures are kept.

### What happens to deleted photos

Under **Configuration → App → Common**, **Keep Deleted Files in Recycle Folder** is on by default. When someone deletes a gallery item, the app removes the processed file and moves the original capture, if present, to `recycle/`. A generated collage may have no original of its own.

To recover an original, open **Admin Center → Files → recycle** and download the file before clearing the folder. This recovers the source file only. It doesn't recreate the gallery entry, edits or layout.

If you keep originals, tell guests that deleting a photo from the gallery leaves a copy on the booth. With recycling off, the app deletes the original too. Check [backup and sync settings](./synchronize.md#local-filesystem) separately because copies may remain elsewhere.

### Statistics and Limits

The app counts how often each action was used and shows totals per type of action. You can reset the counters individually or all at once. Renaming or reordering actions keeps their counters.

For actions with a **Max Shares** limit, the limits counter tracks how many shares and prints guests have used.

### Other Information panels

The other panels show information about the backends and some diagnostic data about the system.

## Configuration

Select the app or a plugin from the tabs at the top, then choose a section on the left.

- **Save** writes your changes to disk and reloads the services. This may take a moment.
- **Reload** discards unsaved changes and restores the last saved configuration.
- **Reset** restores the default settings for the current tab.

Turn on a switch to unlock its dependent settings. Drag list entries to reorder them. If a value is invalid, the app highlights the affected fields and leaves the saved configuration unchanged.

For examples, see [Actions and Triggers](./actions.md) and [Camera Setup](./camera_setup.md).

## Files

Use the file browser to manage photos and assets such as frames and backgrounds.

- Create folders and upload files.
- Download individual files or a ZIP archive of selected files and folders.
- Delete selected files and folders.

<figure>
  <img alt="File browser in the Admin Center" src="/assets/screenshots/admin_filebrowser.png" width="500">
  <figcaption>Manage files in the file browser.</figcaption>
</figure>

## Multicamera

Tools to calibrate a camera array for [wigglegrams](../../wigglegramcamera/setup-photobooth.md#calibration).

## Logs

View the latest log of the app.

<figure>
  <img src="/assets/screenshots/admin_status.png" alt="Log entries in the Admin Center" width="600">
  <figcaption>Check the latest log entries when troubleshooting the booth.</figcaption>
</figure>

## Help

Open the menu (arrow next to the tabs) to find the first start page with the standalone links, the help page, the REST API documentation and the link to this website.

The [REST API documentation](../../reference/api.md) is available at <http://localhost:8000/api/doc>. It's interactive, so you can test the REST API right in your browser.
