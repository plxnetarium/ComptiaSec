# SY0-701 Acronym and Term Cheat Sheet

A quick-review glossary, organised by exam domain. Use it for revision and Anki cards, not as a first way to learn a topic.

⚠ = a term I missed on the [diagnostic](../quizzes/2026-12-08-diagnostic.md). Review these first.

> Adapted and reorganised from a community cheat sheet shared on Reddit. Corrected and expanded against the SY0-701 objectives.

---

## Domain 1 — General Security Concepts

### Controls and fundamentals
| Term | Meaning | Exam cue |
|---|---|---|
| Preventive control | Stops an unwanted event | "block", "stop", "deny" |
| Detective control | Identifies and reports that something happened | "alert", "log review" |
| Corrective control | Repairs or restores after a problem | "restore", "after the incident" |
| Directive control | States required behaviour | "policy requires", "must" |
| ⚠ Compensating control | An alternative safeguard used when the primary control can't be implemented | "can't patch / can't replace / instead" |
| CIA | Confidentiality (secrets kept), Integrity (no unauthorised changes), Availability (services accessible) | Ransomware or DDoS means availability |
| AAA | Authentication (who are you?), Authorization (what may you do?), Accounting (what did you do?) | |
| ZTA | Zero Trust Architecture: verify every request, least privilege, assume breach | The Policy Engine decides; the PEP enforces |
| Honeypot / honeynet | A single decoy system / a network of decoys | |
| Honeyfile / honeytoken | A decoy file / decoy data (fake credential, fake API key) that alerts when touched | |
| Change management | A formal process to request, review, approve, test and document changes | Backout plan, maintenance window |

### Certificates and cryptography
| Term | Meaning | Exam cue |
|---|---|---|
| PKI | Public Key Infrastructure: the whole system of certificates, keys, CAs and processes | A CA is one part of PKI |
| CA | Certificate Authority: issues and signs certificates | |
| CSR | Certificate Signing Request: sent to a CA. Contains the public key and identity, **never the private key** | |
| CRL | Certificate Revocation List: a published list of **revoked** certificates (not expired ones) | A big downloadable list |
| ⚠ OCSP | Online Certificate Status Protocol: asks a responder about **one** certificate, in real time | "real time", "no list download" |
| Self-signed certificate | Signed with its own private key. Not trusted by other systems by default | Internal or test use |
| SSL / TLS | SSL is the legacy name. TLS encrypts data in transit and authenticates the server with a certificate | |
| TPM | Trusted Platform Module: a chip in the device that protects keys and supports boot integrity | Built into the laptop |
| HSM | Hardware Security Module: dedicated hardware to generate, store and use keys | Separate appliance, high volume |
| Hashing | One-way fingerprint of data. Detects changes; doesn't hide data | Integrity |
| Salting | A unique random value added to each password before hashing, so the same password gives different hashes | Defeats rainbow tables |
| Key stretching | Repeated hashing (bcrypt, PBKDF2) to slow down cracking | |
| Encryption | Scrambles data with a key; reversible with the right key | Confidentiality |
| Tokenization | Replaces sensitive data with a token; the real value lives in a protected vault | Card numbers |
| Masking | Hides part of a displayed value (`****1234`) | |
| Obfuscation | Makes code or data harder to understand; doesn't guarantee secrecy | |
| Steganography | Hides the *existence* of a message, for example inside an image | |
| Code signing | Digitally signs software to verify the publisher and detect tampering | |
| Blockchain | A distributed, linked ledger; tampering is detectable. Not a secrecy control | |

---

## Domain 2 — Threats, Vulnerabilities and Mitigations

### Threat actors and vectors
| Term | Meaning | Exam cue |
|---|---|---|
| Unskilled attacker | Uses readily available tools without deep skill | |
| Hacktivist | Attacks for political or social causes | |
| Phishing / smishing / vishing | Deceptive messages by email / SMS / voice | |
| Pretexting | An invented story to manipulate someone | |
| Impersonation | Pretending to be another person (e.g. the CEO) | |
| ⚠ BEC | Business Email Compromise: a real, hijacked or impersonated business account requests payments or data | "legitimate account" + "wire" |
| Typosquatting | A look-alike or mistyped domain | |
| Watering hole | Compromising a website the target group commonly visits | |
| Elicitation | Building trust in conversation to extract information | |

