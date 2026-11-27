# Trade, position and FX forward data quality product proposal

Trade operations needs to know which executions are ready for booking, which are waiting for evidence, and which need repair before the cutoff. The product must answer those questions at the level of an execution, an order’s fills, or a whole delivery. For every decision, an operator must be able to see the rule, the data it evaluated, the expected and observed values, and the next action.

## 1. Executive synthesis

### Key findings

- **Most platforms can suggest data quality checks; far fewer demonstrate discovery of authoritative financial-domain rules.** Profiling identifies statistical patterns, AI-assisted authoring translates descriptions into checks, and reconciliation engines execute configured matching rules. None of these by itself proves correct interpretation of complex trading, lifecycle, contract or regulatory requirements.
- **The first release delivers one rule-authoring and assessment workflow across three dataset types.** Demonstrate it on trade executions, as-of position snapshots, and FX forward bookings. Use FX booking versus confirmation as the first two-source economic comparison.
- **Keep discovery, rule representation, and execution independent.** The differentiating asset is an approved, portable, finance-aware rule catalog with provenance and applicability; avoid rebuilding generic SQL/validation technology without a specific unmet requirement.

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

**Release scope.** P0 uses profiling and internal policy evidence to suggest candidates. Authors refine typed rules, test them, and obtain approval. P1 adds free-form text-to-rule drafting. Approved mappings determine reconciliation keys.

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
| Position snapshots | As-of cutoff, book and instrument grain, quantity basis, snapshot completeness, balance comparison | Medium to high |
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


### 3.4 Temporal and state correctness are non-negotiable

A simple `Booked → Confirmed → Settled` diagram is not a complete financial lifecycle. Valid histories may include correction, cancellation, allocations, partial settlement, late incoming confirmations, exercises and backdated amendments. Correctness depends on **event time, source arrival time, trade-state versions, effective-dated reference data, business cutoffs and replay rules**. Never infer that a statistically common state transition is the only valid transition.

A robust result model should include **PASS, FAIL, NOT_APPLICABLE, PENDING/INSUFFICIENT_EVIDENCE and EXECUTION_ERROR**; otherwise a missing reference, incomplete settlement or failed database query can be incorrectly reported as a passing trade.


## 4. Authoritative domain knowledge and standards

| Authority / model | What it contributes | Appropriate application |
| --- | --- | --- |
| FINOS / ISDA Common Domain Model | Machine-readable products, states, event lineage and state transition semantics | Normalize financial vocabulary and construct lifecycle golden tests; not a complete firm-specific rule book |
| FpML validation workgroup | Derivatives message structures and semantic validations | Compare extracted controls against a known contract/message model |
| ESMA EMIR reporting | Regulatory reporting rules, reconciliation tolerances and ISO 20022 reporting schemas | Only for applicable reporting entities, instruments and jurisdictions |
| GLEIF rule downloads | Published LEI data quality rule settings, state transitions and validation specifications | Objective public corpus for rule extraction and provenance tests |
| BCBS 239 | Principles for accuracy, completeness, governance, traceability and risk-data aggregation | Risk data control framework; not product-level settlement logic |
| ISO 20022 | Financial message structures and semantic definitions | Payments, reporting and market-message validation when applicable |

For each generated control, capture **internal document revision + section + effective date + applicable products + jurisdiction + owner**. Classify the source as *authoritative*, *organization policy*, *derived from code*, or *profiling hypothesis*. A pattern from historical data is not evidence of a legal or contractual obligation.

## 5. Vendor landscape and documentary evidence

These research notes record published capabilities and the gaps identified for evaluation. The product requirements and release criteria appear in section 12.

| Vendor / product | Category | Publicly documented relevant capability | Primary gap to prove in POC |
| --- | --- | --- | --- |
| Gresham Control Studio | Capital-markets reconciliation | Natural-language control configuration; suggested matching keys; multi-way deterministic recon. | AI-assisted configuration; no evidence of automatic complete policy-to-financial-control discovery. |
| Xceptor Reconciliations | Post-trade automation | AI Rule Builder, sample-data suggestions, rule testing; 1:N, N:N matching; exceptions. | Availability of specific AI tooling may vary by deployment/SaaS SKU. |
| Duco | Post-trade reconciliation | Rules-first matching, tolerances, multi-pass, exception workflows, AI-agent setup and triage. | Published matching capabilities are stronger evidence than general policy discovery. |
| Smartstream Smart Reconciliations | Full trade lifecycle control | Trade-event linking, economic/cash/settlement validation, front-to-back recon, exception trace. | Broad trade lifecycle platform; avoid assuming all product-specific semantics are reusable. |
| Ataccama ONE | Enterprise data quality | Profiling, AI rule suggestions, central rule library, monitored evaluations and lineage. | AI-generated rule path has stated conditions/parameter limitations. |
| Informatica IDMC / CLAIRE | Enterprise governed data quality | Natural-language rule specification, rule extraction from descriptions, catalog-based reuse. | Some suggestions depend on prior business terms and rule templates. |
| Acceldata ADOC/ADM | Data observability and execution | SQL/Spark/pushdown execution, policies, incremental runs, scheduling, alerts, thresholds. | Specialist trading lifecycle semantics not established. |
| Collibra DQ & Observability | Governance-linked data quality | AI rule suggestions using column metadata and profiling; pushdown checks. | Current workflow states AI does not read raw rows; constraints depend on edition. |
| Monte Carlo | Data and AI observability | Profiling, monitor suggestions, freshness, volume, schema and lineage/RCA. | Not a native derivatives rule-standard inventory. |
| Anomalo | Statistical anomaly and agentic DQ | Unsupervised profiling, natural language rule agent, proactive insights. | Statistical shifts should not be promoted as mandatory business rules. |
| Soda | Data testing and observability | Quality tests, data contracts, anomaly monitoring and CI workflow. | Primarily explicit testing and monitoring, not financial rule discovery. |
| NeoXam DataHub / MRDM | Financial reference/market data | Prebuilt financial domains, reference-data golden copies, bitemporal rules and exception workflows. | Reference/market data specialty rather than trade lifecycle controls. |
| GoldenSource | Reference and market data mastering | Validated price/curve surfaces and financial reference data golden copies. | Strong domain-specific reference controls; not necessarily trade-event execution. |
| Datamatics KAiData | Data foundation accelerator | Schema discovery, mapping, lineage, anomalous/freshness monitoring and DQ rule generation. | Accelerator packaging; end-to-end rule engine not clearly established. |
| Datamatics KAiBRE + KAiKM | Legacy code rules + semantic layer | Extract existing business rules from code; ingest dictionaries and API contracts into graph context. | Code-extracted logic may be outdated and must be validated against policy. |
| DTCC Trade Reporting Analytics | Post-reporting oversight | 300+ insights; post-reporting completeness, validity, timing, peer comparisons. | Regulatory reporting oversight; not a general DQ rule engine. |
| Great Expectations / GX | Validation framework | Expectation-based deterministic checks and validation reporting. | A developer framework, not a domain-aware complete DQ solution. |
| OpenMetadata / DataHub | Open metadata and data quality ecosystems | Catalog, lineage, metadata and data quality / assertions integration. | Requires additional execution, AI and governance integration. |

