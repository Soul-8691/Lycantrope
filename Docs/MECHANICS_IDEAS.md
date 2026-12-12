# Lycantrope: Mechanics Ideas

This is a working draft of Lycantrope's core rules. All numbers are starting values for playtesting, not final balance.

**Design goals**

- An ESRB rating of T or lower. Blood is an abstract resource, never gore.
- Similar to 2005-era TCGs in feel, but no mechanic copies Yu-Gi-Oh!, Pokémon or any other game directly.
- Online PvP first. Turns alternate, each with a dedicated combat phase.
- A top-down battlefield.
- Every card is available from the start.

---

## 1. Winning: Candles

- Each player starts with **10 Candles** and can never have more than 10.
- You lose when your last Candle goes out.
- A creature that attacks a lane with no enemy creatures puts out **exactly 1 Candle**. No card changes that number.
- **Comeback:** when one of your Candles goes out, you gain 1 Blood.
- **Empty deck:** if you have to draw and can't, one of your Candles goes out.

**Faction interactions**

- **Profane** cards may ask you to put out one of **your own** Candles as part of their cost. Nothing puts out an opponent's Candle except an attack.
- **Sanctified** cards can **relight** your Candles, up to the cap of 10. No more than **1 Candle** can be relit per turn, however many relight effects you have.

---

## 2. Blood

Blood is a single number for each player, shown as one red gem or chalice icon with a count. It never shows as liquid.

- **Tithe:** at each of your Dawn phases, you gain Blood equal to your Tithe.
  - The Tithe starts at **2**.
  - It goes up by 1 every time the moon gets back to New.
- **Carry-over:** Blood you don't spend stays, up to a cap of **10**. Some cards raise the cap.
- **Sources:** apart from the Tithe, you only get Blood from losing a Candle and from card effects.
  - You can't sacrifice creatures for Blood.
  - You can't damage your own creatures for Blood.
- **Kinship discount:** a creature costs **1 less Blood** (minimum 0) if you already have a creature of the same Kin in play. Creatures in your Barrow don't count.

---

## 3. Ranks and Rites

Every creature has a Rank from I to V. Rank sets how much it usually costs and how many copies a deck can hold.

| Rank | Blood cost | Copies per deck | Requirement |
|---|---|---|---|
| I | 1 | 3 | none |
| II | 2 | 3 | none |
| III | 3–4 | 2 | none |
| IV | 5 | 1 | Rite |
| V | 6–7 | 1 | Rite; at most 2 Rank V cards per deck |

A **Rite** is a condition printed on a Rank IV or V card. You must meet it, as well as pay the Blood, before you can play the card. Examples:

- *Rite: Full Moon.*
- *Rite: a creature died this turn.*
- *Rite: you control a Relic.*
- *Rite: 4 or more cards in your Barrow.*

### Offerings

Some creatures are played by sending one or more of your creatures in play to the Barrow. This is printed on the card as an **Offering** clause.

**Kinds of Offering**

- **Kin Offering** (most common): the creatures sent must match a Kin. Example: *Offering: 1 Undead.*
- **Named Offering:** a specific creature must be sent. Example: *Offering: Miller's Son.*
- **Open Offering** (rare): any creature can be sent. Example: *Offering: any 2 creatures.*

**Rules**

- **Placement:** the new creature takes the slot of the creature that was offered. If more than one creature was offered, you choose which of their slots it takes.
- **Arms:** Arms on an offered creature move to the new creature, as long as it meets their Kin requirements. Otherwise they go to the Barrow.
- **Damage:** damage doesn't carry over. The new creature enters at full Vigor.
- **Cost:** an Offering card can also have a Blood cost, usually lower than normal for its Rank. As a balancing guide, each offered creature is worth about 2 Blood.
- **Kinship discount:** this is checked after the Offering is paid, so the offered creature doesn't count toward the discount.
- **Creature limit:** playing a creature with an Offering counts as your one creature play for the turn.
- **Not destroyed:** an offered creature isn't destroyed, so effects that happen "when destroyed" don't trigger. **Rise** is the exception: a creature with Rise comes back after being offered too.
- **No Blood:** offering a creature never gives Blood.
- **Rites:** a Rank IV or V card can have both a Rite and an Offering. Then you must meet both.

---

## 4. Creature stats

| Stat | Meaning |
|---|---|
| **Rank** | I–V, shown in Roman numerals |
| **Blood** | Cost to play |
| **Malice** | Damage it deals |
| **Vigor** | Health. Damage stays between turns until it is healed |
| **Kin** | Beast, Undead, Vampire, Human, Holy, Demon or Spirit |

- Kin is what Arms requirements, Bane and the Kinship discount check.
- **Stat budget (balancing guide):** Malice + Vigor ≈ (2 × Blood) + 1.
  - A keyword costs about 1 point.
  - A drawback gives about 1 point back.
- Effects tied to a moon phase are written in plain text, for example *Full Moon: +1 Malice*. There are no separate icons for them.

---

## 5. Card categories

| Category | Description |
|---|---|
| **Creatures** | Units that fight in the lanes |
| **Arms** | Equipment attached to a creature. Some have Kin requirements, e.g. Humans only |
| **Rituals** | One-time effects |
| **Relics** | Permanent objects in your Relic slots. They give ongoing effects |
| **Grounds** | Battlefield conditions in the single shared Ground slot |

---

## 6. Factions

