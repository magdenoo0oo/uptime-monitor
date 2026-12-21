# Egyptian websites — live uptime

Checked 20–30 times a day by [`collect.yml`](../.github/workflows/collect.yml) using this project's own probe
(exponential-backoff retries before a site counts as down). **Up** = the server answered with a status below 500
within 15 s. Probes run from GitHub Actions runners (outside Egypt), so sites that block foreign traffic aren't listed.

_Last check: 2026-12-21T12:00:50Z_

|  | Site | Category | Today | 7 days | 30 days | p95 (7d) |
|---|---|---|---|---|---|---|
| 🟢 | Central Bank of Egypt | Banks | 100% | 100% | 100% | 747 ms |
| 🟢 | National Bank of Egypt | Banks | 100% | 92.95% | 97.19% | 1708 ms |
| 🟢 | Banque Misr | Banks | 100% | 100% | 99.58% | 2822 ms |
| 🟢 | CIB | Banks | 100% | 100% | 100% | 3360 ms |
| 🟢 | Fawry | Payments | 100% | 100% | 99.16% | 3427 ms |
| 🔴 | Digital Egypt | Government | 0.00% | 1.28% | 0.84% | 2804 ms |
| 🟢 | Egyptian Tax Authority | Government | 92.31% | 98.72% | 98.88% | 2731 ms |
| 🟢 | CAPMAS | Government | 100% | 100% | 92.41% | 3732 ms |
| 🟢 | Vodafone Egypt | Telecom | 100% | 99.36% | 99.58% | 3041 ms |
| 🟢 | Orange Egypt | Telecom | 100% | 100% | 100% | 3777 ms |
| 🟢 | e& Egypt | Telecom | 100% | 100% | 100% | 3300 ms |
| 🟢 | WE (Telecom Egypt) | Telecom | 100% | 100% | 100% | 5812 ms |
| 🟢 | EgyptAir | Travel | 100% | 100% | 99.86% | 3175 ms |
| 🟢 | Al-Ahram | News | 100% | 100% | 100% | 3106 ms |
| 🟢 | Youm7 | News | 100% | 100% | 100% | 3485 ms |
| 🟢 | Masrawy | News | 100% | 100% | 100% | 3345 ms |
| 🟢 | Cairo University | Education | 100% | 95.51% | 99.02% | 4328 ms |

## Recent incidents

| Site | Started (UTC) | Resolved (UTC) | Cause |
|---|---|---|---|
| Egyptian Tax Authority | 2026-12-21T03:35:19Z | 2026-12-21T04:46:34Z | Connect Timeout Error (attempted address: www.eta.gov.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-20T07:17:40Z | 2026-12-20T07:53:18Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-19T22:25:20Z | 2026-12-20T00:47:12Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-19T00:47:17Z | 2026-12-19T01:25:06Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| Cairo University | 2026-12-18T17:19:23Z | 2026-12-19T00:47:17Z | Connect Timeout Error (attempted address: cu.edu.eg:443, timeout: 10000ms) |
| Digital Egypt | 2026-12-17T14:51:22Z | ongoing | Connect Timeout Error (attempted address: digital.gov.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-16T21:28:42Z | 2026-12-16T22:22:50Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-16T16:22:03Z | 2026-12-16T17:18:03Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-16T11:16:42Z | 2026-12-16T13:03:10Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| Digital Egypt | 2026-12-16T10:23:39Z | 2026-12-17T13:40:41Z | Connect Timeout Error (attempted address: digital.gov.eg:443, timeout: 10000ms) |
| Vodafone Egypt | 2026-12-16T08:48:27Z | 2026-12-16T10:23:39Z | Unexpected status 555 |
| National Bank of Egypt | 2026-12-16T05:15:23Z | 2026-12-16T06:08:18Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| National Bank of Egypt | 2026-12-16T00:32:32Z | 2026-12-16T01:40:00Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
| Egyptian Tax Authority | 2026-12-15T20:23:05Z | 2026-12-15T21:37:18Z | C0CC09A2437F0000:error:0A000410:SSL routines:ssl3_read_bytes:ssl/tls alert handshake failure:../deps/openssl/openssl/ssl/record/rec_layer_s3.c:918:SSL alert number 40
 |
| National Bank of Egypt | 2026-12-15T11:00:48Z | 2026-12-15T11:53:40Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
