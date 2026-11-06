# 2 - From A to B (Set and Reset)

## Objective

Transport a box from sensor A to sensor B.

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
| Retroreflective Sensor A | `%I50.0` | Input | Sensor at conveyor start. TRUE when beam clear, FALSE when box detected. |
| Retroreflective Sensor B | `%I50.1` | Input | Sensor at conveyor end. TRUE when beam clear, FALSE when box detected. |
| FIO_Running | `%I50.2` | Input | Factory IO status. TRUE while simulation runs. |
| Conveyor | `%Q0.0` | Output | Belt conveyor motor. Set at Sensor A, reset at Sensor B. |

Full tag table exported from TIA Portal: [`src/PLC_Tags.xlsx`](src/PLC_Tags.xlsx).

## Logic

```
Network 1: Start at Sensor A

[/"Retroreflective Sensor A"] ----- ["FIO_Running"] ----- ( S "Conveyor" )


Network 2: Stop at Sensor B

[/"Retroreflective Sensor B"] ----- ( R "Conveyor" )


Network 3: Stop when simulation not running

[/"FIO_Running"] ----- ( R "Conveyor" )
```

Box at Sensor A latches the conveyor ON. Box at Sensor B unlatches it. Reset networks sit after the set network, so reset wins when both are active. Entry conveyor runs from the scene and needs no PLC output.

## Demo

![Demo](docs/demo.gif)

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM Advanced**, set its instance to use the **Siemens PLCSIM Virtual Ethernet Adapter**, and download the program to the simulated S7-1500. Plain PLCSIM will not work here — the Factory I/O driver needs a real Ethernet endpoint to connect to.
4. In Factory I/O, open the built-in scene **2 - From A to B (Set and Reset)** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-1200/1500** driver and set the model to **S7-1500**.
6. Press **Connect**, confirm the I/O points are mapped, then press **Run** in Factory I/O and put the PLC in RUN.

## Status

Done
