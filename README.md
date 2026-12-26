# Subadevan C

Web & API penetration tester and security researcher, and a final-year B.E. Computer Science and Engineering (Cybersecurity) student in Chennai, India. I find and responsibly disclose real vulnerabilities in web and API targets, and I build the tooling I wish I'd had while doing it.

- Portfolio — https://subadevan.tech
- HackerOne — https://hackerone.com/subadevan
- LinkedIn — https://linkedin.com/in/subadevan

## Security research & bug bounties

- **Vercel — Flags SDK** ($400): found a stateful regular-expression flaw that leaked state across evaluations; reported it with a recommended fix, and the report was accepted.
- **Instacart — API vulnerability** ($250): reported through their bug bounty program; triaged and resolved.
- **ZKTeco — authentication bypass** (₹18,000): reported an auth bypass and was recognised with a cash reward.
- **Sony** — DOM-based XSS and broken access control, reported through Sony's VDP; both confirmed and remediated.
- Further responsible disclosures to **JPMorgan Chase**, **WHO**, **UNESCO** (exposed `.git` data), and **Porsche** (authentication bypass).

## Competitive security (CTF)

Co-founder of **Flaggers United**, ranked **#24 in India on CTFtime (2026)**.

- **Six first-place finishes** — ISACA Thiruvananthapuram CTF · TEXUS'25 Bug Bounty Hunt (SRM-RMP) · Boot2Root (VIT) · Hack With Jolu 2026 (JGEC) · CyberHant CTF (Sai Ram) · JCE CTF
- **Runner-up** — Network Security CTF, CEG Anna University (ISEA-III) · CipherCase 24-hour CTF (VIT) · ZYVERSE / ARCADIA / WTF 3.0 (SRM-KTR) · Bastion Boot2Root
- **Podiums & finals** — Multiverse Breach CTF (LICET, 3rd) · Cybershield Hackathon (Amrita, top 3) · HackathonX semi-finals (NCSRC, top 5) · DCG Coimbatore CTF 2026 (top 12) · Kalchakara'26 Finals (NFSU Goa, top 15)

## Projects

- **MCPProbe** — a dynamic security scanner for Model Context Protocol (MCP) servers. Connects over two transports (stdio and Streamable HTTP, written directly over JSON-RPC), enumerates tools, fuzzes their arguments with security payload classes, and confirms each finding with out-of-band and file canaries instead of guessing from output. Adds HTTP transport checks mapped to the MCP spec (DNS-rebinding, missing auth, permissive CORS, session handling), a CI gate, and a live web dashboard. Pure standard-library Python, shipped with an offline lab of intentionally-vulnerable servers plus a hardened control that a correct scan must leave clean.
- **ExploitSense** — a context-aware web application security assessment framework (final-year research).

## Experience

**DevSecOps Intern — TechForce Services** (Jun–Jul 2025). Security lead on migrating the open-source Kimai app to a containerised AWS/GCP deployment: designed least-privilege IAM roles, hardened the network (private subnets, bastion-only key-based SSH, tight inbound rules, encrypted RDS), and verified exposure before deploy with Nmap and AWS Security Hub.

## Community

President of the **CyberNexus Club** at JCE — organised 10+ CTFs, workshops and technical sessions.

## Toolkit

Burp Suite · OWASP ZAP · Nmap · sqlmap · Metasploit · OWASP Web & API Top 10 · CVSS · AWS IAM / VPC / Security Hub · Python · JavaScript · Linux (Kali, Ubuntu)

## Certifications

Certified Cybersecurity Educator Professional (CCEP) · TryHackMe Junior Penetration Tester & Pre Security · Google Cybersecurity · Cisco Networking
