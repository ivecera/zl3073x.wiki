# Device Tree

The ZL3073x device tree binding defines the device connection (I2C or SPI),
DPLL channel types, and per-pin configuration.

## Compatible Strings

| Compatible           | Chip    |
|----------------------|---------|
| `microchip,zl30731` | ZL30731 |
| `microchip,zl30732` | ZL30732 |
| `microchip,zl30733` | ZL30733 |
| `microchip,zl30734` | ZL30734 |
| `microchip,zl30735` | ZL30735 |

## Device Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `compatible` | string | yes | One of the compatible strings above |
| `reg` | u32 | yes | I2C address or SPI chip-select |
| `dpll-types` | string array | no | DPLL channel types: `"pps"` or `"eec"` per channel |
| `spi-max-frequency` | u32 | no | Maximum SPI clock frequency (SPI only) |

The `dpll-types` array maps each DPLL channel to a type. The first entry
corresponds to DPLL channel 0, the second to channel 1, and so on. If
omitted, channels default to `pps`.

## Pin Configuration

Input and output pins are configured through child nodes under
`input-pins` and `output-pins` containers.

### Pin Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `reg` | u32 | yes | Hardware pin index |
| `label` | string | no | Board label exposed to userspace |
| `connection-type` | string | no | Pin type (see below) |
| `esync-control` | boolean | no | Enable embedded sync control |
| `supported-frequencies-hz` | u64 array | no | Supported frequencies in Hz |
| `ref-sync-sources` | phandle array | no | Sync sources for ref-sync pairing (input pins only) |

### Connection Types

| Value | DPLL Pin Type |
|-------|---------------|
| `ext` | External signal (default for inputs) |
| `gnss` | GNSS receiver (default for outputs) |
| `int` | Internal oscillator |
| `synce` | SyncE Ethernet port |
| `mux` | Multiplexed signal |

### Pin Indexing

The `reg` property corresponds to the hardware pin index:

**Input pins:**

| Index | Pin |
|:-----:|-----|
| 0 | REF0P |
| 1 | REF0N |
| 2 | REF1P |
| 3 | REF1N |
| 4 | REF2P |
| 5 | REF2N |
| 6 | REF3P |
| 7 | REF3N |
| 8 | REF4P |
| 9 | REF4N |

**Output pins:**

| Index | Pin |
|:-----:|-----|
| 0 | OUT0P |
| 1 | OUT0N |
| 2 | OUT1P |
| 3 | OUT1N |
| ... | ... |
| 18 | OUT9P |
| 19 | OUT9N |

When a differential pair is used, only the P-pin needs to be configured.
The N-pin of a differential pair is automatically handled by the driver
and not registered separately.

## Reference Sync

Reference sync pairs two input pins for sub-Hz locking. The `ref-sync-sources`
property on a clock input pin references one or more sync input pins:

```dts
sync0: pin@0 {
    reg = <0>;
    connection-type = "ext";
    label = "SMA1";
    supported-frequencies-hz = /bits/ 64 <1>;
};

pin@1 {
    reg = <1>;
    connection-type = "ext";
    label = "SMA2";
    supported-frequencies-hz = /bits/ 64 <10000 10000000>;
    ref-sync-sources = <&sync0>;
};
```

In this example, pin 1 (the clock source at 10 kHz or 10 MHz) can be
paired with pin 0 (a 1 Hz sync source). The pairing is activated at
runtime via the `dpll` tool. See
[Reference Sync](DPLL-Pins#reference-sync-ref_sync).

## Examples

### I2C with Two DPLL Channels

```dts
i2c {
    #address-cells = <1>;
    #size-cells = <0>;

    dpll@70 {
        compatible = "microchip,zl30732";
        reg = <0x70>;
        dpll-types = "pps", "eec";

        input-pins {
            #address-cells = <1>;
            #size-cells = <0>;

            sync0: pin@0 {
                reg = <0>;
                connection-type = "ext";
                label = "SMA1";
                supported-frequencies-hz = /bits/ 64 <1>;
            };

            pin@1 {
                reg = <1>;
                connection-type = "ext";
                label = "SMA2";
                supported-frequencies-hz = /bits/ 64 <10000 10000000>;
                ref-sync-sources = <&sync0>;
            };
        };

        output-pins {
            #address-cells = <1>;
            #size-cells = <0>;

            pin@3 {
                reg = <3>;
                connection-type = "gnss";
                esync-control;
                label = "Output 1";
                supported-frequencies-hz = /bits/ 64 <1 10000>;
            };
        };
    };
};
```

### SPI with One DPLL Channel

```dts
spi {
    #address-cells = <1>;
    #size-cells = <0>;

    dpll@0 {
        compatible = "microchip,zl30731";
        reg = <0>;
        spi-max-frequency = <12500000>;
        dpll-types = "pps";

        input-pins {
            #address-cells = <1>;
            #size-cells = <0>;

            sync1: pin@0 {
                reg = <0>;
                connection-type = "gnss";
                label = "GNSS_1PPS_IN";
                supported-frequencies-hz = /bits/ 64 <1>;
            };

            pin@1 {
                reg = <1>;
                connection-type = "gnss";
                label = "GNSS_10M_IN";
                supported-frequencies-hz = /bits/ 64 <10000000>;
                ref-sync-sources = <&sync1>;
            };
        };

        output-pins {
            #address-cells = <1>;
            #size-cells = <0>;

            pin@3 {
                reg = <3>;
                connection-type = "gnss";
                esync-control;
                label = "Output 1";
                supported-frequencies-hz = /bits/ 64 <1 10000>;
            };
        };
    };
};
```
