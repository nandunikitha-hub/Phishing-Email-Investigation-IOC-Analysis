# PHISHING EMAIL INVESTIGATION AND IOC ANALYSIS

## 1. Incident Information

- **Case ID:** PHISH-001
- **Incident Type:** Suspected Phishing Email
- **Email Theme:** OKX Web3 Extension
- **Analysis Date:** December 11, 2026
- **Analyst:** SOC Analyst
- **Status:** Investigation Completed

## 2. Executive Summary

A suspicious email promoting an OKX Web3 browser extension was investigated.

The investigation included email header analysis, IOC extraction, VirusTotal reputation checks, URLScan analysis, attachment inspection, and MITRE ATT&CK mapping.

Several suspicious characteristics were identified, including unusual sender information, failed DKIM authentication, missing SPF and DMARC results, and Cyrillic lookalike characters in the clickable URL.

No confirmed account compromise or successful execution was established during this investigation.

## 3. Email Header Analysis

- **Display Name:** OKX Extension
- **Sender Address:** hpayMonitorPlatform@handpay.com.cn
- **Sender Domain:** handpay.com.cn
- **Connecting IP:** 180.168.61.82
- **Earlier Originating IP:** 5.188.28.177

### Email Authentication Findings

| Check | Result |
|---|---|
| SPF | No result reported |
| DKIM | Fail |
| DMARC | No result reported |
| Microsoft SCL | 5 |
| Email Delivery | Junk Email |

The DKIM signature contained the signing domain `dev.roombird.ru`.

These authentication findings require investigation and do not independently prove malicious activity.

## 4. IOC Extraction

### IP Addresses

- `180.168.61.82`
- `5.188.28.177`

### Domains

- `handpay.com.cn`
- `dev.roombird.ru`

### URLs

The email contained a clickable Chrome Web Store URL with Cyrillic lookalike characters in the extension name.

An additional Chrome Web Store URL was found in a JavaScript console log message. It was not identified as a clickable email-body link.

## 5. VirusTotal Analysis

| Indicator | Detection |
|---|---:|
| `180.168.61.82` | 0/92 |
| `5.188.28.177` | 0/92 |
| `handpay.com.cn` | 0/92 |
| `dev.roombird.ru` | 0/92 |
| Header URL | 0/93 |
| Clickable body URL | 0/93 |

### Additional Observations

- VirusTotal showed a community message indicating that at least 10 detected files communicated with `handpay.com.cn`.
- The clickable URL contained Cyrillic lookalike characters.
- The URL reports showed HTTP status 200.
- No vendors flagged the listed indicators at the time of the checks.

**Note:** A 0/x detection result does not establish that an indicator is safe.

## 6. Attachment Analysis

The email MIME structure was inspected.

- `text/plain` part identified.
- `text/html` part identified.
- Both parts used Base64 encoding.
- No separate file attachment was identified.

The two MIME parts represented alternative formats of the email body.

## 7. URLScan Analysis

The clickable email-body URL was submitted to URLScan.io.

### Scan Findings

| Attribute | Result |
|---|---|
| Submitted URL domain | `chromewebstore.google.com` |
| Effective URL domain | `consent.google.com` |
| HTTP redirect status | 302 |
| HTTP transactions | 19 |
| IP addresses contacted | 3 |
| Countries involved | 2 |
| Domains contacted | 2 |
| URLScan verdict | No classification |

### Outgoing Links

Four outgoing links were identified:

- `accounts.google.com`
- `policies.google.com` – Cookies
- `policies.google.com` – Privacy
- `policies.google.com` – Terms

### Behaviour Analysis

- 42 JavaScript window variables identified.
- 3 cookies identified.
- Cookie names: `SOCS`, `Secure-ENID`, `OTZ`.
- No malicious behaviour was established from these observations.

### Indicators

The URLScan Indicators section displayed five domains, four IP addresses, and multiple hexadecimal hash values.

### DOM Analysis

The DOM report displayed a login warning. The actual DOM tree was unavailable for inspection.

### Content Analysis

The Content tab was not inspected. No conclusion was drawn about the captured page's complete HTML content.

## 8. MITRE ATT&CK Mapping

- **Technique:** T1566.002 – Spearphishing Link
- **Tactic:** Initial Access

The email
