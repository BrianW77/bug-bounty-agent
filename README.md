# bug-bounty-agent
A n8n Bug Bounty AI agent that uses Kali Linux tools on a local machine.

Bug Bounty Orchestrator Documentation

This document provides a structured overview of the current setup for the multi-phase bug bounty orchestrator. The system is composed of one Main Orchestrator that controls execution and coordination across multiple Sub-Orchestrators. Each sub-orchestrator manages its own tools and logic, while findings flow back to the Main Orchestrator for final processing and reporting.

🔗 High-Level Flow

Main Orchestrator (entry point)

Triggered manually (currently) or via Slack (planned fix).

Runs all subflows sequentially: Recon → Scan → Exploitation → Reporting.

Passes target, scope, and sessionId across flows.

Collects results and ensures all findings are forwarded to Reporting.

Recon Orchestrator

Purpose: Discover assets, subdomains, and other reconnaissance data.

Tools: e.g., Amass, Subfinder, HTTPX (all connected to Kali Linux).

Validates scope before execution.

Outputs: list of subdomains, alive hosts, and metadata.

Scan Orchestrator

Purpose: Scan identified assets for vulnerabilities, open ports, and services.

Tools: Nmap, Nuclei, Nikto, WhatWeb.

Uses Scope Validator to enforce domain/IP restrictions.

Outputs: vulnerability candidates, open services, and technology fingerprints.

Exploitation Orchestrator

Purpose: Take validated scan/recon findings and test for potential exploits.

Tools (currently connected): SQLMap, XSStrike, Dirsearch, etc.

AI agent constructs commands under restrictions, validated by Scope Validator + Command Policy Validator.

Outputs: exploit attempts, confirmed vulnerabilities, PoCs.

Reporting Orchestrator

Purpose: Aggregate all findings and create structured bug bounty reports.

Steps:

Collect findings from Recon, Scan, and Exploit.

Perform enrichment and cross-checking.

Generate final Markdown report with vulnerabilities, replication steps, and recommendations.

Outputs: .md report file stored locally, human-readable.

🛡 Validators

Scope Validator

Ensures tools only run on allowed domains/IPs defined in scope.allowedDomains.

Confirms tool is listed in scope.connectedTools.

Enforces rate limits and timestamp logging.

Command Policy Validator

Validates constructed commands from AI agent before execution.

Prevents unsafe, out-of-scope, or destructive commands.

Ensures only approved flags and syntax are used.

Both validators work independently and must pass before a tool executes.

📤 Data Flow Between Orchestrators

Recon → Scan: Recon passes discovered domains/hosts to Scan.

Scan → Exploit: Scan passes open ports, detected services, and potential vulnerabilities to Exploit.

Exploit → Reporting: Exploit passes confirmed findings and exploit attempts to Reporting.

Reporting → Main: Reporting generates the final consolidated bug bounty report and notifies operator.

📊 Flowchart Overview

 Main Orchestrator
       |
       v
 Recon Orchestrator --> Findings -->
       |
       v
 Scan Orchestrator --> Findings -->
       |
       v
 Exploit Orchestrator --> Findings -->
       |
       v
 Reporting Orchestrator --> Final Report