### Vulnerabilities
| Term | Meaning | Exam cue |
|---|---|---|
| Buffer overflow | Data exceeds a memory buffer, causing a crash or code execution | Too much **data** = overflow; too much **traffic** = flood |
| Race condition / TOCTOU | Security depends on timing. TOCTOU = Time of Check to Time of Use: the resource changes between the check and its use | |
| SQL injection | Input is interpreted as SQL code | `' OR 1=1 --` |
| XSS | Cross-Site Scripting: malicious script runs in the victim's browser via a vulnerable site | `<script>` |
| Directory traversal | Accessing files outside the allowed path | `../` |
| VM escape | Breaking out of a guest VM to the host or hypervisor | |
| Sideloading | Installing apps outside the approved store; doesn't require jailbreaking | |
| Jailbreaking / rooting | Removing manufacturer OS restrictions (iOS / Android) | |
| Zero-day | A vulnerability with no patch available yet | Mitigate with compensating controls |

### Indicators and attacks
| Term | Meaning | Exam cue |
|---|---|---|
| Worm | Self-propagating malware | Heavy TCP 445 (SMB) traffic |
| Rootkit | Hides privileged access; can live in firmware | |
| Keylogger | Records keystrokes | |
| On-path attack | Attacker sits between two communicating parties | |
| ARP poisoning | False IP-to-MAC mappings on a local network | |
| DDoS | Many distributed sources overwhelm a service | Availability |
| Brute force | **Many passwords against one account** | |
| ⚠ Password spraying | **One common password against many accounts**, avoiding lockouts | "once each", "same password" |
| Credential stuffing | Reusing leaked username and password pairs from other breaches | |
| Replay attack | Reusing captured authentication data or messages | |
| Side-channel attack | Learning secrets from timing, power use or emissions | "how the system behaves" |
| Vertical privilege escalation | Moving from a lower privilege to a higher one (guest to admin) | |
| Passive reconnaissance | Researching public information without touching the target | OSINT |
| OSINT | Open Source Intelligence: publicly available information | |

---

## Domain 3 — Security Architecture

### Architecture models
| Term | Meaning | Exam cue |
|---|---|---|
| IaaS / SaaS | Rent infrastructure (you patch the OS) / use a provider-managed application | Shared responsibility model |
| Hybrid cloud | Private and public cloud connected | |
| Multicloud | Services from more than one cloud provider | Reduces single-provider dependence |
| Containerization | Isolated apps sharing the host OS kernel | |
| Hypervisor | Creates, runs and isolates VMs | |
| SDN | Software-Defined Networking: control plane separated from forwarding | |
| IoT | Internet of Things: connected physical devices | |
| SCADA / PLC | Supervisory control of industrial processes / an industrial computer controlling machinery | Utilities, factories |
| Air gap | Physical isolation from other networks, including the internet | |

### Securing infrastructure
| Term | Meaning | Exam cue |
|---|---|---|
| Security zones / segmentation | Grouping systems by security needs, with rules between zones | |
| VLAN | Logically separated broadcast domains on a switch | |
| 802.1X / EAP | Port-based access control: authenticate before getting network access / the authentication framework it uses | Works with RADIUS |
| NAC | Network Access Control: who and what may connect, plus posture checks (patches, AV) | |
| Captive portal | A web page shown before network access (guest Wi-Fi) | |
| VPN / IPsec | Protected tunnel / protocol securing IP traffic | Site-to-site VPN connects two networks |
| SASE | Secure Access Service Edge: cloud-delivered security plus networking | Remote workers |
| NGFW | Next-Generation Firewall: application-aware | |
| UTM | Unified Threat Management: firewall, IPS, anti-malware and filtering in one box | |
| WAF | Web Application Firewall: filters HTTP requests | SQLi, XSS |
| IPS / IDS | Detects and blocks / detects and alerts only | |
| Load balancer / proxy | Distributes traffic / an intermediary for requests | |
| Fail-open | On failure, traffic is **allowed**: availability first | |
| ⚠ Fail-closed | On failure, traffic is **blocked**: security first | "no traffic may pass uninspected" |

### Data protection
| Term | Meaning | Exam cue |
|---|---|---|
| Data at rest / in transit | Stored / moving between systems | |
| Data sovereignty | Data is subject to the laws of where it is stored or processed | |
| Data residency / localization | Where data is stored / a requirement to keep it within a boundary | |
| PII / PHI | Personally Identifiable Information / Protected Health Information | |
| DLP | Data Loss Prevention: detects or blocks sensitive data leaving | |
| FDE | Full Disk Encryption: protects data at rest on lost or stolen devices | |

