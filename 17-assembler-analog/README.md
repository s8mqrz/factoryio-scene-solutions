# Assembler (Analog)

## Objective

Assemble lids and bases using a two-axis pick and place with analog values.

## Difficulty

Advanced

## Software

- TIA Portal V16
- SIMATIC S7-1500 (software controller target in simulation)
- S7-PLCSIM
- Factory I/O
- Factory I/O driver: Siemens S7-PLCSIM

## I/O Map

| Tag | Address | Type | Description |
|---|---|---|---|
|  |  |  |  |

> Not filled in yet — populate from the TIA tag table once the solution is built.

## Logic

Ladder logic in text notation. Nothing written yet.

```
[Sensor_A] ----- ( Conveyor )
```

## Demo

![Demo](docs/demo.gif)

> `docs/demo.gif` does not exist yet. The image above will not render until it is recorded.

## How to Run

1. In TIA Portal V16, use **Project -> Retrieve** and select the `.zap16` archive in `tia/`.
2. Compile the PLC program (hardware configuration and software).
3. Start **S7-PLCSIM** and download the program to the simulated S7-1500.
4. In Factory I/O, open the built-in scene **Assembler (Analog)** from the scene library.
5. Open **File -> Drivers**, select the **Siemens S7-PLCSIM** driver and set the model to **S7-1500**.
6. Press **Connect**, confirm the I/O points are mapped, then press **Run** in Factory I/O and put the PLC in RUN.

## Status

Not started
