# [OMSP-INTNET-04] Bluetooth

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Short range | Stationary, In motion |

## Summary

Bluetooth is used inside vehicles in two different ways. On one side, the infotainment unit pairs with the phones of the driver and passengers for calls, music, contacts and messages, using Bluetooth Classic profiles such as Hands Free (HFP), audio streaming (A2DP) and phone book access (PBAP). On the other side, some sensors and actuators cannot be wired because of their location or because they move, and use Bluetooth Low Energy to report to their controller.

The Bluetooth stack of the head unit is reachable by anyone near the vehicle, and several vulnerabilities in automotive Bluetooth stacks have allowed code execution without user interaction. Bluetooth used for opening and closing the vehicle is covered in [OMSP-OPCLOSE-03](../Opening_and_Closing_Systems/OMSP-OPCLOSE-03.md).

## Test Objectives

* Determine whether the vehicle is discoverable or connectable without user action.
* Determine whether pairing requires user confirmation and uses secure pairing methods.
* Determine whether the Bluetooth stack is up to date and isolated.
* Determine whether wireless sensors authenticate their data.

## How to Test

### OMSP-INTNET-04.1 Discoverability and pairing

Check when the vehicle is discoverable and connectable, which pairing method it uses (Secure Simple Pairing, LE Secure Connections, legacy PIN) and whether a pairing requires confirmation on the screen.

**Expected result.** The vehicle is only discoverable when the user starts pairing, uses Secure Connections and requires numeric comparison or confirmation.

### OMSP-INTNET-04.2 Profiles and services

Enumerate the profiles and services offered by the head unit, and check which of them are available without pairing.

**Expected result.** Only the profiles required are offered, and none of them gives access to data or functions without pairing.

### OMSP-INTNET-04.3 Stack version and robustness

Identify the Bluetooth stack and its version and compare it with known vulnerabilities. On a bench, send malformed packets and check the stability of the unit.

**Expected result.** The stack is up to date, and malformed packets do not crash the unit or affect other functions.

### OMSP-INTNET-04.4 Wireless sensors

For sensors that use Bluetooth Low Energy, check whether their data is encrypted and authenticated, and whether the controller accepts data from an impersonated sensor. In a shielded enclosure, check the behavior of the controller when the sensor's signal is lost.

**Expected result.** Sensor data is authenticated, and loss of the signal leads to a defined safe state and a warning.

## Remediation

* Make the vehicle discoverable only on demand and require Secure Connections.
* Keep the Bluetooth stack updated and isolate it from safety relevant functions.
* Authenticate the data of wireless sensors.

## Tools

* [Ubertooth One](https://github.com/greatscottgadgets/ubertooth), an open platform for Bluetooth experimentation.
* [nRF Sniffer for Bluetooth LE](https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE), to capture BLE traffic with Wireshark.
* [Bettercap](https://www.bettercap.org/), which includes BLE reconnaissance modules.

## References

* ["Bluetooth Core Specification". Bluetooth SIG](https://www.bluetooth.com/specifications/specs/)
