# Getting Started

## Requirements

| Need | For |
|---|---|
| git 2.30 or later, on the `PATH` | Every engagement is a git repository |
| pandoc (optional) | PDF, Word and the other pandoc exports |
| xelatex (optional) | PDF |
| Go 1.27.2 or later (optional) | Building the binary yourself |

Without pandoc, the ZIP downloads and the Confluence HTML destination still work. [Deployment](Deployment) has the details.

## Five minutes

**1. Get `yars`.** Download it for your system from [Releases](https://github.com/abno525/yars/releases) and put it on your `PATH`. `SHA256SUMS` there lists the checksums.

Or build it with Go:

```sh
go install github.com/abno525/yars/cmd/yars@latest
```

`yars help` lists every command.

**2. Make a data folder.** It holds the git repositories and the server's database.

```sh
yars init data
yars use data
```

`yars use` makes `data` the default folder, so later commands need no `--data`.

**3. Create the first admin.** The password is read from standard input: at least 10 characters.

```sh
echo 'change-me-now' | yars useradd --role director --admin alice
```

A piped password is a temporary one: the first login asks for a new one. Without the `echo`, on a terminal, `useradd` asks twice and the password stays.

You can skip this step. `yars serve` then logs a setup code, and the first visit to the website opens `/setup`. It asks for that code, creates a director with the admin flag and logs you in.

**4. Start the server.**

```sh
yars serve
```

Open <http://localhost:8080> and log in as alice. Set a new password. Five wrong passwords lock a name for 15 minutes; `yars unlock alice` ends it.

**5. Add the team.** The author never reviews their own finding, so alice needs a reviewer. Add accounts on **Admin › Users**, or from the shell:

```sh
echo 'change-me-now' | yars useradd --role reviewer bob
echo 'change-me-now' | yars useradd --role pentester carol
```

bob and carol set their own password at their first login.

Pentesters and reviewers see only the engagements whose team they are on.

**6. Create an engagement.** On Engagements, choose **New engagement** (or press `n`). Give it an ID and a name. Tick bob and carol for the team. **Create**.

The ID is fixed. It names the engagement's repository and its URL (`/e/<id>`). The team can change later: the engagement's **Settings** tab, **Team**.

**7. Create a finding.** In the engagement, choose **New finding** (`n`). Type a title. YARS lists possible duplicates as you type. Start from Blank, or pick Template, then **Create**.

The finding opens as a draft. Each section is a panel: **Edit** (`e`), then **Save** (`Ctrl+S`).

**8. Send it for review.** Set a severity or a CVSS vector. Add bob with the **+** beside Reviewers. Then **Submit** (`Shift+S`).

bob logs in, signs off, and alice approves as director. [Workflow](Workflow) explains each step.

## Working alone: simple mode

The standard workflow needs a second person to sign off. Alone or in a team of two, use the simple workflow:

```sh
yars init --simple solo
echo 'change-me-now' | yars useradd --data solo --admin alice
```

Draft → complete → reported. No roles, no reviewers. The workflow is fixed at `yars init`; a folder cannot switch later.

## Docker

The repository has a `Dockerfile`. The image holds `yars` and git, and keeps the data folder in the volume `/data`:

```sh
docker build -t yars .
docker run --rm -v yars-data:/data yars init /data
docker run -d --name yars --stop-timeout 75 -p 8080:8080 -v yars-data:/data yars
docker logs yars   # the setup code for the first visit
```

`--stop-timeout 75`: at a stop, YARS lets requests, checks and mail end. Docker's own wait is 10 seconds. The image has no pandoc and no xelatex. See [Deployment](Deployment#docker).

## Demo data

`yars seed` fills a new, empty folder with made-up engagements, findings and chat:

```sh
yars seed --data demo
yars serve --data demo --addr :8081
```

| Account | Role |
|---|---|
| dir1 | director, admin |
| rev1 | reviewer |
| pen1 | pentester |

`seed` prints the password: a random one each run. It makes 2 engagements of 20 findings, with 50 chat messages; `--engagements`, `--findings` and `--messages` change that. `yars seed --simple` makes a simple-mode folder with dir1 (admin) and dir2.

## Next

- [Concepts](Concepts): engagements, findings, the repositories.
- [Workflow](Workflow): roles, statuses and who may do what.
- [Using the Web App](Using-the-Web-App): a tour of the pages.
- [Working with Git](Working-with-Git): clone, write, push.
- [AI Agents (MCP)](AI-Agents-MCP): let an agent write findings.
- [Rules and Checks](Rules-and-Checks): style rules and the Check button.
- [Deployment](Deployment): run it for a team, behind HTTPS.
- [Command Reference](Command-Reference): every `yars` command.
