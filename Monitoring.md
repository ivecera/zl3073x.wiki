# Monitoring

The ZL3073x driver provides several monitoring features for tracking
synchronization quality: phase offset measurement, fractional frequency
offset, and input frequency measurement. All monitoring data is accessible
via the `dpll` tool.

## Phase Offset

Phase offset measures the phase error between an input pin and its parent
DPLL device. The value is reported in picoseconds with three decimal
places:

```
# dpll pin show id 0
  ...
  parent-device:
    id 0 direction input prio 0 state connected operstate active phase-offset 1996.000 ps fractional-frequency-offset 1 ppt
```

Negative values indicate the pin phase leads the DPLL; positive values
indicate it lags.

Phase offset is reported only for the input pin currently connected to
(or selected by) the DPLL. To monitor phase offsets on all input pins
simultaneously, enable the phase offset monitor.

### Phase Offset Monitor

By default, the DPLL measures phase offset only against the active input
reference. Enabling the phase offset monitor extends measurement to all
connected input pins:

```
# dpll device set id 0 phase-offset-monitor enable
# dpll device set id 0 phase-offset-monitor disable
```

When enabled, phase offset values appear for all input pins in the `dpll
pin show` output, not just the active one.

### Averaging Factor

The phase offset averaging factor controls how many measurements are
averaged before reporting. Higher values provide more stable readings at
the cost of responsiveness. The value range is 0 to 15:

```
# dpll device set id 0 phase-offset-avg-factor 8
```

## Fractional Frequency Offset

Fractional frequency offset (FFO) measures the frequency difference between
an input pin and its parent DPLL. It is reported in parts per trillion (ppt):

```
# dpll pin show id 0
  ...
  parent-device:
    id 0 direction input prio 0 state connected operstate active phase-offset 1996.000 ps fractional-frequency-offset -42 ppt
```

A value of -42 ppt means the input frequency is 42 parts per trillion below
the DPLL output frequency.

FFO is reported for the active input pin and for the
[NCO pin](DPLL-Pins#nco-pin). For input pins, it represents the frequency
difference between the input reference and the DPLL. For the NCO pin, it
represents the DPLL output frequency offset from nominal (reported only
when the DPLL is in NCO mode).

## Frequency Measurement

When frequency monitoring is enabled, the driver reports the measured
frequency of each input pin in Hz with three decimal places:

```
# dpll device set id 0 frequency-monitor enable
```

```
# dpll pin show id 0
  ...
  measured-frequency: 124999421.000 Hz
```

To disable frequency monitoring:

```
# dpll device set id 0 frequency-monitor disable
```

Frequency monitoring is a per-device setting that affects all input pins
on that DPLL.

## Notifications

The DPLL subsystem sends netlink notifications on state changes. These
can be monitored in real time:

```
# dpll monitor
```

The driver checks hardware status every 500 ms and generates notifications
for:

| Event | Description |
|-------|-------------|
| Lock status change | DPLL transitions between unlocked/locked/holdover states |
| Pin operational state change | Input reference gains or loses signal |
| Phase offset change | Measured phase offset value changes |
| FFO change | Fractional frequency offset changes |
| Measured frequency change | Input frequency measurement changes |
