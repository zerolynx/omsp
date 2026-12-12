# [OMSP-INFO-01] Applications

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing, Trains |
| Attack vector | Physical, Short range, Remote |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Operational, Privacy |
| UN R155 Annex 5 | 4.3.4, 4.3.5, 4.3.6, 4.3.7 |

## Summary

Many vehicles let users install and use applications that help them while driving or entertain them while they wait, for example while charging. There are three main models. In Android Automotive OS (AAOS), the head unit runs a full Android system adapted to the vehicle, with an application store (Google Play when the manufacturer licenses Google built-in, or a store of its own), and applications reach vehicle data through the Car API, which checks car specific permissions before passing the request to the Vehicle Hardware Abstraction Layer (VHAL) and from there to the vehicle networks. In phone projection, Apple CarPlay and Android Auto run the applications on the user's phone and use the head unit as a screen, a set of controls, a microphone and speakers, connected by USB or wirelessly with Bluetooth for the setup and Wi-Fi for the data. Other manufacturers use Linux based systems, such as Automotive Grade Linux, or QNX, and add new applications through software updates.

On every platform the security model depends on isolation. In Android each application runs with its own user identifier, inside the application sandbox and under SELinux policies, and permissions that can change the state of the vehicle are reserved to applications signed by the manufacturer. Applications are also limited by driver distraction rules, so that video, games and browsers are only available while the vehicle is parked.

The figure shows how applications reach the vehicle in Android Automotive and in phone projection.

```mermaid
flowchart LR
    TP["Third party apps<br/>from the store"] --> API["Car API<br/>permission checks"]
    OEM["Manufacturer system apps"] --> API
    PHONE["Phone with CarPlay<br/>or Android Auto"] -- "USB, or Bluetooth and Wi-Fi" --> PROJ["Projection receiver<br/>in the head unit"]
    API --> VHAL["Vehicle HAL"]
    PROJ --> VHAL
    VHAL --> GW["Central gateway"]
    GW --> NETS["Vehicle networks"]
```

Whether the user chooses the applications or not, each of them increases the attack surface. Public competitions such as Pwn2Own Automotive have shown dozens of exploitable vulnerabilities in head units in a single event. All applications must be well designed, run inside a sandbox that prevents them from reaching the vehicle's core, and not allow the user to bypass the security measures of the system.

![OMSP](../../images/applications.png)

Example of escaping to a web browser (2) from a video application (1).

## Threats

* Installation of a malicious or vulnerable application that reads personal data or reaches vehicle functions.
* Applications that obtain more permissions than they need, including car permissions that change the state of the vehicle.
* Escape from an application to the system settings, the file system or a shell.
* Exposed interfaces of system applications that third party applications or a projected phone can abuse.
* Denial of service of the head unit, including the loss of functions shown on the same screen.
* Developer options or sideloading left enabled in production.

## Test Objectives

* List the preinstalled applications and the sources from which new ones can be installed.
* Determine whether each application runs in its own sandbox with least privilege.
* Determine whether an application can reach vehicle functions or data that it should not.
* Determine whether a faulty application can make the system unusable.
* Determine whether phone projection and system interfaces are protected against misuse.

## Before You Start

* **Access.** A test vehicle or a head unit on a bench, test user accounts, and if possible an engineering build or authorized debug access provided by the client.
* **Information.** Platform and version (AAOS, Linux, QNX), the list of preinstalled applications, the application stores used, and the car permissions granted to each application.
* **Equipment.** Test phones with CarPlay and Android Auto, USB cables and adapters, and the tools listed below.
* **Safety.** Tests that need the vehicle in motion, such as the driver distraction restrictions, must only be run on a test track or a bench that simulates vehicle speed.

## How to Test

### OMSP-INFO-01.1 Application sources

**Level.** L1

Check from which sources applications can be installed (official store, manufacturer updates, USB, sideloading, developer mode) and whether the system verifies their signature.

**Evidence.** Sources available, the state of developer options and the result of trying to install an unsigned or unknown application.

**Expected result.** Only signed applications from trusted sources can be installed, and developer options and debugging interfaces are disabled in production.

### OMSP-INFO-01.2 Sandbox

**Level.** L2

Check whether each application runs isolated from the others and from the system, and whether one application can read the files or the data of another.

**Evidence.** User identifiers, SELinux contexts and file permissions of the applications, and the result of trying to read data of another application.

