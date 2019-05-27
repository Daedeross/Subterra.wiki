There are 3 startup settings for Subterra: a name whitelist, type whitelist, and a name-blacklist. These are each semicolon (;) delimited lists of entity names or types. These must match the string found in the prototype definition (i.e. the non-localized name or type).

So say you want to allow all Assembling Machines, except Assembling Machine 1 and Refineries, and the "Gunship" from the [Aircraft](https://mods.factorio.com/mod/Aircraft) mod to be built underground. These are what you would set those settings to:
* Underground name blacklist: `assembling-machine-1;oil-refinery`
* Underground name whitelist: `gunship`
* Underground type whitelist: `assembling-machine`
Note the semicolon between `assembling-machine-1` and `oil-refinery` this is how Subterra knows where one name ends an another begins.

If you don't know the non-localized name of something, you'll have to look in the data file for the game or mod. The best place to look for these is in the `locale` folder for the mod (the vanilla game is the 'mod' called base, found in `%factorio_directory%/data/base/`. In this folder there will be one or more folders, each representing a language (EN=English, DE=German, zh-TW=Taiwanese Mandarin, etc.). Search through the **`[entity-name]`** sections of the `.cfg` files for the name you are looking for and copy the text before the equals sign (=). This is the internally used name for that entity by Factorio.

For example in `en/base.cgf` there is the line `logistic-chest-active-provider=Active provider chest`. This means that if you wanted to add "Active Provider Chest" to the blacklist, you would put the text `logistic-chest-active-provider` into the **Underground name blacklist** setting.

For adding things to the type whitelist search in the [wiki](https://wiki.factorio.com) for the type-name you want.