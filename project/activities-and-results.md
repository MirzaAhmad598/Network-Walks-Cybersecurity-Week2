# Activities and Results

This summary is based on the supplied Week 2 report.

## 1. Footprinting with Kali Linux tools
The report includes terminal evidence for WHOIS, WhatWeb, DNS lookup, HTTP response-header, WAF-identification and DNSRecon exercises against `networkwalks.com`.

These tools review domain-registration information, visible web technologies, DNS responses, HTTP headers, possible WAF identification and public DNS records. The report does not provide a complete written transcription of every command output, so no additional values or technology versions are asserted here.

## 2. GHDB exercise
The report describes two search-operator exercises:
- Awareness of publicly indexed camera interfaces.
- Finding indexed educational mathematics documents.

The camera task includes endpoint information in the supplied report. Those endpoints and access details are not repeated in this summary. Do not open exposed surveillance feeds or attempt to access private devices.

## 3. theHarvester
The supplied practical specifies:

```bash
theHarvester -d microsoft.com -l 1000 -b baidu
theHarvester -d microsoft.com -l 50 -b all
```

The Baidu output shown in the report states that no IPs, emails, people or hosts were found.

The report also shows the all-sources run, but does not provide a complete result-count summary for that execution. No counts are inferred or added.

## 4. Zenmap network scan
The report describes a Ping Scan of the trainee's own local network. The screenshot on page 13 shows target subnet `192.168.100.0/24` and reports four hosts up. This is a result from the environment at the time of the exercise, not a current inventory of any other network.

## 5. Maltego
Maltego is mentioned in the report's introduction and tools list as a relationship-mapping tool. The supplied report does not include a separate Maltego result or screenshot, so no Maltego findings are claimed here.
