# [OMSP-IFACE-01] Physical interfaces

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical | Stationary, In motion |

## Summary

Human machine interfaces have traditionally been built with physical elements such as levers, pedals, switches and buttons. Initially they performed mechanical or simple electrical actions, such as moving a window or turning on a light. Today most of them are sensors. Pressing a button sends a request to a control unit, which decides whether to execute it. The gear selector, the parking brake, the start button and, in trains, the traction and brake controller usually work this way.

![OMSP](/images/train335.jpg)

Driver's desk of a train. Image from trenvista.net.

## Test Objectives

* Identify which physical controls are read by a control unit and how their signals travel.
* Determine whether the control unit validates the combination and sequence of inputs.
* Determine whether the signal of a control can be spoofed by tampering with its wiring or its network messages.

## How to Test

### OMSP-IFACE-01.1 Signal path

With the wiring diagrams, identify for each safety relevant control (gear selector, parking brake, start button, traction and brake controller, emergency buttons) whether it is wired directly to the responsible unit or whether its state is sent over a shared bus.

**Expected result.** Safety relevant controls have redundant signals (for example two sensors with complementary outputs), and the receiving unit detects inconsistencies.

### OMSP-IFACE-01.2 Combinations and sequences

Try combinations and sequences of inputs that the designers may not have considered, such as pressing several controls at once, operating them in an unusual order or holding them during a state change.

**Expected result.** Unexpected combinations are ignored or lead to a safe state, never to an unintended action.

### OMSP-IFACE-01.3 Spoofed control messages

In a laboratory or on a bench, check whether a device connected to the bus can send messages that imitate a control (for example, a steering wheel button or the gear selector) and whether the receiving unit accepts them.

**Expected result.** Messages from safety relevant controls are authenticated (for example with AUTOSAR SecOC) or validated against other signals, and spoofed messages are rejected. See [OMSP-INTNET-02](../Internal_Network/OMSP-INTNET-02.md).

### OMSP-IFACE-01.4 Replay of control messages

Check whether messages from a control that were recorded earlier are accepted when sent again.

**Expected result.** Messages include freshness values (counters or timestamps), and replayed messages are rejected.

## Remediation

* Use redundant signals for safety relevant controls and check their plausibility.
* Authenticate control messages on the bus and protect them against replay.
* Define a safe reaction to unexpected input combinations.

## Tools

* [can-utils](https://github.com/linux-can/can-utils), Linux tools to record and send CAN frames.
* [SavvyCAN](https://github.com/collin80/SavvyCAN), a graphical tool to capture and analyze CAN traffic.

## References

* ["Specification of Secure Onboard Communication". AUTOSAR](https://www.autosar.org/fileadmin/standards/R23-11/CP/AUTOSAR_CP_SWS_SecureOnboardCommunication.pdf)
