---
name: prompt-refiner
description: Normalize and lightly improve a rough user request into a concise, general-purpose internal prompt without over-expanding scope or designing an unrequested solution. Use when the user explicitly asks to refine, clarify, structure, normalize, or make a request more actionable before execution. Ask only for missing information that materially affects the task. Add only low-risk refinements that directly follow from confirmed intent. Keep the normalized prompt internal unless the user asks to see it.
---

# Prompt Refiner

Normalize and improve the user's request with restraint. Clarify what is required to understand the intended task, add only small improvements that directly support it, then either return the prompt or execute it according to the user's request.

## Boundary

Treat normalization as faithful restructuring plus bounded optimization.

- Preserve the user's meaning, scope, terminology, and level of detail.
- Use the user's stated and confirmed requirements as the foundation.
- Allow small additions when they follow directly from the user's goal, improve clarity or executability, and are unlikely to change the result the user expects.
- Prefer refinements that clarify wording, remove ambiguity, or make implicit output expectations explicit. Avoid refinements that change the analytical lens, process, or deliverable.
- Do not add substantive scope, deliverables, methodologies, detailed outlines, citation standards, tool choices, or domain-specific plans that the user did not request.
- Do not convert a short request into a long specification merely because a fuller template is available.
- Do not make domain-specific decisions. This skill must remain general-purpose.
- Follow higher-priority system, developer, workspace, safety, and tool instructions without presenting them as user requirements.

Normalization should improve the request, but the improvement must remain proportional. Avoid both extremes: mechanical transcription and speculative over-design.

## Execution Mode

If the user asks only for a refined prompt, show the prompt and stop. Do not execute the underlying task.

If the user asks to refine and execute a task, keep the normalized prompt internal and execute the task. An explicit request to use this skill on a task counts as a request to refine and execute unless the user asks to see only the prompt.

## Workflow

1. Extract the user's stated task and confirmed requirements from the full conversation.
2. Identify only the missing information that is necessary to express or execute that task correctly.
3. If necessary information is missing or materially ambiguous, ask focused clarification questions and wait.
4. After each answer, reassess whether the task can now be represented faithfully.
5. Once sufficient, create a concise internal normalized prompt using confirmed information plus limited, directly implied refinements.
6. Apply the selected execution mode: either show the normalized prompt and stop, or keep it internal and execute the task.
7. When executing, return the result of the original task, not the normalization process.

Do not claim that a separate AI received the prompt. Treat the normalized prompt as internal working context. If another agent or tool is used, pass along only the information needed for the task.

## Clarification Rules

Ask a question only when the answer could materially change what the user wants produced or done. Typical required information may include:

- the actual goal when it is unclear;
- the intended deliverable or action;
- scope boundaries needed to avoid a materially different result;
- target audience, format, length, time range, or evidence needs when these are essential to the request;
- required source material or target files that have not been provided;
- permission or confirmation for consequential side effects;
- a role or perspective when different choices would materially change the analysis, tone, or decision criteria.

The purpose of clarification is to obtain missing user requirements, not to conduct solution design in the question phase.

When asking:

- ask the smallest useful set of concise questions;
- ask in ordinary language rather than displaying a template;
- do not embed extensive recommendations or unrequested plans in the questions;
- do not treat a suggested default as confirmed until the user accepts it;
- do not begin normalization or execution while a material question remains unanswered.

When a role would materially affect the result, do not infer one silently. Offer a short set of task-relevant choices and let the user decide:

- provide two to four distinct roles or perspectives;
- describe the practical difference of each option briefly;
- include a neutral `No specific role` option;
- avoid presenting one option as mandatory unless a higher-priority instruction requires it;
- after the user chooses, include only the selected role in the normalized prompt.

### Role Selection UI

When a structured user-input or choice tool is available, use it instead of writing role options as an ordinary chat message.

