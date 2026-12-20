<p align="center">
  <img src="assets/banner.svg" alt="Awesome Employee Debit and Paycards - Earned Wage Access, Payroll Disbursement, and Open-Source Card Issuance" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Employee-Debit-Paycards/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Employee-Debit-Paycards?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Employee-Debit-Paycards/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Employee-Debit-Paycards?style=flat-square&color=blue" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 💳 Awesome Employee Debit & Paycards

**A Curated List of SaaS Platforms & Open-Source GitHub Projects for Employee Debit Cards, Paycards, Earned Wage Access (EWA), Payroll Disbursement & Self-Hosted Prepaid Card Programs.**  
*Last updated: March 2026*

This repository tracks notable **SaaS platforms** and **open-source projects** for **Employee Debit & Paycards**. These tools help employers disburse wages, tips, and earned wage advances directly to workers' debit cards or digital wallets—covering everything from commercial earned wage access (EWA) platforms and corporate card programs to open-source prepaid card issuance infrastructure, HR/payroll engines, and blockchain-based work verification.

**Open-source emphasis**: This section highlights major active projects for self-hosted card issuance infrastructure, open-source HR/payroll engines, spend governance for AI agents, and community-driven payroll disbursement—ideal for fintechs and platforms seeking data sovereignty, avoiding per-card or per-transaction SaaS fees, and maintaining full control over card program logic.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global **Earned Wage Access (EWA)** market is estimated at **$9.1B–$12.6B in 2026** (up from ~$7.8B–$9.7B in 2025), while the broader **prepaid and payroll card** market processes **$3.9 trillion** in annual transaction volume. The sector exhibits **medium-to-high concentration**: traditional paycard issuance is heavily consolidated around major payment networks (Visa/Mastercard) and payroll incumbents (like ADP), whereas EWA is led by a few well-funded platforms (DailyPay, Payactiv, Branch) alongside embedded corporate card giants (Ramp, Brex, Mercury) rather than a winner-take-all monopoly.

