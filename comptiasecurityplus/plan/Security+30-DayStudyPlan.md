# Security+ 30-Day Study Plan

Dec 8, 2026&#32;

## Exam version and target date

This plan targets **SY0-701**. It runs 23 study days, Sunday to Thursday, with Friday and Saturday off. The exam is booked for **Sunday 10 January 2027 or later**. SY0-801 launched on 17 November 2026, but SY0-701 stays bookable in English until 11 June 2027 and earns the same Security+ certification. SY0-701 has three years of mature books, videos and practice exams; SY0-801 material is still thin.

| Exam fact | SY0-701 |
| --- | --- |
| Questions | Up to 90, multiple choice + performance-based (PBQs) |
| Time | 90 minutes |
| Passing score | 750 on a 100–900 scale |
| Valid for | 3 years from your test date |

| Domain | Weight | Week |
| --- | --- | --- |
| 1. General Security Concepts | 12% | 1 |
| 2. Threats, Vulnerabilities and Mitigations | 22% | 2 |
| 3. Security Architecture | 18% | 3 |
| 4. Security Operations | 28% | 3–4 |
| 5. Security Program Management and Oversight | 20% | 4–5 |

Book the exam on day 1 for Sunday 10 January or the first slot after it. A fixed date keeps the plan honest, and Pearson VUE slots near the holidays fill up. If your slot is later than 10 January, use the extra days for more practice exams.

## Daily routine

Plan on **3–3.5 hours per study day**, about 75 hours in total across 23 weekdays. Your degree covers much of Domains 2–4, so spend any time you save on the weak spots your practice scores show.

1. **Learn (60–90 min):** watch the videos or read the chapter for the day's objectives.
2. **Write (20 min):** make your own one-page notes or flashcards, in your own words.
3. **Test (30–45 min):** 20–30 practice questions on today's topics. For every miss, write down why the right answer is right.
4. **Recall (10 min, next morning):** go through yesterday's flashcards before starting new material.

Rules that keep the plan on track:

- Friday and Saturday are off. If you fall behind, catch up on Thursday evening rather than the weekend.
- Read every question for its keyword: BEST, FIRST, MOST likely. Security+ often has two correct answers and one best answer.
- From week 3, do at least one PBQ (drag-and-drop, log or firewall-rule task) every day.

## Week 1 (Tue 8 – Thu 10 Dec): Domain 1

| Day | Date | Objectives | Focus |
| --- | --- | --- | --- |
| 1 | Tue 8 Dec | Setup, 1.1, 1.2 | Download the objectives PDF, book the exam, 30-question baseline test. Control categories and types. CIA, non-repudiation, AAA, gap analysis, zero trust, physical security, deception (honeypots, honeytokens) |
| 2 | Wed 9 Dec | 1.3, 1.4 part 1 | Change management (approval, backout plans, maintenance windows). Symmetric vs asymmetric, hashing, salting, key stretching |
| 3 | Thu 10 Dec | 1.4 part 2 | PKI, certificates (CA, CRL, OCSP, wildcard, self-signed), digital signatures, key exchange, TPM, HSM, secure enclave, blockchain, obfuscation. 30-question Domain 1 quiz |

## Week 2 (Sun 13 – Thu 17 Dec): Domain 2

| Day | Date | Objectives | Focus |
| --- | --- | --- | --- |
| 4 | Sun 13 Dec | 2.1, 2.2 | Threat actors and motivations. Threat vectors: phishing, vishing, smishing, pretexting, BEC, typosquatting, watering hole, supply chain |
| 5 | Mon 14 Dec | 2.3 | Vulnerability types: memory injection, buffer overflow, race conditions (TOCTOU), SQLi, XSS, misconfiguration, zero-day, virtualization, mobile (sideloading, jailbreaking) |
| 6 | Tue 15 Dec | 2.4 part 1 | Malware (ransomware, trojan, worm, spyware, rootkit, logic bomb, keylogger), physical attacks (brute force, RFID cloning), network attacks (DDoS, DNS, on-path, credential replay) |
| 7 | Wed 16 Dec | 2.4 part 2, 2.5 | Application, cryptographic and password attacks, indicators of compromise. Mitigations: segmentation, access control, allow lists, isolation, patching, encryption, monitoring, least privilege, hardening |
| 8 | Thu 17 Dec | Review | Redo all missed questions. 50-question quiz on Domains 1–2. Target 75%+ |

## Week 3 (Sun 20 – Thu 24 Dec): Domain 3, start of Domain 4

| Day | Date | Objectives | Focus |
| --- | --- | --- | --- |
| 9 | Sun 20 Dec | 3.1 | Cloud responsibility matrix, IaC, serverless, microservices, SDN, containers, virtualisation, IoT, ICS/SCADA, RTOS, embedded systems |
| 10 | Mon 21 Dec | 3.2 | Device placement, security zones, fail-open vs fail-closed, jump server, proxy, IPS/IDS, load balancer, firewall types (WAF, UTM, NGFW), VPN, IPSec, TLS, SD-WAN, SASE, 802.1X/EAP |
| 11 | Tue 22 Dec | 3.3, 3.4 | Data types, classification, states, sovereignty, masking, tokenisation. Resilience: HA, hot/warm/cold sites, backups, replication, UPS, RPO, RTO. 30-question Domain 3 quiz |
| 12 | Wed 23 Dec | 4.1 | Secure baselines and hardening, wireless (WPA3, RADIUS, site surveys), MDM and BYOD/COPE/CYOD, app security (input validation, code signing, sandboxing) |
| 13 | Thu 24 Dec | 4.2, 4.3 | Asset management (inventory, sanitisation, destruction). Vulnerability management: scanning, SAST/DAST, threat feeds, CVSS, CVE, false positives vs negatives, remediation |

