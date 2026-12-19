# Scorpius Medical Intelligence

A pulmonary evidence-review prototype that helps clinicians follow a case from specialist findings to a reviewable plan, with a focus on tuberculosis workflows.

![Scorpius workflow walkthrough](assets/workflow.gif)

Follow a patient from specialist evidence to a reviewable plan. Scorpius brings imaging, laboratory, and microbiology findings into a shared workspace, keeps underlying records accessible, and gives the clinician control over draft requests and follow-up responsibility.

## What the walkthrough demonstrates

- **Connected evidence:** CT, X-ray, biomarker, and microbiology views contribute to a case review package.
- **Traceable findings:** source links open the underlying record without losing the current review context.
- **Clinician review:** decision gates pause the replay for approval, editing, decline, or follow-up.
- **Interactive anatomy:** cursor-based zoom, panning, and regional exploration support the lung teaching view.
- **Practical interaction design:** named follow-up owners, saved display preferences, reduced motion, responsive layouts, and fullscreen presentation.

Built with **React 18, TypeScript, Vite, and Node.js**, including an optional server-side AI integration.

## Architecture and engineering

The React application connects clinical and research workspaces through typed records, shared patient context, and source-linked evidence. Local review preparation organizes the loaded record; an optional Node.js proxy supports contextual AI questions with server-side credentials and a scripted fallback.

[Explore the architecture diagram, case flow, and engineering decisions.](ARCHITECTURE.md)

[Read the AI architecture: specialist coordination, contextual prompting, and the implementation status of RAG and MCP.](AI_ARCHITECTURE.md)

## Explore the project

| Clinical workspace | Research workbench |
| --- | --- |
| **Physician workspace**<br>[![Physician workspace](assets/06-physician-workspace.png)](GALLERY.md#physician-workspace) | **Imaging workbench**<br>[![Illustrative CT imaging workbench](assets/14-imaging-workbench.png)](GALLERY.md#imaging-workbench) |
| **Prevention review**<br>[![Prevention opportunities](assets/10-prevention.png)](GALLERY.md#prevention-review) | **Research cohort**<br>[![De-identified research cohort](assets/12-research-cohort.png)](GALLERY.md#research-cohort) |

[View the full project gallery — 24 screenshots across clinical, research, and governance workflows.](GALLERY.md)

## Source access

This public repository contains the visual showcase. Application source and compiled builds are maintained privately. Recruiters and hiring teams can [contact Rayaan Ansari](https://github.com/ransari21) for a guided walkthrough or to discuss source access.

Clinical screens use synthetic encounters. Research screens show de-identified pilot examples and illustrative CT imagery; retrospective model outputs are presented as research context. The captured assistant answer uses the scripted fallback. UC Davis Health and Scorpius names and marks belong to their respective owners.
