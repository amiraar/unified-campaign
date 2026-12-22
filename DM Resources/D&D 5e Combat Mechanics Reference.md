# D&D 5th Edition Combat: How Attacking and Defending Work After Initiative

## TL;DR
- **Attacking is a single roll against a static number.** You roll d20 + ability modifier (Strength for melee, Dexterity for ranged/finesse) + proficiency bonus, and compare it to the target's Armor Class (AC). If you meet or beat the AC, you hit and roll damage; the defender does **not** roll to "defend."
- **Getting hit relies on more than Hit Points.** Your defense is a layered system: Armor Class (built from armor + Dexterity + shield + magic/class features) decides *whether* you're hit at all, and only after a hit does damage come off your Hit Points—optionally reduced by resistance, temporary HP, or reactions like the Shield spell.
- **Strength/Dexterity power your offense (to-hit and damage); Dexterity also powers defense (AC, Dex saves, initiative), while Strength mainly helps carrying/Athletics.** A second, parallel defensive system—saving throws vs. a Difficulty Class—handles spells and effects that don't use attack rolls.

## Key Findings

1. **The attack roll:** d20 + ability modifier + proficiency bonus (if proficient) vs. the target's AC. Equal-or-higher = hit. Per the SRD: "If the total of the roll plus modifiers equals or exceeds the target's Armor Class (AC), the attack hits."
2. **AC is not a roll.** It's a fixed number the attacker must beat, composed of armor base + Dexterity (capped by armor type) + shield + other bonuses. The target usually does nothing when attacked.
3. **On a hit you roll damage** (weapon die + the same ability modifier used to attack) and subtract it from Hit Points. Proficiency bonus is NOT added to damage.
4. **Resistance halves, vulnerability doubles, immunity zeroes** damage of a given type; none of them stack with themselves.
5. **Saving throws are the mirror image of attack rolls:** for effects without an attack roll, the *target* rolls d20 + ability mod (+ proficiency if proficient) against the attacker's DC.
6. **Advantage/disadvantage** (roll 2d20, take higher/lower) modify attack rolls from conditions like prone, unseen, restrained, etc.; multiple instances don't stack and any advantage + any disadvantage cancel to a normal roll.
7. **Natural 20 always hits and is a critical hit** (double the damage dice); **natural 1 always misses**.
8. **At 0 HP** you fall unconscious and make death saving throws; temporary HP act as a buffer that absorbs damage before real HP.

## Details

