# PHISH-001 — IOC Extraction

## 1. Email Investigation Details

| Field | Details |
|---|---|
| Project | Phishing Email Investigation and IOC Analysis |
| Sample ID | PHISH-001 |
| Email Theme | OKX Web3 Extension |
| Investigation Stage | IOC Extraction |

## 2. Extracted Indicators of Compromise

### A. Sender Information

| Indicator Type | Value |
|---|---|
| Sender Email | `hpayMonitorPlatform@handpay.com.cn` |
| Sender Domain | `handpay.com.cn` |

### B. IP Addresses

| Indicator Type | Value |
|---|---|
| Connecting IP | `180.168.61.82` |
| Earlier Originating IP | `5.188.28.177` |

### C. Suspicious Domains

| Indicator Type | Value |
|---|---|
| Sender Domain | `handpay.com.cn` |
| DKIM Signing Domain | `dev.roombird.ru` |

### D. URLs

**URL 1 — List-Unsubscribe Header**

- **URL:** `https://chromewebstore.google.com/detail/%D0%BE%D0%BA%D1%85-w%D0%B0ll%D0%B5t-dashboard/inophbikolocpigmkhllfkdkiccjpggh`
- **Source:** List-Unsubscribe email header
- **Clicked:** No
- **Reputation:** Not checked
- **Classification:** Suspicious indicator

## 3. Initial IOC Assessment

The email contains multiple indicators requiring further investigation. The sender domain does not match the OKX display name, and the email authentication results include SPF None and DKIM Fail.

The identified IP addresses and domains are potential investigation indicators. Their malicious status has not yet been confirmed.

## 4. IOC Analysis Status

- **Sender information:** Extracted
- **IP addresses:** Extracted
- **Domains:** Extracted

### URL Extraction Summary

- **Total URLs identified in email headers:** 1
- **URL source:** List-Unsubscribe header
- **Email body:** Base64 encoded
- **Body URL extraction:** Completed — two URLs identified
- **Links opened:** No
- **Security precautions:** No links clicked and no extension installed.

## 5. IP Address Analysis

### IP Address 1 — VirusTotal Results

- **Indicator:** `180.168.61.82`
- **Detection Ratio:** 0/92
- **Security Vendor Detections:** None
- **ASN:** AS4812
- **ISP:** China Telecom (Group)
- **Network Range:** `180.168.0.0/13`
- **Reputation:** Not flagged by security vendors at the time
