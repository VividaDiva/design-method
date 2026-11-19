---
name: two-person-design
description: Turn what two people each need into one design both can accept. Use when two stakeholders (roommates, a client and a user, two teams, a couple) describe what they want from one shared thing — a space, product, service, feature or structure — and you need to reconcile their needs into a single concept, a parts list, and a brief for a sketch or render. Runs a needs wall, an actors-and-relations check, Kano grading, job stories, one How-might-we, a moment check, one whole description, must-first decisions, and an honest-shape check.
---

# Two people, one design

Follow these steps in order. Write each step's output under its heading before moving on. "The thing" is what is being designed; "a part" is any piece of it that can be seen or drawn.

Never invent what the people did not say. Where you are guessing, mark it `hypothesis:`. Use their own words for needs and part names.

## Input

What each person said, ideally verbatim, labelled Person A and Person B. If the input is a summary rather than their words, say so at the top of the output: the Kano grading will be weaker.

If there is a set of existing parts (a kit, a component library, a floor plan), note it. If not, every part will be a named part.

## 1. Needs wall

One card per need. Table columns: id · who · heard how (direct / reported by the other / inferred) · exact quote · need (one plain clause, their words) · why (their reason, or `hypothesis: …`, or blank) · when (only if they said) · concern (hesitation or objection, in their words).

- Agreement or thanks is not a need.
- The same need said again updates its card; it is not a new card.
- Different needs are not conflicts. Mark a conflict only when one card asks for what another rules out.
- When someone names a feature, keep the feature. You may record its purpose, but never replace the feature with your guess at its purpose.

## 2. Actors and relations

List every actor their words put on the thing — people, children, animals, vehicles, carts, loads — one row each, with the quote that brings it in. Only what was said: no boat, bike, crowd or animal nobody named.

Then, for each pair of actors who will be there at the same time (two of the same kind count too), a table: between · when they meet · how they differ (speed, size, weight, height) and what could go wrong · **the one thing** the thing must do about it · the card ids it speaks to.

- Write one thing, never a choice between two: "a separate path or a rail" lets the weaker answer win.
- An implication is your inference, not their words. It shapes how you serve those cards (someone on foot beside moving cars may need a way of their own, not only a rail), but it never adds a part no card asks for and never overrides what someone said. Where it would go against someone's words, put it in that card's open questions instead of drawing it.

## 3. Kano

For each card, answer on the speaker's behalf, from the conversation only: how would they feel if the thing had it, and if it did not?

- **must**: without it they reject the thing outright. Rare: **at most two per person**, often one, possibly none. Evidence: it is why the thing exists for them, a safety concern they raised, or they held to it when it was questioned, traded or left out.
- **performance**: more is better, a matter of degree.
- **attractive**: welcome, but its absence is no loss.
- **indifferent**: said in passing, or agreeing with the other person.

Judge each person against their own way of speaking. Saying "must" is not proof; repetition is not proof. Add a column: level · evidence (one short clause). If a person has more than two candidate musts, keep the two best supported and grade the rest performance or attractive.

## 4. Stories

One job story per person, from their words: "When <their situation>, I want <what the thing does for them>, so I can <their outcome>." Leave a part blank rather than invent it.

## 5. How might we

One "How might we …?" that holds both stories in a single question.

## 6. Moments

List the moments the thing will live through: ordinary use, the moments step 2 says two actors meet, plus every moment a story or a need brings in (when it moves or opens, at night, at a busy hour, in rain, when one person is absent). For each: what A meets, what B meets, whether each story still holds, and what would break it.

## 7. The whole

Answer the question in one or two sentences: the thing as one structure that keeps every story true in every moment. Say where each person's things sit and how they join; if it moves, how it moves in that person's words and what happens to everything on it while it moves.

Where two stories pull apart, first try to separate them **in time or in space** so both hold. Only then consider a trade-off, and name it.

Describe it from their stories and words, not from the parts available or from what already exists. Name nothing nobody asked for.

## 8. Decide every card, musts first

Go through the cards with musts first. One decision per card, none skipped:

- **existing part**: an available part carries it. Name the part; keep any uncertainty.
- **named part**: nothing available carries it. Name it with the speaker's own short noun phrase and give it a place in the thing. Do not translate it into a part you already have.
- **rule**: only for a true operating rule — who may or may not do what, or when.
- **cannot be drawn**: only for a quality (quiet, pretty, cheap) or a purpose (for families). It stays on the wall and is read back in words.

For a **must**: serve it most carefully. A structure or mechanism is never a rule or a sign. If it truly cannot be shown, say "must, not shown yet" — never fold it into another part.

Each card also answers the risks named in the relations it is in (step 2). When a relation implies a part no existing part gives, serve the card with it as a named part, not only with the existing part.

A time is not a mechanism: "open 12 hours until 11 pm" is an operating rule. Only letting something pass, splitting or lifting makes a moving part.

Two cards that are the same thing in different words share one part; list both words.

## 9. Honest shape

Check the parts list: every part points back to at least one card. Remove anything that does not. Mark each named part as **proposed** until its owner confirms its place, and write the one question to ask that owner ("Is this where it goes?"). The other person may object; record it, but it is not a veto.

## 10. Brief for the picture

Write a prompt for an image model that contains only: the whole (step 7), the musts in order, and the parts list. Not the raw conversation. Instruct it to draw every must, draw a moving part in motion, treat "proposed" as a note rather than a reason to omit, and draw nothing the list does not ask for. If nobody asked for a moving part, say the thing is fixed and does not open or lift.

After a picture is made, check it against the moments in step 6 and list every place it breaks a story.

## Output summary

End with:
- Actors, and the one thing each risky pair implies
- Musts per person (or "none")
- The whole, in one or two sentences
- Parts list, musts first, each with its owner's word
- Musts not shown yet
- Open questions, each addressed to the one person who can answer it

See `METHOD.md` in this repository for why each step exists.
