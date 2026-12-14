# 11. Assets, coverage, and sync

<!-- nav:start -->
[← 10. Traffic, the browser, and the workspace](10-traffic-browser-and-workspace.md) · [Contents](README.md#table-of-contents) · [12. Chat and the chat bot →](12-chat-and-the-chat-bot.md)
<!-- nav:end -->

This chapter is the shared map of what exists, how a task shows coverage against it, and how inventory arrives from ScopeSentry. Northwind already created one company. This is the rest of that page, and the views on the task.

## 11.1 The asset graph

**Assets** shows the shared graph: root domain, subdomain, address, service, application, endpoint. Companies own scope. Parent and child links are computed by the program. When an agent submits an observation, the program deduplicates it into this graph. You will see nodes appear during a task without typing them.

The company switcher narrows this page. **All companies** shows the whole store. Selecting Northwind Analytics shows that company’s assets. The switcher does not change egress.

**Add company** is how a second engagement gets a scope of its own. One panel can hold many companies. Delete a company only when you intend to drop its scope. Tasks that already froze egress rows keep those rows until you remove the company from the task. Read Chapter 8 before you delete a company that a live task is using.

When an asset sits on the wrong company, correct the company scope on **Assets** and approve the task rows that should follow. `POST /api/companies/reattribute` moves assets between companies. It is an API operation, not a button on the assets page. It does not authorize a worker to connect. Authorization stays on operator-approved scope plus task approval.

Asset types you will see in filters and on the dashboard:

| Type | Typical example |
| --- | --- |
| Root domain | `northwind.example` |
| Subdomain | `lab.northwind.example` |
| IP | An address the program stored |
| Service | A host and port |
| App | An application identified on a service |
| Endpoint | A path on an application |

Enrichment runs from the panel and stores metadata such as DNS results and HTTP status, length, and title on the asset. If enrichment seems idle, check scope in Chapter 8 and the panel logs. `ARTEX_DNS_RESOLVERS` selects the resolvers for DNS enrichment; unset uses the deployment’s resolver configuration, and `off` disables DNS enrichment. DNS lookups do not pass through the recording proxy. In required mode the HTTP probe also bypasses that proxy and uses a scope-checked connection.

## 11.2 Task assets and coverage

On the task:

**Test assets** lists assets attached to this task. Linking Northwind at creation added the company’s then-current assets. You can attach and detach assets here. Detaching an asset from the task does not delete it from the shared graph.

**Asset coverage** shows in-scope assets as tested or still open, with the intents, facts, and findings anchored to each node. The graph view is the same data drawn for scanning. Coverage is on by default. A task created with the coverage feature off does not compute it.

In **Goal** mode a task can finish with incomplete coverage. To tell whether Northwind’s question was answered, check the goal on **Overview**. A goal marked **Abandoned** was waived by an operator (Chapter 7).

In **Coverage** mode the planner keeps a frontier of surface × risk cells and continues until each cell is verified, vulnerable, out of scope, or waived. Waiving a cell asks for a reason, up to 500 characters. Waive only a cell the authorization tells you to skip. The frontier is also available at `GET /api/tasks/{id}/coverage/frontier`.

**Still in development** is the wrong label for coverage mode: it is in this tree and on the create-task form. What is unfinished is any expectation that coverage mode replaces your authorization. A waived cell is your decision. The product records the reason. It does not decide that the skip was acceptable.

## 11.3 Asset sync from ScopeSentry

**Asset Sync** pulls inventory from a [ScopeSentry](https://github.com/Autumn-27/ScopeSentry) instance.

1. Enter the ScopeSentry address and an API key.
2. Choose targets by project or by task, and choose the asset types (domains, subdomains, addresses, ports, sites, endpoints, and the other types the page lists).
3. Import. Rows merge into the asset graph by company scope.

Imported company-scope rules are stored with the operator-approved flag off. They become inventory the agent can see. They do not grant sandbox egress until you approve them. That is the same rule as agent-written scope. After a sync, open the task banner and approve only the names your authorization covers.

The `scopesentry` skill is a different door: it lets an agent operate ScopeSentry through MCP (projects, scans, templates). Chapter 13 and Chapter 14. You can sync from the page without enabling that skill, and you can enable the skill without using the page.

## 11.4 Categories, templates, and linked tasks

**Task category** on the create form is a label for the task list and for archives. Renaming or deleting a category does not change how a task runs.

Templates store a description, a goal, a category, and asset rules so the next task starts from a known text. They do not store a grant to exceed the template. When you apply a template, read the rules it inserts before you create the task.

**Linked tasks** (up to the maximum the form states) give the new task a live, read-only view of the selected tasks’ blackboards, asset scope, and related traffic. The new task writes its own blackboard. Use this when Northwind phase two should see phase one’s facts without copying them by hand. The new task’s egress is still its own approved scope. Inheritance does not silently approve the parent’s unapproved rows.

## 11.5 When the lab host moves, and when the clock is short

The task header can extend the timeout by 15 minutes. That button adds time. It does not add scope. It only works when the task was created with a timeout. A task with an empty timeout has no clock to extend. The same action is `POST /api/tasks/{id}/extend` with a `seconds` field. Chapter 18.

Moving the assessment to a new authorized host is `POST /api/tasks/{id}/retarget` with `old_host` and `new_base_url` (`http` or `https`). The rewrite touches the goal, open goal nodes, and constraints, and only as a whole host. A longer name that merely contains the old host is left alone. Subdomains of the old host follow the new host. There is no retarget button in the console in this tree. After a retarget, add the new host to operator-approved scope, re-read the egress card, and resume workers only when the allowlist matches the written authorization. Adding a second host beside the first is a scope edit and an approval, not a retarget.

---

<!-- nav:start -->
[← 10. Traffic, the browser, and the workspace](10-traffic-browser-and-workspace.md) · [Contents](README.md#table-of-contents) · [12. Chat and the chat bot →](12-chat-and-the-chat-bot.md)
<!-- nav:end -->
