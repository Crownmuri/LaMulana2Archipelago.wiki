# [Original Logic](https://github.com/Coookie93/LaMulana2Randomizer/wiki/Obscure-and-Forgettable)

> [GOG B-4] Hidden Item Spot (Bronze Mirror)

You can use Gale Fibula starting from the left of the platform the shop is on and jump to where the Bronze Mirror originally is.

> [ROY B-3] Ankh Chest

It is possible to break the wall here with the axe, this requires standing just to the right of the spikes below it then jumping and at the peak of the jump attack and move left.
 
> [ROY E-6] Golden Rock Chest (S3) (Pyramid Crystal)

Whip is fast enough with Gauntlet or Spaulder to do this, it is technically possible to do this with just a Whip and Grail but this won't be in logic. With Earth Spear and Ring its possible to stand right next to the pillar then jump and throw a spear to break the wall. Finally with Mjolnir if you hit the pillar 4 times then break the pillar with a Mjolnir hit from the area to the left it can break the pillar, once the pillar breaks you can go the screen to the left than back and break the wall.

> [DSLM B-6] Fairy Guild Lieutenant & [TS F-3] Flare Gun Weapon Vault

Pillars that you Gale Fibula past in certain locations have walls at the end that will bounce you back into them and crush you, you can avoid this by jumping just before hitting the wall to delay the knockback.
 
> [IB C-1] Top-Left Weapon Vault

If you are entering from the main area of Immortal Battlefield it's possible to hit the switch in the floor that opens the path in the top of the room with Chakrams. Easiest way is stand on the block, jump and throw one in the switch's direction, sadly you will lose the Chakram.<br>
_**Do not attempt Feather + Flare Gun, as the screen transition will interrupt the path from opening up permanently.**_

> [IB B-2] Fake Wall Chest (Gale Fibula)

It is possible to hit the switch for this puzzle with Bombs and Ring by throwing a bomb at it from below.
 
> [IB D-2] Top Dash Chest (Totem Pole)

It is possible to fall down from the waterfall above into the area with switch skipping the crushing pillars if Cetus is dead.
 
> [IT E-4] Skull in Background - Featherless Iceside

It is possible to use the Gale Fibula at the top of the Grapple Claw chest room to jump across the gap allowing access to the ice side without Grapple Claw or Feather.

***

# Tricky Logic
The following are considered in logic when turning on Tricky Logic:

## Stricter midboss fights
> [ROY D-1] Nidhogg <br>
* Adjustment: removed `OrbCount(1)` requirement<p>
Slight looser combat requirements as it's possible to beat Nidhogg without taking any damage as long as you maintain the right movement pattern. 

## Subweapon vs Point-Blank Walls 
> [ANN F-2] Glossary in Bottom-Left Wall Past Kujata<br>
> [IB H-5] Path of Destruction Dropdown Coin Pot<br>
> [DSLM B-2] Glossary in Visibly Breakable Wall<br>
* Adjustment: additional subweapons viable<p>
Several subweapons fail to work on point blank range, so you'll have to hop away and throw from a distance. 

## Subweapon vs Point-Blank Pots
> [IT A-1] BTK Shop 1 / 2 / 3 / Pot / Glossary<br>
> [IB D-6] IBBottom to IBMain access logic<br>
> [EPG D-4] Next to Grail Item Pot<br>
* Adjustment: additional subweapons viable<p>
Pots that cannot normally be broken from point blank range by certain subweapons, can actually be broken by hitting the pot from the top. 

## Damage Knockback Off Ladders
> [IT C-4] Mino Shop 1 / 2 / 3 / Glossary<br>
> [IT] Enemy Glossary (Garm) in ITBottom<br>
> [IB B-5] Path to Time Altar Hidden Coin Pot<br>
> [IB B-6] Glossary at Left-side Long Ladder<br>
> [DSLM C-4] Glossary in Breakable Wall to Atum<br>
* Adjustment: either `True` or `CanUse(Bomb)` added<p>
By intentionally taking damage from enemies or Bombs, you gain horizontal momentum to land on adjacent platforms. 

## Avoid Knockback with Bombs
> [HOM B-4] Nemean Lion Right Item Pot<br>
> [HOM E-2] Crusher Trap Hidden Coin Pot<br>
* Adjustment: `CanUse(Bomb)` added<p>
By jumping before throwing a Bomb, you can nullify the knockback that normally happens upon taking damage.

## Jump past Crusher Traps
> [SFG A-5] Hydlit Shop 1 / 2 / 3 / Glossary<br>
> [DSLM B-6] Money Fairy access + NPC Glossary<br>
> [EPD E-5] Anubis Trials + Glossary<br>
> [EPD C-6] Blikjandabol Lava Drop Coin Pot<br>
> [EPD C-7] Blikjandabol Lava Drop Item Pot<br>
* Adjustment: drop any movement logic<p>
Some crusher traps can be completely bypassed with well timed jumps, as collision detection will cause the crusher to push Lumisa forward instead of flattening her. 

## Double-jump past Crusher Traps
> [TS F-3] Flare Gun Weapon Vault<br>
* Adjustment: add `or Has(Feather)` as movement option<p>
Similar to the above, except these crushers are wider so you require Feather to stay airborne for long enough. 

## Precise Jump in Immortal Battlefield
> [IB F-6] Submerged Sigil Chest<br>
> [IB F-6] Submerged Sigil Weight Pot<br>
> [IB E-6] Jormungand Mural Item Pot<br>
> [IB E-6] NPC Glossary (Yama)<br>
> [IB] Enemy Glossary (Kraken) in IBMain<br>
* Adjustment: removed `Has(Feather) or Has(Grapple Claw) or IsDead(Cetus)`<p>
With a precise jump, you can jump from G-6 to the Birth Sigil alcove without any additional items. 

## Precise Jump in Hall of Malice
> [HOM A-4] Time Puzzle Chest<br>
* Adjustment: removed `Has(Feather) or CanStopTime`<p>
With a well-timed jump, you can just get to the chest without getting crushed or hitting the spikes. 

## Precise Double-jump in Heaven's Labyrinth
> [HL B-1] Heaven's Labyrinth Weapon Vault<br>
> [HL B-1] Weapon Vault Coin Pot<br>
* Adjustment: added `CanReach(HLGate) and Feather` as an option<p>
You can reach the ledge with a well timed double jump as long as you don't bump your head on the pillar before it. This bypasses the need to chant Heaven to adjust the water level, and subsequently beat Glasya-Labolas to get back to the Chaos room. 

***

# Additional AP notes
### Guardian Specific Ankhs: Vritra without Fafnir
Getting the Trickster to appear in Valhalla only requires releasing him from Fafnir's Boss Room; you don't need Fafnir's Ankh to accomplish this.

### Ancient Chaos Main to Blood
Akin to Maridia in Super Metroid, you can use a Bomb to break the tube and access the Corridor of Blood & Soul Gate this way.