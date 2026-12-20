# Probe wiring investigation (Li-ion / LDO board)

Working notes from bringing up the Li-ion revision of the PCB (2-pin JST battery
connector, MCP1700 2.2 V LDO, ME54BS03 module) with the firmware on
`ncs-3.4.1-test` (commit f7a0d29, NCS v3.4.1).

**Status: resolved.** The divider power pins are swapped on this board: the
AIN4 divider is powered from P1.10 and the AIN5 divider from P1.09. After
swapping them in the overlay (commit ffa87ce on `ncs-3.4.1-test`), the firmware
reads both probes correctly:

```
<inf> app: Probe 1: 10520 ohms, 23.86 C
<inf> app: Probe 2: 10674 ohms, 23.54 C
```

## Symptom

With two 10 kΩ NTC probes plugged in (B3950, measured at 9.7 kΩ with an
ohmmeter), both probes log `Probe N is out of range - check that it is connected`
every minute and `MeasuredValue` stays null. With app info logs turned on, the
ADC reads exactly 0:

```
<inf> app: VDD: raw 2510, 2206 mV
<inf> app: PROBE #1: raw 0, 0 mV of 2206 mV
<err> app: Probe 1 is out of range - check that it is connected
<inf> app: PROBE #2: raw 0, 0 mV of 2206 mV
<err> app: Probe 2 is out of range - check that it is connected
```

A 10 kΩ NTC at about 25 °C on a 10 kΩ divider should read about 1100 mV.

## What the firmware expects

The overlay (`boards/nrf54l15dk_nrf54l15_cpuapp_minewsemi.overlay`) and the
schematic in `Hardware/DualTemperatureSensorBattery` (coin-cell version) agree.
This is the netlist exported with `kicad-cli sch export netlist`:

| Net | Connected to |
|---|---|
| `PROBE_1_PWR` | U1 P1.09 → R1 |
| `PROBE_1_DIVIDER` | R1, C5, connector P2 pin 2, U1 P1.11/AIN4 |
| `PROBE_2_PWR` | U1 P1.10 → R2 |
| `PROBE_2_DIVIDER` | R2, C4, connector P1 pin 2, U1 P1.12/AIN5 |
| `GND` | P1 pin 1, P2 pin 1, … |

The firmware drives the divider power pin high, waits `PROBE_SETTLE_MS`, then
samples the AIN channel.

## Tests on the Li-ion board

All of these were done with no reflash, over SWD with a J-Link. The GPIO pins
were driven by writing `GPIO P1 OUTSET` (`0x500D8204`) repeatedly while the
firmware kept running its once-a-minute measurement.

| Divider power | Probe on AIN4 | Probe on AIN5 |
|---|---|---|
| Firmware only, `PROBE_SETTLE_MS` 50 ms | 0 mV | 0 mV |
| Firmware only, `PROBE_SETTLE_MS` 1000 ms | 0 mV | 0 mV |
| P1.09 forced high (probe in position 2 not seated) | 0 mV | 0 mV |
| P1.09 forced high (probe re-seated) | 0 mV | **~1086 mV, 25.7 °C** |
| **P1.10 forced high** | **~1110 mV, 24.6 °C** | 0 mV |
| P1.09 + P1.10 forced high | ~1110 mV, 24.7 °C | 0 mV |

Other checks:

- GPIO configuration is as intended. `P1 DIR` = `0x600` (P1.09 and P1.10 are
  outputs), `PIN_CNF[9..10]` = 3, and `PIN_CNF[11..12]` = 2 (analog,
  input buffer off).
- Sampling `P1 OUT` during a normal measurement shows the firmware does
  drive P1.09 and P1.10 high, for about 90 ms each. Settle time is not the
  cause: 1000 ms behaves the same as 50 ms.
- Swapping the two probes between the connectors: each probe reads correctly
  in position 1 and 0 mV in position 2. Both probes are fine.
- An earlier multimeter reading with both pins forced high showed 2.18 V on
  the probe 2 connector. That is the full supply, as if nothing were pulling
  the node down.

## Conclusions

1. **Both divider power pins are swapped on this board relative to the
   schematic in the repo.** The wiring is:

   | ADC input | Firmware at f7a0d29 powers | This board is powered by |
   |---|---|---|
   | AIN4 (probe 1) | P1.09 | **P1.10** |
   | AIN5 (probe 2) | P1.10 | **P1.09** |

   The firmware therefore always sampled an unpowered divider and read 0 mV.
   This matches the mapping from before "Changes to support Revision B of the
   PCB" (2086259): that commit swapped AIN4/AIN5 in the overlay. The Li-ion
   board seems to follow the pre-Rev B wiring.
2. **The position-2 connector has an intermittent contact.** The early "probe
   2 never works" results came from that, not from the wiring. With the
   divider powered and the probe not seated, the node sits at the supply
   (2.18 V on the multimeter, 2202–2206 mV on the ADC).
3. **Settle time was not the cause.** `PROBE_SETTLE_MS` is back to 50 ms.
4. Silkscreen and firmware numbering differ. In the schematic, `PROBE_1` goes
   to connector **P2** and `PROBE_2` to connector **P1**.

### Side finding: open-circuit detection is too tight

A badly seated probe read 2202 mV with a 2206 mV supply. That passes the
`val_mv >= supply_mv` check in `read_probe_resistance()`, so the firmware
published **-70.75 °C** (5.5 MΩ). The rejection threshold needs a margin,
for example anything above ~98 % of VDD.

## Next steps

- [x] Find the wiring of the position-2 divider: P1.09 → AIN5.
- [x] Swap the divider power pins in the overlay (ffa87ce on `ncs-3.4.1-test`).
- [x] Set `PROBE_SETTLE_MS` back to 50 ms.
- [ ] Make the pin swap a separate board revision or file suffix, so Rev B
      boards keep working. ffa87ce is specific to this board.
- [ ] Add a margin to the open-circuit check, so a disconnected probe is never
      published as a temperature.
- [ ] Check the position-2 connector's solder joints (intermittent contact).
- [ ] Add the Li-ion revision's schematic to `Hardware/`, or note which
      revision each board is.

## How the tests were done

Logs are read over RTT. This build has `CONFIG_LOG_RUNTIME_FILTERING=y` with a
runtime default of ERR, so `<inf>` lines from the app are filtered out. To see
them without reflashing, write the app module's filter word in RAM. The
address comes from `arm-zephyr-eabi-nm build/firmware/zephyr/zephyr.elf | grep log_dynamic_app`.
`0x924` sets level 4 (debug) in slots 0–3:

```
w4 0x20001810 0x924
```

`JLinkRTTLogger` could not find the control block on this target. Instead,
the RTT up buffer is drained in a loop with JLinkExe:

- read `WrOff`/`RdOff` from `_SEGGER_RTT + 0x24`;
- `savebin` the buffer;
- write `RdOff = WrOff`.

The buffer is only 1 KB, so without draining it fills about two minutes after
boot and later logs are dropped.

Forcing a divider on, or off (`OUTCLR` = `0x500D8208`), from a JLinkExe
command file:

```
device NRF54L15_M33
si SWD
speed 4000
connect
w4 0x500D8204 0x400   // P1.10 high; 0x200 = P1.09, 0x600 = both
exit
```

The firmware clears the pin at the end of each measurement, so the write has to
be repeated every few seconds to keep the divider powered for a multimeter
measurement.
