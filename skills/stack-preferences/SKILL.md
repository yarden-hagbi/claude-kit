---
name: stack-preferences
description: How the user likes to build software and what they usually use - backend, database, LLM calls and agents, frontend, monorepo and tooling, deployment and CI/CD, observability, testing, mobile, git, project management - with the best practices that go with each choice. Use when starting or scaffolding a project, creating its repo, picking a library, framework, provider or tool, adding a new capability or surface to a project, setting up deployment or CI, or whenever a "what should we use for this?" decision comes up.
---

# Stack preferences

How the user likes to build software and what they usually use, decided in advance, so a new project starts without explaining it again. Each area file holds the choices for that area, why each one was made, and, where there is a real trigger, when to deviate from it.

## When it applies

Any choice you would otherwise make alone or ask about: a library, a framework, a database, a provider, a host, a CI setup, a repo setting, a way of working. It applies to new projects and to new parts of existing ones.

It does not override what is already there. In a project whose stack is already set, or whose own instructions say otherwise, match the project. If it is unclear which applies, ask.

## Principles

These hold in every area, whatever file you read.

- **Use a maintained library before writing your own.** Before writing code for a solved problem, whether a component, a util, a middleware, a script, a CI step or a client for an API, look for a maintained library or tool and use it. Hand-rolled code for a solved problem is code you have to own.

## How to use it

1. Read the file for the area you are working on, not all of them.
2. Work from the preferences. They are the starting point, not something to argue again each time.
3. Still weigh what fits. When you think something else is better for this project, because it meets a "deviate when" condition or for another concrete reason, say so with the reason and ask before switching. Never switch silently.
4. When an area has no preference for the choice at hand, choose by current best practice, say that no preference exists for it yet, and offer to add one.
5. No version pins. These are choices of library, not of version; use the current stable version at install time.

## Areas

| File | Covers |
|---|---|
| [backend.md](references/backend.md) | Language, server framework, databases, cache, jobs and queues, validation, config, auth, API layer and shape, LLM calls and agents |
| [frontend.md](references/frontend.md) | Web framework, routing, data fetching, state, forms, tables, styling, i18n and RTL |
| [monorepo-and-tooling.md](references/monorepo-and-tooling.md) | Repo layout, package manager, shared packages, TypeScript config, lint and format, local dev |
| [deployment-and-ci.md](references/deployment-and-ci.md) | Hosting, infrastructure as code, CI/CD |
| [observability.md](references/observability.md) | Logging, error tracking, uptime, tracing, metrics and alerts, database backups, product analytics |
| [testing.md](references/testing.md) | Test tools, what gets tested and how |
| [mobile.md](references/mobile.md) | When to go native, framework, navigation, styling, components, data and auth |
| [git.md](references/git.md) | Branches, PRs, merging, approvals, commit messages, new GitHub repo settings |
| [project-management.md](references/project-management.md) | Where the roadmap and decisions live, what the README links to |

## Adding an area or a preference

This skill lives in the user's hagbi-claude-plugin repo and is installed as a plugin, so the installed copy is overwritten on update. Change it in the repo, through a PR.

- A new preference goes in its area's file: the choice and one line on why it beat the alternative. Add a *deviate when* only when there is a real trigger for reconsidering it.
- Say what to use and why, not how to set it up. The how changes, so it comes from the tool's current docs.
- A new area gets its own file under `references/` and a row in the table above.
