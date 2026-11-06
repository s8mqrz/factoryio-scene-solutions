# Factory I/O Scene Solutions

PLC solutions for the 21 built-in scenes shipped with Factory I/O, written in TIA Portal V16 for an S7-1500 controller and tested against S7-PLCSIM. Each scene gets its own folder holding the exported program source, a retrievable TIA archive, and a README documenting the I/O map and the control logic. The scenes run from Factory I/O's own library — this repository is the PLC side and the documentation only.

## Tools

- **TIA Portal V16** — programming and project archive (`.zap16`)
- **SIMATIC S7-1500** — target controller
- **S7-PLCSIM Advanced** — PLC simulation, over the Siemens PLCSIM Virtual Ethernet Adapter
- **Factory I/O** — 3D scene simulation, connected through the **Siemens S7-1200/1500** driver

Plain S7-PLCSIM is not enough: the Factory I/O driver connects over Ethernet, and only PLCSIM Advanced exposes an endpoint it can reach.

## Scenes

| No | Scene | Difficulty | Status | Link |
|---|---|---|---|---|
| 01 | 1 - From A to B | Beginner | Done | [01-from-a-to-b](01-from-a-to-b/) |
| 02 | 2 - From A to B (Set and Reset) | Beginner | Done | [02-from-a-to-b-set-reset](02-from-a-to-b-set-reset/) |
| 03 | 3 - Filling Tank (Timers) | Beginner | Not started | [03-filling-tank-timers](03-filling-tank-timers/) |
| 04 | 4 - Queue of Items (Counters) | Beginner | Not started | [04-queue-of-items-counters](04-queue-of-items-counters/) |
| 05 | Buffer Station | Intermediate | Not started | [05-buffer-station](05-buffer-station/) |
| 06 | Converge Station | Intermediate | Not started | [06-converge-station](06-converge-station/) |
| 07 | Separating Station | Intermediate | Not started | [07-separating-station](07-separating-station/) |
| 08 | Sorting by Height (Basic) | Intermediate | Not started | [08-sorting-by-height-basic](08-sorting-by-height-basic/) |
| 09 | Sorting by Weight | Intermediate | Not started | [09-sorting-by-weight](09-sorting-by-weight/) |
| 10 | Pick & Place (Basic) | Intermediate | Not started | [10-pick-and-place-basic](10-pick-and-place-basic/) |
| 11 | Elevator (Basic) | Intermediate | Not started | [11-elevator-basic](11-elevator-basic/) |
| 12 | Assembler | Intermediate | Not started | [12-assembler](12-assembler/) |
| 13 | Sorting Station | Advanced | Not started | [13-sorting-station](13-sorting-station/) |
| 14 | Sorting by Height (Advanced) | Advanced | Not started | [14-sorting-by-height-advanced](14-sorting-by-height-advanced/) |
| 15 | Elevator (Advanced) | Advanced | Not started | [15-elevator-advanced](15-elevator-advanced/) |
| 16 | Pick & Place XYZ | Advanced | Not started | [16-pick-and-place-xyz](16-pick-and-place-xyz/) |
| 17 | Assembler (Analog) | Advanced | Not started | [17-assembler-analog](17-assembler-analog/) |
| 18 | Level Control | Advanced | Not started | [18-level-control-pid](18-level-control-pid/) |
| 19 | Palletizer | Advanced | Not started | [19-palletizer](19-palletizer/) |
| 20 | Production Line | Advanced | Not started | [20-production-line](20-production-line/) |
| 21 | Automated Warehouse | Advanced | Not started | [21-automated-warehouse](21-automated-warehouse/) |

## Repo Structure

Every scene folder follows the same layout:

```
NN-scene-name/
├── src/      exported program source (SCL / LAD source, tag tables, block exports)
├── tia/      the TIA Portal V16 project archive (.zap16) for that scene
├── docs/     demo.gif and any supporting notes or screenshots
└── README.md objective, I/O map, logic, and how to run it
```

`.gitkeep` files hold the empty subfolders in Git until real content lands.

`*.zap16` and `*.gif` are stored through **Git LFS** (see `.gitattributes`) because both are binary and large.

## Note on scene files

The `.factoryio` scene files are **not included**. The 21 scenes are built-in content owned by Real Games and are installed with Factory I/O — open them from the scene library inside the application. `*.factoryio` is listed in `.gitignore` so a scene file saved into a working folder is never committed.

## Known gaps

- Only scenes 01 and 02 are built. The other 19 are marked **Not started** and are scaffolding only — no I/O map, no logic listing, no archive, no demo GIF in any of them.
- Difficulty bands (01-04 Beginner, 05-12 Intermediate, 13-21 Advanced) were assigned by hand, not taken from Factory I/O.

## License

MIT — see [LICENSE](LICENSE).
