# Amendment 1: replacing Labeler 2

- **Date written:** December 25, 2026
- **Amends:** the Labeler 2 line in `ADJUDICATION_RULES.md`, and nothing else
- **Takes effect:** when merged to `main`, and only if no Labeler 2 labels have been posted by then

## Why

The original rules name Rudratosh Shastri as Labeler 2 and don't say what happens if his labels don't arrive. This adds that rule while no Labeler 2 labels have been posted, so the choice can't depend on what anyone's labels say.

He is still Labeler 2. This applies only if the cutoff passes.

## What changes and what doesn't

| | Original protocol | With this amendment |
|---|---|---|
| Labeler 2 | Rudratosh Shastri | Rudratosh Shastri, or one replacement chosen by the rules below |
| Cutoff | None | January 15, 2027 |
| Late labels | Not covered | Covered below |
| Labeler 1's labels and hash | `LABELER1_COMMITMENT.md` | Unchanged |
| Cases and instructions | `BLIND_LABELING.md` | Unchanged |
| Case outcomes and constraints | `ADJUDICATION_RULES.md` | Unchanged |
| Comparison script | `compare_labels.py` | Unchanged |
| How results are measured | As planned | Unchanged |

The write-up will say that this amendment exists, when it was made, and who Labeler 2 was.

## Cutoff

January 15, 2027, ending at 23:59 UTC-12 (January 16, 11:59 UTC).

A set is **complete** when all 24 cases are either labeled or flagged as badly written with a reason. GitHub's timestamp on the issue decides when a set was posted. If labels are added or changed later, the time of the last label change counts.

If Rudratosh posts a complete set by the cutoff, he is Labeler 2 and the rest of this file doesn't apply.

## Who can be a replacement

They must confirm all of these publicly, before labeling:

1. They have not seen any labels for these cases from anyone, including drafts, or any results.
2. They did not help write the cases, labels, rules or scripts.
3. They will label alone, using only `BLIND_LABELING.md`.
4. The labels will be their own judgment, not produced by an AI model.
5. They will not discuss the cases or read anyone else's labels until their own are posted.

Their expected answers, and their opinion of the study's hypothesis, are not grounds for choosing or rejecting them.

## How a replacement is chosen

1. After the cutoff, Labeler 1 opens one public GitHub issue asking for volunteers.
2. The first person to comment there with all five confirmations is assigned. Comment timestamps decide the order.
3. Labeler 1 announces the assignment in that issue. Anyone passed over is listed with the numbered requirement they didn't meet.
4. The replacement has 14 days from that announcement to post a complete set as a GitHub issue.
5. If they don't, the assignment ends and the next eligible volunteer is assigned the same way.

Only one person is assigned at a time. Once an assigned replacement posts a complete set on time, that set is final. It is not swapped out because of what it says.

If a replacement turns out to have broken a requirement, the breach and their labels are both published, their set is not used as Labeler 2, and the next volunteer is assigned.

## Staying blind

- Labeler 1's labels file stays unpublished until Labeler 2's complete set is posted.
- No comparison, agreement count or result is shared before then.
- Labeler 1 does not discuss individual cases with a volunteer or replacement.

## If Rudratosh's labels arrive late

What counts is when a complete set is posted, never what it says.

| When his complete set is posted | What happens |
|---|---|
| By the cutoff | He is Labeler 2 |
| After the cutoff, with no replacement currently assigned and no Labeler 2 set posted | He is Labeler 2, and no further replacement is sought |
| While a replacement is assigned | The replacement stays assigned. If they post on time, they are Labeler 2 and his set is secondary. If their assignment ends without a complete set, he is Labeler 2 |
| After a Labeler 2 set is posted | His set is secondary |

A **secondary** set is published in full, run through the same comparison script, and reported in its own table. It does not change the main result, break ties or replace any Labeler 2 label. If it was posted after Labeler 1's labels were published, it is marked "not blind".

If he is late while a replacement is working, he will be asked to post a SHA-256 hash of his labels first and the labels once the replacement is done. The hash's timestamp then counts as his posting time, provided the labels match it.

An incomplete set at the cutoff counts as not posted. It is still published as it stands, and nobody fills in the missing cases.

## If nobody completes the labels

The study is reported as not completed under this protocol. Any other route needs a new dated amendment before any labels are revealed.