### 1. The Sequence After Initiative Is Rolled
Initiative is a Dexterity check (d20 + Dex modifier); combatants act in descending order, and that order repeats each round. On your turn you get, in any order: **movement** up to your speed, **one action** (2024 action list: Attack, Dash, Disengage, Dodge, Help, Hide, Influence, Magic, Ready, Search, Study, Utilize — "Magic" replaced 2014's "Cast a Spell" and "Utilize" replaced "Use an Object"), possibly **one bonus action** (only if a feature grants one), and a free object interaction. You also have **one reaction per round** that you can use on anyone's turn when its trigger occurs (e.g., an opportunity attack, or the Shield spell).

The SRD structures a single attack as three steps: (1) **Choose a target** in range; (2) **Determine modifiers** (cover, advantage/disadvantage, other bonuses); (3) **Resolve the attack**—make the attack roll, and on a hit roll damage. A handy test from the 2014 rules (SRD 5.1; the sentence is not in the 2024 PHB's "Making an Attack"): if you're making an attack roll, you're making an attack.

### 2. The Attack Roll (Offense)
**Attack roll = d20 + ability modifier + proficiency bonus (if proficient) + other bonuses.**

- **Ability modifier:** Strength for melee weapon attacks; Dexterity for ranged weapon attacks. Weapons with the **finesse** property (e.g., rapier, shortsword, dagger) let you choose Strength *or* Dexterity; **thrown** weapons use the weapon's normal ability. Spell attacks use the caster's spellcasting ability (Int/Wis/Cha depending on class).
- **Proficiency bonus:** added only if you're proficient with the weapon (or it's a spell attack). It scales with character level (+2 at levels 1–4, up to +6). It is added to the attack roll, never to the damage roll.
- **Comparison:** If the total meets or exceeds the target's AC, it hits.

Example: a 1st-level fighter with Strength 16 (+3) and a longsword attacks. Roll 10 on the d20, +3 Strength, +2 proficiency = 15. If the goblin's AC is 15 or lower, it hits.

### 3. Armor Class (Defense) — How It's Built
AC is a **static number**, set at character creation (and adjusted by gear/spells), that the attacker must beat. You pick exactly ONE base formula—you never stack multiple base-AC methods:

- **Unarmored:** 10 + full Dex modifier.
- **Light armor** (padded/leather 11, studded leather 12): base + **full** Dex modifier.
- **Medium armor** (hide 12, chain shirt 13, scale mail/breastplate 14, half plate 15): base + Dex modifier **capped at +2**.
- **Heavy armor** (ring mail 14, chain mail 16, splint 17, plate 18): fixed base, **Dex does not apply at all**. (Heavy armor also has Strength-score requirements or you move slower.)
- **Shield:** +2 AC, added on top of any of the above, while wielded (requires proficiency and a free hand).

**AC-boosting class features, spells, and items** (these replace or add, per their wording):
- **Barbarian Unarmored Defense:** 10 + Dex modifier + **Constitution** modifier (may use a shield).
- **Monk Unarmored Defense:** 10 + Dex modifier + **Wisdom** modifier (no shield).
- **Mage Armor** (spell, level 1, 8-hour duration; 2024 PHB): "You touch a willing creature who isn't wearing armor. Until the spell ends, the target's base AC becomes 13 plus its Dexterity modifier. The spell ends early if the target dons armor." Because it sets a *base* AC, it does not stack with Unarmored Defense—use whichever is higher.
- **Shield** (spell, cast as a Reaction; 2024 PHB): cast "when you are hit by an attack roll or targeted by the Magic Missile spell." Effect: "Until the start of your next turn, you have a +5 bonus to AC, including against the triggering attack, and you take no damage from Magic Missile." This is one of the few times a defender actively responds to an incoming attack—and it can retroactively turn a hit into a miss.
- **Cover** (situational): half cover +2 AC and Dex saves; three-quarters cover +5 AC and Dex saves; total cover can't be targeted. Only the most protective source applies; they don't add together. Note that a creature (ally OR enemy) between attacker and target grants half cover.
- **Magic items** (e.g., +1 armor/shield, Bracers of Defense +2 while unarmored), the **Defense** Fighting Style feat (2024: +1 AC while wearing Light, Medium, or Heavy armor), etc.

**Key point:** Nothing about a normal attack requires the *target* to roll. AC is passive. The defender's Strength, weapon, and most abilities are irrelevant to being hit; what matters is the AC number and any reaction they choose to spend.

### 4. On a Hit: Damage and Hit Points
On a hit, the attacker rolls the weapon's damage die/dice and adds the **same ability modifier used for the attack** (SRD: "When attacking with a weapon, you add your ability modifier—the same modifier used for the attack roll—to the damage"). Proficiency is *not* added. Some effects add extra dice (e.g., Rogue Sneak Attack, Divine Smite). Two-weapon fighting's bonus-action attack does *not* add the ability modifier to its damage (unless the modifier is negative).

The damage is subtracted from the target's current Hit Points. There's no separate "defense roll" and no armor-based damage reduction in default 5e—armor affects *whether* you're hit, not *how much* damage you take once hit. HP is an abstraction of stamina, luck, and durability, not just physical wounds. One reaction-based exception is the Rogue's **Uncanny Dodge** (level 5; 2024 PHB): "When an attacker that you can see hits you with an attack roll, you can take a Reaction to halve the attack's damage against you (round down)." Per the Sage Advice Compendium (2025), it works against one attack per use (it costs your Reaction), including spell attacks, but not against effects that use a saving throw, such as Fireball.

**Weapon Mastery (new in 2024, PHB p. 214).** Every weapon has a mastery property, but only characters with a feature that unlocks it can use it. In this party the **Fighter** (three kinds of weapons), **Paladin** (two), and **Rogue** (two) have Weapon Mastery from level 1; the Cleric and Wizard classes do not.

| Property | Effect (summary) | Example weapon |
|---|---|---|
| Cleave | On a melee hit, attack a second creature within 5 feet of the first and within your reach; no ability modifier to that damage; once per turn | — |
| Graze | On a miss, still deal damage equal to the ability modifier used for the attack | Greatsword |
| Nick | Make the Light property's extra attack as part of the Attack action instead of a Bonus Action; once per turn | Dagger |
| Push | On a hit, push a Large or smaller creature up to 10 feet straight away | Warhammer |
| Sap | On a hit, the target has Disadvantage on its next attack roll before your next turn starts | Longsword |
| Slow | On a hit that deals damage, reduce the target's Speed by 10 feet until your next turn starts (doesn't stack) | Longbow |
| Topple | On a hit, the target makes a Constitution save (DC 8 + attack ability modifier + Proficiency Bonus) or falls Prone | — |
| Vex | On a hit that deals damage, you have Advantage on your next attack roll against that target before the end of your next turn | Shortsword, Rapier, Handaxe |