## 6. Reference architecture for a financial-grade DQ platform

*For the implementation-level contracts and non-negotiable replay semantics, see sections 7–12. This section presents the earlier conceptual overview.*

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


### Metrics and definitions

- **Discovery precision:** approved correct candidates ÷ all evaluated AI candidates (explicitly define treatment of duplicates/partials).
- **Discovery recall:** required gold-standard controls correctly identified ÷ all required controls in the test catalog.
- **Defect recall:** known bad cases detected ÷ all applicable labeled bad cases (exclude N/A and missing-evidence cases from the denominator, but report their counts).
- **False positive rate:** valid applicable records incorrectly failed ÷ valid applicable records.
- **Engineering efficiency:** reviewer + authoring + testing hours for equivalent verified rule coverage, relative to baseline.
- **Operational metrics:** rows/second at target volume, latency by workflow, retry/replay success, cost per run, number of unresolved breaks, and audit completeness.


The trade workflow below uses cash-equity fills, corrections, cancellations, and redeliveries. Position snapshots and FX forward bookings use the same authoring, approval, evaluation, and evidence components with their own dataset contracts. Section 12 defines the release sequence and acceptance evidence for all three. The booking and repair diagrams describe the target operating workflow. P0 proves the assessment and replay with read-only inputs, P1 adds managed cases and routing, and P2 adds embedded transaction gating.

## 7. Rule authoring workflow

**Reuse an approved rule when it answers the request. Create a candidate when the request exposes a gap.** P0 supports a structured request and candidates extracted from internal policy. P1 adds free-form requests that draft a rule and test proposal. The authoring workspace shows the user's intent, the source of the rule, its applicability, its executable definition, test evidence, and the version that would take effect.

```mermaid
flowchart TD
    Q["Request or changed internal policy"] --> M["Resolve scope and field meanings"]
    M --> K{"Approved rule covers the intent?"}
    K -->|Yes| P["Preview applicable rules and run the saved plan"]
    K -->|Unclear| C["Ask owner for the missing business fact"]
    C --> M
    K -->|No| D["Draft or revise a typed rule"]
    D --> V["Compile and validate bindings and units"]
    V -->|Diagnostics| D
    V -->|Valid| T["Run labeled fixtures and historical comparison"]
    T -->|Revise| D
    T -->|Evidence ready| R{"Owner review"}
    R -->|Return with reasons| D
    R -->|Reject| J["Archive decision and evidence"]
    R -->|Approve| A["Register immutable version and effective deployment"]
    A --> P
```

| Stage | User and system behavior | Evidence required to advance |
|---|---|---|
| Capture intent | Record feed, business date, event types, requested check, and consumer. “Check the amount” may mean recomputing gross before booking or comparing an actual posting after booking. Present that choice if context cannot resolve it. | Confirmed interpretation and outstanding questions. Independent checks may proceed while an ambiguity is resolved. |
| Find and map | Search the catalog for approved definitions. Use the registered meaning of each row, key scope, units, and effective mappings. AI may propose a field binding from internal documentation. The feed steward resolves competing meanings such as gross versus net. | Applicable rule versions, reused mappings, and reasons for exclusions or missing coverage. Preserve an applicable check whose reference feed is late. |
| Draft | Author manually, clone a rule, or ask AI for a candidate grounded in an internal contract or recorded owner decision. Show the source revision and clause beside the proposed condition, assumptions, exceptions, and example trades. | Versioned candidate with an accountable owner. A pattern inferred from a sample can enter observation as a hypothesis. |
| Validate and test | Type-check operators, operands, units, join cardinality, event scope, and parameter sources. Run owner-labeled fixtures, then compare candidate and current behavior on a pinned historical population. Show newly flagged trades, newly released trades, and impact by currency. | Compiler diagnostics resolved, fixture outcomes recorded, and historical impact available for review. For a first deployment the comparison baseline is the existing operating decision or independently labeled sample. |
| Approve and activate | Domain owner confirms meaning and exceptions. Consumer owner confirms warning or hold behavior. Apply the configured approval roles. Store the effective interval, scope, exact version, and fallback version. Prevent overlapping active revisions for the same binding. | Approved definition, test evidence, deployment record, and effective time. Observation runs produce findings for review while publication continues under the active policy. |
| Maintain | A changed field, contract clause, calendar, operator, or policy opens an impact review for dependent rules. Show affected feeds, versions, and consumers. Publish a revised version through the same workflow, or retire the deployment with a reason. | Dependency history, review decision, effective-dated successor or rollback, and retained replay inputs. A broken active binding produces a visible coverage gap. |

