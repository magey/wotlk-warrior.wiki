![UnderConstruction](https://user-images.githubusercontent.com/44882404/119238495-38834380-bb4b-11eb-9623-09d7b81b0f96.png)

- [Preface](#preface)
- [Single roll system](#single-roll-system)
- [Miss](#miss)
- [Dodge](#dodge)
- [Parry](#parry)
- [Expertise](#expertise)
- [Glance](#glance)
  * [Glance Chance](#1-glance-chance)
  * [Glance damage penalty](#2-glance-damage-penalty)
- [Block](#block)
- [Critical Strike](#critical-strike)
- [Crushing Blows](#crushing-blows)
- [Summary](#summary)

# Preface

Everything we know so far about attack tables in Wrath of the Lich King Classic (WotLKC). The basic assumption should be that mechanics are [identical to BCC](https://github.com/magey/tbc-warrior/wiki/Attack-table) unless specifically noted here. All the information in this page is derived from testing done on the beta; you can see the results [here](https://github.com/magey/wotlk-warrior/issues/1) and in other research issues.

**Note:** Weapon skill no longer exists as a stat you can gain from gear/racial passives, so there is no practical way to increase your weapon skill above your max value of `Level*5`. Additionally, the benefits it used to give to glancing blow damage have been normalized and in BCC/WotLKC your weapon skill is always capped at `Level*5` for the purposes of glancing blow damage.

# Single roll system

The outcome of a melee swing is handled as a [single random roll](https://wowwiki-archive.fandom.com/wiki/Talk:Attack_table?diff=prev&oldid=566045) on the server. The result of that roll is compared against the ranges of every possible outcome to determine which outcome has occurred. Example hypothetical level 80 player attacking a level 83 boss:

Outcome|Chance|Roll range
:--|--:|--:
Miss|8.0%|1 - 80
Dodge|6.5%|81 - 145
Parry|14.0%|146 - 285
Glance|24.0%|286 - 525
Block|5.0%|526 - 575
Crit|5.0%|576 - 625
Hit|37.5%|626 - 1000

In this example, one random roll with a possible range of 1 to 1000 is done on the server. The result of this roll is then compared against the ranges in the table to determine the outcome of the swing. The table is ordered by the precedence of the outcomes, which means that increasing higher precedence outcomes will reduce lower precedence outcomes and eventually push them out of the table completely, to maintain a total range of 1 - 1000. To illustrate this, let's imagine the hypothetical boss uses a Shield Block ability which increases their block chance by 100%; the attack table would then look like this:

Outcome|Chance|Roll range
:--|--:|--:
Miss|8.0%|1 - 80
Dodge|6.5%|81 - 145
Parry|14.0%|146 - 285
Glance|24.0%|286 - 525
Block|47.5%|526 - 1000
Crit|0.0%| -
Hit|0.0%| -

Note how block chance has only increased by 42.5%; this is because block's precedence is relatively low and it can only push the outcomes below it to increase its coverage, which it does by using all the remaining space in the table and pushing the crit and hit outcomes out completely.

**Note:** Melee spells (so called yellow attacks, like Bloodthirst or Mortal Strike) use a different roll system / combat table. This wiki page is only applicable to the melee swing table (white hits).

# Miss

The miss formula is identical to the [Beaza formula](https://wowwiki-archive.fandom.com/wiki/Miss?oldid=356356):

>The difference between the attacker’s Attack Rating and the defender’s Defense determines the chance to miss a melee or ranged attack. When a player or mob attacks a player, the chance is a base 5% plus 0.04% per rating difference. Level is not a factor except when attacking a mob level 9 or lower. Miss chance against a low-level mob is a percentage of normal equal to the mob’s level divided by 10. When a player or other mob attacks a mob, the change in miss chance is 0.2% per rating difference if that rating difference is 11 or more. If the rating difference is 10 or less then the change in miss chance is 0.1% per point. If the attacker and defender have the same ratings then of course the total miss chance will be 5%.

Additionally, the hit suppression mechanic that was present in vanilla classic and BCC was removed in WotLK meaning there is no longer a penalty to your +hit% against higher level mobs.

```
If the target is a mob and defense minus weapon skill is 11 or more:
    MissChance = 5% + (TargetLevel*5 - AttackerSkill) * 0.2%

If the target is a mob and defense minus weapon skill is 10 or less:
    MissChance = 5% + (TargetLevel*5 - AttackerSkill) * 0.1%

If the target is a mob below level 10:
    LowLevelMissChance = MissChance * (TargetLevel / 10)

If the target is a player:
    MissChance = 5% + (TargetDefense - AttackerSkill) * 0.04%

If dual wielding:
    DualWieldMissChance = MissChance + 19%
```

Mob miss chance in table form:

ΔLevel|ΔSkill|Miss chance|Hit cap
:---:|:---:|:---:|:---:
0|0|5.0%|5.0%
1|5|5.5%|5.5%
2|10|6.0%|6.0%
3|15|8.0%|8.0%

# Dodge

For high level players and mobs, the dodge formula is identical to the [Beaza formula](https://wowwiki-archive.fandom.com/wiki/Dodge?oldid=347957):

>Finally, the last part of the formula written above takes into account the "level" difference between the defender and the attacker, or to be more precise, the difference between the defender's Defense skill and the attacker's Attack skill, which translates into a Weapon skill for players, and level * 5 for monsters. Each point of Defense over the attacker's Attack skill adds 0.04% Dodge against players and 0.1% against mobs; on the other hand, each point of Defense below the attacker's Attack skill cuts Dodge by 0.04% against players and 0.1% against mobs.

```
If the target is a mob:
    DodgeChance = 5% + (TargetLevel*5 - AttackerSkill) * 0.1%

If the target is a player:
    DodgeChance = PlayerDodge + (PlayerDefense - AttackerSkill) * 0.04%
```

Mob dodge chance in table form:

ΔLevel|ΔSkill|Dodge chance
:---:|:---:|:---:
0|0|5.0%
1|5|5.5%
2|10|6.0%
3|15|6.5%

It's worthwhile to note that for lower level mobs [there seems to be a factor applied to the normal dodge chance](https://github.com/magey/tbc-warrior/issues/56). For example, a level 60 player will see 4% dodge chance instead of 5% when attacking a level 60 mob and 6% instead of 6.5% when attacking a level 63 mob.

# Parry

The parry formula is identical to the vanilla/BCC one:

```
If the target is a mob and defense minus weapon skill is 11 or more:
    ParryChance = 5% + (TargetLevel*5 - AttackerSkill) * 0.6%

If the target is a mob and defense minus weapon skill is 10 or less:
    ParryChance = 5% + (TargetLevel*5 - AttackerSkill) * 0.1%

If the target is a player:
    ParryChance = PlayerParry + (PlayerDefense - AttackerSkill) * 0.04%
```

Mob parry chance in table form:

ΔLevel|ΔSkill|Parry chance
:---:|:---:|:---:
0|0|5.0%
1|5|5.5%
2|10|6.0%
3|15|14.0%

# Expertise

Expertise is a stat introduced in the Burning Crusade which reduces the chance for your attacks to be dodged or parried, unaffected by level or skill/defense differences. Each point of Expertise **skill** reduces dodge/parry chance by `0.25%`, and every `~8.1974973675` Expertise **rating** gives you 1 Expertise **skill** at level 80. Note that currently, the conversion from rating to skill is done in whole skill points, meaning that any fractional part is rounded down; e.g. if you have 163 expertise rating which translates to `~19.8841174` expertise skill, you will effectively gain only 19 expertise skill from it. This truncation behavior in WotLKC is apparently [not true to original WotLK](https://github.com/magey/wotlk-warrior/issues/25) so it might change in a future patch.

Some interesting expertise values at level 80:

Rating|Skill|Reduction|Description
---:|---:|---:|:---
9|1|0.25%|Minimum rating for 1 skill
25|3|0.75%|Racial expertise bonus for Humans
41|5|1.25%|Racial expertise bonus for Orcs/Dwarves
50|6|1.50%|3/3 Vitality
107|13|3.25%|Dodge cap vs. 83 with Orc/Dwarf racial and 2/2 Weapon Mastery
123|15|3.75%|Dodge cap vs. 83 with Orc/Dwarf racial and 3/3 Vitality, Human racial and 2/2 Weapon Mastery
140|17|4.25%|Dodge cap vs. 83 with Human racial and 3/3 Vitality
148|18|4.50%|Dodge cap vs. 83 with 2/2 Weapon Mastery
164|20|5.00%|Dodge cap vs. 83 with 3/3 Vitality, dodge and parry cap vs. 80
214|26|6.50%|Dodge cap vs. 83
369|45|11.25%|Parry cap vs. 83 with Orc/Dwarf racial and 3/3 Vitality
386|47|11.75%|Parry cap vs. 83 with Human racial and 3/3 Vitality
410|50|12.50%|Parry cap vs. 83 with 3/3 Vitality
419|51|12.75%|Parry cap vs. 83 with Orc/Dwarf racial
435|53|13.25%|Parry cap vs. 83 with Human racial
460|56|14.00%|Parry cap vs. 83

**Note:** The skill values in the table above are the values required *on top* of the other sources of Expertise/-Dodge% listed in the Description column; e.g. if you're an Orc with 2/2 Weapon Mastery you will have 5 Expertise on your character sheet from your racial, Weapon Mastery will not show because it gives straight -Dodge%, and you will need an additional 13 expertise skill for 18 skill total to be dodge capped vs. 83 mobs/bosses.

# Glance

Glancing blow formulas are different from vanilla but identical to BCC for both chance and damage penalty:

###  1. Glance Chance

```
GlanceChance = MAX(0, 6% + (TargetLevel*5 - AttackerSkill) * 1.2%)
```

###  2. Glance damage penalty

The damage penalty is determined with a random roll in a range calculated as follows:

```
SkillDiff = TargetLevel*5 - AttackerSkill

If defense minus weapon skill is 11 or more:
    LowEnd = MAX(0.01, MIN(1.4 - 0.05 * SkillDiff, 0.91))
    HighEnd = MAX(0.2, MIN(1.3 - 0.03 * SkillDiff, 0.99))

If defense minus weapon skill is 10 or less (this is the old Beaza formula):
    LowEnd = MAX(0.01, MIN(1.3 - 0.05 * SkillDiff, 0.91))
    HighEnd = MAX(0.2, MIN(1.2 - 0.03 * SkillDiff, 0.99))
```

It then averages out over multiple hits to the value:

```
GlanceAveragePenalty = (LowEnd + HighEnd) / 2
```

And in table form:

ΔLevel|ΔSkill|Glance chance|Glance penalty (avg)
:---:|:---:|:---:|:---:
0|0|6.0%|5.0%
1|5|12.0%|5.0%
2|10|18.0%|15.0%
3|15|24.0%|25.0%

# Block

The block formula is identical to the [Beaza formula](https://wowwiki.fandom.com/wiki/Block?diff=prev&oldid=349026):

>The base chance to block an attack is 5% and this is modified by a factor of the rating difference between the attacker's weapon skill and the defender's defense. Each point of difference adjusts the base chance by 0.1% if the target is a mob and 0.04% if the target is a player. Mobs level 9 and lower do not block as frequently, just as they are not missed as frequently as they should be. Also, mobs cannot block more than 5% of attacks regardless of rating difference.

```
If the target is a mob:
    BlockChance = MIN(5%, 5% + (TargetLevel*5 - AttackerSkill) * 0.1%)

If the target is a player:
    BlockChance = PlayerBlock + (PlayerDefense - AttackerSkill) * 0.04%
```

Mob block chance in table form:

ΔLevel|ΔSkill|Block chance
:---:|:---:|:---:
0|0|5.0%
1|5|5.0%
2|10|5.0%
3|15|5.0%

# Critical Strike

The critical strike formula is identical to the [Beaza formula](https://wowwiki.fandom.com/wiki/Critical_strike?diff=prev&oldid=349108):

>When the target is a mob and attack rating minus defense is less than 0, the change is critical hit chance is 0.2% per point of difference. If the target is not a mob or the rating difference is above 0 then the critical hit chance is adjusted 0.04% per point of difference.

```
If the target is a mob and weapon minus defense skill is less than 0:
    CritChance = AttackerCrit + (AttackerSkill - TargetLevel*5) * 0.2%

If the target is a mob and weapon minus defense skill is above or equal to 0:
    CritChance = AttackerCrit + (AttackerSkill - TargetLevel*5) * 0.04%

If the target is a player:
    CritChance = AttackerCrit + (AttackerSkill - TargetDefense) * 0.04%
```

Skill-diff-based crit modifier in table form:

ΔLevel|ΔSkill|Modifier
:---:|:---:|:---:
0|0|0.0%
1|5|-1.0%
2|10|-2.0%
3|15|-3.0%

Additionally, when fighting +3 level mobs there's a flat **-1.8%** suppression placed on your total crit chance gained from auras. Auras in this context are talents such as Cruelty or Axe Specialization, gear that gives crit rating through `Equip:` effects, buffs that increase you crit rating or chance like Rampage or Leader of the Pack, and consumables such as crit rating food. It does not include crit gained indirectly through Agility, neither base Agility nor Agility from gear.

If you don't have any crit from auras you are not affected by this, but still affected by the -3% modifier due to skill/defense difference described in the table above. Realistically, you will most likely have at least 2% crit from auras through one of the sources mentioned above even while leveling past level 10 (think 2/5 Cruelty) and certainly at level 80, putting your total crit modifier against +3 level mobs at **-4.8%**.

# Crushing Blows

A crushing blow is an attack that can only be performed by a creature on a player and deals 150% the damage of a normal attack. The condition for a creature to perform a crushing blow before WotLK was a weapon skill/defense difference larger than 15, with the player defense for the purpose of this calculation capped at level*5, translating to a mob 3 levels higher (ignoring non maxed-out player defense). Due to this behavior crushing blows were a concern in previous expansions as all boss mobs are +3 levels.

In WotLK the condition was changed and now requires a weapon skill/defense difference of **20 points**, meaning a mob 4 levels higher, and so crushing blows are largely irrelevant in WotLK for all practical purposes. You might still encounter them while leveling or with severely under-skilled base defense, but during normal play at level 80 vs level 83 mobs with maxed base defense they will not occur, barring any debuffs that might reduce your defense skill like Unbalancing Strike. Note however, that although defense for this calculation is capped at level*5 it does include bonus defense, so as long as you have at least 396 defense from a combination of base defense + defense from gear after the effects of the debuff are accounted for then you will still not experience crushing blows.

# Summary

All outcomes combined into one table:

ΔLevel|Miss%|HitCap%|Dodge%|Parry%|Glance%|GlanceDmg|Block%|CritSupp%
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
0|5.0%|5.0%|5.0%|5.0%|6%|5%|5%|0.0%
1|5.5%|5.5%|5.5%|5.5%|12%|5%|5%|-1.0%
2|6.0%|6.0%|6.0%|6.0%|18%|15%|5%|-2.0%
3|8.0%|8.0%|6.5%|14.0%|24%|25%|5%|-4.8%