**One spell slot per turn (2024 PHB p. 236).** On a single turn you can expend only one spell slot to cast a spell, so no slot spell with the Magic action plus another with a Bonus Action. This replaces the 2014 Bonus Action spell restriction.

### 5. Resistance, Vulnerability, Immunity
Each successful hit deals a **damage type** (slashing, fire, cold, etc.). Then:
- **Resistance:** damage of that type is **halved** (round down).
- **Vulnerability:** damage of that type is **doubled**.
- **Immunity:** damage of that type is **reduced to zero**.

These do **not stack**: multiple sources of resistance to the same type still only halve once. **Order of application** (2024 PHB): (1) adjustments such as bonuses, penalties, or multipliers, (2) Resistance, (3) Vulnerability. (Immunity simply means the creature takes no damage of that type.) Example: 28 fire damage, with a −5 damage aura, resistance, and vulnerability → 28 − 5 = 23 → halved to 11 (round down) → doubled to 22.

### 6. Saving Throws — The Other Half of Defense
Many spells and abilities don't make an attack roll against your AC; instead they force **you** to make a saving throw against the source's **Difficulty Class (DC)**. This flips who rolls:
- **Attack roll:** the *attacker* rolls vs. your (static) AC.
- **Saving throw:** the *defender/target* rolls d20 + ability modifier + proficiency bonus (if proficient in that save) vs. the source's (static) DC.

