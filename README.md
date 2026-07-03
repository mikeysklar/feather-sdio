# feather-sdio

A simple SDIO breakout FeatherWing adapter board.

This is a small adapter board that breaks out the SDIO bus on an
[Adafruit Feather](https://learn.adafruit.com/adafruit-feather) so you can
test SDIO peripherals (SD cards, SDIO Wi-Fi modules, etc.) without pulling out
a breadboard every time.

## Why

Prototyping SDIO on a Feather usually means wiring up the same handful of
signals on a breadboard over and over. This board makes that a plug-in
FeatherWing so testing SDIO is quick and repeatable.

## Design files

Designed in [KiCad](https://www.kicad.org/). The project lives in the
[`feather-sdio/`](feather-sdio/) directory:

- `feather-sdio.kicad_pro` — project file
- `feather-sdio.kicad_sch` — schematic
- `feather-sdio.kicad_pcb` — PCB layout
- `feather-sdio.step` — 3D model export

## Photos

_Coming soon._

## License

Licensed under the [GNU General Public License v3.0](LICENSE).
