Only classical games supported. The following have been tested (often only intro and a few minutes of gameplay, so a thorough test might yet reveal issues).

# Special cartridges
|Game|Status|
|--|--|
|Blaze Xploder|:x: Game does not even start on the Game Boy (which is weird as the pins are directly connected through the Interceptor, maybe an issue with tolerances of contact geometry?)
|Everdrive GB X5|:heavy_check_mark: (Interceptor needs at least firmware 1.0.1)|
|EZ-FLASH Junior| :heavy_check_mark:|
|Flash carts (generic)|:heavy_check_mark: (Generic flash carts to which you write the raw ROM of a game with a programmer)|
|Game Boy Camera|:heavy_check_mark:|
|Game Genie|:heavy_check_mark: (Unless you use a case with the break-out board and a long ribbon cable to place the Genie on a desk, this is mechanically unusable, though.)|


# Games

|Game|Status|
|--|--|
|Donkey Kong Land|:heavy_check_mark: Interceptor needs at least firmware 1.0.1|
|Donkey Kong Land III|:heavy_check_mark: (Short test, no known issues)|
|Final Fantasy Adventure / Seiken Densetsu: Final Fantasy Gaiden / Mystic Quest|:heavy_check_mark:/:x: Does not work on Game Boy Pocket, but on all other Nintendo systems. (I already ordered a GBP to check.)
|Fortified Zone|:heavy_check_mark: Interceptor needs at least firmware 1.0.2, title animation looks a bit glitchy|
|Kirby's Dream Land|:heavy_check_mark: (Short test, no known issues)|
|The Legend of Zelda - Link's Awakening|:heavy_check_mark: Some glitches on DMG resolved in Interceptor firmware 1.0.1|
|Mario's Picross|:heavy_check_mark: (Short test, no known issues)|
|Mega Man IV|:heavy_check_mark: (Short test, no known issues)|
|Mega Man Xtreme|:heavy_check_mark::warning: Since this game supports Game Boy Color mode as well as classical Game Boys, it will only work if it is run as a classical game, i.e. on the original Game Boy (DMG), the Game Boy Pocket or the Game Boy Light. If it runs in Color mode (i.e. Game Boy Color and newer), the Interceptor does not support this game.|
|Nemesis|:heavy_check_mark: (Short test, no known issues)|
|Pokemon Blue Edition|:heavy_check_mark: (Short test, no known issues)|
|R-Type DX|:heavy_check_mark::warning: Since this game supports Game Boy Color mode as well as classical Game Boys, it will only work if it is run as a classical game, i.e. on the original Game Boy (DMG), the Game Boy Pocket or the Game Boy Light. If it runs in Color mode (i.e. Game Boy Color and newer), the Interceptor does not support this game.|
|Sagaia|:heavy_check_mark: (Short test, no known issues)|
|Super Mario Land|:heavy_check_mark: (Short test, no known issues)|
|Super Mario Land 2 - Six Golden Coins|:heavy_check_mark: (Short test, no known issues)|
|Super Mario Land 3 - Wario Land|:heavy_check_mark: (Short test, no known issues)|
|Teenage Mutant Ninja Turtles - Fall of the Foot Clan|:x: Heavy shifting of background. This game uses hblank interrupts that might delay the vblank interrupt. No good strategy to synchronize rendering for this game (yet?).
|Tetris|:heavy_check_mark::warning: Garbage stack blocks have different design in mode B; garbage stack replaced by zeros in two-player mode if other Game Boy started the game, only different design if the Game Boy with the Interceptor started the game|