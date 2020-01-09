How to set the timezone

1. Connect to the camera via SSH or Telnet. The default password for user root is blank (leave it empty).
2. Get your timezone string from [this page](https://oldwiki.archive.openwrt.org/doc/uci/system#time_zones).
3. Run
```
echo yourTZstring > /etc/TZ
```
e.g. for Europe/Rome set `echo CET-1CEST,M3.5.0,M10.5.0/3 > /etc/TZ`

4. Reboot the camera:
```
sync
reboot -f
```
