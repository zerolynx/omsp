# [OMSP-INFO-06] Personal data in the vehicle

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical, Remote | Stationary |

## Summary

Modern vehicles store a large amount of personal data, such as contacts, call history and messages synchronized from paired phones, navigation history and favorite places, Wi-Fi passwords, voice recordings, driver profiles, camera recordings and driving behavior. In shared, rented and second hand vehicles this data can be accessed by the next user, and in a scrapped vehicle it can be read from the storage of its units.

In the European Union, this data is protected by the GDPR, and the European Data Protection Board has published specific guidelines for connected vehicles.

## Test Objectives

* Identify the personal data stored in the vehicle and in its units.
* Determine whether a later user can access the data of previous users.
* Determine whether the data is encrypted at rest.
* Determine whether a factory reset removes all personal data.

## How to Test

Use test phones and test accounts. Do not keep personal data found during testing longer than needed to document the finding.

### OMSP-INFO-06.1 Data inventory

Pair a test phone, use navigation, save profiles and connect to a Wi-Fi network. Then list what data is visible in the interface and in the storage of the units.

**Expected result.** The vehicle only stores the data it needs and documents it to the user.

### OMSP-INFO-06.2 Access by later users

Without the paired phone, check whether a new user can see contacts, messages, call history, destinations, Wi-Fi passwords or the garage door opener of the previous user.

**Expected result.** Personal data is bound to the profile of each user and protected when that user is not present.

### OMSP-INFO-06.3 Encryption at rest

With authorized access to the storage of the infotainment unit (see [OMSP-CONTROL-03](../Control_Center/OMSP-CONTROL-03.md)), check whether personal data is encrypted.

**Expected result.** The storage is encrypted with keys protected by hardware.

### OMSP-INFO-06.4 Factory reset

Perform a factory reset, as a user selling the vehicle would, and check whether any personal data remains in the interface, in the storage or in the back end.

**Expected result.** The reset removes all personal data from the vehicle and unlinks the vehicle from the previous owner's account.

## Remediation

* Minimize the personal data stored and bind it to user profiles.
* Encrypt storage and protect keys with hardware.
* Provide a complete factory reset that also unlinks the back end account.

## Tools

## References

* ["Guidelines 01/2020 on processing personal data in the context of connected vehicles and mobility related applications". European Data Protection Board. 2021](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-012020-processing-personal-data-context_en)
