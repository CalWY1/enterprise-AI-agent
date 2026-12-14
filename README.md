# Enterprise AI & Automation Portfolio

**Yi Wei | Honours Computer Science, University of Waterloo**

A collection of applied AI and business process automation case studies from my Fall 2026 co-op at a nonprofit organization. My work focuses on translating real operational needs into practical, maintainable solutions using Microsoft Copilot, Microsoft 365 and Excel.

## Featured projects

| Project | Approach | Status at reporting |
| --- | --- | --- |
| [Housing Incident Report Assistant](#1-housing-incident-report-assistant) | Natural-language input to structured document drafts | Built; frontline testing |
| [HR Letter Drafting Agent](#2-hr-letter-drafting-agent) | Template-driven document automation | In use |
| [Policy Agent](#3-policy-agent) | Grounded answers with source attribution | Built; internal validation |
| [Childcare Enrollment Planner](#4-childcare-enrollment-planner) | Deterministic spreadsheet automation | In use |

## 1. Housing Incident Report Assistant

**Challenge:** Frontline staff spend substantial time converting shift narratives into standardized incident documentation.

**My contribution:** Analyzed workflow requirements, built a Microsoft Copilot agent, configured document templates and instructions, tested draft outputs, and prepared user and maintenance guidance.

**Conceptual workflow:**

```mermaid
flowchart LR
 A[Staff narrative] --> B[Copilot agent]
 C[Approved form templates] --> B
 B --> D[Structured document draft]
 D --> E[Staff review and correction]
 E --> F[Staff-controlled submission]
```

The assistant supports incident reports, communication logs and optional follow-up documentation. It is designed to minimize personal information and leave final decisions and submission to staff.

**Outcome:** A working prototype progressed to frontline staff testing. Initial tests indicated substantially shorter drafting times than manual preparation. Full rollout was not yet complete at reporting.

**Lesson:** Reliable AI workflows need clear output constraints, privacy-conscious inputs and human validation, not simply better prompts.

## 2. HR Letter Drafting Agent

**Challenge:** Preparing employment letters requires transferring information into official templates without altering fixed clauses.

**My contribution:** Built a template-driven Copilot agent that selects the appropriate template, fills permitted placeholders, flags missing information, and identifies sources for populated values. Prepared maintenance guidance for template and rate updates.

```mermaid
flowchart LR
 A[Employment information] --> B[Template selection]
 B --> C[Populate permitted fields]
 C --> D[Draft and source references]
 D --> E[HR review]
```

**Outcome:** The tool entered HR use and reduced repetitive drafting work.

**Lesson:** In controlled document generation, preserving fixed language and handling ambiguity explicitly are as important as generating fluent text.

## 3. Policy Agent

**Challenge:** Staff need reliable answers to internal policy questions without manually searching multiple documents.

**My contribution:** Configured a Copilot agent grounded in internal policy documents, disabled web search, and designed responses to identify their policy source and refer unclear or personal questions to appropriate staff.

```mermaid
flowchart LR
 A[Staff question] --> B[Copilot agent]
 C[Internal policy knowledge] --> B
 B --> D[Answer with source]
 B --> E[Escalate unclear questions]
```

**Outcome:** Completed internal HR validation; broader sharing was pending governance approval at reporting.

**Lesson:** Knowledge grounding, source attribution and escalation are essential for trustworthy enterprise assistants.

## 4. Childcare Enrollment Planner

**Challenge:** Managers manually track children's age-group transitions and room capacity across months.

**My contribution:** Built an Excel workbook that maps birth dates to monthly age groups, displays transition dates and flags capacity issues. Refined the workbook using manager feedback.

```mermaid
flowchart LR
 A[Birth dates and enrollment inputs] --> B[Spreadsheet rules]
 B --> C[Monthly room placement]
 B --> D[Transition dates]
 C --> E[Capacity flags]
```

**Outcome:** The planner entered use at two childcare centres.

**Lesson:** Deterministic automation is preferable to generative AI when the task requires exact, repeatable calculations.

## How I approach AI delivery

1. Discover the actual workflow and understand stakeholder needs.
2. Assess feasibility, existing tools and privacy constraints.
3. Build a focused prototype with explicit output requirements.
4. Test with representative scenarios and gather feedback.
5. Document usage, limitations, maintenance and ownership.

## Responsible AI and confidentiality

These are portfolio case studies, not open-source releases of employer systems. The diagrams are simplified conceptual workflows. No internal policies, original templates, employee or client records, production prompts, credentials or proprietary files are included. The original agents are maintained in the employer's Microsoft environment and are not distributed here. Outcomes describe the status at the time of reporting, not independently audited results.

## Skills demonstrated

Microsoft Copilot agent development · Workflow design · Document automation · Knowledge grounding · Prototype evaluation · Human-in-the-loop review · Stakeholder discovery · Technical documentation · Excel automation · Responsible AI