### Resilience
| Term | Meaning | Exam cue |
|---|---|---|
| Hot / warm / cold site | Ready to run immediately / partly equipped / space and power only | Cost vs speed |
| Full backup | A copy of all selected data at a point in time | |
| Platform diversity | Different technologies, so one flaw can't take everything down | |
| Load balancing and state | Load balancing alone doesn't preserve sessions; state needs to be shared or replicated | |

---

## Domain 4 — Security Operations

### Devices, mobile and assets
| Term | Meaning | Exam cue |
|---|---|---|
| BYOD | Bring Your Own Device: **employee-owned** | |
| CYOD | Choose Your Own Device: **company-owned**, chosen from an approved list | |
| COPE | Corporate-Owned, Personally Enabled: company device, personal use allowed | |
| COBO | Corporate-Owned, Business Only | |
| MDM | Mobile Device Management: config, lock, remote wipe | |
| Remote wipe vs quarantine | Wipe erases data (and evidence). Quarantine isolates to stop spread while investigating | |
| Hardening | Shrinking the attack surface: updates, removing services, secure configuration | Disable Telnet, allowlisting |
| Site survey / heat map | Measuring Wi-Fi coverage and signal leakage | |
| Sanitization | Making stored data unrecoverable before reuse or disposal | |
| Data remanence | Data left behind after deletion | |
| Shredding / certificate of destruction | Physical destruction / a record that destruction happened | |

### Vulnerability management
| Term | Meaning | Exam cue |
|---|---|---|
| CVE | Common Vulnerabilities and Exposures: the **identifier** | "which vulnerability" |
| CVSS | Common Vulnerability Scoring System: **severity** score from 0 to 10 | "how severe" |
| SCAP | Security Content Automation Protocol: standards for automated checks | |
| SAST / DAST | Static Application Security Testing: code, not running / Dynamic Application Security Testing: the running app | |
| PoC | Proof of Concept: shows an exploit works | |
| False positive / false negative | Benign activity flagged / malicious activity missed | A false negative is worse |

### Monitoring and detection
| Term | Meaning | Exam cue |
|---|---|---|
| SIEM | Security Information and Event Management: collects and correlates logs | |
| Log aggregation / correlation | Collecting logs in one place / linking related events | |
| Alert fatigue / tuning | Too many noisy alerts / adjusting rules and thresholds | |
| NetFlow | Traffic metadata: IPs, ports, volume. **No payloads** | |
| Packet capture | Full traffic content | |
| EDR / XDR | Endpoint Detection and Response: endpoint telemetry, detect, isolate | |
| HIPS | Host-based IPS on a single machine | |
| UBA | User Behavior Analytics: spots unusual account activity, even with no signature | Zero-day lateral movement |
| Application logs | The best source for seeing a SQL injection payload | |
| Load balancer logs | The first place to look for excessive traffic to web servers | |

### Enterprise capabilities (web, DNS, email)
| Term | Meaning | Exam cue |
|---|---|---|
| DNS filtering | Blocks resolution of known malicious domains | |
| DNSSEC | Digitally signs DNS data to prove it's authentic | DNS poisoning defence |
| TLS inspection | A proxy decrypts, inspects and re-encrypts HTTPS | |
| SPF | DNS record listing servers allowed to send mail for a domain | "authorised senders" |
| ⚠ DKIM | DomainKeys Identified Mail: signs outgoing mail; the public key is in DNS | "signs email" |
| ⚠ DMARC | Domain-based Message Authentication, Reporting and Conformance: policy (none / quarantine / **reject**) plus **reports**, built on SPF and DKIM | "reject" + "reports" |

### Identity and access
| Term | Meaning | Exam cue |
|---|---|---|
| RADIUS | Centralised AAA for network access | UDP 1812/1813 |
| LDAP / LDAPS | Directory access / over TLS | 389 / 636 |
| Federation | Trusting another organisation's identity provider | |
| OAuth / OIDC | Delegated **authorization** / OpenID Connect adds **authentication** on top | |
| SAML | XML-based single sign-on between identity provider and service | |
| MFA | Two or more **different** factor types: know, have, are | Password + PIN is not MFA |
| Conditional access | Grants access based on identity, device compliance, location and risk | |
| MAC (access control) | Mandatory Access Control: labels and clearances | Also Media Access Control address |
| GPO | Group Policy Object: centrally applied Windows settings | |
| CASB | Cloud Access Security Broker: policy and visibility for cloud apps | |
| CSPM | Cloud Security Posture Management: finds cloud misconfigurations | |

