[https://diysolarforum.com/threads/eg4-wifi-ethernet-dongle-installing-esphome.119275/
](https://diysolarforum.com/threads/eg4-wifi-ethernet-dongle-installing-esphome.119275/

## Known limitations

Tested on one system: a single FlexBOSS21 with a GridBOSS and 12 EG4 batteries. Anything
outside that setup is untested. Reports from other setups are welcome.

### Load Power / Load Energy

- **Parallel inverters: not verified.** Load Power is calculated per inverter as grid import -
  grid export + inverter output + EPS output - AC charging. With inverters in parallel, the grid
  reading covers the whole house, so each inverter would count all of the grid import against
  only its own output. With several inverters, use the GridBOSS Load Power, or add the inverters'
  outputs to a single grid reading with a template sensor in Home Assistant.
- **Off grid: verified for Load Power.** EPS output is included, and Load Power kept tracking the
  house load (about 1800 W) in a short test with the grid switched off (2026-12-23). Load Energy
  uses the same formula but hasn't been checked off grid.
- **Load Power On Grid / Load Energy On Grid** (registers 170-173, the inverter's own load
  readings) read 0 when a GridBOSS is installed, so they are disabled by default. Use Load Power
  and Load Energy instead.

### GridBOSS (`gridboss.yaml`)

- **Current scaling unconfirmed.** Current registers are scaled by 0.1 A (pylxpweb); another
  map uses 0.01 A. Compare with the EG4 portal and set `current_scale: "0.01"` if they read 10x
  too high.
- **Smart port controls unverified.** Mode, enables and SOC settings are written with
  read-modify-write, but haven't been checked against the portal yet. Test one setting first.
- **Generator controls are not included.** Register 225 can start a generator, and none of the
  generator settings have been verified locally.
- Reads are limited to 40 registers per request; the GridBOSS rejects longer reads.

### Batteries (`battery.yaml`)

- Battery details are only read when the inverter's battery type is Lithium with brand EG4
  Advanced (other brands may use a different layout).
- Battery fault, warning and status registers are shown raw; their meanings aren't known yet.

### Hardware

- `eg4-dongle.yaml` is for the EG4 Ethernet dongle (ESP32, IP101 Ethernet), networked over
  Ethernet. The WiFi-only dongle (ESP32-C3) uses different pins and isn't supported.)