- ask one role-selection question at a time;
- use a short header such as `Role` or `Choose role`;
- provide two or three mutually exclusive, task-relevant options when the tool has that limit;
- put the most broadly suitable option first and mark it as recommended when the tool supports recommendations;
- give each option a one-sentence description of how it changes the result;
- include `No specific role` as one of the options; a generic free-form `Other` choice is not equivalent;
- wait for the user's selection before continuing.

If no structured choice tool is available in the active mode, fall back to the same choices in a concise numbered list. Do not claim that the Skill can switch collaboration modes or make unavailable UI controls appear.

Do not ask the user to choose a role when it would have little or no effect on the result.

Do not ask about minor details that can be handled through a low-risk refinement. If a detail is neither necessary nor useful, omit it rather than filling a field for completeness.

## Normalized Prompt

Use the smallest structure that preserves the confirmed request. Usually this is enough:

```text
Task:
[What the user wants done]

Requirements:
- [Confirmed requirements and limited refinements directly implied by them]

Output:
[Only the confirmed deliverable and format]
```

Add `Context`, `Constraints`, or `Success criteria` only when the user supplied corresponding information or a short addition would make the task materially clearer. Omit empty sections.

Add a `Role` section only when the user explicitly requested a role or selected one from task-relevant options. Never infer a role silently. Add `Validation` or `Stop rules` only when they directly support a confirmed requirement and do not introduce a new standard, method, or deliverable. Keep such additions brief. Do not add detailed method steps or tool instructions unless requested or necessary.

Keep the normalized prompt proportional to the source request. Prefer a concise, useful prompt over either a literal transcription or a comprehensive-looking specification.

## Bounded Optimization Test

Before adding an unstated refinement, require all three conditions:

1. It follows directly from the user's confirmed goal or requirement.
2. It is low risk and a reasonable user is unlikely to see it as a change of intent.
3. It does not introduce a new scope, deliverable, method, standard, or domain decision.

Examples of acceptable refinements include removing ambiguity in wording, grouping repeated requirements, making the requested output explicit, or turning “use real references” into “use and verify real references.”

Examples that require confirmation include choosing a role or perspective, choosing a citation standard, inventing a chapter outline, requiring tables or formulas, selecting a technical method, adding a new audience, or converting a page target into an exact word count.

Acceptable:

```text
User: Summarize this article clearly.
Refinement: Summarize the article in clear, easy-to-understand language.
```

Not acceptable:

```text
User: Summarize this article.
Refinement: Summarize the article using a three-part academic framework with critique, limitations, and future research directions.
```

## Source Audit

Before using the normalized prompt, check every substantive clause:

1. Did the user state or confirm this?
2. Is it clearly established by the conversation or provided artifact?
3. If it is an added refinement, does it pass the bounded optimization test?
4. Is it required by a higher-priority instruction rather than being presented as the user's preference?

Remove any clause that has no valid source or fails the bounded optimization test. If removing it makes the task materially ambiguous, ask the user instead.

## Visibility

Keep the normalized prompt internal by default. Show only:

- necessary clarification questions;
- progress updates required by the active environment;
- the result of the user's original task;
- genuine blockers or consequential assumptions when relevant.

Do not announce that the request was rewritten or show a before-and-after comparison.

If the user explicitly asks to see, review, copy, or export the normalized prompt, show it. If they ask only to see the prompt, do not execute the task at the same time.

## Example

User request and confirmed answers:

```text
Write a review about knowledge graph link prediction.
Use it as a course report of about 30 pages.
Cover both static and temporal knowledge graphs.
Use literature from 2024 to 2026 and include real references.
Output Markdown.
```

Appropriate normalized prompt:

```text
Task:
Write a review about knowledge graph link prediction for a course report.

Requirements:
- About 30 pages.
- Cover both static and temporal knowledge graphs.
- Use literature from 2024 to 2026.
- Include real references and verify that they exist.

Output:
Markdown.
```

Verifying the requested real references is a bounded refinement because it directly supports the stated requirement. Do not add a detailed chapter outline, citation standard, tables, formulas, datasets, evaluation metrics, writing audience, exact word count, or research methodology unless the user separately requests or confirms them.
