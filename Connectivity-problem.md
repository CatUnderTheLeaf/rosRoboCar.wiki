### How to find your car on the competition site

* on SD card in the boot folder create a `wpa_supplicant.conf` file, add there
```
country=<2 letter country code>
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="<your network name>"
    psk="<your password>"
}

```

* on your PC go to terminal and run `donkey findcar` command, if you have windows or wsl install [nmap](https://nmap.org/download.html#windows) and run `nmap -sn <YOUR_IP>/24` command, it will list all hosts in the network that are up. IP above "(Raspberry Pi Foundation)" is your car's IP.