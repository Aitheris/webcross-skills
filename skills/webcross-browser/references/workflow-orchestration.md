# Workflow authoring guide

Use a Workflow for steps with known inputs, decisions and stopping conditions.
Process items sequentially and release temporary tabs as you go. When a step
needs judgment or human action, end the segment immediately and return the
affected page, reason and checkpoint. The caller follows the Browser Skill
for handoff and recovery before starting another segment.

## Run a saved workflow

Pass `workshopId` alone to `Workflow.list` to inspect an unfamiliar script.
Check its target, inputs and effects against the user's request. Run it with
`Workflow.execute({ workshopId, input, binding })`. Explicit runs are independent
of menu settings. There is no need to demonstrate, recreate or save it again.

## Write a script

Check the current Action and event contracts. Scripts run in an isolated
QuickJS-NG WASI worker (`64 MiB` heap, `512 KiB` native stack, `8` concurrent
IO slots, `64` queued IO calls, and a `30 min` default deadline that continues
ticking while paused). `URL`, `fetch`, `setTimeout`, `document`, `window`, Node
modules, and nested `Workflow.execute` do not exist; use `api.sleep(ms)`,
`api.context`, `Date.now()`, and pure ECMAScript helpers. Export a default entry
function and validate business input at entry. Use relative imports with a
`.js` suffix for TypeScript modules. The manifest entry must name the actual
source file.

- `api.context` identifies the starting page and Fleet. Explicit Action targets
  override the binding. Recheck the page after navigation or restoration.
- Calls through `api.actions` return Action data. Supply `purpose` where required by the
  current input schema. Use `api.sleep(ms)` for bounded delays.
- `api.waitFor(options, trigger)` listens before running the trigger. Scope the
  event to the target and expected outcome. Check state before retrying after
  a timeout. For unknown redirects, wait for page-scoped load or failure
  without exact URL matching, then verify the final URL and destination
  content with `Page.getState` and a targeted read. Pauses count toward the script deadline.
- Reserve `DOM.getAXTree` for discovery or layout changes rather than pagination
  or polling loops, and check availability and coverage. Read controls with
  `api.readText(observation.interactive)` or text with `api.readText(observation.content)`
  inside a narrow helper scope so large strings (up to `4 MiB`) can be
  garbage-collected inside the `64 MiB` heap. Follow the Browser Skill to match
  containers on the same page and version, and pass the control ID unchanged.

A `running` receipt confirms startup only. Check `Workflow.status` for the
terminal result. A `complete` AX capture can still have `pending` changes.
Verify the expected state before dependent steps.
Restart automatic movement after navigation or dialog handling when collecting
more data, and stop it in `finally`.

## Example project

This example confirms a page load at a known final URL. If the site redirects,
match the expected destination. Check any required application state separately.

`src/main.ts`

```ts
export default async function main(api: WorkflowApi, input: { url: string }) {
  const pageId = api.context.pageId;
  const url = input?.url;
  if (!pageId) throw new Error("Bind the target page.");
  if (typeof url !== "string" || !url) throw new Error("Provide the target URL.");

  const { event } = await api.waitFor(
    {
      pageId,
      events: ["Page.loaded", "Page.loadFailed"],
      timeoutMs: 30_000,
      match: (e) => e.event === "Page.loadFailed" || e.payload.url === url,
    },
    () => api.actions.Page.navigate({ pageId, url, purpose: "Open the target page." }),
  );
  if (event.event === "Page.loadFailed") {
    throw new Error(event.payload.failure.message);
  }
  return { pageId, url: event.payload.url };
}
```

`workflow.json`

```json
{
  "schemaVersion": 1,
  "name": "Open the target page",
  "entry": "src/main.ts",
  "availability": { "mode": "all-hosts" }
}
```

`input` for a run with `binding.pageId`

```json
{ "url": "https://example.com/" }
```

From the project root, check the source and pack it offline.

```sh
webcross workflow types --out webcross.d.ts
tsc --strict --noEmit --target es2022 --module nodenext webcross.d.ts src/main.ts
webcross workflow pack . --out open-page.workshop.json
```

## Execute and verify

For an inline run, pass `Workflow.execute({ workflow, input, binding })`.
Use the source definition with `files`. Omit the Workshop-only `kind` and
`availability` fields. Supply either `workflow` or `workshopId`.

Keep dependent steps sequential. Batch up to eight independent calls.
Await all platform operations before returning. Wrap allowed per-item failures
in `try/catch` and return them as business data. Omit undefined fields or use null
when allowed, including in Action parameters. Return plain JSON values up
to 4 MiB: returning nothing produces `output: null`, and non-plain objects such
as `Date`, `Map` or `Set` must be converted to strings, arrays or plain objects
first. For larger reports, save the file without overwriting an existing target
unless authorized and return the file result under `output.file`.

Execution affects real pages and files. Stop before any unapproved write.
`Workflow.execute` resolves even when a run fails or cancels: check
`status === "succeeded"` first, then compare `output` with the requested
outcome. For `failed` or `cancelled`, inspect `error` (`source.file`,
`source.line`, `action`, `actionCode`) and `results` for effects already
completed. A new run does not undo them.

## Save when requested

Check `Workflow.list` for existing records and folders (Workshop folders are
managed in the WebCross UI, not created by Agent Actions). Confirm the name,
folder, menu settings and replacement target. Pass the complete packed
manifest to `Workflow.upsert`. Omit `workshopId` to create, or include the
existing ID to replace that record. Keep `workflowId` for tracking one run; a
run captures source independently of later saved-record updates.

The Workshop menu passes `{}`. Set `enabled: false` for scripts requiring
business input, including this example. Enable menu use only when requested
and verified with empty input on the intended websites.
