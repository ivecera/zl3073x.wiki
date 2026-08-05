# Platform Configuration

The ZL3073x driver supports both **Device Tree** and **ACPI** based
systems. On both platforms, the same set of properties is used to configure
the device, DPLL channel types, and pin definitions.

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

## Device Tree Examples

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

## ACPI

On ACPI-based systems, the ZL3073x device is exposed using the `PRP0001`
compatibility mechanism, which allows ACPI firmware to provide Device
Tree-compatible properties via `_DSD`.

The same pin properties (`reg`, `label`, `connection-type`,
`esync-control`, `supported-frequencies-hz`, `ref-sync-sources`) are used
in ACPI as in Device Tree. Pin definitions are provided as hierarchical
data nodes using the UEFI Hierarchical Data Extension UUID.

### Required UUIDs

| UUID | Purpose |
|------|---------|
| `daffd814-6eba-4d8c-8a91-bc9bbf4aa301` | Device Properties (key-value pairs) |
| `dbb8e3e6-5886-4ba6-8795-1319f52a966b` | Hierarchical Data Extension (pin node containers) |

### Device Identification

- `_HID` must be set to `"PRP0001"`
- `_CRS` must define an `I2cSerialBusV2` resource with the device address
- `_DSD` must include the `compatible` property (e.g. `"microchip,zl30732"`)

### Hardware Topologies

**Direct I2C connection:** The DPLL device is declared directly under the
I2C controller scope.

**Connection via I2C mux:** If the DPLL is behind an I2C mux (e.g.
PCA9546/PCA9548), it must be declared under the mux channel device. The
`ResourceSource` in `_CRS` must point to the channel device, not the root
controller.

### ACPI Example

The following example shows a ZL30732 behind an I2C mux with selected
input and output pins:

```asl
Scope (\_SB.DI00.SBUS.MUX0.CH03) {
    Device (DPLL) {
        Name (_HID, "PRP0001")
        Name (_CRS, ResourceTemplate () {
            I2cSerialBusV2 (0x0071, ControllerInitiated, 0x000186A0,
                AddressingMode7Bit, "\\_SB_.DI00.SBUS.MUX0.CH03",
                0x00, ResourceConsumer, , Exclusive,
            )
        })

        Name (_DSD, Package (0x04) {
            ToUUID ("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
            Package (0x03) {
                Package (0x02) { "compatible", "microchip,zl30732" },
                Package (0x02) { "reg", 0x71 },
                Package (0x02) { "dpll-types",
                    Package (0x02) { "eec", "pps" }
                }
            },

            ToUUID ("dbb8e3e6-5886-4ba6-8795-1319f52a966b"),
            Package (0x02) {
                Package (0x02) { "input-pins", "IPNS" },
                Package (0x02) { "output-pins", "OPNS" }
            }
        })

        /* Input pin container */
        Name (IPNS, Package (0x02) {
            ToUUID ("dbb8e3e6-5886-4ba6-8795-1319f52a966b"),
            Package (0x04) {
                Package (0x02) { "pin@0", "IP00" },
                Package (0x02) { "pin@1", "IP01" },
                Package (0x02) { "pin@2", "IP02" },
                Package (0x02) { "pin@5", "IP05" }
            }
        })

        /* Output pin container */
        Name (OPNS, Package (0x02) {
            ToUUID ("dbb8e3e6-5886-4ba6-8795-1319f52a966b"),
            Package (0x02) {
                Package (0x02) { "pin@0", "OP00" },
                Package (0x02) { "pin@6", "OP06" }
            }
        })

        /* 1PPS sync source */
        Name (IP00, Package (0x02) {
            ToUUID ("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
            Package (0x05) {
                Package (0x02) { "reg", 0x0 },
                Package (0x02) { "label", "1PPS_IN1" },
                Package (0x02) { "connection-type", "ext" },
                Package (0x02) { "ref-sync-sources",
                    Package (0x01) { "^DPLL.IP01" }
                },
                Package (0x02) { "supported-frequencies-hz",
                    Package (0x04) { 1, 25, 100, 1000 }
                }
            }
        })

        /* 1PPS sync target */
        Name (IP01, Package (0x02) {
            ToUUID ("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
            Package (0x04) {
                Package (0x02) { "reg", 0x1 },
                Package (0x02) { "label", "1PPS_IN0" },
                Package (0x02) { "connection-type", "ext" },
                Package (0x02) { "supported-frequencies-hz",
                    Package (0x04) { 1, 25, 100, 1000 }
                }
            }
        })

        /* NIC recovered clock input */
        Name (IP02, Package (0x02) {
            ToUUID ("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
            Package (0x04) {
                Package (0x02) { "reg", 0x02 },
                Package (0x02) { "label", "RCLKA_IN" },
                Package (0x02) { "connection-type", "mux" },
                Package (0x02) { "supported-frequencies-hz",
                    Package (0x03) { 62500000, 78125000, 100000000 }
                }
            }
        })

        /* GNSS 10 MHz input with ref-sync to 1PPS */
        Name (IP05, Package (0x02) {
            ToUUID ("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
            Package (0x05) {
                Package (0x02) { "reg", 0x05 },
                Package (0x02) { "label", "GNSS_10M_IN" },
                Package (0x02) { "connection-type", "gnss" },
                Package (0x02) { "ref-sync-sources",
                    Package (0x01) { "^DPLL.IP08" }
                },
                Package (0x02) { "supported-frequencies-hz",
                    Package (0x01) { 10000000 }
                }
            }
        })

        /* SMA output */
        Name (OP00, Package (0x02) {
            ToUUID ("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
            Package (0x04) {
                Package (0x02) { "reg", 0x0 },
                Package (0x02) { "label", "SMA0_OUT" },
                Package (0x02) { "connection-type", "ext" },
                Package (0x02) { "supported-frequencies-hz",
                    Package (0x06) { 1, 25, 100, 1000, 10000000, 25000000 }
                }
            }
        })

        /* SyncE clock output */
        Name (OP06, Package (0x02) {
            ToUUID ("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
            Package (0x04) {
                Package (0x02) { "reg", 0x06 },
                Package (0x02) { "label", "SYNC_CLK1" },
                Package (0x02) { "connection-type", "synce" },
                Package (0x02) { "supported-frequencies-hz",
                    Package (0x01) { 156250000 }
                }
            }
        })
    }
}
```
