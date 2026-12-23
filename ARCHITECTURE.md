# Scorpius Medical Intelligence architecture

[Project overview](README.md) · [AI architecture](AI_ARCHITECTURE.md) · [Interface gallery](GALLERY.md)

Scorpius Medical Intelligence, presented as **PulmoBridge** in Rayaan Ansari’s portfolio, combines a React and TypeScript workstation with a Node.js investigation service. Developed at Scorpius Networks, the prototype brings pulmonary evidence, specialist review, and follow-up ownership into a shared workspace.

## System view

```mermaid
flowchart TB
  subgraph Browser[Browser workstation]
    UI[Clinical review, agent intelligence, and evidence research]
    Context[Selected case and encounter context]
    Sources[Source record inspector]
    Assistant[Contextual assistant]
    Context --> UI
    UI --> Sources
    UI --> Assistant
  end
  subgraph Backend[Node.js service]
    API[Capability-scoped investigation API]
    Catalog[Bundled synthetic case catalog]
    Scheduler[Dependency scheduler]
    Artifacts[Run-scoped evidence and artifacts]
    Review[Review dispositions and report export]
    Prevention[Governed prevention review queue]
    Proxy[Server-owned AI proxy]
    API --> Scheduler
    Catalog --> Scheduler
    Scheduler --> Artifacts
    Artifacts --> Review
    Prevention --> Scheduler
    Artifacts --> Prevention
  end
  UI <--> API
  UI <--> Prevention
  Assistant <--> Proxy
  Artifacts -. Optional bounded draft .-> Proxy
  Proxy <--> Provider[Configured AI provider]
  Scheduler -. Optional fixed query .-> Publications[Europe PMC publication metadata]
  Review -. Optional persistence .-> Archive[Local reviewed-run archive]
  Review --> UI
```

The browser provides patient selection, evidence inspection, research views, simulated care workflows, and assistant access. The Node service serves the built application and runs the collaboration and AI endpoints. Local development mounts the same backend handlers through Vite.

## An investigation through the system

1. **Select an encounter.** The workstation opens a bundled synthetic case with existing clinical, imaging, laboratory, and microbiology records.
2. **Choose the investigation.** A bounded objective determines the relevant source tasks and downstream dependencies.
3. **Normalize evidence.** The service creates a run-scoped snapshot with case and encounter identifiers, source references, modality, timestamps, provenance, verification state, and limitations.
4. **Execute specialist tasks.** Independent source reviews run concurrently. Dependent steps consume their explicit artifacts, validate references, identify gaps, and assemble a handoff.
5. **Inspect the execution.** Agent Intelligence displays actual task events, artifact exchanges, abstentions, timing, and reused work. Evidence & Research exposes findings, hypotheses, sources, and unresolved questions.
6. **Record review.** A run-access holder can record a disposition, annotation, checked sources, and follow-up assignments, then export the reviewed snapshot.

Two fixed teaching events can add a simulated microbiology result or report-availability update. Each produces a versioned successor, reruns affected dependencies, and reuses unchanged artifacts. Earlier evidence and review decisions remain attached to their versions.

## Prevention and coordination

The prevention service monitors a server-owned synthetic event stream for concerns such as pending or corrected microbiology, comparison-report changes, and missing screening context. An investigation supports a proposed local review task.

Approval and execution checks cover the selected case and encounter, workspace revision, reviewer permission, evidence provenance, snapshot freshness, allowed destination, approval integrity, and duplicate work. Approval expiry and a bounded retry count constrain execution. The destination is a local review queue. Pause, defer, reject, acknowledgement, and completion states make responsibility visible.

## State and access boundaries

Run-specific endpoints require an associated bearer capability. Active runs, counters, and session workflow state are process-local. Reviewed synthetic snapshots can be retained in an optional local archive. These mechanisms support the demonstration’s review flow. Institutional identity, tenant authorization, shared durable storage, and clinical-system access remain integration work.

The AI proxy keeps credentials and the master prompt on the server. It applies origin checks, request limits, timeouts, and usage limits. The assistant has a scripted fallback. The investigation service also supports an optional bounded AI draft, described in the [AI architecture](AI_ARCHITECTURE.md).

## Imaging and verification

The CT viewer offers slice navigation, window presets, cine playback, and overlays using 139 anonymous sample frames shared across demonstration cases. Those frames, the anatomy illustration, and radiograph placeholders are independent of the selected patient. Specialist adapters read stored findings and model outputs.

The reviewed snapshot passed **37 automated backend tests** and the production frontend build. Tests cover workflow dependencies, evidence isolation, missing and conflicting inputs, provider failures, versioned updates, HTTP review flows, and prevention policy behavior. Clinical accuracy and patient-specific imaging inference require separate evaluation.

Application source and compiled builds remain private. This public case study presents the interface, architecture, and engineering decisions.
