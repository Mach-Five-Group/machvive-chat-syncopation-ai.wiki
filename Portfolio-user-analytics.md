# Portfolio user analytics

**High-level design for Salesforce applications** · Team review draft · 16 December 2026

When someone removes a KPI card after giving a thumbs down, the team should be able to tell which card received the feedback, whether the application was offline and what changed next. Today’s Lit EventBus provides a common place to observe that sequence across applications.

> Pilot the shared observer on one customizable dashboard. Prove event accuracy, privacy controls and Salesforce capacity before expanding collection. Client-side A/B testing is optional and ships disabled.

### How the pieces fit together

| Stage | Responsibility |
|---|---|
| 01  Observe | A passive subscriber receives approved topics from each app’s Lit EventBus. Browser and feedback adapters contribute context. |
| 02  Prepare | The shared client maps topics to actions, enforces policy and pushes sanitized events into a dataLayer queue. |
| 03  Deliver | A background worker groups events, retries interrupted deliveries and removes acknowledged items. |
| 04  Store | An Apex service validates batches and writes normalized Salesforce Custom Objects. Scheduled jobs summarize and expire records. |
| 05  Use | Product teams compare adoption and friction. Authorized reviewers can reconstruct selected sessions in an isolated viewer. |

### One contract across applications

The platform team owns the event vocabulary, queue, transport interface and schema versions. Each app supplies a topic map, stable component keys and a Salesforce transport adapter compatible with its host. A shared package can run in multiple Salesforce organizations while keeping data in each originating org. Cross-org reporting would require a separate, approved export of comparable summaries.

### Reading guide

Pages 2–3 define instrumentation and context. Pages 4–5 cover delivery, storage and capacity. Pages 6–7 cover privacy and playback. Pages 8–9 describe optional experiments and reporting. Page 10 lists rollout criteria and decisions for review. Pages 11–17 contain the architecture and data model diagrams. Page 18 covers viewport timing and heat maps.

---

## 02 / Event capture and vocabulary

Subscribe once per app instance. Install the observer after policy loads, detach it on teardown and isolate its errors from application handlers. A missing policy disables collection. Applications remain usable through analytics outages.

### Map topics to completed actions

| Event family | Capture rule |
|---|---|
| component_show / component_hide | Record actual visibility transitions for exposure counts. For card_visible_time, use the viewport rules on page 18. |
| component_expand / component_collapse | Capture the previous and resulting state. Mark initial defaults and automated changes as system actions. |
| kpi_add / kpi_remove | Record the stable card key, dashboard and affected position after the change succeeds. |
| kpi_reorder / kpi_resize | Record one completed change, including old and new position or size. Ignore drag movement and unchanged drops. |
| filter_apply / filter_clear | Use approved filter keys. Exclude entered values and search text. |
| tab_select / navigation_change | Use registered view keys. Exclude URLs and record identifiers. |
| action_complete / action_error | Link the outcome to the initiating action. Record bounded error codes and duration. |

### Client integration

For example, an app adapter could map the topic dashboard.card.moved to this call. Positions are one-based. The client supplies identifiers, ordering and context centrally.

```javascript
analyticsDataLayer.push({
  event: "kpi_reorder", origin: "user",
  component: "kpi-card", componentKey: "revenue",
  fromPosition: 5, toPosition: 1, actionId: "a17"
});
```

Use one authoritative publisher per action. Deduplicate matching action ID, event name and component within the session. Preserve rapid deliberate toggles with distinct action IDs. Separate optimistic UI changes from confirmed outcomes and record rollbacks for replay.

> Treat every new topic as excluded until its fields, meaning, owner and privacy classification are registered. Never copy an entire bus message into analytics.

---

## 03 / Sessions, connectivity and sentiment

A session covers one app in one tab. Start a new random session on login, identity change or 30 minutes of inactivity. Rotate on a policy change and clear prior sentiment. Record start, resume and observed end events. Infer missing ends from last activity and flag them as estimates.

### Example of a queued interaction

