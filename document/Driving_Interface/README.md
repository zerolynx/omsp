# [OMSP-IFACE] Driving Interface

## Summary

Driving interfaces are the controls the driver uses to operate the vehicle, and they are one of the entry points to its logic. They have evolved from electromechanical controls, in which a lever acted directly on a mechanism, to electronic controls that only send a request to a control unit (throttle, brake, shift and steer by wire, electronic parking brake, steering wheel buttons, touchscreens). The control unit decides whether to execute the request after checking the state of the vehicle, and that logic can be abused by an attacker, or by a user who finds a combination of inputs that the designers did not expect, to trigger actions that were not considered in the design.

In trains, the driver's desk combines physical controls such as the master controller, the vigilance device and the emergency brake with touchscreens of the signalling system and of the Train Control and Management System.

The figure shows the paths from the driver to the actuators and where each control applies.

```mermaid
flowchart LR
    D["Driver"] --> PC["Pedals, gear selector,<br/>parking brake and buttons<br/>IFACE-01"]
    D --> TS["Touchscreens and<br/>driver displays<br/>IFACE-02"]
    PC -- "direct wiring, LIN or CAN" --> CTRL["Control units<br/>brake, powertrain,<br/>steering, body"]
    TS -- "vehicle API and gateway" --> CTRL
    CTRL --> ACT["Actuators<br/>brakes, motors,<br/>steering, doors"]
    ATT["Attacker on the bus<br/>or compromised unit"] -. "spoofed requests" .-> CTRL
```

## Controls

* [**OMSP-IFACE-01** Physical interfaces](./OMSP-IFACE-01.md)
* [**OMSP-IFACE-02** Touchscreens](./OMSP-IFACE-02.md)
