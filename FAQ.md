# FAQ

### Why git?

Findings stay plain text that you own. You get history, diffs and your own tools for free.

Every save on the website is a commit, authored by you. Fix with AI commits as `AI for <you>`. The History page shows those commits.

You can work in a clone, offline, and push when you are done.

### Can I edit findings in my own editor?

Yes. Clone the engagement you work on:

```sh
git clone https://alice@yars.example.com/git/e/2026-11-acme-webapp
```

Edit a `finding.md`, commit and push. Run `yars hook install --data 2026-11-acme-webapp` once to check each commit.

You can clone only engagements you may see: your own, or every one as a director or admin. Cloning the main repository is in [Working with Git](Working-with-Git).

### What happens when the server refuses a push?

Nothing of that push lands. Git prints each problem as `commit <hash> <file>: <reason>`.

Fix the named commit (`git commit --amend`, or a rebase for an earlier one) and push again.

A common one: the commit's author email is not your account's email. Set `git config user.email`, then `git commit --amend --reset-author`.

The full list is in [git.md](https://github.com/abno525/yars/blob/master/docs/git.md#push-rules).

### What if two people change the same finding?

On the website, each part saves on its own. A save over a newer version is refused and shows both texts. **Save all** writes only the editors you changed, so a colleague's change elsewhere stays.

Over MCP, an agent passes the `base` it read; a stale one is refused as `conflict`.

Over git, a push behind the server is refused. Pull, then push again. Force pushes are refused too.

### Where are chat and workflow state stored?

In the server's database, `.yars/yars.db`. Check runs, notifications and the team board are there too.

None of it is in git, so a clone does not have it. A `yars backup` does.

### Why does the website say "signed off" when git and MCP say "verification"?

Signed off is a display step. It means every assigned reviewer has signed off a finding in verification.

It is never stored. The stored status stays verification. Approve moves it to complete.

### Do AI agents bypass the review?

No. An agent uses a token, and acts as the token's owner. It has that account's rights and passes the same checks.

A pentester's agent cannot approve, or edit a complete finding. A token can be narrowed to read only, some actions or some engagements.

An agent on a local clone commits there. The server checks it all at the push.

### Does YARS need an AI provider?

No. Pattern, built-in and script rules work without one. `yars init` adds no rules at all.

Without a provider, AI rules are skipped with a warning, and Fix with AI is off.

A provider is OpenAI-compatible or Anthropic. An OpenAI-compatible server on localhost may use plain HTTP. **Admin › AI** can cap what the calls of 30 days may cost.

### Can a client forbid AI on its findings?

Yes. A director turns AI off on the engagement's **Settings** tab. Nothing of its findings then goes to the provider. See [Rules and Checks](Rules-and-Checks#ai-off-for-an-engagement).

### Does it need internet access?

A running server does not. Its scripts and fonts ship with it.

It reaches out only to what you set up: the AI provider, Confluence, Jira, mail and webhooks, and any scripts you add.

### Is there a Docker image?

The repository has a `Dockerfile`. The image holds `yars` and git, without pandoc or xelatex. See [Deployment](Deployment#docker).

### Can I switch to simple mode later?

No. `yars init` fixes the workflow for that data folder. A push that changes `workflow:` in `config.yaml` is refused.

`yars serve` also refuses to start when a committed `config.yaml` names the other workflow.

For the other workflow, set up a new data folder.

### How do I back up? Isn't a clone enough?

A clone is not enough. It holds findings, not accounts, workflow state, chat or check results.

```sh
yars backup --data /srv/yars --out /backups/yars.zip
```

It is safe while the server runs. Admin › System can download one too.

`--key` adds the key that encrypts the stored AI key, personal keys and webhook secrets. Without it, those keys and the webhook secrets are set again after a restore.

`yars restore` writes into a new, empty folder. See [Deployment](Deployment).

### Can I export to Word, PDF or Confluence?

Yes. The Export page has PDF and Word downloads, through pandoc. PDF also needs xelatex.

ZIP downloads work without pandoc.

Destinations add Confluence (an HTML file, or a page per finding), Jira (an issue per finding), any pandoc format, and scripts.

Only complete and reported findings are exported. See [Reporting and Exports](Reporting-and-Exports).

### Can I import scanner results?

No, YARS has no scanner import. Write findings on the website, in a clone, or through an AI agent over MCP.

### Is there single sign-on?

No. Accounts are local. Admins add them under Admin › Users, or with `yars useradd`.

### Who can see an engagement?

Its team, plus every director and admin. Others do not see it on the website, over git or over MCP.

One exception: a clone of the main repository lists every engagement's ID. Where an ID would name a client, choose one that does not.

Directors and admins change the team in the engagement's Settings.

### What is the license?

[AGPL-3.0](https://github.com/abno525/yars/blob/master/LICENSE). Use and change YARS freely. If you run a changed copy for other people, share your changes with them.
