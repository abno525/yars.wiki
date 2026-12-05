# Command Reference

`yars help` (or `-h`, `--help`) lists every command. `yars <command> -h` lists a command's flags. An unknown command is named, then the list follows.

## Before you start

**Flags come first.** Put every flag before the other arguments: `yars lint --all acme`, not `yars lint acme --all`.

**Which data folder.** A command without `--data` works on, in order:

1. `$YARS_DATA`;
2. the folder set with `yars use`;
3. the current folder.

`yars use` writes it to `$XDG_CONFIG_HOME/yars/config.yaml`, or `~/.config/yars/config.yaml`.

Some commands work on something else:

| Command | `--data` is |
|---|---|
| `seed` | Required: a new or empty folder |
| `restore` | Required: a new or empty folder |
| `mcp`, `hook install`, `lint --staged` | A clone; default: the current folder |

**Passwords** are read from standard input: `echo 'change-me-now' | yars useradd …`. At least 10 characters, at most 72 bytes. A piped password is temporary: the next login asks for a new one. On a terminal, `useradd` and `passwd` ask twice and do not show it; that password stays.

## Setup

| Command | Does | Main flags |
|---|---|---|
| `yars version` | Prints the version, the database schema and the Go release. `yars --version` does the same | |
| `yars init [--simple] <dir>` | Makes a data folder: main repository, `config.yaml`, two example exporters, database, secret key. No rules | `--simple`: the simple workflow, fixed for good |
| `yars use [<dir>]` | Sets the default data folder; without `<dir>`, shows it and where it comes from | |
| `yars serve` | Runs the website, git over HTTP (`/git/`) and MCP (`/mcp`) | `--addr` (default `:8080`); `--tls-cert` and `--tls-key` serve HTTPS; `--https` when a proxy in front serves HTTPS (Secure cookies, HSTS); `--log-level` |

`init` and `serve` need git 2.30 or later.

With no account yet, `serve` logs a setup code at each start. The first visit to `/setup` asks for it. A stop gives running requests and checks 30 seconds each.

One `serve` runs on a data folder. A second one stops at once.

## Running server

| Command | Does | Main flags |
|---|---|---|
| `yars status` | What the running server does now: checks, webhook deliveries, mails, live streams, locks, the last 200 warnings and errors. Run it as the service account | |
| `yars check` | Checks a data folder without starting a server and without changing it: git, `config.yaml`, the database, every repository, the rules and the destinations. Exit 0, 1 on a problem, 2 on a wrong command line | |

`yars check` runs beside the server. Run the new binary's `yars check` before an upgrade.

## Accounts

| Command | Does | Main flags |
|---|---|---|
| `yars users` | Lists the accounts: name, role, admin, disabled, created | |
| `yars useradd <user>` | Adds an account; password from stdin | `--role pentester\|reviewer\|director` (default pentester); `--email` (for git authorship); `--admin` |
| `yars passwd <user>` | Sets a new password, from stdin | |
| `yars role <user> <role>` | Changes the role | |
| `yars admin <user> on\|off` | Turns the admin flag on or off | |
| `yars disable <user>` | The account cannot log in; its sessions end and its tokens are refused | |
| `yars enable <user>` | Undoes `disable` | |
| `yars userdel <user>` | Deletes the account, its sessions and its tokens. The name stays taken for good | |
| `yars unlock <user>` | Ends a login lockout. Five wrong passwords lock a name for 15 minutes | |

`userdel` takes the account off the drafts and the findings in verification it had not signed off. It prints the findings left without a reviewer. Prefer `disable`: it keeps the account and its name.

`admin … off`, `disable` and `userdel` refuse the last admin who can sign in.

These commands work while the server runs.

## Tokens

| Command | Does | Main flags |
|---|---|---|
| `yars token add <user>` | Makes a token and prints it once. It works at once | `--kind mcp\|git` (default mcp); `--scopes all\|read\|<actions>` (default all); `--engagements e1,e2` (default all); `--days N` or `--expires YYYY-MM-DD\|never` (default 90 days; `--days 0` never expires); `--name` |
| `yars token list` | One line per token: id, user, kind, last four characters, name, scopes, engagements, expiry, created | |
| `yars token revoke <user>` | Revokes every token of the user | `--id N`: that token only |

The actions are `create`, `edit`, `comment`, `submit`, `sign_off`, `approve`, `status`, `reviewers`, `checks` and `export`, comma-separated. An `mcp` token is the Bearer token of `/mcp`. A `git` token is the password for git over HTTP. Accounts can also make tokens under Settings › Tokens.

