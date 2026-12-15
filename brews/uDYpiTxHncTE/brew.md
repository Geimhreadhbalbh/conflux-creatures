 # Appendix C: Conditions
 Conditions alter a creature’s capabilities in a variety of ways and can arise as a result of a spell, a class feature, a monster’s attack, or other effect. Most conditions, such as Blinded, are impairments, but a few, such as Invisible, can be advantageous.

A condition lasts either until it is countered (the prone condition is countered by standing up, for example) or for a duration specified by the effect that imposed the condition. Unless otherwise specified, all conditions on a creature end on a creature when it dies.

If multiple effects impose the same condition on a creature, each instance of the condition has its own duration, but the condition’s effects don’t get worse. A creature either has a condition or doesn’t.

If a condition allows successive saving throws to end the effect, it is marked **Save Ends**, the details of which are at the end of this section.

The following definitions specify what happens to a creature while it is subjected to a condition.



<!-- 
To Do
Update Choking/Suffocating to 5.5
Update Invisible/Hidden to 5.5

-->

{{note
##### Design Note
There are a lot of rules here, but as a DM you don't need to memorize them to use them effectively. Most of this section is intended as a quick reference for you to refer to when an edge case arises in the course of play.

There are a number of new conditions presented here, which are meant to be intuitable by those fluent in 5e, but are presented in detail with clarifications for your reference.

There have also been minor changes made to existing conditions to resolve unintuitive outcomes in edge cases, most notably with the Invisible condition.

Players will benefit from familiarity with the ways to end conditions, which are largely drawn from Rules as Written and simply gathered together for easy reference here.
}}





### Save Ends
Many conditions that last more than a single round of combat allow the affected creature to repeat the saving throw to resist it on each of its turns, ending the effect on a success. 

Such conditions are tagged as Save Ends, and specify either that the saving throw is repeated at the start of the affected creature's turn (Save Ends at start of turn) or at the end of the affected creature's turn (Save Ends at end of turn).



{{toc,

- #### [{{ Attached}}{{ 2}}](#p2)
- #### [{{ Banished}}{{ 2}}](#p2)
- #### [{{ Bleeding}}{{ 2}}](#p2)
- #### [{{ Blinded}}{{ 2}}](#p2)
- #### [{{ Burning}}{{ 2}}](#p2)
- #### [{{ Charmed}}{{ 2}}](#p2)
- #### [{{ Choking}}{{ 2}}](#p2)
- #### [{{ Confused}}{{ 3}}](#p3)
- #### [{{ Contamination}}{{ 3}}](#p3)
- #### [{{ Cursed}}{{ 4}}](#p4)
- #### [{{ Dazed}}{{ 4}}](#p4)
- #### [{{ Deafened}}{{ 4}}](#p4)
- #### [{{ Diseased}}{{ 4}}](#p4)
- #### [{{ Dominated}}{{ 4}}](#p4)
- #### [{{ Exhaustion}}{{ 4}}](#p4)
- #### [{{ Flanked/Flanking}}{{ 5}}](#p5)
- #### [{{ Frightened}}{{ 5}}](#p5)
- #### [{{ Grappled}}{{ 5}}](#p5)
- #### [{{ Hidden}}{{ 6}}](#p6)
- #### [{{ Incapacitated}}{{ 6}}](#p6)
- #### [{{ Invisible}}{{ 6}}](#p6)
- #### [{{ Levitating}}{{ 6}}](#p6)
- #### [{{ Limb Damage}}{{ 7}}](#p7)
- #### [{{ Paralyzed}}{{ 7}}](#p7)
- #### [{{ Petrified}}{{ 7}}](#p7)
- #### [{{ Poisoned}}{{ 7}}](#p7)
- #### [{{ Possessed}}{{ 7}}](#p7)
- #### [{{ Prone}}{{ 7}}](#p7)
- #### [{{ Reduced Statistics}}{{ 8}}](#p8)
- #### [{{ Restrained}}{{ 8}}](#p8)
- #### [{{ Stunned}}{{ 8}}](#p8)
- #### [{{ Suffocating}}{{ 8}}](#p8)
- #### [{{ Swallowed}}{{ 8}}](#p8)
- #### [{{ Temporary Hit Points}}{{ 8}}](#p8)
- #### [{{ Turned}}{{ 9}}](#p9)
- #### [{{ Unconscious}}{{ 9}}](#p9)
- #### [{{ Weakened}}{{ 9}}](#p9)
}}






