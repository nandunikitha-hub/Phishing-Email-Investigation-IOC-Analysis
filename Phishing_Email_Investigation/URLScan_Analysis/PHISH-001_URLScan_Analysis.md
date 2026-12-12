# PHISH-001 — URLScan Analysis Report

**Case ID:** PHISH-001  
**Tool:** URLScan.io  
**Analysis Date:** December 11, 2026

## 1. Submitted URL

The suspicious clickable URL extracted from the OKX-themed email was submitted to URLScan.io for analysis.

## 2. Scan Results

| Field | Result |
|---|---|
| Effective URL | `consent.google.com` |
| Main IP | `2a00:1450:4001:c13::8a` |
| Main domain | `consent.google.com` |
| IP addresses contacted | 3 |
| Countries involved | 2 |
| Domains contacted | 2 |
| HTTP transactions | 19 |
| URLScan verdict | No classification |
| Google Safe Browsing | No classification |

## 3. Observations

The submitted URL redirected to Google's consent page during the scan.

URLScan recorded network communication with three IP addresses across two countries and two domains.

The scan did not provide a malicious or benign classification.

## 4. Security Assessment

The redirect to Google's consent page does not establish that the original URL is legitimate or safe.

The original URL contains Cyrillic lookalike characters in the extension name, which is a suspicious characteristic requiring further investigation.

## 5. Conclusion

URLScan did not classify the submitted URL as malicious or benign. The observed redirect and network activity were documented as part of the investigation.

Further analysis is required before determining the reputation of the original URL.

## 6. Redirect Analysis

The URLScan Page URL History showed one HTTP redirect.

- **Original URL domain:** `chromewebstore.google.com`
- **HTTP status code:** 302
- **Redirect destination:** `consent.google.com`
- **Redirect type:** HTTP redirect
- **Effective URL:** Google consent page

### Observation

The submitted URL temporarily redirected the browser to Google's consent page during the URLScan analysis.

### Assessment

The redirect behavior was documented for investigation. The redirect alone does not establish whether the original URL is legitimate or malicious.

## 7. Outgoing Links Analysis

URLScan identified four outgoing links on the scanned page.

### Identified Domains

1. `accounts.google.com` — Google account sign-in.
2. `policies.google.com` — Google cookie policy.
3. `policies.google.com` — Google privacy policy.
4. `policies.google.com` — Google terms of service.

### Observations

- Four outgoing links were identified.
- All listed links point to Google-owned domains.
- No unfamiliar external domain was observed in the displayed results.
- The links appear consistent with the Google consent page.

### Security Assessment

The outgoing links observed in this scan do not show an obvious suspicious external destination.

However, these links belong to the page observed after redirection. They do not establish the safety of the original email URL.

## 8. Behaviour Analysis

### Observations

- URLScan identified 42 JavaScript window variables.
- The scanned page contained 3 cookies.
- The observed page was `consent.google.com`.
- Several JavaScript variables were associated with the page's consent interface.

### Security Assessment

The presence of JavaScript variables and cookies is not inherently malicious.

The available screenshot does not establish malicious JavaScript execution or harmful browser activity. Further inspection of the cookies and other behaviour details is required.

## 9. Cookie Analysis

URLScan identified three cookies on the scanned webpage.

| Cookie Name | Domain |
|---|---|
| `SOCS` | `.google.com` |
| `Secure-ENID` | `.google.com` |
| `OTZ` | `consent.google.com` |

### Observations

- Three cookies were identified.
- Two cookies were associated with `.google.com`.
- One cookie was associated with `consent.google.com`.
- Cookie values were not included in this report.

### Security Assessment

The presence of cookies is normal website behaviour and is not sufficient evidence of malicious activity.

No malicious activity can be confirmed from the cookie names alone.

## 10. Indicators Analysis

### 10.1 Domains Identified

URLScan identified five domains:

1. `chromewebstore.google.com`
2. `consent.google.com`
3. `fonts.gstatic.com`
4. `www.google.com`
5. `www.gstatic.com`

### 10.2 IP Addresses Identified

Four IP addresses were observed:

1. `142.251.127.94`
2. `142.251.156.119`
3. `2a00:1450:4001:c13::71`
4. `2a00:1450:4001:c13::8a`

### 10.3 Hash Indicators

The URLScan Indicators section displayed multiple 64-character hexadecimal hash values, apparently SHA-256 indicators.

### 10.4 Security Assessment

The listed domains and IP addresses were observed during the URLScan session.

The presence of domains, IP addresses, and hashes does not independently establish malicious activity.

These indicators should be correlated with additional threat intelligence and security analysis before assigning a malicious verdict.

## 11. DOM Analysis

**Tool:** URLScan.io

### Observation

The DOM section displayed the following warning:

> "You're not logged in!"

The actual Document Object Model (DOM) tree was not available in the displayed report.

### Security Assessment

The webpage structure could not be inspected using the available DOM report.

No conclusion about suspicious HTML elements or DOM-based malicious activity can be made from this result.
