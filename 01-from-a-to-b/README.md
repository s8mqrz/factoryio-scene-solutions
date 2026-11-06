# 1 - From A to B

## Objective

Transport a box until it reaches a sensor.

## Difficulty

Beginner

## Software

- TIA Portal V16
- SIMATIC S7-1500 (software controller target in simulation)
- S7-PLCSIM Advanced, over the Siemens PLCSIM Virtual Ethernet Adapter
- Factory I/O
- Factory I/O driver: Siemens S7-1200/1500

## I/O Map

| Tag | Address | Type | Description |
|---|---|---|---|
| Retroreflective Sensor | `%I50.0` | Input | Retroreflective sensor at conveyor end. TRUE when beam clear, FALSE when box blocks beam. |
| FIO_Running | `%I50.1` | Input | Factory IO status. TRUE while simulation runs. |
| Conveyor | `%Q0.0` | Output | Belt conveyor motor. TRUE runs the belt. |

Full tag table exported from TIA Portal: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Logic

```
Network 1: Conveyor control

["Retroreflective Sensor"] ----- ["FIO_Running"] ----- ( "Conveyor" )
```

Conveyor runs while the sensor beam is clear and Factory IO runs. Box blocks the beam, conveyor stops.

## Demo

![Demo](docs/demo.gif)

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **1 - From A to B** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. Press **Connect**, confirm the I/O points are mapped, then press **Run** in Factory I/O and put the PLC in RUN.

## Status

Done