\page


### Attached
A creature that is Attached to an object or another creature is moved with that object or creature whenever it moves. Any effect that could be used to Grapple a creature can be used to Attach to a creature too large for the Grappler to grapple.

**Ending the Attached Condition.** Any effect that ends the Grappled condition can also end the Attached condition. The DC to remove an Attached creature is noted as its Remove DC.

**Releasing an Attachment.** An Attached creature can end that condition on its turn, with no action required.


### Banished
A Banished creature disappears to another plane or demiplane. When the effect ends, the creature reappears in the nearest unoccupied space to the space it disappeared from.

### Bleeding
A Bleeding creature loses the specified amount of hit points at the beginning of each of its turns, i.e a creature that is "Bleeding (1d4)" loses 1d4 hit points at the beginning of each of its turns. 

**Hit Point Loss.** Hit point loss represents loss of vital fluids, and is distinct from damage. Unless otherwise specified, it can't be resisted or reduced in any way. It has no effect on creatures with 0 hit points. 

**Creatures Without Blood.** Creatures that do not have blood or some equivalent vital fluid are immune to any effect that directly causes Hit Point Loss.

**Separate Sources of Wounds.** If a creature that is already Bleeding would suffer a wound from a different source, the wound with the higher Hit Point Loss value overrides that with the lesser value.

**Stacking Bleed.** Rarely, some effects may cause a creature to accrue multiple instances of the Bleeding condition, and will specify if this is the case. Stacking wounds of the same value count as a single instance of the Bleeding condition with a Hit Point Loss value equal to their total cumulative Hit Point Loss value.

**Ending the Bleeding Condition.** The Bleeding condition ends for a creature that regains any hit points.

Additionally, as an action, a creature may attempt a DC 12 Wisdom (Medicine) check to stanch the wounds of a Bleeding creature, ending the effect on a success.



### Blinded
A Blinded creature can’t see and automatically fails any ability check that requires sight.
Attack rolls against the creature have advantage, and the creature’s attack rolls have Disadvantage. 

**Ending the Blinded Condition.** Spells such as Lesser Restoration, Greater Restoration, and Mass Heal can end the Blinded condition on a creature. 

**Blindness Due to Damaged Eyes.** A creature that is Blinded due to a lack of functional eyes remains Blinded until its eyes are restored.


\column





### Burning
A Burning creature is on fire, and takes the specified amount of fire damage at the beginning of each of its turns, i.e. "Burning (1d10).

**Separate Sources of Burning.** If a creature that is already Burning would gain the Burning condition from another source, the condition with the higher Burning value overrides that with the lesser value.

**Ending the Burning Condition.** The creature or a creature that can reach it may smother the flames as an action, ending the Burning condition for that creature. A Burning creature that is doused in water, that takes any cold damage, or that is in an airless environment, such as a bag of holding, has the condition immediately end for it.





### Charmed
A Charmed creature can’t attack the charmer or target the charmer with harmful abilities or magical effects, and generally treats the charmer as an allied creature. The charmer has advantage on any ability check to interact socially with the Charmed creature.

**Ending the Charmed Condition.** Spells such as Greater Restoration, Dispel Good and Evil, and Power Word: Heal can end the Charmed condition on a creature. Charmed creatures often, though not always, make a saving throw to end the condition whenever they take damage.

### Choking
A Choking creature can't breathe. When a Choking creature runs out of breath, or if becomes is unable to hold its breath, it begins Suffocating.

**Holding Breath.** A creature that is not Unconscious can hold its breath for a number of minutes equal to 1 + its Constitution modifier (minimum of 30 seconds). Unless otherwise specified, a creature that begins Choking is assumed to reflexively hold its breath.

**Speaking and Casting Spells With Verbal Components.** A creature that speaks or casts a spell with a verbal component while holding its breath loses its held breath and immediately begins Suffocating. 

Effects that impede speech, such as strangulation or a coughing fit, also prevent casting spells with a verbal component.

**Ending the Choking Condition.** The Choking condition is often imposed by another ongoing effect, such as the Grappled or Poisoned conditions, or by an environmental effect, such as being submerged in water. In these instances, the Choking condition persists until the effect causing it ends. When a creature suffers the Choking condition without an ongoing effect imposing it, spells such as Lesser Restoration, Greater Restoration, or Power Word: Heal, and class features such as the Paladin's Lay On Hands ability can end the Choking condition on a creature.



