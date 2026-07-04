---
title: Dataset
layout: default
nav_order: 2
---

# Dataset

<div style="display: flex; justify-content: start; align-items: center; gap: 10px;">
  <div style="flex: 1; padding: 10px; border-radius: 5px;">
    <p>I've compiled a cleaned dataset through scraping data from the Fire Emblem Heroes fandom page - specifically the individual hero pages and the Level 40 Stats Table.</p>
    <p>Additional columns and dataset variants are in the works! (Dragonflower stats, Voice Actor, Artist, In-Game ID, etc.)</p>
  </div>
  <div style="flex: 1; padding: 10px; border-radius: 5px;">
    <a href="https://feheroes.fandom.com/wiki/Main_Page"><img src="https://static.wikia.nocookie.net/feheroes_gamepedia_en/images/b/bc/Wiki.png" alt="feheroes.fandom.com"></a>
  </div>
</div>

[View/Download Full Dataset Here](https://www.kaggle.com/datasets/snoufoxx/fire-emblem-heroes-dataset)

Here are the columns available in the dataset.

| Column      | Contains                                            |
| ----------- | --------------------------------------------------- |
| hero        | Name and epithet of the hero.                       |
| entry       | Fire Emblem game the hero is from.                  |
| move        | Move type of the hero.                              |
| weapon      | Weapon of the hero (color + weapon type).           |
| hp          | Hit points stat of the hero.                        |
| atk         | Attack stat of the hero.                            |
| spd         | Speed stat of the hero.                             |
| def         | Defense stat of the hero.                           |
| res         | Resistance stat of the hero.                        |
| total       | Stat total of the hero.                             |
| color       | Weapon color of the hero.                           |
| weapon-type | Weapon type of the hero.                            |
| release     | Date the hero was added to the game.                |
| version     | Game version when hero was added to the game.       |
| majorver    | Major game version when hero was added to the game. |

There are several columns that are for Boolean values indicating if a hero is a member of a category each column represents: `'legendary', 'specialRate', 'mythic', 'regular_5', 'entwined', 'duo', 'regular_4_3_2_1', 'emblem', 'chosen', 'aided', 'rearmed', 'harmonized', 'ghb', 'tempest', 'special', 'story', 'attuned'`.

Below is a short sample of the dataset.

|     | hero                    | entry                         | move     | weapon        |  hp | atk | spd | def | res | total | color     | weapon-type | specialRate | chosen | ghb   | regular_5 | legendary | emblem | attuned | rearmed | special | harmonized | aided | duo   | tempest | regular_4_3_2_1 | entwined | story | mythic | release    | version | majorver |
| --: | :---------------------- | :---------------------------- | :------- | :------------ | --: | --: | --: | --: | --: | ----: | :-------- | :---------- | :---------- | :----- | :---- | :-------- | :-------- | :----- | :------ | :------ | :------ | :--------- | :---- | :---- | :------ | :-------------- | :------- | :---- | :----- | :--------- | ------: | -------: |
|   0 | Abel: The Panther       | Shadow Dragon / (New) Mystery | Cavalry  | Blue Lance    |  39 |  33 |  32 |  25 |  25 |   154 | Blue      | Lance       | False       | False  | False | False     | False     | False  | False   | False   | False   | False      | False | False | False   | True            | False    | False | False  | 2017-02-02 |       1 |        1 |
|   1 | Aelfric: Custodian Monk | Three Houses                  | Infantry | Red Tome      |  43 |  40 |  31 |  20 |  37 |   171 | Red       | Tome        | False       | False  | True  | False     | False     | False  | False   | False   | False   | False      | False | False | False   | False           | False    | False | False  | 2021-09-18 |     5.9 |        5 |
|   2 | Alcryst: Tender Archer  | Engage                        | Infantry | Colorless Bow |  39 |  43 |  46 |  30 |  24 |   182 | Colorless | Bow         | False       | False  | False | False     | False     | False  | False   | True    | False   | False      | False | False | False   | False           | False    | False | False  | 2023-07-18 |     7.7 |        7 |
|   3 | Alcryst: Tender Groom   | Engage                        | Infantry | Red Bow       |  40 |  44 |  46 |  35 |  23 |   188 | Red       | Bow         | False       | False  | False | False     | False     | False  | False   | False   | False   | False      | False | False | True    | False           | False    | False | False  | 2024-05-20 |     8.5 |        8 |
|   4 | Alear: Awoken Divinity  | Engage                        | Infantry | Green Breath  |  40 |  41 |  47 |  33 |  37 |   198 | Green     | Breath      | False       | False  | False | False     | True      | False  | False   | False   | False   | False      | False | False | False   | False           | False    | False | False  | 2023-08-31 |     7.8 |        7 |
