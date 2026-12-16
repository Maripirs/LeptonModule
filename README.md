Important Note
============
GroupGets does not provide coding, firmware, or software support of any kind and will not respond to related requests. All software and firmware provided by GroupGets are offered solely as examples or potential starting points. These repositories may be outdated and are not guaranteed to function as intended.

We do not accept returns or offer replacements due to issues related to software, firmware, or code compatibility.

The software is provided "AS IS", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

LeptonModule
============
Example code and hardware files for the FLIR Lepton longwave infrared (LWIR) camera module on a breakout board. The examples read video from the Lepton over SPI (VoSPI) on a Raspberry Pi.

The Lepton 2.0 and 2.5 have 80 x 60 pixels, and the Lepton 3.0 and 3.5 have 160 x 120 pixels. The Lepton 2.5 and 3.5 are radiometric: they can output a temperature for each pixel. FLIR gives their typical accuracy as the greater of ±5 °C or 5% in high gain mode.

## Examples

| Example | What it does | Lepton | Default SPI device | Build |
|---|---|---|---|---|
| [raspberrypi_video](software/raspberrypi_video) | Live video in a Qt window, with a button to run a flat field correction (FFC) over I2C | 2.x (default), 3.x with `-tl 3` | `/dev/spidev0.0` (CE0), change with `-sd` | `qmake && make` (Qt 5) or `qmake6 && make` (Qt 6) |
| [raspberrypi_capture](software/raspberrypi_capture) | Saves one frame as a PGM file | 2.x (default), 3.x with `-tl 3` | `/dev/spidev0.1` (CE1), change with `-d` | `make` |
| [v4l2lepton](software/v4l2lepton) | Streams frames to a v4l2loopback video device, so other programs can open the Lepton like a webcam | 2.x only | `/dev/spidev0.1` (CE1), change with `-d` | `make` |
| [raspberrypi_libs](software/raspberrypi_libs) | The FLIR Lepton SDK, used by raspberrypi_video for I2C commands | | | Built by the raspberrypi_video and v4l2lepton builds |

Each example's README has its options and setup steps.

For Python on Linux, see the pylepton project: https://github.com/groupgets/pylepton

Older examples for other boards (BeagleBone Black, Intel Edison, STM32, Arduino, Windows) and two older Raspberry Pi programs are kept in [software/legacy](software/legacy). They are not maintained or tested. See [software/legacy/README.md](software/legacy/README.md) for their status.

## Quick start on a Raspberry Pi

1. Enable SPI and I2C: run `sudo raspi-config` and select Interface Options > SPI, then Interface Options > I2C. Reboot.
2. Wire the breakout board to the Pi as shown in [docs/wiring.md](docs/wiring.md), with CS on CE0 (pin 24).
3. Install a compiler and Qt 5:
   ```
   sudo apt install build-essential qtbase5-dev
   ```
4. Build raspberrypi_video:
   ```
   cd software/raspberrypi_video
   qmake && make
   ```
