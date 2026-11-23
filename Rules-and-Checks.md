# Rules and Checks

Rules keep findings uniform. Every finding then has the same shape, words and CVSS form.

A reviewer then reads content, not typos. The review gets shorter.

A new data folder has no rules. Admins add them on **Admin › Rules**.

## Kinds

| Kind (Admin › Rules) | Key in the YAML | Checks |
|---|---|---|
| Pattern | `regex_forbid` or `regex_require` | A Go (RE2) regular expression |
| Built-in | `check` | `table-cells-no-backticks`, `cvss-explained` or `not-empty` |
| Script | `script` | A program in `.yars/rules` reads the finding and lists problems |
| AI | `ai` | The AI provider judges the text against an instruction |

A pattern:

```yaml
- id: title-no-trailing-dot
  target: title
  regex_forbid: '\.\s*$'
  message: The title must not end with a dot
```

A built-in check:

```yaml
- id: remediation-written
  target: section:Remediation
  check: not-empty
  message: Write the remediation
```

A script:

```yaml
- id: no-internal-hosts
  script: no_internal_hosts.py
  message: Internal host name in client-facing text
```

The script reads the finding as JSON on stdin. It writes a JSON array of problems to stdout; `[]` passes. It has 10 seconds.

An AI rule:

```yaml
- id: expand-acronyms
  level: warning
  target: sections
  ai: Expand every acronym on first use.
```

Each rule also takes `level`, `message`, `target` and `enabled`. The target is `text` (the default), `title`, `sections`, `section:<Name>`, `details` or `details:<Row>`.

Every field, the script's input and output, and the limits are in [rules.md](https://github.com/abno525/yars/blob/master/docs/rules.md).

## Levels

| Level | Effect |
|---|---|
| `error` (the default) | An open error blocks Submit. |
| `warning` | Shown, but Submit goes ahead. |

Any open result, a warning too, holds Sign off and Approve. Fix it, or dismiss it.

In the simple workflow, Complete waits as Approve does.

| Who may dismiss | |
|---|---|
| A warning | Anyone who may edit the finding |
| An error | A reviewer or director who may edit the finding |

A dismissed result no longer counts.

## When rules run

| Where | Rules |
|---|---|
| The editor, while you type a section | Pattern and built-in, as hints |
| The finding page's Checks strip | Pattern and built-in now, plus the last Check's results |
| **Check** on the finding page | All of them. A stored check run; new results arrive as chat comments |
| Submit | All of them, at that moment |
| `git push` | Pattern, built-in and script; not AI |
| Pre-commit hook, `yars lint --staged` | All of them, on the server |
| `yars lint` | Pattern and built-in; `--all` adds script and AI (AI with `config.yaml`'s provider, below) |
| MCP `lint_finding` | Pattern and built-in; `all: true` adds script and AI (on a clone, with `config.yaml`'s provider) |
| MCP `start_check` | All of them, as **Check** does |
| **Admin › Rules › Test bench** | One rule, on one finding or a whole engagement |

The server runs at most 4 check runs at once. More wait in a queue. `checks.max_running` in `config.yaml` sets the number.

A script or AI rule does not run again on unchanged text. The server keeps its result. A push and `yars lint --all` run it each time.

## Require Check

**Require Check** is a setting on **Admin › Rules**. It is on by default.

With it on, Sign off and Approve wait for a finished Check of the finding's current text. In the simple workflow, Complete waits.

The buttons then read **Run Check first**. The reason is one of these:

| Reason | Do |
|---|---|
| `no check run yet` | Press Check |
| `the content changed since the last check` | Press Check again |
| `the rules changed since the last check` | Press Check again |
| `a check is still running` | Wait for it |
| `the last check failed` | Read the error, press Check again |
| `the last check was interrupted` | Press Check again (a restart cut it off) |
| `an AI check failed; retry it` | Retry that rule on the Checks strip |

While no rule is turned on, nothing waits.

## Where rules live

Rules are YAML files and scripts in `.yars/rules/` of the main repository.

**Admin › Rules** writes them. Each save is a commit.

A director with the admin flag can also push them from a main clone. In the simple workflow, the admin flag alone is enough. See [Working-with-Git](Working-with-Git#settings-by-push).

The server reads the folder each time rules run. A save or a push counts at once.

A file copied into the server's folder by hand is not in git. Use the page or a push.

A rules file that does not load shows a red dot on the Rules tab. Its error shows on every finding and blocks Submit.

## The AI provider

AI rules and **Fix with AI** need an AI provider. Set it on **Admin › AI**:

| Field | Value |
|---|---|
| Provider | OpenAI-compatible, Anthropic, or Off |
| Address | `https`; plain `http` only for localhost |
| Model | The model name |
| Key | Stored encrypted; the page shows its last characters |
| Price | Per million tokens, for the AI usage panel |

**Test** sends a small request and shows the answer time.

The provider can also be set in `config.yaml` (`ai.*`). There, `ai.api_key_env` names an environment variable that holds the key.

`yars lint --all` and `yars mcp` on a clone use the provider in `config.yaml` only, with its key from your environment. A provider set on **Admin › AI** stays on the server; the AI rules are then skipped with a warning.

Each part of the target is one question: the title, each section, each details row.

The finding's text goes to the model marked as data. A text can still talk a model into passing it. Keep AI rules at `warning`. Keep what must hold in pattern, built-in or script rules.

Without a provider, AI rules cannot run. Check then shows "AI checks failed", but holds nothing. Set a provider, or turn the rule off.

**Admin › System › AI usage** counts the calls, tokens and cost per user.
