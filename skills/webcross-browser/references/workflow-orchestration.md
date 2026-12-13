# Workflow authoring guide

Use a Workflow for steps with known inputs, decisions and stopping conditions.
When the next step needs judgment or human input, return the facts needed to
decide and resume in a new segment. Follow the Browser Skill for authorization,
page evidence and recovery.

## Run a saved workflow

Pass `workshopId` alone to `Workflow.list` to inspect an unfamiliar script.
Check its target, inputs and effects against the user's request. Run it with
`Workflow.execute({ workshopId, input, binding })`. Explicit runs are independent
of menu settings. There is no need to demonstrate, recreate or save it again.

## Write a script

Check the current Action and event contracts. Export a default entry function
and validate business input at entry. Use relative imports with a `.js` suffix
for TypeScript modules. The manifest entry must name the actual source file.

- `api.context` identifies the starting page and Fleet. Explicit Action targets
  override the binding. Recheck the page after navigation or restoration.
- Calls through `api.actions` return Action data. Supply `purpose` where required by the
  current input schema. Scripts cannot call `Workflow.execute` or use browser
  globals, Node modules, `fetch` or timers. Use `api.sleep(ms)` for bounded delays.
- `api.waitFor(options, trigger)` listens before running the trigger. Scope the
  event to the target and expected outcome. Check state before retrying after
  a timeout. Pauses count toward the script deadline.
- For `DOM.getAXTree`, check availability and coverage. Read controls with
  `api.readText(observation.interactive)` or text with `api.readText(observation.content)`.
  Follow the Browser Skill to match containers on the same page and version.
  Pass the control ID unchanged.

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
Await all platform operations before returning. Return compact JSON up to
4 MiB. For larger reports, save the file without overwriting an existing
target unless authorized and return the file result under `output.file`.

Execution affects real pages and files. Stop before any unapproved write.
Check `status` first. For `succeeded`, compare `output` with the requested
outcome. For `failed` or `cancelled`, inspect `error` and `results` for effects
already completed. A new run does not undo them.

## Save when requested

Check `Workflow.list` for existing records and folders. Confirm the name,
folder, menu settings and replacement target. Pass the complete packed
manifest to `Workflow.upsert`. Omit `workshopId` to create, or include the
existing ID to replace that record. Keep `workflowId` for tracking one run.

The Workshop menu passes `{}`. Set `enabled: false` for scripts requiring
business input, including this example. Enable menu use only when requested
and verified with empty input on the intended hosts.