## 🏢 SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Wisely by ADP](https://wiselypaybyadp.com/)** | Paycard and earned wage access from ADP for payroll disbursement with optional early wage access. | **$0/month** for employees (no annual/overdraft/minimum balance fees); employer pricing bundled with ADP payroll (starts at ~$79/mo + $4/employee/mo for ADP RUN). | No standalone free trial; employees get free POS purchases, in-network ATMs, and mobile app access; employers can request an ADP demo. | **~$119B–$122B** market cap (ADP, 2026); **~$20.8B+** annual revenue |
| **[Ramp](https://ramp.com/)** | Corporate card and spend management platform with automated receipt collection and expense policy enforcement. | **$0/user/month** (Free tier); **Ramp Plus** starts at **$15/user/month** + team platform fee. | Free forever: unlimited physical/virtual cards, 1.5% cashback, QuickBooks/Xero sync; lacks multi-entity, NetSuite/Sage Intacct, and advanced approvals. Requires $25k+ in a U.S. business bank account. | **$78B** valuation (late 2026); **$1.4B–$2B+** ARR |
| **[Gusto Debit Card](https://gusto.com/)** | Payroll-integrated debit card for employees and contractors with Form 1099 filing and global payments. | **$49/month + $6/employee/month** (Simple plan); Contractor Only is **$35/month + $6/contractor/month**. | No permanent free tier or broad free trial; offers free account setup and occasional promotional base-fee discounts for the first few months. | **~$9.3B–$9.5B** valuation; **$1B+** annual revenue |
| **[Mercury](https://mercury.com/)** | Banking-first corporate cards (Mercury IO) with 1.5% cashback, merchant restrictions, and spending limits. | **$0/month** (Mercury Standard); **Mercury Plus** starts at **~$29.90–$35/month**. | Free forever: unlimited team members, free ACH/domestic wires, debit & IO cards; no interest on checking, Mercury Treasury requires $250k+ balance, 3% non-USD card fee. | **$5.2B** valuation (May 2026 Series D); **$1B+** ARR |
| **[Brex](https://www.brex.com/)** | AI-powered corporate card and spend platform with global card acceptance and travel/bill pay. | **$0/user/month** (Essentials); **Premium** starts at **$12/user/month**. | Free forever: 1 local card program, up to 2 legal entities (1 global), standard accounting integrations; lacks live budgets, dynamic approval chains, and multi-entity global support. | **$5.15B** acquisition price (acquired by Capital One, April 2026) |
| **[DailyPay](https://www.dailypay.com/)** | Earned wage access (EWA) platform letting hourly workers access earned wages before payday. | **$0** for employer integration; **$0** for next-day ACH transfers for employees (**~$3.49** per instant transfer). | No SaaS free trial; once employer-integrated, employees get unlimited free next-day ACH transfers and earnings tracking at $0 cost. | **$1.75B** valuation (2024 primary); **$235M+** annual revenue |
| **[Payactiv](https://payactiv.com/)** | Earned wage access and financial wellness platform providing salary advances based on accrued wages. | **$0** for employers to implement; **$1.99–$3.49** per instant transfer for employees (fee-free with Payactiv card/direct deposit). | No SaaS free trial; permanently free for employers, with free standard digital disbursement for employees using the Payactiv card. | **$500M+** valuation (Series C); **~$50M–$60M** est. annual revenue |
| **[Branch](https://branchapp.com/)** | Workforce payments and EWA platform combining on-demand pay, cashless tipping, and digital wallet/card. | **$0** for workers (zero-fee checking & instant wage access); employer pricing is **$0** upfront with usage-based deployment fees. | No SaaS free trial; permanently free digital wallet, checking account, and instant earned wage access for W-2/1099 workers. | **~$138M** total funding (Series C; private valuation undisclosed) |
| **[Highnote](https://highnote.com/)** | Modern card issuing platform with embedded money movement (Push-to-Card, RTP, ACH) for payroll, EWA, and tips. | **Custom enterprise pricing** (platform fees + volume-based transaction/interchange rates; no public flat tier). | Free developer sandbox with GraphQL API explorer to simulate card issuing, authorizations, and webhooks before signing a commercial contract. | **~$145M** total funding ($90M Series B, Jan 2025; private valuation undisclosed) |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Frappe HR (`frappe/hrms`)](https://github.com/frappe/hrms)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/hrms?style=social&color=white)](https://github.com/frappe/hrms/stargazers)  
  **Comprehensive open-source HR and payroll system.** Built on the Frappe Framework (Python/Vue), handling salary structures, income tax slabs, expense claims, and multi-level approval workflows that feed employee payroll disbursement.

- **[Hafta (`highoncarbs/Hafta`)](https://github.com/highoncarbs/Hafta)** [![GitHub_Stars](https://img.shields.io/github/stars/highoncarbs/Hafta?style=social&color=white)](https://github.com/highoncarbs/Hafta/stargazers)  
  **Open-source payroll processing and attendance management.** Built with Python/Flask and Vue to streamline payroll calculations and employee payout workflows.

- **[PayrollEngine (`Payroll-Engine/PayrollEngine`)](https://github.com/Payroll-Engine/PayrollEngine)** [![GitHub_Stars](https://img.shields.io/github/stars/Payroll-Engine/PayrollEngine?style=social&color=white)](https://github.com/Payroll-Engine/PayrollEngine/stargazers)  
  **API-first, regulation-driven payroll framework.** Written in C# for multi-tenant, multi-country payroll applications with low-code/no-code rule automation.

- **[GhostPay-Lite (`RSN601KRI/GhostPay-Lite`)](https://github.com/RSN601KRI/GhostPay-Lite)** [![GitHub_Stars](https://img.shields.io/github/stars/RSN601KRI/GhostPay-Lite?style=social&color=white)](https://github.com/RSN601KRI/GhostPay-Lite/stargazers)  
  **Microservice-based payment token API for virtual card issuance.** Supports single-use virtual card issuance (`POST /cards`), charge processing (`POST /charges`), JWT-based RBAC, live key rotation, and Prometheus/Grafana/OpenTelemetry observability.

- **[JantaHR (`devag7/jantahr`)](https://github.com/devag7/jantahr)** [![GitHub_Stars](https://img.shields.io/github/stars/devag7/jantahr?style=social&color=white)](https://github.com/devag7/jantahr/stargazers)  
  **Open-source HR and payroll platform for Indian companies (AGPL-3.0).** Self-hostable on Supabase (Postgres 17 + OrioleDB) with statutory compliance (PF, ESI, TDS, PT, LWF), DPDP Act 2023 consent ledger, and bank advice exports.

### 📦 Additional Open-Source & PyPI Options

- **[PayGraph](https://pypi.org/project/paygraph/)** — **MIT-licensed Python spend governance platform for AI agents** with virtual card minting (`StripeCardGateway`), `SpendPolicy` limits, human-in-the-loop approval, and audit logging.
- **[Kapture (`loggerheads`)](https://pypi.org/project/loggerheads/)** — **Blockchain-verified work payment system** locking monthly salary in a Solana USDC vault and unlocking daily quotas automatically.
- **zhuatech-expense** (ZhuaTech Community Source License) — **Java 21/Spring Boot 4/Vue 3 enterprise expense and reimbursement platform** with corporate card reconciliation and payment release governance. *(Not OSI-approved open source; personal non-commercial use only.)*
- **12Bucks** (MIT) — **Django finance and accounting app** with income/expense tracking, client invoicing, mileage tracking, and receipt uploads.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

Star the repo if you find it useful!

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Employee-Debit-Paycards&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Employee-Debit-Paycards&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome Employee Debit & Paycards**! If this curated list helped you evaluate payroll, earned wage access, or card-issuing infrastructure, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your team or fintech community
- ☕ **[Buying me a coffee on GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Employee debit and paycard platforms handle sensitive employee PII, bank details, and wage data; enforce encryption at rest and in transit, least-privilege access, and compliance with applicable payroll and data protection regulations.
- **Paycard issuance and payroll disbursement are regulated activities.** Commercial platforms provide the card rails and banking partnerships, while open-source projects handle software layers such as virtual card APIs, spend governance, and payroll calculation.

---

**Made for fintech developers, payroll platforms, and organizations building employee disbursement infrastructure.**  
Let's make employee debit and paycards more open, auditable, and worker-friendly.
