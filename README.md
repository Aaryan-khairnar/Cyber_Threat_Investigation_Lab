# Cyber Threat Investigation Lab

A collection of hands-on malware investigations, threat intelligence research, and digital forensic analyses.

This repository documents my investigations into malicious software, suspicious activity, and security incidents through practical analysis and evidence-based investigation.

The objective is to understand how threats operate, identify their indicators and behaviours, reconstruct activity from forensic artefacts, and translate technical findings into actionable security insights.

## Areas of Focus

The investigations in this repository cover different aspects of defensive security and threat research:

- **Malware Analysis:** Static and dynamic analysis, executable inspection, behavioural analysis, and reverse engineering.
- **Security Operations (SOC):** Suspicious process investigation, endpoint telemetry analysis, network activity investigation, and IOC identification.
- **Incident Response (L2):** Incident reconstruction, evidence correlation, persistence investigation, impact assessment, and investigation reporting.
- **Threat Intelligence:** Malware profiling, infrastructure analysis, IOC enrichment, adversary behaviour, and MITRE ATT&CK mapping.
- **Digital Forensics (DFIR):** Filesystem analysis, registry forensics, memory acquisition, process analysis, and forensic evidence preservation.
- **Detection and Threat Hunting:** Identifying observable behaviours, investigating attack techniques, and deriving opportunities for detection and monitoring.

## Investigations

| # | Investigation | Category | Areas Covered |
|---|---|---|---|
| 01 | [Jigsaw Ransomware Investigation](https://github.com/Aaryan-khairnar/Jigsaw_ransomware_investigation) | Ransomware Analysis | Static and dynamic analysis, DFIR, memory forensics, IOC extraction, ATT&CK mapping |

More investigations will be added as research and analysis progresses.

## Investigation Methodology

Each investigation follows an evidence-driven approach where applicable. The exact methodology depends on the malware, available artefacts, and investigation objectives.

Typical investigation stages include:

1. **Sample Identification and Triage**
   - File identification, hashes, metadata, and executable characteristics.
   - Initial assessment of the sample and available intelligence.

2. **Static Analysis**
   - String extraction and inspection of executable properties.
   - Identification of suspicious APIs, libraries, embedded resources, and potential capabilities.
   - Code inspection and reverse engineering where applicable.

3. **Controlled Dynamic Analysis**
   - Execution in an isolated analysis environment.
   - Monitoring process creation, filesystem changes, registry modifications, and network activity.
   - Recording observable malware behaviour.

4. **Forensic Evidence Collection**
   - Acquisition of relevant disk, registry, process, network, and memory artefacts.
   - Evidence hashing and integrity verification.
   - Preservation of baseline and post-execution evidence where applicable.

5. **Behavioural Investigation**
   - Reconstruction of execution flow and persistence mechanisms.
   - Correlation of endpoint and network observations.
   - Identification of affected files, systems, and potential impact.

6. **Threat Intelligence and IOC Analysis**
   - Extraction and documentation of indicators of compromise.
   - Analysis of domains, IP addresses, file hashes, paths, and other relevant indicators.
   - MITRE ATT&CK technique mapping.
   - Enrichment using external threat intelligence sources where appropriate.

7. **Findings and Reporting**
   - Investigation timeline and technical findings.
   - Evidence-backed conclusions and confidence levels.
   - Detection opportunities, investigation recommendations, and mitigation considerations.

## Tools and Technologies

Tools used across investigations may include:

| Category | Tools |
|---|---|
| Static Analysis | file, strings, xxd, PE analysis tools, ILSpy |
| Dynamic Analysis | Windows Sandbox / isolated VMs, FakeNet-NG |
| Memory Forensics | Volatility 3, WinPmem |
| Digital Forensics | PowerShell, Registry analysis tools, filesystem metadata analysis |
| Network Analysis | Wireshark, tcpdump, FakeNet-NG |
| Threat Intelligence | VirusTotal, MITRE ATT&CK, OSINT sources |
| Scripting and Automation | Python, Bash, PowerShell |

The tools listed are not necessarily used in every investigation.

## Investigation Principles

- **Evidence over assumptions:** Findings are supported by collected artefacts and reproducible observations wherever possible.
- **Clear confidence levels:** Confirmed behaviours are distinguished from static indications, hypotheses, and unverified findings.
- **Evidence integrity:** Relevant evidence is hashed and its integrity verified during acquisition and transfer.
- **Safe analysis:** Malware execution is restricted to controlled and isolated environments.
- **Reproducibility:** Commands, scripts, tools, and relevant investigation procedures are documented wherever practical.
- **Actionable reporting:** Technical findings are connected to security operations, incident response, threat intelligence, and detection opportunities.

## Safety Disclaimer

This repository is intended for educational, defensive security research and malware analysis.

Some investigations may involve real malware samples, malicious files, memory dumps, and other potentially harmful artefacts.

All malware execution is performed in controlled analysis environments. Never execute samples on personal, production, or otherwise sensitive systems.

Do not download or execute potentially malicious artefacts unless you understand the risks and have appropriate isolation in place.

## Purpose

This repository serves as an ongoing record of practical security investigations and research, with an emphasis on understanding malicious behaviour, investigating security incidents, extracting actionable intelligence, and developing defensive security capabilities.

**Each investigation is an opportunity to move beyond identifying that something is malicious and understand what happened, how it happened, what evidence supports it, and how defenders can detect and respond to it.**