```json
{
  "schemaVersion": 1, "eventId": "e47", "sessionId": "s72",
  "sequence": 47, "occurredAt": "2026-12-15T16:00:55Z",
  "elapsedMs": 55000, "app": "sales-dashboard",
  "appVersion": "3.4.1", "environment": "production",
  "view": "summary", "event": "kpi_remove", "origin": "user",
  "componentKey": "revenue", "fromPosition": 2,
  "network": "online", "visibility": "visible",
  "sentiment": "negative", "sentimentScope": "revenue",
  "sentimentAgeSeconds": 24
}
```

Identifiers are abbreviated here. Order events by session sequence, measure gaps with elapsed time and retain both UTC occurrence and server receipt times. Late delivery must preserve the original context.

### An illustrative session

| Elapsed | Observed event | Interpretation |
|---|---|---|
| 00:12 | Revenue expanded | User intentionally opens the card. |
| 00:19 | Browser offline | Queue transmission pauses. |
| 00:25 | Filter fails | Record the failed operation separately. |
| 00:31 | Thumbs down | Feedback applies to Revenue only. |
| 00:42 | Browser online | Attempt delivery and verify success. |
| 00:55 | Revenue removed | Link to the recent card feedback. |

Record online/offline, visibility, viewport category, connection failures and performance threshold crossings independently. Browser connectivity is a hint. A successful request confirms reachability at that moment.

For each vote, inspect the preceding 30 seconds and two minutes. Carry matching feedback forward for up to five minutes, until replaced or cleared. Preserve app, view and card scopes separately. A sequence suggests a question for investigation, never a causal conclusion.

---

## 04 / Queue and delivery

Keep the dataLayer behind a push interface. Validate and sanitize before persistence. Use a bounded memory buffer with IndexedDB where the Salesforce host and policy permit it. If storage fails, record the loss of durability and continue in memory.

### Pilot settings to validate under load

| Control | Starting value | Behavior |
|---|---|---|
| Batch | 20 events or 64 KB | Flush at the first limit. Reject a single oversized event. |
| Timer | 30 seconds | Flush pending items only. Add jitter across clients. |
| Local retention | 24 hours | Expire stale items and count losses. |
| Queue capacity | 1,000 events | Drop low-priority diagnostics first. Flag replay gaps. |
| Retry | 5 seconds to 5 minutes | Back off exponentially with jitter. Respect server delays. |
| Concurrency | One request per queue | Drain gradually after reconnect. Coordinate tabs if storage is shared. |

### Delivery contract

**Before sending.** Partition queues by org, application, principal and policy version. Recheck permissions before transmission. On logout, attempt an authorized flush, then purge remaining user data. Never send a prior user’s queue under a new identity.

**At ingestion.** Apex authenticates the caller, checks app access and policy, validates schema, ranges and batch limits, then bulk-writes accepted rows. Return per-event results. An identical retry receives a duplicate acknowledgement. A reused key with different content or ownership is rejected and counted.

**After sending.** Remove accepted and verified duplicate items. Count and discard permanent validation failures. Retry transient failures with the original IDs. Pause on lost authorization. On page hide, attempt a best-effort flush and keep unacknowledged items if policy allows.

> Batching controls request frequency. Sampling, local aggregation and retention control the number of Salesforce records. Each needs its own budget.

GA4 provides a precedent for grouping up to 20 events and deferring offline delivery. The remaining thresholds are design proposals for this portfolio.

---

## 05 / Salesforce records and capacity

### Proposed Custom Objects

| Object | Grain and relationships |
|---|---|
| Analytics_Application__c | One registered app with a unique key, product family and owner. |
| Analytics_Component__c | One component or snippet per app and stable key. Include type, category and replay support. |
| Analytics_Session__c | One session per unique session key. Link to app, version, environment, start, last activity, privacy mode and replay status. Restrict optional user linkage. |
| Analytics_Event__c | One accepted event per unique external event ID. Link to session and component. Store sequence, timing, origin, action, context and state changes. |
| Analytics_Checkpoint__c | One sanitized state snapshot per replay session and sequence. Include schema and renderer versions. |
| Analytics_Daily_Summary__c | One daily metric per approved dimension set. Store numerator, denominator, sampling policy and coverage. |

