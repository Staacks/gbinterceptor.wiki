Only classical games are supported. The following games and special cartridges have been tested.

Many thanks to [Megabusterretro](https://github.com/Megabusterretro), [Joe Ray Six](https://twitter.com/SixNinjaFists) and [CatHouse Games](https://twitter.com/CatHouseGames) for their epic testing! (I still have to catch up with their lists.)

# Symbols used in the list

:heavy_check_mark: Works fine

:warning: See note next to the symbol (usually a minor glitch that does not affect the game much)

:x: Crash or deal-breaking glitch (see note next to the symbol)

:question: Status unclear, see note for more info.

:rainbow: This game supports Game Boy Color mode as well as classical Game Boys, it will only work if it is run as a classical game, i.e. on the original Game Boy (DMG), the Game Boy Pocket or the Game Boy Light. If it runs in Color mode (i.e. Game Boy Color and newer), the Interceptor does not support this game.

# Special cartridges
|Game|Status|Note|
|--|:--:|--|
|Blaze Xploder|:x:| Game does not even start on the Game Boy (which is weird as the pins are directly connected through the Interceptor, maybe an issue with tolerances of contact geometry?)
|Everdrive GB X5|:heavy_check_mark:||
|EZ-FLASH Junior|:heavy_check_mark:||
|Flash carts (generic)|:heavy_check_mark:| Generic flash carts to which you write the raw ROM of a game with a programmer|
|Game Boy Camera|:heavy_check_mark:||
|Game Genie|:heavy_check_mark:| Unless you use a case with the break-out board and a long ribbon cable to place the Genie on a desk, this is mechanically unusable, though.|


# Games

|Game|Status|Note|
|--|:--:|--|
|Arcade Classic No.4 - Defender & Joust|:heavy_check_mark:/:x:| Tile glitches in Defender, Joust seems ok|
|Bart Simpson Escape from Camp Deadly|:question:| Currently discussed in [#9](https://github.com/Staacks/gbinterceptor/issues/9)|
|Baseball|:heavy_check_mark:||
|Bases Loaded|:question:| Currently discussed in [#9](https://github.com/Staacks/gbinterceptor/issues/9)|
|Batman - Return of the Joker|:heavy_check_mark:||
|Battle Bull|:heavy_check_mark:||
|Battletoads & Double Dragon|:x:| Heavy distortion|
|Blades of Steel|:heavy_check_mark:||
|Bubble Bobble|:heavy_check_mark:||
|Bugs Bunny Crazy Castle|:heavy_check_mark:||
|Daedalian Opus|:question:| Currently discussed in [#9](https://github.com/Staacks/gbinterceptor/issues/9)|
|Darkwing Duck|:heavy_check_mark:||
|Donkey Kong Land|:heavy_check_mark:||
|Donkey Kong Land II|:heavy_check_mark:||
|Donkey Kong Land III|:heavy_check_mark:| (Short test, no known issues)|
|F-1 Race|:heavy_check_mark:||
|Fighting Simulator|:heavy_check_mark::warning:| Sprite glitches, but gets fixed on next level|
|Final Fantasy Adventure / Seiken Densetsu: Final Fantasy Gaiden / Mystic Quest|:heavy_check_mark:/:x:| Does not work on Game Boy Pocket, but on all other Nintendo systems. (I already ordered a GBP to check.)|
|Fortified Zone|:heavy_check_mark:| Interceptor needs at least firmware 1.0.2, title animation looks a bit glitchy|
|Gargoyle's Quest|:heavy_check_mark:||
|Home Alone 2|:heavy_check_mark:||
|In your Face|:heavy_check_mark:||
|James Bond 007|:heavy_check_mark:||
|Ken Griffey Jr. Presents Major League Baseball|:heavy_check_mark:||
|Kirby's Dream Land|:heavy_check_mark:||
|Legend of Zelda - Link's Awakening|:heavy_check_mark:||
|Mario's Picross|:heavy_check_mark:| (Short test, no known issues)|
|Mario Land 2|:heavy_check_mark:||
|Mega Man III|:heavy_check_mark:||
|Mega Man IV|:heavy_check_mark:| (Short test, no known issues)|
|Mega Man Xtreme|:heavy_check_mark::rainbow:||
|Miner 2049|:heavy_check_mark:||
|Mole Mania|:question:| Currently discussed in [#9](https://github.com/Staacks/gbinterceptor/issues/9)|
|NBA All Star Challenge|:heavy_check_mark:||
|NBA All Star Challenge 2|:heavy_check_mark:||
|NBA Jam 99|:heavy_check_mark::rainbow:||
|NHL Hockey '95|:heavy_check_mark:||
|Nemesis|:heavy_check_mark:| (Short test, no known issues)|
|Operation C|:heavy_check_mark:||
|Pokemon Blue Edition|:heavy_check_mark:||
|Pokemon Red Edition|:heavy_check_mark:||
|Pokemon Yellow Edition|:heavy_check_mark:||
|Popeye 2|:heavy_check_mark:||
|Primal Rage|:heavy_check_mark:||
|Q Billion|:heavy_check_mark:||
|R-Type DX|:heavy_check_mark::rainbow:||
|Rampage|:heavy_check_mark::rainbow:||
|Ren & Stimpy Show, The - Veediots!|:heavy_check_mark:||
|Rescue of Princess Blobette|:heavy_check_mark:||
|Revenge of the Gator|:heavy_check_mark:||
|Rockman World 3|:heavy_check_mark:||
|Rockman World 4|:heavy_check_mark:||
|Rockman World 5|:heavy_check_mark:||
|Sagaia|:heavy_check_mark:| (Short test, no known issues)|
|Shanghai|:heavy_check_mark:||
|Samurai Showdown|:x:| Many glitches, especially on status bars|
|Snow Bros.|:heavy_check_mark:||
|Spot|:heavy_check_mark::warning:| Can't see game mode selector, game works fine|
|Spot - The Cool Adventure|:heavy_check_mark:||
|Star Wars (Capcom)|:heavy_check_mark:||
|Street Fighter II|:heavy_check_mark:||
|Super Mario Land|:heavy_check_mark:| (Short test, no known issues)|
|Super Mario Land 2 - Six Golden Coins|:heavy_check_mark:| (Short test, no known issues)|
|Super Mario Land 3 - Wario Land|:heavy_check_mark:| (Short test, no known issues)|
|Tecmo Bowl|:heavy_check_mark:||
|Teenage Mutant Ninja Turtles - Fall of the Foot Clan|:x:| Heavy shifting of background. This game uses hblank interrupts that might delay the vblank interrupt. No good strategy to synchronize rendering for this game (yet?).|
|Tetris|:heavy_check_mark::warning:| Garbage stack blocks have different design in mode B; garbage stack replaced by zeros in two-player mode if other Game Boy started the game, only different design if the Game Boy with the Interceptor started the game|
|Tiny Toon Adventures 2 - Montana's Movie Madness|:heavy_check_mark:||
|WWF Superstars|:heavy_check_mark:||
|Yoshi|:heavy_check_mark:||
|Zoop|:question:| Currently discussed in [#9](https://github.com/Staacks/gbinterceptor/issues/9)|
