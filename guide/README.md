# ARTEX User Guide

This guide takes you from a first signed-in session to a working understanding of ARTEX: what the product is doing while a task runs, how you steer it, and where each control in the console fits.

It describes the ARTEX behavior in this checkout, including changes listed as **Unreleased** in the [changelog](../CHANGELOG.md). Where a feature is partial, experimental, or not built, the chapter says so. Installation is assumed to be finished. Day-to-day configuration is included. For installation, use [INSTALL.md](../INSTALL.md) or the [Podman deployment docs](../podman/README.md). For maintenance, see [docs/OPS.md](../docs/OPS.md).

## Who this guide is for

You can sign in to a running ARTEX panel. You are responsible for an assessment you are allowed to run: a lab you operate, or a system covered by a written authorization. You do not need to have used ARTEX before.

You do need a working language model profile before a task can explore. Chapter 5 sets that up. Container engines, the Model Context Protocol (MCP), and model providers are explained only far enough to operate ARTEX, with a pointer when you want the upstream documentation.

The console is translated. This guide uses the English labels.

## What you are allowed to do with it

ARTEX drives real tools against real hosts. Use it only on systems you are authorized to test, inside the scope that authorization names, and within the impact limits that authorization sets. The running example in this guide is a fictional lab, `lab.northwind.example`. Substitute a host you are allowed to test. The name `example` is reserved for documentation and will not resolve to a system you should attack.

This guide explains how to operate the product. It does not reproduce scanner playbooks, exploit steps, or proof-of-concept code. Each built-in skill is described by purpose, with the path of its `SKILL.md`.

## How the book is organized

Read it in order the first time. Later, use the table of contents as a reference.

| Part | Chapters | What you get |
| --- | --- | --- |
| Orientation | 1–4 | What ARTEX is, what is running, how the panel, sandbox, and graphs cooperate, and how the console is laid out |
| The Northwind assessment | 5–9 | One authorized lab engagement, from an empty company to a triaged finding |
| The rest of the console | 10–16 | Traffic, assets, chat, agents, skills, tools, MCP, guardrails, and administration |
| Reference | 17–22 | Configuration you can still change, a worked HTTP API, unfinished work, faults, a glossary, and where the other docs live |

Chapters 5 through 9 follow one engagement, **Northwind Analytics**. Later chapters refer back to it when a screen is easier to understand against a task you have already seen.

## Conventions

**Bold** text is a label you can click or read in the English console, such as **New task** or **System Settings**.

A command that differs by engine is shown twice:

```bash
# Docker, from the repository root
docker compose logs artex --tail 50
```

```bash
# Podman, from the repository root
podman compose --env-file .env -f podman/compose.yml logs artex --tail 50
```

When a step lives entirely in the browser, the engine does not matter.

Callouts:

- **You should see** describes the result of a procedure.
- **Still in development** marks work this tree has not finished.
- **Adjust** marks a setting you change after install, and what that change affects.

Command examples and application paths refer to the ARTEX application checkout, not this documentation-only repository. Linked reference documents are included here where appropriate.

## A note on the two engines

The same console and HTTP API serve Docker and Podman. Use the same chapters for either engine. For host commands, use the Compose files and overlays from your installation; image contents and lifecycle helpers can vary by build. [Chapter 2](02-the-running-system.md) covers those differences. [Chapter 19](19-still-in-development.md) separates the verified Podman engine operations from the outstanding end-to-end coverage.

## Table of contents

1. [What ARTEX is](01-what-artex-is.md)
2. [The running system](02-the-running-system.md)
3. [How the parts work together](03-how-the-parts-work-together.md)
4. [The console](04-the-console.md)
5. [Prepare the engagement](05-prepare-the-engagement.md)
6. [Create and start the task](06-create-and-start-the-task.md)
7. [Watch and steer a run](07-watch-and-steer-a-run.md)
8. [Approvals, scope, and Turbo](08-approvals-scope-and-turbo.md)
9. [Findings, evidence, and reports](09-findings-evidence-and-reports.md)
10. [Traffic, the browser, and the workspace](10-traffic-browser-and-workspace.md)
11. [Assets, coverage, and sync](11-assets-coverage-and-sync.md)
12. [Chat and the chat bot](12-chat-and-the-chat-bot.md)
13. [Agents, skills, and tools](13-agents-skills-and-tools.md)
14. [MCP](14-mcp.md)
15. [Guardrails](15-guardrails.md)
16. [Administration](16-administration.md)
17. [Configuration after install](17-configuration-after-install.md)
18. [The HTTP API](18-the-http-api.md)
19. [Still in development](19-still-in-development.md)
20. [When something looks wrong](20-when-something-looks-wrong.md)
21. [Glossary](21-glossary.md)
22. [Where to read more](22-where-to-read-more.md)

<!-- nav:start -->
[Start reading: 1. What ARTEX is →](01-what-artex-is.md)
<!-- nav:end -->
