---
title: Speed Break
layout: default
parent: Studies
---

# **A Study: Speed Stat Ceiling Breaks**

Powercreep makes raising the stat ceiling inevitable. By releasing new units with additional stats, players are incentivized to pull for the latest units as an alternative to investing extra resources into old units to make their statlines on par with modern units. But just how much has Speed, in particular, grown over the years?

Note that this short study focuses on a unit's natural speed stat (doesn't take into consideration Dragonflowers, Resplendent stats, skills that grant visible stats, etc.).

---

## **Finding All Ceiling Breaks**

Using my dataset and Pandas, I pulled all instances where a newly-released unit had a speed stat higher than the current highest at the time. Below is the full list.

|     | hero                        | spd | release    | version |
| --: | :-------------------------- | --: | :--------- | ------: |
|   1 | Lon'qu: Solitary Blade      |  39 | 2017-02-02 |       1 |
|   2 | Mia: Lady of Blades         |  40 | 2017-11-15 |     1.8 |
|   3 | Mareeta: The Blade's Pawn   |  41 | 2019-05-10 |     3.5 |
|   4 | Mareeta: Sword of Stars     |  42 | 2019-12-06 |       4 |
|   5 | Freyja: Lady of Nightmare   |  44 | 2020-11-27 |    4.11 |
|   6 | Corrin: Starry Seer         |  45 | 2022-10-06 |     6.1 |
|   7 | Nino: Spirited Sorcerer     |  46 | 2023-01-10 |     7.1 |
|   8 | Ursula: Royal-Blue Crow     |  46 | 2023-01-10 |     7.1 |
|   9 | Bernadetta: Late Hibernator |  47 | 2023-03-07 |     7.3 |
|  10 | Karla: Spring Reveries      |  47 | 2023-03-07 |     7.3 |
|  11 | Bernadetta: Sheltered Loner |  48 | 2024-08-16 |     8.8 |
|  12 | Felix: Sword Savant         |  48 | 2024-08-16 |     8.8 |
|  13 | Sharena: Hopeful Princess   |  49 | 2025-08-15 |     9.8 |

We get this simple table above that lists each ceiling break chronologically, starting with **Lon'qu: Solitary Blade**, who held the highest speed stat upon the release of the game.

| Column  | Description                  |
| ------- | ---------------------------- |
| hero    | Name and epithet of hero     |
| spd     | Speed stat of hero           |
| release | Release date of hero         |
| version | Version hero was released in |

Below is what the breaks look like graphed versus time.

![Speed Breaks Over Time](./assets/speedbreak/spdbreaksovertime.png)

No apparent trends. There's also no guarantee that a specific year or version will see a speed ceiling break.

## Some Analysis

### A skip in stats?

Something that I immediately noticed was that **43 speed was completely skipped over**. **Freyja: Lady of Nightmare** (Mythic) went straight to **44 speed** when she released.

So who was the first 43 speed unit, and when did they appear?

The dataset says that **Katarina: Torchlit Wanderer** was the first 43 speed unit, added into the game around two months after Freyja's addition.

### Any significance to version/release dates?

Three of the breaker units are Desert banner units (**Ursula: Royal-Blue Crow** and **Nino: Spirited Sorcerer** from the Khadein banner and Katarina from the Plegian one).

Also, the last two breaks were done by Choose Your Legends units (**Bernadetta: Sheltered Loner** and **Felix: Sword Savant** for 48 speed, and **Sharena: Hopeful Princess** for 49 speed.) Both Sharena and Bernadetta were female and first place winners for CYL 8 and 9, respectively. Felix was the runner-up of the male division for CYL 8. Could this mean that the next speed ceiling break will be done by any of the winners of CYL 10? Maybe. No one else has done it yet, as of now.

### Weapon Types and Color

Here is the color distribution for all breakers.

| color | count |
| :---- | ----: |
| Red   |     6 |
| Green |     4 |
| Blue  |     3 |

And here's the distribution by weapon type.

| weapon      | count |
| :---------- | ----: |
| Red Sword   |     5 |
| Blue Bow    |     2 |
| Green Tome  |     2 |
| Blue Breath |     1 |
| Green Beast |     1 |
| Red Tome    |     1 |
| Green Axe   |     1 |

Godswords still reign supreme? Lances and axes are other choices for god units, but it seems that it's usually red swords pushing the speed boundary.

### Movement Type

| move     | count |
| :------- | ----: |
| Infantry |     7 |
| Cavalry  |     6 |

