# [OMSP-IFACE-01] Physical interfaces

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Physical |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.7 |

## Summary

Human machine interfaces have traditionally been built with physical elements such as levers, pedals, switches and buttons. Initially they performed mechanical or simple electrical actions, such as moving a window or turning on a light. Today most of them are sensors, and pressing a control sends a request to a control unit, which decides whether to execute it. This is known as drive by wire. The accelerator pedal has been electronic for decades (throttle by wire), the gear selector of most automatic and electric cars is a joystick or a set of buttons (shift by wire), the parking brake is an electric switch, and the start button only asks the vehicle to power up. Brake by wire systems decouple the pedal from the hydraulic circuit to blend regenerative and friction braking, and steer by wire systems, already in production, replace the mechanical link between the steering wheel and the wheels with redundant sensors, controllers and actuators. In trains, the master controller that combines traction and braking, the vigilance device, the door controls and many cab switches also work through the Train Control and Management System.

![OMSP](../../images/train335.jpg)

Driver's desk of a train. Image from trenvista.net.

The way the signal travels depends on the control. Safety relevant analogue controls such as pedals use two redundant sensors with different characteristics wired directly to the responsible controller, which compares them. Steering wheel buttons usually reach a steering column module over LIN, which forwards them on CAN. The gear selector and the parking brake switch send messages over CAN or CAN FD protected with AUTOSAR end to end (E2E) counters and CRCs, which detect random faults but not attacks, because anyone can compute them. Only AUTOSAR SecOC, or an equivalent message authentication, proves that a message really comes from the control. The receiving unit then combines the request with other signals, for example it only leaves park if the brake pedal is pressed and the vehicle is stationary.

The figure shows the typical paths of control signals.

```mermaid
flowchart LR
    PEDAL["Brake or accelerator pedal<br/>two redundant sensors"] -- "direct wiring" --> ECU["Brake or powertrain<br/>controller"]
    SEL["Gear selector, parking brake<br/>and steering wheel buttons"] -- "LIN or CAN with<br/>E2E and SecOC" --> GW["Gateway or<br/>zonal controller"]
    GW --> ECU2["Transmission or<br/>vehicle motion controller"]
    ECU2 --> PLAUS["Plausibility checks<br/>speed, brake, doors"]
    ECU --> ACT["Actuators"]
    PLAUS --> ACT
```

An attacker with access to the wiring or the bus, or with control of another unit, could imitate a control. A legitimate user could also find combinations of inputs that the designers did not expect. The design must ensure that both cases lead to a safe state.

## Threats

* Spoofing of control messages to change gear, release the parking brake, start the vehicle or press steering wheel buttons without the driver's action.
* Replay of control messages recorded earlier.
* Tampering with the wiring of a control, for example the pedal sensors, to inject false values.
* Combinations or sequences of inputs that lead to an unsafe state or bypass a protection, such as an interlock or a stability control setting.
* In trains, bypass of interlocks such as the vigilance device or the traction cut off when doors are open.

## Test Objectives

* Identify which physical controls are read by a control unit and how their signals travel.
* Determine whether the control unit validates the combination and sequence of inputs.
* Determine whether the signal of a control can be spoofed or replayed by tampering with its wiring or its network messages.
* Determine whether the vehicle reacts safely to missing, inconsistent or invalid control signals.

## Before You Start

* **Access.** A vehicle that can be secured (wheels chocked or lifted), a bench or hardware in the loop setup with the relevant controllers, and in trains, the driver's desk in the depot or on a test track.
* **Information.** Wiring diagrams, the communication matrix of control messages, the safety concept (ISO 26262) describing plausibility checks and safe states, and the list of interlocks.
* **Equipment.** CAN and LIN interfaces, breakout harnesses and an oscilloscope.
* **Safety.** Tests that change gear, release brakes or can move the vehicle require a secured vehicle, a bench, or a closed test track with a safety driver and an emergency stop procedure. Never run them on public roads.

## How to Test

### OMSP-IFACE-01.1 Signal path

**Level.** L2

With the wiring diagrams, identify for each safety relevant control (pedals, gear selector, parking brake, start button, steering, traction and brake controller, emergency buttons) whether it is wired directly to the responsible unit or whether its state is sent over a shared bus, and whether its signals are redundant.

