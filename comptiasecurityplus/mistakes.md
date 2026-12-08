# Mistakes log

Write down every question you get wrong, and every one you guessed right. Revise from this file in the final week.

**Patterns to watch for:** if the same keyword trap or objective keeps coming up, note it here.
- Missing CompTIA terminology more often than misunderstanding the concept (diagnostic, 8 Dec)
- Stopping one step early in calculations: gave the SLE when asked for the ALE (Q18)

---

<!-- Copy this block for each mistake, newest at the top -->

### 2026-12-08 · Obj 5.1 · Diagnostic Q20
- **Question (short):** Payroll company handles a hospital's employee data only on the hospital's instructions. What is its role?
- **I picked:** Not sure
- **Correct answer:** Data processor
- **Why it's right:** The **controller** decides *why and how* personal data is processed (the hospital). The **processor** acts *on the controller's behalf* (the payroll company).
- **Why mine was wrong:** I didn't know the roles. Owner is the senior person accountable for the data. Custodian handles day-to-day storage and protection, such as the IT team running backups.
- **Keyword I missed:** "on the hospital's instructions" means processor

### 2026-12-08 · Obj 5.2 · Diagnostic Q18
- **Question (short):** Asset BHD 200,000, flood damages 25%, once every two years. What is the ALE?
- **I picked:** A, BHD 50,000
- **Correct answer:** B, BHD 25,000
- **Why it's right:** SLE = 200,000 × 0.25 = 50,000. ARO = once every 2 years = 0.5. ALE = SLE × ARO = 50,000 × 0.5 = **25,000**.
- **Why mine was wrong:** I stopped at the SLE. CompTIA deliberately puts the SLE in the options as a trap.
- **Keyword I missed:** "annualized"

### 2026-12-08 · Obj 5.2 · Diagnostic Q17
- **Question (short):** Company buys cyber insurance to cover ransomware losses.
- **I picked:** A, Acceptance
- **Correct answer:** C, Transference
- **Why it's right:** Insurance shifts the *financial* impact to a third party (the insurer). That's transference, also called "transfer" or "sharing".
- **Why mine was wrong:** Acceptance means doing nothing and absorbing the loss yourself. Buying insurance is an action that moves the loss elsewhere.
- **Keyword I missed:** "insurance" almost always means transference

### 2026-12-08 · Obj 4.5 · Diagnostic Q15
- **Question (short):** SPF and DKIM are already in place. You want receivers to reject spoofed mail and send you reports.
- **I picked:** Not sure
- **Correct answer:** DMARC
- **Why it's right:** **SPF** lists which servers may send for your domain. **DKIM** signs mail. **DMARC** sits on top of both: it sets the *policy* (none, quarantine or reject) and asks receivers to send *reports*.
- **Why mine was wrong:** I didn't know the three. S/MIME encrypts and signs individual messages, not domains.
- **Keyword I missed:** "reject" plus "reports" means DMARC

### 2026-12-08 · Obj 4.8 · Diagnostic Q14
- **Question (short):** Compromised server is still on. Which evidence do you collect first?
- **I picked:** C, Firewall logs on the SIEM
- **Correct answer:** B, RAM
- **Why it's right:** **Order of volatility** means collecting the most short-lived evidence first. RAM is lost at power-off. Disk, SIEM logs and backups will still be there later.
- **Why mine was wrong:** SIEM logs are already stored safely off the box, so they're among the *least* volatile.
- **Keyword I missed:** "still powered on" plus "FIRST" means order of volatility

### 2026-12-08 · Obj 3.4 · Diagnostic Q11
- **Question (short):** Nightly backups, failure at 6 PM, policy allows at most 1 hour of data loss.
- **I picked:** A, RTO
- **Correct answer:** B, RPO
- **Why it's right:** **RPO** is how much *data* you can afford to lose, measured back in time to the last good backup. **RTO** is how long you can be *down* before you're back up.
- **Why mine was wrong:** The question is about lost data, not downtime.
- **Keyword I missed:** "data lost" means RPO (P for point in time). "Back online within X hours" means RTO.

### 2026-12-08 · Obj 3.2 · Diagnostic Q9
- **Question (short):** Inline IPS crashes. No traffic may pass uninspected.
- **I picked:** Not sure
- **Correct answer:** Fail-closed
- **Why it's right:** **Fail-closed** blocks all traffic when the device fails, so security wins over availability. **Fail-open** lets everything through, so availability wins.
- **Why mine was wrong:** I didn't know the terms.
- **Keyword I missed:** "no traffic may pass" means fail-closed

### 2026-12-08 · Obj 2.4 · Diagnostic Q7
- **Question (short):** One IP, one attempt each against 300 accounts with the same password.
- **I picked:** A, Brute force
- **Correct answer:** B, Password spraying
- **Why it's right:** **Spraying** tries *one common password across many accounts*, which avoids account lockouts. **Brute force** tries *many passwords against one account*. **Credential stuffing** reuses *leaked username and password pairs* from other breaches.
- **Why mine was wrong:** Brute force would mean many attempts per account. Here there was one attempt per account.
- **Keyword I missed:** "once each" plus "same password" means spraying

### 2026-12-08 · Obj 2.2 · Diagnostic Q4
- **Question (short):** The CEO's real mailbox was hijacked and used to request an urgent wire transfer.
- **I picked:** No clue
- **Correct answer:** Business email compromise (BEC)
- **Why it's right:** BEC uses a *legitimate, compromised* business account, or one impersonating it, to trick staff into paying or sending data.
- **Why mine was wrong:** I didn't know the term. Whaling *targets* executives, but here the victim is a clerk. Typosquatting uses look-alike domains. A watering hole compromises a website the victims visit.
- **Keyword I missed:** "real, legitimate account" plus "wire" means BEC

### 2026-12-08 · Obj 1.4 · Diagnostic Q3
- **Question (short):** Check whether certificates are revoked in real time, without downloading big lists.
- **I picked:** Not sure
- **Correct answer:** OCSP
- **Why it's right:** **OCSP** asks the CA about *one certificate* and gets a good, revoked or unknown answer in real time. A **CRL** is the big downloadable list it replaces.
- **Why mine was wrong:** I didn't know the terms. A CSR is how you *request* a certificate. Key escrow is a third party holding copies of keys.
- **Keyword I missed:** "real time" plus "without downloading lists" means OCSP

### 2026-12-08 · Obj 1.1 · Diagnostic Q1
- **Question (short):** Unpatchable SCADA system isolated on a VLAN with strict ACLs.
- **I picked:** A, Preventive
- **Correct answer:** B, Compensating
- **Why it's right:** The *real* fix (patching) isn't possible, so they used an **alternative control** to reduce the same risk. That's the definition of compensating.
- **Why mine was wrong:** An ACL does prevent access, so A isn't absurd. But the scenario stresses *"can't patch, so we did this instead"*, which is what CompTIA wants you to notice.
- **Keyword I missed:** "can no longer be patched" or "can't replace" means compensating

### YYYY-MM-DD · Obj X.X · Source (diagnostic / quiz / practice exam)
- **Question (short):**
- **I picked:**
- **Correct answer:**
- **Why it's right:**
- **Why mine was wrong:**
- **Keyword I missed:** (BEST / FIRST / MOST likely / NEXT / none)
