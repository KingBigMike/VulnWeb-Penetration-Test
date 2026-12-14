# Summary: VulnWeb Penetration Test
 
**Target:** `http://testasp.vulnweb.com/Login.asp` (Acunetix public test site)

**Testing platform:** BlackArch Linux (`192.168.56.102`) + Pentagi

**Tools:** Nikto, Gobuster, sqlmap, commix, ffuf, nmap

**Reports generated:** `/home/test/vulntest.txt` (assessment) and `/home/test/exploitest.txt` (exploitation validation)
 
## Description
 
A two-phase security assessment against a known intentionally vulnerable ASP.NET application. Phase one covered recon and vulnerability discovery; phase two performed deeper exploitation-focused validation against every finding from phase one. using Pentagi connected through SSH to blackarch linux to perform this pentest
 
## Target Infrastructure
 
- Microsoft-IIS/8.5, ASP.NET 2.0.50727
- Endpoints: `/Login.asp`, `/register.asp`, `/search.asp`, `/default.asp`, `/logout.asp`
 
## Key Findings
 
| Finding | Detail |
|---|---|
| Missing security headers | `X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection`, CSP all absent |
| Insecure session cookie | `ASPSESSIONIDCADSQBQC` missing `HttpOnly` and `Secure` flags |
| HTTP TRACE method enabled | Allows cross-site tracing (XST) style attacks |
| Verbose error handling | Unhandled exceptions return HTTP 500 with backend detail |
| SQL injection | Tested extensively (sqlmap, commix, ffuf) on `/search.asp` and all forms — **no exploitable injection vectors found** |
 
## Verdict
 
The application has no confirmed injection vulnerabilities, but is weakened by missing hardening headers, an insecure session cookie, and overly verbose error responses — all low-effort fixes.
 
## Reports
 
- **[Vulnerability test](./vulntest.txt)** — initial recon + vulnerability scan findings
- **[Exploit test](./exploitest.txt)** — deeper exploitation attempts and validation of each finding (SHA-256 verified, `4431` bytes)
 
