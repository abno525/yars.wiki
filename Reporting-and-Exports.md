# Reporting and Exports

Only finished findings leave YARS: complete or reported ones. Drafts, findings in review and withdrawn ones never do.

## The export page

Each engagement page has an **Export** button. It opens the engagement's export page.

Only a finding's author or a director sends it to a destination. The page ticks the complete findings you may send. Downloads and **Preview** stay open to the whole team.

Then pick a download or a destination. **Preview** shows the report as it will read.

The **History** panel lists the last sends. A failed finding can be sent again from there.

## Downloads

Every server has these:

| Download | File | Needs |
|---|---|---|
| PDF report | The report theme, through pandoc and xelatex | pandoc, xelatex |
| Word report | `.docx` with a table of contents | pandoc |
| Confluence import | ZIP: HTML pages and their images | — |
| Full export | ZIP: the findings and the engagement's git repository | — |

Without pandoc on the server, the PDF and Word downloads are off.

A PDF is made in the background. The press answers at once; the panel shows the PDF's state, then **Download** once it is ready. One PDF may take 10 minutes. The file waits 10 minutes for whoever pressed. A restart loses a PDF on its way.

A download never changes a finding's status.

## Destinations

Directors set up destinations under **Export › Destinations**. Each is a file in `.yars/exporters/` of the main repository.

| Type | Does |
|---|---|
| `pandoc` | A file in a pandoc format: `pdf`, `docx`, `odt`, `html`, `markdown`, and others |
| `confluence` | Without `base_url`: an HTML file. With it: one Confluence page per finding |
| `jira` | One Jira issue per finding; a later send updates the same issue |
| `script` | Your program turns the findings into a file |

Every destination takes these keys:

| Key | Value |
|---|---|
| `name` | The name on the export page |
| `statuses` | `complete`, `reported`, or both; the default is `complete` |
| `mark_reported` | `true` moves sent complete findings to reported |

Without `mark_reported`, a destination that makes a file (pandoc, script, Confluence HTML) marks nothing. One that publishes (Jira, a Confluence push) marks.

The `docx` and `confluence` examples that `yars init` writes say `mark_reported: false`. An older `yars init` wrote `true`: set it to `false` to stop them marking.

A Word report with the team's own styles, as `.yars/exporters/client-word.yaml`:

```yaml
name: Client report (Word)
type: pandoc
format: docx
template: acme-reference.docx
args: [--toc, --number-sections]
```

`template` names a file in `.yars/exporters/`. For docx, odt and pptx it is a reference document. For other formats it is a pandoc template.

`args` take presentation options only, such as `--toc` or `--variable=k:v`.

A Jira project:

```yaml
name: Acme Jira
type: jira
jira:
  base_url: https://acme.atlassian.net
  project: SEC
  issue_type: Bug
  user_env: JIRA_USER
  token_env: JIRA_TOKEN
```

The severity becomes the issue's priority. `priorities` under `jira:` names the priority of each severity. A finding's text reaches Jira as text, tables and code blocks included. See [exporters.md](https://github.com/abno525/yars/blob/master/docs/exporters.md#jira-priorities).

A Confluence push needs `confluence:` with `base_url`, `space`, `user_env` and `token_env`. `parent_id` is optional.

The finding's pictures become page attachments. A later send updates the same page. A push never takes over a page by its title: with no page remembered, it makes a new one. The details are in [deploy.md](https://github.com/abno525/yars/blob/master/docs/deploy.md#confluence).

A send follows no redirect to another host. Set `base_url` to the final address.

A script destination reads the findings as JSON on stdin and writes the file to stdout. See [exporters.md](https://github.com/abno525/yars/blob/master/docs/exporters.md).

## Keys for Confluence and Jira

The server's keys are environment variables. Their names start with `CONFLUENCE_` or `JIRA_`. See [Deployment](Deployment).

Only a director with the admin flag may set or change a destination's address, its target (space, parent page, project, issue type) and its key variables.

People can keep their own key in **Settings › Connections**. A key is only sent to the host it was saved for.

A finding goes out with its author's own key when they keep one. Otherwise the server's key is used. When the author's key cannot be read, the finding is not sent; the result offers **Renew key** and **Use server key**.

## How a finding becomes reported

| Way | Who |
|---|---|
| **Report** on a complete finding | The author or a director (anyone in the simple workflow) |
| A send to a destination that marks | The author or a director, who send it |
| `yars export --mark --as <director>` on the server | Whoever has shell access to the server |
| MCP `transition` with `report` | As **Report**; the token needs the export action |

**Unreport** takes a finding back from reported to complete. It needs a reason. The author or a director may do it, and the approval stays.

See [Workflow](Workflow) for the steps before.

## The report's text

Report sections are the parts of the report that are not findings. The defaults are Executive summary, Scope and Methodology.

Admins change the list in **Admin › Structure › Report sections**.

The team writes them on the engagement's **Report** tab. Each is a file in the engagement repository: `report/executive-summary.md`, and so on.

The PDF report follows the built-in theme, in this order:

1. A cover with the engagement, client, dates, testers and a severity bar.
2. Executive summary: the first report section's text, whatever its name, then the counts by severity.
3. Scope and overview: the other report sections, the engagement table and a table of findings.
4. Findings: each with its severity, CVSS with its reasons, details and sections.

A finding's sections follow the configured order in every export.

The theme is a LaTeX template for xelatex. It looks as designed with the IBM Plex fonts installed.

A pandoc destination with its own `template` replaces the theme.

Finding templates are a different thing: they start new findings. See [Using-the-Web-App](Using-the-Web-App#templates).

## From the command line

```sh
yars export --data /srv/yars --exporter client-word --out acme.docx 2026-11-acme-webapp
```

`--exporter` is the destination's file name without `.yaml`. Name findings after the engagement to send only those.

The file is readable by you alone. A file that is there is not replaced without `--force`.

`--mark --as carol` marks the sent complete findings reported, as director carol.

Each send to a destination also fires the `export.sent` webhook. See [Administration](Administration#webhooks).
