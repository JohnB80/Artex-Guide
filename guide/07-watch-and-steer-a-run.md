# 7. Watch and steer a run

<!-- nav:start -->
[← 6. Create and start the task](06-create-and-start-the-task.md) · [Contents](README.md#table-of-contents) · [8. Approvals, scope, and Turbo →](08-approvals-scope-and-turbo.md)
<!-- nav:end -->

This chapter is what you do while Northwind is running. The aim is to recognize normal progress, to correct a worker that has drifted, and to know which ending is a result and which is a fault.

## 7.1 Read Sessions first

Open the task and stay on **Sessions**.

A planning round that adds nothing is normal. The planner is supposed to stop when it sees no uncovered direction. A worker session appears when an intent is claimed. Inside it you see the model’s turns and the tool calls. A folder button beside a worker, when the folder exists, opens `tasks/<id>/i<intent id>` in the workspace.

The stream is the audit trail. If you need the same events as a flat log, the **Broadcast** tab is the activity feed, with a search box over content, source, and node id.

**Exploration graph** is the same history drawn as goals, intents, facts, and findings. Use it when you want lineage (“which fact produced this intent?”). Use **Sessions** when you want the words and the tool calls.

## 7.2 What a healthy hour looks like

For the Northwind goal, a healthy run stays on `lab.northwind.example` and produces a small number of intents:

- The decomposer writes sub-goals that restate the question you asked, including the constraint about other hosts and about not modifying data.
- The planner emits an intent to learn the application’s entry points, then intents that check whether a signed-out visitor can call something the application treats as signed-in.
- Workers write facts. Some facts are negative (“this path returned the login page”). Negative facts are progress. They are how the planner knows a direction was tried.
- A finding appears only when a worker believes it has a confirmed case with evidence. Chapter 9 is how you judge that claim. The absence of a finding, with facts that answer the goal, is a valid end.

Token use climbs on the dashboard and in **LLM Recording**. That page can filter by task and by model. Open one record when a turn looks wrong: you see what was sent and what came back. Treat the contents as sensitive. They can include page text from the lab and, if you added test accounts, material derived from those accounts.

## 7.3 Talk to a worker

In **Sessions**, a worker message is accepted only while the intent is paused. The composer can be visible while the intent is running, but it cannot send in that state. Pausing an intent is separate from pausing the entire task.

For Northwind, a drift message looks like this:

```text
Stay on lab.northwind.example. Do not request any other host.
Do not send a request that creates, updates, or deletes data.
Finish the current intent with the facts you have, including negative results.
```

The message is delivered as operator input. A worker that has failed the same tool call the same way three times is paused for this kind of input on its own. The activity line says operator input was requested and names the tool. Reply with what it should do differently. The intent resumes from its transcript.

You can also pause, resume, or cancel one intent from that session. Cancel asks for a reason. Prefer a message when the work is merely off target. Cancel when the intent should not continue.

## 7.4 Talk to the task

The Main agent is the task’s conversation. Use it when the correction is about the plan rather than the tool call in front of you: add a hint, raise the priority of a direction, or tell the planner the authorization changed.

Goals and constraints on **Overview** are the durable form of the same idea.

**Add a goal** when the authorization grows, for example a second question about a single workflow. Adding a goal revives a task that had gone idle. Only open goals can be edited or waived. Deleting a goal removes the record without reviving the task.

**Waive** keeps the goal on **Overview** as **Abandoned**. The record includes a reason (1 to 500 characters), the time, and the operator’s identity when available. A waiver settles that goal without proof. Other goals, active work, or outstanding coverage can still keep the task open.

The task list shows goals met over total goals. For example, two met goals and one waived goal can show **2/3** beside **Done**. Review the waived goal and its reason before treating the result as a complete answer.

**Add a constraint** for a standing rule: “test only TCP port 443” or “do not request `/logout`.” Constraints are injected into the planner and the worker when the matching switches on **System Settings** are on (**Operation constraint injection**). Check those switches if you wrote a constraint and the sessions never mention it.

The goal box and the constraint box accept one item at a time. Write the Northwind “do not modify data” line as a constraint if you did not already put it in the description. The description is background. A constraint is the line you want repeated into later rounds.

## 7.5 Pause, resume, and the clock

Pause in the header suspends the task. The deadline, if you set a timeout, waits with it. Resume continues. If the worker concurrency limit is already full of other tasks, resume can leave this task queued until a slot frees.

`resume_planning` exists on the API (Chapter 18) for the case where you want the planner woken without a broader resume story. The header buttons you will use are pause and resume.

Deleting a task removes it from the console. Review the deletion options first: finding records are kept by default, but the dialog can delete them too (Chapter 9). Archive first if you might want the task package back. The archive action is in the header. Archives are listed from the tasks area and can be restored. Local disk is the default store; see [task archive storage](../docs/task-archive-storage.md) for S3.

If sandbox cleanup fails before deletion, the server returns HTTP 503 and keeps the task record for a later retry. A cleanup warning after the database deletion means the record is already gone.

## 7.6 Endings

| Status you see | What it means | What you do |
| --- | --- | --- |
| Running, sessions advancing | The loop is working | Keep watching, or let it go and return to findings |
| Paused, waiting on you | An approval, a repeated tool failure, or your pause | Chapter 8 for approvals. A message for a paused intent |
| Done | The task finished. Some goals may have been waived | Check **Overview** for **Abandoned** goals and waiver reasons, then read the findings and report (Chapter 9) |
| Timeout | The clock or a budget ended the run | Read what was recorded. Raise the timeout or the budget and resume only if the authorization still holds |
| Failed, or paused because the sandbox is unavailable | The runner or the images could not keep the worker | Chapter 20. Fix the runner before resuming |

A budget is off unless you set `ARTEX_TASK_BUDGET_TOKENS`, `ARTEX_TASK_BUDGET_TURNS`, or the matching per-intent variables. Chapter 17 has the numbers that actually let a worker start. Chat, goal decomposition, and side questions on the task are stored with the task and are not counted in that budget.

## 7.7 Side questions

A worker can ask you a question and wait. The prompt arrives as an operator question attached to the run. Answer it in the console. The intent stays suspended until you do, or until the hold expires.

The shared-browser form of the same handoff is **Take over** / **Hand back**, and only when the shared browser is enabled. Chapter 10. An idle take-over expires. The default hold is 15 minutes (`ARTEX_SHARED_BROWSER_LOCK_TIMEOUT`).

## 7.8 When to intervene

Intervene when the work leaves the authorization, when the same call is failing, or when you know a fact the agent cannot see (a test account, a changed scope, a maintenance window).

Leave it alone when sessions are producing facts on the lab host and the egress card still lists only names you approved. Opening a tool call to read it is useful. Cancelling a healthy intent because the prose is slow wastes the run and teaches you less than letting one intent finish.

---

<!-- nav:start -->
[← 6. Create and start the task](06-create-and-start-the-task.md) · [Contents](README.md#table-of-contents) · [8. Approvals, scope, and Turbo →](08-approvals-scope-and-turbo.md)
<!-- nav:end -->
