<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/profile/banner-kokeb-labs-drivers.dark.svg">
  <img src="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/profile/banner-kokeb-labs-drivers.svg"
    width="100%" alt="Kokeb Labs Drivers: open C++ drivers for the chips on embedded boards.">
</picture>

<p align="center">
  <a href="https://github.com/kokeb-labs">Kokeb Labs</a> ·
  <a href="https://github.com/kokeb-labs-platform">Platform</a> ·
  <b>Drivers</b> ·
  <a href="https://github.com/kokeb-labs-boards">Boards</a> ·
  <a href="https://github.com/kokeb-labs-hil">HIL</a> ·
  <a href="https://github.com/kokeb-labs-robotics">Robotics</a>
</p>

## Hello from Drivers

Open C++ drivers for the chips on embedded boards, one repository per chip, each small enough to read and strict
enough to trust. You give a driver a few functions that move bytes on your bus, and it is written to handle the chip
on any MCU.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs-drivers/.github/main/profile/img/driver-layers.dark.svg">
  <img src="https://raw.githubusercontent.com/kokeb-labs-drivers/.github/main/profile/img/driver-layers.svg"
    alt="Your application calls a chip driver, the driver talks to a port that moves bytes on your SPI, I2C,
    UART or ADC bus, and the port drives the chip."
    width="100%">
</picture>

<!-- BEGIN GENERATED: summary -->
**24 public drivers.** All 24 are at a release candidate. Language standard today: C++20.
Hardware level: 24 at H0. Safety class: 4 passive, 10 sensing, 10 actuating.
<!-- END GENERATED: summary -->

Every driver is MIT licensed, header-only, tested and fuzzed on the host, and says plainly whether it has run on
real hardware yet.

<details>
<summary><b>Find your chip</b>: every driver, grouped by what it does</summary>

<!-- BEGIN GENERATED: catalogue -->
### Analog-to-digital converters

