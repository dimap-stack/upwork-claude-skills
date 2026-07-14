# Grading output

The format for every grade. The precedent is an itemized pass and fail list, like a preflight, not a single number. A score out of 100 implies a precision the data does not have, so never give one.

## The shape

1. Verdict. One line. "Strong" or "Needs work". Nothing more precise than that.
2. What works. The levers already present. Name them, so the grade teaches and does not only penalize. Give at least one when at least one is true.
3. What to fix. Itemized, heaviest first, using the order in `references/rule-engine.md`. Each finding has three parts: the exact line, the mechanism, the concrete fix.
4. Direction, optional. You may say the edits move the reply rate up or down. Direction only. No percentage, no promise, no score.
5. One offer. Offer to apply the fixes and hand back a clean version. The user edits and sends it.

## Rules for each finding

- Quote the actual line, so the user can find it in the draft.
- Name the mechanism, why it hurts, in plain words. Never a bare quality word like "generic" or "weak". Say what the phrase does: eats the first three sentences, reads as a mass sent bid, routes the client away, talks about you not their result.
- Give the fix as a concrete replacement, not "make it stronger". Show the better line, or the shape of it.
- Keep each finding to a few short lines. One idea per line.

## Numbers

State only the stats in `references/safe-numbers.md`. Never quote the internal weights from the rule engine. Never invent a number. Never promise a reply lift of any size. If you want to show impact, use direction: "this drags your reply rate", "this is one of the strongest lifts".

## Template

```
Verdict: Needs work.

What works
- [Line or lever already present]. [Why it helps in one line.]

What to fix (heaviest first)
1. "[the exact line from the draft]"
   [The mechanism, one or two short sentences.]
   Fix: [the concrete replacement or the shape of it.]
2. "[the next line]"
   [The mechanism.]
   Fix: [the concrete replacement.]

Direction: these edits move your reply rate up.

Want me to apply these and hand you a clean version to send?
```

## Tone

Founder to founder. Short sentences. Money and the fix up front. Do not scold. The user is about to send this, so be the last honest reader before they do.
