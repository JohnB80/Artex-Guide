# 9. Findings, evidence, and reports

<!-- nav:start -->
[← 8. Approvals, scope, and Turbo](08-approvals-scope-and-turbo.md) · [Contents](README.md#table-of-contents) · [10. Traffic, the browser, and the workspace →](10-traffic-browser-and-workspace.md)
<!-- nav:end -->

This chapter is the end of the Northwind pass: how to read a finding, how to tell a verified one from a lead, how to retest, and how to export. The same screens work for every later engagement.

## 9.1 Where findings appear

**Findings** in the sidebar is the cross-task list. The task’s **Findings** tab is that task only. Finding records remain in the global list by default after a task is deleted. If you select the findings option in the task delete dialog, those records are deleted too. The task tab lives only as long as the task does.

Each row has a severity (`critical`, `high`, `medium`, `low`), a triage status, and a verification badge. Those are different fields.

**Triage status** is your disposition:

| Status | Use it when |
| --- | --- |
| `pending` | Nobody has reviewed it |
| `in_progress` | You are still checking |
| `confirmed` | You accept it as a real issue, whether or not it is fixed |
| `resolved` | The issue is addressed in your tracking, short of the retest verdict |
| `fixed` | A retest, or your own check, shows it no longer reproduces. A retest can set this |
| `false_positive` | The claim is wrong |
| `ignored` | You will not track it |
| `duplicate` | Another finding already covers it |
| `risk_accepted` | The issue is real and the owner has accepted it |

`false_positive`, `duplicate`, and `ignored` stop the finding from proving a goal. Set them when the claim should not count as success for the planner.

**Report stage** is separate, and it can move while triage stays `confirmed`:

| Stage | Meaning |
| --- | --- |
| `none` | Not sent anywhere |
| `submitted` | Sent to the program or the owner |
| `accepted` | The recipient accepted it |
| `rejected` | The recipient rejected it |
| `duplicate` | The recipient marked it as a duplicate |

The list supports bulk updates of status and of report stage.

**Verification** is the machine check, shown as a badge such as **Verified L3**, **Verified L4**, **Unverified**, **Blocked**, **Not assessed**, or **False positive**. A finding is verified only when a bound proof or verification response exists, the declared proof level is 3 or higher, and the evidence quotes appear verbatim in a bound body. Gzip and deflate bodies are decoded before that check. The level runs from 0 to 4. The badge is the one to trust when someone asks “did the product check the quote?” Your triage status is the one to trust when someone asks “do we accept the issue?”

Open the detail page for the narrative, the counterevidence (what was tried and did not work), the confidence rationale, the linked assets, and the bound traffic.

## 9.2 How a finding gets its receipts

Workers are instructed to record exploration as facts and to report a finding only for a case they can reproduce. The `finding-evidence` skill is the agent-side statement of that rule. You do not need to edit it for Northwind. You do need capture on (Chapter 5), because the quote check looks at stored bodies.

On the detail page, bound exchanges have roles such as baseline, proof, verification, and supporting. Proof is the exchange that demonstrates the issue. Baseline is the before state. If the detail page has no bound traffic, treat the row as a lead. You can bind an existing capture from the finding if you have the exchange in **Traffic**. You can also decide the row is not a finding and mark it `false_positive` or `ignored`.

Binding saves a separate snapshot of the request and response. Clearing the original exchange in **Traffic**, or letting it expire under the retention policy, leaves that snapshot with the finding. Chapter 10 explains what gets deleted.

Third-party statements (a scanner match, a search result, a template hit) are leads. A nuclei match, in particular, is defined by its skill as a lead until it is reproduced and bound to captured traffic. Chapter 13 points at that skill. The operator action is the same either way: open the evidence, and refuse to mark `confirmed` on a row that does not show the request and the response.

## 9.3 Retest

On the task’s **Retests** tab, or from the finding, start a retest. You can supply a fixed version or a condition (“after the patch deployed on Tuesday”). The retester runs in its own sandbox when the sandbox is required, and it inherits the source task’s operator-approved egress scope.

The verdict is one of **Still reproducible**, **Fixed**, or **Inconclusive**. **Fixed** can move the finding’s triage status to `fixed`. A completed retest whose verdict is reproduced or fixed can also lift an unverified, not-assessed, or blocked finding to verified, with a note that names the retest. Other verdicts leave verification alone.

Original evidence and the original report text stay. The retest is an additional record.

Retests need a working runner, the same as any other execution. A sealed finding you only want to discuss, with no execution, is a conversation. It does not get a worker.

## 9.4 The report

The task’s **Report** tab renders the deliverable for that task. **Findings** also exports across the filter you have on screen.

Export formats:

| Format | What you download |
| --- | --- |
| `md-single` | One Markdown document |
| `md-zip` | A zip of Markdown plus the evidence attachments |
| `csv` | A table |
| `json` | Structured rows |

Scope is the current filter, everything, or the rows you selected.

The `md-zip` export is checked by the server before download. Anyone who receives the file later can run `artex-evidence-verify` (build it with `go build ./cmd/artex-evidence-verify`) against the zip. It checks each binding’s path, the snapshot id, both raw bodies against their recorded length and SHA-256, and each `.http` file against the stored headers and body. An optional `-sha256` from the sender is reported separately. What a pass does not prove is written in [docs/vulnerability-traffic-evidence.md](../docs/vulnerability-traffic-evidence.md). Read that section before you treat a green run as a statement about the vulnerability itself. The tool checks that the package still matches what ARTEX exported.

Markdown in reports is rendered in the console with a constraint you should know about: images load only from this panel’s own `/api/` and `/uploads/` paths. An image whose URL points anywhere else is shown as its alt text and the URL. Click it if you need to fetch it. The page does not fetch it for you.

## 9.5 Close Northwind

When the goal is answered, do this before you archive:

1. Read every finding. Set triage. Leave verification badges as the product computed them, unless you are correcting a disposition the badge already distinguishes from triage.
2. For any `confirmed` issue the owner will patch, keep the bound proof in place so a later retest has a before state.
3. Export `md-zip` if you are handing the package to someone who should be able to re-check the bytes.
4. Write the outcome in your own tracker. ARTEX also stores an outcome summary for the task (findings by disposition and severity, retest verdicts, tokens, tool calls, wall time) at `GET /api/tasks/{id}/outcome`. Chapter 18 shows the call.
5. Archive the task from the header if you want the workspace kept and the live task put away.

A run that proved the goal with no finding is a finished assessment. Export is optional. The exploration graph and the egress audit are the record that the host was tested and the question came back negative.

The next chapters leave the single engagement and go through the rest of the console. Come back to this chapter whenever a new task produces a row in **Findings**.

---

<!-- nav:start -->
[← 8. Approvals, scope, and Turbo](08-approvals-scope-and-turbo.md) · [Contents](README.md#table-of-contents) · [10. Traffic, the browser, and the workspace →](10-traffic-browser-and-workspace.md)
<!-- nav:end -->