\page



### Confused
A confused creature acts in an uncontrolled manner. It is unable to take reactions rolls a d10 at the start of each of its turns to determine its behavior for that turn.

##### Confused Behavior
| #<div style="width:28px"></div> | Confused Behavior|
|:----:|:-------------|
| 1  | The creature uses all its movement to move in a random direction. To determine the direction, roll a d8 and assign a direction to each die face. The creature doesn’t take an action this turn. |
| 2-6  | The creature doesn't move or take actions this turn. |
| 7-8 | The creature uses its action to make a melee attack against a randomly determined creature within its reach. If there is no creature within its reach, the creature does nothing this turn. |
| 9-10 | The creature can act and move normally. |

{{note
##### Variant: Chaotic Confusion
RAW confusion is mostly just a very slow, bookeeping-heavy way to skip a creature's turn. At DM discretion, the following table may be used instead of the one above:



}}




##### Confused Behavior (Chaotic Variant)
| # <div style="width:22px"></div> | Confused Behavior|
|:-----:|:----|
| 1  | The creature falls prone and ends its turn without taking an action. |
| 2  | The creature uses its action to fling a weapon or spell focus it is wielding, making an Improvised Ranged Weapon Attack against a creature of its choice in range. A creature not wielding a weapon or spell focus may instead throw any item it is carrying.|
| 3 | Before taking an action, the creature falls prone and must use all its movement to crawl in a random direction. |
| 4 | Before taking an action, the creature must use all its movement to run in a random direction. |
| 5 | Before taking an action, the creature must use half of its movement to run in a random direction. |
| 6 | The creature does not add its proficiency bonus to attacks it makes this turn, and cannot cast spells of 1st level or above. |
| 7 | If the creature chooses targets for an attack or effect, the targets are determined at random from those in range. If the creature casts a spell that affects an area centered on a point, the spell's area scatters 1d6 x 5 feet in a random direction before taking effect. |
| 8 | The creature has disadvantage on Intelligence and Wisdom saving throws until the beginning of its next turn. |
| 9-10 | The creature can act and move normally. |




\column


### Contamination

Arcane radiation and eldritch pollutants can disrupt and warp a creature, causing a condition called Contamination which accrues in six levels with cumulative effects. A Contaminated creature is a creature with one or more levels of Contamination.

**Resting While Contaminated.** When a character with one or more Contamination Levels completes a Long Rest, roll 1d20. On a 1, they gain a Contamination Level.


| Level | Symptoms|
|:-----:|:----|
| 1  | None |
| 2  | Hit Points regained from expending Hit Dice halved |
| 3  | No Hit Points regained at the end of a Long Rest |
| 4  | You have the Weakened condition |
| 5  | You have the Dazed condition |
| 6  | Monstrous Transformation! |


**Mutations.** In addition to suffering symptoms, each time a character gains
a contamination level, it rolls 1d6. If the result is equal to or less than the character’s current contamination level the creature gains a mutation. The Game Master may choose the mutation, or determine it randomly by rolling 1d20 on the Mutations Table in Appendix C of Dungeons of Drakkenheim (p. 223), or by rolling 1d100 on the Mutations Table in Monsters of Drakkenheim (p. 368). If the result is the same as a mutation affecting the creature currently, the GM chooses a different one or rolls again.

**Removing Contamination.** Contamination can be removed only by specific healing magic, such as the Purge Contamination spell found in the Appendix D of Dungeons of Drakkenheim. It is not removed by death. The Heal spell can additionally remove all contamination levels and mutations from a contaminated character. A corpse that is resurrected has its Contamination Level reduced by 1.

Any efect which removes one or more contamination levels also removes one randomly determined mutation. All mutations are removed if a creature's contamination level is reduced below 1.

**Dying While Contaminated.** A Contaminated Humanoid that dies reanimates after 24 hours as a Haze Husk, or as a Haze Wight if it has six or more Hit Dice. 

**Monstrous Transformation!** A creature whose Contamination Level reaches 6 or higher permanantly and irreversably transforms into a horrific monster under the GM's control over the course of 1 round.

\page


### Cursed
A Cursed creature suffers the effects of the curse it is afflicted with. Unless specified otherwise, curses typically last until removed, and do not end on a creature that dies. A creature may be afflicted with multiple different curses simultaneously. Some curses have an additional effect that happens when the curse is removed.

