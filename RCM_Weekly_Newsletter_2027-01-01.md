# RCM Pulse Weekly
## Revenue Cycle Management Intelligence for Medical Practices

**January 1, 2027 &bull; Volume 1, Issue 1**

---

## In This Issue

01. The 2027 Medicare Fee Schedule Takes Effect Today: A 2.31% Cut for Most Physicians as the Temporary 2.5% Boost Expires
02. January 1, 2027: The CMS-0057-F Prior Authorization API Deadline Arrives, and Drug Prior Authorization Is the Next Proposed Step
03. Black Book&rsquo;s 2027 MSO Survey: 55% Are Buying Reimbursement Intelligence and Revenue Cycle Automation, but 65% of Physicians Fear Inaccurate Automated Actions
04. CPT 2027 Is Live Today: 299 New Codes, 10 New AI Codes, and a Category III Range Deleted
05. Denials Start Before the Claim: Why 2027 Revenue Velocity Work Moves Upstream
06. Integration Is the Buying Criterion: 96% of AI Evaluators Say EHR, PM and RCM Integration Will Decide Vendor Choice
07. Price Transparency Enforcement in 2026: Hundreds of Warning Letters, Few Fines, and Only Requests for Information in the 2027 Rule
08. Independent Practices Enter 2027 With a Pay Cut and a Blind Spot: Only 24% Can See Where Revenue Leaks
09. Specialty RCM Spotlight: The Ambulatory Specialty Model Begins Today for Cardiology and Orthopedics, With CPT 2027 Changes for Radiology
10. This Week&rsquo;s Action Items &mdash; 9-Step January 1&ndash;7 Checklist

---

## Section 01 &mdash; Regulatory / Payment Updates

### The 2027 Medicare Fee Schedule Takes Effect Today: A 2.31% Cut for Most Physicians as the Temporary 2.5% Boost Expires

The CY 2027 Medicare Physician Fee Schedule final rule (released November 4, 2026) is effective today, January 1, 2027. The final conversion factor for qualifying alternative payment model (APM) participants is $32.9548, down from $33.5675, and KFF reports CMS finalized a 2.31% conversion factor reduction for most physicians. The July proposal had set the APM conversion factor at $33.1693, so the final cut is deeper than proposed. The drop is driven largely by the expiration of the temporary 2.5% increase that applied through 2026.

- **2.31%** &mdash; Final 2027 conversion factor cut for most (non-APM) physicians (KFF; Becker&rsquo;s)
- **1.83%** &mdash; Final 2027 cut for APM participants (Becker&rsquo;s)
- **$32.9548** &mdash; 2027 conversion factor for qualifying APM participants (from $33.5675)
- **&minus;2.5%** &mdash; Efficiency adjustment on non-time-based codes, introduced in the 2026 rule and carried into 2027 (ACC)

#### What Changes in Your Billing System Today

1. **Conversion factor.** Confirm your practice management system loaded the 2027 conversion factor that matches your APM status. The two rates differ by payer-facing fee schedule, so verify both.
2. **Efficiency adjustment.** The ACC says the &minus;2.5% adjustment, introduced in the 2026 final rule, was retained. It applies to non-time-based services, so procedure-heavy specialties absorb more of it than office-visit-heavy practices.
3. **Same-day procedure E/M.** The AMA flagged a proposed 50% payment reduction tied to same-day procedures in the 2027 proposal. Check the final rule summary for the outcome before modeling modifier 25 revenue; this issue has not confirmed the final treatment.

Primary care groups welcomed CMS&rsquo;s acknowledgment that primary care may be undervalued, and the proposal floated changes to the G2211 add-on that could raise primary care payments later. Treat those as directional until you read the final rule text.

> **Action Required:** Run your top 20 CPT codes through the 2027 rates this week, confirm which conversion factor applies to each contract, and reconcile the first remittances of 2027 against expected allowed amounts.

