## About

A Meatly Breakout is a simple breakout clone, played on a virtual meatly tablet.

The original concept was to have the player create sprites and design levels (thus, the player would get a tiny taste of a day in the life of a gamedev); after several chats with the idea fairy and more than a few glitches, there wasn't enough time to include the gamedev portions. Perhaps after some refactoring...

Code will live in the develop branch until after judging & refactoring.

The MeatlyJam submission itself is at commit [17474353](https://github.com/psema4/meatlyjam/commit/17474353580ac4ba801c5a8f5d8e77418630baa7) and a follow-up build for side-loading the game on android 4.4 lives [here](https://github.com/psema4/meatlyjam/blob/develop/android/ameatlyoutbreak-debug.apk?raw=true).

NOTE: This game (and the android package in particular) is *not* production ready.

Play Now: http://psema4.github.io/meatlyjam/

## What went well

* Simple build tool
  * node.js
  * browserify
  * bower
* Soundcloud
  * had to debowerify the soundcloud-audio bower module, but otherwise very smooth setup
* Phaser
  * Well structured, conducive to rapid prototyping

## What did not

* Lack of phaser experience
  * app structure is a mess due to poor inital choices + too many globals
  * To much jumping between docs, examples, and tutorials resulting in horrible, oft-repeated mashed-up code
* arcade bodies don't rotate?