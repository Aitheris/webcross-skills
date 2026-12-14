# Connection and recovery

Use only the section for the user's chosen connection. Get the endpoint,
authentication instructions and runtime location from WebCross or its
existing configuration. Keep credentials out of URLs, logs and reports.

- **Already connected.** Reuse the registered identity and last processed
  event cursor for that environment. Refresh affected contracts when
  `catalogRevision` or `eventCatalogRevision` changes. Refresh the Browser
  Skill and needed references when `guideRevision` changes.
- **First invitation.** Connect, register, read the Action and event catalogs,
  then save `agentId`, `eventCursor`, `catalogRevision`, `eventCatalogRevision`
  and `guideRevision`. Report readiness only after these steps succeed.
  Otherwise identify the failed step and reason. Do not start a browser
  instance or operate pages during preparation. Listen only when a task
  needs events.
- **Interrupted.** Check whether discovery, authentication, registration,
  event delivery or an Action failed. Follow the returned recovery guidance.
  Reuse valid state and register again only when required. Resume events as
  described below. Reconnecting cannot confirm an earlier Action's outcome.

## CLI

If the application is closed and launch is in scope, run `webcross launch`
locally and wait for readiness. The CLI registers during command startup.

- Without authentication, omit `--agent-id` and `--profile` on the first
  call. Save `agentId` and `eventCursor` from `session.ready.data`. `agentId`
  is a routing handle, not a credential: pass `--agent-id` on later calls or a
  new identity will be created, keep it separate from other Agents, and do not
  combine it with `--profile` or `ABCP_PROFILE`.
- For paired use, pass the invitation to `webcross pair` on stdin. Reuse
  the resulting Profile with `--profile` when required. Keep invitation
  contents out of arguments and ordinary configuration.
- Discover Actions with `webcross actions list` and
  `webcross actions describe <Action.name>`. Use `webcross System.listEvents` and
  `webcross System.describeEvent` for events. When a purpose is required,
  `--purpose` takes precedence over top-level `purpose` in `--params`.
- Parse NDJSON by record type. A `session.ready` record can precede a
  `result`, `event` or `error`. Save the cursor yourself. Resume with
  `events read --from <cursor>`. Without `--from`, reading starts at the
  session baseline. `events watch` does not save a checkpoint.

## MCP

Use the negotiated version and exact tools and schemas from `tools/list`.
Describe unfamiliar Actions with `system_describe_action`. Complete
registration before business calls, even on authenticated connections.

### Modern MCP (2026-07-28)

1. Call `tools/list`, then `system_register`. The full catalog is available
   before registration. Skip `initialize`, `notifications/initialized` and
   `Mcp-Session-Id`.
2. Confirm `result.structuredContent.data.registered` is true. Save the
   registration data and `eventsResourceUri`. On authenticated calls send
   the supplied Authorization header every time. Otherwise include `agentId`
   in subsequent tool arguments. Its alias `contextId` must match if also sent.
3. When needed, use `subscriptions/listen` with
   `notifications.resourceSubscriptions` and advertise the capabilities
   actually supported. On updates, read events through `abcp_read_events`
   from the saved cursor. After interruption, restore listening and recover
   missed events. An open listener does not keep an unauthenticated identity
   valid indefinitely; register again if the server reports identity expiry.

### Legacy MCP (2025-11-25)

Complete `initialize` and `notifications/initialized`. Reuse `Mcp-Session-Id`
and send the negotiated `MCP-Protocol-Version` on subsequent requests.
Initially only `system_register` is exposed. After registration refresh
`tools/list` even if no directory change arrives. When needed, subscribe to
`abcp://events` and read updates with `abcp_read_events`.

### Guides and disconnect

Read the Browser Skill through `abcp://docs/agent-skills`. The
`system_get_capabilities` tool also returns the Browser Skill or the
connection reference. `Workflow.getGuide` returns the workflow guide.

Use `system_disconnect` only to release connection state intentionally.
Modern MCP disconnects other calls and listeners sharing the identity while
the credential stays valid. Legacy MCP ends the current session.

### Manual HTTP requests for modern MCP

Skip this section when your client handles the protocol. Use `url` in MCP
mode, `mcp.url` in authenticated automatic mode or `endpoints.mcpEndpoint`
without authentication. Send the supplied `headers.Authorization`
(`mcp.headers.Authorization` in automatic mode) unchanged when enabled.
Never place credentials in `arguments` or `_meta`.

Set `Mcp-Method` to the request method. For `tools/list` omit `Mcp-Name`
and send `params._meta` without `name` or `arguments`. For tool calls set
`Mcp-Name` to the tool name, and for resource reads use the resource URI.
The following POST registers a client without subscription capabilities.

```http
Accept: application/json, text/event-stream
Content-Type: application/json
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: system_register
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "system_register",
    "arguments": {},
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

## WebSocket

Use the configured URL including `/ws` and the actual port. Without
authentication use `endpoints.websocketUrl` with no credentials.

For authenticated access use `url` and `headers.Authorization` from the WS
invitation, or `ws.url` and `ws.headers.Authorization` in automatic mode.
Pass the ticket only through the authorized client's required input. No
CLI exchange is needed. Use the ticket once within two minutes. Expiry
does not end an established connection. Copying again replaces the unused
ticket. Obtain a fresh invitation after a failed handshake, disconnect or
host restart. Identity revocation ends its connections and invalidates tickets.

After the handshake send `System.register` before other Actions.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "System.register",
  "params": {}
}
```

Check the response ID, absence of JSON-RPC errors and
`result.data.registered === true`. Save `agentId`, `eventCursor`,
`catalogRevision`, `guideRevision`, and `eventCatalogRevision` from
`result.data`. Use new request IDs for `System.getCapabilities` and
`System.listEvents`. Use the catalog's dot-separated Action names.

Use `events.watch` and `events.unwatch` for live delivery. Events arrive as
`System.notification`. Recover gaps with `events.read` after reconnecting and
registering or whenever delivery is uncertain.

## Resume events

1. Read from the last successfully processed cursor. A resource update or
   latest visible cursor does not mean its events have been processed.
2. Save `nextCursor` only after processing the batch. Continue while `hasMore`
   is true. Deduplicate overlapping live and replayed events by cursor.
3. If the saved cursor is rejected, retain it separately. Follow recovery
   instructions to establish a new baseline from registration or session
   data. Record the gap and report uncertainty that affects the task.

If recovery is blocked, identify the missing input or capability. Closing a
connection does not authorize closing pages or Fleets.
