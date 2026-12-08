# Lessons Learned

1. Different footprinting tools expose different categories of information: registration data, DNS records, HTTP headers, web technologies, and possible WAF presence.
2. Public search indexing can unintentionally expose content. Organizations should review their own indexed resources and restrict sensitive directories.
3. OSINT results are dependent on source availability and should be validated before being reported.
4. A local host-discovery scan provides a time-specific inventory snapshot; devices may not respond because of availability, firewall rules, or network configuration.
5. Authorization and scope must be established before testing. Discovery is not permission to access a system or its data.
6. Evidence should be securely retained and sanitized before publication.
