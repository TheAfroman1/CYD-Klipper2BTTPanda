# Panda Touch house monitor: wiring and setup

## Joe's boards (from photos, 2026-12-14)

- **Gas sensor:** Soldered "MQx breakout with easyC" (I2C version). Its SDA/SCL
  only come out on the two white easyC sockets; the VCC/UPDI/GND header has no I2C.
- **BME680:** purple CJMCU-680 style clone with bare pins. Its wires are
  non-standard colours: **blue = VCC, white = GND, red = SCL, black = SDA**.
  SDO is unconnected, so it should sit at 0x77 (check the boot I2C scan).

### Joining them
Get an easyC/Qwiic cable with loose wires on one end (JST-SH 1.0 mm, 4-pin).
Plug it into either easyC socket on the gas board and splice it to the matching
BME680 wire:

| easyC cable wire | Signal | Join to BME680 wire |
|---|---|---|
| Red | 3.3V | Blue (VCC) |
| Black | GND | White (GND) |
| Blue | SDA | Black (SDA) |
| Yellow | SCL | Red (SCL) |

Watch the colours: the easyC colours do not match your BME680 wiring (red is
power on easyC, but it's SCL on your BME680). Go by the signal, not the colour.
Check the cable's own colours too, since some Qwiic cables differ.

## Wiring both sensors (general)

The BME680 and the gas sensor share the Panda Touch's expansion I2C port
(GPIO3 = SCL, GPIO4 = SDA, plus 3.3V and GND). I2C is a bus: every device
connects to the same four wires, and each one answers on its own address.

| Device | Address |
|---|---|
| BME680 | 0x77 (or 0x76 on some boards) |
| Soldered MQ easyC breakout | 0x30 (DIP switches SW1-SW3 all off) |

No conflict, so both can sit on the port at once.

### Gas sensor: easyC / Qwiic version (white 4-pin connectors, address DIP switches)
- **If your BME680 board also has easyC/Qwiic/STEMMA QT sockets:** daisy-chain.
  Panda port -> BME680 -> easyC cable -> MQ breakout. Done.
- **If it doesn't:** connect the MQ board in parallel with the BME680, wire for wire:
  3.3V to 3.3V, GND to GND, SDA to SDA, SCL to SCL. A Qwiic/easyC cable with
  loose ends (or a Qwiic breakout hub) makes this solder-free.
  easyC colours: black = GND, red = 3.3V, blue = SDA, yellow = SCL.
- Leave the MQ board's pull-up jumpers (JP1/JP2) as they ship. Your BME680
  board already provides pull-ups.
- Leave the UPDI pin alone. It's only for reprogramming the board's onboard chip.

### Gas sensor: native/analog version (4 pins: 5V, DO, AO, GND)
This one is hard to use here. Its heater needs 5V, and its AO output needs an
ADC pin. On the Panda Touch every ADC-capable GPIO is already used by the
screen, except GPIO3/4, which are the I2C pins. The clean fix is a small I2C ADC
(an ADS1115) on the same I2C bus, with AO going through a 10k/20k voltage divider
so the 5V signal stays under 3.3V. Ask Claude for the YAML changes if you
have this version.

### Power warning
MQ sensors heat a small element constantly (about 150 mA). If the screen
flickers or resets once the gas sensor is plugged in, the expansion port can't
supply enough current. Feed the MQ board's 3.3V from a separate 3.3V supply
(sharing GND) and keep SDA/SCL on the Panda port.

### Warm-up and calibration
- MQ readings are meaningless for the first few minutes, and they drift for
  about 24-48 hours on a brand-new sensor.
- After a day of running, open a window for a while, then press
  **Calibrate gas sensor (fresh air)** in Home Assistant. That stores R0 on
  the device.
- The BME680's IAQ shows "Warming up" until BSEC finishes calibrating (shown on
  the Air page). That takes several hours. It saves its state every 6 hours.

## Flashing ESPHome

1. Back up the stock firmware first (see `../panda-touch/flashing.md`, step 3),
   unless you already have a backup.
2. In Home Assistant: ESPHome Builder -> New device -> skip -> paste
   `panda-house-monitor.yaml`. Fill in `secrets.yaml` (see `secrets.yaml.example`).
3. Edit the `substitutions:` block at the top: weather entity, the four house
   tiles, and which MQ model you have.
4. First flash over USB: seat the screen on its dock, plug USB-C into the dock,
   power switch on Battery, then Install -> "Plug into this computer"
   (or download the .bin and use https://web.esphome.io). Use 115200 baud if
   asked: the dock's CH340K drops data at higher speeds.
5. Later updates go over Wi-Fi.
6. In HA, under the device's settings, enable **"Allow the device to perform
   Home Assistant actions"**. The light tiles need it.

## What to check on first boot
- Colours: if red and blue look swapped, change `color_order: RGB` to `BGR`.
- Touch: tap the bottom nav buttons. If taps land mirrored, add
  `transform: { mirror_x: true }` (or `mirror_y`) under `touchscreen:`.
- Flicker or a drifting image: lower `pclk_frequency` to `12MHz`.
- Logs: the I2C scan at boot should list 0x30 and 0x76/0x77. If it doesn't,
  check the wiring.
