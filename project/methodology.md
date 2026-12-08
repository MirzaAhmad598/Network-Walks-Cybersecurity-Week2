# Methodology

## 1. Domain footprinting
The practical specifies these commands for the authorized domain-footprinting exercise:

| Activity | Command | Information considered |
|---|---|---|
| WHOIS | `whois networkwalks.com` | Registrar, registration and expiry dates, name servers and relevant public fields |
| Web technology identification | `whatweb networkwalks.com` | Detected web server, CMS, plugins, versions and technology fingerprints |
| DNS lookup | `nslookup networkwalks.com` | DNS response and resolved address information |
| HTTP response headers | `curl -I https://networkwalks.com` | HTTP status, response headers, cookies and redirects |
| WAF identification | `wafw00f networkwalks.com` | Whether a web application firewall was identified |
| DNS enumeration | `dnsrecon -d networkwalks.com` | Relevant NS, MX, TXT/SPF and SRV observations |

## 2. GHDB awareness
The practical introduces the Google Hacking Database and search operators (Google dorks). Search-engine indexing can unintentionally expose files or services. The camera-related exercise is treated as an exposure-awareness topic; do not access exposed camera feeds or reproduce camera endpoints, credentials or private data in public documentation.

The educational-document exercise should be limited to resources intentionally made public. Confirm that a resource is appropriate to share before including its link.

## 3. Public-source information gathering
TheHarvester aggregates publicly available information from supported sources. The supplied exercise specifies Baidu and all-source runs against `microsoft.com`. Record only verified counts and summarize results without publishing personal email addresses or unnecessary identifiers.

## 4. Local network discovery
The Zenmap practical asks the trainee to identify local network configuration using `ipconfig`, run a Ping Scan against their own authorized LAN, review responding hosts and save the topology view. Use the actual local subnet for the environment being tested; do not assume the worksheet's example subnet applies elsewhere.

## Evidence handling
Record the assessment date, scope, tool version and command. Keep original outputs securely, redact personal or sensitive information before publication, and distinguish observed facts from interpretation.
