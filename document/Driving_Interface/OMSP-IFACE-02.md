# [OMSP-IFACE-02] Touchscreens

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical | Stationary, In motion |

## Summary

Touchscreens are increasingly used as control interfaces. In trains they have been used for a long time to operate the train and its auxiliary systems, and in cars they now replace many physical buttons, including some that change the behavior of the vehicle (driving modes, driver assistance settings, suspension, door and boot opening).

This control focuses on the vehicle functions that can be operated from the screen. The security of the screen as an infotainment platform is covered in [OMSP-INFO-04](../Infotainment/OMSP-INFO-04.md).

![OMSP](/images/touchscreen.jpg)

Example of a car touchscreen. Image from welt.de.

## Test Objectives

* List the vehicle functions that can be operated from each screen.
* Determine whether functions that change the configuration of the vehicle require authentication or a specific vehicle state.
* Determine whether critical operations require confirmation and follow the defined procedure.

## How to Test

### OMSP-IFACE-02.1 Protection of write operations

Identify operations that change persistent configuration (driver profiles, PIN to drive, speed limits, service settings, train configuration) and check whether they require a password, a PIN or a physical key.

**Expected result.** Every operation that changes configuration is authenticated and logged.

### OMSP-IFACE-02.2 Protection of critical operations

Identify critical operations such as restart, shutdown, software update, factory reset or disabling safety functions, and check whether they can be triggered without the required authentication or vehicle state.

**Expected result.** Critical operations require authentication, are only available in a safe state (for example, vehicle stopped) and follow the procedure defined by the manufacturer or the operator.

### OMSP-IFACE-02.3 Hidden menus

Look for engineering, service or diagnostic menus that can be opened with gestures, key combinations or codes, and check what they allow.

**Expected result.** Service menus require authentication bound to the technician or to the vehicle, and are not reachable with fixed codes.

## Remediation

* Require authentication and a safe vehicle state for configuration changes and critical operations.
* Remove engineering menus from production builds or protect them with per vehicle credentials.

## Tools

## References

* ["ENISA good practices for security of smart cars". ENISA. 2019](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
