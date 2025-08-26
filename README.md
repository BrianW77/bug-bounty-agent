🐞 Bug Bounty Orchestrator — README

This project automates a structured, multi-phase bug bounty workflow using n8n, Kali Linux tools, and AI agents.
The orchestrator runs Recon → Scan → Exploit Prep → Reporting, with validators gating every tool execution.

🔗 High-Level Flow

Main Orchestrator (Sentinel)

Entry point, coordinates subflows sequentially.

Enforces scope and session state.

Ensures Reporting always runs, even on errors.

Communicates status via Chat and sends final reports via Gmail.

Phase Order:

Recon Orchestrator → discover assets and alive hosts.

Scan Orchestrator → detect services, misconfigs, CVEs.

Exploit Orchestrator → validate exploitability.

Reporting Orchestrator → aggregate findings into Markdown + email.

🛠 Toolchain
✅ Core Tools (default, payout-focused)

Recon

Amass — deep subdomain enumeration (passive + active).

Subfinder — fast passive subdomain discovery.

HTTPX — probes alive hosts, extracts titles, tech stack.

Scan

Nuclei — template-based vulnerability scanning (CVE/misconfigs).

Dirsearch — brute-forces hidden dirs/files → often leads to panels or backups.

Nmap — open ports, service banners, version detection.

Nikto — quick web vuln checks (dangerous files, SSL/TLS, headers).

WhatWeb — tech stack fingerprinting (CMS, frameworks, libraries).

Exploit Prep

SQLMap — detects and exploits SQL injection in parameters/forms.

XSStrike — identifies reflected and stored XSS vectors.

WPScan — WordPress vuln scanner (core, plugins, themes).

Commix — command injection detection/exploitation.

➕ Extended Tools (optional, scope-dependent)

Recon

theHarvester — OSINT for emails and hosts.

Masscan — ultra-fast IP/port sweeps.

Recon-ng — modular recon framework (API integrations).

Scan

Wappalyzer CLI — identifies frameworks and services.

ZMap — internet-scale single-port scanning.

OpenVAS (gvm) — deep vuln scanning (heavier, slower).

Exploit Prep

Hydra — brute-force login cracker (SSH, HTTP, FTP).

Metasploit Framework — broad exploitation framework.

Burp Suite CLI (if available) — scripted proxying/web vuln automation.

🛡 Validators

Scope Validator
Confirms tools only run on allowed domains/IPs. Enforces rate limits.

Command Policy Validator
Validates AI-generated commands before execution. Rejects unsafe or disallowed flags.

Both must pass before a tool executes.

📤 Data Flow

Recon → Scan: Subdomains/hosts feed into scanning.

Scan → Exploit: Vulnerable URLs and params flow into exploit prep.

Exploit → Reporting: Confirmed findings & PoCs → reports.

Reporting → Main: Markdown + Gmail final report.

📊 Flow Diagram

Main Orchestrator (Sentinel)
↓

Recon Orchestrator (Core + optional tools)
↓

Scan Orchestrator (Core + optional tools)
↓

Exploit Orchestrator (Core + optional tools)
↓

Reporting Orchestrator (Markdown + Gmail report)

🚧 Strategy

Default runs: Core 10 tools (Amass, Subfinder, HTTPX, Nuclei, Dirsearch, Nmap, SQLMap, XSStrike, WPScan, Commix).

Extended tools: enabled by scope toggles or when tech signals justify them (e.g., WP detected → WPScan, WordPress confirmed).

Dynamic scope expansion: Recon/Scan add parameterized URLs to scope.allowedUrls automatically for exploit phase.

Always-on guardrails: rateLimit + engagement header enforced across all phases.
