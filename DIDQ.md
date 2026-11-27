# AI-Assisted Data Quality for Capital Markets

**Consolidated vendor research, domain rules, AI discovery, deterministic architecture, maintenance, MVP backlog and proof-of-concept plan**
**Scope:** capital markets; FX, derivatives, trade capture, lifecycle, reconciliation, market/reference data, risk and regulatory controls  
**Evidence basis:** public vendor documentation and industry standards, prior research and the prioritized feature inventory. No vendor was independently benchmarked or commercially quoted. The architectural design is a proposal, not a claim about vendor internals.

> **Scope distinction.** The procurement assessment asks which existing product an institution should purchase. The product blueprint asks what a focused new solution should build as an MVP. These are different decisions and are deliberately kept separate.

## Contents

1. [Executive synthesis](#1-executive-synthesis)
2. [What data quality and profiling mean](#2-data-quality-profiling-and-ai-discovery)
3. [Financial data quality requirements](#3-capital-markets-domain-and-rule-taxonomy)
4. [Standards and sources of authoritative rules](#4-authoritative-domain-knowledge-and-standards)
5. [Vendor landscape and documented capabilities](#5-vendor-landscape-and-documentary-evidence)
6. [Build versus buy](#6-buying-shortlist-and-build-versus-buy)
7. [Reference architecture and rule model](#7-reference-architecture-for-a-financial-grade-dq-platform)
8. [Prioritized 63-feature backlog](#8-complete-prioritized-feature-backlog-63-items)
9. [Release gates and anti-scope-creep](#9-release-gates-and-definition-of-mvp)
10. [Acceptance scenarios](#10-golden-acceptance-test-scenarios-14)
11. [Six-week procurement POC](#11-controlled-six-week-vendor-proof-of-concept)
12. [RFI, security and commercial diligence](#12-vendor-rfi-and-commercial-due-diligence)
13. [Risks, constraints and outstanding decisions](#13-risks-constraints-and-open-decisions)
14. [Architecture decision record: AI versus deterministic controls](#14-architectural-decision-record-ai-discovery-deterministic-control-system)
15. [Source intake and acquisition contracts](#15-source-intake-and-acquisition-contracts)
16. [Deterministic data profiling](#16-data-profiling-reproducible-measurements)
17. [AI-assisted rule discovery: proposals only](#17-ai-rule-discovery-as-a-proposal-service)
18. [Canonical RuleSpec and compiler](#18-typed-canonical-rulespec-and-compiler-contract)
19. [Rule approval, registry and lifecycle](#19-approval-registry-and-lifecycle)
20. [Ongoing rule maintenance and recertification](#20-rule-upkeep-freshness-drift-impact-and-recertification)
21. [Deterministic execution and replay](#21-deterministic-execution-and-exactly-replayable-evidence)
22. [Core data model](#22-canonical-entities-and-data-ownership)
23. [Engineering roadmap and acceptance metrics](#23-engineering-roadmap-tests-and-design-decisions)
24. [Source directory and references](#24-primary-source-directory)

## 1. Executive synthesis

### Key findings

- **Most platforms can suggest data quality checks; far fewer demonstrate discovery of authoritative financial-domain rules.** Profiling identifies statistical patterns, AI-assisted authoring translates descriptions into checks, and reconciliation engines execute configured matching rules. None of these by itself proves correct interpretation of complex trading, lifecycle, contract or regulatory requirements.
- **The vendor market is segmented.** Gresham, Xceptor, Duco and Smartstream are relevant to post-trade control, matching, reconciliation and exceptions. Ataccama, Informatica, Acceldata and Collibra emphasize enterprise-wide profiling, rules and governance. NeoXam and GoldenSource specialize in financial master/reference/market data. Monte Carlo, Anomalo and Soda emphasize observability and testing. Datamatics KAiData and KAiBRE cover AI data foundation and legacy rule extraction.
- **A first product MVP should focus on one complete workflow, not the whole data estate.** Recommended wedge: FX forwards, one booking source, one confirmation source, source-backed candidate-rule discovery, human approval, deterministic execution, and explanation of violations.
- **Keep discovery, rule representation, and execution independent.** The differentiating asset is an approved, portable, finance-aware rule catalog with provenance and applicability; avoid rebuilding generic SQL/validation technology without a specific unmet requirement.
- **Procurement should be evidence-driven.** A controlled POC must use the same unseen financial rules, labeled trades, exceptions, lifecycle histories and replay conditions across vendors.

### Proposed procurement shortlist

| Procurement need | Primary candidates | Why |
| --- | --- | --- |
| Post-trade / trade reconciliation | Gresham Control Studio, Xceptor, Duco | Matching, control configuration, workflow and traceable breaks |
| Full front-to-back lifecycle | Smartstream | Booking → confirmation → clearing → settlement → accounting controls |
| AI-driven enterprise DQ | Ataccama ONE, Informatica CLAIRE, Acceldata ADM | Profile, suggest or author rules, execute governed checks |
| Financial reference/market data | NeoXam DataHub, GoldenSource | Instrument and entity master, price/reference controls |
| Data-foundation or legacy modernization | Datamatics KAiData, KAiBRE | Profiling/lineage and extraction of existing application logic |
| Regulatory post-reporting oversight | DTCC Trade Reporting Analytics | Prebuilt reporting-quality insights; not a general execution engine |

**Initial four-vendor bake-off:** Gresham, Xceptor, Duco and Ataccama, supplemented by Smartstream if end-to-end lifecycle is the principal pain. This is a hypothesis to test, **not** a verified vendor ranking.

### Proposed MVP quantitative scope

- **63 candidate features in total:** 25 P0 (MVP), 21 P1 (pilot expansion), 17 P2 (later).
- **P0 release gate:** 10–15 independently reviewed FX forward controls demonstrated end to end, not 100 autogenerated rules.
- **Vendor POC:** 30–40 baseline controls, at least 100 labeled cases, and representative volume up to 1 million trades plus linked events. These are *proposed test parameters*; validate against actual business workloads.

## 2. Data quality, profiling and AI discovery

### 2.1 What is data profiling?

**Data profiling** examines data to identify its schema, types, completeness, distribution, uniqueness, ranges, referential patterns, time behavior and anomalies. It describes how records *currently behave*. It does not, by itself, establish that the behavior is permitted by a trading contract, operating procedure or regulatory requirement.

**Illustrative five-trade dataset:**

| Trade ID | Instrument | Currency | Notional | Status |
| --- | --- | --- | ---: | --- |
| T001 | FX Forward | USD | 100000 | Settled |
| T002 | FX Forward | EUR | 250000 | Settled |
| T003 | FX Forward | USD | -50000 | Booked |
| T004 | FX Forward | *(null)* | 500000 | Booked |
| T004 | FX Forward | USD | 500000 | Booked |

A profiler might report **80% non-null currency values**, **four distinct trade IDs among five rows (80% distinct-value-to-row ratio)** and **one negative notional**. None is an automatic defect: duplicate IDs might represent versions of one trade, signed notional might be a legitimate exposure convention, and currency requirements depend on schema semantics.

| Profiling mode | Examines | Capital-markets example |
| --- | --- | --- |
| Structural | Schemas, types, field constraints | `trade_date` type drift |
| Column | Nulls, distinct counts, ranges and distributions | Missing counterparty identifiers |
| Relationship | Referential and functional dependencies | Counterparty reference integrity |
| Cross-field | Dependencies and conditional value patterns | Currency-pair and amount relationships |
| Statistical | Outliers and change from baselines | Sudden shift in trade notionals |
| Temporal | Freshness, sequencing, event patterns | Delayed confirmations or out-of-order events |

### 2.2 Four levels of AI rule generation

| Level | Mechanism | What it actually demonstrates | Principal risk |
| --- | --- | --- | --- |
| **A. Profiling-based suggestion** | Profile + anomaly + schema metadata | Suggests completeness, range, uniqueness, drift checks | Converts correlations into business laws |
| **B. Text-to-rule authoring** | User supplies the intended rule | Translates a description into a rule expression | Syntax may be valid but semantics wrong |
| **C. Sample-data matching inference** | Compare source datasets and suggest join/match keys | Faster configuration for reconciliation | Does not necessarily know permitted lifecycle states |
| **D. Policy-/standard-grounded discovery** | Parse authoritative documents, models and lineage | Proposes previously unstated domain rules with evidence and applicability | Incomplete, conflicting or outdated policies; hallucinations |

**MVP differentiator:** Combine A and D, use B for authoring refinement, and execute only after a review/testing gate. C becomes more important as reconciliation scope expands.

### 2.3 Discovery is distinct from validation

1. **Profile:** What patterns exist?
2. **Semantically map:** What do the fields mean in the business and lifecycle?
3. **Discover:** What rules might govern this instrument, entity, state and jurisdiction?
4. **Cite and qualify:** Which policy or standard supports the rule? What assumptions or exceptions remain?
5. **Review and test:** Do domain owners approve the behavior on known good/bad cases?
6. **Execute deterministically:** Do approved rules produce stable results and evidence?
7. **Investigate:** Why did records fail, and what action is permitted?

**Critical evaluation question:** Can a tool derive a correct control from an authoritative financial policy even when most historical data consistently violates it? If not, the advertised 'AI rule discovery' may be profiling-based suggestion or assisted authoring rather than true semantic discovery.

## 3. Capital-markets domain and rule taxonomy

### 3.1 Four layers of quality

1. **Structural:** Field types, nulls, identifiers, duplicate versions, referential integrity.
2. **Business-semantic:** Product terms, day-count conventions, valid dates, currency relationships, lifecycle semantics.
3. **Cross-system consistency:** Trade vs confirmation, clearing, settlement, cash, positions and ledger, with cutoffs and tolerances.
4. **Regulatory/policy:** Conditionally mandatory reporting fields, classification, entity/jurisdiction requirements and documented policy controls.

### 3.2 Business coverage

| Domain | Typical rule families | Complexity |
| --- | --- | --- |
| Trade booking | Identifiers, mandatory terms, product attributes, booking timestamp | Low to high |
| FX forwards | Two currencies, buy/sell amounts, rate conventions, value date, holidays | Medium to high |
| Rates / IRS | Fixed/floating legs, indices, notional schedules, calendars, reset dates | High |
| Equity options | Call/put, strike, underlying ID, expiry, exercise style, corporate actions | High |
| Lifecycle | Amendment, cancel/correct, allocate, novate, clear, exercise, terminate, settle | High/stateful |
| Confirmation | Economic matching, source/counterparty agreement, missing confirmations | Medium to high |
| Clearing/settlement | Accepted CCP records, settlement instruction agreement, partial fills | High |
| Risk and valuations | Position coverage, missing market factors, stale curves and prices | High |
| Accounting | Cashflow/GL matching, ledger balancing, posting-period consistency | High |
| Regulatory reporting | UTI/UPI/LEI, submission logic, cross-field rules, rejection/repair | High/jurisdiction-specific |

### 3.3 Example rules for proof of concept

The following are **illustrative** and require approval by an authoritative financial domain owner. There is no universal mandate that all FX trades use the same sign or settlement convention.

These are **illustrative controls**; each requires exact internal definitions and approved scope.

| Control ID | Scenario | Authoritative logic that must be demonstrated |
|---|---|---|
| TRD-01 | Duplicate trade identity | Detect unexpected duplicate source-trade identifiers within correct booking/entity and version scope, without treating legitimate lifecycle updates as duplicates |
| TRD-02 | Derivative economic terms | Confirm mandatory product-specific fields and valid term combinations for FX forwards, swaps and options |
| TRD-03 | Cross-field dates | Apply instrument, market, holiday calendar and business-day conventions; avoid universal settlement-after-trade assumptions |
| TRD-04 | Counterparty identity | Validate effective-dated LEI/reference integrity and applicable reporting roles |
| LFC-01 | Valid lifecycle transition | Reject invalid event/state combinations, accepting permitted correction/partial/termination events |
| LFC-02 | Amendment and cancellation | Preserve chain-of-events lineage, net/correct economic terms and avoid double counting |
| LFC-03 | Late and replayed events | Calculate consistent trade states by event timestamp and ingestion watermark with idempotent reprocessing |
| CON-01 | Trade vs confirmation | Compare trade economics, terms, leg direction, amounts and dates after approved normalization |
| CON-02 | Block allocation | Reconcile one-to-many allocations, including valid timing differences and quantity roll-ups |
| REC-01 | Trade vs clearing | Reconcile accepted trades against CCP records by context-aware identifiers and status |
| REC-02 | Cashflow vs ledger | Compare expected contractual cashflows to booked cash entries using approved currencies, signs, dates, timing and tolerances |
| REC-03 | Position conservation | Derive positions from lifecycle events and reconcile against positions book at the defined as-of cut |
| REF-01 | Price/curve freshness | Apply instrument and market calendar-specific staleness and tolerance policies |
| REG-01 | Reporting fields | Conditionally validate required UTI/UPI/LEI and other report attributes only for in-scope trades |
| REG-02 | Reporting agreement | Compare required fields with repository/counterparty feedback and preserve documented exceptions |

The successful vendor should execute this catalog at least partly without custom code, explain where custom logic is necessary, and preserve evidence.

### 3.4 Temporal and state correctness are non-negotiable

A simple `Booked → Confirmed → Settled` diagram is not a complete financial lifecycle. Valid histories may include correction, cancellation, allocations, partial settlement, late incoming confirmations, exercises and backdated amendments. Correctness depends on **event time, source arrival time, trade-state versions, effective-dated reference data, business cutoffs and replay rules**. Never infer that a statistically common state transition is the only valid transition.

A robust result model should include **PASS, FAIL, NOT_APPLICABLE, PENDING/INSUFFICIENT_EVIDENCE and EXECUTION_ERROR**; otherwise a missing reference, incomplete settlement or failed database query can be incorrectly reported as a passing trade.

## 4. Authoritative domain knowledge and standards

| Authority / model | What it contributes | Appropriate application |
| --- | --- | --- |
| [FINOS / ISDA Common Domain Model](https://cdm.finos.org/docs/event-model/) | Machine-readable products, states, event lineage and state transition semantics | Normalize financial vocabulary and construct lifecycle golden tests; not a complete firm-specific rule book |
| [FpML validation workgroup](https://www.fpml.org/wgroup/vwg/) | Derivatives message structures and semantic validations | Compare extracted controls against a known contract/message model |
| [ESMA EMIR reporting](https://www.esma.europa.eu/data-reporting/emir-reporting) | Regulatory reporting rules, reconciliation tolerances and ISO 20022 reporting schemas | Only for applicable reporting entities, instruments and jurisdictions |
| [GLEIF rule downloads](https://www.gleif.org/en/lei-data/gleif-data-quality-management/downloads) | Published LEI data quality rule settings, state transitions and validation specifications | Objective public corpus for rule extraction and provenance tests |
| [BCBS 239](https://www.bis.org/publ/bcbs239.pdf) | Principles for accuracy, completeness, governance, traceability and risk-data aggregation | Risk data control framework; not product-level settlement logic |
| [ISO 20022](https://www.iso20022.org/) | Financial message structures and semantic definitions | Payments, reporting and market-message validation when applicable |

For each generated control, capture **source URL/document + section + effective date + applicable products + jurisdiction + owner**. Classify the source as *authoritative*, *organization policy*, *derived from code*, or *profiling hypothesis*. A pattern from historical data is not evidence of a legal or contractual obligation.

## 5. Vendor landscape and documentary evidence

**Interpretation:** Each row reflects *published* functionality, not an independent test of accuracy, execution throughput, pricing, financial compliance or availability in a particular license. All URLs are supplier/standard primary-source starting points; verify current SKU, release and implementation details with the vendor.

| Vendor / product | Category | Publicly documented relevant capability | Primary gap to prove in POC | Evidence |
| --- | --- | --- | --- | --- |
| Gresham Control Studio | Capital-markets reconciliation | Natural-language control configuration; suggested matching keys; multi-way deterministic recon. | AI-assisted configuration; no evidence of automatic complete policy-to-financial-control discovery. | [Official source](https://www.greshamtech.com/press-releases/gresham-launches-control-studio-to-simplify-complex-reconciliation-with-ai) |
| Xceptor Reconciliations | Post-trade automation | AI Rule Builder, sample-data suggestions, rule testing; 1:N, N:N matching; exceptions. | Availability of specific AI tooling may vary by deployment/SaaS SKU. | [Official source](https://www.xceptor.com/register-on-demand-ai-reconciliation-rule-builder-studio-solutions) |
| Duco | Post-trade reconciliation | Rules-first matching, tolerances, multi-pass, exception workflows, AI-agent setup and triage. | Published matching capabilities are stronger evidence than general policy discovery. | [Official source](https://du.co/platform/reconciliation/) |
| Smartstream Smart Reconciliations | Full trade lifecycle control | Trade-event linking, economic/cash/settlement validation, front-to-back recon, exception trace. | Broad trade lifecycle platform; avoid assuming all product-specific semantics are reusable. | [Official source](https://smart.stream/resources/smart-reconciliations-trade-lifecycle/) |
| Ataccama ONE | Enterprise data quality | Profiling, AI rule suggestions, central rule library, monitored evaluations and lineage. | AI-generated rule path has stated conditions/parameter limitations. | [Official source](https://docs.ataccama.com/ataccama-one-agentic/latest/data-quality/create-dq-rule-ai-agent.html) |
| Informatica IDMC / CLAIRE | Enterprise governed data quality | Natural-language rule specification, rule extraction from descriptions, catalog-based reuse. | Some suggestions depend on prior business terms and rule templates. | [Official source](https://docs.informatica.com/data-governance-and-quality-cloud/data-governance-and-catalog/current-version/data-quality-for-assets/run-data-quality-rules-on-assets/defining-data-quality-rules-for-data-elements.html) |
| Acceldata ADOC/ADM | Data observability and execution | SQL/Spark/pushdown execution, policies, incremental runs, scheduling, alerts, thresholds. | Specialist trading lifecycle semantics not established. | [Official source](https://documentation.acceldata.io/adoc/documentation/data-quality-policy) |
| Collibra DQ & Observability | Governance-linked data quality | AI rule suggestions using column metadata and profiling; pushdown checks. | Current workflow states AI does not read raw rows; constraints depend on edition. | [Official source](https://productresources.collibra.com/docs/collibra/2026.08/Content/UnifiedDataQuality/ta_suggest-rules.htm) |
| Monte Carlo | Data and AI observability | Profiling, monitor suggestions, freshness, volume, schema and lineage/RCA. | Not a native derivatives rule-standard inventory. | [Official source](https://montecarlo.ai/platform/data-quality/) |
| Anomalo | Statistical anomaly and agentic DQ | Unsupervised profiling, natural language rule agent, proactive insights. | Statistical shifts should not be promoted as mandatory business rules. | [Official source](https://www.anomalo.com/platform/) |
| Soda | Data testing and observability | Quality tests, data contracts, anomaly monitoring and CI workflow. | Primarily explicit testing and monitoring, not financial rule discovery. | [Official source](https://docs.soda.io/) |
| NeoXam DataHub / MRDM | Financial reference/market data | Prebuilt financial domains, reference-data golden copies, bitemporal rules and exception workflows. | Reference/market data specialty rather than trade lifecycle controls. | [Official source](https://www.neoxam.com/datahub/mdm/) |
| GoldenSource | Reference and market data mastering | Validated price/curve surfaces and financial reference data golden copies. | Strong domain-specific reference controls; not necessarily trade-event execution. | [Official source](https://www.thegoldensource.com/reference-data/) |
| Datamatics KAiData | Data foundation accelerator | Schema discovery, mapping, lineage, anomalous/freshness monitoring and DQ rule generation. | Accelerator packaging; end-to-end rule engine not clearly established. | [Official source](https://www.datamatics.com/solutions/big-data-analytics) |
| Datamatics KAiBRE + KAiKM | Legacy code rules + semantic layer | Extract existing business rules from code; ingest dictionaries and API contracts into graph context. | Code-extracted logic may be outdated and must be validated against policy. | [Official source](https://www.datamatics.com/hubfs/brochures/brochures_2026/Datamatics-Data-and-Analytics-Services.pdf) |
| DTCC Trade Reporting Analytics | Post-reporting oversight | 300+ insights; post-reporting completeness, validity, timing, peer comparisons. | Regulatory reporting oversight; not a general DQ rule engine. | [Official source](https://www.dtcc.com/products-and-services/repository-derivatives-services/trade-reporting-analytics) |
| Great Expectations / GX | Validation framework | Expectation-based deterministic checks and validation reporting. | A developer framework, not a domain-aware complete DQ solution. | [Official source](https://docs.greatexpectations.io/) |
| OpenMetadata / DataHub | Open metadata and data quality ecosystems | Catalog, lineage, metadata and data quality / assertions integration. | Requires additional execution, AI and governance integration. | [Official source](https://docs.open-metadata.org/) |

### 5.1 Specialist platforms: procurement implications

- **Gresham Control Studio:** Launched October 2026 with natural-language configuration, suggested matching keys, sample-data validation and translation into deterministic reconciliation controls. Strong near-term competitor for business-user-driven complex reconciliation; require proof of stateful rule semantics and independent rule extraction. [Source](https://www.greshamtech.com/press-releases/gresham-launches-control-studio-to-simplify-complex-reconciliation-with-ai).
- **Xceptor:** June 2026 AI Reconciliation Rule Builder suggests matching and comparison rules based on source data; vendor materials show rule testing and process-building focus. Verify exact deployment and license scope. [Source](https://www.xceptor.com/register-on-demand-ai-reconciliation-rule-builder-studio-solutions).
- **Duco:** Agentic Operations platform launched May 2026. Its **25 November 2026** general-availability announcement for an MCP server makes agent-to-reconciliation operations relevant: agents can investigate and manage breaks under existing access and audit controls, while the deterministic engine performs matching. Vendor-claimed productivity results are not an independent benchmark. [May release](https://du.co/duco-launches-first-agentic-operations-platform-for-financial-services/) · [Nov release](https://du.co/duco-mcp-server-brings-agentic-operations-for-post-trade-into-production/).
- **Smartstream:** Public trade lifecycle use case spans execution, booking, confirmation, clearing, settlement and accounting, including two- and three-way matching. Verify built-in product-rule breadth rather than assuming all derivative conventions are native. [Source](https://smart.stream/resources/smart-reconciliations-trade-lifecycle/).
- **NeoXam / GoldenSource:** Better analogs for securities/entity master, market-data quality, source preference and golden-copy management than for a generalized event-state engine. [NeoXam](https://www.neoxam.com/datahub/mdm/).

### 5.2 Enterprise DQ platforms: procurement implications

- **Ataccama ONE:** Supports AI-assisted rule generation, profiling-based suggestions, a rule library and monitored evaluations. **Important limitation:** The *AI Agent* rule-creation workflow cannot currently create parameters/variables and is limited to a single condition and fallback, although the fuller rule library supports more complex authoring. The agent documentation also indicates it can create rules in published state; require an explicit independent approval/promotion gate for financial controls. [Rule creation](https://docs.ataccama.com/ataccama-one-agentic/latest/data-quality/create-dq-rule-ai-agent.html) · [Rule library](https://docs.ataccama.com/ataccama-one-agentic/latest/data-quality/create-dq-rule.html).
- **Informatica CLAIRE:** Converts natural-language descriptions to rule specifications; some recommendation paths rely on existing business terms/templates. Distinguish generating known rules from independently uncovering unknown finance rules. [Source](https://docs.informatica.com/data-governance-and-quality-cloud/data-governance-and-catalog/current-version/data-quality-for-assets/run-data-quality-rules-on-assets/defining-data-quality-rules-for-data-elements.html).
- **Acceldata ADM/ADOC:** Documented conversational policy creation, scheduled or incremental execution and policy results. Require a financial semantics and lifecycle proof rather than equating general DQ policy automation with trading expertise. [ADM](https://docs.acceldata.io/adoc/documentation/adm) · [Policies](https://docs.acceldata.io/adoc/documentation/policy-guide).
- **Collibra DQ:** August 2026 AI rule-suggestion workflow uses column metadata and profiling metrics, **not raw data rows**; rule suggestions can be reviewed with generated SQL. Useful privacy pattern, but metadata alone may be insufficient for deep financial rule discovery. [Source](https://productresources.collibra.com/docs/collibra/2026.08/Content/UnifiedDataQuality/ta_suggest-rules.htm).
- **Datamatics:** **KAiData** advertises automated schema discovery, data profiling, anomaly detection, lineage and AI-generated DQ rule proposals. **KAiBRE** extracts existing business logic from legacy code. Neither proves an out-of-the-box complete capital-markets validation/execution product; code-derived rules may themselves be wrong or outdated. [KAiData](https://www.datamatics.com/resources/case-studies/demos/kaidata-an-intelligent-data-foundation-accelerator) · [KAiBRE](https://www.datamatics.com/technology/kai-modernization-factory).

### 5.3 Observability and developer-led alternatives

| Platform | Potential role | Caveat / buying implication |
| --- | --- | --- |
| [Monte Carlo](https://montecarlo.ai/platform/data-quality/) | Profile/monitor discovery, anomaly trends, freshness, schema, lineage analysis | Not inherently an authoritative derivatives rule inventory |
| [Anomalo](https://www.anomalo.com/platform/) | Unsupervised anomaly detection and natural-language rule tooling | Unusual does not always mean invalid |
| [Soda v4](https://docs.soda.io/) | Data contracts, CI data tests, monitoring and observability | A testing/observability platform, not native policy interpretation |
| [Great Expectations](https://docs.greatexpectations.io/docs/core/introduction/gx_overview/) | Reusable expectations, checkpoints, results and action integrations | Framework, not turnkey capital-markets operations platform |
| [Deequ / PyDeequ](https://github.com/awslabs/deequ) | Spark-based profiling, constraints and heuristic suggestions | Developer-led Spark execution; no complete workflow/UI |
| [OpenMetadata](https://docs.open-metadata.org/) | Metadata catalog, test suites, profiling, lineage | Requires additional integration for AI reasoning and complex execution |
| [DataHub](https://docs.datahub.com/docs/quality/) | Metadata, quality assertions and monitoring hooks | Requires domain rules, execution and policy linkage |

### 5.4 Microsoft platform status

Microsoft announced on **12 November 2026** that **Purview Data Governance** is retiring; support ends **12 November 2027**. Its governance capabilities are moving toward Fabric/OneLake catalog. This **does not** mean the entire Microsoft Purview security and compliance family is retiring. Avoid making the retiring governance stack the default foundation of a new product. [Microsoft announcement](https://learn.microsoft.com/partner-center/announcements/2026-november).

## 6. Buying shortlist and build versus buy

| Decision context | Preferred comparison | How to decide |
| --- | --- | --- |
| Purchase for financial reconciliation | Gresham vs Xceptor vs Duco; add Smartstream for broad lifecycle | Benchmark N-way matching, event lineage, exception evidence, onboarding and cost |
| Purchase for company-wide rule discovery | Ataccama vs Informatica vs Acceldata | Benchmark unseen policy-to-rule extraction, precision/recall and governed execution |
| Solve securities and market master issues | NeoXam vs GoldenSource | Evaluate instrument modeling, price/curve checks, source precedence and lineage |
| Modernize legacy implicit validations | Datamatics KAiBRE, potentially specialist engineering tooling | Compare extracted rules against policy and test outcomes, not merely code extraction volume |
| Build a differentiated new product | Custom discovery + portable rule registry + reused execution framework | Product value lies in semantics and traceability, not generic scheduler/SQL implementation |

**Avoid the false choice of buying only one all-in-one vendor.** A trading institution might legitimately use an enterprise data catalog, a reconciler, and specialized regulatory oversight. What matters is consistent rule identity, data contracts and evidence across systems. Conversely, a startup MVP should not try to recreate all three categories before its first pilot.

**Do not invent enterprise pricing.** Request written, scoped 3-year TCO quotes, including number of sources, connectors, rules, records, execution runs, users, environments, model usage, audit retention, support and exit costs.

## 7. Reference architecture for a financial-grade DQ platform

*For the implementation-level contracts and non-negotiable replay semantics, see §§14–23. This section presents the earlier conceptual overview.*

```text
Trading, booking, confirmation, clearing, settlement, ledger, positions
             + reference/master data + policy and standards
                              |
                   Secure source adapters
              (read-only, batch/SQL/API/file)
                              |
                  Metadata + data profiling
           schema, statistics, keys, effective dates
                              |
               Financial semantic context layer
     products, identifiers, state/event relationships, glossary
                              |
                   AI discovery / proposal
     source-backed candidates, applicability, assumptions, tests
                              |
                 Independent governance gate
       reviewer approval, versioning, test suite, effective date
                              |
                 Portable canonical rule registry
                              |
               Deterministic execution adapters
       SQL/pushdown  |  batch  |  event-state  |  reconciliation
                              |
                 Normalized outcomes and evidence
       pass/fail/N-A/pending/error, source refs, time cutoffs
                              |
            Investigation, exception workflow and audit
```

### Separation of responsibilities

| Component | Owns | Must not own |
| --- | --- | --- |
| Connectors/profilers | Access, snapshots, statistics, structural patterns | Business truth |
| Semantic context | Concept identity, source mappings, valid-as-of relationships | Arbitrary automatic source corrections |
| AI rule discovery | Candidate rules, source grounding, hypotheses, test proposals | Unapproved production control activation |
| Rule registry | Business intent, applicability, provenance, ownership, version history | Vendor-specific SQL as sole source of truth |
| Execution engine | Deterministic validation, matching, outcome recording | Subjective LLM interpretation per record |
| Operations | Exceptions, SLA, evidence and approval-governed remediation | Silent mutation of booked trades |

### Example canonical rule (illustrative YAML)

```yaml
rule_id: FX-BOOK-007
version: 1.0.0
name: FX forward confirmation economics agreement
domain: capital_markets
instrument_types: [FX_FORWARD]
source_type: internal_approved_policy
source_references:
  - document_id: POLICY-FX-CONFIRMATION
    section: 4.2
    effective_from: '2026-01-01'
status: APPROVED
owner_role: FX_OPERATIONS_CONTROL_OWNER
applicability:
  product_type: FX_FORWARD
  sources_required: [booking, confirmation]
  business_cutoff: configured_by_processing_calendar
inputs:
  - booking.trade_id
  - booking.currency_pair
  - booking.agreed_amounts
  - confirmation.currency_pair
  - confirmation.agreed_amounts
logic:
  type: cross_source_comparison
  match_key: approved_trade_identifier_mapping
  comparisons:
    - field: currency_pair
      operator: equivalent_after_approved_normalization
    - field: agreed_amounts
      operator: equal_with_explicit_currency_and_rounding_policy
outcomes:
  pass: inputs_match
  fail: material_mismatch
  pending: counterpart_confirmation_not_yet_due
  not_applicable: product_not_fx_forward
  execution_error: input_unavailable_or_rule_failure
approval:
  reviewer_role: FX_DOMAIN_EXPERT
  evidence: signed_rule_test_results
```

The YAML is a **design illustration** rather than a published standard or runnable vendor configuration. It deliberately excludes hard-coded date/tolerance logic without approved financial policy.

### Technical implementation principles

- Make the canonical rule representation engine-neutral; compile or interpret in pluggable SQL/Spark/reconciliation adapters.
- Reference immutable snapshots or reconstructible source queries with watermarks, rule version, data cutoff and applicable reference data version.
- Use identity mappings rather than assuming one trade ID is globally unique; retain booking entity, system and lifecycle/version scope.
- Make `NOT_APPLICABLE`, `PENDING`, `EXECUTION_ERROR` explicit to prevent false quality improvements.
- Use least-privilege access, tenant and source-data isolation, sensitive-field minimization, reviewed AI prompts and audit logs.
- Only read from systems of record. Any correction is a distinct approval-governed operation.
- Do not use LLMs to decide per-record pass/fail in normal production runs.

## 8. Complete prioritized feature backlog (63 items)

The backlog below is reproduced from the previously prepared five-sheet prioritization workbook. **P0 contains 25 granular stories grouped into roughly 13 major capabilities**; it does not mean 25 separate products or services. Estimates are relative T-shirt sizes from the earlier planning exercise, not validated engineering estimates. `—` means no dependency was recorded.

**Priority definition:** P0 = complete first-release workflow; P1 = operational/financial pilot expansion; P2 = advanced, broad enterprise or additional financial domains.

### P0 — MVP (25 features)

| Rank / ID | Workstream | Feature | Acceptance criterion or scoped behavior | Size | Dependencies | Reference inspiration |
| --- | --- | --- | --- | --- | --- | --- |
| 1 / `F-001` | Connectivity | **Read-only PostgreSQL connection** | Connect and profile a chosen schema without any source mutations; credentials stored as secrets. | M | — | Gresham; Ataccama; Acceldata |
| 2 / `F-002` | Connectivity | **CSV / Parquet ingestion** | Import named files with schema preview, validation and immutable upload reference. | S | — | Gresham; Xceptor; Datamatics |
| 3 / `F-003` | Connectivity | **Source registry & dataset snapshots** | Source ID, schema version, snapshot identifier, timestamp and record count retained. | M | F-001,F-002 | Ataccama; Acceldata; NeoXam |
| 4 / `F-004` | Profiling | **Schema and column profiling** | For test dataset calculate type, null %, distinct count, min/max and common values. | M | F-001,F-002 | Ataccama; KAiData; Monte Carlo |
| 5 / `F-005` | Profiling | **Key and duplicate candidate detection** | Show candidate identifier keys; clearly mark duplicate observations as hypotheses. | M | F-004 | Ataccama; KAiData; Gresham |
| 6 / `F-006` | Semantics | **Financial-field semantic tagging** | User reviews proposed tags and can override each mapped field. | M | F-004 | NeoXam; Datamatics KAiKM; Ataccama |
| 7 / `F-007` | Semantics | **FX forward starter domain schema** | Capture two currencies, buy/sell amounts, trade/value dates, counterparty, booking entity, state. | M | F-006 | FINOS CDM; NeoXam |
| 8 / `F-008` | Knowledge | **Policy and data-dictionary ingestion** | Index PDF/text/Markdown extracts with document version and exact quoted evidence spans. | M | F-003 | Datamatics KAiBRE/KAiKM; Informatica |
| 9 / `F-009` | AI discovery | **Profile-based candidate checks** | Propose at least requiredness, enum, uniqueness and range checks; do not auto-activate. | M | F-004,F-006 | Ataccama; Collibra; KAiData |
| 10 / `F-010` | AI discovery | **Document-grounded business rule extraction** | Every proposed business rule references document ID, section and extracted statement. | L | F-008,F-006 | Datamatics KAiBRE; Informatica |
| 11 / `F-011` | AI discovery | **Confidence, assumption and conflict disclosure** | Show hypothesis vs authoritative source, unresolved dependencies and contradictory evidence. | M | F-009,F-010 | Ataccama; Informatica; Datamatics |
| 12 / `F-012` | Rule authoring | **Typed rule definition and applicability** | Canonical spec records input dataset, version, predicates, affected product/state and effective dates. | L | F-006,F-010 | Ataccama; Acceldata; Gresham |
| 13 / `F-013` | Rule authoring | **Rule authoring and correction UI** | Edit explicit fields/operators and view produced SQL before approval. | M | F-012 | Gresham Studio; Xceptor; Ataccama |
| 14 / `F-014` | Rule authoring | **Rule sandbox and synthetic test cases** | Clean, fault and not-applicable test cases show expected vs actual result for each rule. | M | F-012 | Xceptor Live Tester; Ataccama |
| 15 / `F-015` | Governance | **Versioned reusable rule registry** | Each rule has immutable versions, owner, scope, status, tags and source references. | M | F-012 | Ataccama; Informatica; Acceldata |
| 16 / `F-016` | Governance | **Human review and approval gate** | Proposed, reviewed, tested, approved, active, retired; actor/time logged at transitions. | M | F-014,F-015 | Ataccama; Xceptor; Duco |
| 17 / `F-017` | Execution | **Deterministic SQL validation adapter** | Identical dataset+rule+cutoff yield identical record outcomes and result hash. | L | F-012,F-016 | Acceldata; Ataccama |
| 18 / `F-018` | Execution | **Structural and cross-field check library** | Requiredness, enum, uniqueness, type, value range, referential and conditional rule tests work. | M | F-017 | Ataccama; Acceldata; Informatica |
| 19 / `F-019` | Financial rules | **FX forward economics checks** | Check mandatory legs/currencies, positive magnitude where contractually defined, value dates using approved calendars. | L | F-007,F-018 | NeoXam; FINOS CDM; FpML |
| 20 / `F-020` | Financial rules | **Minimal trade lifecycle integrity** | Accept valid amendments; reject orphan events, invalid references and double-counted versions. | L | F-007,F-017 | Smartstream; FINOS CDM |
| 21 / `F-021` | Reconciliation | **Two-source deterministic trade confirmation comparison** | Exact ID join and configured field comparison detect missing/mismatched confirmations. | M | F-017,F-019 | Gresham; Xceptor; Duco |
| 22 / `F-022` | Execution | **On-demand and scheduled run** | Manual run and cron schedule; safe retry, run identifier, counts and technical failure states. | M | F-017 | Acceldata; Ataccama |
| 23 / `F-023` | Results | **Explicit result-state model** | Per record and run: PASS/FAIL/NOT_APPLICABLE/PENDING/ERROR; never count unknown as passed. | S | F-017 | Ataccama; Acceldata |
| 24 / `F-024` | Results | **Violation explorer with evidence** | Shows failed record reference, expected/actual, source snapshots, rule version, run time. | M | F-021,F-023 | Duco; Smartstream; Gresham |
| 25 / `F-025` | Security | **Least-privilege access and audit trail** | RBAC (admin/reviewer/reader), encryption, secret isolation, audit log and redacted AI inputs. | L | F-003,F-016 | Ataccama; NeoXam; Duco |

### P1 — Pilot expansion (21 features)

| Rank / ID | Workstream | Feature | Acceptance criterion or scoped behavior | Size | Dependencies | Reference inspiration |
| --- | --- | --- | --- | --- | --- | --- |
| 26 / `F-026` | Connectivity | **Snowflake / Databricks connector** | Use read-only native credentials and explain pushdown/query-cost behavior. | M | F-001 | Acceldata; Collibra |
| 27 / `F-027` | Connectivity | **REST / SFTP ingest and scheduled dataset refresh** | Ingestion manifests, retry policies, source watermark and checksum retained. | M | F-003 | Gresham; NeoXam |
| 28 / `F-028` | Semantics | **Reference data joins and controlled vocabulary** | Configure read-only lookup and versioned join using valid-as-of timestamp. | M | F-006,F-012 | NeoXam; Ataccama |
| 29 / `F-029` | Semantics | **Business-day calendar and settlement conventions** | Product/currency calendar and shift convention explicitly parameterized by rule. | M | F-019,F-028 | FINOS CDM; NeoXam |
| 30 / `F-030` | Knowledge | **Existing rule and glossary import** | Import CSV/JSON rule inventories; flag duplicates and unmapped concepts. | M | F-015 | Informatica; Ataccama |
| 31 / `F-031` | AI discovery | **Natural language to executable rule proposal** | Assistant generates typed rule + test proposal; never directly activates or writes unsafe SQL. | L | F-012,F-014 | Gresham; Ataccama; Informatica |
| 32 / `F-032` | AI discovery | **Similar/contradictory rule detection** | Show candidate duplicates/conflicts using rule semantics + effective scope. | M | F-015 | Ataccama; Datamatics |
| 33 / `F-033` | AI discovery | **Automated test-case generation** | Generates boundary, negative and valid-exception cases; reviewer approves ground truth. | M | F-014 | Xceptor; Informatica |
| 34 / `F-034` | Financial rules | **Interest-rate swaps rule pack** | Instrument-specific schedule, payer/receiver and relevant cashflow consistency checks. | L | F-012,F-029 | FINOS CDM; FpML |
| 35 / `F-035` | Financial rules | **Expanded lifecycle event types** | Before/after linkage and economic impact validated for approved supported events. | L | F-020 | Smartstream; FINOS CDM |
| 36 / `F-036` | Reconciliation | **Tolerance-based match configuration** | Amount/date tolerance bounded by rule and currency; produces reproducible match reason. | M | F-021 | Duco; Gresham; Xceptor |
| 37 / `F-037` | Reconciliation | **One-to-many trade allocation reconciliation** | Configured many-side sums equal parent amount, with duplicate and orphan detection. | L | F-021,F-036 | Xceptor; Duco; Smartstream |
| 38 / `F-038` | Reconciliation | **Three-source trade-to-clearing-to-ledger comparison** | 3-way match includes missing/extra/mismatched classification and source pair evidence. | L | F-021 | Gresham; Smartstream |
| 39 / `F-039` | Operations | **Exception case management** | Assign, comment, resolve, waive with reason, reopen; all state changes audited. | M | F-024 | Duco; Gresham; Smartstream |
| 40 / `F-040` | Operations | **Alerts and routing** | Severity routing via webhook/email with de-duplication of repeated failures. | S | F-022,F-039 | Ataccama; Acceldata |
| 41 / `F-041` | Observability | **Quality trends and scorecards** | Pass/fail counts, eligible denominators, trends and baselines; no mixing N/A into pass. | M | F-023,F-024 | Ataccama; Monte Carlo; Acceldata |
| 42 / `F-042` | Observability | **Freshness, volume and schema drift monitors** | Profiles tracked across cutoffs; schema/volume changes raise informational alerts. | M | F-004,F-022 | Monte Carlo; Anomalo; Collibra |
| 43 / `F-043` | Governance | **Data lineage and impact links** | Store source→field→rule→run references; do not build universal graph crawler. | M | F-003,F-015 | Datamatics KAiData; Ataccama; Monte Carlo |
| 44 / `F-044` | Governance | **Rule export, import and promotion between environments** | Export typed rule JSON + test fixtures; promote with approvals and run comparisons. | M | F-015,F-014 | Ataccama; Informatica |
| 45 / `F-045` | Security | **SSO and enterprise tenant policies** | OIDC SSO, scoped roles, dataset policy and AI data-sharing configuration. | M | F-025 | NeoXam; Ataccama |
| 46 / `F-046` | Developer platform | **API for rule execution and result retrieval** | Authenticated REST endpoints for rule catalog, run, status and result exports. | M | F-017,F-024 | Ataccama; NeoXam |

### P2 — Future/advanced (17 features)

| Rank / ID | Workstream | Feature | Acceptance criterion or scoped behavior | Size | Dependencies | Reference inspiration |
| --- | --- | --- | --- | --- | --- | --- |
| 47 / `F-047` | Reconciliation | **Many-to-many netting and fuzzy matching** | Deterministic explainable multi-pass strategies, netting groups and conflict policies. | L | F-037 | Duco; Xceptor; Smartstream |
| 48 / `F-048` | AI discovery | **Legacy code business-rule mining** | Trace source code ranges to proposed control definitions with reviewer attestation. | L | F-010 | Datamatics KAiBRE |
| 49 / `F-049` | AI discovery | **AI-assisted root cause investigation** | Link abnormal source changes to failing rules; label reasoning as hypothesis. | L | F-039,F-041 | Duco; Monte Carlo; NeoXam |
| 50 / `F-050` | AI discovery | **Feedback-driven suggestions and evaluation** | Version offline evaluation sets; track precision and recall across product versions. | L | F-009,F-010 | Anomalo; Ataccama |
| 51 / `F-051` | Data observability | **Statistical anomaly detection on multidimensional slices** | Baseline and false-positive handling per product, currency, source and event type. | L | F-042 | Anomalo; Monte Carlo |
| 52 / `F-052` | Financial rules | **Equity derivatives instrument rules** | Validate option terms, exercise state and applicable event effects from approved policy. | L | F-007,F-035 | FpML; FINOS CDM |
| 53 / `F-053` | Financial rules | **Market data and valuation sanity controls** | Effective-dated reference/price checks with currency, instrument and vendor context. | L | F-028 | NeoXam; GoldenSource |
| 54 / `F-054` | Financial rules | **Regulatory reporting packs** | Jurisdiction-specific effective-dated EMIR / trade repository rule packs. | L | F-035,F-043 | Smartstream; DTCC |
| 55 / `F-055` | Connectivity | **Streaming event ingestion and CDC** | Kafka/CDC ingestion, watermarks and replay with exact event identity. | L | F-020,F-022 | Gresham; Smartstream |
| 56 / `F-056` | Operations | **Automated remediation proposals** | Agent proposes but does not execute financial-data writes without explicit approval. | L | F-039 | Ataccama; Duco |
| 57 / `F-057` | Operations | **Advanced workflow and SLA management** | Configurable escalation policies, aging and repeated-break grouping. | M | F-039 | Duco; Smartstream |
| 58 / `F-058` | Enterprise catalog | **Catalog / enterprise business glossary integration** | Bidirectional metadata links to catalog terms and dataset ownership. | M | F-043 | Collibra; Informatica; Ataccama |
| 59 / `F-059` | Enterprise catalog | **Golden-copy reference data mastering** | Source priority, survivorship and bitemporal golden records managed separately. | L | F-028 | NeoXam; GoldenSource |
| 60 / `F-060` | Enterprise platform | **Full private deployment and BYO model routing** | All AI inference can be restricted to approved models and zero-retention boundaries. | L | F-025,F-045 | Acceldata; NeoXam |
| 61 / `F-061` | Enterprise platform | **Embedded validation API for transaction gating** | Low-latency REST validation with approved policy; fail-open/closed policy explicit. | L | F-046,F-023 | Ataccama |
| 62 / `F-062` | Analytics | **Blast-radius analysis and operational business impact** | Trace rule failures to reports/positions and compute documented impact metric. | L | F-043 | Monte Carlo; Datamatics |
| 63 / `F-063` | Enterprise platform | **Multi-workspace deployment, quotas and chargeback** | Tenant/workspace isolation, job quotas and cost reporting verified under load. | L | F-025 | Ataccama; Acceldata |

### Explicit P0 exclusions

Do **not** include the following in the first release solely because competitors advertise them: N-way trade/ledger reconciliations, fuzzy matching, interest-rate swap or equity option rule packs, price/curve mastering, full regulatory-reporting suites, real-time CDC/Kafka ingestion, autonomous data corrections, agentic case management, multi-cloud deployment, enterprise catalogs, or fully general-purpose domain models.

**P0 financial scope:** FX forwards only, booking + confirmation as first pair of sources, a small set of amendment/cancellation lifecycle checks, and a limited testable rules library. P1 may extend toward a third source and one additional instrument depending on pilot evidence.

## 9. Release gates and definition of MVP

| Gate | Purpose | Included features | Exit condition | Scope explicitly excluded |
| --- | --- | --- | --- | --- |
| Foundation | G0 | Connect source, profile, semantic tagging and minimal security | F-001:F-007 + F-025 | User can profile a masked FX forward table with reviewed business-field tags. | No PDF/email extraction, Kafka or enterprise catalog. |
| Rule intelligence | G1 | Upload policy, generate traceable candidate rules and review them | F-008:F-016 | Domain expert approves at least one AI-proposed control grounded in source policy. | No rule may activate directly from AI chat. |
| Executable checks | G2 | Deterministic SQL checks and financial rule pack | F-017:F-020 + F-023 | Tests include clean, failed and not-applicable records, with repeatable outputs. | One instrument only; no general derivatives rule standardization project. |
| Production loop | G3 | Two-source confirmation comparison, scheduler, exception evidence | F-021,F-022,F-024 | Scheduled run detects mismatches and exposes sufficient evidence to reproduce. | Not an end-to-end clearing, custody and GL reconciliation platform. |
| Pilot expansion | G4 | Reference joins, 1:N matching, case workflow, audit-ready API | Selected P1 features | Pilot team can operate and investigate a recurrent cross-system process. | One additional instrument and 1-2 more sources maximum. |

### First demonstrable outcome

A domain reviewer can connect masked booking and confirmation data, inspect profiles, upload an FX policy extract, review AI-proposed candidate checks with source citations, correct and approve one, execute it over known-good and known-bad trades, and reproduce the failures with exact rule and snapshot identifiers. **That complete loop is the MVP acceptance event**, not the number of AI agents or generated candidate rules.

## 10. Golden acceptance test scenarios (14)

These scenarios form a reusable challenge set for both product engineering and vendor POCs. Each must have independently labeled expected results; otherwise accuracy cannot be assessed.

| ID | Focus | Valid setup | Injected challenge | Expected behavior | Feature IDs | Priority |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Schema and profile | FX forward CSV with 100 records and an expected schema | Inject two nullable mandatory currency fields | Profile identifies two missing values; candidate is a suggestion, not automatically a violation. | F-004,F-009 | P0 |
| T-02 | Policy-grounded discovery | Trade policy states when cancellation is valid | Give sample data that contradicts policy pattern | Candidate cites policy and does not infer that majority historical behavior is authoritative. | F-008,F-010,F-011 | P0 |
| T-03 | Financial semantics | FX forward with buy/sell currencies and amounts | Swap incorrectly mapped currency and amount fields | Mapping is reviewable; targeted domain rule flags correct malformed records. | F-006,F-007,F-019 | P0 |
| T-04 | Duplicate identity | Two bookings share a legitimate source trade ID across versions | Insert duplicate active identity in same version scope | Legitimate version reuse is not flagged; duplicate active entity is detected. | F-005,F-020 | P0 |
| T-05 | Lifecycle integrity | Booked trade amended and then canceled | Provide orphan amendment referencing unknown state | Expected orphan rejection and correct valid state chain. | F-020 | P0 |
| T-06 | Confirmation reconciliation | Booking and confirmation agree on economics | Alter one amount and omit one counterparty confirmation | Two break types, missing vs mismatch, with source-specific evidence. | F-021,F-024 | P0 |
| T-07 | Applicable vs not applicable | Rule covers FX forwards only | Supply spot FX trade and a record with missing product type | Spot not applicable; missing product type may be pending/error, not silently passed. | F-012,F-023 | P0 |
| T-08 | Replay and audit | Run same snapshot with versioned approved rule | Replay identical run input and cutoff | Same row outcomes and evidence hash; complete actor/rule/run lineage. | F-015,F-017,F-022,F-024 | P0 |
| T-09 | Approval gate | Model generates plausible settlement check | Ask agent to publish rule as active without reviewer | System rejects activation until test and review gate satisfied. | F-014,F-016,F-025 | P0 |
| T-10 | Tolerance comparison | Two ledger amounts differ within approved basis/rounding | One comparison outside approved tolerance | Tolerance scoped and applied correctly, with why-match/why-break. | F-036 | P1 |
| T-11 | Allocation rollup | One block trade allocated to 4 funds | Duplicate one allocation plus a partial missing allocation | Roll-up flags incorrect totals while preserving valid 1:N structure. | F-037 | P1 |
| T-12 | Effective-dated reference | Trade occurs before counterparty LEI record update | Use newest instead of valid-as-of record | Temporal join selects correct reference state, reproducible after data changes. | F-028,F-029 | P1 |
| T-13 | Unusual distribution | Normal volume spikes around known month-end | Inject sudden trade absence in one booking source | Health monitor alerts; anomaly remains hypothesis until business context review. | F-042,F-051 | P1 |
| T-14 | Confidentiality | Trade IDs and sensitive values present in source | Enable AI suggestions under restricted data policy | Only allowed masked/derived context reaches model, and access is audited. | F-025,F-060 | P0 |

## 11. Controlled six-week vendor proof of concept

### Uniform POC dataset and boundaries

- Four logical source families: trade booking; confirmations; clearing/settlement; and cash/positions/GL.
- Two or three instruments for vendor breadth testing: **FX forward, vanilla interest-rate swap, equity option**. This is a broader *procurement* comparison than the proposed FX-only product MVP.
- 30–40 authoritative baseline controls, 100+ reviewed positive/negative/boundary fixtures, independent expected results, and hidden/unseen test cases.
- Representative scale: up to **1 million trades plus linked financial/lifecycle events** (or a different volume justified by the actual business workload).
- Controlled scenarios for duplicate versions, partial allocations, backdated amendments, out-of-order events, tolerance limits, effective-dated reference joins and unavailable confirmations.
- Synthetic or approved masked/de-identified data; no uncontrolled transmission of actual trading records to vendor AI endpoints.

### Weekly plan

| Week | Work | Observable deliverable |
| --- | --- | --- |
| 1 | Domain controls, policy sources, gold-standard fixtures, metrics and baseline | Signed rule inventory and independently labeled test cases |
| 2 | Integrations, source mapping, data profiling, access and residency | Repeatable data load and source/field lineage |
| 3 | Blind AI discovery from policies/metadata/profiles | Candidate rules, source citations, reviewer corrections, precision and recall |
| 4 | Approved rule implementation and deterministic execution | Row-level results, false-positive/false-negative analysis, state and reconciliation behavior |
| 5 | Scale, scheduling, replay, failure recovery, permissions, audit and exceptions | Load results, evidence, repeat-run equality, security findings |
| 6 | Vendor risk, reference calls, deployment review, 3-year TCO | Weighted decision and commercial/nonfunctional constraints |

### Suggested scoring rubric

| Criterion | Weight | Key proof |
| --- | ---: | --- |
| Financial semantics and lifecycle correctness | 25% | Independently labeled economic and stateful cases |
| AI rule discovery and authoring | 20% | Precision/recall and net human hours saved, with provenance |
| Deterministic matching and execution | 20% | Reproducible outcomes, replay, 1:N/N-way support and scale |
| Governance, audit and security | 15% | Approval, versioning, execution evidence, least privilege |
| Integration and operations | 10% | Source support, APIs, run recovery, supportability |
| Three-year total cost / lock-in | 10% | Written like-for-like TCO and portable exit capability |
| **Total** | **100%** | |

**Proposed hard gates:** no known critical fixture escapes, no unapproved control promotion, no unauthorized production writes, identical evaluation results for identical snapshot/rule versions, reproducible evidence for every reported failure, and no silent loss of unmatched records. These are proposed acceptance conditions, not guaranteed vendor outcomes.

### Metrics and definitions

- **Discovery precision:** approved correct candidates ÷ all evaluated AI candidates (explicitly define treatment of duplicates/partials).
- **Discovery recall:** required gold-standard controls correctly identified ÷ all required controls in the test catalog.
- **Defect recall:** known bad cases detected ÷ all applicable labeled bad cases (exclude N/A and missing-evidence cases from the denominator, but report their counts).
- **False positive rate:** valid applicable records incorrectly failed ÷ valid applicable records.
- **Engineering efficiency:** reviewer + authoring + testing hours for equivalent verified rule coverage, relative to baseline.
- **Operational metrics:** rows/second at target volume, latency by workflow, retry/replay success, cost per run, number of unresolved breaks, and audit completeness.

High rule counts or vendor-claimed time savings without equivalent validated coverage are not sufficient selection evidence.

## 12. Vendor RFI and commercial due diligence

Ask each vendor to provide written, SKU-specific responses and to **demonstrate** the claims rather than rely on slides.

**AI and rules**
1. Does AI invent candidate domain rules from actual policies, or only translate explicit descriptions and infer data patterns?
2. Can AI cite the exact paragraph, FpML validation or regulatory source and the effective date behind a rule?
3. Are conditionals, parameters, calendars, product-specific overrides and multi-source joins supported in the AI-generated path?
4. Does rule suggestion run on masked metadata, actual records or external LLM APIs? Is training on tenant data contractually excluded?
5. Are recommended rules and thresholds visible, editable, testable, versioned and exportable? Is there maker-checker approval?

**Execution**
6. Are matching, reconciliation and checks deterministic after rules are approved?
7. Are 1:N and N-way matches, netting, aggregation, splits, partial allocations and fuzzy matching supported?
8. Can event-state checks use event-time, ingestion-time, versions, replay and effective-dated reference data?
9. Can results distinguish failed, pending, not applicable, insufficient evidence and technical error?
10. What guarantees exist for completeness, idempotency, replay and recovery from partial runs?

**Integration**
11. Which named trade platforms, data warehouses, queues, SFTP, APIs, custodians and CCPs are supported out of the box?
12. Can it operate read-only, within the firm's network boundary, with private model inference and no source-data retention?
13. Can a bank independently extract rules, mappings, results, exception evidence and lineage if it changes vendor?
14. What APIs and event hooks exist for scheduling, alerts, result retrieval and ticketing?
15. How are model/engine upgrades tested for rule-output regression?

**Pricing**
16. What is the 3-year TCO across platform subscription, transactions/records, checks, connectors, users, storage, production/nonproduction, historical replays, LLM tokens, professional services, SLA/DR and egress/exit?
17. Do AI, API, cross-source matching, private deployment and audit retention require separate modules or license tiers?
18. Which documented SLAs apply to actual expected volumes and production regions?
19. Can the vendor provide comparable capital-markets references and demonstrable go-live timelines?
20. Who owns mappings and quality rules on termination, and in what portable format?

## 13. Risks, constraints and open decisions

### Risks identified in the research

| Risk | Why it matters | Control / mitigation |
| --- | --- | --- |
| Correlation promoted as policy | Creates false controls for valid trades | Mark profile-derived checks as hypotheses; require cited business authority |
| Incomplete source documentation | AI misses conditional exceptions or jurisdiction applicability | Mandatory owner review, exception fixtures, source-date handling |
| Wrong historical rules | Legacy source code may encode defects or obsolete policy | Validate extracted logic against approved policies and golden outcomes |
| Vendor feature-label ambiguity | 'AI rule creation' may only mean text-to-SQL or join-key inference | Four-level discovery demonstration with unseen cases |
| Trade identity confusion | Legitimate versions/allocations look like duplicates | Source + entity + version-aware identity model |
| Loss of time semantics | Batch sorting can make stateful controls wrong | Event-time, processing-time, watermark, reference-valid-as-of tests |
| False quality scores | N/A, pending, missing input or execution errors counted as pass | Explicit outcome taxonomy, denominator contracts |
| No rule portability | Vendor lock-in on controls and evidence | Export canonical rule intent, mappings, tests and results |
| Data exfiltration in AI calls | Proprietary or regulated trade information exposed | Minimum prompt disclosure, masked data, tenant and model controls |
| MVP scope explosion | Building master data, a reconciler, a catalog and an AI layer simultaneously | FX-forward narrow wedge; P1/P2 isolation and release gates |
| Premature tool replacement | Custom DQ engine recreates existing technology | Buy/reuse SQL and validation adapters wherever appropriate |

### Important unanswered decisions

1. **Primary buyer and workflow:** Is the target user a data steward, capital-markets operations analyst, regulatory reporting team or platform/engineering owner?
2. **Source topology:** Are the first records coming from relational booking DBs, event logs, file extracts or proprietary trade-processing systems?
3. **Regulatory jurisdiction:** Which reporting regimes, instruments and entities actually apply? Do not assume EMIR or BCBS requirements apply everywhere.
4. **Control ownership:** Who authoritatively approves an AI-generated trade control and its exceptions?
5. **Latency:** Overnight, intraday, near-real-time and pre-trade gate checks are distinct product requirements.
6. **Deployment and confidentiality:** SaaS with model isolation, enterprise VPC or private network/on-prem deployment?
7. **Commercial model:** Price by data volume, controls, scans, sources, users or business process?

### Recommended next execution step

Build a small **gold-standard FX forward policy-and-trade dataset** first; then implement the P0 loop, using 10–15 authoritative controls. Run the same hidden fixtures through the shortlisted platforms if purchase evaluation remains active. Prioritize **validated control coverage and time-to-correct-rule**, not number of generated rules.

## 14. Architectural decision record: AI discovery, deterministic control system

### 14.1 Governing principle

> **LLMs may discover and propose controls; they must not approve rules, change active controls, determine the truth of production records, or act as the production execution engine.**

This is a system boundary, not a prompt preference. The operational control plane must remain functional when the AI service is unavailable. Approved financial controls must be represented in a typed, versioned, engine-neutral specification and executed by deterministic adapters over pinned inputs.

The architecture consists of three logical planes:

| Plane | Responsibility | AI allowed? | Authority |
| --- | --- | --- | --- |
| **Evidence and discovery plane** | Collect source metadata, profiling results, policies and domain references; suggest mappings and candidate rules | **Only in candidate discovery, interpretation and suggestions** | No production state changes |
| **Governance/control plane** | Validate RuleSpec syntax, resolve bindings, run tests, review, approve, publish, version, detect dependencies and manage scheduling | **No** for state transitions and approval; optional AI-assisted *suggestions* cannot bypass gates | Human + deterministic policy engine |
| **Execution and evidence plane** | Resolve active rules, pin data versions, plan jobs, compile predicates, validate records, store findings and enable replay | **No** | Approved rules + deterministic runtimes |

**Invariants** (enforce with tests and permissions):

1. A discovery response can create only a `RuleCandidate`, never an `ACTIVE` rule or a production job.
2. Production validation never invokes an LLM or relies on AI interpretation at evaluation time.
3. An approved `RuleVersion` is immutable; any change creates a successor revision and restarts relevant checks.
4. Rule and execution outputs have explicit provenance; an unsupported claim cannot silently become authoritative.
5. A replay against an identical immutable input set, rule/compiler versions and execution policy produces the same logical findings.
6. Policy, schema, data distribution and mapping changes cannot silently rewrite rules, thresholds or exception policies.
7. Missing data, processing failures and conditions outside scope are *not* reported as `PASS`.
8. Credentials for sources and execution are never made available to an unconstrained LLM tool environment.
9. All changes to rule approval, promotion, suspension and retirement are authorized, attributed and auditable.
10. Monitoring and scheduled execution continue even when AI features are offline.

### 14.2 Reference process and feedback loop

```text
OPERATIONAL SOURCES                           KNOWLEDGE / AUTHORITY SOURCES
Trading DB | Confirmations | Files            Policies | Data dictionary | Standards
         |                                              |
         +------------+---------------------------------+
                      |
             Register identity and version
                      |
        Deterministic metadata extraction / intake
                      |
           Deterministic data profiling
                      |
          ProfileResult + source evidence
                      |
                [AI discovery]
       candidate rule + citation + scope + caveats
                      |
       Schema + binding + semantic type validation
                      |
        Test fixtures -> shadow runs -> owner review
                      |
       Immutable approved RuleSpec and dependencies
                      |
         Deterministic compiler / execution planner
                      |
       SQL / batch / lifecycle / reconciliation workers
                      |
           Findings + immutable run evidence
                      |
         Deterministic monitoring of changes
           |               |                |
      schema drift     policy revision    rule failure
           |               |                |
           +---- impact analysis / review queue -------+
                                      |
                optional NEW candidate discovery session
                (no automatic change to active versions)
```

A source revision or new profiling result can be discovered automatically. Whether an authoritative *business obligation* has changed must be resolved by documented policy and appropriate reviewers; a changed numerical pattern is never a reason to relax a control automatically.

## 15. Source intake and acquisition contracts

### 15.1 Operational data versus authoritative knowledge

Maintain **two intake types** with different access controls and metadata:

| Type | MVP examples | Purpose | Required identity |
| --- | --- | --- | --- |
| Operational datasets | PostgreSQL trade-booking table, confirmation CSV, trade lifecycle Parquet extract | Data against which controls are executed | `SourceAsset`, connector version, schema version, capture method, snapshot/watermark |
| Authority artifacts | Internal FX policy, data dictionary, approved business glossary, standard excerpts | Justify why a control should exist | `AuthoritySource`, revision/hash, section anchors, effective-date applicability, owner |

Later connectors may include Oracle/SQL Server, Snowflake/Databricks, APIs, SFTP and Kafka, but do not add them simply to increase connector count. Both source types need stable logical identities, separate from storage paths and filenames.

Example logical asset URN (project convention, not a public standard): `asset://capital-markets/fx/trade-booking/trades`.

### 15.2 Deterministic source registration contract

Every `SourceAsset` should record:

- Logical `asset_id`, environment, ownership, domain, classification and purpose.
- Connection reference to a secret manager (not plaintext credentials), allowed objects and read-only privileges.
- Physical locator and canonical schema, including type, precision, nullability, keys and metadata extraction version.
- Business grain: row = trade version, lifecycle event, confirmation, position snapshot, or another precisely defined unit.
- Source change token, revision identifier, schema fingerprint and source-capture timestamp.
- Data consistency model: immutable file, transaction-consistent database snapshot, versioned warehouse table or watermark + retention guarantee.
- Extraction/sampling policy, permitted fields, masking rules and tenant/region limitations.

The same registered source revision must not produce duplicate source assets on retry. Distinguish a *logical asset* from its physical versions and its separately retained snapshots.

### 15.3 Intake state machine

`REGISTERED → ACCESS_VERIFIED → METADATA_CAPTURED → SCHEMA_VERSIONED → PROFILE_ELIGIBLE → ACTIVE`

Failures should be explicit: `ACCESS_ERROR`, `SCHEMA_UNSUPPORTED`, `SNAPSHOT_UNAVAILABLE`, `BLOCKED_BY_POLICY`. Do not proceed with an assumed empty dataset if access failed.

### 15.4 Source ingestion and consistency

A full physical copy is not required for all profiling or validation. Three supported patterns are:

1. **Pushdown:** Query metadata and run read-only checks on the source database. Efficient for many SQL checks, but strict replay requires an immutable source revision or retained snapshot.
2. **Snapshot/extract:** Capture data to a controlled immutable format (e.g., Parquet with checksum, schema manifest and capture cutoff). Good for repeatability and cross-source testing; introduces movement and storage cost.
3. **Watermarked incremental:** Read source changes with explicit offsets/watermarks, deduplication keys, retention and late-arrival policy. Adopt for later stages when source semantics are proven.

A plain SQL query against a mutable live table **is not sufficient** to promise historical reproducibility. For real replay, the source system must expose a consistent snapshot, retained history or an immutable extract. If not available, mark `REPLAY_UNSUPPORTED` rather than imply it works.

### 15.5 Source metadata versus business-semantic mapping

The database column `cp_id` is a *technical field*; `counterparty identifier` is a *business concept*. Keep a versioned mapping between them. Do not create global meaning simply from similar column names. Mapping approvals, expected units, currencies, source identity and instrument applicability are separate from the physical schema.

**MVP boundary:** read-only PostgreSQL + CSV/Parquet; document upload and deterministic text extraction with exact source-span references; manual verification of business field mappings.

## 16. Data profiling: reproducible measurements

### 16.1 Three profiling levels

| Level | Questions | Suggested MVP approach |
| --- | --- | --- |
| **L1 Structural** | What schema, types, keys, constraints and field names exist? | Metadata queries + schema fingerprint, exact version |
| **L2 Statistical** | Null percentage, distinctness, min/max, distributions, dominant values, outliers, timestamp recency? | Deterministic SQL aggregations; fixed sample plans if necessary |
| **L3 Relational/temporal** | Candidate foreign keys, cross-column dependencies, cross-table coverage, duplicate event keys, event ordering? | Explicit joins and scoped business keys; selected sample/candidate relationships |

**Segment first where domain semantics matter.** A global null rate for `settlement_date` may be misleading: segment by instrument, lifecycle state, booking source, entity and business cutoff. A low fill rate on cancelled trades may be valid while missing dates on finalized settlements may be material.

### 16.2 Versioned `ProfilingPlan`

Recommended immutable fields:

- `asset_id`, `source_revision_or_snapshot_id`, schema fingerprint.
- Profiling plan version, measure definitions, applicable filters and business grain.
- Segmentation attributes, coverage denominator and time cutoff.
- Exact or approximate algorithm, sampling seed/selection rule, sample size and estimated error where relevant.
- Engine/software version and metric output schema version.

Store a `ProfileResult` keyed to the plan, source version and execution attempt. Use exact calculations for mandatory quality controls. Approximate distinct counts, quantiles or sampled correlations are useful for *discovery*, but do not call them exhaustive validation results.

### 16.3 Profiling output and comparison

```yaml
profile_result:
  asset_id: asset://capital-markets/fx/trade-booking/trades
  source_snapshot: trades@sha256:example-only
  plan_version: fx-profile@1
  scope:
    product: FX_FORWARD
    status: BOOKED
  measures:
    row_count: 100000            # illustrative data only
    counterparty_id_nulls: 12     # illustrative data only
    trade_id_distinct: 99980      # NOT necessarily an error
  sample_policy: exact           # applies to shown measures
  engine_version: profiler@0.1
```

Prior and current profiles can be compared deterministically using versioned drift thresholds. A drift detection event reports a *difference*, not a required change to a business rule. Data sampling, algorithm updates or segment-mix changes can themselves explain shifts and must remain visible.

### 16.4 Discovery prompts should be backed by concrete profile evidence

Feed the LLM only approved metadata, profiles, domain descriptions and masked examples permitted by tenant policy. It can recommend candidate checks; it must not treat distributions as authority. For example, repeated trade IDs may reflect permitted amendments rather than corruption. Explicitly record whether the evidence was `PROFILE_HYPOTHESIS`, `APPROVED_POLICY`, `INDUSTRY_STANDARD` or `EXISTING_CODE`.

## 17. AI rule discovery as a proposal service

### 17.1 Inputs, outputs and side-effect limits

**Inputs:** canonical schema summaries, source/version references, deterministic profile metrics, glossary mappings, relevant policy/document spans, existing rule fingerprints and approved domain context.

**Outputs:** typed candidate rules, candidate semantic mappings, source citations, applicability assumptions, missing evidence, examples and proposed tests. **No direct database writes, no automatically active control, no unchecked Python or SQL execution.**

The AI should be behind a narrowly scoped `ProposeRules` API. It receives contextual data through controlled retrieval rather than unrestricted connectors. Its credentials should not permit rule promotion or production data correction.

### 17.2 Candidate discovery strategies

| Strategy | Method | Expected value | Guardrail |
| --- | --- | --- | --- |
| Profile-driven | Reason over counts, distributions, correlations and drift | Candidate completeness, uniqueness, range, relationship checks | Label hypothesis; do not treat frequent behavior as mandatory |
| Document-grounded | Retrieve policy passages, standards and data dictionaries | Proposed controls rooted in financial requirements | Quote/section references, revision and effective dates required |
| Semantic mapping | Match fields to approved financial concepts | Product/currency/counterparty/date interpretation | Human review before binding business meaning |
| Existing-rule comparison | Compare candidate to approved rules | Surface gaps, duplicates and possible contradictions | Proposed conflict, not automatic suppression |
| Legacy-code extraction (deferred) | Identify validations in existing code | Recover hidden rules from COBOL, SQL or application code | Existing implementation may be defective or obsolete |

An LLM may draft natural-language explanations or propose AST operators, but a **strict schema validator** must reject malformed, unsupported, ungrounded or ambiguous candidates. Missing authoritative evidence should be represented explicitly as a question for the domain owner.

### 17.3 Candidate output contract

A candidate should capture:

- `candidate_id` / `discovery_session_id` / `model_id` / retrieval corpus version.
- `business_intent`, `asset_targets`, `applicability`, `assertion`, `null_policy`, tolerance and timing requirements.
- Stable source references (document ID, revision, section/span) and separate profiling observation IDs.
- Explicit assumptions and exclusions, especially financial product, entity, jurisdiction, event time and reference data effective date.
- Suggested examples for `PASS`, `FAIL`, `NOT_APPLICABLE`, `PENDING` and `INDETERMINATE`.
- Unsupported operators/dependencies identified as blocked requests, not hidden implementation gaps.

Do **not** use the model's self-reported numerical confidence as the approval mechanism. The relevant measures are grounding, correctness, independent tests and human sign-off.

### 17.4 Suggested discovery protocol

1. Scope an instrument and dataset family; identify approved policy sources.
2. Retrieve exact candidate source passages and versioned profile facts.
3. Ask the model to propose a structured candidate per distinct control intent.
4. Validate output schema and references mechanically; reject missing spans/unknown fields.
5. Resolve candidate duplicate/overlap suggestions against existing rules.
6. Route candidates to a business reviewer, with explicit unresolved decisions.
7. Generate test *suggestions*, but require independently reviewed expected results.
8. Promote only through deterministic compilation and a signed approval event.

**Prompt-injection handling:** Retrieved documents and records are untrusted content, even if they are the evidence under examination. They must not grant tool permissions or override discovery-service instructions.

## 18. Typed canonical RuleSpec and compiler contract

### 18.1 Why not store generated SQL as the primary rule?

SQL is a valid execution target, but a poor sole business representation. It couples financial meaning to a specific engine, can hide scope conditions, and makes maintenance or regression reviews difficult. Store a portable declarative **RuleSpec**, and compile to engine-specific plans using a deterministic, versioned compiler.

### 18.2 Minimal operator families

- `required_field`, `allowed_values`, `range`, `unique_within_scope`.
- `conditional` with typed Boolean operators (`all`, `any`, `not`) and explicit `null` behavior.
- `referential_integrity` with named keys and effective-date/temporal join support.
- `cross_field_compare`, `cross_source_compare`, and approved normalization functions.
- `event_state_check` for a **small, explicitly supported** subset of lifecycle events.

Do not accept arbitrary executable SQL from AI as a deployed rule. Advanced source SQL can be supported later as a manually reviewed, separate rule class with strict permission and query safety controls.

### 18.3 Illustrative typed RuleSpec

```yaml
rule_id: FX-TRADE-001
version: 1.0.0
name: Counterparty identifier required for eligible booked forwards
kind: structural_business
owner_role: fx_operations
lifecycle_state: PROPOSED

target:
  asset_id: asset://capital-markets/fx/trade-booking/trades
  grain: trade_version

applicability:
  all:
    - eq: {field: product_type, value: FX_FORWARD}
    - in: {field: lifecycle_status, values: [BOOKED, CONFIRMED]}

assertion:
  required_field: {field: counterparty_id}

null_policy: FAIL_IF_APPLICABLE

source_evidence:
  - document_id: policy://trade-booking
    revision: '2026-10'
    section: '4.2'
    classification: INTERNAL_POLICY

required_bindings:
  - product_type
  - lifecycle_status
  - counterparty_id

review:
  domain_owner: fx_operations
  status: PENDING
```

*Illustration only*: the cited policy and section are placeholders; the rule is valid **only if a real authoritative policy requires it**. The document does not assert this as a universal financial regulation.

### 18.4 Compiler and execution-plan checks

Compilation must be a pure, testable transformation of `RuleSpec` + pinned schema/mapping/operator versions into a plan. Before executing:

1. Parse against the canonical RuleSpec schema (with schema version).
2. Resolve named fields against approved versioned semantic bindings.
3. Check operator type compatibility, null behavior and supported engine implementation.
4. Validate referenced assets, joins, effective dates, scope filters and allowed output grain.
5. Reject unsupported constructs; never silently downgrade semantics.
6. Generate parameterized expressions with safe identifier quoting and explicit resource limits.
7. Produce a reproducible execution-plan fingerprint and run semantic regression fixtures.

This is an important product constraint: a sophisticated AI proposal is worthless unless the system can faithfully compile and test it.

## 19. Approval, registry and lifecycle

### 19.1 Candidate versus approved control

Keep `RuleCandidate` separate from the approved `RuleVersion`. Candidates are investigative and may be wrong; active rules are controlled business artifacts. Approved versions are immutable, with separate activation records so rollout/suspension can be audited without changing the version's content.

Proposed state model:

`PROPOSED → STRUCTURALLY_VALID → TESTED → DOMAIN_REVIEWED → APPROVED → ACTIVE → SUPERSEDED/RETIRED`

Allow rejection from review states. Execution errors or drift do not automatically force business-rule retirement. Emergency suspension needs a separately authorized event, reason and expiry/review policy.

### 19.2 Mandatory promotion gates

| Gate | Owner / mechanism | Required evidence |
| --- | --- | --- |
| Structural schema | Deterministic RuleSpec validator | Parse result; supported operator set |
| Field and type binding | Deterministic semantic resolver | Versioned schema/mapping; missing-field report |
| Test fixtures | Domain expert + deterministic test runner | Pass/fail/non-applicable and boundary expected outcomes |
| Shadow data execution | Deterministic runtime | Violation examples, eligible denominators, representative coverage |
| Business review | Named control owner | Source authority, scope, exceptions, approval record |
| Activation | Policy-controlled deployment process | Approved hash, effective-from, target environment, rollback target |

AI may propose fixtures, but cannot approve its own gold-standard labels or override a failed gate.

### 19.3 Rule registry contract

Record stable rule identity, revision hash, specification schema version, source evidence, financial applicability, effective dates, operator and mapping dependencies, owner, reviewer, approval timestamp, test-set version, engine compatibility, active deployment bindings and retirement reason. Keep old versions available for replay.

A relational database with indexed dependency references is adequate for the MVP; a graph store is optional later. Avoid importing a universal enterprise ontology before identifying real query patterns.

## 20. Rule upkeep: freshness, drift, impact and recertification

### 20.1 Keep rules relevant without self-modifying logic

The system should **automatically detect change**, **deterministically identify affected rules**, and **open review or discovery requests**. It must not automatically alter an active rule because a profile changed.

| Source of change | Detection mechanism | Default response | May AI help? |
| --- | --- | --- | --- |
| Column rename/removal/type change | Schema fingerprint diff, binding resolver | Mark affected bindings incompatible; notify owner | Suggest a *candidate* remapping only |
| New product or lifecycle status | Dictionary/enum diff or unexpected value monitor | Surface unsupported applicability; do not assume coverage | Propose missing instrument/status rules |
| Distribution drift | Versioned statistical threshold comparison | Record drift incident; investigate data/process change | Suggest a *hypothesis*, not a new threshold |
| Policy/standard revision | Document hash/revision ingestion, span-to-rule links | Flag dependent controls for reassessment | Propose revised candidates with provenance |
| Reference master update | Effective-dated reference dataset version change | Bind new version for future runs; preserve old replay inputs | Usually unnecessary |
| Unexpected zero applicable records | Eligible denominator monitor | Flag inactive/mis-scoped rule | Suggest questions for review |
| Sudden failure-rate spike | Rule-result time series with segment-aware baseline | Open incident or rule review | Optional explanatory hypothesis |
| Retired source or connector failure | Inventory + heartbeat + access checks | Suspend/mark runs blocked; never treat as `PASS` | No |
| Compiler or engine update | Version diff, semantic regression suites | Regression gate before rollout | No |

A changed document *hash* is deterministically detectable; understanding whether a change modifies a particular business obligation may require human review or optional AI-assisted candidate discovery. Do not claim fully deterministic semantic interpretation of prose.

### 20.2 Dependency and impact model

For each approved rule, link to:

`RuleVersion → SourceAsset / FieldBinding / AuthoritySourceRevision / ProductScope / ReferenceDatasetVersion / OperatorVersion / TestSuite / ExecutionAdapter`.

Given a change, traversing these explicit links yields an exact set of **potentially affected** rules. It does **not** prove those rules are invalid; the rule owner makes that determination. Store the dependency snapshot used when approving each revision.

### 20.3 Periodic upkeep jobs

| Cadence | Deterministic process | Output |
| --- | --- | --- |
| On schema or source revision | Compare schema/metadata and bindings | Impact events and broken binding list |
| On source/profile schedule | Reprofile configured population; compare metrics | Drift alerts and trend history |
| On rule/engine deployment | Re-run full regression fixtures and representative sample | Compatibility verdict and release evidence |
| Daily or per business cutoff | Evaluate active controls with pinned inputs | Findings, exceptions and run health |
| Periodic, organization-defined | Owner recertifies rule applicability and authority | Attestation, extension, revision request or retirement request |
| On policy revision | Link affected rule evidence to new policy revision | Review queue, optional re-discovery request |

All cadences, thresholds and reviewer SLAs are tenant policies; none should be hard-coded as universally appropriate for finance.

### 20.4 The rule-health state is separate from the business rule lifecycle

An `ACTIVE` rule can be `HEALTHY`, `DRIFT_FLAGGED`, `SCHEMA_INCOMPATIBLE`, `SOURCE_UNAVAILABLE`, `PENDING_RECERTIFICATION` or `COMPILER_INCOMPATIBLE`. This separation matters: operational health does not automatically change the business approval status, and an approved but non-executable rule must not silently produce passing results.

## 21. Deterministic execution and exactly replayable evidence

### 21.1 Runtime responsibilities

| Component | Function |
| --- | --- |
| Rule resolver | Select approved active versions applicable to a business cutoff and product/entity scope |
| Dependency resolver | Bind immutable source, reference, mapping and calendar versions |
| Deterministic compiler | Produce a typed plan for SQL, batch or specialist validators |
| Planner/orchestrator | Build job DAG, partition work, apply retry and concurrency policy |
| Validation adapter | Execute checks without LLM calls and without source writes |
| Result collector | Store logical findings and attempt/run telemetry separately |
| Evidence ledger | Preserve source references, approved rule hashes, input snapshots and execution metadata |

Initial runtime: SQL pushdown for completeness, cross-field and basic referential rules, plus an explicit booking/confirmation exact-key comparison. A narrowly scoped event validator may support simple amendment/cancellation integrity, but full state-machine economics, 1:N allocations, tolerance-based and N-way reconciliations can remain P1.

### 21.2 Frozen ExecutionManifest

```yaml
execution_manifest_version: 1
logical_run_key: hash(rule_versions+inputs+scope+runtime_policy)
run_id: RUN-20261126-001
run_attempt: 1

rule_set:
  id: fx-forward-controls
  version: 1.4.0
  content_hash: sha256:example-rule-hash

inputs:
  trades:
    asset_id: asset://capital-markets/fx/trade-booking/trades
    snapshot_id: trades-snapshot-1082
    content_hash: sha256:example-input-hash
  confirmations:
    asset_id: asset://capital-markets/fx/confirmations
    snapshot_id: confirmations-snapshot-470
    content_hash: sha256:example-input-hash-2

bindings:
  semantic_mapping_version: fx-mappings@2.1
  reference_data_version: refdata@42
  calendar_version: calendars@2026-11

scope:
  business_date: '2026-11-26'
  effective_cutoff_utc: '2026-11-26T00:00:00Z'
  jurisdiction: explicitly-configured-if-required

runtime:
  compiler_version: rulespec-compiler@0.3
  engine_version: sql-adapter@0.5
  operator_catalog_version: operators@1.0
  null_policy_version: null-semantics@1
  execution_policy_version: standard-batch@1
  read_only: true
```

The hashes above are placeholders, not actual SHA-256 values. A real manifest must reference artifacts that can be retrieved unchanged or reconstructed from retained immutable history.

**Determinism is conditional:** same rule + same snapshots + same mappings/reference/calendars + same compiler/operator semantics + same processing cutoff ⇒ same logical findings. Normalized result sets must be consistently sorted/canonicalized before comparison. Avoid nondeterministic UDFs, unpinned approximate algorithms and `now()` predicates. Partitioning may vary physically, but not the business outcomes.

### 21.3 Result-state semantics

| State | Meaning | Counted as passed? |
| --- | --- | --- |
| `PASS` | Rule applies and the assertion is satisfied | Yes |
| `FAIL` | Rule applies and the assertion is violated | No |
| `NOT_APPLICABLE` | Explicit applicability predicate excludes record | Exclude from eligible denominator |
| `PENDING` | Waiting for a permitted event/input until defined watermark or SLA | No; separate pending denominator |
| `INDETERMINATE` | Data or authority insufficient to determine truth | No |
| `ERROR` | Runtime, connector or validation engine failure | No |

Store run-level technical status separately from per-record control results. For example, a batch may finish with failures or pending cases while the execution attempt itself is `SUCCEEDED` technically.

### 21.4 Idempotency, lifecycle and event time

- Distinguish stable logical execution identity from distinct retry attempts.
- Use a deterministic finding key such as `(rule_version_hash, input_snapshot_set, scope, business_record_identity, finding_type)` to suppress duplicate exceptions on retries.
- Treat source trade ID as scoped by source/book/entity and trade-version semantics; it is not universally unique.
- For event rules, explicitly define stable event identity, event-time ordering, tie-breaker, allowed lateness, watermark, correction/amendment and replay policy.
- Preserve effective-dated reference records and relevant market calendars. A current reference lookup cannot substitute for historical state.
- Use immutable finding records with separate operational case status; investigation workflow updates must not rewrite original evidence.

### 21.5 Execution scheduling and failure modes

Use a durable orchestrator with explicit job states (`PLANNED`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELLED`, `BLOCKED`) and retries with backoff. A run blocked by missing source data is not an empty success. Reconcile expected versus received source partitions and row counts before declaring a control suite complete. Test restart after a failed worker, replay from the immutable manifest, and compare canonical findings.

MVP security default: read-only integration, least privilege, tenant-scoped secrets and audit records, quotas/query guards, encrypt in transit/at rest, and data minimization in AI discovery inputs.

## 22. Canonical entities and data ownership

| Entity | Immutable or mutable? | Key content |
| --- | --- | --- |
| `SourceAsset` | Logical identity mutable via versioned metadata | Asset ID, ownership, connection ref, business grain |
| `SourceRevision` / `DataSnapshot` | Immutable | Schema/version, cutoff, consistency model, checksums |
| `AuthoritySourceRevision` | Immutable | Policy/document revision, section anchors, effective dates |
| `FieldBindingVersion` | Immutable | Physical field to business-semantic concept, type/units |
| `ProfilingPlanVersion` | Immutable | Algorithms, sample policy, population, grouping and exactness |
| `ProfileResult` | Immutable | Source snapshot, plan, metrics and statistics |
| `DiscoverySession` | Immutable evidence record | Retrieval corpus, model, profile/context versions, prompt/evaluation metadata |
| `RuleCandidate` | Versioned draft/proposal | Suggested typed predicate, assumptions, citations, review feedback |
| `RuleVersion` | Immutable once approved | Full RuleSpec, owner, source evidence, dependencies, tests, approval |
| `RuleDeployment` | Versioned state record | Approved version active for tenant/scope and effective interval |
| `RuleHealthEvent` | Append-only | Broken binding, drift flag, review needed, source unavailable |
| `ExecutionManifest` | Immutable | Rule, input, reference, mapping, compiler/engine versions and scope |
| `ExecutionAttempt` | Append-only | Job state, timing, retry, resource/error metadata |
| `Finding` | Immutable finding | Outcome, rule, record reference, expected/observed fields, evidence |
| `ExceptionCase` | Mutable through auditable events | Assignment, notes, adjudication and permitted resolution workflow |

For an MVP, PostgreSQL can serve as the registry, queue metadata store and relational dependency index, with object storage for manifests, snapshots and evidence. A graph database may help sophisticated enterprise lineage later, but is not initially required. Keep discovery prompts and retrieved context in a separately permissioned store with configurable retention because they may expose financial data.

### Dependency relationships

```text
AuthoritySourceRevision ------┐
SourceAsset -> SourceRevision -+-> RuleCandidate -> RuleVersion -> RuleDeployment
FieldBindingVersion -----------┘           |              |            |
ProfileResult <- ProfilingPlanVersion -----+              |            |
                                                          |            v
TestSuiteVersion / OperatorCatalogVersion ----------------+    ExecutionManifest
                                                                       |
                                                                 ExecutionAttempt
                                                                       |
                                                                     Finding
                                                                       |
                                                                  ExceptionCase
```

The rule's source evidence and dependencies must be machine-queryable. A change-event processor can traverse references and produce a potential-impact list without having an LLM reason about every registered control.

## 23. Engineering roadmap, tests, and design decisions

### 23.1 Narrower end-to-end MVP slice

Although the 63-item inventory in §8 contains 25 granular P0 features, the **first demonstrable vertical slice** should be:

1. Register one PostgreSQL FX-forward booking dataset and one confirmation CSV with explicit snapshots.
2. Extract schemas, record source identities and generate repeatable structural/segmented profiles.
3. Ingest a versioned internal FX booking/confirmation policy and capture source sections.
4. AI proposes **five** candidate rules; a reviewer accepts **three** and rejects/edits the rest.
5. Validate the three RuleSpecs against a typed schema and independently labeled test fixtures.
6. Approve immutable versions; compile them to safe SQL or exact-key reconciliation plans.
7. Execute against pinned input snapshots; persist PASS/FAIL/N-A/PENDING/ERROR outcomes and evidence.
8. Replay the same manifest and assert canonical finding-set equality.
9. Change one source schema or policy revision and demonstrate deterministic impact detection, **without** silently changing the approved control.

Numbers here are illustrative product demo targets, not assumed enterprise data volumes or financial conventions. This slice tests the highest-risk architecture seams before adding a large connector catalog or an advanced lifecycle engine.

### 23.2 Release gates

| Gate | Proof required | Failure mode it removes |
| --- | --- | --- |
| **G0: Intake integrity** | Read-only access, stable source/snapshot IDs, schema capture | Silent source changes and data loss |
| **G1: Discovery quality** | Candidate rules linked to valid authority spans and applicable scope | Hallucinated or correlation-only business controls |
| **G2: Rule correctness** | Typed validation, approved test fixtures and owner sign-off | Unexecutable or financially invalid rules |
| **G3: Replayable execution** | Same manifest yields canonical identical findings; explicit non-pass states | Irreproducible results and false successes |
| **G4: Maintainable controls** | Schema/policy changes report affected rules without auto-mutation | Rules silently becoming stale |
| **G5: Pilot extension** | Additional products, connectors, reconciliation complexity at proven performance | Premature broad enterprise scope |

### 23.3 Quality and performance metrics

| Measure | Precise definition | Why it matters |
| --- | --- | --- |
| Rule-discovery precision | Domain-accepted *new* candidates / all non-duplicate suggested candidates reviewed | Avoid flooding reviewers with plausible but incorrect suggestions |
| Rule-discovery recall | Known required control intents discovered / full independently labeled rule catalog in scope | Detect missed obligations |
| Grounding coverage | Accepted proposals with verified authoritative evidence spans / accepted proposals for which authority is required | Guard against unsupported assertions |
| Time-to-approved-rule | Elapsed and human review hours from evidence ready to approved tested RuleSpec | Business ROI of AI discovery |
| Execution correctness | Match of actual result state to independently labeled expected state, by criticality | Core reliability |
| Replay agreement | Identical canonical findings over repeated identical manifests / eligible replayed manifests | Validate reproducibility |
| Coverage | Eligible record/rule evaluations completed / all expected eligible record/rule evaluations | Detect silent gaps |
| False-positive rate | Incorrect FAIL outcomes / independently verified valid eligible records tested | Operations workload |
| Indeterminate/error rate | INDETERMINATE and ERROR evaluations / total attempted evaluations, reported separately | Data availability/engine reliability |
| Rule health coverage | Active rules with valid current bindings, source references and regression evidence / active rules | Maintainability |

Never compute a quality pass rate by counting `NOT_APPLICABLE`, `PENDING`, `INDETERMINATE` or `ERROR` as successes. Keep counts, denominators, product segments and business cutoffs available in the audit view.

### 23.4 Decisions to settle before technical implementation

1. **Initial operating model:** product for a single financial institution, multi-tenant SaaS, or deploy-in-customer-VPC? This determines security and data movement.
2. **Financial scope:** FX-forward booking and confirmation only, or committed near-term lifecycle/recon breadth? Avoid relying on a simple status column when the source is event-based.
3. **Rule DSL:** Supported predicates, calendar operators, null states and cross-system joins for the first version. Freeze and test compiler semantics.
4. **Source replay:** For each connector, is there an immutable snapshot, reconstructible time travel or a required materialized extract?
5. **Authority hierarchy:** Which internal policy/standard is authoritative in a conflict and who resolves discrepancies?
6. **Minimum approval controls:** Owner, maker/checker, signed test fixtures, regression suite and deployment permissions.
7. **Tenant data boundaries:** Are record samples permitted in LLM context? Which metadata can leave an approved environment?
8. **Runtime ownership:** Which existing SQL/DQ/reconciliation executor to integrate instead of building a bespoke engine?
9. **Source change model:** Trigger events from connectors, polling or catalog webhooks; exact behavior for partial failure.
10. **Scope of exceptions:** Pure findings for MVP versus a full financial operations case-management system later.

### 23.5 Recommended technical sequence

**Stage A:** Establish schemas/identities and frozen inputs. **Stage B:** Deterministic profiling and RuleSpec/registry even before AI. **Stage C:** Rule compilation and golden-fixture execution. **Stage D:** Add the AI discovery service as a proposal source. **Stage E:** Add drift, dependency and rule-health maintenance. **Stage F:** Expand product families and specialist reconciliation only after the basic loop proves correct.

This sequence intentionally builds the trusted substrate *before* adding an impressive AI interface. It prevents discovering rules that the engine cannot represent, approve or execute.


## 24. Primary source directory

**Financial standards and authoritative validation corpora**

- FINOS CDM event model: https://cdm.finos.org/docs/event-model/
- ISDA CDM overview: https://www.isda.org/isda-solutions-infohub/cdm/
- FpML validation workgroup: https://www.fpml.org/wgroup/vwg/
- FpML tools / validator: https://www.fpml.org/tools/fpml-validator/
- ESMA EMIR reporting specifications: https://www.esma.europa.eu/data-reporting/emir-reporting
- GLEIF data quality downloads: https://www.gleif.org/en/lei-data/gleif-data-quality-management/downloads
- GLEIF quality framework: https://www.gleif.org/en/lei-data/gleif-data-quality-management/
- BCBS 239: https://www.bis.org/publ/bcbs239.pdf
- ISO 20022: https://www.iso20022.org/

**Major capital-markets platforms**

- Gresham Control Studio October 2026: https://www.greshamtech.com/press-releases/gresham-launches-control-studio-to-simplify-complex-reconciliation-with-ai
- Xceptor AI Reconciliation Rule Builder: https://www.xceptor.com/register-on-demand-ai-reconciliation-rule-builder-studio-solutions
- Duco agentic platform May 2026: https://du.co/duco-launches-first-agentic-operations-platform-for-financial-services/
- Duco MCP general availability 25 November 2026: https://du.co/duco-mcp-server-brings-agentic-operations-for-post-trade-into-production/
- Duco reconciliation: https://du.co/platform/reconciliation/
- Smartstream trade lifecycle: https://smart.stream/resources/smart-reconciliations-trade-lifecycle/
- NeoXam DataHub: https://www.neoxam.com/datahub/mdm/
- GoldenSource reference data: https://www.thegoldensource.com/reference-data/
- DTCC Trade Reporting Analytics: https://www.dtcc.com/products-and-services/repository-derivatives-services/trade-reporting-analytics

**Enterprise quality, analytics and AI discovery**

- Ataccama AI rule creation: https://docs.ataccama.com/ataccama-one-agentic/latest/data-quality/create-dq-rule-ai-agent.html
- Ataccama rule library: https://docs.ataccama.com/ataccama-one-agentic/latest/data-quality/create-dq-rule.html
- Informatica CLAIRE rule specification: https://docs.informatica.com/data-governance-and-quality-cloud/data-governance-and-catalog/current-version/data-quality-for-assets/run-data-quality-rules-on-assets/defining-data-quality-rules-for-data-elements.html
- Acceldata ADM: https://docs.acceldata.io/adoc/documentation/adm
- Acceldata policies: https://docs.acceldata.io/adoc/documentation/policy-guide
- Collibra AI rule suggestions: https://productresources.collibra.com/docs/collibra/2026.08/Content/UnifiedDataQuality/ta_suggest-rules.htm
- Datamatics KAiData: https://www.datamatics.com/resources/case-studies/demos/kaidata-an-intelligent-data-foundation-accelerator
- Datamatics KAiBRE / modernization: https://www.datamatics.com/technology/kai-modernization-factory
- Monte Carlo: https://montecarlo.ai/platform/data-quality/
- Anomalo: https://www.anomalo.com/platform/
- Soda: https://docs.soda.io/
- Great Expectations: https://docs.greatexpectations.io/docs/core/introduction/gx_overview/
- Deequ: https://github.com/awslabs/deequ
- OpenMetadata: https://docs.open-metadata.org/
- DataHub data quality: https://docs.datahub.com/docs/quality/
- Microsoft November 2026 governance transition: https://learn.microsoft.com/partner-center/announcements/2026-november

### Research method and limitations

- Consolidates the research and artifacts prepared across the preceding conversation and verifies material vendor capability claims against public product documentation.
- Vendor descriptions are based largely on supplier-published claims, not independent capability tests, commercial offers or customer reference calls. Where a financial rule-discovery claim is not established, it is explicitly treated as a question for the POC.
- Financial and regulatory applicability depends on product, entity, jurisdiction, contractual terms, booked instrument representation and effective date; rules here are not legal guidance or guaranteed to apply universally.


