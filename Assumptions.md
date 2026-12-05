# Assumptions

## Team size and workflow

| You are | Init with | Workflow |
|---|---|---|
| A small team | `yars init` | Draft → verification → signed off → complete → reported |
| One or two people | `yars init --simple` | Draft → complete → reported |

The standard workflow has three roles: pentester, reviewer and director. Each role adds rights to the one before.

It needs at least two people: a director cannot approve on their own sign-off.

Simple mode has no roles. Every account has a director's rights.

Admin is a separate flag, in both workflows. It opens the Admin pages, the settings and the rules.

**The workflow is fixed at init.** A data folder cannot switch later. A push that changes it is refused.

## One server

One server runs on one data folder. Plan for one machine.

| Needs | Why |
|---|---|
| `git` 2.30 or later on the server's `PATH` | Every engagement is a git repository; YARS serves clones and pushes itself. |
| Linux | The server. Release binaries for macOS and Windows are for a pentester's machine |
| Go 1.27.2 or later (optional) | To build the binary yourself; each release has binaries |
| pandoc (optional) | PDF, Word and other pandoc exports |
| xelatex (optional) | PDF |
| An AI provider (optional) | AI rules and Fix with AI |

Details: [deploy.md](https://github.com/abno525/yars/blob/master/docs/deploy.md).

## HTTPS

YARS serves plain HTTP by default. Put a reverse proxy in front and run `yars serve --https`.

Or let YARS serve TLS itself, with `--tls-cert` and `--tls-key`.

The proxy must keep the `Host` header. Set `base_url` in `config.yaml` to the address people use. See [Deployment](Deployment#https).

## Accounts

Accounts are local: a username and a password, kept hashed in the server's database. There is no SSO, LDAP or OAuth.

Git signs in with the account's password or a Git token. MCP over HTTP needs an MCP token.

Five wrong passwords lock an account for 15 minutes. `yars unlock` ends the lockout early.

A login ends after 30 days at the latest.

The website disables an account; `yars userdel` deletes one. A deleted account's name stays taken for good.

## Backups

A git clone is not a backup. It holds findings, not accounts, workflow state, chat or check results.

`yars backup` writes everything to one ZIP. It is safe while the server runs.

Add `--key` to include the key that encrypts the stored AI key, personal keys and webhook secrets. Keep that ZIP as safe as the server.

Without it, those keys and the webhook secrets are set again after a restore.

## Trust

Rule scripts and exporter scripts run on the server, as its service account.

An admin adds rule scripts (Admin › Rules). A director adds exporter scripts, by push. In simple mode every account is a director. Give these rights only to people who may run commands on the server.

AI rules and Fix with AI send finding text to the AI provider you set. Nothing goes there without one. An engagement's AI switch keeps its findings away from the provider.

An AI rule can be talked into passing a text, and one that could not run holds nothing. Keep AI rules at warning level; put hard rules in patterns or scripts.

AI agents act as the account their token belongs to. They get its rights, no more.

## Not in YARS

| Not there | Instead |
|---|---|
| Scanner imports | Write findings on the website, in a clone, or through an agent |
| A product or asset hierarchy | Engagements are a flat list; assets are rows on a finding |
| Metrics dashboards | The engagement list counts findings; each engagement has an Overview |
| Single sign-on | Local accounts and tokens |
| Branches on the server | Only `main` can be pushed |
| Switching workflows | Choose at `yars init` |
| Writing rules over MCP | Admin › Rules, or push `.yars/rules/` |

## Known limits worth knowing

| Limit | What to do |
|---|---|
| AI rules do not run on a git push. | Press Check on the finding page. |
| Submit runs no script and no AI rule. | Check runs them; Sign off and Approve wait for it. |
| The pre-commit hook never blocks a commit. Without the server it checks nothing. | The server still checks the push. |
| An AI rule without an AI provider shows "AI checks failed" on every finding after Check. | Set a provider, or turn the rule off. Sign off and Approve are not held by it. |
| A director may sign off their own finding. A second director may then approve on that alone. | Make it a team rule if you want a third person. |
| Right after the server moves engagement pointers, a push to the main repository is refused. | `git pull`, then push again. |
| Purge from history rewrites an engagement's history. | Everyone clones that engagement again. |
| A redaction skips retest copies the redactor may not edit. | The purge page lists them; a director's redaction reaches them. |
| Confluence attachment uploads were tested against a fake server only. | Try a send to a test space first. |
| A clone of the main repository lists every engagement's ID. | Choose IDs that do not name a client. |
| Drafts of what you type stay in the browser for up to 14 days. | On a shared computer, log out. |
| The Docker image has no pandoc and no xelatex. | Build an image of your own on top of it. |

The rest are in [known-limits.md](https://github.com/abno525/yars/blob/master/docs/known-limits.md).
