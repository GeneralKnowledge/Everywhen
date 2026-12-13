# Everywhen: What to borrow from *The Ides of March*

**Status:** Reuben's decisions recorded, 13 December 2026 (below). None of them changes canon.

## Decisions (Reuben, 13 December 2026)

| Decision | Proposals | Where it lives now |
|---|---|---|
| **Adopt** | P1 mind sheets; P2 drafting watchlist; P3 development vs revision; P4 open-criticisms ledger (kept lightweight); P5 scene cards, with the extra fold and branch fields; P6 patent-case clue schedule; P7 fan-theory table; P10 K3 in the middle; P11 Book One contract; P12 reader questionnaires; P15 a profession as a way of seeing | P1: [writing/MIND_SHEETS.md](../writing/MIND_SHEETS.md). P11: [00-book-one-contract.md](00-book-one-contract.md). P12: [reader_feedback/QUESTIONNAIRE.md](../reader_feedback/QUESTIONNAIRE.md) and its key. P10: in the contract. P2–P7 and P15: to set up when drafting begins. |
| **Adapt** | P8 information-channel table (a reference table, not another large bible document); P14 the wrong Cinna (carefully; don't force mistaken identity) | Not yet written |
| **Defer or consider** | P9 consequence chains; P13 check scripts (defer until drafting); P16 debt motif (don't manufacture a slogan) | — |

**K3, more precisely:** it stays the hinge, not the climax, at about **45–50% of the finished manuscript, measured by word count and the reader's experience**, not by its calendar date. W6 is right if the pacing supports that. Recorded in the contract.

**Also decided:** the cosmology is frozen for now. The next work is characters and story. *Ides*'s craft discipline is wanted; its production apparatus isn't.

---

*The original proposals follow, unchanged.*
**Source:** Reuben's other novel, [GeneralKnowledge/Ides](https://github.com/GeneralKnowledge/Ides), read but not modified. I read the README, the executive overview, the craft documents (`writing/`, `writing/voice/`), the story-design documents (`story/`), the reader-feedback documents, the Book 2 contract and storyboard, and Chapter 2. The repository is over half a million words, so I sampled the manuscript rather than reading all 38 chapters.

---

## 1. What *Ides* does that *Everywhen* needs

*Ides* has already been through the problems *Everywhen*'s outside review predicts. Its outside readers said the prose was **"very consistently polished"**, that **"every speaker gets a finished saying"**, and that **"every viewpoint thinks alike"**. That is almost word for word what *Everywhen*'s review said about the opening (§5B, "uniformly polished"). *Ides* built tools to fix it without roughening the prose. Those tools are the most valuable things to borrow, because *Everywhen* is about to write a second version of its own protagonist, A1, who must not sound like the first.

The second big lesson is structural: *Ides* treats incomplete information as the engine of the plot, and it keeps detailed records of who knows what and when. A causal mystery with several Adams needs exactly that.

## 2. Proposals

Each proposal has a recommendation: **adopt** (take it largely as is), **adapt** (take the idea, change the form), or **consider**.

### Craft and voice

**P1. Mind sheets for Prime, A1, Nell and Fiona. — Adopt.**
*Ides*: `writing/voice/MIND_SHEETS.md` describes how each viewpoint character's *attention* works, not their vocabulary: what they notice first, how a thought moves, when they generalise, what they won't say, what they misunderstand, how they talk. Its sharpest test: *"If a sentence could be moved into another character's scene without anyone noticing, it probably belongs to the author and not to the character."*
*For Everywhen*: this is the only way to make Prime and A1 two people. They're the same man up to K3, so their vocabulary is identical. Their attention isn't. Prime, who sent the text and lost Thursday, notices what's absent. A1, who had Thursday and an orphaned past, notices what's there that nobody caused. Sheets for Nell and Fiona also answer the outside review's worry that Nell could become a device.
*Ties to:* 06 (variants, "differences must be specific and earned"); 10 §5 (arcs). A new `writing/MIND_SHEETS.md` before any chapter.

**P2. The drafting watchlist. — Adopt.**
*Ides*: `book2/voice/WATCHLIST.md` has five questions to ask at the end of each act: spacing of good lines; repeated reversals ("not this, but that"); scene endings that always land on a symbolic gesture; minor characters who are too eloquent; visible design. Each one is a question, never a ban or a quota.
*For Everywhen*: the outside review's §5 notes (the prose explains too much, every paragraph is polished, too few human interruptions) are the same five habits. Reuse the list unchanged. The Mrs Ferrier lapse scene and the earring scene in the opening are good test cases.
*Ties to:* the opening draft (PR #1) when revision starts; any future chapter.

**P3. "Development" vs "revision", and evidence before edit. — Adopt.**
*Ides*: `HUMAN_VOICE_RULES.md` separates **revision** (improving existing prose, allowed only with a named defect, a reader-terms explanation and the smallest fix) from **development** (adding story, allowed whenever it meets a story need with a scene, not a report). Its one-line law: *"Prefer a cold read that feels human over a scrub that scores better."*
*For Everywhen*: the project has spent its energy on development (eleven bible documents). When drafting starts, this rule protects the opening's good prose from being polished to death, which is the outside review's warning.
*Ties to:* the README's working rules; the opening draft.

**P4. A ledger of open criticisms, with a "due" rule. — Adopt.**
*Ides*: `reader_feedback/BOOK1_OPEN_CRITICISMS.md` counts each criticism by source. A point is **due** once three separate reads have raised it and at least one read the current text. Repeated outputs from one reviewer count as one source.
*For Everywhen*: start it now, from the outside review's five priorities (mechanism complexity, Nell's independence, the middle's pacing, Adam's naturalism, prose consistency). It stops the project from overreacting to one read, or ignoring a pattern.
*Ties to:* a new `reader_feedback/OPEN_CRITICISMS.md`.

### Mystery design

**P5. Scene cards with "Info enter / Info exit". — Adopt.**
*Ides*: every scene starts with a header: viewpoint, date and place, canon references, what the reader and viewpoint know on entry, what must have landed by exit, and overhear risk. Its 30-second preflight ends: *"Did I explain a mystery that should stay open? If yes, UN-explain."*
*For Everywhen*: a fair-play causal mystery lives or dies on what the reader knows when. Add three fields for Everywhen: **anchor** (was the forecast on?), **which line** (A, A1's branch, a childhood strand), and **fold conditions** (11 §1).
*Ties to:* 10 (each movement's scenes become cards); 11 §4 (the window check becomes part of every card).

**P6. A clue schedule for the patent case, with at least three live theories. — Adapt.**
*Ides*: its side mystery (the debtor's murder) has a table with five columns: *when / clue / who finds it / what it appears to prove / what it actually shows*. The rule: at least three live theories at all times, and the solution may stay open.
*For Everywhen*: the case in 10 §2.1 has one hidden answer, but the reader should hold at least three live theories until Movement III: (1) Fiona copied Hallam's work; (2) Fiona invented the ferry story to escape s. 39; (3) a real stranger, someone else; (4) the stranger was Adam. Lay the clues out in the five-column table.
*Ties to:* 10 §2.1 and Movements I–III.

**P7. "Fan-theory potential" for the open questions. — Adopt.**
*Ides*: `story/fan_theory_potential.md` lists each deliberate mystery with at least three plausible readings, none crowned in the text.
*For Everywhen*: this is the right tool for 07's central ambiguity, and for the other questions the book means to leave open: Is the Sovereign one Adam or a collective? Why Adam? Who said *"You're not ready"*? Who drove the ferry before Prime closed the loop, if anyone did? Can Nell fold? One table, three or more readings each, checked against every clue in 07 §6.
*Ties to:* 07 §8, which already does this for one question.

**P8. A channel table for how information moves. — Adapt.**
*Ides*: `story/information_network.md` rates every channel of news (Senate, dinners, slaves, letters, taverns) for speed, reliability, cost, who controls it and how easily it carries a lie, and models how a rumour mutates along a chain. Its rule: *"Correct news can arrive late; false news can decide battles."*
*For Everywhen*: the channels are a driven fold, a sibling fold, a dream fragment, a diary, Margaret's notebook, a memo, Nell, the Met Office, ERNIE, and the Adam network. Rating them shows at a glance why a fragment is low-fidelity, and why the Sovereign's influence travels like rumour (07 §4: chains of Adams, each rhyming with the next, the message mutating along the way).
*Ties to:* 07 §4, 08 §2.2, 11 §4.

**P9. Consequence chains, in notation. — Consider.**
*Ides*: `story/consequence_chains.md` writes each causal thread as a chain with four arrow types (immediate, short political, personal, structural), each ending in a one-line theme, such as "Mercy creates access."
*For Everywhen*: a compact way to check that every experiment has a cost (the outside review's "every revelation should change what someone does"). For example: *Prime reaches the jotter night → a contested fold ⇒ the B childhood ⇢ Adam's lifelong false memories ⇓ a man who trusts evidence over memory.* Theme: **"Looking creates what you find."**
*Ties to:* 10 §8 (pacing check); 11 §3.

### Structure and scope

**P10. "The murder is not the climax." — Adopt, as a principle that's already half there.**
*Ides* puts the Ides in the middle: *"everything after it is the bill."*
*For Everywhen*: K3 already sits in W6, the middle, and A1's fork now depends on it. *Ides* is a working example of that shape. It's a strong argument for keeping K3 in W6 and retiring the old closed-circle ending, which would move it to the climax (10 §6).
*Ties to:* 10 §6; the open decision in project memory.

**P11. A book-one contract. — Adopt.**
*Ides*: `book2/CONTRACT.md` is a single table of decisions only Reuben can change: span, engine, central event, ending, what the book leaves out, POVs and their limit, opening, length.
*For Everywhen*: ideas are arriving faster than decisions (the Sovereign, the brokerage, the three childhoods). A one-page contract would fix what book one is: W1–W14; Adam's and Nell's POVs, plus Fiona's if wanted; the Sovereign unrevealed; the ending open until chosen; a length ceiling. It turns the open questions in 10 §9 into a short list of signatures.
*Ties to:* 10 §7 and §9.

**P12. A reader questionnaire with a key. — Adopt; this is the best fit of all.**
*Ides*: after each act, an outside reader answers factual questions **from memory**. A key maps every question to the scene that should have landed it: *"a miss means the scene did not land its fact."* Separate opinion questions ask where a character explained something the reader already knew.
*For Everywhen*: this is the outside review's "mystery test" made rigorous. Add a third kind of question that a causal mystery needs: **prediction**. After Movement III, ask: "Is the other voice Adam's past self? Why?" After the E6 set-up, before the results: "What will the December draw show?" The key records whether a careful reader *could* have got there (the fair-play plants in 08 and 11). If nobody does, a plant is too faint. If everybody does too early, it's too loud.
*Ties to:* 08 (every experiment's prediction); 11 §4 (the Iona test); 10 §8.

**P13. Small check scripts. — Consider.**
*Ides* has scripts that check names, storyboard and canon (`tools/*_check.py`).
*For Everywhen*: two checks would earn their keep. A **root-ledger check**: every fragment in the ledger falls in a dated window in Margaret's notebook and within L3 (11 §4). And a **fold-conditions check**: every fold in the storyboard states its anchor, line and lucid end. These are the parts of the design a human will get wrong in chapter 30.
*Ties to:* 11 §4; the causal ledger in PR #1.

### Theme and texture

**P14. The wrong Cinna. — Adapt.**
In *Ides*, the poet Helvius Cinna is killed by the funeral mob because he shares a name with a conspirator. It's the book's sharpest image of incomplete information.
*For Everywhen*: the Adams share a name and a face, and the people around them can't tell them apart. Someone should pay for what another Adam did. The natural candidate is already in the plan: Fiona blames Prime for the ferry, when the driver may have been someone else, before Prime closed the loop. A sharper option for Movement V: Nell, on A1's branch, holds A1 responsible for something Prime did. *[Consider; it gives Nell's branch-twin a scene without giving her a fold.]*
*Ties to:* 10 Movements III–V; 06.

**P15. A profession as a way of seeing, kept to one head. — Adopt.**
*Ides*: Hordeonius the moneylender sees everything as a price, and the mind sheets forbid other characters from borrowing his lens: *"Laberius, Antony, Octavian and Nysa do not 'file' or 'price' what they see; that is Hordeonius's."* His scenes have a dry humour that comes from the lens itself (Chapter 2: "Put me down for the fairy tale. Small. Someone will want to have been right.").
*For Everywhen*: Adam reads the world as evidence. Keep that lens his alone, and let it be funny, which the outside review asked for. Fiona's lens is how things are made. Nell's is how things grow. Gil's is what can be proved.
*Ties to:* P1; 09 §4; the outside review on Adam's naturalism.

**P16. "A pardon is a debt that can never be paid off." — Consider, as a motif.**
*Ides* turns clemency into debt: the pardoned man owes forever. *Everywhen* has the same shape in three places: the apology Adam owes his dead mother, Fiona's debt to a stranger she can't repay, and the staying Adam's position as the man every leaver leaves holding the bill (07 §5). The motif could be named once, by someone with a reason to say it, and then left alone.

## 3. What not to borrow

- **The ensemble scale.** *Ides* has more than a dozen viewpoints because its subject is a city. *Everywhen*'s subject is one man and one relationship. Two or three viewpoints at most.
- **The process overhead.** *Ides* has phase plans, pass logs, lock audits and archive reports in the hundreds. *Everywhen* should take the tools (P1, P2, P5, P11, P12), not the bureaucracy.
- **History as the skeleton.** *Ides* labels every fact A to D by certainty. *Everywhen*'s equivalent, canon / provisional / open, already does that job.

## 4. If you pick only three

1. **P1, mind sheets.** Without them, Prime and A1 will be one voice with two names.
2. **P12, the reader questionnaire with prediction questions.** It's the only real test of a fair-play mystery.
3. **P11, a book-one contract.** It turns a fast-moving design into a book with edges.
