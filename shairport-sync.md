# AirPlay with shairport-sync alongside MPD

shairport-sync and MPD run in parallel, but only one of them can play at a time.
Both open the DAC directly as `hw:0,0`, which allows a single user. When AirPlay
starts, a hook script pauses MPD; when the AirPlay session ends, it resumes MPD.

The player uses classic AirPlay (AirPlay 1): lossless ALAC, 16-bit/44.1 kHz.

> Status: checked against the Buildroot 2026.11, shairport-sync 5.6.3 and
> MPD 0.25.2 sources. Not yet tested on hardware.

## How the handover works

```mermaid
sequenceDiagram
    participant P as Phone
    participant S as shairport-sync
    participant H as mpd-airplay
    participant M as MPD
    participant D as DAC (hw:0,0)
    M->>D: playing
    P->>S: start AirPlay
    S->>H: start
    H->>M: mpc pause
    M->>D: close
    H-->>S: DAC is free
    S->>D: open and play
    P->>S: end AirPlay session
    S->>D: close
    S->>H: stop
    H->>M: mpc play
    M->>D: open and play
```

MPD closes the ALSA device on pause by default (`close_on_pause`), so the daemon
does not need to be stopped. MPD is resumed only if the script paused it.

## Buildroot configuration

Add to `rpi3_64_defconfig` and `rpi4_64_defconfig`:

```
BR2_PACKAGE_DBUS=y
BR2_PACKAGE_AVAHI=y
# BR2_PACKAGE_AVAHI_AUTOIPD is not set
BR2_PACKAGE_AVAHI_DAEMON=y
BR2_PACKAGE_SHAIRPORT_SYNC=y
BR2_PACKAGE_SHAIRPORT_SYNC_LIBSOXR=y
```

`AVAHI_DAEMON` is required: it selects libdaemon. Without libdaemon,
shairport-sync rejects the `-d` option used by `S99shairport-sync` and exits at boot.

`AVAHI_AUTOIPD` must be switched off explicitly because it defaults to `y` once Avahi is
enabled. Buildroot's udhcpc script would then assign a 169.254.x.x address whenever the
first DHCP attempt fails, and `S90upmpdcli-ip` would pick that address up. After changing
this option, do a clean build; otherwise the old `avahi-autoipd` binary stays in the image:

```sh
make PLATFORM=RPI3_64 clean-config build install
```

## Root filesystem overlay

Add these files to `board/rpi3-64/rootfs-overlay` and `board/rpi4-64/rootfs-overlay`.

### `/etc/shairport-sync.conf`

```
general = {
    name = "%H";
    ignore_volume_control = "yes";
};
alsa = {
    output_device = "hw:0,0";
};
sessioncontrol = {
    run_this_before_play_begins = "/usr/bin/mpd-airplay start";
    run_this_after_play_ends = "/usr/bin/mpd-airplay stop";
    wait_for_completion = "yes";
};
```

The `play_begins` / `play_ends` hooks run before the DAC is opened and after it is closed,
so MPD never competes with shairport-sync for the device.

`ignore_volume_control = "yes"` plays AirPlay at 100%, the same level as MPD. The phone's
volume slider has no effect, so **the amplifier must have its own volume control**.
`default_airplay_volume = 0.0` is not a substitute: it is only a suggestion that the phone
can override when it connects.

Keep `disable_standby_mode` at its default (`never`). With `always`,
shairport-sync holds the DAC open and MPD cannot play.

### `/usr/bin/mpd-airplay` (mode 0755)

```sh
#!/bin/sh
# start: pause MPD and wait until it has released hw:0,0; stop: resume it
FLAG=/var/run/mpd-paused-by-airplay
PCM=/proc/asound/card0/pcm0p/sub0/status

wait_closed() {
	n=0
	while [ "$(cat $PCM 2>/dev/null)" != "closed" ] && [ $n -lt 20 ]; do
		sleep 0.1
		n=$((n + 1))
	done
}

case "$1" in
start)
	if mpc status | grep -q '\[playing\]'; then
		mpc -q pause && touch $FLAG
		wait_closed
	fi
	;;
stop)
	[ -f $FLAG ] || exit 0
	rm -f $FLAG
	wait_closed
	mpc status | grep -q '\[paused\]' && mpc -q play
	;;
esac
exit 0
```

### `/etc/init.d/S99shairport-sync` (mode 0755)

Buildroot's script waits only 1 second between stop and start. If the old process is still
shutting down, `restart` reports `FAIL`. This version waits up to 10 seconds for it to exit:

