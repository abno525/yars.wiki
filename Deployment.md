# Deployment

A team needs one server, one data folder and a proxy for HTTPS. This page is the short path. The long one is [deploy.md](https://github.com/abno525/yars/blob/master/docs/deploy.md).

## Requirements

| Need | For |
|---|---|
| git 2.30 or later, on the server's `PATH` | Every engagement is a git repository. YARS serves clones and pushes itself. `yars serve` does not start with an older git. |
| Linux | The server |
| pandoc (optional) | The PDF, Word and other pandoc downloads and destinations |
| xelatex (optional) | PDF; the report theme is a LaTeX template |
| Go 1.27.2 or later (optional) | Building the binary yourself |

Without pandoc, the ZIP downloads and the Confluence HTML destination still work.

Without xelatex, PDFs fail with pandoc's message. The other formats still work.

The PDF theme needs some LaTeX packages. It looks as designed with the IBM Plex fonts. The list is in [deploy.md](https://github.com/abno525/yars/blob/master/docs/deploy.md#requirements).

Rule and exporter scripts run on the server. Install what they run with, such as `python3`.

## Install

Each [release](https://github.com/abno525/yars/releases) has `yars` for Linux, macOS and Windows, and `SHA256SUMS`. Download your binary and `SHA256SUMS` into one folder:

```sh
sha256sum -c SHA256SUMS --ignore-missing
sudo install -m 0755 yars-v1.0.0-linux-amd64 /usr/local/bin/yars
yars version
```

Or build it:

```sh
go build -ldflags "-X main.version=v1.0.0" -o yars ./cmd/yars
sudo install -m 0755 yars /usr/local/bin/yars
yars version
```

`yars version` prints the release, the database schema and the Go release, for example `yars v1.0.0 (schema 38, go1.27.2)`.

The macOS and Windows binaries are for a pentester's machine: `yars lint`, the pre-commit hook and `yars mcp`. On macOS the check is `shasum -a 256 -c SHA256SUMS --ignore-missing`. The macOS binaries are not notarised: `xattr -d com.apple.quarantine yars-v1.0.0-darwin-arm64` lets a downloaded one run.

## Service account and data folder

```sh
sudo useradd --system --user-group --home-dir /var/lib/yars --create-home --shell /usr/sbin/nologin yars
sudo install -d -o yars -g yars -m 0700 /srv/yars
sudo install -d -o yars -g yars -m 0700 /backups
sudo -u yars yars init /srv/yars
echo 'change-me-now' | sudo -u yars yars useradd --data /srv/yars --role director --admin alice
```

Keep the account's home outside the data folder. Scripts run with it as `HOME`, and everything in the data folder goes into every backup.

Both folders are `0700`: only the service account reads the findings and the backups. YARS writes its own files for that account alone. A data folder from an older YARS keeps its modes: `sudo chmod -R go= /srv/yars` closes it.

The last line makes the first admin. The piped password is temporary: the first login asks for a new one. Without that line, `yars serve` logs a setup code, and the first visit to the website opens `/setup`, which asks for it. Read the code with `journalctl -u yars`.

For one or two people, use `sudo -u yars yars init --simple /srv/yars`. It sets up draft → complete → reported, with no roles. `useradd` then takes no `--role`.

The workflow is fixed at `init`. It cannot change later.

A new data folder has no check rules. Add them in **Admin › Rules**. See [Rules-and-Checks](Rules-and-Checks).

One `yars serve` runs on a data folder. A second one stops at once with `another yars serve runs on this data folder`.

## Run as a service

`/etc/systemd/system/yars.service`:

```ini
[Unit]
Description=YARS
After=network.target

[Service]
User=yars
Group=yars
ExecStart=/usr/local/bin/yars serve --data /srv/yars --addr 127.0.0.1:8080 --https
Restart=on-failure
EnvironmentFile=-/etc/yars/env
NoNewPrivileges=yes
ProtectSystem=strict
ReadWritePaths=/srv/yars /var/lib/yars
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```

The last four lines keep the service to its data folder and its home. Admin › System › Restore then cannot write next to the data folder: restore from the shell.

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now yars
journalctl -u yars -f
```

A stop gives requests in flight and running checks 30 seconds each to finish. Mails still to go get 10 seconds more.

## Docker

The `Dockerfile` builds an image with `yars` and git. It runs as uid 10001, keeps the data folder in the volume `/data`, serves port 8080 and checks `/healthz`.

```sh
docker build --build-arg VERSION=v1.0.0 -t yars:v1.0.0 .
docker volume create yars-data
docker run --rm -v yars-data:/data yars:v1.0.0 init /data
docker run -d --name yars --restart unless-stopped --stop-timeout 75 \
  -p 127.0.0.1:8080:8080 -v yars-data:/data yars:v1.0.0
docker logs yars
```

The first start logs a setup code. Every command works with `docker exec -i yars yars …`, without `--data`.

The image has no pandoc and no xelatex, and `sh` as its only script interpreter. Add what you need in an image of your own. Details: [deploy.md](https://github.com/abno525/yars/blob/master/docs/deploy.md#docker).

## HTTPS

Put a reverse proxy in front. `--https` tells YARS that the proxy serves HTTPS. Cookies are then `Secure`, and responses carry HSTS.

Caddy gets and renews the certificate itself:

```text
yars.example.com {
	reverse_proxy 127.0.0.1:8080
}
```

With nginx, keep these:

| Setting | Why |
|---|---|
| `proxy_set_header Host $host;` | YARS refuses cross-origin form posts by it |
| `proxy_set_header X-Forwarded-For $remote_addr;` | The client's address, for the failed-login lines of the log |
| `client_max_body_size 0;` and `proxy_request_buffering off;` | YARS sets its own limits: a push up to 2 GiB, a restore up to 16 GiB |
| `proxy_read_timeout 1h;` | Run integrity and a push being checked stay silent for a while |

YARS does not read `X-Forwarded-Proto`. The whole nginx block is in [deploy.md](https://github.com/abno525/yars/blob/master/docs/deploy.md#https).

Then set the address people use, in `.yars/config.yaml`:

```yaml
base_url: https://yars.example.com
```

The clone and MCP addresses on the pages, and the links in mail and webhooks, come from it. No mail is sent without it.

A director with the admin flag changes that file in a main clone and pushes it. An edit on the server's disk is undone at the next start.

Without a proxy, YARS can serve TLS itself:

```sh
yars serve --data /srv/yars --addr :443 --tls-cert /etc/ssl/yars/fullchain.pem --tls-key /etc/ssl/yars/privkey.pem
```

Port 443 needs `AmbientCapabilities=CAP_NET_BIND_SERVICE` in the unit. The `yars` account must be able to read the key.

The certificate is read at the start. Restart the service after renewing it.

## Secrets

Keys never go in git. The settings only name environment variables. The unit reads them from `/etc/yars/env`.

| Secret | Named by | Example name |
|---|---|---|
| AI key | `ai.api_key_env` in `config.yaml` | `YARS_AI_KEY` |
| Mail password | `smtp.password_env` in `config.yaml` | `YARS_SMTP_PASSWORD` |
| Confluence account and key | A destination's `user_env` and `token_env` | `CONFLUENCE_USER`, `CONFLUENCE_TOKEN` |
| Jira account and key | A destination's `user_env` and `token_env` | `JIRA_USER`, `JIRA_TOKEN` |

The AI key and the mail password must have names that start with `YARS_`. Confluence names start with `CONFLUENCE_`, Jira names with `JIRA_`.

```sh
# /etc/yars/env  (owner root, mode 0600)
YARS_AI_KEY=sk-…
YARS_SMTP_PASSWORD=…
CONFLUENCE_USER=yars@example.com
CONFLUENCE_TOKEN=…
JIRA_USER=yars@example.com
JIRA_TOKEN=…
```

Restart the service after a change: `sudo systemctl restart yars`.

The AI key can be entered on **Admin › AI** instead. People keep personal Confluence and Jira keys in **Settings › Connections**.

Those stored keys are encrypted with `.yars/secret.key` in the data folder.

## Backups

A git clone holds the findings only. Accounts, workflow state, chat and check results are in the database. Back up with `yars backup`; it works while the server runs.

In the `yars` account's crontab, every night at 02:30, and old backups removed at 03:30:

```text
30 2 * * * /usr/local/bin/yars backup --data /srv/yars --out /backups/yars-$(date +\%F).zip
30 3 * * * find /backups -name 'yars-*.zip' -mtime +30 -delete
```

cron needs the `%` escaped.

`--key` adds `.yars/secret.key`. Without it, a restore needs the stored AI and personal keys entered again. Keep a backup with the key as safe as the server.

A backup on the same disk is lost with the server. Copy it to another machine too.

**Admin › System** shows the last backup, and can download one.

## Restore drill

Try a restore now and then, beside the live server:

```sh
sudo install -d -o yars -g yars -m 0700 /srv/yars-restored
sudo -u yars yars restore --from /backups/yars-2026-11-23.zip --data /srv/yars-restored
sudo -u yars yars serve --data /srv/yars-restored --addr 127.0.0.1:8081
```

A restore always goes into a new or empty folder. It checks the result before it reports success. It prints `point in time: yes` when every repository is at the commit the backup recorded.

Open the second server, for example through an SSH tunnel to port 8081. Compare the counts on **Admin › System** with the live server's.

Then stop it, and remove the folder: `sudo rm -r /srv/yars-restored`.

**Admin › System › Restore** writes next to the data folder. It needs `/srv` writable by `yars`. Otherwise restore from the shell.

## Upgrade

Run the new binary's `yars check --data /srv/yars` first. It says whether the start would refuse the data folder: a key in `config.yaml` that YARS does not know stops the start, for example.

```sh
yars version                      # the running release and its schema
sudo systemctl stop yars
sudo cp /usr/local/bin/yars /usr/local/bin/yars.previous
sudo install -m 0755 yars /usr/local/bin/yars
yars version                      # the new release and its schema
sudo systemctl start yars
```

At the start, the database moves to the new schema. When the schema changes, a copy is kept first: `.yars/yars.db.before-v<old schema>`. The two newest copies stay.

The git repositories need nothing.

To go back with the same schema, put `yars.previous` back and restart.

To go back after a schema change:

1. Stop the service.
2. Put `yars.previous` back as `/usr/local/bin/yars`.
3. Replace `.yars/yars.db` with the `before` copy. Delete `.yars/yars.db-wal` and `.yars/yars.db-shm`.
4. Start the service.

Database changes since the upgrade are lost: chat, workflow state, accounts. Findings in git are not.

A data folder from an older YARS layout needs `yars migrate` once. `yars serve` says so. See [Administration](Administration#upgrade-and-yars-migrate).

The [CHANGELOG](https://github.com/abno525/yars/blob/master/CHANGELOG.md) lists what to check when you upgrade.

## Health

**Admin › System** shows the server's health:

| Part | Shows |
|---|---|
| Health | Rules, destinations, pandoc and the PDF engine, the repositories, the AI provider, disk space, the database, and the database held against the finding files |
| **Run integrity** (on Health) | The database's integrity check, `git fsck` on every repository, a test call to the AI provider, a compare of the database with the files |
| Server | Version, uptime, database size, counts |
| Operations | Schema and the last index build; sync pointers, rebuild the index, migrate status |
| Current state | The checks running and queued, webhook deliveries and mails waiting, live streams, repository locks |
| Log | The last 200 warnings and errors; **Debug level for 15 minutes** |

On the server's shell:

| Command | Does |
|---|---|
| `sudo -u yars yars status --data /srv/yars` | What the running server does now, as Current state and Log show it |
| `sudo -u yars yars check --data /srv/yars` | Checks the data folder without changing it. Exit 1 on a problem |

`GET /healthz` answers a probe without a login: `200 ok`, or `503 unavailable` when the database gives an error or no answer within 2 seconds.

## Logs

YARS writes its log to stderr; the systemd journal keeps it. A line reads `time=… level=… msg=… key=value …`.

A line holds IDs and user names, never finding text, a password or a key. Every response carries its request's ID as `X-Request-ID`; an internal error shows it on the page.

`log.level` and `log.format` in `config.yaml`, or `yars serve --log-level`, set what is written. The levels, the fields and a fail2ban example are in [deploy.md](https://github.com/abno525/yars/blob/master/docs/deploy.md#logs).
