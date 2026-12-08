# Week 2 Methodology

## 1. Domain footprinting
The practical specifies the following commands for the authorized domain-footprinting exercise:

| Activity | Command | Information to record |
|---|---|---|
| WHOIS | `whois networkwalks.com` | Registrar, registration/expiry dates, name servers, and relevant public fields |
| Web technology identification | `whatweb networkwalks.com` | Detected server, CMS, plugins, versions, and technology fingerprints |
| DNS lookup | `nslookup networkwalks.com` | DNS response and resolved address information |
| HTTP headers | `curl -I https://networkwalks.com` | HTTP status, response headers, cookies, and redirects |
| WAF identification | `wafw00f networkwalks.com` | Whether a WAF was identified and its reported name |
| DNS enumeration | `dnsrecon -d networkwalks.com` | Relevant NS, MX, TXT/SPF, and SRV observations |

Run only within the approved scope. Save raw output privately and publish a redacted summary.

## 2. GHDB concepts
The GHDB exercise introduces search operators (Google dorks) and the risk of unintentionally indexed content. The report's camera-discovery exercise is documented here only as an awareness topic. Do not reproduce camera URLs, credentials, private feeds, or access instructions, and do not open exposed camera feeds.

The educational-document exercise should be limited to legitimate resources intentionally made public. Record the search phrase and resource title/link only when publication is appropriate and permitted.

## 3. Relationship mapping
The module overview lists Maltego for graph-based relationship mapping. The supplied report does not contain a clearly documented Maltego result set. Add only a screenshot or export produced during your own authorized exercise; do not infer relationships.

## 4. theHarvester
The supplied task specifies:
- `theHarvester -d microsoft.com -l 1000 -b baidu`
- `theHarvester -d microsoft.com -l 50 -b all`

The report screenshots show a Baidu run reporting no IPs, emails, people, or hosts found. The all-sources execution is shown, but the report does not provide a complete verified result summary. Data-source availability and results can change. Record the exact execution status and counts from your own output. Do not publish personal email addresses or unnecessary identifiers.

## 5. Local network discovery with Zenmap
The practical asks the student to:
1. Use `ipconfig` to identify the local IPv4 address, subnet mask, default gateway, and relevant adapter.
2. Determine the correct local subnet.
3. Run a Ping Scan against the student's own authorized LAN only.
4. Record responding hosts and MAC information privately.
5. Save the topology view as PDF or an image.

The report's Zenmap screenshot shows a Ping Scan against a local `192.168.100.0/24` network and four hosts reported up. Do not assume that subnet applies to another environment. Keep private IP/MAC details out of public evidence unless there is a clear reason and permission to disclose them.

## Evidence handling
- Preserve original outputs in private storage.
- Record tool version, date/time, target, scope, and command.
- Redact credentials, personal information, public camera endpoints, and sensitive host identifiers.
- Distinguish observed facts from interpretation.
- Do not label an exposure indicator as an exploitable vulnerability without validation.
