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

An admin can add rule scripts, and a director can push exporter scripts. Both run on the server, as its service account. Give the admin flag and the director role only to people who may run commands there.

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

One admin who can sign in always remains. Give another account the flag before you take the last one's.

The email is the account's git identity. A push must carry it as the author email. Without one, it is `<user>@yars.local`.

Two accounts cannot share an email. People change their own in **Settings › Account**.

A new name may not differ from another only in letter case (`Alice` beside `alice`). A deleted account's name stays taken.

## Accounts on the command line

Run these on the server, as the service account. They work while the server runs. Passwords come from standard input.

```sh
echo 'change-me-now' | yars useradd --data /srv/yars --role reviewer --email bob@example.com bob
yars users --data /srv/yars
yars role --data /srv/yars bob director
yars admin --data /srv/yars bob on
echo 'a-new-password' | yars passwd --data /srv/yars bob
yars unlock --data /srv/yars bob
yars disable --data /srv/yars bob
yars enable --data /srv/yars bob
yars userdel --data /srv/yars bob
```

A piped password is temporary: the next login on the website asks for a new one. Until then git and tokens refuse the account. On a terminal, without the `echo`, `useradd` and `passwd` ask twice, and that password stays.

`passwd` ends the account's sessions; its tokens stay.

`disable` is the usual way to take access away. The name and the work stay, and `enable` brings the account back.

`userdel` deletes the account, its sessions and its tokens. The name stays taken for good. What the account did stays under its name. It is taken off the drafts and the findings in verification it had not signed off; the command prints those left without a reviewer. The website has no delete; it disables.

`admin … off`, `disable` and `userdel` refuse the last admin who can sign in.

The [Command-Reference](Command-Reference) lists every command.

## Passwords and lockouts

A password has at least 10 characters and at most 72 bytes, on the website and from the command line.

People change their own in **Settings › Password**. It needs the current one. The account's other sessions end; its tokens stay.

Git keeps the old password in its credential helper. Sign in to git again after a change.

Five wrong passwords lock the user name for 15 minutes. This counts the website and git over HTTP. Each failed login is a line in the service log.

A failed token never locks an account.

**Admin › Users** shows the lockout's end time. **Unlock** ends it now, as `yars unlock` does.

A login ends when it is not used for the days set in **Admin › System › Retention** (14 by default), and 30 days after it was made at the latest.

## Tokens

People make their own tokens in **Settings › Tokens**. A token is for MCP or for Git. The form asks for the person's password. See [AI-Agents-MCP](AI-Agents-MCP) and [Working-with-Git](Working-with-Git).

A token is shown once. Its owner gets a "Token expiring" notification before it expires.

**Admin › Tokens** lists every token, with its number and actions. **Revoke** ends one at once.

On the server: `yars token add`, `yars token list` and `yars token revoke`. `token add` makes a token that expires after 90 days.

## The Admin pages

| Tab | What |
|---|---|
| Users | Accounts, roles, flags, lockouts |
| Rules | Check rules, Require Check, Check runs at once, Rule pack, the Test bench; see [Rules-and-Checks](Rules-and-Checks) |
| Structure | Sections, details rows, severities, report sections, CVSS standard values |
| AI | The AI provider, model, key, prices and spend limit |
| System | Health, Backup, Retention, AI usage, Restore, Operations, Server, Current state, Log |
| Activity | The audit log, and the signed-in sessions, each revocable |
| Tokens | Every token, each revocable |

Webhooks have no tab. They are at `/admin/webhooks`, also linked from **Settings › Developers › Webhooks**.

**Structure** refuses to drop a name that findings or templates still use. Change those first. A renamed section or details row is renamed in the rule targets too.

**Retention** sets how many days the audit log, check runs and sessions are kept. Check runs also covers finished webhook deliveries and notifications; an unread one stays at least 90 days.

**Operations** syncs the engagement pointers, rebuilds the index, and lists what still needs `yars migrate`.

**Current state** shows what the server does now: checks, deliveries, mails, live streams, locks. **Log** shows the last 200 warnings and errors, and can turn on the debug level for 15 minutes. `yars status` shows the same on the server.

Some settings have no page. `base_url`, `smtp.*` and `log.*` live in `.yars/config.yaml` only.

To change them, a director with the admin flag edits that file in a main clone and pushes it. An edit on the server's disk is undone at the next start. A key YARS does not know stops the start. See [config.md](https://github.com/abno525/yars/blob/master/docs/config.md).

