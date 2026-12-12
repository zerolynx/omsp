# [OMSP-INFO-04] Screen

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical | Stationary |

## Summary

Screens let users manage the configuration of different systems, by touch or with buttons. Each screen is meant to fulfil a specific function. Since any input of the vehicle can be a potential risk, this control checks that a user cannot reach other resources of the vehicle by taking advantage, for example, of a poor implementation of the interface presented to them. This is especially important for screens in areas used by passengers, such as rear seat entertainment in cars and seat back screens in trains.

![OMSP](/images/screen.jpg)

Example of a train screen.

## Test Objectives

* Determine whether the user can leave the intended interface and reach the underlying system.
* Determine whether buttons, screen edges, gestures, keyboards or connectors give access to unintended functions.

## How to Test

There are many known cases in which a combination of buttons, or touching the edges of a touchscreen, gives access to a higher level of the system. The tester should focus on escaping from the interface presented to the user.

### OMSP-INFO-04.1 Buttons

Try physical buttons and combinations of them (long presses, simultaneous presses, presses during boot).

**Expected result.** Buttons cannot be used to leave the main flow of the application.

### OMSP-INFO-04.2 Edges and gestures

Try swipes from the edges, multi finger gestures and long presses that open system bars, notifications or recent applications.

**Expected result.** System gestures are disabled where they are not needed.

### OMSP-INFO-04.3 Keyboards

If the screen shows a virtual keyboard, check whether its settings, dictation, search or shortcuts give access to other applications. Repeat with a physical keyboard connected to any available port.

**Expected result.** Keyboard settings and shortcuts that are not needed are disabled.

### OMSP-INFO-04.4 Connectors and boot

Check the connectors of the screen (USB, service ports) and whether the boot process can be interrupted to reach a recovery or bootloader menu.

**Expected result.** Unused connectors are disabled, and recovery and bootloader menus are locked.

## Remediation

* Run passenger and driver screens in kiosk mode with system gestures disabled.
* Restrict keyboards and disable unused connectors.
* Lock the bootloader and recovery menus.

## Tools

* USB keyboards and the tools of [OMSP-BUSLOGIC-01](../Business_Logic/OMSP-BUSLOGIC-01.md).

## References