Use typed fields for visible milliseconds, interval counts, positions, sentiment scope and age, connectivity, view and other reporting dimensions. Reserve bounded, validated JSON for sparse extensions. Avoid a child row per property. Create parent records idempotently and update session totals asynchronously to reduce contention.

### Illustrative sizing

At 1,000 daily users, two sessions per user and 100 events per session, the system receives **200,000 events per day**. Full batches of 20 require at least 10,000 requests. Timers, retries and partial batches increase that figure.

Thirty days of full detail would retain six million event rows before sessions and checkpoints. A 5% sample of sessions averaging the same volume would retain about 300,000 event rows. Sampling replay alone leaves the core event count unchanged.

### Capacity decision

Measure org storage growth, peak requests, automation cost, CPU, DML usage and lock failures against available headroom. Recompute recent summary windows for late arrivals and reconcile counts before purging detail. Keep summaries idempotent by day and dimensions.

If limits are tight, preserve complete aggregate counters and sample whole detailed sessions. Evaluate Big Objects, Data 360 or an approved warehouse through the transport adapter if longer history is required.

---

## 06 / Privacy and administration

### Collection profiles

| Profile | Data available | Restrictions |
|---|---|---|
| Off | None | Skip subscription, buffering and transmission. |
| Aggregate only | Grouped usage, environment and feedback counts | No session history, persistent subject key or replay. |
| Pseudonymous | Ordered events linked by random session key | No explicit user lookup. Restrict access to underlying records. |
| Detailed | Authorized identity linkage and history | Require a defined purpose, restricted roles and audited access. |

> Treat anonymity as a property of the full data path. Salesforce audit fields, timestamps and small groups can reveal who acted even when the analytics record omits a User lookup.

For an anonymous view, combine counts across contributors through an approved aggregation boundary, suppress small groups and restrict drill-down. Review audit trails, transport logs and other linkages before claiming anonymous collection. Until then, label the view aggregate only.

### Policy and access

Use Analytics_Profile__mdt for application defaults and Analytics_Component_Policy__mdt for snippet and topic restrictions. Resolve portfolio, org, app, view, snippet and topic policies in order. Every level can narrow collection. Apply the same restrictions on the server. A global disable switch stops capture and clears disallowed queued items when clients receive the update. Expire cached policy while offline.

For the pilot, use pseudonymous capture only on reviewed KPI components. Keep customer details off and search activity aggregate only. Exclude free text, credentials, record values, raw URLs and exception traces from all event and checkpoint payloads.

Separate ingestion, aggregate reporting, replay and identity access. Explicitly enforce sharing, object and field permissions in Apex. Derive identity from the authenticated principal. Audit detailed reads and exports, and test deletion across queues, records and snapshots.

### Proposed retention for review

Keep selected replay material for 7–14 days, event detail for 14–30 days, session summaries for 90 days and daily aggregates for up to 24 months. Apply shorter approved limits first. Delete dependent records in the correct order and verify scheduled purges.

---

## 07 / Session playback

Reconstruct the interface from approved state changes. The viewer can show that a KPI moved, expanded or disappeared while substituting synthetic values for business data. It cannot establish exactly what the user saw if state changes were never published.

### Recording and reconstruction

| Step | Design |
|---|---|
| 01  Select | Sample eligible sessions at the start. Begin with 5% for replay after privacy approval. Keep sampling independent of sentiment. |
| 02  Snapshot | Capture component keys, layout order, expansion, visibility, safe filter choices and versioned defaults. Exclude restricted snippets. |
| 03  Record | Append ordered UI outcomes, environment changes and scoped feedback. Save periodic checkpoints at meaningful view changes. |
| 04  Extract | Authorize the request and assemble a sanitized bundle with a manifest, versions, checkpoints, events and explicit gaps. |
| 05  Restore | Load a compatible renderer and the nearest prior checkpoint. Apply subsequent state transitions in sequence on a dedicated replay bus. |
| 06  Verify | Compare reconstructed layout with the next checkpoint. Flag missing sequences, mismatches and unsupported versions. |

### Component contract

