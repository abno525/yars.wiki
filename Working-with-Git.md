# Working with Git

Each engagement is a git repository. Clone it, write findings in Markdown, push. The server checks every push as the website checks a save.

## Repositories

| Repository | URL | Holds |
|---|---|---|
| Main | `https://yars.example.com/git/yars` | The settings (`.yars/`) and one submodule per engagement |
| Engagement | `https://yars.example.com/git/e/<id>` | `engagement.yaml`, `report/*.md` and `findings/` |

Workflow state, chat, check runs and notifications are not in git. They live in the server's database.

**Settings › Developers › Git** shows both URLs with your user name in them.

## Sign in

Git asks for a user name and a password. The user name is your YARS user name. The password is one of these:

| Password | Notes |
|---|---|
| Your YARS password | Wrong ones count toward the lockout: 5 tries, then 15 minutes. |
| A git token (`yars_…`) | **Settings › Tokens › New token**, Use for: Git. The form asks for your password. A failed token never locks the account. |

A git token works only with its own account's user name. Its limits apply to git too:

| Token setting | Effect on git |
|---|---|
| Read only | Clones and fetches, never pushes. |
| Create findings | Pushes new finding folders. |
| Edit findings | Pushes every other change. |
| Selected engagements | Reaches those engagement repositories only, not the main one. |
| Run checks | Lets `yars lint --staged --all` run script and AI rules. |

An admin can make one on the server: `yars token add --data /srv/yars --kind git alice`. It expires after 90 days unless `--days` or `--expires` says otherwise.

An account with a temporary password first sets its own on the website. That is an account added on **Admin › Users**, one given a new password there, and one whose password was piped to `yars useradd` or `yars passwd`. Until then git answers `set a new password first (log in on the website)`, and its tokens are refused.

Let git keep the login. The pre-commit hook needs it too:

```sh
git config --global credential.helper store   # or cache, or your keyring helper
```

## Clone

The main repository lists every engagement as a submodule. You can fetch only those whose team you are on.

The **Clone** panel on the Engagements page gives you a command made for your account. `c` copies it.

Directors and admins (in simple mode, everyone) clone every engagement at once:

```sh
git clone --recurse-submodules https://carol@yars.example.com/git/yars findings && cd findings &&
git submodule foreach -q git switch -q main
```

Anyone else names their own engagements. The others stay empty folders:

```sh
git clone https://alice@yars.example.com/git/yars findings && cd findings &&
git submodule update --init engagements/2026-11-acme-webapp &&
git submodule foreach -q git switch -q main
```

Each line but the last ends with `&&`. A failed paste stops there, instead of running the rest in the current folder.

Git checks submodules out on a detached HEAD. The last line puts each engagement on `main`. Without it, your commits land on no branch.

| Task | Command |
|---|---|
| Pull | `git pull` at the top, then `git submodule foreach -q git pull -q` |
| Add a new engagement | `git submodule update --init engagements/<id>`, then the `switch` line. Directors and admins may leave out the path. |
| Taken off an engagement you have | `git submodule deinit engagements/<id>`, then delete `.git/modules/engagements/<id>`. Commits you did not push there go too. |

`git pull --recurse-submodules` and `git submodule update` detach the engagements again. Run the `switch` line after them.

Or clone one engagement directly, with no main repository:

```sh
git clone https://alice@yars.example.com/git/e/2026-11-acme-webapp
```

A git token limited to some engagements cannot clone the main repository. Clone each engagement directly.

With either kind of clone, git may print `warning: redirecting to …`. Nothing is redirected; the clone is whole.

## Write a finding

A finding is a folder in `findings/`. Its name starts with the finding's ID.

```text
2026-11-acme-webapp/
├── engagement.yaml
├── report/
│   └── executive-summary.md
└── findings/
    └── F-006-sql-injection-in-search/
        ├── finding.md
        └── attachments/
            └── shot.png
```

`finding.md` is YAML front matter, then one `##` section per heading:

