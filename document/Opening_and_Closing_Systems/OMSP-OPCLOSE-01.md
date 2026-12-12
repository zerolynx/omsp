# [OMSP-OPCLOSE-01] Physical key

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical | Stationary |

## Summary

The traditional way of opening and closing doors is a lock with a key, and one of the oldest ways of bypassing it is a pick, which opens a lock without its key.

Keys and locks have become more complex to resist lockpicking and other techniques. Almost every modern car still has a mechanical lock, at least on the driver's door, as a backup when the electronic key fails. In trains, mechanical locks protect cabs, cabinets and service doors, and many of them use standard keys (such as square or triangular keys) shared by a whole fleet.

![OMSP](/images/lockpicking.jpg)

Image from autolockswork.co.uk.

## Test Objectives

* Identify every mechanical lock that gives access to the vehicle, its cabin, its engine compartment or its cabinets.
* Determine whether the locks resist common non destructive opening techniques.
* Determine whether opening with the mechanical key is detected by the alarm.

## How to Test

### OMSP-OPCLOSE-01.1 Lock inventory

List the mechanical locks of the vehicle (doors, boot, fuel or charging flap, bonnet release, cabs, cabinets) and the type of key each one uses.

**Expected result.** Locks that protect sensitive areas do not use generic keys shared by many vehicles.

### OMSP-OPCLOSE-01.2 Non destructive opening

With the client's authorization, check the resistance of the locks to common non destructive techniques, such as picking, decoding and the use of tools that act directly on the door mechanism.

**Expected result.** Locks resist these techniques for the time agreed in the security requirements.

### OMSP-OPCLOSE-01.3 Alarm behavior

Open the vehicle with the mechanical key and check whether the alarm and the immobilizer react as expected.

**Expected result.** Opening with the mechanical key does not disarm the immobilizer, and the alarm sounds unless a valid electronic key is detected in time.

## Remediation

* Use high security locks with restricted key profiles for sensitive areas.
* Make the immobilizer independent of the mechanical key.

## Tools

## References

* ["Awesome Lockpicking". Meitar M. (fabacab)](https://github.com/fabacab/awesome-lockpicking)
