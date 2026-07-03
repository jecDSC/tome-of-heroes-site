---
title: Stat Creep
layout: default
parent: Studies
---

# **A Study: Statcreep in Fire Emblem Heroes**

Fire Emblem Heroes has been out for nearly 10 years now. During this time, over 1300 units have been added to the game's ever-growing roster. Each year, we see an increase in base stat totals and ceiling breaks for certain stats. It's only inevitable that the game sees stat increases, since it incentivizes players to spend currency - in-game or real - to pull for the latest units.

This brings up a few questions: **how significant are the changes in stats since the game's launch? What changes can we expect going into the future?**

In order to explore this question, I will conduct an analysis of the different stats of units over the years, explore to what degree statlines have changed across versions, and make a few predicitons for statlines going into the future.

---

## **Data Collection**

The dataset that will be used is one I compiled myself. My main source of data was from the [Fire Emblem Fandom](https://feheroes.fandom.com/wiki/Main_Page) site.

Here is a breakdown of all of the columns currently in this dataset.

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

There are several columns that I've decided not to list in this table. Each of the missing columns are for Boolean values indicating if a hero is a member of a category each column represents. The unlisted columns represent these hero types: `'legendary', 'specialRate', 'mythic', 'regular_5', 'entwined', 'duo', 'regular_4_3_2_1', 'emblem', 'chosen', 'aided', 'rearmed', 'harmonized', 'ghb', 'tempest', 'special', 'story', 'attuned'`.

Web-scraping to compile the dataset was done through Python via the BeautifulSoup module. You can find my code and more at my Github repository, [tome-of-heroes](https://github.com/jecDSC/tome-of-heroes).

The `release`, `version`, and `majorver` columns were pulled from individual hero pages, like [this one](https://feheroes.fandom.com/wiki/Abel:_The_Panther). All other columns were pulled from the [Level 40 Stats Table](https://feheroes.fandom.com/wiki/Level_40_stats_table). The columns not listed in the table were from hidden values that enabled filtering the table on the site. To represent this data, I combed through the HTML to find all unique values and give them their own Boolean columns. The compiled data was organized into a Pandas DataFrame, then exported as a csv file.

You can find the complete dataset at the tome-of-heroes repository or [here on Kaggle](https://www.kaggle.com/datasets/snoufoxx/fire-emblem-heroes-dataset).

---

## **Exploratory Data Analysis**

I am putting into consideration that new units may be added during the time I spend developing this project. The dataset I will be using will include data of heroes up to **June 28, 2026**.

Here's a sample of the dataset:

|     | hero                    | entry                         | move     | weapon        |  hp | atk | spd | dfn | res | total | color     | weapon-type | specialRate | chosen | ghb   | regular_5 | legendary | emblem | attuned | rearmed | special | harmonized | aided | duo   | tempest | regular_4_3_2_1 | entwined | story | mythic | release    | version | majorver | year |
| --: | :---------------------- | :---------------------------- | :------- | :------------ | --: | --: | --: | --: | --: | ----: | :-------- | :---------- | :---------- | :----- | :---- | :-------- | :-------- | :----- | :------ | :------ | :------ | :--------- | :---- | :---- | :------ | :-------------- | :------- | :---- | :----- | :--------- | ------: | -------: | ---: |
|   0 | Abel: The Panther       | Shadow Dragon / (New) Mystery | Cavalry  | Blue Lance    |  39 |  33 |  32 |  25 |  25 |   154 | Blue      | Lance       | False       | False  | False | False     | False     | False  | False   | False   | False   | False      | False | False | False   | True            | False    | False | False  | 2017-02-02 |       1 |        1 | 2017 |
|   1 | Aelfric: Custodian Monk | Three Houses                  | Infantry | Red Tome      |  43 |  40 |  31 |  20 |  37 |   171 | Red       | Tome        | False       | False  | True  | False     | False     | False  | False   | False   | False   | False      | False | False | False   | False           | False    | False | False  | 2021-09-18 |     5.9 |        5 | 2021 |
|   2 | Alcryst: Tender Archer  | Engage                        | Infantry | Colorless Bow |  39 |  43 |  46 |  30 |  24 |   182 | Colorless | Bow         | False       | False  | False | False     | False     | False  | False   | True    | False   | False      | False | False | False   | False           | False    | False | False  | 2023-07-18 |     7.7 |        7 | 2023 |
|   3 | Alcryst: Tender Groom   | Engage                        | Infantry | Red Bow       |  40 |  44 |  46 |  35 |  23 |   188 | Red       | Bow         | False       | False  | False | False     | False     | False  | False   | False   | False   | False      | False | False | True    | False           | False    | False | False  | 2024-05-20 |     8.5 |        8 | 2024 |
|   4 | Alear: Awoken Divinity  | Engage                        | Infantry | Green Breath  |  40 |  41 |  47 |  33 |  37 |   198 | Green     | Breath      | False       | False  | False | False     | True      | False  | False   | False   | False   | False      | False | False | False   | False           | False    | False | False  | 2023-08-31 |     7.8 |        7 | 2023 |

Right away, we can see that there are a few columns that are extremely identifying in nature, which would completely defeat the purpose of this study. To introduce more anonymity in my data, here are the columns I will not be using for classification and my justification for each.

- `hero`, `entry`: Each hero has a unique name and epithet, and they have a game of origin. We want to see if a hero's statline alone can identify what version a hero is from, without outright identifying them.
- `release`: Direct correlation to major game version and version. Unnecessary and can cause multicollinearity later on.
- `move`, `weapon`, `weapon-type`: Also very identifiable information, especially when paired with the above three columns. Additionally, move types have not changed at all since the game's launch, meaning they won't help identify unique versions.
- Boolean columns: They signify the special type of hero or which pools the heroes are available from when summoning. Also identifying information that is unnecessary for this particular analysis.

`version` and `majorver` are important, as they will be my predictor variables in my analysis. This will allows us to observe how granular we can be with the scope of our classifications.

Let's go through each of the changes over the years for BST, Atk, Spd, Def, and Res.

### **Base Stat Totals**

Powercreep includes the inevitable increase of stat values, creating a "need" for obtaining the most recent units to maintain a competitive edge for those who play PvP modes like Summoner Duels and Arena. Here's what the distributions of base stat totals (BST, sum of a unit's HP, attack, speed, defense, resistance) look like over the game's versions.

![BST Distributions by Major Version](../assets/statcreep/bstmajorver.png "BST Distributions by Major Version")

It seems that since the first game version, it is quite clear that the distributions have been steadily increasing in values since the game's launch. But by how much? A quick regression test gave an intercept of 146.716 and a coefficient of 5.119, indicating an average BST growth of around 5 per major game version.

### **HP**

Here's the stat distubtions for HP by major version.

![HP Distributions by Major Version](../assets/statcreep/hpmajorver.png "HP Distributions by Major Version")

A quick glance and we can see that there isn't a clear trend between these distributions. The degree of variation can differ greatly between some versions, and there's a lot of overlap as well. All of this indicates that this is a weak feature to use if we're trying to classify a unit by major version based on stats.

Additionally, some of these outliers are easily identifiable by their values (e.g. the highest outlier in major version 1 is **Arden: Strong and Tough**. He still holds the highest natural HP stat after all these years).

### **Attack**

Let's repeat the same for Attack.

![Attack Distributions by Major Version](../assets/statcreep/atkmajorver.png "Attack Distributions by Major Version")
