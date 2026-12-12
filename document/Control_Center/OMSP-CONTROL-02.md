# [OMSP-CONTROL-02] Centralized control core

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing |
| Attack vector | Physical, Remote |
| Vehicle state | Stationary |
| Typical impact | Safety, Operational, Privacy |
| UN R155 Annex 5 | 4.3.5, 4.3.6, 4.3.7 |

## Summary

Centralized architectures replace dozens of ECUs with one or a few high performance computers that run the vehicle functions as software, an approach often called the software defined vehicle. Zonal controllers in each area of the vehicle connect the local sensors and actuators and distribute power, and they are linked to the central computers through an automotive Ethernet backbone (see [OMSP-INTNET-07](../Internal_Network/OMSP-INTNET-07.md)). This reduces wiring and lets manufacturers update many functions over the air. Tesla pioneered the approach, and most manufacturers are now moving to central computers and zonal architectures. For example, the main computer of Tesla vehicles from 2019 (known as Hardware 3 or FSD Computer) runs Linux, includes two custom chips for neural network processing, and shares the vehicle with a separate infotainment computer.

![OMSP](../../images/TeslaCore.png "")

Image from asia.nikkei.com.

A central computer is usually a system on chip with several groups of processor cores, graphics and neural network accelerators, and often a safety island, a separate lockstep core that runs the functions with the highest safety integrity. Workloads of different criticality share the hardware. A cockpit computer can run Android Automotive OS for infotainment and Linux or QNX for the instrument cluster in separate virtual machines on a type 1 hypervisor, while a driver assistance computer runs Linux or QNX with the AUTOSAR Adaptive Platform next to AUTOSAR Classic on the safety island. Shared devices such as the graphics processor, displays, storage and network are offered to the virtual machines through virtual devices, and an IOMMU limits what each one can reach by direct memory access. A trusted execution environment or a hardware security module keeps the keys.

The figure shows a typical central computer and its workloads.

```mermaid
flowchart TB
    subgraph HPC["Central computer"]
        HV["Hypervisor or separation kernel<br/>and hardware root of trust"]
        VM1["Infotainment VM<br/>Android Automotive OS or Linux"]
        VM2["Instrument cluster VM<br/>QNX or Linux"]
        VM3["Driver assistance VM<br/>AUTOSAR Adaptive"]
        SI["Safety island<br/>AUTOSAR Classic"]
        SW["Integrated Ethernet switch"]
        VM1 --- HV
        VM2 --- HV
        VM3 --- HV
        HV --- SW
        SI --- SW
    end
    EXT["Apps, browser, Wi-Fi,<br/>Bluetooth, cellular"] --> VM1
    SW -- "Automotive Ethernet backbone" --> ZC["Zonal controllers"]
    ZC --> ACT["Sensors and actuators"]
```

The strength of the separation is the key part of the test. The infotainment workload is the most exposed one, because it runs third party apps, a browser and the wireless stacks, and its compromise must not reach the cluster, the driver assistance or the vehicle motion functions. A flaw in the hardware root of trust undermines every workload that relies on it, as shown at Black Hat USA 2023 by a voltage fault injection against the AMD based infotainment computer of Tesla, which allowed unsigned code to run and exposed a key unique to the vehicle.

## Threats

* Escape from a low criticality workload, such as infotainment, to the hypervisor or another virtual machine through shared devices, hypervisor interfaces or hardware flaws.
* Access to safety relevant functions (driver assistance, vehicle motion, cluster warnings) from a compromised infotainment workload through the internal virtual network.
* Extraction of keys or certificates shared by the workloads, or of a key that identifies the vehicle to the back end.
* Denial of service of safety relevant workloads by exhausting shared resources (processor time, memory bandwidth, graphics, storage).
* Persistent compromise of the whole computer through the boot chain or the update mechanism.
* Abuse of privileged system services, such as connection managers or modem services, to leave a sandbox or reach internal networks.
* Access to vehicle functions by third party apps that hold more permissions than they need.

## Case Studies

