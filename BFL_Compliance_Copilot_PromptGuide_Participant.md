# M365 Copilot for Legal & Compliance
## Prompt Reference Guide | Bajaj Finance Limited | FY 2026-27

**For:** Legal, Compliance & Risk Teams  
**Prepared by:** Technizer Edge Pvt. Ltd.  
**Prompting Framework:** RTCFT — Role · Task · Context · Format · Tone

---

## How to Use This Guide

This guide gives you **ready-to-use prompts** for five compliance use cases. For each use case you will find:

- A **Meta Prompt** — paste this into M365 Copilot Chat to generate a tailored working prompt
- A **Working Prompt** — refined and ready to use directly with your data

**To attach a file in Copilot Chat:** Type `/` in the message box → select **Browse files** → choose your file.

---

## 📁 Files You Need

| File | Used For | Where to Get It |
|---|---|---|
| `BFL_Compliance_Training_Dataset.xlsx` | Use Cases 2, 3, 4, 5 | Shared by your trainer |
| RBI (Digital Lending) Directions, 2025 | **Use Case 1** | [Download — RBI website](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=12848&Mode=0) · [Direct PDF](https://rbidocs.rbi.org.in/rdocs/notification/PDFs/36NT8C402BE7C2A349E0BFFF3C526668CD7A.PDF) |
| DPDP Act 2023 | **Use Case 4** (optional) | [Download — India Code](https://www.indiacode.nic.in/handle/123456789/22037?locale=en) |

> Save the RBI PDF as `RBI_Digital_Lending_Directions_2025.pdf` and the DPDP Act as `DPDP_Act_2023.pdf` before the session.

---

---

## USE CASE 1 — Regulatory Document Summarization
### *Extract key compliance obligations from a regulatory document*

**Attach:** `RBI_Digital_Lending_Directions_2025.pdf`

**Regulation:** Reserve Bank of India (Digital Lending) Directions, 2025 — dated 08 May 2025.
This is the current in-force regulation for digital lending, superseding the earlier 2022 circular. It covers KFS (Key Fact Statement), LSP controls, loan disbursement, grievance redressal, and digital consent.

---

### Step 1 — Meta Prompt

> Paste this into Copilot Chat first. Copilot will generate a working prompt for you.

```
You are a Meta Prompt Generator for a Legal and Compliance professional at Bajaj Finance Limited (BFL), an Upper Layer NBFC regulated by the Reserve Bank of India (RBI).

BFL operates businesses including consumer lending, SME finance, digital lending, insurance broking, and wealth management. BFL's digital lending business is subject to the Reserve Bank of India (Digital Lending) Directions, 2025 (dated 08 May 2025), which is the current in-force regulation superseding the earlier 2022 circular. These Directions cover KFS (Key Fact Statement), LSP (Lending Service Provider) controls, loan disbursement flow, grievance redressal, and digital consent requirements.

I have attached the RBI (Digital Lending) Directions, 2025 PDF.

Generate a detailed, ready-to-use M365 Copilot Chat prompt that helps the compliance team extract structured, actionable compliance requirements from this attached regulatory document.

The generated prompt must instruct Copilot to:
- Read the attached PDF and identify all obligations, prohibitions, and deadlines
- Tag each obligation by functional area (Finance, Technology, Operations, Legal, Digital Lending, etc.)
- Flag obligations that are new or significantly different from prior NBFC digital lending norms
- Present output as a numbered obligation register table
- Include the specific paragraph/clause reference for each obligation
- Note the penalty or regulatory consequence where the Directions specify one

Output only the finished prompt — no explanation or preamble.
```

---

### Step 2 — Working Prompt

> Attach the RBI PDF, then paste this prompt directly into Copilot Chat.

```
You are an expert regulatory compliance analyst for Bajaj Finance Limited (BFL), an Upper Layer NBFC. I have attached the Reserve Bank of India (Digital Lending) Directions, 2025 (dated 08 May 2025).

Read these Directions and extract all compliance obligations in the following structured format:

**REGULATORY OBLIGATION REGISTER — RBI (Digital Lending) Directions, 2025**

For each obligation, provide:

| # | Para Ref | Obligation Description | Applicable Function | Deadline / Frequency | New / Pre-existing? | Penalty / Consequence | Priority |
|---|---|---|---|---|---|---|---|

Instructions:
- Cover all obligations related to: KFS (Key Fact Statement), LSP (Lending Service Provider) controls, loan disbursement, repayment, grievance redressal, digital consent, and data privacy
- For each obligation, state the exact paragraph number from the Directions
- Flag any obligation where non-compliance could trigger RBI supervisory action as "High Priority"
- Where a specific deadline is not stated, write "Ongoing / Immediate"
- In the "Penalty / Consequence" column, note what the Directions say about regulatory action, or write "Not specified" if silent

End with a 3-bullet Executive Summary of the most critical obligations BFL's digital lending compliance team must prioritise immediately.
```

---

### 💡 Try It Yourself

After Copilot generates the obligation register, open the **Reg Obligations Register** sheet in the Excel file. Compare — you will see that OBL-003 and OBL-004 map directly to what Copilot just extracted from the raw document.

---
---

## USE CASE 2 — Compliance Monitoring
### *Identify gaps and surface overdue controls from monitoring data*

**Attach:** `BFL_Compliance_Training_Dataset.xlsx` → Sheet: **Compliance Monitoring Dashboard**

---

### Step 1 — Meta Prompt

```
You are a Meta Prompt Generator for a Compliance Manager at Bajaj Finance Limited (BFL).

BFL's Compliance COE runs quarterly compliance monitoring across all regulatory domains: RBI NBFC SBR, Digital Lending Directions 2025, KYC & AML, DPDP Act 2023, Fair Practices Code, and IT Security (ITCSF). The monitoring data is captured in a structured Excel tracker with fields including: Monitoring ID, Regulation, Activity/Control, Last Checked Date, Findings, Gap Identified (Yes/No), Severity, and Action Owner.

Generate a ready-to-use M365 Copilot prompt that analyses the attached compliance monitoring data to:
- Identify all gaps flagged as "Yes" and group them by severity
- Surface controls that are overdue for their next check cycle
- Highlight any High-severity findings with no assigned action owner
- Recommend prioritisation of remediation actions
- Produce an output suitable for the Compliance COE's weekly review meeting

Output only the finished prompt — no explanation or preamble.
```

---

### Step 2 — Working Prompt

```
I am the Compliance Manager at Bajaj Finance Limited. I have attached our Q3 FY 2026-27 Compliance Monitoring Dashboard (Oct–Dec 2026) as an Excel file.

Analyse the monitoring data and produce a Compliance Gap Analysis Report with the following sections:

**SECTION 1 — GAP SUMMARY**
List all monitoring activities where "Gap Identified?" = Yes
Group by Severity: High → Medium → Low
For each gap: Monitoring ID | Regulation | Gap Description | Action Owner | Action Due Date

**SECTION 2 — HIGH SEVERITY GAPS — IMMEDIATE ATTENTION REQUIRED**
For all High-severity gaps:
- State the specific regulatory risk if the gap is not remediated
- Flag any gap where Action Due Date has passed (overdue)
- Flag any High-severity gap with no action owner assigned

**SECTION 3 — CONTROLS REQUIRING ATTENTION**
Identify any control where:
- The "Last Checked" date is more than 45 days ago (for monthly controls) OR more than 100 days ago (for quarterly controls)
- Suggest a recommended next check date

**SECTION 4 — RECOMMENDATIONS FOR COMPLIANCE COE WEEKLY REVIEW**
Provide 5 prioritised action items the Compliance COE should discuss this week, ranked by regulatory risk severity.

Use a clear, concise format suitable for a 30-minute Compliance COE review meeting.
```

---

### 💡 Try It Yourself

Modify Section 4 to ask for action items specific to your team — for example, replace "Compliance COE" with "KYC Operations team" or "Digital Lending team" to get role-specific recommendations.

---
---

## USE CASE 3 — Audit Documentation
### *Prepare structured documentation checklists and memos for audits*

**Attach:** `BFL_Compliance_Training_Dataset.xlsx` → Sheet: **Audit Documentation Tracker**

---

### Step 1 — Meta Prompt

```
You are a Meta Prompt Generator for a Compliance Officer at Bajaj Finance Limited (BFL) preparing for the RBI Annual Inspection.

BFL maintains an Audit Documentation Tracker with the following fields: Doc ID, Audit Type, Auditor, Audit Scope, Document Required, Responsible Team, Status, Submission Date, Observations/Remarks, Priority, and Linked Obligation.

Generate a ready-to-use M365 Copilot prompt that reviews the audit tracker and produces:
1. A master document checklist showing what has been submitted vs. what is pending
2. A list of high-priority outstanding documents with owners and recommended submission deadlines
3. A structured RBI Inspection Preparation Memo suitable for sharing with the CCO

Output only the finished prompt — no explanation or preamble.
```

---

### Step 2 — Working Prompt

```
I am a Compliance Officer at Bajaj Finance Limited preparing for the RBI Annual Inspection and internal audits for FY 2026-27. I have attached our Audit Documentation Tracker.

Using the tracker data, produce the following three outputs:

**OUTPUT 1 — MASTER DOCUMENT CHECKLIST**

| Doc ID | Audit Type | Document Required | Responsible Team | Status | Submission Date | Remarks |
|---|---|---|---|---|---|---|

Sort by: High Priority first, then by Audit Type. Use colour-coded status indicators in your response:
🔴 Not Started | 🟡 In Progress | 🟢 Submitted | 🔵 Partially Submitted

**OUTPUT 2 — OUTSTANDING DOCUMENTS — IMMEDIATE ACTION REQUIRED**

List all documents with Status ≠ "Submitted", where Priority = "High"
For each: state the specific RBI or regulatory risk if this document is not submitted on time, and recommend a new submission deadline.

**OUTPUT 3 — RBI INSPECTION PREPARATION MEMO**

Draft a professional internal memo addressed to:
To: Mr. [CCO Name], Chief Compliance Officer, Bajaj Finance Limited
From: Compliance Documentation Team
Subject: RBI Annual Inspection — Document Readiness Status as of January 2027

The memo should include:
- Overall readiness status (% documents submitted)
- Top 3 risks requiring immediate escalation
- Recommended actions in the next 30 days
- Tone: formal, executive-ready, factual

Keep the memo to one page.
```

---

### 💡 Try It Yourself

After Copilot generates the memo, paste it into **Copilot in Word** and ask it to format it on BFL letterhead with page numbers. Then export as PDF for distribution.

---
---

## USE CASE 4 — Policy Review
### *Analyse internal policies for alignment with regulatory requirements*

**Attach:** `BFL_Compliance_Training_Dataset.xlsx` → Sheet: **Policy Review Register**
**Also attach (optional):** `DPDP_Act_2023.pdf` — enables clause-level gap analysis

---

### Step 1 — Meta Prompt

```
You are a Meta Prompt Generator for a Policy & Compliance Analyst at Bajaj Finance Limited (BFL).

BFL maintains a Policy Review Register tracking all internal policies (Risk, Credit, Digital Lending, KYC/AML, Data Privacy, Fair Practices, Grievance Redressal, Outsourcing, Liquidity, Cybersecurity) along with their regulatory anchors, last review dates, alignment status, and identified gaps.

Generate a ready-to-use M365 Copilot prompt that:
1. Analyses the policy register to identify all policies with "Partially Aligned" or "Non-Aligned" status
2. For each gap, maps the specific regulatory clause that is not covered in the current policy
3. Drafts a structured Policy Gap Analysis Report for the Board Audit Committee
4. Recommends a 90-day remediation roadmap

The output should be professional, precise, and regulatory-language aware (RBI, DPDP Act, PMLA terminology).
Output only the finished prompt — no explanation or preamble.
```

---

### Step 2 — Working Prompt

```
I am a Policy Analyst at Bajaj Finance Limited. I have attached our Internal Policy Review Register for FY 2026-27.

Analyse the register and produce a Policy Gap Analysis Report for the Board Audit Committee with the following structure:

**SECTION 1 — POLICY ALIGNMENT SUMMARY**
| Policy ID | Policy Name | Regulatory Anchor | Alignment Status | Gap Description | Owner | Priority |
|---|---|---|---|---|---|---|
Include only policies where Alignment Status = "Partially Aligned" or "Not Aligned"

**SECTION 2 — GAP ANALYSIS — REGULATORY RISK MAPPING**
For each gap identified in Section 1:
- State the specific regulatory clause or section that is not addressed in the current policy
- Explain the regulatory risk if BFL continues to operate without addressing this gap (include potential penalty or regulatory action where known)
- Rate the urgency: Immediate (0–30 days) | Short-Term (30–60 days) | Medium-Term (60–90 days)

**SECTION 3 — 90-DAY POLICY REMEDIATION ROADMAP**
Present a month-by-month action plan:

**January 2027 (Immediate Actions):**
- [Action] — [Owner] — [Deliverable]

**February 2027 (Short-Term Actions):**
- [Action] — [Owner] — [Deliverable]

**March 2027 (Board Approval & Close-Out):**
- [Action] — [Owner] — [Deliverable]

**SECTION 4 — BOARD AUDIT COMMITTEE EXECUTIVE NOTE**
Draft a 5-bullet executive summary for the Board Audit Committee highlighting:
- Number of policies reviewed
- Number and nature of gaps found
- Highest-priority regulatory risk
- Remediation commitments
- Assurance statement on overall policy health

Maintain formal regulatory language throughout. Reference RBI Master Directions, DPDP Act 2023, and relevant circular numbers where applicable.
```

---

### 💡 Try It Yourself

Copy the 90-day roadmap output into **Microsoft Planner** or **Outlook Tasks** to convert it into an actionable work plan with assigned owners and due dates.

---
---

## USE CASE 5 — Compliance Reporting
### *Generate Board-ready compliance status reports for leadership*

**Attach:** `BFL_Compliance_Training_Dataset.xlsx` → Sheet: **Compliance Status Report**

---

### Step 1 — Meta Prompt

```
You are a Meta Prompt Generator for the Chief Compliance Officer (CCO) at Bajaj Finance Limited (BFL).

The CCO presents a Quarterly Compliance Status Report to the Board Audit Committee. The data covers: overall compliance scorecard by regulatory domain, open high/medium priority action items with owners and due dates, regulatory submission calendar for the upcoming quarter, and trend analysis vs. the prior quarter.

Generate a ready-to-use M365 Copilot prompt that transforms this structured data into a Board-ready Quarterly Compliance Report. The report must be:
- Concise and executive-friendly (no jargon)
- Data-driven with clear RAG (Red-Amber-Green) status indicators
- Suitable for a 15-minute Board Audit Committee agenda slot
- Formatted as a professional report with numbered sections

Output only the finished prompt — no explanation or preamble.
```

---

### Step 2 — Working Prompt

```
I am the Chief Compliance Officer at Bajaj Finance Limited. I have attached our Q3 FY 2026-27 Compliance Status data (Board / Leadership Summary sheet from our compliance tracker).

Using this data, generate a Board Audit Committee Quarterly Compliance Report with the following structure:

---
# BAJAJ FINANCE LIMITED
## BOARD AUDIT COMMITTEE — COMPLIANCE STATUS REPORT
### Q3 FY 2026-27 | October – December 2026
*Prepared by: Compliance COE | Presented by: CCO | Date: January 15, 2027*

---
### 1. EXECUTIVE SUMMARY (5 bullets, board-friendly)
- Overall compliance health: [RAG — 🔴/🟡/🟢]
- Number of regulatory domains reviewed
- Most critical open risk requiring Board attention
- Key achievement in Q3 FY27
- Outlook for Q4 FY27

### 2. DOMAIN-WISE COMPLIANCE SCORECARD
| Regulatory Domain | Status | Risk Level | Q2 Trend | Board Note |
|---|---|---|---|---|
Use 🔴 Non-Compliant | 🟡 Partially Compliant | 🟢 Compliant | ⚪ In Progress
Add one-line board note for each domain (max 15 words)

### 3. OPEN ACTION ITEMS — PRIORITY ESCALATION TABLE
List all High-priority open actions
For each: Action Description | Owner | Due Date | % Complete | Escalation Required?
Highlight any action where "Escalation Required = Yes" in bold

### 4. REGULATORY SUBMISSION CALENDAR — Q4 FY27
List all upcoming regulatory submissions (Jan–Mar 2027) with due dates and responsible owners
Flag any submissions due within 30 days as 🔴 URGENT

### 5. RISK OUTLOOK — Q4 FY27
Identify the top 3 compliance risks BFL faces in Q4 FY27 based on the open action items and regulatory calendar
For each risk: Risk Description | Regulatory Consequence | Mitigation Plan | Owner

### 6. ASSURANCE STATEMENT
Draft a one-paragraph CCO assurance statement confirming that BFL's compliance framework is operating effectively and that all material gaps are being actively remediated under board oversight.

---
Keep the tone: professional, factual, board-appropriate. No technical jargon. Suitable for non-compliance board members.
```

---

### 💡 Try It Yourself

After Copilot generates the report, paste it into **Copilot in Word** → ask it to add a table of contents, BFL letterhead, and page numbers → export to PDF for Board circulation.

---
---

## ⚡ RTCFT Prompt Framework — Quick Reference

Every effective Copilot prompt has five elements:

| Element | What It Does | Example from This Guide |
|---|---|---|
| **R — Role** | Tells Copilot who it is | *"You are an expert regulatory compliance analyst for BFL, an Upper Layer NBFC"* |
| **T — Task** | Tells Copilot what to do | *"Extract all compliance obligations and present as a numbered obligation register"* |
| **C — Context** | Provides relevant background | *"BFL is subject to RBI SBR, Digital Lending Directions 2025, DPDP Act 2023, KYC MD, PMLA"* |
| **F — Format** | Specifies the output structure | *"Present as a Board-ready table with RAG indicators; include an executive summary"* |
| **T — Tone** | Sets the register and voice | *"Formal, regulatory-language aware, suitable for Board Audit Committee"* |

**Tip:** When a Copilot output is not quite right, check which element is missing or weak — most issues come from a vague Role or missing Format instruction.

---

## 📋 BFL Regulatory Reference — Quick Lookup

| Regulation | Authority | Reference | What It Covers for BFL |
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

## 📌 Prompt Customisation Tips

**Adapt these prompts for your own work by changing:**

- **The regulation** — swap RBI Digital Lending Directions with KYC Master Direction or PMLA for different use cases
- **The time period** — replace "Q3 FY 2026-27" with your current quarter
- **The audience** — replace "Board Audit Committee" with "Compliance COE", "MLRO", or "RBI Inspection Team" to change the tone and depth
- **The data source** — replace the Excel file with your own team's tracker once you have built one

---

*Prepared by Technizer Edge Pvt. Ltd. | M365 Copilot Training — Legal & Compliance | Bajaj Finance Limited | FY 2026-27*
*This guide is for participant use. Please do not share outside your organisation.*
