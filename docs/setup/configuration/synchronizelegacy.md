# Synchronize Media Files (before v9)

::: info

For new setups, please [use the Rclone synchronization](./synchronize.md). This documentation is relevant for v8 and before only.
:::

## Setup the Synchronizer

- In the Admin Center go to Configuration → Synchronizer → Set Enabled to on.
- In the backends tab, configure a Server to synchronize to, see details in the next chapter.
- Save the configuration.
- Take a picture and check the logs for issues during uploading.
- If there are no errors, scan the QR code and check if the photo is downloaded correctly to the smartphone.

### Setup the Synchronizer Backends

Currently local filesystem, FTP-Servers and Nextcloud instances are supported as target to synchronize the media to.

Add a new backend to the list and `Enable` it.

#### Sync to FTP-Servers

Please ensure to read all the descriptions given next to the configuration elements.

Set the credentials given by your service provider. The `host` and user-login need to point to a directory on the FTP-Server.

Important: If you want to use the backend to share QR codes, you also need to fill the `media url` setting. The media URL needs to point to a HTTP host that points to the same directory on the host set before.

Example: `ftp.example.com` stores files to the ftp.example.com-host and is accessible via `www.example.com`. The `media url` is set to `https://www.example.com`. HTTP is also possible, but HTTPS is usually preferred.

#### Sync to Nextcloud

Please ensure to read all the descriptions given next to the configuration elements.

Note: This backend doesn't support serving the downloadportal. If you want to use the download portal, you need to set it up manually and place it on a webserver.

#### Sync to the local Filesystem

This backend simply copies files to different directories on the device running the photobooth app. Could be useful for a custom solution we haven't thought of yet ;)

### Setup the Download Portal

Depending on the backend you use, the download portal is set up automatically or you need to do it manually.
Please check the following sections for details based on your backend in use.

#### FTP Backend

The synchronizer plugin automatically sets up the download portal for you. If there is an updated version,
the synchronizer plugin will update the download portal automatically.
Turn on the `autoupload`, after restarting the app,
the download portal is available at the URL you configured in the `media_url`.

If you choose to manually upload the HTML file, you need to provide the URL to the HTML file in the `downloadportal_url` instead.
To avoid abuse by third parties, you need to set up the download portal on the same hostname as the Nextcloud instance.

If you disable `use_downloadportal`, the download portal will not be used and the QR code will point
to the media file directly.

![setup the download portal with ftp backend](./assets/downloadportal-configuration-ftp.png)

#### Nextcloud Backend

The plugin cannot automatically set up the download portal.
If you want to use the download portal, you are required to upload the portal manually.
Upload the [HTML file](https://github.com/photobooth-app/photobooth-app/tree/main/src/web/sharepage) to the same host as your Nextcloud server.
To avoid abuse by third parties, you need to set up the download portal on the same hostname as the Nextcloud instance.

![setup the download portal with nextcloud backend](./assets/downloadportal-configuration-nextcloud.png)

## Setup a Custom Solution

If the synchronizer plugin is not what you want, you could deploy your own solution.
For example create a local Wi-Fi that allows user access to the photobooth.
Users log in to that Wi-Fi and can download directly from the photobooth without internet services.
Set up the URL for the QR code to point to the image you would like to let the user download.
There are several versions of the images available, see the [list of mediaitem's directories](../../reference/datastorage.md).

Below is an example URL to use in the QR code. {identifier} gets replaced by the actual filename. Replace the IP and port by the actual data.

Custom solutions are out of scope of the documentation. You need to figure out a way to make the media files accessible.
Then configure the QR code custom URL to point to the corresponding URL.

### Setup

- Admin Dashboard → Configuration → QrShare → Enable
- On the same page → Textfield `Share Custom Qr Url` set it to your custom URL serving the media e.g.: `http://localhost:8000/media/full/{identifier}`

## Setup the QR-Shareservice (dl.php, removed in v9)

### Working Principle

It's developed with ease of use in mind and shall work on most systems, even if the photobooth's internet connection is firewalled, as with cellular services.
Once set up, the principle is as follows:

- Photobooth starts and creates a long-term connection via internet (Wi-Fi, Ethernet or cellular) to a PHP script on your webhosting service.
- Now if a QR code is scanned, the PHP script sends an upload request via the long-term connection to the photobooth
- the photobooth uploads the requested file
- once upload is finished, the image is displayed to the user

### Setup

- [download dl.php](https://github.com/photobooth-app/photobooth-app/blob/v7-oldstable/extras/shareservice/dl.php)
- Edit the config variables on top of dl.php. See the comments in dl.php for reference.
- Place the edited dl.php on a public server, for example your shared hoster. The server must be available to the photobooth and the users downloading photos later.
- Enable the qr share service in the admin config
- Pair the dl.php script with the photobooth app by configuring the qr shareservice settings in photobooth admin config, tab common:
    - Set shareservice_apikey to same value as in dl.php
    - Set shareservice_url to the public URL pointing to the dl.php script.
    - Choose whether to download the original file or the full processed version.
- Now restart the photobooth app and try to scan a QR code in the gallery.

### Troubleshooting

- Check the PHP error log in the folder where dl.php is located.
- Ensure the dl.php directory has write-permission for the webserver.
- Check the photobooth error log.
- nginx needs to be [configured for longrunning http-requests](https://github.com/photobooth-app/photobooth-app/issues/140#issuecomment-1856841684)
