# Knowledge Transfer: Service Layer to Lit

Status: proposed migration, not an implemented API. This document hands off a path
for a TypeScript/Lit successor to Chat Syncopation, including a Salesforce or
MyInsights integration experiment. It does not authorize changes to this package
or claim compatibility with a particular Salesforce runtime.

## Goal and Decision

Make `PubSub`, `Conversation`, `Daemon`, `Cache`, and `Recorder` available through
Lit components without making their domain behavior depend on DOM rendering.

These five classes are **plain JavaScript services today**, not custom elements.
The existing `machvive-chat-syncopation-services` element owns their instances and
is the DOM discovery anchor for the visual components.

Recommended first milestone: convert that services host to a TypeScript
`LitElement`, keep the five typed services behind it, and add reactive controllers
for lifecycle and UI subscriptions. If declarative, independently configurable
service tags are required, introduce five thin Lit wrappers around the same core.
Do not make the bus itself extend `LitElement` or replace domain events with Lit
render cycles.

Use a separate project/package for this experiment. The current package promises
zero runtime dependencies and publishes source ESM without a build step; a Lit
successor deliberately changes those constraints. Preserve the current working
tree and its pending transport changes rather than treating a migration as a reset.

## Source Map

Read these implementations before porting behavior:

| Source | Responsibility |
| --- | --- |
| [pubsub.js](../../src/wc/machvive-chat-syncopation-services/pubsub.js) | Synchronous topic dispatch, wildcard delivery, unsubscribe functions, subscriber isolation |
| [conversation.js](../../src/wc/machvive-chat-syncopation-services/conversation.js) | Record creation, append/update/clear, trimming, mutation announcements |
| [daemon.js](../../src/wc/machvive-chat-syncopation-services/daemon.js) | Transport registry, generation lifecycle, cancellation, visible errors |
| [cache.js](../../src/wc/machvive-chat-syncopation-services/cache.js) | IndexedDB storage with a memory fallback |
| [recorder.js](../../src/wc/machvive-chat-syncopation-services/recorder.js) | Wildcard capture, snapshots, recording import/export, event playback |
| [services host](../../src/wc/machvive-chat-syncopation-services/machvive-chat-syncopation-services.js) | Per-surface composition, config, discovery, persistence wiring, surface state |
| [service tests](../../test/services.test.js) | Current behavior checks, including the pending history/signal transport extension |

See [Services and the Bus](Services-and-the-Bus.md),
[Writing a Transport](Writing-a-Transport.md), and [Data Agency](Data-Agency.md)
for integration-facing context. Verify assertions against source: some existing
documentation describes stronger immutability than the code currently provides.

## Target Partition

```text
Salesforce / MyInsights shell
  platform adapter: host APIs, identity, permitted network/storage access
    Lit services host: one runtime per chat surface
      PubSub -> Conversation -> Daemon -> injected transport
      Cache <- persistence coordinator
      Recorder <- wildcard bus subscription
    Lit visual components <- services connection controller
```

Suggested successor project layout (proposed, not existing files):

```text
src/core/                  typed services; no Lit or HTMLElement imports
src/controllers/           Lit connection and subscription controllers
src/elements/              Lit services host and optional service wrappers
src/platform/              optional Salesforce/MyInsights bridge
src/transports/            optional adapters, separate from core
test/core/                 plain Node service contract tests
test/browser/              real Lit lifecycle and integration tests
examples/myinsights/       target-runtime compatibility probe
```

### What Each Service Becomes

| Service | Core remains responsible for | Lit integration |
| --- | --- | --- |
| `PubSub` | Topic strings, synchronous ordering, wildcard delivery, error isolation | Expose the instance from the host; a controller manages consumer subscriptions |
| `Conversation` | Sole mutation authority for records and transcript serialization | Expose snapshots/revision to views; request a render after domain events |
| `Daemon` | Registered transports, single active turn, abort and completion semantics | Publish reactive busy/error state; no provider logic in the element |
| `Cache` | Storage backend and degradation policy | Host config controls opt-in persistence; async readiness is explicit |
| `Recorder` | Capture, serialization, validation and playback | Host owns start/stop/disposal; optional UI reads a summary, not mutable internals |

Lit adds reactive updates and lifecycle hooks. It does not supply a message bus,
conversation state machine, durable storage, or an LLM transport.

## One Host or Five Service Elements?

**One host first** minimizes ownership ambiguity. It constructs one complete runtime
before announcing readiness, exposes typed APIs, and projects any child content
with a slot. Headless must not mean `display: none` on a wrapping element: that
would hide its entire chat surface. Preserve `display: contents` and projection.