Components with private state provide three methods. exportState() returns allowlisted display state. restoreState(snapshot) initializes it. applyReplayEvent(event) updates it without invoking business commands. Capture asynchronous outcomes explicitly so playback does not depend on live responses.

### Reviewer experience

Show a timeline beside the dashboard with elapsed time, connectivity and feedback markers. Support play, pause, speed, step, skip inactivity and jumps to failures or votes. Seek backward by restoring an earlier checkpoint. Offer a comparison of starting and ending card order.

> Run the viewer without live credentials, writes, outbound integrations or analytics emission. Block network access to business services. Simulate environmental changes locally.

When an event is missing, visibly mark the uncertain interval. Resume from a verified checkpoint or show a timeline only. Track replay completeness separately from product metrics.

---

## 08 / Optional client-side A/B testing

The core observer works with no experiment service. Reserve optional experiment ID, version, variant and exposure reference fields in the event contract. Leave them absent when testing is disabled.

### From hypothesis to measurement

**Example hypothesis.** Opening Revenue by default increases detail selection without raising removal, negative feedback or load time. Assign eligible users equally to the existing collapsed view and the expanded view. Respect saved personal layouts and define eligibility before assignment.

| Stage | Implementation |
|---|---|
| Configure | Product owners set eligibility, dates, traffic share, variant weights, exclusion groups, metrics and stop rules. Approve predefined Lit properties only. |
| Assign | Hash experiment key, frozen version and approved unit key into 10,000 buckets. Use 0–4,999 for A and 5,000–9,999 for B at full allocation. |
| Render | Resolve before first paint where practical. If unavailable, use the default and record a fallback separately. Never override Salesforce permissions. |
| Expose | Emit experiment_exposure when the eligible card is visible in its assigned state. Deduplicate according to the metric definition. |
| Measure | Record experiment_assign separately. Link qualifying outcomes to experiment_conversion with a stable outcome ID. Preserve concurrent experiment references. |
| Replay | Store the applied configuration and renderer version in the snapshot. Restore the historical experience even after the test ends. |

### Assignment and storage

Choose a user for persistent experiences, an account for shared workflows, an approved browser key for returning visitors or a session for short tasks. Analyze at the randomized unit. Aggregate-only mode requires approved grouped counters and cannot support individual replay.

Optional Salesforce objects include Experiment__c, Experiment_Variant__c, Experiment_Assignment__c, Experiment_Exposure__c and Experiment_Result__c. Link variants to a frozen experiment version and exposures to the assignment and session when permitted.

Feature flags may reuse targeting for staged releases, holdouts and rollback. Keep release decisions distinct from randomized comparisons. An emergency stop restores the safe default.

---

## 09 / Reporting and interpretation

### Portfolio dashboards

| Audience | Measures and interpretation |
|---|---|
| Product owners | Sessions, active time, adoption by app version and repeat usage where identity policy allows. Separate production from test environments. |
| Dashboard designers | Card visibility heat maps, repeat views, deliberate expansion, removal, addition, promotion, demotion, restoration and time to first customization. |
| UX researchers | Feedback participation, positive share among votes, events preceding a negative vote and time to a later positive vote in the same scope. |
| Support teams | Failed actions, repeated toggles, offline intervals and incomplete workflows. Review permitted sessions filtered by component and context. |
| Platform operators | Accepted, rejected, duplicate and dropped events, queue depth, delivery latency, storage growth, replay gaps and sampling coverage. |

For a session-based removal rate, divide sessions with a deliberate removal by sessions where that card was available to remove. For additions, count sessions where the card was absent and offered. Compare reorder positions only within compatible layouts. Exclude system defaults and replay actions.

### Optional experiment readout

The following figures are synthetic. Assume one observation per eligible assigned user and complete follow-up. Count each outcome at most once per user within the predefined window.

| Outcome | A · Collapsed | B · Expanded | B minus A |
|---|---|---|---|
| Assigned users | 5,000 | 5,000 | 0 |
| Detail selection | 32.4% | 41.8% | +9.4 pp |
| Card removal | 8.2% | 12.6% | +4.4 pp |
| Negative vote | 4.1% | 6.3% | +2.2 pp |

