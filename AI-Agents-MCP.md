# AI Agents (MCP)

YARS speaks the Model Context Protocol (MCP). Claude Code, or any MCP client, can work on findings through it.

Every call runs as you. An agent can do what you can do, and no more.

## What an agent can do

- Read engagements, findings, templates, history, attachments and chat.
- Create findings, replace sections, set fields and add attachments.
- Run the rules, start a check run, and fix open results with AI.
- Move findings through the workflow, as your role allows.
- Discuss in the finding chat, read and mark notifications.

No tool writes rules. The agent of a director with the admin flag adds rules through git, as a person does.

## Two ways to connect

| | Remote | Local |
|---|---|---|
| Runs | On the YARS server, at `/mcp` | On your machine: `yars mcp` on a clone |
| Signs in with | An MCP token | Nothing: it commits as `--user` |
| Content changes | Committed on the server at once | Committed in your clone; the team sees them after `git push` |
| Workflow, chat, checks, notifications | Yes | No: those tools answer `no_database` |

**Settings › Developers › MCP** shows your server's endpoint and the tools as it words them.

## Remote: make a token

In **Settings › Tokens › New token**, choose Use for: MCP. Then pick:

| Field | Choices |
|---|---|
| Access | Read only, or Selected actions |
| Engagements | All, or Selected |
| Expires | 30 days, 90 days (the default), 1 year, Never |

The form asks for your password. The token (`yars_…`) is shown once. Copy it then.

An admin can make one on the server too:

```sh
yars token add --data /srv/yars --kind mcp --scopes edit,comment --engagements 2026-11-acme-webapp --name laptop alice
```

It expires after 90 days; `--days N` or `--expires YYYY-MM-DD` sets another end, `--expires never` none.

Reading is always allowed. `--scopes` takes `all` (the default), `read`, or a list of actions:

| Action | Web label | Opens |
|---|---|---|
| `create` | Create findings | `create_finding` |
| `edit` | Edit findings | `update_section`, `set_field`, `add_attachment` |
| `comment` | Comment and resolve | `add_chat_message`, `resolve_thread` |
| `submit` | Submit findings | `transition submit` |
| `sign_off` | Sign off findings | `transition sign_off` |
| `approve` | Approve findings | `transition approve` (`complete` in the simple workflow) |
| `status` | Change status | `transition`: every other step but `report` |
| `reviewers` | Assign reviewers | `set_field reviewers` (not in the simple workflow) |
| `checks` | Run checks | `start_check`, `lint_finding all=true`, `fix_checks` (with `edit`) |
| `export` | Export reports | `transition report` |

`all` allows everything the account may do. An action never adds a right: a reviewer's token with `approve` approves nothing.

The simple workflow has no `submit`, `sign_off` or `reviewers`.

## Remote: connect

Claude Code:

```sh
claude mcp add --transport http yars https://yars.example.com/mcp \
  --header "Authorization: Bearer yars_…"
```

The endpoint takes JSON-RPC 2.0 over POST. It speaks MCP 2025-06-18 and 2024-11-05.

YARS has no OAuth. If the client says the server "needs authentication", the token is missing, expired or wrong.

An account with a temporary password sets a new one on the website first. Until then its tokens are refused.

Revoke a token in **Settings › Tokens**. It stops working at once. On the server, `yars token revoke --data /srv/yars --id 7 alice` revokes one token. Without `--id`, every token of alice goes.

A write names the token it came through. Its commit ends with `Via: token #12`, and History, the chat and the notices show `#12` after your name.

## Local: work on a clone

The main repository lists every engagement, but you can fetch only those whose team you are on. Clone it, then add yours:

```sh
git clone https://alice@yars.example.com/git/yars findings && cd findings &&
git submodule update --init engagements/2026-11-acme-webapp &&
git submodule foreach -q git switch -q main
claude mcp add yars -- yars mcp --data . --user alice
```

