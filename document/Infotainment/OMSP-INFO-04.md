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

![Screen of a train starting its operating system](../../images/screen.jpg)

Example of a train screen.

## Threats

* Escape from the kiosk interface to the operating system, its settings or a shell.
* Access to debugging, recovery or bootloader functions through buttons or connectors.
* Use of a passenger screen to reach driver functions, vehicle settings or the personal data of other users.
* Installation of software or modification of the system from a keyboard or a USB device.
* Loss of the kiosk restrictions after a crash, a reboot or an update.

## Case Studies

* **Engineering mode and log export on a head unit (2022).** The owner of a 2021 Hyundai Ioniq documented that the head unit had a hidden engineering mode, opened by a sequence of touches on the software update screen and protected by a four digit PIN that was published online, which offered to copy system logs to a USB drive. The exported logs included the password of the Wi-Fi network of the head unit itself. Test cases [OMSP-INFO-04.2](#omsp-info-042-edges-and-gestures) and [OMSP-INFO-04.7](#omsp-info-047-export-and-import-through-removable-media) cover the hidden entry and the exported data, and the hidden menu itself is covered in [OMSP-IFACE-02](../Driving_Interface/OMSP-IFACE-02.md).
* **USB attacks on the Mazda Connect head unit (2024).** The Zero Day Initiative published vulnerabilities in the Mazda Connect head unit that a crafted USB device could exploit in a few minutes, including the use without sanitization of the serial number reported by a connected Apple device in a database query run with root privileges, and command injection in the handling of update files. Test case [OMSP-INFO-04.4](#omsp-info-044-connectors-and-boot) checks the device classes and the content accepted on each connector.
* **User profile import from USB (2025).** Kaspersky ICS CERT found vulnerabilities in the service of the first generation Mercedes-Benz MBUX head unit that imports and exports user profiles, such as seat position and favorite radio stations, through a USB drive. Test cases [OMSP-INFO-04.7](#omsp-info-047-export-and-import-through-removable-media) and [OMSP-INFO-04.4](#omsp-info-044-connectors-and-boot) target these import paths.

## Test Objectives

* Determine whether the user can leave the intended interface and reach the underlying system.
* Determine whether buttons, screen edges, gestures, keyboards or connectors give access to unintended functions.
* Determine whether passenger screens are isolated from driver functions and from the data of other users.
* Determine whether the restrictions survive errors, reboots and updates.
* Determine whether exports and imports through removable media leak secrets or personal data, or accept unvalidated content.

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

**Example.** A table with one row per gesture tried (swipe down from the top edge, swipe up from the bottom edge, three finger long press, accessibility shortcut, repeated touches on the version number or on blank areas of the settings screens) and the element that appeared. A swipe from the top edge that opens the notification shade with a shortcut to the system settings of the platform is a Fail.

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

**Example.** A table with one row per connector and device class tested.

```text
connector              device class tested         accepted   result
front USB-C            mass storage                yes        media only, PASS
front USB-C            keyboard                    yes        system shortcuts work, FAIL
front USB-C            USB Ethernet adapter        yes        network interface created, FAIL
rear USB-A             mass storage                yes        charging only expected, FAIL
```

**Expected result.** Unused connectors are disabled, only the expected device classes are accepted, and recovery and bootloader menus are locked.

### OMSP-INFO-04.5 Passenger screen isolation

**Level.** L2

On passenger and rear seat screens, check whether they give access to driver functions, vehicle settings, the navigation and communication data of the driver, or the sessions of previous passengers, and whether each screen runs in its own user session.

**Evidence.** Functions and data reachable from each passenger screen, and the user sessions observed.

**Example.** A passing result. The rear screen runs as a separate user, its settings only offer brightness, language and audio output, the media history shows only the content played on that screen, and a search for contacts or recent destinations returns no results.

**Expected result.** Passenger screens only offer their intended functions, run in separate user sessions, cannot change vehicle settings, and do not show the personal data of the driver or of previous passengers.

### OMSP-INFO-04.6 Recovery after errors and updates

**Level.** L1

Force situations that the kiosk interface may not expect, such as an application crash, low storage, a change of language, a power cycle or the installation of an update, and check the state of the screen afterwards.

**Evidence.** Situations tested and the interface shown after each one.

**Example.** A finding recorded as a sequence with screenshots. After the storage is filled with media files, the launcher crashes, the system shows an error dialog with a button to the application information page, and from there the system settings of the platform are reachable.

**Expected result.** The screen always returns to the restricted interface, and error dialogs do not offer a path to the operating system.

### OMSP-INFO-04.7 Export and import through removable media

**Level.** L2

Find every function of the screens that writes to or reads from removable media, such as log or diagnostic export, user profile or settings backup and restore, media library import, map and software updates. For each export, review what is written to the media. For each import, check whether the files are validated before use and whether the function is available to any user or only in a protected service mode.

**Evidence.** List of export and import functions with the user role required, the contents of each exported file set, and the validation observed for each import.

**Example.** An inventory of an exported log archive.

```text
file                       content found                                 verdict
logs/system.log            stack traces, process names                   acceptable
logs/wifi.log              network names and passphrases in clear        FAIL
logs/bt.log                paired phone names and addresses              FAIL, personal data
profiles/user1.dat         contacts, recent destinations, not encrypted  FAIL
```

**Expected result.** Export functions are available only to authorized roles and do not write secrets, credentials or personal data in clear, and imported files are authenticated or validated against a strict format before any other processing, by a process with the least privilege.

## Remediation

* Run passenger and driver screens in kiosk mode, for example with Android lock task mode, with system gestures and shortcuts disabled.
* Restrict keyboards and the device classes accepted on each port, and disable unused connectors.
* Lock the bootloader and recovery menus.
* Run passenger screens in separate user sessions without access to driver functions or data.
* Make the kiosk restrictions part of the system configuration, so that they survive crashes, reboots and updates.
* Protect export functions with a service role, remove secrets and personal data from exported logs, and authenticate or strictly validate imported files.

## Tools

* USB keyboards and the tools of [OMSP-BUSLOGIC-01](../Business_Logic/OMSP-BUSLOGIC-01.md).
* [Facedancer](https://github.com/greatscottgadgets/facedancer), a framework to emulate USB devices in Python with supported hardware.
* [Android Debug Bridge (adb)](https://developer.android.com/tools/adb), when the tester has authorized access to the system.

## References

* ["Lock task mode". Android Developers](https://developer.android.com/work/dpc/dedicated-devices/lock-task-mode)
* ["Android Automotive security overview". Android Open Source Project](https://source.android.com/docs/automotive/security)
* ["Comprehensive Experimental Analyses of Automotive Attack Surfaces". Stephen Checkoway and others. USENIX Security. 2011](https://www.autosec.org/pubs/cars-usenixsec2011.pdf)
* ["How I Hacked my Car". Programming With Style. 2022](https://programmingwithstyle.com/posts/howihackedmycar/)
* ["Multiple Vulnerabilities in the Mazda In-Vehicle Infotainment (IVI) System". Dmitry Janushkevich. Zero Day Initiative. 2024](https://www.zerodayinitiative.com/blog/2024/11/7/multiple-vulnerabilities-in-the-mazda-in-vehicle-infotainment-ivi-system)
* ["A closer look at the Mercedes-Benz infotainment system security". Kaspersky ICS CERT. Securelist. 2025](https://securelist.com/mercedes-benz-head-unit-security-research/115218/)
