# RCM Pulse Weekly
## Revenue Cycle Management Intelligence for Medical Practices

**December 18, 2026 &bull; Volume 12, Issue 3**

---

## In This Issue

01. CMS-1848-F Is Final: $32.9548 Conversion Factor, a 2.31% Cut for Non-APM Clinicians, and a Softened Same-Day E/M Penalty &mdash; What Your January 1 Fee Schedule Must Reflect
02. AHIP&rsquo;s December 7 Data: 72% of Medical PA Requests Now Electronic, 68% of Approvals in Real Time &mdash; With the January 1 FHIR API Deadline 14 Days Away
03. Autonomous Coding Gets Its Funding Wave: XpertDox Raises $20M, AKASA Launches an Autonomous Mid-Cycle Platform &mdash; and Spending Is Up 125%
04. CPT 2027 Adds 10 AI-Related Codes (43 Total) &mdash; and ICD-10-CM FY 2027 Is Already Live With 190 New Codes Per AAPC-Based Counts: Reconcile Your Rejections Now
05. Initial Denials Fall to 10.63% in H1 2026 &mdash; But Private-Payer Denials Hit 19.98% and Hospitals Still Lost $48.4B to Net Revenue Leakage
06. Technology Spotlight: What Best in KLAS 2026 Says About the RCM Stack &mdash; CodaMetrix in Autonomous Coding, Waystar and Experian in Patient Access, Quadax in Claims
07. Compliance Corner: January 1 FHIR API Mandate, Hospital Price Transparency Enforcement, and Payer Downcoding Policies Under Regulatory Review
08. Independent Practice Watch: Only 24% Have Revenue Visibility &mdash; Why a Fee Schedule Cut Lands Hardest on Practices Without a Dashboard
09. Specialty RCM Spotlight: Primary Care, Cardiology, Orthopedics, Oncology, Radiology, and Mental Health &mdash; What the 2027 Rules Mean by Specialty
10. This Week&rsquo;s Action Items &mdash; 10-Step December 18&ndash;24 Checklist

---


## Section 01 &mdash; Regulatory / Payment Updates

### CMS-1848-F Is Final: $32.9548 Conversion Factor, a 2.31% Cut for Non-APM Clinicians, and a Softened Same-Day E/M Penalty &mdash; What Your January 1 Fee Schedule Must Reflect

CMS released the CY 2027 Medicare Physician Fee Schedule final rule on November 4, 2026, and it takes effect January 1, 2027. The final rule is steeper than the July proposal: the conversion factor for qualifying alternative payment model (APM) participants falls from $33.5675 to $32.9548, and HFMA reports a 1.83% reduction for APM participants and a 2.31% reduction for non-participants. The cut reflects the expiration of the temporary 2026 payment boost. Last week&rsquo;s issue covered the congressional stopgap that may soften the first quarter; the underlying rule is what your fee schedule defaults to when any temporary update lapses.

- **2.31%** &mdash; Final 2027 cut to the Medicare conversion factor for non-APM clinicians (HFMA)
- **1.83%** &mdash; Final 2027 cut for qualifying APM participants
- **$32.9548** &mdash; Final 2027 conversion factor for qualifying APM participants (from $33.5675)
- **+2.3%** &mdash; CY 2027 OPPS payment rate increase finalized the same day (Nov. 4)

#### Three Provisions That Change Billing, Not Just Rates

1. **Same-day E/M with a procedure.** CMS finalized its proposal to revise payment for evaluation services furnished the same day as a procedure. Medical Economics reports the final version softens the penalty relative to the proposal, but ACP continues to oppose payment reductions tied to modifier 25. Model your modifier 25 volume before January 1.
2. **Practice expense methodology.** The rule phases out reliance on outdated specialty-level survey data, revises indirect practice expense allocation, and adds a stabilization adjustment to smooth year-to-year volatility. Expect the redistribution to land differently by specialty and by site of service.
3. **Remote physiologic monitoring.** Fierce Healthcare reports CMS delayed its restriction on third-party RPM vendors. Do not retire RPM billing workflows yet, but document vendor arrangements now.

On the facility side, the CY 2027 OPPS/ASC final rule also expands site-neutral payment to off-campus imaging services, specifically imaging without contrast. Practices that bill technical components through hospital-affiliated departments should confirm how their contracts treat that change.

> **Action Required:** Pull your top 20 CPT codes by Medicare revenue and compare the CMS-1848-F rates against what your billing system will load on January 1. Confirm with your vendor which conversion factor (base rule or any temporary update) is applied, and who owns the manual override if a temporary update is enacted or lapses mid-quarter.

