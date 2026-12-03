## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name: Harish R** | | **Reg. No.:26004102** | |
|---|---|---|---|
| **Date:17.11.2026** | | **Batch / Section:26ODJ121** | |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1280" height="454" alt="image" src="https://github.com/user-attachments/assets/c030e919-83d2-49f4-909d-45cc7c05f691" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="4096" height="1440" alt="image" src="https://github.com/user-attachments/assets/934c2cf5-95c8-4bdc-b6f1-7fff2500953d" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1425" height="746" alt="Screenshot 2026-09-30 162220" src="https://github.com/user-attachments/assets/c61e733d-0b3b-4e2e-8a6d-0234606471c7" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1561" height="861" alt="Screenshot 2026-10-07 154958" src="https://github.com/user-attachments/assets/44b65d55-e451-4814-a179-3c2be7236661" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1280" height="545" alt="image" src="https://github.com/user-attachments/assets/4c15478a-2dc0-44c5-8cf2-421e8c994a6b" />


### B. KCL – Current measurements

<img width="1280" height="575" alt="image" src="https://github.com/user-attachments/assets/c61a82a1-d096-4d64-98ef-567db5c9056a" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="3045" height="3067" alt="image" src="https://github.com/user-attachments/assets/3e96666b-7c04-48ec-b6bb-4b11d0c5eb58" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="3072" height="2379" alt="image" src="https://github.com/user-attachments/assets/1774d73b-9b3a-4693-81c4-4e22fae76f14" />
<img width="3072" height="1179" alt="image" src="https://github.com/user-attachments/assets/5bd0068e-be9f-40d0-8ec5-28faffe1ceff" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