**Ending the Cursed Condition.** Spells such as Remove Curse and Greater Restoration can end one curse affecting a creature. 


{{note
##### Variant: Variant: Persistent Curses
At DM discretion, a curse may require magic of a specific level to remove, require a skill check against a set DC in a manner similar to the Dispel Magic Spell, or require a specific procedure to remove the curse.

}}




### Dazed
A dazed creature can only do one of the following things on their turn: move, use an action, or use a bonus action. If a creature becomes dazed during their turn, their turn ends. 

**Extra Actions while Dazed.** When a dazed creature is affected by a spell or effect that gives them an extra action on their turn (like the haste spell or the fighter’s Action Surge feature), they can still take this extra action, in addition to the movement, action, or bonus action allowed by the dazed condition.

**Immunity to the Dazed Condition.** A creature that is immune to the Paralyzed or Stunned condition also has immunity to the dazed condition.

**Ending the Dazed Condition.** Any effect that ends the Paralyzed or Stunned condition can also end the Dazed condition.



### Deafened
A deafened creature can’t hear and automatically fails any ability check that requires hearing.

**Ending the Deafened Condition.** Spells such as Lesser Restoration, Greater Restoration, and Mass Heal can end the Deafened condition on a creature. 

{{note
##### Variant: Debilitating Deafness
At DM discretion, a Deafened creature that attempts to cast a spell with a verbal component may first need to roll a d20. On a roll of 1-10, the Deafened creature's action is wasted and the spell does not take effect or expend a spell slot.

}}

\column



### Diseased
A Diseased creature suffers the effects of the disease it is afflicted with. A Diseased creature may be afflicted with multiple different diseases simultaneously.

**Ending the Diseased Condition.** Unless otherwise specified, spells such as Lesser Restoration and class features such as the Paladin's Lay On Hands ability can end one disease affecting a creature. At DM discretion, nonmagical means specific to the disease and setting may be able to end it.   

### Dominated
A creature that is Dominated is Charmed and must follow the verbal or telepathic commands of the creature Dominating it to the best of its ability. If given no commands, the Dominated creature attempts to protect itself and the creature Dominating it. Any ability that allows a creature to resist or ignore the effects of the Charmed condition also applies to the Dominated condition.

**Ending the Dominated Condition.** Any effect that ends the Charmed condition can also end the Dominated condition.




### Exhaustion
Some effects, such as starvation, sleep deprivation, and the long-term effects of freezing or scorching temperatures, can lead to a special condition called Exhaustion. 

**Exhaustion Levels.** This condition is cumulative. Each time you receive it, you gain 1 Exhaustion level unless otherwise stated. You die if your Exhaustion level is 6.

**D20 Tests Affected.** When you make a D20 Test, the roll is reduced by 2 times your Exhaustion level.

**Speed Reduced.** Your Speed is reduced by a number of feet equal to 5 times your Exhaustion level.



**Removing Exhaustion.** An effect that removes Exhaustion, such as the Greater Restoration spell, reduces its level as specified in the effect’s description. The condition ends for a creature if its Exhaustion Level is reduced to 0.
:
Finishing a Long Rest reduces a creature’s Exhaustion Level by 1, provided that the creature has also ingested some food and drink.


**Dying while Exhausted.** Exhaustion is not removed by death. A creature that is resurrected has its Exhaustion Level reduced by 1.

\page




### Flanked/Flanking
A creature is Flanked if two enemies that can see it are adjacent to it and positioned on opposite sides of it. The two enemies are described as Flanking the Flanked creature. An Incapacitated creature cannot flank.

Typically, this condition has no mechanical impact on its own and can be safely ignored, but some abilities may interact with it, and there are variant rules available for making it more prominent in your games.

**Why Use Flanking?** The design intent of the variant flanking rules presented here is to incentivize tactical movement and positioning; this can be valuable if your games feature dynamic combats with lots of movement, but will likely add little if your combats tend toward static dogpiles, or if you primarily run Theater of the Mind combat. 