```markdown
---
id: F-006
title: SQL injection in search
severity: high
cvss: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N
author: alice
details:
  Location: https://app.example.com/search
---

## Description

The `q` parameter reaches the SQL query unescaped.

![shot.png](attachments/shot.png)

## Remediation

Use bound parameters.
```

Use the next free ID. The `author` of a new finding must be you.

Status, reviewers and sign-offs are not keys of the file. A push that adds them is refused.

Write the front matter one `key: value` per line, from the first column. Indent the lines of a longer value. Put no text between the front matter and the first `##` heading: no page shows it, so a push with it is refused.

The section names come from **Admin › Structure**. The defaults are Description, Impact, Steps to Reproduce, Remediation and References.

Attachments are images or text files. Names use letters, digits, `.`, `_` and `-`. No file may exceed 10 MB.

## Push

Commit and push inside the engagement. Each engagement is its own repository.

```sh
cd findings/engagements/2026-11-acme-webapp
git add findings/F-006-sql-injection-in-search
git commit -m "F-006: SQL injection in search"
git push
```

The server moves the engagement pointers in the main repository itself. Run `git pull` in the main clone before you push settings there.

## What the server checks

| Check | Rule |
|---|---|
| Branch | Only `main` can be pushed. No other branch, no branch delete. |
| Each commit | Checked on its own. A later commit does not repair an earlier one. |
| Author | The commit's author email is your account's email. |
| Paths | Findings in the engagement repository; a finding's other files in its `attachments/`. |
| Values | As the website takes them: one-line title, a CVSS 3.1 vector, severity matching the vector, valid assets. |
| Workflow | In verification: only its reviewers and directors. Complete, reported or withdrawn: only a director. |
| Deletes | Only a director deletes a finding. |
| Archived | An archived engagement is read only. |
| Settings | `.yars/`, `README.md` and `.gitignore` need a director. `config.yaml`, everything under `.yars/rules/` and `.gitattributes` also need the admin flag. Names are checked in any case: `.yars/Rules` is refused. |
| Engagement | `engagement.yaml` as the Settings tab takes it. Its `ai` key is `on` or `off`. |
| Check rules | Pattern, built-in and script rules run on each changed finding. |

Only the parts a commit changes are checked. You can still edit a finding that already broke a rule.

## How a refusal reads

The server prints one `yars:` line per problem, then git reports the rejection:

```text
remote: yars: commit 1a2b3c4: authored by alice <alice@laptop.local>, but the account alice has the email alice@example.com; run git config user.email alice@example.com, then git commit --amend --reset-author (or rebase older commits)
To https://yars.example.com/git/e/2026-11-acme-webapp
 ! [remote rejected] main -> main (pre-receive hook declined)
```

Each line names the commit, and the file when there is one. Fix that commit:

- the last commit: `git commit --amend`;
- an earlier one: `git rebase -i <hash>~1`, and mark it `edit`.

Up to 50 problems are listed, then their count.

The check rules print their own lines:

| Line | Push |
|---|---|
| `… check <rule> (error): <message>` on a finding in verification, complete or reported | Refused |
| `… check <rule> (error; blocks Submit): <message>` on a draft | Accepted |
| `… check <rule> (warning): <message>` | Accepted |
| `… check <rule> (could not run): AI rules run with Check on the finding page, not on push` | Accepted |

AI rules do not run on a push. Press **Check** on the finding page for them.

## Common refusals

