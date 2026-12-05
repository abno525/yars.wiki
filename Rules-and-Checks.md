# Rules and Checks

Rules keep findings uniform. Every finding then has the same shape, words and CVSS form.

A reviewer then reads content, not typos. The review gets shorter.

A new data folder has no rules. Admins add them on **Admin › Rules**. **Add starter rules** there gives a first set, each turned off.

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

Two more keys:

| Key | Does |
|---|---|
| `exclude: code` | A pattern leaves out code: fenced blocks, indented blocks and code spans. The editor's **Skip code** box. |
| `engagements` | A list of engagement IDs. The rule runs only there. The editor has no field for it; write it in the file. |

A rule shows up to 20 results per finding. A last row then counts the rest: `and 5 more`.

Every field, the script's input and output, and the limits are in [rules.md](https://github.com/abno525/yars/blob/master/docs/rules.md).

## Levels

| Level | Effect |
|---|---|
| `error` (the default) | An open pattern or built-in error blocks Submit. |
| `warning` | Shown, but Submit goes ahead. |

Any open result, a warning too, holds Sign off and Approve. Fix it, or dismiss it. A script's error holds them once a Check found it.

In the simple workflow, Complete waits as Approve does.

| Who may dismiss | |
|---|---|
| A warning | Anyone who may edit the finding |
| An error | A reviewer or director who may edit the finding |
| An error on your own finding | Another reviewer, or a director. In the simple workflow, you. |

A dismissed result no longer counts. A dismissal covers the matches the result had when it was made. One more match in that place opens it again.

A rule renamed on **Admin › Rules** keeps its dismissals. A section or details row renamed on **Admin › Structure** is renamed in the rule targets too.

## When rules run

| Where | Rules |
|---|---|
| The editor, while you type a section | Pattern and built-in, as hints |
| The finding page's Checks strip | Pattern and built-in now, plus the last Check's results |
| **Check** on the finding page | All of them. A stored check run; new results arrive as chat comments |
| Submit | Pattern and built-in |
| Approve, Complete | All of them, only while Require Check is off |
| `git push` | Pattern, built-in and script; not AI |
| Pre-commit hook, `yars lint --staged` | Pattern and built-in, on the server. `--all` adds script and AI |
| `yars lint` | Pattern and built-in; `--all` adds script and AI |
| MCP `lint_finding` | Pattern and built-in; `all: true` adds script and AI. On the server that is a stored check run |
| MCP `start_check` | All of them, as **Check** does |
| **Admin › Rules › Test bench** | One rule, on one finding or a whole engagement |
| **Try unsaved** in the rule editor | The rule as typed, on the Test bench's finding. Writes nothing |

**Check runs at once** on **Admin › Rules** sets how many check runs the server runs together: 4 by default, 1 to 32. More wait in a queue. A free place goes to the account with the fewest checks running.

In a Check, each script and each AI rule has 90 seconds of its own.

**Cancel** on the Checks strip stops a Check or a Fix with AI, also one in the queue. A cancelled Check leaves no results and no thread.

A script or AI rule does not run again on unchanged text. The server keeps its result. A push and `yars lint --all` run it each time.

## Require Check

**Require Check** is a setting on **Admin › Rules**. It is on by default.

With it on, Sign off and Approve wait for a finished Check of the finding's current text and of the rules as they are now. In the simple workflow, Complete waits.

The buttons then read **Run Check first**. The reason is one of these:

| Reason | Do |
|---|---|
| `no check run yet` | Press Check |
| `the content changed since the last check` | Press Check again |
| `the rules changed since the last check` | Press Check again |
| `a check is still running` | Wait for it |
| `the last check failed` | Read the error, press Check again |
| `the last check was interrupted` | Press Check again (a restart cut it off) |

After a rule changes, every checked finding needs a new Check. **Check stale** in the inbox starts them for your queues in one press.

While no rule is turned on, nothing waits.

## Where rules live

Rules are YAML files and scripts in `.yars/rules/` of the main repository.

**Admin › Rules** writes them. Each save is a commit.

The **Rule pack** panel there has three buttons:

- **Add starter rules**: a small set of pattern and built-in rules, each turned off.
- **Export**: every rule as one YAML file.
- **Import**: adds the rules of such a file, each turned off. An ID that exists is skipped.

A director with the admin flag can also push rules from a main clone. In the simple workflow, the admin flag alone is enough. See [Working-with-Git](Working-with-Git#settings-by-push).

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
| Limit | The most the AI calls of the last 30 days may cost. Needs a price |

**Test** sends a small request and shows the answer time.

The provider can also be set in `config.yaml` (`ai.*`). There, `ai.api_key_env` names an environment variable that holds the key. Its name starts with `YARS_`.

On the server's data folder, `yars lint --all` uses the provider saved on **Admin › AI**. In a clone, `yars lint --all` and `yars mcp` use the provider in `config.yaml` only, with its key from your environment.

Each part of the target is one question: the title, each section, each details row.

The finding's text goes to the model marked as data. A text can still talk a model into passing it. Keep AI rules at `warning`. Keep what must hold in pattern, built-in or script rules.

An AI rule that could not run holds nothing, at level `error` too. Check then shows "AI checks failed" with **Retry**, but Sign off and Approve go through. This holds without a provider, when the call fails, and when the spend limit is reached.

Once the limit is reached, AI rules are skipped and Fix with AI is refused. Admin › AI shows **Limit reached**.

**Admin › System › AI usage** counts the calls, tokens and cost per user.

## Fix with AI

**Fix with AI** on the Checks strip asks the provider to fix the open results of the last Check. A Check follows.

- It fixes results in a section, the title or a details row.
- Each fix is a commit by `AI for <you>`. History shows it.
- A fix is kept only when it passes: it changes only the paragraph with the quote, and the rule no longer finds the problem.
- A result that is not fixed says why in its chat thread.
- It needs a draft or a finding in verification, and that you may edit it.

## AI off for an engagement

Some clients allow no AI on their findings. The engagement's **Settings** tab has an AI switch for that. A director flips it.

With AI off, no AI rule runs on the engagement's findings, Fix with AI is refused, and nothing of them is sent to the provider. The other rules run as before.

The switch is the key `ai: off` in `engagement.yaml`, so a clone has it too. A retest takes its source's switch.

Details: [rules.md](https://github.com/abno525/yars/blob/master/docs/rules.md#ai-off-for-an-engagement).
