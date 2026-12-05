# Egyptian websites — live uptime

Checked 20–30 times a day by [`collect.yml`](../.github/workflows/collect.yml) using this project's own probe
(exponential-backoff retries before a site counts as down). **Up** = the server answered with a status below 500
within 15 s. Probes run from GitHub Actions runners (outside Egypt), so sites that block foreign traffic aren't listed.

_Last check: 2026-12-05T16:51:51Z_

|  | Site | Category | Today | 7 days | 30 days | p95 (7d) |
|---|---|---|---|---|---|---|
| 🟢 | Central Bank of Egypt | Banks | 100% | 100% | 100% | 695 ms |
| 🟢 | National Bank of Egypt | Banks | 100% | 100% | 100% | 1466 ms |
| 🟢 | Banque Misr | Banks | 100% | 98.80% | 98.51% | 3203 ms |
| 🟢 | CIB | Banks | 100% | 100% | 99.79% | 3361 ms |
| 🟢 | Fawry | Payments | 100% | 99.40% | 98.73% | 4208 ms |
| 🔴 | Digital Egypt | Government | 5.56% | 0.60% | 0.42% | 1314 ms |
| 🟢 | Egyptian Tax Authority | Government | 100% | 100% | 98.94% | 2582 ms |
| 🟢 | CAPMAS | Government | 22.22% | 67.47% | 88.53% | 3447 ms |
| 🟢 | Vodafone Egypt | Telecom | 100% | 100% | 99.58% | 2885 ms |
| 🟢 | Orange Egypt | Telecom | 100% | 100% | 100% | 3323 ms |
| 🟢 | e& Egypt | Telecom | 100% | 100% | 99.79% | 3193 ms |
| 🟢 | WE (Telecom Egypt) | Telecom | 100% | 100% | 100% | 5809 ms |
| 🟢 | EgyptAir | Travel | 100% | 100% | 100% | 3397 ms |
| 🟢 | Al-Ahram | News | 100% | 100% | 100% | 2904 ms |
| 🟢 | Youm7 | News | 100% | 100% | 100% | 3626 ms |
| 🟢 | Masrawy | News | 100% | 100% | 99.79% | 3212 ms |
| 🟢 | Cairo University | Education | 100% | 100% | 100% | 6654 ms |

## Recent incidents

| Site | Started (UTC) | Resolved (UTC) | Cause |
|---|---|---|---|
| Digital Egypt | 2026-12-05T12:06:28Z | ongoing | Connect Timeout Error (attempted address: digital.gov.eg:443, timeout: 10000ms) |
| CAPMAS | 2026-12-03T12:16:38Z | 2026-12-05T13:49:48Z | Connect Timeout Error (attempted address: www.capmas.gov.eg:443, timeout: 10000ms) |
| Fawry | 2026-12-02T14:06:49Z | 2026-12-02T15:02:43Z | Connect Timeout Error (attempted address: fawry.com:443, timeout: 10000ms) |
| Banque Misr | 2026-12-02T10:55:13Z | 2026-12-02T12:59:11Z | Connect Timeout Error (attempted address: www.banquemisr.com:443, timeout: 10000ms) |
| Digital Egypt | 2026-11-25T21:08:40Z | 2026-12-05T11:13:29Z | Connect Timeout Error (attempted address: digital.gov.eg:443, timeout: 10000ms) |
| Vodafone Egypt | 2026-11-25T20:54:25Z | 2026-11-25T21:08:40Z | Unexpected status 555 |
| Vodafone Egypt | 2026-11-23T13:04:30Z | 2026-11-23T22:45:45Z | Connect Timeout Error (attempted address: web.vodafone.com.eg:443, timeout: 10000ms) |
| Fawry | 2026-11-23T12:52:18Z | 2026-11-23T22:45:45Z | Timeout after 15000ms |
| Egyptian Tax Authority | 2026-11-22T17:09:35Z | 2026-11-22T17:48:57Z | Timeout after 15000ms |
| Egyptian Tax Authority | 2026-11-22T10:06:37Z | 2026-11-22T10:27:52Z | Connection reset |
| Banque Misr | 2026-11-22T10:06:37Z | 2026-11-22T10:18:05Z | TLS error: UNABLE_TO_GET_ISSUER_CERT_LOCALLY |
| Fawry | 2026-11-21T21:50:50Z | 2026-11-21T22:03:26Z | Timeout after 15000ms |
| Banque Misr | 2026-11-21T10:04:40Z | 2026-11-21T10:16:30Z | Connect Timeout Error (attempted address: www.banquemisr.com:443, timeout: 10000ms) |
| Banque Misr | 2026-11-21T09:19:43Z | 2026-11-21T09:42:15Z | Connect Timeout Error (attempted address: www.banquemisr.com:443, timeout: 10000ms) |
| Banque Misr | 2026-11-21T08:54:21Z | 2026-11-21T09:07:22Z | Connect Timeout Error (attempted address: www.banquemisr.com:443, timeout: 10000ms) |
