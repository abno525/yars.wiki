# Workflow

A data folder runs one of two workflows. You choose it at `yars init`; it cannot change later.

- **Standard** (`yars init`): draft → verification → signed off → complete → reported. Roles, reviewers and sign-off.
- **Simple** (`yars init --simple`): draft → complete → reported. No roles, no reviewers.

The same rules hold on the website, over git and over MCP.

## Roles

| Role | Can |
|---|---|
| Pentester | Write findings and templates. Submit, take back, revert, withdraw and mark reported their own |
| Reviewer | All of the above. Review: sign off or return. Dismiss check errors on other people's findings |
| Director | Everything: approve, act on any finding, edit complete ones, merge, purge, start retests, archive engagements |

Roles only add power: pentester < reviewer < director.

**Admin** is a separate flag on any account. It opens the Admin pages ([Administration](Administration)). It gives no workflow rights.

Directors and admins see every engagement and create engagements. Pentesters and reviewers see only engagements whose team they are on.

## Statuses

| Status | Means |
|---|---|
| draft | Being written |
| verification | Submitted; waiting for review |
| signed off | Every assigned reviewer has signed off. Shown on the website only; MCP still says verification |
| complete | Approved by a director |
| reported | Delivered to the client |
| withdrawn | Out of the report, with a reason; can be restored |

## Who may do what

| Action | Key | From → to | Who | Gate |
|---|---|---|---|---|
| Submit | `Shift+S` | draft → verification | Author or director | Content gate; no pattern or built-in rule errors |
| Return | `Shift+R` | verification → draft | Assigned reviewer or director | A reason |
| Sign off | `Shift+O` | stays in verification | Assigned reviewer or director, once per version | Require Check; no open checks; the version you saw |
| Take back | `Shift+T` | verification → draft | Author or director | None |
| Approve | `Shift+A` | verification → complete | Director | A sign-off by an assigned reviewer other than you; content gate; Require Check; no open checks; the version you saw |
| Revert | `Shift+U` | complete → verification | Author or director | A reason |
| Mark reported | `Shift+P` | complete → reported | Author or director | None |
| Revert | `Shift+U` | reported → complete | Author or director | A reason |
| Withdraw | `Shift+W` | any → withdrawn | Author (draft or verification), director (any status) | A reason |
| Restore | `Shift+U` | withdrawn → draft | Author or director | None |

The keys work on the finding page. A key does nothing when its button is missing or disabled.

The author cannot sign off their own finding, unless they are a director. A director may sign off without being assigned; they then join the reviewers.

Approve needs one sign-off, not all of them. Without one, the bar shows a disabled Approve and "Needs 1 sign-off".

After Sign off, the page opens the next finding of your Awaiting my review queue; after Approve, the next of Ready to approve.

Take back is a button beside Withdraw while the finding is in verification. The findings list's **Set state › Draft · take back** and MCP's `take_back` do the same.

A send to a destination that marks findings reported also moves them to reported. [Reporting and Exports](Reporting-and-Exports) explains it.

## The gates

**Content gate** (Submit, Approve, Complete):

- at least one reviewer (standard workflow only);
- a title;
- a CVSS vector or a severity;
- a reason for each non-standard CVSS value;
- on a retest finding, the retest result.

**Rule errors.** Submit runs the pattern and built-in rules. An error that is not dismissed blocks it. Scripts and AI rules never hold a Submit: **Check** runs them, and Sign off and Approve read that Check. While Require Check is off, Approve runs every rule itself.

**Open checks.** Sign off and Approve wait while any check result is open, warnings too. Fix it, or dismiss it with a reason. Anyone who may edit dismisses warnings; errors need a reviewer or a director. An error on your own finding needs another reviewer or a director.

**Require Check.** On by default, under **Admin › Rules**. Sign off and Approve then need a finished Check of the current text, run with the rules as they are now. The bar says "Run Check first". It applies only while at least one rule is on. A new data folder has none.

