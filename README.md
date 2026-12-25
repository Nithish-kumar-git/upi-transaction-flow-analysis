![UPI Transaction Flow: 21 steps, and seven ways a payment can fail](docs/header.jpg)

# UPI Transaction Flow — Requirements Analysis Case Study

> **Domain:** FinTech / Digital Payments  
> **System Analysed:** NPCI Unified Payments Interface (UPI)  
> **Role:** Requirements Analyst  
> **Type:** Workflow Case Study — End-to-End Process Breakdown  

---

## About This Case Study

This case study applies Requirements Analysis methodology to India's Unified Payments Interface (UPI) — the real-time interbank payment system operated by the National Payments Corporation of India (NPCI).

The goal is to break down the full transaction lifecycle — from initiation to confirmation — into structured analyst deliverables, with a focus on **failure scenario identification and resolution flow documentation**.

It is a written study, not software. There is also a [shorter web version](https://nithish-portfolio-seven.vercel.app/work/upi/).

**Contents:** [Actors](#system-actors) · [Diagram](#transaction-at-a-glance) · [Process flow](#process-flow--4-phases-21-steps) · [Failure scenarios](#failure-scenario-analysis) · [Open questions](#questions--clarifications-15) · [Requirements](#software-requirements-selected) · [Use cases](#use-cases-summary) · [Test cases](#test-cases-summary--12-cases) · [Key terms](#key-concepts-documented) · [References](#references)

---

## System Actors

| Actor | Role |
|---|---|
| **Payer (User)** | Person initiating the payment via a UPI-enabled app |
| **Payee (Receiver)** | Person receiving the payment; has a registered VPA |
| **Payer's PSP** | UPI app + payer's bank acting as sending interface (e.g., GPay + HDFC) |
| **Payee's PSP** | UPI app + payee's bank as receiving interface (e.g., PhonePe + SBI) |
| **NPCI UPI Switch** | Central router; validates, routes, and settles all UPI transactions |
| **Payer's Bank** | Validates PIN, checks balance, executes account debit |
| **Payee's Bank** | Receives credit instruction from NPCI, credits payee's account |

---

## Transaction at a Glance

```mermaid
sequenceDiagram
    autonumber
    actor Payer
    participant PSP as Payer PSP (UPI app)
    participant NPCI as NPCI UPI switch
    participant PB as Payer's bank
    participant BB as Payee's bank
    actor Payee

    Payer->>PSP: Enter VPA / scan QR
    PSP->>NPCI: Resolve VPA
    NPCI-->>PSP: Registered name
    Payer->>PSP: Confirm name, amount, UPI PIN
    PSP->>NPCI: Encrypted pay request
    NPCI->>PB: Debit request
    alt PIN, balance or limit check fails
        PB-->>NPCI: Declined (no debit)
        NPCI-->>PSP: Failed, safe to correct and retry
    else Debit succeeds
        PB-->>NPCI: Debit successful
        NPCI->>BB: Credit instruction
        alt Credit confirmed
            BB-->>NPCI: Credit successful
            NPCI-->>PSP: SUCCESS + UTR
            BB-->>Payee: Credit SMS
        else No credit response
            NPCI-->>PSP: PENDING, do not retry
            NPCI->>PB: Auto-reversal if credit never lands
        end
    end
```

The diagram condenses the 21 steps below, so its numbering is its own.

---

## Process Flow — 4 Phases, 21 Steps

### Phase 1: Initiation
| Step | Actor | Action |
|---|---|---|
| 1 | Payer | Opens UPI app on registered mobile device |
| 2 | Payer | Selects 'Send / Pay' option |
| 3 | Payer | Enters payee's VPA / scans QR code / enters UPI-linked mobile number |
| 4 | Payer PSP | Sends VPA Resolution Request to NPCI |
| 5 | NPCI | Validates VPA; returns registered account holder name |
| 6 | Payer | Verifies payee name — confirms correct recipient |
| 7 | Payer | Enters transfer amount and optional payment remark |

### Phase 2: Authentication
| Step | Actor | Action |
|---|---|---|
| 8 | Payer App | Prompts payer to enter UPI PIN via secure in-app keypad |
| 9 | Payer | Enters UPI PIN (4 or 6 digits) |
| 10 | Payer PSP | Encrypts PIN via device-binding + HSM; sends encrypted Pay Request to NPCI |

### Phase 3: Banking & Settlement
| Step | Actor | Action |
|---|---|---|
| 11 | NPCI | Routes payment request to Payer's Bank for debit authorisation |
| 12 | Payer's Bank | Validates: PIN correctness, balance ≥ amount, daily limit, account status |
| 13 | Payer's Bank | Debits amount; sends 'Debit Successful' to NPCI |
| 14 | NPCI | Receives debit confirmation; sends Credit Instruction to Payee's Bank |
| 15 | Payee's Bank | Credits amount to payee's linked account |
| 16 | Payee's Bank | Sends 'Credit Successful' acknowledgment to NPCI |

### Phase 4: Confirmation
| Step | Actor | Action |
|---|---|---|
| 17 | NPCI | Marks transaction SUCCESS; generates UTR (Unique Transaction Reference) |
| 18 | Payer PSP | Displays success screen: Amount, Payee name, UTR, Date & Time |
| 19 | Payer's Bank | Sends SMS to payer: "INR X debited. UPI Ref: [UTR]" |
| 20 | Payee's Bank | Sends SMS to payee: "INR X credited. UPI Ref: [UTR]" |
| 21 | Payee PSP | Notifies payee's UPI app of incoming credit |

---

## Failure Scenario Analysis

This section documents 7 failure scenarios identified during analysis. Each entry covers: trigger, point of failure, resolution flow, and whether it is safe to retry.

---

### FS-01: Incorrect UPI PIN
- **Risk Level:** Low — no money at risk
- **Trigger:** Payer enters wrong UPI PIN
- **Failure Point:** Phase 3 → Step 12 (Payer's Bank PIN validation)
- **Resolution Flow:**
  1. Bank detects PIN mismatch; rejects with response code ZM (invalid PIN)
  2. NPCI returns failure to Payer PSP
  3. App shows: *"Incorrect UPI PIN. X attempts remaining."*
  4. After 3 consecutive failures: PIN blocked for 24 hours; further attempts return Z6 (PIN tries exceeded)
  5. User must reset PIN via bank's official app
- **Safe to Retry:** ✅ Yes (before 3rd attempt) | ❌ No (after 3rd — must reset first)
- **Analyst Note:** No debit occurs at any point in this scenario. The debit step (Step 13) is never reached.

---

### FS-02: Network Failure — Before NPCI Receives Request
- **Risk Level:** Low — no transaction initiated
- **Trigger:** Internet connection drops before pay request leaves the device or PSP
- **Failure Point:** Phase 2 → Between Step 10 and Step 11
- **Resolution Flow:**
  1. Request never reaches NPCI; no bank involved
  2. App times out; shows: *"Network error. Please check connection and try again."*
  3. No transaction record exists anywhere in the system
- **Safe to Retry:** ✅ Yes — completely safe
- **Analyst Note:** No money moved. No pending state. Retry is safe and immediate.

---

### FS-03: Network Failure — Mid-Transaction (After Bank Debit)
- **Risk Level:** HIGH — money in transit
- **Trigger:** Network drops after payer's bank has debited but before confirmation returns to app
- **Failure Point:** Phase 3 → Between Step 13 and Step 18
- **Resolution Flow:**
  1. Bank has debited the amount; payee bank may or may not have been credited
  2. App shows: *"Transaction Pending — Status Unknown"*
  3. NPCI holds transaction in PENDING state; waits for payee bank response
  4. If payee credited → resolves as SUCCESS
  5. If payee not credited within 48 hours → NPCI initiates automatic reversal
  6. Refund credited to payer's account within 5 business days
- **Safe to Retry:** ❌ No — risk of double debit
- **Analyst Note:** User must check transaction history before retrying. Raising a dispute via UPI app after 48 hours is the correct escalation path.

---

### FS-04: Transaction Timeout
- **Risk Level:** Medium
- **Trigger:** Payer's Bank does not respond to NPCI within the processing window (30 seconds when this study was modelled; NPCI cut Request Pay / Response Pay to 15 seconds from 16 June 2025)
- **Failure Point:** Phase 3 → Step 12 (bank takes too long)
- **Resolution Flow:**
  1. The timeout window expires with no bank response
  2. NPCI marks transaction as DEEMED / TIMED OUT
  3. NPCI triggers automatic reversal process
  4. App shows: *"Transaction timed out. Amount will be reversed if debited."*
  5. Refund (if debit occurred) within 5 business days
  6. UTR generated even for timed-out transactions (for dispute reference)
- **Safe to Retry:** ❌ No — check bank statement first
- **Analyst Note:** User should wait and check statement before initiating a new transaction for the same amount.

---

### FS-05: Insufficient Balance
- **Risk Level:** Low — no money at risk
- **Trigger:** Account balance is less than transaction amount
- **Failure Point:** Phase 3 → Step 12 (balance check)
- **Resolution Flow:**
  1. Bank validates PIN ✓; balance check fails
  2. Bank rejects with response code Z9 (insufficient funds)
  3. App shows: *"Transaction declined — Insufficient balance"*
- **Safe to Retry:** ✅ Yes — after adding funds or reducing amount
- **Analyst Note:** No debit occurs. User can select a different linked account if available.

---

### FS-06: Invalid / Unregistered VPA
- **Risk Level:** None — caught before transaction begins
- **Trigger:** Payer enters a VPA not registered in NPCI's system
- **Failure Point:** Phase 1 → Step 5 (VPA resolution)
- **Resolution Flow:**
  1. NPCI searches VPA registry; not found
  2. Returns: *"This UPI ID is not registered"*
  3. App blocks transaction; prompts user to verify VPA
- **Safe to Retry:** ✅ Yes — after verifying the correct VPA
- **Analyst Note:** Earliest and safest catch point. No transaction initiated; no money involved.

---

### FS-07: Daily Transaction Limit Exceeded
- **Risk Level:** Low — no money at risk
- **Trigger:** Total UPI transactions for the day reach the bank-defined daily limit
- **Failure Point:** Phase 3 → Step 12 (daily limit check)
- **Resolution Flow:**
  1. Bank PIN validation ✓; daily limit check fails
  2. Bank rejects the transaction
  3. App shows: *"Daily UPI transaction limit reached"*
- **Safe to Retry:** ❌ No — not until midnight when limit resets
- **Analyst Note:** Standard daily limit is ₹1 lakh. Some banks allow up to ₹5 lakh for verified accounts. User should use NEFT/RTGS for amounts beyond the limit.

---

## Questions & Clarifications (15)

These are questions an RA would raise before system design begins.

| # | Question |
|---|---|
| Q1 | What is the per-transaction amount limit? Does it vary by bank or is it uniform across UPI? |
| Q2 | What is the maximum number of transactions allowed per day per user? |
| Q3 | How many consecutive incorrect PIN attempts are allowed before lockout? |
| Q4 | How long does the PIN lockout last? Can it be overridden by the bank? |
| Q5 | What is the exact timeout window for bank response, and is it fixed or configurable? (NPCI reduced it from 30 to 15 seconds in June 2025.) |
| Q6 | How long does NPCI wait before initiating auto-reversal for a pending transaction? |
| Q7 | What is the SLA for refund in case of a failed/reversed transaction? |
| Q8 | Can a user link more than one bank account to a single VPA? |
| Q9 | Is the UPI PIN stored anywhere on the device or server — even in encrypted form? |
| Q10 | What happens if the payee's bank is permanently closed or the account is frozen? |
| Q11 | Can a UPI transaction be cancelled after it shows "Success"? |
| Q12 | Are UPI transactions available during banking system maintenance windows? |
| Q13 | What is the escalation path if auto-reversal does not happen within the SLA? |
| Q14 | Does the system support international UPI transfers? If so, which countries? |
| Q15 | What notifications does the system send — push only, or SMS + push + email? |

---

## Software Requirements (Selected)

### Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | The system shall allow a registered user to initiate a UPI payment via VPA, QR code, or UPI-linked mobile number |
| FR-02 | The system shall resolve the entered VPA and display the registered account holder name before proceeding |
| FR-03 | The system shall collect UPI PIN via an encrypted in-app keypad; PIN shall not be stored on device or server |
| FR-04 | The system shall display transaction status (Success / Pending / Failed) within 30 seconds of PIN submission |
| FR-05 | The system shall generate a unique UTR for every processed transaction |
| FR-06 | The system shall display a clear error with remaining retry attempts on an incorrect PIN |
| FR-07 | The system shall block UPI PIN entry for 24 hours after 3 consecutive incorrect attempts |
| FR-08 | The system shall display a "Do NOT retry" warning when a mid-transaction network failure is detected |
| FR-09 | The system shall initiate automatic refund within 48 hours for transactions remaining in PENDING state |
| FR-10 | The system shall reject transactions where the amount exceeds the user's remaining daily limit |
| FR-11 | The system shall allow users to view 90 days of transaction history, filterable by status |
| FR-12 | The system shall provide a dispute/complaint flow accessible from each transaction record |

### Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | The system shall complete standard UPI transactions within 10 seconds under normal load |
| NFR-02 | The system shall maintain 99.9% uptime, 24×7×365 |
| NFR-03 | All UPI PIN data shall be encrypted using NPCI-compliant HSM; no PIN shall appear in any log |
| NFR-04 | The system shall support a minimum of 1 million concurrent transactions across the network |
| NFR-05 | The system shall comply with RBI guidelines and NPCI's UDIR (UPI Dispute and Issue Resolution) framework |

---

## Use Cases (Summary)

| Use Case | Actor | Goal |
|---|---|---|
| UC-01: Send Money via UPI | Payer | Transfer funds to a valid VPA instantly |
| UC-02: Handle Failed / Pending Transaction | Payer + NPCI | Resolve a transaction stuck in failure or pending state |
| UC-03: Reset Blocked UPI PIN | Payer | Regain UPI access after PIN block via card-based verification |

---

## Test Cases (Summary — 12 Cases)

| ID | Scenario | Type | Safe to Retry |
|---|---|---|---|
| TC-01 | Valid UPI transfer — all inputs correct | Happy Path | ✅ |
| TC-02 | Transfer via QR code scan | Alternate Path | ✅ |
| TC-03 | One wrong PIN — first attempt | Negative | ✅ |
| TC-04 | Three wrong PINs — lockout triggered | Negative | ❌ (reset required) |
| TC-05 | Insufficient balance | Negative | ✅ |
| TC-06 | Invalid / unregistered VPA | Negative | ✅ |
| TC-07 | Daily limit exceeded | Negative | ❌ (wait for midnight) |
| TC-08 | Network failure before request sent | Edge Case | ✅ |
| TC-09 | Network failure after bank debit | Edge Case | ❌ (check status first) |
| TC-10 | Transaction timeout — bank unresponsive | Edge Case | ❌ (check statement first) |
| TC-11 | Transfer amount of ₹0 | Edge Case | ✅ (blocked at input) |
| TC-12 | Transfer exceeds per-transaction limit | Edge Case | ❌ (use NEFT/RTGS) |

---

## Key Concepts Documented

| Term | Definition |
|---|---|
| **VPA** | Virtual Payment Address — alias (e.g., name@upi) mapped to a bank account; protects actual account number |
| **UTR** | Unique Transaction Reference — 12-digit ID generated by NPCI for every transaction; used for disputes |
| **PSP** | Payment Service Provider — the UPI app + bank acting as the interface layer |
| **NPCI** | National Payments Corporation of India — operates and regulates the UPI infrastructure |
| **HSM** | Hardware Security Module — encrypts UPI PIN at the device level; PIN never transmitted in plain text |
| **DEEMED** | Status given to a transaction when the bank timeout window expires; triggers auto-reversal |
| **UDIR** | UPI Dispute and Issue Resolution framework — RBI-mandated process for handling UPI complaints |

---

## Skills Demonstrated

- End-to-end process mapping across multi-actor systems
- Failure scenario identification with resolution flow documentation
- Functional and non-functional requirement writing
- Use case definition with alternate and exception flows
- Test case design covering happy path, negative tests, and edge cases
- System actor identification and responsibility mapping

---

## References

- [UPI response codes (Cashfree)](https://www.cashfree.com/docs/payments/manage/payment-methods/upi-error-codes): ZM, Z6, Z9
- [NPCI response-time changes, June 2025 (Angel One)](https://www.angelone.in/news/personal-finance/upi-gets-faster-npci-cuts-response-time-for-payments-status-checks-and-reversals)

---

*Case study prepared by Nithish Kumar V as part of Requirements Analyst portfolio.*  
*Contact: its.nithishnk@gmail.com | LinkedIn: linkedin.com/in/nithishkumar246*
