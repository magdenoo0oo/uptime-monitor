# Egyptian websites — live uptime

Checked 20–30 times a day by [`collect.yml`](../.github/workflows/collect.yml) using this project's own probe
(exponential-backoff retries before a site counts as down). **Up** = the server answered with a status below 500
within 15 s. Probes run from GitHub Actions runners (outside Egypt), so sites that block foreign traffic aren't listed.

_Last check: 2026-12-20T19:21:41Z_

|  | Site | Category | Today | 7 days | 30 days | p95 (7d) |
|---|---|---|---|---|---|---|
| 🟢 | Central Bank of Egypt | Banks | 100% | 100% | 100% | 808 ms |
| 🟢 | National Bank of Egypt | Banks | 95.83% | 93.45% | 97.21% | 1693 ms |
| 🟢 | Banque Misr | Banks | 100% | 100% | 99.02% | 2822 ms |
| 🟢 | CIB | Banks | 100% | 100% | 100% | 3380 ms |
| 🟢 | Fawry | Payments | 100% | 100% | 99.02% | 3427 ms |
| 🔴 | Digital Egypt | Government | 0.00% | 1.19% | 0.84% | 2804 ms |
| 🟢 | Egyptian Tax Authority | Government | 100% | 99.41% | 99.02% | 2731 ms |
| 🟢 | CAPMAS | Government | 100% | 100% | 92.47% | 3223 ms |
| 🟢 | Vodafone Egypt | Telecom | 100% | 99.41% | 99.58% | 3041 ms |
| 🟢 | Orange Egypt | Telecom | 100% | 100% | 100% | 3676 ms |
| 🟢 | e& Egypt | Telecom | 100% | 100% | 100% | 3371 ms |
| 🟢 | WE (Telecom Egypt) | Telecom | 100% | 100% | 100% | 5819 ms |
| 🟢 | EgyptAir | Travel | 100% | 100% | 99.86% | 3182 ms |
| 🟢 | Al-Ahram | News | 100% | 100% | 100% | 3095 ms |
| 🟢 | Youm7 | News | 100% | 100% | 100% | 3524 ms |
| 🟢 | Masrawy | News | 100% | 100% | 100% | 3287 ms |
| 🟢 | Cairo University | Education | 100% | 95.83% | 99.02% | 4504 ms |

## Recent incidents

| Site | Started (UTC) | Resolved (UTC) | Cause |
|---|---|---|---|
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
| National Bank of Egypt | 2026-12-15T00:38:14Z | 2026-12-15T01:48:59Z | Connect Timeout Error (attempted address: www.nbe.com.eg:443, timeout: 10000ms) |
