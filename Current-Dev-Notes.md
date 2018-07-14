The current focus is to get resources placed down on the map, and to program some basic AI to make use of them. Additionally I will also make Tribes put down some artifacts.

# Hardcoded biomes

Currently I'm working on Biome handling. I was initially going to have them dynamic, that is, the user may specify their own biomes. I am not sure if this is going to be a practical approach. It will complicate the gameplay and development too much. Therefore I've decided to go with hardcoded biomes. Biome settings can still be tweaked of course. So if you want to make a desert planet for some strange reason then you could do that.

# Resources

Each tile can have resources. For now I'm working on getting Metal into the game. For now there's just going to be a generic Metal resource, and it will be located in mountains. Once I have that implemented, I will want to make the Dwarves mine it and hopefully do something useful with it.

Dwarven civs will accumulate resources based on their mining. For now there will be nothing but a number displayed. Dwarves might be able to convert 1 metal into 1 soldier or something.

# Artifacts

Human Tribes will sometimes drop an artifact on the World. Right now I am making them drop gems, because I thought the sprite looked cool. The artifacts will sometimes need information linking them back to the person/tribe/culture that created them. This is cool because when a player discovers an arrowhead on the ground, they might not actually just see an arrowhead, but it might be an ancient dwarven arrowhead dating back to the year X. I dunno I think it will be cool.

Anways the next step is to work on this linking feature. I will make it so you can click on the gems and maybe it'll make up something about them, and it'll also tell you who made them (for now it'll just pick a random person from the tribe).

# GUI

We need even more menus. There's a list of Tribes and a list of Civs. Tribe details menu goes to a list of Characters in that tribe. Civ details menu must go to a list of settlements owned by that Civ, and then of course each settlement gets its own menu. It feels a bit redundant having both a Tribe and Civ menu, so I might merge them in the future. For now I think I'll keep the menus all spread out.