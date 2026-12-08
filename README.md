# Networkwalks Cybersecurity Internship — Week 2

**Project:** Penetration Testing — Footprinting, Reconnaissance and Network Scanning  
**Trainee:** Ahmad Ghaffari  
**Batch:** B084  
**Program:** Cybersecurity & Ethical Hacking  
**Week:** 2

## Work covered

This repository records the Week 2 practical exercises and the evidence included in the submitted report.

- Domain footprinting using WHOIS, WhatWeb, `nslookup`, `curl -I`, Wafw00f and DNSRecon.
- Google Hacking Database (GHDB) search-operator exercise.
- Public-source collection using theHarvester.
- Local network host discovery using Zenmap/Nmap.

The report also introduces Maltego, but it does not include a separate Maltego result or screenshot. No Maltego finding is claimed here.

## Results recorded in the report

- WHOIS, WhatWeb, DNS lookup, HTTP-header, WAF-identification and DNSRecon command screenshots are included in the report.
- TheHarvester Baidu run against `microsoft.com` reported no IPs, emails, people or hosts.
- The report shows a second theHarvester run using all sources, but does not provide a complete results summary for that run.
- Zenmap was used for a Ping Scan on the student's local network. The report screenshot shows four hosts up.
- The GHDB exercise report contains a camera-exposure search task and an educational-document listing task. Camera addresses and access details are intentionally not reproduced in this public repository.

## Repository layout

```text
.
├── README.md
├── .gitignore
└── docs/
    ├── activities-and-results.md
    └── recommendations.md
```

## Tools

Kali Linux, WHOIS, WhatWeb, `nslookup`, `curl`, Wafw00f, DNSRecon, GHDB, theHarvester, Zenmap and Nmap.

## Authorization

Testing must be limited to systems owned by the trainee or covered by written permission and an agreed scope. The domain-footprinting exercise identifies `networkwalks.com` as the authorized target, and the Zenmap exercise is described as a scan of the trainee's own LAN. TheHarvester task instructions specify `microsoft.com`.

Do not access exposed cameras, private feeds, credentials, personal data or systems outside the approved scope. Do not treat reconnaissance output or host discovery as proof of an exploitable vulnerability.

## Evidence

This repository focuses on the written record of the Week 2 activities and results. The original report contains screenshots that can be retained separately and shared with an instructor when required. Sensitive network details and camera-related information should not be published in a public repository.
