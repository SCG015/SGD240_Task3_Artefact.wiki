The goal by the end of sprint 2 is to have a dungeon with a starting room, a solvable generated path, an exit room, and auxiliary rooms spawned in. I 

We can start with building an exit room. This room has no exits and a collision object that will end the game. With the exit built we can start by having it spawn after 1 room. 

When my room spawn limit was set to 0 a single room was still spawning after the starting room, I quickly realised it was because the RSL check is done at the end of the loop, so I have moved it to the start and now it spawns the correct number of rooms even at 0.

Then we can have it spawn after 5, then 10, then 15 and then that should be enough, but we will go until say 50 or 100 why not. See if the infinite loop still happens.

An infinite loop regularly occurs when the RSL is above 25 and there is no delay added prior to the new room spawning. With the delay it's stable tested up to 100 rooms. The exit room was not following the overlap rules, so added the check into the event. Tested several runs through the loop and saw the exit room ID value hit a high of 8, so that implies it should be working properly now.

Now we need to find a way to make sure the dungeon exit is always reachable. The easy way I will try first will be a random walk, and then if I have time I want to experiment with wave function collapse.

As it turns out, the way the rooms spawn off each other means that it was always going to be solvable, but an issue with exit placement means sometimes it will be easier to solve than others.

The issue of exit room placement persists, sometimes it will be placed one or two rooms away from the starting room. To fix this I have reworked the room generator into a primary path generator. It will only spawn rooms from the exits of the last room. (For the next bit need to make sure that the list of all the old exits still exists to spawn the auxiliary rooms)

After that we spawn aux rooms. Making rooms spawn after the exit means running code adapted from the original generator after the initial room spawn limit is reached, which we will need to change to something like primary path limit for the first generator.
(Results go here)
