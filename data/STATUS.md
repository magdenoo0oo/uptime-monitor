# Egyptian websites — live uptime

Checked 20–30 times a day by [`collect.yml`](../.github/workflows/collect.yml) using this project's own probe
(exponential-backoff retries before a site counts as down). **Up** = the server answered with a status below 500
within 15 s. Probes run from GitHub Actions runners (outside Egypt), so sites that block foreign traffic aren't listed.

_Last check: 2026-12-12T10:21:05Z_

|  | Site | Category | Today | 7 days | 30 days | p95 (7d) |
|---|---|---|---|---|---|---|
| 🟢 | Central Bank of Egypt | Banks | 100% | 100% | 100% | 778 ms |
| 🟢 | National Bank of Egypt | Banks | 100% | 97.50% | 99.37% | 1284 ms |
| 🟢 | Banque Misr | Banks | 100% | 100% | 98.90% | 2474 ms |
| 🟢 | CIB | Banks | 100% | 100% | 99.84% | 3376 ms |
| 🟢 | Fawry | Payments | 100% | 99.38% | 98.90% | 3762 ms |
| 🔴 | Digital Egypt | Government | 0.00% | 0.63% | 0.47% | 1455 ms |
| 🟢 | Egyptian Tax Authority | Government | 100% | 100% | 99.22% | 2433 ms |
| 🟢 | CAPMAS | Government | 100% | 100% | 91.52% | 2843 ms |
| 🟢 | Vodafone Egypt | Telecom | 100% | 100% | 99.69% | 2914 ms |
| 🟢 | Orange Egypt | Telecom | 100% | 100% | 100% | 3365 ms |
| 🟢 | e& Egypt | Telecom | 100% | 100% | 99.84% | 3346 ms |
| 🟢 | WE (Telecom Egypt) | Telecom | 100% | 100% | 100% | 5778 ms |
| 🟢 | EgyptAir | Travel | 100% | 100% | 100% | 3448 ms |
| 🟢 | Al-Ahram | News | 100% | 100% | 100% | 2991 ms |
| 🟢 | Youm7 | News | 100% | 100% | 100% | 3547 ms |
| 🟢 | Masrawy | News | 100% | 100% | 99.84% | 3294 ms |
| 🟢 | Cairo University | Education | 100% | 100% | 100% | 4654 ms |

## Recent incidents

| Site | Started (UTC) | Resolved (UTC) | Cause |
|---|---|---|---|
| Digital Egypt | 2026-12-11T20:09:03Z | ongoing | Connect Timeout Error (attempted address: digital.gov.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-11T07:06:14Z | 2026-12-11T07:58:00Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-10T16:50:05Z | 2026-12-10T17:58:53Z | Connection reset |
| National Bank of Egypt | 2026-12-10T09:53:33Z | 2026-12-10T11:15:01Z | Connection reset |
| National Bank of Egypt | 2026-12-09T19:51:02Z | 2026-12-09T20:25:32Z | Connection reset |
| Fawry | 2026-12-08T17:11:02Z | 2026-12-08T17:45:47Z | Timeout after 15000ms |
| Digital Egypt | 2026-12-05T12:06:28Z | 2026-12-11T19:17:10Z | Connect Timeout Error (attempted address: digital.gov.eg:443, timeout: 10000ms) |
| CAPMAS | 2026-12-03T12:16:38Z | 2026-12-05T13:49:48Z | Connect Timeout Error (attempted address: www.capmas.gov.eg:443, timeout: 10000ms) |
| Fawry | 2026-12-02T14:06:49Z | 2026-12-02T15:02:43Z | Connect Timeout Error (attempted address: fawry.com:443, timeout: 10000ms) |
| Banque Misr | 2026-12-02T10:55:13Z | 2026-12-02T12:59:11Z | Connect Timeout Error (attempted address: www.banquemisr.com:443, timeout: 10000ms) |
| Digital Egypt | 2026-11-25T21:08:40Z | 2026-12-05T11:13:29Z | Connect Timeout Error (attempted address: digital.gov.eg:443, timeout: 10000ms) |
| Vodafone Egypt | 2026-11-25T20:54:25Z | 2026-11-25T21:08:40Z | Unexpected status 555 |
| Vodafone Egypt | 2026-11-23T13:04:30Z | 2026-11-23T22:45:45Z | Connect Timeout Error (attempted address: web.vodafone.com.eg:443, timeout: 10000ms) |
| Fawry | 2026-11-23T12:52:18Z | 2026-11-23T22:45:45Z | Timeout after 15000ms |
| Egyptian Tax Authority | 2026-11-22T17:09:35Z | 2026-11-22T17:48:57Z | Timeout after 15000ms |
