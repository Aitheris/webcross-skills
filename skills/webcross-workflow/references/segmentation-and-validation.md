# Workflow handoff, validation and delivery

## Split at a decision

Keep deterministic steps together. End the segment before an open-ended
decision, a human action or a wait of unknown duration. Return the facts
needed to continue and the last confirmed effect. Agree on what the next
segment will receive and where it will resume.

For example, the first segment waits for the requested filter to finish
and returns the current region choices as value-label pairs with the page
context. The Agent or user chooses a region. Pass its exact `regionId`
to the next segment after confirming the intended page, account and form.

```ts
export default async function resume(api: WorkflowApi, input: { regionId: string }) {
  const id = input?.regionId;
  if (typeof id !== "string" || !id) throw new Error("Provide the approved region ID.");

  const control = await api.actions.DOM.inspectSelect({
    selector: "select[name=region]",
    purpose: "Check that the approved region is still available.",
  });
  if (control.type !== "select" || control.selectionMode !== "single") {
    throw new Error("Expected a single region selector.");
  }
  const matches = control.options.filter((option) => option.value === id);
  if (matches.length !== 1 || matches[0].disabled) {
    throw new Error("The approved region is unavailable or ambiguous.");
  }

  const result = await api.actions.Input.select({
    id: control.controlId,
    selections: [{ value: id }],
    purpose: "Set the approved region.",
  });
  if (
    result.type !== "select" ||
    result.selected.length !== 1 ||
    result.selected[0].value !== id
  ) {
    throw new Error("The approved region was not confirmed.");
  }
  return { regionId: id };
}
```

This segment confirms the selection only. If the next step depends on a
refresh, wait for the corresponding result. A form submission needs its own
authorization and outcome evidence.

## Check offline

From a TypeScript project with strict checking enabled, include `webcross.d.ts`
and the sources under `src` in the project configuration.

```sh
webcross workflow types --out webcross.d.ts
tsc --noEmit
webcross workflow pack . --out segment.workshop.json
```

- Check that `workflow.json` names the actual source entry and the package
  includes its imports. Use 1–64 source files, up to 256 KiB each and 2 MiB total.
- Check script inputs, result size, stable targets, bounded waits, cleanup
  and failure exits. Use the current types for Action arguments and events.
- Report which checks ran. Type checking and packing cannot establish what
  the script does on a live page.

## Verify on a live page

1. Confirm the starting state, binding and sample input. Identify any effects
   left by a demonstration or previous run. Returning to the original page
   does not reverse a write.
2. Use `Workflow.execute({ workflow, input, binding })` only within the approved
   scope. If a write already happened or its outcome is unclear, verify that
   effect first. Stop before submission when another write is unauthorized.
3. Check `status`, then use `output` and `results` to identify the confirmed
   effects. Verify missing evidence with a focused check. Inspect `error` and
   completed calls on failure or cancellation before attempting a correction.
4. For segment acceptance, report what ran, what changed, what remains
   unverified and the handoff. Include timing and call counts when they affect
   the requested acceptance criteria. Omit secrets and sensitive sample values.

## Workshop menu and saving

The menu passes `{}`. Keep `enabled: false` when required inputs come from
the Agent. For requested menu use, verify safe defaults, matching website
hostnames and page prerequisites with empty input. Menu settings do not restrict
explicit execution by `workshopId`.

Before saving, use `Workflow.list` to check names, existing records and
folders. Confirm the destination and menu settings. Pass a complete manifest
to `Workflow.upsert`. Supply the existing `workshopId` to replace that record,
or omit it to create. Use an existing `folderId` or `null` for the root.
Omitted folder and enablement settings are preserved on update.

After saving, report each name and `workshopId`, required bindings and inputs,
the output needed by the next step, and any decision or manual action between
segments. Identify the next safe starting point if work is incomplete.
