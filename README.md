## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name: DHARSHINI V** |  | **Reg. No.: 212225100010** |  |
|---|---|---|---|
| **Date: 02/12/2026** | | **Batch / Section:26OD2200** | |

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

<img width="3234" height="2044" alt="image" src="https://github.com/user-attachments/assets/e2d885ee-6e6a-4f22-b7b3-b004fc0f0e5a" />



**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1366" alt="image" src="https://github.com/user-attachments/assets/96aeb820-153b-4941-89c0-3cffe32a0875" />



**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1346" height="632" alt="bee exp 1" src="https://github.com/user-attachments/assets/b25c2073-66fe-4ef5-a794-72a1e15d37d2" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1279" height="654" alt="bee exp 1 image" src="https://github.com/user-attachments/assets/6c0b9422-c9e0-434b-97b5-088d4c09e7b3" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/1d8ae4fb-6736-43db-80b9-a0b750d8cc01" />


### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
<img width="2915" height="1282" alt="image" src="https://github.com/user-attachments/assets/6545aa4a-937b-4d22-be21-596af33120af" />



## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="2567" height="2160" alt="image" src="https://github.com/user-attachments/assets/71a4c05b-909e-4fc0-a16c-01433eaa7eeb" />
<img width="3278" height="1087" alt="image" src="https://github.com/user-attachments/assets/8a79e870-9086-4b2e-b917-c60869706f43" />



### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1600" height="1460" alt="image" src="https://github.com/user-attachments/assets/1a2c07f8-4112-4e8b-8bd3-1b643d0eb587" />
<img width="1024" height="799" alt="image" src="https://github.com/user-attachments/assets/43ecaa56-d0a7-4ba5-9293-ff9cb8f0d6d5" />




## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