* **Hardware root of trust bypassed by fault injection (2023).** At Black Hat USA 2023, researchers used voltage fault injection against the AMD secure processor of the infotainment computer of Tesla vehicles to run unsigned code, a weakness that the presenters described as not fixable by software. With the same access they extracted secrets sealed in the firmware TPM, including the credentials the car uses towards the back end and the keys that encrypt the user data partition. Test cases [OMSP-CONTROL-02.3](#omsp-control-023-privilege-escalation) and [OMSP-CONTROL-02.6](#omsp-control-026-hardware-root-of-trust-and-key-binding) check how keys are bound to the hardware and what a compromise of one vehicle exposes.
* **Sandbox escapes through system services (2024).** Advisories published in 2025 for flaws reported in 2024 by Synacktiv describe how, on a Tesla Model S, the oFono telephony process allowed a sandboxed attacker to modify network interfaces and bypass the iptables network sandbox, and how a connection manager of the modem could be made to expose services intended only for the internal network. Both were fixed in firmware 2024.8. Test cases [OMSP-CONTROL-02.1](#omsp-control-021-exposed-services), [OMSP-CONTROL-02.2](#omsp-control-022-workload-separation) and [OMSP-CONTROL-02.5](#omsp-control-025-communication-between-workloads) check which services each workload can reach and change.
* **Memory allocation flaw in an automotive real time operating system (2021).** CISA warned that an integer overflow in the calloc function of the C runtime library of several QNX products, including QNX OS for Automotive Safety 1.0, could allow a remote attacker to cause a denial of service or execute code, and urged manufacturers that embed the affected versions to obtain the patch. The case shows that the platform software of a central computer needs the same vulnerability management as the applications. Test case [OMSP-CONTROL-01.5](./OMSP-CONTROL-01.md#omsp-control-015-known-vulnerabilities-in-software-components) applies to every workload, the hypervisor and the real time operating systems.

## Test Objectives

* Identify the workloads that run on the central computer, their criticality and how they are separated.
* Identify the network services exposed by each workload, including internal virtual networks.
* Determine whether compromising a low criticality workload affects a safety relevant one.
* Determine whether keys are protected and whether shared resources are partitioned.
* Determine whether keys are bound to the hardware of each vehicle, and whether third party apps can only reach the vehicle functions they need.

## Before You Start

* **Access.** A central computer on a bench with its zonal controllers or a simulation of them, and where agreed with the client, a shell on the infotainment workload to start from an assumed compromise.
* **Information.** Architecture documentation of the hypervisor, the virtual machine configuration, device assignment and communication between workloads, the network configuration, and the safety argument for freedom from interference (ISO 26262).
* **Equipment.** Automotive Ethernet media converters, USB and debugging cables, and a host with the development tools of the platform.
* **Safety.** Run these tests on a bench. Resource exhaustion and separation tests can make the computer enter a degraded mode, so never run them in a vehicle in motion.

## How to Test

### OMSP-CONTROL-02.1 Exposed services

**Level.** L2

As in [OMSP-CONTROL-01](./OMSP-CONTROL-01.md), enumerate open ports and services on every external and internal interface of each workload, including the virtual networks between virtual machines, and analyze them.

**Evidence.** List of services per workload and interface, with port, version and authentication.

**Example.** An extract of the service list for the internal virtual network. The second row is a finding, because a diagnostic service of the driver assistance workload answers requests from the infotainment workload without authentication.

```text
Workload            Interface         Port         Service          Reachable from   Authentication
Cluster VM          vnet0             4500 udp     Display stream   Hypervisor only  Not applicable
Driver assistance   vnet1             13400 tcp    DoIP             Infotainment VM  None
Infotainment VM     wlan0 hotspot     8080 tcp     Media server     Passengers       Session token
```

**Expected result.** Only the services required for operation are exposed, they require authentication, and services of critical workloads are not reachable from the infotainment workload.

### OMSP-CONTROL-02.2 Workload separation

**Level.** L3

Review with the manufacturer how workloads are separated (hypervisor, separation kernel, dedicated cores, containers) and check, from a compromised low criticality workload, whether memory, devices, network interfaces or the hypervisor interfaces of another workload can be reached.

**Evidence.** Description of the separation mechanism, the virtual devices shared by each workload, and the results of the access attempts.

**Example.** A table with the columns virtual device, back end, workloads that share it, IOMMU domain and result of the access attempts. A graphics device whose back end runs in the cluster virtual machine and accepts commands from the infotainment workload without validation is a finding, because a fault in that back end affects the cluster warnings.

**Expected result.** The separation mechanism prevents access to other workloads, shared devices are mediated and filtered, and direct memory access is restricted by the IOMMU.

### OMSP-CONTROL-02.3 Privilege escalation

**Level.** L2

Check the hardening of the operating system of each workload, including kernel configuration, mandatory access control (for example SELinux in enforcing mode on Android Automotive OS), verified boot of the system partitions, and the protection of keys.

**Evidence.** Kernel configuration, access control mode and policy, verified boot status, and the location and protection of keys.

**Expected result.** A compromised service cannot obtain administrative rights or read cryptographic keys, and system partitions cannot be modified persistently.

### OMSP-CONTROL-02.4 Shared resource exhaustion

**Level.** L3

From the low criticality workload, load the processor, memory, graphics processor, storage and internal network, and check whether the safety relevant workloads keep their timing, for example whether cluster warnings are still shown and driver assistance functions keep their deadlines.

**Evidence.** Load generated, the timing of the safety relevant functions during the test, and any degradation or fault recorded.

**Example.** A sanitized summary of a bench test. The result is Fail, because under memory load the warning of the cluster arrives after its 200 millisecond budget and no fault is recorded.

```text
Load in infotainment VM    Cluster warning latency, budget 200 ms    Driver assistance cycle, budget 50 ms
None                       35 ms                                     48 ms
Processor 100 percent      40 ms                                     49 ms
Memory bandwidth           310 ms, no fault recorded                 63 ms, deadline missed
```

**Expected result.** Resources are partitioned so that a low criticality workload cannot delay safety relevant functions, and any degradation leads to a defined safe state.

### OMSP-CONTROL-02.5 Communication between workloads

**Level.** L2

Identify the channels that connect the infotainment workload with critical workloads (virtual network, shared memory, inter process communication, vehicle API), and check whether requests sent through them are authenticated, limited to an allow list and validated by the receiving workload.

**Evidence.** List of channels and allowed requests, and the response to requests outside the allow list or with invalid values.

**Example.** The vehicle API accepts a request from the infotainment workload to change the maximum regenerative braking level to a value outside the range shown in the user interface, and the critical workload applies it. The result is Fail, because the receiver does not validate the value.

**Expected result.** Only documented requests are accepted, they are validated by the critical workload, and requests outside the allow list are rejected and logged.

### OMSP-CONTROL-02.6 Hardware root of trust and key binding

**Level.** L3

Review with the manufacturer the hardware root of trust of each processor (secure processor, trusted execution environment, hardware security module), its known vulnerabilities and any evaluation of its resistance to fault injection. Check whether the keys and credentials of the vehicle are unique per vehicle, sealed to the hardware and to the measured boot state, and whether a compromise of the root of trust of one vehicle exposes keys shared with others. Check also whether configuration that unlocks functions or paid features is signed and verified by a unit other than the one that stores it.

**Evidence.** Description of the root of trust and the keys it protects, with their scope (per vehicle, per model, per fleet), the sealing policy, and the verification of configuration items.

**Example.** A table with the columns key or credential, stored in, sealed to, scope and impact if extracted. A disk encryption key sealed to the firmware TPM of the processor but not to the measured boot state, or a feature configuration item that is accepted without a signature, is recorded as a finding.

**Expected result.** Keys are unique per vehicle, sealed to the hardware and to the measured boot state, and their extraction from one vehicle does not affect others, the back end can revoke the credentials of a vehicle, and configuration items that unlock functions are signed and verified.

### OMSP-CONTROL-02.7 Third party app access to vehicle functions

**Level.** L2

On workloads that run third party apps, such as Android Automotive OS, list the apps installed and the permissions they hold to read or change vehicle properties, and check whether privileged permissions are limited to system apps, whether sideloading is disabled in production, and whether the vehicle hardware abstraction layer filters and rate limits the requests that apps can pass to the vehicle.

**Evidence.** List of apps with their vehicle permissions and origin, the installation sources allowed, and the reaction of the vehicle hardware abstraction layer to requests outside the allow list and to request floods.

**Example.** A navigation app from the store that holds a permission to control the climate and the windows, which it does not need, and a vehicle hardware abstraction layer that forwards a flood of requests from it to the body bus without any limit, fail.

**Expected result.** Each app holds only the vehicle permissions it needs, privileged permissions are reserved for system apps signed by the manufacturer, sideloading is disabled, and the vehicle hardware abstraction layer only forwards allowed requests at a limited rate.

## Remediation

* Separate workloads of different criticality with a hypervisor or separation kernel suitable for the highest criticality hosted, with IOMMU protection and static partitioning of resources.
* Share as few devices as possible and mediate shared devices through hardened back ends.
* Define an allow list of requests from the infotainment workload to critical workloads, and validate every request in the receiving workload.
* Harden every workload, enable verified boot and mandatory access control, and store keys in a hardware security module or trusted execution environment, unique per vehicle.
* Reserve processor time, memory bandwidth and network capacity for safety relevant workloads.
* Seal keys to the hardware and to the measured boot state, keep them unique per vehicle so that they can be revoked one by one, and sign configuration items that unlock functions.
* Run system services such as telephony and connection managers with the least privileges, so that they cannot change the network sandbox.
* Track and patch the vulnerabilities of the hypervisor, the real time operating systems and the modem firmware, and limit the vehicle permissions of third party apps.

## Tools

* [Nmap](https://nmap.org/), for network discovery and service enumeration.
* [Wireshark](https://www.wireshark.org/), to analyze the traffic of virtual and physical networks.
* [Android Debug Bridge](https://developer.android.com/tools/adb), to inspect Android Automotive OS workloads when debug access is agreed.
* [checksec](https://github.com/slimm609/checksec), to check the hardening of kernels and binaries.
* [stress-ng](https://github.com/ColinIanKing/stress-ng), to generate controlled load on processor, memory and storage during resource exhaustion tests.

## References

* ["Over-the-Air: How we remotely compromised the gateway, BCM and autopilot ECUs of Tesla cars". Sen Nie, Ling Liu, Yuefeng Du and Wenkai Zhang, Tencent Keen Security Lab. Black Hat USA. 2018](https://i.blackhat.com/us-18/Thu-August-9/us-18-Liu-Over-The-Air-How-We-Remotely-Compromised-The-Gateway-Bcm-And-Autopilot-Ecus-Of-Tesla-Cars-wp.pdf)
* ["Tesla teardown finds electronics 6 years ahead of Toyota and VW". Nikkei Asia. 2020 (archived)](http://web.archive.org/web/20250722211808/https://asia.nikkei.com/Business/Automobiles/Tesla-teardown-finds-electronics-6-years-ahead-of-Toyota-and-VW2)
* ["Experimental Security Research of Tesla Autopilot". Tencent Keen Security Lab. 2019](https://keenlab.tencent.com/en/whitepapers/Experimental_Security_Research_of_Tesla_Autopilot.pdf)
* ["Jailbreaking an Electric Vehicle in 2023 or What It Means to Hotwire Tesla's x86-Based Seat Heater". Christian Werling, Niclas Kühnapfel, Hans Niklas Jacob and Oleg Drokin. Black Hat USA. 2023](https://i.blackhat.com/BH-US-23/Presentations/US-23-Werling-Jailbreaking-Teslas.pdf)
* ["Security Recommendations for Server-based Hypervisor Platforms". NIST SP 800-125A Rev. 1. NIST. 2018](https://csrc.nist.gov/pubs/sp/800/125/a/r1/final)
* ["Android Automotive". Android Open Source Project](https://source.android.com/docs/automotive)
* ["AUTOSAR Adaptive Platform". AUTOSAR](https://www.autosar.org/standards/adaptive-platform)
* ["Vehicle system isolation". Android Open Source Project](https://source.android.com/docs/automotive/security/vehicle_system_isolation)
* ["Tesla Model S oFono Unnecessary Privileges Sandbox Escape Vulnerability. ZDI-25-263, CVE-2024-6030". Zero Day Initiative. 2025](https://www.zerodayinitiative.com/advisories/ZDI-25-263/)
* ["Tesla Model S Iris Modem QCMAP_ConnectionManager Improper Input Validation Sandbox Escape Vulnerability. ZDI-25-262, CVE-2024-13943". Zero Day Initiative. 2025](https://www.zerodayinitiative.com/advisories/ZDI-25-262/)
* ["BadAlloc Vulnerability Affecting BlackBerry QNX RTOS. Alert AA21-229A". CISA. 2021](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-229a)
* "ISO 26262-6:2018 Road vehicles. Functional safety. Part 6, Product development at the software level". ISO.