**Sources:** [CMS &mdash; CY 2027 Medicare Physician Fee Schedule Final Rule Fact Sheet (Nov. 4, 2026)](https://www.cms.gov/newsroom/fact-sheets/calendar-year-cy-2027-medicare-physician-fee-schedule-final-rule) &bull; [AMA &mdash; 2027 MPFS Final Rule Summary](https://www.ama-assn.org/system/files/ama-2027-mpfs-final-rule-summary.pdf) &bull; [Becker&rsquo;s &mdash; CMS Deepens 2027 Physician Pay Cut to 2.31%](https://www.beckershospitalreview.com/finance/cms-deepens-2027-physician-pay-cut-to-2-31-10-things-to-know/) &bull; [ACC &mdash; CMS Releases 2027 Medicare Physician Fee Schedule Proposed Rule](https://www.acc.org/Latest-in-Cardiology/Articles/2026/07/14/21/36/cms-releases-2027) &bull; [AMA &mdash; 2027 Proposed Medicare Fee Schedule: What Physicians Need to Know](https://www.ama-assn.org/practice-management/medicare-medicaid/2027-proposed-medicare-fee-schedule-what-physicians-need-know)

---

## Section 02 &mdash; Prior Authorization / Payer Relations

### January 1, 2027: The CMS-0057-F Prior Authorization API Deadline Arrives, and Drug Prior Authorization Is the Next Proposed Step

Today is the compliance date CMS set for the API provisions of the Interoperability and Prior Authorization final rule (CMS-0057-F). Impacted payers must implement the FHIR-based Prior Authorization API, expand the Patient Access API to include prior authorization information (excluding drugs), and stand up the Provider Access and Payer-to-Payer APIs beginning January 1, 2027. The operational provisions, including the seven-day standard and 72-hour expedited decision timeframes, generally began January 1, 2026.

- **Jan. 1, 2027** &mdash; Compliance date for the Prior Authorization, Provider Access and Payer-to-Payer APIs (CMS)
- **7 days** &mdash; Standard PA decision timeframe in force since Jan. 1, 2026
- **72 hrs** &mdash; Expedited PA decision timeframe
- **Oct. 1, 2027** &mdash; Proposed date (CMS-0062-P) to add drugs covered under the medical benefit to the Prior Authorization API

The Prior Authorization API is built on HL7 FHIR, and CMS lists the Da Vinci Prior Authorization Support implementation guide among the standards. CMS-0062-P, described in the industry pledge document, would extend the API to medical-benefit drugs and require electronic prior authorization for pharmacy-benefit drugs using NCPDP standards by October 1, 2027. This issue did not verify whether that proposal has been finalized.

Payer pledge participants, including Cigna, UnitedHealthcare, Humana and Aetna, committed to standardized FHIR-based electronic requests on a rolling basis starting in 2027, so expect uneven availability across your payer mix in the first quarter.

> **Key Insight:** The API is a payer obligation, but the benefit only reaches practices whose EHR or practice management system can send and track electronic requests. Practices on fax and phone will see the gap widen as payers turn the new channels on.

> **Watch:** Compliance dates are not go-live dates for every payer and every service. Confirm payer by payer, in writing, which requests can be submitted electronically and which still require a portal or fax.

**Sources:** [CMS &mdash; Interoperability and Prior Authorization Final Rule (CMS-0057-F)](https://www.cms.gov/cms-interoperability-and-prior-authorization-final-rule-cms-0057-f) &bull; [CMS &mdash; CMS-0057-F Fact Sheet](https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-and-prior-authorization-final-rule-cms-0057-f) &bull; [CMS &mdash; APIs and Supporting Implementation Guides](https://www.cms.gov/priorities/key-initiatives/burden-reduction/implementation-guides-standards/application-programming-interfaces-apis-and-relevant-standards-and-implementation-guides-igs) &bull; [CMS &mdash; Electronic Prior Authorization Industry Commitments](https://www.cms.gov/files/document/electronic-prior-authorization-industry-commitments-finalized-proposed-rulemaking.pdf)

---

## Section 03 &mdash; AI &amp; Automation Deep Dive

### Black Book&rsquo;s 2027 MSO Survey: 55% Are Buying Reimbursement Intelligence and Revenue Cycle Automation, but 65% of Physicians Fear Inaccurate Automated Actions

Black Book Research reports that reimbursement intelligence and automation lead the 2027 MSO buying agenda, based on 2026 fieldwork with 903 respondents: 119 MSO leaders, 672 physicians, and 112 administrators and financial managers. Among MSO leaders, 55% reported signed or live activity or approved procurement for contract modeling and reimbursement intelligence, and a separate 55% reported the same status for revenue cycle workflow automation. These are vendor-published findings from a press release, and the full methodology was not reviewed.

- **55%** &mdash; MSO leaders with signed, live or approved procurement for reimbursement intelligence (Black Book)
- **55%** &mdash; MSO leaders with the same status for revenue cycle workflow automation
- **65%** &mdash; Physicians who selected inaccurate automated actions as a concern
- **50%** &mdash; MSO leaders who selected the same concern

The concern is not a reason to wait. It is a reason to buy with controls: 55% of administrators and financial managers also flagged inaccurate automated actions. Ask any vendor how its automation is audited, how exceptions reach a human, and how you can reverse an automated action. athenahealth&rsquo;s 2027 outlook similarly expects more accountability to move upstream, toward catching preventable claim issues before submission.

> **Key Insight:** Automation that a team does not trust will not be used. Start with rules-based, reversible workflows such as eligibility checks and claim status, and expand to AI-driven decisions once you have measured error rates.

**Sources:** [Newswire &mdash; Reimbursement Intelligence and Automation Drive the 2027 MSO Buying Agenda (Black Book Research)](https://www.newswire.com/news/reimbursement-intelligence-and-automation-drive-the-2027-mso-buying-agenda) &bull; [Webull &mdash; Black Book 2027 MSO Buying Agenda (syndicated)](https://www.webull.com/news/15702824380335104) &bull; [athenahealth &mdash; How to Prepare for Healthcare Revenue Cycle Shifts in 2027](https://www.athenahealth.com/resources/blog/revenue-cycle-management-predictions-2027) &bull; [HFMA &mdash; Predict, Prevent, Perform: The AI Evolution of Denials Management](https://www.hfma.org/topics/revenue-cycle/article/predict-prevent-perform-the-ai-evolution-of-denials-management/)

---

## Section 04 &mdash; Coding Updates

### CPT 2027 Is Live Today: 299 New Codes, 10 New AI Codes, and a Category III Range Deleted

The AMA&rsquo;s CPT 2027 code set takes effect today, January 1, 2027, with 299 new codes, 74 revisions and 80 deletions, for 453 editorial changes in total. Ten of the new codes relate to AI, bringing the total number of AI-related CPT codes to 43, and the AMA updated its Appendix S taxonomy that classifies medical AI as assistive, augmentative or autonomous. The release comes while the AMA faces a federal lawsuit challenging its copyright over the code set.

- **299** &mdash; New CPT codes effective Jan. 1, 2027 (AMA)
- **453** &mdash; Total editorial changes: 299 new, 74 revised, 80 deleted
- **43** &mdash; AI-related CPT codes after 10 additions
- **9** &mdash; New hernia repair codes for open, laparoscopic and thoracoscopic diaphragmatic repairs

1. **Category III deletions.** AAPC reports Category III codes 0408T&ndash;0418T are deleted effective January 1, 2027. Check charge masters and claim scrubbers for these codes and find the replacement codes before the first claim drops.
2. **Specialty changes.** Coverage includes radiology, maternity care, ventricular assist devices, prostate biopsy, biofeedback and sleep medicine, in addition to hernia repair.
3. **Early-release Category III codes.** Some Category III codes took effect earlier, in October 2026, so a single January 1 system update can miss them.
4. **ICD-10-CM.** This week&rsquo;s research did not surface FY 2027 ICD-10-CM details. Verify your diagnosis code table against the CMS and NCHS release pages.

> **Action Required:** Confirm your EHR, practice management system and clearinghouse scrubber all loaded CPT 2027. In the first billing cycle, a cluster of invalid-code rejections usually means a code table was not updated.

**Sources:** [AMA &mdash; AMA Releases CPT 2027 Code Set](https://www.ama-assn.org/press-center/ama-press-releases/ama-releases-cpt-2027-code-set) &bull; [Becker&rsquo;s &mdash; AMA Releases CPT 2027 Code Set With 299 New Codes, 10 for AI](https://www.beckershospitalreview.com/finance/revenue-cycle-management/ama-releases-cpt-2027-code-set-with-299-new-codes-10-for-ai/) &bull; [AAPC &mdash; Learn What&rsquo;s New in CPT 2027](https://www.aapc.com/blog/94466-learn-whats-new-in-cpt-2027/) &bull; [Healthcare Dive &mdash; New 2027 CPT Codes Released as AMA Faces Mounting Criticism](https://www.healthcaredive.com/news/new-2027-cpt-codes-released-ama-criticism/883587/) &bull; [Radiology Business &mdash; AMA Releases 2027 CPT Code Set, Including Key Updates in Radiology](https://radiologybusiness.com/topics/healthcare-management/healthcare-economics/american-medical-association-releases-2027-cpt-code-set-including-key-updates-radiology)

---

## Section 05 &mdash; Revenue Velocity / KPIs

### Denials Start Before the Claim: Why 2027 Revenue Velocity Work Moves Upstream

athenahealth&rsquo;s December 2026 outlook expects more investment and accountability to move upstream in 2027, toward identifying preventable claim issues before submission, with more weight on payer intelligence and interoperability in technology decisions. Experian Health&rsquo;s 2026 predictions point the same way: denials are expected to keep rising, and more than one-third of providers report denial rates of 10% or more. These are vendor perspectives, so validate against your own data.

- **&gt;33%** &mdash; Providers reporting denial rates of 10% or more (Experian Health)
- **42%** &mdash; Respondents naming AI-driven revenue cycle management a top focus area (HFMA)
- **Upstream** &mdash; Direction of 2027 investment: preventing claim issues before submission (athenahealth)

#### Where You Should Be &mdash; Revenue Velocity Checks

| Check | Where You Should Be | Why It Matters |
|---|---|---|
| Clean claim rate | &ge;95% first pass (98% best practice) | Fixes the claim before it becomes a denial (HFMA; MGMA/Conifer) |
| Initial denial rate | &lt;5% best practice; 5&ndash;10% average | More than one-third of providers report 10% or more (Experian) |
| Days in A/R | &lt;40 days (top performers &lt;30) | Track by payer to find slow remitters |
| Front-end checks | Eligibility and authorization verified before the visit | Upstream prevention is the 2027 theme |

Because payers are also using AI to manage claims, practices should measure denial rate by payer and by reason code monthly and feed the top three causes back to the front desk and coding team.

> **Key Insight:** The cheapest denial is the one that never happens. Put your first 2027 automation dollar on eligibility, authorization and claim edits before appeals tooling.

**Sources:** [athenahealth &mdash; How to Prepare for Healthcare Revenue Cycle Shifts in 2027](https://www.athenahealth.com/resources/blog/revenue-cycle-management-predictions-2027) &bull; [Experian Health &mdash; Predictions for the RCM Industry in 2026](https://www.experian.com/blogs/healthcare/5-revenue-cycle-management-predictions-for-2026/) &bull; [HFMA &mdash; Battle of the Bots Intensifies Over Denials](https://www.hfma.org/revenue-cycle/denials-management/battle-of-the-bots-intensifies-over-denials/) &bull; [MGMA/Conifer &mdash; Physician Revenue Cycle KPI White Paper (2023)](https://www.mgma.com/getkaiasset/64027d0a-cff9-43c6-8b43-17d6588d2413/PRCM-KPIWhitePaper-Final-19April23.pdf)

---

## Section 06 &mdash; Technology Spotlight

### Integration Is the Buying Criterion: 96% of AI Evaluators Say EHR, PM and RCM Integration Will Decide Vendor Choice

A September 2026 Black Book flash survey of 1,184 practice executives found that 96% of AI evaluators within medical groups said integration with existing EHR, practice management and revenue cycle systems will be a major buying criterion. Practices are moving faster on targeted automation and outsourcing projects while staying cautious about large platform replacements. Black Book estimates revenue cycle management is the largest spending pool in its assessment, at about $160 billion in U.S. addressable spending.

- **96%** &mdash; AI evaluators naming system integration a major buying criterion (Black Book)
- **45%** &mdash; MSO leaders with signed, live or approved procurement for credentialing and enrollment technology
- **$160B** &mdash; Black Book estimate of U.S. addressable revenue cycle spending

For independent practices the practical reading is to treat the stack as modular: eligibility and authorization automation up front, coding assist mid-cycle, denial analytics at the back, with FHIR-ready interfaces to your EHR and practice management system. With the January 1 API deadline passing today, ask every vendor for written plans on how it will send and receive electronic prior authorization.

> **Key Insight:** Ask each vendor for its FHIR prior authorization readiness plan in writing, and for references from practices your size.

**Sources:** [Financial Content &mdash; Black Book Top Medical Group Technology and Services Vendors (Sept. 24, 2026)](https://www.financialcontent.com/article/accwirecq-2026-9-24-black-book-announces-top-medical-group-technology-and-services-vendors-as-physician-practices-accelerate-2027-technology-ai-and-outsourcing-decisions) &bull; [Newswire &mdash; Black Book Announces Top Medical Group Technology and Services Vendors](https://www.newswire.com/news/black-book-announces-top-medical-group-technology-and-services-vendors-as) &bull; [Newswire &mdash; Reimbursement Intelligence and Automation Drive the 2027 MSO Buying Agenda](https://www.newswire.com/news/reimbursement-intelligence-and-automation-drive-the-2027-mso-buying-agenda)

---

## Section 07 &mdash; Compliance Corner

### Price Transparency Enforcement in 2026: Hundreds of Warning Letters, Few Fines, and Only Requests for Information in the 2027 Rule

The CY 2026 OPPS/ASC final rule&rsquo;s hospital price transparency changes, including publishing actual dollar amounts in machine-readable files, took effect January 1, 2026, with enforcement starting April 1, 2026. Becker&rsquo;s reports CMS sent hundreds of warning letters with few fines. Hospitals can also reduce a penalty by 35% by waiving their right to a hearing before an administrative law judge. The CY 2027 proposed rule included only requests for information on hospital price transparency, so the 2027 rule is not a new compliance cliff on this topic.

- **Apr. 1** &mdash; 2026 enforcement start for the updated machine-readable file requirements (CMS)
- **35%** &mdash; Penalty reduction for hospitals that waive an administrative law judge hearing
- **Jan. 4** &mdash; Comment deadline for the OPPS price transparency standardization RFI (HFMA)

Practices are not the direct target, but hospital-affiliated practices share patients&rsquo; cost conversations with the facility. Patient estimates that omit professional fees are the pattern the FTC flagged in its October 2026 letters to large health systems, so confirm how your estimates present physician charges. Also note that Becker&rsquo;s reported lawmakers sent a bill to the president that would write hospital price transparency requirements into federal law; this issue did not verify whether it was enacted.

> **Warning:** Audit your good-faith estimates and patient quotes. If an estimate leaves out a professional or facility component, fix the template now.

**Sources:** [Becker&rsquo;s &mdash; Price Transparency in 2026: Few Fines, Hundreds of Warnings, New Rules Ahead](https://www.beckershospitalreview.com/finance/price-transparency-in-2026-few-fines-hundreds-of-warnings-new-rules-ahead/) &bull; [CMS &mdash; CY 2026 OPPS/ASC Final Rule: Hospital Price Transparency Policy Changes](https://www.cms.gov/newsroom/fact-sheets/cy-2026-opps-ambulatory-surgical-center-final-rule-hospital-price-transparency-policy-changes) &bull; [Holland &amp; Knight &mdash; CY 2027 OPPS/ASC Final Rule](https://www.hklaw.com/en/insights/publications/2026/11/cms-issues-sweeping-cy-2027-hospital-opps-asc-final-rule) &bull; [HFMA &mdash; Healthcare Price Transparency](https://www.hfma.org/price-transparency/cmss-latest-transparency-rule-aims-to-make-price-estimates-more-exact/)

---

## Section 08 &mdash; Independent Practice Watch

### Independent Practices Enter 2027 With a Pay Cut and a Blind Spot: Only 24% Can See Where Revenue Leaks

Veradigm&rsquo;s State of Independent Medical Practice 2026, a survey of 360 practice leaders, found only 24% report high or complete visibility into where they lose revenue, and nearly half report rising claim denials. Ventra Health&rsquo;s 2027 trend report frames the year as a continuation of shrinking reimbursement, regulatory hurdles and difficult payer behavior, and flags a proposed change to APM status determinations that could affect groups billing through multiple TINs. A December 2026 Medical Economics piece describes persistently thinning margins for independent groups. These are vendor-sourced views, but they agree with the fee schedule math above.

- **24%** &mdash; Independent practices with high or complete visibility into where revenue is lost (Veradigm)
- **54%** &mdash; Report increased financial pressure (Veradigm)
- **94%** &mdash; Approached about acquisition or consolidation in the past two years
- **2.31%** &mdash; Final 2027 Medicare conversion factor cut for most physicians

#### Where You Should Be &mdash; Independent Practice Scorecard

| KPI | Where You Should Be | Reference | Priority |
|---|---|---|---|
| **Days in A/R** | &lt;40 days (top performers &lt;30) | MGMA-based benchmark | Track by payer |
| **Clean claim rate** | &ge;95% first pass (98% best practice) | HFMA; MGMA/Conifer | Fix top 3 edits |
| **Initial denial rate** | &lt;5% best practice; 5&ndash;10% average | MGMA/Conifer white paper | Segment by payer |
| **Revenue visibility** | Monthly dashboard by payer and denial reason | Only 24% have it (Veradigm) | Build first |

Caveat: benchmark definitions vary and several figures are vendor-sourced; use MGMA DataDive for specialty-specific targets. Sequence matters: visibility first, then front-end fixes, then back-end appeals.

> **Action Required:** With the 2027 cut now in effect, build a one-page monthly report: denial rate by payer, A/R days by payer, unbilled encounters, and write-offs by denial reason. If you bill through multiple TINs, ask your advisor how APM status is determined for your group.

**Sources:** [Veradigm &mdash; State of Independent Medical Practice 2026](https://learn.veradigm.com/state-of-independent-medical-practice-2026) &bull; [Becker&rsquo;s &mdash; Ventra Health 2027 RCM Trend Report](https://www.beckershospitalreview.com/finance/revenue-cycle-management/ventra-health-2027-rcm-trend-report/) &bull; [Medical Economics &mdash; How Physician Groups Can Protect Autonomy by Strengthening the Business Side (Dec. 28, 2026)](https://www.medicaleconomics.com/view/how-physician-groups-can-protect-autonomy-by-strengthening-the-business-side-of-the-practice) &bull; [AMA &mdash; To Guard Physician Practice Autonomy, Boost Your RCM Efforts](https://ama-assn.org/practice-management/private-practices/guard-physician-practice-autonomy-boost-your-rcm-efforts) &bull; [MGMA/Conifer &mdash; Physician Revenue Cycle KPI White Paper (2023)](https://www.mgma.com/getkaiasset/64027d0a-cff9-43c6-8b43-17d6588d2413/PRCM-KPIWhitePaper-Final-19April23.pdf)

---

## Section 09 &mdash; Specialty RCM Spotlight

### Specialty RCM Spotlight: The Ambulatory Specialty Model Begins Today for Cardiology and Orthopedics, With CPT 2027 Changes for Radiology

The Ambulatory Specialty Model (ASM), a mandatory two-sided risk model, begins January 1, 2027 for heart failure (cardiology) and low back pain (including orthopedic surgery) specialists. Per the ACC and Sheppard Mullin coverage carried from last week&rsquo;s issue, it runs five performance years with payment adjustments of up to 9% in payment year 2029 rising to 12% by 2033, scored 50% quality and 50% cost.

| Specialty | 2027 Update | Data Point | Do This Week |
|---|---|---|---|
| **Primary Care** | Time-based services are exempt from the efficiency adjustment; groups welcomed CMS&rsquo;s recognition that primary care may be undervalued | Largely shielded from the &minus;2.5% adjustment | Confirm care management codes and G2211 load |
| **Cardiology** | Heart failure ASM begins Jan. 1 | 2,215 clinicians in the HF cohort | Check ASM participant list; map HF quality measures |
| **Orthopedics** | Low back pain ASM includes orthopedic surgery; AAOS had urged at least a one-year delay | 3,319 clinicians in the low back pain cohort | Review spinal episode spend and lumbar MRI ordering |
| **Oncology** | AMA analysis of the 2026 rule said the efficiency adjustment plus lower facility rates left more than one-third of oncologists facing 10&ndash;20% cuts | &gt;33% of oncologists exposed (2026 analysis) | Model drug and facility mix against the 2027 tables |
| **Radiology** | CPT 2027 includes key radiology updates | Review new and revised radiology codes | Update charge master and coding crosswalks |

Mental health and gastroenterology: no verified specialty-specific updates surfaced in this week&rsquo;s research, so they are omitted rather than filled with unverified figures.

> **Warning:** Oncology figures come from the AMA&rsquo;s analysis of the 2026 rule and may not carry over to 2027. The ASM cohort counts and adjustment schedule come from prior coverage of the final rule; confirm against CMS participant lists and tables for your practice.

**Sources:** [ACC &mdash; CMS Finalizes Ambulatory Specialty Model for HF Beginning January 2027](https://www.acc.org/Latest-in-Cardiology/Articles/2026/11/10/15/21/CMS-Finalizes-Ambulatory-Specialty-Model-For-HF-Beginning-January-2027) &bull; [Sheppard Mullin &mdash; Mandatory ASM for Cardiology and Low Back Pain](https://www.sheppard.com/insights/blogs/cms-finalizes-mandatory-ambulatory-specialty-model-for-cardiology-and-low-back-pain) &bull; [Radiology Business &mdash; AMA Releases 2027 CPT Code Set, Including Key Updates in Radiology](https://radiologybusiness.com/topics/healthcare-management/healthcare-economics/american-medical-association-releases-2027-cpt-code-set-including-key-updates-radiology) &bull; [ACP &mdash; Proposed 2027 Fee Schedule Contains Positive Provisions for Primary Care](https://www.acponline.org/advocacy/acp-advocate/archive/august-14-2026/proposed-medicare-physician-fee-schedule-for-2027-contains-positive-provisions-for-primary-care)

---

## Section 10 &mdash; This Week's Action Items

### This Week&rsquo;s Action Items &mdash; 9-Step January 1&ndash;7 Checklist

- [ ] **Reconcile 2027 Medicare rates (complete by January 8)** &mdash; Check the conversion factor and first remittances against expected allowed amounts (Section 01).
- [ ] **Confirm CPT 2027 loaded everywhere (complete by January 8)** &mdash; Verify EHR, practice management system and clearinghouse scrubber; replace deleted codes 0408T&ndash;0418T (Section 04).
- [ ] **Confirm payer-by-payer electronic PA availability (complete by January 15)** &mdash; Document which payers accept electronic requests versus fax or portal (Section 02).
- [ ] **Write an automation control policy (complete by January 22)** &mdash; Define audit, exception and reversal steps before expanding automation (Section 03).
- [ ] **Track denials upstream (ongoing)** &mdash; Report denial rate by payer and reason monthly; fix the top three causes at the front end (Section 05).
- [ ] **Request integration and FHIR readiness letters from vendors (complete by January 15)** &mdash; Ask for written plans and references from practices your size (Section 06).
- [ ] **Audit patient estimate templates (complete by January 15)** &mdash; Make sure professional and facility fees are shown (Section 07).
- [ ] **Build the four-metric monthly report (complete by January 31)** &mdash; Denial rate, A/R days, unbilled encounters and write-offs by reason (Section 08).
- [ ] **Cardiology and orthopedics: confirm ASM participation (complete by January 15)** &mdash; Review the CMS participant list and map quality and cost measures (Section 09).

**Sources:** [CMS &mdash; CY 2027 PFS Final Rule Fact Sheet](https://www.cms.gov/newsroom/fact-sheets/calendar-year-cy-2027-medicare-physician-fee-schedule-final-rule) &bull; [CMS &mdash; CMS-0057-F](https://www.cms.gov/cms-interoperability-and-prior-authorization-final-rule-cms-0057-f) &bull; [AMA &mdash; CPT 2027 Code Set](https://www.ama-assn.org/press-center/ama-press-releases/ama-releases-cpt-2027-code-set) &bull; [Veradigm &mdash; State of Independent Practice 2026](https://learn.veradigm.com/state-of-independent-medical-practice-2026)

---

## Big Stat

**24%**

Share of independent practices that report high or complete visibility into where they lose revenue, per Veradigm&rsquo;s 2026 survey of 360 practice leaders &mdash; arriving the same week a 2.31% Medicare cut, CPT 2027 and the prior authorization API deadline all take effect. Practices that can see where revenue leaks, and automate the front end, keep more of what they earn.

Sources: Veradigm &bull; CMS &bull; AMA &bull; Black Book

---

**RCM Pulse Weekly** &mdash; Volume 1, Issue 1 &bull; January 1, 2027

Next issue: January 8, 2027