### Worked rule from request to finding

A desk asks to “flag cash-equity fills whose gross amount is wrong before booking.” The planner proposes **T09**, confirms that the amount is gross consideration, and binds it to an approved per-share price and share quantity. If the desk means the actual booked amount, the planner selects **T10**, which requires booking evidence. This distinction changes both the fields used and when a finding can be raised.

The following authoring record illustrates a single desk’s contract. Its parameters are examples for review.

```yaml
rule: T09
revision: 1
owner: Trade Operations
authority: {record: EQ_EXEC_CONTRACT, revision: 3, clause: gross_consideration}
applies_to: {product: cash_equity, event: new_fill, currency: USD, amount_sign: unsigned}
bindings: {quantity: shares, price: USD_per_share, reported_gross: USD}
required_inputs: [quantity, price, reported_gross]
expected: round_decimal(quantity * price, 2, HALF_UP)
condition_to_pass: abs(reported_gross - expected) <= 0.01
missing_operand: INDETERMINATE
related_completeness_control: T03
on_failure: {severity: blocking, unit: execution, consumer: booking}
```

At 100 shares and USD 25.40 per share, the expected gross is USD 2,540.00. Reported gross of USD 2,539.99 passes the illustrative tolerance. USD 2,539.98 fails. USD 2,450.00 yields a USD 90.00 shortfall. A missing price leaves T09 indeterminate and triggers T03 where price is mandatory. A cancellation falls outside this version’s scope. These fixtures belong to the approved rule so a reviewer can check the boundary as well as the business example.

## 8. Product architecture

The diagram shows logical components and the records they exchange. Components can share an application and storage infrastructure in the first release. Keep authoring, evaluation, and authorized repair as distinct operations because each has different permissions and side effects.

```mermaid
flowchart TB
    subgraph Design["Rule design and governance"]
        UI["Authoring workspace"] --> AI["Optional AI proposal service"]
        AI -->|Candidate| UI
        UI --> TEST["Compiler and test workbench"]
        TEST -->|Reviewed version| REG["Rule registry and deployments"]
        CAT["Domain catalog and internal policies"] --> UI
        CAT --> TEST
    end
    subgraph Runtime["Trade assessment"]
        IN["Feed intake and profiling"] --> SNAP["Versioned snapshots and completeness checkpoints"]
        SNAP --> PLAN["Scope and dependency planner"]
        REG --> PLAN
        CAT --> PLAN
        PLAN -->|Frozen manifest| EXEC["Deterministic validation engine"]
        SNAP --> EXEC
        EXEC -->|Rule outcomes| GATE["Consumer release decision"]
    end
    subgraph Operations["Issue handling and verification"]
        GATE -->|Eligible publication| BOOK["Booking adapter"]
        EXEC --> EVID["Evidence and findings"]
        GATE --> EVID
        EVID --> CASE["Operations work queue"]
        CASE --> FIX["Authorized repair and replay"]
        FIX -->|Corrected input or mapping version| PLAN
        BOOK -->|Acknowledgement or posting| IN
    end
    IN -->|Schema and profile revisions| CAT
```

### Component responsibilities and observable behavior

| Component | Functions and outputs | Expected behavior when something changes or fails |
|---|---|---|
| Feed intake and snapshot store | Register source, owner, row meaning, identifier scope, expected partitions, timezone, and delivery schedule. Accept batch files or events. Preserve raw data, schema fingerprint, receipt time, manifest, and immutable snapshot identity. | Retry deliveries safely. Check expected arrivals with a timer even when zero rows arrive. Distinguish a confirmed zero-activity day from an absent partition. |
| Profiler and domain catalog | Measure counts, nulls, uniqueness, value distributions, and relationship coverage for a defined population. Store sample method and versions. Maintain canonical terms, units, allowed event types, field bindings, and internal policy clauses. | Surface drift and ambiguous field mappings for review. Track whether a value constraint comes from a profile, a contract, or an owner decision. |
| Authoring workspace and AI proposal service | Accept plain language or structured input, retrieve relevant internal definitions, propose rules and counterexamples, and show sources and unresolved assumptions. Offer reuse, edit, compare, reject, and submit actions. | A user can select existing rules and author typed rules when AI is unavailable. AI receives permitted context and can save drafts. Activation, financial corrections, holds, and release use separate authorized operations. |
| Compiler and test workbench | Resolve physical fields, validate typed expressions, and build plans for row checks, grouped comparisons, effective-date lookups, lifecycle checks, and reconciliation. Preview the affected population and results. | Return a field- or operator-level diagnostic for invalid drafts. Preserve the prior active rule if compilation, fixture tests, or activation fails. |
| Rule registry and impact analysis | Store immutable approved definitions, effective deployments, authority, test evidence, owners, and dependencies. Index which controls use each mapping, source clause, and reference dataset. | List potentially affected rules when a dependency changes. Track active deployment and operational health separately. Historical results retain their original definitions. |
| Scope and dependency planner | Resolve an on-demand request or a scheduled consumer policy. Select applicable versions, check completeness through the relevant time, and freeze the execution manifest. Schedule reevaluation on arrivals and deadlines. | Show pending dependencies, blocked bindings, excluded scopes, and unsupported requests. A focused report cannot narrow the booking policy’s required controls. |
| Validation engine | Evaluate approved plans over snapshots. Use decimal arithmetic, effective-dated lookups, event-time ordering, scoped keys, and declared reconciliation cardinality. Emit rule-level and record-level outcomes with operands and evidence pointers. | Persist an execution error on a failed operation. Retry with the same logical run identity. A failed worker cannot turn an unprocessed partition into a clean assessment. |
| Release service and booking adapter | Apply the consumer’s mandatory set, severity, hold unit, and exceptions. Publish eligible executions using a durable operation ID. Record the version sent and the resulting acknowledgement or booking reference. | Hold the affected unit while a mandatory control is unresolved. If an acknowledgement times out, look up or reconcile the existing operation before retrying. Post-booking reconciliation is eligible after publication. |
| Evidence store and operations queue | Keep findings and original observations immutable. Group linked occurrences into actionable cases. Show business impact, owner, cutoff, first and latest occurrence, affected consumer, and next action. | One late reference feed produces one dependency case linked to waiting trades. Escalation follows the owner and cutoff policy. A reopened case retains its earlier repair evidence. |
| Repair and replay service | Preview a proposed repair, verify source evidence and actor authority, append the correction or new derived version, and replay dependent records. Collect downstream verification where the affected data has been published. | Recheck the target version before apply. A conflicting update returns the case for review. Interrupted repairs resume from a recorded checkpoint under the same repair ID. |
| Access, audit, and service monitoring | Scope reads, drafts, approvals, releases, repairs, and overrides by role, desk, and dataset. Record access to sensitive evidence and lifecycle decisions. Monitor freshness, queue age, processing latency, failed jobs, and cutoff risk. | Restrict evidence views to authorized records. Report degraded dependencies with their last successful checkpoint. Operational dashboards expose outstanding coverage and unreconciled publications. |

