# Scorpius Medical Intelligence evidence collaboration

[Project overview](README.md) · [System architecture](ARCHITECTURE.md) · [Interface gallery](GALLERY.md)

Scorpius Medical Intelligence, called **PulmoBridge** in the portfolio, now executes bounded investigations through a backend task graph. Deterministic specialist roles inspect existing evidence, exchange cited artifacts, and prepare a reviewable handoff. Optional AI drafting and literature lookup extend this workflow under explicit configuration.

## Investigation dependencies

```mermaid
flowchart TD
  Objective[Bounded investigation objective] --> Snapshot[Run-scoped encounter evidence]
  Snapshot --> CT[Stored CT findings]
  Snapshot --> XR[Stored X-ray findings]
  Snapshot --> Blood[Biomarker context]
  Snapshot --> Micro[Microbiology status]
  Snapshot --> Clinical[Patient context]
  Snapshot -. When selected .-> Research[Curated reference and optional publication metadata]
  CT --> Validation[Critical evidence review]
  XR --> Validation
  Blood --> Validation
  Micro --> Validation
  Clinical --> Validation
  Research --> Validation
  Validation --> Hypotheses[Hypothesis comparison]
  Validation --> Safety[Evidence gaps and source discrepancies]
  Hypotheses --> Synthesis[Clinical synthesis]
  Safety --> Synthesis
  Synthesis --> Coordination[Suggested follow-up ownership]
  Coordination --> Handoff[Orchestrator handoff]
  Handoff -. Eligible and configured .-> Draft[One bounded AI draft]
  Draft --> Gate[Schema and citation-ID checks]
  Gate --> Reviewer[Human review and report]
  Handoff --> Reviewer
```

The objective changes the graph. Evidence comparison scopes work to imaging and blood results. Literature review combines clinical and imaging context with research retrieval. A full review also includes hypothesis comparison, safety, and coordination. Ready source tasks run concurrently. Downstream steps receive explicit dependency artifacts and permitted evidence.

## What the roles do

| Role | Contribution |
| --- | --- |
| CT and X-ray | Extract stored findings, source references, model-output status, and report availability. |
| Biomarker and microbiology | Preserve recorded values, units, flags, pending tests, and available result states. |
| Clinical context | Contribute the encounter’s recorded history and relevant clinical observations. |
| Research | Supply curated guidance and optionally bounded publication metadata. |
| Critical review | Check citation identifiers, matching-concept conflicts, missing inputs, and unsupported confirmation. |
| Hypothesis comparison | Present cited support, contradictions, and evidence-sufficiency states for review. |
| Safety and coordination | Explain unresolved gaps and suggest reviewer ownership. |
| Synthesis and orchestrator | Package accepted findings, limitations, follow-ups, and the review requirement. |

Missing or entirely pending inputs produce explicit specialist abstention. CT model activation and a projected X-ray zone retain separate provenance. Hypothesis states describe the available record and carry no diagnostic probability.

## Evidence exchange and revisions

Every run records task starts and completions, consumed artifacts, evidence identifiers, retrieval outcomes, abstentions, and latency. The inspector exposes these execution records with the findings. Source-ID checks establish reference membership. Semantic claim support and medical accuracy need additional evaluation.

Fixed simulated result events create successor snapshots. The scheduler calculates affected dependencies, reruns those tasks, and reuses unchanged artifacts. Follow-up reconciliation shows what changed and which evidence gaps remain. Review dispositions and exports retain their versioned evidence context.

The prevention workflow uses these investigations to support governed local coordination. Permission, evidence freshness, source provenance, approval integrity, duplicate prevention, and bounded retries gate creation of a local review task.

## Optional AI

Standard collaboration completes with zero external model calls. Eligible configured investigations may request **one bounded draft** from the server-owned provider adapter. It receives compact findings or a synthetic update context, with a reserved token budget and run deadline.

The response must satisfy a bounded schema and cite identifiers from the permitted snapshot. Accepted prose carries an unverified label. Provider failures, invalid citations, or insufficient budget retain the deterministic handoff and create a workflow event. The workflow performs zero automatic provider retries.

The general assistant has a separate contextual chat path for selected patient records, research cases, references, and help. Credentials and the master prompt stay on the server. Scripted answers support demonstrations when the provider is unavailable.

## Retrieval and MCP

The implemented literature adapter sends a fixed pulmonary TB query to Europe PMC and accepts up to four publication records with PubMed links. Requests have a four-second timeout and a ten-minute in-process cache. The fixed query contains no encounter content. Curated guidance remains available if lookup fails.

This is bounded reference retrieval. A versioned document corpus, embeddings, vector index, and passage retrieval-to-generation pipeline remain future RAG work. MCP clients, servers, discovery, and tool execution also remain future integrations.

## Verification and scope

The updated workstation passed **37 backend tests** and a production build. Functional checks exercise dependency ordering, isolation, abstention, conflicts, provider limits and failure, update reconciliation, review/export, and prevention policy gates. Optional provider behavior is tested with a local contract.

The demonstration uses synthetic clinical records, stored model outputs, and illustrative imaging. Clinical validation, live patient inference, authenticated institutional reviewers, and EHR/PACS integration require further work. Source and compiled application builds remain private.