Here, pp means percentage points. More users selected details, but more also removed the card or voted negatively. Review the guardrails before expanding the rollout. Inspect exposure and fallback rates by arm to diagnose delivery problems.

Before launch, define the primary metric, minimum detectable effect, required sample, duration, uncertainty intervals and stopping rule. Check allocation imbalance and missing outcomes. Use assigned groups for the primary comparison and exposed subsets for diagnostics. Treat replay findings as qualitative evidence.

---

## 10 / Pilot and decisions for review

### Delivery sequence and acceptance checks

| Owner and phase | Evidence required to proceed |
|---|---|
| Platform · Contract | Map one dashboard’s topics. Verify one event per completed change, zero for cancelled drops and correct ordering for repeated toggles. Confirm observer failure leaves the app usable. |
| Salesforce · Delivery | Test 19, 20 and 21 events, payload boundaries, timer expiry, mixed results, offline recovery and lost acknowledgements. A repeated batch creates zero duplicate rows. |
| Privacy · Access | Prove excluded data never enters storage. Test stale policy, account switching, unauthorized replay, deletion, emergency shutdown and server rejection of forged fields. |
| Product · Reporting | Reconcile known sessions with daily summaries, including late events. Verify viewport timing (page 18), card denominators and sentiment expiry. Measure capacity at projected peak traffic. |
| UX · Replay | Rebuild the expected card order and expansion states. Detect a missing event, seek backward and verify zero live business requests or analytics writes. |
| Optional · Experiments | Run identical variants first. Verify stable allocation, balanced groups, correct exposure counts, fallback behavior, historic playback and safe rollback. |

### Decisions before wider rollout

**Architecture.** Confirm which Salesforce hosts and orgs participate, whether their storage and authentication boundaries support the adapter, and who owns cross-org summaries.

**Governance.** Approve the profile per snippet, permitted identifiers, access roles, minimum reporting group size, retention periods and whether replay is justified.

**Operations.** Establish daily record and request budgets, acceptable event loss and maximum delivery delay. Use measured pilot results to choose detail sampling and storage. Enable experiments only after assigning a product owner and agreeing on success criteria.

### Technical references

