# Project directory and development roadmap

**Updated 1 January 2027 · 30 public project repositories (excluding the profile repository).** This is a curated portfolio map, not a list of deployed enterprise systems. Flagship / specialist / supporting / earlier are presentation priorities, not claims of professional experience or independent certification. Observations, estimates and synthetic scenarios are distinguished in each project. Roadmap entries describe possible future validation, not completed work.

[Back to the profile](README.md)

## Choose by business role

| Role | Recommended reading sequence |
| --- | --- |
| Consumer / auto finance risk | [Vehicle lending](https://github.com/jin010128-cmd/auto-finance-risk-analytics) → [Credit & ECL](https://github.com/jin010128-cmd/lending-club-credit-risk) → [Monitoring](https://github.com/jin010128-cmd/mortgage-credit-risk-practice) |
| Market risk / model validation | [Market risk](https://github.com/jin010128-cmd/portfolio-market-risk-stress-testing) → [Temporal model monitoring](https://github.com/jin010128-cmd/mortgage-credit-risk-practice) → [Credit model validation](https://github.com/jin010128-cmd/lending-club-credit-risk) |
| OEM product planning / Korean global business | [China–Korea strategy](https://github.com/jin010128-cmd/china-korea-automotive-business-strategy) → [Product planning](https://github.com/jin010128-cmd/nev-product-strategy-business-analytics) → [Korea GTM](https://github.com/jin010128-cmd/korea-ev-market-entry-analytics) |
| Automotive suppliers / business finance | [Commercialization](https://github.com/jin010128-cmd/automotive-commercialization-business-case) → [Competitive intelligence](https://github.com/jin010128-cmd/automotive-competitive-intelligence) → [Component demand](https://github.com/jin010128-cmd/nev-seat-market-insights) |
| Enterprise AI / industrial digitalization | [ERP & finance](https://github.com/jin010128-cmd/manufacturing-erp-finance-transformation) → [Evidence workflow](https://github.com/jin010128-cmd/automotive-competitive-intelligence) → [Agent evaluation](https://github.com/jin010128-cmd/data-analysis-agent-eval) |
| Business / growth analytics | [Operating diagnosis](https://github.com/jin010128-cmd/ecommerce-tracking-attribution) → [Experimentation](https://github.com/jin010128-cmd/ab-test-criteo-uplift) → [Content growth](https://github.com/jin010128-cmd/content-community-growth-kuairand) |

## Project lineage

- **Automotive research:** [Integrated prototype](https://github.com/jin010128-cmd/automotive-market-strategy-workbench) → separate current [evidence intelligence](https://github.com/jin010128-cmd/automotive-competitive-intelligence) + [commercialization / operating finance](https://github.com/jin010128-cmd/automotive-commercialization-business-case). The [early cockpit/ADAS case](https://github.com/jin010128-cmd/nev-cockpit-adas-business-case) remains as an earlier model; version-specific NPV assumptions and time horizons are different.
- **OEM vs supplier:** OEM [product planning](https://github.com/jin010128-cmd/nev-product-strategy-business-analytics) focuses on customer, trim, retail funnel and vehicle contribution; supplier commercialization focuses on platform volumes, outsourcing, awarded share and RFQ.
- **Risk lifecycle:** market, application, loss estimation, dealer risk, post-origination monitoring and fraud cases use different datasets, labels and observation windows. Do not combine their measures or treat offline retention as true approvals.
- **Industry brief index:** [Industry research portfolio](https://github.com/jin010128-cmd/industry-research-portfolio) is an index of original short briefs plus cross-links; linked deep studies are not additional projects.

## All public projects

### Financial risk and quantitative analytics

| Repository | Focus | Evidence / deliverable | Next validation |
| --- | --- | --- | --- |
| [Vehicle lending risk and decisions](https://github.com/jin010128-cmd/auto-finance-risk-analytics) | Flagship | Application-time feature proxies, dealer correction, fixed-retention diagnostics and [frozen-cutoff replay](https://github.com/jin010128-cmd/auto-finance-risk-analytics/tree/main/replay_results), review-capacity and product economics; funded-only historical sample and simulated policies. | 2027-01-01: replayed 30/45-day maturity assumptions; [study guide](https://github.com/jin010128-cmd/auto-finance-risk-analytics/blob/main/docs/study_guide.md) added; next: independent fresh-window validation, unknown-channel fallback, repeated consented AI evaluation. |
| [Portfolio market risk and stress testing](https://github.com/jin010128-cmd/portfolio-market-risk-stress-testing) | Flagship | Rolling VaR/ES to 24 Dec 2026, model check on 2025–26 data not used for selection, nine stress scenarios, minimum-sale remediation and limit-consistency analysis for a hypothetical multi-asset portfolio. | 2027-01-01: remediation and fresh-period check added; [study guide](https://github.com/jin010128-cmd/portfolio-market-risk-stress-testing/blob/main/docs/study_guide.md) added; next: independent ES validation and authorized risk-factor data; retain predeclared model choice. |
| [Consumer credit risk and ECL](https://github.com/jin010128-cmd/lending-club-credit-risk) | Flagship | Application scorecard, pseudo-reject inference, competing-risk PD, LGD/EAD, illustrative IFRS 9 ECL, break-even funding cost by score band, and allowance sensitivity. | 2027-01-01: capital-use, reject-weighting and risk-multiple errors corrected and lending conclusion revised (estimated from published tables); [decision report](https://github.com/jin010128-cmd/lending-club-credit-risk/blob/main/docs/decision_report.md) and [study guide](https://github.com/jin010128-cmd/lending-club-credit-risk/blob/main/docs/study_guide.md) added; next: run the exact cells on raw data and an out-of-time ECL backtest. |
| [Mortgage vintage and model monitoring](https://github.com/jin010128-cmd/mortgage-credit-risk-practice) | Specialist case | Vintage monitoring, post-origination calibration, behaviour scoring and roll rates. | Forward-validation of alerts and a portfolio monitoring policy. |
| [Third-party credit data value](https://github.com/jin010128-cmd/credit-third-party-data-evaluation) | Specialist case | Marginal data value, lookup rate and fixed-retention swap analysis on Home Credit. | Cost-benefit and monitored pilot assumptions. |
| [Payment fraud strategy](https://github.com/jin010128-cmd/fraud-detection-strategy) | Specialist case | Temporal fraud features, rule/model review and friction-aware offline policy. | Mature-label monitoring and cost/capacity scenarios. |
| [Community abuse and review fraud](https://github.com/jin010128-cmd/community-antifraud-yelpchi) | Supporting case | Review-abuse rule/model comparison and review-capacity policy. | Time-aware validation where event data permits; no live enforcement claim. |
| [Power market forecasting and imbalance risk](https://github.com/jin010128-cmd/power-market-research) | Specialist case | Hourly forecasting, fixed-policy imbalance-cost simulation and power-market research. | Availability-timestamp audit and settlement-rule evidence. |

### Automotive strategy, product, GTM and industrial research

| Repository | Focus | Evidence / deliverable | Next validation |
| --- | --- | --- | --- |
| [China–Korea automotive business strategy](https://github.com/jin010128-cmd/china-korea-automotive-business-strategy) | Flagship | Korean-language headquarters-view market, product and operating diagnosis; [DART Note 13 reconciliation and liquidity / equity-method bridge](https://github.com/jin010128-cmd/china-korea-automotive-business-strategy/blob/main/FILING_REVIEW.md). | 2027-01-01: verified six financial inputs against primary filing; added related-party revenue split and like-for-like trim comparison; [study guide](https://github.com/jin010128-cmd/china-korea-automotive-business-strategy/blob/main/docs/study_guide.md) added; next: realized pricing, unit contribution and channel validation. |
| [NEV product planning and operating analytics](https://github.com/jin010128-cmd/nev-product-strategy-business-analytics) | Flagship | Segment size estimated from 27 public models, VAT-consistent net price, break-even, target cost and subsidy-expiry analysis; assumed share, cost and fixed expense; simulated post-launch funnel. | 2027-01-01: net-price error corrected and conclusion revised; [study guide](https://github.com/jin010128-cmd/nev-product-strategy-business-analytics/blob/main/docs/study_guide.md) added; next: customer validation, trim-level registrations and actual cost evidence. |
| [Automotive electronics commercialization](https://github.com/jin010128-cmd/automotive-commercialization-business-case) | Flagship | Simulated RFQ decision: target cost, value of each negotiation term, three quote options with stress tests, opportunity-mix comparison, rolling-forecast challenge, monthly cash and receivable ageing; public peer margins and payment days used as reference. | 2027-01-01: [decision report](https://github.com/jin010128-cmd/automotive-commercialization-business-case/blob/main/docs/decision_report.md) and [study guide](https://github.com/jin010128-cmd/automotive-commercialization-business-case/blob/main/docs/study_guide.md) added; next: business-owner validation of price, cost and award assumptions. |
| [Automotive competitive intelligence](https://github.com/jin010128-cmd/automotive-competitive-intelligence) | Flagship | V3: 19 claim-level examples from 18 additional official pages across Chinese, English and Korean; retrospective rule replay (18/19), version-bound review and verification-only handoff. | 2027-01-01: [study guide](https://github.com/jin010128-cmd/automotive-competitive-intelligence/blob/main/docs/study_guide.md) added; next: independent stratified evaluation, real user research, authorized LLM and live collection validation; no automatic commercial inputs. |
| [Korea EV market-entry and GTM](https://github.com/jin010128-cmd/korea-ev-market-entry-analytics) | Specialist case | Korean registration data, entry positioning, channel capacity and illustrative unit economics. | Validate certification, local demand and channel/landed-cost assumptions. |
| [NEV seating and cockpit market research](https://github.com/jin010128-cmd/nev-seat-market-insights) | Specialist case | Trim evidence, configuration move-down, supplier sizing, cockpit matrix and time-based forecast validation. | Validate actual fitment and preserve baseline forecast challenge. |
| [Cockpit/ADAS early business case](https://github.com/jin010128-cmd/nev-cockpit-adas-business-case) | Earlier/demo | Early technical and three-year illustrative commercial case, retained as prior iteration. | Use the newer commercialization repository for current analysis. |
| [China–Korea industrial robotics market](https://github.com/jin010128-cmd/industrial-robotics-market-research) | Specialist case | Installation/density evidence, application opportunity screen and payback scenarios. | Validate one application by market evidence and authorized expert interviews. |
| [China steel demand and NEV material mix](https://github.com/jin010128-cmd/china-steel-demand-nev) | Supporting case | Material-intensity demand proxy and sensitivity analysis. | Obtain comparable vehicle-level material mix; keep proxy explicit. |
| [Multi-industry research briefs and Mobis](https://github.com/jin010128-cmd/industry-research-portfolio) | Supporting case | Public-source sector briefs and company valuation case, alongside links to deeper repositories. | Refresh original sources for role-specific brief; avoid duplicate counting. |

### Enterprise AI, industrial digitalization and data engineering

| Repository | Focus | Evidence / deliverable | Next validation |
| --- | --- | --- | --- |
| [Manufacturing ERP and finance transformation](https://github.com/jin010128-cmd/manufacturing-erp-finance-transformation) | Flagship | Simulated order-to-cash, plan-to-produce and procure-to-pay case: replay separating capacity, yield and purchasing-rule effects, automatic journal entries tied to business detail, invoice/interface exception rules, 24 developer-run acceptance cases with seeded-defect checks, go-live gates and benefit evaluation; published real purchasing-log statistics used as reference. | 2027-01-01: [decision report](https://github.com/jin010128-cmd/manufacturing-erp-finance-transformation/blob/main/docs/decision_report.md) and [study guide](https://github.com/jin010128-cmd/manufacturing-erp-finance-transformation/blob/main/docs/study_guide.md) added; next: user interviews, business-user acceptance and one-product pilot assumptions. |
| [Data analysis agent evaluation](https://github.com/jin010128-cmd/data-analysis-agent-eval) | Specialist case | Tool-assisted analysis and small offline evaluation; metric-definition failure cases. | Independent repeated tests, equal-access baselines and semantic validation. |
| [Automotive research workbench prototype](https://github.com/jin010128-cmd/automotive-market-strategy-workbench) | Earlier/demo | Integrated earlier research workflow, retained as an orientation/demo; separate current modules. | Use the two current repositories and validate workflow in an approved local pilot. |
| [Telecom CDR data pipeline](https://github.com/jin010128-cmd/telecom-cdr-etl-dq-pipeline) | Specialist case | Historical ETL, quality gates, incremental publishing and documented failure cases. | Data contracts, late-arriving data and calendar-aware alert baselines. |

### Business, growth and marketing analytics

| Repository | Focus | Evidence / deliverable | Next validation |
| --- | --- | --- | --- |
| [E-commerce operating diagnosis](https://github.com/jin010128-cmd/ecommerce-tracking-attribution) | Specialist case | Behavior-log quality, order attribution and GMV diagnostics. | Reconcile metric definitions and connect evidence to monitored actions. |
| [A/B experimentation and uplift](https://github.com/jin010128-cmd/ab-test-criteo-uplift) | Specialist case | Randomized experiment health checks, effect estimation and offline uplift. | Predefine decision metrics, balance/strata checks and deployment guardrails. |
| [Content community growth analytics](https://github.com/jin010128-cmd/content-community-growth-kuairand) | Specialist case | Content exposure analysis, lifecycle, diagnostic retention model and experiment design. | Validate assignment, logging scope and retention/experiment definitions. |
| [Second-hand trade SQL demo](https://github.com/jin010128-cmd/secondhand-trade-sql-demo) | Supporting case | Synthetic SQL exercises for bargaining funnel and listing cohorts. | Use as SQL practice, not an additional headline project. |
| [Beauty media and promotion monitoring](https://github.com/jin010128-cmd/beauty-media-monitoring) | Supporting case | Public ranking comparison and stage-specific media monitoring templates. | Collect matched-window impressions, actual spend and conversion if authorized. |
| [Luxury retail financial analysis](https://github.com/jin010128-cmd/luxury-retail-financial-analysis) | Supporting case | Issuer-defined cash-flow reconciliation and independent supplier-project economics. | Keep statement definitions and cash-flow bridge comparable; avoid inferred procurement budgets. |

### Additional cross-border and personal prototypes

| Repository | Focus | Evidence / deliverable | Next validation |
| --- | --- | --- | --- |
| [Packaging market and bilingual promotion kit](https://github.com/jin010128-cmd/global-packaging-market-promo-kit) | Supporting case | Bilingual market brief, mock forum materials and delivery tracker. | Verify current sources and add event conversion metrics for relevant roles. |
| [Thought Rings personal prototype](https://github.com/jin010128-cmd/thought-rings) | Earlier/demo | Local-first personal prototype with consented AI suggestion flow; separate from business analytics. | Privacy-safe fixture testing; keep outside core recruiting portfolio. |

## Reproducibility and professional boundaries

Project-specific README files identify data, methods, reproduction entry points and limitations. The current portfolio risk project includes local unit tests and a CI workflow; actual CI status is shown in that repository. Other repositories vary in reproduction requirements; models involving Kaggle, licensed feeds or LLM APIs require authorized access. No project is presented as production deployment, actual orders, client investment returns, or proof of regulatory compliance. Raw data and secrets should not be committed. Historical cases remain accessible without being counted twice.
