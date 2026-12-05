<p align="center"><img src="https://raw.githubusercontent.com/wiki/abno525/yars/images/hero.svg" alt="YARS: pentest reports in Markdown, kept in git" width="100%"></p>

<p align="center"><b>Yet Another Reporting System.</b> One finding, one Markdown file. A web app on top.</p>

## What it is

YARS tracks the findings of penetration tests, from first draft to the client's report.

Each finding is a Markdown file in git. The server keeps the repositories and serves clones and pushes itself.

A web app sits on top. People write, discuss, review and export findings there.

Accounts, workflow state and chat live in the server's database. [Concepts](Concepts) shows what goes where.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/abno525/yars/images/screenshot.png" alt="An engagement's findings in YARS" width="100%"></p>

## Who it is for

| Setup | Workflow |
|---|---|
| A small pentest team | Pentesters write, reviewers sign off, a director approves. |
| One or two people | Simple mode: draft → complete → reported, no roles. |

The workflow is chosen once, at `yars init`. Read [Assumptions](Assumptions) before you adopt YARS.

## Three ways in

<p align="center"><img src="https://raw.githubusercontent.com/wiki/abno525/yars/images/paths.svg" alt="Git, MCP and Review" width="100%"></p>

| Way | For | How |
|---|---|---|
| **Review** (the website) | Everyone | Write, discuss, sign off and approve in the browser. |
| Git | People who prefer their own editor | Clone an engagement, edit `finding.md`, push. The server checks every commit. |
| MCP | AI agents | An agent reads and writes findings as you, with your rights. |

All three follow the same rules. A push or an agent cannot do what the website would refuse.

## Pages

| Page | Covers |
|---|---|
| [Concepts](Concepts) | The data folder, repositories, findings, the database, engagements, retests |
| [Assumptions](Assumptions) | What YARS expects, what it leaves out, limits worth knowing |
| [Getting Started](Getting-Started) | Install, set up a data folder, first account, first finding |
| [Workflow](Workflow) | Statuses, roles, sign-off and approval, simple mode |
| [Using the Web App](Using-the-Web-App) | Inbox, findings list, finding page, chat, team board, templates |
| [Working with Git](Working-with-Git) | Clone, edit, commit, push; push rules; the pre-commit hook |
| [AI Agents (MCP)](AI-Agents-MCP) | Connect an agent, tokens, tools, what agents may do |
| [Rules and Checks](Rules-and-Checks) | Pattern, built-in, script and AI rules; Check; Fix with AI; AI off per engagement |
| [Reporting and Exports](Reporting-and-Exports) | Report sections, downloads, destinations |
| [Administration](Administration) | Accounts, roles, tokens, settings, notifications, webhooks |
| [Deployment](Deployment) | Service, Docker, HTTPS, backup, restore, upgrade, logs |
| [Command Reference](Command-Reference) | Every `yars` command |
| [FAQ](FAQ) | Short answers to first questions |

Exact keys and formats are in the [reference docs](https://github.com/abno525/yars/tree/master/docs).
