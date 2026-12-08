# Week 2 – Penetration Testing: Footprinting, Reconnaissance & Network Scanning

**Program:** Cybersecurity & Ethical Hacking – Networkwalks  
**Batch:** B084  
**Author:** Ahmad Ghaffari  
**Week:** 02  
**Modules:** 1–5

## Overview
This repository documents the Week 2 practical work on passive footprinting, OSINT concepts, public-source information gathering, and host discovery on an authorized local network.

The exercises covered:
- Domain footprinting with WHOIS, WhatWeb, `nslookup`, `curl -I`, Wafw00f, and DNSRecon.
- Google Hacking Database (GHDB) concepts and search operators.
- Relationship mapping concepts with Maltego.
- Public-source collection with theHarvester.
- Local network discovery and topology visualization with Zenmap/Nmap.

> **Authorization and safety:** Activities must remain within systems owned by the student or covered by explicit written permission and a defined scope. Do not access exposed surveillance feeds, private data, credentials, or systems outside the authorized scope.

## Repository contents
```text
week2-penetration-testing-repository/
├── README.md
├── .gitignore
├── docs/
│   ├── methodology.md
│   ├── risk-register.md
│   └── lessons-learned.md
├── evidence/
│   └── README.md
└── templates/
    ├── domain-footprinting-log.md
    ├── osint-results-log.md
    └── local-network-discovery-log.md
```

## Practical workflow
1. Confirm written authorization, target ownership, scope, and permitted techniques.
2. Record the date, tool version, command, and execution status for each exercise.
3. Collect only the minimum information required for the assessment.
4. Redact personal data, credentials, public camera addresses, and sensitive network identifiers before sharing evidence.
5. Validate observations before describing them as security findings.
6. Keep the final report and supporting evidence consistent with the actual test outputs.

## Results status
The supplied Week 2 report includes screenshots for several command-line exercises and a Zenmap local-network scan. Some result fields are intentionally not populated in the report. This repository therefore does **not** invent missing output, Maltego findings, email counts, or domain details. Use the templates to add verified results from your own evidence.

## Tools
- Kali Linux
- WHOIS
- WhatWeb
- nslookup
- curl
- Wafw00f
- DNSRecon
- Google Hacking Database (GHDB)
- Maltego
- theHarvester
- Zenmap / Nmap
- Windows Command Prompt (`ipconfig`)

## Scope reminder
The report identifies `networkwalks.com` for the domain-footprinting exercises under written permission and the student's own local LAN for network discovery. TheHarvester exercise specifies `microsoft.com` in the supplied lab instructions. Only run the exact exercises where authorization and applicable program rules permit.

## Disclaimer
This repository is an educational record, not a claim that the listed targets contain exploitable vulnerabilities. Reconnaissance observations and host-discovery results are not, by themselves, proof of a vulnerability.
