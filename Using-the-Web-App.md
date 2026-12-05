# Using the Web App

Open pages update live: an edit, a push or a status change shows without a reload.

Times on the pages are in your browser's time zone.

## Top bar

| Item | Does |
|---|---|
| Engagement picker | Opens an engagement |
| Findings (`f`) | The findings of the engagement you are in, or opened last |
| Inbox (`i`) | Your queues; the badge counts what waits for you |
| Templates | The finding templates, for every account ([Templates](#templates)) |
| Admin | The Admin pages, for admins ([Administration](Administration)) |
| Your name | Settings |
| Go to (`Ctrl+K`) | Finds a finding by ID, number or title in any engagement you see |

## Engagements

The home page lists the engagements you see. Filter All, Active or Archived (`1`–`3`).

Each row shows the type (Pentest or Retest), the state, the dates, the findings and how many are reported.

- **New engagement** (`n`): directors and admins. ID, name, client, dates and team.
- **Archive** (`a`) and **Reopen** (`r`) on the focused row: directors. An archived engagement is read only.
- **Clone** at the bottom: the git command for the main repository, made for your account. Directors and admins get every engagement; everyone else gets their own. `c` copies it. See [Working with Git](Working-with-Git#clone).

## An engagement's findings

![The findings list of an engagement](https://raw.githubusercontent.com/wiki/abno525/yars/images/findings-list.png)

The head holds **Export** ([Reporting and Exports](Reporting-and-Exports)), **New retest** (directors) and **New finding** (`n`).

The tabs are Findings, Team board (`t` or `b`), Overview (`o`), Report (`r`) and Settings (`s`).

Two bars show progress (reported of all) and the findings by severity.

**Filters.** All, Draft, Verification, Signed off, Complete, Reported, Withdrawn. Simple mode has no Verification or Signed off. Digits `1`–`9` pick them. All leaves withdrawn findings out.

**Search.** Matches the ID, the title, or an asset's host or URL. `/` puts the cursor in it.

**Sort.** Click a column head; click again to reverse. Chat sorts the most open threads first.

The list keeps its filter, sort and search when you come back to it, until the browser tab closes.

**Columns.** ID, Title, Severity, CVSS, Status, Chat (open threads), Author, Reviewers. A reviewer who signed off is marked. A retest adds Result. Simple mode has no Reviewers column.

**Bulk.** Tick rows (`x`, or `Shift+Space` for a range). Then **Set state**, or **Assign reviewers**. `Shift+S`, `Shift+A` and `Shift+P` act on the ticked rows. [Workflow](Workflow#bulk-changes) lists the entries per role.

A Clone bar under the list holds the engagement's git command; `c` copies it.

The other tabs:

| Tab | Shows |
|---|---|
| Overview | Totals, progress, open threads, and a tile per severity |
| Report | The engagement's report sections and a severity chart; they go into exports |
| Settings | General (name, client, dates, the AI switch; directors) and Team (directors and admins) |

The AI switch is for a client that allows no AI on its findings. See [Rules and Checks](Rules-and-Checks#ai-off-for-an-engagement).

The team of an archived engagement cannot change. Reopen it first.

## A finding

![A finding page](https://raw.githubusercontent.com/wiki/abno525/yars/images/finding.png)

**Head.** ID, title, status, severity and score, author, and the lead it was made from. Then:

- **More**: Rename, Edit all (`Shift+E`), Save all (`Ctrl+Shift+S`), Merge into (directors) and Save as template.
- **Hide chat** (`Shift+L`), remembered in this browser.
- **History** (`Shift+H`).
- **Export**.

**Workflow bar.** The steps, the reviewers, a state line, **Check** (`Shift+C`) and the action buttons. A ticked reviewer has signed off. The state line says what holds the finding: errors to fix, warnings open, "Run Check first", "Needs 1 sign-off".

- Return, Withdraw and Revert open a reason form; `Ctrl+Enter` sends it. If your session expired, the reason stays in its box.
- **Take back** (`Shift+T`) sits beside Withdraw while the finding is in verification.
- After **Sign off** or **Approve**, the page opens the next finding of your queue.
- A banner shows who returned or withdrew the finding, and why.

[Workflow](Workflow) says who may press what.

**Panels.** One per part of the finding, top to bottom:

| Panel | Holds |
|---|---|
| Details | The details rows (set in Admin › Structure) |
| Affected assets | Host, URL, port and note per row |
| CVSS | The vector, its metrics and their reasons |
| One per section | Description, Impact, Steps to Reproduce… (as configured) |
| Attachments | The finding's files |
| Checks | Rule results: errors and warnings |

### Editing

- **Edit** on a panel, or `e` on the selected one. `j` and `k` move between panels.
- A section's editor has Write, Split and Preview views. Rule hints show while you type.
- **Save** (`Ctrl+S`). **Cancel** or `Esc` asks first when you changed something.
- Every editor keeps what you type as a draft in this browser, for up to 14 days. **Restore** brings it back. Save, Cancel and Log out remove it.
- A panel's head says who else is editing it: "bob is editing".
- When someone saved the part meanwhile, YARS shows both versions: **Show diff**, **Take theirs**, **Keep mine**.

Each save is a git commit by you.

**The title.** Double-click it, or choose **More › Rename**. `Enter` or `Ctrl+S` saves; `Esc` cancels. A title is one line of 1 to 200 characters. A renamed finding keeps its folder name; its address stays the same.

**Edit all and Save all.** **More › Edit all** opens every editor of the page. **More › Save all** saves the open editors in one commit.

- Each part is checked as its own Save checks it. When one is refused, nothing is saved. That editor says why; the others keep what you typed.
- An editor you did not change saves nothing and closes. What someone else changed meanwhile stays.
- A section in conflict waits for **Keep mine** or **Take theirs**.

On a finding you may not edit, Rename, Edit all and Save all are disabled.

**CVSS.** The editor is a calculator. A metric off the team's standard needs a reason. **All reasons** shows a reason box for every metric. A reason at the standard is saved, and printed in the report too. Changing a metric empties its reason.

### Checks

**Check** runs every rule on the finding. The Checks panel lists each result: level, message, quote and section.

- **Cancel** stops a Check or a Fix with AI, also one that waits in the queue. A cancelled Check leaves nothing; the Check before it counts again.
- **Dismiss** a result with a reason. Warnings: anyone who may edit. Errors: reviewers and directors. An error on your own finding: another reviewer or a director.
- **Dismissed** lists them, with **Restore**.
- **Fix with AI** asks the AI provider to fix each open result of the last Check: in a section, the title or a details row. Each fix is your commit, marked AI, with a reply in its thread; a Check follows. Drafts and verification only.
- **Retry** runs a rule that failed again.

A check posts each problem as a thread on its section. The thread resolves when a later check no longer finds it.

[Rules and Checks](Rules-and-Checks) covers the rules.

### Chat

The right column. Chat lives in the server's database, not in git.

- Write a message, pick a section (or General), **Send** (`Ctrl+Enter`).
- **Comment** on a panel (`c`) writes a message about that section. The panel shows its open-thread count.
- **Reply**, **Resolve** (`r`), **Reopen**. In a reply, `Enter` starts a new line and `Ctrl+Enter` sends. A resolved thread folds to one line. A reply to a resolved thread opens it again.
- **Edit** and **Delete** stand under your own messages. An edited message shows "edited". A deleted one stays in its place as "Deleted", with its replies.
- `@bob` notifies bob. When he gets no notice, "Not notified: @bob" says so.
- Workflow events sit in the timeline: submitted, signed off, returned with its reason…
- Messages an AI wrote carry an AI tag. A write through an MCP token shows the token's number after the name, such as `#12`.

Above the chat, **Possible duplicates** lists findings with a similar title or assets. A director can merge into one: its sections, assets and attachments move there, and this one is withdrawn.

### History

Every commit and workflow event of the finding. Filter All, Content or Status. Pick a change to see its diff, section by section. The author, while they may edit, or a director may **Restore** a section to that version. YARS asks first.

**Since my sign-off** is for a reviewer whose signed text has changed since. It shows every change since that sign-off as one diff. It covers the text, not the attachments.

## Attachments, redaction and purge

- **Add file** in a section's editor: images and text files, up to 10 MB each. Pick several, paste them, or drop them on the editor: up to 10 at once. **Insert** puts a link or picture into the text.
- BMP and WebP pictures are stored as PNG.
- An image opens the **Redact** dialog before it uploads. Draw boxes over what must not show; `Ctrl+Z` undoes one.
- **Redact** in the editor's file list redacts an image already attached. It saves a new version, and also redacts the copies in retests you may edit.
- A dot on a file means an earlier version is still in git history.
- **Purge** (directors) removes that earlier version from history. Every existing clone must be made again.
- The Purge page lists the retests that hold a copy. Purge there too.

## Retests

A director starts one with **New retest** on the engagement.

- Pick the findings. Only complete and reported ones are listed. A free ID is filled in.
- Set the name, client, dates, and who retests.
- YARS makes a new engagement of type Retest, with a copy of each finding. It takes the source's AI switch.

Each copy has a retest panel with the original beside it. Choose **Fixed**, **Partially fixed** or **Not fixed**. Submit (or Complete) waits for that choice. Findings added in the retest show "new" in the Result column.

## Team board

Each engagement has one: leads, the notes that come before findings.

- **New lead** (`n`): title, host, state and a first message.
- States: Open, Analyzing, Confirmed, Info, Dismissed. Filter by state or search.
- Pick a lead to see its thread. Reply, or change its state or severity. `@name` in a reply notifies that person.
- **Edit**, at the end of the thread's title line, changes the lead's title and host. Not after it became a finding.
- The table shows 200 leads. **Load 200 more** shows more, up to 2,000.
- **Make finding** (`m`): for Confirmed and Info leads. It copies the title, host, severity and first message. The finding's head links back to the lead.
- **Dismiss** (`d`): with a reason.

## Inbox

![The inbox](https://raw.githubusercontent.com/wiki/abno525/yars/images/inbox.png)

The inbox holds what waits for you, across every open engagement you see. It updates itself within about two seconds.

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
- **Check stale** starts new Checks after a rule changed, for the findings of Awaiting my review and Ready to approve. In simple mode it takes the drafts you wrote. 100 at most per press.
- "edited after your review" opens History's Since my sign-off.
- Directors get the bulk bar over Ready to approve and Ready to mark reported.
- **Mark all read** (`m`) clears Notifications or New on team board.

In simple mode: Notifications, Ready to mark reported, Open threads on my findings, New on team board.

## Notifications

**History**, in the Notifications queue, opens the full list, 50 rows at a time. Opening a notification, or the finding it is about, marks it read. A notice about a chat message opens the finding at that thread.

| Event | Goes to |
|---|---|
| Returned to me | The author |
| Review requested | The reviewers, at Submit; a reviewer added in verification; a reviewer whose sign-off a change voided |
| Taken back | The reviewers |
| Unassigned | A reviewer taken off a finding in verification |
| Reply in my thread | Who started the thread |
| New thread | The author, for a new thread on their finding |
| Signed off | The author |
| Approved ("Completed" in simple mode) | The author |
| Reverted | The author and the reviewers; also a restore after a withdrawal |
| Withdrawn | The author and the reviewers |
| Reported | The author and the reviewers |
| Mentioned | Each `@name`, in the chat or on the team board |
| Check finished | The author, when someone else started the run |
| Retest assigned | The retester |
| Token expiring | The owner, 7 days before |
| Webhook off | Every admin, in app only |

Nobody is told about their own action. Only people who can see the engagement are told.

## Settings

| Section | Holds |
|---|---|
| Account | Your email; your role and admin flag |
| Preferences | Theme (Light, Dark, System); keyboard shortcuts on or off |
| Password | At least 10 characters, at most 72 bytes |
| Tokens | MCP and git tokens: what each may do, for which engagements, until when. New token asks for your password. A token is shown once |
| Connections | Your own Confluence and Jira keys |
| Notifications | In app and Email, per event. Email shows when the server can send mail |
| About | The version, the license and a link to the source |
| Developers | The reference docs, with this server's URLs: MCP, Script rules, Script exporters, Git, Config, Webhooks, Templates |

A save keeps the page where it was. A new theme shows at once.

## Templates

**Templates** in the top bar lists the finding templates. Every account may make, change and delete them.

- Type a title and press **New template** (`n`). It opens with the configured sections, empty.
- A template's page is laid out like a finding's: Template (title, severity, score), Details, CVSS with the calculator, and the sections. It has no chat and no checks.
- **More › Save as template** on a finding makes one from it. It never takes the finding's ID, author, assets or attachments.
- **New finding** starts from Blank. Pick **Template** to start from one. The finding takes the sections, the severity, the CVSS vector with its reasons, and the Details rows.
- Each save is a commit in the main repository. **History** (`Shift+H`) lists a template's versions.
- Over git, only a director pushes `.yars/templates/`.

Details: [templates.md](https://github.com/abno525/yars/blob/master/docs/templates.md).

## Keyboard shortcuts

Press `?` on any page for the keys that work there. Turn them off under Settings › Preferences.

| Where | Key | Does |
|---|---|---|
| Anywhere | `?` | Shortcut list |
| | `/` | Search, or Go to |
| | `Ctrl+K` | Go to |
| | `i`, `f` | Inbox, Findings |
| | `n` | New: finding, engagement, lead, token, template… |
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
| | `Shift+E`, `Ctrl+Shift+S` | Edit all, Save all |
| | `l` `→`, `h` `←` | Into the chat, back |
| | `Shift+C`, `Shift+H` | Check, History |
| | `Shift+S` `Shift+O` `Shift+A` `Shift+P` | Submit, Sign off, Approve (Complete), Mark reported |
| | `Shift+R` `Shift+W` `Shift+U` `Shift+T` | Return, Withdraw, Revert or Restore, Take back |
| | `Ctrl+S`, `Ctrl+Z` | In the Redact dialog: save, undo |
| Settings | `j` `k` `↓` `↑` | Next or previous panel |
| | `Enter` | Into the panel; in it, save |
| | `←` `→` | Change the choice (theme, shortcuts) |
| | `Esc` | Back to the panel |
| Chat | `c` | Comment on the panel |
| | `j` `k` | Next or previous comment |
| | `r` | Resolve the comment |
| | `Ctrl+Enter` | Send |
| | `Shift+L` | Hide or show the chat |
| | any other key | Start writing |

The keys follow the place of a letter, so they also work on a keyboard without Latin letters.
