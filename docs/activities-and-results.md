# Week 2 Activities and Results

## 1. Domain footprinting

The report records these commands for `networkwalks.com`:

| Tool | Command | Evidence |
|---|---|---|
| WHOIS | `whois networkwalks.com` |
| WhatWeb | `whatweb networkwalks.com` |
| DNS lookup | `nslookup networkwalks.com` |
| HTTP headers | `curl -I https://networkwalks.com` |
| WAF check | `wafw00f networkwalks.com` |
| DNS enumeration | `dnsrecon -d networkwalks.com` |

These exercises collect domain-registration, web-technology, DNS, HTTP-header, WAF and DNS-record information. The report does not provide a consolidated written interpretation of every field, so this repository keeps the screenshots as the evidence rather than adding unverified technical claims.

## 2. GHDB exercise

The report includes two GHDB tasks:
- Search for exposed camera interfaces.
- Find indexed educational mathematics documents.

The camera task involved live camera endpoints. This repository does not publish those addresses, links, credentials or feed details. Do not revisit or access exposed surveillance devices. The educational-document list in the report should be checked before reuse because the listed entries include filenames with extensions other than PDF.

## 3. theHarvester

The report specifies these commands:

```bash
theHarvester -d microsoft.com -l 1000 -b baidu
theHarvester -d microsoft.com -l 50 -b all
```

The recorded Baidu execution output reports:
- No IPs found.
- No emails found.
- No people found.
- No hosts found.

The second screenshot shows the all-sources command being run, but the report does not give a complete count summary. No counts have been added here.

## 4. Zenmap / Nmap

The report records a Zenmap Ping Scan against the local subnet `192.168.100.0/24` and reports four hosts up. Individual host addresses and MAC details are not reproduced in this public repository because they identify devices on a local network.

## 5. Maltego

Maltego appears in the report's introduction and tools list. No separate Maltego screenshot or result is included in the supplied report, so no result is documented here.
