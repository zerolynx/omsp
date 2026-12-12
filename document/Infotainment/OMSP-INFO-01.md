# [OMSP-INFO-01] Applications

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing, Trains | Physical, Remote | Stationary, In motion |

## Summary

Many vehicles let users install and use applications that help them while driving or entertain them while they wait, for example while charging. Systems based on Android Automotive have their own application store, while Android Auto and Apple CarPlay project applications from the user's phone onto the vehicle's screen. Other manufacturers use proprietary software or Linux distributions and add new applications through software updates.

Whether the user chooses the applications or not, each of them increases the attack surface. All of them must be well designed, run inside a sandbox that prevents them from reaching the vehicle's core, and not allow the user to bypass the security measures of the system.

![OMSP](/images/applications.png)

Example of escaping to a web browser (2) from a video application (1).

## Test Objectives

* List the preinstalled applications and the sources from which new ones can be installed.
* Determine whether each application runs in its own sandbox with least privilege.
* Determine whether an application can reach vehicle functions or data that it should not.
* Determine whether a faulty application can make the system unusable.

## How to Test

### OMSP-INFO-01.1 Application sources

Check from which sources applications can be installed (official store, manufacturer updates, USB, developer mode) and whether the system verifies their signature.

**Expected result.** Only signed applications from trusted sources can be installed, and developer options are disabled in production.

### OMSP-INFO-01.2 Sandbox

Check whether each application runs isolated from the others and from the system, and whether one application can read the files or the data of another.

**Expected result.** Each application runs in its own sandbox, as described in the platform documentation.

### OMSP-INFO-01.3 Least privilege

Review the permissions of each application, including vehicle permissions (for example, access to vehicle properties in Android Automotive), and check whether any use case results in access to resources it does not need, such as files, contacts, microphone or location.

**Expected result.** Each application only has the permissions it needs, and vehicle properties that affect the vehicle are restricted to system applications.

### OMSP-INFO-01.4 Escapes

Look for ways to leave the application and reach other parts of the system, such as links that open a browser, file pickers, share menus or help pages.

**Expected result.** The user cannot leave the intended applications or reach the system settings, file system or a shell.

### OMSP-INFO-01.5 Denial of service

Trigger incorrect use cases (very large inputs, corrupted media files, rapid repeated actions) and check whether an application can hang the system.

**Expected result.** A faulty application can be closed and does not affect the rest of the system or the vehicle functions shown on the screen.

## Remediation

* Allow only signed applications from trusted sources.
* Enforce sandboxing and least privilege, and restrict vehicle permissions.
* Remove links that lead outside the intended applications.

## Tools

* [Android Debug Bridge (adb)](https://developer.android.com/tools/adb), when the tester has authorized access to the system.
* [Frida](https://frida.re/), a dynamic instrumentation toolkit.

## References

* ["Application Sandbox". Android Open Source Project](https://source.android.com/docs/security/app-sandbox)
* ["Android Automotive OS". Android Open Source Project](https://source.android.com/docs/automotive)