### Automation and incident response
| Term | Meaning | Exam cue |
|---|---|---|
| SOAR | Security Orchestration, Automation and Response: playbooks, often via APIs | |
| Guardrails | Policies that keep cloud resources within approved baselines | |
| Incident response steps | Preparation → Detection → Analysis → **Containment** → Eradication → Recovery → Lessons learned | Contain before you wipe |
| ⚠ Order of volatility | CPU registers/cache → **RAM** → swap/temp → disk → remote logs → backups | "still powered on", "FIRST" |
| Tabletop exercise | A discussion-based walkthrough of a simulated incident | |
| Root cause analysis | Why the incident happened | |
| E-discovery | Identifying and preserving electronic information for legal requests | |
| IRP | Incident Response Plan | |

---

## Domain 5 — Security Program Management and Oversight

### Governance and roles
| Term | Meaning | Exam cue |
|---|---|---|
| AUP | Acceptable Use Policy | |
| CISO | Chief Information Security Officer | |
| OPSEC | Protecting sensitive information in everyday activity | |
| ⚠ Data controller | Decides **why and how** personal data is processed | |
| ⚠ Data processor | Processes data **on the controller's instructions** | Outsourced payroll |
| Data owner / custodian | Accountable senior person / day-to-day storage and protection (IT) | |

### Risk management
| Term | Meaning | Exam cue |
|---|---|---|
| Qualitative / quantitative | High / medium / low ratings / numbers and money | |
| Risk register | Records risks, ratings, owners, responses and status | |
| Risk appetite / tolerance | The broad amount of risk willingly pursued / acceptable limits for a specific activity | |
| Risk acceptance | An informed decision to keep the risk | |
| ⚠ Risk transference | Shifting the impact to a third party | **Insurance** |
| Risk avoidance / mitigation | Stop the risky activity / reduce likelihood or impact | |
| BIA | Business Impact Analysis: what a disruption does to the business | |
| ⚠ RPO | Recovery Point Objective: **how much data** you can lose, measured in time | "1 hour of data loss" |
| ⚠ RTO | Recovery Time Objective: **how long you can be down** | "back online within" |
| MTTR / MTBF | Mean time to repair or recover / mean time between failures | Low MTTR and high MTBF are good |
| EF | Exposure Factor: the fraction of asset value lost in one incident | 25% = 0.25 |
| SLE | Single Loss Expectancy = asset value × EF | One incident |
| ARO | Annualised Rate of Occurrence: incidents per year | Once every 2 years = 0.5 |
| ⚠ ALE | Annualised Loss Expectancy = **SLE × ARO** | Don't stop at the SLE |
| ROI | Return on Investment = (benefit − cost) ÷ cost | |

**Worked example:** a BHD 200,000 asset with EF 25% gives SLE = 50,000. With ARO 0.5, ALE = **25,000**.

### Third parties and agreements
| Term | Meaning | Exam cue |
|---|---|---|
| NDA | Non-Disclosure Agreement | "don't disclose" |
| MSA | Master Service Agreement: umbrella terms for an ongoing relationship | |
| SOW | Statement of Work: specific scope, deliverables and schedule | "what gets done" |
| SLA | Service Level Agreement: measurable targets (uptime, response time) | "99.9%" |
| MOU / MOA | Memorandum of Understanding (shared intent, usually informal) / Memorandum of Agreement (more formal responsibilities) | |
| Right-to-audit clause | A contract right to inspect a vendor's controls | |
| SOC 2 report | An independent audit of a service provider's controls | Reviewing a SaaS vendor |
| Supply chain analysis | Risk from suppliers and dependencies | Counterfeit hardware |

### Compliance, audits and awareness
| Term | Meaning | Exam cue |
|---|---|---|
| Right to be forgotten / erasure | An individual can request deletion of their personal data | Limited by retention duties |
| Data retention | How long records are kept | |
| Internal audit | Finds control gaps so they can be fixed | |
| Known / partially known / unknown environment | Pen test with full / some / no information (white / gray / black box) | |
| Bug bounty | Rewards outside researchers for reported vulnerabilities | |
| Simulated phishing campaign | A controlled phishing test to measure behaviour | |
| Insider threat awareness | Recognising risk from trusted people | Disgruntled employees |
| Tailgating | Following someone through a controlled door without authenticating | Access control vestibule |
