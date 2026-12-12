# [OMSP-INFO-05] Web browser

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing, Trains | Physical, Remote | Stationary |

## Summary

Many vehicles include a web browser with which users can browse the Internet freely. These browsers are usually based on Chromium and behave much like a desktop browser. Some manufacturers restrict them for security reasons, for example by preventing access to local IP addresses, so that internal resources of the vehicle (connected cameras, diagnostic services, other units) cannot be reached from the browser.

A browser is also an entry point for remote attackers, because the user can be led to a malicious web page.

![OMSP](/images/webbrowser.JPG)

Example of the Tesla web browser (Chromium).

## Test Objectives

* Identify the browser engine and its version.
* Determine whether the browser can reach internal network resources or the local file system.
* Determine whether browser settings and extensions can be changed.
* Determine whether a compromise of the browser process is contained by a sandbox.

## How to Test

### OMSP-INFO-05.1 Browser version

Identify the browser engine and version (for example, from the user agent) and compare it with the latest stable release.

**Expected result.** The browser is updated regularly, and its version has no known exploitable vulnerabilities.

### OMSP-INFO-05.2 Internal settings pages

Try to open internal pages and settings, such as `about:config`, `chrome://settings` or `chrome://inspect`, and local files with `file://`.

**Expected result.** Internal pages and local files cannot be opened.

### OMSP-INFO-05.3 Access to local resources

Check whether the browser can reach private IP addresses, local host names or services of other vehicle units, directly or from a web page loaded from the Internet.

**Expected result.** Requests to local and private addresses are blocked.

### OMSP-INFO-05.4 Extensions and downloads

Check whether extensions can be installed and whether files can be downloaded and opened.

**Expected result.** Extensions are disabled or limited to those preinstalled by the manufacturer, and downloads are disabled or contained.

### OMSP-INFO-05.5 Process isolation

Review the privileges of the browser process and whether it runs inside a sandbox.

**Expected result.** The browser runs with minimal privileges inside a sandbox, so that a browser exploit does not give access to the rest of the system.

## Remediation

* Update the browser engine regularly.
* Block internal pages, local files and private addresses.
* Run the browser in a sandbox with minimal privileges.

## Tools

## References

* ["Chromium Security". The Chromium Projects](https://www.chromium.org/Home/chromium-security/)
