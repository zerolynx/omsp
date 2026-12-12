# [OMSP-IFACE-02] Touchscreens

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Physical |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Operational, Privacy |
| UN R155 Annex 5 | 4.3.4, 4.3.6, 4.3.7 |

## Summary

Touchscreens are increasingly used as control interfaces. In trains they have been used for a long time to operate the train and its auxiliary systems, such as the driver machine interface of the signalling system and the displays of the Train Control and Management System (TCMS), which let the driver and maintenance staff configure the train with different user levels. In cars they now replace many physical buttons, including some that change the behavior of the vehicle, such as driving modes, driver assistance and stability control settings, suspension, regenerative braking, speed limiters, PIN to drive, valet modes, and the opening of doors, boot and charging port.

The screen itself rarely acts on the vehicle. The human machine interface (HMI) application runs in the infotainment or cockpit workload (often Android Automotive OS, Linux or QNX) and sends requests through a vehicle API, such as the vehicle properties of the Android Automotive Vehicle HAL, to a gateway or to the controller responsible for the function. That controller should enforce the rules, such as the vehicle state, the user's permissions and the confirmation of critical actions, because the infotainment workload is the most exposed part of the vehicle and can be compromised (see [OMSP-CONTROL-02](../Control_Center/OMSP-CONTROL-02.md)). Head units also contain engineering, dealer and diagnostic menus that can be opened with gestures, tap sequences or codes, and research has shown that some of them are protected only by short fixed PINs and can enable debug features.

The figure shows how a request from the screen should be checked.

```mermaid
sequenceDiagram
    participant U as Driver
    participant H as HMI on the touchscreen
    participant V as Vehicle API or gateway
    participant C as Responsible controller
    U->>H: Request to disable lane keeping or open the boot
    H->>H: Check the user profile and ask for a PIN or confirmation if needed
    H->>V: Vehicle function request
    V->>V: Check that the HMI is allowed to send this request
    V->>C: Forward the request
    C->>C: Check the vehicle state, such as speed, gear and doors
    C-->>H: Request accepted or rejected
    H-->>U: Result shown and event logged
```

This control focuses on the vehicle functions that can be operated from the screen. The security of the screen as an infotainment platform is covered in [OMSP-INFO-04](../Infotainment/OMSP-INFO-04.md).

![OMSP](../../images/touchscreen.jpg)

Example of a car touchscreen. Image from welt.de.

## Threats

* Change of safety relevant settings, such as disabling driver assistance, stability control or speed limiters, by an unauthorized person or by malware in the infotainment workload.
* Execution of critical operations (factory reset, software update, opening doors or the charging port) while driving or without authentication.
* Access to engineering or service menus protected with fixed codes, which can enable debug interfaces, change the coding of the vehicle or expose personal data.
* Bypass of owner protections such as PIN to drive, valet mode or speed limits for young drivers.
* In trains, change of the train configuration from a driver or maintenance display without the required user level.

## Test Objectives

* List the vehicle functions that can be operated from each screen.
* Determine whether functions that change the configuration of the vehicle require authentication or a specific vehicle state.
* Determine whether critical operations require confirmation and follow the defined procedure.
* Determine whether the responsible controller, and not only the HMI, enforces these rules.

## Before You Start

* **Access.** A vehicle with owner, secondary driver and guest profiles, or a train driver's desk in the depot, and where agreed, debug access to the infotainment workload for test 02.4.
* **Information.** The owner's manual, the list of screen functions with their expected restrictions, the user roles, and the service procedures of the manufacturer or the operator.
* **Equipment.** A camera to record the screen, and a CAN or Ethernet interface to observe the requests sent by the HMI.
* **Safety.** Tests while moving must only be run on a closed track with a safety driver, and a second person must operate the screen so that the driver is not distracted.

## How to Test

### OMSP-IFACE-02.1 Protection of write operations

**Level.** L1

Identify operations that change persistent configuration (driver profiles, PIN to drive, speed limits, driver assistance defaults, service settings, train configuration) and check whether they require a password, a PIN, a specific user level or a physical key.

**Evidence.** List of configuration operations with the authentication required, and screenshots or video of each attempt.

**Expected result.** Every operation that changes configuration is authenticated according to its risk and logged.

### OMSP-IFACE-02.2 Protection of critical operations

**Level.** L1

Identify critical operations such as restart, shutdown, software update, factory reset or disabling safety functions, and check whether they can be triggered without the required authentication or vehicle state.

**Evidence.** List of critical operations with the conditions under which each one was accepted or refused.

**Expected result.** Critical operations require authentication, are only available in a safe state (for example, vehicle stopped) and follow the procedure defined by the manufacturer or the operator.

### OMSP-IFACE-02.3 Hidden menus

**Level.** L1

Look for engineering, service or diagnostic menus that can be opened with gestures, tap sequences, key combinations or codes, using public information and, at L2, the firmware of the head unit. Check what they allow and how they are protected.

**Evidence.** Description of the menus found, how they are opened, the protection they use and the functions they offer.

**Expected result.** Engineering menus are removed from production builds. Service menus require authentication bound to the technician or to the vehicle, are not reachable with fixed codes, and do not enable debug interfaces.

### OMSP-IFACE-02.4 Enforcement outside the HMI

**Level.** L2

From an instrumented infotainment workload, or by sending the corresponding request on the vehicle network, issue requests that the HMI normally restricts (for example disabling stability control above a speed limit or opening the boot while driving) and check whether the responsible controller enforces the conditions.

**Evidence.** Requests sent, the vehicle state at the time and the response of the responsible controller.

**Expected result.** The responsible controller or the gateway enforces the vehicle state and authorization conditions, and requests that do not meet them are rejected and logged.

### OMSP-IFACE-02.5 Profiles and restricted modes

**Level.** L1

Check whether guest, valet, rental or young driver modes restrict access to settings and personal data as documented, and whether they can be left or changed without the owner's PIN or authorization.

**Evidence.** Functions and data available in each mode, and the result of attempts to leave or change the mode.

**Expected result.** Restricted modes limit settings and data as documented, and they can only be changed with the owner's authorization.

## Remediation

* Require authentication and a safe vehicle state for configuration changes and critical operations.
* Enforce the vehicle state and authorization conditions in the responsible controller or the gateway, not only in the HMI.
* Remove engineering menus from production builds or protect them with per vehicle credentials issued by the manufacturer.
* Log configuration changes and critical operations, and make restricted modes resistant to changes without the owner's authorization.

## Tools

* [scrcpy](https://github.com/Genymobile/scrcpy), to mirror and record the screen of Android based head units when debug access is agreed.
* [Android Debug Bridge](https://developer.android.com/tools/adb), to inspect the HMI and the vehicle API of Android Automotive OS workloads when debug access is agreed.
* [can-utils](https://github.com/linux-can/can-utils), to observe the requests that the HMI sends on the vehicle network.

## References

* ["ENISA good practices for security of smart cars". ENISA. 2019](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
* ["How I Hacked my Car". greenluigi1. Programming With Style. 2022](https://programmingwithstyle.com/posts/howihackedmycar/)
* ["Android Automotive". Android Open Source Project](https://source.android.com/docs/automotive)
