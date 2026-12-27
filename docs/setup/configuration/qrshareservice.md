# Share using QR Codes

Guests scan a QR code in the gallery to download a photo to their phone. You can upload photos on demand, upload every capture or serve photos over local Wi-Fi.

<figure>
  <img alt="Gallery photo with its download QR code" src="/assets/screenshots/gallery_detail.png" width="500">
  <figcaption>Users scan the QR code to download the displayed image on their mobile.</figcaption>
</figure>

A QR code can open the image directly or display it on a **sharepage**. On HTTPS pages in browsers that support the Web Share API, the sharepage adds a **Share** button so guests can send the image to a messaging or social media app.

<figure>
  <div class="phone-pair">
    <img src="./assets/downloadportal-screenshot-loaded.jpg" alt="Photo and Share button on the sharepage">
    <img src="./assets/downloadportal-screenshot-share.jpg" alt="Phone menu with sharing options">
  </div>
  <figcaption>Tapping Share on the sharepage (left) opens the phone’s share menu (right).</figcaption>
</figure>

The sharepage is a single [HTML file](https://github.com/photobooth-app/photobooth-app/tree/main/src/web/sharepage). The sharepage checks that its hostname matches the media URL's hostname. For local sharing, the booth already serves both.

## Choose a sharing method {#options-to-provide-media-files}

| Method | When to use it | Requirements |
| --- | --- | --- |
| [A. On demand](#option-a-share-on-demand-qr-codes) | Save bandwidth by uploading only the photos guests request. New uploads require the booth to be running. | Internet access, PHP hosting, FTP and [Rclone setup](./synchronize.md) |
| [B. Full sync](#option-b-full-sync-qr-codes) | Upload every capture immediately for sharing and backup. Regular sync can retry missed uploads. | Internet access and [Rclone setup](./synchronize.md) with a [supported storage provider](https://rclone.org/overview/) |
| [C. Local Wi-Fi](#option-c-your-custom-solution) | Share without internet access or cloud uploads. Guests must be able to reach the booth. | A shared local network and a custom QR URL |

Complete one of the setups below, then check these settings in the Admin Center.

1. In **Configuration → Synchronizer → Common**, turn on **Enabled** and **Enable Share Links**.
2. In **Configuration → App → User Interface**, keep **Show QR Code in Gallery** enabled.
3. Save your changes and open a photo in the gallery. Scan its code from a phone and test the download.

By default, the app hides links if the server doesn't respond or returns a 5xx error. This check tests reachability only. Even a 404 response can pass while a file is uploading.

For options A and B, guests need internet access to download photos. Consider your privacy obligations, including GDPR where applicable, before uploading photos to an online service.

Unsure which option fits your event? [Start a discussion](https://github.com/photobooth-app/photobooth-app/discussions).

## Option A: Share on Demand QR codes

In the following tutorial, we set up the on-demand service using [bplaced.net freestyle hosting](https://www.bplaced.net/freestyle). Feel free to choose a different provider that has FTP and PHP available.

### Hosting Services

Choose a host that supports PHP 8 and FTP uploads. Bot detection can block automated requests, as it does on InfinityFree.

Browsers require TLS/SSL to display the **Share** button. The free bplaced plan in this example lacks SSL, so choose a host with HTTPS if you need that button.

### Setup Share on Demand

After registering for the bplaced free-tier service, you need to set up the FTP server as a remote in Rclone.

![bplaced ftp dashboard](./assets/synchronizer-ondemand-bplaced-ftp.png)

1. Find your FTP credentials in the bplaced dashboard shown above.
2. Start the app and enable both the Synchronizer plugin and the Rclone web interface.
3. On the photobooth, open the [Rclone dashboard](http://127.0.0.1:5573/login?url=http://127.0.0.1:5572).
4. In **Remotes**, create an FTP remote with your credentials. Use the screenshot below as a guide.

![rclone webui remote config for ftp](./assets/synchronizer-ondemand-bplaced-rcloneremote.png)

Open **Explorer** and select the remote. If the directory opens, the connection works. The directory may be empty or contain files from the hosting provider.

![rclone webui remote explorer](./assets/synchronizer-ondemand-bplaced-explorer.png)

In **Configuration → Synchronizer → On-Demand Share**, turn on **Enabled** and set these fields.

- **Name** — Choose the FTP remote, including its trailing colon (for example, `photos:`).
- **Subfolder** — Enter the public directory on the host. This example uses `./www/`.
- **Base URL** — Enter the public URL of that directory, for example `https://photos.example.com/`. The booth and guests' phones must both be able to reach it.

For on-demand uploads only, leave this destination disabled under **Remotes**. Enabling regular or immediate sync there would upload files independently of QR requests.

![app config for the on-demand share service](./assets/synchronizer-ondemand-settings.png)

Click **Save** and watch the logs as the services reload. The app tries to install `api.php` and `index.html` automatically. Look for startup messages like these.

```txt
2026-08-08 11:50:22,883 [    INFO] Access Rclone using the following link http://127.0.0.1:5573/login?url=http%3A%2F%2F127.0.0.1%3A5572 (api.py)
2026-08-08 11:50:23,000 [    INFO] rclone is operational now (api.py)
2026-08-08 11:50:23,001 [    INFO] starting ShareOnDemand worker_thread (shareondemand.py)
2026-08-08 11:50:23,001 [   DEBUG] ShareOnDemandService started using endpoint baseurl http://photobooth.bplaced.net. (shareondemand.py)

```

And whenever a QR code is scanned, the request is logged:

```

2026-08-08 12:29:40,368 [   DEBUG] generating shareondemand qr links for f2cc8a97-7539-424d-bffe-3a2c471b6a5b (shareondemand.py:103)
2026-08-08 12:29:45,662 [   DEBUG] got upload job, id f2cc8a97-7539-424d-bffe-3a2c471b6a5b (shareondemand.py:171)
2026-08-08 12:29:45,712 [    INFO] Uploading <Mediaitem> (20260808-090647-566475.jpg) (shareondemand.py:185)
2026-08-08 12:29:45,908 [   DEBUG] upload took 0.2s, answer from server: {"detail":"ok","type":"message"} (shareondemand.py:213)

```

If there are issues, please go to GitHub Discussions to research or post an issue.

## Option B: Full Sync QR codes

[Set up synchronization](./synchronize.md). In **Configuration → Synchronizer → Remotes**, enable the destination and turn on **Enable Immediate Sync** so each new photo uploads promptly. The app can generate a link before the upload finishes.

::: warning
Full sync copies the `media` tree, including original captures. Check which folders your web server exposes before sharing a public URL. A QR code for a processed photo doesn't restrict access to other files.
:::

- **FTP or S3** — Use the sharepage to display photos when your storage provider has no built-in viewer.
- **Nextcloud or Google Photos** — Point the QR code directly to the image URL to use the provider's viewer.

### Setup using the Sharepage (Example using FTP)

In **Configuration → Synchronizer → Remotes**, enable **Enable Immediate Sync** and **Enable Sharepage Sync** for the FTP destination. The app copies `index.html` to the destination subfolder at startup.

If your web server serves that subfolder at `https://photos.example.com`, use these settings under **Share Link**.

| Setting | Value |
| --- | --- |
| Enabled | On |
| Manual Public Link | `https://photos.example.com/media/processed_full/{filename}` |
| Use Sharepage | On |
| Sharepage URL | `https://photos.example.com` |

The app replaces `{filename}` with the processed file's name. Replace the example hostname in both URLs.

![setup the shareconfig via http for an ftp server](./assets/synchronizer-shareconfig-http.png)

### Setup without Sharepage (Example using Nextcloud)

In **Configuration → Synchronizer → Remotes**, turn on **Enable Immediate Sync** and turn off **Enable Sharepage Sync** for the Nextcloud destination.

Create a public folder link in Nextcloud. For example, if the link is `https://nextcloud.example.com/index.php/s/B7Ti5mp4JtYpktP`, the share ID is `B7Ti5mp4JtYpktP`. Use your own hostname and share ID in the following **Share Link** settings.

| Setting | Value |
| --- | --- |
| Enabled | On |
| Manual Public Link | `https://nextcloud.example.com/public.php/dav/files/B7Ti5mp4JtYpktP/media/processed_full/{filename}` |
| Use Sharepage | Off |
| Sharepage URL | Leave empty |

![setup the shareconfig for a nextcloud remote](./assets/synchronizer-shareconfig-nextcloud.png)

## Option C: Local Wi-Fi {#option-c-your-custom-solution}

For local sharing, connect the photobooth and guests' phones to a network that lets phones reach the booth. No cloud remote is required. The Synchronizer plugin still generates the QR code.

First, find the booth’s local IPv4 address. Run `hostname -I` on Linux or `ipconfig` on Windows and look for the address of the connected adapter. On a Mac, the address is shown in the network settings. For example, if it is `192.168.1.42`, open `http://192.168.1.42:8000` on the phone. If the home screen doesn’t load, check whether the Wi-Fi network isolates devices from each other. A QR code will only work once the phone can reach that address.

1. Open **Configuration → Synchronizer → Common**.
2. Turn on **Enabled**, **Enable Share Links** and **Use Custom QR URL**.
3. Set **Custom QR URL** and save. For example, if phones can reach the booth at `photobooth:8000`, use the following template.

```text
http://photobooth:8000/sharepage/#?url=http://photobooth:8000/media/full/{identifier}?rev={revision}
```

Replace both occurrences of `photobooth:8000` with the same reachable hostname or IP address and port. The app substitutes the item's UUID for `{identifier}` and its revision for `{revision}` so edits refresh in the browser. The optional `{filename}` placeholder is for custom servers that use filenames. The [built-in media route](../../reference/datastorage.md) uses the UUID.

Keep **Show QR Code in Gallery** enabled under **Configuration → App → User Interface**. Open a photo in the gallery and scan its code from the phone. Check that the correct photo downloads. The address can change after a restart or on another network. Reserve it for the booth in your router, or check it before each event and update both occurrences in the template.

The built-in sharepage supports downloads over HTTP. Its **Share** button requires HTTPS and browser support for web sharing.
