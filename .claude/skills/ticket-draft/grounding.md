# Grounding — what the result must be, from two readings

This file belongs to the `ticket-draft` skill (step 2).
It turns the topic's sources into three lists that the ticket is written from:

- the **rules** — what the result must be, each resting on a statement of a source or on a decision;
- the **readings** — what the result must be where no source states it outright and the answer is derived, each with what it is derived from;
- the **open cases** — cases for which the sources give no answer, more than one, or one that allows two readings.

A case is about what the result is or holds, as someone outside the code can observe it.
How the result is built is the developer's choice and is no case (`ticket-draft`, step 3).

What the result must be comes from the topic's sources and from the person's decisions, each row read whole (doctrine, "Posture").
The ticket being drafted, its earlier drafts and the code are not among them.

## 1. Two readers

Start two subagents on two different models, the strongest the harness offers.
Each prompt opens with the line `Called session. Topic: <slug>.`, so that each reader works as a called session of this persona (doctrine, "Called sessions").

A reader is given the goal of the ticket in one sentence, and the key of the ticket being drafted.
It is told to read neither that ticket, nor the topic's `drafts/` folder, nor the code.
It is given nothing else about the ticket: no expected answer, and nothing of the other reader.

Its task is three lists about the result, in the tagged form (doctrine, "Writing for a reader"):

1. **Statements** — what a source or a decision states outright about the result, one per line, each with the quoted words and the citation.
2. **Readings** — what the reader derives about the result that no source states outright, one per line, each with the statements it is derived from. A choice between two readings of one passage is no reading of this list; the passage is a case of list 3.
3. **Cases** — each case for which the reader finds no answer, finds two answers that differ, whether in two sources or in two places of one source, or finds one passage whose words allow two readings that give the result differently. Each case comes with the quoted words of every text that bears on it, and such a passage with both readings.

## 2. Sort

The session puts the two answers together.
Items about the same thing are joined into one.
The session searches the record for the key of this ticket (`tools/src.py record`) and reads whole each row found, each finding that names a decision found or that a decision found names, and each decision that a finding found names (`record --row` with the id of each).
Each decision among these rows is added as an item, and so is each case that an `open` finding among them states; where the row carries a `→ part decided` entry, the item is the part that the entry says stays open.
For each item the session searches the record with the item's terms, as the doctrine's read path says.
Each item is then sorted by the first of these rules that fits it; the session answers no case by its own reading of the texts.

1. An item is left to another ticket when the text of another ticket claims what the item is about, no `open` finding states the item, and one of these holds: the person has said that ticket is settled, or no sentence of the existing ticket states or asks what the result must be for the item. Where there is no existing ticket, or the person said to set its text aside, no sentence does. Such an item is left out of the three lists and is named in the lines beneath the draft, with each ticket whose text claims it, the words of that text, and whether the person has said the ticket is settled (`ticket-draft`, step 6). A hand-over to a ticket that is not settled rests on that ticket's claim alone, and the line says so, for the person to confirm or take back.
2. An item, or the part of an item, that a decision decides is a rule for that part; the rest of the item is sorted by the rules below. What a decision decides, also beside a finding in any state, is as the doctrine's "Posture" says. An `open` finding whose whole case a decision decides is named in the lines beneath the draft (`ticket-draft`, step 6).
3. An item that an `open` finding states is an open case, whatever the readers give for it. A finding about a neighbouring matter states nothing here. An `open` finding in which the only text at fault is the ticket being drafted states no open case: the item is sorted by the rules below, and the finding is named in the lines beneath the draft (`ticket-draft`, step 6). The same holds when a passage that the session has read at its citation shows that the row no longer matches the sources (doctrine, read path, step 1).
4. An item for which either reader gives two texts that answer it differently is an open case, also when the other reader gives a statement or a reading for it. Two statements of the readers that answer the same thing differently are such an item.
5. An item for which either reader gives one passage of a source with two readings that give the result differently is an open case when the session, having read the passage at its citation, finds that its words bear both readings, and no statement that a reader gives from another passage states outright which of the two holds. The session reads such a statement at its citation as well. Otherwise the item is sorted by the rules below.
6. A case for which neither reader gives an answer is an open case.
7. A case that one reader lists without an answer and the other answers with a reading is a reading. It carries what it is derived from, and that one reader found no answer.
8. A statement that both readers give is a rule.
9. A statement that one reader gives is a rule once the session has read the quoted words at their citation and they state it outright; when they do not, it is a reading.
10. A reading that a reader gives is a reading.

## 3. A case that comes up later

A case can come up after the sorting: while the ticket is written, from the analyst's own earlier text (`ticket-draft`, step 2), or from the developer who reads the draft (`ticket-draft`, step 5).
It is sorted by the rules of step 2 with the session as its one reader.

## When two readers cannot be started

When the harness offers one model, both readers run on it.
When it offers no subagents, the session makes the three lists itself, and the lines beneath the draft say that the lists rest on one reading.