## Notifications

Notifications appear in the app, in the inbox. They go by email too, when the server can send mail.

Each person picks the channels per event in **Settings › Notifications**:

| Event | When |
|---|---|
| Returned to me | A reviewer returns your finding |
| Review requested | A finding you review is submitted, you are added as its reviewer during verification, or a change voided your sign-off |
| Taken back | The author takes back a finding you review |
| Unassigned | You are taken off the reviewers of a finding in verification |
| Reply in my thread | Someone replies in your chat thread |
| New thread | Someone starts a thread on your finding |
| Signed off | A reviewer signs off your finding |
| Approved | Your finding is approved |
| Reverted | A finding you wrote or review goes back a step, or is restored after a withdrawal |
| Withdrawn | A finding you wrote or review is withdrawn |
| Reported | A finding you wrote or review is marked reported |
| Mentioned | Someone writes `@you` in a chat or on the team board |
| Check finished | Someone else's check run of your finding ends |
| Retest assigned | A retest was made for you |
| Token expiring | One of your tokens is about to expire |

The simple workflow has no review. Its list is Reply in my thread, New thread, Completed, Reverted, Withdrawn, Reported, Mentioned, Check finished, Retest assigned and Token expiring.

Admins also get **Webhook off** when a webhook is switched off. It is in app only, and nobody can turn it off.

### Mail settings

Email needs `smtp.host`, `smtp.from` and `base_url` in `.yars/config.yaml`:

```yaml
base_url: https://yars.example.com
smtp:
  host: mail.example.com
  port: 587
  from: yars@example.com
  username: yars
  password_env: YARS_SMTP_PASSWORD
```

The password comes from the environment variable that `password_env` names. The name starts with `YARS_`. See [Deployment](Deployment#secrets).

Mail goes over TLS: port 465, or STARTTLS on any other port. A relay on the same machine can take mail without TLS, with `smtp.plain_local_relay: true`.

An account's notices within one minute go as one mail.

`smtp.link_only: true` keeps the client's words out of mail: the mail holds the event and a link only.

`base_url` makes the links in mail and webhooks whole. No mail is sent without it.

Without mail settings, the Email column is hidden. A person without an email gets in-app notifications only.

Details: [config.md](https://github.com/abno525/yars/blob/master/docs/config.md#mail).

## Webhooks

A webhook is a URL, the events it takes, its engagements and its payload. YARS POSTs each event as JSON.

| Event | Fires when |
|---|---|
| `finding.status_changed` | A workflow step |
| `finding.created` | A new finding |
| `finding.updated` | A change to a finding's content |
| `finding.reviewers` | Reviewers added or removed |
| `finding.retest_result` | A retest result changes |
| `finding.merged` | A finding is merged into another |
| `chat.posted` | A chat message |
| `chat.resolved` | A thread is resolved or reopened |
| `export.sent` | A send to a destination |
| `check.finished` | A check run ends |
| `engagement.created` | A new engagement or retest |
| `engagement.archived` | An engagement is archived or reopened |
| `engagement.team` | Someone joins or leaves a team |

**Engagements** is a list, or All engagements. **Payload** is Metadata (IDs, states, names and times; no text) or Full. A new webhook starts with no engagement and Metadata.

Each request is signed with the webhook's secret: `X-YARS-Signature` is an HMAC of `X-YARS-Timestamp`, a dot and the body. Check it, and refuse an old timestamp. `X-YARS-Event-ID` is the same on every try.

The secret is shown once. **New secret** replaces it. **Send test** sends one signed `ping`.

A delivery that fails is tried again, 12 times over about three and a half hours. **Redeliver** sends one again. After 5 deliveries given up in a row, the webhook is switched off and every admin is told.

The payloads and a signature check are in [webhooks.md](https://github.com/abno525/yars/blob/master/docs/webhooks.md).

## Backup and restore

A git clone holds the findings only. Accounts, workflow state, chat and check results are in the database. Back up with `yars backup`.

```sh
yars backup --data /srv/yars --out /backups/yars-2026-11-23.zip
```

It works while the server runs. The file must not exist yet, and must be outside the data folder. A backup is of one moment: a change that lands while it is taken is left out.

`--key` adds the key that decrypts the stored AI key, personal keys and webhook secrets. Keep such a backup as safe as the server.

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
