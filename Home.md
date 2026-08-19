# ZL3073x DPLL Driver

The `zl3073x` driver provides support for the Microchip Azurite family of
DPLL/SyncE devices. These are high-performance system synchronizer ICs used
in telecom and networking equipment for clock recovery, synchronization, and
precision timing.

The driver integrates with the Linux kernel's
[DPLL subsystem](https://docs.kernel.org/driver-api/dpll.html) and
[devlink](https://docs.kernel.org/networking/devlink/index.html), exposing
clock management, pin control, and firmware update capabilities through
standard kernel interfaces.

## Supported Hardware

| Compatible           | Chip    | DPLL Channels |
|----------------------|---------|:-------------:|
| `microchip,zl30731` | ZL30731 | 1             |
| `microchip,zl30732` | ZL30732 | 2             |
| `microchip,zl30733` | ZL30733 | 3             |
| `microchip,zl30734` | ZL30734 | 4             |
| `microchip,zl30735` | ZL30735 | 5             |

The driver also recognizes register-compatible parts from the ZL3064x
line-card family at runtime:

| Chip ID | Chip    | DPLL Channels | Notes |
|:-------:|---------|:-------------:|-------|
| 0x0E3B  | ZL30643 | 3             | Register-compatible with ZL30733 |

All variants share the same input/output topology:

- Up to **10 input references** (differential or single-ended)
- Up to **10 differential outputs** (or 20 single-ended CMOS outputs)
- Up to **5 synthesizers** (one per DPLL channel)

The device connects via **SPI** or **I2C**.

## Features

| Feature | Description | Wiki Page |
|---------|-------------|-----------|
| DPLL modes | Automatic and manual reference selection | [DPLL Device](DPLL-Device) |
| Lock status | Unlocked, locked, locked with holdover, holdover | [DPLL Device](DPLL-Device) |
| Temperature | Die temperature readout (select variants) | [DPLL Device](DPLL-Device) |
| Pin management | Per-pin state, priority, frequency configuration | [DPLL Pins](DPLL-Pins) |
| Phase adjustment | Per-pin phase offset compensation | [DPLL Pins](DPLL-Pins) |
| Embedded sync | Embed low-frequency sync pulse into clock signal | [DPLL Pins](DPLL-Pins) |
| Reference sync | Pair clock and sync inputs for sub-Hz locking | [DPLL Pins](DPLL-Pins) |
| NCO mode | Numerically Controlled Oscillator for direct frequency steering | [DPLL Pins](DPLL-Pins) |
| PTP clock | Per-channel PTP clock device with ToD, frequency and phase control | [PTP Clock](PTP-Clock) |
| Phase offset | Per-input phase error measurement | [Monitoring](Monitoring) |
| Frequency offset | Fractional frequency offset (FFO) readout | [Monitoring](Monitoring) |
| Frequency measurement | Per-input measured frequency | [Monitoring](Monitoring) |
| Device info | ASIC ID, revision, firmware version via devlink | [Devlink](Devlink) |
| Firmware update | Full firmware flash via devlink | [Devlink](Devlink) |
| Device reload | Driver reinit with parameter changes | [Devlink](Devlink) |
| Platform configuration | Pin configuration and labeling from DT or ACPI | [Platform Configuration](Platform-Configuration) |

## Features by Kernel Version

| Version | Features |
|---------|----------|
| 6.17 | Initial driver, DPLL device and pin registration, manual and automatic mode, pin priority, pin frequency, embedded sync, phase offset, phase offset monitor, phase adjustment, fractional frequency offset |
| 6.18 | Devlink info, firmware flash update, device reload, phase offset averaging factor, clock ID parameter |
| 6.19 | Phase adjustment granularity |
| 7.0 | Device mode setting (switch between automatic/manual), MUX pin type, ACPI support |
| 7.1 | Die temperature reporting, frequency monitoring, reference sync pairs, runtime DPLL channel count detection |
| 7.2 | Pin operational state reporting, per-pin FFO |
| 7.3 | NCO virtual input pin, PTP clock per DPLL channel (ToD, adjtime, adjfine, adjphase), ZL30643 chip recognition |

## Kernel Configuration

Enable the driver with:

```
CONFIG_ZL3073X=m
```

For the bus interface, enable one or both:

```
CONFIG_ZL3073X_I2C=m
CONFIG_ZL3073X_SPI=m
```

The driver depends on `CONFIG_DPLL` and `CONFIG_PTP_1588_CLOCK`, and
selects `CONFIG_NET_DEVLINK`.

## Kernel Modules

| Module | Description |
|--------|-------------|
| `zl3073x` | Core driver (DPLL, devlink, firmware, pin management) |
| `zl3073x_i2c` | I2C bus transport |
| `zl3073x_spi` | SPI bus transport |

## Quick Start

After the driver is loaded and the device is probed, DPLL devices and pins
become visible through the `dpll` tool:

```
# dpll device show
# dpll pin show
# devlink dev info DEVICE
```

See the individual wiki pages for detailed configuration.

## Reporting Issues

To report issues in the Wiki please send an email to
[ivecera@redhat.com](mailto:ivecera@redhat.com).
