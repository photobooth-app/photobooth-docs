# Wi-Fi and Hotspot

At home, prefer your local Wi-Fi with endless data. If it is not available, connect to a mobile hotspot for online sync.

Raspberry Pi OS manages networks with NetworkManager. Add both networks while they are in range:

```sh
sudo nmcli device wifi connect "homewifi" password "passwordOfhomewifi"
sudo nmcli device wifi connect "mobileexpensivewifi" password "passwordOfmobileexpensivewifi"
```

Then set the priorities. The network with the higher value is preferred:

```sh
sudo nmcli connection modify "homewifi" connection.autoconnect-priority 10
sudo nmcli connection modify "mobileexpensivewifi" connection.autoconnect-priority 5
```

The connection is usually named like the network. `nmcli connection show` lists the names, for example if a network was set up with the Raspberry Pi Imager.
