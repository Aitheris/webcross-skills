# Waiting for page changes and choosing options

Identify the evidence for this operation before triggering it. Trigger once.
Bound each wait and stop on confirmed success, explicit failure or timeout.
When the outcome is unknown, check current evidence before considering a retry.

## Navigation

For a document load, use `api.waitFor(options, trigger)` with the target
`pageId`, `Page.loaded` and `Page.loadFailed`. Accept failures immediately and
match the final destination on success. A navigation receipt or intermediate
redirect cannot confirm arrival.

For an in-page route change, match the `Page.navigate` event if the site emits
it. Check the intended view's anchor with a live query. A route may change
without a document load.

## Local updates and submissions

Debounced inputs (e.g. 300–800 ms), cascading controls, and local table or XHR
reloads emit **no Agent event** and cannot use `api.waitFor`. Record a baseline
such as `sinceMs = Date.now()` or a prior state fingerprint before triggering
once, then poll with a bounded deadline and `200–500 ms` `api.sleep` backoff
using `DOM.getDetails`, `DOM.inspectSelect` or `Network.readApi`. Identify a
signal that ties the new result to this request, such as a query ID or a
changed result for the requested filter, and stop before using old options or
rows. If using `Network.readApi`, check matching requests for errors—a failed
request can be `finished`, and `pendingCount === 0` alone says nothing about the
result.

This example assumes the site exposes a unique request ID and an explicit
outcome on the result element. Pass the ID of the current request on the
bound page. Adapt both attributes and states to the observed site.

```ts
export async function waitForResult(api: WorkflowApi, requestId: string) {
  if (!requestId) throw new Error("Missing request ID.");
  const deadline = Date.now() + 8_000;
  while (Date.now() < deadline) {
    const result = await api.actions.DOM.getDetails({
      query: {
        view: "attributes",
        targets: [{ selector: "#result" }],
        attributes: ["data-request-id", "data-status"],
      },
      purpose: "Check the outcome of the current request.",
    });
    if (result.source !== "live") throw new Error("Expected a live result.");
    const detail = result.details[0];
    const attrs = detail?.ok ? detail.value : undefined;
    if (
      attrs !== null &&
      typeof attrs === "object" &&
      !Array.isArray(attrs) &&
      attrs["data-request-id"] === requestId
    ) {
      if (attrs["data-status"] === "succeeded") return;
      if (attrs["data-status"] === "failed") throw new Error("Request failed.");
    }
    await api.sleep(250);
  }
  throw new Error("Request outcome unknown after timeout.");
}
```

If the site has no reliable success signal, report the outcome as unconfirmed.
A nonempty banner, a click receipt or an enabled control cannot establish it.

## Overlays and native dialogs

For a page overlay, verify the intended control is available in the open
panel. The container may exist while hidden. For a native dialog, use the
current dialog ID and supported actions. If the click receipt is stale or
incomplete, inspect `blockingInteractions.dialogs` in `Page.getState`.
Check for delayed dialogs without repeating the trigger.

## Virtual lists and batches

Read the current rows, scroll, then inspect newly visible rows, including the
last viewport when a boundary is reached. Stop on a match, a confirmed end,
no progress or a task limit. Report incomplete coverage if stopped early.

Query up to 64 targets per `DOM.getDetails` call. Batch the rest if the task
needs complete coverage. Report any sampling, missing details or truncation
before drawing conclusions about absence or uniqueness.

## New pages

Prefer `Input.click`'s `openedPages` when available. Otherwise listen for
`Page.open` before triggering and correlate the page with the intended link
and Fleet. Resolve ambiguity before switching pages. Because a new tab can
finish loading before a second `waitFor(["Page.loaded"])` attaches, always check
the new `pageId` with `Page.getState` first and wait for `Page.loaded` or
`Page.loadFailed` **only when `status === "loading"`**; recheck its state on
timeout. Registration alone does not establish readiness.

## Downloads

For a page-triggered download, reserve the next download on that page and
match its ID through completion. Use a destination authorized for this task.
Leave overwrite off for downloads and `File.write` unless replacement was
explicitly authorized.

```ts
export async function downloadReport(api: WorkflowApi, savePath: string) {
  const { downloadId } = await api.actions.Download.start({
    savePath,
    purpose: "Reserve the report destination on the bound page.",
  });
  const { event } = await api.waitFor(
    {
      events: ["Download.stateChanged"],
      timeoutMs: 60_000,
      match: ({ payload }) =>
        payload.downloadId === downloadId &&
        ["completed", "failed", "cancelled"].includes(payload.currentState),
    },
    () => api.actions.Input.click({
      selector: "#export",
      purpose: "Download the requested report.",
    }),
  );
  if (event.payload.currentState !== "completed") {
    throw new Error(`Download ${downloadId} ended as ${event.payload.currentState}.`);
  }
  return { downloadId };
}
```

For a direct URL, track the ID returned by `Download.start` without clicking.
After any interruption check `Download.list` and the destination before
reserving or triggering again.

## Options

- For native controls, read unknown choices with `DOM.inspectSelect` and use
  `Input.select`. For a custom list, open it, inspect the relevant options and
  use ordinary input. Confirm the resulting selection.
- Strip non-interactive states (`disabled`, `aria-disabled="true"`) and apply a
  task blacklist before matching: exclude empty/placeholder entries (`""`,
  `"Select..."`, `"请选择"`, `"--"`, unintended `"All"`), embedded management
  commands (`"+ New..."`, `"Create..."`, `"Manage..."`, `"Clear"`, `"Load more"`),
  and wrong-environment or unavailable entries (keeping in mind that prefixes
  like `"New"` can belong to valid item names).
- Match an explicit value exactly. Match labels only when the task permits
  it. Never substitute a same-label option for a missing ID.
- Enforce cardinality fail-closed: throw immediately on `0` matches; select
  deterministically on `1` match; for `> 1` matches, use a user-confirmed
  deterministic tie-breaker only if it produces a unique winner (`compare !== 0`),
  otherwise fail closed or return the candidates for a decision—never silently
  pick the first item.