{{note
##### Variant: Flanking for Advantage
Under this rule found in the 2014 D&D 5e DMG, Flanking creatures have advantage on attacks against creatures Flanked by them. 

**Design Notes:** Don't use this. Advantage is the primary reward mechanic in D&D 5e, and this rule undermines the players' incentive to use their own abilities and to engage with the world.

##### Variant: Flanking for +1
Under this rule, Flanking creatures gain +1 to attack rolls made against a creature they are Flanking.

**Design Notes:** This has the advantage of not being game-warping in the way that Flanking for Advantage can be, with the downside of introducing a static modifier, which has some friction with the design aesthetics of 5e.

##### Variant: Flanking to Help
Under this rule, a creature that hits a target it is Flanking with a melee attack can use its bonus action on that turn to take the help action, granting a friendly creature that is Flanking the same target advantage on the next attack it makes against that target

**Design Notes:** This is somewhat similar to Flanking for Advantage, but adds an action cost, an additional condition that must be met to trigger it, and grants advantage to only a single attack per turn. 

The intent is that this should avoid overshadowing class-based and situational means of gaining advantage.



}}








### Frightened
A Frightened creature has disadvantage on ability checks and attack rolls while the source of its fear is within line of sight.

The creature can’t willingly move closer to the source of its fear. Unless specified otherwise, a Frightened creature does not need to flee from the source of its fear.

**Line of Sight.** A source of fear is within a Frightened creature's line of sight if an unobstructed line could be drawn between them, even if the Frightened creature cannot see it. While within the Frightened creature's Line of Sight, the source of fear cannot be Hidden from that creature.

**Ending the Frightened Condition.** Spells such as Heroism, Calm Emotions, Beacon of Hope, Greater Restoration, and Power Word: Heal can end the Frightened condition on a creature.  






### Grappled
A Grappled creature’s speed becomes 0, and it can’t benefit from any bonus to its speed. The condition ends if the grappler is Incapacitated (see the condition). 

**Dragging a Grappled Creature.** A creature may move a Grappled creature with it when it moves. If the Grappled creature is within one size category of the grappler, the grappler moves at half its speed when doing so.

**Reorienting a Grapple.** A grappler may move around a creature Grappled by it while maintaining its grapple, requiring no extra movement to do so.

**Size Disparities.** Unless otherwise stated, a creature may Grapple a creature up to one size larger than it. A creature at least one size larger than the creature grappling it may attempt to escape the Grapple as a Bonus Action.

**Grappling with Reach.** Grappled creatures always count as being within 5 feet of the creature Grappling them .

**Ending the Grappled Condition.** As an action, a creature may attempt to escape a Grapple, making a Strength (Athletics) or Dexterity (Acrobatics) check against the Grapple's Escape DC. If no DC is specified, the check is instead contested by the grappler with a Strength (Athletics) check of its own. 

**Forced Movement and Teleportation.** Forced movement and teleportation can break grapples. If an effect removes the grappled creature from the reach of the grappler or grappling effect, the grapple ends. If an effect moves the grappler to a space where it cannot reach the grappled creature, the grapple ends. If an effect moves the grappler to a space where it can still reach the grappled creature, the grappled creature is moved the same distance in the same direction, if possible.

**Grappling a Willing Creature.** Attempts made to Grapple a willing creature succeed automatically. A willing, conscious creature can be dragged with no additional movement cost.

**Multiple Grapplers.** If a creature is Grappled by multiple grapplers, each creature grappling it may contest the check. On a successful check, the creature is no longer Grappled.

**Grappling Multiple Creatures.** A creature that is grappling one or more creatures may attempt to grapple another creature as long as it has an appendage available that could grapple that creature. A creature grappling multiple creatures suffers no additional penalties.


**Releasing a Grapple.** A creature may release a creature it has grappled with no action required on its turn.


\page




### Hidden
Hidden is a condition that describes a relationship between one creature that is not clearly seen by another and has successfully Hidden from it, typically by taking the Hide action.

**Hiding.** A creature that takes the Hide action makes a Dexterity (Stealth) check, becoming Hidden from any creature that cannot clearly see it whose Passive Perception the hiding creature rolled higher than. 

A creature that has disadvantage on Wisdom (Perception) checks, such as a creature in complete darkness navigating by Darkvision alone, suffers a -5 penalty to its Passive Perception.

The GM decides whether one creature can clearly see another, but most usually becoming Hidden from a creature requires the hiding creature to be Heavily Obscured the creature it wishes to hide from.


**Obscurement.** An area is Lightly Obscured if some effect limits the ability of creatures to see through it, such as dim light, patchy fog, or moderate foliage. An area is Heavily Obscured when an effect blocks vision entirely, such as darkness, opaque fog, or dense foliage. 

