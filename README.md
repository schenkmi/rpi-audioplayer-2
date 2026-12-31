# rpi-audioplayer-2
Buildroot based UPnP/Openhome MediaPlayer for Raspberry Pi 64Bit using mpd and upmpdcli.

# Hardware

## KiCad SPDIF hats for RPI

- https://github.com/schenkmi/electronic-projects/tree/main/rpi-hat-spdif/kicad/V9/rpi-hat-spdif
- https://github.com/schenkmi/electronic-projects/tree/main/rpi-hat-spdif/kicad/V9-min/rpi-hat-spdif

# Building

## RPI3
```
cd buildroot
make PLATFORM=RPI3_64
```

## RPI4
```
cd buildroot
make PLATFORM=RPI4_64
```

## Flashing
Please change /dev/sdX with the correct mounting point of your sd card.
```
cd /work/rpi-audioplayer-2
sudo umount /dev/sdX?*
sudo dd if=RPI3_64-sdcard.img of=/dev/sdX bs=1M conv=fdatasync status=progress
```

# Releases

## 2026.12.31

Buildroot:      2026.11
upmpdcli:       1.10.2
libupnpp:       1.0.5
libnpupnp:      6.3.3
mpd:            0.25.2
mpd-mpc:        0.36
shairport-sync: 5.6.3

- Added shairport-sync for AirPlay support.

## 2026.12.17

Buildroot: 2026.11
upmpdcli:  1.10.2
libupnpp:  1.0.5
libnpupnp: 6.3.3
mpd:       0.25.2
mpd-mpc:   0.36

- Added kernel parameter net.ifnames=0 to cmdline.txt to disable predictable network interface names.
- Fix for Invalid ELF header magic: != ELF

## 2026.09.25

Buildroot: 2026.08
upmpdcli:  1.9.18
mpd:       0.24.15

## 2026.04.03

Buildroot: 2026.02
upmpdcli:  1.9.15
mpd:       0.24.8

## 2026.02.01

Buildroot: 2025.11.1
upmpdcli:  1.9.7
mpd:       0.24.6

## 2025.12.19 

Buildroot: 2025.11
upmpdcli:  1.9.7
mpd:       0.24.6

- 64Bit builds only for RPI3 and RPI4
- Encode IP address into renderers name

# Infromations

## Console log
```
sudo picocom -b 115200 /dev/ttyUSB0
```

## Tag release
```bash
git tag -a release_20261231 -m "Release 2026.12.31 Buildroot 2026.11"
git push --tags
```

## Tips & Tricks

### WPA password as hash
```
wpa_passphrase
```
/etc/wpa_supplicant.conf
```
country=CH
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
        ssid="SNK-2.4G"
        psk=YOURPSK
        key_mgmt=WPA-PSK
}
```

### Mount boot partion
```
mkdir /tmp/boot
mount /dev/mmcblk0p1 /tmp/boot/
```


