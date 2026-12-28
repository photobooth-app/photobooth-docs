# Troubleshooting

## Gather information to troubleshoot

If the Admin Center still opens, look at [**Logs**](../setup/configuration/admincenter.md#logs) first. Otherwise, read the log files. The app writes one per day to the `log/` folder in its [data folder](../reference/datastorage.md). On Windows, that is `photobooth-data\log` in your user folder.

The following Linux commands help to track down issues:

```bash
# log files from service (last 200 lines)
journalctl --user --unit=photobooth-app -n 200 --no-pager

# log files created by photobooth every day
ls ~/photobooth-data/log/
cat ~/photobooth-data/log/photobooth_$(date +%Y%m%d).log

# check CmaFree especially for Arducams if low:
cat /proc/meminfo
```

## Manually start the app

First open <http://localhost:8000> on the booth. If the home screen appears, the app is already running. To restart it by hand, stop the existing copy first.

- **Started in a terminal or PowerShell** — press **Ctrl+C** in that window and wait for the prompt.
- **Installed as a Linux service** — run `systemctl --user stop photobooth-app.service`. If the service keeps failing, check the [service logs](#gather-information-to-troubleshoot).
- **Never started successfully** — go straight to the commands below.

Use the same [data folder](../reference/datastorage.md) you used during installation. If you chose a different folder, adjust the path before running these commands. Watch the terminal for errors.

::: code-group

```bash [Linux and macOS]
cd ~/photobooth-data && photobooth
```

```powershell [Windows]
Set-Location "$HOME\photobooth-data" -ErrorAction Stop
py -m photobooth
```

:::

Leave the window open and reload <http://localhost:8000>. When you finish troubleshooting, press **Ctrl+C** before [restarting the Linux service](../setup/installation.md#start-stop-the-service) if you normally use one.

If you need help interpreting an error, include the message in a [discussion](https://github.com/photobooth-app/photobooth-app/discussions).

## Bind error during app startup

Run only one instance of the app at a time. Devices such as USB cameras may allow only one connection. If another process already uses port `8000`, you may see this error.

```txt
[Errno 98] error while attempting to bind on address ('0.0.0.0', 8000): address already in use
```

If <http://localhost:8000> opens the booth, use that copy or [stop it before restarting](#manually-start-the-app). If another application needs that port, try the booth on port `8001` from your data folder. Run `photobooth --port 8001` on Linux or macOS, or `py -m photobooth --port 8001` on Windows. Open <http://localhost:8001> and use the same port for the Admin Center and any local QR links. This change only applies to that launch.
