# CyberCity — Project Wiki

A reader-friendly guide to the CyberCity ICS/SCADA cybersecurity testbed. These pages **summarise** the design docs; the files they cite are the source of truth, and each claim is labelled **verified**, **reported** (by Luis, not independently checked) or **not checked**.

> **Source of truth:** these pages mirror the [`docs/` folder](https://github.com/lfoliveira08/CyberCity/tree/main/docs) on `main`. Edit them there, then re-sync this wiki.

> **Lab use only.** The attack material describes a private, isolated test network. Do not run it against anything you do not own or have written permission to test.

## Pages

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | The two buildings, eight nodes, the ESP32 → OpenPLC → Ignition data path, and the Purdue Model mapping, with diagrams |
| [Network & IP plan](Network-and-IP) | Every host, VM, container and port on `192.168.50.0/24` |
| [SCADA / HMI](SCADA) | The Ignition layer: devices, the Device UDT, Campus_Map, alarms |
| [Security scenarios](Security-Scenarios) | The attack and defence scenarios and how evidence is captured |
| [Rebuild guide](Rebuild-Guide) | How to reproduce one node end to end |
| [Roadmap](Roadmap) | The seven milestones and where each stands |

## Where the real docs live
- [`STATUS.md`](https://github.com/lfoliveira08/CyberCity/blob/main/STATUS.md) — the single home for project status (read this for "where are we")
- [`00_START_HERE.md`](https://github.com/lfoliveira08/CyberCity/blob/main/00_START_HERE.md) — what the project is and what lives where
- [`CLAUDE.md`](https://github.com/lfoliveira08/CyberCity/blob/main/CLAUDE.md) — the rules and the hard facts
- [`Piranga_Workflow_v2.md`](https://github.com/lfoliveira08/CyberCity/blob/main/Piranga_Workflow_v2.md) — the master design document
- [`Logs/`](https://github.com/lfoliveira08/CyberCity/tree/main/Logs/) — one decision-and-lessons log per working day

Target: **demo Dec 11, 2026**.