Nearly an even split! We've been seeing more speed-based skills for cavs recently, but infantry units are still the movement type with the greatest accessibility to a plethora of skills. It makes sense that no armored units are on the list, since they're mostly focused on optimized bulk and attack rather than speed. Interesting that we've seen no fliers on the list, but like cavs, they have limited access to some speed-based skills that are infantry-specific.

Here's another interesting thing I found:

|     | hero                        | move     |
| --: | :-------------------------- | :------- |
|   0 | Lon'qu: Solitary Blade      | Infantry |
|   1 | Mia: Lady of Blades         | Infantry |
|   2 | Mareeta: The Blade's Pawn   | Infantry |
|   3 | Mareeta: Sword of Stars     | Infantry |
|   4 | Freyja: Lady of Nightmare   | Cavalry  |
|   5 | Corrin: Starry Seer         | Infantry |
|   6 | Nino: Spirited Sorcerer     | Infantry |
|   7 | Ursula: Royal-Blue Crow     | Cavalry  |
|   8 | Bernadetta: Late Hibernator | Cavalry  |
|   9 | Karla: Spring Reveries      | Cavalry  |
|  10 | Bernadetta: Sheltered Loner | Cavalry  |
|  11 | Felix: Sword Savant         | Infantry |
|  12 | Sharena: Hopeful Princess   | Cavalry  |

Breakers used to be mostly infantry, but the trend shifted to cavalry units being breakers. Perhaps a cav unit, with its extra movement over infantry, seems more appealing than an infantry unit that would need some tempest status or skill, which may require a sacrifice in another skill or stat?

### Hero Availability

|     | hero                        | regular_4_3_2_1 | specialRate | regular_5 | mythic | special |
| --: | :-------------------------- | :-------------- | :---------- | :-------- | :----- | :------ |
|   0 | Lon'qu: Solitary Blade      | O               |             |           |        |         |
|   1 | Mia: Lady of Blades         |                 | O           |           |        |         |
|   2 | Mareeta: The Blade's Pawn   |                 | O           |           |        |         |
|   3 | Mareeta: Sword of Stars     |                 | O           |           |        |         |
|   4 | Freyja: Lady of Nightmare   |                 |             |           | O      |         |
|   5 | Corrin: Starry Seer         |                 | O           |           |        | O       |
|   6 | Nino: Spirited Sorcerer     |                 | O           |           |        | O       |
|   7 | Ursula: Royal-Blue Crow     |                 | O           |           |        | O       |
|   8 | Bernadetta: Late Hibernator |                 |             |           |        | O       |
|   9 | Karla: Spring Reveries      |                 |             |           |        | O       |
|  10 | Bernadetta: Sheltered Loner |                 |             | O         |        |         |
|  11 | Felix: Sword Savant         |                 |             | O         |        |         |
|  12 | Sharena: Hopeful Princess   |                 |             | O         |        |         |

Breaks started with only normal pool units. After Freyja: Lady of Nightmare breaks, the following breakers are all seasonals (incentive for players to pull limited heroes?). At least, until Choose Your Legends units become breakers. One could speculate that this was done to maximize the incentive for pulling for new or limited units. However, the other thing to consider is that even with normal pool banners, we're not guaranteed to get someone added to the 3-4 star pool or the Special rate pool.

## To Sum Up

I'm dropping a prediction. The next ceiling break will happen in August, and it'll be by a winner of Choose Your Legends 10. There's also the Choose Your Legends Shadow Cup, which we haven't gotten additional details on since the winners were announced. I don't remember if IS said that they'll be considered a normal pool banner or a special banner. Nevertheless, my prediction applies to this CYL event as well.

The game's still going strong after 10 years, and we've seen a considerable increase in overall statlines. Though, it's important to remember that it's not just statlines doing the carrying - statballs are a thing of the past. Now, it's about how many effects you have in your skills, as well as true damage and true damage reduction. Still, stats will be a baseline factor to consider when assessing how good a unit it is, especially with speed, since many skills in the game rely on this stat.

## Want to see my notebook where I did my work for this study?

You can view it here in my [Tome of Heroes Github.](https://github.com/jecDSC/tome-of-heroes/tree/main/studies)

## Join the discussion!

[View on Reddit](https://www.reddit.com/r/FireEmblemHeroes/comments/1uicqah/a_quick_study_on_spd_ceiling_breaks_in_feh/)
