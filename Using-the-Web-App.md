# Using the Web App

Open pages update live: an edit, a push or a status change shows without a reload.

## Top bar

| Item | Does |
|---|---|
| Engagement picker | Opens an engagement |
| Findings (`f`) | The findings of the engagement you are in, or opened last |
| Inbox (`i`) | Your queues; the badge counts what waits for you |
| Admin | The Admin pages, for admins ([Administration](Administration)) |
| Your name | Settings |
| Go to (`Ctrl+K`) | Finds a finding by ID, number or title in any engagement you see |

## Engagements

The home page lists the engagements you see. Filter All, Active or Archived (`1`–`3`).

Each row shows the type (Pentest or Retest), the state, the dates, the findings and how many are reported.

- **New engagement** (`n`): directors and admins. ID, name, client, dates and team.
- **Archive** (`a`) and **Reopen** (`r`) on the focused row: directors. An archived engagement is read only.
- **Clone** at the bottom: the git command for the main repository and its engagements. `c` copies it. It suits directors and admins, who can fetch every engagement; everyone else clones their engagement from its own Clone bar ([Working with Git](Working-with-Git)).

## An engagement's findings

![The findings list of an engagement](https://raw.githubusercontent.com/wiki/abno525/yars/images/findings-list.png)

The head holds **Export** ([Reporting and Exports](Reporting-and-Exports)), **New retest** (directors) and **New finding** (`n`).

The tabs are Findings, Team board (`t` or `b`), Overview (`o`), Report (`r`) and Settings (`s`).

Two bars show progress (reported of all) and the findings by severity.

**Filters.** All, Draft, Verification, Signed off, Complete, Reported, Withdrawn. Simple mode has no Verification or Signed off. Digits `1`–`9` pick them. All leaves withdrawn findings out.

**Search.** Matches the ID, the title, or an asset's host or URL. `/` puts the cursor in it.

**Sort.** Click a column head; click again to reverse. Chat sorts the most open threads first.

**Columns.** ID, Title, Severity, CVSS, Status, Chat (open threads), Author, Reviewers. A reviewer who signed off is marked. A retest adds Result. Simple mode has no Reviewers column.

**Bulk.** Tick rows (`x`, or `Shift+Space` for a range). Then **Set state**, or **Assign reviewers**. `Shift+S`, `Shift+A` and `Shift+P` act on the ticked rows. [Workflow](Workflow#bulk-changes) lists the entries per role.

A Clone bar under the list holds the engagement's git command; `c` copies it.

The other tabs:

| Tab | Shows |
|---|---|
| Overview | Totals, progress, open threads, and a tile per severity |
| Report | The engagement's report sections and a severity chart; they go into exports |
| Settings | General (name, client, dates; directors) and Team (directors and admins) |

## A finding

![A finding page](https://raw.githubusercontent.com/wiki/abno525/yars/images/finding.png)

**Head.** ID, title, status, severity and score, author. Then:

- **More**: Merge into (directors) and Save as template (reviewers and directors).
- **Hide chat** (`Ctrl+H`), remembered in this browser.
- **History** (`Shift+H`).
- **Export**.

**Workflow bar.** The steps, the reviewers, a state line, **Check** (`Shift+C`) and the action buttons. A ticked reviewer has signed off. The state line says what holds the finding: errors to fix, warnings open, "Run Check first", "Needs 1 sign-off". Return, Withdraw and Revert open a reason form; `Ctrl+Enter` sends it. A banner shows who returned or withdrew the finding, and why.

[Workflow](Workflow) says who may press what.

**Panels.** One per part of the finding, top to bottom:

| Panel | Holds |
|---|---|
| Details | The details rows (set in Admin › Structure) |
| Affected assets | Host, URL, port and note per row |
| CVSS | The vector, its metrics and a reason for each non-standard value |
| One per section | Description, Impact, Steps to Reproduce… (as configured) |
| Attachments | The finding's files |
| Checks | Rule results: errors and warnings |

### Editing

- **Edit** on a panel, or `e` on the selected one. `j` and `k` move between panels.
- The editor has Write, Split and Preview views. Rule hints show while you type.
- **Save** (`Ctrl+S`). **Cancel** or `Esc` asks first when you changed something.
- Unsaved text is kept in the browser. **Restore** brings it back.
- A panel's head says who else is editing it: "bob is editing".
- When someone saved the section meanwhile, YARS shows both versions: **Show diff**, **Take theirs**, **Keep mine**.

Each save is a git commit by you.

### Checks

**Check** runs every rule on the finding. The Checks panel lists each result: level, message, quote and section.

- **Dismiss** a result with a reason. Warnings: anyone who may edit. Errors: reviewers and directors.
- **Dismissed** lists them, with **Restore**.
- **Fix with AI** asks the AI provider to rewrite the quoted text of each open result of the last Check. Each fix is your commit, marked AI, with a reply in its thread; a Check follows. Drafts and verification only.
- **Retry** runs a rule that failed again.

A check posts each problem as a thread on its section. The thread resolves when a later check no longer finds it.

[Rules and Checks](Rules-and-Checks) covers the rules.

### Chat

The right column. Chat lives in the server's database, not in git.

- Write a message, pick a section (or General), **Send** (`Ctrl+Enter`).
- **Comment** on a panel (`c`) writes a message about that section. The panel shows its open-thread count.
- **Reply**, **Resolve** (`r`), **Reopen**. A resolved thread folds to one line.
- `@bob` notifies bob.
- Workflow events sit in the timeline: submitted, signed off, returned with its reason…
- Messages an AI wrote carry an AI tag.

Above the chat, **Possible duplicates** lists findings with a similar title or assets. A director can merge into one: its sections, assets and attachments move there, and this one is withdrawn.

### History

Every commit and workflow event of the finding. Filter All, Content or Status. Pick a change to see its diff, section by section. The author, while they may edit, or a director may **Restore** a section to that version.

## Attachments, redaction and purge

- **Add file** in a section's editor: images and text files, up to 10 MB. **Insert** puts its link or picture into the text.
- An image opens the **Redact** dialog before it uploads. Draw boxes over what must not show; `Ctrl+Z` undoes one.
- **Redact** in the editor's file list redacts an image already attached. It saves a new version, and also redacts the copies in retests you may edit.
- A dot on a file means an earlier version is still in git history.
- **Purge** (directors) removes that earlier version from history. Every existing clone must be made again.
- The Purge page lists the retests that hold a copy. Purge there too.

## Retests

A director starts one with **New retest** on the engagement.

- Pick the findings; complete and reported ones are ticked. A free ID is filled in.
- Set the name, client, dates, and who retests.
- YARS makes a new engagement of type Retest, with a copy of each finding.

Each copy has a retest panel with the original beside it. Choose **Fixed**, **Partially fixed** or **Not fixed**. Submit (or Complete) waits for that choice. Findings added in the retest show "new" in the Result column.

## Team board

Each engagement has one: leads, the notes that come before findings.

- **New lead** (`n`): title, host, state and a first message.
- States: Open, Analyzing, Confirmed, Info, Dismissed. Filter by state or search.
- Pick a lead to see its thread. Reply, or change its state or severity.
- **Make finding** (`m`): for Confirmed and Info leads.
- **Dismiss** (`d`): with a reason.

## Inbox

![The inbox](https://raw.githubusercontent.com/wiki/abno525/yars/images/inbox.png)

The inbox holds what waits for you, across every open engagement you see.

| Queue | Holds | Role |
|---|---|---|
| Notifications | Unread notifications | Everyone |
| Returned to me | Your drafts that came back from review | Pentester |
| Awaiting my review | Findings in verification you review and have not signed off | Reviewer |
| Ready to approve | Findings signed off by a reviewer other than you, with no open checks | Director |
| Ready to mark reported | Complete findings | Director |
| Open threads on my findings | Open threads on findings you wrote or review, where someone else wrote last | Pentester, reviewer |
| New on team board | Leads with something new for you | Everyone |

- A queue of another role shows too when it holds something.
- Drafts that were not returned are not listed; the findings list has them.
- With Require Check on, Ready to approve waits for a current Check.
- Directors get the bulk bar over Ready to approve and Ready to mark reported.
- **Mark all read** (`m`) clears Notifications or New on team board.

In simple mode: Notifications, Ready to mark reported, Open threads on my findings, New on team board.

## Notifications

**History**, in the Notifications queue, opens the full list. Opening a notification marks it read.

| Event | Goes to |
|---|---|
| Review requested | The reviewers, at Submit; a reviewer added in verification |
| Returned to me | The author |
| Taken back | The reviewers |
| Approved ("Completed" in simple mode) | The author |
| Reverted | The author and the reviewers |
| Reply in my thread | Who started the thread |
| Mentioned | Each `@name` |
| Check finished | The author |
| Token expiring | The owner, 7 days before |

Nobody is told about their own action, except Check finished. Only people who can see the engagement are told.

## Settings

| Section | Holds |
|---|---|
| Account | Your email; your role and admin flag |
| Preferences | Theme (Light, Dark, System); keyboard shortcuts on or off |
| Password | At least 10 characters |
| Tokens | MCP and git tokens: what each may do, for which engagements, until when. Shown once |
| Connections | Your own Confluence and Jira keys |
| Notifications | In app and Email, per event. Email shows when the server can send mail |
| Developers | MCP, Script rules, Script exporters, Git, Config, Webhooks: the reference docs, with this server's URLs |

## Templates

New finding starts from a template or from Blank. **Templates** (linked under New finding's list) holds them. Reviewers and directors edit them, or save a finding as one (**More › Save as template**).

## Keyboard shortcuts

Press `?` on any page for the keys that work there. Turn them off under Settings › Preferences.

| Where | Key | Does |
|---|---|---|
| Anywhere | `?` | Shortcut list |
| | `/` | Search, or Go to |
| | `Ctrl+K` | Go to |
| | `i`, `f` | Inbox, Findings |
| | `n` | New: finding, engagement, lead, token… |
| | `1`–`9` | Filter |
| | `c` | Copy the clone command, where it is shown |
| | `a` | Add to the team (engagement Settings) |
| | `p` | Preview (Export) |
| | `Ctrl+S` | Save the form, else Search |
| | `Ctrl+Enter` | Send the form (chat, reply, reason) |
| | `Esc` | Close |
| Lists | `j` `k` `↓` `↑` | Next or previous row |
| | `Enter` | Open the row |
| | `x`, `Shift+Space` | Tick the row, tick a range |
| | `Shift+S` `Shift+A` `Shift+P` | Submit, approve (complete), mark reported the ticked rows |
| | `a` | Archive the focused row |
| | `r` | Reopen, reset the password of, or revoke the focused row |
| | `u` | Unlock the focused row |
| | `d` | Disable or enable the focused row |
| | `e` | Edit the focused row |
| | `m` | Mark all read |
| Engagement | `t` or `b`, `o`, `r`, `s` | Team board, Overview, Report, Settings |
| | `e` | Export |
| | `m`, `d` | Team board: make finding, dismiss |
| Finding | `j` `k` `↓` `↑` | Next or previous panel |
| | `e`, `Enter` | Edit the panel, press its button |
| | `l` `→`, `h` `←` | Into the chat, back |
| | `Shift+C`, `Shift+H` | Check, History |
| | `Shift+S` `Shift+O` `Shift+A` `Shift+P` | Submit, Sign off, Approve (Complete), Mark reported |
| | `Shift+R` `Shift+W` `Shift+U` | Return, Withdraw, Revert or Restore |
| | `Ctrl+H` | Hide or show the chat |
| Chat | `c` | Comment on the panel |
| | `j` `k` | Next or previous comment |
| | `r` | Resolve the comment |
| | any other key | Start writing |