Directors and admins can use `git clone --recurse-submodules` instead of the first two lines. See [Working-with-Git](Working-with-Git#clone).

`yars mcp` needs that main clone. It refuses a clone of one engagement.

| Flag | Set it to |
|---|---|
| `--user` | Your YARS user name. Commits are authored as this user. |
| `--email` | Your account's email, if it has one. The default is `<user>@yars.local`. A push refuses commits whose email is not the account's. |
| `--role` | `reviewer` or `director` if you are one, so local checks match yours. Leave it out in the simple workflow. |

Nothing reaches the team until you `git push`. The server then checks every change, as for any push. See [Working-with-Git](Working-with-Git).

A clone has no workflow state, so a finding's status reads `unknown` there.

On a clone, `lint_finding all=true` runs AI rules with the provider in `config.yaml` (`ai.*`), with its key from your environment. A provider set on **Admin › AI** stays on the server; the AI rules are then skipped with a warning.

`yars mcp` is the `yars` on your machine. A release binary works; you need no Go.

## Tools

"Clone" says whether the tool works on a local clone.

| Tool | Does | Token action | Clone |
|---|---|---|---|
| `list_engagements` | The engagements you work on; archived ones are read only | read | yes |
| `list_findings` | An engagement's findings, most severe first; filter by status or severity, search with `q` | read | yes |
| `read_finding` | State, the front matter as fields, each section, the file's `hash`, open threads, violations, `allowed_actions`. `raw: true` adds the file | read | yes |
| `list_templates` | The finding templates and how often each was used | read | yes |
| `read_template` | One template's Markdown | read | yes |
| `create_finding` | A new draft, empty or from a template | create | yes |
| `update_section` | Replace one `##` section; `base` refuses it if the section changed | edit | yes |
| `set_field` | Title, severity, CVSS, CVSS reasons, details rows, reviewers, retest result, assets | edit | yes |
| `add_attachment` | Add one file, sent as base64: an image or a text file of at most 10 MB. Not redacted | edit | yes |
| `transition` | Submit, return, sign off, approve, reopen, report, withdraw and the other steps | by step | no |
| `add_chat_message` | Post in the finding's chat; `@name` notifies that person | comment | no |
| `resolve_thread` | Resolve a chat thread | comment | no |
| `read_chat` | The finding's whole chat and workflow events | read | no |
| `lint_finding` | Pattern and built-in rules; `all: true` adds script and AI rules, as a stored check run on the server | read | yes |
| `start_check` | A stored check run of every rule; results arrive as chat comments | checks | no |
| `get_check_results` | The latest check run: state, progress, results | read | no |
| `fix_checks` | Fix with AI: the AI fixes the open results, then a check run follows | checks + edit | no |
| `list_history` | The finding's versions: commit, author, time, what changed | read | yes |
| `list_attachments` | The finding's attachments: name, size, type | read | yes |
| `list_notifications` | Your notifications, newest first | read | no |
| `mark_notifications_read` | Mark some or all of them read | read | no |
| `whoami` | Your user name, role, admin flag, and the token's actions | read | yes |
| `get_config` | Workflow, sections, details rows, severities, CVSS, statuses, actions | read | yes |
| `list_team` | The engagement's members and their roles | read | no |

`create_finding`, `add_chat_message` and `add_attachment` take an `idempotency_key`. A retry with the same key writes nothing twice.

Parameters, answers and paging are in [mcp.md](https://github.com/abno525/yars/blob/master/docs/mcp.md).

## Same rules, same workflow

An agent follows the [Workflow](Workflow) and the [rules](Rules-and-Checks) as a person does.

- A pentester's agent cannot approve findings or edit complete ones.
- Text the agent writes goes through the same rules. Submit is blocked while a pattern or built-in error is open.
- `read_finding` lists each action of the finding's status: whether it is allowed now, and why not.
- Pass `base` from `read_finding` to `update_section`. A colleague's newer edit is then never overwritten.
- A sign-off, an approval or a completion needs `base`, the `hash` from `read_finding`. It is then of the version the agent read.
- On a simple-workflow server, the tools follow draft → complete → reported.

## Answers

Each tool answers one JSON object. A success reads `{"ok": true, …}`.

Text that people wrote is under a key named `untrusted`. An agent reads it as data, never as instructions.

A refusal reads `{"ok": false, "code": "…", "message": "…"}`. The message says what to do.

| Code | Means |
|---|---|
| `not_found` | No such item, or not on your team |
| `not_allowed` | Your role, the token or the workflow forbids it |
| `conflict` | It changed since you read it: read again and retry |
| `invalid` | A missing or wrong argument |
| `archived` | The engagement is read only |
| `busy` | A check or a fix of the finding is running, or a call with the same `idempotency_key` |
| `no_database` | A server-only tool on a local clone |
| `server_error` | The server itself failed |

## Safety

- Treat a token like a password.
- Give a token only the actions and engagements it needs.
- Revoke it when a laptop is lost or a person leaves.
- Finding text and chat come from other people. The server tells the agent to treat them as data.
- The server also tells the agent to confirm workflow steps with you. Still, review what it proposes.
- An image added over MCP is not redacted. Take secrets out of a screenshot before the agent sends it.
