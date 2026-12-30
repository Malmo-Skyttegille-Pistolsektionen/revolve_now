# Hardware

> [!IMPORTANT]
> **The circuit boards are still under development.** Before ordering any on
> your own, [contact us](https://github.com/Malmo-Skyttegille-Pistolsektionen/revolve_now/issues) to confirm that you don't order something that
> does not work 100 % yet.

KiCad sources for the Revolve Now boards. Each board is kept at its current
revision; earlier revisions are not in the repository.

| Directory | Board | KiCad project |
|---|---|---|
| [`main/`](main/README.md) | Main board: ESP32-S3, target outputs, trigger inputs, Ethernet, audio | `revolvenow_main.kicad_pro` |
| [`controller/`](controller/README.md) | Controller board (the relay box): eight MOSFETs that switch the target outputs, no microcontroller | `revolvenow_controller.kicad_pro` |
| [`pcba/`](pcba/SOURCING.md) | Parts for a factory-assembled main board. Untested, and not ready to order | — |
| [`lib/`](lib/) | Symbols, footprints and logos shared by the boards | — |

## Opening a project

Open the board's `.kicad_pro` in KiCad 10; the files are saved by 10.0.6. Each
board directory's `fp-lib-table` points at `lib/revolvenow.pretty`, so keep
the board directories and `lib/` side by side.

## Fabrication output

Each board keeps what was sent to the fab in `<board>/fab/rev<n>/`:

| Path | What it is |
|---|---|
| `gerber/` | Gerbers and drill files, plotted output with the file names KiCad gave them |
| `revolvenow_<board>.pdf` | The schematic, printed to PDF |

Zip files are not committed, since git cannot show what changed in them. To
make the one a fab asks for, from this directory:

```bash
zip -j fab-upload.zip <board>/fab/rev<n>/gerber/*
```

Pictures of each board are in its README, rendered from the `.kicad_pcb` with
`kicad-cli`.
