# Raspberry Pi 3 setup notes for the 3D Scanner module

These notes cover a specific, reproducible failure mode of the 3D Scanner
module (laser turns on, head positions correctly, but no scan progress is
ever made) on machines that have been upgraded from the original Raspberry
Pi (Model B) to a **Raspberry Pi 3**, a community-supported retrofit for
older FABtotum units.

On the Pi 3, the camera (CSI, used by the scanner for photo capture) and
the serial link to the Totumduino (used for motion/laser control) compete
for the same limited resources, and getting both working together requires
a specific combination of settings. Getting only one of them half-right
produces exactly the symptom above: the scan "hangs" with the head
positioned and the laser on, and `/var/log/fabui/FabtotumServices.log`
fills with repeated `Command aborted. [M105]`.

## Symptom 1: camera fails with `ENOSPC`

```
mmal: mmal_vc_port_enable: failed to enable port vc.null_sink:in:0(OPQV): ENOSPC
```

Cause: `gpu_mem` in `config.txt` is too low for the PiCamera v2
preview+capture pipeline used by `s_scan.py` (`from picamera import
PiCamera`). `gpu_mem=128` (a common default) is **not** enough once
`start_x=1` is enabled.

Fix: raise `gpu_mem` to at least `256`.

## Symptom 2: serial communication breaks down once the camera is enabled

With the camera working (`start_x=1`, `gpu_mem=256`), serial communication
with the Totumduino becomes unreliable or stops completely, logged as
repeated `Command aborted. [M105]` right after the laser fires for the
first photo.

Root cause: on a Raspberry Pi 3, GPIO pins 14/15 (used for the serial link
to the Totumduino) default to the **mini-UART** (`ttyS0`), a lightweight
UART whose baud rate is tied to the CPU core clock and which has **no
hardware FIFO buffer** — it is much more sensitive to electrical noise
(e.g. from the laser firing) than the **full UART** (PL011, `ttyAMA0`,
32-byte FIFO), which by default is reserved for Bluetooth.

Two device-tree overlays can move Bluetooth off `ttyAMA0` and free it up
for the GPIO pins:

- `dtoverlay=pi3-disable-bt` — disables Bluetooth entirely.
- `dtoverlay=pi3-miniuart-bt` — moves Bluetooth onto the mini-UART instead.

**Both overlays assign `ttyAMA0` (the full UART) to GPIO 14/15.** The only
difference between them is what happens to Bluetooth, not which UART the
GPIO pins get — this is a common point of confusion in forum posts and in
the overlay documentation.

## Working configuration

`/boot/config.txt` (on this image, the live boot partition is mounted at
`/mnt/live/mnt/boot/config.txt`, FAT32, normally read-only — remount with
`mount -o remount,rw /mnt/live/mnt/boot` before editing, and
`mount -o remount,ro` afterwards):

```
# Camera
gpu_mem=256
start_x=1

# UART 250k baud rate support
init_uart_clock=4000000

# RPi3 UART1 workaround
enable_uart=1

core_freq=250
dtoverlay=pi3-miniuart-bt
```

`/var/lib/fabui/serial.ini`:

```ini
[serial]
baud = 250000
port = /dev/ttyAMA0
```

`port = /dev/ttyAMA0` is correct here precisely *because* of the
`pi3-miniuart-bt` overlay above — it is not a typo and not what you'd
naively guess from the overlay's name.

## If the Pi stops booting after a config.txt change

A wrong `config.txt` combination (in particular `start_x=1` without
enough `gpu_mem`, or with the camera firmware files missing) can leave the
Pi unresponsive on the network (no ping, LEDs stuck). Recovery:

1. Power off, remove the SD card, mount it on another computer (it shows
   up as a small FAT32 `boot` volume).
2. Edit/restore `config.txt` from a backup, or comment out the offending
   line.
3. Re-insert the SD card and power the Pi back on.

It's worth keeping a `config.txt.bak` copy of a known-good configuration
before experimenting further.

## Related software fix

Getting the hardware/firmware layer above right is necessary but not
sufficient — there is also a software bug in `s_scan.py` that causes the
exact same symptom (hang after the first laser-on) even with correct
serial settings. See the fix for the missing `images/` scan directory in
`fabui/ext/py/s_scan.py` (recreates the directory removed by
`clear_big_temp()` before each scan starts).
