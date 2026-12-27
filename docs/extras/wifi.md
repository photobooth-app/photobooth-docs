# Wi-Fi and Hotspot

Set Raspberry Pi OS to prefer your home Wi-Fi and use a mobile hotspot for online sync when you're away.

Add both networks to NetworkManager while they're in range. Replace the example network names and passwords with your own.

```sh
sudo nmcli device wifi connect "homewifi" password "passwordOfhomewifi"
sudo nmcli device wifi connect "mobileexpensivewifi" password "passwordOfmobileexpensivewifi"
```

Set a higher priority for your home network. In this example, the home network has priority 10 and the hotspot has priority 5.

```sh
sudo nmcli connection modify "homewifi" connection.autoconnect-priority 10
sudo nmcli connection modify "mobileexpensivewifi" connection.autoconnect-priority 5
```

The connection is usually given the same name as the network. `nmcli connection show` lists the names, for example, if a network was set up with the Raspberry Pi Imager.
