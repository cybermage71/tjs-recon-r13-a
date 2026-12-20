# Three.js reconstruction from prompt images: two branches and a choice

Entry point: `main.py` -> `async generate(image, seed, witness) -> str | None`. The plan is in `miner404/versions.py`
(`ACTIVE_PLAN`), the run in `miner404/pipeline.py` (`run`, `Pair`, `Pipeline`).

This repository builds on the public `miner404` code line of earlier rounds (its own description is kept in
`UPSTREAM_README.md`; third-party notices in `NOTICE.md`). The drafting and rewriting requests, the render checks, the
budget rules and the end checks are that code line's. What is new here is the shape of the run, and each change below
comes from a measurement, not from a guess.

## What runs for one image

1. The photo's visible text is read once and passed to every call that writes a module (as before).
2. **First branch**: one draft by gpt-6.2-sol at high effort, then rounds 1-3, each a whole rewrite at xhigh effort that
   is kept only if the step gate does not judge it worse.
3. **Second branch**: the same draft request and the same three rounds once more, as exchanges of their own (every
   request id of this branch is shifted by 40,000). It shares nothing with the first branch but the photo and the text
   read: it has its own gate notes and history.
4. **Choice**: the step gate's question (the judge's own wording) about the two branch modules on three of the judge's
   front views (left, right, above), each view asked in both orders so that neither module gains from being shown
   first: six asks. The second branch's module is taken only when the mean penalty gap is in its favour.
5. Round 4 on the chosen branch, when it fits.
6. The end checks of the code line (stretch checks, speed guard, the fitted form, the photo-elevation pitch), then the
   **pose step**: the shipped module pitched 12 degrees more toward the cameras is kept only when the gate's question
   says so on the left and right views in both orders (four asks, no ask against it, gaps adding up to 3 or more).

A low, wide object (its height under half its width or depth, and not long and thin) is turned 15 degrees toward the
cameras by the wrapper of every module in the chain, so each round, each gate and the choice see it as it will be
shipped. For every other object the wrapper turns nothing and the end checks decide the pitch as before.

Both branches run one after the other on one budget and one render count. The first may spend 54 % of what both may
spend, the second what is then left; both leave the room of the six choice asks and the four pose asks
(`Budget.hold`). Nothing depends on timing: every decision follows recorded replies and render verdicts in a fixed
order, so a replay repeats the run.

## Why: what was measured

All numbers below were measured with a local copy of the official judge code (`judge-service`, stage 1: four front
views, each asked in both orders, GLM-4.6V-Flash) on renders that are pixel-identical to the published ones.

**The later rounds buy nothing.** Ten photos (six of round 12, four of the new prompt pool) were run with the full
one-chain plan of this code line (draft, six whole rewrites, review-led patch rounds, end patches), every version was
kept and judged against the version that shipped:

| module after | shipped one better | same or draw | this one better | credits spent so far (mean) |
|---|---|---|---|---|
| the draft | 5 | 4 | 1 | 0.14 M |
| round 1 | 4 | 4 | 2 | 0.35 M |
| round 2 | 3 | 5 | 2 | 0.60 M |
| round 3 | 1 | 6 | 3 | 0.84 M |
| round 4 | 0 | 7 | 3 | 1.10 M |
| round 6 | 0 | 8 | 2 | 1.63 M |

After round 4 the chain's module was never worse than what shipped at 1.8-2.7 M credits, and better in three photos of
ten: the rounds after it changed the judge's verdict as often for the worse as for the better. So the plan stops at
round 4 and spends what the later rounds cost on a second, independent draft with its own first rounds.

**A check by the writing model cannot find the better version inside one chain.** Asked to compare the shipped version
with each earlier kept version of the same chain (47 pairs, both orders, two views), gpt-6.2-sol preferred the shipped
one almost every time, also in the four photos where the judge preferred an earlier one. Two modules from different
drafts do not share that bias, which is why the choice is between branches and not between versions of one chain.

**The choice between two branches works.** On 160 pairs of published round-12 outputs written by the same code for
the same photo, the judge copy decided 104 head to head, and its verdict agreed with the two entries' official results
against the round leader in 98 of them. On 60 of those decided pairs the choice exactly as this miner asks it (six
asks: left, right and above view, both orders, gpt-6.2-sol at high effort) voted for the better module 39 times, for
the worse one 11 times and gave no vote 10 times: 78 % of its votes. Asking only when the vote is strong did not
help, so any vote in the second branch's favour is followed. The model shown first is favoured in 59 % of single
asks, which is why every view is asked in both orders.

