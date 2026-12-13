# Egyptian websites — live uptime

Checked 20–30 times a day by [`collect.yml`](../.github/workflows/collect.yml) using this project's own probe
(exponential-backoff retries before a site counts as down). **Up** = the server answered with a status below 500
within 15 s. Probes run from GitHub Actions runners (outside Egypt), so sites that block foreign traffic aren't listed.

_Last check: 2026-12-13T19:24:09Z_

|  | Site | Category | Today | 7 days | 30 days | p95 (7d) |
|---|---|---|---|---|---|---|
| 🟢 | Central Bank of Egypt | Banks | 100% | 100% | 100% | 821 ms |
| 🟢 | National Bank of Egypt | Banks | 78.26% | 94.61% | 98.66% | 1225 ms |
| 🟢 | Banque Misr | Banks | 100% | 100% | 98.96% | 2544 ms |
| 🟢 | CIB | Banks | 100% | 100% | 99.85% | 3577 ms |
| 🟢 | Fawry | Payments | 95.65% | 98.20% | 98.66% | 3762 ms |
| 🔴 | Digital Egypt | Government | 0.00% | 1.20% | 0.60% | 1455 ms |
| 🟢 | Egyptian Tax Authority | Government | 95.65% | 99.40% | 99.11% | 2772 ms |
| 🟢 | CAPMAS | Government | 100% | 100% | 91.95% | 3132 ms |
| 🟢 | Vodafone Egypt | Telecom | 100% | 100% | 99.70% | 3047 ms |
| 🟢 | Orange Egypt | Telecom | 100% | 100% | 100% | 3393 ms |
| 🟢 | e& Egypt | Telecom | 100% | 100% | 99.85% | 3392 ms |
| 🟢 | WE (Telecom Egypt) | Telecom | 100% | 100% | 100% | 5798 ms |
| 🟢 | EgyptAir | Travel | 100% | 99.40% | 99.85% | 3539 ms |
| 🟢 | Al-Ahram | News | 100% | 100% | 100% | 3473 ms |
| 🟢 | Youm7 | News | 100% | 100% | 100% | 3986 ms |
| 🟢 | Masrawy | News | 100% | 100% | 99.85% | 3654 ms |
| 🟢 | Cairo University | Education | 100% | 100% | 100% | 4763 ms |

## Recent incidents

| Site | Started (UTC) | Resolved (UTC) | Cause |
|---|---|---|---|
| National Bank of Egypt | 2026-12-13T15:54:01Z | 2026-12-13T16:28:11Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| Fawry | 2026-12-13T11:46:51Z | 2026-12-13T12:23:11Z | Connect Timeout Error (attempted address: fawry.com:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-13T11:46:51Z | 2026-12-13T12:23:11Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| Egyptian Tax Authority | 2026-12-13T08:23:45Z | 2026-12-13T09:01:33Z | Connection reset |
| National Bank of Egypt | 2026-12-13T08:23:45Z | 2026-12-13T10:48:15Z | Connection reset |
| Digital Egypt | 2026-12-12T19:17:09Z | ongoing | Connect Timeout Error (attempted address: digital.gov.eg:443, timeout: 10000ms) |
| EgyptAir | 2026-12-12T11:32:57Z | 2026-12-12T12:45:00Z | Unexpected status 530 |
| Fawry | 2026-12-12T11:32:57Z | 2026-12-12T12:45:00Z | Timeout after 15000ms |
| Digital Egypt | 2026-12-11T20:09:03Z | 2026-12-12T18:04:42Z | Connect Timeout Error (attempted address: digital.gov.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-11T07:06:14Z | 2026-12-11T07:58:00Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-10T16:50:05Z | 2026-12-10T17:58:53Z | Connection reset |
| National Bank of Egypt | 2026-12-10T09:53:33Z | 2026-12-10T11:15:01Z | Connection reset |
| National Bank of Egypt | 2026-12-09T19:51:02Z | 2026-12-09T20:25:32Z | Connection reset |
| Fawry | 2026-12-08T17:11:02Z | 2026-12-08T17:45:47Z | Timeout after 15000ms |
| Digital Egypt | 2026-12-05T12:06:28Z | 2026-12-11T19:17:10Z | Connect Timeout Error (attempted address: digital.gov.eg:443, timeout: 10000ms) |