## 9. Trade controls and early detection

Run a check at the earliest point where its prerequisites can establish the result. The feed owner sets key scope, time windows, units, and tolerances. The consumer owner defines the publication unit and which rules block it.

| Control | First reliable evaluation and business expectation | Action when evidence fails |
|---|---|---|
| T01 · Delivery completeness | At a scheduled deadline, compare expected partitions with receipts and the business calendar. On receipt, compare manifest totals or checksums where supplied. | Open a feed incident. Ingestion operations retrieves or replaces the delivery. A completeness-dependent partition stays held. |
| T02 · Schema compatibility | At parse time, compare required columns and types with the approved feed binding. | Preserve raw input. Route a broken binding to the feed owner for source correction or a tested mapping revision and replay. |
| T03 · Required trade terms | At parse time, check fields required for the event type. For an in-scope new fill these may include execution ID, instrument, side, quantity, price, and execution time. Apply approved precision and range rules. | Show the missing or invalid term. Trade operations checks the authoritative execution record. Engineering handles transformation defects visible between raw and parsed data. |
| T04 · Duplicate or conflicting execution | At receipt, compare scoped event identity and normalized economic fields across deliveries. Partial fills can share an order ID. | Record an identical redelivery once economically. Hold conflicting versions under the same key for source-owner investigation. |
| T05 · Correction and cancellation integrity | On arrival, resolve the predecessor and validate the permitted transition. Allow the configured lateness window. Confirm history is complete before declaring an unresolved predecessor defective. | Hold the affected chain. Request missing history or repair the reference. Rebuild the effective execution from the retained events. |
| T06 · Time and business date | On receipt validate format and timezone. With the relevant venue calendar available, check session-date assignment and configured clock skew. | Preserve original and converted values. Route a systematic conversion issue to engineering, or request clarification of an ambiguous source time. |
| T07 · Reference integrity | At enrichment, resolve instrument and account identifiers as of execution time. Each required reference must have the approved match cardinality. | A delayed master creates a dependency incident. On complete reference data, route zero or ambiguous matches to the reference steward and re-enrich after repair. |
| T08 · Order and fill consistency | When order history is complete through the event time, link required fills to the effective order and compare quantities in common units. Include amendments, cancellations, partial fills, and configured overfill tolerance. | Route unexplained links or quantity breaks to trading operations. Exclude explicitly authorized off-order flows by scope. |
| T09 · Gross consideration | As soon as the approved price, quantity, gross amount, and pricing conventions are available, calculate the expected amount and compare in the same currency. | Show both amounts, variance, applied tolerance, and affected execution. Trade operations determines the incorrect field from authoritative evidence. |
| T10 · Booking reconciliation | After the booking deadline and both completeness checkpoints, compare effective executions with postings at the agreed grain. Detect missing, extra, and mismatched postings using the configured keys and currency. | Booking operations corrects the affected side, rechecks totals and identities, and records the posting evidence. An unmatched posting opens a case even if there is no corresponding execution row. |

### Runtime decisions and replay

```mermaid
sequenceDiagram
    participant I as Intake
    participant P as Planner
    participant E as Validation engine
    participant G as Release service
    participant B as Booking
    I->>P: Snapshot available or cutoff reached
    P->>E: Manifest with applicable controls and dependency state
    E->>G: Pre-booking verdicts and evidence
    alt Blocking defect or unresolved mandatory check
        G->>G: Hold scoped unit and surface case or dependency
    else All required gates satisfied or exception authorized
        G->>B: Publish with durable operation ID
        B-->>I: Acknowledgement and posting evidence
        I->>P: Booking cutoff and complete snapshots
        P->>E: Run T10 over executions and postings
        E-->>G: Reconciliation result and evidence
    end
```

