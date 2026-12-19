---
name: webcross-workflow
description: >-
  Create, review, debug, validate or save reusable WebCross Workflows.
  Use when turning browser steps into a script or deciding where a workflow
  needs human or Agent judgment. Running an existing script alone does not
  require authoring.
---

# WebCross Workflow

## Start with the requested task

- **One-off browsing or an existing run.** Follow `webcross-browser`. For a
  saved workflow check the script's effects, input and binding, then call
  `Workflow.execute` with `workshopId`. Check the result before considering
  another run. Skip demonstration and saving.
- **Review or debug.** Start from the source, reported error and completed
  calls. Check types and packaging offline. Reproduce on a live page only
  when necessary and authorized.
- **Create or change.** Identify the starting state, input, success evidence
  and stopping point. Use the Browser Skill's [authoring guide](../webcross-browser/references/workflow-orchestration.md)
  or `Workflow.getGuide` for the entry, SDK and package format. Demonstrate
  only steps whose targets or outcomes still need verification.
- **Save or replace.** Check existing Workshop records and folders first, and
  confirm the destination before saving. A request to write or test code alone
  does not authorize saving it to Workshop. Use the [authoring guide](../webcross-browser/references/workflow-orchestration.md)
  or `Workflow.getGuide` for saving, SDK, and sandbox details.

Live work needs a WebCross connection and access to the relevant Actions.
Check the current catalog and report the specific missing capability or
reported access problem. Follow the Browser Skill for account isolation,
untrusted content, credentials, data collection and recovery.

## Decide what belongs in the script

Keep steps together when inputs, choices and success conditions can be
specified in advance. Stop before open-ended reasoning, a human action or
an unresolved choice. Return compact candidates and context, then pass the
decision into the next segment as explicit input. A pause still consumes
the execution deadline.

Use typed JSON input and output, and follow the [authoring guide](../webcross-browser/references/workflow-orchestration.md)
(or `Workflow.getGuide`) for the QuickJS-NG sandbox limits, banned globals, SDK
methods, serialization rules, and Workshop saving contract. Restart automatic
`Input.move` after navigation or dialog handling if collection continues.
Stop it with `auto: false` in `finally`.

## Use evidence that answers the question

- Do not re-observe after deterministic local actions (`Input.type`,
  `Input.press`, checkbox toggles or `Input.select`) when the next selector is
  already known and unaffected.
- Reuse a result that already establishes the needed fact. For verification and
  polling of known targets, prefer `DOM.getDetails` with `text`, `attributes`
  or `state` for up to 64 targets, `DOM.inspectSelect`, `Page.getState` or
  `Network.readApi`. Reserve `dom` for local structure at explicit targets.
  Only use
  `DOM.getDetails` with `version` and `nodeIds` to read saved snapshot fields,
  which do not confirm current live state. Do not pre-scroll with `Input.scroll`
  before `Input.click` (which already handles scrolling and occlusion). A
  confirmed control value may still leave a dependent update or submission
  unverified.
- Reserve `DOM.getAXTree` for unknown page structure or confirmed layout
  replacement—**never call it inside pagination or async polling loops**. Check
  freshness and coverage, and follow the [authoring guide](../webcross-browser/references/workflow-orchestration.md)
  for reading artifacts safely within the sandbox heap budget. Follow the
  Browser Skill to match containers on the same page and version, pass control
  IDs unchanged, rebind after tab restoration, and use stable selectors in
  reusable code.
- Trigger once, then wait for evidence tied to that operation with a deadline.
  Never choose the first of several candidates without an authorized rule.
  See [waiting and options](references/observation-async-and-options.md) for
  navigation, local updates, overlays, lists, new pages and downloads.

## Confirm decisions when they apply

Use explicit user decisions already given for the same scope. For each
applicable decision still open, wait for confirmation before proceeding.

| When | Confirm with the user |
| --- | --- |
| Before a live demonstration | Starting point, goal, input and output, known choice rules and any request for menu use. |
| A choice remains ambiguous or a segment must end | The selection rule or who decides, what the segment returns and how to resume. |
| Before a real write in a demonstration or run | Exact target, scope and values for this effect, or where to stop before it. An earlier submission does not authorize another. |
| Before accepting a tested segment | Verified outcome, sample input and output, current state, checks performed and remaining gaps. |
| Before saving to Workshop | Names, folder, replacement IDs, menu enablement and site availability. |

## Verify and hand off

`Workflow.execute` affects real pages and files and resolves even when a run
fails or cancels. Check `status === "succeeded"` before using `output`. On
failure or cancellation, inspect `error` and `results` for completed effects as
described in the [authoring guide](../webcross-browser/references/workflow-orchestration.md)
before repairing or retrying. Never repeat a write to prove it worked.
For login or verification, follow the Browser Skill's handoff immediately.
For other failures, attempt at most two evidence-based repairs per step.

For [handoff, validation and delivery](references/segmentation-and-validation.md),
read the section for the current task. Report what was verified, what remains
and, if saved, the `workshopId` needed to run it.
