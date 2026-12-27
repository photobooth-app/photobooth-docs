# Share and Print

A new installation already shows three buttons in the gallery: **Direct Print**, **Print Copies** and **Send Mail**. Their actions only run an example `echo` command, so nothing is printed or sent. Set up the ones you need and hide the others:

- To hide one button, open **Configuration → App → Triggers → UI buttons** and turn off its **Enabled** switch.
- To hide all of them, turn off **Show Share and Print in Gallery** under **Configuration → App → User Interface**.

Then follow [printing](#example-setup-to-print) or [email](#send-photos-by-email). Create one action for each option you want to offer under **Configuration → App → Share**.

In [**Triggers**](./actions.md#triggers), assign a gallery button, keyboard shortcut or [GPIO pin](./gpio.md) (Raspberry Pi only). Add a button for each action you want guests to see in the gallery. You can also start actions through the [API](../../reference/api.md) at `/api/share/...`.

## Working Principle

When a guest shares or prints a gallery item, the app runs the command you configured. The command has to finish within 6 seconds. Otherwise, the app stops it and reports a failure. A print command only needs to queue the job, and the app receives no updates about the job afterwards.

To check the printer **before** sending a job, set **Printer Name** and enable **Check Printer Status**. If the driver reports that the printer is busy or out of paper, the app rejects the request to prevent a backlog. Use `{printer_name}` in the command to pass the configured name.

Set **Max Shares** to limit uses of this action (0 = unlimited). The counter tracks successful command executions per action, so a request for multiple copies counts once.

The configured command is split into an executable and arguments; it is **not run through a shell**. Placeholders such as `{filename}` and user-entered values are passed as single arguments, so values containing spaces remain intact. Shell features such as pipes, redirection, variable expansion, and command chaining are not supported. Put those operations in a separate script and configure the script path and its arguments here.

## Example Setup to Print

First, make a photo print from a terminal on the booth ([Linux](#example-setup-printing-on-linux) or [Windows](#example-setup-printing-on-windows)). Then add the command to the app:

1. Go to **Configuration → App → Share** in the Admin Center and check that **Sharing Enabled** is on.
2. Open the **Printing** action. This is what the **Direct Print** button runs.
3. Enter your command under **Share Command**. The app replaces `{filename}` with the path to the selected image.
4. Set **Share Blocked Time** in seconds. Use `0` to disable the wait between uses of that action.
5. Save, open a photo in the gallery and press **Direct Print**.

To test without using paper, print to a [virtual PDF printer](https://wiki.ubuntuusers.de/CUPS-PDF/).

### Example Setup Printing on Linux

On Linux, printing uses CUPS. Install it and allow your user to manage printers:

```sh
sudo apt -y install cups
sudo usermod -aG lpadmin $USER
```

Log out and back in, then add your printer in the CUPS web interface at <http://localhost:631/admin>. The page only opens on the booth itself by default. Drivers and settings differ between printers. The [printer setup example](../../extras/printerexample.md) walks through a dye-sublimation printer.

List the printer names, then print a photo with [`lp`](https://www.man7.org/linux/man-pages/man1/lp.1.html). Replace `PRINTER_NAME` and use the path of any image on the booth.

```sh
lpstat -p
lp -d PRINTER_NAME -o landscape -o fit-to-page /path/to/photo.jpg
```

Once that works, use this as your **Share Command** and set **Printer Name** to the name of your printer:

```sh
lp -d "{printer_name}" -o landscape -o fit-to-page "{filename}"
```

If you use other commands that work better in your installation, let me know in [GitHub Discussions](https://github.com/photobooth-app/photobooth-app/discussions/).

::: info
You might want to update to more recent driver packages. See the following guide:
<https://www.peachyphotos.com/blog/stories/building-modern-gutenprint/>
Also, you might need a ppd file. Here is one for the [Canon Selphy CP1300](https://github.com/reuterbal/photobooth/blob/master/supplementals/Canon_SELPHY_CP1300.ppd) that works.
:::

### Example Setup Printing on Windows

Set your photo printer as the default printer in Windows. As a first test, use the following command, which prints with mspaint.

If your command contains a Windows path, write it with forward slashes, for example `C:/booth/print.bat`. The app removes single backslashes.

::: code-group

```ps [example command to print on windows]
mspaint /p "{filename}"
```

:::

Once the command works in the terminal, set it in the app, including the `{filename}` placeholder.

If you use other commands that work better in your installation, let me know in [GitHub Discussions](https://github.com/photobooth-app/photobooth-app/discussions/).

## Let guests choose the number of copies

The built-in **Printing copies** action shows a dialog when guests press **Print Copies** in the gallery. Use it as a starting point for a printer that already works from the command line.

1. In **Configuration → App → Share**, open **Printing copies**. Set **Printer Name** to the name of your print queue and turn on **Ask for Parameters**.
2. Set **Dialog Title** to “How many copies?” and **Dialog Button Label** to “Print”. You can also choose a **Dialog Button Icon**.
3. Under **Parameters**, use **Key** `copies`, **Label** `Copies` and **Input Type** `int`. Set **Default** and **Minimum** to `1` and **Maximum** to `3`.
4. On Linux with CUPS, replace the example **Share Command** with the following command.

```sh
lp -d "{printer_name}" -n {copies} "{filename}"
```

5. Save and check that a [gallery button](./actions.md#ui-buttons) points to **Printing copies**. Select a photo and try two copies with a test queue. The app supplies `2` to `-n` and counts one use of the action.

**Input Type** `int` shows plus and minus buttons. The minimum and maximum limit the number. For `input`, the limits apply to the number of characters. For example, use a text field with key `mail` and pass `{mail}` to your mail script. The script must validate the address.

Parameter keys must contain at least four letters or digits. Use the same capitalization inside the braces. Keyboard and GPIO triggers skip the dialog and use the configured defaults.

## Send photos by email

The app can't send email by itself. The **Send Mail** button asks the guest for an address and passes it to your command. Here is a small Python script that sends the photo through your mail provider.

Save it as `send_mail.py` in your home folder, outside the data folder, and fill in your provider's details. Many providers require a separate app password for this.

::: code-group

```python [send_mail.py]
import mimetypes
import smtplib
import sys
from email.message import EmailMessage
from pathlib import Path

SERVER = "smtp.example.com"
PORT = 465  # SSL/TLS
USER = "booth@example.com"
PASSWORD = "your app password"

address, photo = sys.argv[1].strip(), Path(sys.argv[2])
if address.count("@") != 1 or any(char in address for char in ",; "):
    sys.exit("Enter exactly one email address.")

message = EmailMessage()
message["From"] = USER
message["To"] = address
message["Subject"] = "Your photobooth picture"
message.set_content("Here is your picture.")
maintype, subtype = (mimetypes.guess_type(photo)[0] or "application/octet-stream").split("/")
message.add_attachment(photo.read_bytes(), maintype=maintype, subtype=subtype, filename=photo.name)

with smtplib.SMTP_SSL(SERVER, PORT, timeout=5) as smtp:
    smtp.login(USER, PASSWORD)
    smtp.send_message(message)
```

:::

The script contains your password. On Linux, run `chmod 600 ~/send_mail.py` so other users can't read it.

1. In **Configuration → App → Share**, open **Mailing action**.
2. Set **Share Command** to the following. Use the full path to your script, because `~` isn't expanded. On Windows, start the command with `py` instead of `python3`.

    ```sh
    python3 /home/pi/send_mail.py "{mail}" "{filename}"
    ```

3. Under **Parameters**, clear **Default**. It is prefilled with an example address that guests would see.
4. Save, open a photo in the gallery, press **Send Mail** and send it to your own address.

The booth needs internet access, and sending has to finish within 6 seconds. A large video or a slow connection can take longer.

## Share to a Telegram group {#example-share-to-telegram-group}

::: code-group

```bash [/usr/local/bin/send_photo_to_tg] {11-12}
#!/bin/bash
##############################################################
# use arguments:
# first: filename of the image file
# second: caption for the image in telegram
##############################################################

##############################################################
# EDIT BOT INFO BEFORE USE!
##############################################################
BOT_TOKEN="PUT THE BOT TOKEN IN HERE"
CHAT_ID="PUT THE CHAT ID IN HERE"
file_path=""

##############################################################
# Function to send a photo to Telegram
##############################################################
send_photo() {
 local file_path="$1"
 local caption="$2"
 curl -s -X POST "https://api.telegram.org/bot$BOT_TOKEN/sendPhoto" \
 -F "chat_id=$CHAT_ID" \
 -F "photo=@$file_path" \
 -F "caption=$caption"
}

##############################################################
# send the photo
##############################################################
send_photo "$1" "$2" > /dev/null

```

:::

Save the script with `sudo` and make it executable:

```sh
sudo chmod +x /usr/local/bin/send_photo_to_tg
```

Set the following as the command in the configuration of the app:

```sh
/usr/local/bin/send_photo_to_tg {filename} "Here is the photo!"
```

- Reference: [GitHub Discussions, thanks to baumrasen](https://github.com/photobooth-app/photobooth-app/discussions/275#discussioncomment-9582709)

## Troubleshooting

- **Nothing is printed or sent, but there's no error?** The action probably still runs the example `echo` command.
- **The app reports a failure?** Open [**Logs**](./admincenter.md#logs) in the Admin Center and look for `Share command failed`. The command's output follows.
- **The command works in the terminal but not in the app?** Use full paths, and remember that pipes, `~` and variables don't work in **Share Command**.
