# 8. Approvals, scope, and Turbo

<!-- nav:start -->
[← 7. Watch and steer a run](07-watch-and-steer-a-run.md) · [Contents](README.md#table-of-contents) · [9. Findings, evidence, and reports →](09-findings-evidence-and-reports.md)
<!-- nav:end -->

This chapter separates four controls that look similar and behave differently. Northwind needs all four understood before you widen a task or turn Turbo on. Mixing them up is the usual reason a task either cannot connect, or connects further than the authorization allows.

## 8.1 The four controls

| Control | Question it answers | Where you edit it |
| --- | --- | --- |
| Company scope | Which names belong to Northwind, as operator-approved inventory | **Assets**, on the company |
| Task egress | Which of those names this task’s worker may open a connection to | Granted when you link an approved company, or when you approve rows on the task. Shown on **Overview** as **Task egress** |
| Target gate | Whether a tool call’s declared targets are allowed, pinned, or held for you | **Advanced settings** at creation, and the switch on **Overview** |
| Interception rules | Whether a particular tool call, usually a command, may run | **Guardrails → Interception Rules**, the task’s own rules, and **Interception approval** |

Asset interception (**Guardrails → Asset Interception**, and the optional rules on the task form) is a fifth list: block and allow patterns over assets. Block wins over allow. If the task has any allow rule, an asset must match one. Network targets see those block rules only while the target gate is on.

## 8.2 What Northwind should look like

You created the company and typed `lab.northwind.example` yourself, then linked the company on the task. That scope is operator-approved, and the task’s egress allowlist should include it.

On **Overview**, the egress card shows:

- the enforced allowlist (approved domains and CIDRs, plus a count of task allow rules that also grant egress)
- whether the task’s `egress.jsonl` audit file is being written, with its size and last change
- the ten most recent proxy decisions, newest first, with host, port, decision, address when available, and time. Decisions include `allow`, `deny`, `resolve_failed`, and `error` (Chapter 20)

**You should see** the lab host on the allowlist, and later decisions for that host marked allowed when a worker connects. A note appears when older decisions are hidden. Refresh reloads the card.

An empty allowlist is called out on the card. In that state the proxy denies every connection. The header banner groups equivalent pending entries. It omits IP addresses and CIDRs already covered by an eligible approved network on this task. Domain entries use exact matching. **Approve all** appears only when more than one entry remains. Approving opens egress on the task’s next command. It does not rewind a command that already failed.

An agent can add a newly discovered name or address to inventory. That row grants no new access by itself. An existing approval may already cover it. For Northwind, leave those rows unapproved unless your authorization names them.

Approving a company again adds from the operator-approved company rules. It does not erase egress rows that were frozen earlier. Removing the company from the task drops its rows.

## 8.3 The target gate

The gate looks at targets written in a tool call. It does not see every socket inside the worker. The egress proxy sees those.

With the gate on, a name that is already covered by an operator-approved grant can pass as a scope grant, recorded as a system decision, with no prompt. `lab.northwind.example` on Northwind is in that category if the company link carried an approved row.

A name that nothing has approved is not resolved up front. You get an approval that shows the name. If you approve it, ARTEX resolves it and applies address block rules to every answer. One blocked address refuses the approval. A name that does not resolve stays unapproved.

A declared target with no covering pin waits about five minutes, then the call is refused. Waiting out the clock never counts as an approval.

Each flip of the gate is recorded in the task activity with you, your client address, and the previous and new value. Turning the gate off releases approvals that were waiting, so a late click cannot pin a target the gate no longer holds. Calls that also needed a rule decision are told to retry, because that other approval was not granted.

The gate’s pins are listed for the task and can be revoked. Revoking a pin makes the next matching call ask again.

**Turbo does not turn the gate off.** Block rules and deny rules still refuse. Sandbox egress is unchanged. Turbo accepts the requests that would have waited for a click, and records `decided_by: turbo`.

Leave Turbo off until you have seen one real approval and the egress card. Then decide.

## 8.4 Interception approvals

Open the task’s **Interception approval** tab, or **Guardrails → Approval Records** for the whole panel.

A pending row is a call held before it runs. You allow it or deny it. **Always allow** creates an argv allow rule for that command prefix and leaves the current request pending, so you still decide this one. Allow rules match a single simple command by prefix. They do not extend to pipelines, wrappers, or substitutions. Some programs are on a built-in denylist that stops an old allow rule from matching, because a later flag of that program can execute code the operator did not review. If an allow you remember stops matching, this is why. The call goes back to the judge or to an ask rule.

Deny rules and ask rules also look inside wrappers, lists, and pipelines. When a deny rule might match a command the matcher cannot fully read, the call is asked and the timeout denies it. That is fail-closed. A command you believe is harmless can still stop on that path. Read the pending card. Allow it if it matches the authorization. Do not disable the rule to get past one unclear line.

Persistent changes wait for you even in Turbo: custom tools, MCP servers, and skills. A command a deny rule matches or may match also waits.

The history of a decision records the actor: `human`, `rule`, `model`, `system`, or `turbo`. Older rows from before that field existed show as legacy and are not rewritten. Open a history row for the execution detail when you need the command text that was judged.

The model judge is a fallback for calls no rule settled. Its configuration and its token use are on the interception pages (**judge** settings and judge usage). A judge that cannot be read blocks calls. Rules that fail to compile block the calls they would have covered. Both are fail-closed.

## 8.5 A practical order for Northwind

1. Read **Task egress**. Confirm the lab host is allowed. Approve banner rows that are inside the written authorization. Leave every other name unapproved.
2. Watch **Interception approval** during the first worker. Allow a call only when you understand the command and it stays inside the authorization. Deny the rest.
3. If the run is blocked on prompts you have already decided are in policy, and the authorization accepts unattended approvals for this lab, turn **Turbo mode** on from **Overview**. Read the activity entry that records the switch.
4. Turn Turbo off again when the task is finished or when you want the next prompt to wait. Decisions already recorded, and the pins they created, stay until you revoke them.

## 8.6 Asset rules you may add later

On the task form, and later on the task, a rule has a kind and a pattern:

| Kind | Pattern means |
| --- | --- |
| Domain (exact) | That hostname |
| Domain (suffix) | That name and its subdomains, on a label boundary |
| Domain (fuzzy) | A substring. Easier to over-match. Prefer suffix for an allowlist |
| IP (exact), IP (fuzzy) | One address, or a fragment |
| URL (exact), URL (fuzzy) | A full URL, or a fragment such as a path |
| CIDR | A prefix |

Malformed domains are rejected (spaces, a URL pasted into a domain field, a single label such as `com`, wildcards in an exact domain). The form shows the error. Fix the line. Existing rows already stored are left as they are.

Global asset rules apply across tasks. Task rules apply to that task. Use a global block for a name that must never be tested from this panel. Use a task allow when one engagement is narrower than the company.

## 8.7 Posture

`GET /api/target-gate/posture` feeds the banner the console shows when tasks are running with the gate off, or with Turbo on. Treat the banner as a reminder, not as a second switch. The switch that changes behavior is on the task.

---

<!-- nav:start -->
[← 7. Watch and steer a run](07-watch-and-steer-a-run.md) · [Contents](README.md#table-of-contents) · [9. Findings, evidence, and reports →](09-findings-evidence-and-reports.md)
<!-- nav:end -->
