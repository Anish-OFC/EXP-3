# Experiment 3: Staircase Wiring

## Aim

To control one lamp from two different locations using two SPDT (two-way) switches, and to compare direct and cross-connected traveller arrangements.

## Apparatus

| No. | Apparatus | Quantity |
| ---: | --- | ---: |
| 1 | SPDT two-way switches | 2 |
| 2 | Lamp and compatible holder | 1 set |
| 3 | Insulated conductors and connecting leads | As required |
| 4 | Wiring board and conduit | 1 set |
| 5 | Approved, protected training supply | 1 |
| 6 | Continuity tester or multimeter | 1 |

Use components rated for the lab trainer. Keep the circuit isolated while making or changing connections. Energize it only after instructor inspection, on an approved training board, under supervision. Do not use this report as instructions for domestic mains wiring.

## Theory

An SPDT switch has one common terminal (`C`) that connects to one of two traveller terminals (`T1` or `T2`). In staircase wiring, the phase conductor reaches the common terminal of switch S1. Two traveller wires connect S1 to S2. The common terminal of S2 feeds the lamp, and the other lamp terminal returns to neutral.

For this report, switch position `0` means its common is connected to `T1`; position `1` means it is connected to `T2`.

- **Direct connection:** `T1` connects to `T1′`, and `T2` connects to `T2′`. The lamp is on when both switches select the same traveller: `Lamp = NOT (S1 XOR S2)`.
- **Cross connection:** `T1` connects to `T2′`, and `T2` connects to `T1′`. The lamp is on when the switches select opposite travellers: `Lamp = S1 XOR S2`.

Either switch changes the lamp state when toggled, regardless of the other switch's position.

## Circuit diagrams

The diagrams show the traveller connections and one possible selected contact in each switch. The other contact is shown as the alternate position.

### A. Direct connection

![Direct staircase wiring: T1 to T1 prime and T2 to T2 prime](diagrams/direct-connection.svg)

### B. Cross connection

![Cross staircase wiring: T1 to T2 prime and T2 to T1 prime](diagrams/cross-connection.svg)

## Procedure

1. Isolate the training supply. Identify each switch's common and traveller terminals from its markings or with a continuity tester.
2. Connect the phase feed to S1 common, the lamp feed to S2 common, and the lamp return to neutral, following the lab trainer's approved diagram.
3. For the direct arrangement, connect the traveller pairs straight across (`T1–T1′`, `T2–T2′`).
4. Have the instructor inspect the isolated circuit before testing. Under supervision, check all four switch-position combinations and record the lamp state.
5. Isolate the supply again before changing any wire. Cross the traveller pairs (`T1–T2′`, `T2–T1′`).
6. Have the instructor inspect the circuit again, then check and record all four switch-position combinations.

## Observations

### Tabulation 1: Direct connection

| S1 position | S2 position | Expected lamp state |
| ---: | ---: | --- |
| 0 | 0 | ON |
| 0 | 1 | OFF |
| 1 | 0 | OFF |
| 1 | 1 | ON |

### Tabulation 2: Cross connection

| S1 position | S2 position | Expected lamp state |
| ---: | ---: | --- |
| 0 | 0 | OFF |
| 0 | 1 | ON |
| 1 | 0 | ON |
| 1 | 1 | OFF |

These tables show the expected circuit logic. If this experiment is performed physically, record the observed ON/OFF state for each row after the supervised test.

## Result

The truth tables show that both direct and cross traveller arrangements let either switch change the lamp state from either location. The direct arrangement is ON for matching switch positions; the cross arrangement is ON for opposite positions.
