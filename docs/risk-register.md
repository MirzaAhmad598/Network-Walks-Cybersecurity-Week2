# Preliminary Risk Register

These are potential information-exposure risks discussed in the Week 2 report. They are general considerations, not confirmed vulnerabilities in the named targets.

| # | Potential exposure | Why it matters | Preliminary level |
|---|---|---|---|
| 1 | Public domain-registration details | May disclose registrar, dates, name servers, and administrative metadata | Low |
| 2 | Web technology fingerprints | May help prioritize security review and patching | Medium |
| 3 | Public DNS records | May reveal mail, service, and infrastructure details | Low–Medium |
| 4 | Detailed HTTP headers | May disclose implementation or unnecessary server information | Low |
| 5 | Unintended indexed files/directories | May expose material not intended for public access | Medium–High, depending on data |
| 6 | Publicly discoverable email/subdomain footprint | May increase unwanted targeting and reveal overlooked assets | Medium |
| 7 | Unrecognized live LAN devices | May indicate unmanaged devices or incomplete asset inventory | Medium |
| 8 | Incomplete network-topology documentation | May make asset management and incident response more difficult | Low–Medium |

## Interpretation
Risk levels are preliminary. Adjust them only after considering business context, exposure, sensitivity, likelihood, and existing controls. The practical tasks primarily concern information gathering and host discovery; they do not, by themselves, establish exploitability.
