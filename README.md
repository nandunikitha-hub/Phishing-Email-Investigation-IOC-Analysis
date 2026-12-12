# Phishing Email Investigation and IOC Analysis

## Project Overview
This project demonstrates a phishing email investigation workflow, including email header analysis, IOC extraction, reputation checks, URL analysis, attachment inspection, and MITRE ATT&CK mapping.

## Objectives
- Examine email sender details and headers.
- Identify suspicious indicators of compromise (IOCs).
- Analyse IP addresses, domains, and URLs using VirusTotal.
- Investigate URL behaviour using URLScan.
- Inspect email attachments and MIME structure.
- Map suspected phishing activity to MITRE ATT&CK.

## Tools Used
- Email client / text editor
- VirusTotal
- URLScan
- MITRE ATT&CK Framework
- GitHub

## Investigation Activities
1. Collected a sample phishing email in `.eml` format.
2. Analysed sender information and email headers.
3. Extracted suspicious IP addresses, domains, and URLs.
4. Checked IOC reputation using VirusTotal.
5. Analysed the submitted URL using URLScan.
6. Inspected the email MIME structure and attachment presence.
7. Mapped suspected activity to MITRE ATT&CK.
8. Prepared a final incident investigation report.

## Key Findings
- The sender domain did not match the displayed OKX Extension identity.
- SPF and DMARC authentication results were absent, and DKIM failed.
- The email contained a URL with Cyrillic lookalike characters.
- VirusTotal reported no vendor detections for the analysed indicators at the time of analysis.
- URLScan observed a redirect from the submitted URL to a Google consent page.
- No separate email attachment was identified.
- No evidence of recipient interaction or confirmed compromise was established.

## MITRE ATT&CK Mapping
- T1566.002 – Spearphishing Link (suspected technique).

## Project Structure
Investigation evidence and reports are organised into folders covering email samples, header analysis, IOC extraction, VirusTotal, URLScan, attachment analysis, MITRE ATT&CK mapping, incident reporting, and screenshots.

## Disclaimer
This project is for educational and defensive cybersecurity purposes only. Suspicious URLs and indicators are documented for analysis and should not be opened directly. Reputation results reflect the time of analysis and do not establish that an indicator is safe or malicious.
