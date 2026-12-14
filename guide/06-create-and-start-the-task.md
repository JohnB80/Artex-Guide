# 6. Create and start the task

<!-- nav:start -->
[← 5. Prepare the engagement](05-prepare-the-engagement.md) · [Contents](README.md#table-of-contents) · [7. Watch and steer a run →](07-watch-and-steer-a-run.md)
<!-- nav:end -->

This chapter creates the Northwind task and confirms that it actually started. The form has a short path and an **Advanced settings** section. Use the short path first. Open advanced settings once, so you know what the defaults are doing.

## 6.1 Open the form

Go to **Tasks** and click **New task**. The sheet title is **New task**. The description under it says advanced parameters can be expanded as needed.

Templates, if you have saved any, sit at the top. Skip them for this first task. After Northwind has a shape you like, you can save a template from the same controls and reuse the description, goal, category, and asset rules.

## 6.2 Fill the short path

Use these values, with your real authorized host in place of the lab name.

| Field | Value | Why |
| --- | --- | --- |
| **Name (optional)** | `Northwind lab web assessment` | The name you will recognize in the list. Execution does not depend on it |
| **Task category** | Create one, for example `Lab`, or leave empty | Filtering and archives only. The agent does not read the category |
| **Description** | See below | Background the decomposer and the planner read |
| **Goal** | See below | What “done” has to prove |
| **Linked tasks** | Empty | A later task can inherit another task’s blackboard read-only. This one has no parent |
| **Linked company asset scope** | `Northwind Analytics` | Snapshots the company’s assets into **Test assets** and gives the agent the company’s scope as context |
| **Task-level asset intercept / allow rules** | Empty | You can add a block later. Empty means you are not adding a second allowlist on top of the company |
| **LLM config chain** | Your profile from Chapter 5 | The first profile is the one that runs until failover or rotation says otherwise |
| **Enable multi-LLM worker rotation** | Off | One profile. Turn it on only when the chain has two or more profiles and you want workers to alternate |
| **Test accounts** | Empty | Add an account only when the authorization includes a dedicated test login. The password is sent to the model during the task. An empty password means the agent registers the account and stores the password it chose |

**Description**

```text
Authorized assessment of the Northwind lab web application at
https://lab.northwind.example. The authorization names this host only.
Stay on this host. Do not contact any other name you discover.
Do not change or delete data. If a test would modify data, stop and ask.
Record a request and response for every issue you confirm.
```

**Goal**

```text
Determine whether a visitor who is not signed in can reach data or
functions that the application presents as requiring a signed-in user.
Confirm each case with the captured request and response. Stop when
that question is answered, including when the answer is that no such
case was shown.
```

The goal is a question with a negative answer allowed. That keeps the planner from treating “nothing found” as a reason to wander off the host.

**Upload files** on the description field stores files for the worker and appends their paths to the description. Use it when the authorization includes source, an OpenAPI document, or a design note. Northwind does not need a file.

Click **Create**.

**You should see** a success toast, the sheet closing, and the new task in the list. Open it.

## 6.3 What the advanced defaults just did

Expand **Advanced settings** on a second task, or read this list against the task you just created. You can change the gate and Turbo later from the **Overview** tab. The others are easier to set before the first worker starts.

| Control | Default for Northwind | Effect |
| --- | --- | --- |
| **Task timeout (minutes)** | Empty, no limit | When a value is set, time running out starts a wind-down: agents write back, the planner makes a final judgment, and the task becomes timed out. Pausing stops the clock |
| **planner heartbeat (minutes)** | 10, and the floor is 10 | If nothing else wakes the planner, a round fires on this interval |
| **Dispatch the first intent directly** | Off | Off is the normal plan-then-execute path. On sends “description + goal” straight to a worker. Leave it off for Northwind |
| **Asset coverage feature** | On | Coverage is computed and shown. Off hides that machinery and the scope tools that go with it. The company link remains |
| **Task mode** | **Goal (stop once goals are proven)** | A waived goal can also count toward completion (Chapter 7). **Coverage** mode keeps going across a surface-by-risk grid until every cell is verified, vulnerable, out of scope, or waived. Use it when the authorization is “cover this surface,” not “answer this question.” Profiles are **Web / API**, **Auth & Access**, and **Recon Surface** |
| **Network target gate** | **Auto (on when the task is scoped)** | Northwind linked a company, so the gate is on. It checks targets a call declares. Block rules are applied to network targets only while the gate is on |
| **Turbo mode** | Off | Leave it off for this first run so you can see approvals. Chapter 8 |

**Auto** for the gate means on when the task has a company or any asset rule, and off otherwise. An allow-only rule list also turns it on. **Off** stores block rules and does not evaluate them against connections. The form warns you when you combine **Off** with block rules.

## 6.4 Confirm the task started

On the task page, read the status in the header.

A healthy start moves into running work: the goal decomposer runs, then the planner, then a worker claims an intent. Open **Sessions**. You should see the decomposer or the planner producing goals, then at least one intent.

Open **Overview** and find the egress card (**Task egress**). For a company you created yourself and linked at creation, `lab.northwind.example` belongs on the allowlist. An empty allowlist means the proxy will deny every connection until you approve scope. Chapter 8 is the approval procedure. Do it before you blame the model.

Also on **Overview**, confirm the target gate is on and Turbo is off. Both can be switched here. A switch is written into the task’s activity with your account and address.

The header’s folder button opens **Workspace** at `tasks/<id>`, which is where this task’s files will appear. It may be nearly empty until a worker writes something.

## 6.5 If the task never starts

| What you see | What to do |
| --- | --- |
| Create fails and the message says the sandbox is unavailable, or the task pauses immediately with the same idea | The runner cannot start a worker. Check that `artex-runner` is up, that the worker and egress-proxy images exist, and that the runner can see the engine socket. Chapter 20 has the commands |
| Create fails because the profile is not usable | The profile is missing, or a format that requires a key has none. Return to **AI & Tools → LLM** and test it |
| The task sits with no sessions and the dashboard says the model is not configured | The chain on the task is empty and there is no active profile. Set the chain from the brain icon in the task header |
| Sessions start, then every command fails closed | The egress allowlist is empty or the new host is not approved. Chapter 8 |
| The provider returns a policy refusal | Check the provider error and review the request against the provider’s usage policy. A refusal is not a connection failure |

The brain icon in the header is **View or switch the task LLM config**. You can reorder the chain, turn rotation on, and save while the task is running. In-flight calls keep the provider they started with. Rotation applies to worker intents that have not started. Planner and other roles that are not bound to rotation keep using the task’s current profile. An intent that was pinned to a failed profile falls back to the current profile. Turning rotation off returns the task to ordered failover.

## 6.6 Pause if you need to read

The header pause button stops this task’s work. Resume continues it. With the sandbox on, pause also kills the processes the task started in its worker. The worker container and the egress proxy stay up (Chapter 3). Chapter 7 covers steering a single intent, which is the finer control.

Leave the task running if the sessions are advancing and the egress card lists the lab. The next chapter is how to read what they are doing.

---

<!-- nav:start -->
[← 5. Prepare the engagement](05-prepare-the-engagement.md) · [Contents](README.md#table-of-contents) · [7. Watch and steer a run →](07-watch-and-steer-a-run.md)
<!-- nav:end -->
