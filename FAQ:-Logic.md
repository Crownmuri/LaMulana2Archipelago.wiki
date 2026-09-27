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

## Looser midboss logic
> [ROY D-1] Nidhogg <br>
* Adjustment: removed `OrbCount(1)` requirement<p>
Slight looser combat requirements as it's possible to beat Nidhogg without taking any damage as long as you maintain the right movement pattern. 

## Subweapon vs Point-Blank Walls 
> [ANN F-2] Glossary in Bottom-Left Wall Past Kujata<br>
> [IB H-5] Path of Destruction Dropdown Coin Pot<br>
> [DSLM B-2] Glossary in Visibly Breakable Wall<br>
* Adjustment: additional subweapons viable<p>
Several subweapons fail to work on point blank range, so you'll have to hop away and throw from a distance. 

<img width="960" height="540" alt="LaMulana2_2026-09-27_20-22-57" src="https://github.com/user-attachments/assets/ca26633e-3bb1-4eeb-9a7b-208a30582596" />

## Subweapon vs Point-Blank Pots
> [IT A-1] BTK Shop 1 / 2 / 3 / Pot / Glossary<br>
> [IB D-6] IBBottom to IBMain access logic<br>
> [EPG D-4] Next to Grail Item Pot<br>
* Adjustment: additional subweapons viable<p>
Pots that cannot normally be broken from point blank range by certain subweapons, can actually be broken by hitting the pot from the top. 

<img width="960" height="540" alt="LaMulana2_2026-09-27_20-26-29" src="https://github.com/user-attachments/assets/2f2ef82f-5e75-41f3-997e-2031a3053892" />

## Damage Knockback Off Ladders
> [IT C-4] Mino Shop 1 / 2 / 3 / Glossary<br>
> [IT] Enemy Glossary (Garm) in ITBottom<br>
> [IB B-5] Path to Time Altar Hidden Coin Pot<br>
> [IB B-6] Glossary at Left-side Long Ladder<br>
> [DSLM C-4] Glossary in Breakable Wall to Atum<br>
* Adjustment: either `True` or `CanUse(Bomb)` added<p>
By intentionally taking damage from enemies or Bombs as you drop from the ladder, you gain horizontal momentum to land on adjacent platforms. 

<img width="960" height="540" alt="LaMulana2_2026-09-27_20-28-35" src="https://github.com/user-attachments/assets/1966cd71-5ff0-4d9d-aae5-229fe7f79b67" />
<img width="960" height="540" alt="LaMulana2_2026-09-27_21-45-01" src="https://github.com/user-attachments/assets/9d06acc1-4dc6-4084-833d-cbedc095dc9e" />

## Avoid Knockback with Bombs
> [HOM B-4] Nemean Lion Right Item Pot<br>
> [HOM E-2] Crusher Trap Hidden Coin Pot<br>
* Adjustment: looser `CanUse(Bomb)` logic<p>
By jumping and throwing a Bomb as you fall, the knockback makes you go forwards instead of backwards, preventing a screen transition which would've reset the damage on the breakable wall otherwise. (You can also do this at the DSLM chest that requires bombs to prevent falling into the spikes behind you)

<img width="960" height="540" alt="LaMulana2_2026-09-27_20-36-53" src="https://github.com/user-attachments/assets/a4406a9d-ea71-473f-be57-ee3b3ea564f0" />

## Jump past Crusher Traps
> [SFG A-5] Hydlit Shop 1 / 2 / 3 / Glossary<br>
> [TS F-3] Flare Gun Weapon Vault<br>
> [DSLM B-6] Money Fairy access + NPC Glossary<br>
> [EPD E-5] Anubis Trials + Glossary<br>
> [EPD C-6] Blikjandabol Lava Drop Coin Pot<br>
> [EPD C-7] Blikjandabol Lava Drop Item Pot<br>

* Adjustment: drop some/all movement logic<p>
Some crusher traps can be completely bypassed with well timed jumps, as collision detection will cause the crusher to push Lumisa forward instead of flattening her while she's airborne. 

<img width="960" height="540" alt="LaMulana2_2026-09-27_20-45-31" src="https://github.com/user-attachments/assets/054bfb55-f5fb-48b8-aeab-dbcfad8422a6" />
<img width="960" height="540" alt="LaMulana2_2026-09-27_21-06-02" src="https://github.com/user-attachments/assets/2e9bf537-54d4-4354-8e27-3804c914e40e" />
<img width="960" height="540" alt="LaMulana2_2026-09-27_20-50-55" src="https://github.com/user-attachments/assets/5d5c6bac-82ea-4844-95ad-41f56ee1c8b2" />
<img width="960" height="540" alt="LaMulana2_2026-09-27_20-48-41" src="https://github.com/user-attachments/assets/9e1397c6-92be-4771-a534-be43854b457f" />

## Extremely Precise Jump in Immortal Battlefield
> [IB F-6] Submerged Sigil Chest<br>
> [IB F-6] Submerged Sigil Weight Pot<br>
> [IB E-6] Jormungand Mural Item Pot<br>
> [IB E-6] NPC Glossary (Yama)<br>
> [IB] Enemy Glossary (Kraken) in IBMain<br>
* Adjustment: removed dependency on either `Has(Feather)` or `Has(Grapple Claw)`  <p>
With a precise jump (near pixel perfect), you can jump from G-6 to the Birth Sigil alcove without any additional items. 

With Grapple Claw:
<img width="960" height="540" alt="LaMulana2_2026-09-27_21-56-45" src="https://github.com/user-attachments/assets/684c31f4-d525-43fa-9cd8-520409236a38" />
Without Grapple Claw (hard):
<img width="960" height="540" alt="LaMulana2_2026-09-27_21-24-57" src="https://github.com/user-attachments/assets/f588ffc9-32d5-4159-bcd8-064bd7d7e2e3" />

## Precise Jump in Hall of Malice
> [HOM A-4] Time Puzzle Chest<br>
* Adjustment: removed `Has(Feather) and CanStopTime`<p>
With a well-timed jump, you can just get to the chest without getting crushed or hitting the spikes. 

<img width="960" height="540" alt="LaMulana2_2026-09-27_21-31-35" src="https://github.com/user-attachments/assets/0c004369-a5bf-4963-99f8-69b2f527da88" />

## Precise Double-jump in Heaven's Labyrinth
> [HL B-1] Heaven's Labyrinth Weapon Vault<br>
> [HL B-1] Weapon Vault Coin Pot<br>
* Adjustment: added `CanReach(HLGate) and Feather` as an option<p>
You can reach the ledge with a well timed double jump as long as you don't bump your head on the pillar before it. This bypasses the need to chant Heaven to adjust the water level, and subsequently beat Glasya-Labolas to get back to the Chaos room. This trick can be done on both sides.

<img width="960" height="540" alt="LaMulana2_2026-09-27_21-34-18" src="https://github.com/user-attachments/assets/055b9f9c-8d72-4276-bfcf-c093239238dd" />

***

# Additional AP notes
### Guardian Specific Ankhs: Vritra without Fafnir
Getting the Trickster to appear in Valhalla only requires releasing him from Fafnir's Boss Room; you don't need Fafnir's Ankh to accomplish this.

### Ancient Chaos Main to Blood
Akin to Maridia in Super Metroid, you can use a Bomb to break the tube and access the Corridor of Blood & Soul Gate this way.