# ImpBox32

<center><img src="img/rev3.jpg"></center>

This device started as a sort of "BBS with music" via proprietary protocol over TCP/IP (WiFi) using [IMP Software](http://aminet.net/package/mus/play/imp3), and no general-purpose TCP/IP network interface was ever released by original authors. A pretty recent updated from live network executable can be found in Imp3/ directory.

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

The IMP firmware automatically updates itself via obfuscated proprietary protocol, and the old, original firmware fw_36.bin is nearly a stub. On firmware_impbox/ you will also find all known firmwares distributed, up to the version 50.

### Using with IMP3 with the original "BBS-like" firmware

The firmware makes use of SD1306 or compatible OLED I2C display - be sure to connect one at least during registration and configuration phase.

The IMP firmware requires inputing registration key.
If you've built the device for yourself, contact Juen on EAB for getting one.
If you're considering building and selling a batch of devices, ask Juen first to discuss terms on getting keys for them.
See messages displayed on OLED for detailed instructions on how to enter your key.

to configure WiFi network, use following commands:

```plain
imp3 ibcs your_ssid
imp3 ibcp your_password
imp3 ibcc your_key
```

Device stores the key as well as network parameters in its flash memory, hence configuration needs to be done only once.
Once configured, to launch IMP, type:

```plain
imp3 ib
```

## Using the universal firmware

No "universale" TCP/IP firmware was ever released, and this unit is just like a futile device. As I don't want crap on my computer lab, I will create the firmware soon.