One creature can also be obscured from another by a situational effect that does not apply to a wider area, such as cover.

**Hiding Creatures with Special Senses.** At DM discretion, the conditions for being obscured can change depending on the primary senses of the creature one is hiding from.

**Attacking While Hidden.** Unless otherwise specified, you cease to be Hidden from every creature you are Hidden from after you make an attack. 

A creature that exits cover in combat to approach a creature it is Hidden from will generally be seen. At DM discretion, a Hidden creature might be able to complete its approach before being spotted, allowing it to make one attack with advantage against a creature it is Hidden from.


**Ending the Hidden Condition.** You immediately cease to be Hidden from any creature that can clearly see you. 


### Incapacitated
An Incapacitated creature can’t take Actions, Bonus Actions, or Reactions. It does not impose disadvantage on hostile ranged attackers within 5 feet of it.




\column



### Invisible
An invisible creature impossible to see without the aid of magic or a special sense. The creature counts as Heavily Obscured from each creature that can't see it, and can attempt to hide without any other obscurement. 

**Hiding While Invisible.** Dexterity (Stealth) checks made to hide while Invisible have advantage. Wisdom (Perception) checks made to detect a Hidden creature that is Invisible have disadvantage.

**Detecting Invisible Creatures.** Creatures in D&D are exceptionally aware of their surroundings. A creature that turns Invisible is not automatically Hidden, and its position remains known by each creature it is not Hidden from, even if it moves, as creatures track its position by sound, shifting air currents, tiny visual clues, or by means of other senses. 

**Attacks of Opportunity.** Attacks of Opportunity can be made only against a creature the attacker can see, and thus ordinarily can't be made against Invisible creatures.

**Unseen Attackers.** Invisible creatures are typically unseen by the creatures around them. Attack rolls made against a creature that cannot see the attacker have advantage, and attack rolls made against a creature the attacker cannot see have disadvantage.

**Special Senses.** Creatures with Blindsight and Truesight ignore the effects of Invisibility within the range of their special senses, as do creatures with Tremorsense if the Invisible creature and the creature with Tremorsense are in contact with the same contiguous surface, most commonly the ground.

**Hiding From Creatures with Mixed Senses.** When an Invisible creature attempts to Hide from a group of creatures that possess different senses, it makes a separate check without advantage to Hide from creatures that ignore its Invisibility.


### Levitating
A levitating creature is suspended weightlessly; it does not fall if unsupported, and cannot use its speed to walk, but can use special movement types available to it such as flying, and can drag itself as though it were climbing along any surface or object it can reach.

**Ending the Levitating Condition.** The Levitating condition is typically imposed by a spell or environmental effect, and typically ends when the spell or environmental effect ends for the creature, or when the creature leaves the spell or effect's area of influence.

> **Variant: Air-Swimming.** At DM discretion, a Levitating creature may use its action to propel itself 5 feet through the air.


\page





### Limb Damage
Certain effects may cause a creature to temporarily or permanently lose the use of a limb, causing the following effects (assuming roughly humanoid anatomy).

| Limb | Effect |
|:----:|:-------------|
| One Leg  | The creature has its movement reduced by 10 |
| Both Legs  | The creature falls Prone, has its movement reduced by 10, and can't stand. |
| One Arm | The creature has disadvantage with attacks using two-handed weapons, and can't wield a shield and weapon or two weapons simultaneously. |
| Both Arms | The creature can't wield weapons or shields, and can't activate magic items that require the use of hands. |





### Paralyzed
A Paralyzed creature is Incapacitated (see the condition), can’t move or speak, and automatically fails Strength and Dexterity saving throws. 

**Attacking Paralyzed Creatures.** Attack rolls against the creature have advantage. Any attack, melee or ranged, that hits the creature is a critical hit if the attacker is within 5 feet of the creature. Melee attacks made from more than 5 feet away are not automatic critical hits.

**Ending the Paralyzed Condition.** Spells such as Lesser Restoration, Freedom of Movement, Greater Restoration, or Power Word: Heal can end the Paralyzed condition on a creature






### Petrified

