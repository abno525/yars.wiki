# Concepts

## The data folder

One folder on the server holds everything. `yars init` creates it.

The folder is the main git repository. Each engagement inside it is a git repository of its own.

```text
/srv/yars/                         main repository   /git/yars
├── .gitmodules                    one entry per engagement
├── .yars/
│   ├── config.yaml                severities, sections, CVSS, AI, mail, workflow
│   ├── rules/                     check rules and their scripts
│   ├── exporters/                 export destinations and their scripts
│   ├── templates/                 finding templates
│   ├── yars.db                    the database (never in git)
│   └── secret.key                 encrypts stored keys and secrets (never in git)
└── engagements/
    └── acme-web/                  engagement repository   /git/e/acme-web
        ├── engagement.yaml
        ├── report/                executive summary, scope, methodology
        └── findings/
            └── F-001-sql-injection-in-login/
                ├── finding.md
                └── attachments/
                    └── login-request.png
```

Do not edit files in the data folder by hand. At the next start the server undoes changes to committed files. Files you add stay out of git; in an engagement's `findings/` folder, the next start removes them.

Change settings on the Admin pages, or push them.

## Repositories

| Repository | Clone URL | Holds |
|---|---|---|
| Main | `https://<server>/git/yars` | `.yars/` settings, one submodule per engagement |
| Engagement | `https://<server>/git/e/<id>` | `engagement.yaml`, report sections, findings |

Sign in with your YARS account, or use a Git token as the password.

Directors and admins can clone every engagement. Others can clone only the engagements they are on.

You push findings inside an engagement. The server moves the engagement pointers in the main repository itself.

Only directors push `.yars/`. `config.yaml` and the rules also need the admin flag. A pushed setting takes effect at once.

Details: [Working with Git](Working-with-Git) and [git.md](https://github.com/abno525/yars/blob/master/docs/git.md).

## A finding

A finding is a folder: `findings/F-001-<slug>/`. It holds `finding.md` and an `attachments/` folder.

`finding.md` starts with YAML front matter. Then comes one `##` section per configured section.

```markdown
---
id: F-001
title: SQL injection in login
severity: high
cvss: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N
author: alice
cvss_reasons:
  PR: Any signed-in user can send the request
  C: The query returns other users' records
  I: The query can change records
details:
  Location: POST /login, parameter user
assets:
  - host: app.example.com
    port: "443"
---

## Description

The `user` parameter reaches the SQL query unescaped.

![login-request.png](attachments/login-request.png)

## Impact

…
```

| Key | Holds |
|---|---|
| `id` | `F-001`; the folder name starts with it |
| `title` | One line |
| `severity` | Must match the CVSS vector's rating, when there is a vector |
| `cvss` | A CVSS 3.1 vector |
| `author` | The account that wrote it; it never changes |
| `cvss_reasons` | A reason per metric. Any metric may have one; Submit needs one for each value off the standard |
| `details` | The details rows: Location, Cause, Result, … |
| `assets` | Hosts and URLs, each with an optional port and note |

The sections come from `sections` in `config.yaml`. The defaults are Description, Impact, Steps to Reproduce, Remediation and References. See [config.md](https://github.com/abno525/yars/blob/master/docs/config.md).

The file holds content only. Status, reviewers and sign-offs are not in it. A push that adds them is refused.

The front matter is one `key: value` per line. A push with text before the first `##` heading is refused: no page shows it.

Attachments are images and text files. A section links to them as `attachments/<name>`.

On the website you edit one part at a time: the title, a section, the details, the CVSS or the assets. **Edit all** opens them all; **Save all** writes the changed ones in one commit.

Each save is a commit, authored by you. Fix with AI commits as `AI for <you>`.

A template is a Markdown file in `.yars/templates/`. A new finding can start from one. Every account changes templates on the website; see [templates.md](https://github.com/abno525/yars/blob/master/docs/templates.md).

## What the database holds

The database is `.yars/yars.db` on the server. It is never committed, so a clone has none of this.

| Kind | What |
|---|---|
| Accounts | Usernames, emails, roles, the admin flag, password hashes, sessions, lockouts |
| Tokens | Git and MCP tokens, stored hashed |
| Workflow state | Status, reviewers, sign-offs, approvals, return and withdraw reasons, retest links and results |
| Teams | Who works on which engagement; which engagements are archived |
| Chat | Finding threads, replies, resolved threads, workflow events |
| Team board | Leads and their threads |
| Checks | Check runs, their results, dismissals, stored script and AI results |
| Notifications | In-app notifications; each person's choice of channels |
| Webhooks | Webhooks and their deliveries |
| Exports | Export history; the page or issue each finding became |
| Settings | The workflow set at init, the AI provider, Require Check, retention; personal keys, encrypted |
| Records | The activity log, AI usage, redactions and purges |

`.yars/secret.key` encrypts the stored AI key, personal keys and webhook secrets. It stays on the server too.

A backup (`yars backup`, or the download on Admin › System) saves git and the database together. See [Deployment](Deployment).

## The index

The server keeps a row per finding in memory: status, severity, author, reviewers, open threads.

Lists, filters, search and the inbox read it. An engagement's rows reload when its repository or its state changes.

Admin › System can rebuild the index.

## Engagements

An engagement is one test for one client. Every finding belongs to exactly one engagement.

`engagement.yaml` holds the name, client, type, source, start and end dates. The type is `pentest` or `retest`; it is fixed at creation. `ai: off` keeps the engagement's findings away from the AI provider.

The team is in the database. Pentesters and reviewers see only engagements they are on. Directors and admins see all.

The team decides access on the website, over git and over MCP alike.

Directors and admins create engagements and change their teams. Directors archive and reopen them. An archived engagement is read only.

Each engagement has report sections in `report/`. The defaults are Executive summary, Scope and Methodology.

## Retests

A retest is a new engagement seeded from an old one. A director starts it and picks the findings to copy: complete and reported ones only.

Each copy starts as a draft, linked to its original. The source engagement is never changed.

A retester is optional. If named, they become the author of every copy and join the team.

The source's team works on the retest too.

Each copy needs a result: fixed, partially fixed or not fixed. Submit is refused without one.

Whoever may edit the copy sets the result. That is any team member in draft or verification, a director after that.

## Workflow state

A finding moves draft → verification → complete → reported. It can also be withdrawn. See [Workflow](Workflow).

The website shows one more step: **signed off**. That is a finding in verification whose assigned reviewers have all signed off.

Signed off is never stored. Git, MCP and webhooks report such a finding as verification.

The simple workflow has three steps: draft → complete → reported.

## Chat

Each finding has a chat. A thread can sit on one section, and can be resolved.

`@name` in a message notifies that person. Check results open threads too, from `yars`.

The writer of a message may edit or delete it.

Every workflow step appears in the chat, with its reason when it has one.

## Team board

Each engagement has a team board. It holds leads (L-001, …): things the team is still looking into.

A lead has its own thread and a state: open, analyzing, confirmed, info or dismissed.

**Make finding** turns a confirmed or info lead into a draft finding. The lead and the finding then link to each other. The lead's title and host can no longer change.

Make finding copies the lead's title, host, severity and first message. Nothing else copies a lead's text into a finding.

The board lives in the database only. It never reaches git, exports or clones.