5. Run it. For a Lepton 3.x:
   ```
   ./raspberrypi_video -tl 3
   ```
   For a Lepton 2.x, leave out `-tl 3`. On a Raspberry Pi 4, set the CPU governor to `performance` first (see [Troubleshooting](#troubleshooting)).

## raspberrypi_capture

1. Enable SPI: run `sudo raspi-config` and select Interface Options > SPI, or make sure the line `dtparam=spi=on` is not commented out in `/boot/firmware/config.txt` and reboot.
2. Build it: `cd software/raspberrypi_capture` and run `make`.
3. Capture a frame: run `./raspberrypi_capture` for a Lepton 2.x or `./raspberrypi_capture -tl 3` for a Lepton 3.x. The default SPI device is `/dev/spidev0.1` (chip select CE1). If CS is wired to CE0, add `-d /dev/spidev0.0`. Use `sudo` if your user cannot open the SPI device.
4. The frame is saved as `IMG_0000.pgm` (or the lowest unused number up to `IMG_9999.pgm`) in the current directory. You can use GIMP to view it.

## Tested hardware

These combinations were run on the bench with this code or an earlier version of the same changes:

| Example | Raspberry Pi | OS | Lepton | Chip select |
|---|---|---|---|---|
| raspberrypi_video | Raspberry Pi 4 Model B | Debian 13 (trixie), 64-bit | Lepton 3.5 | CE0, and CE1 with `-sd /dev/spidev0.1` |
| raspberrypi_video | Raspberry Pi 4 Model B | Debian 13 (trixie), 64-bit | Lepton 3.0 | CE0 |
| raspberrypi_video | Raspberry Pi 5 | Debian 12 (bookworm) | Lepton 3.5 | CE0, and CE1 with `-sd /dev/spidev0.1` |
| raspberrypi_video | Raspberry Pi 5 | Debian 12 (bookworm) | Lepton 3.0 | CE0 |
| raspberrypi_capture | Raspberry Pi 4 Model B | Debian 13 (trixie), 64-bit | Lepton 3.5 | CE0 with `-d /dev/spidev0.0` |
| raspberrypi_capture | Raspberry Pi 4 Model B | Debian 13 (trixie), 64-bit | Lepton 3.0 | CE0 with `-d /dev/spidev0.0` |
| raspberrypi_capture | Raspberry Pi 5 | Debian 12 (bookworm) | Lepton 3.5 | CE0 with `-d /dev/spidev0.0` |
| raspberrypi_capture | Raspberry Pi 5 | Debian 12 (bookworm) | Lepton 3.0 | CE0 with `-d /dev/spidev0.0` |

The Lepton was on a PureThermal Breakout Board. [docs/wiring.md](docs/wiring.md) shows the wiring with CS on CE0. On the Raspberry Pi 4 these results are with the `performance` CPU governor (see [Troubleshooting](#troubleshooting)).

v4l2lepton is built in CI but was not run on hardware. Other boards, operating systems and Lepton models were not tested.

## Troubleshooting

### The red square stays in raspberrypi_video

The red square in the top-left corner is a placeholder drawn at startup, before any frame arrives. If it stays, no complete frame has been read from the Lepton. Check the wiring, that `-sd` matches the CS wire, and that `-tl 3` is given for a Lepton 3.x. Adding `-d 10` prints the read and sync messages to the terminal. See also the [raspberrypi_video README](software/raspberrypi_video/README.md#troubleshooting).

### SPI device not found (`No such file or directory`)

The SPI device does not exist: SPI is not enabled, or the device path is wrong. raspberrypi_video prints `Error - Could not open SPI device /dev/spidev0.0: No such file or directory`, v4l2lepton prints `Error - Could not open SPI device: No such file or directory`, and raspberrypi_capture prints `can't open device: No such file or directory`. Enable SPI with `sudo raspi-config` (Interface Options > SPI), reboot, and check that `ls /dev/spidev*` lists the device.

### Wrong chip select

The examples do not all open the same device: raspberrypi_video opens `/dev/spidev0.0` (CE0, pin 24), and raspberrypi_capture and v4l2lepton open `/dev/spidev0.1` (CE1, pin 26). Pass the device that matches the pin the CS wire is on (`-sd` for raspberrypi_video, `-d` for the others). raspberrypi_video prints a warning when its device reads only zeros, which usually means CS is on the other pin. See [docs/wiring.md](docs/wiring.md#spi-device-and-chip-select).

### Lepton 3.x on a Raspberry Pi 4 at the default CPU governor

At the default `ondemand` governor the Pi 4 CPU idles at a low clock, and Lepton 3.x capture can fall behind the camera: raspberrypi_capture times out, and raspberrypi_video dropped to about 1.5 frames per second in our test. Set the governor to `performance` before running:
```
sudo sh -c "echo performance > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor"
```
The setting goes back to `ondemand` on reboot.

### Long SPI wires

Long wires between the breakout board and the Pi can corrupt the SPI signal, which can also leave the red square in raspberrypi_video. Keep the wires short. raspberrypi_video can change the SPI clock with `-ss` (10 to 20 MHz, default 20).

## Hardware

- [hardware/LeptonBreakout](hardware/LeptonBreakout): breakout board schematic (PDF) and 3D model (STEP).
- [hardware/LeptonMicroBreakout](hardware/LeptonMicroBreakout): PureThermal Micro Breakout Board datasheet, dimensional drawing, KiCad symbol and footprint, and 3D model.
- [docs/lepton_interface_design_document.pdf](docs/lepton_interface_design_document.pdf): FLIR's Lepton Software Interface Description Document (110-0144-04 Rev 303), which describes the software commands a host can send to Lepton 1.5, 1.6, 2.0, 2.5, 3.0 and 3.5 modules.
- [docs/wiring.md](docs/wiring.md): wiring the breakout board to a Raspberry Pi.

## More information

- FLIR Lepton 3.5 at GroupGets: https://groupgets.com/products/flir-lepton-3-5
