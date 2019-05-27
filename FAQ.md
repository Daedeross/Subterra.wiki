# Frequent comments and questions

### I just started a game/loaded a save and my game freezes/slows down!
SubTerra, by its nature increases the the size of world. Depending on your settings, it will add 1 to 5 new surfaces (each surface is, in essence it's own game world) each which are kept in lock-step with each other in terms of generation. When a chunk is generated on one surface (for example 'nauvis', the default-and only-surface in vanilla Factorio) SubTerra will request that the game engine to generate the same chunk coordinates in all underground surfaces. In addition, once a chunk is generated in one of these underground layers, SubTerra will remove all entities and decoratives and replace the tiles with it's own. There is likely improvement to be done with this last part since a lot has changed with the API since I wrote that part 3 years ago.

When loaded into an existing world for the first time, SubTerra has to catch up with all the chunks already generated on the main map. The more of the map that is already generated and the greater your max-depth setting, the longer it will take to catch up. If you think about it, SubTerra is trying to do what Factorio did over many hours of play. I made the decision to do this processing up-front so as to avoid placing things on chunks that have not been generated yet.

From my testing with the max-depth set to 5 (the highest), a new world will be slow for about a minute or two and a factory that is already launching rockets but not explored much beyond its borders will take 5-10 minutes to catch up. Once caught up, you should not notice a slow-down until the factory gets very large.

### I want to build X underground, can you add X to SubTerra?
Except for special cases, I will not add specific entities to the allowed underground list. However, you can add them yourself!

See [this wiki page](https://github.com/Daedeross/Subterra/wiki/Adding-entries-to-the-Underground-Whitelist-or-Blacklist) for instructions
