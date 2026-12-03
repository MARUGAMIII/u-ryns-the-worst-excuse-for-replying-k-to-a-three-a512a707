# Candidates — The Worst Excuse for Replying k to a Three-Paragraph Message

Judge criteria, most important first (from RULES.txt):
1. Is a funny one-line excuse for replying k to a three-paragraph
   message; loses to any excuse on the subject.
2. Is funnier: a sharper comic payoff, landing as a real joke rather
   than a bland or predictable line.
3. Is specific: names a concrete detail, situation, or behavior rather
   than relying on generic excuse-making.
4. Is vivid: paints a sharp, memorable scene or image in a few words.
5. Lands like a punchline: the excuse sets up and twists to a funny
   final beat within one line.

Field context: 775 entries at build time (live detail API, 3 Dec 2026
~06:5x WIB; the brief quoted 720 from ~06:4x WIB — the field grew by
~55 in minutes). Most of a 700+ field will be generic: "I was busy",
"my phone died", "I fell asleep". A line wins pairwise only with a
concrete behaviour, a vivid image, and a final beat that confesses the
sin instead of dodging it. All candidates are pure ASCII, one
sentence, one line.

## v1 (chosen first)

> I read your three paragraphs like terms and conditions, and k is my review: five stars, would skim again.

105 characters. Why it leads: the setup names a concrete, universal
behaviour (reading a heartfelt message the way everyone reads terms
and conditions — scrolling past without reading), the middle twists
the "k" itself into a product review, and the final beat ("five
stars, would skim again") confesses the exact sin — skimming — while
pretending to praise. It is the *worst* excuse in the funny sense: it
does not deny the crime, it rates it five stars. Short, repeatable
out loud, and no other generic entry in the field can share its
image.

## The other seven

2. "I read your three paragraphs the way I read terms and
   conditions: I scrolled straight to the bottom and hit accept, and
   k was the button." (137 chars) — Same setup, weaker kicker: "k was
   the button" explains the joke instead of twisting it, and the line
   spends 32 extra characters narrating the scroll. The setup is the
   keeper; the kicker is not.

3. "My phone autocorrected my entire emotional response to your
   three paragraphs down to a single k, and honestly it was not
   wrong." (127 chars) — "Autocorrected my entire emotional
   response" is a sharp image. Weakness: the kicker ("honestly it was
   not wrong") agrees with the k instead of excusing it, so the line
   stops being an excuse and becomes a shrug.

4. "I tried to match your three paragraphs, but my thumbs went on
   strike after the first letter and k was their final offer." (120
   chars) — "Final offer" is a good punchline and the strike image is
   vivid. Weakness: "thumbs went on strike" is a familiar template;
   in a 700+ field, several entries will run a version of it.

5. "I read all three paragraphs twice, felt everything, and my
   fingers held a vote where k won by a landslide." (106 chars) —
   Cute and tight, but the vote is generic: it could excuse any short
   reply to any message, and it never names what the three paragraphs
   were or how they were (not) read.

6. "I gave your three paragraphs the full board-meeting treatment: I
   read them, nodded gravely, and issued a one-letter press release."
   (130 chars) — Vivid and corporate, and "one-letter press release"
   is a strong punchline. Weakness: board meetings are less universal
   than terms and conditions, and the line spends its middle on
   nodding instead of on the k.

7. "I was halfway through a three-paragraph reply when my battery
   died, so k is the only word that made it out alive." (113 chars)
   — The generic excuse the field is full of. "Made it out alive" is
   a nice phrase, but a dead battery excuses everything and therefore
   nothing; it loses pairwise to any specific line.

8. "I read your three paragraphs, and k is the peer-reviewed summary
   of my feelings." (80 chars) — "Peer-reviewed summary" is funny and
   the shortest line here. Weakness: abstract where criterion 4
   rewards a scene; it states a clever phrase rather than painting
   the behaviour.

## Revision (v2, submitted)

v1 already is the blend: candidate 2 supplies the setup (terms and
conditions) and candidate 8 supplies the review framing ("k is my
review"), while the kicker ("five stars, would skim again") is new —
it turns the review into a confession. Compared with candidate 2,
v2 is 32 characters shorter, drops the narrated scroll, and ends on
the sin itself instead of on a button. Compared with candidate 8,
v2 keeps the review framing but adds the concrete behaviour the
judge's criteria 3 and 4 reward. No further revision: the line is
105 characters, one sentence, one line, pure ASCII, and its image
(terms and conditions) is the most universal specific behaviour in
the set.

## Practice score

This is a program/v1 competition: the scorer stays on the server and
there is no local grade. Practice = the sealed gate, run locally:
`python3 main.py` then `python3 tests/gate_check.py` — 8/8 checks
pass (UTF-8, length 1-280, not only whitespace, ASCII only, single
line, no trailing newline, exactly one sentence, no double space).
The kit's `check` (transcript + repo gates) is run after bundling.
