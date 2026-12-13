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
- **Save or replace.** Check existing Workshop records and confirm the
  destination before saving. A request to write or test code alone does
  not authorize saving it to Workshop.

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

Use typed JSON input and output. Validate input at entry. Use `api.actions`
for platform operations, with `purpose` where the current contract or types
require it. Await calls before returning. Keep related actions sequential,
batch up to eight independent calls and keep output within 4 MiB. Scripts
cannot nest `Workflow.execute`. Pair automatic `Input.move` during collection
with `auto: false` in `finally`.

## Use evidence that answers the question

- Reuse a result that already establishes the needed fact. For a known target,
  query current details or inspect its native options. A confirmed control
  value may still leave a dependent update or submission unverified.
- For `DOM.getAXTree`, check freshness and coverage. Use `readText(obs.interactive)`
  for controls or `readText(obs.content)` for text. Follow the Browser Skill to
  match containers on the same page and version. Pass control IDs unchanged.
  Rebind and observe after tab restoration. Use stable selectors in reusable code.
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

`Workflow.execute` affects real pages and files. Check `status` before using
`output`. On failure or cancellation, inspect `error` and `results` for
completed effects before retrying. Never repeat a write to prove it worked.
Make at most two evidence-based repair attempts on the same blocked step
before asking for help.

For [handoff, validation and delivery](references/segmentation-and-validation.md),
read the section for the current task. Keep the menu disabled for scripts
requiring business input because it passes `{}`. Report what was verified,
what remains and, if saved, the `workshopId` needed to run it.
