# Egyptian websites — live uptime

Checked 20–30 times a day by [`collect.yml`](../.github/workflows/collect.yml) using this project's own probe
(exponential-backoff retries before a site counts as down). **Up** = the server answered with a status below 500
within 15 s. Probes run from GitHub Actions runners (outside Egypt), so sites that block foreign traffic aren't listed.

_Last check: 2026-12-12T18:04:42Z_

|  | Site | Category | Today | 7 days | 30 days | p95 (7d) |
|---|---|---|---|---|---|---|
| 🟢 | Central Bank of Egypt | Banks | 100% | 100% | 100% | 778 ms |
| 🟢 | National Bank of Egypt | Banks | 100% | 97.61% | 99.38% | 1284 ms |
| 🟢 | Banque Misr | Banks | 100% | 100% | 98.91% | 2474 ms |
| 🟢 | CIB | Banks | 100% | 100% | 99.84% | 3376 ms |
| 🟢 | Fawry | Payments | 94.12% | 98.80% | 98.76% | 3693 ms |
| 🟢 | Digital Egypt | Government | 5.88% | 1.20% | 0.62% | 1455 ms |
| 🟢 | Egyptian Tax Authority | Government | 100% | 100% | 99.22% | 2637 ms |
| 🟢 | CAPMAS | Government | 100% | 100% | 91.61% | 2867 ms |
| 🟢 | Vodafone Egypt | Telecom | 100% | 100% | 99.69% | 3047 ms |
| 🟢 | Orange Egypt | Telecom | 100% | 100% | 100% | 3365 ms |
| 🟢 | e& Egypt | Telecom | 100% | 100% | 99.84% | 3392 ms |
| 🟢 | WE (Telecom Egypt) | Telecom | 100% | 100% | 100% | 5782 ms |
| 🟢 | EgyptAir | Travel | 94.12% | 99.40% | 99.84% | 3451 ms |
| 🟢 | Al-Ahram | News | 100% | 100% | 100% | 3292 ms |
| 🟢 | Youm7 | News | 100% | 100% | 100% | 3695 ms |
| 🟢 | Masrawy | News | 100% | 100% | 99.84% | 3564 ms |
| 🟢 | Cairo University | Education | 100% | 100% | 100% | 4654 ms |

## Recent incidents

| Site | Started (UTC) | Resolved (UTC) | Cause |
|---|---|---|---|
| EgyptAir | 2026-12-12T11:32:57Z | 2026-12-12T12:45:00Z | Unexpected status 530 |
| Fawry | 2026-12-12T11:32:57Z | 2026-12-12T12:45:00Z | Timeout after 15000ms |
| Digital Egypt | 2026-12-11T20:09:03Z | 2026-12-12T18:04:42Z | Connect Timeout Error (attempted address: digital.gov.eg:443, timeout: 10000ms) |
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