**Sources:** [CMS &mdash; CY 2027 PFS Final Rule Fact Sheet](https://www.cms.gov/newsroom/fact-sheets/calendar-year-cy-2027-medicare-physician-fee-schedule-final-rule) &bull; [Holland &amp; Knight &mdash; CMS Issues CY 2027 PFS Final Rule](https://www.hklaw.com/en/insights/publications/2026/11/cms-issues-cy-2027-medicare-physician-fee-schedule-final-rule) &bull; [Fierce Healthcare &mdash; CMS Finalizes Steeper Medicare Physician Pay Cuts for 2027](https://www.fiercehealthcare.com/regulatory/cms-finalizes-final-medicare-rule-deeper-cuts-physician-pay-delays-rpm-restrictions-2029) &bull; [Medical Economics &mdash; Final 2027 Fee Schedule Softens the Same-Day Visit Penalty](https://www.medicaleconomics.com/view/medicare-s-final-2027-fee-schedule-cuts-physician-pay-more-than-proposed-but-softens-the-same-day-visit-penalty) &bull; [HFMA &mdash; 2027 Medicare Physician Fee Schedule Cuts Explained](https://www.hfma.org/payment-reimbursement-and-managed-care/2027-medicare-physician-fee-schedule-cuts-explained-hfma/) &bull; [Holland &amp; Knight &mdash; CY 2027 OPPS/ASC Final Rule](https://www.hklaw.com/en/insights/publications/2026/11/cms-issues-sweeping-cy-2027-hospital-opps-asc-final-rule)

---

## Section 02 &mdash; Prior Authorization / Payer Relations

### AHIP&rsquo;s December 7 Data: 72% of Medical PA Requests Now Electronic, 68% of Approvals in Real Time &mdash; With the January 1 FHIR API Deadline 14 Days Away

AHIP released new data on December 7 showing that about 72% of prior authorization requests for medical services across major markets were submitted electronically &mdash; more than 28 million requests &mdash; and that 68% of electronic approvals in the first half of 2026 were issued in real time. Insurers have pledged that at least 80% of electronic PA approvals will be answered in real time in 2027. These are payer-reported figures; the practice-level experience remains more uneven (a Q1 2026 survey found only 44% of respondents believe their payers prioritize clarity and patient well-being).

- **72%** &mdash; Share of medical PA requests submitted electronically (AHIP, Dec. 7, 2026)
- **68%** &mdash; Electronic PA approvals issued in real time, first half of 2026
- **80%** &mdash; Insurer pledge: real-time answers for electronic PA approvals in 2027
- **14 days** &mdash; Until CMS-0057-F Prior Authorization API requirements take effect (Jan. 1, 2027)

#### What Changes for Front-End Workflow

Impacted payers (Medicare Advantage, Medicaid managed care, CHIP, and federal exchange plans) must implement the Prior Authorization API, Provider Access API, and Payer-to-Payer API by January 1, 2027. The 2026 operational provisions are already live: 72-hour decisions for urgent requests and seven calendar days for standard requests. Practices should treat the first quarter of 2027 as a testing window &mdash; track which payers can actually return documentation requirements and decisions through your EHR or clearinghouse, and escalate gaps.

Payer-side movement continues: Becker&rsquo;s reports Cigna has reduced overall medical PA volume by approximately 15%, UnitedHealthcare has promised further cuts to PA by year-end, and Humana is exiting Medicare Advantage plans covering roughly 600,000 members in 2027. Fairview Health Services will stop scheduling patients with UnitedHealthcare Medicare Advantage plans effective January 1, 2027, a reminder that contract disputes can override PA improvements.

> **Warning:** A faster payer decision does not help a practice that submits PA by fax or phone. If your PA volume is still largely manual, you are in the minority of requests that miss the 72% electronic share &mdash; and the first to feel delays when payers shift staffing to API channels.

**Sources:** [AJMC &mdash; Health Plans Boost Electronic Prior Authorization, Real-Time Responses (Dec. 9, 2026)](https://www.ajmc.com/view/health-plans-boost-electronic-prior-authorization-real-time-responses) &bull; [Healthcare Finance News &mdash; AHIP: 72% of Prior Auth Requests Are Submitted Electronically](https://www.healthcarefinancenews.com/news/ahip-72-prior-auth-requests-are-submitted-electronically) &bull; [CMS &mdash; Electronic Prior Authorization Overview (CMS-0057-F)](https://www.cms.gov/priorities/electronic-prior-authorization/overview) &bull; [Becker&rsquo;s Payer &mdash; 5 Payers Changing Prior Authorization Policies in December](https://www.beckerspayer.com/policy-updates/5-payers-changing-prior-authorization-policies-in-december/) &bull; [TechTarget &mdash; United Promises Another 30% Cut to Prior Auths in 2026](https://www.techtarget.com/healthcarepayers/news/366642707/United-promises-another-30-cut-to-prior-auths-in-2026)

---

## Section 03 &mdash; AI &amp; Automation Deep Dive

### Autonomous Coding Gets Its Funding Wave: XpertDox Raises $20M, AKASA Launches an Autonomous Mid-Cycle Platform &mdash; and Spending Is Up 125%

Capital continues to flow toward autonomous coding. On November 11, XpertDox announced a $20 million Series A led by Savant Growth; the company claims its AI codes 91% of claims without human review (a vendor claim, not independently audited). On October 2, AKASA launched an autonomous platform for the mid-cycle covering inpatient coding and clinical documentation, claiming coding completes in under 90 seconds after discharge. Arintra raised about $25 million in a Series B in August, and Charta Health raised $55 million, bringing its total to $85 million. A Capstone Partners report puts spending on autonomous coding and billing at $450 million, up 125% year over year.

- **$450M** &mdash; Autonomous coding and billing spend, up 125% year over year (Capstone Partners, Sept. 2026)
- **$20M** &mdash; XpertDox Series A, announced Nov. 11, 2026
- **91%** &mdash; Share of claims XpertDox says its AI codes unaided (vendor claim)
- **&lt;90 sec** &mdash; AKASA-stated inpatient coding time after discharge (vendor claim)

#### The Adoption Gap Is Denials, Not Coding

HFMA reports that denials management has been slower to adopt AI than other RCM functions because of persistent distrust in what AI can achieve, even as products like FinThrive&rsquo;s Denials Prevention Manager target high-risk claims before submission. Healthcare Dive adds that payers are strengthening their own AI claim tools, which makes provider-side prevention more urgent. For practices, the lesson is sequencing: automate the high-volume, rules-based work first (eligibility, claim scrubbing, status checks), then add predictive denial scoring once you have clean historical data.

> **Key Insight:** Most of these launches target hospitals and large groups. Independent practices should ask vendors for specialty-specific accuracy audits, the human-review rate, and who is accountable for coding errors before signing &mdash; vendor accuracy claims are not substitutes for your own compliance sampling.

**Sources:** [HIT Consultant &mdash; AKASA Launches Autonomous AI Mid-Cycle Platform](https://hitconsultant.net/2026/10/02/akasa-launches-autonomous-ai-mid-cycle-platform-inpatient-coding-cdi/) &bull; [FourWeekMBA &mdash; XpertDox Raises $20M as Its AI Codes 91% of Claims Unaided](https://fourweekmba.com/ai-xpertdox-raises-20m-as-its-ai-codes-91-of-claims-unaided/) &bull; [HIT Consultant &mdash; Arintra Autonomous Medical Coding Funding](https://hitconsultant.net/2026/08/24/arintra-autonomous-medical-coding-funding/) &bull; [MobiHealthNews &mdash; Charta Health Raises $55M](https://www.mobihealthnews.com/news/charta-health-raises-55m-raise-launches-new-ai-coding-tools) &bull; [Healthcare Dive &mdash; FinThrive Bets AI Can Prevent Denials With New Product](https://www.healthcaredive.com/news/FinThrive-bets-AI-can-prevent-denials-with-new-product/883624/) &bull; [HFMA &mdash; AI Adoption in Denials Management Lags as Other RCM Uses Expand](https://www.hfma.org/revenue-cycle/denials-management/ai-adoption-in-denials-management-lags-as-other-rcm-uses-expand/)

---

## Section 04 &mdash; Coding Updates

### CPT 2027 Adds 10 AI-Related Codes (43 Total) &mdash; and ICD-10-CM FY 2027 Is Already Live With 190 New Codes Per AAPC-Based Counts: Reconcile Your Rejections Now

Two code sets are in play at once. The AMA&rsquo;s CPT 2027 set (effective January 1, 2027) contains 453 editorial changes: 299 new codes, 74 revisions, and 80 deletions. It adds 10 new AI-related codes for a total of 43, three new ventricular-assist device codes, updated prostate biopsy codes and guidelines, and a time-based code structure for biofeedback training. Meanwhile ICD-10-CM FY 2027 took effect October 1, 2026 with no grace period; AAPC-based and MGMA reporting counts 190 new, 30 deleted, and 4 revised codes (an earlier July analysis cited 238 new codes, so verify counts against CMS addenda). CMS also finalized 103 new ICD-10-PCS codes.

- **453** &mdash; CPT 2027 total editorial changes (299 new, 74 revised, 80 deleted)
- **43** &mdash; Total AI-related CPT codes after 10 additions in CPT 2027
- **190** &mdash; New ICD-10-CM codes effective Oct. 1, 2026 (AAPC/MGMA-based count; sources vary)
- **Jan 1** &mdash; CPT 2027 effective date &mdash; 14 days away

#### Where Rejections Will Come From

1. **FY 2027 ICD-10-CM specificity.** Themes include more precise anatomical specificity for cancer and infection sites and dedicated codes for genetic and rare-disease diagnoses. Unspecified codes are the likeliest to draw front-end edits and medical-necessity denials in oncology and infectious disease.
2. **CPT 2027 charge master.** Add new codes and retire deleted ones in the CDM and superbill before January 1; deleted codes billed on January dates of service reject at the clearinghouse.
3. **Biofeedback and prostate biopsy.** Time-based biofeedback structure and revised prostate biopsy guidance both change documentation requirements. Train clinicians on what time and technique elements must appear in the note.

> **Action Required:** Run a denial report for October&ndash;December claims filtered to diagnosis-related rejection reasons. If you see a cluster of invalid or non-specific diagnosis edits, your FY 2027 ICD-10-CM table update did not load correctly. Fix it before January volume hits.

**Sources:** [AMA &mdash; AMA Releases CPT 2027 Code Set](https://www.ama-assn.org/press-center/ama-press-releases/ama-releases-cpt-2027-code-set) &bull; [AAPC &mdash; Learn What&rsquo;s New in CPT 2027](https://www.aapc.com/blog/94466-learn-whats-new-in-cpt-2027/) &bull; [Healthcare Dive &mdash; New 2027 CPT Codes Released as AMA Faces Mounting Criticism](https://www.healthcaredive.com/news/New-2027-CPT-codes-released-as-AMA-faces-mounting-criticism/883587/) &bull; [MGMA &mdash; 2027 ICD-10 Change Tool](https://www.mgma.com/member-tools/2027-icd-10-change-tool) &bull; [Physicians Practice &mdash; 10 FY 2027 ICD-10 Changes That Will Bounce Your Claims](https://www.physicianspractice.com/view/10-fy-2027-icd-10-changes-that-will-bounce-your-claims) &bull; [Wolters Kluwer &mdash; 2027 ICD-10 Code Updates](https://www.wolterskluwer.com/en/expert-insights/2027-icd-10-code-updates-key-changes-and-impacts)

---

## Section 05 &mdash; Revenue Velocity / KPIs

### Initial Denials Fall to 10.63% in H1 2026 &mdash; But Private-Payer Denials Hit 19.98% and Hospitals Still Lost $48.4B to Net Revenue Leakage

Kodiak Solutions data shows the overall initial claim denial rate fell to 10.63% in the first half of 2026 from 12.00% in the first half of 2025 &mdash; but the private-payer initial denial rate was 19.98%, and Healthcare Dive reports net revenue leakage reached $48.4 billion. Healthcare Dive&rsquo;s analysis also notes that insurers may be denying less up front only to claw back more later through post-payment audits and recoupments. Experian&rsquo;s State of Claims 2026 survey (204 respondents, fielded August 2026) found 40% of providers say 10% or more of their claims are denied, versus 41% in 2025 and 31% in 2022.

- **10.63%** &mdash; Overall initial denial rate, H1 2026 (down from 12.00% in H1 2025; Kodiak)
- **19.98%** &mdash; Initial denial rate for private payers, H1 2026 (Kodiak)
- **$48.4B** &mdash; Net revenue leakage reported in Kodiak&rsquo;s 2026 data (Healthcare Dive)
- **40%** &mdash; Providers reporting 10%+ of claims denied, 2026 (Experian)

#### Velocity Targets to Track Weekly

| KPI | Target | Source Note |
|---|---|---|
| **Days in A/R** | &lt;40 days; &lt;30 for top performers | Commonly cited MGMA-based benchmark; 43% of MGMA poll respondents report A/R unchanged vs. last year |
| **Clean claim rate** | &ge;95% first pass | HFMA/MGMA-cited target; MGMA 2023 family medicine median was 85.0% |
| **Initial denial rate** | Industry avg 5&ndash;10% | Definitions vary widely; track initial and final separately |
| **Private-payer initial denials** | 19.98% (H1 2026) | Kodiak; your payer mix determines your exposure |

> **Warning:** Lower initial denials at the industry level do not mean fewer problems at your practice. Watch post-payment recoupments and take-backs as a separate line item &mdash; if they are not on your dashboard, you cannot see the clawback side of the story.

**Sources:** [Healthcare Dive &mdash; Insurers Deny Less Just to Claw Back More Later](https://www.healthcaredive.com/news/Insurers-deny-less-just-to-claw-back-more-later-analysis/883582/) &bull; [Healthcare Dive &mdash; Hospitals Lost Over $48B From Claims Denials, Uncollected Bills](https://www.healthcaredive.com/news/Hospitals-lost-over-48B-from-claims-denials-uncollected-bills/883647/) &bull; [Experian Health &mdash; State of Claims 2026](https://www.experian.com/blogs/healthcare/state-of-claims-2026/) &bull; [MGMA Stat &mdash; Days in A/R Holds Steady for Most Practices](https://www.mgma.com/mgma-stat/days-in-a/r-holds-steady-for-most-practices-but-payer-pressure-persists-in-2026) &bull; [ADSC &mdash; Is Your Revenue Cycle Actually Healthy? (benchmarks; vendor blog)](https://www.adsc.com/blog/is-your-revenue-cycle-actually-healthy-the-numbers-that-matter-in-2026)

---

## Section 06 &mdash; Technology Spotlight

### Technology Spotlight: What Best in KLAS 2026 Says About the RCM Stack &mdash; CodaMetrix in Autonomous Coding, Waystar and Experian in Patient Access, Quadax in Claims

Best in KLAS 2026 (released February 4) remains the clearest public scorecard for which vendors practices should short-list. CodaMetrix won autonomous coding, Abridge won ambient speech, and Dolbey won computer-assisted coding. In patient access &mdash; the front end where most preventable denials start &mdash; Waystar scored 91.2, ahead of Experian Health at 88.8 and FinThrive at 82.3. In claims management, Quadax&rsquo;s Xpeditor led at 92.8 versus Waystar at 91.6. KLAS&rsquo;s separate July 2026 RCM Suites report gave Waystar an overall &ldquo;A&rdquo; grade and Experian Health a B+.

- **91.2** &mdash; Waystar patient access score, Best in KLAS 2026
- **88.8** &mdash; Experian Health patient access score
- **92.8** &mdash; Quadax Xpeditor claims management score (category leader)
- **A** &mdash; Waystar overall grade, KLAS RCM Suites report (July 2026)

#### The Stack, Layered

- **Generative AI:** Ambient documentation (Abridge), appeal drafting, autonomous coding engines (CodaMetrix, XpertDox, AKASA)
- **AI / ML:** Denial prediction and prevention (FinThrive Denials Prevention Manager), claim scoring, patient access analytics
- **RPA &amp; Rules:** Eligibility checks, claim status, claims management (Quadax Xpeditor, Waystar), FHIR PA API workflows

KLAS scores are survey-based and skew toward larger customers. Ask vendors for small-practice reference customers and implementation timelines, and confirm they support the CMS-0057-F FHIR PA API before the January 1 deadline.

> **Key Insight:** Front-end tooling (eligibility, estimates, PA) is where independent practices get the fastest payback &mdash; and where the KLAS gaps between leaders are smallest, which gives you negotiating leverage.

**Sources:** [Becker&rsquo;s Hospital Review &mdash; The 25 Best RCM Tools in 2026, per KLAS](https://www.beckershospitalreview.com/finance/the-25-best-rcm-tools-in-2026-per-klas/) &bull; [Becker&rsquo;s &mdash; Best in KLAS 2026: Who&rsquo;s Winning in Ambient AI, EHRs, Revenue Cycle and More](https://www.beckershospitalreview.com/healthcare-information-technology/ehrs/best-in-klas-2026-whos-winning-in-ambient-ai-ehrs-revenue-cycle-and-more/) &bull; [HIT Consultant &mdash; KLAS 2026 Revenue Cycle Management Suites Report](https://hitconsultant.net/2026/07/22/klas-2026-revenue-cycle-management-suites-report-insights/) &bull; [Healthcare Dive &mdash; KLAS Names Top Revenue Cycle Management Vendors](https://www.healthcaredive.com/news/KLAS-names-top-revenue-cycle-management-vendors/883773/) &bull; [Healthcare IT News &mdash; Best in KLAS 2026](https://healthcareitnews.com/news/best-klas-2026-sees-positive-disruption-tangible-tech-improvements)

---

## Section 07 &mdash; Compliance Corner

### Compliance Corner: January 1 FHIR API Mandate, Hospital Price Transparency Enforcement, and Payer Downcoding Policies Under Regulatory Review

Three compliance threads converge on the new year. First, CMS-0057-F requires impacted payers to have the Prior Authorization, Provider Access, and Payer-to-Payer APIs in place by January 1, 2027. Second, hospital price transparency enforcement under the CY 2026 OPPS rule began April 1, 2026, with hospitals required to disclose median, 10th, and 90th percentile allowed amounts based on actual remittance data; the FTC has also signaled that transparency breaches may violate consumer-protection law. Third, payer coding policy: Aetna&rsquo;s claims and code review program can downcode level 4 and 5 E/M claims across commercial, Medicare, and student products, while Cigna&rsquo;s downcoding policy has been temporarily paused for California HMO plans pending a Department of Managed Health Care review.

- **Jan 1, 2027** &mdash; CMS-0057-F API deadline for impacted payers
- **Apr 1, 2026** &mdash; Start of enforcement for revised hospital price transparency requirements
- **L4&ndash;L5** &mdash; E/M levels targeted by Aetna&rsquo;s claims and code review program
- **3** &mdash; Payer-side APIs required by Jan. 1, 2027: Prior Auth, Provider Access, Payer-to-Payer

#### What Practices Should Do

Practices are not directly subject to the payer API mandate or hospital price transparency rules, but both change your operating environment. Payer API readiness determines whether electronic PA works; price transparency data will increasingly be used by patients and payers to benchmark your charges. For downcoding, the defense is documentation: ensure level 4 and 5 E/M notes support medical decision-making or total time, and keep a log of payer downcodes for appeals and contract negotiations.

> **Warning:** Do not assume a payer downcoding policy is lawful or final because it is in your provider manual. Pause-and-review actions like the California Cigna pause show regulators are scrutinizing these programs. Track them, appeal them, and cite regulator actions in your appeals.

**Sources:** [CMS &mdash; Electronic Prior Authorization Overview](https://www.cms.gov/priorities/electronic-prior-authorization/overview) &bull; [CMS &mdash; CY 2026 OPPS Final Rule: Hospital Price Transparency Policy Changes](https://www.cms.gov/newsroom/fact-sheets/cy-2026-opps-ambulatory-surgical-center-final-rule-hospital-price-transparency-policy-changes) &bull; [Penn State PORH &mdash; Hospital Price Transparency: Enforcement of 2026 Requirements Starts April 1](https://www.porh.psu.edu/hospital-price-transparency-enforcement-of-2026-requirements-starts-april-1/) &bull; [Becker&rsquo;s Payer &mdash; Payer Reimbursement Policies Making Headlines](https://www.beckerspayer.com/policy-updates/payer-reimbursement-policies-making-headlines-7-updates/) &bull; [Federal Register &mdash; CMS-0057-F Advancing Interoperability and Prior Authorization](https://www.federalregister.gov/documents/2024/02/08/2024-00895/medicare-and-medicaid-programs-patient-protection-and-affordable-care-act-advancing-interoperability)

---

## Section 08 &mdash; Independent Practice Watch

### Independent Practice Watch: Only 24% Have Revenue Visibility &mdash; Why a Fee Schedule Cut Lands Hardest on Practices Without a Dashboard

A Veradigm survey of 360 independent practice leaders, fielded in March 2026, found only 24% have high or complete visibility into where they lose revenue, 54% report financial pressure increased over the prior year, and the top long-term threats are rising operating costs (46%), administrative and regulatory burden (39%), and reimbursement pressure (38%). The AMA estimates private practices need revenue growth of roughly 6% or more just to hold margins &mdash; a bar that a 2.31% conversion factor cut makes harder.

- **24%** &mdash; Independent practices with high or complete visibility into revenue loss (Veradigm)
- **54%** &mdash; Report financial pressure rose over the past 12 months
- **46%** &mdash; Cite rising operating costs as the top long-term threat
- **6%+** &mdash; Revenue growth private practices need just to maintain margins (AMA)

#### Where You Should Be &mdash; Independent Practice Scorecard

| KPI | Where You Should Be | Industry Reference | Priority |
|---|---|---|---|
| **Days in A/R** | &lt;40 days (top performers &lt;30) | MGMA-based benchmark cited by ADSC | Track by payer |
| **Clean claim rate** | &ge;95% first pass (98% best practice) | HFMA; MGMA/Conifer 98% target | Fix top 3 edits |
| **Initial denial rate** | &lt;5% best practice; 5&ndash;10% average | MGMA/Conifer white paper | Segment by payer |
| **Revenue visibility** | Monthly dashboard by payer and denial reason | Only 24% of independents have it (Veradigm) | Build first |

Caveat: benchmark definitions differ across sources and most 2026 figures come from vendor-sponsored material; use MGMA DataDive for specialty-specific targets. The practical priority is sequencing: visibility first (a four-metric monthly report), then front-end fixes (eligibility, PA), then back-end automation.

> **Action Required:** Before year end, build a one-page report with denial rate by payer, days in A/R by payer, unbilled encounter rate, and write-offs by denial reason. You cannot prioritize a January fee schedule response without it.

**Sources:** [Becker&rsquo;s ASC &mdash; The Financial Blind Spots Putting Independent Practices at Risk](https://www.beckersasc.com/asc-transactions-and-valuation-issues/the-financial-blind-spots-putting-independent-practices-at-risk/) &bull; [AMA &mdash; To Guard Physician Practice Autonomy, Boost Your RCM Efforts](https://www.ama-assn.org/practice-management/private-practices/guard-physician-practice-autonomy-boost-your-rcm-efforts) &bull; [AMA &mdash; Keep Your Physician Private Practice Thriving With Smarter RCM](https://www.ama-assn.org/practice-management/private-practices/keep-your-physician-private-practice-thriving-smarter-rcm) &bull; [MGMA/Conifer &mdash; Physician Revenue Cycle KPI White Paper (2023)](https://www.mgma.com/getkaiasset/64027d0a-cff9-43c6-8b43-17d6588d2413/PRCM-KPIWhitePaper-Final-19April23.pdf)

---

## Section 09 &mdash; Specialty RCM Spotlight

### Specialty RCM Spotlight: Primary Care, Cardiology, Orthopedics, Oncology, Radiology, and Mental Health &mdash; What the 2027 Rules Mean by Specialty

| Specialty | Key Update | Data Point |
|---|---|---|
| **Primary Care** | CY 2027 PFS includes targeted increases and new payment opportunities for accountable care, primary and chronic care, and behavioral health, even as baseline rates fall roughly 2%; same-day E/M-with-procedure penalty softened in final rule | Non-APM conversion factor cut of 2.31%; verify how new primary care codes load in your PM system |
| **Cardiology** | Ambulatory Specialty Model (heart failure track) begins January 1, 2027; heart failure attributed to general cardiology based on plurality of Part B claims; three new ventricular-assist device codes in CPT 2027 | Clinicians with 20+ historical HF episodes in covered areas must participate; quality and cost each weighted 50% (CMS has not provided a transition period, per ACC) |
| **Orthopedics** | Low back pain track of the Ambulatory Specialty Model covers orthopaedic surgery, neurosurgery, anesthesiology/pain, and PM&amp;R | Mandatory two-sided risk model; CMS infographic lists 2027&ndash;2031 (other sources cite a longer run &mdash; verify in rule text) |
| **Oncology** | ICD-10-CM FY 2027 adds more precise anatomical specificity for cancer sites; unspecified diagnosis codes are likeliest to draw edits | 190 new ICD-10-CM codes since Oct. 1 (AAPC/MGMA-based count) |
| **Radiology** | CPT 2027 includes key radiology updates and 10 new AI-related codes; OPPS site-neutral payment extended to off-campus imaging without contrast | OPPS final rule +2.3% overall but site-neutral shift cuts affected imaging payments |
| **Mental Health** | CPT 2027 introduces a time-based code structure for biofeedback training; PFS adds payment opportunities for behavioral health | Update documentation templates to capture the time elements |

#### Cardiology and Orthopedics: Prepare for Mandatory Value-Based Reporting

The Ambulatory Specialty Model is not optional for clinicians in covered geographies who meet the volume threshold, and it applies to individual clinicians rather than groups. Practices should confirm now which of their clinicians appear on CMS&rsquo;s final 2027 participant list (released in September), assign an owner for quality reporting, and model cost exposure under two-sided risk before January 1.

Gap note: this week&rsquo;s research did not surface verified 2027 specialty-specific payment impact figures for oncology or radiology; consult the CMS final rule impact table and your specialty society summary for percentages.

**Sources:** [ACC &mdash; CMS Finalizes Ambulatory Specialty Model for HF Beginning January 2027](https://www.acc.org/Latest-in-Cardiology/Articles/2026/11/10/15/21/CMS-Finalizes-Ambulatory-Specialty-Model-For-HF-Beginning-January-2027) &bull; [ACC &mdash; CMS Releases Final ASM Participant List for 2027](https://www.acc.org/latest-in-cardiology/articles/2026/09/15/18/42/cms-releases) &bull; [Sheppard Mullin &mdash; CMS Finalizes Mandatory ASM for Cardiology and Low Back Pain](https://www.sheppard.com/insights/blogs/cms-finalizes-mandatory-ambulatory-specialty-model-for-cardiology-and-low-back-pain) &bull; [CMS &mdash; Ambulatory Specialty Model Infographic](https://www.cms.gov/files/document/asm-infographic.pdf) &bull; [Radiology Business &mdash; AMA Releases 2027 CPT Code Set, Including Key Radiology Updates](https://radiologybusiness.com/topics/healthcare-management/healthcare-economics/american-medical-association-releases-2027-cpt-code-set-including-key-updates-radiology) &bull; [Fierce Healthcare &mdash; CMS Finalizes Steeper Medicare Physician Pay Cuts for 2027](https://www.fiercehealthcare.com/regulatory/cms-finalizes-final-medicare-rule-deeper-cuts-physician-pay-delays-rpm-restrictions-2029)

---

## Section 10 &mdash; This Week&rsquo;s Action Items

### This Week&rsquo;s Action Items &mdash; 10-Step December 18&ndash;24 Checklist

- [ ] **Load CMS-1848-F rates and confirm the conversion factor (complete by December 22)** &mdash; Compare your top 20 Medicare CPT codes against the final rule and confirm with your vendor which conversion factor loads January 1 (Section 01).
- [ ] **Model modifier 25 exposure (complete by December 22)** &mdash; Count same-day E/M-with-procedure claims by payer and estimate the revenue effect of the revised same-day policy (Section 01).
- [ ] **Test electronic PA channels (complete by December 23)** &mdash; Identify which payers you can reach by API or portal integration versus fax, and flag gaps for the January 1 FHIR mandate (Section 02).
- [ ] **Vet autonomous coding vendors with a sampling plan (ongoing)** &mdash; If evaluating AI coding, require accuracy audits, human-review rates, and error accountability in writing (Section 03).
- [ ] **Load CPT 2027 and retire deleted codes in the CDM (complete by December 23)** &mdash; Verify new, revised, and deleted codes; update superbills (Section 04).
- [ ] **Audit Q4 diagnosis-related rejections (complete by December 22)** &mdash; Cluster of invalid or non-specific ICD-10-CM edits means the FY 2027 table is not loaded correctly (Section 04).
- [ ] **Add recoupments and take-backs to your KPI dashboard (complete by December 31)** &mdash; Track post-payment clawbacks separately from initial denials (Section 05).
- [ ] **Request small-practice references from your shortlisted RCM vendors (complete by December 24)** &mdash; Ask for FHIR PA API readiness and implementation timelines (Section 06).
- [ ] **Start a downcoding appeal log (complete by December 24)** &mdash; Capture payer, code, level, and rationale for Aetna and other E/M downcodes (Section 07).
- [ ] **Build the four-metric monthly revenue report; cardiology and orthopedics confirm ASM participation (complete by December 31)** &mdash; Denial rate by payer, A/R days by payer, unbilled encounters, write-offs by reason; check CMS ASM participant list (Sections 08&ndash;09).

**Sources:** [CMS &mdash; CY 2027 PFS Final Rule Fact Sheet](https://www.cms.gov/newsroom/fact-sheets/calendar-year-cy-2027-medicare-physician-fee-schedule-final-rule) &bull; [AMA &mdash; CPT 2027 Code Set](https://www.ama-assn.org/press-center/ama-press-releases/ama-releases-cpt-2027-code-set) &bull; [CMS &mdash; Electronic Prior Authorization Overview](https://www.cms.gov/priorities/electronic-prior-authorization/overview) &bull; [ACC &mdash; Ambulatory Specialty Model Final](https://www.acc.org/Latest-in-Cardiology/Articles/2026/11/10/15/21/CMS-Finalizes-Ambulatory-Specialty-Model-For-HF-Beginning-January-2027) &bull; [Experian Health &mdash; State of Claims 2026](https://www.experian.com/blogs/healthcare/state-of-claims-2026/)

---

## Big Stat

**$48.4B**

Net revenue leakage reported in Kodiak Solutions&rsquo; 2026 data, even as the overall initial denial rate improved to 10.63% &mdash; with private-payer initial denials at 19.98%. As payers automate adjudication and the January 1 prior authorization API deadline arrives, practices that cannot see where revenue leaks cannot stop it.

*Sources: Healthcare Dive &bull; Kodiak Solutions &bull; Experian Health &bull; MGMA*

---

**RCM Pulse Weekly** &mdash; Revenue Cycle Management Intelligence for Medical Practices

Volume 12, Issue 3 &bull; December 18, 2026

Next issue: December 25, 2026
