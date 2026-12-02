# Wireless Networking Labs — Ubuntu

## Inspect Wi-Fi device and connection
```bash
nmcli device status
nmcli connection show --active
nmcli -f IN-USE,SSID,BSSID,CHAN,RATE,SIGNAL dev wifi list
```

## Inspect wireless interfaces
```bash
ip -br link
iw dev
```
`iw` may need installation.

## Observe signal and environment
Compare signal strength and channel information at different locations. Do not publish nearby SSIDs/BSSIDs or other identifying network details.