Each evaluation returns **PASS**, **FAIL**, **NOT_APPLICABLE**, **PENDING**, **INDETERMINATE**, or **ERROR**. Pending means an expected dependency can still arrive. Indeterminate means the evidence cannot establish a verdict. Error identifies a processing failure. Record attempt status separately. A technically successful batch may contain business failures, and an empty eligible population has a zero denominator. Present pass rate as passes divided by completed pass-or-fail evaluations, alongside counts for every other state and expected versus received coverage.

For reproducibility, the run manifest pins rule and deployment versions, input partitions and snapshots, bindings, calendar and reference versions, evaluation cutoff, operator and engine versions, and consumer policy. A replay of the same manifest must return the same canonical findings. A repair creates a new manifest linked to the original, making the change in outcome inspectable.

## 10. Issue resolution and verified closure

**The evidence that detects a discrepancy can be insufficient to choose the correct replacement value.** A USD 90 discrepancy identifies the affected fill. An authoritative execution record establishes whether price, quantity, or the reported gross must change.

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Investigating
    Investigating --> AwaitingEvidence
    AwaitingEvidence --> Investigating
    Investigating --> RepairProposed
    RepairProposed --> Investigating: Rejected or stale target
    RepairProposed --> Applied: Authorized change
    Applied --> Verifying: Replay affected scope
    Verifying --> Investigating: Failed verification
    Verifying --> Closed: Controls pass and delivery verified
    Investigating --> ExceptionActive: Authorized expiry and scope
    ExceptionActive --> Investigating: Expired or withdrawn
    Closed --> Investigating: New contrary evidence
