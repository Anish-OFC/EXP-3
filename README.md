# EXP-3

EXPT NO: 3 — STAIRCASE WIRING

AIM

To control a lamp from two locations using two-way (SPDT) switches.

APPARATUS REQUIRED:

1. Incandescent lamp — 40 W (example rating) — 1 No.
2. Lamp holder — pendent type — 1 No.
3. SPDT switch — 230 V, 6 A (example rating) — 2 Nos.
4. Wires — 1/16 in (example size) — as required.
5. P.V.C. pipe — 1/2 in (example size) — as required.
6. Wooden board — 1 No.
7. Round block — 1 No.

The example component sizes and ratings must be checked against the actual lab equipment by the instructor. Keep the supply isolated while wiring; only test the circuit under qualified supervision.

The circuit, tabulation, and simulation screenshots below are from the [provided EXP-3 example repository](https://github.com/aathish-16/EXP-3). They are reference images from that example, not captures or measurements from this repository's own run.

Theory:

- A two-way switch is placed near the lower end of the stairs, with the second switch near the upper end.
- The lamp can be switched on or off from either location.
- This arrangement is useful at stairways and rooms with two convenient switching locations.
- Two SPDT switches are connected using traveller wires so either switch position can control the lamp.

PROCEDURE

- Place the accessories on the wiring board according to the circuit diagram, with the supply isolated.
- Place the P.V.C. pipe and route the insulated wires through it.
- Connect the phase conductor to the common terminal of SPDT switch 1.
- Connect the traveller terminals of SPDT switch 1 to the corresponding terminals of SPDT switch 2 for the direct connection.
- For the cross connection, cross the traveller wires between the two SPDT switches.
- Connect the common terminal of SPDT switch 2 to one terminal of the lamp holder.
- Connect the other lamp-holder terminal to neutral.
- Have the instructor inspect the wiring before the supply is energized.
- Under qualified supervision, test the lamp for the switch-position combinations.

Direct connection: CIRCUIT DIAGRAM:

![Staircase wiring direct-connection circuit from the example](https://github.com/user-attachments/assets/e88be934-8bbc-439c-84a4-2c4ba7b56616)


Tabulation: 1

![Direct-connection truth table from the example](https://github.com/user-attachments/assets/56633132-fac0-4f91-bf0d-21dc91fb1b3c)


Cross connection: CIRCUIT DIAGRAM:

![Staircase wiring cross-connection circuit from the example](https://github.com/user-attachments/assets/cd3f4d60-849c-4db7-be1b-8372ffca3af9)


Tabulation: 2

![Cross-connection truth table from the example](https://github.com/user-attachments/assets/03a8ac2b-b4bd-40e9-bdc9-a332b8b8c161)

![Additional cross-connection tabulation from the example](https://github.com/user-attachments/assets/dc041942-5b5f-4829-8778-535af8dba876)

## SIMULATION USING PROTEUS

The following Proteus screenshots are examples from the linked repository, not records of this repository's own simulation.

### Direct connection – simulation

![Proteus direct-connection simulation from the example](https://github.com/user-attachments/assets/407cdfb4-b8a0-4880-b6c8-95f81c6a34d1)

### Cross connection – simulation

![Proteus cross-connection simulation from the example](https://github.com/user-attachments/assets/a6a5658c-54a6-4fec-a9f8-0f9b1d486784)


RESULT:

The supplied example demonstrates that both direct and cross staircase connections allow one lamp to be operated from two locations using two-way switches.