## Week 4 (Sun 27 – Thu 31 Dec): rest of Domain 4, start of Domain 5

Domain 4 is 28% of the exam and most PBQs come from it.

| Day | Date | Objectives | Focus |
| --- | --- | --- | --- |
| 14 | Sun 27 Dec | 4.4, 4.5 | SIEM, log aggregation, alert tuning, SCAP, NetFlow, DLP. Firewall rules and ports, web and DNS filtering, email security (SPF, DKIM, DMARC), FIM, EDR/XDR |
| 15 | Mon 28 Dec | 4.6 | Provisioning, SSO, LDAP, OAuth, SAML, federation, access control models (MAC, DAC, RBAC, ABAC, rule-based), MFA, passwordless, PAM |
| 16 | Tue 29 Dec | 4.7, 4.8 | Automation and orchestration. Incident response steps, tabletop vs simulation, root cause analysis, threat hunting, forensics (legal hold, chain of custody, order of volatility) |
| 17 | Wed 30 Dec | 4.9 + PBQs | Data sources: firewall, endpoint, OS, IPS/IDS and network logs, packet captures, scans, dashboards. Practise log reading and firewall rules. 50-question Domain 4 quiz |
| 18 | Thu 31 Dec | 5.1, 5.2 | Governance documents and roles (owner, controller, processor, custodian). Risk register, appetite and tolerance, risk responses, BIA, SLE, ALE, ARO, MTTR, MTBF |

## Week 5 (Sun 3 – Thu 7 Jan): finish Domain 5, full practice exams

Goal: three timed full-length practice exams at **85% or higher**. If exam 3 is under 80%, move the exam back a week.

| Day | Date | Objectives | Focus |
| --- | --- | --- | --- |
| 19 | Sun 3 Jan | 5.3–5.6 | Vendor assessment and agreements (SLA, MOU, MSA, NDA, SOW), compliance and privacy, audits, penetration testing (known, partially known, unknown environment), security awareness |
| 20 | Mon 4 Jan | Practice exam 1 | Full 90-minute timed exam, then review every miss and every lucky guess |
| 21 | Tue 5 Jan | Practice exam 2 | Re-study your two weakest domains first, then a full timed exam and review |
| 22 | Wed 6 Jan | Weak spots + PBQs | Fix remaining gaps, 5 PBQs |
| 23 | Thu 7 Jan | Practice exam 3 | Full timed exam and review. Go/no-go decision |
| — | Fri 8 – Sat 9 Jan | Off | Rest. At most a short look at the must-memorise lists on Saturday evening |
| Exam | Sun 10 Jan | **Exam** | Arrive 30 min early with ID. Skip PBQs at first, answer the multiple choice, then return to PBQs with the time left |

## Resources

Use one video course, one book and one practice-exam set. More resources than that spread your time too thin.

| Resource | Use it for | Cost |
| --- | --- | --- |
| CompTIA SY0-701 exam objectives (PDF from comptia.org) | Your checklist. Tick off every line | Free |
| Professor Messer SY0-701 videos (professormesser.com) | Daily "Learn" block | Free |
| Darril Gibson, *Get Certified Get Ahead SY0-701* | Reading and end-of-chapter questions | Book |
| Jason Dion SY0-701 practice exams (Udemy) | Full timed practice exams in week 4 | Paid |
| Anki or Quizlet | Your own flashcards | Free |

## Must-memorise lists

**Risk formulas**

- SLE = asset value × exposure factor
- ALE = SLE × ARO
- RTO = time to restore; RPO = how much data loss is acceptable

**Common ports**

| Port | Protocol | Port | Protocol |
| --- | --- | --- | --- |
| 20/21 | FTP | 389 | LDAP |
| 22 | SSH, SFTP, SCP | 443 | HTTPS |
| 23 | Telnet | 445 | SMB |
| 25 | SMTP | 587 | SMTP submission (TLS) |
| 53 | DNS | 636 | LDAPS |
| 67/68 | DHCP | 993 | IMAPS |
| 80 | HTTP | 995 | POP3S |
| 110 | POP3 | 1812/1813 | RADIUS |
| 123 | NTP | 3389 | RDP |
| 143 | IMAP | 5060/5061 | SIP |
| 161/162 | SNMP | 49 | TACACS+ |

**Order of volatility (most to least):** CPU registers and cache → RAM → swap/temp files → disk → remote logs → backups and archives.

**Incident response:** preparation → detection → analysis → containment → eradication → recovery → lessons learned.

## Sources

- [CompTIA Security+ V8 (SY0-801) exam page](https://www.comptia.org/en/certifications/security/v8/)
- [StationX: SY0-701 vs SY0-801 key dates](https://app.stationx.net/articles/sy0-701-vs-sy0-801)
- [ThinkCloudly: SY0-701 retirement date](https://thinkcloudly.com/blog/comptia-security-sy0-801/)
