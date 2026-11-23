# Administration

Admins look after accounts and the server's settings. The admin flag is separate from the role.

## Roles and the admin flag

| Role | In short |
|---|---|
| pentester | Writes findings and submits them |
| reviewer | Signs off the findings assigned to them |
| director | Approves, reports, edits complete findings, runs engagements |

The [Workflow](Workflow) page has the full rights of each role.

The **admin** flag opens the Admin pages. It also lets a director push `config.yaml` and the rules. In the simple workflow every account is a director, so there the admin flag alone decides.

Any role can carry the admin flag. A director needs no admin flag to direct.

Directors and admins see every engagement. Others see the engagements whose team they are on.

Directors and admins create engagements and change their teams. Each engagement's **Settings** tab has its team.

In the simple workflow there are no roles. Every account has a director's rights; the admin flag stays separate.

## Accounts on the website

**Admin › Users** lists every account with its role, flags, tokens and lockout.

| Action | What happens |
|---|---|
| Add user | Name, email, role, admin. The password is typed or generated, and shown once. |
| Role | Changes the role (not in the simple workflow). |
| Admin | Turns the admin flag on or off. Your own stays on. |
| Disable | The account cannot sign in, and its tokens stop. You cannot disable yourself. |
| Reset password | A new temporary password, shown once. The account's sessions end. |
| Unlock | Ends a login lockout. |

A temporary password only lets the user set their own. Git and tokens refuse the account until then.

The email is the account's git identity. A push must carry it as the author email. Without one, it is `<user>@yars.local`.

Two accounts cannot share an email. People change their own in **Settings › Account**.

## Accounts on the command line

Run these on the server, as the service account. Passwords come from standard input.

```sh
echo 'change-me-now' | yars useradd --data /srv/yars --role reviewer --email bob@example.com bob
yars role --data /srv/yars bob director
yars admin --data /srv/yars bob on
echo 'a-new-password' | yars passwd --data /srv/yars bob
yars unlock --data /srv/yars bob
yars userdel --data /srv/yars bob
```

`userdel` also deletes the account's sessions and tokens. The website has no delete; it disables.

A password set with `useradd` is not temporary: the user need not change it. `passwd` ends the account's sessions; its tokens stay.

The [Command-Reference](Command-Reference) lists every command.

## Passwords and lockouts

A password set on the website has at least 10 characters.

People change their own in **Settings › Password**. It needs the current one. The account's other sessions end; its tokens stay.

Git keeps the old password in its credential helper. Sign in to git again after a change.

Five wrong passwords lock the user name for 15 minutes. This counts the website and git over HTTP.

A failed token never locks an account.

**Admin › Users** shows the lockout's end time. **Unlock** ends it now, as `yars unlock` does.

## Tokens

People make their own tokens in **Settings › Tokens**. A token is for MCP or for Git. See [AI-Agents-MCP](AI-Agents-MCP) and [Working-with-Git](Working-with-Git).

A token is shown once. Its owner gets a "Token expiring" notification before it expires.

**Admin › Tokens** lists every token. **Revoke** ends one at once.

On the server: `yars token add`, `yars token list` and `yars token revoke`.

## The Admin pages

| Tab | What |
|---|---|
| Users | Accounts, roles, flags, lockouts |
| Rules | Check rules, Require Check, the Test bench; see [Rules-and-Checks](Rules-and-Checks) |
| Structure | Sections, details rows, severities, report sections, CVSS standard values |
| AI | The AI provider, model, key and prices |
| System | Health, Backup, Retention, AI usage, Restore, Operations, Server |
| Activity | The audit log, and the signed-in sessions, each revocable |
| Tokens | Every token, each revocable |

Webhooks have no tab. They are at `/admin/webhooks`, also linked from **Settings › Developers › Webhooks**.

**Structure** refuses to drop a name that findings or templates still use. Change those first.

**Retention** sets how many days the audit log, check runs and sessions are kept.

