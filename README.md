# ImpBox32

<center><img src="img/rev3.jpg"></center>

This device started as a sort of "BBS with music" via proprietary protocol over TCP/IP (WiFi) using [IMP Software](http://aminet.net/package/mus/play/imp3), and no general-purpose TCP/IP network interface was ever released by original authors. In the original GitHub (and Aminet) a very outdated firmware & software version are include: here, a recent updated from live network can be found in `Imp3` directory (hunk Amiga executable).

## Using the IMP firmware

### Flashing the device

Flash the device with firmware from `firmware_impbox` directory - you can use RX/TX pin header for this using typical ESP32 tooling.
Assuming that your COM port is /dev/ttyUSB0:

```plain
esptool --chip esp32 --port /dev/ttyUSB0 --baud 921600 --before default_reset --after hard_reset write_flash -z --flash_mode dio --flash_freq 80m --flash_size 4MB \
0x1000 bootloader.bin \
0x8000 partitions.bin \
0xe000 boot_app0.bin \
0x10000 fw_36.bin
```

The IMP firmware (like software) automatically updates itself via obfuscated proprietary protocol: no real authentication / crypto is used. Beware.
`fw_36.bin` is the old, original firmware, and it's nearly a stub. On `firmware_impbox` directory you will also find all known firmwares distributed, up to the version 50.

### Using with IMP3 with the original "BBS-like" firmware

The firmware makes use of SD1306 or compatible OLED I2C display - be sure to connect one at least during registration and configuration phase.

The IMP firmware requires a "registration key", a random number, annotated on their servers, that the authors uses as an "authorized handle" to let you log on their private network, that are hosted on home Internet lines in Poland.

If you are interested in this project, look at the original GitHub pages: [IMP Software](https://github.com/AmigaPorts/ImpBox32).

## Using the universal firmware

No "universale" TCP/IP firmware was ever released, and this unit is just like a futile device. As I don't want crap on my computer lab, I will create the firmware soon.