[Google Analytics · About events](https://support.google.com/analytics/answer/9322688?hl=en) covers batching and offline handling.

[Salesforce · Apex DML limitations](https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/langcon-apex-dml-limitations.html) describes transaction constraints.

[Salesforce · Secure Apex Classes](https://developer.salesforce.com/docs/platform/lwc/guide/apex-security.html) covers access enforcement.

---

## 11 / Architecture overview

Each application hosts its own observer. The same event contract and control settings apply across the portfolio.

```mermaid
flowchart TD
    A["Application A"]
    B["Application B"]
    C["Application C"]
    P["Policy metadata"]
    D["Lit EventBus"]
    E["Viewport, network<br/>and sentiment"]
    F["Analytics observer"]
    G["Normalize and sanitize"]
    H["DataLayer and queue"]
    I["Batch and retry"]
    J["Apex ingestion"]
    K["Sessions"]
    L["Events"]
    M["Daily summaries"]
    R["Session playback"]
    S["Sentiment analysis"]
    T["Dashboards"]
    A --> D
    B --> D
    C --> D
    P --> F
    D --> F
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    J --> L
    L --> M
    K --> R
    L --> R
    L --> S
    L --> T
    M --> T
```

> Configuration flows into the observer. Only approved, sanitized events enter the queue. The application continues to work when delivery is unavailable.

---

## 12 / Queue and retry lifecycle

Every retry retains the original event ID. The server returns an outcome for each item so a partially accepted batch can be resolved safely.

```mermaid
flowchart TD
    A["EventBus"]
    B["DataLayer"]
    C["Filter and deduplicate"]
    E["IndexedDB queue"]
    D["Memory buffer"]
    F["Ready to flush?"]
    G["Wait for timer<br/>or reconnect"]
    H["Apex batch request"]
    I["Item outcome"]
    J["Retry with backoff"]
    K["Remove accepted<br/>or duplicate"]
    L["Reject and count"]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|No| G
    G --> E
    F -->|Yes| H
    H --> I
    I -->|Transient| J
    I -->|Accepted| K
    I -->|Invalid| L
    J --> E
```

> The return paths lead back to the same bounded queue. A storage failure switches the client to a memory buffer with reduced durability.

---

## 13 / Salesforce analytics model

Each connector runs from one parent to zero or more child records. Field lists show selected logical fields. Salesforce object names are shown in full.

```mermaid
erDiagram
    Analytics_Application__c {
        string App_Key
        string Owner
    }
    Analytics_Component__c {
        string Component_Key
        string Type
    }
    Analytics_Session__c {
        string Session_Key
        datetime Started_At
        datetime Last_Activity
        string App_Version
        string Privacy_Mode
        string Viewport
        lookup User
    }
    Analytics_Daily_Summary__c {
        date Summary_Date
        string Metric
        number Numerator
        number Denominator
    }
    Analytics_Event__c {
        string Event_Key
        number Sequence
        datetime Occurred_At
        number Elapsed_MS
        number Visible_MS
        number Interval_Count
        string Event_Name
        string Origin
        string Network_State
        string Sentiment
        number Sentiment_Age
        number From_Position
        number To_Position
    }
    Analytics_Checkpoint__c {
        number Sequence
        datetime Captured_At
        string Schema_Version
        string State_JSON
    }
    Analytics_Application__c ||--o{ Analytics_Component__c : defines
    Analytics_Application__c ||--o{ Analytics_Session__c : contains
    Analytics_Application__c ||--o{ Analytics_Daily_Summary__c : summarizes
    Analytics_Component__c ||--o{ Analytics_Event__c : identifies
    Analytics_Session__c ||--o{ Analytics_Event__c : records
    Analytics_Session__c ||--o{ Analytics_Checkpoint__c : preserves
```

> Component references apply to component events. Session-wide events can omit the component. Only authorized detailed sessions may carry a User lookup.

---

## 14 / Session playback architecture

An authorized reviewer selects a sanitized session bundle. The viewer reconstructs display state in an isolated instance using the recorded application version.

```mermaid
flowchart TD
    A["Select session"]
    B["Load metadata"]
    C["Load checkpoint"]
    D["Initialize isolated app"]
    E["Replay controller"]
    F["Timeline"]
    G["Replay EventBus"]
    H["Environment simulator"]
    I["Sentiment overlay"]
    J["Lit components"]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    E --> I
    G --> J
```

> The controller drives simulated time, environmental changes and sentiment markers. The replay bus has no connection to live business operations.

---

## 15 / Optional experiment architecture

The client can resolve an approved variant before rendering. The default experience remains available when experimentation is disabled or configuration cannot load.

```mermaid
flowchart TD
    A["Salesforce metadata"]
    B["Experiment manager"]
    C["Variant assignment"]
    D["Analytics policy"]
    E["Variant A · Control"]
    F["Variant B"]
    G["Variant C"]
    H["Lit components"]
    I["EventBus"]
    J["Environment"]
    K["Analytics observer"]
    L["Sentiment"]
    M["DataLayer and queue"]
    N["Salesforce records"]
    O["Experiment results"]
    P["Playback"]
    Q["Product analytics"]
    A --> B
    A --> D
    D --> K
    C --> K
    B --> C
    C --> E
    C --> F
    C --> G
    E --> H
    F --> H
    G --> H
    H --> I
    I --> K
    J --> K
    L --> K
    K --> M
    M --> N
    N --> O
    N --> P
    N --> Q
```

> The observer also receives the assignment reference and policy through the app context. Exposure is recorded only when the experience is presented.

---

## 16 / Optional experiment data model

Each line connects one parent to zero or more children. The assignment records allocation. The exposure records presentation. Session linkage is available only where policy permits.

```mermaid
erDiagram
    Experiment__c {
        string Experiment_Key
        string Version
        string Status
    }
    Experiment_Variant__c {
        string Variant_Key
        number Weight
    }
    Experiment_Assignment__c {
        string Assignment_Key
        string Unit_Type
    }
    Experiment_Result__c {
        string Metric
        number Numerator
        number Denominator
    }
    Experiment_Exposure__c {
        number Sequence
        datetime Occurred_At
    }
    Analytics_Session__c {
        string Session_Key
    }
    Analytics_Event__c {
        string Event_Key
        number Sequence
    }
    Experiment__c ||--o{ Experiment_Variant__c : defines
    Experiment__c ||--o{ Experiment_Assignment__c : allocates
    Experiment__c ||--o{ Experiment_Result__c : summarizes
    Experiment_Variant__c ||--o{ Experiment_Assignment__c : receives
    Experiment_Assignment__c ||--o{ Experiment_Exposure__c : produces
    Analytics_Session__c ||--o{ Experiment_Exposure__c : contains
    Analytics_Session__c ||--o{ Analytics_Event__c : records
```

> Associate outcomes with an exposure using the session, sequence and experiment version. Aggregate-only reporting uses grouped counters and omits individual histories.

---

## 17 / Portfolio capabilities

The shared framework gives application teams a consistent vocabulary and a common administration surface. Each capability answers a different product question.

```mermaid
flowchart TD
    A["Shared framework"]
    B["EventBus"]
    C["Analytics"]
    D["Sentiment"]
    E["Component messaging"]
    F["Behavioral metrics"]
    G["Experience feedback"]
    H["Salesforce data<br/>and administration"]
    I["Experiment results"]
    J["Session reconstruction"]
    K["Optional A<br/>B testing<br/>and feature flags"]
    L["Session replay"]
    A --> B
    A --> C
    A --> D
    B --> E
    C --> F
    D --> G
    E --> H
    F --> H
    G --> H
    K --> I
    L --> J
    I --> H
    J --> H
```

> The core path runs from messaging to analytics. Replay requires explicit approval. Experimentation can be introduced independently after the pilot.

---

## 18 / Card visibility heat maps

IntersectionObserver supports card-level heat maps by measuring time in view. A stable instance key follows each KPI card through reordering and distinguishes duplicate cards.

> Proposed default: count time while at least 50% of the card’s area intersects the viewport and the document is visible. This measures an opportunity to see the card. It cannot establish attention or detect every overlay.

### Capture in the shared Lit client

Use IntersectionObserver with the browser viewport as root, zero margin and the configured threshold. Observe the card container after render. Use a versioned threshold per app or snippet. Flag oversized cards that cannot reach the threshold and report them separately.

| Transition | Timing rule |
|---|---|
| Enter or re-enter | Process entries by entry.time. Start once when isIntersecting is true and intersectionRatio meets the threshold. Ignore duplicate starts. |
| Exit or hide | Close at the crossing timestamp. On visibilitychange to hidden or pagehide, drain pending entries and close at performance.now(). Ignore stale callbacks. |
| Resume or resize | Request a fresh observation on return. Recheck geometry after expansion or collapse. Count a visible collapsed card separately from expanded detail. |
| Remove or navigate | Close before unmount, route change or session rotation. Unobserve the old element. Rebind recycled nodes to the correct card key. |

### Delivery and reporting

Accumulate duration locally. At each normal flush, emit only new card_visible_time deltas with Visible_MS__c, Interval_Count__c, card key, state and policy version. Carry the open interval forward from the cutoff without counting another entry. Retry with the same event ID. Offline time still qualifies. Aggregate-only mode retains grouped counters without session keys.

### Reading the heat map

Shade each card by average visible seconds per eligible session. Divide deduplicated visible time by sessions where the card was available and measured, including zero views. Show missing data in gray. Display seconds and sample size alongside the color scale. Suppress small groups.

Compare equivalent layouts and viewport sizes. For a position heat map, split time when cards move and record the layout slot on each delta. A darker tile means longer exposure, not more clicks or proven attention.

### Acceptance example

At exactly 50% visibility from 0–4 seconds, hidden from 4–10, then visible from 10–13 before dropping to 49%, expect 7,000 ms and two intervals. A flush at second 2 and a duplicate retry must leave both totals unchanged.
