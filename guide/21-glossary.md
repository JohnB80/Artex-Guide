# 21. Glossary

<!-- nav:start -->
[← 20. When something looks wrong](20-when-something-looks-wrong.md) · [Contents](README.md#table-of-contents) · [22. Where to read more →](22-where-to-read-more.md)
<!-- nav:end -->

Terms are defined the way this guide uses them. The code’s names are in parentheses when a log line or a JSON field uses a different word.

**Activity.** One recorded event on a task: a tool call, a gate flip, a Turbo switch, a message. The **Broadcast** tab and `GET /api/exploration/activity`.

**Agent.** A role with a prompt, a tool list, and a run limit. Built-in roles include the goal decomposer, planner, worker, main agent, retester, Auto, and Penetration Testing.

**Allowlist (egress).** The domains and CIDRs the task’s egress proxy will connect to. Operator-approved scope and operator task allow rules. Shown on **Task egress**.

**Anchor.** A link from an exploration-graph node to an asset. How coverage knows which intent touched which host.

**Approval.** A held tool call or target. Decided by a person, a rule, the model judge, the system, or Turbo. Stored so it can be audited.

**Asset.** A node in the shared graph: root domain, subdomain, address, service, application, or endpoint.

**Asset interception.** A block or allow rule over assets, global or per task. Separate from command interception and from the egress allowlist.

**Bearer token.** The JWT from `POST /api/auth/login`, sent as `Authorization: Bearer`. Seven days, tied to a session row.

**Budget.** Optional caps on tokens and turns for a task or for one worker run. Near the cap the task wraps up.

**Company.** The owner of a scope. Linking a company to a task snapshots assets and, when the scope rows are operator-approved, feeds egress.

**Constraint.** A standing instruction on a task, injected into the planner or the worker when those switches are on.

**Coverage.** Which in-scope assets or frontier cells have been tested. On by default. **Goal** mode can finish with coverage still open. **Coverage** mode runs until cells are closed or waived.

**Egress proxy.** The per-task proxy that allows or denies the worker’s outbound connections and writes `egress.jsonl`.

**Engagement.** The authorized job. In this guide, the Northwind lab assessment. ARTEX’s unit of work for that job is a task.

**Evidence.** A finding keeps its own snapshot of a bound request and response. Verification checks quotes against the stored body. Deleting the original traffic leaves the snapshot intact.

**Exploration graph.** The per-task graph of goals, intents, facts, findings, and hints.

**Fact.** An observation written back from a worker, including a negative result. A fact is not a finding.

**Finding.** A claimed vulnerability with severity, triage status, report stage, and a separate verification badge.

**Goal.** A question the task should answer. A goal is met when its proof passes the checks. An operator can also waive an open goal with a reason. The task can finish with that goal marked **Abandoned**. Chapter 7.

**Intent.** One unit of work the planner emits and a worker claims.

**Interception rule.** An allow, ask, or deny rule on tool input. Argv rules match a simple command prefix.

**Judge.** The fallback model that decides calls no rule settled. Its decisions are marked `model`.

**MCP.** Model Context Protocol. A way to attach external tools, or to expose ARTEX to an external client. Chapter 14.

**Never-list.** Addresses the egress proxy refuses even when scope is broad: loopback, link-local, cloud metadata addresses, protected management ranges, the sandbox networks, and the NAT64 form of denied IPv4 ranges. Chapter 3.

**noa.** Experimental context compaction. Off by default. Chapter 19.

**Noise profile.** A rate, burst, and jitter setting for HTTP clients ARTEX itself uses. Off by default. Not a security boundary.

**Operator.** The person signed in as `ARTEX`, or a chat-bot user on an allowlist you configured.

**Panel.** The `artex` process: console, API, and the holder of the keys. It does not run worker commands when the sandbox is required.

**Pin.** The addresses recorded when a target was approved. Later calls compare against the pin. Revoke it when the authorization ends.

**Planner.** The role that reads the graphs and adds intents for uncovered directions.

**POE level.** Proof strength from 0 to 4 on a finding. Verification as **Verified** requires 3 or higher, plus a bound body the quotes match.

**Recording proxy.** The panel service behind **Traffic**. Compose publishes port 8788 on host loopback. With capture on, eligible panel requests and, on supported builds, worker HTTP exchanges can appear in **Traffic**. See Chapters 2, 3 and 10.

**Runner.** `artex-runner`. The only service that holds the engine socket and creates per-task containers.

**Sandbox.** The default mode (`ARTEX_SANDBOX=required`): each task gets a worker container and an egress proxy. `off` is the explicit degraded mode.

**Scope.** The names and addresses an engagement covers. Company scope, task scope, and the egress allowlist are related and are not the same list. Chapter 8.

**Scope grant.** A target the gate allows because an operator-approved grant already covers it, without a fresh prompt.

**Session (agent).** A planner or worker transcript on the task’s **Sessions** tab.

**Session (login).** The server-side row behind a JWT. Logout and password change revoke it.

**Side question.** A question from a run that suspends the intent until you answer or the hold expires.

**Skill.** A `SKILL.md` the agent may load. Instructions, not an extra privilege.

**Target gate.** The check on targets a tool call declares. On for a scoped task unless you turn it off. Passing it does not add a host to the egress allowlist.

**Task network.** The internal network that holds one task’s worker and its egress proxy. The worker has no other route. Chapter 3.

**Task.** One assessment run: description, goal, chain, scope, graphs, and sessions.

**Turbo.** A per-task switch. Ordinary approvals are recorded as automatic accepts. Deny rules and persistent changes still wait.

**Verification.** The machine check on a finding (`verified`, `unverified`, `blocked`, `not_assessed`, `false_positive`). Separate from triage status.

**Worker.** The role that executes one intent. Also the container that role’s commands run in, when the sandbox is required.

**Workspace.** The files under the data directory, especially `tasks/<id>`, opened from **Workspace** or from the task header.

---

<!-- nav:start -->
[← 20. When something looks wrong](20-when-something-looks-wrong.md) · [Contents](README.md#table-of-contents) · [22. Where to read more →](22-where-to-read-more.md)
<!-- nav:end -->
