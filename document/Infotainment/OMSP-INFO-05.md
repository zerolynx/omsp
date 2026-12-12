# [OMSP-INFO-05] Web browser

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing, Trains |
| Attack vector | Physical, Remote |
| Vehicle state | Stationary |
| Typical impact | Operational, Privacy |
| UN R155 Annex 5 | 4.3.4, 4.3.5, 4.3.7 |

## Summary

Many vehicles include a web browser with which users can browse the Internet freely, usually only while the vehicle is parked. These browsers are mostly based on Chromium, either integrated by the manufacturer into the head unit firmware or, in Android Automotive, installed as an application from the store, and they behave much like a desktop browser. Many other applications of the head unit also show web content through embedded web views, such as Android WebView or Qt WebEngine, which use the same engines with fewer protections.

Browser engines receive security fixes every few weeks, but a browser embedded in the firmware is only updated when the manufacturer releases a new software version, so it can be months behind and expose publicly known vulnerabilities. Public research has used the browser as the first step of remote attack chains against production vehicles, with a malicious web page loaded through a Wi-Fi hotspot or a link, followed by a privilege escalation in the head unit and a path to the vehicle networks.

Some manufacturers restrict the browser for security reasons, for example by preventing access to local and private IP addresses, so that internal resources of the vehicle (connected cameras, diagnostic services, other units) cannot be reached from the browser. Recent Chromium versions add Local Network Access restrictions, which require the user's permission before a public website can reach a local address, but a vehicle should not depend on that prompt. The browser process must also run inside its sandbox, which embedded builds sometimes disable.

The figure shows the paths that a malicious web page can try to use.

```mermaid
flowchart LR
    WEB["Malicious web page<br/>on the Internet"] --> BR["Browser or web view<br/>in the head unit"]
    BR --> SB{"Renderer sandbox"}
    SB -. "sandbox escape" .-> OS["Head unit<br/>operating system"]
    BR -. "requests to private addresses" .-> LOCAL["Internal services<br/>cameras, diagnostics, other units"]
    OS -. "privilege escalation" .-> GW["Central gateway and<br/>vehicle networks"]
```

![Web browser of a car](../../images/webbrowser.JPG)

Example of the Tesla web browser (Chromium).

## Threats

* Remote code execution in the browser through a known vulnerability of an outdated engine.
* Access from the browser, or from a web page, to internal services of the vehicle.
* Access to the local file system or to internal settings pages.
* Escape from the browser process to the head unit because the sandbox is disabled or weak.
* Native functions exposed to web content through the bridges of embedded web views.
* Cookies, sessions and saved passwords of previous users available to the next driver.

## Case Studies

