# AI architecture and evidence collaboration

[Project overview](README.md) · [System architecture](ARCHITECTURE.md) · [Interface gallery](GALLERY.md)

The current medical prototype combines **local evidence-role coordination**, a **scripted specialist replay**, and an **optional context-grounded LLM assistant**. This page describes the implementation reviewed in the medical application's source, followed by an extension design for retrieval and tool integration.

## Implementation status

| Capability | Current implementation |
| --- | --- |
| Specialist collaboration | Shared encounter evidence, local role functions, and a staged demonstration of specialist findings. |
| Review coordinator | Combines source inventories, unresolved inputs, existing draft actions, and follow-up ownership in a local review package. |
| LLM assistant | Optional calls through a Node.js proxy, with patient, research-case, reference-library, and help contexts. |
| Evidence citations | Patient-source identifiers connect response text to records in the selected encounter. |
| Research lookup | Keyword matching against a bundled reference library for scripted answers. |
| Document RAG | No indexed-document retrieval-to-generation pipeline is implemented. |
| MCP | No MCP client, server, discovery exchange, or MCP tool execution is implemented. |
| Specialist model inference | The interface presents existing findings and exported research results. It does not execute modality models or ensemble voting. |

## How the collaboration works

The overview presents CT, X-ray, biomarker, and microbiology specialists reviewing the same encounter. Their displayed messages and timing come from a scripted replay. Evidence states distinguish supporting findings, contextual findings, pending results, and missing inputs. The displayed counts summarize those states; they are not an ensemble diagnosis.

Separately, **Prepare case review** performs real local inventory work across four roles:

| Review role | Reads from the loaded encounter | Contributes to the package |
| --- | --- | --- |
| Imaging | CT/X-ray findings, study source identifiers, and formal-read status | Studies available, recorded findings, and reads still pending. |
| Laboratory context | Values, units, reference ranges, and recorded flags | Laboratory observations with their source links. |
| Microbiology | Ordered tests, recorded results, and pending states | Result availability and outstanding confirmation. |
| Coordination | Evidence gaps, notes, symptoms, and existing draft actions | Unresolved follow-ups and drafts ready for clinician review. |

The coordinator runs these inventory functions together, collects their outputs, and stores a package associated with the patient and encounter. A fingerprint of the loaded record helps detect stale packages. Preparation can be cancelled, and changing patients cancels outstanding work. Short presentation delays make progress legible in the interface.

Collaboration therefore happens through a **shared record and combined evidence package**. The current specialists do not exchange model-generated messages, negotiate a consensus, or call tools autonomously. Pending tests remain pending after preparation or assignment. Clinician decisions update local workflow state; the replay pauses at unresolved review gates.

## How a live assistant answer is produced

```mermaid
sequenceDiagram
  actor Reviewer
  participant UI as Assistant UI
  participant Context as Context assembler
  participant Proxy as Node.js AI proxy
  participant LLM as Configured LLM
  participant Adapter as Response adapter
  Reviewer->>UI: Select context and ask a question
  UI->>Proxy: Check AI availability
  alt AI service available
    UI->>Context: Question, selected context, attachments, recent turns
    Context->>Proxy: Messages with serialized context
    Proxy->>Proxy: Apply request limits and server-owned system prompt
    Proxy->>LLM: Chat completion request
    LLM-->>Proxy: Generated response
    Proxy-->>Adapter: Response content and model identity
    Adapter->>UI: Normalize fields and resolve patient source identifiers
  else Unavailable or request fails
    UI->>UI: Produce a scripted or keyword-matched demo response
  end
  UI-->>Reviewer: Display answer and available source links
```

For patient questions, the context assembler serializes the selected demonstration record: assessment, findings, laboratory results, microbiology, symptoms, history, proposed actions, and source text. Research-case questions receive the corresponding case metadata and exported model results. Help questions receive interface and glossary context. A small number of recent turns from the same context supports follow-up questions.

Attached plain text can enter the prompt within a size limit. Binary attachments are represented by metadata rather than interpreted as images or documents. This path does not perform OCR or diagnostic image inference.

The proxy owns the API credential and master system prompt. It bounds request size, messages, output tokens, duration, and usage. Application-provided instructions are placed beneath the server's system message. The configured clinical, research, and fast options select LLM aliases; they are separate from the CT/X-ray/laboratory/microbiology review roles.

Response adapters parse expected JSON where available and normalize the result for the interface. Patient citations resolve only to known source identifiers. This checks the reference target, not whether a sentence is factually supported. The general reference assistant can generate reference labels without retrieving the corresponding documents.

## Where RAG would fit

RAG combines retrieval of relevant knowledge with answer generation. The present assistant receives explicitly assembled record context; its scripted reference lookup returns stored answers rather than feeding retrieved passages into an LLM. Describing the current implementation as **context-grounded prompting** is more precise than claiming an implemented document RAG system. See the [retrieval and RAG overview](https://docs.langchain.com/oss/python/deepagents/retrieval).

A possible extension would ingest an approved, versioned research corpus, preserve document and passage provenance, and retrieve relevant passages for each question. Access and encounter scope would be applied before material enters the prompt. Answers would carry passage-level references, with evaluation for retrieval relevance, citation support, and handling of insufficient evidence. Keyword, semantic, or hybrid retrieval could be selected after evaluation.

## Where MCP would fit

MCP provides a protocol through which an AI application obtains context and invokes exposed tools. The application host manages clients connected to tool/context servers; its orchestration logic determines how those capabilities are used. See the [official MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture).

In an extension, the backend coordinator could act as the host and connect to narrowly scoped servers for encounter evidence, research retrieval, and independently deployed model outputs. The host would manage access, tool selection, failures, and provenance. Clinical action requests would pass through an explicit review and execution boundary.

### Extension design — proposed, not implemented

```mermaid
flowchart LR
  Corpus["Approved, versioned research corpus"] --> Retrieval["Index and retrieval service"]
  Retrieval --> Tools["Scoped MCP tool/context servers"]
  Records["Encounter evidence services"] --> Tools
  Models["Separately evaluated model services"] --> Tools
  Tools <--> Host["Backend coordinator and MCP clients"]
  Host <--> LLM["LLM synthesis"]
  Host --> Package["Evidence package with provenance and unresolved inputs"]
  Package --> Clinician["Clinician review"]
  Clinician --> Boundary["Authorized action execution boundary"]
  Host --> Audit["Durable activity and evaluation records"]
  Boundary --> Audit
```

The distinction is useful in a technical interview: the working prototype demonstrates evidence presentation, local coordination, contextual prompting, citations, and clinician review. The extension design explains how retrieval and interoperable tool access could support a future backend.
