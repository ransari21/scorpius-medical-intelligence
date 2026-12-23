# Scorpius Medical Intelligence

**A pulmonary investigation workstation that connects evidence, specialist collaboration, and clinician review.**

Presented as **PulmoBridge** in [Rayaan Ansari’s portfolio](https://ransari21.github.io/Portfolio/#scorpius-medical-intelligence). Developed at [Scorpius Networks](https://scorpiusnetworks.com/) for a research pilot with UC Davis Health.

![Clinical investigation workspace](assets/workstation/01-clinical-overview.png)

The updated workstation brings the selected encounter, source records, teaching anatomy, imaging comparison, laboratory trends, research context, and follow-up ownership into one clinical review flow. A Node.js service executes bounded investigation tasks and records how evidence moves between specialist roles.

## Disease Atlas, prevention, and intervention

The Disease Atlas explores illustrative pulmonary patterns in teaching anatomy, independently of case evidence. Prevention tracks synthetic events, while Intervention Review brings evidence, policy checks, and reviewer approval into the local follow-up workflow.

| [Disease Atlas](GALLERY.md#disease-atlas) | [Atlas pattern inspector](GALLERY.md#atlas-pattern-inspector) |
| --- | --- |
| [![Disease Atlas](assets/workstation/27-disease-atlas.png)](assets/workstation/27-disease-atlas.png) | [![Atlas pattern inspector](assets/workstation/28-atlas-pattern.png)](assets/workstation/28-atlas-pattern.png) |
| [**Preventive Monitoring**](GALLERY.md#preventive-monitoring) | [**Intervention Review**](GALLERY.md#intervention-review) |
| [![Preventive Monitoring](assets/workstation/29-preventive-monitoring.png)](assets/workstation/29-preventive-monitoring.png) | [![Intervention Review](assets/workstation/31-intervention-review.png)](assets/workstation/31-intervention-review.png) |

See the [intervention queue](assets/workstation/30-intervention-queue.png) for proposed local tasks and their review states.

## Follow the workflow

![Investigation walkthrough](assets/workstation/walkthrough.gif)

1. Inspect a bundled synthetic encounter and its source records.
2. Run a multidisciplinary investigation and explore specialist dependencies and evidence exchanges.
3. Review cited findings, hypotheses, pending results, and source discrepancies.
4. Apply a clearly labeled simulated result event to create a versioned successor handoff.
5. Record checked sources, a review annotation, and follow-up ownership, then export the reviewed snapshot.

The captures demonstrate the running local application with external AI and live publication lookup disabled. Agent activity comes from backend execution on synthetic records. The reviewer interaction and JSON export were exercised through the interface.

## What changed

| Area | Updated behavior |
| --- | --- |
| Clinical review | Source navigation, 3D teaching anatomy, comparison views, trends, discrepancies, and timeline |
| Collaboration | Concurrent source tasks, dependency scheduling, run-scoped artifacts, and recorded exchanges |
| Evidence review | Provenance, missing-source gaps, hypothesis sufficiency, and explicit abstention |
| Case updates | Fixed simulated events create versioned handoffs and reuse unchanged specialist artifacts |
| Human review | Checked source identifiers, notes, dispositions, ownership assignments, and structured export |
| Prevention | Synthetic event monitoring, approval checks, and governed coordination into a local review queue |
| Research | Cohort exploration, recorded model validation, curated references, and optional publication metadata lookup |

## My contribution

At Scorpius Networks, I contributed to the pulmonary research prototype, source-linked evidence review, clinician approval gates, and research views using de-identified pilot records. This showcase presents the current workstation and its engineering architecture.

## Explore the implementation design

- [Interface gallery](GALLERY.md) contains 31 screenshots of the updated workstation.
- [System architecture](ARCHITECTURE.md) explains the browser, backend, evidence lifecycle, and review boundaries.
- [AI and collaboration architecture](AI_ARCHITECTURE.md) explains deterministic specialist roles, optional AI drafts, retrieval, and implementation scope.

| Agent collaboration | Human review |
| --- | --- |
| ![Backend task graph](assets/workstation/08-agent-network.png) | ![Checked evidence and ownership](assets/workstation/18-review-ownership.png) |

## Verification

The updated source snapshot passed **37 backend tests** and the production frontend build. Browser checks captured all 31 views without JavaScript page errors and verified a simulated evidence update, recorded review, and report export. The build reports a bundle-size warning for the main JavaScript chunk, which is about 906 kB before compression.

These are functional workflow checks. Clinical validation and live patient-specific inference require separate evaluation. Optional AI behavior is covered with a local provider contract. The screenshot session made zero external AI or literature requests.

## Data and source access

Clinical views use synthetic encounters. Research views contain de-identified pilot examples and recorded retrospective outputs. The shared sample CT frames, teaching anatomy, and reconstructed radiograph illustrations are independent of the selected patient. Retrospective metrics are research context.

The application source and compiled builds are private. This public repository contains screenshots, a walkthrough, and architecture documentation. Recruiters can [contact Rayaan Ansari](https://github.com/ransari21) for a guided walkthrough or to discuss technical access.

Scorpius Networks and UC Davis Health names and marks belong to their respective owners. PulmoBridge is the portfolio project name.