```sh
#! /bin/sh

# Additional options that are passed to Shairport Sync
OPTIONS="-d"

case "$1" in
    start)
	printf "Starting shairport-sync: "
	start-stop-daemon -S -q --exec /usr/bin/shairport-sync -- $OPTIONS
	[ $? = 0 ] && echo "OK" || echo "FAIL"
	;;
    stop)
	printf "Stopping shairport-sync: "
	start-stop-daemon -K -q --exec /usr/bin/shairport-sync \
		-p /var/run/shairport-sync/shairport-sync.pid
	[ $? = 0 ] && echo "OK" || echo "FAIL"
	;;
    restart)
	$0 stop
	n=0
	while pidof shairport-sync >/dev/null && [ $n -lt 10 ]; do
		sleep 1
		n=$((n + 1))
	done
	$0 start
	;;
    *)
	echo "Usage: $0 {start|stop|restart}"
	exit 1
	;;
esac
```

### Show the IP address in the AirPlay name

`name` only supports the placeholders `%h`, `%H` (hostname) and `%v`, `%V` (version),
so the IP address is inserted at boot. `/etc/init.d/S90upmpdcli-ip` already determines
`$IP_ADDR` and runs before `S99shairport-sync`. Extend it as follows (use `RPI3` in the
rpi3-64 overlay):

```sh
SHAIRPORT_CONF="/etc/shairport-sync.conf"
AIRPLAY_NAME="AIRPLAY-RPI4-$IP_ADDR"

case "$1" in
	start)
        sed -i "s|.*\bfriendlyname\b.*|friendlyname = $UPNP_NAME|" $UPMDDCLI_CONF
        sed -i "s|.*\bohproductroom\b.*|ohproductroom = $UPNP_NAME|" $UPMDDCLI_CONF
        sed -i "s|^[[:space:]]*name = .*|    name = \"$AIRPLAY_NAME\";|" $SHAIRPORT_CONF
        true;;
```

Also ignore link-local addresses in the same script and wait longer for a slow DHCP
server. Replace the wait loop and the `IP_ADDR` line with:

```sh
get_ip() {
	ip addr show $IFACE_NAME | grep 'inet ' | grep -v 'inet 169\.254\.' | awk '{print $2}' | cut -d/ -f1 | head -n 1
}

COUNTER=0
# wait max 60 seconds
while [ $COUNTER -lt 60 -a -z "$(get_ip)" ]; do
  echo "The network is not up yet [$COUNTER] seconds" | logger -t "S90upmpdcli-ip"
  sleep 1
  let COUNTER=COUNTER+1
done

ip addr 2>&1 | logger -t "S90upmpdcli-ip"

IP_ADDR=$(get_ip)
```

The player then appears as, for example, `AIRPLAY-RPI4-192.168.1.42` (maximum 50 characters).

- The `sed` line needs the overlay `shairport-sync.conf` above. In the stock file the
  `name` line is commented out, so nothing would be replaced.
- The name is set only at boot. After an IP address change, reboot or run:

  ```sh
  /etc/init.d/S90upmpdcli-ip start
  /etc/init.d/S99shairport-sync restart
  ```

- If there is no address after 60 seconds, the name ends in a bare `-`.

## Limitations

- **One direction only:** starting MPD while AirPlay is playing fails with
  "Device or resource busy".
- **Volume:** AirPlay always plays at full level. Volume is set on the amplifier only.
- **Pausing on the phone:** MPD stays paused while the phone is only paused. It resumes
  when the phone ends the session, for example by selecting another output.
- **No mixing:** ALSA `dmix` would allow simultaneous playback, but it resamples
  everything to one fixed rate, so MPD output is no longer bit-perfect.

## Switching to AirPlay 2

AirPlay 2 adds multi-room playback from iPhone and iPad, but the source may send lossy AAC
instead of ALAC. To enable it, add this to the defconfig and do a clean build:

```
BR2_PACKAGE_SHAIRPORT_SYNC_AIRPLAY2=y
```

This also installs the NQPTP timing daemon, which needs UDP ports 319 and 320. The MPD
hooks work unchanged.

## Troubleshooting

```sh
cat /proc/asound/card0/pcm0p/sub0/status   # "closed" when nobody holds the DAC
ps | grep -E 'mpd|shairport|avahi'
```

The shairport-sync daemon does not write to `/var/log/messages`. To see its messages, run
it in the foreground:

```sh
/etc/init.d/S99shairport-sync stop
/usr/bin/shairport-sync -vvv
```

An error such as `duplicate setting name` means `shairport-sync.conf` contains the same
section twice, for example two `general` blocks.
