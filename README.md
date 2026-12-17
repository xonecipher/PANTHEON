<div align="center">

# PANTHEON

### Six security tools. One suite.

**Threat intelligence · SIEM · Offensive security · Pentest orchestration · Digital forensics · Network defense**

![Status](https://img.shields.io/badge/status-active%20development-blueviolet)
![Focus](https://img.shields.io/badge/focus-blue%20team%20%2B%20authorized%20red%20team-red)
![Data](https://img.shields.io/badge/demo%20data-sample%20only-lightgrey)
![License](https://img.shields.io/badge/license-TBD-informational)

[Watch the 3-minute walkthrough](#demo) · [The tools](#the-tools) · [Authorized use](#authorized-use) · [Roadmap](#roadmap)

</div>

---

## What is Pantheon?

Pantheon is a suite of six security tools I designed and built from scratch. Together they cover the full lifecycle of security work:

- **See** threats as they happen (Zeus)
- **Detect** and triage them in a SIEM (Crimson)
- **Test** your own environment within scope (Shiva and ATLAS)
- **Investigate** with forensically sound evidence handling (Karma)
- **Defend** the devices on your own network (Blaq Falcon)

Each tool has its own dark, analyst-first interface, built to make dense security data readable and quick to act on.

> All data shown in screenshots and demos is **sample data**. Sensitive values (IPs, hostnames, emails, MACs, tokens) are blurred in the demo videos.

---

## Demo

| | |
|---|---|
| 🎬 **Full walkthrough (3:00)** | `[ADD LINK: YouTube / LinkedIn / Loom]` |
| ⚡ **30-second overview** | `[ADD LINK]` |

<!-- Optional: drop a GIF here -->
<!-- ![Pantheon overview](docs/media/pantheon-overview.gif) -->

---

## The tools

| | Tool | Role | Status |
|---|---|---|---|
| ⚡ | [**ZEUS**](#-zeus--live-cyber-threat-map) | Live cyber threat map | Interactive front end · simulated feed |
| 🔴 | [**CRIMSON**](#-crimson--siem-console) | SIEM console | Interactive front end · sample data |
| 🔱 | [**SHIVA**](#-shiva--offensive-security-console) | Offensive security console | Interactive front end · sample data |
| 🌐 | [**ATLAS**](#-atlas--pentest-orchestration-framework) | Pentest orchestration framework | Python/FastAPI backend + web console |
| ⚖️ | [**KARMA**](#️-karma--digital-forensics-console) | Digital forensics console | Interactive front end · backend architecture designed |
| 🦅 | [**BLAQ FALCON**](#-blaq-falcon--network-monitor--device-remediation) | Network monitor & device remediation | Front end complete · live-scan backend in progress |

---

### ⚡ ZEUS: Live Cyber Threat Map

A rotating 3D globe that plots attacks in real time, with each event tagged by its MITRE ATT&CK technique.

**Features**
- Live 3D globe with Earth texture, a dots view and a flat world-map projection
- Live threat feed with source, target, attack type and ATT&CK technique ID
- Filter by attack vector (phishing, brute force, ransomware, DDoS, malware, exploit)
- Zoom controls, plus pause/resume to freeze the stream for analysis
- Click any target country to drill into its inbound attacks
- **Threat Pressure Index** with surge detection against each country's baseline
- Most-targeted countries, active campaigns and session counters

**Status:** runs on a simulated feed. Built to plug into real threat-intel sources.

---

### 🔴 CRIMSON: SIEM Console

A security operations console that monitors network traffic, applications, login attempts and indicators of compromise.

**Features**
- **Overview:** events, open alerts, failed logins and IOC matches, with switchable time ranges (24h / 7d / 30d)
- **Alert queue:** severity triage (critical / high / medium / low), search by rule, host, user or IP, and alerts mapped to MITRE ATT&CK tactics
- **Alert detail:** host, user, raw event, related activity and a step-by-step response playbook
- **Network traffic:** protocol mix, top ports and talkers, and suspicious-flow filters (beaconing, IOC contact, exfil volume, DNS tunneling)
- **Login attempts:** brute force, password spraying, impossible travel and MFA-fatigue detection
- **Applications:** app inventory and behavior monitoring
- **Threat intel & IOCs:** watchlist of IPs, domains, URLs and hashes, with instant lookup against it

---

### 🔱 SHIVA: Offensive Security Console

A personal Kali-style console for **authorized** engagements and testing of your own assets.

**Features**
- **Dashboard:** every engagement module in one place
- **Recon:** Nmap/Zenmap-style host discovery with ports, services, versions and OS fingerprints
- **Topology:** automatic map of hosts and links across the scoped subnet
- **Terminal:** built-in Linux command console with quick-command templates (nmap, whatweb, ffuf, tcpdump)
- **Findings:** issues scored by severity and CVSS, tracked from open to fixed, with report generation
- **Offline password recovery:** dictionary, mask/rules and incremental modes, for **your own** locked files and hashes only, behind an ownership confirmation

---

### 🌐 ATLAS: Pentest Orchestration Framework

ATLAS brings the industry-standard discovery and validation tools into a single console, inside defined scope and rules of engagement.

**Features**
- **Command deck:** engagement pipeline, exposure orbit of assets, and remediation flow
- **Discovery:** orchestrates **Nmap, masscan, OpenVAS/Greenbone, Nuclei and testssl.sh**, with quiet / balanced / thorough scan profiles
- **CVE intel:** matches detected service versions to known CVEs from **NVD**, with CVSS scores, affected hosts and evidence
- **Compliance:** CIS benchmark audits of your own hosts, pass/fail per control, with remediation guidance
- **Orchestration:** drives **Metasploit via its RPC API**, limited to check and auxiliary/scanner modules
- **Incognito mode:** masks sensitive data on screen before sharing or presenting
- Findings → remediation → retest workflow

**Design principle:** discovery and validation only. **There is no exploitation or weaponization stage, by design.**

**Stack:** Python · FastAPI backend · local web console

---

### ⚖️ KARMA: Digital Forensics Console

Case management built around evidence integrity, from acquisition to courtroom.

**Features**
- **Cases:** case records, collections, evidence register and custody activity
- **Acquire:** mobile devices, computers/endpoints (Windows, macOS, Linux) and cloud accounts. Supports logical, full file system and deleted-data recovery extraction. **Acquisition starts only with documented legal authorization.**
- **Integrity:** hashing of every acquired item, with write-blocking enforced
- **Analyze:** decoded chats, contacts, call logs and media, plus a unified timeline
- **AI-assisted leads:** AI surfaces leads, and an examiner verifies each against the source data before it counts
- **Evidence & custody:** unbroken chain of custody (every handoff timestamped, signed and hashed) and court-ready report generation

---

### 🦅 BLAQ FALCON: Network Monitor & Device Remediation

Discovers, risk-ranks and fixes every device on your **own** private network.

**Features**
- **Live discovery:** ARP sweep, SSDP/UPnP, mDNS, port probing and OUI vendor lookup
- **Device inventory:** TVs, cameras, smart speakers, IoT and computers, each with a risk level
- **Device detail:** findings, open ports, firmware status and patch options
- **Remediation:** queue cache clearing, refreshes and updates per device, with live progress
- **Offline Control:** take TVs, cameras and other devices offline, blocked at the router until manually reconnected

**Status:** front end complete. The live-scan backend is in progress. Remote actions are only available where a device exposes a control API. Everything else gets a guided manual protocol.

---

## Authorized use

Pantheon includes offensive and forensic capabilities, so it is built with guardrails:

- **Scope first:** ATLAS and Shiva only operate against targets defined in an authorized scope.
- **No weaponization:** ATLAS is limited to discovery, validation, check and scanner modules.
- **Ownership checks:** password recovery requires confirming you own the material.
- **Legal authority:** Karma acquisitions require documented legal authorization.
- **Own network only:** Blaq Falcon is built for networks you own or administer.

> ⚠️ **Only use these tools on systems you own or have explicit written permission to test.** Unauthorized scanning, access or data acquisition is illegal in most jurisdictions. The author is not responsible for misuse.

---

## Tech & design

- **Interfaces:** custom dark-mode UIs designed for analyst speed and readability
- **Visualization:** canvas-rendered 3D globe (Zeus), live charts, network topology maps
- **Backend (ATLAS):** Python, FastAPI, wrappers for Nmap / masscan / OpenVAS / Nuclei / testssl.sh, NVD CVE data, Metasploit RPC
- **Frameworks referenced:** MITRE ATT&CK, CVSS, CIS Benchmarks, NVD
- **Workflow:** designed and built with AI-assisted design and development, from first sketch to working build

<!-- Update this tree to match your actual repo layout -->
```
pantheon/
├── zeus/          # Live threat map
├── crimson/       # SIEM console
├── shiva/         # Offensive security console
├── atlas/         # Pentest orchestration (FastAPI backend + console)
├── karma/         # Digital forensics console
├── blaq-falcon/   # Network monitor & remediation
└── docs/          # Screenshots, media, architecture notes
```

---

## Getting started

```bash
git clone https://github.com/[YOUR-USERNAME]/pantheon.git
cd pantheon
```

<!-- Add per-tool setup steps here, e.g.: -->
<!--
### ATLAS
cd atlas
pip install -r requirements.txt
uvicorn main:app --host 127.0.0.1 --port 8000
-->

`[ADD SETUP STEPS FOR EACH TOOL]`

---

## Roadmap

- [ ] Zeus: connect live threat-intel feeds
- [ ] Crimson: ingest real log sources (syslog, Windows Event Log, firewall)
- [ ] Shiva: wire the terminal and recon modules to live tooling
- [ ] Karma: implement the case-scoped backend
- [ ] Blaq Falcon: finish the live-scan backend and router integration
- [ ] Single sign-on and a shared launcher across all six tools
- [ ] Exportable reports (PDF/CSV) across the suite

---

## Author

**SeMario Millage**
Security · AI Design · Front-End Development · AI DevOps

Open to **SOC, security analyst, audit and AI/front-end** roles.

- LinkedIn: `(https://www.linkedin.com/in/mrmillage/)`
- Email: 
---

## License

`[CHOOSE A LICENSE, e.g. MIT or Apache-2.0]`

<div align="center">
<sub>Zeus · Crimson · Shiva · Atlas · Karma · Blaq Falcon</sub>
</div>
