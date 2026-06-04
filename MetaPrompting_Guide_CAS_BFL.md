# Meta-Prompting Guide — Compliance & Audit
**Microsoft Copilot Training | Bajaj Finance Limited**

---

## What Is Meta-Prompting?

Instead of writing a prompt yourself, you ask Copilot to write the prompt for you — by telling it your role, your task, and what you need.

You are essentially saying:

> *"You are a prompt expert. You know how to talk to AI. Write me a prompt I can use for my actual compliance and audit work."*

The output becomes your **reference prompt** — something you refine and reuse across different regulatory, audit, and policy workflows.

---

## The Core Meta-Prompt Formula

```
Act as a Microsoft Copilot prompt expert.
I am a [YOUR ROLE] at [COMPANY/CONTEXT].
I need to [WHAT YOU WANT TO DO].
My audience is [WHO WILL READ THE OUTPUT].
Write me a detailed, structured Copilot prompt I can use to complete this task.
The prompt should specify: role, task, context, output format, and tone.
```

---

## Meta-Prompts for Compliance & Audit — Bajaj Finance

Use these as your starting point. Copy, paste, and run in Copilot. Use the output as your working prompt for your exercises.

---

### 1. Regulatory Document Summarization

```
Act as a Microsoft Copilot prompt expert.
I am a Compliance Analyst at Bajaj Finance Limited, an Upper Layer NBFC regulated by the
Reserve Bank of India (RBI). I regularly receive new regulatory circulars, Master Directions,
and statutory notifications from RBI, MeitY, FIU-IND, and other regulators. When a new
regulation is issued — such as the RBI (Digital Lending) Directions, 2025 — I need to
quickly extract all compliance obligations from the document, tag them by functional area
(Finance, Technology, Operations, Legal, Digital Lending), and identify what is new or
changed compared to previous norms.

My audience is the Compliance COE team and business unit heads who need to act on these
obligations immediately.

Write me a detailed, structured Copilot prompt I can use to extract a compliance obligation
register from an attached regulatory PDF. The prompt should specify: my role, the task,
what input I will provide (the PDF), the exact output format (obligation register table with
columns for Para Ref, Obligation Description, Applicable Function, Deadline, New/Pre-existing,
Penalty/Consequence, Priority), and a formal, regulatory-language-aware tone.
```

---

### 2. Compliance Monitoring and Gap Identification

```
Act as a Microsoft Copilot prompt expert.
I am a Compliance Manager at Bajaj Finance Limited. Our Compliance COE runs quarterly
monitoring across all regulatory domains — RBI NBFC Scale Based Regulation, RBI (Digital
Lending) Directions 2025, KYC Master Direction, DPDP Act 2023, Fair Practices Code, PMLA,
and the IT & Cybersecurity Framework (ITCSF). The monitoring data is captured in a structured
Excel tracker with fields including: Monitoring ID, Regulation, Activity/Control, Last Checked
Date, Findings, Gap Identified (Yes/No), Severity, Action Owner, and Action Due Date.

I need to analyse this tracker to surface all compliance gaps, identify overdue controls,
flag High-severity findings with no assigned owner, and produce a prioritised action list
for the Compliance COE's weekly review meeting.

My audience is the Compliance COE team and the Chief Compliance Officer (CCO).

Write me a structured Copilot prompt I can use to produce this Compliance Gap Analysis
Report from my attached Excel tracker. The prompt should specify format (gap summary table
grouped by severity + overdue controls list + top 5 prioritised actions), tone (precise,
factual, management-ready), and what signals to surface (High-severity gaps, unowned findings,
stale controls, overdue action dates).
```

---

### 3. Audit Documentation Preparation

```
Act as a Microsoft Copilot prompt expert.
I am a Compliance Officer at Bajaj Finance Limited preparing for the RBI Annual Inspection
and multiple internal audits — including IS Audit (CERT-IN empanelled), PMLA Audit (FIU-IND),
and a DPDP Act readiness audit. I maintain an Audit Documentation Tracker with fields
including: Doc ID, Audit Type, Auditor, Audit Scope, Document Required, Responsible Team,
Status, Submission Date, Observations/Remarks, Priority, and Linked Obligation.

I need to produce a master document checklist with submission status, identify outstanding
high-priority documents with regulatory risk flags, and draft a formal RBI Inspection
Preparation Memo for the Chief Compliance Officer.

My audience is the CCO and the Audit Documentation team who will act on this before the
inspection date.

Write me a Copilot prompt I can use to produce these three outputs from my attached Excel
tracker. The prompt should specify format (colour-coded checklist table + outstanding
documents risk table + one-page CCO memo), tone (formal, executive-ready, audit-appropriate),
and what to flag (Not Started high-priority docs, partially submitted items, regulatory
consequences of non-submission).
```

---

### 4. Policy Review and Gap Analysis

