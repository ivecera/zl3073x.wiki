# Devlink

The ZL3073x driver integrates with
[devlink](https://docs.kernel.org/networking/devlink/index.html) to provide
device information, firmware update, reload, and parameter management.

## Device Info

Query device information including ASIC identification and firmware
versions:

```
# devlink dev info DEVICE
  driver zl3073x
  versions:
    running:
      asic.id 0x1E94
      asic.rev 0x02
      fw 1.3.0
      custom_cfg 2.0.1
```

| Field | Description |
|-------|-------------|
| `asic.id` | Chip identification code |
| `asic.rev` | Chip silicon revision |
| `fw` | Running firmware version |
| `custom_cfg` | Custom configuration version (omitted if not programmed) |

## Firmware Update

The driver supports full firmware update via devlink flash. The firmware
is a text-based bundle containing multiple components (firmware images and
configuration slots).

```
# devlink dev flash DEVICE file firmware-bundle.hex
```

The flash procedure:

1. Parses the firmware bundle and validates components
2. Stops normal DPLL operation
3. Enters flash mode (stops device CPU, loads flash utility to device RAM)
4. Flashes each component to device internal flash
5. Exits flash mode (resets device CPU, waits for ready)
6. Resumes normal operation (re-fetches state, re-registers DPLLs)

The firmware bundle is a hex file containing named components. Up to 11
components are supported: a flash utility program, firmware images, and
configuration slots.

> **Note:** The flash process temporarily takes the device offline. After
> the flash completes, the device restores DPLL devices and pins according
> to the configuration stored in flash.

## Reload

The driver supports `devlink reload` with the `driver_reinit` action. This
is used to apply parameter changes that require driver reinitialization:

```
# devlink dev reload DEVICE action driver_reinit
```

The reload process:

1. Stops normal DPLL operation and unregisters DPLL devices
2. Applies pending driverinit parameter changes (e.g. clock ID)
3. Re-reads hardware state and re-registers DPLL devices

## Clock ID Parameter

The clock ID is a 64-bit identifier used when registering DPLL devices with
the kernel. It uniquely identifies the physical clock source. By default,
the driver generates a random clock ID at probe time.

To view the current clock ID:

```
# devlink dev param show DEVICE name clock_id
  name clock_id type generic
    values:
      cmode driverinit value 0x008063fffe3a1234
```

To change the clock ID:

```
# devlink dev param set DEVICE name clock_id value 0x008063fffe3a5678 \
    cmode driverinit
# devlink dev reload DEVICE action driver_reinit
```

The new clock ID takes effect after the reload. The value must be non-zero.
