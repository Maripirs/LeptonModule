Wiring the breakout board to a Raspberry Pi
============================================

This wiring puts the breakout board's CS on CE0 (pin 24). Every example in the README's [Tested hardware](../README.md#tested-hardware) section was run with CS on CE0, and raspberrypi_video also with CS on CE1.

![Breakout board to Raspberry Pi wiring, CS on pin 24 (CE0)](wiring.svg)

## Pin table

| Breakout pin | Raspberry Pi header pin | Pi function |
|---|---|---|
| CS | 24 | GPIO8, SPI0 CE0 |
| MOSI | 19 | GPIO10, SPI0 MOSI |
| MISO | 21 | GPIO9, SPI0 MISO |
| CLK | 23 | GPIO11, SPI0 SCLK |
| GND | 6 | Ground |
| VIN | 1 | 3V3 power |
| SDA | 3 | GPIO2, I2C SDA |
| SCL | 5 | GPIO3, I2C SCL |

Raspberry Pi pin numbers are physical positions on the 40-pin header. The breakout pin names are the labels printed on the PureThermal Breakout's header. Its VSYNC and EN pins are left unconnected.

Notes:

- The examples read video over SPI (CS, MISO, CLK). raspberrypi_video also uses I2C (SDA, SCL) for the Perform FFC button and to reboot the Lepton after it loses sync. raspberrypi_capture and v4l2lepton do not use I2C.
- The Lepton does not use MOSI. The FLIR Lepton datasheet says it should be grounded or set low. The table wires it to the Pi's MOSI pin.
- Any ground pin on the header works.

## SPI device and chip select

Linux names each SPI device `/dev/spidevB.C`, for bus B and chip select C. On the Raspberry Pi header, SPI0 CE0 is pin 24 (`/dev/spidev0.0`) and CE1 is pin 26 (`/dev/spidev0.1`). The device an example opens must match the pin the CS wire is on.

| Example | Default device | To change it |
|---|---|---|
| raspberrypi_video | `/dev/spidev0.0` (CE0, pin 24) | `-sd /dev/spidev0.1` |
| raspberrypi_capture | `/dev/spidev0.1` (CE1, pin 26) | `-d /dev/spidev0.0` |
| v4l2lepton | `/dev/spidev0.1` (CE1, pin 26) | `-d /dev/spidev0.0` |

With the wiring above (CS on CE0), run raspberrypi_capture and v4l2lepton with `-d /dev/spidev0.0`. To use CE1 instead, move the CS wire to pin 26 and run raspberrypi_video with `-sd /dev/spidev0.1`.

## Further reading

- SparkFun FLIR Lepton hookup guide (external, not maintained here): https://learn.sparkfun.com/tutorials/flir-lepton-hookup-guide
