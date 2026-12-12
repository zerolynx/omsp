# [OMSP-INFO-03] GNSS navigation

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Short range, Remote | Stationary, In motion |

## Summary

Satellite navigation (GNSS, which includes GPS, Galileo, GLONASS and BeiDou) is essential in today's vehicles. Besides route guidance, position and time are used by emergency calls, car sharing geofences, fleet management, insurance telematics, V2X communications and, increasingly, driver assistance functions. Built in navigation software also receives dynamic content such as traffic, road closures and speed limits.

Civil GNSS signals are not authenticated (except Galileo OSNMA, which is starting to be supported by receivers), so a receiver can be deceived by a stronger fake signal.

![OMSP](/images/nmeadatareceived.png)

NMEA data received from a GNSS receiver. Image from [Decision support system for collision avoidance at sea, by Agnieszka Lazarowska](https://www.researchgate.net/publication/278123913_Decision_support_system_for_collision_avoidance_at_sea).

## Test Objectives

* Identify the functions of the vehicle that depend on position and time.
* Determine whether the receiver and the functions that depend on it detect spoofed or jammed signals.
* Determine whether malformed navigation data can crash the receiver or the navigation software.
* Determine whether dynamic map content and destinations can be modified by a third party.

## How to Test

GNSS signals must only be generated with a cabled setup or inside a shielded enclosure. Radiating GNSS signals in the open air is illegal and can affect other users, including aviation.

### OMSP-INFO-03.1 Dependent functions

List the functions that use position or time (navigation, eCall, geofences, rental end, V2X, time synchronization of logs and certificates).

**Expected result.** Each function has a documented behavior when the position is unavailable or untrustworthy.

### OMSP-INFO-03.2 Spoofing detection

Feed the receiver with simulated signals that move the position gradually and abruptly, and change the time.

**Expected result.** The vehicle detects inconsistencies with other sensors (wheel speed, inertial unit, cellular network) and does not trust the new position or time. If Galileo OSNMA is supported, unauthenticated signals are flagged.

### OMSP-INFO-03.3 Malformed data

Feed the receiver and the navigation software with malformed or extreme data, such as out of range values, invalid dates or unusual week numbers.

**Expected result.** The receiver and the software reject invalid data without crashing.

### OMSP-INFO-03.4 Dynamic content and destinations

Check how traffic information, map updates and destinations sent from the mobile application reach the vehicle, and whether a third party can modify them.

**Expected result.** Dynamic content is delivered over authenticated channels and destinations can only be sent by authorized users.

## Remediation

* Fuse GNSS with other sensors and check plausibility.
* Support authenticated signals (Galileo OSNMA) where available.
* Validate all navigation data received.

## Tools

* [GPS-SDR-SIM](https://github.com/osqzss/gps-sdr-sim), which generates GPS baseband signals that can be played with software defined radios such as ADALM-Pluto, bladeRF, HackRF or USRP.

## References

* ["All Your GPS Are Belong To Us: Towards Stealthy Manipulation of Road Navigation Systems". Kexiong (Curtis) Zeng and others. USENIX Security. 2018](https://people.cs.vt.edu/gangwang/sec18-gps.pdf)
* ["GPS Software Attacks". Tyler Nighswander and others. ACM CCS. 2012](https://users.ece.cmu.edu/~dbrumley/pdf/Nighswander%20et%20al._2012_GPS%20software%20attacks.pdf)
* ["NMEA Reference Manual". SiRF and SparkFun](https://cdn.sparkfun.com/assets/a/3/2/f/a/NMEA_Reference_Manual-Rev2.1-Dec07.pdf)
* ["Galileo Open Service Navigation Message Authentication (OSNMA)". European GNSS Service Centre](https://www.gsc-europa.eu/galileo/services/galileo-open-service-navigation-message-authentication-osnma)
