---
title: Speed Break
layout: default
parent: Studies
---

# **A Study: Speed Stat Ceiling Breaks**

Powercreep makes raising the stat ceiling inevitable. By releasing new units with additional stats, players are incentivi

---

## **Finding All Ceiling Breaks**

Using my dataset and Pandas, I pulled all instances where a newly-released unit had a speed stat higher than the current highest at the time. Below is the full list.

|     | hero                        | spd | release    | version |
| --: | :-------------------------- | --: | :--------- | ------: |
|   0 | Lon'qu: Solitary Blade      |  39 | 2017-02-02 |       1 |
|   1 | Mia: Lady of Blades         |  40 | 2017-11-15 |     1.8 |
|   2 | Mareeta: The Blade's Pawn   |  41 | 2019-05-10 |     3.5 |
|   3 | Mareeta: Sword of Stars     |  42 | 2019-12-06 |       4 |
|   4 | Freyja: Lady of Nightmare   |  44 | 2020-11-27 |    4.11 |
|   5 | Corrin: Starry Seer         |  45 | 2022-10-06 |     6.1 |
|   6 | Nino: Spirited Sorcerer     |  46 | 2023-01-10 |     7.1 |
|   7 | Bernadetta: Late Hibernator |  47 | 2023-03-07 |     7.3 |
|   8 | Bernadetta: Sheltered Loner |  48 | 2024-08-16 |     8.8 |
|   9 | Sharena: Hopeful Princess   |  49 | 2025-08-15 |     9.8 |

We get this simple table above that lists each ceiling break chronologically, starting with **Lon'qu: Solitary Blade**, who held the highest speed stat upon the release of the game.

| Column  | Description                  |
| ------- | ---------------------------- |
| hero    | Name and epithet of hero     |
| spd     | Speed stat of hero           |
| release | Release date of hero         |
| version | Version hero was released in |

Some Analysis

Something that I immediately noticed was that **43 speed was completely skipped over**. **Freyja: Lady of Nightmare** (Mythic) went straight to **44 speed** when she released.

So who was the first 43 speed unit, and when did they appear?

Our dataset says that Katarina: Torchlit Wanderer
