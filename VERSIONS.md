# Versions

Changes per release of the OrcaSlicer bundle, newest first. Each release is a
`dist/Snapmaker-J1-Klipper-<version>.orca_printer` file. Earlier bundles stay in
[`dist/`](dist). The bundle id does not change, so importing a newer release updates the
presets already installed.

## 1.4.9 (2026-11-22)

Bundle: [`dist/Snapmaker-J1-Klipper-1.4.9.orca_printer`](dist/Snapmaker-J1-Klipper-1.4.9.orca_printer)

Use KlipperSnapmakerJ1 **v1.5.0 or newer** on the printer. Older versions work, but every
toolchange waits for the temperature to settle.

- **Ooze prevention is on again** in all process presets (`ooze_prevention = 1`,
  [issue #1](https://github.com/jacob3141/snapmaker-j1s-klipper-orca/issues/1)). The settings
  come from the Snapmaker system presets: a parked nozzle cools by 70 °C, and OrcaSlicer
  reheats it 90 s before it is needed, while it is still parked. A nozzle that is not needed
  again is switched off.
  - Why: a nozzle kept at full print temperature in its park builds up pressure. It then
    oozes on its next move, and with the prime tower off nothing re-primes it.
  - 1.4.5 had switched ooze prevention off because Klipper's `M109` waited for the
    temperature to settle after every toolchange. KlipperSnapmakerJ1 v1.5.0 changed `M109`
    to wait only until the nozzle is 1 °C below its target, as the stock firmware does. With
    an older KlipperSnapmakerJ1, every toolchange waits for the temperature to settle again.
- **Start G-code:** after priming, the second nozzle parks at its standby temperature
  (first-layer temperature − 70 °C) instead of its print temperature. It stays at print
  temperature only if ooze prevention is switched off. If the first change to that nozzle
  comes less than about 90 s after the print start, OrcaSlicer inserts no preheat, and the
  toolchange waits roughly 30–60 s while the nozzle reheats in its parking position.
- **Print start in prints that use T1:** OrcaSlicer's ooze prevention selects the first tool
  with a waiting `M109`. The nozzle therefore heats up sealed beside the prime line and
  touches down only briefly on the first point of the print, as it already did with a prime
  tower. Prints with T0 only still heat up sealed on the exact start point.
- **Accelerations match the printer preset:** the process presets now set the default, inner
  wall, sparse infill, solid infill and travel acceleration to 4000 mm/s², the extruding limit
  of the printer presets. Before, they inherited them from the Snapmaker system presets (up to
  10000 mm/s², depending on the OrcaSlicer version), and OrcaSlicer warned that the
  acceleration exceeds the printer's maximum.
- **Max. speed X / Y 300 mm/s** in the printer presets (was 200), the travel speed of the
  process presets. It only affects OrcaSlicer's time estimate: the printer's noise mode still
  sets the real limit, 200 mm/s in the published `NORMAL` mode.
- **Toolchange:** the old nozzle no longer parks at print height before the tool select. The
  printer's `T0`/`T1` macro lifts 2 mm first and then parks, so the hot nozzle does not cross
  the print at print height. The lift can pull thin strings, which is why 1.4.7 had added the
  extra parking move.
- **Z-hop off** in the printer presets for both extruders (was 0.4 mm, inherited). The PETG
  filament presets already had it off.
- **Nozzle type hardened steel** for both extruders (was brass for the first, not set for the
  second). The filament temperatures are unchanged and were tuned with brass: hardened steel
  may need about 5–10 °C more.
- **Skirt:** 1 loop instead of 4 in all process presets.
- **Support filament:** support/raft base and interface are set to *Default* in all process
  presets (the interface was fixed to filament 1), so support uses the filament in use.
- **Versioned bundle file:** the build writes `dist/Snapmaker-J1-Klipper-<version>.orca_printer`
  and keeps the bundles of earlier releases. The unversioned
  `dist/Snapmaker-J1-Klipper.orca_printer` is the 1.4.8 bundle.
- New `VERSIONS.md`.

Upgrading: import the new bundle with **File → Import → Import Configs…**. OrcaSlicer updates
the existing presets.
