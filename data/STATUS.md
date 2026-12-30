# Egyptian websites — live uptime

Checked 20–30 times a day by [`collect.yml`](../.github/workflows/collect.yml) using this project's own probe
(exponential-backoff retries before a site counts as down). **Up** = the server answered with a status below 500
within 15 s. Probes run from GitHub Actions runners (outside Egypt), so sites that block foreign traffic aren't listed.

_Last check: 2026-12-30T04:09:16Z_

|  | Site | Category | Today | 7 days | 30 days | p95 (7d) |
|---|---|---|---|---|---|---|
| 🟢 | Central Bank of Egypt | Banks | 100% | 100% | 100% | 795 ms |
| 🔴 | National Bank of Egypt | Banks | 0.00% | 75.47% | 91.05% | 10158 ms |
| 🟢 | Banque Misr | Banks | 75.00% | 99.37% | 99.59% | 2384 ms |
| 🟢 | CIB | Banks | 100% | 100% | 100% | 3042 ms |
| 🟢 | Fawry | Payments | 100% | 100% | 99.45% | 3273 ms |
| 🔴 | Digital Egypt | Government | 0.00% | 0.00% | 0.69% | — |
| 🟢 | Egyptian Tax Authority | Government | 100% | 99.37% | 99.45% | 2453 ms |
| 🟢 | CAPMAS | Government | 100% | 89.31% | 90.22% | 2863 ms |
| 🟢 | Vodafone Egypt | Telecom | 100% | 100% | 99.86% | 2646 ms |
| 🟢 | Orange Egypt | Telecom | 100% | 100% | 100% | 2805 ms |
| 🔴 | e& Egypt | Telecom | 0.00% | 89.31% | 97.66% | 3136 ms |
| 🟢 | WE (Telecom Egypt) | Telecom | 100% | 100% | 100% | 5789 ms |
| 🟢 | EgyptAir | Travel | 100% | 100% | 99.86% | 3196 ms |
| 🟢 | Al-Ahram | News | 100% | 100% | 100% | 2910 ms |
| 🟢 | Youm7 | News | 100% | 100% | 100% | 3368 ms |
| 🟢 | Masrawy | News | 100% | 100% | 100% | 3048 ms |
| 🟢 | Cairo University | Education | 100% | 100% | 99.04% | 3911 ms |

## Recent incidents

| Site | Started (UTC) | Resolved (UTC) | Cause |
|---|---|---|---|
| Banque Misr | 2026-12-30T02:42:35Z | 2026-12-30T04:09:16Z | Connect Timeout Error (attempted address: www.banquemisr.com:443, timeout: 10000ms) |
| CAPMAS | 2026-12-29T13:48:24Z | 2026-12-29T14:36:50Z | Connect Timeout Error (attempted address: www.capmas.gov.eg:443, timeout: 10000ms) |
| e& Egypt | 2026-12-29T13:29:26Z | ongoing | Connect Timeout Error (attempted address: www.etisalat.eg:443, timeout: 10000ms) |
| Egyptian Tax Authority | 2026-12-29T09:56:15Z | 2026-12-29T10:49:51Z | Timeout after 15000ms |
| National Bank of Egypt | 2026-12-28T19:36:25Z | ongoing | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-27T09:37:15Z | 2026-12-27T10:45:34Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| CAPMAS | 2026-12-25T08:23:41Z | 2026-12-25T21:26:32Z | Connect Timeout Error (attempted address: www.capmas.gov.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-24T04:16:53Z | 2026-12-24T04:50:58Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-23T10:09:55Z | 2026-12-23T14:01:49Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-22T21:20:49Z | 2026-12-22T22:45:52Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| Egyptian Tax Authority | 2026-12-21T03:35:19Z | 2026-12-21T04:46:34Z | Connect Timeout Error (attempted address: www.eta.gov.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-20T07:17:40Z | 2026-12-20T07:53:18Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-19T22:25:20Z | 2026-12-20T00:47:12Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-19T00:47:17Z | 2026-12-19T01:25:06Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| Cairo University | 2026-12-18T17:19:23Z | 2026-12-19T00:47:17Z | Connect Timeout Error (attempted address: cu.edu.eg:443, timeout: 10000ms) |