## Data

| Command | Does | Main flags |
|---|---|---|
| `yars backup --out <file.zip>` | Writes a verified backup of one moment. Safe while the server runs | `--key`: include `.yars/secret.key`, which decrypts stored AI and personal keys and webhook secrets |
| `yars restore --from <file.zip> --data <new dir>` | Turns a backup into a new data folder and checks it. Prints `point in time: yes` or `no` | |
| `yars migrate` | Upgrades an older data folder: accounts, state and chat move into the database; engagements become their own repositories | |

The backup file must not exist yet, and must be outside the data folder. After a restore without the key, stored AI and personal keys must be entered again.

`serve` refuses to start on a folder that still needs `migrate`, and says so. Running `migrate` twice changes nothing.

## Checks and git

| Command | Does | Main flags |
|---|---|---|
| `yars lint [<eng>[/<finding>]]` | Checks findings against the rules: all, one engagement, or one finding (by folder, ID or number) | `--all`: also script and AI rules (the default runs pattern and built-in rules only) |
| `yars lint --staged` | In an engagement clone: asks the server to check the findings staged for a commit, with the pattern and built-in rules | `--all`: script and AI rules too; `--warn-only`: always exit 0 |
| `yars hook install` | Puts a pre-commit hook in every engagement of a clone. It runs `lint --staged --warn-only`; it never blocks a commit | |

`yars lint` exits 1 when it finds an error, 2 on a usage problem. `--staged` exits 3 when the server could not be asked. It uses git's saved login for the clone's server.

On the server's data folder, `yars lint` leaves out dismissed results, and `--all` uses the AI settings of **Admin › AI**.

`yars hook pre-receive` also exists. The server's git endpoint runs it on every push; it is not for direct use.

[Rules and Checks](Rules-and-Checks) and [Working with Git](Working-with-Git) explain both.

## Export

| Command | Does | Main flags |
|---|---|---|
| `yars export --exporter <id> <eng> [<finding>…]` | Runs an exporter on an engagement, or on the named findings | `--out <file>` (default: `<eng>.<ext>` in the current folder, e.g. `acme.docx`; ZIP exporters write `<eng>-html.zip` or `<eng>-full.zip`); `--force`: replace a file that is there; `--mark --as <director>`: mark the exported complete findings reported |

The exporter id is its file name in `.yars/exporters`, without `.yaml`; `yars init` writes `docx` and `confluence`. Only complete and reported findings leave YARS, and only the statuses the exporter takes. A destination that publishes (Confluence) prints the page URL instead of writing a file.

The file is readable by you alone. `export` does not replace a file that is there, unless `--force`.

`--mark` works only for an exporter that marks findings reported, and needs the server's data folder.

```sh
yars export --exporter docx acme     # writes acme.docx
```

See [Reporting and Exports](Reporting-and-Exports).

## MCP

| Command | Does | Main flags |
|---|---|---|
| `yars mcp --user <name>` | Serves MCP over stdio on a local clone of the main repository, as that user. Content only: workflow, chat and checks need the server | `--data <clone>` (default: here); `--role` (default pentester); `--email` (default `<user>@yars.local`) |

Commits are authored as the user. The server checks everything again when they are pushed. [AI Agents (MCP)](AI-Agents-MCP) covers the remote endpoint too.

## Development

| Command | Does | Main flags |
|---|---|---|
| `yars seed --data <new dir>` | Fills a new, empty folder with made-up data | `--simple`; `--engagements` (default 2); `--findings` per engagement (default 20); `--messages` in all (default 50) |

The accounts are dir1 (director, admin), rev1 (reviewer) and pen1 (pentester). With `--simple`: dir1 (admin) and dir2. `seed` prints the password, a random one each run.

## Simple workflow

A folder made with `yars init --simple` changes a few commands:

| Command | In the simple workflow |
|---|---|
| `useradd` | No `--role`; any role but director is refused. Every account is stored as a director |
| `role` | Refused: "the simple workflow has no roles" |
| `token add` | The `submit`, `sign_off` and `reviewers` scopes are refused |
| `export --mark` | `--as` takes any account |
| `mcp` | Leave out `--role` |
| `seed --simple` | Makes a simple-mode demo folder |

`admin`, `passwd`, `userdel`, `disable`, `enable` and `unlock` work as before. See [Workflow](Workflow#simple-workflow).