A Petrified creature is transformed, along with any nonmagical object it is wearing or carrying, into a solid inanimate substance, such as stone, salt, ice, or gold. Its weight increases by a factor of ten, and it ceases aging.
* The creature is incapacitated (see the condition), can’t move or speak, and is unaware of its surroundings.
* Attack rolls against the creature have advantage.
* The creature automatically fails Strength and Dexterity saving throws.
* The creature has resistance to all damage.
* The creature is immune to poison and disease, although a poison or disease already in its system is suspended, not neutralized.

**Ending the Petrified Condition.** Spells such Greater Restoration


\column



### Poisoned
A Poisoned creature has disadvantage on attack rolls and ability checks.

**Ending the Poisoned Condition.** Spells such as Lesser Restoration and class features such as the Paladin's Lay On Hands ability can end one Poison affecting a creature.  




### Possessed
When a creature or object becomes Possessed, the possessing creature (hereafter referred to as a "spirit") is removed from play; it can't be affected or harmed by any means unless otherwise stated, and it can't take actions, bonus actions, or reactions. 

**Possessing a Creature.** The body of a Possessed creature or object is controlled by the spirit possessing it, and can use any of the abilities normally available to the creature. Unless otherwise stated, the possessing spirit gains no special insight into a Possessed creature's thoughts or memories.


**Ending the Possessed Condition.** In addition to any other means specific to a given spirit, the following means can be used to end the Possessed condition on a creature or object. When a creature or object ceases to be Possessed, the possessing spirit is expelled into the nearest unoccupied space.
* The Ceremony spell may be used to perform an exorcism on a Possessed creature or object the spell caster can see within 15 feet. Upon casting, the spirit must succeed on a Charisma saving throw against the spell caster's Save DC or be expelled from the Possessed creature or object.
* The Banishment spell may target a spirit Possessing a creature or object in its range. A spirit that fails a saving throw against it immediately ends any Possession it is imposing, in addition to the spells other effects.
* The Dispel Good and Evil spell expels any spirit Possessing its target.
* Any effect that imposes the Turned condition affects possessing spirits as though they were in the space of the creature or object Possessed by them. A spirit that is Turned is immediately expelled from any creature or object it is Possessing.  


**Releasing a Possessed Creature or Object.** Unless otherwise stated, a possessing spirit may release a creature or object Possessed by it at any time, with no action required.



\page




### Prone
A prone creature’s only movement option is to crawl, which it can do at half its walk speed unless otherwise noted. When a flying creature falls Prone, it immediately falls 500 feet, then if it is still airborne the Prone condition ends for it.

**Attacking While Prone.** A Prone creature has disadvantage on attack rolls.

**Attacking a Prone Target.** Attacks made against a Prone creature have advantage if the attacker is within 5 feet of the creature. Attacks made against a Prone creature have disadvantage if the attack is not within 5 feet of the creature. 

**Ranged Attacks Made Near a Prone Enemy.** A prone creature imposes disadvantage on ranged attacks made by hostile creatures within 5 feet of it as normal. 

**Ending the Prone Condition.** A Prone creature may spend half its ordinary walking speed to stand, thus ending the prone condition. A creature within 5 feet of a Prone creature may help the Prone creature to its feet as an action.




### Reduced Statistics
Unless otherwise stated, a creature that has one of its statistics reduced to 0 suffers an effect associated with that statistic from the following table:

| Statistic | Effect |
|:----:|:---------|
| STR  | The creature's speed becomes 0 and it can't make attacks. |
| DEX  | The creature's speed becomes 0 and attack rolls against the creature have advantage. Any attack, melee or ranged, that hits the creature is a critical hit if the attacker is within 5 feet of the creature. |
| CON | Death |
| INT | The creature is Unconscious and in a catatonic, coma-like state. |
| WIS | The creature is Unconscious and beset by terrible nightmares. |
| CHA | The creature becomes perfectly indifferent to everything, takes no action in pursuit of any goal, and moves only if pushed. |

**Reduced Constitution and Hit Points.** Temporary reductions to a creature's Constitution score do not affect its current or maximum hit points. Indefinite reductions to a creature's Constitution score are applied to its maximum hit points when it completes a Long Rest.

**Ending the Reduced Statistics Condition.** In addition to any other means specified, any reduction to one of a creature's ability scores can be ended with the Greater Restoration spell.

\column



### Restrained
A Restrained creature’s speed becomes 0, it can’t benefit from any bonus to its speed, and it has disadvantage on Dexterity saving throws.

**Attacking a Restrained Creature.** Attack rolls against the Restrained creature have advantage, and the Restrained creature’s attack rolls have disadvantage.

