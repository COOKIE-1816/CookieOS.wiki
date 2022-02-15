> After exitinig COSIU, there is no point of configuring already installed system. Please read [how to modify existing using COSIU]() or [how to modify config using command prompt]() if that is what you are actually looking for.

Let`s begin with configuration. Generate [config files]()
```bash
gen -ver 1 -arch x64
```
# Configuring [base]()
## Installing drivers
To install additional drivers, you should insert disk and run:
```bash
pkg -i --drivers -f /mnt/cdrom
```
## Modify fstab
Maybe, you want to change [mount settings](), if yes, edit [fstab]():
```
manconf --fstab
```
## Change device type
Default [device type]() is set to desktop. To change it run this:
```bash
devtype -s --laptop
```
# Configuring [network]()
Network is important for some software or [packer]() to work. To automatically connect to network add a wifi connection
```bash
network --use-wifi
```
```bash
wifi --ssid myWifi
wifi --security-wpa2-psk
wifi --password myPassword
```
If you are going to use wired network, use
```bash
network --use-wired
```
# Configuring location and time
```bash
loc --czech-europe
```
If [hw clock]() uses local time, run
```bash
time --hw-clock-localtime
```
Else:
```bash
time --hw-clock-utc
```
# Appearance
You can modify a wallpaper
```
wall -n -f /home/cookie/Pictures/myWallpaper.png
```