```
Act as a Microsoft Copilot prompt expert.
I am a Policy & Compliance Analyst at Bajaj Finance Limited. BFL maintains a Policy Review
Register covering all internal policies — Risk Management, Credit Risk, Digital Lending,
KYC & AML, Data Privacy, Fair Practices Code, Grievance Redressal, Outsourcing, Liquidity
Risk, and Cybersecurity — each mapped to its regulatory anchor (RBI Master Directions,
DPDP Act 2023, PMLA, etc.), last review date, alignment status (Aligned / Partially Aligned),
and identified gaps.

I need to identify all policies with alignment gaps, map each gap to the specific regulatory
clause that is not covered, recommend remediation actions with owners and timelines, and
produce a Board Audit Committee executive note summarising policy health.

My audience is the Board Audit Committee and the CCO.

Write me a Copilot prompt I can use to produce this Policy Gap Analysis Report from my
attached Excel register and optional regulatory PDF. The prompt should specify format
(alignment summary table + clause-level gap analysis + 90-day remediation roadmap +
Board Audit Committee executive note), tone (formal, regulatory-language-aware, board-appropriate),
and what to surface (Partially Aligned policies, urgency rating per gap, highest-risk
regulatory exposure).
```

---

### 5. Compliance Status Reporting for Leadership

```
Act as a Microsoft Copilot prompt expert.
I am the Chief Compliance Officer (CCO) at Bajaj Finance Limited. Each quarter I present
a Compliance Status Report to the Board Audit Committee. The data I have covers: a
domain-wise compliance scorecard (Compliant / Partially Compliant / In Progress) across
7 regulatory domains, open high and medium priority action items with owners and due dates,
escalation flags, and the regulatory submission calendar for the upcoming quarter.

I need to transform this structured data into a Board-ready report with an executive
summary, a RAG-coded domain scorecard, a priority escalation table, an upcoming regulatory
submission calendar, a risk outlook for the next quarter, and a CCO assurance statement.

My audience is the Board Audit Committee — senior non-executive directors who need a clear,
jargon-free view of BFL's compliance health and open risks.

Write me a Copilot prompt I can use to produce this Quarterly Compliance Status Report from
my attached Excel data. The prompt should specify format (6-section report with executive
summary + RAG scorecard table + escalation table + submission calendar + risk outlook +
assurance statement), tone (professional, factual, board-appropriate, no technical jargon),
and what to highlight (escalation-required actions, overdue submissions, domain-level trend
vs prior quarter).
```

---

## Still Confused? Run This.

If the prompt Copilot wrote doesn't feel right — too generic, wrong format, wrong tone — don't rewrite it yourself. Use this follow-up prompt instead:

```
The prompt you wrote is a good start, but I need you to adjust it.
Here is what I want to change:

- [Describe what felt off — e.g., "the format doesn't match what our CCO expects in a Board report"]
- [Describe what's missing — e.g., "it doesn't tell Copilot to flag High-severity gaps with no action owner"]
- [Describe the tone issue — e.g., "it sounds too casual for a regulatory compliance context"]

Please rewrite the prompt with these corrections.
Keep the same structure (Role / Task / Context / Format / Tone) but fix the parts I've described.
```

---

## What to Do With the Output

Once Copilot gives you a well-structured prompt:

1. **Read it** — does it reflect your actual Compliance or Audit role and regulatory context at BFL?
2. **Replace the placeholders** — swap generic text with your real regulation name, monitoring period, policy name, or audit type.
3. **Run it** — use it on the exercise dataset (`BFL_Compliance_Training_Dataset.xlsx`) provided during training.
4. **Save it** — this is your reusable reference prompt for that compliance or audit task type.

---

## 📋 BFL Regulatory Quick Reference

| Regulation | Authority | Key Reference | What It Covers |
|---|---|---|---|
| NBFC Scale Based Regulation (SBR) | RBI | RBI/2023-24/104 | Capital adequacy, governance, disclosure |
| RBI (Digital Lending) Directions, 2025 | RBI | Dated 08 May 2025 | KFS, LSP controls, disbursement, grievance |
| KYC Master Direction | RBI | DBR.AML.BC.No.81 (updated Jan 2024) | Customer onboarding, periodic KYC refresh |
| Fair Practices Code | RBI | DNBS.CC.PD.No.320/03.10.01/2012-13 | Loan transparency, grievance redressal |
| DPDP Act 2023 | MeitY | Act No. 22 of 2023 | Consent, data erasure, DPO appointment |
| PMLA & AML | FIU-IND | PML Act 2002; PML Rules 2005 | STR filing, transaction monitoring |
| IT & Cybersecurity Framework | RBI | DoS.CO.CSITE.SEC.No.1894 | IS audit, incident reporting |
| Outsourcing Guidelines | RBI | DNBS.PD.CC.No.95/03.10.042/2006-07 | LSP due diligence, SLA governance |

---

*Bajaj Finance Limited | AI Academy — Compliance & Audit | Microsoft Copilot Training Programme*