**Ending the Restrained Condition.** As an action, a Restrained creature may attempt to escape an effect restraining it, making a Strength (Athletics) or Dexterity (Acrobatics) check against the restraint's Escape DC. 

Any effect that could end the Grappled condition, such as teleportation, forced movement, or spells such as Freedom of Movement, can also end the condition.


### Stunned
A Stunned creature is Incapacitated (see the condition), can’t move, and can speak only falteringly. The creature automatically fails Strength and Dexterity saving throws.

**Attacking a Stunned Creature.** Attack rolls against the Stunned creature have advantage.

**Ending the Stunned Condition.** Spells such as Greater Restoration can end the Stunned condition on a creature.




### Suffocating
When a creature that is Choking runs out of breath or loses its held breath, it begins Suffocating. A Suffocating creature can survive for a number of rounds equal to its Constitution modifier (minimum of 1 round). At the start of its next turn, it drops to 0 hit points and begins Dying, and it can’t regain hit points or be stabilized until it can breathe again.

For example, a creature with a Constitution of 14 can hold its breath for 3 minutes. If it starts suffocating, it has 2 rounds to reach air before it drops to 0 hit points.




\page




<!-- Use art from Mutual Destruction for this when there's a space for it -->
### Swallowed
A swallowed creature is trapped inside the creature or effect that swallowed it. Its movement becomes 0, it moves with the creature swallowing it.

**Vision While Swallowed.** The space inside a Swallowing effect is typically dark unless illuminated by some internal source.

**Restraint While Swallowed.** A creature Swallowed by a creature or effect less than three size categories larger than it is Restrained.

**Damage From Inside.** Damage a creature is dealt from an effect that originates inside of it ignores the creature's damage resistances and immunities.

**Saving Throws From Inside.** A creature automatically fails any Dexterity saving throw from an effect that originates inside of it, and has disadvantage on any Constitution saving throws from such an effect.

**Ending the Swallowed Condition.** If an escape DC is noted, it indicates that some portion of the creature is within reach of some means of exiting the space it is Swallowed in. 

In such cases, a creature may end the Swallowed condition on itself or on a creature Swallowed by a creature or effect within 5 feet as an Action with a successful Strength (Athletics) or Dexterity (Acrobatics) check.

When the Swallowed condition ends for a creature, it emerges prone in the nearest unoccupied space.

**Teleportation.** A swallowed creature that teleports out of the space it is swallowed in has the condition end for it.

**Releasing a Swallowed Creature.** As a Reaction when a creature is dealt damage by a creature Swallowed by it, it may regurgitate each creature Swallowed by it.

### Temporary Hit Points
Some hostile effects can cause a creature to gain temporary points, with an additional negative effect that persists as long as the temporary hit points do.

**Ending Temporary Hit Points.** These temporary hit points can be reduced to 0 by damage as normal. 

A creature that already has temporary hit points may choose not to gain temporary hit points, and thus having temporary hit points can act as a shield against effects such as these. 

A creature that gains temporary hit points while it has any temporary hit points may choose to accept them, thus losing their earlier temporary hit points and freeing them from any attached effect.



### Turned
A Turned creature must spend its action and movement on each of its turns trying to move as far away as possible from the creature or effect that turned it, can't willingly move to a space within 30 feet of that creature or effect, and can't take reactions. If there's nowhere to move, the creature can use the Dodge action.

**Ending the Turned Condition.** A Turned creature that takes any damage has the condition end for it.





### Unconscious
An Unconscious creature is Incapacitated (see the condition), can’t move or speak, and is unaware of its surroundings unless specified otherwise.
* A creature that falls Unconscious drops whatever it’s holding and falls Prone.
* The creature automatically fails Strength and Dexterity saving throws.
* Attack rolls against the creature have advantage.
* Any attack that hits the creature is a Critical Hit if the attacker is within 5 feet of the creature.

**Ending the Unconscious Condition.** Unless otherwise specified, an Unconscious creature that takes any damage, or that has another creature shake it awake as an Action, has the condition end for it.





### Weakened
You deal half damage with weapon attacks and spells.

***Immunity to the Weakened Condition.*** A creature that is immune to the Paralyzed or Stunned condition also has immunity to the Weakened condition.
:

**Ending the Weakened Condition.** Any effect that ends the Paralyzed or Stunned condition can also end the Weakened. condition.