**Spell save DC = 8 + proficiency bonus + spellcasting ability modifier.** Each class is proficient in exactly two of the six saves (Str, Dex, Con, Int, Wis, Cha); the other four use the raw ability modifier only. Fireball, dragon breath, and traps typically call for **Dexterity saves**; poison/concentration use **Constitution**; charm/fear use **Wisdom**. On a successful save, damage effects are usually **halved** ("save for half"); many condition effects are negated entirely. (The Rogue's Evasion turns a successful Dex save into *no* damage and a failure into half.) Note: the caster does not roll—their DC is fixed.

### 7. Advantage and Disadvantage
When you have **advantage**, roll 2d20 and take the higher; with **disadvantage**, take the lower. They do not stack (any number of advantage sources = roll twice), and if you have at least one of each, they cancel and you roll one d20 normally.

Common combat sources of **advantage** on attacks: attacking a target that can't see you (unseen attacker); attacking a prone target **from within 5 feet**; target is restrained, paralyzed, stunned, unconscious, or blinded; the Help action; Barbarian's Reckless Attack. (The 2014 DMG's optional Flanking rule is not in the 2024 DMG.)
Common **disadvantage**: attacking a target you can't see; attacking a prone target **from more than 5 feet** (i.e., ranged attacks vs. prone); attacker is prone, poisoned, restrained, or blinded; ranged attack at long range or within 5 feet of an enemy who can see you and isn't Incapacitated; wearing Light, Medium, or Heavy armor without training (Disadvantage on any D20 Test involving Strength or Dexterity, and you can't cast spells). Using a weapon you're not proficient with does NOT impose Disadvantage — you just don't add your Proficiency Bonus.

**Reckless Attack** (Barbarian, level 2; 2024 PHB) is the clearest offense-for-defense trade: "When you make your first attack roll on your turn, you can decide to attack recklessly. Doing so gives you Advantage on attack rolls using Strength until the start of your next turn, but attack rolls against you have Advantage during that time."

**Flanking** was an *optional* rule in the 2014 Dungeon Master's Guide (p. 251) and **was removed from the 2024 Dungeon Master's Guide**, so under the 2024 rules this campaign uses it exists only as a house rule. As it was written: when two allies are on opposite sides of an enemy, each has advantage on melee attacks against it. Many DMs decline it because advantage is a large, easily obtained bonus. Statistically, advantage is worth about **+3.3 on average** (the higher of two d20s averages ~13.8 vs. 10.5 for a single d20) and peaks at roughly **+25 percentage points** to your hit chance on a coin-flip roll (turning a 50% chance into ~75%). Combined with 5e's free movement, flanking is easy to set up, so it can make AC feel irrelevant. New DMs should treat it as optional.

### 8. Critical Hits and Critical Misses
- **Natural 20:** the attack **automatically hits regardless of AC or modifiers**, and is a **critical hit**. On a crit, roll the attack's damage dice twice, add them together, then add modifiers once (2024 PHB p. 27). Only *dice* double (weapon dice, Sneak Attack dice, smite dice, magic-weapon dice); flat modifiers (ability modifier, magic bonuses like +1) are **not** doubled. Example: a crit with a dagger and +3 Dex = 2d4 + 3, not 2d4 + 6.
- **Natural 1:** the attack **automatically misses regardless of modifiers or AC.**
- Note: the auto-hit/auto-miss rule applies only to **attack rolls**, not to ability checks or saving throws. There is no default "critical fumble" table (dropping your weapon, etc.)—that's a house rule. Some features expand the crit range (e.g., Champion Fighter crits on 19–20).

### 9. Zero HP, Death Saving Throws, and Temporary HP
When damage drops you to **0 HP**, you fall unconscious (drop what you're holding, can't act). You don't go negative—excess damage is normally ignored, *unless* it's **instant death**: if the leftover damage after hitting 0 equals or exceeds your HP maximum, you die outright.

**Death saving throws:** at the start of each of your turns at 0 HP, roll a plain d20 (no ability modifier, no proficiency). 10+ = success, 9 or lower = failure. Three successes = **stable** (unconscious at 0 HP, no more saves); three failures = **dead**. A **natural 1 counts as two failures**; a **natural 20 restores 1 HP** (you wake up). Successes/failures needn't be consecutive and reset when you regain any HP or stabilize.

**Damage while at 0 HP** causes one automatic death-save **failure**; if it's from a **critical hit**, two failures. Note that under the 2024 Unconscious condition, attack rolls against an Unconscious creature have Advantage, and **any attack roll** that hits it is a Critical Hit if the attacker is within 5 feet (melee or ranged), so a foe finishing off a downed character typically inflicts two failures at once. You can also **stabilize** a creature at 0 HP within 5 feet by taking the **Help action** and succeeding on a DC 10 Wisdom (Medicine) check; any healing brings them back to consciousness. A Stable creature that isn't healed regains 1 HP after 1d4 hours.

**Temporary Hit Points (temp HP):** a buffer sitting on top of your real HP. Damage depletes temp HP first; they're "not hit points" and aren't healing—they don't stack (if you already have some and receive more, you choose which set to keep — e.g., 10 or 12, never 22), receiving them at 0 HP doesn't restore consciousness, and they last until depleted or you finish a Long Rest. (Whether temp HP absorbing all of a hit at 0 HP avoids the death-save failure, and whether Power Word Kill counts temp HP, is not addressed in the 2024 PHB text or the 2025 Sage Advice Compendium — DM's call.) **Concentration:** damage absorbed by temp HP still counts as damage taken, so the Constitution save DC uses the full damage (e.g., 10 temp HP and a 30-damage hit = DC 15) — Sage Advice Compendium (2025).

## Recommendations
For a new DM running combat, use this turn-by-turn checklist:

1. **Roll initiative** (d20 + Dex) once; keep the order all fight.
2. **On an attacker's turn**, resolve each attack as: pick target → check cover/advantage/disadvantage → roll d20 + ability mod + proficiency vs. the target's AC.
3. **If it's a natural 20**, it hits and crits (double the dice). **Natural 1** always misses. Otherwise, hit only if the total ≥ AC.
4. **On a hit**, roll weapon dice + ability modifier (no proficiency), apply resistance/vulnerability/immunity if relevant, subtract from HP (temp HP first).
5. **For spells/effects that say "make a saving throw,"** don't roll an attack—set your DC (8 + prof + casting mod) and have the *target* roll their save; apply half damage on a successful "save for half" effect.
6. **At 0 HP**, start death saves; watch for instant death (leftover damage ≥ HP max) and the auto-two-failures from adjacent crits.

**Thresholds that should change your approach:**
- If your players are constantly obtaining advantage cheaply (Flanking + free movement), don't add Flanking as a house rule (it is not part of the 2024 rules), or use a flat +2 instead if your table wants a positioning bonus.
- If a monster has resistance/immunity your party can't bypass, signal it after the first hit so players switch damage types. (Under the 2024 Monster Manual, many resistances to Bludgeoning/Piercing/Slashing no longer have a "nonmagical" exception — e.g., Wraith and Specter — so magic weapons don't bypass them.)
- Learn the two "who rolls?" cases cold: **AC = attacker rolls; DC = defender rolls.** This is the single most common point of confusion for new tables.

**Version note:** This reference was first written from the 2014 5e rules (SRD 5.1 / original Player's Handbook), which much learning material and many virtual tabletops still use, and has since been updated to the 2024 rules. The 2024 revision ("5.5e") keeps the same core math (attack vs. AC, save vs. DC, crits double dice) but changes some edge cases. **This campaign uses the 2024 rules.** Differences confirmed against the 2024 books on 5e.tools: (1) Surprise: a surprised combatant has Disadvantage on its Initiative roll (2014 PHB p.189 instead said a surprised creature can't move or take an action on its first turn and can't take a reaction until that turn ends; "surprise round" was table shorthand, not a term in either rulebook). (2) Flanking was removed from the 2024 DMG. (3) Inspiration is now Heroic Inspiration: expend it to reroll any one die immediately after rolling it, and use the new roll (it no longer grants advantage). (4) The optional System Shock rule (2014 DMG p.273) is not in the 2024 DMG. (5) Actions: Magic replaces Cast a Spell, Utilize replaces Use an Object, and Influence and Study are new. (6) Unconscious: any attack roll that hits from within 5 feet is a Critical Hit, not only melee; stabilizing uses the Help action. (7) Temporary HP: you choose which set to keep. (8) Damage order has no separate immunity step. (9) Non-proficient weapons impose no Disadvantage. (10) Mage Armor, Shield, Reckless Attack, and Uncanny Dodge quotes updated to 2024 wording. (11) Weapon Mastery properties and the one-spell-slot-per-turn rule are new (Section 4). This reference was re-checked line by line against the 2024 PHB/DMG on 5e.tools; the attack/AC/save math, armor AC values, cover, death saves, natural 20/1, critical dice, two-weapon fighting, unarmed strikes, and Unarmored Defense match 2024.

## Caveats
- **Sources:** Core mechanics here are drawn from the official System Reference Document (SRD 5.1, Wizards of the Coast, Creative Commons) as mirrored at 5thsrd.org and 5e.d20srd.org, plus D&D Beyond forum rulings and the Sage Advice Compendium for edge cases. Spell/feature quotes (Shield, Mage Armor, Uncanny Dodge, Reckless Attack) now use the 2024 Player's Handbook wording as published on 5e.tools; the Damage Rolls quote is from SRD 5.1. Community discussion (D&D Beyond forums, EN World, r/dndnext) was used only to illustrate common confusions, not to establish rules.
- **Instant-death and massive-damage nuance:** the "leftover damage ≥ HP max" instant-death rule is default — the 2024 PHB calls this rule **Massive Damage**. Separately, the 2014 DMG (p.273) had an *optional* rule also named "Massive Damage" that used a System Shock table (Con save when one hit deals half your HP max or more); that optional System Shock rule does not appear in the 2024 DMG, so it is not used in this campaign. The 2024 PHB also adds: taking damage at 0 HP that equals or exceeds your HP maximum kills you.
- **House rules vs. RAW:** Flanking (removed in the 2024 DMG), critical-fumble tables, and "max damage on a crit" are all optional/house rules, explicitly not part of default play. This guide prioritizes rules-as-written.
- **Monsters vs. PCs:** DMs typically have monsters die instantly at 0 HP rather than roll death saves (major villains excepted). Monsters use the flat attack/save modifiers printed in their stat blocks rather than recalculating from ability scores.
- **Unarmed strikes:** deal 1 + Strength modifier bludgeoning damage by default (a flat number, not a die), and you're always proficient with them.
- **The advantage value figure** (~+3.3 average, ~+25 percentage points at 50/50) is a community-computed statistical estimate; the exact benefit varies with the target number you need to roll.