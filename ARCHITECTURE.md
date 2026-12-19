# Architecture

[Project overview](README.md) · [Interface gallery](GALLERY.md)

Scorpius Medical Intelligence is a React and TypeScript prototype for reviewing pulmonary evidence and coordinating the next clinical decision. The interface runs from bundled demonstration records, with an optional Node.js service for AI-assisted questions. Clinical workflow state and assistant responses have separate paths.

## System view

```mermaid
flowchart LR
  subgraph Browser["Browser: React + TypeScript"]
    Data["Synthetic encounters and de-identified research examples"]
    Adapter["Typed data adapters and lookups"]
    State["Shared state and hash routing"]
    UI["Clinical and research workspaces"]
    Review["Evidence packages and follow-up ownership"]
    Source["Source record viewer"]
    Assistant["Assistant UI and response adapters"]
    Data --> Adapter --> UI
    State <--> UI
    UI --> Review
    UI --> Source
    UI <--> Assistant
  end
  subgraph Service["Optional Node.js service"]
    Proxy["AI status and chat endpoints"]
    Config["Server-side credentials and system prompt"]
    Config --> Proxy
  end
  Assistant -. "Question and selected record context" .-> Proxy
  Proxy -. "Structured response" .-> Assistant
  Proxy <--> Provider["OpenAI-compatible API"]
```

The browser also supports scripted assistant answers, so the demonstration can run without an AI service.

For specialist coordination, the assistant request sequence, and RAG/MCP integration boundaries, see the [AI architecture deep dive](AI_ARCHITECTURE.md).

## Main components

| Component | Responsibility |
| --- | --- |
| React application shell | Navigation, patient context, display preferences, notifications, and shared access to the assistant. Hash routes support direct links to individual views. |
| Data adapters | Expose typed patient, action, and model records through asynchronous mock APIs and synchronous lookups. Research views also use bundled pilot exports. |
| Evidence review | Organize available imaging, laboratory, microbiology, and coordination records into a review package. Keep pending results, missing inputs, and formal-read status visible. |
| Source viewer | Resolve evidence identifiers to their underlying record and provenance without losing the current review context. |
| Anatomy and imaging | Provide regional teaching anatomy, cursor zoom and pan, and an illustrative CT workbench with slice navigation and display windows. |
| Assistant integration | Assemble the selected context and question, normalize live or scripted responses, and render record citations. Patient citation identifiers are checked against the selected record. |
| Optional Node.js service | Serve the built application and proxy AI requests. Credentials and the master system prompt remain on the server. |

## A case moving through the system

1. **Open an encounter.** A route selects a bundled patient record and its associated evidence.
2. **Prepare the review.** Local role functions inventory imaging, laboratory results, microbiology, and coordination gaps. A record fingerprint detects when a prepared package is stale.
3. **Inspect the evidence.** Source links open the original demonstration record. Unavailable test results retain their pending or missing status.
4. **Record the decision.** Clinician review updates local draft decisions and activity. Follow-up fields associate an owner, due time, and note with an unresolved item.
5. **Ask a contextual question.** The assistant uses a scripted response or sends selected context through the optional server proxy. Its response is displayed separately from the approval workflow.

## Engineering decisions

| Decision | Benefit and tradeoff |
| --- | --- |
| React context and typed records | Keep shared patient context and workflow transitions inspectable in a compact prototype. Workflow state is held in memory while the application is open. |
| Selective browser persistence | Theme preferences and research chat history survive refresh through local storage. This is browser-local persistence, separate from the in-memory review state. |
| Source identifiers in findings | Let a reviewer move from a summary to its supporting record. Citation validation checks identifier membership; factual accuracy still requires review. |
| Separate live AI from local review | Preserve a usable scripted demonstration when the AI service is unavailable. Preparing a review package does not depend on a model call. |
| Server-side AI proxy | Keep API credentials out of the client bundle and apply request-size limits, timeouts, origin checks, and in-memory usage limits in one place. |

## Delivery and current scope

Vite produces the application build. A plain Node.js server can serve that build alongside the AI endpoints; a multi-stage Docker configuration packages this deployment. A separate single-file demo build supports scripted presentation without the proxy.

The specialist replay is scripted, and review preparation organizes existing records. The prototype displays exported research results rather than running CT, X-ray, biomarker, or ensemble inference. Clinical approvals and communications are simulated locally. Authentication, shared durable storage, live EHR/PACS/DICOM connections, and deployed specialist inference services are future integration work.

Application source and compiled builds remain in a private repository. This public overview documents the architecture and implementation choices for a technical discussion.
