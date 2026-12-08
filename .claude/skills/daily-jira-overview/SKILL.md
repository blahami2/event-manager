---
name: daily-jira-overview
description: "Produce a concise, read-only daily overview of Jira issues assigned to or awaiting action from the current user, including pending responses, active focus, blockers, waiting work, and stale assignments. Use when the user asks for a daily Jira briefing, personal ticket overview, or what needs their attention."
---

# daily-jira-overview

Create a concise daily overview of unresolved Jira work assigned to the current user
and unresolved work assigned elsewhere that appears to require the current user's
attention.

## Safety: Strictly Read-Only

This skill must never change Jira.

- Only use the Jira MCP tools `get_me`, `search_issues`, `get_issue`, and
  `get_issue_links` (in Copilot CLI they may be prefixed, e.g.
  `dbgAtlassian-get_issue`).
- Never call tools that create, update, transition, link, comment on, or attach anything to Jira.
- Recommended next actions are suggestions for the user to perform manually. Never
  perform them. Do not suggest adding labels or other tracking metadata.
- If the overview cannot be produced with read-only operations, explain the limitation instead of modifying Jira.

## Change Anchor

The prompt may give an anchor date, e.g. `changed since 2026-09-19`. When it does,
the anchor is the start (00:00, report timezone) of that date. Otherwise the anchor
is the start of the previous working day. If the given date cannot be parsed
unambiguously, use the default anchor and say so in the Limitations note. The
anchor drives only the 🆕 marker and the Recently Changed section; the mention
search window and stale detection are unaffected, except as stated in step 3.

## Collection Procedure

1. Identify the current user with `get_me`. Record both the username/key and display
   name so comments can be attributed correctly.
2. Search all unresolved issues assigned to the current user:

   ```jql
   assignee = currentUser() AND resolution = Unresolved AND statusCategory != Done
   ORDER BY priority DESC, updated DESC
   ```

3. Search recently updated unresolved issues whose comments mention the current
   user's Jira username/key. Substitute the exact value returned by `get_me`:

   ```jql
   resolution = Unresolved AND statusCategory != Done
   AND comment ~ "<current-user-key>" AND updated >= -30d
   ORDER BY updated DESC
   ```

   Jira mentions are commonly stored as `[~username]`, so searching by the username
   is more reliable than searching by display name. This second search is required:
   work can be pending on the current user even when assigned to somebody else.
   The 30-day window avoids years-old mentions; widen it only if the user asks, or
   replace `-30d` with `"<anchor-date>"` when the anchor date is earlier than 30
   days ago.
4. Call `search_issues` with `max_results = 100` and a compact field list that
   always includes `updated`, e.g. `summary,status,priority,assignee,updated`. The
   tool does not paginate. If a search returns exactly 100 issues, the results may
   be truncated: split the JQL (for example by project or `updated` date range)
   until every query returns fewer than 100. Record every query, exactly as sent,
   that still returns 100 issues after splitting; these are reported in the
   Limitations note.
5. Merge and deduplicate both result sets by issue key. Keep track of whether each
   candidate came from assignment, mention, or both.
6. For every assigned issue, inspect its full details and recent comments with
   `get_issue`. For mention-only candidates, inspect the full issue and comments to
   determine whether the mention still represents a live action.
   Always pass an explicit field list that includes `updated`, e.g.
   `["summary", "status", "priority", "assignee", "updated", "description", "comment"]`.
   With an explicit list, `status`, `priority`, and `assignee` come back as raw
   objects; use their `name` / `displayName` values.
   The `updated` value returned by `get_issue` is the one reported for the issue.
   Do not use `updated` from `search_issues` for reporting: Jira search returns it
   rounded to whole seconds, so it would not match between runs.
   If a response is too large and is saved to a file, do not skip the issue. Extract
   the relevant parts from that file with the shell, for example:

   ```bash
   python3 - <file> <current-user-key> <<'EOF'
   import json, sys
   issue = json.load(open(sys.argv[1]))
   print("updated:", issue.get("updated"))
   comments = issue.get("comments", [])
   mention = f"[~{sys.argv[2]}]"
   picked = {id(c): c for c in comments[-8:]}
   picked.update({id(c): c for c in comments if mention in (c.get("body") or "")})
   for c in sorted(picked.values(), key=lambda c: c["created"]):
       print(c["created"], c["author"], ":", (c.get("body") or "")[:1500], "\n---")
   EOF
   ```

   Focus on the latest comments and those mentioning the current user. A large
   result is never by itself a reason to report an issue as uninspectable: the
   tool message names the saved file, and reading it with the snippet above is
   mandatory. Only if that fails, list the issue in the Limitations note with the
   file path and the error you got, rather than guessing its classification.
