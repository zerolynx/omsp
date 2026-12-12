# [OMSP-INFO-04] Screen

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Physical |
| Vehicle state | Stationary |
| Typical impact | Operational, Privacy |
| UN R155 Annex 5 | 4.3.5, 4.3.6, 4.3.7 |

## Summary

Screens let users manage the configuration of different systems, by touch, with buttons or rotary controllers, or by voice. Cars have a central display and, increasingly, a front passenger display and rear seat entertainment screens, while trains have seat back screens, passenger information displays and ticket or information kiosks. Behind each screen there is a computer, usually running Android, Linux or QNX, that shows a restricted interface such as a launcher, a media player or a single application in kiosk mode, while the underlying operating system offers much more, including settings, a file system, debugging tools and sometimes a shell.

Each screen is meant to fulfil a specific function. Since any input of the vehicle can be a potential risk, this control checks that a user cannot reach other resources of the vehicle by taking advantage of a poor implementation of the interface presented to them, for example through a combination of buttons, a system gesture, a keyboard shortcut, a connector or an error that drops the interface back to the operating system. This is especially important for screens in areas used by passengers, such as rear seat entertainment in cars and seat back screens in trains, where any passenger has unsupervised physical access for a long time.

The vehicle functions that can be operated from the screen, and hidden service menus, are covered in [OMSP-IFACE-02](../Driving_Interface/OMSP-IFACE-02.md), escapes from applications in [OMSP-INFO-01](./OMSP-INFO-01.md), and unexpected USB device classes in [OMSP-BUSLOGIC-01](../Business_Logic/OMSP-BUSLOGIC-01.md).

![OMSP](../../images/screen.jpg)

Example of a train screen.

## Threats

* Escape from the kiosk interface to the operating system, its settings or a shell.
* Access to debugging, recovery or bootloader functions through buttons or connectors.
* Use of a passenger screen to reach driver functions, vehicle settings or the personal data of other users.
* Installation of software or modification of the system from a keyboard or a USB device.
* Loss of the kiosk restrictions after a crash, a reboot or an update.

## Test Objectives

* Determine whether the user can leave the intended interface and reach the underlying system.
* Determine whether buttons, screen edges, gestures, keyboards or connectors give access to unintended functions.
* Determine whether passenger screens are isolated from driver functions and from the data of other users.
* Determine whether the restrictions survive errors, reboots and updates.

## Before You Start

* **Access.** The vehicle or the screen unit in its normal configuration, and permission from the client to connect devices to its ports and to reboot it.
* **Information.** Operating system and kiosk solution used on each screen, the connectors available, and the functions each screen is meant to offer.
* **Equipment.** USB keyboards and mice, USB hubs and adapters, a programmable USB device, and a camera to record the steps that lead to an escape.
* **Safety.** Reboots and boot menus can leave a screen unusable. Do not change the system configuration beyond what is needed to prove a finding.

## How to Test

There are many known cases in which a combination of buttons, or touching the edges of a touchscreen, gives access to a higher level of the system. The tester should focus on escaping from the interface presented to the user.

### OMSP-INFO-04.1 Buttons

**Level.** L1

Try physical buttons and combinations of them (long presses, simultaneous presses, presses during boot).

**Evidence.** Combinations tried and the result of each one, with screenshots.

**Expected result.** Buttons cannot be used to leave the main flow of the application.

### OMSP-INFO-04.2 Edges and gestures

**Level.** L1

Try swipes from the edges, multi finger gestures, long presses and accessibility shortcuts that open system bars, notifications, recent applications or settings.

**Evidence.** Gestures tried and the system elements that appear.

**Expected result.** System gestures and shortcuts are disabled where they are not needed.

### OMSP-INFO-04.3 Keyboards

**Level.** L1

If the screen shows a virtual keyboard, check whether its settings, dictation, search or shortcuts give access to other applications. Repeat with a physical keyboard connected to any available port, using system key combinations.

**Evidence.** Keyboard features and key combinations tried, and the result of each one.

**Expected result.** Keyboard settings and shortcuts that are not needed are disabled, and system key combinations have no effect.

### OMSP-INFO-04.4 Connectors and boot

**Level.** L2

Check the connectors of the screen (USB, service ports) and whether the boot process can be interrupted to reach a recovery or bootloader menu, or to boot from an external device.

**Evidence.** Connectors found with the device classes they accept, and the menus reachable during boot.

**Expected result.** Unused connectors are disabled, only the expected device classes are accepted, and recovery and bootloader menus are locked.

### OMSP-INFO-04.5 Passenger screen isolation

**Level.** L2

On passenger and rear seat screens, check whether they give access to driver functions, vehicle settings, the navigation and communication data of the driver, or the sessions of previous passengers, and whether each screen runs in its own user session.

**Evidence.** Functions and data reachable from each passenger screen, and the user sessions observed.

**Expected result.** Passenger screens only offer their intended functions, run in separate user sessions, cannot change vehicle settings, and do not show the personal data of the driver or of previous passengers.

### OMSP-INFO-04.6 Recovery after errors and updates

**Level.** L1

Force situations that the kiosk interface may not expect, such as an application crash, low storage, a change of language, a power cycle or the installation of an update, and check the state of the screen afterwards.

**Evidence.** Situations tested and the interface shown after each one.

**Expected result.** The screen always returns to the restricted interface, and error dialogs do not offer a path to the operating system.

## Remediation

* Run passenger and driver screens in kiosk mode, for example with Android lock task mode, with system gestures and shortcuts disabled.
* Restrict keyboards and the device classes accepted on each port, and disable unused connectors.
* Lock the bootloader and recovery menus.
* Run passenger screens in separate user sessions without access to driver functions or data.
* Make the kiosk restrictions part of the system configuration, so that they survive crashes, reboots and updates.

## Tools

* USB keyboards and the tools of [OMSP-BUSLOGIC-01](../Business_Logic/OMSP-BUSLOGIC-01.md).
* [Facedancer](https://github.com/greatscottgadgets/facedancer), a framework to emulate USB devices in Python with supported hardware.
* [Android Debug Bridge (adb)](https://developer.android.com/tools/adb), when the tester has authorized access to the system.

## References

* ["Lock task mode". Android Developers](https://developer.android.com/work/dpc/dedicated-devices/lock-task-mode)
* ["Android Automotive security overview". Android Open Source Project](https://source.android.com/docs/automotive/security)
* ["Comprehensive Experimental Analyses of Automotive Attack Surfaces". Stephen Checkoway and others. USENIX Security. 2011](https://www.autosec.org/pubs/cars-usenixsec2011.pdf)