| Driver | Chip or device | Bus | Standard | Latest release | Hardware | Safety class |
| --- | --- | --- | --- | --- | --- | --- |
| [`driver-ads7952`](https://github.com/kokeb-labs-drivers/driver-ads7952) | TI ADS7950, ADS7951, ADS7952 and ADS7953 12-bit multichannel SAR ADCs over SPI | SPI | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Sensing |
| [`driver-ads9324`](https://github.com/kokeb-labs-drivers/driver-ads9324) | TI ADS9324 16-channel, 16-bit simultaneous-sampling SAR ADC with PGA, over SPI | SPI | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Sensing |

### Position and motion sensing

| Driver | Chip or device | Bus | Standard | Latest release | Hardware | Safety class |
| --- | --- | --- | --- | --- | --- | --- |
| [`driver-as5047u`](https://github.com/kokeb-labs-drivers/driver-as5047u) | ams OSRAM AS5047U 14-bit magnetic rotary position sensor over SPI | SPI | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Sensing |
| [`driver-bno08x`](https://github.com/kokeb-labs-drivers/driver-bno08x) | CEVA BNO080, BNO085 and BNO086 9-axis sensor hubs over I2C, SPI or UART | I2C, SPI, UART | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Sensing |

### Motor and servo control

| Driver | Chip or device | Bus | Standard | Latest release | Hardware | Safety class |
| --- | --- | --- | --- | --- | --- | --- |
| [`driver-tmc5160`](https://github.com/kokeb-labs-drivers/driver-tmc5160) | Trinamic TMC5160 and TMC5160A stepper motor controller and driver over SPI or UART | SPI, UART | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Actuating |
| [`driver-tmc9660`](https://github.com/kokeb-labs-drivers/driver-tmc9660) | Trinamic TMC9660 BLDC, stepper and DC motor controller and gate driver over SPI or UART | SPI, UART | C++20 | `v0.1.0-rc.5` (release candidate) | H0 host model | Actuating |
| [`driver-dynamixel`](https://github.com/kokeb-labs-drivers/driver-dynamixel) | ROBOTIS DYNAMIXEL smart servos, protocols 1.0 and 2.0, over a half-duplex UART | UART | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Actuating |

### Fieldbus and communication

| Driver | Chip or device | Bus | Standard | Latest release | Hardware | Safety class |
| --- | --- | --- | --- | --- | --- | --- |
| [`driver-canopen-client`](https://github.com/kokeb-labs-drivers/driver-canopen-client) | CANopen client: NMT, SDO, PDO, heartbeat, SYNC and CiA 402 drive control of nodes on a CAN bus | CANopen | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Actuating |

### Security

| Driver | Chip or device | Bus | Standard | Latest release | Hardware | Safety class |
| --- | --- | --- | --- | --- | --- | --- |
| [`driver-se05x`](https://github.com/kokeb-labs-drivers/driver-se05x) | NXP EdgeLock SE050, SE051 and SE052 secure elements over I2C with SCP03 | I2C | C++20 | `v0.1.0-rc.2` (release candidate) | H0 host model | Passive |

### Solenoid, valve and power

| Driver | Chip or device | Bus | Standard | Latest release | Hardware | Safety class |
| --- | --- | --- | --- | --- | --- | --- |
| [`driver-max22200`](https://github.com/kokeb-labs-drivers/driver-max22200) | Analog Devices MAX22200 octal 36 V, 1 A solenoid, valve and motor driver over SPI | SPI | C++20 | `v0.1.0-rc.2` (release candidate) | H0 host model | Actuating |
| [`driver-tle92466ed`](https://github.com/kokeb-labs-drivers/driver-tle92466ed) | Infineon TLE92466ED six-channel low-side solenoid driver with current control, over SPI | SPI | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Actuating |
| [`driver-pf1550`](https://github.com/kokeb-labs-drivers/driver-pf1550) | NXP PF1550 power management IC (Li-ion charger, three bucks, three LDOs) over I2C | I2C | C++20 | `v0.1.0-rc.5` (release candidate) | H0 host model | Actuating |

### GPIO, PWM and LEDs

| Driver | Chip or device | Bus | Standard | Latest release | Hardware | Safety class |
| --- | --- | --- | --- | --- | --- | --- |
| [`driver-pcal9555`](https://github.com/kokeb-labs-drivers/driver-pcal9555) | NXP PCA9555 and PCAL9555A 16-bit GPIO expanders over I2C | I2C | C++20 | `v0.1.0-rc.2` (release candidate) | H0 host model | Actuating |
| [`driver-pca9685`](https://github.com/kokeb-labs-drivers/driver-pca9685) | NXP PCA9685 16-channel, 12-bit PWM LED controller over I2C | I2C | C++20 | `v0.1.0-rc.2` (release candidate) | H0 host model | Actuating |
| [`driver-ws2812-rmt`](https://github.com/kokeb-labs-drivers/driver-ws2812-rmt) | WS2812 and SK6812 addressable RGB(W) LEDs on one data wire, with an ESP32 RMT port | PIO (ESP32 only) | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Passive |

### Memory

| Driver | Chip or device | Bus | Standard | Latest release | Hardware | Safety class |
| --- | --- | --- | --- | --- | --- | --- |
| [`driver-at25040b`](https://github.com/kokeb-labs-drivers/driver-at25040b) | Microchip AT25010B, AT25020B and AT25040B serial EEPROMs over SPI | SPI | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Passive |

### Display and buttons

| Driver | Chip or device | Bus | Standard | Latest release | Hardware | Safety class |
| --- | --- | --- | --- | --- | --- | --- |
| [`driver-isf15acp4`](https://github.com/kokeb-labs-drivers/driver-isf15acp4) | NKK ISF15ACP4 OLED pushbutton: 96x64 colour display on write-only SPI and its switch | SPI | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Passive |

### Temperature, pressure, flow and gas sensors

| Driver | Chip or device | Bus | Standard | Latest release | Hardware | Safety class |
| --- | --- | --- | --- | --- | --- | --- |
| [`driver-bmp581`](https://github.com/kokeb-labs-drivers/driver-bmp581) | Bosch BMP581 barometric pressure and temperature sensor over I2C or SPI | I2C, SPI | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Sensing |
| [`driver-mcp9700`](https://github.com/kokeb-labs-drivers/driver-mcp9700) | Microchip MCP9700 and MCP9701 analog temperature sensors, read through an ADC | ADC | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Sensing |
| [`driver-ntc-thermistor`](https://github.com/kokeb-labs-drivers/driver-ntc-thermistor) | generic NTC thermistors read through a resistor divider into an ADC, integer math only | ADC | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Sensing |
| [`driver-sfm-flow-meter`](https://github.com/kokeb-labs-drivers/driver-sfm-flow-meter) | Sensirion SFM3000 to SFM6000D digital gas mass flow meters over I2C | I2C | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Sensing |
| [`driver-alicat-basis2`](https://github.com/kokeb-labs-drivers/driver-alicat-basis2) | Alicat BASIS 2 gas mass flow meters and controllers over serial, ASCII or Modbus RTU | UART, Modbus | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Actuating |
| [`driver-fdo2`](https://github.com/kokeb-labs-drivers/driver-fdo2) | PyroScience FDO2 and FDO2-G2 optical oxygen sensor modules over UART | UART | C++20 | `v0.1.0-rc.3` (release candidate) | H0 host model | Sensing |
| [`driver-tmp117`](https://github.com/kokeb-labs-drivers/driver-tmp117) | TI TMP117 high-accuracy digital temperature sensor over I2C | I2C | C++20 | `v0.1.0-rc.2` (release candidate) | H0 host model | Sensing |
<!-- END GENERATED: catalogue -->

</details>

**Missing a chip?** [Request a driver](https://github.com/kokeb-labs-drivers/driver-requests/issues/new?template=request-driver.yml)
with a link to the vendor's datasheet, or add a thumbs-up to a request you want. That is the vote.

## The ecosystem

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/profile/map-kokeb-labs-drivers.dark.svg">
  <img src="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/profile/map-kokeb-labs-drivers.svg"
    width="100%"
    alt="Map of the Kokeb Labs ecosystem: Kokeb Labs at the centre with its standards and shared tools,
    surrounded by Platform, Drivers, Boards, HIL and Robotics. You are here: Drivers.">
</picture>

## Travel the ecosystem

| Organization | Come here to |
| --- | --- |
| [**Kokeb Labs**](https://github.com/kokeb-labs) | Meet us, read how we build, and start a project from our templates and tools |
| [**Platform**](https://github.com/kokeb-labs-platform) | See the software our devices run on and the cloud that looks after them |
| [**Drivers**](https://github.com/kokeb-labs-drivers) · *you are here* | Talk to a chip: open C++ drivers written to run on any microcontroller |
| [**Boards**](https://github.com/kokeb-labs-boards) | Build on open hardware: development boards you can study, use and adapt |
| [**HIL**](https://github.com/kokeb-labs-hil) | See how we test on real hardware, with benches people and agents share safely |
| [**Robotics**](https://github.com/kokeb-labs-robotics) | Meet our tools to design, simulate and drive robots |

Questions and ideas are welcome in [Discussions](https://github.com/kokeb-labs-drivers/.github/discussions).
To help, read the [contributing guide](https://github.com/kokeb-labs-drivers/.github/blob/main/CONTRIBUTING.md).

---

<sub>Kokeb (ኮከብ) means "star" in Amharic. Report security problems privately, as the
[security policy](https://github.com/kokeb-labs-drivers/.github/blob/main/SECURITY.md) says, never in a public issue.</sub>
