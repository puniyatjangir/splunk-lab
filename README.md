# MITRE ATT&CK-Driven SOC Lab

This repository contains a hands-on lab that recreates a compact Security Operations Center (SOC) using **Splunk**, **Sysmon**, **Splunk Universal Forwarder**, and **Atomic Red Team**. The lab shows how to collect telemetry, safely simulate attacker techniques, and build detection, alerting, and correlation logic aligned with the **MITRE ATT&CK** framework.

---

## Project Overview

The lab uses two virtual machines: a Windows 10 VM acting as the victim system and an Ubuntu Server VM running Splunk Enterprise as the SIEM. Telemetry from the Windows host is shipped to Splunk with the Universal Forwarder and enriched via Sysmon. Atomic Red Team is used to non-destructively emulate adversary behavior so detections can be validated.

Scenarios covered include:

* Repeated login attempts (brute force)
* Malicious or unusual PowerShell activity
* Registry-based persistence techniques

Corresponding Splunk dashboards, alerts, and correlation rules were created to identify and surface these behaviors in near real-time.

---

## Components & Tools

* **Splunk Enterprise** (SIEM)
* **Splunk Universal Forwarder** (log forwarding)
* **Sysmon** (with SwiftOnSecurity configuration)
* **Atomic Red Team** (Invoke-AtomicRedTeam)
* **Windows 10 VM** (victim / emulated host)
* **Ubuntu Server VM** (Splunk server)
* **VirtualBox** (virtualization)

---

## MITRE ATT&CK Techniques Covered

| Scenario                             | Technique ID(s)       | Description                                        |
| ------------------------------------ | --------------------- | -------------------------------------------------- |
| Suspicious PowerShell usage          | T1059.001             | PowerShell as a command & scripting interpreter    |
| Brute force login attempts           | T1110.001             | Password guessing attacks                          |
| Registry-based persistence           | T1547.001             | Autostart execution via registry keys              |
| Brute force followed by account use  | T1110 + T1078         | Valid account usage following brute forcing        |
| PowerShell then registry persistence | T1059.001 + T1547.001 | Multi-stage persistence using scripting + registry |

---

## What Was Built in Splunk

* Interactive, real-time dashboards showcasing detections
* Alerting rules based on detection logic
* Correlation rules for identifying multi-stage attacks
* Saved reports and SPL queries for repeatable analysis

---

## Quick Start — How to Run

1. Create two VMs in VirtualBox: one Windows 10 VM (victim) and one Ubuntu Server (Splunk).
2. Install Splunk Enterprise on the Ubuntu VM.
3. Install Splunk Universal Forwarder and Sysmon (with the SwiftOnSecurity config) on the Windows VM.
4. Confirm logs are being ingested into Splunk (test with searches).
5. Execute controlled Atomic Red Team tests on the Windows VM to generate telemetry.
6. Observe detections and visualizations in the Splunk dashboards.
7. Configure alerts to trigger on suspicious events.
8. Run correlation SPL queries and save them as reports or scheduled searches.

---

## Key Takeaways

* Proper log forwarding and Sysmon configuration improve visibility into host activity.
* Atomic Red Team provides a safe, reproducible way to emulate ATT&CK techniques for testing detections.
* Building dashboards, alerts, and cross-event correlation strengthens SIEM detection engineering and incident response skills.

---

## Screenshots

Screenshots of dashboards, alerts, reports, and test outputs are included in the `/screenshots/` directory.

---