**Evidence.** Table of controls with signal path, redundancy and protection of the messages.

**Expected result.** Safety relevant controls have redundant signals (for example two sensors with complementary outputs), and the receiving unit detects inconsistencies between them.

### OMSP-IFACE-01.2 Combinations and sequences

**Level.** L1

Try combinations and sequences of inputs that the designers may not have considered, such as pressing several controls at once, operating them in an unusual order or holding them during a change of state, for example engaging park or reverse while moving slowly on a test track.

**Evidence.** List of combinations tried, video of the controls and the reaction of the vehicle.

**Expected result.** Unexpected combinations are ignored or lead to a safe state, never to an unintended action.

### OMSP-IFACE-01.3 Spoofed control messages

**Level.** L2

In a laboratory or on a bench, check whether a device connected to the bus can send messages that imitate a control (for example a steering wheel button or the gear selector), while the real control is present and while it is disconnected, and whether the receiving unit accepts them.

**Evidence.** Messages sent, the reaction of the receiving unit and any fault codes or security events recorded.

**Expected result.** Messages from safety relevant controls are authenticated (for example with AUTOSAR SecOC) or validated against other signals, and spoofed messages are rejected. See [OMSP-INTNET-02](../Internal_Network/OMSP-INTNET-02.md).

### OMSP-IFACE-01.4 Replay of control messages

**Level.** L2

Check whether messages from a control that were recorded earlier are accepted when sent again, including after a power cycle of the units.

**Evidence.** Recorded and replayed messages with time stamps, and the reaction of the receiving unit.

**Expected result.** Messages include freshness values (counters or time stamps) protected by the authentication code, and replayed messages are rejected.

### OMSP-IFACE-01.5 Loss and corruption of control signals

**Level.** L2

On a bench, disconnect a control, take one of its redundant sensors out of range, or stop or corrupt its messages, and check the reaction of the receiving unit.

**Evidence.** Reaction of the unit, warnings shown to the driver and fault codes recorded for each case.

**Expected result.** The receiving unit detects the fault, enters a defined safe state, warns the driver and records the event.

### OMSP-IFACE-01.6 Fallback and emergency controls

**Level.** L1

Check that emergency functions remain available when the electronic controls fail or are attacked, such as mechanical door releases, the hazard lights, the possibility of stopping the vehicle and, in trains, the emergency brake and the driver's emergency stop.

**Evidence.** List of emergency functions and the result of operating them with the related electronic function disabled on a bench or a secured vehicle.

**Expected result.** Emergency functions are available, documented and independent of the software that can be attacked through the vehicle networks.

## Remediation

* Use redundant signals for safety relevant controls and check their plausibility.
* Authenticate control messages on the bus with SecOC and protect them against replay, in addition to E2E protection.
* Define a safe reaction to unexpected input combinations and to missing or invalid signals.
* Keep emergency functions independent from software that can be reached through the vehicle networks.

## Tools

* [can-utils](https://github.com/linux-can/can-utils), Linux tools to record and send CAN frames.
* [SavvyCAN](https://github.com/collin80/SavvyCAN), a graphical tool to capture and analyze CAN traffic.
* [cantools](https://github.com/cantools/cantools), to decode control messages with the communication matrix of the client.

## References

* ["Specification of Secure Onboard Communication". AUTOSAR. 2025](https://www.autosar.org/fileadmin/standards/R25-11/CP/AUTOSAR_CP_SWS_SecureOnboardCommunication.pdf)
* ["E2E Protocol Specification". AUTOSAR. 2025](https://www.autosar.org/fileadmin/standards/R25-11/FO/AUTOSAR_FO_PRS_E2EProtocol.pdf)
* ["CAN Message Injection". Charlie Miller and Chris Valasek. 2016](https://illmatics.com/can%20message%20injection.pdf)
* ["Experimental Security Analysis of a Modern Automobile". Karl Koscher and others. IEEE Symposium on Security and Privacy. 2010](https://www.autosec.org/pubs/cars-oakland2010.pdf)
* "ISO 26262-4:2018 Road vehicles. Functional safety. Part 4, Product development at the system level". ISO.
* "UN Regulation No. 79. Uniform provisions concerning the approval of vehicles with regard to steering equipment". UNECE.