7. Check issue links with `get_issue_links` for every assigned issue whose summary
   contains `CLONE` (e.g. `XBID CLONE:`, `SMXBID CLONE:`), and whenever the issue or
   comments indicate a dependency, blocker, or related work.
8. For clone tickets, also inspect the source ticket: the link with
   `link_type = "Cloners"` and `direction_label = "clones"`, typically in another
   project such as XBID or SMXBID. Fetch it with
   `get_issue(<source-key>, ["summary", "status", "assignee", "updated", "comment"])`
   and review comments since the clone was created, prioritizing the latest ones.
   Look for questions, requests, customer input, decisions, or status changes that
   affect the XP ticket, even when the current user is not mentioned. Use them as
   evidence for classifying the XP ticket; do not list the source ticket as a
   separate item. State in the evidence when the finding comes from the source
   ticket, e.g. `On source XBID-8669, Alice asked on 2026-09-22 whether ...`.
9. Before writing the report, compare the collected assigned-issue keys with the
   keys represented in the report. Every unresolved assigned issue must be accounted
   for in a primary section; never silently omit one. Mention-only candidates may be
   omitted when inspection shows no current action, but a direct unresolved request
   to the current user must be included.
10. Base conclusions only on information visible in Jira. Do not invent project
    context, intent, deadlines, or responsibility.

## Classification Rules

Place each issue in the single most useful primary section. Mention secondary concerns in its evidence.

### Needs My Attention

Use this section when there is concrete evidence that the current user probably needs to act:

- another person asks a question or requests approval, review, clarification, confirmation, a decision, or other action;
- the current user is mentioned with an apparent request;
- another person's comment states that the current user was asked or reminded to
  perform an action, even if the issue is assigned to somebody else;
- the latest meaningful exchange leaves an explicit action with the current user;
- the issue was assigned to the current user and another person explicitly handed
  the next step to the current user or asked for it, with no later response
  visible.

Do not use a next step you infer yourself as grounds for this section; put it in
the recommended next action instead.

Before classifying a comment as pending, check later comments. Do not mark it pending if the current user subsequently answered or if another person resolved or superseded the request.

### Active Focus

Use this section for issues in an active status or with meaningful recent work where the next step is reasonably clear. Summarize the actual work theme from the issue and discussion, not merely its status.

### Blocked or Waiting

Use this section when the status, comments, or issue links show that progress depends on another person, team, decision, system, or issue. State what or whom it is waiting for when Jira provides that evidence.

For clones, weigh the source ticket's status:

- If the source is **Waiting for customer**, place the clone here, unless a direct
  request to the current user was made after that status change.
- If the source is **On hold**, do not assume either way. Determine the cause from
  the comments on both tickets, state it in the evidence, and classify
  accordingly; it may still require the current user's action.
- The clone's own status is not conclusive on its own; weigh it with the comments.

When an issue is both waiting and inactive for a long time, choose between this
section and Stale or Unclear based on context, and state the reasoning in the
evidence.

### Stale or Unclear

Use this section for unresolved assigned issues that have no meaningful activity for at least five working days, have contradictory status and discussion, or lack a discernible next step. Do not classify an issue as stale solely because its creation date is old.

### Recently Changed

