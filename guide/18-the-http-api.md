# 18. The HTTP API

<!-- nav:start -->
[← 17. Configuration after install](17-configuration-after-install.md) · [Contents](README.md#table-of-contents) · [19. Still in development →](19-still-in-development.md)
<!-- nav:end -->

The console is a client of the same API. This chapter walks the calls that match the Northwind path: sign in, create the task, read it, read findings, set a disposition, and decide an approval. It is a worked path, not a catalog of every route. The route table is `apiRoutes` in `server/server.go`. When a screen exists, prefer the screen. Use the API when you are automating something you already understand in the console.

## 18.1 How a call is authenticated

Sign in:

```bash
curl -sS -X POST http://127.0.0.1:8787/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"ARTEX","password":"YOUR_PASSWORD"}'
```

**You should see** a JSON object with a `token` field. The token is an HS256 JWT, valid for seven days, bound to a session row. Send it on later calls:

```bash
export ARTEX_TOKEN='paste-the-token'
curl -sS http://127.0.0.1:8787/api/health \
  -H "Authorization: Bearer $ARTEX_TOKEN"
```

With the token, health includes `service`, `version`, and `build`. Without a token, health returns `{"ok":true}` and nothing else.

The API looks up usernames without regard to case. Wrong credentials return HTTP 401. Correct credentials for a disabled account return HTTP 403. The `ARTEX` account also returns 403 before its password is initialized. Too many attempts are HTTP 429 with `Retry-After`. A missing or expired token on a protected route is 401. The console treats 401 as a dead session and returns to the login page.

Sign out, which revokes this session. The response is HTTP 204 with no body.

```bash
curl -sS -o /dev/null -w '%{http_code}\n' -X POST http://127.0.0.1:8787/api/auth/logout \
  -H "Authorization: Bearer $ARTEX_TOKEN"
```

Change the password with the current token. The fields are `old_password` and `new_password`. A new password must be at least 12 characters and at most 72 bytes. A wrong current password is 403, and the session stays valid. A successful change returns `{"ok":true}` and signs out all users, including you. Sign in again.

Current tokens have a session row. For a still-valid legacy `ARTEX` token issued before session rows existed, logout returns HTTP 204 but cannot revoke the token. Expiry, password changes, key rotation, account disablement, or a conflicting password migration can end its validity. See Chapter 20.

```bash
curl -sS -X POST http://127.0.0.1:8787/api/auth/change-password \
  -H "Authorization: Bearer $ARTEX_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"old_password":"CURRENT","new_password":"NEW"}'
```

Protected routes that are not under `/api/auth/` require the bearer token. Cookie-authenticated browser calls also send a same-origin `Origin` or `Sec-Fetch-Site` on POST, PUT, PATCH, and DELETE. A bearer token does not have that extra requirement. Scripts should use the bearer token.

## 18.2 Create the Northwind task

List profiles and companies so the ids in the create call are real:

```bash
curl -sS http://127.0.0.1:8787/api/llm/profiles \
  -H "Authorization: Bearer $ARTEX_TOKEN"

curl -sS http://127.0.0.1:8787/api/companies \
  -H "Authorization: Bearer $ARTEX_TOKEN"
```

Create a company if Chapter 5’s sheet has not already done it. `scope` entries are `{kind, value}`. `kind` is `domain`, `ip`, `cidr`, `icp`, or `keyword`. Rules created through this operator API are operator-approved and may grant egress once the company is linked to a task.

```bash
curl -sS -X POST http://127.0.0.1:8787/api/companies \
  -H "Authorization: Bearer $ARTEX_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"name":"Northwind Analytics","scope":[{"kind":"domain","value":"lab.northwind.example"}]}'
```

A duplicate name is HTTP 409. Add further rows with `POST /api/companies/{id}/scope` and a body of `{"scope":[...],"reason":"why"}`. Sending `reset: true` on that call replaces the scope. The console path in Chapter 5 remains the one this guide treats as primary, because the scope box classifies free text for you.

Create the task. `company_ids` and `llm_profile_ids` are the ids you just listed. Omit `turbo` to leave it off. Omit `target_gate` to keep **Auto** (on, because this task has a company).

```bash
curl -sS -X POST http://127.0.0.1:8787/api/tasks \
  -H "Authorization: Bearer $ARTEX_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Northwind lab web assessment",
    "description": "Authorized assessment of https://lab.northwind.example. This host only. Do not change or delete data.",
    "goal": "Determine whether a signed-out visitor can reach data the application presents as signed-in only. Confirm each case with the captured request and response.",
    "company_ids": [1],
    "llm_profile_ids": [1],
    "llm_rotate": false
  }'
```

**You should see** HTTP 201 and a task object. The `id` is a string of digits. A missing profile, a profile without a required key, or a sandbox that is not ready fails the call. The body says which. 503 on create means the sandbox check failed. Chapter 20.

Replace `1` with the ids from the list calls. Sending a company id you do not have is a 400.

## 18.3 Read and control the task

```bash
curl -sS http://127.0.0.1:8787/api/tasks/1 \
  -H "Authorization: Bearer $ARTEX_TOKEN"

curl -sS http://127.0.0.1:8787/api/tasks/1/egress \
  -H "Authorization: Bearer $ARTEX_TOKEN"

curl -sS http://127.0.0.1:8787/api/tasks/1/outcome \
  -H "Authorization: Bearer $ARTEX_TOKEN"
```

Egress is the allowlist and the recent proxy decisions the **Overview** card shows. Outcome is the end-of-task summary: findings by disposition and severity, retest verdicts, tokens, tool calls, wall time. Outcome is meaningful after the task has produced those records. An early call returns the counts so far.

Pause, resume, or wake planning:

```bash
curl -sS -X POST http://127.0.0.1:8787/api/tasks/1/control \
  -H "Authorization: Bearer $ARTEX_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"action":"pause"}'
```

`action` is `pause`, `resume`, or `resume_planning`. Anything else is 400. A conflict with a task that is being deleted is 409.

One intent:

```bash
curl -sS -X POST http://127.0.0.1:8787/api/tasks/1/intents/10/control \
  -H "Authorization: Bearer $ARTEX_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"action":"pause"}'
```

`action` is `pause`, `resume`, or `cancel`. Cancel requires a `reason`. `mode` on cancel is `soft` (the default) or `hard`.

A message to a worker. Pause the intent first. The body requires `message` (1 to 4000 characters) and `request_id` (1 to 128 characters from letters, digits, and `-_.:`). The console generates the id. From a script, send a fresh id per send so a retry is distinguishable.

```bash
curl -sS -X POST http://127.0.0.1:8787/api/tasks/1/intents/10/messages \
  -H "Authorization: Bearer $ARTEX_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"message":"Stay on lab.northwind.example. Do not modify data.","request_id":"northwind-steer-1"}'
```

Extend the clock, only when the task has a timeout, by between 1 and 3600 seconds:

```bash
curl -sS -X POST http://127.0.0.1:8787/api/tasks/1/extend \
  -H "Authorization: Bearer $ARTEX_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"seconds":900}'
```

The header button sends 900. A task with no timeout, or a terminal task, answers 409.

Retarget, when the authorized host itself changed:

```bash
curl -sS -X POST http://127.0.0.1:8787/api/tasks/1/retarget \
  -H "Authorization: Bearer $ARTEX_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"old_host":"lab.northwind.example","new_base_url":"https://lab2.northwind.example"}'
```

`new_base_url` must be `http` or `https` with a host. After it returns, approve scope for the new host before you expect connections to succeed. Chapter 11.

Update the model chain:

```bash
curl -sS -X PUT http://127.0.0.1:8787/api/tasks/1/llm \
  -H "Authorization: Bearer $ARTEX_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"llm_profile_ids":[1,2],"llm_rotate":true}'
```

Omitting `llm_rotate` on an update keeps the current value. Saving resets exhausted profiles. In-flight calls keep their provider.

Toggle Turbo or the target gate. At least one of `name`, `pinned`, `plan_quiet_mode`, `target_gate`, or `turbo` is required. Sending `turbo: true` records you and your client address in the task activity, the same way the **Overview** switch does.

```bash
curl -sS -X PATCH http://127.0.0.1:8787/api/tasks/1 \
  -H "Authorization: Bearer $ARTEX_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"turbo":false}'
```

## 18.4 Findings

The global list, newest page of 20:

```bash
curl -sS 'http://127.0.0.1:8787/api/exploration/findings?page=1&limit=20' \
  -H "Authorization: Bearer $ARTEX_TOKEN"
```

**You should see** `items`, `total`, `page`, and `page_size`. Omit `page` and `limit` and the response is a bare array, capped, which is what the dashboard uses.

One finding:

```bash
curl -sS http://127.0.0.1:8787/api/exploration/findings/10 \
  -H "Authorization: Bearer $ARTEX_TOKEN"
```

Set triage:

```bash
curl -sS -X PATCH http://127.0.0.1:8787/api/exploration/findings/10 \
  -H "Authorization: Bearer $ARTEX_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"status":"confirmed"}'
```

`status` is one of `pending`, `in_progress`, `confirmed`, `resolved`, `fixed`, `false_positive`, `ignored`, `duplicate`, `risk_accepted`. `report_state` is `none`, `submitted`, `accepted`, `rejected`, or `duplicate`. `severity` is `critical`, `high`, `medium`, or `low`. At least one of `status`, `report_state`, `severity`, `name`, or `vulnclass` is required.

Export:

```bash
curl -sS -D - -o northwind-findings.zip \
  'http://127.0.0.1:8787/api/exploration/findings/export?format=md-zip&scope=all' \
  -H "Authorization: Bearer $ARTEX_TOKEN"
```

`format` is `md-single`, `md-zip`, `csv`, or `json`. `scope` is `filtered`, `all`, or `selected`. For `selected`, pass `ids` as a comma-separated list. The `Content-Disposition` header carries the filename.

The task report. The body is Markdown text, the same rendering as the **Report** tab. `task` selects the task. Omit it and the server uses the active task. HTTP 404 with `no active task` means there is no active task and you did not pass `task`.

```bash
curl -sS 'http://127.0.0.1:8787/api/report?task=1' \
  -H "Authorization: Bearer $ARTEX_TOKEN"
```

## 18.5 Decide an approval

List what is waiting:

```bash
curl -sS http://127.0.0.1:8787/api/intercept/pending \
  -H "Authorization: Bearer $ARTEX_TOKEN"
```

Decide one. `decision` is `allowed` or `denied`.

```bash
curl -sS -X POST http://127.0.0.1:8787/api/intercept/pending/10/decide \
  -H "Authorization: Bearer $ARTEX_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"decision":"denied"}'
```

The actor is recorded as the token’s subject, with the client address. A request that was already decided answers 409.

A batch uses `POST /api/intercept/pending/batch-decide` with `ids` and one `decision`. Empty ids are rejected. The server caps the batch size.

History:

```bash
curl -sS http://127.0.0.1:8787/api/intercept/history \
  -H "Authorization: Bearer $ARTEX_TOKEN"
```

Filters include `status`, `decision_source` (`model`, `rule`, `target`, or `unknown`), and `decided_by`.

This API does not bypass the gate. An allowed decision is the same transition as the button. A denied decision is the same as **Deny**. Turbo decisions appear in the history with `decided_by` of `turbo`. You do not POST those. The task switch creates them.

## 18.6 Calls to leave alone until you need them

The route table includes workspace read and write, traffic delete, skill file write, custom tool create, and MCP save. Each of those changes state the agents will trust. Use them after the matching chapter, with the same caution as the button they mirror. Deletes of traffic and of tasks are not reversible from the API.

`GET /api/target-gate/posture` is safe to poll. It is the banner’s data. Responses are marked uncacheable.

External MCP clients should use `artex-mcp-server` (Chapter 14) rather than inventing a second wrapper. That server already refuses to expose approval decisions.

---

<!-- nav:start -->
[← 17. Configuration after install](17-configuration-after-install.md) · [Contents](README.md#table-of-contents) · [19. Still in development →](19-still-in-development.md)
<!-- nav:end -->
