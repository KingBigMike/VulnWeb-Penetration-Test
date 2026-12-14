# VulnWeb-Penetration-Test
A two-phase security assessment against a known intentionally vulnerable ASP.NET application. Phase one covered recon and vulnerability discovery; phase two performed deeper exploitation-focused validation against every finding from phase one.

 
A practice penetration test against [testasp.vulnweb.com](http://testasp.vulnweb.com/Login.asp); it's an intentionally vulnerable ASP.NET test site performed from a BlackArch Linux testing node.
 
📄 **[Full summary →](./summary.md)**
 
## What this covers
 
- Recon, endpoint enumeration, and vulnerability scanning (Nikto, Gobuster, Nmap)
- SQL injection and input-validation testing (sqlmap, commix, ffuf)
- A findings report and a deeper exploitation-validation report
 
## Scope
 
`testasp.vulnweb.com` is a deliberately vulnerable site Acunetix hosts publicly for security-testing practice, so no third-party authorization concerns apply — it's built for this purpose.
 
## Status
 
✅ Complete — see [summary.md](./summary.md) for key findings and reports.
 