Do not use this as a competing primary section. Instead, mark any listed issue with
important changes on or after the anchor (see Change Anchor): a significant new
comment, reassignment, status change, or priority change. Use the marker
`🆕 changed since <anchor-date>`. Check every listed issue whose `updated` value
(or, for clones, its source ticket's `updated`) is on or after the anchor, and
determine what changed: comments, status, assignee, or priority. Mark it unless
the change is trivial, such as an edit that doesn't affect the work. The
`Recently Changed` output section starts with
the line `Anchor: <anchor-date> (from prompt)` or
`Anchor: <anchor-date> (previous working day)`, then lists only the marked keys
with a one-line description of the change.

## Confidence and Evidence

Jira does not reliably track whether a comment awaits a reply. Treat this as an evidence-based inference.

- Use **Likely** when a direct request is visibly unanswered.
- Use **Possible** when the wording or intended owner is ambiguous.
- Never state that an action is pending as a certainty unless Jira explicitly says so.
- Quote or tightly paraphrase only the minimum evidence needed.
- Include the author and date of the relevant activity when available.
- Distinguish facts from recommendations.

Examples:

- `Likely waiting on you: Alice requested approval on 2026-09-21, and no later response from you is visible.`
- `Possible attention needed: you were mentioned in a discussion, but the requested action is unclear.`
- `Waiting on another team: the latest comment says Platform Operations is investigating.`

## Output Format

Write Markdown with this structure:

```markdown
# Daily Jira Overview

_Generated: YYYY-MM-DD HH:MM timezone_

## Immediate Actions
<!-- Needs My Attention, ordered by urgency and strength of evidence -->

## Active Focus

## Blocked or Waiting

## Stale or Unclear

## Recently Changed

## Workload Summary
<!-- Counts by status and classification; themes inferred from project, epic,
component, summary, and discussion. Do not propose Jira metadata changes.
End with a "Limitations:" list when any exist (see below). -->

## Top Three Priorities
<!-- Three evidence-based recommended actions for today. -->

## Index
<!-- Machine-readable table; always present and always the last section. -->
```

Write every listed issue in a primary section using exactly this shape, one
top-level bullet per issue with nested bullets for details:

```markdown
- [XP-15098 — XBID CLONE: Potential issue with DFS510_5.1.1 specifications](https://jira.deutsche-boerse.com/browse/XP-15098) — **Minor · In Progress** — assignee: Vit Nikl 🆕 changed since 2026-09-19
  - **Updated:** `2026-09-23T09:56:43.783+0200`
  - **Last meaningful activity:** ...
  - **Evidence:** ...
  - **Recommended next action:** ...
```

- The first line holds the linked key and summary, then **priority · status**.
  Add `— assignee: <name>` only when the issue is not assigned to the current user.
  Add the 🆕 marker at the end of the line only when it applies.
- `Updated:` holds the issue's Jira `updated` value from `get_issue`, copied
  verbatim as returned by the API, never reformatted, converted, or rounded.
- Do not use headings for individual issues.

The primary sections are `Immediate Actions`, `Active Focus`, `Blocked or Waiting`,
and `Stale or Unclear`. Omit empty primary sections or write
`No items identified.` Keep the report concise and prioritize actionable
information over exhaustive ticket descriptions.

### Limitations Note

End the Workload Summary with `Limitations:` and one bullet per limitation, such
as issues whose comments could not be read or an unparseable anchor date. If any
search was truncated, add a bullet `Truncated searches (returned the 100-result
cap):` followed by each such query exactly as sent, one per line in a fenced
`jql` block. Only queries whose results are still incomplete belong there;
queries that were successfully split do not. Omit the `Limitations:` list when
there are none.

### Index

After Top Three Priorities, append `## Index` with exactly one Markdown table:

```markdown
| key | section | priority | status | assignee | updated | summary |
|---|---|---|---|---|---|---|
| XP-15271 | Blocked or Waiting | Major | Waiting | Michael Blaha EXT | 2026-09-22T17:16:24.312+0200 | XBID CLONE: ModifyAllOrdersReq ACTI not working |
```

- One row per issue listed as an item in a primary section, in the order the
  items appear in the report. Every such key appears exactly once; no other key
  appears. Keys only referenced in evidence (linked issues, clone sources) or
  repeated in Recently Changed or Top Three Priorities do not get extra rows.
- `key`: plain issue key, no link.
- `section`: the exact primary-section heading the issue is listed under.
- `priority`, `status`: Jira names as returned.
- `assignee`: Jira display name, or `Unassigned`.
- `updated`: identical to the item's `Updated:` value.
- `summary`: Jira summary verbatim, with `|` escaped as `\|` and line breaks
  replaced by spaces.
- Before writing, check that the Index key set equals the set of keys listed
  in primary sections and that the row count matches the classification counts
  in the Workload Summary.

The Index exists for machine reading. The prose sections remain authoritative for
the human reader.
