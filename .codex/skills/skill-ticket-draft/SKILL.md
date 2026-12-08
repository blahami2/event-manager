---
name: ticket-draft
description: "Write the content of a Jira ticket — the problem, the goal, what the result must be and what is still open — grounded in the topic's sources and saved to drafts/ for the person to post. Use for \"draft a ticket\", \"write the ticket for\", \"rewrite this ticket\", \"improve the description of\", \"this ticket needs refinement\", and for a finding the person wants raised."
---

# ticket — a briefing for the developer

A ticket is a briefing from the one who knows the specifications to the one who knows the code.
The developer knows the system and has not read the documents behind this change.
The analyst has read them and does not build.
The ticket hands over what the developer lacks for one goal: why the work is needed, what exists around it, what the result must be, what the documents demand of it, and what is still undecided.

Every line of a ticket is judged by two questions.

**Does the developer need it for this goal?**
The ticket has one goal (step 1).
Something that is true and documented but serves the goal of another ticket belongs to that ticket.

**Does it help him understand, or does it take over his part?**
What the result must do or hold, as someone outside the code can observe it, is the analyst's to state; that includes how it must behave when it fails, when a document or a decision demands that.
What exists today, and what would otherwise surprise him, helps as well.
How the code gets there is the developer's: the order of its steps, what is passed where, how errors are handled inside, how it is structured.
One subject can fall on either side: saying that a calculation exists and where it is described helps, and saying when to call it takes over.
Where the answer is not obvious, the topic's reference tickets (step 1) show where the person drew the line on real cases.

Two files, both in the topic's `drafts/` (the examples use the topic `billing`, commands and paths as in the `search` skill):

- the **ticket** — `topics/billing/drafts/2026-09-14-ticket-rounding.md`, the text the person may post;
- the **working file** — `topics/billing/drafts/2026-09-14-ticket-rounding-work.md`, the analyst's own record of the evidence, with the tags of the doctrine's Provenance section.

The code shows how things are today, and it may be read for that: what exists tells the developer where the work starts, and it belongs in the ticket when it helps him.
The code does not show how things should be.
What the result must be comes from the documents, from the person's decisions and from the people who answer for the specifications: the code is what this work changes, and parts of it were built from the analyst's own earlier answers.

## 1. Read what is there

1. Read the existing ticket live when there is one.
2. Read the topic's reference tickets when the topic doctrine names them. They are tickets the person accepted, each followed by notes on why it reads the way it does and on what in it belongs to that ticket alone. What they give is the person's judgment on real cases. A new ticket takes its shape from its own goal: a section, a heading or a sentence that is in the draft only because a reference ticket has one like it is removed.
3. Read the neighbours: the tickets whose result this one uses, the tickets that use this one's result, and the tickets that may deliver the same thing, found from the ticket's links and its epic. From each, read what it delivers and what it leaves out.

Nothing the existing ticket asks for is cut because a neighbour that is not settled claims it, and nothing is written in because only such a neighbour needs it; both are reported with the draft (step 6).

The existing ticket holds two kinds of content, and each is handled in its own way.

**What it asks for.** The existing ticket states an intent.
For each thing it asks for, find from the documents and from the neighbours who needs it and whether other work already delivers it.
The working file keeps this as a table: `asked for` · `who needs it` · `delivered by` · `stays or goes, and why`.
What stays is the ticket; state its goal.
A ticket with two goals is two tickets.

**What it tells the reader.** The existing ticket may also say what exists today, and what somebody decided about the design and why.
The working file lists each such item: `told the reader` · `whose it is` · `kept, or left out and why`.

- A fact about what exists today is kept when it helps the developer find where the work starts. A rebuilt ticket gives it in clearer words where the old ones were hard to read.
- A decision about the design is kept when it was made by someone whose decision it is: the developer who builds it, the architect, or the person. The analyst adds no design of his own and removes none of theirs.
- Text the analyst wrote himself in an earlier draft is neither of these. The topic's `drafts/INDEX.md` shows what the analyst posted. Such text is judged again, line by line, like a new draft.
- When it cannot be told whose a decision is, it stays in the draft and is named in the lines beneath it (step 6).
- An item is left out when a document or a decision of the person contradicts it, or when the person said to set the existing text aside.

What is left out, of either kind, is reported with the draft (step 6).

## 2. Ground it — two readings of the sources

Establish what the result must be as `skills/ticket-draft/grounding.md` says, for the goal of step 1.
The ticket is written from its three lists: the rules, the readings and the open cases.

- A rule is stated in the ticket (step 4).
- A reading is written in the ticket as a rule, and it is named in the lines beneath the draft until the person has confirmed it (step 6).
- An open case becomes an open point (step 3).
- A statement about what the result must be that the analyst's own earlier text holds and none of the three lists holds is sorted as a case that came up later (grounding, step 3).

- **Understand before using.** A sentence of a document goes into a ticket only as what the analyst can say in his own plain words: what it is about, which one, how much. When he cannot say that yet, he reads the other units until he can. A sentence the result depends on is then explained in the ticket; it is neither copied in the document's wording nor dropped because it was unclear. When the documents do not answer, it is sorted as a case that came up later (grounding, step 3).
- **Names.** A thing is called what the team calls it: the name in the documents, on the screens, or in the code as the existing ticket or the person uses it. A document is called by the name the team knows it by. The analyst coins no label of his own, and the identifiers the corpus gives its sources stay in the working file.

