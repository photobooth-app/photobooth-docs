# Share using QR Codes

Guests scan a QR code in the gallery to download a photo to their phone. You can upload photos on demand, upload every capture or serve photos over local Wi-Fi.

<figure>
  <img src="/assets/screenshots/gallery_detail.png" width="500">
  <figcaption>Users scan the QR code to download the displayed image on their mobile.</figcaption>
</figure>

A QR code can open the image directly or display it on a **sharepage**. The sharepage adds a **Share** button so guests can send the image to a messaging or social media app.

<p style="display: flex;  justify-content: center; gap: 10px;">
  <img src="./assets/downloadportal-screenshot-loaded.jpg" alt="Media loaded screenshot" width="200">
  <img src="./assets/downloadportal-screenshot-share.jpg" alt="Share options screenshot" width="200">
</p>
<figcaption style="text-align: center;">The sharepage with a media file being displayed on the end user's phone (left) and the phone's native share menu (right).</figcaption>

The sharepage is a single [HTML file](https://github.com/photobooth-app/photobooth-app/tree/main/src/web/sharepage). Host it on the same public web server as the media files.

## Choose a sharing method {#options-to-provide-media-files}

| Method | When to use it | Requirements |
| --- | --- | --- |
| [A. On demand](#option-a-share-on-demand-qr-codes) | Save bandwidth by uploading only the photos guests request. QR codes work only while the booth is running. | Internet access, PHP hosting, FTP and [Rclone setup](./synchronize.md) |
| [B. Full sync](#option-b-full-sync-qr-codes) | Upload every capture immediately for sharing and backup. Regular sync can retry missed uploads. | Internet access and [Rclone setup](./synchronize.md) with a [supported storage provider](https://rclone.org/overview/) |
| [C. Local Wi-Fi](#option-c-your-custom-solution) | Share without internet access or cloud uploads. Guests must join the booth's Wi-Fi. | A Wi-Fi hotspot and a custom setup |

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

In the Admin Center, go to **Configuration → Synchronizer** and select the new remote for on-demand sharing. For bplaced, set the subdirectory to `./www/` so the files are publicly accessible.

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

[Set up synchronization](./synchronize.md) and turn on `enable immediate sync` so the app uploads each file as soon as it captures it.

- **FTP or S3** — Use the sharepage to display photos when your storage provider has no built-in viewer.
- **Nextcloud or Google Photos** — Point the QR code directly to the image URL to use the provider's viewer.

### Setup using the Sharepage (Example using FTP)

Please configure the rclone remote as follows:

- `enable immediate sync` true, to upload the media files right after the capture.
- `enable sharepage sync` true, so the sharepage is created and updated as needed on every app startup on the remote.
- In the ShareConfig section:
    - `enabled` true, so this remote is generating a QR code when requested.
    - `manual public link` set to the URL which points to the mediafile on the server. `{filename}` is replaced by the filename when generating the link.
      Example: If you synchronize to `ftp.example.com` and a web server serves the same folder at `https://photos.example.com`, you set the public link to `https://photos.example.com/media/processed_full/{filename}`. The media folder is created during synchronization automatically.
    - `use sharepage` true, so the QR code points to the sharepage configured in the next step instead of displaying only the image.
    - `sharepage url` set to the URL which points to the sharepage on the server. The sharepage needs to be on the same host, which is automatically true if the sharepage is synchronized automatically (`enable sharepage sync`). Usually, the URL is the base of the host, so in this example `https://photos.example.com`.

![setup the shareconfig via http for an ftp server](./assets/synchronizer-shareconfig-http.png)

### Setup without Sharepage (Example using Nextcloud)

Please configure the rclone remote as follows:

- `enable immediate sync` true, to upload the media files right after the capture.
- `enable sharepage sync` false, since there is no way to serve the HTML file using Nextcloud.
- In the ShareConfig section:
    - `enabled` true, so this remote is generating a QR code when requested.
    - `manual public link`: Rclone does not support automatic link creation for Nextcloud (WebDAV). You need to create a share link in the Nextcloud file manager and concatenate the link manually for further use.
      Example: The Nextcloud share-link is `https://nextcloud.example.com/index.php/s/B7Ti5mp4JtYpktP` and allows for public display of the folder's content. This translates to a public link as follows: `https://nextcloud.example.com/public.php/dav/files/B7Ti5mp4JtYpktP/media/processed_full/{filename}`. Remember to replace the share ID in the example link! `{filename}` is replaced by the filename when generating the link. The media folder is created during synchronization automatically.
    - `use sharepage` false, so the QR code points directly to the manual public link.
    - `sharepage url` is not used.

![setup the shareconfig for a nextcloud remote](./assets/synchronizer-shareconfig-nextcloud.png)

## Option C: Your custom solution

If the synchronizer plugin is not what you want, you could deploy your own solution.
For example, create a local Wi-Fi network that allows user access to the photobooth.
Users log in to that Wi-Fi and can download directly from the photobooth without internet services.
Set up the URL for the QR code to point to the image you would like to let the user download.
There are several versions of the images available. See the [list of media item directories](../../reference/datastorage.md).

Below is an example URL to use in the QR code. `{identifier}` is replaced by the item's ID, `{filename}` by the file name and `{revision}` by the item's revision. Replace the IP and port with the actual data.

Custom solutions are outside the scope of the documentation. You need to figure out a way to make the media files accessible.
Then configure the QR code custom URL to point to the corresponding URL.

Setup:

- Admin center → **Configuration → Synchronizer → Common**
    - **Enabled** `true`
    - **Enable Share Links** `true`
    - **Use Custom QR URL** `true`
    - **Custom QR URL** set to your custom URL serving the media, for example, `http://photobooth:8000/sharepage/#?url=http://photobooth:8000/media/full/{identifier}`. The default value should work on your network already as it is generated for you automatically based on the computer's hostname.