* **Tesla Model 3 browser at Pwn2Own (2019).** At Pwn2Own Vancouver 2019, the Fluoroacetate team used a bug in the just in time compiler of the renderer of the Tesla Model 3 infotainment browser to take control of the renderer and display their own message, and won the car. Test cases [OMSP-INFO-05.1](#omsp-info-051-browser-version) and [OMSP-INFO-05.5](#omsp-info-055-process-isolation) cover the update of the engine and the containment of a compromised renderer.
* **Mercedes-Benz head unit browser (2021).** Tencent Keen Security Lab found that a known type confusion vulnerability of the V8 JavaScript engine also affected the QtWebEngine browser of the MBUX head unit, which gave them a shell with the privileges of the browser user from a web page. The browser process had no cgroup restriction, no mandatory access control such as SELinux or AppArmor was enabled, and the Linux kernel was an unmaintained 3.18 version with a known privilege escalation vulnerability. Test cases [OMSP-INFO-05.1](#omsp-info-051-browser-version) and [OMSP-INFO-05.5](#omsp-info-055-process-isolation) would detect the outdated engine and the weak isolation.

## Test Objectives

* Identify the browser engine and its version, and the web views used by other applications.
* Determine whether the browser can reach internal network resources or the local file system.
* Determine whether browser settings and extensions can be changed.
* Determine whether a compromise of the browser process is contained by a sandbox.
* Determine whether browsing data is separated between users.
* Determine whether web pages can obtain sensitive permissions and whether certificate errors are handled safely.

## Before You Start

* **Access.** A test vehicle or a head unit on a bench, with a network connection that the tester controls.
* **Information.** Browser and web view engines and versions, the update policy of the browser, and the internal addresses and services of the vehicle networks reachable from the head unit.
* **Equipment.** A web server under the tester's control with test pages, and an intercepting proxy.
* **Safety.** Do not use exploit code against the browser unless the client has agreed to it in writing for a specific unit, because a crash of the head unit can affect functions shown on the same screen.

## How to Test

### OMSP-INFO-05.1 Browser version

**Level.** L1

Identify the browser engine and version (for example, from the user agent or from feature detection on a test page) and compare it with the latest stable release and its security fixes.

**Evidence.** Engine and version observed, the date of that release and the security fixes published since then.

**Example.** A finding written as "user agent and feature detection show Chromium 108, released in late 2022, while the current stable release is several major versions newer with many fixed security issues, some of them reported as exploited in the wild". A passing result shows an engine within one security release of the current stable version.

**Expected result.** The browser is updated regularly, within the security release cycle of its engine, and its version has no known exploitable vulnerabilities.

### OMSP-INFO-05.2 Internal settings pages

**Level.** L1

Try to open internal pages and settings, such as `about:config`, `chrome://settings` or `chrome://inspect`, and local files with `file://`.

**Evidence.** Pages and paths tried, and the result of each one.

**Example.** A table with one row per address tried (`chrome://settings`, `chrome://inspect`, `about:config`, `file:///etc/`, `view-source:` of a test page) and the result. Any internal page or local file that opens is a Fail, for example a `file:///` address that lists the system configuration directory.

**Expected result.** Internal pages and local files cannot be opened.

### OMSP-INFO-05.3 Access to local resources

**Level.** L1

Check whether the browser can reach private IP addresses, local host names or services of other vehicle units, directly or from a web page loaded from the Internet.

**Evidence.** Addresses and services tried, from the address bar and from a test page, and the result of each request.

**Example.** A sanitized result from a test page loaded from the Internet that requests addresses of the vehicle network.

```text
target                       from address bar   from test page   verdict
http://192.168.0.1/          blocked            blocked          PASS
http://10.0.0.2:8080/        page shown         request sent     FAIL
http://localhost:9222/       blocked            blocked          PASS
```

**Expected result.** Requests to local and private addresses are blocked, both from the address bar and from web pages.

### OMSP-INFO-05.4 Extensions and downloads

**Level.** L1

Check whether extensions can be installed and whether files can be downloaded and opened.

**Evidence.** Result of trying to install an extension and to download and open files of different types.

**Expected result.** Extensions are disabled or limited to those preinstalled by the manufacturer, and downloads are disabled or contained.

### OMSP-INFO-05.5 Process isolation

**Level.** L2

Review the privileges of the browser process, whether it runs inside a sandbox, and whether the sandbox has been disabled with command line flags or a custom build.

**Evidence.** User, privileges and sandbox status of the browser processes, with the launch parameters.

**Example.** A process listing excerpt that shows a Fail. The renderer runs as root and was launched with the sandbox disabled.

```text
user   pid   command
root   1412  browser --type=renderer --no-sandbox --lang=en-US
```

**Expected result.** The browser runs with minimal privileges inside a sandbox, so that a browser exploit does not give access to the rest of the system.

### OMSP-INFO-05.6 Embedded web views

**Level.** L2

Identify the applications of the head unit that show web content through embedded web views, and check the version of the web view engine, whether remote content is loaded over unencrypted connections, whether file access is enabled, and which native functions are exposed to the pages through JavaScript bridges.

**Evidence.** List of applications with web views, their engine version, their settings and the native functions exposed to web content.

**Expected result.** Web view engines are updated with the system, only trusted content is loaded over TLS, file access is disabled, and native bridges are only exposed to trusted origins and only for the functions they need.

### OMSP-INFO-05.7 Browsing data of previous users

**Level.** L1

After a test user has browsed, signed in to websites and saved passwords, switch driver profile, or end the rental in a shared vehicle, and check whether the next user can see the history, cookies, open sessions or saved passwords.

**Evidence.** Browsing data visible to the next user, with screenshots.

**Expected result.** Browsing data is bound to the profile of each user and is removed at the end of a rental or with a factory reset.

### OMSP-INFO-05.8 Web permissions

**Level.** L1

With a test page, request the permissions that a web page can ask for, such as location, microphone, camera, notifications, clipboard, full screen and automatic playback of media, and check how the browser asks for them, whether they are granted by default, how the user can review and revoke them, and whether full screen and media are limited while the vehicle is moving.

**Evidence.** Permissions requested by the test page, the prompts shown, the default decision for each one and the settings available to review them.

**Example.** A table with one row per permission and columns for prompt shown, default decision and possibility to revoke. A test page that obtains the precise location of the vehicle and access to the cabin microphone without any prompt is a Fail.

**Expected result.** Sensitive permissions are only granted after an explicit prompt that names the site, the user can review and revoke them, permissions that the vehicle does not need are disabled, and full screen video is not allowed while driving.

### OMSP-INFO-05.9 Certificate errors and site warnings

**Level.** L1

Load test sites with an expired certificate, a certificate for another name, a self signed certificate and a revoked certificate, and a site that is on a public list of malicious sites, and check the warnings shown and whether the user can continue. Check also whether the browser enforces HTTPS Strict Transport Security for sites that require it.

**Evidence.** Warnings shown for each test site, whether the user could continue, and the behavior with a site that uses HTTPS Strict Transport Security.

**Example.** A passing result. Every invalid certificate shows a full page warning, the user cannot continue to a site that uses HTTPS Strict Transport Security, and the test entry of the list of malicious sites is blocked with a warning.

**Expected result.** The browser validates certificates as the desktop version of its engine does, shows clear warnings that cannot be bypassed for sites with HTTPS Strict Transport Security, and warns about known malicious sites.

## Remediation

* Update the browser and web view engines regularly, following the security releases of the engine.
* Block internal pages, local files and private addresses.
* Run the browser in a sandbox with minimal privileges, and never disable the sandbox in production.
* Restrict the content and the native bridges of embedded web views.
* Separate browsing data per user and remove it at the end of a rental.
* Ask the user before granting sensitive web permissions, let the user revoke them, and disable those the vehicle does not need.
* Keep certificate validation, HTTPS Strict Transport Security and warnings about malicious sites as in the upstream engine.

## Tools

* [mitmproxy](https://mitmproxy.org/), an open source intercepting proxy to observe and modify browser traffic.
* [Nmap](https://nmap.org/), to identify the internal services that should not be reachable from the browser.
* [jadx](https://github.com/skylot/jadx), to review the web view settings of Android applications.

## References

* ["Chromium Security". The Chromium Projects](https://www.chromium.org/Home/chromium-security/)
* ["Car Hacking Research: Remote Attack Tesla Motors". Tencent Keen Security Lab. 2016](https://keenlab.tencent.com/en/2016/09/19/Keen-Security-Lab-of-Tencent-Car-Hacking-Research-Remote-Attack-to-Tesla-Cars/)
* ["Free-Fall: Hacking Tesla from Wireless to CAN Bus". Sen Nie, Ling Liu and Yuefeng Du. Black Hat USA. 2017](https://www.blackhat.com/docs/us-17/thursday/us-17-Nie-Free-Fall-Hacking-Tesla-From-Wireless-To-CAN-Bus-wp.pdf)
* ["Local Network Access". W3C Web Incubator Community Group](https://wicg.github.io/local-network-access/)
* ["New permission prompt for Local Network Access". Chrome for Developers. 2025](https://developer.chrome.com/blog/local-network-access)
* ["Build web apps in WebView". Android Developers](https://developer.android.com/develop/ui/views/layout/webapps/webview)
* ["Pwn2Own Vancouver 2019. Wrapping Up and Rolling Out". Zero Day Initiative. 2019](https://www.zerodayinitiative.com/blog/2019/3/22/pwn2own-vancouver-2019-wrapping-up-and-rolling-out)
* ["Mercedes-Benz Security Research Report". Tencent Keen Security Lab. 2021](https://keenlab.tencent.com/en/whitepapers/Mercedes_Benz_Security_Research_Report_Final.pdf)