**Expected result.** Each application runs in its own sandbox, as described in the platform documentation, and SELinux or an equivalent mandatory access control is enforcing.

### OMSP-INFO-01.3 Least privilege

**Level.** L2

Review the permissions of each application, including vehicle permissions (for example, access to vehicle properties through the Car API in Android Automotive), and check whether any use case results in access to resources it does not need, such as files, contacts, microphone or location.

**Evidence.** Permission matrix per application, with the car permissions and their protection level.

**Expected result.** Each application only has the permissions it needs, and vehicle properties that change the state of the vehicle are restricted to system applications signed by the manufacturer.

### OMSP-INFO-01.4 Escapes

**Level.** L1

Look for ways to leave the application and reach other parts of the system, such as links that open a browser, file pickers, share menus, help pages, license texts or error dialogs.

**Evidence.** Steps that lead outside the intended applications, with screenshots.

**Expected result.** The user cannot leave the intended applications or reach the system settings, file system or a shell.

### OMSP-INFO-01.5 Denial of service

**Level.** L1

Trigger incorrect use cases (very large inputs, corrupted media files, rapid repeated actions) and check whether an application can hang the system.

**Evidence.** Inputs used and the reaction of the application and of the system.

**Expected result.** A faulty application can be closed and does not affect the rest of the system or the vehicle functions shown on the screen, such as the rear view camera or warnings.

### OMSP-INFO-01.6 Phone projection

**Level.** L2

Check how CarPlay and Android Auto sessions are established (user confirmation on the phone and on the head unit, Bluetooth pairing, Wi-Fi credentials used for wireless projection), which vehicle data is shared with the phone, whether previously paired phones can reconnect without the user's knowledge, and how the projection receiver handles malformed input over USB and Wi-Fi.

**Evidence.** Description of the session setup, the vehicle data sent to the phone, the Wi-Fi security of the projection link and the behavior of the head unit with unexpected input.

**Expected result.** Projection requires explicit confirmation by the user, the Wi-Fi link uses WPA2 or WPA3 with credentials unique per vehicle, only the data needed for projection is shared, and the receiver is robust against malformed input.

### OMSP-INFO-01.7 Exposed system interfaces

**Level.** L2

Review the interfaces that system and manufacturer applications expose to other applications and processes, such as exported activities, services, broadcast receivers and content providers in Android, binder services, local sockets and D-Bus services in Linux, and check whether a third party application can call them to reach vehicle functions or personal data.

**Evidence.** List of exposed interfaces with the permission required by each one, and the result of calling them from an unprivileged test application.

**Expected result.** Interfaces that reach vehicle functions or personal data are protected by signature permissions or equivalent caller checks, and unprivileged applications cannot use them.

## Remediation

* Allow only signed applications from trusted sources, and disable developer options and sideloading in production.
* Enforce sandboxing, mandatory access control and least privilege, and restrict car permissions to system applications.
* Remove links and dialogs that lead outside the intended applications.
* Protect every exported interface of system applications with permissions and caller checks.
* Require user confirmation for phone projection and use unique credentials for wireless projection.

## Tools

* [Android Debug Bridge (adb)](https://developer.android.com/tools/adb), when the tester has authorized access to the system.
* [Frida](https://frida.re/), a dynamic instrumentation toolkit.
* [jadx](https://github.com/skylot/jadx), a decompiler for Android applications.
* [drozer](https://github.com/ReversecLabs/drozer), a security assessment framework for the exposed components of Android applications.

## References

* ["Application Sandbox". Android Open Source Project](https://source.android.com/docs/security/app-sandbox)
* ["Android Automotive". Android Open Source Project](https://source.android.com/docs/automotive)
* ["Android Automotive security overview". Android Open Source Project](https://source.android.com/docs/automotive/security)
* ["Vehicle HAL (VHAL) overview". Android Open Source Project](https://source.android.com/docs/automotive/vhal)
* ["Android for Cars overview". Android Developers](https://developer.android.com/training/cars)
* ["CarPlay". Apple Developer](https://developer.apple.com/carplay/)
* ["OWASP Mobile Application Security". OWASP](https://mas.owasp.org/)
* ["Pwn2Own Automotive 2025. Day Three and Final Results". Zero Day Initiative. 2025](https://www.zerodayinitiative.com/blog/2025/1/23/pwn2own-automotive-2025-day-three-and-final-results)