```

1. **Detect and contain.** Record the original values, source event, control version, scope, and consumer impact. Assign an owner. A late defect on a published trade identifies the downstream version that needs adjustment.
2. **Investigate and preview.** Classify the cause as source data, transformation, reference data, timing, booking, or rule definition. Preview the exact change, affected trades, downstream consumers, and expected totals. Where a missing feed is the cause, recovery may simply require arrival and replay.
3. **Authorize and apply.** Accept pre-authorized deterministic normalization under the configured policy. For an economic amendment, capture the authoritative source and required approval. Preserve the original, append the correction or issue a new mapping version, and bind the repair to the target version.
4. **Verify and close.** Recheck the failed rule and every mandatory control affected by the change. Release eligible records. For a previously published trade, verify the downstream correction through acknowledgement or reconciliation according to consumer policy. Keep failed verification open. Record exceptions with their authorizer, scope, expiry, and business reason. Report verified repairs and exceptions separately.
5. **Handle a rule defect.** Capture a valid trade that the active rule misclassified. Return the rule to the authoring workbench as a new draft. On approval, identify the historical cases affected by the change, rerun them, and link the new decisions to the prior evidence.

## 11. Product acceptance

| Pilot exercise | Observable outcome |
|---|---|
| Author T09 from an internal clause, with competing gross and net field candidates. | The author sees the ambiguity, confirms the binding, and reviews positive, negative, tolerance-boundary, and missing-price fixtures. Only the reviewed version can affect booking. |
| Request duplicate checks alone while a mandatory price check fails. | The report explains T04 selection. The release decision still holds the fill under the mandatory policy and identifies the failing rule. |
| Replay two partial fills and repeat one message with identical economics. | Two effective fills reach booking. Each delivery remains traceable. Reuse of the event key with changed economics raises a conflict. |
| Send a correction before its predecessor and delay the instrument master. | Pending checks resume on dependency arrival. Only a confirmed missing predecessor or unresolved reference becomes a trade defect. |
| Repair the USD 90 discrepancy using an execution confirmation. | Before-and-after values, authority, owner, repair ID, new run, and reconciled posting form one case history. A concurrent change is detected before apply. |
| Restart a worker or lose a booking acknowledgement. | The attempt history shows recovery. Replay reproduces the same findings, and booking contains one logical posting per publication operation. |
| Rename a bound column or supersede an authority clause. | The impact view identifies dependent rules, owners, and feeds. Incompatible runs expose lost coverage. Revised behavior enters service only through versioned activation. |
| Disable AI assistance during a scheduled run. | Structured authoring, approved controls, release decisions, and replay remain operational. The workspace indicates which drafting assistance is unavailable. |

**Pilot measures.** Compare AI-assisted rule selection with the catalog-only baseline on owner-labeled requests. Track missed controls, irrelevant suggestions, and authoring time including review. Measure detection delay from eligibility, confirmed defects found before publication, pending and indeterminate evaluations, and time to verified repair. Assess replay by exact canonical finding equality on identical manifests. The desk and booking owner set service targets from representative volumes and cutoffs before production rollout.

## 12. MVP requirements and delivery sequence

**P0 delivers the first usable workflow.** A reviewer can register each dataset, draft or reuse a control, test and approve it, and inspect reproducible results. **P1 expands pilot operations** with managed cases, alerts, richer matching, and reference-data configuration. **P2 extends the platform** to more complex products, analytics, and enterprise deployment. S, M, and L indicate relative delivery effort. Dependencies identify prerequisite features. Access controls apply from the first source connection.

### Dataset contracts and acceptance examples

| Dataset | Row meaning and required context | P0 demonstration and expected result |
|---|---|---|
| Trade | One execution event under a source, booking entity, and identifier namespace. Bind event type, execution and order keys, predecessor, event time, instrument, quantity, price, currency, and business date as applicable. | Two partial fills share an order and have distinct execution keys. Redelivering one leaves two effective fills. A changed price under the same event identity raises a conflict. Show the affected event, rule version, and both observations. |
| Position | One balance for a declared book, instrument, position basis, and as-of cutoff. Include account, currency, lot, and unit wherever they distinguish rows. Define sign conventions, completeness, and whether absent zero-balance rows are allowed. | On a signed net-share feed, −30 shares can pass. Two rows at the same full key and cutoff violate uniqueness. The same key at two successive cutoffs is valid. With two complete snapshots at the same cutoff and basis, 120 versus 115 shares produces a five-share break. An unavailable comparison snapshot yields PENDING while still due. |
| FX Forward | One booked version of an outright forward in the starter feed. Bind trade reference, version, entity, counterparty, buy and sell currencies and amounts, quote direction, trade and value dates, and lifecycle state. Normalize both sources to the booking entity's perspective. | A booking buys EUR 100,000 and sells USD 110,000 at USD 1.10 per EUR. A confirmation that agrees after normalization passes. USD 111,000 on the confirmed sell leg gives a USD 1,000 difference. An absent confirmation waits until due and becomes a missing-side break once both feeds are complete. |

FX forwards are also trades. The planner applies common trade controls only where the registered grain and event semantics match, then selects FX-specific controls. An event-key check cannot be reused as a position balance-key check without a new binding.

### P0 implementation steps

| Step | Build | Evidence that the step is complete |
|---|---|---|
| 1. Register and profile | F-001–F-005, F-025 | Ingest a read-only table and file inputs, pin snapshots for all three datasets, and reproduce their profiles. A candidate key remains reviewable. |
| 2. Establish meaning and authority | F-006–F-011 | Bind the three row definitions and units. Trace a financial candidate to an internal clause. Distinguish an observed pattern from an approved obligation. |
| 3. Author, test, and approve | F-012–F-016 | For each dataset, edit a typed rule, inspect its plan, run valid, invalid, and boundary fixtures, capture review, and activate the exact tested revision. |
| 4. Run the controls | F-017–F-022 | Execute event integrity, position grain and balance checks, and two-leg FX economics. Use the same exact-key comparison engine with dataset-specific keys. Demonstrate both scheduled and on-demand runs. |
| 5. Investigate and verify | F-023–F-025 | Trace a break to its operands and evidence, ingest an owner-corrected snapshot, and compare the new result with the original. Replay the original manifest and recover the original findings. |

For P0, demonstrate a dependency-aware assessment with pinned reference and calendar inputs. P1 supplies configurable lookup and calendar management, tolerance-based matching, and case lifecycle actions. The trade controls in section 9 describe expected business behavior across releases. A rule's own arithmetic tolerance, such as T09, is distinct from P1 matching tolerances used to reconcile two sources.

### P0 · First release (25 features)

| Rank / ID | Workstream | Feature | Acceptance criterion | Size | Dependencies |
|---|---|---|---|---|---|
| 1 / `F-001` | Connectivity | Read-only PostgreSQL connection | Connect to a selected schema with read-only credentials held in the secret store. Profile a test table and verify that the connection cannot mutate it. | M | — |
| 2 / `F-002` | Connectivity | CSV / Parquet ingestion | Preview schema and parse results for CSV and Parquet. Preserve file identity and checksum for trade, position, and FX forward imports. | S | — |
| 3 / `F-003` | Connectivity | Source registry & dataset snapshots | Retain source ID, schema version, row count, snapshot ID, receipt time, and effective cutoff. A position restatement creates a new snapshot. | M | F-001, F-002 |
| 4 / `F-004` | Profiling | Schema and column profiling | Report types, null percentage, distinct count, compatible min/max, and common values against a pinned population. Display the population count. | M | F-001, F-002 |
| 5 / `F-005` | Profiling | Key and duplicate candidate detection | Suggest single or composite keys with collision examples. Show how adding position basis or execution-event scope affects duplicates. Steward confirms the key. | M | F-004 |
| 6 / `F-006` | Semantics | Financial-field semantic tagging | Suggest field meanings and units, including executed quantity, signed position, and buy/sell leg. Show evidence and persist the steward’s override as a versioned mapping. | M | F-004 |
| 7 / `F-007` | Semantics | Trade, Position, and FX Forward starter schemas | Register executable starter contracts for trade events, position snapshots, and FX forwards using the row definitions above. Declare identifier scope, units, sign and time conventions, and required fields per dataset. | M | F-006 |
| 8 / `F-008` | Knowledge | Policy and data-dictionary ingestion | Index authorized PDF, text, and Markdown policy or dictionary extracts. Retain exact evidence span, document version, section or page, and effective date. | M | F-003 |
| 9 / `F-009` | AI discovery | Profile-based candidate checks | Propose requiredness, enum, uniqueness, and range checks from profiles. Label them as hypotheses with population and examples. A negative position alone cannot establish a violation. | M | F-004, F-006 |
| 10 / `F-010` | AI discovery | Document-grounded business rule extraction | Extract a candidate business condition with a document ID, revision, section, and quoted span. Show applicability and the proposed exception beside it. | L | F-008, F-006 |
| 11 / `F-011` | AI discovery | Confidence, assumption and conflict disclosure | Show confidence and its basis, conflicting clauses, assumed units, and unresolved mappings. Flag a missing FX quote convention for owner review. | M | F-009, F-010 |
| 12 / `F-012` | Rule authoring | Typed rule definition and applicability | Store dataset, grain, product or event scope, effective dates, typed predicate, bindings, and authority. Reject an incompatible unit comparison during compilation. | L | F-006, F-010 |
| 13 / `F-013` | Rule authoring | Rule authoring and correction UI | Let authors edit fields, operators, parameters, and scope. Show generated SQL or the comparison plan and preview affected records before approval. | M | F-012 |
| 14 / `F-014` | Rule authoring | Rule sandbox and synthetic test cases | Run independently labeled passing, failing, out-of-scope, missing-input, and boundary cases. Display actual and expected outcomes by dataset. | M | F-012 |
| 15 / `F-015` | Governance | Versioned reusable rule registry | Retain immutable approved versions, source references, owners, status, tags, and scoped bindings. Show which checks can be reused for an FX trade. | M | F-012 |
| 16 / `F-016` | Governance | Human review and approval gate | Log proposed, reviewed, tested, approved, active, and retired transitions. Return rejected changes for revision and retain actor, time, and tested definition. | M | F-014, F-015 |
| 17 / `F-017` | Execution | Deterministic SQL validation adapter | Run typed rules against read-only snapshots. Identical rules, bindings, inputs, reference versions, cutoff, and engine semantics reproduce canonical outcomes and hash. | L | F-012, F-016 |
| 18 / `F-018` | Execution | Structural and cross-field check library | Support requiredness, enum, uniqueness, type, range, referential, conditional, and cross-field checks. Demonstrate execution keys and cutoff-scoped position keys separately. | M | F-017 |
| 19 / `F-019` | Financial rules | FX forward economics checks | Validate both FX legs, currencies, counterparty, rate direction, amount magnitudes where required, and value date against the approved calendar. Pin the calendar version. | L | F-007, F-018 |
| 20 / `F-020` | Financial rules | Minimal trade lifecycle integrity | Accept supported amendments and cancellations with valid links. Separate a redelivery from conflicting economics. An out-of-order predecessor waits until the completeness window closes. | L | F-007, F-017 |
| 21 / `F-021` | Reconciliation | Two-source exact-key reconciliation | Reconcile booking to confirmation by the agreed exact key, and position snapshots by full balance key at the same cutoff, basis, and units. Report missing, extra, ambiguous, and mismatched rows after completeness checks. | M | F-017, F-019 |
| 22 / `F-022` | Execution | On-demand and scheduled run | Run manually and on a schedule. Record run and attempt IDs, source cutoff, partition counts, technical status, and safe retry behavior. | M | F-017 |
| 23 / `F-023` | Results | Explicit result-state model | Expose PASS, FAIL, NOT_APPLICABLE, PENDING, INDETERMINATE, and ERROR by rule and record. Report run status, eligible denominators, and outstanding coverage separately. | S | F-017 |
| 24 / `F-024` | Results | Violation explorer with evidence | Filter findings by dataset, entity or book, cutoff, and rule. Show keys, expected and observed values, currency or units, both snapshot references for comparisons, and run time. | M | F-021, F-023 |
| 25 / `F-025` | Security | Least-privilege access and audit trail | Apply role-based access for administrators, authors, reviewers, and readers. Isolate credentials, encrypt stored and transmitted data, redact AI context, and audit access and approvals. | L | F-003, F-016 |

### P1 · Pilot expansion (21 features)

| Rank / ID | Workstream | Feature | Acceptance criterion | Size | Dependencies |
|---|---|---|---|---|---|
| 26 / `F-026` | Connectivity | Snowflake / Databricks connector | Provide read-only Snowflake and Databricks connectivity for pilot sources. Surface query pushdown, scanned scope, and cost diagnostics. | M | F-001 |
| 27 / `F-027` | Connectivity | REST / SFTP ingest and scheduled dataset refresh | Schedule REST or SFTP ingestion with source watermark, checksum, retry history, and manifests. Distinguish missing position files from declared zero activity. | M | F-003 |
| 28 / `F-028` | Semantics | Reference data joins and controlled vocabulary | Configure versioned, as-of lookups for instruments, accounts, entities, and currencies. Show missing and overlapping effective records separately. | M | F-006, F-012 |
| 29 / `F-029` | Semantics | Business-day calendar and settlement conventions | Configure currency and market calendars and shift conventions per FX contract. Replaying the same calendar revision reproduces the value-date decision. | M | F-019, F-028 |
| 30 / `F-030` | Knowledge | Existing rule and glossary import | Import existing rule and glossary inventories from CSV or JSON. Show duplicate rules, unmatched terms, and proposed mappings before promotion. | M | F-015 |
| 31 / `F-031` | AI discovery | Natural language to executable rule proposal | Translate free-form requests into a typed draft and test proposal. Clarify gross versus booked amount or trade-date versus settlement-date position when material. | L | F-012, F-014 |
| 32 / `F-032` | AI discovery | Similar/contradictory rule detection | Compare rules by scope, effective interval, units, and normalized predicate. Surface overlaps and conflicts for reviewer disposition. | M | F-015 |
| 33 / `F-033` | AI discovery | Automated test-case generation | Generate boundary, invalid, and valid-exception fixtures for reviewer labeling, including short positions and inverse quote conventions. | M | F-014 |
| 34 / `F-034` | Financial rules | Interest-rate swaps rule pack | Offer an optional swap-trade extension using existing trade and position contracts. Test payer/receiver, schedule, and cashflow checks against an approved desk policy. | L | F-012, F-029 |
| 35 / `F-035` | Financial rules | Expanded lifecycle event types | Extend trade and FX lifecycle coverage to agreed amendments, partial terminations, and other supported events. Show before/after state and associated position impact where mappings exist. | L | F-020 |
| 36 / `F-036` | Reconciliation | Tolerance-based match configuration | Configure comparison tolerances by field, unit or currency, and date convention. Record the precise reason a candidate matched or failed at the boundary. | M | F-021 |
| 37 / `F-037` | Reconciliation | One-to-many trade allocation reconciliation | Reconcile a parent execution or block with its allocations. Detect orphans and duplicates before comparing rolled-up quantities in common units. | L | F-021, F-036 |
| 38 / `F-038` | Reconciliation | Three-source trade-to-clearing-to-ledger comparison | Reconcile trade, clearing, and ledger sources at an aligned cutoff. Report missing, extra, and mismatched entries with source-pair evidence. | L | F-021 |
| 39 / `F-039` | Operations | Exception case management | Assign and comment on findings, preview repairs, record authorized action, replay, and close with evidence. Support reopening and time-limited waivers with distinct status. | M | F-024 |
| 40 / `F-040` | Operations | Alerts and routing | Route severity-based email or webhook alerts by desk, source, and cutoff. Deduplicate repeated occurrences while retaining all affected records. | S | F-022, F-039 |
| 41 / `F-041` | Observability | Quality trends and scorecards | Show trends by dataset, book, currency, and cutoff. Report eligible counts, pending coverage, and indeterminate or error outcomes beside pass rates. | M | F-023, F-024 |
| 42 / `F-042` | Observability | Freshness, volume and schema drift monitors | Compare schema, freshness, and volume with versioned baselines. Separate a late position close from an unexpectedly empty complete snapshot. | M | F-004, F-022 |
| 43 / `F-043` | Governance | Data lineage and impact links | Trace source and field revisions through rule, run, findings, and affected consumers. A renamed binding identifies the rules needing review. | M | F-003, F-015 |
| 44 / `F-044` | Governance | Rule export, import and promotion between environments | Export and import the typed rule, bindings, and fixtures. Require scoped approval and compare representative runs before environment promotion. | M | F-015, F-014 |
| 45 / `F-045` | Security | SSO and enterprise tenant policies | Support OIDC sign-in, tenant roles, dataset entitlements, and AI data-sharing policies. Enforce desk-scoped access in views and APIs. | M | F-025 |
| 46 / `F-046` | Developer platform | API for rule execution and result retrieval | Expose authenticated endpoints to list rules, start a run, inspect status, and export evidence within the caller’s dataset scope. | M | F-017, F-024 |

### P2 · Advanced capabilities (17 features)

| Rank / ID | Workstream | Feature | Acceptance criterion | Size | Dependencies |
|---|---|---|---|---|---|
| 47 / `F-047` | Reconciliation | Many-to-many netting and fuzzy matching | Support versioned netting groups and multi-pass matching. Publish match reasons, tie-breaking and ambiguity outcomes, and prevent reuse of a consumed leg. | L | F-037 |
| 48 / `F-048` | AI discovery | Legacy code business-rule mining | Extract draft controls from authorized legacy code with file, revision, and line ranges. Require a reviewer to establish intended business meaning. | L | F-010 |
| 49 / `F-049` | AI discovery | AI-assisted root cause investigation | Suggest causes using evidence across failed rules, upstream revisions, and cutoffs. Label hypotheses and expose the supporting records. | L | F-039, F-041 |
| 50 / `F-050` | AI discovery | Feedback-driven suggestions and evaluation | Version offline datasets of accepted, rejected, and missed controls. Track precision and recall separately for trade, position, and FX requests. | L | F-009, F-010 |
| 51 / `F-051` | Data observability | Statistical anomaly detection on multidimensional slices | Model anomalies by product, currency, feed, and event or snapshot type. Track reviewed false alerts. An anomaly opens a review observation. | L | F-042 |
| 52 / `F-052` | Financial rules | Equity derivatives instrument rules | Extend approved trade and position controls to equity derivatives, including option terms, exercise state, and position changes from supported events. | L | F-007, F-035 |
| 53 / `F-053` | Financial rules | Market data and valuation sanity controls | Check price and valuation freshness against approved source, as-of time, currency, and unit. Identify which positions or FX valuations use the affected inputs. | L | F-028 |
| 54 / `F-054` | Financial rules | Regulatory reporting packs | Add effective-dated reporting controls for applicable trades, including FX forwards where in scope. Record jurisdiction, policy revision, applicability, and reporting feedback. | L | F-035, F-043 |
| 55 / `F-055` | Connectivity | Streaming event ingestion and CDC | Ingest streams and change-data-capture events using precise source offsets, event identity, watermarks, and replay. Preserve late amendments. | L | F-020, F-022 |
| 56 / `F-056` | Operations | Automated remediation proposals | Propose repairs with evidence, affected positions or trades, and a preview. Apply authorized financial corrections via the governed repair path. | L | F-039 |
| 57 / `F-057` | Operations | Advanced workflow and SLA management | Configure aging, recurring-break grouping, cutoff-sensitive SLAs, and escalation. Preserve the case timeline after expiry or reassignment. | M | F-039 |
| 58 / `F-058` | Enterprise catalog | Catalog / enterprise business glossary integration | Synchronize dataset ownership and glossary references with the enterprise catalog. Surface conflicting ownership or field definitions for review. | M | F-043 |
| 59 / `F-059` | Enterprise catalog | Golden-copy reference data mastering | Master reference records using configured precedence and survivorship. Preserve business-effective and recorded times for historical replay. | L | F-028 |
| 60 / `F-060` | Enterprise platform | Full private deployment and BYO model routing | Allow private deployment with approved model routing, context restrictions, and configurable retention. Demonstrate deterministic operation with AI unavailable. | L | F-025, F-045 |
| 61 / `F-061` | Enterprise platform | Embedded validation API for transaction gating | Provide a low-latency policy endpoint for transaction gating. Specify behavior on unavailable controls or timeout per consumer and return the decision evidence. | L | F-046, F-023 |
| 62 / `F-062` | Analytics | Blast-radius analysis and operational business impact | Trace an execution or FX break to dependent positions, reports, and bookings. Quantify impact in compatible units and currencies using a documented method. | L | F-043 |
| 63 / `F-063` | Enterprise platform | Multi-workspace deployment, quotas and chargeback | Isolate workspaces and enforce per-tenant quotas. Verify workload isolation under concurrent runs and report attributable consumption. | L | F-025 |