**The step gate keeps a rewrite only when the asks are not against it.** On 76 judged gates the rewrites kept at a
mean gap between -0.7 and 0 were worse or no better, never better (`GATE_MIN_GAP = 0`). More views or more orders did
not make the gate better.

**Pitch is a per-photo decision.** On 96 published round-12 outputs of this code line, pitching every module 12
degrees more toward the cameras made 13 better and 33 worse (it helps the judge's view from below and hurts its view
from above); taking 12 degrees away from the 25 modules the code line already pitches made 2 better and 11 worse, so
the existing rule stays. Asked per photo, the gate's question on two views accepted 20 pitches (7 better, 3 worse);
requiring the same two views in the other orders as well accepted 12 (6 better, 1 worse). That is the pose step.
Against a third module, the round leader's published output for the same photo, those 12 photos went from 2 wins,
2 losses and 8 draws without the extra pitch to 7 wins, 1 loss and 4 draws with it; the 8 photos that only the
two-ask rule would have accepted went from 5 wins and 2 losses to 3 wins and 2 losses, so the four-ask rule stays.
Against a second third party, the published outputs of the round-12 winner-elect, the 19 modules the four-ask rule
accepts (from the 96 above and 25 already-pitched ones) went from 0 wins, 5 losses and 14 draws to 7 wins, 1 loss
and 11 draws: 10 did better with the extra pitch, none worse. The 26 the rule rejects would have split 7 better,
8 worse. The whole object is never pitched more than 36 degrees in all (`POSE_MAX`).

**A low object is tilted inside the chain, not at the end.** In the official round-12 results, entries whose wrapper
tilts a low object inside the rewrite chain (25 entries) and entries that tilt it only when the module is shipped (31,
this code line's parent among them) are level on the photos that are neither low nor seen from above (a gap of about
1 point over 106 photos). On the 13 photos of low, wide objects the in-chain entries are 25 to 50 points ahead against
each of the five references that have full tables (+28.6 against +3.5, +37.8 against +4.8, +26.9 against -23.1,
-1.4 against -48.4, +1.5 against -29.7). It is not the angle: re-pitching 37 published modules of the ship-time line
(22 to 15 or 0 degrees, 15 to 8 or 0) made them worse. This is a comparison across code lines, not an experiment.
For every object that is not low this miner is unchanged by the rule: nine of nine recorded photos give the same
final file byte for byte with and without it.

**What did not help** (measured the same way, not used): gpt-6.3-astra as the draft writer (3 wins, 4 losses, 3 draws
against the gpt-6.2-sol draft on ten photos, at about five times the cost); brighter, darker, more or less saturated
materials (no effect on the verdict); turning the object left or right; a smaller object in the frame (clearly worse).

## End-to-end check

The ten photos of the first table were run again with this plan. All ten modules passed the validator; a prompt cost
1.13-2.58 M credits and at most 35 calls and 28 renders. An eleventh photo, never seen before, was run through the
plain entry point (2.29 M credits, 37 calls). All eleven were then run again against the recorded replies with the
runtime's pinned packages (`runtime/requirements.txt` of the miner guide) and returned the same bytes. Against the one-chain outputs of the same photos the judge copy saw two better, two
worse and six draws; against the round-12 leader's published outputs (six photos) the one-chain plan had four draws
and two losses, this plan six draws. Ten photos cannot show a difference of a few points; the two tables above
(the rounds that buy nothing, and the choice on 60 pairs) are the evidence for the plan, this check only shows that
it runs within the limits and does no harm.

## Files

- `miner404/versions.py`: `ACTIVE_PLAN` (two branches, `branch_steps = 3`, four rounds) and `SINGLE_PLAN` (the
  one-chain plan the measurements above were made with).
- `miner404/pipeline.py`: `Pair` (the two branches and the choice), `Pipeline.branch`, `Pipeline.finish`,
  `Pipeline.sibling_gap` (the choice asks), `Pipeline.pose_polish` and `Pipeline.pose_votes` (the pose step),
  `GATE_MIN_GAP`.
- `miner404/budget.py`: `Budget.hold`, the credits and calls every admission check keeps back for the phases still to
  come.
- Everything else is the code line as it was (`UPSTREAM_README.md`).

## Limits

`miner404/pricing.json` carries the round's limits (3,000,000 credits and 60 calls per prompt). Every call is admitted
at its worst case before it is sent, under the safety margin of the code line; the two branches, the choice, round 4
and the pose step together stay under both limits.
