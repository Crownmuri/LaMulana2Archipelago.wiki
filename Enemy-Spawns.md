Where each **Enemy Glossary** enemy can be found, and what the logic expects you to have to kill it there.

## Summary

- **WorldLevel(n)**: Obtaining progression items will gradually increase the difficulty, which includes enemies being added or replaced.
- A "storyChecker" counter gains +4 for each Ankh Jewel, Crystal Skull and progression item, except for Grapple Claw (+2) and Holy Grail (+2), for a max of 200.
- The difficulty rises by one when the following thresholds are reached: 60, 120, 190
- **Normal** goes from WorldLevel(0) to WorldLevel(3). **Hard** starts at a higher WorldLevel(3) and ends at WorldLevel(6).
- Triggering Ragnarok will set the storyChecker count to 250, and also makes Jotun spawn.
- Triggering Escape will set the storyChecker count to 300.
- Some enemies get added or replaced upon reaching WorldLevel(2) on Normal and WorldLevel(5) on Hard
- Some enemies get replaced with Jotun upon triggering Ragnarok
- The Enemy Glossary logic does not account for enemies that may disappear in the above 2 cases.
- Rooms marked with an asterisk are areas where higher WorldLevel spawns may occur.

## Contents

| Region | Enemies |
|---|---|
| Roots of Yggdrasil | [Bat](#bat) · [Skeleton](#skeleton) · [Carbuncle](#carbuncle) · [Fachan](#fachan) · [Skvader](#skvader) · [Black Carbuncle](#black-carbuncle) |
| Annwfn | [Apsara](#apsara) · [Odontotyrannos](#odontotyrannos) · [Makara](#makara) · [Hanuman](#hanuman) · [Behemoth](#behemoth) · [Tog](#tog) · [Aghasura](#aghasura) |
| Immortal Battlefield | [Kabandha](#kabandha) · [El Baul](#el-baul) · [Lycanthrope](#lycanthrope) · [Vimana](#vimana) · [Kraken](#kraken) |
| Icefire Treetop | [Garm](#garm) · [Lindworm](#lindworm) · [Langsuir](#langsuir) · [Muu Shuwuu](#muu-shuwuu) |
| Divine Fortress | [Einherjar](#einherjar) · [Valkyrie](#valkyrie) · [Dokkalfar](#dokkalfar) · [Vodyanoy](#vodyanoy) · [Gullinbursti](#gullinbursti) |
| Shrine of the Frost Giants | [Yeti](#yeti) · [Huallepen](#huallepen) · [Ungur](#ungur) · [Zorya](#zorya) · [Baba Yaga](#baba-yaga) |
| Gate of the Dead | [Asp](#asp) · [Red Cap](#red-cap) · [Mask](#mask) · [Medjed](#medjed) |
| Takamagahara Shrine | [Edimmu](#edimmu) · [Nurikabe](#nurikabe) · [Enenra](#enenra) · [Guhin](#guhin) · [Kuda-gitsune](#kuda-gitsune) · [Blue Skeleton](#blue-skeleton) |
| Heaven's Labyrinth | [Harpy](#harpy) · [Lizardman](#lizardman) · [Andrealphus](#andrealphus) |
| Valhalla | [Gandharv](#gandharv) · [Kinnara](#kinnara) · [Rakshasa](#rakshasa) · [Carbunco](#carbunco) · [Cabracan](#cabracan) · [Zipakna](#zipakna) |
| Dark Star Lord's Mausoleum | [Ba](#ba) · [Basilisk](#basilisk) · [Scarabaeus](#scarabaeus) · [Soul](#soul) |
| Ancient Chaos | [Simurgh](#simurgh) · [Zhulong](#zhulong) · [Azhdaha](#azhdaha) · [Galla](#galla) |
| Hall of Malice | [Minotaur](#minotaur) · [Mammon](#mammon) · [Wyvern](#wyvern) |
| Eternal Prison | [Hekatonkheires](#hekatonkheires) · [Avnas](#avnas) · [Erinyes](#erinyes) · [Cacus](#cacus) · [Lucifer](#lucifer) · [Lucifuge Rofocale](#lucifuge-rofocale) |
| Spiral Hell | [Dvergr](#dvergr) · [Ginnungagap](#ginnungagap) · [Muspell](#muspell) · [Managarmr](#managarmr) · [Berserker](#berserker) · [Fjalar](#fjalar) |
| Tower of Oannes (DLC) | [Gyonin Tribe](#gyonin-tribe) · [Gyonin the Vogue](#gyonin-the-vogue) · [Gyonin Flight Test Model](#gyonin-flight-test-model) · [Fishbone Calcium](#fishbone-calcium) · [Gyonin Pestirylium](#gyonin-pestirylium) · [Fish Wall'22](#fish-wall22) · [Gyo-balloon Strawberry Flavor](#gyo-balloon-strawberry-flavor) |

---

### Bat

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Roots of Yggdrasil: Main | B-3, D-2, D-3, E-2, F-1, F-2, F-3, G-1 | `True` |
|  | Roots of Yggdrasil: Birth Sigil Gate | G-1 | `True` |
|  | Roots of Yggdrasil: Middle | E-4 | `True` |
|  | Roots of Yggdrasil: Bottom | C-5, D-5, E-6 | `True` |
|  | Annwfn: Main | B-4, B-5, C-1, C-2, C-3, C-4, D-2, D-3, D-5, E-2, E-3 | `True` |
|  | Annwfn: Soul Gate | A-4 | `True` |
|  | Annwfn: Right | F-2 | `True` |
|  | Immortal Battlefield: Top | D-1, E-1, F-1 | `True` |
|  | Immortal Battlefield: Top Left | C-1, C-2 | `True` |
|  | Immortal Battlefield: Main | D-6, F-2, G-1, G-2, G-4 | `True` |
|  | Immortal Battlefield: Right | G-6, H-4 | `True` |
|  | Immortal Battlefield: Bottom | B-4, B-5, B-6, C-7, D-7 | `True` |
|  | Immortal Battlefield: Left | B-6, B-7 | `True` |
|  | Icefire Treetop: Entrance | D-3 | `True` |
|  | Icefire Treetop: Bottom | C-5, D-5, E-4, E-5 | `True` |
|  | Icefire Treetop: Left | A-1, B-1, B-2 | `True` |
|  | Icefire Treetop: Right | E-3 | `Has(Feather) or (Has(Grapple Claw) and CanReach(ITEntrance)) or CanReach(EPG) or CanReach(EPDMain)` |
|  | Divine Fortress: Right | C-4, D-4, E-3, E-4 | `True` |
|  | Divine Fortress: Main | A-4, B-2, C-4 | `True` |
|  | Divine Fortress: Top | B-2, D-2 | `True` |
|  | Shrine of the Frost Giants: Main | D-3, D-4, D-5, E-4, E-5 | `True` |
|  | Gate of the Dead: Main | B-2, B-4, C-4, D-2, D-3, D-4, D-5, F-4 | `True` |
|  | Valhalla: Main | A-2, A-3, A-4, B-3, C-1, C-2, C-4, D-3, D-4 | `True` |
|  | Valhalla: Top | C-1 | `True` |
|  | Eternal Prison Gloom: Main | D-1, D-3, D-4, D-5, D-6, D-7 | `True` |
|  | Eternal Prison Doom: Entrance | C-4 | `True` |
|  | Eternal Prison Doom: Main | C-6, D-4, D-5, D-6 | `True` |

---

### Skeleton

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Roots of Yggdrasil: Main | B-2\*, C-2, C-3\*, C-4\*, D-1, D-2\*, D-3, E-2\*, E-3, F-2, G-1 | `HorizontalAttack` |
|  | Roots of Yggdrasil: Left Switch Gate | A-1 | `HorizontalAttack` |
|  | Roots of Yggdrasil: Birth Sigil Gate | G-1 | `HorizontalAttack` |
|  | Roots of Yggdrasil: Bottom | C-6, D-5\*, D-6\*, E-5 | `True` |
|  | Annwfn: Main | C-1, C-2, C-3\*, C-4, D-2, D-3, D-4, D-5, E-1\*, E-2, E-3 | `True` |
|  | Annwfn: Right | F-3\*, F-4\* | `WorldLevel(2)` |
|  | Immortal Battlefield: Top | D-1\* | `WorldLevel(2)` |
|  | Immortal Battlefield: Top Left | C-1, C-2 | `HorizontalAttack` |
|  | Immortal Battlefield: Main | D-2, D-3, D-4\*, D-5, E-2\*, E-6\*, F-2\*, F-3\*, G-3, H-2 | `HorizontalAttack` |
|  | Immortal Battlefield: Right | I-6\* | `HorizontalAttack` |
|  | Immortal Battlefield: Bottom | B-4\*, B-5\*, B-6\*, C-6\*, D-7 | `IsDead(Cetus) or WorldLevel(2)` |
|  | Immortal Battlefield: Left | A-6, B-6\*, B-7 | `HorizontalAttack` |
|  | Immortal Battlefield: Battery | H-7\* | `HorizontalAttack` |
|  | Immortal Battlefield: Dinosaur | F-7\* | `WorldLevel(2)` |
|  | Icefire Treetop: Entrance | D-3 | `HorizontalAttack` |
|  | Icefire Treetop: Bottom | E-4, E-5 | `HorizontalAttack or (CanUse(Flare Gun) and Has(Claydoll Suit))` |
|  | Icefire Treetop: Left | B-2 | `HorizontalAttack` |
|  | Icefire Treetop: Right | G-2 | `HorizontalAttack` |
|  | Divine Fortress: Right | D-3, D-5 | `True` |
|  | Divine Fortress: Main | A-3, B-2, B-4, D-3 | `True` |
|  | Divine Fortress: Top | B-2, C-2 | `True` |
|  | Gate of the Dead: Main | C-1, C-2, D-4 | `True` |
|  | Valhalla: Main | A-2, A-3, B-3, B-4, C-1, C-2, C-4, D-3, D-4 | `True` |
|  | Valhalla: Top | C-1 | `True` |
|  | Dark Lord's Mausoleum: Main | B-4, B-5, C-3, C-5, C-6, D-4, D-5, D-7, E-3, E-4 | `True` |

---

### Carbuncle

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Roots of Yggdrasil: Main | B-1, B-2, B-3, C-4, D-3, E-2, E-3, F-1 | `True` |
|  | Roots of Yggdrasil: Bottom | C-6, D-5 | `True` |

---

### Fachan

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Roots of Yggdrasil: Main | C-3 | `True` |
|  | Roots of Yggdrasil: Middle | E-4 | `True` |
|  | Roots of Yggdrasil: Bottom | D-6, E-5 | `True` |

---

### Skvader

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Roots of Yggdrasil: Main | B-3, C-2, C-3, E-2, G-1 | `True` |
|  | Roots of Yggdrasil: Birth Sigil Gate | G-1 | `True` |
|  | Roots of Yggdrasil: Middle | E-4 | `True` |
|  | Roots of Yggdrasil: Bottom | C-6, E-6 | `True` |

---

### Black Carbuncle

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Roots of Yggdrasil: Main | B-1, D-1 | `HorizontalAttack and (IsDead(Ratatoskr 1) or IsDead(Nidhogg) or WorldLevel(5))` |
| **Hard only** | Roots of Yggdrasil: Main | C-2\*\*, C-4\*\*, E-3\*\*, G-1\*\* | Same as the Normal row (extra rooms from world level 5) |
|  | Roots of Yggdrasil: Left Switch Gate | A-1\*\* | `HorizontalAttack and WorldLevel(5)` |
|  | Roots of Yggdrasil: Bottom | C-6\*\* | `HorizontalAttack and WorldLevel(5)` |
|  | Divine Fortress: Main | A-4\*\*, B-4\*\* | `WorldLevel(5)` |

---

### Apsara

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Annwfn: Main | B-4, B-5\*, C-2\*, D-2\*, D-3\*, D-5\*, E-1, E-2\*, E-3, E-5 | `True` |
|  | Annwfn: Right | E-5, F-3, F-4, F-5\* | `True` |

---

### Odontotyrannos

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Annwfn: Main | B-4, C-3, C-4, D-1, D-2, D-3, D-4 | `True` |

---

### Makara

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Annwfn: Main | B-3, B-5, C-1, C-2, C-3, C-4, D-2, D-4, D-5, E-2, E-3 | `True` |
|  | Annwfn: Soul Gate | A-4 | `Has(Knife) or Has(Rapier) or Has(Katana) or (HorizontalAttack and (Has(Anchor) or Has(Fish Suit) or Has(Claydoll Suit))) or CanUse(Rolling Shuriken) or CanUse(Earth Spear) or CanUse(Caltrops) or CanUse(Bomb)` |

---

### Hanuman

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Annwfn: Right | D-4\*, E-4, E-5, F-2, F-3, F-4, F-5 | `True` |
|  | Immortal Battlefield: Bottom | B-4\* | `WorldLevel(2)` |
|  | Immortal Battlefield: Moon | F-7 | `Has(Life Sigil) and HorizontalAttack` |
|  | Takamagahara Shrine: Entrance | D-1\* | `((Has(Leather Whip) and (Has(Vajra) or Has(Spaulder))) or Has(Knife) or Has(Rapier) or Has(Axe) or Has(Katana) or CanUse(Rolling Shuriken) or CanUse(Earth Spear) or CanUse(Caltrops) or CanUse(Chakram) or CanUse(Bomb) or (CanReach(TSMain) and CanUse(Flare Gun) and HorizontalAttack)) and WorldLevel(2)` |
|  | Takamagahara Shrine: Main | C-5\*, F-3\* | `WorldLevel(2)` |
|  | Takamagahara Shrine: Left | C-3\* | `HorizontalAttack and WorldLevel(2)` |
|  | Takamagahara Shrine: Neck (F-3) | F-3\* | `HorizontalAttack and WorldLevel(2)` |

---

### Behemoth

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Roots of Yggdrasil: Bottom | C-6\* | `(HorizontalAttack or Has(Origin Sigil)) and WorldLevel(2)` |
|  | Annwfn: Main | B-2\*, B-4\*, D-1, D-3\*, E-3\*, E-4, E-5 | `HorizontalAttack` |
|  | Annwfn: Right | E-4, E-5, F-2\*, F-3, F-4, F-5 | `True` |

---

### Tog

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Annwfn: Main | C-1, C-4, D-2, D-3, E-1, E-5 | `True` |
|  | Annwfn: Right | E-5, F-3, F-4 | `True` |

---

### Aghasura

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Annwfn: Main | B-3, D-2, D-4, E-2 | `Has(Knife) or CanUse(Bomb) or CanUse(Pistol) or (Has(Vajra) and (Has(Rapier) or Has(Katana)) or (Has(Gauntlet) and Has(Leather Whip))) or (Has(Gauntlet) and (Has(Chain Whip) or Has(Rapier) or Has(Katana) or Has(Axe)))` |

---

### Kabandha

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Immortal Battlefield: Main | D-3, D-4, E-2, E-6, F-6, G-3 | `True` |
|  | Immortal Battlefield: Right | G-5, H-4, H-6 | `HorizontalAttack` |
|  | Immortal Battlefield: Bottom | B-5 | `True` |
|  | Immortal Battlefield: Left | A-6 | `True` |

---

### El Baul

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Immortal Battlefield: Main | D-2, D-3, D-4, D-5, E-2, E-3, F-2, F-3, F-4, F-5, F-6, G-3, G-4 | `True` |
|  | Immortal Battlefield: Right | G-5, G-6, H-4\*, H-5, H-6 | `True` |
|  | Immortal Battlefield: Dinosaur | F-7, G-7 | `True` |
|  | Altar: Right | A-1, C-1 | `True` |

---

### Lycanthrope

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Roots of Yggdrasil: Main | F-1\* | `WorldLevel(2)` |
|  | Immortal Battlefield: Top Left | B-2, C-2 | `True` |
|  | Immortal Battlefield: Main | D-2, E-5, G-2 | `True` |
|  | Immortal Battlefield: Bottom | B-4, C-6 | `True` |
|  | Immortal Battlefield: Left | A-6 | `True` |
|  | Immortal Battlefield: Dinosaur | G-7 | `True` |

---

### Vimana

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Immortal Battlefield: Top | E-1\* | `WorldLevel(2)` |
|  | Immortal Battlefield: Main | D-6\*, E-5, H-2\* | `True` |
|  | Immortal Battlefield: Right | G-6, H-4, H-5\* | `True` |
|  | Immortal Battlefield: Left | A-6, B-7\* | `True` |
|  | Immortal Battlefield: Dinosaur | G-7 | `True` |
|  | Immortal Battlefield: Moon | E-7\* | `(HorizontalAttack and Has(Life Sigil) and (CanWarp or (CanReach(IBMain) and (Has(Anchor) or Has(Fish Suit) or Has(Claydoll Suit)) and (IsDead(Cetus) or Has(Feather) or CanWarp)) or ((Has(Grapple Claw) or Glitch(Costume Clip)) and Setting(Non Random Ladders)))) and WorldLevel(2)` |
|  | Shrine of the Frost Giants: Main | E-3 | `IsDead(Badhbh Cath) and Has(Grapple Claw) and ((Has(Feather) or Has(Life Sigil)) or CanUse(Flare Gun))` |

---

### Kraken

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Annwfn: Main | B-5\*, D-5\* | `WorldLevel(2)` |
|  | Immortal Battlefield: Right | G-6 (E-6, F-6) | `(HorizontalAttack and CanWarp) or IsDead(Cetus)`<br>Tricky: `True` |
|  | Icefire Treetop: Bottom | D-4\*, E-4\* | `HorizontalAttack and WorldLevel(2)` |
|  | Icefire Treetop: Right | F-1, F-4, G-3 | `HorizontalAttack` |
|  | Icefire Treetop: Right Left Ladder | F-1 | `HorizontalAttack` |
| **Hard only** | Annwfn: Main | B-3\*\*, E-5\*\* | Same as the Normal row (extra rooms from world level 5) |

---

### Garm

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Icefire Treetop: Bottom | C-4 | `Has(Feather) or Glitch(Costume Clip)`<br>Tricky: `True` |
|  | Icefire Treetop: Sinmara | C-3 | `True` |
|  | Icefire Treetop: Left | A-1, A-2 | `HorizontalAttack` |
|  | Icefire Treetop: Right | E-1, E-2, F-1, F-3 | `True` |
|  | Icefire Treetop: Right Left Ladder | F-1 | `HorizontalAttack` |

---

### Lindworm

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Icefire Treetop: Entrance | D-3\* | `WorldLevel(2)` |
|  | Icefire Treetop: Bottom | C-4, D-4\*, D-5\*, E-4\* | `True` |
|  | Icefire Treetop: Left | A-2, B-2, B-4 | `True` |
|  | Icefire Treetop: Right | E-1, E-2, F-3, F-4\*, G-1, G-2 | `True` |
| **Hard only** | Icefire Treetop: Bottom | E-5\*\* | Same as the Normal row (extra rooms from world level 5) |
|  | Icefire Treetop: Right | E-3\*\*, F-2\*\* | Same as the Normal row (extra rooms from world level 5) |

---

### Langsuir

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Icefire Treetop: Bottom | C-4, C-5, D-5, E-5 | `True` |
|  | Icefire Treetop: Sinmara | B-3, C-3 | `True` |
|  | Icefire Treetop: Left | A-1, A-2, A-3, B-1, B-3, C-1 | `True` |
|  | Icefire Treetop: Right | E-1, E-2, F-1, F-2, F-3, G-1, G-3 | `True` |

---

### Muu Shuwuu

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Icefire Treetop: Bottom | C-4, D-5, E-4 | `True` |
|  | Icefire Treetop: Left | A-1, A-3, B-2, B-3\*, B-4, C-1 | `True` |
|  | Icefire Treetop: Right | E-1, E-3\*, F-2\*, F-3, G-2 | `True` |

---

### Einherjar

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Divine Fortress: Entrance | C-5 | `True` |
|  | Divine Fortress: Right | C-5, D-3, D-4, D-5 | `True` |
|  | Divine Fortress: Main | A-3, B-5, C-3, D-3 | `True` |
|  | Divine Fortress: Top |  | `True` |

---

### Valkyrie

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Divine Fortress: Right | C-5\*, D-4\*, D-5\*, E-3\*, E-4\* | `WorldLevel(2)` |
|  | Divine Fortress: Main | A-3\*, A-4\*, B-2, B-3, B-5, D-3 | `True` |
|  | Divine Fortress: Top | B-2, D-1, D-2 | `True` |

---

### Dokkalfar

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Roots of Yggdrasil: Main | E-2\* | `HorizontalAttack and WorldLevel(2)` |
|  | Divine Fortress: Right | C-5\*, E-4\* | `WorldLevel(2)` |
|  | Divine Fortress: Main | A-3, A-4, B-2, B-3, B-4, B-5\*, C-3\*, C-4\*, D-3\* | `True` |
|  | Divine Fortress: Top | B-2, C-2, D-2 | `True` |

---

### Vodyanoy

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Divine Fortress: Right | C-4, E-4 | `True` |
|  | Divine Fortress: Main | B-3, B-5, C-3, C-4 | `True` |
|  | Divine Fortress: Top | C-2 | `True` |

---

### Gullinbursti

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Divine Fortress: Right | D-4, D-5, E-4 | `True` |
|  | Divine Fortress: Main | A-3, A-4, B-4, C-3 | `True` |
|  | Divine Fortress: Top | C-2, D-2 | `HorizontalAttack` |

---

### Yeti

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Shrine of the Frost Giants: Main | C-3, C-4, E-5 | `True` |
|  | Shrine of the Frost Giants: Grail | B-6\*, C-5, D-6\*, E-7 | `True` |
|  | Shrine of the Frost Giants: Left | A-5, A-6, B-4 | `True` |
|  | Shrine of the Frost Giants: Top | C-3 | `True` |
|  | Shrine of the Frost Giants: Balor | D-2, E-1\* | `HorizontalAttack` |
|  | Shrine of the Frost Giants: Blood | C-1 | `HorizontalAttack` |
| **Hard only** | Shrine of the Frost Giants: Main | D-3\*\*, E-4\*\* | Same as the Normal row (extra rooms from world level 5) |
|  | Shrine of the Frost Giants: Grail | C-6\*\* | Same as the Normal row (extra rooms from world level 5) |
|  | Shrine of the Frost Giants: Left | A-4\*\* | Same as the Normal row (extra rooms from world level 5) |
|  | Shrine of the Frost Giants: Top | C-2\*\* | Same as the Normal row (extra rooms from world level 5) |
|  | Shrine of the Frost Giants: Balor | C-2\*\* | Same as the Normal row (extra rooms from world level 5) |

---

### Huallepen

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Shrine of the Frost Giants: Main | C-3, C-4, E-5 | `True` |
|  | Shrine of the Frost Giants: Grail | B-5, B-6, C-5, D-7 | `True` |
|  | Shrine of the Frost Giants: Left | A-4, B-5 | `True` |
|  | Shrine of the Frost Giants: Top | C-2, C-3 | `True` |
|  | Shrine of the Frost Giants: Balor | C-2, D-1 | `IsDead(Balor)` |

---

### Ungur

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Shrine of the Frost Giants: Main | C-4, D-5 | `True` |
|  | Shrine of the Frost Giants: Grail | C-6, D-6 | `True` |
|  | Shrine of the Frost Giants: Left | A-5, A-6, B-4 | `True` |
|  | Shrine of the Frost Giants: Blood Tezcatlipoca | A-1 | `IsDead(Tezcatlipoca)` |
| **Hard only** | Shrine of the Frost Giants: Main | D-4\*\*, E-4\*\* | Same as the Normal row (extra rooms from world level 5) |
|  | Shrine of the Frost Giants: Grail | B-6\*\*, C-5\*\*, D-7\*\* | Same as the Normal row (extra rooms from world level 5) |
|  | Shrine of the Frost Giants: Top | C-2\*\* | `WorldLevel(5)` |
|  | Shrine of the Frost Giants: Balor | C-2\*\*, D-2\*\* | `HorizontalAttack and WorldLevel(5)` |

---

### Zorya

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Shrine of the Frost Giants: Grail | C-7, D-7, E-7 | `(Has(Origin Sigil) or Has(Claydoll Suit) or (PuzzleFinished(Bergelmir) and (IsDead(Fenrir) or CanStopTime)))` |
|  | Shrine of the Frost Giants: Left | A-3, A-6 | `(HorizontalAttack and (CanWarp or PuzzleFinished(Bergelmir) or Has(Feather))) or ((HorizontalAttack and CanUse(Flare Gun)) or Has(Leather Whip) or Has(Axe) or Has(Katana) or CanUse(Earth Spear) or CanUse(Bomb) or CanUse(Caltrops))` |
|  | Shrine of the Frost Giants: Top | C-2\*, C-3\* | `WorldLevel(2)` |
|  | Shrine of the Frost Giants: Balor | C-2\*, E-1\* | `WorldLevel(2) and HorizontalAttack and (CanWarp or Has(Feather)) and Has(Claydoll Suit)` |
|  | Shrine of the Frost Giants: Blood | C-1 | `HorizontalAttack` |

---

### Baba Yaga

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Shrine of the Frost Giants: Main | C-3, C-4, E-4, E-5 | `HorizontalAttack` |
|  | Shrine of the Frost Giants: Grail | B-6, C-6, D-6, D-7 | `True` |
|  | Shrine of the Frost Giants: Left | A-6 | `HorizontalAttack` |
|  | Shrine of the Frost Giants: Top | C-3 | `True` |
|  | Shrine of the Frost Giants: Blood Tezcatlipoca | A-1 | `IsDead(Tezcatlipoca)` |

---

### Asp

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Gate of the Dead: Main | A-4, B-3, B-6, C-1, C-2, C-4, C-7\*, D-3, D-6, E-3, F-3\*, F-4\*, F-5 | `True` |
| **Hard only** | Immortal Battlefield: Main | F-5\*\*, G-4\*\* | `WorldLevel(5)` |
|  | Immortal Battlefield: Right | G-5\*\*, H-6\*\*, I-6\*\* | `WorldLevel(5)` |
|  | Immortal Battlefield: Dinosaur | G-7\*\* | `WorldLevel(5)` |

---

### Red Cap

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Gate of the Dead: Main | A-4, B-2, B-3, B-4, B-5, B-6, C-1, C-2, C-4, C-6, D-2, D-3, D-4, D-6, E-3, E-5, F-3, F-4, F-5 | `True` |
| **Hard only** | Immortal Battlefield: Main | E-6\*\*, F-2\*\*, G-2\*\*, G-3\*\*, G-4\*\*, H-2\*\* | `WorldLevel(5)` |
|  | Immortal Battlefield: Right | H-4\*\*, H-5\*\* | `HorizontalAttack and WorldLevel(5)` |

---

### Mask

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Gate of the Dead: Main | B-2\*, B-3, B-4\*, B-5, C-2, C-4\*, C-7, D-2, D-4, D-6\*, E-5, F-3, F-4, F-5 | `True` |

---

### Medjed

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Immortal Battlefield: Main | F-2\*, G-1\*, G-2\*, H-2\* | `WorldLevel(2)` |
|  | Gate of the Dead: Main | A-4\*, B-2, B-3\*, B-4\*, B-5\*, C-1\*, C-4\*, C-6, D-2, D-4\*, D-5, D-6, E-3, E-5, F-3, F-4\*, F-5 | `True` |

---

### Edimmu

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Takamagahara Shrine: Main | C-4, D-2\*, D-3, D-4\*, D-5\*, E-3 | `HorizontalAttack` |
|  | Takamagahara Shrine: Left | C-2\*, C-4 | `MeleeAttack or CanUse(Rolling Shuriken) or CanUse(Earth Spear) or CanUse(Caltrops) or CanUse(Bomb)` |
|  | Takamagahara Shrine: Bottom | C-7, D-7 | `HorizontalAttack` |
|  | Takamagahara Shrine: Blood | A-1, A-2, B-1 | `HorizontalAttack or OrbCount(3) or Has(Egg of Creation)` |
| **Hard only** | Immortal Battlefield: Bottom | B-4\*\*, B-5\*\* | `WorldLevel(5)` |
|  | Immortal Battlefield: Left | A-6\*\* | `WorldLevel(5)` |

---

### Nurikabe

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Takamagahara Shrine: Main | D-4 | `(Has(Gauntlet) and (Has(Axe) or Has(Rapier) or Has(Katana))) or (Has(Vajra) and (Has(Rapier) or Has(Katana))) or (Has(Spaulder) and Has(Rapier)) or Has(Knife)` |
|  | Takamagahara Shrine: Left | B-4\*, C-2 | `(Has(Gauntlet) and (Has(Axe) or Has(Rapier) or Has(Katana))) or (Has(Vajra) and (Has(Rapier) or Has(Katana))) or (Has(Spaulder) and Has(Rapier)) or Has(Knife)` |
|  | Takamagahara Shrine: Bottom | E-6\* | `WorldLevel(2)` |

---

### Enenra

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Takamagahara Shrine: Main | C-5, D-2\*, D-3, D-4, E-3\*, E-6, F-3 | `True` |
|  | Takamagahara Shrine: Left | B-4 | `True` |
|  | Takamagahara Shrine: Neck (F-3) | F-3 | `True` |
|  | Takamagahara Shrine: Bottom | C-6\*, C-7, D-6, E-6 | `True` |

---

### Guhin

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Takamagahara Shrine: Main | D-2, D-4, D-5, E-3, E-6 | `True` |
|  | Takamagahara Shrine: Left | C-2, C-3 | `True` |
|  | Takamagahara Shrine: Bottom | D-7, E-6 | `HorizontalAttack` |

---

### Kuda-gitsune

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Takamagahara Shrine: Entrance | D-1 | `Has(Knife) or Has(Katana) or Has(Rapier) or Has(Axe) or CanUse(Rolling Shuriken) or CanUse(Earth Spear) or CanUse(Caltrops) or CanUse(Bomb) or (Has(Leather Whip) and (Has(Spaulder) or Has(Vajra)))` |
|  | Takamagahara Shrine: Main | D-2, D-4, D-5 | `True` |
|  | Takamagahara Shrine: Left | B-4, C-3 | `True` |
|  | Takamagahara Shrine: Bottom | D-7 | `True` |

---

### Blue Skeleton

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Immortal Battlefield: Right | I-6 | `Has(Perfume)` |
|  | Icefire Treetop: Bottom | C-4\*, E-4\* | `Has(Perfume) and WorldLevel(2)` |
|  | Icefire Treetop: Sinmara | C-3\* | `Has(Perfume) and HorizontalAttack and WorldLevel(2)` |
|  | Icefire Treetop: Left | A-2\*, B-1\*, B-2\* | `Has(Perfume) and WorldLevel(2)` |
|  | Icefire Treetop: Right | F-3\* | `Has(Perfume) and HorizontalAttack and WorldLevel(2)` |
|  | Takamagahara Shrine: Entrance | D-1 | `Has(Perfume) and (Has(Knife) or Has(Katana) or Has(Rapier) or Has(Axe) or CanUse(Rolling Shuriken) or CanUse(Earth Spear) or CanUse(Caltrops) or CanUse(Bomb) or (Has(Leather Whip) and (Has(Spaulder) or Has(Vajra))))` |
|  | Takamagahara Shrine: Main | C-4, C-5, D-3, D-4, D-5 | `Has(Perfume)` |
|  | Takamagahara Shrine: Left | B-4, C-2, C-3, C-4 | `Has(Perfume)` |
|  | Takamagahara Shrine: Bottom | C-6, C-7, D-6, D-7 | `Has(Perfume)` |
|  | Heaven's Labyrinth: Main | A-2, A-3, B-1, B-3, B-4, C-1\*, C-2, C-4\*, C-5, D-1, D-2, D-3\*, D-4, D-5, E-5 | `Has(Perfume)` |
|  | Heaven's Labyrinth: Spun | A-2, A-3, B-1, B-3, B-4, C-1\*, C-2, C-4\*, C-5, D-1, D-2, D-3\*, D-4, D-5, E-5 | `Has(Perfume)` |
|  | Heaven's Labyrinth: Statue | A-5 | `Has(Perfume)` |
|  | Dark Lord's Mausoleum: Main | B-2\*, B-4\*, B-5\*, B-6\*, C-3\*, C-5\*, C-6\*, D-4\*, D-5\*, D-7\*, E-3\*, E-4\* | `Has(Perfume) and WorldLevel(2)` |
|  | Dark Lord's Mausoleum: Top | B-2\* | `Has(Perfume) and HorizontalAttack and WorldLevel(2)` |
|  | Ancient Chaos: Bottom | A-6, B-6\*, C-6\*, D-6 | `Has(Perfume)` |
|  | Ancient Chaos: Wind | D-4, D-5 | `Has(Perfume)` |
|  | Ancient Chaos: Tablet | B-4, B-5 | `Has(Perfume)` |
|  | Ancient Chaos: Main | D-3, D-4 | `Has(Perfume)` |
|  | Ancient Chaos: Blood | C-1 | `Has(Perfume)` |
| **Hard only** | Immortal Battlefield: Top Left | C-1\*\* | `(Has(Glove) or Has(Feather) or (CanReach(IBTop) and CanWarp and (CanUse(Earth Spear) or CanUse(Chakram) or CanUse(Bomb) or CanUse(Rolling Shuriken) or CanUse(Caltrops) or (Has(Gale Fibula) and HorizontalAttack)))) and Has(Perfume) and WorldLevel(5)` |
|  | Immortal Battlefield: Main | D-5\*\*, D-6\*\* | `Has(Perfume) and WorldLevel(5)` |
|  | Immortal Battlefield: Right | G-5\*\* | Same as the Normal row (extra rooms from world level 5) |
|  | Immortal Battlefield: Bottom | C-6\*\*, D-7\*\* | `Has(Perfume) and WorldLevel(5)` |
|  | Immortal Battlefield: Left | A-6\*\* | `Has(Perfume) and WorldLevel(5)` |
|  | Icefire Treetop: Bottom | C-5\*\*, E-5\*\* | Same as the Normal row (extra rooms from world level 5) |
|  | Icefire Treetop: Right | E-1\*\* | Same as the Normal row (extra rooms from world level 5) |
|  | Icefire Treetop: Vidofnir | D-6\*\* | `HorizontalAttack and Has(Perfume) and WorldLevel(5)` |

---

### Harpy

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Heaven's Labyrinth: Main | A-2, A-3\*, B-1, B-2, B-3, B-4, B-5, C-1, C-2, C-3, C-4\*, C-5, D-1, D-2, D-3\*, D-4, D-5, E-2\*, E-3 | `True` |
|  | Heaven's Labyrinth: Spun | A-2, A-3\*, B-1, B-2, B-3, B-4, B-5, C-1, C-2, C-3, C-4\*, C-5, D-1, D-2, D-3\*, D-4, D-5, E-2\*, E-3 | `True` |
|  | Heaven's Labyrinth: Statue | A-5, B-5 | `True` |

---

### Lizardman

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Heaven's Labyrinth: Main | A-2, A-3, B-1, B-2, B-3, B-4, B-5, C-3, C-4, C-5, D-1, D-2, D-3, D-5, E-3 | `True` |
|  | Heaven's Labyrinth: Spun | A-2, A-3, B-1, B-2, B-3, B-4, B-5, C-3, C-4, C-5, D-1, D-2, D-3, D-5, E-3 | `True` |
|  | Heaven's Labyrinth: Statue | A-5, B-5 | `HorizontalAttack` |

---

### Andrealphus

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Heaven's Labyrinth: Main | A-2, A-3, B-1, B-2, C-3\*, C-5\*, D-1, D-3, D-4, D-5\*, E-3\*, E-5 | `True` |
|  | Heaven's Labyrinth: Spun | A-2, A-3, B-1, B-2, C-3\*, C-5\*, D-1, D-3, D-4, D-5\*, E-3\*, E-5 | `True` |

---

### Gandharv

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Valhalla: Main | A-2\*, B-3\*, B-4, C-1, C-3 | `True` |
|  | Valhalla: Top | C-1, D-1, D-2 | `True` |

---

### Kinnara

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Valhalla: Main | A-3, A-4, B-3, C-1\*, C-4, D-3, D-4 | `True` |
|  | Valhalla: Top | C-1\*, D-1, D-2 | `HorizontalAttack` |

---

### Rakshasa

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Valhalla: Main | A-3, A-4, B-3, B-4, C-1\*, C-2, C-3\*, C-4, D-3, D-4 | `True` |
|  | Valhalla: Top | C-1\*, D-1 | `HorizontalAttack` |
|  | Valhalla: Top Right | E-2 | `True` |

---

### Carbunco

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Valhalla: Main | A-2\*, A-3, B-4, C-1, C-3, C-4\*, D-3\* | `True` |
|  | Valhalla: Top | C-1 | `True` |
|  | Valhalla: Top Right | E-2 | `True` |

---

### Cabracan

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Valhalla: Main | C-2 | `True` |

---

### Zipakna

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Valhalla: Main | D-4 | `True` |

---

### Ba

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Dark Lord's Mausoleum: Main | A-4, B-2, B-5\*, B-6, C-2, C-3, C-4, C-6\*, C-7, C-8, D-3, D-5\*, D-7\*, E-3, E-4\* | `HorizontalAttack` |
|  | Dark Lord's Mausoleum: Top | B-2, C-1\*, C-2 | `HorizontalAttack` |
| **Hard only** | Dark Lord's Mausoleum: Main | C-5\*\* | Same as the Normal row (extra rooms from world level 5) |

---

### Basilisk

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Dark Lord's Mausoleum: Main | A-3, A-4, B-2\*, B-4, B-5\*, B-6, C-2, C-3, C-4, C-5, C-7\*, D-4, D-5, D-7\*, E-3\* | `True` |
|  | Dark Lord's Mausoleum: Top | B-1, B-2\*, B-3\*, C-1\*, C-2 | `True` |

---

### Scarabaeus

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Dark Lord's Mausoleum: Main | A-3, A-4\*, B-2\*, B-4\*, B-5, B-6, C-2, C-4, C-6, C-8, D-5, D-7 | `True` |
|  | Dark Lord's Mausoleum: Top | B-2\*, C-2 | `Has(Feather)` |
|  | Tower of Oannes: Left B | C-7, C-8, C-9 | `Has(Feather)` |

---

### Soul

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Dark Lord's Mausoleum: Main | A-4, C-3, D-4, E-4 | `True` |
|  | Dark Lord's Mausoleum: Top | B-3 | `True` |
| **Hard only** | Immortal Battlefield: Main | F-2\*\*, G-1\*\*, G-2\*\*, H-2\*\* | `WorldLevel(5)` |
|  | Immortal Battlefield: Right | G-6\*\*, H-4\*\* | `WorldLevel(5)` |
|  | Immortal Battlefield: Bottom | B-6\*\*, C-7\*\*, D-7\*\* | `WorldLevel(5)` |
|  | Immortal Battlefield: Left | B-6\*\* | `WorldLevel(5)` |

---

### Simurgh

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Takamagahara Shrine: Main | C-5\*, D-2\*, E-6\* | `WorldLevel(2)` |
|  | Takamagahara Shrine: Bottom | C-7\*, D-6\*, E-6\* | `WorldLevel(2)` |
|  | Ancient Chaos: Bottom | A-4\*, A-6, B-6\*, C-5, C-6 | `True` |
|  | Ancient Chaos: Wind | D-4, D-5 | `True` |
|  | Ancient Chaos: Tablet | A-4\*, C-4 | `True` |
|  | Ancient Chaos: Main | D-2, D-3\*, D-4 | `True` |

---

### Zhulong

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Ancient Chaos: Bottom | A-4, A-5, B-6, C-5\*, D-6\*, D-7 | `Has(Claydoll Suit) or OrbCount(5) or (Has(Ice Cloak) and OrbCount(1))` |
|  | Ancient Chaos: Wind | D-4, D-5 | `CanUse(Flare Gun) or CanUse(Bomb) or CanUse(Earth Spear)` |
|  | Ancient Chaos: Tablet | A-4, A-5, B-5, C-4\* | `True` |
|  | Ancient Chaos: Main | D-4 | `True` |

---

### Azhdaha

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Ancient Chaos: Bottom | A-4, A-5\*, B-6, C-5, C-6\*, D-7 | `True` |
|  | Ancient Chaos: Tablet | A-4, A-5\*, B-4, B-5\*, C-4\* | `True` |
|  | Ancient Chaos: Main | D-1, D-3, D-4 | `True` |
|  | Ancient Chaos: Blood | C-1\*, C-3 | `True` |

---

### Galla

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Ancient Chaos: Bottom | A-4, A-5, C-5 | `True` |
|  | Ancient Chaos: Tablet | A-4, A-5, B-5, C-4 | `True` |
|  | Ancient Chaos: Main | D-1, D-4 | `True` |

---

### Minotaur

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Hall of Malice: Top | C-1\* | `WorldLevel(2)` |
|  | Hall of Malice: Left | B-3, B-4, B-5, C-2, C-3, C-4, D-2, D-4 | `True` |
|  | Hall of Malice: Right | E-4, G-4 | `True` |
|  | Hall of Malice: Awoken | A-4, E-4, E-5, F-3\* | `True` |

---

### Mammon

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Hall of Malice: Top | C-1 | `True` |
|  | Hall of Malice: Left | B-3, B-4, B-5, C-3, C-4, D-2, D-4, E-2, E-3 | `True` |
|  | Hall of Malice: Right | E-4, F-5, G-4 | `True` |
|  | Hall of Malice: Awoken | A-4, E-3, E-4, E-5 | `True` |

---

### Wyvern

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Hall of Malice: Top | C-1 | `True` |
|  | Hall of Malice: Left | B-3\*, B-4\*, C-2, C-4\*, D-2\*, E-2, E-3\* | `True` |
|  | Hall of Malice: Right | G-4 | `True` |
|  | Hall of Malice: Awoken | A-4, D-5\*, E-3\*, E-5, F-3 | `True` |

---

### Hekatonkheires

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Eternal Prison Gloom: Main | A-5, C-6\*, D-1\*, D-5\*, D-7, E-2\*, F-2, G-3\* | `True` |
|  | Eternal Prison Doom: Entrance | A-4\*, B-4\* | `WorldLevel(2)` |
|  | Eternal Prison Doom: Main | C-5, C-7, D-4, D-5\*, E-4\*, E-5\* | `True` |
|  | Eternal Prison Doom: Top | B-2, C-1\*, C-2 | `True` |
|  | Spiral Hell: Main | A-1, A-2, A-5, A-6, A-7, B-7, E-5 | `True` |

---

### Avnas

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Eternal Prison Gloom: Main | B-6, C-6, C-7, D-1, D-3, D-4, E-1, E-3, F-2 | `True` |

---

### Erinyes

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Eternal Prison Gloom: Main | C-6, C-7, D-4, E-1\*, E-2, E-3\*, F-2\*, F-3\* | `True` |
|  | Eternal Prison Doom: Entrance | A-4 | `True` |
|  | Eternal Prison Doom: Main | C-6, D-4, D-5, E-4, E-5 | `True` |
|  | Eternal Prison Doom: Top | B-2, B-3\*, C-2 | `True` |

---

### Cacus

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Eternal Prison Gloom: Main | B-6, C-5, C-6, C-7, D-3, D-4, D-5, D-6, D-7, E-2, E-3 | `True` |
|  | Eternal Prison Doom: Main | D-4, D-5, D-6, E-4 | `True` |
|  | Eternal Prison Doom: Top | B-2 | `True` |

---

### Lucifer

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Eternal Prison Gloom: Main | A-5, B-5, B-6, C-5, C-7\*, D-2, D-3, D-4\*, D-5, D-6, D-7\*, E-1, E-3 | `True` |
|  | Eternal Prison Doom: Entrance | C-4 | `True` |
|  | Eternal Prison Doom: Main | D-6 | `True` |
|  | Eternal Prison Doom: Top | C-1 | `True` |

---

### Lucifuge Rofocale

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Eternal Prison Doom: Entrance | A-4 | `HorizontalAttack` |
|  | Eternal Prison Doom: Main | D-4, D-5, D-6, E-4 | `True` |
|  | Eternal Prison Doom: Top | B-2, C-1, C-2 | `True` |

---

### Dvergr

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Roots of Yggdrasil: Birth Sigil Gate | G-1\* | `(CanWarp or Has(Birth Sigil)) and WorldLevel(2)` |
|  | Divine Fortress: Right | D-4\*, D-5\* | `WorldLevel(2)` |
|  | Divine Fortress: Main | A-4\* | `WorldLevel(2)` |
|  | Divine Fortress: Top | C-2\*, D-1\*, D-2\* | `WorldLevel(2)` |
|  | Spiral Hell: Main | B-1, B-3, C-1 | `True` |
| **Hard only** | Roots of Yggdrasil: Main | E-3\*\* | `HorizontalAttack and WorldLevel(5)` |
|  | Roots of Yggdrasil: Bottom | C-5\*\* | `WorldLevel(5)` |
|  | Annwfn: Main | C-3\*\*, D-1\*\*, D-2\*\*, E-2\*\*, E-3\*\* | `WorldLevel(5)` |
|  | Annwfn: Soul Gate | A-4\*\* | `Has(Origin Sigil) and WorldLevel(5)` |
|  | Heaven's Labyrinth: Main | B-1\*\*, B-2\*\*, B-3\*\*, B-5\*\*, C-2\*\*, D-5\*\*, E-2\*\*, E-5\*\* | `WorldLevel(5)` |
|  | Heaven's Labyrinth: Spun | B-1\*\*, B-2\*\*, B-3\*\*, B-5\*\*, C-2\*\*, D-5\*\*, E-2\*\*, E-5\*\* | `WorldLevel(5)` |
|  | Heaven's Labyrinth: Statue | A-5\*\*, B-5\*\* | `HorizontalAttack and WorldLevel(5)` |
|  | Valhalla: Main | A-2\*\*, A-3\*\*, B-3\*\*, B-4\*\*, C-3\*\*, C-4\*\*, D-3\*\* | `WorldLevel(5)` |
|  | Valhalla: Top | D-1\*\*, D-2\*\* | `WorldLevel(5)` |
|  | Valhalla: Top Right | E-2\*\* | `WorldLevel(5)` |
|  | Eternal Prison Gloom: Main | B-5\*\*, C-7\*\*, D-3\*\* | `WorldLevel(5)` |

---

### Ginnungagap

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Spiral Hell: Main | C-1, D-3, D-7, E-5 | `True` |
| **Hard only** | Roots of Yggdrasil: Main | B-2\*\*, D-2\*\*, E-3\*\* | `WorldLevel(5)` |
|  | Roots of Yggdrasil: Middle | E-4\*\* | `WorldLevel(5)` |
|  | Roots of Yggdrasil: Bottom | D-5\*\* | `WorldLevel(5)` |
|  | Divine Fortress: Right | D-3\*\*, D-4\*\*, E-3\*\*, E-4\*\* | `WorldLevel(5)` |
|  | Divine Fortress: Main | B-3\*\*, B-5\*\*, D-3\*\* | `WorldLevel(5)` |
|  | Divine Fortress: Top | C-2\*\*, D-1\*\*, D-2\*\* | `WorldLevel(5)` |
|  | Gate of the Dead: Main | B-3\*\*, B-4\*\*, C-2\*\*, C-4\*\*, C-6\*\*, D-4\*\*, E-5\*\* | `WorldLevel(5)` |
|  | Takamagahara Shrine: Main | D-3\*\*, D-5\*\*, E-3\*\*, F-3\*\* | `WorldLevel(5)` |
|  | Takamagahara Shrine: Neck (F-3) | F-3\*\* | `WorldLevel(5)` |
|  | Takamagahara Shrine: Blood | B-1\*\* | `WorldLevel(5)` |
|  | Valhalla: Main | A-3\*\*, B-4\*\*, C-1\*\*, C-3\*\*, E-3\*\* | `WorldLevel(5)` |
|  | Valhalla: Top | C-1\*\*, D-2\*\* | `WorldLevel(5) and (Has(Feather) or Has(Grapple Claw)) and Has(Origin Sigil) and Has(Birth Sigil) and Has(Life Sigil) and Has(Death Sigil) and Has(Claydoll Suit) and CanReach(ValhallaTopRight)` |
|  | Valhalla: Top Right | E-2\*\* | `WorldLevel(5)` |
|  | Ancient Chaos: Bottom | A-6\*\*, B-6\*\*, D-6\*\*, D-7\*\* | `WorldLevel(5)` |
|  | Ancient Chaos: Wind | D-5\*\* | `WorldLevel(5)` |
|  | Ancient Chaos: Main | D-3\*\* | `WorldLevel(5)` |

---

### Muspell

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Spiral Hell: Main | B-3, C-3, C-7, D-7, E-4, E-5 | `True` |
| **Hard only** | Takamagahara Shrine: Main | C-4\*\*, C-5\*\*, D-2\*\* | `WorldLevel(5)` |
|  | Takamagahara Shrine: Left | C-2\*\*, C-4\*\* | `WorldLevel(5)` |
|  | Takamagahara Shrine: Bottom | C-7\*\*, D-6\*\* | `WorldLevel(5)` |
|  | Heaven's Labyrinth: Main | A-2\*\*, B-1\*\*, B-3\*\*, C-1\*\*, C-2\*\*, C-3\*\*, C-5\*\*, D-1\*\*, D-2\*\*, D-3\*\*, D-5\*\* | `WorldLevel(5)` |
|  | Heaven's Labyrinth: Spun | A-2\*\*, B-1\*\*, B-3\*\*, C-1\*\*, C-2\*\*, C-3\*\*, C-5\*\*, D-1\*\*, D-2\*\*, D-3\*\*, D-5\*\* | `WorldLevel(5)` |
|  | Heaven's Labyrinth: Cog | A-5\*\* | `WorldLevel(5)` |
|  | Heaven's Labyrinth: Statue | A-5\*\* | `CanUse(Flare Gun) and WorldLevel(5)` |
|  | Ancient Chaos: Tablet | B-5\*\*, C-4\*\* | `WorldLevel(5)` |
|  | Ancient Chaos: Main | D-3\*\*, D-4\*\* | `WorldLevel(5)` |

---

### Managarmr

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Shrine of the Frost Giants: Main |  | `IsDead(Fenrir)` |
|  | Shrine of the Frost Giants: Grail | C-7 | `IsDead(Fenrir)` |
|  | Spiral Hell: Main | B-1, B-3, C-3, C-6 | `True` |
| **Hard only** | Gate of the Dead: Main | B-2\*\*, B-4\*\*, B-5\*\*, B-6\*\*, C-6\*\* | `WorldLevel(5)` |
|  | Valhalla: Main | A-3\*\*, A-4\*\*, B-3\*\*, B-5\*\*, C-4\*\*, D-4\*\* | `WorldLevel(5)` |
|  | Eternal Prison Gloom: Main | D-7\*\*, F-3\*\* | `WorldLevel(5)` |

---

### Berserker

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Annwfn: Right | E-5\* | `HorizontalAttack and WorldLevel(2)` |
|  | Spiral Hell: Main | A-3, A-5, B-3, B-6, C-4, C-7, E-4 | `True` |
| **Hard only** | Annwfn: Main | B-2\*\*, C-3\*\*, C-4\*\* | `WorldLevel(5)` |
|  | Annwfn: Right | E-4\*\*, F-5\*\* | Same as the Normal row (extra rooms from world level 5) |
|  | Gate of the Dead: Main | C-4\*\*, F-5\*\* | `WorldLevel(5)` |
|  | Dark Lord's Mausoleum: Main | A-4\*\*, B-5\*\*, B-7\*\*, C-3\*\*, C-4\*\*, C-6\*\*, D-4\*\* | `WorldLevel(5)` |
|  | Dark Lord's Mausoleum: Top | B-1\*\* | `HorizontalAttack and WorldLevel(5)` |
|  | Eternal Prison Doom: Main | D-5\*\*, E-5\*\* | `WorldLevel(5)` |

---

### Fjalar

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Heaven's Labyrinth: Statue | B-5\* | `HorizontalAttack and WorldLevel(2)` |
|  | Spiral Hell: Main | B-5, B-7, C-5, C-6, C-7, D-7, E-3, E-4 | `True` |
| **Hard only** | Immortal Battlefield: Top Left | C-1\*\*, C-2\*\* | `WorldLevel(5)` |
|  | Immortal Battlefield: Main | G-2\*\* | `(HorizontalAttack or Has(Feather)) and WorldLevel(5)` |
|  | Immortal Battlefield: Right | H-6\*\* | `WorldLevel(5)` |
|  | Dark Lord's Mausoleum: Main | A-3\*\*, D-5\*\* | `Has(Grapple Claw) and WorldLevel(5)` |
|  | Dark Lord's Mausoleum: Top | B-1\*\* | `WorldLevel(5)` |
|  | Hall of Malice: Left | C-3\*\*, D-2\*\* | `WorldLevel(5)` |
|  | Hall of Malice: Right | E-4\*\* | `WorldLevel(5)` |
|  | Hall of Malice: Awoken | D-5\*\*, E-4\*\*, E-5\*\* | `WorldLevel(5) and IsDead(HoM Right Path)` |
|  | Eternal Prison Doom: Main | D-6\*\* | `HorizontalAttack and WorldLevel(5)` |
|  | Eternal Prison Doom: Top | C-2\*\* | `WorldLevel(5)` |

---

### Gyonin Tribe

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Tower of Oannes: Left A | B-10, B-11, B-12, B-13, B-14, B-15, C-10, C-11, C-12, C-13, C-14, C-15 | `True` |
|  | Tower of Oannes: Right B | D-6, D-7, D-9, E-5, E-7, E-8, E-9 | `True` |

---

### Gyonin the Vogue

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Tower of Oannes: Left B | C-9 | `HorizontalAttack or OrbCount(1)` |
|  | Tower of Oannes: Right B | D-9 | `HorizontalAttack or OrbCount(1)` |

---

### Gyonin Flight Test Model

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Tower of Oannes: Left A | A-15, B-10, B-11, B-12, B-14, C-10, C-11, C-12, C-13 | `True` |
|  | Tower of Oannes: Left B | C-7, C-8, C-9 | `Has(Feather)` |
|  | Tower of Oannes: Left C Top | C-2 | `True` |
|  | Tower of Oannes: Right A | D-11, D-12, E-10, E-11 | `Has(Feather) and CanWarp` |
|  | Tower of Oannes: Right B | D-5, D-6, D-8, E-9 | `True` |

---

### Fishbone Calcium

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Tower of Oannes: Left A | A-15, B-12, B-13, B-14, C-10, C-14 | `True` |
|  | Tower of Oannes: Left C | B-4, B-5, C-4 | `True` |
|  | Tower of Oannes: Left C Top | C-2 | `True` |

---

### Gyonin Pestirylium

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Tower of Oannes: Left A | B-9 | `CanReach(TowerOfOannesLeftB) and Has(Feather) and HorizontalAttack and CanUse(Flare Gun)` |
|  | Tower of Oannes: Right A Slide | (D-11, E-10, E-11, E-12) | `True` |
|  | Tower of Oannes: Right B | D-4, D-5, E-5 | `Has(Feather)` |

---

### Fish Wall'22

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Tower of Oannes: Left A | B-14, B-15 | `True` |
|  | Tower of Oannes: Left C | B-4, B-5, B-6, C-4, C-5, C-6 | `True` |

---

### Gyo-balloon Strawberry Flavor

| Mode | Area | Rooms | Logic |
|---|---|---|---|
| **Normal** | Tower of Oannes: Right B | D-4, D-6, D-8, E-4, E-5, E-7, E-9 | `True` |
