# Subscription Billing & Self-Service Portal Automation

> **Operations & Process Automation Case Study** — Replacing manual card chasing, exposed payment spreadsheets, and delayed reconciliations with gated onboarding, automated decline recovery, and PCI-compliant gateway tokenization.

[Subscription Billing & Self-Service Portal Automation Case Study.pdf](https://github.com/user-attachments/files/36900573/Subscription.Billing.Self-Service.Portal.Automation.Case.Study.pdf)



---

## Executive Impact

| Metric | Outcome | Operational Meaning |
| :--- | :--- | :--- |
| **Subscription Scalability** | **600 → 1,000+ accounts** | Architected workflow to support **2x projected user growth** without adding billing headcount |
| **Decline Recovery Rate** | **48% (46 / 96 charges)** | Recovered nearly half of failed recurring charges automatically via a **Day +3 retry rule** |
| **Reconciliation Accuracy** | **31% false declines resolved** | Eliminated manual mismatches where paid charges were still flagged as unpaid |
| **Fraud & Settlement Cutoff** | **Pre-4:00 PM PT automation** | Automated pre-cutoff fraud-filter (`FDS`) approvals paired with daily settlement report sync |
| **Access Enforcement** | **Day-7 Auto-Lock + $20 fee** | Standardized dunning escalation and self-service reinstatement |

---

## 1. End-to-End Automated Billing & Recovery Flow

To prevent revenue leakage and eliminate manual follow-ups, the workflow separates **happy-path automated settlement** from **exception handling (declines, admin overrides, and offboarding)**:

<img width="2688" height="1512" alt="Gemini_Generated_Image (5)" src="https://github.com/user-attachments/assets/eb9cdd4c-8cf7-4884-87dd-bce24d14a72a" />


### Key Operational Controls
1. **Gated Onboarding:** Portal access remains locked until a valid credit card or ACH mandate is registered with signed recurring and reverse-ACH authorization.
2. **Gateway Tokenization:** Direct API integration with the payment gateway ensures **zero local storage** of raw card or bank account numbers.
3. **Cutoff & Daily Reconciliation:** Automated batch approval of pending fraud-filter (`FDS`) transactions prior to the **4:00 PM PT** gateway cutoff, followed by daily settlement reconciliation.
4. **Automated Dunning Escalation:**
   * **Day +3:** Automatic retry of declined monthly fees (`$145.00` mandatory tech fee + optional add-ons).
   * **2nd Failure:** Immediate email alert + in-portal warning banner.
   * **Day +7:** Automatic portal access suspension with a **$20 reinstatement fee** upon cure.
5. **Offboarding Isolation:** Deactivating a user immediately halts recurring billing to prevent post-exit billing errors while preserving unpaid balances in an isolated ledger for future collection.

---

## 2. Self-Service Finance Portal & Checkout Experience

Giving end-users direct visibility into their billing status reduced inbound support tickets and accelerated balance collection:

<img width="2688" height="1512" alt="Gemini_Generated_Image (6)" src="https://github.com/user-attachments/assets/38da268f-5450-43da-b064-8470baade26a" />


* **Real-Time Invoice History:** Automatic generation and PDF download of paid receipts (`INV-3984`).
* **Itemized Balance Checkout:** Users select open mandatory or add-on invoices (`INV-4128`, `INV-4129`) and settle balances in one click using their tokenized card or ACH on file.
* **Admin Governance:** Dedicated admin controls to monitor delinquency aging, apply manual access locks, or create, edit, and waive fees with a full audit trail.

---

## 3. Before vs. After Operational Transformation

| Control Area | Legacy Bottleneck | Target Automation & Guardrail |
| :--- | :--- | :--- |
| **Payment Setup** | Users bypassed card setup; staff manually chased onboarding and monthly fees. | Portal access gated on valid card/ACH setup with signed recurring authorization. |
| **Decline Recovery** | 96-charge audit revealed 48% recoverable on retry and 31% already paid but un-reconciled. | Automated Day +3 retry, pre-4:00 PM PT fraud approval script, and daily settlement sync. |
| **Data Security** | Sensitive card/ACH details exposed across emails and shared folders; manual invoice uploads. | Direct PCI-compliant gateway tokenization + automated self-service PDF invoicing. |
| **Offboarding** | Post-exit billing errors and lost visibility on unpaid balances if users returned. | Immediate stop on recurring charges while retaining open balances in an isolated ledger. |
<img width="2688" height="1512" alt="Gemini_Generated_Image (29)" src="https://github.com/user-attachments/assets/97f8ad1e-1e92-49ff-b9bc-b192704da734" />


---

*Note: This case study is a sanitized architectural summary prepared for portfolio review. Proprietary identifiers, user PII, and internal production screens have been excluded.*
````[cite: 7, 8]

### Comment le relier à ton profil GitHub en 1 ligne
Dans le `README.md` principal de ton profil (sous tes 4 dépôts SQL, Python, AI No-Code et Power BI), ajoute simplement une petite section **Featured Operations Case Study** qui pointe vers ce lien avec une phrase :
> **[Subscription Billing & Self-Service Portal Automation](./billing-portal-automation-case-study)** — *Redesigned end-to-end subscription billing, dunning guardrails (48% decline recovery), and PCI-compliant portal workflows to support 2x account growth (600 → 1,000+ users).*[cite: 7, 8]
