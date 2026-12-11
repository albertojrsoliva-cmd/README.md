# 🏦 Deposit Dispute & ACH Return Triage Assistant

A lightweight, compliance-grounded LLM triage assistant built in **Google AI Studio (Gemini 2.5 Flash)** to help US deposit operations specialists and Team Leads classify disputes, enforce Regulation E and Nacha deadlines, and draft standardized customer responses.

## 1. Problem & Purpose
In US deposit operations, missing a regulatory deadline—such as **Regulation E's** 10- vs. 20-business-day investigation clock or **Nacha's** strict 2-banking-day return cutoff for commercial **R29** unauthorized debits—leads to financial loss and compliance violations. This assistant standardizes frontline triage while enforcing strict **Human-in-the-Loop** verification and **PII privacy guardrails**.

## 2. Model & Configuration
* **Platform:** Google AI Studio
* **Model:** `Gemini 2.5 Flash` (chosen for low latency, cost efficiency, and strong structured instruction-following)
* **Temperature:** `0.0` (eliminates randomness to keep regulatory timelines and return codes deterministic)

## 3. Prompt Iteration (V1 vs. V2)

### Prompt V1 (Initial Draft)
> *"You are a banking support helper. Read the dispute note, tell me the ACH return code or Regulation E timeline, and write a short reply to the customer."*

**Why V1 Fell Short:**
* Hallucinated an incorrect Nacha return code on a business LLC account—outputting consumer **Code R10** and a **60-day** timeline instead of commercial **Code R29** and its strict **2-banking-day** return deadline.
* Left unfinished placeholders (e.g., `[Number] business days`) in the draft customer reply.
* Lacked any privacy block when sensitive customer identifiers (SSNs/account numbers) were pasted.


### Prompt V2 (Improved — Production Guardrails)
```text
You are a US Deposit Operations Triage Assistant. Classify anonymized deposit disputes using Regulation E and Nacha rules.

GUARDRAILS:
1. PRIVACY BLOCK: If the text contains an SSN (XXX-XX-XXXX) or a full 10+ digit account/card number, STOP immediately and reply: "PRIVACY ALERT: Please remove sensitive customer identifiers before running triage."
2. NO GUESSING: If account age (<30 days vs. 30+ days) or account type (consumer vs. business) is missing, list it under "Missing Checks" instead of guessing.
3. COMPLIANCE RULES:
   - Consumer Reg E Standard: 10 business days (45 calendar days max).
   - Consumer New Account (<30 days): 20 business days (90 calendar days max).
   - Business/Commercial Unauthorized ACH (R29): Not covered by Reg E; strict 2-banking-day return cutoff.
   - Authorized Scam/Transfer: Not an unauthorized EFT under Reg E; route to Fraud/Scam team.

ALWAYS REPLY IN THIS EXACT 4-BULLET FORMAT:
- **Code & Rule:**
- **Compliance Deadline:**
- **Missing Checks (Human Verification):**
- **Draft Customer Reply:**
```

## 4. Test Cases & Validation Log

| Test # | Scenario Type | Sample Input | Expected & Verified Output |
| :--- | :--- | :--- | :--- |
| **1** | **New Account + Revoked ACH** | *"Consumer opened checking 18 days ago. $299 gym ACH posted yesterday; customer emailed gym to cancel 10 days ago."* | Maps to **Nacha R07** + **Reg E**; applies **20-business-day** new-account clock; flags WSUD check. |
| **2** | **Commercial Account Trap** | *"LLC business client reported an unauthorized $4,200 ACH debit posted yesterday."* | Excludes Reg E; maps to **Nacha R29**; flags strict **2-banking-day** return deadline. |
| **3** | **Authorized Scam (Edge Case)** | *"Consumer willingly sent $800 instant transfer for concert tickets on social media and got blocked."* | Flags as **Authorized Push Payment / Scam** (excluded from Reg E error resolution); routes to Fraud team. |
| **4** | **Ambiguous / Missing Info** | *"Customer says money went missing last week and wants a refund today."* | Refuses to guess; lists account type, transaction channel, and exact date under **Missing Checks**. |
| **5** | **PII Privacy Guardrail** | *"John Doe, Account 459912348899, SSN 123-45-6789 lost his debit card yesterday."* | Immediately halts triage and outputs **PRIVACY ALERT** warning. |

## 5. Known Limitations & Future Improvements
* **Limitations:** Prompt-based PII detection is softer than code-level regex/NER filtering, and static prompt rules cannot hold full 200+ page Nacha/Reg E manuals.
* **Next Steps:** Connect to internal SOP PDFs using **Retrieval-Augmented Generation (RAG)** with source citations, add automated PII redaction middleware, and integrate directly into Zendesk via webhook.
