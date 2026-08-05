# DPLL Device

Each ZL3073x DPLL channel is registered as a separate DPLL device in the
kernel's DPLL subsystem. The number of DPLL devices depends on the chip
variant (1 to 5 channels).

All `dpll device` commands require root privileges (`CAP_NET_ADMIN`).

## Listing Devices

```
# dpll device show
device:
  id 0 module-name zl3073x type pps clock-id 0x008063fffe3a1234 \
    mode automatic lock-status locked-ho-acq
  id 1 module-name zl3073x type eec clock-id 0x008063fffe3a1234 \
    mode automatic lock-status locked
```

Each device reports:

| Attribute | Description |
|-----------|-------------|
| `id` | System-unique device identifier |
| `module-name` | Kernel module (`zl3073x`) |
| `type` | `pps` (Pulse-Per-Second) or `eec` (Ethernet Equipment Clock), set from device tree |
| `clock-id` | 64-bit clock identity (configurable via [devlink parameter](Devlink#clock-id-parameter)) |
| `mode` | Current operating mode |
| `lock-status` | Current lock state |

## Lock Status

The DPLL reports one of the following lock states:

| Status | Description |
|--------|-------------|
| `unlocked` | Not locked to any valid input (freerun or NCO mode) |
| `locked` | Locked to a valid reference signal, holdover not yet acquired |
| `locked-ho-acq` | Locked with holdover data acquired (ready for holdover) |
| `holdover` | Lost valid reference, maintaining frequency from stored holdover data |

The driver polls hardware status every 500 ms and sends netlink
notifications on lock status changes.

## Modes

The DPLL supports two operating modes:

### Automatic Mode

The hardware automatically selects the highest-priority valid input
reference. If the active reference fails, the DPLL switches to the next
valid reference based on configured [priorities](DPLL-Pins#priority).

```
# dpll device set id 0 mode automatic
```

### Manual Mode

The user explicitly selects the active input reference by setting a pin's
state to `connected`. See [Pin State](DPLL-Pins#pin-state) for details.

```
# dpll device set id 0 mode manual
```

In manual mode, the DPLL can also be placed into freerun or NCO mode by
connecting the [NCO pin](DPLL-Pins#nco-pin).

## Temperature

On supported chip variants, the DPLL reports die temperature in
millidegrees Celsius:

```
# dpll device show id 0
  ...
  temp 45000
```

This indicates 45.0 C. Temperature readout is available only on chip
variants with the `DIE_TEMP` capability. Other variants omit this attribute.