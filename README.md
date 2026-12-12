# Phishing Email Investigation and IOC Analysis

## Project Overview

This project demonstrates a phishing email investigation workflow, including email header analysis, IOC extraction, reputation checks, URL analysis, attachment inspection, and MITRE ATT&CK mapping.

## Objectives

- Examine email sender details and headers.
- Identify suspicious Indicators of Compromise (IOCs).
- Analyse IP addresses, domains, and URLs using VirusTotal.
- Investigate URL behaviour using URLScan.
- Inspect email attachments and MIME structure.
- Map suspected phishing activity to MITRE ATT&CK.

## Tools Used

- Email client / Text Editor
- VirusTotal
- URLScan.io
- MITRE ATT&CK Framework
- GitHub

## Investigation Activities

1. Collected a phishing email sample in `.eml` format.
2. Analysed sender information and email headers.
3. Extracted suspicious IP addresses, domains, and URLs.
4. Checked IOC reputation using VirusTotal.
5. Analysed the submitted URL using URLScan.
6. Inspected the email MIME structure and attachment presence.
7. Mapped suspected activity to MITRE ATT&CK.
8. Prepared a final incident investigation report.

## Key Findings

- The sender domain did not match the displayed OKX Extension identity.
- No SPF or DMARC result was reported, and DKIM authentication failed.
- The email contained a URL with Cyrillic lookalike characters.
- VirusTotal reported no vendor detections for the analysed indicators at the time of analysis.
- URLScan observed a redirect from the submitted URL to a Google consent page.
- No separate email attachment was identified.
- No evidence of recipient interaction or confirmed compromise was established.

## MITRE ATT&CK Mapping

- **Technique:** T1566.002 – Spearphishing Link
- **Tactic:** Initial Access
- **Classification:** Suspected technique based on available email evidence.

## Project Structure

The repository contains investigation reports and supporting evidence organised into the following folders:

- `Email_Samples` – Original email sample.
- `Email_Header_Analysis` – Email header investigation.
- `IOC_Extraction` – Extracted indicators and VirusTotal results.
- `URLScan_Analysis` – URLScan investigation results.
- `Attachment_Analysis` – Attachment and MIME inspection.
- `MITRE_ATTACK_Mapping` – MITRE ATT&CK technique mapping.
- `Incident_Report` – Final incident investigation report.
- `Screenshots` – Supporting investigation screenshots.

## Disclaimer

This project is for educational and defensive cybersecurity purposes only. Suspicious URLs and indicators are documented for analysis and should not be opened directly. Reputation results reflect the time of analysis and do not establish that an indicator is safe or malicious.
