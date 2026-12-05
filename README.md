# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name: RITHINKA R** | | **Reg. No.: 26019415** | |
|---|---|---|---|
| **Date:04.12.2026** | | **Batch / Section: 260DJ153** | |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1600" height="645" alt="BEEE 5 1" src="https://github.com/user-attachments/assets/b3089c82-f15a-4954-9044-83aeb26be8ee" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1599" height="645" alt="BEEE 5 2" src="https://github.com/user-attachments/assets/677b97ac-2890-42a6-b09d-3f34f23c41b1" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1184" height="445" alt="509935466-42a0f5a6-7ea8-4f70-b885-775614f40f9e" src="https://github.com/user-attachments/assets/b940b154-23e7-4cfd-a3b7-f0e3fe2ba6f1" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="850" height="308" alt="509935557-c321a284-ce2f-4aca-8a21-17177edae70a" src="https://github.com/user-attachments/assets/90c34fbe-5117-4f19-92bc-96f4f85f2911" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ________ Ω, constant)

<img width="1599" height="899" alt="BEEE 5 1 1" src="https://github.com/user-attachments/assets/371c2d4b-8989-4c88-b15e-fd7e4faa4700" />


### B. Load regulation (Vin = ________ V, constant; VNL = ________ V)

<img width="1599" height="899" alt="BEEE 5 2 2" src="https://github.com/user-attachments/assets/d57ec780-7146-4758-b80d-af4c89c176da" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1599" height="899" alt="5 1 2" src="https://github.com/user-attachments/assets/a61e6026-2c19-421c-bd03-e39b22b1f152" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1599" height="780" alt="BEEE 5 2 2 2" src="https://github.com/user-attachments/assets/37ed812b-2971-41a6-9b73-ffa21a9c7dd4" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
