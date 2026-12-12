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

## Test Objectives

* Identify the workloads that run on the central computer, their criticality and how they are separated.
* Identify the network services exposed by each workload, including internal virtual networks.
* Determine whether compromising a low criticality workload affects a safety relevant one.
* Determine whether keys are protected and whether shared resources are partitioned.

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

**Expected result.** Only the services required for operation are exposed, they require authentication, and services of critical workloads are not reachable from the infotainment workload.

### OMSP-CONTROL-02.2 Workload separation

**Level.** L3

Review with the manufacturer how workloads are separated (hypervisor, separation kernel, dedicated cores, containers) and check, from a compromised low criticality workload, whether memory, devices, network interfaces or the hypervisor interfaces of another workload can be reached.

**Evidence.** Description of the separation mechanism, the virtual devices shared by each workload, and the results of the access attempts.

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

**Expected result.** Resources are partitioned so that a low criticality workload cannot delay safety relevant functions, and any degradation leads to a defined safe state.

### OMSP-CONTROL-02.5 Communication between workloads

**Level.** L2

Identify the channels that connect the infotainment workload with critical workloads (virtual network, shared memory, inter process communication, vehicle API), and check whether requests sent through them are authenticated, limited to an allow list and validated by the receiving workload.

**Evidence.** List of channels and allowed requests, and the response to requests outside the allow list or with invalid values.

**Expected result.** Only documented requests are accepted, they are validated by the critical workload, and requests outside the allow list are rejected and logged.

## Remediation

* Separate workloads of different criticality with a hypervisor or separation kernel suitable for the highest criticality hosted, with IOMMU protection and static partitioning of resources.
* Share as few devices as possible and mediate shared devices through hardened back ends.
* Define an allow list of requests from the infotainment workload to critical workloads, and validate every request in the receiving workload.
* Harden every workload, enable verified boot and mandatory access control, and store keys in a hardware security module or trusted execution environment, unique per vehicle.
* Reserve processor time, memory bandwidth and network capacity for safety relevant workloads.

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
* "ISO 26262-6:2018 Road vehicles. Functional safety. Part 6, Product development at the software level". ISO.
