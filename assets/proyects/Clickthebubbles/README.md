[← Back to the portfolio](../../../README.md)

# Click the Bubbles

**Browser game · Beta 2.28 · Private source**  
[Play Click the Bubbles ↗](https://clickthebubbles.com/) · [Classic mode](#classic-mode) · [Arcade](#arcade) · [Mobile layouts](#mobile-layouts) · [Release notes](#release-notes)

I built Click the Bubbles around a simple decision. Do you go for the nearest bubble, or chase a golden one while the cortisol meter keeps climbing? A run ends when the meter fills. Between runs, players can change their bubble skin, collect pets and unlock worlds.

![Main menu with pixel art scenery, quick actions and world selection](Menu.png)

## Classic mode

The playfield uses HTML Canvas. I keep the score, cortisol and level progress in a separate strip so players can check all three without looking away from the targets for long. The gold ring and snowflake help distinguish special bubbles from regular ones.

![A level four run with golden bubbles, an ice bubble and the cortisol meter](Game.png)

I use JavaScript and Socket.IO to connect the game to a Python backend. The browser animates bubbles between updates, while accounts and persistent progress use PostgreSQL. Classic runs have online rankings.

## Arcade

A short session can focus on a single skill. Time Trial gives players 90 seconds to score. In Precision, one miss breaks the combo. Boss Rush asks players to destroy three cores before time runs out. Arcade records stay on the device, separate from the classic leaderboard.

<p align="center">
  <img src="Arcade.png" alt="Ten arcade modes with a weekly route and a bestiary" width="49%"/>
  <img src="Boss.png" alt="First core in Boss Rush with a timer and a health bar" width="49%"/>
</p>

## Mobile layouts

I moved the desktop shortcuts to the bottom of the phone screen so they stay within thumb reach. The account panel shows four stats first. Changing a username and changing a password each have their own expandable form, with sign-out kept separate.

<p align="center">
  <img src="Mobile.png" alt="Mobile menu with a bottom navigation bar" width="35%"/>
  <img src="Account.png" alt="Demo account with lifetime stats and separate settings for name and password" width="35%"/>
</p>

One issue turned up when resizing the window. The canvas grew, but the floating bubbles stayed clustered in their original positions. I now distribute them across the screen at launch and scale their coordinates whenever the viewport changes.

## Release notes

The game interface supports six languages. The release reader also offers Japanese. Players can switch languages while keeping the same update open. For version 2.28, I used the creator’s note to invite players to pick a new skin and spot it in the menu background.

![Version 2.28 with the Spanish creator’s note and language selector](Releases.png)

*These screenshots show a local preview with sample gameplay and a fictional player. The mobile views were captured in a desktop browser at phone width.*
