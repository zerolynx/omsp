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

![OMSP](../../images/webbrowser.JPG)

Example of the Tesla web browser (Chromium).

## Threats

* Remote code execution in the browser through a known vulnerability of an outdated engine.
* Access from the browser, or from a web page, to internal services of the vehicle.
* Access to the local file system or to internal settings pages.
* Escape from the browser process to the head unit because the sandbox is disabled or weak.
* Native functions exposed to web content through the bridges of embedded web views.
* Cookies, sessions and saved passwords of previous users available to the next driver.

## Test Objectives

* Identify the browser engine and its version, and the web views used by other applications.
* Determine whether the browser can reach internal network resources or the local file system.
* Determine whether browser settings and extensions can be changed.
* Determine whether a compromise of the browser process is contained by a sandbox.
* Determine whether browsing data is separated between users.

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

**Expected result.** The browser is updated regularly, within the security release cycle of its engine, and its version has no known exploitable vulnerabilities.

### OMSP-INFO-05.2 Internal settings pages

**Level.** L1

Try to open internal pages and settings, such as `about:config`, `chrome://settings` or `chrome://inspect`, and local files with `file://`.

**Evidence.** Pages and paths tried, and the result of each one.

**Expected result.** Internal pages and local files cannot be opened.

### OMSP-INFO-05.3 Access to local resources

**Level.** L1

Check whether the browser can reach private IP addresses, local host names or services of other vehicle units, directly or from a web page loaded from the Internet.

**Evidence.** Addresses and services tried, from the address bar and from a test page, and the result of each request.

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

## Remediation

* Update the browser and web view engines regularly, following the security releases of the engine.
* Block internal pages, local files and private addresses.
* Run the browser in a sandbox with minimal privileges, and never disable the sandbox in production.
* Restrict the content and the native bridges of embedded web views.
* Separate browsing data per user and remove it at the end of a rental.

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