**The version you saw.** Sign off and Approve are for the text and attachments the page showed. If someone changed them since, YARS refuses and asks you to read the finding again.

Rules and checks are explained in [Rules and Checks](Rules-and-Checks).

## Sign-offs and approvals follow the text

- A sign-off counts only for the text it was given on. Edit a finding in verification, and its reviewers sign off again. They get Review requested once more.
- Adding or changing an attachment in verification drops the sign-offs too.
- **History › Since my sign-off** shows a reviewer what changed since their sign-off.
- Submit, Return, Take back and Revert to verification clear every sign-off.
- Revert to verification also clears the approval. Revert to complete keeps it.
- A director's edit of a complete or reported finding keeps its status.

## Who may edit

| Status | Who edits the content |
|---|---|
| draft, verification | Anyone who can see the engagement |
| complete, reported, withdrawn | Directors only |

An archived engagement is read only for everyone.

## Reviewers

- The author or a director picks the reviewers: the **+** beside Reviewers on the workflow bar. Only in draft or verification.
- A reviewer may add other reviewers (the bulk bar's **Assign reviewers**, or MCP), but never themselves. Someone else always chooses who reviews.
- Reviewers on the team and directors can review. The author never can.
- **Assign all** adds every reviewer-role account on the team.
- A finding in verification keeps at least one reviewer.
- When someone changed the reviewers since you opened the page, your change is refused. Choose again.

## Bulk changes

The findings list has a **Set state** menu for the ticked rows. Directors also get it in the inbox, over Ready to approve and Ready to mark reported.

| Role | Set state entries |
|---|---|
| Pentester (own findings only) | Verification · submit, Draft · take back, Reported · mark reported, Verification · revert, Complete · revert, Withdrawn |
| Reviewer | Signed off · sign off, Draft · return |
| Director | Draft · take back, Verification · submit, Complete · approve, Reported · mark reported, Verification · revert, Complete · revert, Withdrawn |

- Each row is checked on its own. The bar reports "N moved · M skipped"; a skipped row says why on hover.
- Return, Withdraw and the reverts ask for one reason for every row.
- Below director, bulk Withdrawn takes drafts only.
- The bulk bar signs off and approves without opening the finding.
- Reviewers and directors also get **Assign reviewers**.

## Simple workflow

![A complete finding in simple mode](https://raw.githubusercontent.com/wiki/abno525/yars/images/simple-bar.png)

`yars init --simple` sets it up. Draft → complete → reported, plus withdrawn.

- **No roles.** An account is an admin or not. Every account has a director's rights: complete, revert, merge, purge, retests, archive, edit complete findings.
- **Admin** still opens the Admin pages, and may push `config.yaml` and rules.
- **No reviewers, no sign-off, no verification.** The bar shows the author where the reviewers would be.

| Action | Key | From → to | Gate |
|---|---|---|---|
| Complete | `Shift+A` | draft → complete | Content gate without reviewers; no rule errors; no open checks; Require Check; the version you saw |
| Revert | `Shift+U` | complete → draft | A reason |
| Mark reported | `Shift+P` | complete → reported | None |
| Revert | `Shift+U` | reported → complete | A reason |
| Withdraw | `Shift+W` | draft, complete or reported → withdrawn | A reason |
| Restore | `Shift+U` | withdrawn → draft | None |

Any account may take any of these actions, on any finding it can see.

The bulk menu is the same for everyone: Complete, Reported · mark reported, Draft · revert, Back to complete · revert, Withdrawn.

The inbox shows Notifications, Ready to mark reported, Open threads on my findings and New on team board.

The choice is fixed. A push that changes `workflow:` in `.yars/config.yaml` is refused. `yars serve` does not start when a committed `config.yaml` disagrees with the database.

Commands differ a little: `useradd` takes no `--role`, and `yars role` is refused. See [Command Reference](Command-Reference).
