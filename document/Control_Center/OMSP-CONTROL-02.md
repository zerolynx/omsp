# [OMSP-CONTROL-02] Centralized control core

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing | Physical, Remote | Stationary |

## Summary

Centralized control architectures use one or a few high performance computers instead of dozens of ECUs. They have grown over the last decade thanks to the increase in processing power, and they simplify wiring and manufacturing. Manufacturers such as Tesla pioneered this approach, and most manufacturers are now moving towards zonal architectures in which central computers run the vehicle functions as software and zonal controllers connect local sensors and actuators.

For example, the main computer in Tesla vehicles from 2019 (known as Hardware 3 or FSD Computer) runs Linux and includes two custom chips for neural network processing. It powers the driver assistance functions and shares the vehicle with the infotainment computer.

These computers usually run several workloads with different criticality on the same hardware, separated by a hypervisor or by separate processor cores, which makes the strength of that separation a key part of the test.

![OMSP](/images/TeslaCore.png "")

Image from asia.nikkei.com.

## Test Objectives

* Identify the workloads that run on the central computer and how they are separated.
* Identify the network services exposed by each workload.
* Determine whether compromising a low criticality workload affects a safety relevant one.

## How to Test

### OMSP-CONTROL-02.1 Exposed services

As in [OMSP-CONTROL-01](./OMSP-CONTROL-01.md), enumerate open ports and services on every interface and analyze them.

**Expected result.** Only the services required for operation are exposed and they require authentication.

### OMSP-CONTROL-02.2 Workload separation

Review with the manufacturer how workloads are separated (hypervisor, separate cores, containers) and check from a compromised low criticality workload (for example infotainment) whether memory, devices or network interfaces of another workload can be reached.

**Expected result.** The separation mechanism prevents access to other workloads. Shared devices are mediated and filtered.

### OMSP-CONTROL-02.3 Privilege escalation

Check the hardening of the operating system of each workload, including kernel configuration, mandatory access control and protection of keys.

**Expected result.** A compromised service cannot obtain administrative rights or read cryptographic keys.

## Remediation

* Separate workloads of different criticality with a certified hypervisor or dedicated hardware.
* Harden every workload and store keys in a hardware security module.

## Tools

* [Nmap](https://nmap.org/), for network discovery and service enumeration.

## References

* ["Over-the-Air: How we remotely compromised the gateway, BCM and autopilot ECUs of Tesla cars". Sen Nie, Ling Liu, Yuefeng Du and Wenkai Zhang, Tencent Keen Security Lab. Black Hat USA. 2018](https://i.blackhat.com/us-18/Thu-August-9/us-18-Liu-Over-The-Air-How-We-Remotely-Compromised-The-Gateway-Bcm-And-Autopilot-Ecus-Of-Tesla-Cars-wp.pdf)
* ["Tesla teardown finds electronics 6 years ahead of Toyota and VW". Nikkei Asia. 2020 (archived)](http://web.archive.org/web/20250722211808/https://asia.nikkei.com/Business/Automobiles/Tesla-teardown-finds-electronics-6-years-ahead-of-Toyota-and-VW2)
