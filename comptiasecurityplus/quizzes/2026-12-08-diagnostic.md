# Diagnostic — 8 Dec 2026

20 original questions across all 5 domains, taken before studying.

**Score: 9 / 20 (45%)**

| Domain | Score | Questions |
|---|---|---|
| 1. General Security Concepts | 1 / 3 | Q1–3 |
| 2. Threats, Vulnerabilities and Mitigations | 2 / 4 | Q4–7 |
| 3. Security Architecture | 2 / 4 | Q8–11 |
| 4. Security Operations | 3 / 5 | Q12–16 |
| 5. Security Program Management and Oversight | 1 / 4 | Q17–20 |

## Answers

| # | Obj | Topic | Mine | Correct | Result |
|---|---|---|---|---|---|
| 1 | 1.1 | Control type: isolating an unpatchable SCADA system | A | B Compensating | ✗ |
| 2 | 1.4 | Storing passwords: salt and key stretching | C | C | ✓ |
| 3 | 1.4 | Real-time revocation check: OCSP | Not sure | B OCSP | ? |
| 4 | 2.2 | Wire request from the CEO's real hijacked mailbox | No clue | B BEC | ? |
| 5 | 2.3 | `' OR '1'='1' --` in a URL | B | B SQL injection | ✓ |
| 6 | 2.4 | Script that triggers when the admin's account is deleted | C | C Logic bomb | ✓ |
| 7 | 2.4 | One password against 300 accounts | A | B Password spraying | ✗ |
| 8 | 3.1 | Patching the OS on IaaS VMs | B | B Customer | ✓ |
| 9 | 3.2 | Inline IPS: no traffic uninspected | Not sure | B Fail-closed | ? |
| 10 | 3.3 | Replacing card numbers with random values | B | B Tokenization | ✓ |
| 11 | 3.4 | Max 1 hour of data loss | A | B RPO | ✗ |
| 12 | 4.6 | Which option is real MFA | C | C | ✓ |
| 13 | 4.8 | Ransomware spreading: next step | B (hesitated vs A) | B Isolate | ✓ |
| 14 | 4.8 | Order of volatility: collect first | C | B RAM | ✗ |
| 15 | 4.5 | Reject spoofed mail and send reports | Not sure | C DMARC | ? |
| 16 | 4.5 | Reading firewall rules (first match) | B | B | ✓ |
| 17 | 5.2 | Buying cyber insurance | A | C Transference | ✗ |
| 18 | 5.2 | ALE calculation | A (that's the SLE) | B BHD 25,000 | ✗ |
| 19 | 5.5 | Testers given no information | C | C Unknown environment | ✓ |
| 20 | 5.1 | Payroll company acting on the hospital's instructions | Not sure | C Data processor | ? |

## Takeaways
- **Strong:** topics I've touched in development or projects, such as password storage, SQL injection, tokenization, MFA, cloud shared responsibility and reading firewall rules.
- **Weak:** CompTIA-specific terminology and frameworks, such as control types, PKI revocation, social engineering names, password attack names, fail modes, RPO/RTO, order of volatility, email authentication, risk responses and risk formulas.
- Most misses were "I don't know the term", not "I misunderstood the concept". Flashcards fix the first kind quickly.