**Five wrappers later** can provide declarative service configuration. If used,
the host must assemble them explicitly rather than depending on child upgrade or
connection order. Each wrapper receives its runtime dependency through a property
and exposes a readiness promise. The host rejects duplicate providers for the same
role and defines what happens if a required wrapper disappears during a run.

The wrappers must not each create a second bus, conversation, or recorder. Their
job is configuration and lifecycle adaptation, not a parallel service graph.

## Lit Lifecycle and Reactivity

Initialize the core runtime once per host instance, independently of `render()`.
Keep construction free of network calls and persistence side effects. A proposed
`servicesReady` promise should resolve when **all five services** are usable, not
merely when `bus` exists. `updateComplete` means a Lit update finished; it is not a
substitute for domain readiness or IndexedDB availability.

Use a reactive controller for consuming views:

```ts
import type { ReactiveController, ReactiveControllerHost } from 'lit';

class BusConnection implements ReactiveController {
  private off: Array<() => void> = [];

  constructor(
    private host: ReactiveControllerHost,
    private bus: PubSub,
  ) {
    host.addController(this);
  }

  hostConnected() {
    this.off = [
      this.bus.on('record:updated', () => this.host.requestUpdate()),
    ];
  }

  hostDisconnected() {
    for (const unsubscribe of this.off) unsubscribe();
    this.off = [];
  }
}
```

This sketch assumes a resolved, typed core bus. A production discovery controller
also needs a connection-generation token: an async lookup that completes after
disconnect or reparenting must not subscribe to a stale services host. Controllers
implement `ReactiveController`; it is an interface, not a superclass.

Lit does not observe mutations inside arrays, maps or records automatically.
Either publish immutable snapshots or request updates from domain events. Streaming
views can batch rendering, but the bus must still record every chunk synchronously.
Use keyed record rendering in the canvas and verify node identity, selection and
reader-controlled scrolling in a browser.

On disconnect, release host-owned subscriptions, stop recording, and cancel an
active run according to a documented policy. Keep in-memory conversation state on
the instance for reconnect; reconnect must neither duplicate listeners nor silently
recreate the transcript. Storage handles need an explicit disposal policy if the
host owns them. A shared backend must not be closed by an unrelated consumer.

## Contracts to Preserve and Gaps to Resolve

### PubSub

Keep the bus realm-free, not an `EventTarget` subclass. `on()` returns an immediate
unsubscribe function; wildcard listeners receive `{ topic, payload }`; one throwing
subscriber cannot silence others. Do not make `emit()` await a Lit render or bridge
all internal events to document-global DOM events. Surface isolation comes first.

### Conversation and Transport History

Today `records` copies the array, **not its record objects**. `toJSON()` exposes the
stored array, and supplying an existing record ID to `add()` retains that object.
The pending daemon extension passes history after adding the current user record
and an empty pending assistant record. Appending `prompt` again in an adapter can
therefore duplicate the user message and include an invalid empty assistant turn.

Define a precise successor contract: give transports a detached, readonly snapshot
of completed prior turns, plus the current prompt separately. Validate record
imports; decide how partial/error/tool turns enter model context. TypeScript
`readonly` alone does not detach objects or prevent runtime mutation. Keep all live
record mutations inside `Conversation` and announce them on the bus.

### Daemon and Cancellation

Preserve registered transports, echo fallback for unknown names, refusal of a
concurrent send, partial-text retention, and visible non-cancellation errors.
Provider credentials and wire parsing belong in injected adapters, not Lit hosts.

Fix turn ownership before porting cancellation unchanged. Currently `stop()` aborts
and clears a shared controller while the generator may still be running; an old
loop/finalizer can then access null or interfere with a replacement turn. Capture
a turn-local controller and run ID, and only let the owning run clear shared busy
state. Decide whether a new send waits for cancellation cleanup. Treat expected
abort separately from upstream failure, with one terminal idle notification per
run. Test abort during fetch, before first token, and between streamed chunks.

### Cache and Persistence

Preserve opt-in persistence and IndexedDB-to-memory degradation. Availability of
the IndexedDB global is not proof that opening or writing succeeds. Snapshot data
at the persistence boundary; the current memory fallback stores object references.
Handle synchronous storage exceptions as well as rejected transactions.

Two hosts have separate runtime objects today, but `Cache` uses a fixed database
and store name. Choose an explicit tenant/surface storage namespace so a shared
origin does not expose another chat's history or make `clear()` delete it.
Serialize writes and define flushing/clear ordering; never enable persistence
merely because a Lit host connected.

### Recorder

