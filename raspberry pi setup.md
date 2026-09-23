## Headless Wifi Config

mount the sdcard and create a new text file called `wpa_supplicant.conf`

```
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
scan_ssid=1
ssid="wifi name"
psk="wifi password"
}
```

## Scanning for Pi

```
ping guyute.local
```
