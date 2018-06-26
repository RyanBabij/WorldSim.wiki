Game features will go here.

# World Generator

Before playing, you must generate a world. The world generator primarily deals with creating landmasses, biomes, and also spawning starting tribes. There are currently several options to customise the world you create:

## World Size
Currently world size is restricted to powers of 2 (+ 1) in order to work nicely with the fractal algorithms. I could modify it to work with non-powers of 2, but that is not a priority.

A quick reference for comparison:

* 129 - Germany
* 257 - Mongolia
* 513 - Australia
* 1025 - USA + Canada + Mexico + Greenland
* 2049 - 20% of earth's surface area.
* 4097 - 80% of earth's surface area.

I doubt most games will benefit from going beyond 1025. Even though it would technically be possible to simulate at 1:1, it would probably make the game boring. Therefore some scaling will likely be used to move points of interest closer together.

## Fragmentation
Increases the likelihood of the land being broken up into more islands and continents. Generally a value of 0 is good for normal gameplay.