**Operations** syncs the engagement pointers, rebuilds the index, and lists what still needs `yars migrate`.

Some settings have no page. `base_url`, `smtp.*` and `checks.max_running` live in `.yars/config.yaml` only.

To change them, a director with the admin flag edits that file in a main clone and pushes it. An edit on the server's disk is undone at the next start. See [config.md](https://github.com/abno525/yars/blob/master/docs/config.md).

## Notifications

Notifications appear in the app, in the inbox. They go by email too, when the server can send mail.

Each person picks the channels per event in **Settings › Notifications**:

| Event | When |
|---|---|
| Returned to me | A reviewer returns your finding |
| Review requested | A finding you review is submitted, or you are added as its reviewer during verification |
| Taken back | The author takes back a finding you review |
| Reply in my thread | Someone replies in your chat thread |
| Approved | Your finding is approved |
| Reverted | A finding you wrote or review goes back a step |
| Mentioned | Someone writes `@you` in a chat |
| Check finished | A check run of your finding ends |
| Token expiring | One of your tokens is about to expire |

The simple workflow has no review. Its list is Reply in my thread, Completed, Reverted, Mentioned, Check finished and Token expiring.

### Mail settings

Email needs `smtp.host` and `smtp.from` in `.yars/config.yaml`:

```yaml
base_url: https://yars.example.com
smtp:
  host: mail.example.com
  port: 587
  from: yars@example.com
  username: yars
  password_env: YARS_SMTP_PASSWORD
```

The password comes from the environment variable that `password_env` names. See [Deployment](Deployment#secrets).

`base_url` makes the links in mail and webhooks whole.

Without mail settings, the Email column is hidden. A person without an email gets in-app notifications only.

## Webhooks

A webhook is a URL and the events it takes. YARS POSTs each event as JSON.

| Event | Fires when |
|---|---|
| `finding.status_changed` | A workflow step |
| `finding.created` | A new finding |
| `finding.updated` | A change to a finding's content |
| `chat.posted` | A chat message |
| `export.sent` | A send to a destination |
| `check.finished` | A check run ends |

Each request is signed with the webhook's secret: `X-YARS-Signature: sha256=…`. The secret is shown once.

A delivery that fails is tried again, up to 6 times in all. **Redeliver** sends one again.

The payloads and a signature check are in [webhooks.md](https://github.com/abno525/yars/blob/master/docs/webhooks.md).

## Backup and restore

A git clone holds the findings only. Accounts, workflow state, chat and check results are in the database. Back up with `yars backup`.

```sh
yars backup --data /srv/yars --out /backups/yars-2026-11-23.zip
```

It works while the server runs. The file must not exist yet, and must be outside the data folder.

`--key` adds the key that decrypts the stored AI key and personal keys. Keep such a backup as safe as the server.

**Admin › System › Backup** downloads one too. Tick **Keys** for the key.

A restore always goes into a new or empty folder. It never touches the running server.

```sh
yars restore --from /backups/yars-2026-11-23.zip --data /srv/yars-restored
yars serve --data /srv/yars-restored --addr 127.0.0.1:8081
```

**Admin › System › Restore** does the same from an upload. It writes next to the data folder and shows the `yars serve` line.

Without the key in the backup, enter the stored AI and personal keys again.

[Deployment](Deployment#backups) has a nightly schedule. [Deployment](Deployment#restore-drill) has the restore drill.

## Upgrade and yars migrate

An upgrade is a new binary and a restart. The database moves to the new schema at the start. When the schema changes, a copy is kept first. See [Deployment](Deployment#upgrade).

`yars migrate` is for data folders from older YARS layouts. Those kept accounts, workflow state or chat in files.

`yars serve` refuses such a folder and names the command:

```sh
yars migrate --data /srv/yars
```

It moves them into the database and makes each engagement its own repository. Running it again changes nothing.

For such a folder, push the old clones' work before the upgrade. Clone again afterwards.
