# PHISH-001 – Email Header Analysis

## 1. Case Details

| Field | Details |
|---|---|
| Case ID | PHISH-001 |
| Analysis Type | Phishing Email Header Analysis |
| Display Name | OKX Extension |
| Sender Email | hpayMonitorPlatform@handpay.com.cn |
| Sender Domain | handpay.com.cn |
| Subject | OKX Web3 Extension on Chrome Web Store |
| Email Date | 08 July 2026 |

## 2. Sender Analysis

- Display name: OKX Extension
- Actual sender: hpayMonitorPlatform@handpay.com.cn
- Sender domain: handpay.com.cn

**Observation:** The displayed sender identity and actual sender domain do not appear to match. This is a suspicious indicator that requires further investigation.

## 3. Email Authentication Analysis

| Authentication | Result | Observation |
|---|---|---|
| SPF | None | Sender domain did not designate permitted sender hosts. |
| DKIM | Fail | No key found for the signature. |
| DMARC | None | No DMARC result was available. |

The DKIM signing domain appeared as `http://dev.roombird.ru/`, which is unusual in the email authentication results.

## 4. IP Address Analysis

| IP Address | Header Observation |
|---|---|
| 180.168.61.82 | Connecting IP observed in the received headers. |
| 5.188.28.177 | Earlier originating IP identified in the headers. |

## 5. Additional Header Observations

- Microsoft Spam Confidence Level (SCL): 5.
- Email delivery location: Junk Email.
- `compauth=pass reason=105` was also present. This result was recorded but is not treated as proof that the email is legitimate.
- The email contained a List-Unsubscribe URL pointing to a Chrome Web Store address with Cyrillic lookalike characters.

## 6. Key Suspicious Indicators

1. The actual sender domain does not clearly match the displayed OKX Extension identity.
2. SPF authentication returned none.
3. DKIM authentication failed.
4. DMARC returned none.
5. The DKIM signing domain was unusual.
6. The email was delivered to the Junk Email folder.
7. The Chrome Web Store URL contained Cyrillic lookalike characters.

## 7. Assessment

The email contains multiple suspicious indicators, including inconsistent sender identity and failed or absent email authentication results.

These findings support treating the email as suspected phishing and warranting further investigation. Header analysis alone does not establish that the sender infrastructure or linked destination is malicious.

## 8. Conclusion

The email was identified as suspicious based on sender information, authentication results, routing details, and URL characteristics.

Further investigation was performed through IOC extraction, VirusTotal reputation checks, URLScan analysis, MIME inspection, and MITRE ATT&CK mapping.

**Investigation status:** Suspected phishing. No confirmed recipient interaction or compromise was established.
