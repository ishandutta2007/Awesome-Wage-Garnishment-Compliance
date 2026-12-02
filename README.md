# Awesome-Wage-Garnishment-Compliance

# Top Wage Garnishment Compliance Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Regulatory Withholding Limits, Order Prioritization & Audit-Ready Processing*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Wage Garnishment Compliance**. These tools help employers calculate disposable earnings, apply federal and state withholding caps, prioritize competing orders, respond to agency notices, and maintain defensible records—while staying within the legal boundaries of the Consumer Credit Protection Act (CCPA) and jurisdiction-specific rules.

**Examples** include ADP SmartCompliance, Greenshades, Symmetry Software, Paycom, Gusto, Paylocity, Paychex, Dayforce, UKG, Workday, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This remains the weakest category in the series, and the search results confirm it. No production-grade open-source garnishment compliance platform exists. The options that surfaced are either **payroll systems with generic deduction fields** (Odoo, ERPNext/Frappe HR) or **experimental AI-native modules** (Erpclaw People) with unverified provenance. None provide the jurisdiction rule engines, agency correspondence workflows, or compliance liability that SaaS providers assume. Organizations with meaningful garnishment volume need a provider that owns the regulatory risk.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[ADP SmartCompliance for Wage Garnishments](https://www.adp.com/what-we-offer/products/adp-smartcompliance/wage-garnishment)**  
  Enterprise compliance platform with jurisdiction-specific response templates, AI-supported lien processing, continuous reporting with task tracking and order status review, and time-sensitive alerts; February 2026 updates added real-time document status visibility and self-service Flash Signature management .

- **[Greenshades](https://www.greenshades.com/)**  
  Payroll platform that shipped 70+ compliance updates in 2026, including garnishment-level controls that handle multiple garnishment types applying to the same pay run precisely; integrates with Acumatica for multi-jurisdictional garnishment handling .

- **[Symmetry Software](https://www.symmetry.com/)**  
  Payroll tax engine serving 64M+ employees across 7,000+ jurisdictions; Fall 2026 release introduced a **garnishment calculations module** within the Symmetry Tax Engine, allowing platforms to calculate compliant garnishment withholdings alongside paycheck taxes without building and maintaining rules internally .

- **[Paycom](https://www.paycom.com/)**  
  Garnishment Administration tool runs in the same payroll record as tax filing and HR compliance reporting; automates withholding based on garnishment type, federal and state limits, and employee earnings; monitors remaining balances in real time; emphasizes single-database architecture to avoid sync failures between systems .

- **[Gusto](https://gusto.com/)**  
  Embedded payroll API supports deduction flows with explicit garnishment type, percentage-of-pay or fixed amount, total amount owed tracking, and annual maximum limits; calculations are handled by Gusto based on the selected garnishment type .

- **[Paylocity](https://www.paylocity.com/)**  
  Garnishment Managed Services provides a dedicated team that handles every step of the garnishment process on the employer's behalf, aimed at preventing costly mistakes from mishandled orders .

- **[Paychex](https://www.paychex.com/)**  
  Garnishment Payment Service automatically deducts and remits garnished wages to the appropriate agency, available as an add-on to Flex Pro and other payroll tiers .

- **[Dayforce (Ceridian)](https://www.dayforce.com/)**  
  Managed Garnishments service covers order receipt, calculation setup, prioritization across multiple orders, remittance, agency correspondence, and returned funds research; client obligations include forwarding documents within three business days and notifying of special payroll runs .

- **[UKG](https://www.ukg.com/)**  
  UKG Pro Managed Services – Garnishments interprets and sets up garnishments, adheres to CCPA limitations, provides detailed earning statements and termination notices to agencies, handles verifications, and maintains a searchable historical database; electronic signature services included .

- **[Workday](https://www.workday.com/)**  
  Payroll supports withholding order types with statutory priority rules, disposable income calculation, maximum withholding limit enforcement, and priority override capabilities; deduction history provides audit trail for compliance review .

## Open-Source GitHub Projects

- **[Odoo Payroll](https://github.com/odoo/odoo)**  
  Open-source ERP (LGPL-3.0) with "salary adjustments" that include an **Assignment of Salary** type explicitly described as for "legally enforceable orders requiring part of an employee's wages to be paid to another party"—the closest built-in concept to garnishment. Supports total amount tracking with automatic closure when paid in full, but **does not enforce jurisdiction-specific withholding limits or priority rules**; compliance logic must be configured manually .

- **[ERPNext / Frappe HR](https://github.com/frappe/hrms)**  
  Open-source HRMS (GPL-3.0) with salary structures that can include garnishment deductions as salary components; third-party guides note that garnishments can be represented but "garnishment calculations should follow applicable legal requirements" and the system does not automatically calculate or enforce CCPA limits . No dedicated garnishment workflow, agency correspondence, or priority engine.

- **[Erpclaw People](https://cn.clawhub-mirror.com/mailnike/erpclaw-people)**  
  Experimental AI-native ERP module with explicit garnishment actions (`add-garnishment`, `update-garnishment`, `list-garnishments`, `get-garnishment`) supporting garnishment types, amounts/percentages, order numbers, creditor names, and date ranges; local SQLite with immutable audit trail . **Critical caveat**: Third-party community project with unverified maintenance status, single maintainer, and no jurisdictional compliance logic. Treat as a proof-of-concept, not a production tool.

### Additional Strong Open-Source Options

- **None identified.** No mature, actively maintained, dedicated open-source wage garnishment compliance platform surfaced in searches. The payroll systems above treat garnishments as one deduction type among many, without the agency response automation, jurisdiction rule engines, or compliance liability that SaaS providers offer.

**Frameworks for building custom systems**: If self-hosting is unavoidable, **Odoo** or **ERPNext** can serve as payroll foundations with garnishments configured as deduction rules. You would need to build and maintain: CCPA disposable earnings calculations (25% cap or 30× federal minimum wage threshold), state-specific withholding tables (which vary significantly and change frequently), multi-order priority logic (child support > tax levy > creditor garnishment), agency response templates, and payment disbursement workflows. This is only viable for organizations with low volume, single-jurisdiction operations, and in-house payroll/legal expertise. For any organization with multi-state exposure, the compliance risk makes SaaS providers the responsible choice .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: No production-grade open-source wage garnishment compliance platform exists. Open-source payroll systems (Odoo, ERPNext) provide deduction fields but do **not** enforce CCPA withholding limits, state-specific caps, or statutory priority rules—these must be built and maintained manually. **Erpclaw People** is an experimental third-party module with unverified provenance .
- Garnishment compliance is legally high-stakes: the CCPA caps ordinary garnishments at the lesser of 25% of disposable earnings or the amount above 30× the federal minimum wage ($217.50/week); child support limits range from 50% to 65%. State rules may be stricter, and employers must follow whichever law is more favorable to the employee .
- SaaS providers assume varying degrees of compliance liability; verify contractual terms and jurisdictional coverage before relying on any provider.
- This list does not constitute legal advice; consult qualified payroll counsel for your specific obligations.

---

**Made for payroll compliance officers, HR operations leaders, and finance teams evaluating garnishment processing options.**  
Let's be honest about the limits of open-source in regulated, high-liability payroll functions.