## 3. Open points, and what stays out of the ticket

An open point is written as the case in one sentence, the question, and the person on the project who can answer it, when the topic's record shows who.
The ticket takes no side while it is open: no rule, table row or criterion answers it, and the assumption for it stands in the lines beneath the draft (step 6), not in the ticket.
A criterion or a rule that would cover the open case as it is worded is reworded, or one line beneath it names the case as not decided.

Two kinds of thing stay out of the ticket:

- A choice the developer makes while building is not made in the ticket and not put to the person as a decision. What the analyst knows that bears on it is given as information.
- What is about the corpus, the record, the draft's own past, or where a statement comes from goes into the working file.

## 4. Write the ticket

The ticket opens with a few sentences that say, to someone who has read none of the sources, why the work is needed and what is missing today.
The link to the topic's reference page belongs here when the topic doctrine names one; what that page explains need not be explained again, and what the reader needs for this goal and the page lacks is explained in the ticket.

Then the three sections of the team's template, with these headings:

1. **Current situation** — what is there today around this goal, and what is missing.
2. **Desired change** — the goal, then what the result is or holds, and what the documents demand of it. Where a developer could take something for part of this ticket that is not, a line says so; it names only what could be mistaken in that way.
3. **Acceptance Criteria** — the outcomes by which someone can tell the work is done, each one checkable without knowing how the result was built.

Then, when there are any, **Open points**: the questions of step 3.
The person decides at posting whether they are posted.

Last, **Sources (internal)**: one line per document with identifier, title, version and section.
It stays in the draft and is not posted.

A refined ticket keeps its title unless step 1 changed what the ticket is.

What decides how the ticket reads:

- **The goal carries the weight.** The part that says what the result is takes the most room and comes first within the Desired change. A rule that was hard to work out is still a detail of the result and is written as one.
- **A rule is simply stated.** The ticket says what holds. Who answered, which decision fixed it and how it was found are in the working file. A document is named, by the name the team knows, where the developer would want to look something up.
- **Criteria state outcomes of the goal.** They do not test how the parts are wired together and they carry no example data. Criteria that the one who builds wrote for his own work are kept under the rule of step 1.
- **Other tickets are named where the reader needs them**, each with what it delivers.
- The draft is Markdown; Jira's markup is made at posting.

## 5. Read it as the developer

Read the draft once as the developer who gets it assigned and has nothing else, and fix what fails.

- After reading it, he can say what exists, what is missing, what the result must be and what is still open.
- Asked what the ticket is about, he would name its goal, and every part of it serves that goal.
- Nothing in it makes a choice that is his.
- Nothing the existing ticket told him was lost without being reported.
- No criterion or rule answers an open point.
- Every statement about what the result must be has a document or a decision of the person behind it.
- Every number of an example comes out the same when it is worked out again from the rules of the ticket.

Then have the ticket, without **Sources (internal)**, read once by one subagent.
Tell it only that it is a developer on the team who knows the system and has not read the specifications, and ask what it understands it has to deliver and what is unclear or missing.

Re-read each of its claims in the source before taking it over.
Each claim is then judged by the two questions of this skill, like any line of the ticket.
A reviewer asks for more far more often than for less: a request for the design, for an assumption to work on while a point is open, or for a criterion per rule is not taken over.
A claim ends as fixed in the text, as an open point, or dropped.

## 6. Show and record

Show the ticket text.
Beneath it, one line for each of these that applies:

- what the existing ticket asked for or told the reader that this draft leaves out, and why;
- what the documents hold close to this goal that was left out as another ticket's matter;
- which design decision stayed in the draft although it cannot be told whose it is;
- what in other tickets now points at something this ticket no longer has;
- what this ticket and a neighbour that is not settled both ask for;
- which readings the ticket rests on that the person has not confirmed, each with what it is derived from;
- which `open` finding a decision now decides, this draft repairs or the sources no longer match, for the person to change its state (grounding, step 2);
- each open point with the assumption that the doctrine's "Posture" gives for it.

A decision that is the person's — what the ticket contains, which of two documents leads, what is raised and where — is asked after the text, one at a time, with a recommendation and its reason (doctrine, "Questions to the person").
While what the ticket contains is undecided, the draft carries what step 1 kept; the part in question is named in the lines beneath the draft.
The person's answer to an open point, and the person's word on a reading, is recorded as a decision that states the case and its answer, so that a later draft finds the case decided (doctrine, "Gates and staging").
An open point that no finding states is a finding (doctrine, "Posture"), and its row names this ticket, so that a later draft finds the case open.
When a ruling of the person changes what the ticket is about, the draft is written again from the sources; a smaller correction is made in place.

Add to `topics/billing/drafts/INDEX.md`: `- YYYY-MM-DD · ticket-text · <file> · <subject> · draft` and `- YYYY-MM-DD · other · <work file> · <subject> · draft`.
The working file is the analyst's own record for a later session: the two tables of step 1, the three lists of step 2 with their citations, and the suggested fields.
In a called session nothing is written and both files go into the answer (doctrine, "Called sessions").
