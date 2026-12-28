# Synchronize Media Files {#synchronize-media-files-since-v9}

## Set up the Synchronizer {#setup-the-synchronizer}

The Synchronizer uses Rclone to copy media files to a local drive or an online service. In Rclone, a **remote** is a named connection to a storage location.

| Destination | Best for | Setup notes |
| --- | --- | --- |
| FTP | Online backups and QR codes | Choose a host that serves uploaded files over HTTPS. |
| Nextcloud | Sharing through a Nextcloud gallery | The app can't set up its sharepage automatically here. |
| S3 | Object storage | Use a public link or configure a manual URL. To use the sharepage, serve it and the media from the same hostname. |
| [Local folder](#local-filesystem) | Backups on a USB drive | Local copies alone don't provide QR code sharing. |
| [Other Rclone providers](https://rclone.org/overview/) | Existing storage accounts | Check your provider's setup instructions. |

1. In the Admin Center, go to **Configuration → Synchronizer → Common**, turn on **Enabled** and save.
2. For online storage, open the [Rclone dashboard](http://localhost:5573) on the photobooth and create a remote. For local storage, skip this step.
3. In **Configuration → Synchronizer → Remotes**, add and enable the destination. For an Rclone remote, include the trailing colon in **Name** (for example, `ftp-server:`). Set **Subfolder** to a dedicated directory. To keep copies when you delete photos from the booth, turn on **Copy Only Mode**.
4. Save the settings and take a test photo.
5. Check the logs for errors and verify that the photo appears at the destination.

## Reference Setups

The FTP example uses shared web hosting with HTTPS. Once synchronization works, [set up QR code sharing](./qrshareservice.md) if you want guests to download photos.

### Rclone Remote Setup

::: info Assumptions for the FTP server setup example

- FTP server: `ftpserver.example.com`
- FTP subdirectory: `/photos/`
- HTTPS URL: `https://photos.example.com/`
- Verified: Files uploaded to the folder `photos` on the FTP server are available at `https://photos.example.com/`

:::

#### Rclone Configuration

With the app running, open <http://localhost:5573> on the photobooth. In the Rclone dashboard, create an FTP remote using the settings above.

![example to configure ftp server in the rclone webui](./assets/synchronizer-rclone-config-ftp.png)

The result is an entry in the rclone config similar to the following example:

::: code-group

```ini [~/photobooth-data/config/rclone.conf]
[ftp-server]
type = ftp
host = ftpserver.example.com
pass = GP**************BqKY5
```

:::

In the Rclone dashboard, open **Explorer** and select the remote. If you can't browse its files, check the connection settings against your provider's instructions.

#### App Configuration

::: danger
By default, regular sync mirrors the booth's `media/` folder and can delete extra files in the destination's `media/` folder without asking. **Copy Only Mode** skips deletions but can still overwrite files with the same name.
Give the app exclusive access to this folder. Restrict the FTP account to this folder as well. Rclone only obfuscates the credentials in its configuration file.
:::

In **Configuration → Synchronizer → Remotes**, enable the destination and set **Name** to `ftp-server:` and **Subfolder** to `photos` for this example.

![example to configure ftp server in the app](./assets/synchronizer-app-config-ftp.png)

Choose which sync options to enable.

- **Enable Immediate Sync** propagates additions, changes and deletions as they happen. Enable it for full-sync QR sharing. **Copy Only Mode** skips deletions.
- **Enable Regular Sync** checks for changes every five minutes by default. This helps recover missed uploads after a connection drops.
- **Enable Sharepage Sync** copies `index.html` to the destination subfolder when the service starts. Turn it on if you use the [sharepage for QR codes](./qrshareservice.md).

#### Generate QR Codes

To display QR codes in the gallery, follow the [QR code sharing guide](./qrshareservice.md).

### Local Filesystem

Use a local folder to back up media files to an external USB drive.

#### Rclone Setup (Local)

For a local target, no setup in rclone is required.

#### Synchronizer Setup (Local)

1. Open **Configuration → Synchronizer → Remotes** and enable a destination.
2. Set **Name** to `/` on Linux or a drive root such as `C:\` on Windows.
3. In **Subfolder**, enter a path relative to that root, such as `tmp/localsync` for `/tmp/localsync` on Linux. Create the folder first so regular sync can find it.
4. For a backup, enable **Copy Only Mode** and disable **Enable Sharepage Sync** unless you also need the sharepage.

::: danger

By default, regular sync mirrors the booth's `media/` folder and can delete extra files in the destination's `media/` folder without asking. **Copy Only Mode** skips deletions but can still overwrite files with the same name.
:::

![example to configure local copy in the app](./assets/synchronizer-app-config-local.png)

#### Start a backup when you connect a USB drive

Use this setup to copy an event to a removable drive without waiting for the next scheduled check.

1. Connect the drive before the event and confirm where the operating system mounts it. Create a dedicated folder on the drive, for example `/media/pi/BOOTH/event-photos` on Linux or `E:\event-photos` on Windows.
2. Under **Configuration → Synchronizer → Common**, turn on **Enabled** and **USB Drive Detection**.
3. In **Remotes**, enable the local destination. For the Linux example, use `/` as **Name** and `media/pi/BOOTH/event-photos` as **Subfolder**. For Windows, use `E:\` and `event-photos`.
4. Turn on **Enable Regular Sync** and **Copy Only Mode**. Turn off **Enable Immediate Sync** if the drive will usually be disconnected. Disable **Enable Sharepage Sync** for a backup drive.
5. Save, wait for the initial copy to finish and eject the drive through the operating system. Take a new photo and reconnect the drive. Check **Admin Center → Logs** and verify that the new photo appears under `event-photos/media/` before ejecting again.

Detection starts a regular sync check for all configured regular-sync destinations. The app skips unavailable folders. If a backup is missing, check that the drive mounted at the same path or drive letter. This backs up media only. To keep settings and the database too, [back up the working directory](../update.md#backup).
