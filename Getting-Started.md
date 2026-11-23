# Getting Started

## Requirements

| Need | For |
|---|---|
| Go 1.27.2 or later | Building the binary |
| git, on the `PATH` | Every engagement is a git repository |
| pandoc (optional) | PDF, Word and the other pandoc exports |
| xelatex (optional) | PDF |

Without pandoc, the ZIP downloads and the Confluence HTML destination still work. [Deployment](Deployment) has the details.

## Five minutes

**1. Build.**

```sh
go build -o yars ./cmd/yars
```

**2. Make a data folder.** It holds the git repositories and the server's database.

```sh
./yars init data
./yars use data
```

`yars use` makes `data` the default folder, so later commands need no `--data`.

**3. Create the first admin.** The password is read from standard input.

```sh
echo 'change-me' | ./yars useradd --role director --admin alice
```

You can skip this step. The first visit to the website then opens `/setup`. It creates a director with the admin flag and logs you in.

**4. Start the server.**

```sh
./yars serve
```

Open <http://localhost:8080> and log in as alice. Five wrong passwords lock a name for 15 minutes; `yars unlock alice` ends it.

**5. Add the team.** The author never reviews their own finding, so alice needs a reviewer. Add accounts on **Admin › Users**, or from the shell:

```sh
echo 'change-me' | ./yars useradd --role reviewer bob
echo 'change-me' | ./yars useradd --role pentester carol
```

Pentesters and reviewers see only the engagements whose team they are on.

**6. Create an engagement.** On Engagements, choose **New engagement** (or press `n`). Give it an ID and a name. Tick bob and carol for the team. **Create**.

The ID is fixed. It names the engagement's repository and its URL (`/e/<id>`). The team can change later: the engagement's **Settings** tab, **Team**.

**7. Create a finding.** In the engagement, choose **New finding** (`n`). Type a title. YARS lists possible duplicates as you type. Start from a template or Blank, then **Create**.

The finding opens as a draft. Each section is a panel: **Edit** (`e`), then **Save** (`Ctrl+S`).

**8. Send it for review.** Set a severity or a CVSS vector. Add bob with the **+** beside Reviewers. Then **Submit** (`Shift+S`).

bob logs in, signs off, and alice approves as director. [Workflow](Workflow) explains each step.

## Working alone: simple mode

The standard workflow needs a second person to sign off. Alone or in a team of two, use the simple workflow:

```sh
./yars init --simple solo
echo 'change-me' | ./yars useradd --data solo --admin alice
```

Draft → complete → reported. No roles, no reviewers. The workflow is fixed at `yars init`; a folder cannot switch later.

## Demo data

`yars seed` fills a new, empty folder with made-up engagements, findings and chat:

```sh
./yars seed --data demo --engagements 3 --findings 20 --messages 200
./yars serve --data demo --addr :8081
```

| Account | Role | Password |
|---|---|---|
| dir1 | director, admin | `password` |
| rev1 | reviewer | `password` |
| pen1 | pentester | `password` |

`yars seed --simple` makes a simple-mode folder with dir1 (admin) and dir2. Without the counts, seed makes 50 engagements of 300 findings each.

## Next

- [Concepts](Concepts): engagements, findings, the repositories.
- [Workflow](Workflow): roles, statuses and who may do what.
- [Using the Web App](Using-the-Web-App): a tour of the pages.
- [Working with Git](Working-with-Git): clone, write, push.
- [AI Agents (MCP)](AI-Agents-MCP): let an agent write findings.
- [Rules and Checks](Rules-and-Checks): style rules and the Check button.
- [Deployment](Deployment): run it for a team, behind HTTPS.
- [Command Reference](Command-Reference): every `yars` command.