| Faction | Kin and themes | Identity |
|---|---|---|
| **Wildborn** | Beasts, werewolves, shapeshifters | Moonturn, Full Moon strength, aggression |
| **Forsaken** | Skeletons, revenants, necromancers | Rise, the Barrow, attrition, New Moon |
| **Bloodbound** | Vampires, aristocratic monsters | Siphon, Blood economy, a higher Blood cap |
| **Sanctified** | Inquisitors, paladins, holy beings | Guard, Bane against Undead and Demons, relighting Candles |
| **Profane** | Demons, cultists, abominations | Strong cards paid for with your own Candles, Eclipse, bending the moon |

Decks can mix factions freely.

---

## 7. The lunar cycle

- The moon goes **New → Waxing → Full → Waning** and repeats.
- It moves forward once per round, at the first player's Dawn.
- Every match starts at New Moon, so the first Full Moon arrives in round 3.

**What the moon controls**

- The **Tithe** goes up at each New Moon.
- **Grounds** crumble at each New Moon.
- **Moonturn** creatures flip at Full Moon and New Moon.
- Card text tied to a phase, such as *Full Moon: ...*.
- Some cards change the moon:
  - push it forward;
  - hold it in place;
  - cause an **Eclipse**, which switches off all moon-phase text for a round.

---

## 8. Moonturn

- **Who has it:** any creature can have Moonturn, whatever its faction or Kin. It is most common among the Wildborn, but there could be a cursed Sanctified knight or a Forsaken revenant that changes under the Full Moon.
- **Two faces:** a Moonturn card has a day side and a beast side.
  - It flips to its **beast side at Full Moon**.
  - It flips back to its **day side at New Moon**.
- **Arms:** when it flips to the beast side, it drops any Arms attached to it. The Arms go to the Barrow.
- **Damage:** damage it has taken stays when it flips.
- **Balance:** the beast side is usually stronger. The day side usually has a defensive keyword, such as Guard, to make up for it.

---

## 9. Grounds and the Warden

- **One slot:** there is a single **Ground** slot in the middle of the battlefield, shared by both players.
- **Shared effect:** a Ground has an effect that applies to **both** players.
- **Warden bonus:** the player who played the Ground is its **Warden** and also gets the Ground's **Warden** bonus.
- **Replacing:** playing a new Ground puts the current one in its owner's Barrow.
- **Crumbling:** every Ground crumbles when the moon gets back to New.

---

## 10. The battlefield (top-down)

Each player's side of the board has:

- **3 lanes**, each with a **Vanguard** slot in front and a **Rear** slot behind;
- **3 Relic slots**.

There is also **1 shared Ground slot** in the center.

```
        [Relic] [Relic] [Relic]
   Rear      [ ]   [ ]   [ ]
   Vanguard  [ ]   [ ]   [ ]          (Opponent)
   ------------- [ Ground ] -------------
   Vanguard  [ ]   [ ]   [ ]          (You)
   Rear      [ ]   [ ]   [ ]
        [Relic] [Relic] [Relic]
```

---

## 11. Turn structure

1. **Dawn**
   1. Move the moon forward (at the first player's Dawn only).
   2. Gain Blood equal to your Tithe.
   3. Draw 1 card.
   4. Effects that happen "at Dawn" take place.
2. **Muster**
   - Play **one creature per turn**, unless a card effect lets you play more. Creatures that card effects put into play (for example, raised Skeletons or creatures returned by Rise) don't count toward this limit.
   - Play any number of Arms, Rituals, Relics and Grounds, as long as you can pay for them.
   - Move each of your creatures up to one slot: forward, back, or to the lane next to it.
3. **Combat**
   - Creatures attack, one lane at a time.
4. **Dusk**
   1. Effects that happen "at Dusk" take place.
   2. Discard down to 7 cards.

**Opening**

- Each player starts with 5 cards and may take one free mulligan.
- The first player doesn't draw and can't attack on their first turn.

---

## 12. Combat

- **Who can attack:** every **Vanguard** creature can attack, including on the turn it's played. No keyword is needed.
- **Rear creatures only defend:** a creature in a Rear slot can't attack, unless it has Reach or a card effect says otherwise.
- **Targets:** a creature attacks into its own lane.
  - It hits the enemy **Vanguard** creature first.
  - If the Vanguard slot is empty, it hits the **Rear** creature.
  - If both slots are empty, the defender loses **1 Candle**.
- **Damage:** both creatures deal damage at the same time.
- **Rear exception:** a creature in a Rear slot doesn't hit back, unless it has Reach.
- **Destruction:** a creature whose Vigor reaches 0 is destroyed and goes to its owner's **Barrow**. The Barrow is Lycantrope's discard pile; Rituals that have been played and discarded cards go there too.

---

## 13. Keywords

| Keyword | Effect |
|---|---|
| **Guard** | Can block attacks aimed at the lane next to it |
| **Reach** | Can attack any lane, including the Rear slot. Hits back from the Rear |
| **Bane (Kin)** | +2 Malice against creatures of that Kin |
| **Siphon** | Gain 1 Blood the first time it deals damage each turn |
| **Blight** | The target takes 1 damage at each Dusk until it is healed (decay, not bleeding) |
| **Rise** | After it's destroyed **or offered**, it returns once from the Barrow at your next Dawn, one Rank lower, in an empty slot of your choice |
| **Fear** | The target can't attack on its next turn |

---

## 14. Deck building

- Decks are **30 cards**.
- The Rank table in section 3 limits how many copies of each card a deck can hold.
- Decks can include any mix of factions.
