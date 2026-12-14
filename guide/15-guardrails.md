# 15. Guardrails

<!-- nav:start -->
[← 14. MCP](14-mcp.md) · [Contents](README.md#table-of-contents) · [16. Administration →](16-administration.md)
<!-- nav:end -->

Chapter 8 used the brakes on one task. This chapter is the panel-wide configuration those brakes read, and the records you audit afterwards.

## 15.1 Interception rules

**Guardrails → Interception Rules** is the global list. A rule matches tool input and acts.

| Action | Effect |
| --- | --- |
| Allow | Matching calls proceed. An argv allow matches one simple command by an exact prefix of 1 to 8 tokens. Flags after the prefix still match that prefix. A different shape (a pipeline, a wrapper, a substitution) does not inherit the allow |
| Ask | The call waits on **Interception approval** |
| Deny | The call is refused. If the matcher is unsure the line is safe to ignore, you get an ask whose timeout denies |

Match kinds include a literal string, a regular expression, and an argv prefix. Argv prefixes are JSON arrays, Bash only, for example a two-element prefix for a program and a subcommand. The form help and the README’s interception section describe the shapes that do not match. When you write a rule, test it against a harmless command you expect to match and one you expect to leave alone, on a lab task, before you rely on it for an engagement.

Built-in deny rules ship for destructive operations (recursive deletion, disk overwrite, firewall flush, and similar). Upgrades may widen those seed rules in place when you have not edited the row. A rule you edited is left alone. A rule you disabled stays disabled. A rule you deleted is not recreated. Read the unreleased changelog when an upgrade’s notes mention seed version `intercept_default_rules_v6` or a later seed. That is the notice that stock rows moved.

Task-level rules, entered on the task, are evaluated with the global list. Put an engagement-specific ask on the task. Put a “never on this panel” deny on the global list.

The same page has **Model fallback approval**. That card is the model judge for commands that fall inside the interception scope and match no rule. The judge can allow, hand the call to you, or block. Its token use is on the card. Pointing it at a profile spends that profile’s quota. A deny rule you already know you need still belongs in the rule list. The judge covers the calls you have not written a rule for.

Per-tool interception settings are stored at `/api/intercept/tool-config`. The judge configuration is `/api/intercept/judge`.

## 15.2 Asset interception

**Guardrails → Asset Interception** is the global asset block and allow list. Kinds are the same as the task form in Chapter 8: exact and suffix and fuzzy domain, exact and fuzzy IP, exact and fuzzy URL, and CIDR.

Use a global block for infrastructure this panel must not test: the panel’s own host, a partner who is never in scope, a metadata address if one ever appears as an asset. The sandbox already refuses a built-in set of metadata, loopback, link-local and management-network destinations in the egress proxy. A global asset block is still worth having for names that are legal public names and are simply not yours.

Suffix rules are the right shape for “this registrable domain and its children.” Fuzzy rules match a substring. A fuzzy pattern of `.example` is broader than a suffix of `northwind.example`. Prefer suffix when you mean a boundary.

Toggle a rule off to stop it without deleting the row. The history of who needed a rule is easier to read when the row remains.

## 15.3 Approval records

**Guardrails → Approval Records** is the cross-task history. Filter by how the decision was made and by who made it. Open a row for the detail, and the execution view for the call that was judged.

Use this page at the end of an engagement to answer:

- Which commands were allowed by a person, and which by Turbo?
- Which target pins exist, and which have been revoked?
- Did a model judge allow a call you would have denied?

Revoke a target pin from the task when the authorization for that host ends. The pin is what later calls compare against. Leaving it in place means later calls to that name proceed as already approved.

Target-gate exemptions (`/api/target-gate/exemptions`) are a stored bypass list with their own history. Treat an exemption as a standing approval. Review the list when you inherit a panel someone else configured. An exemption you do not recognize is a scope decision you have not made.

## 15.4 What the sandbox enforces even when a rule is wrong

Interception reviews the call the agent submitted. The egress proxy reviews the connection the worker opens. A mistaken allow rule does not open an address the task scope does not list. A mistaken scope approval does not disable a deny rule. Turbo does not disable either one.

The gap to watch is the other direction: a rule you thought would block a command and did not, because the command was written in a shape the matcher treats as uncertain and you then clicked **Allow** without reading it. The approval record is how you catch that after the fact. Reading the pending card is how you catch it before.

## 15.5 A review habit

Once a week on a panel that runs real engagements, or at the end of each engagement on a panel that does not:

1. Read pending approvals. A pending row older than the task is a worker still blocked.
2. Read Turbo decisions for commands. Confirm each one is inside the written scope.
3. Read new allow rules, especially argv allows created with **Always allow**.
4. Read target pins and exemptions. Revoke what the authorization no longer covers.

None of these steps change a running worker until you revoke or deny. They are how the brakes stay yours.

---

<!-- nav:start -->
[← 14. MCP](14-mcp.md) · [Contents](README.md#table-of-contents) · [16. Administration →](16-administration.md)
<!-- nav:end -->
