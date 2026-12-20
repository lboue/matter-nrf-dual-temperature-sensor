# Probe wiring investigation (Li-ion / LDO board)

Working notes from bringing up the Li-ion revision of the PCB (2-pin JST battery
connector, MCP1700 2.2 V LDO, ME54BS03 module) with the firmware on
`ncs-3.4.1-test` (commit f7a0d29, NCS v3.4.1). This is still in progress: the
probe 1 cause is identified, probe 2 is still open.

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
| P1.09 forced high | 0 mV | 0 mV |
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

## Conclusions so far

1. **Probe 1 / AIN4: this board's power pins are swapped relative to the
   schematic in the repo.** On the Li-ion board, the AIN4 divider is powered by
   P1.10, not P1.09. The firmware powers P1.09 and samples AIN4, so it always
   reads 0.
2. **Probe 2 / AIN5: still unexplained.** It reads 0 mV whichever of P1.09 or
   P1.10 is driven, and with either probe. Possible causes:
   - the divider is powered from another pin;
   - the node is not routed to AIN5 on this board;
   - an assembly fault on the connector, R2 or the module pad.

   The 2.18 V reading points at the node not reaching AIN5 and/or the
   connector's ground pin being open.

The schematic and layout of the Li-ion revision are not in the repo, so this
can't be checked against its netlist yet.

## Next steps

- [ ] Get the Li-ion revision's schematic, or trace R1/R2 and the connectors
      on the board.
- [ ] With P1.09 forced high and a probe in position 2, measure both connector
      pins against GND. Expect ~1.1 V and 0 V.
- [ ] With the board unpowered, check continuity between the position-2
      connector ground pin and GND.
- [ ] Once probe 2 is understood, fix the overlay for this revision. Swap
      `probe_1_divider_power` to P1.10, and probe 2 to whatever it turns out
      to be. Ideally use a separate board revision or file suffix, so the
      coin-cell board keeps working.
- [ ] Set `PROBE_SETTLE_MS` back to 50 ms (the 1000 ms test build was local only).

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
