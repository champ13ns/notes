# Day 16 — Banking Technology, Digital Payments, Fintech and Cybersecurity

**Exam:** IBPS RRB Officer Scale II — IT Officer  
**Updated:** 8 December 2026  
**Coverage:** Core concepts + selected regulatory and technology developments through 8 December 2026  
**Suggested study time:** 60–75 minutes + 15 minutes for the practice test

> **Study objective:** Understand how money moves through India's payment systems, how banks use digital lending and data-sharing infrastructure, and how they protect customers and systems. The emphasis is on concepts, regulator/product pairs, important limits, and recent RBI directions. This is not a software-engineering chapter; learn the banking purpose behind each technology.

## Table of Contents

1. [India's digital payment ecosystem](#1-indias-digital-payment-ecosystem)
2. [UPI and its important features](#2-upi-and-its-important-features)
3. [Other payment systems](#3-other-payment-systems)
4. [Cards, PPIs and payment intermediaries](#4-cards-ppis-and-payment-intermediaries)
5. [CBDC — Digital Rupee](#5-cbdc--digital-rupee)
6. [Account Aggregator and Open Finance](#6-account-aggregator-and-open-finance)
7. [Digital lending, fintech and rural banking](#7-digital-lending-fintech-and-rural-banking)
8. [Cybersecurity and fraud prevention](#8-cybersecurity-and-fraud-prevention)
9. [AI and emerging technology in banking](#9-ai-and-emerging-technology-in-banking)
10. [Important 2026 updates](#10-important-2026-updates)
11. [Rapid revision](#11-rapid-revision)
12. [Timed practice test](#12-timed-practice-test)
13. [Official references](#13-official-references)

---

## 1. India's digital payment ecosystem

### 1.1 Who does what?

| Organisation | Role |
| --- | --- |
| RBI | Regulates and oversees banks, payment systems and payment system operators under applicable laws |
| NPCI | Operates major retail payment systems such as UPI, IMPS, RuPay, AePS, NACH and NETC |
| Banks | Maintain customer accounts, authenticate customers and participate in payment systems |
| Payment System Operator (PSO) | Operates an authorised payment system |
| Payment Aggregator (PA) | Collects payments from customers on behalf of merchants and settles funds to merchants |
| Payment Gateway (PG) | Provides technology infrastructure to route/process payments; does not itself handle funds |
| CERT-In | National nodal agency for responding to specified cybersecurity incidents |
| NABARD | Supports and supervises the rural banking ecosystem within its statutory role; supports RRB technology and development initiatives |

**NPCI:** National Payments Corporation of India. It is an umbrella organisation for retail payment and settlement systems in India. It was established in 2008 as an initiative of RBI and the Indian Banks' Association (IBA).

**Legal base:** The Payment and Settlement Systems Act, 2007 (PSS Act) provides the statutory framework for regulation and supervision of payment systems by RBI. A person cannot commence or operate a payment system in India without RBI authorisation, except where the Act provides otherwise.

### 1.2 Payment systems at a glance

| System | Full form / operator | What it is used for | Settlement character |
| --- | --- | --- | --- |
| UPI | Unified Payments Interface / NPCI | Instant mobile payments between bank accounts and eligible linked instruments | Real-time, 24×7 |
| IMPS | Immediate Payment Service / NPCI | Instant interbank transfer | Real-time, 24×7 |
| NEFT | National Electronic Funds Transfer / RBI | Electronic funds transfer between bank accounts | Half-hourly batches, 24×7 |
| RTGS | Real Time Gross Settlement / RBI | High-value, time-critical bank transfers | Real-time, transaction-by-transaction, 24×7 |
| AePS | Aadhaar Enabled Payment System / NPCI | Basic banking through Aadhaar authentication at a Business Correspondent | Transaction-based |
| NACH | National Automated Clearing House / NPCI | Bulk and recurring credit/debit payments | Batch-based |
| BBPS / Bharat Connect | Bharat Bill Payment System / NPCI ecosystem | Interoperable bill payments | Standardised bill-payment system |
| NETC | National Electronic Toll Collection / NPCI | FASTag-based electronic toll collection | Electronic toll payment |
| RuPay | Domestic card payment network / NPCI | Debit, credit and prepaid card transactions | Card-network settlement |
| TReDS | Trade Receivables Discounting System | Financing MSME trade receivables | Invoice/receivable financing |

### 1.3 NEFT vs RTGS vs IMPS vs UPI

| Feature | NEFT | RTGS | IMPS | UPI |
| --- | --- | --- | --- | --- |
| Operator | RBI | RBI | NPCI | NPCI |
| Availability | 24×7 | 24×7 | 24×7 | 24×7 |
| Processing | Half-hourly batches | Real-time gross | Immediate | Immediate |
| Minimum amount | No RBI-prescribed minimum | ₹2 lakh | No general minimum | No general minimum |
| Maximum | No RBI-prescribed upper limit; bank limits may apply | No RBI-prescribed upper limit | Common retail limit up to ₹5 lakh; channel/bank conditions apply | General limit commonly ₹1 lakh; higher limits for specified categories and use cases |
| Typical use | Regular account transfer | High-value transfer | Immediate account transfer | Mobile/QR/VPA payments |

**RTGS example:** You need to transfer ₹8 lakh to a property seller. RTGS is designed for high-value transfers; its minimum is ₹2 lakh.

**NEFT example:** You send ₹20,000 to a family member. NEFT processes the payment in half-hourly batches rather than as an individual real-time gross settlement.

**UPI example:** You scan a shop's QR code and pay ₹450 from your linked account. The payment is authorised through the UPI app and processed through the UPI ecosystem.

**Exam traps:**
- RTGS = Real Time Gross Settlement, not batch settlement.
- NEFT is available 24×7, but it still operates in half-hourly batches.
- IMPS and UPI are different NPCI products.
- RBI operates NEFT and RTGS; NPCI operates UPI and IMPS.
- RTGS has a minimum of ₹2 lakh; NEFT has no RBI-prescribed minimum.
- Bank-specific limits may be lower than the system-level limit.

---

## 2. UPI and its important features

### 2.1 What is UPI?

UPI is an instant payment system developed by NPCI. It allows a customer to transfer money between participating bank accounts through a mobile application, using a UPI ID (also called a Virtual Payment Address or VPA), mobile number, account details or QR code, depending on the supported flow.

**Simple example:** Your UPI ID is sachin@bank. A friend sends ₹500 to that ID. The UPI system routes the instruction between the participating banks. The money moves between the relevant bank accounts; the UPI ID is an addressing method, not a separate bank account.

### 2.2 Important UPI participants

| Participant | Role |
| --- | --- |
| Remitter / payer bank | Bank account from which money is debited |
| Beneficiary / payee bank | Bank account receiving the money |
| PSP bank | Bank providing the payment service provider arrangement |
| TPAP | Third-Party Application Provider offering a UPI app under a PSP bank arrangement |
| NPCI | Operates UPI, provides the common switching and rules framework |
| Customer | Payer or payee |

A TPAP does not become a bank merely because it offers a UPI application. The underlying bank account is maintained by the bank.

### 2.3 UPI safety — very important

- A UPI PIN is used to authorise a debit/payment, not to receive money.
- Scanning a QR code to pay someone can result in money leaving your account.
- You do not need to enter a UPI PIN merely to receive money.
- Never share a UPI PIN, OTP or screen-sharing access.
- A collect request is a request for the payer to approve a debit; it is not proof that money has been received.
- Check the beneficiary name and amount before authorising.
- A successful-looking screenshot is not proof of credit. Check the bank/app transaction status.

**Common fraud trap:** A fraudster says, "I am sending you money; scan this QR code and enter your UPI PIN to receive it." That is a red flag. Entering the PIN authorises a payment/debit.

### 2.4 Important UPI variants and features

| Feature | Purpose / key fact |
| --- | --- |
| UPI Lite | Small-value payments with an on-device balance; reduces the need for a UPI PIN for each eligible small payment |
| UPI Lite X | Enables eligible offline small-value payments using near-field communication (NFC) |
| UPI 123PAY | Enables UPI payments for feature-phone users through supported methods such as IVR, missed call, proximity sound and feature-phone app flows |
| UPI AutoPay | Recurring payments through UPI mandates, such as subscriptions and bills |
| UPI Circle | Allows a primary user to delegate specified UPI payment authority to a trusted secondary user |
| RuPay Credit Card on UPI | Enables eligible RuPay credit cards to be linked to UPI for merchant payments |
| UPI Tap & Pay | NFC-based payment by tapping a compatible device on a compatible terminal/tag |
| UPI International | Enables UPI use/acceptance in selected overseas markets and supported cross-border use cases |

### 2.5 Limits worth remembering

| Feature | Important limit / rule |
| --- | --- |
| UPI Lite | ₹1,000 per transaction; maximum wallet balance ₹5,000 |
| UPI 123PAY | Per-transaction limit enhanced to ₹10,000 |
| UPI Tap & Pay | NPCI describes one-tap payments up to ₹5,000; above this, UPI PIN entry is required |
| UPI Circle Full Delegation on BHIM | Primary user can authorise a secondary user within a monthly spending limit up to ₹15,000; product/app conditions apply |
| General UPI | Common general limit is ₹1 lakh per transaction; specified categories have higher limits and banks may apply lower limits |

**Do not mix limits:** UPI Lite's ₹5,000 is the maximum wallet balance, not the per-transaction limit. UPI 123PAY's ₹10,000 is a per-transaction limit. Some categories such as tax, hospital/education and capital-market payments have separate higher limits under applicable NPCI/RBI rules.

### 2.6 RuPay Credit Card on UPI

- Eligible RuPay credit cards can be linked to a UPI ID.
- Customers can pay participating merchants by scanning a UPI QR code.
- The transaction is authenticated using a UPI PIN.
- It is intended for merchant payments.
- P2P transfers, card-to-card payments and cash withdrawals are not permitted through this facility.
- It does not mean that every credit card network can be linked to UPI.

**Remember:** RuPay is a card network; UPI is an account/payment interface. They are not the same thing.

---

## 3. Other payment systems

### 3.1 AePS — Aadhaar Enabled Payment System

AePS allows a customer to perform basic banking transactions through a Business Correspondent (BC) or micro-ATM using Aadhaar authentication.

Common services:
- Cash withdrawal
- Cash deposit
- Balance enquiry
- Mini statement
- Aadhaar-to-Aadhaar fund transfer, where supported

**Example:** A rural customer visits a BC with a micro-ATM, provides the Aadhaar number and selects the bank. The customer authenticates through the supported biometric method and withdraws cash.

**Important distinction:** Aadhaar authentication identifies/authenticates the customer. The Aadhaar mapper helps route eligible Aadhaar-based benefit credits to the mapped bank account. They are related but different concepts.

### 3.2 NACH — National Automated Clearing House

NACH is an NPCI-operated system for bulk, repetitive and periodic payments.

Examples:
- Government benefit credits
- Salary or pension credits
- Dividend payments
- Loan EMI debits
- Insurance premium debits
- Utility bill collections

**Credit vs Debit:**
- NACH Credit: money is pushed to many beneficiaries (e.g., subsidy).
- NACH Debit: money is collected from many customers (e.g., EMI).

### 3.3 BBPS / Bharat Connect

Bharat Bill Payment System (BBPS), branded as Bharat Connect, is an interoperable bill-payment ecosystem.

It helps customers pay bills across participating billers and channels. Typical categories include electricity, water, gas, telecom, DTH, FASTag recharge and other supported billers.

- NPCI's subsidiary NBBL operates the central unit.
- RBI regulates the payment-system framework.
- Interoperability allows a customer to use a participating channel to pay a biller connected through the system.

### 3.4 NETC and FASTag

- NETC = National Electronic Toll Collection.
- FASTag uses Radio Frequency Identification (RFID) technology.
- A tag is affixed to the vehicle.
- At an enabled toll plaza, the tag is read and the linked payment instrument is debited according to the system flow.
- NPCI operates the NETC ecosystem.

**Exam trap:** FASTag is not GPS-based toll deduction. The core tag technology is RFID.

### 3.5 e-RUPI

e-RUPI is a person- and purpose-specific digital voucher.

- It is a prepaid voucher delivered through an SMS string or QR code.
- It can be redeemed at participating merchants/service providers for the specified purpose.
- It does not require the beneficiary to have a bank account or a digital payment app in every use case.
- It is not the same as CBDC or UPI.
- NPCI developed the voucher solution with participating banks and other stakeholders.

**Example:** A sponsor issues a voucher for a specific healthcare service. The beneficiary redeems it at an eligible service provider.

### 3.6 TReDS

TReDS = Trade Receivables Discounting System.

It is an electronic platform for financing trade receivables of Micro, Small and Medium Enterprises (MSMEs).

**Simple example:**
1. An MSME supplies goods worth ₹5 lakh to a large buyer.
2. The buyer accepts the invoice.
3. The MSME uploads the receivable on a TReDS platform.
4. Financiers submit bids to discount the invoice.
5. The MSME receives funds before the invoice's due date, less the discount/financing cost.
6. The buyer pays the financier on the due date.

**Remember:** TReDS improves MSME working capital. It is invoice/receivable financing, not a retail payment app.

---

## 4. Cards, PPIs and payment intermediaries

### 4.1 Card networks

| Network | Origin / role |
| --- | --- |
| RuPay | India's domestic card payment network, operated by NPCI |
| Visa | International card network |
| Mastercard | International card network |
| American Express | Card network and issuer in many markets |
| Discover / Diners Club | International card network family |

A card issuer (usually a bank) issues the card to the customer. A card network provides the rules, routing and network infrastructure. An acquiring bank/merchant acquirer enables a merchant to accept card payments.

### 4.2 Tokenisation

Tokenisation replaces sensitive card details with a unique alternate code called a token.

**Example:** A customer saves a card on an online shopping app. Instead of storing the actual card number for future transactions, the system uses a token associated with the card, merchant/token requestor and relevant device or context.

| Term | Meaning |
| --- | --- |
| Token | Substitute value used instead of actual card credentials |
| Tokenisation | Replacing actual card details with a token |
| De-tokenisation | Converting a token back to actual card details through an authorised process |
| Token Service Provider (TSP) | Entity responsible for tokenisation/de-tokenisation services |
| Card-on-File Token (CoFT) | Token used for a card stored for future transactions with a merchant |
| Device Token | Token associated with a card, token requestor and identified device |

**Why useful?** If a merchant's database is compromised, a token is less useful to an attacker than the actual card number, because it is restricted to its permitted context.

Tokenisation is not encryption. Encryption transforms data using a cryptographic key; tokenisation substitutes a different identifier.

### 4.3 PPI — Prepaid Payment Instrument

A PPI stores value that can be used to make payments.

Examples include eligible prepaid wallets and prepaid cards.

| Category | Basic idea |
| --- | --- |
| Closed-system PPI | Used only for goods/services of the issuing entity; not a payment system requiring RBI authorisation under the PPI framework |
| Small PPI | Lower-KYC prepaid instrument subject to prescribed limits and restrictions |
| Full-KYC PPI | Issued after completion of full KYC; subject to applicable RBI limits and rules |

**PPI vs bank account:** A bank account is a deposit account with a bank. A prepaid wallet stores prepaid value under the PPI framework. The legal and regulatory treatment is different.

### 4.4 Payment Aggregator vs Payment Gateway

| Feature | Payment Aggregator (PA) | Payment Gateway (PG) |
| --- | --- | --- |
| Main role | Facilitates collection of customer payments and settlement to merchants | Provides technology infrastructure to route/process payments |
| Handles funds? | Yes, as part of the aggregation/settlement flow | No, not merely by providing gateway technology |
| Example | Merchant checkout service collecting funds before settlement | Secure payment-routing technology between merchant and payment participants |
| RBI authorisation | Non-bank PAs require RBI authorisation under applicable framework; banks operate under their applicable permissions | A PG that only provides technology and does not handle funds is treated differently |

**Exam trap:** A PA handles/settles funds; a PG routes payment data/transactions without itself handling funds.

### 4.5 Payment Aggregator — Cross Border (PA-CB)

A PA-CB aggregates cross-border payments for permitted current-account transactions through e-commerce mode.

- Inward PA-CB: foreign funds come into India for an onboarded Indian merchant/exporter.
- Outward PA-CB: payments move from India to an overseas merchant for a permitted import/current-account transaction.
- PA-CB activity is subject to RBI's PA directions and FEMA requirements.
- Prohibited transactions are not made permissible merely because a PA is involved.

RBI's consolidated PA Master Direction was issued on 15 September 2025 and updated on 11 November 2026.

---

## 5. CBDC — Digital Rupee

### 5.1 What is CBDC?

CBDC = Central Bank Digital Currency.

India's CBDC is the **Digital Rupee (e₹)**, issued by RBI in digital form. It is a digital form of sovereign currency and is a direct liability of the central bank.

**Simple comparison:** A bank deposit is a liability of the commercial bank. Digital Rupee is a liability of RBI, just like physical currency is central bank money.

### 5.2 Retail vs Wholesale CBDC

| Feature | Retail CBDC (e₹-R) | Wholesale CBDC (e₹-W) |
| --- | --- | --- |
| Users | General public / consumers and merchants in pilot | Banks and other eligible financial institutions |
| Main use | Everyday payments | Interbank and financial-market settlement use cases |
| Wallet | Retail CBDC wallet | Institutional/wholesale arrangements |
| Pilot began | December 2022 | November 2022 |
| Example | Person-to-person or merchant payment | Settlement of eligible government securities transactions |

### 5.3 CBDC vs UPI vs cryptocurrency

| Feature | Digital Rupee | UPI | Cryptocurrency |
| --- | --- | --- | --- |
| What is it? | Digital central bank money | Payment interface/system | Privately issued/decentralised crypto asset (depending on design) |
| Issuer | RBI | No currency issuance; NPCI operates the system | Depends on the crypto protocol/issuer |
| Value | At par with physical rupee | Transfers value in linked accounts/instruments | Market-determined; can be volatile |
| Liability | RBI | Underlying bank/PPI issuer | Not a liability of RBI |
| Legal status | Sovereign currency | Regulated payment system | Not legal tender in India merely because it can be traded |
| Typical use | Digital cash-like payments | Account-based instant payments | Crypto-asset transfer/trading |

### 5.4 Important CBDC facts

- Retail and wholesale pilots are ongoing.
- e₹ is stored in a digital wallet provided by participating banks/non-banks.
- Retail CBDC can support P2P and P2M payments.
- e₹ is at par with physical rupee.
- It is not the same as a UPI transaction.
- RBI's October 2026 FAQ describes the ongoing pilot in retail and wholesale segments.

**Exam trap:** UPI is a payment system; CBDC is money itself in digital form.

---

## 6. Account Aggregator and Open Finance

### 6.1 What is an Account Aggregator?

An Account Aggregator (AA) is an RBI-regulated NBFC that facilitates consent-based sharing of a customer's financial information between financial institutions.

**Simple example:** You apply for a loan. Instead of downloading bank statements from several banks and uploading them manually, you can provide consent through an AA. The AA facilitates secure sharing of the permitted financial data with the lender.

### 6.2 Important participants

| Term | Full form | Role |
| --- | --- | --- |
| AA | Account Aggregator | Facilitates consent-based financial data sharing |
| FIP | Financial Information Provider | Institution holding the customer's financial information |
| FIU | Financial Information User | Institution requesting data for a permitted purpose |
| Consent Artefact | Digital record of consent | Defines what data, purpose, duration and other permitted conditions apply |

Examples:
- Bank holding a savings account = FIP.
- NBFC/bank seeking data for a loan application = FIU.
- AA = consent and secure data-sharing intermediary.

**Important:** AA is not a lender, does not decide loan eligibility and is not meant to store or use customer financial information for its own purposes. The customer controls the consent.

### 6.3 AA vs UPI

| Account Aggregator | UPI |
| --- | --- |
| Shares financial information with consent | Transfers money / initiates payments |
| Data-sharing framework | Payment system |
| FIP and FIU are key participants | Payer bank and payee bank are key participants |
| Does not itself move money | Moves payment instructions/funds through the payment ecosystem |

### 6.4 RBI's 2026 AA developments

- **7 October 2026:** RBI announced interoperability among NBFC-Account Aggregators. A customer is expected to be able to access/share financial information across participating FIPs through an NBFC-AA of their choice.
- RBI also announced facilitation for SEBI-regulated depositories to include bank deposit information in a Consolidated Account Statement (CAS) through NBFC-AAs.
- These measures were expected to be implemented by **31 December 2026**.
- **4 December 2026:** RBI proposed expanding AA coverage to information relating to joint deposit accounts and accounts held by legal entities.

**Status trap:** The October and December announcements are not all the same thing. The October measures were announced for implementation by 31 December; the 4 December expansion was a proposal with further regulatory steps to follow.

---

## 7. Digital lending, fintech and rural banking

### 7.1 Digital lending

Digital lending is a remote and largely automated process using technology for customer acquisition, credit assessment, loan approval, disbursement, recovery and servicing.

**Example:** A farmer applies for a small business loan through an RRB's mobile application. The bank uses permitted information to assess the application, approves the loan, disburses funds and services repayments digitally.

### 7.2 Key terms

| Term | Meaning |
| --- | --- |
| RE | Regulated Entity, such as a bank or NBFC |
| LSP | Lending Service Provider; an agent providing one or more lending-related services to the RE |
| DLA | Digital Lending App / Platform used to facilitate digital lending |
| KFS | Key Facts Statement; standardised disclosure of important loan terms |
| APR | Annual Percentage Rate; annualised cost of credit including applicable charges |
| DLG / FLDG | Default Loss Guarantee / First Loss Default Guarantee; an arrangement where an eligible entity provides specified loss protection to a lender |
| DLA directory | RBI-related reporting/public directory framework for digital lending apps, intended to help identify apps reported by regulated entities |

### 7.3 Digital lending safeguards

- The bank/regulated lender remains responsible for its lending activity, including activity carried out through an LSP.
- Loan disbursal and repayment should flow directly between the borrower and the regulated lender, subject to permitted exceptions.
- LSPs should not control the flow of funds through their own pass-through/pool accounts.
- The borrower must receive a KFS with key loan terms and APR.
- The borrower must be offered a cooling-off period of at least one day, during which exit is permitted by paying principal and proportionate APR without a penalty; a disclosed reasonable one-time processing fee may be retained where permitted.
- Customer data must be collected and used according to applicable consent, privacy and storage requirements.
- The regulated lender must provide grievance redressal; outsourcing does not transfer regulatory responsibility.

### 7.4 RRB-specific regulatory point

For an IBPS RRB exam, do not rely only on a generic commercial-bank digital lending summary.

RBI issued the **Regional Rural Banks – Credit Facilities Directions, 2025**, which contain a separate chapter on Digital Lending. The directions were updated on 1 April 2026.

This is the RRB-specific reference for:
- Bank–LSP arrangements
- Borrower protection and disclosures
- Technology and data requirements
- Reporting of credit information and DLAs
- Loss-sharing / DLG arrangements

The general Digital Lending Directions, 2025 and the RRB-specific Credit Facilities Directions have different stated applicability. Always check the regulated-entity category before applying a direction.

### 7.5 DLG / FLDG

A DLG is a contractual arrangement in which an eligible third party guarantees to compensate a regulated lender for a specified portion of losses from default in a loan portfolio.

**Example:** A fintech partners with a bank to source loans and provides an eligible first-loss guarantee. If a covered loan defaults, the guarantee may compensate the bank within the agreed and permitted cap.

Remember:
- DLG does not remove the bank's responsibility for underwriting and risk management.
- It is not a guarantee that every borrower will repay.
- RBI's framework generally caps DLG cover at 5% of the specified loan portfolio, subject to the applicable conditions.
- A fintech app is not automatically authorised to lend merely because it partners with a bank.

### 7.6 Unified Lending Interface (ULI)

ULI is a technology platform/initiative intended to make credit delivery more seamless by enabling lenders to access relevant digital information from multiple sources with appropriate consent.

Possible data sources include:
- Land records
- Dairy/animal husbandry-related information
- Government databases
- Other verified data sources relevant to credit assessment

**Example:** A farmer with limited conventional credit history applies for a loan. With consent, a lender may use relevant digitised land or other permitted data to make a better-informed credit decision.

ULI is not itself a bank, a loan product or a credit bureau.

### 7.7 OCEN

OCEN = Open Credit Enablement Network.

It is an open digital architecture concept intended to connect lenders, loan-service providers and marketplaces to make credit more accessible. It is not a bank or a regulator.

**ULI vs OCEN:** Both relate to digital credit enablement, but ULI is an RBI-led public technology initiative focused on frictionless access to verified data for lending, whereas OCEN is an open protocol/architecture concept for connecting credit participants.

---

## 8. Cybersecurity and fraud prevention

### 8.1 Common banking cyber threats

| Threat | How it works | Prevention |
| --- | --- | --- |
| Phishing | Fake email/message/webpage steals credentials | Verify domain; do not open suspicious links |
| Smishing | Phishing through SMS | Do not trust urgent payment/KYC links |
| Vishing | Fraud through phone calls | Never disclose OTP, PIN or passwords |
| SIM swap | Fraudster obtains control of a victim's mobile number | Contact telecom operator/bank quickly; protect identity credentials |
| QR-code fraud | Victim scans a malicious payment QR or approves a collect request | Remember: scanning to pay can debit your account |
| Remote-access fraud | Victim installs an app that lets a fraudster control the device | Do not install screen-sharing/remote-access apps at a stranger's request |
| Malware / keylogger | Malicious software captures credentials or activity | Updated devices, endpoint security and trusted apps |
| Account takeover | Attacker gains control of an account | MFA, device binding, anomaly detection and alerts |
| Money mule account | Account is used to receive or transfer illicit funds | Transaction monitoring, KYC, early warning signals |
| API abuse | Attackers exploit weak authentication, authorisation or business logic in APIs | Strong API authentication, rate limits, monitoring and secure development |

### 8.2 Important security controls

| Control | Meaning |
| --- | --- |
| MFA | Multi-Factor Authentication: two or more independent authentication factors |
| AFA | Additional Factor of Authentication for payment transactions |
| Encryption | Protects data by making it unreadable without the correct key |
| Tokenisation | Replaces sensitive data with a token |
| Hashing | One-way transformation commonly used for password verification and integrity checks |
| RBAC | Role-Based Access Control |
| Least privilege | Give a user/service only the permissions needed for its task |
| SIEM | Security Information and Event Management; centralises and analyses security logs |
| SOC | Security Operations Centre; team/function that monitors and responds to security events |
| EDR | Endpoint Detection and Response |
| WAF | Web Application Firewall |
| IDS / IPS | Intrusion Detection System / Intrusion Prevention System |
| DLP | Data Loss Prevention |
| Secure SDLC | Security checks integrated throughout the software development lifecycle |

**Encryption vs hashing vs tokenisation:**
- Encryption is reversible with the correct key.
- Hashing is designed to be one-way.
- Tokenisation substitutes an alternate identifier for sensitive data.

### 8.3 CERT-In directions — important numbers

CERT-In issued directions under Section 70B of the Information Technology Act on **28 April 2022**.

| Requirement | Key fact |
| --- | --- |
| Reporting of specified cyber incidents | Within **6 hours** of noticing the incident or being informed of it |
| ICT system logs | Maintain securely for a rolling period of at least **180 days** |
| Log location | Maintain logs within Indian jurisdiction |
| Time synchronisation | Synchronise ICT system clocks with NIC/NPL or traceable time sources |
| Point of Contact | Covered entities must designate a Point of Contact for CERT-In communication |

These are CERT-In requirements for covered entities; they are not merely an RBI circular. Banks and other covered organisations must follow the applicable directions.

**Incident response sequence:** Detect → contain → preserve evidence/logs → report → investigate → recover → learn and improve.

### 8.4 Business Continuity Plan (BCP) and Disaster Recovery (DR)

| Term | Meaning |
| --- | --- |
| BCP | Business Continuity Plan — how critical business services continue during disruption |
| DR | Disaster Recovery — restoring IT systems, applications and data after disruption |
| RTO | Recovery Time Objective — target time to restore a service |
| RPO | Recovery Point Objective — maximum acceptable data-loss window measured in time |
| High Availability (HA) | Design that keeps a service available despite component failures |
| Backup | Copy of data/system state used for recovery |
| Failover | Switching service to a standby system/site |

**Example:** A bank sets an RTO of 2 hours and an RPO of 15 minutes for a critical payment application.
- It aims to restore the application within 2 hours.
- It aims to lose no more than 15 minutes of data.

Lower RTO/RPO targets generally require stronger and more expensive recovery arrangements.

### 8.5 RBI's 2026 cybersecurity and fraud directions — applicability matters

- **31 July 2026:** RBI issued new Cybersecurity, Technology: Risk, Resilience and Assurance Framework Directions and Digital Payment Security Controls Directions for specified categories, including commercial banks. The commercial-bank framework was updated on 1 October 2026.
- **5 November 2026:** RBI consolidated directions on Cyber Resilience and Digital Payment Security Controls for authorised non-bank Payment System Operators.
- **31 July 2026:** RBI issued separate Regional Rural Banks – Fraud Risk Management Directions, 2026. These cover fraud prevention, early warning signals, red-flagging and reporting.
- RRBs have their own category-specific master directions. Do not automatically apply every commercial-bank IT/cyber direction to RRBs just because the subject sounds similar.
- For RRB-specific fraud controls, use the RRB Fraud Risk Management Directions, 2026 and the RRB KYC Directions, 2025 as updated on 27 November 2026.

**IT Officer exam angle:** Know the regulator, date, regulated-entity category, purpose and whether a document is a final direction, draft or announcement.

---

## 9. AI and emerging technology in banking

### 9.1 Uses of AI in banking

| Use case | Example |
| --- | --- |
| Fraud detection | Identify unusual transactions in real time |
| Credit scoring | Analyse permitted data to assess credit risk |
| Customer service | Chatbots and multilingual assistants |
| AML monitoring | Identify suspicious transaction patterns |
| Document processing | Extract information from KYC and loan documents |
| Risk management | Forecast defaults, liquidity needs or operational risks |
| Personalisation | Suggest relevant products based on permitted customer data |

### 9.2 Risks of AI in banking

- **Bias:** A model may unfairly disadvantage a group because of biased training data or design.
- **Lack of explainability:** A bank may struggle to explain why a model rejected a loan.
- **Hallucination:** A generative AI system may produce false information confidently.
- **Model drift:** Model performance declines as data or real-world patterns change.
- **Privacy risk:** Sensitive financial data may be exposed or used improperly.
- **Third-party risk:** Dependence on an external model/cloud provider may create concentration and continuity risks.
- **Cyber risk:** AI systems may be manipulated through adversarial inputs, prompt injection or data poisoning.

**Important principle:** The regulated financial institution remains accountable for the services and decisions it offers, even when it uses an external technology provider or AI model.

### 9.3 RBI FREE-AI Committee Report

FREE-AI = Framework for Responsible and Ethical Enablement of Artificial Intelligence in the Financial Sector.

- RBI committee constituted: 26 December 2024.
- Report submitted/published: 13 August 2025.
- Seven guiding Sutras.
- Six strategic pillars.
- 26 recommendations.

**Seven Sutras:**

1. Trust is the Foundation
2. People First
3. Innovation over Restraint
4. Fairness and Equity
5. Accountability
6. Understandable by Design
7. Safety, Resilience and Sustainability

**Six pillars:**
- Innovation enablement: Infrastructure, Policy and Capacity.
- Risk mitigation: Governance, Protection and Assurance.

This report is an important policy framework for responsible AI in finance. Do not describe every recommendation as a binding RBI regulation.

### 9.4 Other emerging technologies

| Technology | Banking use |
| --- | --- |
| Blockchain / Distributed Ledger Technology | Shared records, trade finance, settlement experiments |
| Cloud computing | Scalable infrastructure and hosted services |
| API banking | Secure system-to-system integration |
| Biometrics | Fingerprint/face-based identity verification |
| IoT | Connected devices, wearables and sensor-based services |
| Machine Learning | Pattern recognition and prediction |
| Generative AI | Text, voice and document generation; customer support |
| Open Banking / Open Finance | Consent-based sharing and integration of financial services |

---

## 10. Important 2026 updates

### 10.1 RBI — Digital Payments (Card-based Transaction) Directions, 2026

**Date:** 27 November 2026

RBI consolidated 25 earlier circulars into a single direction covering card-based payments.

Key areas:
- Card-related standards and arrangements with card networks.
- Additional Factor of Authentication (AFA) and specified relaxation for small-value card-present transactions.
- Customer controls over cards.
- Card tokenisation and device tokenisation.
- Card-on-File Tokenisation through merchants and card issuers.
- Restriction on storage of actual card data.
- Debit-card Merchant Discount Rate (MDR).
- Customer awareness and protection.

The directions became effective immediately on issuance and apply to payment system providers and participants, including banks and non-banks, under the PSS Act.

**Exam trap:** Tokenisation does not mean the actual card data can be stored by any merchant. The direction continues to regulate storage and tokenisation.

[Official RBI directions](https://www.rbi.org.in/scripts/BS_ViewMasterDirections.aspx?id=13760).

### 10.2 RBI — Cyber resilience for non-bank Payment System Operators

**Date:** 5 November 2026

RBI issued consolidated Master Directions on Cyber Resilience and Digital Payment Security Controls for non-bank Payment System Operators.

Purpose:
- Improve resilience against information-system and cybersecurity risks.
- Consolidate earlier directions and subsequent changes into one reference.
- Strengthen digital payment security, governance and incident response.

**Do not confuse:** These directions are for authorised non-bank PSOs. They are not the same as the separate RRB Fraud Risk Management Directions.

[Official RBI master direction](https://www.rbi.org.in/Scripts/BS_ViewMasterDirections.aspx?id=13751).

### 10.3 RBI — Payment Aggregator Master Direction update

**Latest update:** 11 November 2026

RBI's Master Direction on Regulation of Payment Aggregators consolidates rules for:
- Online Payment Aggregators (PA-O)
- Physical Payment Aggregators (PA-P)
- Cross-Border Payment Aggregators (PA-CB)

It covers authorisation, capital requirements, governance, dispute management, fraud prevention, KYC/due diligence and escrow accounts.

[Official RBI Master Direction](https://rbi.org.in/SCRIPTS/BS_ViewMasDirections.aspx?id=12896).

### 10.4 Account Aggregator changes — October and December 2026

| Date | Announcement | Status |
| --- | --- | --- |
| 7 October | Interoperability among NBFC-AAs | Announced for implementation by 31 Dec 2026 |
| 7 October | Bank deposit information to be included in eligible SEBI-regulated depository Consolidated Account Statements through NBFC-AA | Announced for implementation by 31 Dec 2026 |
| 4 December | Expand AA data coverage to joint deposit accounts and legal-entity deposit accounts | Proposal announced; further directions to follow |

[7 October RBI statement](https://rbi.org.in/scripts/BS_PressReleaseDisplay.aspx?prid=63743) · [4 December RBI statement](https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=64118).

### 10.5 RRB-specific updates to remember

| Date | Direction / development | Why it matters |
| --- | --- | --- |
| 31 July 2026 | RRB Fraud Risk Management Directions, 2026 | Fraud governance, early warning signals, red-flagging and reporting |
| 27 November 2026 | RRB KYC Amendment Directions | SOP for suspicious/money-mule accounts and temporary debit holds |
| 1 July 2027 | Money-mule SOP commencement date, unless a bank implements earlier | Distinguish issue date from commencement |
| 1 April 2026 | RRB Credit Facilities Directions updated | Contains RRB-specific Digital Lending chapter |

Sources: [RRB Fraud Risk Management Directions](https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13599) · [RRB KYC directions](https://www.rbi.org.in/Scripts/BS_ViewMasterDirections.aspx?did=407) · [RRB Credit Facilities Directions](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=13053).

### 10.6 Digital Rupee FAQ updated

RBI's Digital Rupee FAQ was updated on 1 October 2026. It confirms that retail and wholesale e₹ pilots are ongoing. Retail CBDC supports P2P and P2M use cases through participating banks/non-banks and their wallets.

[Official RBI FAQ](https://rbi.org.in/SCRIPTs/FAQDisplay.aspx?Id=169).

---

## 11. Rapid revision

### 11.1 Numbers and limits

| Item | Remember |
| --- | --- |
| PSS Act | 2007 |
| NPCI established | 2008 |
| RTGS minimum | ₹2 lakh |
| RTGS / NEFT availability | 24×7 |
| NEFT settlement | Half-hourly batches |
| UPI Lite transaction / wallet | ₹1,000 / ₹5,000 |
| UPI 123PAY per transaction | ₹10,000 |
| UPI Tap & Pay one-tap threshold | Up to ₹5,000 |
| UPI Circle full delegation (BHIM) | Up to ₹15,000 monthly |
| General UPI limit | Commonly ₹1 lakh; specified categories higher |
| CERT-In incident reporting | 6 hours |
| CERT-In log retention | 180 days |
| DLG cover | Generally up to 5% of specified loan portfolio, subject to rules |
| AA interoperability / CAS target | 31 December 2026 |

### 11.2 Regulator / operator memory sheet

| Product / framework | Organisation |
| --- | --- |
| UPI, IMPS, RuPay, AePS, NACH, NETC | NPCI |
| NEFT, RTGS | RBI |
| Payment-system regulation | RBI under PSS Act, 2007 |
| Cyber incident response | CERT-In |
| RRB development and support | NABARD (within its statutory role) |
| Digital Rupee | RBI |
| Bharat Connect central unit | NPCI Bharat BillPay Limited (NBBL) |
| FREE-AI framework | RBI committee report |
| TReDS regulation | RBI |
| Account Aggregator regulation | RBI |

### 11.3 Frequently confused concepts

| Do not confuse | Correct distinction |
| --- | --- |
| UPI vs CBDC | Payment system vs digital sovereign currency |
| UPI vs RuPay | Instant payment interface vs card network |
| IMPS vs NEFT | Immediate transfer vs half-hourly batch settlement |
| NEFT vs RTGS | Batch settlement vs real-time gross settlement |
| AePS vs Aadhaar mapper | Biometric banking service vs routing of Aadhaar-based credits |
| NACH vs UPI AutoPay | Bulk clearing system vs recurring mandate through UPI |
| PA vs PG | Handles/settles funds vs provides payment-routing technology |
| AA vs UPI | Consent-based financial data sharing vs money transfer |
| FIP vs FIU | Holds data vs requests permitted data |
| e-RUPI vs e₹ | Purpose-specific voucher vs central bank digital currency |
| Encryption vs hashing | Reversible with key vs designed as one-way |
| Tokenisation vs encryption | Substitute identifier vs cryptographic transformation |
| RTO vs RPO | Recovery time vs acceptable data-loss window |
| BCP vs DR | Business continuity vs IT/system recovery |
| RRB cyber directions vs commercial-bank directions | Check exact regulated-entity applicability; do not assume identical scope |

---

## 12. Timed practice test

**40 original exam-style MCQs — not verified previous-year questions.**  
**Target time:** 15 minutes (22.5 seconds per question).  
**Marking:** +1 correct, −0.25 incorrect, 0 skipped. Mark each answer SURE, TUKKA or SKIP.

1. Which organisation operates UPI in India?  
   A. RBI | B. SEBI | C. NPCI | D. NABARD | E. CERT-In

2. The Payment and Settlement Systems Act was enacted in:  
   A. 2007 | B. 2005 | C. 2008 | D. 2010 | E. 2013

3. Which payment system is operated by RBI?  
   A. UPI | B. IMPS | C. RuPay | D. AePS | E. RTGS

4. RTGS transactions have a minimum amount of:  
   A. ₹1 lakh | B. ₹2 lakh | C. ₹5 lakh | D. ₹10 lakh | E. No minimum

5. NEFT transactions are settled through:  
   A. Real-time gross settlement | B. Only end-of-day settlement | C. Weekly batches | D. Half-hourly batches | E. Monthly batches

6. Which system is designed for immediate interbank funds transfer and operated by NPCI?  
   A. NEFT | B. RTGS | C. IMPS | D. NACH | E. BBPS

7. AePS primarily uses which authentication method?  
   A. Aadhaar-based biometric authentication | B. Credit card PIN | C. Only email OTP | D. IFSC verification | E. PAN signature

8. NACH is most suitable for:  
   A. One-time high-value RTGS transfer | B. International securities trading | C. Cryptocurrency settlement | D. Card tokenisation | E. Bulk recurring credits and debits

9. NETC / FASTag primarily uses:  
   A. GPS | B. RFID | C. Bluetooth | D. NFC only | E. QR code

10. Bharat Connect is associated with:  
   A. RTGS | B. TReDS | C. AePS | D. BBPS | E. CBDC

11. What is the UPI Lite maximum wallet balance?  
   A. ₹5,000 | B. ₹1,000 | C. ₹2,000 | D. ₹10,000 | E. ₹15,000

12. The current UPI 123PAY per-transaction limit is:  
   A. ₹5,000 | B. ₹1,000 | C. ₹10,000 | D. ₹2,00,000 | E. ₹15,000

13. UPI Circle is mainly designed for:  
   A. International remittance only | B. Offline card tokenisation | C. Bulk salary processing | D. Aadhaar seeding | E. Delegating payment authority to a trusted secondary user

14. RuPay Credit Card on UPI is generally enabled for:  
   A. P2P transfers to friends | B. Eligible merchant payments | C. Cash withdrawal at ATMs | D. Card-to-card transfers | E. All UPI collect requests

15. A UPI PIN is generally required to:  
   A. Receive money | B. View a public UPI ID | C. Read a QR code | D. Authorise a debit/payment | E. Check a bank IFSC

16. Which statement best describes a Payment Aggregator?  
   A. It collects customer payments and settles funds to merchants | B. It only provides payment-routing technology and never handles funds | C. It is a credit bureau | D. It issues sovereign currency | E. It is a bank regulator

17. A Payment Gateway primarily:  
   A. Holds customer deposits | B. Issues credit cards | C. Provides technology infrastructure to route/process payments | D. Provides deposit insurance | E. Sets repo rate

18. PA-CB stands for:  
   A. Payment Account — Central Bank | B. Prepaid Access — Card Based | C. Payment Authentication — Customer Bank | D. Public Aggregation — Cross Border | E. Payment Aggregator — Cross Border

19. Tokenisation means:  
   A. Encrypting every file with a public key | B. Replacing actual card details with a unique alternate code | C. Deleting the card account | D. Converting a card into cash | E. Sharing the CVV with a merchant

20. e-RUPI is best described as:  
   A. A central bank digital currency | B. A cryptocurrency | C. A bank savings account | D. A person- and purpose-specific digital voucher | E. A card network

21. India's Digital Rupee is issued by:  
   A. RBI | B. NPCI | C. SEBI | D. NABARD | E. Ministry of Finance directly as a bank

22. Which is a direct liability of RBI?  
   A. A commercial bank savings deposit | B. A fintech wallet balance | C. Digital Rupee | D. A merchant's receivable | E. A credit card limit

23. Which statement correctly distinguishes UPI from CBDC?  
   A. Both are cryptocurrencies | B. UPI is issued by RBI as currency | C. CBDC is only a QR-code standard | D. Both are card networks | E. UPI is a payment system; CBDC is digital sovereign money

24. In the Account Aggregator framework, an institution holding a customer's financial information is called:  
   A. FIU | B. FIP | C. AA | D. TPAP | E. PA

25. An institution requesting permitted financial information through an AA is called:  
   A. FIP | B. PSP | C. TSP | D. FIU | E. NBBL

26. The key principle of Account Aggregator data sharing is:  
   A. Customer consent | B. Unrestricted data resale | C. Mandatory public disclosure | D. No authentication | E. Automatic loan approval

27. TReDS primarily helps finance:  
   A. Retail UPI transactions | B. Government securities | C. MSME trade receivables | D. Credit card rewards | E. Foreign exchange reserves

28. A Lending Service Provider (LSP) acts as:  
   A. A central bank | B. A credit rating agency | C. A payment settlement system | D. A deposit insurer | E. An agent providing lending-related services to a regulated lender

29. The minimum cooling-off period in the applicable RBI digital lending framework is:  
   A. Seven days in every case | B. At least one day | C. Thirty days | D. Six months | E. No cooling-off option

30. DLG / FLDG is a:  
   A. Digital loan generation gateway | B. Deposit insurance scheme | C. Central bank currency | D. Default-loss guarantee arrangement | E. Payment card token

31. ULI is intended to support:  
   A. Frictionless digital credit through access to verified data | B. Retail stock trading | C. International card acceptance | D. Crypto mining | E. ATM cash recycling only

32. CERT-In specified cyber incidents must generally be reported within:  
   A. 24 hours | B. 72 hours | C. 6 hours | D. 7 days | E. 30 days

33. CERT-In directions require covered entities to maintain ICT logs for at least:  
   A. 30 days | B. 60 days | C. 90 days | D. 5 years in every case | E. 180 days

34. SIEM stands for:  
   A. Secure Internet Encryption Method | B. Security Information and Event Management | C. System Integrity Emergency Mechanism | D. Security Identity and Endpoint Management | E. Software Incident Evaluation Model

35. RPO measures:  
   A. Time to restore a service | B. Maximum number of users | C. Network latency | D. Maximum acceptable data-loss window | E. Encryption strength

36. RTO measures:  
   A. Target time to restore a service | B. Maximum acceptable data-loss window | C. Time between two backups only | D. Maximum transaction value | E. Encryption key length

37. RBI's FREE-AI Committee Report was published in:  
   A. August 2024 | B. December 2024 | C. August 2025 | D. July 2026 | E. December 2026

38. The FREE-AI report contains how many guiding Sutras?  
   A. 5 | B. 6 | C. 8 | D. 10 | E. 7

39. RBI issued the Digital Payments — Card-based Transaction Directions, 2026 on:  
   A. 5 November 2026 | B. 27 November 2026 | C. 31 July 2026 | D. 4 December 2026 | E. 1 October 2026

40. RBI's RRB Fraud Risk Management Directions, 2026 were issued on:  
   A. 5 November 2026 | B. 27 November 2026 | C. 7 October 2026 | D. 31 July 2026 | E. 4 December 2026

<details>
<summary>Answer key and explanations — open after completing the test</summary>

| Q | Answer | Explanation |
| --- | --- | --- |
| 1 | C | NPCI — NPCI operates UPI; RBI regulates the payment-system framework. |
| 2 | A | 2007 — PSS Act, 2007 provides the statutory payment-system framework. |
| 3 | E | RTGS — RBI operates RTGS and NEFT. |
| 4 | B | ₹2 lakh — RTGS is designed for high-value transfers; no RBI-prescribed maximum. |
| 5 | D | Half-hourly batches — NEFT is 24x7 but operates in half-hourly batches. |
| 6 | C | IMPS — IMPS is immediate and available 24x7. |
| 7 | A | Aadhaar-based biometric authentication — AePS enables basic banking through Aadhaar authentication. |
| 8 | E | Bulk recurring credits and debits — NACH handles bulk and repetitive transactions. |
| 9 | B | RFID — FASTag uses Radio Frequency Identification. |
| 10 | D | BBPS — Bharat Connect is the BBPS bill-payment ecosystem. |
| 11 | A | ₹5,000 — UPI Lite transaction limit is ₹1,000 and wallet balance limit is ₹5,000. |
| 12 | C | ₹10,000 — RBI enhanced the limit from ₹5,000 to ₹10,000. |
| 13 | E | Delegating payment authority to a trusted secondary user — A primary user can delegate specified UPI payment authority. |
| 14 | B | Eligible merchant payments — NPCI restricts P2P and cash withdrawal through this facility. |
| 15 | D | Authorise a debit/payment — The PIN authorises a debit, not receipt of funds. |
| 16 | A | It collects customer payments and settles funds to merchants — A PA facilitates collection and settlement of merchant payments. |
| 17 | C | Provides technology infrastructure to route/process payments — A PG provides technology infrastructure and does not itself handle funds. |
| 18 | E | Payment Aggregator — Cross Border — PA-CB aggregates permitted cross-border e-commerce payments. |
| 19 | B | Replacing actual card details with a unique alternate code — A token substitutes for actual card credentials. |
| 20 | D | A person- and purpose-specific digital voucher — e-RUPI is a prepaid digital voucher. |
| 21 | A | RBI — e₹ is India's central bank digital currency. |
| 22 | C | Digital Rupee — CBDC is central bank money. |
| 23 | E | UPI is a payment system; CBDC is digital sovereign money — UPI moves value through payment instructions; CBDC is money itself. |
| 24 | B | FIP — FIP means Financial Information Provider. |
| 25 | D | FIU — FIU means Financial Information User. |
| 26 | A | Customer consent — AA facilitates consent-based data sharing. |
| 27 | C | MSME trade receivables — TReDS enables invoice/receivable discounting for MSMEs. |
| 28 | E | An agent providing lending-related services to a regulated lender — The regulated lender remains responsible for the lending activity. |
| 29 | B | At least one day — The borrower must be offered at least one day, subject to applicable directions. |
| 30 | D | Default-loss guarantee arrangement — It provides specified loss protection to a lender, subject to RBI rules. |
| 31 | A | Frictionless digital credit through access to verified data — ULI is a digital public infrastructure initiative for lending. |
| 32 | C | 6 hours — CERT-In directions specify reporting within six hours of noticing or being informed. |
| 33 | E | 180 days — The directions require a rolling 180-day log retention period. |
| 34 | B | Security Information and Event Management — SIEM centralises and analyses security logs/events. |
| 35 | D | Maximum acceptable data-loss window — RPO is measured in time and indicates acceptable data loss. |
| 36 | A | Target time to restore a service — RTO is the recovery time objective. |
| 37 | C | August 2025 — The report was published on 13 August 2025. |
| 38 | E | 7 — Seven Sutras guide responsible AI adoption. |
| 39 | B | 27 November 2026 — The directions consolidated 25 earlier circulars. |
| 40 | D | 31 July 2026 — These are specific to Regional Rural Banks. |

</details>

**Scoring:** Correct answers − (0.25 × incorrect answers). Aim for 30+ correct as a chapter-practice benchmark, not an official cutoff or prediction of the actual paper.

---

## 13. Official references

Use official sources for the latest limits and directions. Product limits and regulatory scope can change.

### RBI
- [Payment and Settlement Systems / RBI](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=13760)
- [Digital Payments — Card-based Transaction Directions, 2026](https://www.rbi.org.in/scripts/BS_ViewMasterDirections.aspx?id=13760)
- [Cyber Resilience and Digital Payment Security Controls for non-bank PSOs](https://www.rbi.org.in/Scripts/BS_ViewMasterDirections.aspx?id=13751)
- [Payment Aggregator Master Direction](https://rbi.org.in/SCRIPTS/BS_ViewMasDirections.aspx?id=12896)
- [Digital Lending Directions, 2025](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=12848)
- [RRB Credit Facilities Directions, 2025](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=13053)
- [RRB Fraud Risk Management Directions, 2026](https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13599)
- [RBI Digital Rupee FAQ, updated 1 October 2026](https://rbi.org.in/SCRIPTs/FAQDisplay.aspx?Id=169)
- [RBI FREE-AI Committee Report](https://www.rbi.org.in/scripts/PublicationReportDetails.aspx?ID=1306)
- [RBI AA interoperability announcement, 7 October 2026](https://rbi.org.in/scripts/BS_PressReleaseDisplay.aspx?prid=63743)
- [RBI AA expansion proposal, 4 December 2026](https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=64118)

### NPCI
- [NPCI UPI](https://www.npci.org.in/product/upi)
- [RuPay Credit Card on UPI](https://www.npci.org.in/product/rupay/credit-card-on-upi)
- [UPI Tap & Pay](https://www.npci.org.in/product/tapandpay.html)
- [NPCI UPI product statistics](https://www.npci.org.in/product/upi/product-statistics)
- [NPCI UPI Circle guidance](https://www.npci.org.in/)

### Cybersecurity and government
- [CERT-In directions under Section 70B](https://www.cert-in.org.in/Directions70B.jsp)
- [CERT-In cyber security advisories](https://www.cert-in.org.in/)
- [NABARD](https://www.nabard.org/)

**Scope note:** This chapter combines stable payment-system concepts with selected developments available up to 8 December 2026. Where an RBI release describes a proposal or expected implementation date, it is labelled as such; it must not be memorised as an already-operative rule. For RRB questions, always check the RRB-specific direction and applicability rather than assuming that a commercial-bank or non-bank PSO circular applies identically.

**Next:** Day 17 — Static Banking Factbook, schemes, regulators, important limits and final current-affairs revision. Day 18 — full mixed mock and error-log revision.

[Return to syllabus tracker](Banking_Awareness_Complete_Syllabus_Tracker.md)