| Message | Do |
|---|---|
| `authored by …, but the account … has the email …` | `git config user.email <account email>`, then `git commit --amend --reset-author` |
| `refs/heads/wip: only refs/heads/main can be pushed` | `git push origin wip:main` |
| `! [rejected] main -> main (fetch first)` in the main clone | The server moved the pointers: `git pull`, then push again |
| `engagement pointers are managed by the server` | Push inside the engagement; `git pull` in the main clone |
| `findings live in the engagement's own repository` | Commit inside `engagements/<id>` |
| `not allowed here; a finding's files go in findings/<finding>/attachments/` | `git mv` the file into `attachments/` |
| `severity … does not match the CVSS vector` | Write the severity the message names |
| `workflow state is managed in YARS, not in the file` | Delete the workflow keys |
| `text before the first section heading is not shown or exported` | Move the text under a `##` heading, or close a code fence left open |
| `the front matter must be written one key per line` | One `key: value` per line; indent the lines of a longer value |
| `F-005 is in verification; only its reviewers (bob) and directors can change it` | bob returns it, or bob pushes the change |
| `F-005 is complete; only a director can change it` | Ask a director |
| `files over 10 MB are not accepted` | Rebase the file out of the commit |
| `brings back x.png, which was purged` | Clone the engagement again and redo the change |
| `this token can fetch but not push` | Use a token with Create or Edit findings |
| `this token cannot create findings` | The token lacks Create findings; use one that has it |
| `this token cannot edit findings` | The token lacks Edit findings; use one that has it |
| `this token is not valid for this repository` | The token is limited to other engagements |
| `not a member of this engagement` | Ask a director to add you to the team |
| `set a new password first (log in on the website)` | Sign in on the website once and set your password |
| `authentication required` | Wrong password or token; after 5 wrong passwords, wait 15 minutes or ask an admin |

The full list is in [git.md](https://github.com/abno525/yars/blob/master/docs/git.md#push-rules).

## Check before you commit

```sh
yars hook install --data findings
```

This puts a pre-commit hook in every engagement repository of the clone. Run it once per clone. Run it again when a new engagement arrives.

Each commit then sends its staged `finding.md` files to the server. The server checks them with the pattern and built-in rules, so the commit does not wait. Nothing of it is kept on the server.

```text
findings/F-006-sql-injection-in-search/finding.md error title-no-trailing-dot: The title must not end with a dot (".") [title]
yars: 1 errors, 0 warnings in 1 findings (commit not blocked)
```

The hook never blocks a commit. When the server cannot be reached, it says `nothing checked`. The push is checked anyway.

The hook uses the login git saved for the clone and never asks for one. Set a credential helper, then run `git fetch` once.

The hook runs the `yars` binary that installed it. Keep that binary where it is. A release binary works; you need no Go.

A pre-commit hook of your own is kept. The install prints the line to add to it.

## yars lint

| Command | Checks |
|---|---|
| `yars lint --staged` | What is staged, on the server, as the hook does. Exits 1 on errors, 3 when the server could not be asked. |
| `yars lint --staged --warn-only` | The same, always exit 0. This is the hook's line. |
| `yars lint --staged --all` | The same, plus script and AI rules, as Check runs them. A git token needs Run checks for them. |
| `yars lint --data findings` | Every finding of the clone, pattern and built-in rules, on your machine. |
| `yars lint --data findings --all 2026-11-acme-webapp/F-006` | One finding, script and AI rules too. |

`--all` on a clone runs the rule scripts of the clone and sends text to the AI provider.

AI rules use the provider in `config.yaml` (`ai.*`), with its key from your environment. A provider set on **Admin › AI** stays on the server; the AI rules are then skipped with a warning.

## Settings by push

Directors can change `.yars/` from a main clone. Some paths also need the admin flag:

| Path | Who |
|---|---|
| `.yars/config.yaml` | Directors with the admin flag |
| `.yars/rules/` | Directors with the admin flag |
| `.yars/exporters/` | Directors; a service's address, target and key variables also need the admin flag |
| `.yars/templates/` | Directors. On the website, every account changes templates |
| `README.md`, `.gitignore` | Directors |
| `.gitattributes` | Directors with the admin flag |

In the simple workflow every account is a director, so the admin flag alone decides.

An accepted push takes effect at once, as a save on the Admin pages does.

A purge rewrites an engagement's history. After a director's **Purge from history**, clone that engagement again.

See also: [Workflow](Workflow), [Rules-and-Checks](Rules-and-Checks), [AI-Agents-MCP](AI-Agents-MCP).
