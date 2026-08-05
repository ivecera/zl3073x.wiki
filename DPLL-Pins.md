# DPLL Pins

The ZL3073x driver registers input and output pins with the DPLL subsystem.
Each pin represents a physical signal connection on the device.

All `dpll pin` commands require root privileges (`CAP_NET_ADMIN`).

## Pin Types

| Type | Description |
|------|-------------|
| `ext` | External clock signal (default for inputs) |
| `gnss` | GNSS receiver signal (default for outputs) |
| `synce-eth-port` | SyncE recovered clock from Ethernet port |
| `int-oscillator` | Internal oscillator |
| `int-nco` | Internal NCO (virtual pin, see [NCO Pin](#nco-pin)) |
| `mux` | Multiplexed signal |

Pin types are set from the device tree `connection-type` property. See
[Platform Configuration](Platform-Configuration) for details.

## Pin Direction

Input pins carry reference clock signals into the DPLL. Output pins carry
synthesized clock signals from the DPLL to downstream consumers.

The driver automatically determines pin direction based on hardware
configuration.

## Listing Pins

```
# dpll pin show
pin id 0:
  module-name: zl3073x
  clock-id: 7278793238302745144
  board-label: SyncE IN M1 CLK1
  package-label: REF0P
  type: synce-eth-port
  frequency: 125000000 Hz
  measured-frequency: 124999421.000 Hz
  frequency-supported:
    2500000 Hz
    25000000 Hz
    125000000 Hz
  capabilities: 0x6 state-can-change priority-can-change
  phase-adjust-min: -2147483648 ps
  phase-adjust-max: 2147483647 ps
  phase-adjust: 0 ps
  parent-device:
    id 0 direction input prio 0 state connected operstate active phase-offset 1996.000 ps fractional-frequency-offset 1 ppt
    id 1 direction input prio 2 state disconnected operstate standby phase-offset -2085.000 ps
```

Input pins report `package-label` as `REF<n>` (differential) or
`REF<n>P`/`REF<n>N` (single-ended). Output pins use `OUT<n>`,
`OUT<n>P`, or `OUT<n>N`.

If a `label` property is set in the device tree, it appears as
`board-label`. A pin can have multiple `parent-device` entries when it is
connected to more than one DPLL channel.

## Pin State

Pin state controls whether a pin participates in reference selection.
The valid states depend on the DPLL operating mode:

| State | Mode | Description |
|-------|------|-------------|
| `connected` | manual only | Explicitly selected as the active DPLL input reference |
| `disconnected` | both | Not considered for reference selection |
| `selectable` | automatic only | Eligible for automatic selection by hardware |

### Automatic Mode

In automatic mode, set pins to `selectable` or `disconnected`. The hardware
picks the highest-priority valid input. The `connected` state cannot be set
by the user in this mode; it is reported by hardware for the currently
active reference.

```
# dpll pin set id 0 parent-device id 0 state selectable
# dpll pin set id 2 parent-device id 0 state disconnected
```

### Manual Mode

In manual mode, set exactly one pin to `connected` to select it as the
active reference. The `selectable` state is not used in this mode.

```
# dpll pin set id 0 parent-device id 0 state connected
```

If the currently active pin is set to `disconnected`, the DPLL transitions
to freerun mode since no input reference remains selected:

```
# dpll pin set id 0 parent-device id 0 state disconnected
```

## Priority

Each input pin has a priority value per parent DPLL device. In automatic
mode, the DPLL selects the highest-priority (lowest numerical value) valid
input.

```
# dpll pin set id 0 parent-device id 0 prio 1
# dpll pin set id 2 parent-device id 0 prio 2
```

## Frequency

Input and output pin frequencies can be queried and set. The frequency is
in Hz:

```
# dpll pin show id 0
  ...
  frequency: 10000000 Hz
  frequency-supported:
    10000000 Hz

# dpll pin set id 0 frequency 10000000
```

The `frequency-supported` list shows valid values for the pin.

## Pin Operational State

Input pins report their operational state:

| State | Description |
|-------|-------------|
| `active` | Qualified signal, actively used by the DPLL |
| `standby` | Qualified signal, not currently active |
| `no-signal` | No valid signal detected |
| `qual-failed` | Signal detected but failed frequency or phase qualification |

```
# dpll pin show id 0
  ...
  parent-device:
    id 0 direction input prio 0 state connected operstate active phase-offset 1996.000 ps fractional-frequency-offset 1 ppt
```

The driver monitors input reference status every 500 ms and sends netlink
notifications on state changes.

## Phase Adjustment

Per-pin phase adjustment compensates for board-level trace length
differences. The value is in picoseconds:

```
# dpll pin show id 0
  ...
  phase-adjust-min: -2147483648 ps
  phase-adjust-max: 2147483647 ps
  phase-adjust-gran: 3 ps
  phase-adjust: 0 ps

# dpll pin set id 0 phase-adjust 500
```

The `phase-adjust-gran` attribute reports the adjustment granularity in
picoseconds. For output pins, the granularity depends on the connected
synthesizer frequency.

## Embedded Sync (esync)

Embedded sync allows a low-frequency synchronization pulse to be carried
alongside the main clock signal. This is useful for distributing timing
information (e.g. 1 PPS) without requiring a dedicated sync pin.

Pins must have `esync-control` set in the device tree to support this
feature.

### Input Pins

Input embedded sync operates at 1 Hz with a fixed 25% duty cycle:

```
# dpll pin show id 0
  ...
  esync-frequency: 1 Hz
  esync-frequency-supported:
    1 Hz
  esync-pulse: 25 %
```

### Output Pins

Output embedded sync supports configurable frequency and pulse width:

```
# dpll pin show id 3
  ...
  esync-frequency: 1 Hz
  esync-frequency-supported:
    1 Hz
    10000 Hz
  esync-pulse: 50 %

# dpll pin set id 3 esync-frequency 1
```

To disable embedded sync on an output pin, set the frequency to 0:

```
# dpll pin set id 3 esync-frequency 0
```

## Reference Sync (ref_sync)

Reference sync pairs two input pins: one provides the high-frequency clock
signal (determining loop bandwidth) and the other provides a low-frequency
sync signal (providing phase alignment). This enables locking to very low
frequency references (e.g. 1 PPS from GNSS) while maintaining the phase
noise characteristics of a higher-frequency clock.

The pairing is defined in the device tree via `ref-sync-sources`. See
[Device Tree](Device-Tree#reference-sync) for configuration.

At runtime, the pairing can be activated or deactivated:

```
# dpll pin set id 1 reference-sync id 0 state connected
# dpll pin set id 1 reference-sync id 0 state disconnected
```

In this example, pin 1 (the clock source) is paired with pin 0 (the sync
source).

## NCO Pin

Each DPLL channel has a virtual NCO (Numerically Controlled Oscillator) pin
registered as an internal input of type `int-nco`. Connecting the NCO pin
places the DPLL into NCO mode, where frequency is controlled directly
rather than locked to an external reference.

```
# dpll pin show id 30
pin id 30:
  module-name: zl3073x
  clock-id: 7278793238302745144
  package-label: NCO
  type: int-nco
  parent-device:
    id 0 direction input state disconnected operstate no-signal
```

### Entering NCO Mode

Set the DPLL to manual mode and connect the NCO pin:

```
# dpll device set id 0 mode manual
# dpll pin set id 30 parent-device id 0 state connected
```

### Exiting NCO Mode

There are three ways to leave NCO mode:

**1. Disconnect the NCO pin** — the DPLL transitions to freerun (remains
in manual mode, no input reference selected):

```
# dpll pin set id 30 parent-device id 0 state disconnected
```

**2. Connect a different input pin** — the DPLL starts tracking the
selected reference, the NCO pin is implicitly disconnected:

```
# dpll pin set id 0 parent-device id 0 state connected
```

**3. Switch to automatic mode** — the hardware takes over reference
selection based on configured priorities:

```
# dpll device set id 0 mode automatic
```

When entering NCO mode from a tracking state, the driver captures the
current tracking frequency offset. When exiting NCO mode, the driver
resets the time-of-day step to ensure clean state transition.

The NCO pin also reports the DPLL output
[fractional frequency offset](Monitoring#fractional-frequency-offset) from
nominal frequency while in NCO mode.
