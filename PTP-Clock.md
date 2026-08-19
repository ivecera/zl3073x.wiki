# PTP Clock

The ZL3073x driver registers a
[PTP hardware clock](https://docs.kernel.org/driver-api/ptp.html) for
each DPLL channel. The PTP clock device (`/dev/ptpN`) provides
time-of-day access, time and frequency adjustment, and phase control
through standard Linux PTP tools such as `phc_ctl` and `phc2sys`.

## Identifying PTP Clocks

Each DPLL channel creates its own PTP clock. The PTP clock name includes
the parent device and DPLL channel index (e.g. `spi0.0-dpll0`):

```
# ls /sys/class/ptp/
ptp0  ptp1  ptp2
```

## Time of Day

### Reading Time

```
# phc_ctl /dev/ptp0 get
```

### Setting Time

Sets the clock to an absolute time (applied at the next 1 Hz boundary):

```
# phc_ctl /dev/ptp0 set 1700000000.0
```

### Adjusting Time

Shifts the clock by a relative offset in seconds:

```
# phc_ctl /dev/ptp0 adj 0.001
```

Time-of-day operations are always available regardless of the DPLL
operating mode.

## Frequency Adjustment

Frequency steering adjusts the output clock rate relative to nominal.
The maximum adjustment is +/-10,000,000 ppb (1%).

```
# phc_ctl /dev/ptp0 freq 100
```

Frequency adjustment requires the DPLL to be in
[NCO mode](DPLL-Pins#nco-pin). In other modes the command returns an
error.

## Phase Adjustment

Phase adjustment provides nanosecond-resolution phase correction while
the DPLL continues tracking a reference. The hardware limit is
approximately +/-1 second.

Phase adjustment is available only when the DPLL is in **automatic** or
**reflock** mode (tracking a reference). In NCO or freerun modes the
command returns an error.

## Capabilities by DPLL Mode

| Operation | NCO | Automatic / Reflock | Freerun |
|-----------|:---:|:-------------------:|:-------:|
| Read / set time | yes | yes | yes |
| Adjust time | yes | yes | yes |
| Adjust frequency | yes | no | no |
| Adjust phase | no | yes | no |

## Synchronizing System Clock

To synchronize the system clock from the ZL3073x PTP clock:

```
# phc2sys -s /dev/ptp0 -c CLOCK_REALTIME -O 0 -R 16
```

Refer to `phc2sys(8)` for configuration details.
