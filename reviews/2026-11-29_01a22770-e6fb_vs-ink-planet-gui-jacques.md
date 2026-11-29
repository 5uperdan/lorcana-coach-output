# Review: GreenJayPacker vs INK Planet Gui Jacques, 29 Nov 2026

| | |
|---|---|
| **Status** | draft (blind pass done, not yet discussed) |
| **Replay** | `01a22770-e6fb` (`python3 tools/brief.py 01a22770-e6fb --turn N`) · [duels.ink viewer](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=0) |
| **Format** | Core Constructed (stated in the replay), judged by CR v2.3.0. Set 14 era: inks revealed before the coin toss |
| **Decks** | You: Amber/Ruby singers (Meilin Lee, Powerline, Gazelle, Ernesto; removal songs Grab Your Bow, Be King Undisputed, Red Moon Ritual; one Raging Storm). Them: Emerald/Ruby ([the coach's notes on this pair](#cite-kb-meta-archetypes-emerald-ruby-greenjaypacker-s-games-of-18-nov-2026)); closest list as it became clear: Ruby R.E.D. from turn 2 (Tod inked, Improvise), with Piercing Attack ×2, Mother Knows Best ×2, Roller Bob ×3 and Max Goof – Rebellious Teen from outside the list, and all four Phillips |
| **Play/draw** | INK Planet Gui Jacques went first; you were on the draw |
| **Result** | Loss by lore, 8–21, on game turn 35 (their 18th turn) |
| **Meta data** | snapshot of 2026-11-25 (fresh: 4 days old, stale from 2026-12-09) |
| **Chosen how** | By the project's owner: a list of GreenJayPacker's games sent for review, not chosen by result. |

## Summary
Links go to the turn sections below (`[13](#turn-13)`).
- **Good plays:** the mulligan to Guitar ([pre-game](#turn-0)); Akood sung free and Ariel's quest ([10](#turn-10));
  WGRS for MASH-UP ([12](#turn-12), [14](#turn-14)); digging first, which found the Be King Undisputed that killed The
  Leviathan ([16](#turn-16), better than the plan); keeping Red Moon Ritual when MASH-UP turned up Be King Undisputed
  ([20](#turn-20), better than the plan); both questers killed ([24](#turn-24)); [26](#turn-26), [28](#turn-28); and
  Guitar's FROM THE HEART on their Phillip for Ernesto's WHATEVER IT TAKES ([32](#turn-32)), a find the plan missed.
- **Close calls:** inking Ernesto ([2](#turn-2)); Akood into a free Powerline instead of Meilin ([6](#turn-6)).
- **Inaccuracies:** inking Guitar and passing with 2 ink ([4](#turn-4)); Ariel's Boost instead of the second
  Powerline ([8](#turn-8)); singing before Megastar, which lost a BACKUP SINGERS card ([18](#turn-18)); developing
  Gazelle and Meilin instead of killing Phillip at once ([22](#turn-22)).
- **Mistakes:** spending WGRS's MASH-UP on Never Too Far Apart ([30](#turn-30)). With Gazelle and Meilin singing it
  instead, a last Gazelle found by the dig (about 45%) could have stacked Grab Your Bow on your deck for MASH-UP to play
  on the second Max Goof.
- **Unwinnable from:** [32](#turn-32). After the Phillip wipe of turn 31, Phillip and Max Goof together could not both
  be killed with 11 ink, and their Rivera Family Photo's 1 lore a turn, which nothing in your deck touches, closed the
  rest.

**What decided it:** Ruby R.E.D.'s three wipes (The Leviathan on game turn 11, Phillip after Malicious on 21 and 31)
each cost you your board, and its late lore (two 4-lore Max Goofs and the Photo) outran your rebuilds. Turn 30 was the
last turn a line could kill both Max Goofs and keep the game going.

## The game, turn by turn
Verdicts judge each decision on what you could know at the time, **including archetype knowledge an experienced
player has**. Hindsight is kept to its own section. Severity scale: good play / close call /
inaccuracy / mistake / blunder. Principle IDs and hypotheses (H-n) link to copies
in the Citations section at the end, as they stood when they were cited.

**What you knew before the game:** their inks, Emerald/Ruby, and a single game, so nothing else. Of the common lists
Emerald/Ruby is most like Ruby R.E.D. (Olaf and The Leviathan); it could be one of the unlisted Emerald/Ruby decks
(JafarsGF's Pegasus and Elinor list, Tonio's Malicious and To Wither a Flower list) or something else. Ruby R.E.D.'s
key cards, with the earliest game turn each can come (they're on the play, so their turns are the odd game turns):
- **Rivera Family Photo** (1, item): {E}, 1 — mill 2, or 1 lore once 10+ cards are in their discard. From game turn
  1; milling from turn 3 at the latest.
- **The Torn Corner** (3, item): {E}, 1 — draw with 10+ in the discard; free from the discard when milled with a Photo
  in play. From game turn 5 (or free off a mill).
- **Lyle Tiberius Rourke – Adventurer for Hire** (2, 2/2): draws and discards on play; DIRTY TRICKS takes 1 lore from
  you at the end of each of their turns that put 2+ cards in their discard. From game turn 3.
- **Max Goof – Karaoke Star** (3, 1/3): discard a song to draw 2; +3 lore (4 a quest) with 5 songs in their discard.
  From game turn 5; a 4-lore quester once the songs are there. **Tod – Clever Fox** (3, 1/2) draws 2, discards 1.
- **Malicious, Mean, and Scary** (3, song): 1 damage on each of your characters. From game turn 5 at 3 ink, or sung
  free by any dry 3-cost (Max Goof, Tod) from game turn 7.
- **To Wither a Flower** (4, song, uninkable): 2 damage to each damaged character of yours: with Malicious, kills
  every 3-willpower character. From game turn 7 (4 ink, or a dry 4-cost singer).
- **Retro Evolution Device** (3, item): {E}, 1, banish a character of theirs — play one costing up to 2 more for free.
  From game turn 5; used the turn it's played if they have the ink.
- **Olaf – Snowman of Action** (9, 4/4/2): 1 ink less per action in their discard; you lose 2 lore when he's played.
  Free with 9 actions in the discard; seen for 1–4 around their 5th–6th turn. Count every Olaf as −2 in the race.
- **The Leviathan – Guardian of Atlantis** (10, 10/10/3, uninkable): played off the Device from Olaf or Phillip (9);
  if 2+ cards went to their discard that turn, banishes your chosen characters with total {S} up to 10. Earliest seen
  on their 4th turn (game turn 8 for a player on the draw; here that would be game turn 7), usually game turn 9–13.
- **Prince Phillip – Vanquisher of Foes** (9, Evasive): banishes every damaged character of yours; off the Device
  after Malicious. **Strange Things** (4): two of your characters can't quest next turn. **Improvise / Inner
  Strength** (1): +1 {S} and a card.

Your own deck is an unlisted Amber/Ruby singers list ([the coach's archetype table](#cite-kb-meta-index-archetype-game-plans-at-a-glance) lists Meilin Lee singers as an unlisted
Amber/Ruby archetype). Against Ruby R.E.D. the notes say fast lore before the Device line comes online, or outlasting
it, is how decks beat it; your Red Moon Ritual answers a Leviathan or an Olaf, Grab Your Bow kills two of Lyle, Max
Goof and Tod at once, and Be King Undisputed takes the character they choose to lose.

<a id="turn-0"></a>

### Pre-game

![Opening hand, step 0](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn0-step0-opening-hand.jpg)
*The board before the decision: [step 0](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=0) in the duels.ink replay viewer.* The opening seven, with the six sent back marked.

**The plan (written before seeing the mulligan made):** on the draw against Emerald/Ruby, most like Ruby R.E.D.
The seven: Ancestral Guitar, Red Moon Ritual, Gazelle, Grab Your Bow, Ernesto de la Cruz, Be King Undisputed ×2.
Five uninkables, two inkable cards, and no character below 5: it can't make an opening curve, and its removal songs
need singers it doesn't have. `tools/mulligan.py` (1,500 deals; turns 1–4: ink spent / play turns / lore by turn 4 /
characters / interaction):
- keep all 7: 7.08 / 2.51 / 0.9 / 0.6 / 100%
- full mulligan: 8.60 / 2.94 / 2.4 / 2.5 / 75%
- keep Guitar: 8.77 / 3.00 / 2.3 / 2.3 / 71%
- keep Guitar and Grab Your Bow: 8.59 / 2.99 / 2.1 / 2.0 / 66%
- keep Guitar and Ernesto: 8.76 / 3.00 / 2.2 / 2.2 / 100% (the sim counts Ernesto's Singer banish as interaction;
  against a deck with no Singers it does nothing)
- keep Guitar, Grab Your Bow and Red Moon Ritual: 8.22 / 2.95 / 1.9 / 1.7 / 100%

Keeping all seven is out ([H-5](#cite-h-5): no early play, five uninkables). Against a slow combo deck the hand wants early
bodies and lore before the Device line lands ([MULL-3](#cite-mull-3)), so the choice is between keeping Guitar alone and a full
mulligan, which the sim puts within noise of each other; Guitar is an inkable 2-drop that replaces itself and later
lets a cheap singer reach a 5-cost song. Keeping Grab Your Bow costs a little curve for the matchup's best answer to
Max Goof and Lyle, but three more are in the deck and it needs a 5-cost singer. **Pick: keep Ancestral Guitar,
mulligan the other six**; a full mulligan or Guitar plus Grab Your Bow are close.

**What you did:** kept Ancestral Guitar and sent back the other six (Be King Undisputed ×2, Grab Your Bow, Gazelle, Red
Moon Ritual, Ernesto). They mulliganed 3.

**Verdict:** **good play**, the same as the plan. The seven had no play before turn 5 and five uninkables, so a deep
mulligan was right ([H-5](#cite-h-5), [MULL-2](#cite-mull-2)); keeping the inkable cantrip Guitar matched a full mulligan on every measure and led
slightly on ink and curve. Keeping Grab Your Bow as well would have been a close call: the matchup's answer to Max
Goof and Lyle, at a small cost to the curve. Confidence: high that the deep mulligan was right, low on Guitar against
nothing (the sim can't weigh Guitar's later Singer boost).

<a id="turn-2"></a>

### Turn 2: your turn 1

![Turn 2, step 6: before the ink](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn2-step6-turn-start.jpg)
*The board before the decision: [step 6](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=6) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** nothing forced: their board is empty. Develop with Angel's UNDERDOG discount.
- **Their next turn:** 2 ink. Nothing they can do reaches a ready, drying Angel: no challengers in play, and their
  2-ink plays are Lyle, a Photo, Strike a Good Match or Another Tale to Spin. Malicious (3) can't come before game
  turn 5.
- **Resources and needs:** 1 ink once inked. Hand: Guitar, Angel, The Horseman Strikes!, Meilin Lee – Losing Control,
  Ernesto, Akood et Emuti ×3 (uninkable). Three uninkable Akoods mean the four inkable cards have to supply the
  ink, so every one inked is a card lost. The Akoods are discounts for characters: Angel (Singer 3) sings one on turn
  4 to make Meilin cost 1, and two Akoods sung by Angel and Meilin on turn 6 make Ernesto cost 2. Keep the bodies
  (Angel, Meilin, Ernesto). Horseman is the deck's only cheap answer to an Evasive Prince Phillip; Guitar is a 2-ink
  cantrip that later lets a 3-cost singer sing a 5-cost song. Needs check: nothing is on a clock yet.
- **Candidates:**
  - A. Ink Guitar, Angel for 1 (1 of 1 ink). Exposes nothing (Angel stays ready and drying). Clocks: you 1 a turn
    from turn 4; they have no board.
  - B. Ink The Horseman Strikes!, Angel (1 of 1). The same board; keeps Guitar for a spare-2-ink turn, gives up the
    Phillip answer.
  - C. Ink Meilin or Ernesto, Angel (1 of 1): gives up a body the Akoods are there to discount.
- **Pick:** A. Angel for 1 is clear. For the ink, Guitar and Horseman are close; Horseman's answer to Phillip is
  harder to replace than a cantrip, and the turns 4 and 6 plans (Akood into Meilin, two Akoods into Ernesto) have no
  spare 2 ink for Guitar anyway.
- **Must name:** the brief lists none.

**What you did:** inked Ernesto, played Angel for 1.

**Verdict:** **close call** on the ink; Angel was clear. Inking Ernesto keeps all three cheap cards (Guitar, Horseman,
Meilin) for the curve and gives up a 6-drop whose WHATEVER IT TAKES does nothing against a deck with no Singers; the
deck still has eight more 6-cost singers for the Akoods to discount. The plan's Guitar ink kept a turn-6 line of two
Akoods into a 2-ink Ernesto, a big body early, at the cost of a cantrip. Neither is clearly better ([INK-1](#cite-ink-1), [INK-2](#cite-ink-2)).

<a id="turn-4"></a>

### Turn 4: your turn 2

![Turn 4, step 13: before inking Guitar](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn4-step13-before-ink.jpg)
*The board before the decision: [step 13](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=13) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** nothing forced. Piercing Attack (2 damage, off-list for Ruby R.E.D.) killed Angel; their board
  and yours are empty.
- **Their next turn:** 3 ink. Malicious, Mean, and Scary is castable but has nothing to hit if you play no
  character; Piercing Attack (2 damage) is their seen removal. Nothing of theirs can touch an item. No challengers.
- **Resources and needs:** 2 ink with an ink. Hand: Guitar, Meilin Lee – Losing Control (3), Ariel – Ethereal Voice
  (4, 2 lore), The Horseman Strikes!, Akood et Emuti ×3 (uninkable). Only Guitar fits 2 ink. Next turn (3 ink) the
  only character that fits is Meilin, and she's then the singer for the Akoods on turn 8 (Meilin sings Akood, Ariel
  for 2). Ariel is the hand's best lore. So the spare inkable card is Horseman (the Phillip answer, but 3 ink and
  situational). Needs check: nothing is on a clock; the hand needs bodies on turns 6 and 8.
- **Candidates:**
  - A. Ink Horseman, Guitar (2 of 2 ink), draw. Exposes nothing (an item). Clocks: neither side has a quester.
  - B. Ink Meilin, Guitar (2 of 2): turn 6 then has no character to play (Ariel 4 > 3 ink).
  - C. Ink Ariel, Guitar (2 of 2): loses the 2-lore body.
- **Pick:** A. Guitar is the only play; Horseman is the inkable card the next two turns need least.
- **Must name:**
  - Dig: Guitar's draw is the dig, but it has to be paid for after the ink, and leaves 0 ink, so a Lullaby or Guitar
    it finds can't be cast this turn: it changes nothing now. The ink choice comes before it.
  - Malicious, Mean, and Scary (sweeper, castable at their 3 ink): the line leaves no character for it to hit.

**What you did:** inked Ancestral Guitar and passed, with 2 ink unspent.

**Verdict:** **inaccuracy.** Inking **Guitar** and passing is suboptimal because it spends nothing of a 2-ink turn
and gives up the hand's only play, and inking **Horseman** and playing **Guitar** (1 ready + 1 inked = 2 of 2) is
better because Guitar replaces itself: the hand ends the turn with the same number of cards, one of them a fresh draw
in place of Horseman, and a Guitar in play whose FROM THE HEART later lets Meilin or a 2-cost singer reach Grab Your
Bow (5). It exposes nothing (an item, and Emerald/Ruby has shown no item removal). The cost is Horseman, the cheap
answer to an Evasive Phillip, against one random card: about even, so the Guitar in play and the card seen are the
edge ([INK-3](#cite-ink-3), [VALUE-2](#cite-value-2)). The next two turns are the same either way: Meilin on turn 6, Meilin singing Akood into Ariel
on turn 8. Confidence: medium; if you held Horseman for Phillip on purpose, it's closer.

<a id="turn-6"></a>

### Turn 6: your turn 3

![Turn 6, step 20: before the ink](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn6-step20-turn-start.jpg)
*The board before the decision: [step 20](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=20) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** nothing forced: both boards are empty. Start developing; you're behind on cards in play (none)
  though level on lore. They inked a Retro Evolution Device, and their discard holds 5 actions, so Olaf costs 4.
- **Their next turn:** 4 ink. Malicious (3, no singer of theirs in play) puts 1 on each of yours; Piercing Attack
  (2) deals 2; To Wither a Flower (4) needs damage already there; Malicious and Piercing together are 5, more than
  their 4. So a 3-willpower character survives anything one card does; a 2-willpower one (Powerline – Taking the
  Stage) dies to Piercing. Olaf for 4 costs you nothing at 0 lore. The Device line: a Device played next turn makes
  a Leviathan possible on game turn 9 (Olaf ~3, the Device's 1, and any action as the second card: 5 ink), which
  banishes up to 10 {S} of yours: every board you can build by then. No challengers of theirs in play.
- **Resources and needs:** 3 ink with an ink. Hand: Meilin Lee – Losing Control (3), Ariel (4), Powerline – Taking
  the Stage (2, Singer 4), Horseman, Akood ×3. Needs check: nothing on a clock; the plan is bodies and lore before
  the Device line, then a rebuild after it. Meilin now sets up turn 8: she sings Akood (draw), Ariel for 2, Powerline
  for 2 (4 of 4), three bodies.
- **Candidates:**
  - A. Ink Horseman, Meilin (3 of 3), look at the top 4 for a song or Red Panda. Exposes Meilin (ready, drying) to
    Piercing Attack and Malicious only, which she survives one at a time. Clocks: you 1 a turn from turn 8; they 0.
  - B. Ink Horseman, Akood hard-cast (3) and Powerline for 0 (3 of 3), draw 1. Powerline dies to Piercing; turn 8
    then makes only Ariel (Powerline sings Akood), two bodies by turn 8 instead of three.
  - C. Ink Horseman, Powerline (2 of 3), 1 unspent: the same 2-willpower exposure and a weaker turn 8.
- **Pick:** A. It survives their one-card answers and sets up a three-body turn 8.
- **Must name:**
  - Dig: Meilin's look is the play itself and Akood's draw would come with a weaker board; with 0 ink left after
    Meilin, nothing it finds (Lullaby, Guitar, Akood) can be cast this turn, so the line doesn't change on it.
  - Their sweepers castable next turn: Malicious, Mean, and Scary leaves Meilin on 1 willpower; To Wither a Flower
    needs Malicious first (7 ink, more than their 4). Neither kills her alone.

**What you did:** inked Meilin Lee – Losing Control, hard-cast Akood et Emuti (3, draw: Angel), and played Powerline –
Taking the Stage for 0.

**Verdict:** **close call.** Your line turned one of three uninkable Akoods into a card and a free body now, and kept
Horseman; the plan's Meilin kept all three Akoods waiting for singers and had a sturdier body (3 willpower against
Piercing Attack's 2, where Powerline dies to it) and a guaranteed three-body turn 8 (Meilin sings Akood, Ariel 2,
Powerline 2). Yours gets the same three bodies on turn 8 only if the Akood draw or the next draw is a 2-drop (14 of
the 51 cards), else two. The card drawn now and an Akood used up roughly balance the weaker body ([VALUE-2](#cite-value-2), [INK-1](#cite-ink-1)).

<a id="turn-8"></a>

### Turn 8: your turn 4

![Turn 8, step 35: before Ariel's Boost](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn8-step35-before-boost.jpg)
*The board before the decision: [step 35](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=35) in the duels.ink replay viewer.* Ariel is in play; the second Powerline is still in hand.

**The plan (written before seeing the turn):**
- **Must happen:** nothing forced: their board is only The Torn Corner (no draw until 10 cards are in their
  discard; they have 6). Build the board and start the lore. Their discard holds 6 actions, so Olaf costs 3.
- **Their next turn:** 5 ink. No Device in play, so no Leviathan next turn (Device 3 + use 1 + Olaf 3 = 7 > 5); from
  game turn 11 it's possible if they play a Device now. Removal: Piercing Attack (2) kills a 2-willpower character;
  Malicious (3) puts 1 on each; Malicious + Piercing (5) kills one more 2-willpower one at most; To Wither a Flower
  needs Malicious first (7). Olaf hard-cast for 3 takes 2 lore. Roller Bob (seen, inked) has no Rush: TIME TO MOVE
  needs 2 characters in their discard and they have none. FREE KILLS: none; they have no characters in play.
- **Resources and needs:** 4 ink with an ink. Powerline – Taking the Stage is dry (Singer 4). Hand: Akood ×2,
  Ariel (4), Angel (2), a second Powerline (2), Horseman. Powerline singing Akood is worth more than its 1-lore quest:
  a card and 2 ink off Ariel. Needs check: no clock on either side; the plan is a 4-lore board before the Device
  line, with Red Moon Ritual (3 in the deck) and a rebuild to answer The Leviathan.
- **Candidates:**
  - A. Ink Horseman; Powerline sings Akood (draw first), Ariel for 2, Angel or the second Powerline for 2 (0 + 2 + 2
    = 4 of 4). Board: Powerline (exerted), Ariel, a 2-drop: 4 lore a turn, 20 on game turn 18. Exposes Powerline
    exerted, but nothing of theirs can challenge; Piercing kills a 2-willpower one, Malicious pings all.
  - B. Ink a 2-drop instead and keep Horseman; the same line (4 of 4). Keeps the Phillip answer, one body fewer in
    hand for next turn's second Akood.
  - C. Powerline quests (1), ink, Ariel hard-cast (4 of 4). Board: Powerline, Ariel: 3 a turn from 1, 20 on game turn
    22. Keeps both Akoods.
- **Pick:** A or B: the Akood line puts three bodies down and draws. Between them, ink the card next turn needs
  least: with Akood left in hand, a 2-drop is next turn's free character, so ink Horseman (A); a close call with B.
- **Must name:**
  - Dig: Akood's draw comes before the rest of the turn. If it's Powerline – World's Greatest Rock Star, hold it:
    Shifted now it would land on the exerted Powerline; next turn, Shifted for 4 onto a dry Powerline it sings at once
    (Singer 9, MASH-UP). If it's Lullaby or Guitar, the 2-drop body still comes first.
  - Their sweepers castable next turn: Malicious, Mean, and Scary leaves Powerline and Angel on 1 willpower and Ariel
    on 3; To Wither a Flower can't follow it at 5 ink. One body at most dies to their removal next turn.

**What you did:** Powerline sang Akood (drew Look at This Family), Ariel for 2, Boosted Ariel (1), then inked Angel,
leaving 1 ink unspent and the second Powerline in hand.

**Verdict:** **inaccuracy.** Singing Akood into Ariel and inking after the draw were right ([SEQ-1](#cite-seq-1)). But **Boosting
Ariel** with the second Powerline held is suboptimal because the Boost gains nothing that a Boost next turn wouldn't:
COMMAND PERFORMANCE needs only one card under her by the time a song is played, and next turn's songs come after any
Boost. Playing **the second Powerline** instead (Akood 0 + Ariel 2 + Powerline 2 = 4 of 4) is better because it uses
the last ink, adds a lore a turn from turn 10 (4 a turn instead of 3), and gives turn 10 a dry singer for the other
Akood (free instead of 3 ink), with Powerline and Ariel singing Look at This Family (Sing Together 4 + 4 = 8). It
exposes one more 2-willpower body to Piercing Attack and Malicious, which can kill one body either way, and one more
to a later Leviathan (3 {S} more, still inside its 10); holding a body back against the Device line is the argument for
your line, but The Leviathan can't come before game turn 11 and Look at This Family rebuilds ([TEMPO-1](#cite-tempo-1), [INK-3](#cite-ink-3)). The
plan didn't list the Boost at all; it changes nothing here. Confidence: medium.

<a id="turn-10"></a>

### Turn 10: your turn 5

![Turn 10, step 42: the turn's start](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn10-step42-turn-start.jpg)
*The board before the decision: [step 42](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=42) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** nothing to kill (their board is two items: The Torn Corner and Retro Evolution Device). The
  thing to plan around is the Device line next turn.
- **Their next turn:** 5 ink with an ink. **The Leviathan can come:** Olaf costs 3 (6 actions in their discard, 2 after
  one more action), the Device's use is 1, and Olaf's banishment plus any action makes IT'S A MACHINE!'s two cards: 4
  to 5 ink. It banishes up to 10 {S} of yours, which is every board you can make this turn (Powerline 3, Ariel 3,
  another Powerline 3). Holding Olaf and The Leviathan together is about 12% for the list's four of each
  (`odds.py both`, 5 cards from 48), likely more given they didn't ink last turn with 5 cards (The Leviathan is
  uninkable). Olaf alone (held 30% / 37%) takes 2 lore from you. Phillip off the Device needs Malicious first: 3 + 1 +
  3 = 7, too much. Malicious (3) puts 1 on each; To Wither a Flower can't follow it (7 ink); Piercing Attack kills a
  2-willpower body. No challengers: Roller Bob's Rush needs 2 characters in their discard (0 now, 1 after an Olaf
  goes through the Device). FREE KILLS: none.
- **Resources and needs:** 5 ink with an ink. Powerline and Ariel dry, Ariel with a card under (COMMAND PERFORMANCE
  draws on your first song). Hand: Look at This Family, Akood, Powerline (2), Guitar (2), Horseman. Look at This
  Family is free with Powerline and Ariel (Singer 4 + cost 4 = 8, Sing Together 7; [the ruling that Singer counts toward Sing
  Together totals](#cite-kb-rules-rulings-singer-counts-toward-sing-together-totals)) and needs those singers in play: after a wipe it costs 7. Needs check: their clock is empty, so
  the game is long; what wins is lore that a Leviathan or Olafs can't erase, plus cards in hand to rebuild after the
  wipe. Lore taken now is the lore Olaf's −2 eats next turn.
- **Candidates:**
  - A. Ink Horseman; Powerline and Ariel sing Look at This Family (two characters to hand, Ariel draws); Akood
    hard-cast (3) into Powerline for 0, Guitar (2): 0 + 3 + 0 + 2 = 5 of 5. About 5 cards. Board: Powerline and Ariel
    exerted, Powerline ready; no lore. Exposes three bodies (9 {S}) to a Leviathan, two exerted ones to nothing (no
    challengers). Clocks: you 4 a turn from turn 12, 20 on game turn 20; they have no board.
  - B. Ink Horseman; quest both (3); Akood hard-cast (3, Ariel draws) into Powerline for 0, Guitar (2): 5 of 5, three
    cards. Board as in A, lore 3 (1 after an Olaf). Clocks: 20 on game turn 20 as well (3 + 4 a turn); Look at This
    Family waits for next turn's singers, which a Leviathan would take.
  - C. As A but Guitar and Horseman instead of Akood and the second Powerline (2 + 3 = 5 of 5): holds a body back from
    The Leviathan, one card and one lore a turn less on board.
- **Pick:** A. B's lore doesn't move the turn you reach 20 and is the first thing an Olaf takes, while A turns the
  singers into cards before a wipe can take them; the two characters it finds stay in hand through The Leviathan.
- **Must name:**
  - Dig: Look at This Family comes first, then branch. A Powerline – World's Greatest Rock Star found stays in hand for
    next turn's Shift 4 onto a dry Powerline (on the exerted one it would sing nothing this turn); a Megastar or a
    3-drop found can take Akood's discount instead of the second Powerline if the ink fits (Meilin 1 + Guitar 2).
  - Their sweepers castable next turn: Malicious, Mean, and Scary leaves the 2-willpower Powerlines on 1 and Ariel on
    3; To Wither a Flower can't follow it at 5 ink. The wipe to fear is The Leviathan's, which no line here dodges
    except by holding bodies (C).

**What you did:** Powerline sang Akood (drew Grab Your Bow), Ariel's COMMAND PERFORMANCE drew (World's Greatest Rock
Star), Guitar (drew a second Grab Your Bow), the second Powerline for 0, Ariel quested (2). No ink, 2 ink unspent;
Look at This Family kept.

**Verdict:** **good play** on the line; **close call** on skipping the ink. Your line beat the plan's: singing Akood
with Powerline instead of hard-casting it saved 3 ink for the cost of a 1-lore quest, Ariel's quest cost nothing
(no challengers of theirs), and Look at This Family stays for next turn's dry singers while the turn still drew three
cards, where the plan spent Look at This Family now for about two more cards and no lore. Not inking with Horseman,
Look at This Family and World's Greatest Rock Star as the inkable cards keeps a card at the cost of a permanent ink;
in a deck that pays for its songs with singers, and with next turn's Shift (4) affordable either way, that's
defensible ([INK-3](#cite-ink-3), [H-2](#cite-h-2)). It exposes the same 9 {S} to a Leviathan as any line that develops.

<a id="turn-11"></a>

### Turn 11: their turn

**What happened:** Inner Strength and Another Tale to Spin (you got an ink drop too) took their discard's actions to
8, so Olaf cost 1 and took your 2 lore; the Device turned him into The Leviathan, and IT'S A MACHINE! banished all
three of your characters (both Powerlines and Ariel; the Red Moon Ritual Boosted under Ariel went to your discard).
This is the line the turn-10 plan named; nothing you could do that turn kept a board from it. From here Ruby R.E.D.
is certain in all but name: Piercing Attack and Roller Bob are its only off-list cards so far.

<a id="turn-12"></a>

### Turn 12: your turn 6

![Turn 12, step 58: after The Leviathan's wipe](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn12-step58-turn-start.jpg)
*The board before the decision: [step 58](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=58) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** The Leviathan (10/10/3) must go: it quests for 3 a turn from next turn, and nothing else you can
  do matters if it stays (they reach 20 on game turn 25 on it alone). Nothing in hand kills it: the answers are Red
  Moon Ritual (2 left in the deck, one in your discard), Be King Undisputed (2; it dies while it's their only
  character) and Raging Storm (1).
- **Their next turn:** 5 ink and The Leviathan as a free singer of Malicious (3) or To Wither a Flower (4). It can't
  challenge a ready character, and anything you play stays ready. Malicious sung free plus To Wither a Flower (4 ink)
  is 3 damage on each of yours: a 4-willpower World's Greatest Rock Star survives on 1, a 6-willpower Megastar on 3.
  Malicious plus two Piercing Attacks (4 ink) would kill WGRS. The Device's next use (1) can turn The Leviathan into
  Prince Phillip (held 20% / 25%) after Malicious, banishing any damaged character, or into another Leviathan if 2
  cards reach their discard (another IT'S A MACHINE!). Olaf costs 1 (8 actions in their discard) but you're at 0, so
  he takes nothing. Their discard is at 9: one more card turns on The Torn Corner's draw.
- **Resources and needs:** 6 ink with an ink (4 + an ink drop + 1). Hand: World's Greatest Rock Star (6, Singer 9,
  MASH-UP), Megastar (6, Singer 9, BACKUP SINGERS returns a Singer from your discard whenever you play a song, +1 lore
  per other Singer), Look at This Family, Grab Your Bow ×2 (no target now; "up to 2", so they can be sung for nothing
  just to trigger MASH-UP or BACKUP SINGERS), Horseman (the answer to an Evasive Phillip). Your discard has two
  Powerline – Taking the Stage and Angel for BACKUP SINGERS. Needs check: the missing piece is an answer to The
  Leviathan, by game turn 16 or so (they'd be at 6–9). MASH-UP plays a song from your top 4 for free each turn
  WGRS sings: Red Moon Ritual and Be King Undisputed are songs (Raging Storm is an action, so MASH-UP can't play it).
  With WGRS singing next turn, next turn's draw plus MASH-UP see 5 cards: about 41% for one of the 4 answer songs
  (`odds.py seen`), and again each turn after.
- **Candidates:**
  - A. Ink Horseman, World's Greatest Rock Star hard-cast (6 of 6). Next turn (7 ink): Megastar (6) first, then WGRS
    sings Look at This Family: MASH-UP looks at 4 for a free answer, BACKUP SINGERS returns a Powerline, Look at This
    Family takes 2 characters. Exposes WGRS (ready, 4 willpower) to the damage lines above and the Phillip line.
    Clocks: you 0, 2 a turn from turn 14; they 3 a turn, 20 on game turn 25.
  - B. Ink Horseman, Megastar (6 of 6). Sturdier (6 willpower), but WGRS then either Shifts onto Megastar next turn
    (4) to sing at once, losing Megastar's BACKUP SINGERS and PERFECT HARMONY, or comes in drying and digs a turn
    later. Clocks: you 1 a turn from turn 14.
  - C. Ink Look at This Family instead of Horseman in A (6 of 6): keeps the Phillip answer; next turn's trigger song
    is then a Grab Your Bow with no target, which digs with MASH-UP but takes no characters.
- **Pick:** A. It starts the answer-dig a turn sooner without giving up Megastar, and a ready character is safe from
  The Leviathan's challenge. A against C is close: Look at This Family's two characters against Horseman's Phillip
  answer.
- **Must name:**
  - Dig: nothing this turn digs before the play (the only digs are Horseman's draw and next turn's MASH-UP and Look at
    This Family); this turn sets up next turn's dig instead.
  - Their sweepers castable next turn: The Leviathan sings Malicious, Mean, and Scary for free, and To Wither a
    Flower can follow for 4: 3 damage, which WGRS survives on 1 and Megastar on 3. The real wipe risk is the Device's
    Phillip after Malicious, which kills whatever is damaged.

**What you did:** inked Horseman and hard-cast Powerline – World's Greatest Rock Star (6, using the ink drop).

**Verdict:** **good play**, the plan's line: it starts MASH-UP's free answer-dig next turn and keeps Megastar for its
own engine, and a ready WGRS is out of The Leviathan's reach ([THREAT-1](#cite-threat-1), [SEQ-4](#cite-seq-4)).

<a id="turn-13"></a>

### Turn 13: their turn

**What happened:** Strike a Good Match (a second Leviathan discarded), Prince Phillip inked, Mother Knows Best (off-list:
return a chosen character to its player's hand) bounced World's Greatest Rock Star, and The Leviathan quested (0–3).
Their discard reached 12, so The Torn Corner now draws, and Olaf costs 0.

<a id="turn-14"></a>

### Turn 14: your turn 7

![Turn 14, step 68: after Mother Knows Best](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn14-step68-turn-start.jpg)
*The board before the decision: [step 68](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=68) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** The Leviathan still has to go (3 a turn; 20 on game turn 25). It's exerted, but nothing you can
  play this turn can challenge (no Rush). Your answers are still in the deck: Red Moon Ritual ×2, Be King
  Undisputed ×2, Raging Storm.
- **Their next turn:** 6 ink with an ink, 2 cards in hand plus a draw and The Torn Corner's draw. The Leviathan is a
  free singer for Mother Knows Best (seen: bounces whatever you play), Malicious (3) and To Wither a Flower (4), but
  singing costs them its 3-lore quest. Olaf costs 0: with the Device (1) he becomes a third Leviathan (IT'S A MACHINE!:
  Olaf's banishment and any other card) or Phillip (after Malicious, kills anything damaged), and takes 2 lore you
  don't have. The Device can also turn this Leviathan into Phillip. Malicious + To Wither a Flower is 3 damage: a
  4-willpower WGRS and a 6-willpower Megastar both survive it; Malicious and two Piercing Attacks would kill WGRS.
  The Leviathan can't challenge a ready character. FREE KILLS: none (nothing of yours will be exerted).
- **Resources and needs:** 6 ink with an ink. Hand: WGRS, Megastar, Look at This Family, Della's Moon Lullaby (2,
  −2 {S} and a card), Grab Your Bow ×2 (no targets: trigger songs only). Discard: two Powerline – Taking the Stage and
  Angel for BACKUP SINGERS. Needs check: as last turn, the missing piece is an answer to The Leviathan by about game
  turn 18, and WGRS singing is the way to dig for it (MASH-UP plays Red Moon Ritual or Be King Undisputed free from
  the top 4); after that, a race from 0 against their 9–12.
- **Candidates:**
  - A. Ink Lullaby, WGRS again (6 of 6). Next turn (7): Megastar (6), then WGRS sings Look at This Family: MASH-UP,
    BACKUP SINGERS (a Powerline back) and two characters. Exposes WGRS (ready) to Mother Knows Best again, the damage
    lines and the Device lines. Clocks: you 2 a turn from turn 16; they 3 a turn, 20 on game turn 25.
  - B. Ink Lullaby, Megastar (6 of 6), WGRS held. Next turn either WGRS Shifts onto Megastar (4) and sings at once,
    which buries Megastar's BACKUP SINGERS and PERFECT HARMONY, or Megastar sings and WGRS arrives drying, digging a
    turn later. Same exposure, a sturdier body. Clocks: you 1 a turn from turn 16.
  - C. Lullaby hard-cast (2, a card) and 4 ink unspent: digs one card, puts nothing down.
- **Pick:** A. Both bodies face the same answers (a bounce, a Device line), and only A digs with MASH-UP next turn
  while keeping Megastar's engine.
- **Must name:**
  - Dig: Lullaby is the only dig castable before the play, and casting it (2) leaves 4, too little for either
    6-drop: so the line plays without it; next turn's MASH-UP and Look at This Family are the dig.
  - Their sweepers castable next turn: Malicious, Mean, and Scary (sung free by The Leviathan) and To Wither a Flower
    (4) leave WGRS on 1; the wipe-like threat is the Device turning Olaf or The Leviathan into Phillip after Malicious.

**What you did:** inked Della's Moon Lullaby and replayed World's Greatest Rock Star (6).

**Verdict:** **good play**, the plan's line ([SEQ-4](#cite-seq-4)).

<a id="turn-15"></a>

### Turn 15: their turn

**What happened:** The Torn Corner drew, a second Torn Corner was played and drew too, and The Leviathan quested (3–6
→ 0–6). No ink. World's Greatest Rock Star survived.

<a id="turn-16"></a>

### Turn 16: your turn 8

![Turn 16, step 76: before Look at This Family](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn16-step76-turn-start.jpg)
*The board before the decision: [step 76](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=76) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** find an answer to The Leviathan (they're at 6, 20 on game turn 25 on it alone). It's exerted,
  but WGRS challenging it deals 6 into 10 willpower and dies: no kill. The answers are songs MASH-UP can play free
  (Red Moon Ritual ×2, Be King Undisputed ×2, which kills it while it's their only character) and Raging Storm.
- **Their next turn:** 6 ink with an ink. The Leviathan challenges an exerted WGRS for free (FREE KILLS: it takes 6
  back and lives on 4), at the cost of its 3-lore quest; Roller Bob (one inked; Rush now possible, with Olaf and a
  Leviathan in their discard) kills an exerted WGRS too. Sung free by The Leviathan: Mother Knows Best (bounce),
  Malicious, To Wither a Flower (3 damage together; a 6-willpower Megastar lives). Olaf for 0 through the Device into
  a third Leviathan: IT'S A MACHINE! takes up to 10 {S}, which is exactly WGRS (6) + Megastar (4). Device on The
  Leviathan into Phillip after Malicious kills anything damaged.
- **Resources and needs:** 6 ink, 7 with an ink. WGRS dry (Singer 9). Hand: Megastar ×2 (6), Look at This Family,
  Grab Your Bow ×2 (no targets; trigger songs). Discard Singers for BACKUP SINGERS: Powerline – Taking the Stage ×2,
  Angel. Needs check: no line wins with the Leviathan alive; with it gone, Megastar (+1 per other Singer) and WGRS
  make 4–5 a turn from 0 against their 6–9, still behind, with three Olafs (−2 each) in their deck. So this turn is
  about the dig: Megastar first (so BACKUP SINGERS triggers), then WGRS sings Look at This Family: MASH-UP looks at
  4 for a free answer, Look at This Family takes up to 2 characters, BACKUP SINGERS returns a Powerline. The draw plus
  the 4-card look: about 41% for one of the 4 answer songs.
- **Candidates:**
  - A. Megastar (6 of 6), WGRS sings Look at This Family (free): MASH-UP, BACKUP SINGERS, two characters; ink after
    the dig (a found card if it's worse than the second Megastar). Exposes WGRS exerted: a free kill for The
    Leviathan or Roller Bob unless MASH-UP finds the answer; Megastar ready. Clocks: you 0, about 5 a turn from turn
    18 if both live; they 6, 3 a turn, 20 on game turn 25.
  - B. Megastar (6), WGRS sings a Grab Your Bow with no target instead: the same MASH-UP and BACKUP SINGERS without
    Look at This Family's two characters, keeping it for a later turn. The same exposure.
  - C. Megastar (6), WGRS stays home ready: no dig, nothing exposed, and The Leviathan keeps questing: 20 on game turn
    25 with nothing found.
- **Pick:** A. The dig is the only way to the answer, and Look at This Family's characters refill the board if the
  Leviathan's controller trades its quest for WGRS.
- **Must name:**
  - Free kill: WGRS left exerted is The Leviathan's free kill (it lives on 4 after 6 back), and Roller Bob's with
    Rush. WGRS is the dig engine, worth more than its 2 lore; but staying home digs nothing, and if they spend The
    Leviathan's attack on it they give up 3 lore.
  - Their sweepers castable next turn: Malicious, Mean, and Scary and To Wither a Flower (both free with The
    Leviathan singing) leave Megastar alive; the wipe to fear is a third Leviathan through the Device, which takes
    WGRS and Megastar together (10 {S}), so the second Megastar stays in hand.

**What you did:** WGRS sang Look at This Family first (took a second WGRS and Meilin Lee – Losing Control); MASH-UP
played Never Too Far Apart free (a third WGRS, Meilin Lee – Ecstatic Fan, Alan-a-Dale); Meilin – Losing Control (3)
found Be King Undisputed; you inked Alan-a-Dale and hard-cast Be King Undisputed (4): The Leviathan, their only
character, was banished. 7 of 7 ink.

**Verdict:** **good play**, and better than the plan's. The plan put Megastar down first (6 of the 6 ready ink) so that
BACKUP SINGERS would return a Powerline, and that would have left 1 ink when the dig found its answer: no Meilin, no
Be King Undisputed, and The Leviathan questing to 9. Digging first with the ink unspent ([SEQ-1](#cite-seq-1)) let the turn take
whatever the dig found, and it found the kill through two more looks: Never Too Far Apart off MASH-UP, then Meilin's
RED PANDA POWER. Inking after the dig picked the least useful card (Alan-a-Dale, with three more Singers in hand).
What it exposes: WGRS exerted to a Roller Bob with Rush (two characters are now in their discard), nothing else of
theirs is in play ([THREAT-1](#cite-threat-1), [SEQ-1](#cite-seq-1), [SEQ-2](#cite-seq-2)).

<a id="turn-17"></a>

### Turn 17: their turn

**What happened:** Max Goof – Rebellious Teen (off-list: 2/2/1, pay 1 to return a song of cost 3 or less) brought Mother
Knows Best back to their hand, and The Torn Corner drew. No ink again (5). Mother Knows Best is now known in hand.

<a id="turn-18"></a>

### Turn 18: your turn 9

![Turn 18, step 96: before Grab Your Bow](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn18-step96-before-grab-your-bow.jpg)
*The board before the decision: [step 96](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=96) in the duels.ink replay viewer.* Megastar is still in hand.

**The plan (written before seeing the turn):**
- **Must happen:** nothing has to die, but Max Goof – Rebellious Teen (2 {S}) is their only character: their free
  singer for the Mother Knows Best known in hand (and Malicious), and a Device base. Grab Your Bow kills him. The
  race has turned: they're at 6 with 1 a turn on board; you're at 0 with WGRS and Meilin – Losing Control dry.
- **Their next turn:** 6 ink with an ink. Known: Mother Knows Best (bounce; free with Max Goof alive, else 3 ink).
  Olaf for 0 plus the Device (1) into a Leviathan (two left of the list's four) wipes up to 10 {S}, or into Phillip
  after Malicious (3, 4 ink in all) kills everything damaged: each needs two or three particular cards, roughly 5–10%.
  Malicious (held 35% / 41%) alone pings everything; To Wither a Flower can follow only if Max Goof sings Malicious
  (4 ink). Roller Bob with Rush (4 {S}; two characters in their discard) kills an exerted WGRS or Meilin. FREE KILLS:
  none.
- **Resources and needs:** 8 ink with an ink. In play: WGRS (dry, Singer 9), Meilin – Losing Control (dry), Guitar.
  Hand: Megastar ×2, WGRS ×2, Meilin Lee – Ecstatic Fan (3, Singer 5, an ink drop on your first song each turn),
  Angel (2), Grab Your Bow ×2. Discard Singers for BACKUP SINGERS: Angel, Powerline – Taking the Stage ×2. Needs
  check: with The Leviathan gone you're the one racing: a wide board of Singers makes Megastar a 3-lore quester, and
  7 a turn from 1 reaches 20 in three questing turns (game turn 24), while they're on 6 with Olafs (−2 each) to come.
  What would stop it is a wipe; spreading the {S} past 10 keeps part of the board through IT'S A MACHINE!.
- **Candidates:**
  - A. Ink a WGRS (the third copy, worth least); Megastar (6) and Angel (2) = 8 of 8; then WGRS sings Grab Your Bow
    (Max Goof dies; BACKUP SINGERS returns a Powerline; MASH-UP plays a song from the top 4 free); Meilin – Losing
    Control quests (1). Exposes WGRS and Meilin exerted to Roller Bob only; 14 {S} on board, so a Leviathan takes 10
    of it. Clocks: you 1, then 7 a turn (Megastar 3 with two other Singers), 20 on game turn 24; they 6 with no board.
  - B. As A, but Meilin – Ecstatic Fan (3) first, so the song gives an ink drop, then Megastar (5 + 1 = 6): no BACKUP
    SINGERS card (Megastar arrives after the song), Angel stays in hand. Same clocks.
  - C. WGRS quests (2) instead of singing; Megastar, Angel. Max Goof lives to sing Mother Knows Best for free and
    MASH-UP digs nothing.
- **Pick:** A. Killing their only singer and digging beats WGRS's 2 lore, and A adds BACKUP SINGERS' card to B's
  board. MASH-UP plays what it finds for free, so committing the ink first costs nothing here (unlike turn 16, where the
  answer needed ink).
- **Must name:**
  - Their sweepers castable next turn: Malicious, Mean, and Scary costs them 3 once Max Goof is dead; To Wither a
    Flower can't follow it without a singer (3 + 4 = 7 > 6); Phillip after Malicious via Olaf and the Device is the
    wipe, about as likely as another Leviathan, and neither can be played around except by holding cards: the second
    Megastar, a WGRS, Meilin – Ecstatic Fan and the returned Powerline stay in hand.

**What you did:** WGRS sang Grab Your Bow first (Max Goof banished); MASH-UP played Della's Moon Lullaby free (drew Red
Moon Ritual); then Megastar (6), a WGRS inked, Angel (2), and Meilin – Losing Control quested (you 1, they 6).

**Verdict:** **inaccuracy** (small), on the order only. Singing **before** playing Megastar is suboptimal because
BACKUP SINGERS returns a Singer only when a song is played with Megastar in play, so the turn gave up a free Powerline
– Taking the Stage from your discard; playing **Megastar first** (6), then singing, is better because MASH-UP plays
whatever song it finds for free, so seeing it first could change little of the ink: the 8 ink went on Megastar and
Angel either way. The rest matched the plan: Max Goof, their free singer for the known Mother Knows Best, dead; a
14-{S} board that a Leviathan can't take whole; both exposed characters (WGRS and Meilin, exerted) reachable only by a
Rush Roller Bob ([CARD-1](#cite-card-1), [SEQ-2](#cite-seq-2)). Confidence: medium; digging first would have mattered if the Lullaby's draw had been a
character worth the ink instead of Angel.

<a id="turn-19"></a>

### Turn 19: their turn

**What happened:** they inked a Device, then Tod (discarded Roller Bob), Max Goof – Karaoke Star (discarded the Mother
Knows Best to draw 2) and Olaf for 0 (your 1 lore to 0). Their discard now holds five songs, so Max Goof quests for
4: their board makes 7 a turn (Max Goof 4, Olaf 2, Tod 1), 20 on game turn 23.

<a id="turn-20"></a>

### Turn 20: your turn 10

![Turn 20, step 113: before Grab Your Bow](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn20-step113-turn-start.jpg)
*The board before the decision: [step 113](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=113) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** their board must lose lore now: at 6 with 7 a turn they reach 20 on game turn 23, a turn before
  your 7 a turn does (game turn 24). Without Max Goof (4) they'd need until game turn 29. Grab Your Bow (up to 2
  with 2 {S} or less) kills Max Goof and Tod together; Red Moon Ritual kills Olaf (2 lore a turn, and the free killer
  of an exerted Angel or Meilin).
- **Their next turn:** 7 ink with an ink, 5 cards. Whatever survives sings for free: Malicious (held 40% / 46%), To
  Wither a Flower (any 4-cost: Olaf), Mother Knows Best if they draw another. With no character of theirs left,
  Malicious costs 3 and To Wither a Flower 4 more (7: possible, killing everything of yours on 3 willpower or less
  that Malicious damaged). Olaf (two left of the list's four, 0 ink) takes 2 lore and, through the Device, becomes a
  Leviathan (two left; up to 10 {S} of yours) or Phillip after Malicious (everything damaged). Roller Bob with Rush
  (4 {S}) kills an exerted 4-willpower or smaller character. FREE KILLS now: Olaf on an exerted Meilin – Losing Control
  or Angel.
- **Resources and needs:** 8 ink, 9 with an ink. In play, all dry: WGRS (Singer 9), Megastar (Singer 9; 3 lore
  now, +1 for each other Singer), Angel (Singer 3), Meilin – Losing Control (cost 3), Guitar (FROM THE HEART: {E}, 1,
  a character gains Singer and +2 to sing). Hand: Grab Your Bow, Red Moon Ritual, Megastar, WGRS, Meilin – Ecstatic
  Fan (SUPER STOKED: an ink drop on your first song), Look at This Family. Red Moon Ritual can be sung together by
  Angel (3) and a Guitar-boosted Meilin – Losing Control (3 + 2 = 5): 8, over its 7, which frees Megastar to quest.
  Needs check: what wins is clearing their board this turn and making a board that reaches 20 before they can
  rebuild: you hold every piece.
- **Candidates:**
  - A. Ink Look at This Family; Meilin – Ecstatic Fan (3) and the second Megastar (6): 9 of 9. WGRS sings Grab Your
    Bow (Max Goof and Tod; SUPER STOKED's drop, both Megastars' BACKUP SINGERS return two Singers, MASH-UP plays a song
    from the top 4); Guitar (the drop's 1) on Meilin – Losing Control, who sings Red Moon Ritual with Angel (Olaf);
    the first Megastar quests for 6 (five other Singers in play, Meilin counting this turn). Their board: empty. It
    exposes WGRS, Angel, Meilin – Losing Control and Megastar, exerted, to a Rush Roller Bob only. Clocks: you 6, then
    about 17 a turn (more with the returned Singers), 20 on game turn 22; they 6 with no board.
  - B. The same kills, but the first Megastar sings Red Moon Ritual and Angel and Meilin quest (2): you 2, then about
    15 a turn, 20 on game turn 24. Saves the Guitar's 1 ink and costs 4 lore and a turn.
  - C. Grab Your Bow only; Olaf lives; Megastar (3), Meilin and Angel quest (5), Megastar and Meilin – Ecstatic Fan
    played. Olaf then kills an exerted Angel or Meilin for free, or quests them to 8; you need until game turn 22–24.
  - D. As A but hold the second Megastar and Meilin – Ecstatic Fan back against a wipe: Megastar quests for 4, you 4,
    20 on game turn 24, with two cards to rebuild.
- **Pick:** A. It clears their board, wins on game turn 22 unless they wipe next turn, and leaves 21 {S} on board, so
  a Leviathan takes only half of it. D's safety costs a whole turn against a deck whose wipes need two or three
  particular cards.
- **Must name:**
  - Free kills: Meilin – Losing Control and Angel are Olaf's free kills if left exerted; A and B kill Olaf first, so
    neither is free any more (only a Rush Roller Bob from hand can reach them). In C, keep Angel home or lose her and
    a lore from each Megastar.
  - Their sweepers castable next turn: with their board empty, Malicious, Mean, and Scary costs 3 and To Wither a
    Flower 4 more: 7 kills Angel, both Meilins and the returned Powerlines; WGRS (4) and the Megastars survive. The full
    wipe is Phillip off the Device after Malicious (Olaf 0 + 1 + 3), which needs three particular cards.

**What you did:** WGRS sang Grab Your Bow (Max Goof and Tod banished); MASH-UP played Be King Undisputed free (Olaf, now
their only character, banished); BACKUP SINGERS returned a Powerline – Taking the Stage, which you played (2); the
second Megastar (6); Meilin – Ecstatic Fan inked; Guitar on Meilin – Losing Control, who sang Look at This Family with
Angel (Gazelle and Meilin – Ecstatic Fan to hand; the second BACKUP SINGERS returned the other Powerline); Megastar
quested for 6. You 6, they 6, their board empty.

**Verdict:** **good play**, better than the plan's. The plan's line, the same up to the song, spent Red Moon Ritual on
Olaf; once MASH-UP turned up Be King Undisputed with Olaf alone on their board, you let it do Olaf's job, kept Red Moon
Ritual for their next threat, and turned the Angel + Meilin Sing Together into Look at This Family's two characters
instead. Megastar's 6-lore quest came as planned. It exposes WGRS, Angel, Meilin and Megastar (exerted) only to a Rush
Roller Bob, and leaves 25 {S} on board, more than a Leviathan can take ([TEMPO-2](#cite-tempo-2), [SEQ-1](#cite-seq-1), [POS-1](#cite-pos-1)).

<a id="turn-21"></a>

### Turn 21: their turn

**What happened:** the wipe the turn-20 plan named as its risk. Malicious (3) put a counter on each of your six
characters, Olaf for 0 took 2 lore (6 → 4), the Device turned him into Prince Phillip, whose SWIFT AND SURE banished
all six, and a second Olaf took 2 more (4 → 2). The Torn Corners drew twice. All four Olafs are now seen.

<a id="turn-22"></a>

### Turn 22: your turn 11

![Turn 22, step 140: before Gazelle](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn22-step140-turn-start.jpg)
*The board before the decision: [step 140](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=140) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** Prince Phillip (6/6/3, Evasive) and Olaf (4/4/2) quest for 5 a turn: from 6 they reach 20 on game
  turn 27. Phillip is the one to kill: 3 lore, and Evasive, so none of your characters can ever challenge him; only Red
  Moon Ritual (two in hand) or a Be King Undisputed (none left in the deck) reaches him. Olaf, without Phillip, takes
  them to game turn 35, and a 6-{S} character can challenge him later.
- **Their next turn:** 7 ink with an ink, 4 cards plus a draw and two Torn Corner draws. Phillip and Olaf are free
  singers for Malicious (held 26% / 32%), Mother Knows Best and To Wither a Flower (26% / 32%). The Device can turn
  Olaf (9) into a Leviathan (two left; IT'S A MACHINE! needs a second card in their discard, any song) or into Phillip
  again after Malicious (one Phillip left of the list's three). No Olafs remain to take your lore. FREE KILLS: none
  (anything you play is ready).
- **Resources and needs:** 9 ink, 10 with an ink. Board: Guitar only. Hand: Red Moon Ritual ×2 (7 each, or sung),
  WGRS (6), Gazelle (5, Singer 7, uninkable; CROWD FAVORITE puts a song from your discard on top of your deck), Meilin
  – Ecstatic Fan (3, Singer 5), Powerline – Taking the Stage (2). No singer in play, so a Red Moon Ritual this turn costs
  7. Next turn Meilin – Ecstatic Fan with Guitar's +2 counts as 7 and sings the second one alone. Needs check: you're
  at 2 against 6, with an empty board against two questers; the way back is to take their lore engine away now and
  rebuild with the second Red Moon Ritual and WGRS's digs in hand.
- **Candidates:**
  - A. Ink Powerline – Taking the Stage; Red Moon Ritual hard-cast on Phillip (7), Meilin – Ecstatic Fan (3): 10 of
    10. Exposes only Meilin (ready) to Malicious and To Wither a Flower, or a Device Leviathan or Phillip. Clocks: you
    2, nothing questing yet; they 6 + 2 a turn (Olaf), 20 on game turn 35.
  - B. Ink WGRS; Gazelle (5), Meilin – Ecstatic Fan (3) and Powerline (2): 10 of 10, and next turn Gazelle and a Guitar-boosted Meilin sing both Red Moon Rituals. Exposes three bodies for
    a turn to Malicious + To Wither a Flower and the Device lines; they quest 5 first (11). Clocks: they reach 20 on
    game turn 27 if neither dies.
  - C. Ink Powerline; WGRS (6) and Meilin (3): next turn WGRS sings Red Moon Ritual with a MASH-UP dig. Same exposure
    as B for two bodies, and Phillip quests once more (11).
- **Pick:** A. Phillip's 3 lore a turn is the clock, nothing you play can challenge him, and killing him now costs only
  ink: the second Red Moon Ritual still answers their next threat, sung by Meilin with the Guitar.
- **Must name:**
  - Their sweepers castable next turn: Malicious, Mean, and Scary (sung free by Olaf or Phillip) with To Wither a
    Flower (4) kills a lone Meilin; so does Phillip off the Device after Malicious. A commits one body to that wipe
    risk; B and C commit two or three.

**What you did:** Gazelle (5), putting Be King Undisputed from your discard on top of your deck (CROWD FAVORITE), and
Meilin – Ecstatic Fan (3). No ink; 1 ink unspent. Red Moon Ritual ×2, WGRS and Powerline kept.

**Verdict:** **inaccuracy.** Your line sets up a strong turn 24: Gazelle (Singer 7) sings Red Moon Ritual and Meilin
(Singer 5) the stacked Be King Undisputed, both for free, killing Phillip and Olaf with all 10 ink left for WGRS and
more. But developing **Gazelle and Meilin** and leaving both questers alive is suboptimal because Phillip quests once
more (6 → 11 instead of 8) and the two bodies (8 ink, 6 {S}) sit in front of their Device: if their 7 cards next turn
(hand, draw and two Torn Corners) find one of the two Leviathans left, about 43% for the list's copies (`odds.py
seen`), Phillip or Olaf goes through the Device and IT'S A MACHINE! takes both, leaving a 10/10 Leviathan and the other
quester; Malicious sung free plus To Wither a Flower also kills Meilin. Hard-casting **Red Moon Ritual on Phillip now**
(7) with Meilin (3), inking Powerline (10 of 10), is better because it removes the 3-lore Evasive quester that none of
your characters can ever challenge, before it scores again, and exposes only Meilin (ready) to the same wipes; next turn
Meilin with the Guitar's +2 sings the second Red Moon Ritual on Olaf for 1 ink, beside WGRS. Your line ends turn 24
about a body and a Red Moon Ritual ahead when no wipe comes; the plan's is 3 lore better and far less exposed when one
does ([THREAT-1](#cite-threat-1), [POS-1](#cite-pos-1), [TEMPO-4](#cite-tempo-4)). Not inking also cost an ink for nothing in particular, with two inkable cards in hand
([INK-3](#cite-ink-3)). Confidence: medium; it turns on the Leviathan odds, which are for the list's four copies.

<a id="turn-23"></a>

### Turn 23: their turn

**What happened:** no wipe: two cantrips (Inner Strength on your Meilin, Improvise on Olaf), Rivera Family Photo for a
lore (6 → 7), Phillip and Olaf quested (12), Strike a Good Match, a Strike inked, The Torn Corner drew. Gazelle and
Meilin survived; Be King Undisputed is your next draw.

<a id="turn-24"></a>

### Turn 24: your turn 12

![Turn 24, step 159: before Red Moon Ritual](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn24-step159-turn-start.jpg)
*The board before the decision: [step 159](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=159) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** both questers must die: at 12 with Phillip (3), Olaf (2) and the Photo (1) they reach 20 next
  turn but one (game turn 27), and even one of them left makes it game turn 29–31 against your 2.
- **Their next turn:** 8 ink with an ink. With their board empty, nothing of theirs can challenge except a Rush
  Roller Bob; Malicious (3, no free singer left) plus To Wither a Flower (4) is 7 of their 8, which kills Meilin –
  Ecstatic Fan and a Powerline – Taking the Stage and leaves WGRS on 1 and Gazelle on 5. Phillip off the Device needs
  a 7-cost character of theirs in play to banish, and a Leviathan an 8-cost: neither is there. The Photo adds 1 a turn.
- **Resources and needs:** 9 ink, 10 with an ink, plus SUPER STOKED's drop on your first song. Gazelle (Singer 7)
  and Meilin – Ecstatic Fan (Singer 5) are dry. Hand: Red Moon Ritual ×2, Be King Undisputed (drawn), WGRS, Powerline
  – Taking the Stage. Gazelle sings Red Moon Ritual on Phillip; then Olaf is their only character, so Be King
  Undisputed sung by Meilin kills him, and the second Red Moon Ritual stays for whatever comes next. Needs check: with
  their board empty at 12, you need 18 with a board of about 5 a turn (four questing turns, game turn 32), against the
  Photo's 1 a turn and whatever they rebuild; Red Moon Ritual, WGRS's MASH-UP and Gazelle's 8 willpower are what keep
  it going.
- **Candidates:**
  - A. Gazelle sings Red Moon Ritual (Phillip; a drop), Meilin sings Be King Undisputed (Olaf), WGRS (6) and Powerline
    (2): 8 of 10 (9 ink and the drop), nothing inked (both inkable cards are bodies). It exposes Gazelle and Meilin,
    exerted, to a Rush Roller Bob only; the rest are ready. Clocks: you 2, then 5 a turn, 20 on game turn 32; they 12,
    1 a turn from the Photo.
  - B. Gazelle sings Red Moon Ritual on Phillip, Meilin with the Guitar's +2 sings the second on Olaf (1 ink), WGRS and
    Powerline (8): 9 of 10, keeping Be King Undisputed, which is weaker later (they choose which character dies). The
    same exposure and clocks.
  - C. Kill only Phillip and quest Meilin (1): Olaf kills the exerted Meilin for free or quests them to 15 with the
    Photo; you 3. Their clock: game turn 29.
- **Pick:** A. Both questers die, and the card kept is the Red Moon Ritual, which picks its target.
- **Must name:**
  - Free kills: Gazelle (Phillip and Olaf together) and Meilin (Olaf alone) are free kills if left exerted; in A and B
    both of theirs die first, so nothing of theirs is left to challenge, Roller Bob with Rush aside. In C, Meilin is
    Olaf's free kill.
  - Their sweepers castable next turn: Malicious, Mean, and Scary (3) plus To Wither a Flower (4), 7 of their 8 ink,
    kills Meilin and the Powerline; WGRS lives on 1 and Gazelle on 5. Phillip's wipe needs a 7-cost of theirs in play
    to go through the Device, so it can't come next turn.

**What you did:** Gazelle sang Red Moon Ritual on Phillip (ink drop), Powerline – Taking the Stage (2) and WGRS (6),
then Meilin sang Be King Undisputed and Olaf went. No ink; 2 ink unspent. Their board is empty at 12; you're at 2.

**Verdict:** **good play**, the plan's line ([THREAT-1](#cite-threat-1), [CARD-1](#cite-card-1)). Not inking kept both bodies in play, the right call
with only bodies to ink.

<a id="turn-25"></a>

### Turn 25: their turn

**What happened:** Roller Bob with Rush (two Olafs from their discard to the bottom of their deck) didn't challenge;
the second Mother Knows Best bounced WGRS; The Torn Corner drew; the Photo made 13. Their only character is Roller
Bob (4/3/1).

<a id="turn-26"></a>

### Turn 26: your turn 13

![Turn 26, step 177: the turn's start](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn26-step177-turn-start.jpg)
*The board before the decision: [step 177](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=177) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** nothing has to die now: Roller Bob is 1 lore, and with the Photo they make 2 a turn, 20 on game turn
  33. The thing to keep is the last Red Moon Ritual: your deck has no Be King Undisputed or Red Moon Ritual left, only
  Grab Your Bow, Raging Storm and Ernesto (Singers only), so it's the only answer to a Leviathan (two may be left) or
  Phillip (one) or a 4-lore Max Goof. Roller Bob can be handled in combat once he's exerted (3 willpower).
- **Their next turn:** 9 ink with an ink. Roller Bob is a free singer of Malicious (held 26% / 34%) and Mother Knows
  Best (both seen in their discard; another possible). Malicious sung free, then Phillip hard-cast (9), banishes every
  damaged character of yours: both cards needed, about 5%. Malicious + To Wither a Flower (4) kills Meilin and the
  Powerlines – Taking the Stage, leaves WGRS on 1 and Gazelle on 5. The Device turns Roller Bob into a 5-cost at most.
  Roller Bob challenging an exerted Meilin or Powerline kills it but dies to the 3 back: no free kills.
- **Resources and needs:** 10 ink (9 and the drop), 11 with an ink. In play, all dry: Gazelle (Singer 7), Meilin –
  Ecstatic Fan, Powerline – Taking the Stage, Guitar. Hand: Red Moon Ritual, WGRS, a second Powerline – Taking the
  Stage. WGRS can Shift (4) onto the dry Powerline and act now, or be hard-cast (6) next to it. Needs check: at 2
  against 13, a board of about 6 a turn reaches 20 on game turn 32, a turn before their 2 a turn does: it wins only if
  the board survives and they add little, so the Red Moon Ritual and Gazelle's 8 willpower matter more than any one
  lore.
- **Candidates:**
  - A. Quest Gazelle, Meilin and Powerline (3); WGRS hard-cast (6) and the second Powerline (2): 6 + 2 = 8 of 10 ink. Exposes
    Gazelle (safe from Roller Bob), Meilin and a Powerline exerted (Roller Bob trades with either). Clocks: you 5, then
    6 a turn, 20 on game turn 32; they 13, 2 a turn, 20 on game turn 33.
  - B. WGRS Shifts onto the dry Powerline (4) and quests with the others (1 + 1 + 2 = 4); the second Powerline (2):
    4 + 2 = 6 of 10 ink. You 6, then 5 a turn: also game turn 32, with one body fewer (the Powerline is under WGRS). The same
    exposure, plus WGRS exerted (Roller Bob trades with it).
  - C. Shifted WGRS sings Red Moon Ritual on Roller Bob (MASH-UP digs 4 for a free song); Gazelle and Meilin quest
    (2): 4 of 10 ink, 6 spare. Their clock drops to the Photo alone, but your last answer goes on a 1-lore 3-drop ([THREAT-4](#cite-threat-4)).
- **Pick:** A. The same turn to 20 as B with an extra body, and C spends the card that answers their next big threat.
- **Must name:**
  - Their sweepers castable next turn: Malicious, Mean, and Scary sung free by Roller Bob, then To Wither a Flower (4)
    kills Meilin and both Powerlines – Taking the Stage; Prince Phillip hard-cast (9) after Malicious wipes everything
    damaged. A puts five bodies in front of that; holding the second Powerline back would keep one for the rebuild at a
    lore a turn.

**What you did:** the second Powerline (2), WGRS hard-cast (6), and Gazelle, Meilin and the first Powerline quested
(5). Red Moon Ritual kept.

**Verdict:** **good play**, the plan's line ([POS-2](#cite-pos-2), [THREAT-4](#cite-threat-4)).

<a id="turn-27"></a>

### Turn 27: their turn

**What happened:** Improvise on Roller Bob, two Torn Corner draws, a Photo inked, Strange Things on WGRS and Gazelle
(they can't quest until the start of their next turn), Piercing Attack killed a Powerline, and Roller Bob (5 {S}
with Improvise) challenged the exerted Meilin – Ecstatic Fan: both died. They're at 13 with no characters.

<a id="turn-28"></a>

### Turn 28: your turn 14

![Turn 28, step 194: the turn's start](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn28-step194-turn-start.jpg)
*The board before the decision: [step 194](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=194) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** nothing to kill (their board is items only). Strange Things stops WGRS and Gazelle questing this
  turn (the brief's options still list their quests; the card's text and the board's "cannot_quest" say otherwise), so
  only Powerline – Taking the Stage can quest.
- **Their next turn:** 10 ink with an ink, 4 cards plus a draw and two Torn Corner draws, 14 in their deck. No
  characters, so no free singers: Malicious (3) + To Wither a Flower (4) is 7 of 10 and kills Meilin and the Powerline,
  leaving WGRS on 1 and Gazelle on 5. Phillip after Malicious costs 12 without a singer, and the Device needs a
  character of theirs to banish, so no wipe of that kind. A hard-cast Leviathan (10) has no IT'S A MACHINE! unless two
  cards already went to their discard, which their 10 ink can't also pay for. Roller Bob with Rush (4 {S}) trades with
  an exerted Powerline. FREE KILLS: none.
- **Resources and needs:** 10 ink (9 and the drop), 11 with an ink. Hand: Red Moon Ritual, Meilin – Ecstatic Fan (the
  only inkable card). WGRS can sing but has no song worth singing (Red Moon Ritual would have to banish one of yours),
  so MASH-UP waits. Needs check: you're at 5 against 13 with their board empty; your board makes 5 a turn from next
  turn with Meilin, 20 on game turn 34, and the Red Moon Ritual is the answer to their next big threat (a Leviathan or
  Phillip).
- **Candidates:**
  - A. The Powerline quests (1); Meilin – Ecstatic Fan (3 of 10 ink). Exposes the exerted Powerline to a Rush Roller
    Bob (a trade) and Meilin to Malicious + To Wither a Flower. Clocks: you 6, then 5 a turn, 20 on game turn 34;
    they 13, 1 a turn from the Photo.
  - B. The Powerline quests; Meilin held (0 of 10 ink): she can't die to their sweep, but next turn's clock is 4 a
    turn (game turn 36) and Red Moon Ritual's Sing Together without Gazelle or WGRS needs her.
  - C. Ink Meilin (11 ink, nothing to spend it on): no.
- **Pick:** A. Their sweep needs two cards and kills a 3-cost either way; Meilin's lore and her Singer 5 for Red Moon
  Ritual are worth more on the board.
- **Must name:**
  - Their sweepers castable next turn: Malicious, Mean, and Scary and To Wither a Flower (7 of their 10 ink) kill
    Meilin and the Powerline; Prince Phillip needs a singer or the Device and a character of theirs, neither in play, so
    his wipe can't come next turn.

**What you did:** Meilin – Ecstatic Fan (3) and the Powerline quested (6).

**Verdict:** **good play**, the plan's line.

<a id="turn-29"></a>

### Turn 29: their turn

**What happened:** two Torn Corner draws, then two Max Goof – Karaoke Stars (each discarding a song to draw 2), Tod
inked, the Photo's lore (14). With the songs in their discard each Max Goof quests for 4: 14 + 8 next turn is 22.
Their deck is down to 7.

<a id="turn-30"></a>

### Turn 30: your turn 15

![Turn 30, step 214: before singing Never Too Far Apart](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn30-step214-before-never-too-far-apart.jpg)
*The board before the decision: [step 214](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=214) in the duels.ink replay viewer.* Meilin – Losing Control has just taken Never Too Far Apart; Gazelle, Meilin – Ecstatic Fan and WGRS are all dry.

**The plan (written before seeing the turn):**
- **Must happen:** **both** Max Goofs must die this turn. With both questing they win next turn (14 + 8). With one
  they reach 19 (4 + the Photo's 1), and the Photo's 1 the turn after makes 20 on game turn 33 whatever happens to
  their characters; you can't reach 20 by game turn 32 from 6 (5 a turn). With neither, they're at 15 and the race is
  yours to make. Both are drying, so neither can be challenged now.
- **Their next turn:** 11 ink with an ink, 6 cards and a draw, 7 in their deck. A surviving Max Goof sings Malicious
  for free (held 46% / 54%), and with Phillip hard-cast (9; held 46% / 54%) that wipes everything damaged; To Wither a
  Flower (73% / 81%) after Malicious kills the Powerline, Meilin and leaves WGRS on 1. Lyle (held 95%) takes 1 lore from
  you with two cards into their discard. FREE KILLS: none.
- **Resources and needs:** 10 ink (9 and the drop), 11 with an ink. All four characters dry: WGRS (Singer 9, MASH-UP),
  Gazelle (Singer 7), Meilin – Ecstatic Fan (Singer 5), Powerline – Taking the Stage. Hand: Red Moon Ritual (kills
  one Max Goof), Guitar (2, draws a card). Needs check: what you hold kills one Max Goof, which loses on game turn 33.
  The second kill has to come from the deck this turn: Grab Your Bow (one left; kills both Max Goofs, 2 {S} or less)
  or Raging Storm (one; kills everything, 8 ink). Guitar's draw sees one card (about 9% for either), and WGRS singing
  Red Moon Ritual triggers MASH-UP, which plays a song from the top 4 free: Grab Your Bow, about 19% in those 4 (`odds.py
  seen`); a Storm seen there goes to the bottom, since MASH-UP plays only songs. Della's Lullaby, Akood or This Growing
  Pressure found by MASH-UP draw one more.
- **Candidates:**
  - A. Guitar first (2 of 10 ink): if it draws Grab Your Bow, Meilin sings it on both Max Goofs and Red Moon Ritual is
    kept; if Raging Storm, everyone quests first (5) and then Storm (8, 10 of 10 ink) clears both boards. Otherwise
    WGRS sings Red Moon Ritual on one Max Goof, and MASH-UP may play Grab Your Bow on the other. Whoever didn't sing
    quests. Exposes the questers and singers, exerted, to Max Goof Chart Topper or a Rush Roller Bob. Clocks: with both
    Max Goofs dead, you about 9, they 14 + 1 a turn; with one, they reach 20 on game turn 33.
  - B. Gazelle sings Red Moon Ritual and WGRS quests (2): you 10, one Max Goof dead, no MASH-UP dig: loses on game turn
    33 unless they stumble.
  - C. Everyone quests (5) and Red Moon Ritual is hard-cast (7) on one Max Goof: you 11, the same loss on game turn 33.
- **Pick:** A. Only the dig can make the second kill, and every look comes before anything is committed: Guitar's draw,
  then MASH-UP.
- **Must name:**
  - Dig: Guitar's draw first, then MASH-UP off Red Moon Ritual; branch on Grab Your Bow (sing it with Meilin on both
    Max Goofs) and Raging Storm (quest first, then Storm for 8); with neither found, the game is likely lost on game turn
    33.
  - Their sweepers castable next turn: a surviving Max Goof sings Malicious, Mean, and Scary for free, which To Wither a
    Flower or a hard-cast Prince Phillip turns into a wipe; with both dead, Malicious costs them 3.

**What you did:** Guitar (drew the other Guitar), Guitar (drew Meilin Lee – Losing Control), Meilin (3) took Never Too
Far Apart; WGRS sang it (the second Gazelle and Ernesto to hand; SUPER STOKED's drop), and MASH-UP played a second Never
Too Far Apart free (Megastar and a Powerline); Gazelle sang Red Moon Ritual on one Max Goof; Megastar inked; the second
Gazelle (5, with both drops) put Grab Your Bow from your discard on top of your deck; the Powerline and Meilin – Ecstatic
Fan quested (8). One Max Goof is left: they're at 14 with 5 a turn (Max Goof and the Photo).

**Verdict:** **mistake**, on who sang Never Too Far Apart; the digging that found it followed the plan's order (Guitars
first) and went further than the plan saw (the second Guitar, then Meilin). Once Never Too Far Apart was in hand, singing it with **WGRS** is suboptimal
because it spent MASH-UP on a dig for more Singers, when MASH-UP was the one way left to play a second removal song this
turn. Singing it **together with Gazelle and Meilin – Ecstatic Fan** (Singer 7 + 5 = 12, over its 9; [Singer
counts toward Sing Together totals](#cite-kb-rules-rulings-singer-counts-toward-sing-together-totals)) is better because it keeps WGRS for Red Moon Ritual: if Never Too Far Apart finds
the last Gazelle (about 45% in its 9 cards, `odds.py seen`), she costs 5, her CROWD FAVORITE puts Grab Your Bow (or a
Red Moon Ritual) from your discard on top of your deck, and WGRS singing Red Moon Ritual on one Max Goof then reveals it
with MASH-UP and plays it free on the other. The ink fits exactly: Guitars 2 + 2, Meilin 3, Gazelle 5 = 12, your 9
ink plus an inked card and two drops. If it misses Gazelle, MASH-UP still looks at 4 fresh cards for the deck's own Grab
Your Bow, as it did in your line; the cost is Meilin's quest (1 lore) and the second Never Too Far Apart's two Singers.
What it exposes is the same: exerted singers in front of a board with no characters after the kills, Roller Bob with
Rush aside. With one Max Goof alive they reach 19 next turn and the Photo makes 20 the turn after, which your 8 can't
outrun ([QC-5](#cite-qc-5), [SEQ-1](#cite-seq-1), [SEQ-2](#cite-seq-2)). Confidence: medium. The line needs three cards to come together mid-turn and it's hard to
see; the plan didn't see it either (it had only the Guitar draw and one MASH-UP).

<a id="turn-31"></a>

### Turn 31: their turn

**What happened:** two Torn Corner draws, then the surviving Max Goof sang Malicious and a hard-cast Prince Phillip (9)
banished all six of your characters. Max Goof sang instead of questing, so they're still at 14, with Phillip (3) and
Max Goof (4) to quest next turn and the Photo (1). Their deck is at 4.

<a id="turn-32"></a>

### Turn 32: your turn 16

![Turn 32, step 237: before FROM THE HEART on Phillip](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn32-step237-before-guitar.jpg)
*The board before the decision: [step 237](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=237) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** they reach 22 next turn (Max Goof 4, Phillip 3, Photo 1 from 14). Killing Max Goof (Grab Your Bow,
  drawn from the top where Gazelle put it) holds them to 18; Phillip, Evasive, has no answer in your hand, and your
  deck's only one is Raging Storm (1 of 14). Even with both gone, the Photo's 1 a turn takes 18 to 20 on game turn 37,
  before their deck (4 cards, one draw a turn) runs out at the end of game turn 39, and you're at 8 with no board.
- **Their next turn:** 12 ink with an ink. Phillip and Max Goof sing To Wither a Flower (held 87% / 93%), Malicious
  or Mother Knows Best for free; Lyle (held 100%) drains 1. FREE KILLS: none (nothing of yours will be exerted).
- **Resources and needs:** 10 ink, 11 with an ink; no characters, three Guitars. Hand: Grab Your Bow (5, uninkable),
  Ernesto (6), Powerline – Taking the Stage (2). Needs check: nothing you hold or can draw in time wins. You'd need 12
  lore by game turn 36 from an empty board, and to kill Phillip and stop the Photo, which nothing in your deck touches.
  **Unwinnable from here** ([principle 2](#cite-principle-2)); the only hope is a misplay of theirs.
- **Candidates:**
  - A. Grab Your Bow on Max Goof (5) and Ernesto (6), inking the Powerline: 11 of 11 ink. Exposes nothing exerted
    (Ernesto is ready). Clocks: you 8, Ernesto 1 a turn; they 18 next turn, 20 on game turn 35.
  - B. Grab Your Bow (5) and the Powerline (2), inking Ernesto: 7 of 11 ink. Same clocks, a smaller body.
- **Pick:** A, as the line that leaves them the most to do; it doesn't change the result.
- **Must name:**
  - Their sweepers castable next turn: To Wither a Flower needs damage first; Malicious, Mean, and Scary sung by Phillip
    then To Wither a Flower kills nothing that Ernesto's 5 willpower doesn't survive, and no wipe matters with the
    race already lost.

**What you did:** Guitar's FROM THE HEART on **their** Prince Phillip (he gained Singer), then Ernesto (6), whose
WHATEVER IT TAKES banished Phillip as a character with Singer. Grab Your Bow kept; no ink; 3 ink unspent.

**Verdict:** **unwinnable** ([principle 2](#cite-principle-2)), with a **good find** worth recording. The plan said Phillip had no answer in
hand; Ancestral Guitar's FROM THE HEART chooses any character, so it turns an opposing character into a target for
Ernesto: a 7-ink kill of an Evasive 9-cost that nothing else in your deck reaches. It doesn't change the result: killing
both Phillip and Max Goof took 1 + 6 + 5 = 12 ink, one more than your 11 with an ink, and with either one alive their
Photo takes them to 20 by game turn 35 (19 next turn after Max Goof and the Photo, as here; or 18 and then Phillip).
Phillip over Max Goof was the better pick: Max Goof can still be challenged or hit by Grab Your Bow next turn, Phillip
never could.

<a id="turn-33"></a>

### Turn 33: their turn

**What happened:** Max Goof quested (18); a third Max Goof and a fourth Phillip (hard-cast, nothing of yours damaged)
came down. They're at 18 with 11 a turn on board and the Photo; their deck is at 3.

<a id="turn-34"></a>

### Turn 34: your turn 17

![Turn 34, step 249: the turn's start](screenshots/2026-11-29_01a22770-e6fb_vs-ink-planet-gui-jacques/turn34-step249-turn-start.jpg)
*The board before the decision: [step 249](https://duels.ink/replay/01a22770-e6fe-7df7-9f5d-90a468260fee?step=249) in the duels.ink replay viewer.*

**The plan (written before seeing the turn):**
- **Must happen:** they need 2 lore, and have Max Goof ×2 (4 each), Phillip (3) and the Photo (1). Stopping all four
  sources is impossible: Grab Your Bow sung by Ernesto kills both Max Goofs, Phillip has no answer left (Ernesto's
  WHATEVER IT TAKES was spent on his play), and nothing touches the Photo.
- **Their next turn:** they win with any quest or the Photo. Their sweepers (To Wither a Flower, held 86% / 95%) don't
  matter.
- **Resources and needs:** 10 ink, 11 with an ink; Ernesto dry (Singer 8; or challenge the exerted Max Goof, 6 into 3,
  for 1 back). Hand: Grab Your Bow, Della's Moon Lullaby, Powerline – Taking the Stage. Needs check: 12 lore this turn
  is out of reach (Ernesto's 1 is your board), so the game is **unwinnable** ([principle 2](#cite-principle-2)).
- **Candidates:**
  - A. Ernesto sings Grab Your Bow on both Max Goofs; Lullaby (2) to dig; Powerline (2): 4 of 10 ink. Leaves Phillip
    and the Photo: they reach 20 next turn either way. It exposes Ernesto, exerted, to Phillip's challenge, which
    doesn't matter. Clocks: you 8; they 18, 20 next turn.
  - B. Concede: the same result.
- **Pick:** A, playing to their misplay; nothing changes the result.
- **Must name:**
  - Dig: Lullaby's draw (Raging Storm 8% of the 13 cards) could clear their board but not the Photo's lore; nothing the
    dig finds wins.
  - Their sweepers castable next turn: To Wither a Flower and any wipe are beside the point: their lore finishes it.

**What you did:** Lullaby (−2 {S} on Phillip, drew Akood), Akood (drew the second Grab Your Bow), Ernesto sang Grab Your
Bow on both Max Goofs, and Powerline – Taking the Stage for 0.

**Verdict:** **unwinnable**: the plan's line; Phillip and the Photo were out of reach.

## Lessons
1. **Save MASH-UP for the song that comes after a stack** ([30](#turn-30)). WGRS's MASH-UP plays a song from the top
   of your deck for free, and Gazelle's CROWD FAVORITE puts a song from your discard there. When a dig might find a
   Gazelle, let the other singers sing the dig ([Sing Together counts Singer](#cite-kb-rules-rulings-singer-counts-toward-sing-together-totals)) and keep WGRS for the song
   played after Gazelle lands: MASH-UP then plays whichever removal song she stacked.
2. **Dig before you spend the ink** ([16](#turn-16)). Your line beat the plan's: the chain of free looks (Look at This
   Family, MASH-UP into Never Too Far Apart, Meilin's RED PANDA POWER) found a Be King Undisputed that needed 4 ink the
   plan had already spent on Megastar ([SEQ-1](#cite-seq-1)).
3. **Ancestral Guitar makes Ernesto removal** ([32](#turn-32)). FROM THE HEART's "chosen character" can be an opposing
   one ([CR 6.1.3.1](#cite-cr-6-1-3-1)), so it gives their best character Singer for Ernesto's WHATEVER IT TAKES: a 7-ink answer to an
   Evasive Phillip.
4. **Against Ruby R.E.D., count every Phillip and every Photo** ([20](#turn-20), [22](#turn-22), [30](#turn-30)).
   Phillip after Malicious wiped your board twice, once off the Device (Olaf for 0) and once hard-cast after a free
   Malicious; and once the Photos have 10 cards in the discard their lore can't be stopped by a singers deck with no
   item removal ([the pair notes](#cite-kb-meta-archetypes-emerald-ruby-unnamed-1-btd-wakizashi-and-perroquetnoir) say as much). So their lore total, not their board, sets the last turn
   you can stabilise.

## Proposed knowledge-base updates (applied after discussion)
- **Cards** (a new card note on World's Greatest Rock Star, or a section in the Amber/Ruby notes):
  MASH-UP plays a song from the top 4 free, once per turn per WGRS; CROWD FAVORITE (Gazelle) stacks a song from the
  discard for it; keep MASH-UP for after the stack. Ancestral Guitar's FROM THE HEART can choose an opposing character,
  which turns Ernesto's WHATEVER IT TAKES into removal. Source: 01a22770-e6fb turns 30 and 32.
- **Rules** (a new ruling): "Chosen character" with no "of yours" or "opposing" can be either player's
  ([CR 6.1.3](#cite-cr-6-1-3), 6.1.3.1): Ancestral Guitar's FROM THE HEART on an opposing character, then Ernesto. A triggered ability
  like MASH-UP resolves from the bag after the song that triggered it and before your next turn action ([CR 4.1.2](#cite-cr-4-1-2),
  7.7.4), so a card the song's own effect finds can't be played in between.
- **Meta** (Emerald/Ruby notes, below the end marker): INK Planet Gui Jacques's Ruby R.E.D. (01a22770-e6fb):
  Piercing Attack ×2, Mother Knows Best ×2 (bounced WGRS twice), Roller Bob ×3, Max Goof – Rebellious Teen (returns a
  song), all four Phillips and Max Goof – Karaoke Star; no Lyle, Lyle's 100% hold figure notwithstanding. The Leviathan
  came on game turn 11 (Olaf for 1, the Device); Phillip after Malicious wiped six characters on game turns 21 (Device)
  and 31 (hard-cast after Max Goof sang Malicious). Two 4-lore Max Goofs and the Photo took them from 14 to 21 in three
  turns.
- **Meta** (Amber/Ruby notes): GreenJayPacker's singers list as a reviewed deck: Meilin Lee ×8, Powerline – Taking the
  Stage ×4, World's Greatest Rock Star ×4, Megastar ×3, Gazelle ×2, Ernesto ×3, Akood ×4, Ancestral Guitar ×4; removal
  songs Grab Your Bow ×3, Be King Undisputed ×2, Red Moon Ritual ×3, one Raging Storm; digs Look at This Family ×4,
  Never Too Far Apart ×3.
- **Strategy:** none new; turn 30 is a card interaction, not a principle.

## Hindsight
Doesn't change the verdicts above.
- **Turn 30:** Never Too Far Apart did find the last Gazelle, so the line in the verdict would have killed both Max
  Goofs that turn, leaving them at 14 with only the Photo and you at 7 with six characters.
- **Turn 32:** killing both Phillip and Max Goof needed 12 ink; you had 10 ready and 11 with an ink. The inks skipped on
  turns 10 and 22 would have made it 12 (judged at the time as close calls; it mattered here).
- **Turn 22:** no Leviathan came on turn 23, so Gazelle and Meilin survived and the turn-24 kills worked as you
  planned. Phillip's extra quest (6 → 12 with Olaf and the Photo) was what turn 22 cost.
- **Turn 20:** the Phillip-after-Malicious wipe the plan put at about 5% (three particular cards) came, on turn 21.

## The coach's errors
Found during the blind pass; the preventions are proposals.

| When | Error | How it was caught | How it won't happen again |
|---|---|---|---|
| Turn 16 | The plan spent 6 ink on Megastar before the turn's free digs (Look at This Family, MASH-UP, Meilin), so it couldn't have cast the Be King Undisputed they found. | Your line beat it. | Proposed: the brief's WHAT THIS TURN'S DIG CAN FIND didn't print this turn (it seems to charge a dig's printed cost, though WGRS sang Look at This Family for free), and Be King Undisputed carries no removal tag. Count sung digs as free and tag "each opponent chooses and banishes" as removal, so the dig item reaches THE PLAN MUST NAME. |
| Turn 30 | The plan saw only Guitar's draw and one MASH-UP, and missed that a Gazelle found mid-turn could stack a removal song for MASH-UP. | Re-reading the turn after the verdict. | Proposed: when MASH-UP (or another play-from-the-top effect) and a stack effect (CROWD FAVORITE) are both reachable, the brief names the order: stack first, then the trigger. |
| Turn 32 | The plan said Phillip had no answer in hand; FROM THE HEART can choose an opposing character for Ernesto. | Your line. | Proposed: a card note on Ancestral Guitar + Ernesto, which the brief's knowledge-base notes then print whenever both are in view. |
| Turn 8 | The plan didn't list Ariel's Boost (she wasn't in play when the brief's options were built). | Your line. | None needed: the verdict judged it, and the brief lists Boost once Ariel is in play. |

## Open questions
- Turn 4: did you hold Horseman for Prince Phillip on purpose, rather than ink it and play Guitar?
- Turn 10 and turn 22: were the skipped inks deliberate (keeping cards in a deck that sings its songs)?
- Turn 22: did you weigh hard-casting Red Moon Ritual on Phillip that turn against setting up the free double kill?
- Turn 30: did you see the Sing Together line for Never Too Far Apart (Gazelle and Meilin), keeping MASH-UP for after
  a stacked Grab Your Bow?

## Citations
Copies of the coach's knowledge base cited above, as they stood when they were cited (the private repository's commit and date are given with each). They don't change when the knowledge base does.

<!-- Filled in by `python3 tools/cite.py <this file>`: every principle ID, H-n, "principle N" and CR rule above
becomes a link to an entry here. Add a file or one of its sections with `--file PATH --section TEXT`, and link to
the anchor it prints. Never link into the private repository. -->

<a id="cite-kb-meta-archetypes-emerald-ruby-greenjaypacker-s-games-of-18-nov-2026"></a>**emerald-ruby.md, GreenJayPacker's games of 18 Nov 2026**: knowledge base, `kb/meta/archetypes/emerald-ruby.md` at `d1e774d` (2026-11-29), working tree

> ### Ruby R.E.D.: GreenJayPacker's games of 18 Nov 2026 `[coach, blind reviews of 01a1ee49-5204, 01a1ee51-e2dc, 01a1ee60-9d32, 01a1ee67-75dc and 01a1ee5b-9309; 2 wins, 3 losses; with the discussion of 01a1ea7f-cc42]`
> - **The same list in all four:** the second list above (White Rabbit ×4, Roller Bob ×3, three Photos).
> - **IT'S A MACHINE!'s second card:** any card put into your discard counts, including one of your characters dying in
>   a challenge. White Rabbit trading with an exerted Shere Khan made the second card on 01a1ee67-75dc turn 19, and the
>   wipe took their whole board.
> - **The Device chains:** The Leviathan (10) can quest and then become Phillip (9), whose SWIFT AND SURE banishes every
>   damaged opposing character (01a1ee67-75dc turn 15). Phillip (9) can later become Olaf or The Leviathan.
> - **Count the combo turn's ink:** Olaf, the Device's use (1) and the second card. With the Device still in hand that
>   turn costs 3 more, a whole turn on 5 ink (01a1ee49-5204 turn 8). Keep The Leviathan with the Device at the
>   mulligan: with both in hand any Olaf completes it (01a1ee67-75dc pre-game: about 54% against 32% by game turn 9).
> - **Songs:** Max Goof's playlist counts songs cast or discarded, so inking a castable song with ink spare delays it
>   (01a1ee49-5204 turn 14). A dry 2- or 3-cost character in play makes next turn's Strike or Malicious free: Max Goof
>   played the turn before the combo turned Strike into a free dig on it (01a1ee60-9d32 turn 7). Strange Things is the
>   out against a lethal board; it costs 4, so dig with the ink that leaves (01a1ee51-e2dc turn 17).
> - **Mills:** judge a mill by what it can find, not what it found: an action makes every Olaf cheaper, a song moves Max
>   Goof toward 4 lore, and ten cards turn on the Photos' lore (01a1ea7f-cc42 turn 9, revisited).
> - **By matchup:** against Detectives and Control, The Leviathan is a wipe and then gone (Gaston, Raging Storm), and
>   Belle inks what it banishes. Against Rockstar Aggro the wipe takes most of a 1-strength board, and a deck with
>   Mowgli makes the Device safer in play. Against Emerald/Steel Midrange on the draw the combo has to land by about game
>   turn 12: Olaf dies to their free Strength of a Raging Fire once they have four characters, and Broadway takes their
>   board past what IT'S A MACHINE! banishes at once (01a1ee5b-9309).

<a id="cite-kb-meta-archetypes-emerald-ruby-unnamed-1-btd-wakizashi-and-perroquetnoir"></a>**emerald-ruby.md, Unnamed #1: BTD_Wakizashi and PerroquetNoir**: knowledge base, `kb/meta/archetypes/emerald-ruby.md` at `d1e774d` (2026-11-29), working tree

> ### Unnamed #1: BTD_Wakizashi and PerroquetNoir `[coach, meta study of danny's 28 Oct – 2 Nov 2026 games (tools/scan.py), full games, not blind, 2 games]`
> `01a18d78-1c29`, `01a18db6-2697`.
> - **Olaf for free, then The Leviathan:** Rivera Family Photo and The Torn Corner (both off-list, ×4) mill the deck, so
>   Olaf – Snowman of Action costs 0 once 9 actions are in the discard, and each Olaf costs you 2 lore. Retro Evolution
>   Device then banishes Olaf (9) to play The Leviathan (10) or Prince Phillip free; Leviathan's IT'S A MACHINE! (2+
>   cards put into their discard this turn) banishes your characters with total {S} 10 or less. First on game turn 9
>   (`01a18db6-2697`, their 5th turn: three kills) and 12 (`01a18d78-1c29`). Four Olafs a game, from turn 9.
> - **Late lore without questing:** Rivera Family Photo's HONOR THE PAST (1 lore with 10+ cards in their discard) for
>   +1 to +3 a turn.
> - Raging Storm cleared The Leviathan (`01a18d78-1c29` turn 21).

<a id="cite-kb-rules-rulings-singer-counts-toward-sing-together-totals"></a>**rulings.md, Singer counts toward Sing Together totals**: knowledge base, `kb/rules/rulings.md` at `d1e774d` (2026-11-29), working tree

> ### Singer counts toward Sing Together totals
> - **Situation:** Circle of Life (song 8, Sing Together 8) sung by Angel – Siren Singer ×2 (ink cost 2, Singer 3) and
>   Tod – Clever Fox (ink cost 3). By ink cost that's 7; counting Singer it's 9.
> - **Ruling:** the song was sung. Singer N counts as cost N when paying a song's alternate cost, and Sing Together
>   is an alternate cost, so a Singer contributes N to the Sing Together total.
> - **Basis:** CR 8.11.1 (Singer: "pay the alternate cost of a song card as though they had cost N"), 8.12.1–8.12.2
>   (Sing Together's alternate cost), 8.11.3 (modifiers to Singer combine).
> - **Confidence:** derived from CR and confirmed by duels.ink's engine (replay 01a13b88, frame 32). Not an official
>   ruling.
> - **Added:** 2026-11-01, from the review of 01a13b88 (vs Vhalarus), turn 9.

<a id="cite-kb-meta-index-archetype-game-plans-at-a-glance"></a>**index.md, Archetype game plans at a glance**: knowledge base, `kb/meta/index.md` at `d1e774d` (2026-11-29), working tree

> ## Archetype game plans at a glance
> What each archetype is trying to do, and the big turn to plan around. Details and examples are in the pair files' notes.
>
> | Archetype | Plan | The swing turn to watch for |
> |---|---|---|
> | Amber/Sapphire **Detectives** | Wide cheap Detectives, wide quests, removal recycled by Fangmeyer | Support **onto your characters** to reach 5 {S}, then Gaston or a Shifted Judy – Always Vigilant banishes them; +5 to +7 quest turns |
> | Amber/Sapphire **Control** (#1 and #2 from the 12 Nov snapshot; #2 adds Priscilla, Scuttle and a second Spooky Sight) | Card flow and lore, then a full wipe | Quest first, then Raging Storm (8) |
> | Amber/Emerald **Circle of Life** | Discard Prince Phillip, damage your board, replay him | Malicious, Mean, and Scary or Don Karnage – Debonair Pirate, then Circle of Life (Sing Together 8) or a discounted Phillip. Seen from their 5th turn. Little questing before it |
> | Amber/Emerald **Princess Aggro** | Cheap Princesses with discounts, wide quests | Pocahontas – Peacekeeper's challenge lock; 15+ lore by their 5th turn |
> | Amethyst/Emerald **Retro Device** | Draw and discard, cost cheating | Malicious, Mean, and Scary + Prince Phillip from 9 ink |
> | Emerald/Steel **Midrange** | Cheap Evasive and 2-lore questers, locks | Toulouse (no actions on your turn), steady +6 quest turns |
> | Sapphire/Steel **Ducktectives** | Cheap Detectives, Ward pieces, VICTORY POSE | Judy – Lead Detective gives Alert to every Detective: challenges into your Evasives |
> | Sapphire/Steel **Big Ramp** | Ramp into big questers and a lore location | Khan Industries' +2 lore a turn, protected from challenges |
> | Amethyst/Steel | Ink drops plus removal actions | Jousting Match for 5 when paid with an ink drop; several removal actions in one turn |
> | Ruby/Steel **Incredibles** | Wasabi and challengers | Shere Khan lets a character challenge ready characters; TWIN BLADES |
> | Amber/Steel **Rockstar Aggro** | Wide 1- and 2-drops (Lilo, free Pudges, Mickey), Grandmother Willow discounts, locks (Mr. Big, Toulouse, Flash) | +5 to +10 quest turns from five to seven questers; Dale makes their high-willpower bodies kill in challenges |
> | Amber/Ruby **Meilin Lee singers** (unlisted) | Cheap singers and Sing Together, songs that dig and replay | The Headless Horseman banishes a 2-{S}-or-less character each time he's played (Akood makes him 3) |
> | Amber/Amethyst **Remember Merida** | Cheap characters and card flow (Merlin, Shop), Raging Storm to reset, Remember Me to rebuild | Raging Storm (8, often a turn early with Mickey's drops), then Remember Me (Sing Together 6) replaying 4–7 characters; Demona – Scourge exerting your board |
> | Amber/Amethyst **Aggro** (The Prince and Meeko) | 1-cost 2-lore characters, Pocahontas – Following the Wind copying their lore, Dale's SPIKE SUIT | 13 lore by game turn 7; +10 turns with two Following the Winds; Peacekeeper's challenge lock |
> | Emerald/Sapphire **Mouse House** | Cheap Mickeys and Minnies, Adventuring Duo for free, Ward questers | Duo Shift 0 onto a Mickey and a Minnie: a 5-lore quester by game turn 7–8 that goes to their inkwell instead of being banished |
> | Emerald/Ruby **Ruby R.E.D.** (Olaf and Leviathan; "Unnamed #1" before the 12 Nov snapshot) | Mill with Rivera Family Photo and The Torn Corner, free Olafs, Retro Evolution Device | Olaf (free, −2 lore each) banished through Retro Evolution Device into The Leviathan, which banishes up to 10 {S} of your characters, from game turn 8 (their 4th turn, going second: `01a1b1f8-4ed8`) |
> | Amethyst/Ruby **Midrange** (tempo-midrange: "Unnamed #1" before the 12 Nov snapshot, which lists only this one, 66% of the pair) | Challengers and exert effects, Wasabi, card flow (Dumbo, Cheshire) | Demona – Scourge at 6 ink exerts your whole board, then challengers and TWIN BLADES clear it |

<a id="cite-mull-3"></a>**MULL-3**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **MULL-3. The right keep depends on the matchup.** Early interaction against aggro; pressure, draw and engines against slow decks. The mulligan is the first expression of your role. In the Set 14 era the opponent's inks are known before the mulligan (RULE-8), so this applies from game 1 of a match. `[MCL ch.12]` · baseline

<a id="cite-mull-2"></a>**MULL-2**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **MULL-2. A smooth curve beats a few powerful cards.** Check that you can spend ink well on turns 1–4, have enough inkable cards, and know what turn 4 looks like. `[MCL ch.12]` · baseline
>   - **Ink spent isn't the goal by itself.** Judge a keep by a nice curve (a play each turn), early lore pressure, and
>     interaction that sets the opponent back, as well as by ink, then weigh card quality and the matchup
>     (user, 2026-11-01). `tools/mulligan.py` reports all of these.

<a id="cite-ink-1"></a>**INK-1**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **INK-1. Inking is permanent.** Every inked card is one line of play removed for the rest of the game. *Ask: "Will I regret losing access to this card?"* `[MCL ch.4]` · baseline

<a id="cite-ink-2"></a>**INK-2**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **INK-2. Don't automatically ink the most expensive card.** It may be the late-game win condition or the key answer for this matchup. The answer depends on matchup, hand and board. `[MCL ch.4]` · baseline

<a id="cite-ink-3"></a>**INK-3**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **INK-3. Usually ink every turn, but not automatically.** Keeping one more playable card can beat one more ink. Missing ink with an expensive hand can leave you permanently behind. `[MCL ch.4]` · baseline

<a id="cite-value-2"></a>**VALUE-2**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **VALUE-2. Flexibility is value.** A card that can quest, challenge, be inked, or serve as a shift target keeps options open. `[MCL ch.3]` · baseline

<a id="cite-seq-1"></a>**SEQ-1**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **SEQ-1. Gather information before irreversible decisions.** Draw, look and scry before choosing what to ink. Quest with draw triggers before committing other plays when the order doesn't otherwise matter. `[MCL ch.5]` · baseline

<a id="cite-tempo-1"></a>**TEMPO-1**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **TEMPO-1. Tempo is how much freedom you leave the opponent, not how fast you play.** A play that forces the opponent to spend their turn answering it has stolen part of their turn. *Ask: "If I play this, what does my opponent have to do next?"* `[MCL ch.1]` · baseline

<a id="cite-threat-1"></a>**THREAT-1**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **THREAT-1. Not every threat needs an answer.** *Ask: "What happens if I don't answer this?"* "Very little" means spend resources elsewhere. "I probably lose" means it's the priority. `[MCL ch.9]` · baseline

<a id="cite-seq-4"></a>**SEQ-4**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **SEQ-4. Sequence across turns.** A slightly weaker play now can set up a much stronger next turn: keep a shift target alive, keep a singer ready, hold removal for a bigger threat. `[MCL ch.5]` · baseline

<a id="cite-seq-2"></a>**SEQ-2**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **SEQ-2. Plan the whole turn before the first action.**
>   - Who quests? Who challenges?
>   - What if a challenge fails?
>   - What gets inked? What ink is left?
>   - What does this leave the opponent?
>
>   `[MCL ch.5]` · baseline

<a id="cite-card-1"></a>**CARD-1**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **CARD-1. Card advantage is having more meaningful options than the opponent.** Ways to get it:
>   - 2-for-1 trades, and removal that hits two targets
>   - characters that survive several challenges
>   - recursion
>   - cards that replace themselves
>   - discard
>
>   *Ask after each exchange: "Who has more useful resources left?"* `[MCL ch.2]` · baseline

<a id="cite-tempo-2"></a>**TEMPO-2**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **TEMPO-2. Answering an expensive threat with a cheap card is a tempo swing**, and more so if the answer was sung for no ink. Other examples: playing Shift threats before the opponent can answer them, and ramping into several threats in one turn. `[MCL ch.1, ch.7]` · baseline

<a id="cite-pos-1"></a>**POS-1**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **POS-1. From ahead, take the safest path to victory.** Don't overextend into sweepers, don't make unnecessary trades, and make the opponent take the risks. Winning by 1 lore counts the same as winning by 10. `[MCL ch.10]` · baseline

<a id="cite-tempo-4"></a>**TEMPO-4**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **TEMPO-4. Don't put a whole turn into one expensive character that will likely be removed before it does anything.** `[MCL ch.1]` · baseline

<a id="cite-threat-4"></a>**THREAT-4**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **THREAT-4. Don't spend premium removal on what combat can handle next turn.** Answer the most important problem, not the first one you see. `[MCL ch.9]` · baseline

<a id="cite-pos-2"></a>**POS-2**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **POS-2. From behind, play to your outs and accept calculated risk.** Safe efficient play from a losing position loses slowly. A line with a 30% chance beats a line with 0%. *Ask: "What has to happen for me to win, and which play makes it most likely?"* `[MCL ch.10]` · baseline

<a id="cite-qc-5"></a>**QC-5**: strategy principle, `kb/strategy/principles.md` at `d1e774d` (2026-11-29), working tree

> - **QC-5. The race changes everything.** At 18–12 up, take the last 2 lore. At 8–16 down, stopping their close-out matters more than your quests. `[MCL ch.6]` · baseline

<a id="cite-h-5"></a>**H-5**: hypothesis, `kb/strategy/hypotheses.md` at `d1e774d` (2026-11-29), working tree

> ### H-5. A hand that can't make an opening curve can be worth a deep mulligan, even with a decent core
> - **Claim:** if the opening seven can't spend its ink on turns 1–4 (no early character, or no 1-drop with
>   uninkables and clumped 4-drops), a deep or full mulligan for an opening curve can beat keeping a reasonable core
>   (e.g. two 3-drops and card draw).
> - **Why:** mulligan replacements come from the cards *not* in your hand (CR 2.2.2, draw before shuffling). A seven
>   holding none of your cheap characters leaves all of them in the redraw pool, so the new cards are richer in
>   exactly what the hand lacks. Keeping part of the hand also keeps its cards' share of the next draws away from
>   the cheap ones.
> - **Evidence for:** 01a14574 (vs Shinobana, game 2), pre-game. Seven of Demona – Scourge, Cheshire ×2, Ursula,
>   Mulan – Elite Archer ×2 and Guidebook, on the play against Ducktectives. Simulated over 20,000 deals:
>   - same ink spent on turns 1–4: 9.31 (full mulligan) vs 9.25 (keep Demona, Cheshire ×2, Guidebook)
>   - character by turn 2: 97% vs 79%
>   - characters in play by turn 3: 2.9 vs 2.0
>
>   The user's reasoning: "no characters until turn 3, so I'm doing the full mulligan to try to have an opening curve."
> - **Evidence for:** 01a13b88 (vs Vhalarus, Amber/Emerald Circle of Life), pre-game, on the draw. Seven of Martial
>   Arts Master, Jebidiah, Isis, Luisa – Confident Climber, Dumbo, Shadow and Demona – Imperious Spellcaster: no 1-drop,
>   two uninkables, three 4-drops. The user kept only Jebidiah. Simulated (the five unknown Set 14 cards modelled as
>   1-cost or 3-cost characters):
>   - ink spent on turns 1–4: 9.63 / 9.55 vs 9.24 / 9.15 for keeping 7
>   - characters by turn 4: 4.9 / 4.4 vs 3.8 / 3.6
>
>   The user confirmed the same reasoning (an opening curve), 2026-11-01.
> - **Caveat: the goal isn't maximum ink spend** (user, 2026-11-01). Compare options on curve (a play each turn),
>   early lore pressure, interaction that sets the opponent back, and ink use, then weigh card quality and the
>   matchup. `python3 tools/mulligan.py <replay> --plan --keep "…"` reports the first four for any replay (the original
>   sims were ad hoc scripts, since lost; the tool reproduces their numbers). It can't judge card quality or engines.
>   With the replay card cache (2026-11-01), the user's Set 14 cards have data, so no costs are guessed for these two
>   games:
>   - **01a14574:** the full mulligan led on every measure. Against keeping Demona, Cheshire ×2 and Guidebook: ink
>     9.27 vs 9.18, play turns 3.65 vs 3.37 of 4, lore by turn 4 3.9 vs 2.4, interaction 60% vs 45%.
>   - **01a13b88:** the mulligan made (keep Jebidiah) led on curve and early lore against keeping the engines (Martial
>     Arts Master, Jebidiah, Dumbo, Shadow, Demona – Imperious Spellcaster): play turns 3.70 vs 3.39, lore by turn 4 3.7
>     vs 2.3. The engines option led on interaction (100% vs 90%) and kept Dumbo.
> - **Evidence against:** an independent blind review of 01a13b88 by a fresh coach session (2026-11-01) argued that
>   this hand had a turn-2 play and engines (Dumbo, Martial Arts Master).
>   - **Sending back only Isis and Luisa – Confident Climber** spends 9.29 ink on turns 1–4 (vs 9.51 for the full
>     mulligan, `mulligan.py`) and keeps the engines.
>   - **Against a likely slow sweeper deck** (Circle of Life, 60%), card quality matters more than early bodies
>     (MULL-3), and most of the extra bodies are 0-strength 1-drops.
>   - **So the broadened claim may be too broad.** It fits hands with no early play (01a14574) better than hands with
>     a turn-2 play and engines. The user agreed to grade 01a13b88's mulligan a close call (2026-11-01).
> - **Evidence, a close call:** 01a19bbd-79c2 (MK_ifoughtthelore vs xBWx, game 2, a match the user sent; 2026-11-02),
>   pre-game, on the draw against Princess Aggro. A seven with no 1-drop and three uninkables: Day Camp Instructor,
>   Fangmeyer, Nick Wilde – Toy Drive Officer, Always Vigilant ×2, The Horseman Strikes! ×2. They kept only Day Camp
>   Instructor. `mulligan.py` (1,500 deals) against also keeping Always Vigilant and one Horseman: ink on turns 1–4
>   9.48 vs 9.58, play turns 3.78 vs 3.66 of 4, lore by turn 4 6.0 vs 5.2, characters 4.9 vs 4.3, interaction 80% vs
>   100%. The deep mulligan led on early board and lore, the partial one on interaction: graded a close call.
> - **Evidence, a close call:** 01a19c0c (MK_ifoughtthelore vs VH INK, game 3, a match the user sent; 2026-11-02),
>   pre-game, on the draw against Amethyst/Ruby tempo-midrange. Kept Eilonwy, Helpful Officer and The Horseman
>   Strikes!; sent back Fangmeyer, Elisa Maza, Judy Hopps – Lead Detective and Gaston – Superior Archer.
>   `mulligan.py` (1,500 deals) against also keeping Lead Detective and Gaston (keep 5): lore by turn 4 7.5 vs 6.9,
>   characters 5.2 vs 4.6, ink on turns 1–4 9.67 vs 9.79. The deep mulligan led on early board but sent back the
>   matchup's best answers, which the sim can't weigh: graded a close call.
> - **Evidence for, from the player (stonks 📈, relayed by danny, 2026-11-02):** three deep mulligans on the draw with
>   Big Ramp, which the blind reviews had graded down for sending back a ramp plan (Priscilla, Dream Come True, Khan
>   Industries): 01a15f93 (kept only Terror), 01a16035 (kept one Crime Fighter), 01a16972 (kept Marie). The player's
>   reason: on the draw the hand must interact early, Priscilla dies for free to their 1- to 3-drops before she quests,
>   and Khan Industries and Goliath come later. The sim already favoured the deep mulligan in 01a15f93; in 01a16035 its
>   edge for the keep rested on Priscilla surviving. Revisited to good, close call and close call
>   (`kb/meta/archetypes/sapphire-steel.md`, the player's rules).
> - **Status:** open. Supported for hands with no early character (01a14574), and on the draw when the hand's plan
>   can't survive the opponent's early board (01a15f93, 01a16035). For hands with an early play and engines, test the
>   partial mulligans first; there it's a close call (01a13b88).

<a id="cite-h-2"></a>**H-2**: hypothesis, `kb/strategy/hypotheses.md` at `d1e774d` (2026-11-29), working tree

> ### H-2. Spare ink isn't automatically wasted when later turns will be short of cards
> - **Claim:** Ink grows by one every turn, but cards don't. Once later turns are likely to have more ink than
>   good cards to spend it on, cards are the scarcer resource. Then playing a low-impact card just to use spare
>   ink (giving up a better card to the inkwell instead) is usually worse than leaving the ink unspent.
> - **Applies when:** you're ahead on board (POS-1) and the extra play has little impact (WIN-2). Also when the
>   backup value of the extra card is low, e.g. a second Shift target when the opponent's removal can't hit the first.
> - **Doesn't apply when:** you're behind and need board presence now, or the cheap card has real impact.
> - **The converse, for the opponent:** extra cards are worth less to an opponent who already has a full hand and is
>   short of ink. When an effect offers "they draw 2 or you lose a body" (Hades – Looking for a Deal), keeping
>   the body is more attractive the more cards they already hold. Discard-payoff decks still get some fuel from
>   extra cards. Evidence: 01a139ad, turn 14. The opponent had 5 cards and 7 ink, and the user kept Isis
>   rather than bottoming her. Discussed 2026-10-26 and judged a close call.
> - **Evidence for:** replay 01a14bf9 (vs Goop), turn 5. The user left 1 ink unspent rather than ink Cheshire to
>   play a second Mulan – Injured Soldier. Coach first called it a close call, then agreed after the user's argument.
> - **Evidence against:** none yet.
> - **Status:** open.

<a id="cite-principle-2"></a>**principle 2**: coaching principle, `CLAUDE.md` at `d1e774d` (2026-11-29), working tree

> 2. **Some games are unwinnable.** Draws and matchups can make a game lost whatever the player does. Say so
>    when it's true, rather than inventing mistakes to explain a loss.

<a id="cite-cr-6-1-3-1"></a>**CR 6.1.3.1**: Comprehensive Rules, `kb/rules/cr/06-abilities-effects-resolving.md` at `d1e774d` (2026-11-29), working tree

> **6.1.3.1.** Some effects include requirements and/or limiters that influence what choices or selections can be made. A requirement sets criteria that must be met in order for the effect to resolve, and a limiter sets restrictions on a requirement. As an effect resolves, it must meet all such requirements without violating any limiters (see 6.7.3).

<a id="cite-cr-6-1-3"></a>**CR 6.1.3**: Comprehensive Rules, `kb/rules/cr/06-abilities-effects-resolving.md` at `d1e774d` (2026-11-29), working tree

> **6.1.3.** All choices for effects are made as the effect resolves. If resolving an effect allows a player to choose “up to” N of something, the player can’t pick the same choice for more than one iteration of N. If the resolving effect includes multiple instances of the word “choose” or “chosen,” then the same choice can be made for each instance. “Up to” includes 0 as a legal choice.

<a id="cite-cr-4-1-2"></a>**CR 4.1.2**: Comprehensive Rules, `kb/rules/cr/04-turn-actions.md` at `d1e774d` (2026-11-29), working tree

> **4.1.2.** The active player can take turn actions only during the Main Phase of their turn and can take them in any order. The active player must complete each turn action in its entirety and players must resolve anything in the bag that resulted from a turn action before the active player takes their next turn action.