Preserve opt-in capture, sequence/timestamp/topic/payload data, and snapshots at
capture time. The current importer validates the format marker and entries array,
not every entry; returned entries shallow-copy envelopes but retain payload refs.
The realtime player caps individual delays at five seconds. Document or change
these intentionally instead of promising stronger validation or timing fidelity.

Bus playback is **not conversation restore**: re-emitting a record notification can
update a view without rebuilding the underlying conversation. Use separate playback
and state-import APIs. Prefer an isolated playback runtime so command topics cannot
invoke real network requests, speech, deletion or persistence. Add cancellation,
payload validation, and `try/finally` restoration of capture state for replay.

## Config, Discovery and Platform Boundaries

Keep one semantic schema for defaults, attributes, property overrides and DESIGN
forms. Lit property declarations should derive from, or consistently map to, that
schema rather than becoming a second configuration authority. Reflect only safe
scalar configuration; functions, credentials, transports and service instances are
property-only. Apply config changes coherently to the daemon and persistence layer;
replacing the host's config object alone does not update a daemon retaining the old
reference.

Use explicit provider scope. Existing DOM discovery includes a document-wide
fallback; do not carry it forward without an isolation test. A Lit controller can
retain DOM discovery, or optional Lit context can provide dependencies. Neither
approach guarantees crossing an iframe, a Salesforce security boundary, or a host
framework's synthetic shadow boundary. Keep a property-injection route available.

For MyInsights/LWC, identify the exact product, version, embedding mode and security
model first; MyInsights and LWC are not interchangeable runtimes. Validate custom
element registration, CSP, shadow behavior, storage and streaming in that actual
environment. Produce a locally loadable artifact with no CDN dependency or dynamic
code evaluation. A Salesforce bridge translates platform APIs into core inputs;
core services must not import platform globals. Use host-approved server-side
credential handling. Lit adoption is not evidence of platform compatibility.

## Migration Sequence and Acceptance Gates

1. **Characterize the baseline.** Inventory pending changes and preserve the
   current tests. Add the history, abort race, storage-isolation and replay-safety
   cases above. Separate intended behavior from known defects.
2. **Port the core to strict TypeScript.** Keep DOM/Lit imports out of core. Define
   typed records, topic payloads, transport context, storage and recording formats.
   Run core tests without constructing any custom elements.
3. **Build one Lit services host.** Instantiate the runtime once; expose readiness,
   config and disposal. Verify two independent hosts, late upgrades, detach,
   reconnect and reparenting. Keep the slot visible.
4. **Add a connection controller and one visual consumer.** Prove prompt send,
   incremental reply, stop, error, DESIGN config and no lost draft/focus on updates.
   Do not migrate all components before this passes.
5. **Add optional service wrappers only if required.** Prove deterministic assembly,
   dependency injection, duplicate-provider rejection and removal behavior.
6. **Run the target-runtime spike.** Load the actual bundled artifact inside the
   client's MyInsights/LWC environment and exercise approved platform APIs. Stop
   broad migration if this gate fails; a local browser pass is insufficient.
7. **Migrate remaining views and release deliberately.** Generate declarations,
   preserve cherry-pick exports and registration side effects, test the installed
   tarball in a browser, and publish under the successor package's own workflow.

Lit introduces asynchronous rendering: await `updateComplete` for DOM assertions,
not for synchronous bus assertions. Use real-browser tests for Lit integration and
layout, with plain Node tests for the core. Retain mutation validation for new
contract tests. Verify hostile model text renders inert, no duplicate transcript
nodes/listeners appear, and reduced-motion/theme scopes still work.

## Packaging and Handoff Checklist

- Lit is an intentional runtime dependency in the successor, not an accidental
  exception to this repository's zero-dependency tests. Update its own instructions,
  manifest, lockfile, documentation and CI accordingly.
- Use TypeScript declaration generation and an explicit build for a self-contained
  browser/static-resource artifact. Keep normal npm ESM entry points as appropriate.
- No automatic hosted-model dependency, network call, recording or persistence on
  import. Audit what registration and global stylesheet installation do on connect.
- Decide the host name, optional wrapper tags, readiness/disposal API, history
  snapshot policy, cancellation policy and storage namespace before implementation.
- Keep a compatibility matrix recording the exact tested MyInsights/LWC runtime,
  security settings, browsers/webviews, artifact format and unsupported features.
- Do not commit, version, publish, or deploy either project as part of writing this
  handoff. Those are separate authorized operations.

The migration succeeds when the service graph is predictable, isolated and testable
inside and outside Lit, not when every service class extends `LitElement`.