# Freelance Web Design Pricing Handbook

Open-source pricing formulas, website scope checklists, retainer SLA clauses, and overdue invoice reminders for independent web designers and developers.

Maintained by **Nate Deng**, creator of [Freelance Rate Tools](https://freelanceratetools.com/) — a free, browser-local pricing calculator suite with client-safe PDF & Excel exports.

> **Interactive online handbook:** https://ai700.github.io/freelance-web-design-pricing-handbook/

---

## 1. The 4-Step Freelance Pricing Chain

Most solo web designers lose margin in three predictable places: forgetting non-billable sales/admin hours, quoting fixed builds without written revision caps, and letting post-launch requests turn into unpaid support.

| Step | Goal | Formula / Core Inputs | Interactive Calculator |
| :--- | :--- | :--- | :--- |
| **1. Hourly Floor** | Cover income, overhead, slow weeks, tax reserve & fees | `(Income + Expenses + Savings) / (Working Weeks × Weekly Hours × Billable %)` + gross-up | [Web Design Hourly Rate Calculator](https://freelanceratetools.com/tools/freelance-hourly-rate-calculator/) |
| **2. Fixed Project Quote** | Price scoped landing pages, 5-page sites, stores, or redesigns | `(Core + Planning + Meetings + Revisions + Admin) × Rate + Fixed Costs + Risk` + fee gross-up | [Web Design Project Price Calculator](https://freelanceratetools.com/tools/freelance-project-price-calculator/) |
| **3. Monthly Retainer** | Package maintenance, ongoing sprints, or content publishing | Included hours + availability/priority buffer + monthly tools + separate overage rate | [Monthly Retainer Calculator](https://freelanceratetools.com/tools/monthly-retainer-pricing-calculator/) · [Website Maintenance Pricing](https://freelanceratetools.com/tools/website-maintenance-pricing/) |
| **4. Overdue Invoice Fee** | Enforce contract late-fee terms calmly | `Invoice × Rate × (Billable Days / Period)` after grace period, capped at statutory limit | [Invoice Late Fee Calculator](https://freelanceratetools.com/tools/invoice-late-fee-calculator/) |

---

## 2. Worked Reference Math

### A. Sustainable Hourly Baseline (Example)
- **Target personal income:** `$60,000`
- **Annual business expenses:** `$6,000` (software, hosting, equipment, accounting)
- **Schedule:** `48 working weeks × 40 hrs/week × 60% billable = 1,152 billable hours/year`
- **Base rate before buffers:** `$66,000 / 1,152 = $57.29/hr`
- **With 10% risk buffer:** `$63.02/hr`

### B. Fee Gross-Up Formula (Avoid Silent Margin Loss)
If a payment processor or marketplace charges `p%` (e.g., `10%`), multiplying by `1.10` still leaves you short. Use gross-up division instead:

```text
Gross Quote = Desired Net Amount / (1 - Fee Rate)
Example: $3,630 / (1 - 0.10) = $4,033.33
```

Read the full walkthrough: [Freelance Platform Fees: Pricing & Gross-Up Guide](https://freelanceratetools.com/guides/freelance-platform-fee-pricing-guide/).

### C. Client-Safe Quotes vs. Internal Costing
When sending a fixed-price proposal, keep your internal minimum floor, risk buffer percentage, platform fees, and internal hour estimates private—share only the agreed scope, deliverables, revision cap, timeline, and final quote.

---

## 3. Ready-to-Use Open-Source Templates

- [Website Scope Checklist (6-Part Pre-Quote Boundary Sheet)](./templates/website-scope-checklist.md)
- [Monthly Website Maintenance & Care Plan Terms](./templates/retainer-care-plan-terms.md)
- [Overdue Invoice Late-Fee Clause & 3-Tier Polite Reminder Emails](./templates/invoice-late-fee-reminders.md)

---

## 4. Deep-Dive Guides

- [How Much to Charge for Freelance Web Design (5-Page Walkthrough)](https://freelanceratetools.com/guides/how-much-should-i-charge-as-a-freelancer/)
- [Freelance Hourly Rate with Business Expenses](https://freelanceratetools.com/guides/freelance-hourly-rate-with-expenses/)
- [Freelance Project Pricing & Website Scope Checklist](https://freelanceratetools.com/guides/freelance-project-pricing-guide/)
- [How to Price a WordPress Website & Care Plans](https://freelanceratetools.com/guides/how-to-price-a-wordpress-website/)
- [How to Calculate a Retainer Fee](https://freelanceratetools.com/guides/monthly-retainer-pricing-guide/)
- [Hourly vs. Fixed Price vs. Retainer Comparison](https://freelanceratetools.com/guides/hourly-vs-fixed-price-vs-retainer/)

---

## License

MIT License © 2026 Nate Deng. Free to fork, adapt, and include in your own client proposal workflow.
