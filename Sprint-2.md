The goal by the end of sprint 2 is to have a dungeon with a starting room, a solvable generated path, an exit room, and auxiliary rooms spawned in. I 

We can start with building an exit room. This room has no exits and a collision object that will end the game. With the exit built we can start by having it spawn after 1 room. 

When my room spawn limit was set to 0 a single room was still spawning after the starting room, I quickly realised it was because the RSL check is done at the end of the loop, so I have moved it to the start and now it spawns the correct number of rooms even at 0.

Then we can have it spawn after 5, then 10, then 15 and then that should be enough, but we will go until say 50 or 100 why not. See if the infinite loop still happens.

An infinite loop regularly occurs when the RSL is above 25 and there is no delay added prior to the new room spawning. With the delay it's stable tested up to 100 rooms. The exit room was not following the overlap rules, so added the check into the event. Tested several runs through the loop and saw the exit room ID value hit a high of 8, so that implies it should be working properly now.

Now we need to find a way to make sure the dungeon exit is always reachable. The easy way I will try first will be a random walk, and then if I have time I want to experiment with wave function collapse.

As it turns out, the way the rooms spawn off each other means that it was always going to be solvable, but an issue with exit placement means sometimes it will be easier to solve than others.

The issue of exit room placement persists, sometimes it will be placed one or two rooms away from the starting room. To fix this I have reworked the room generator into a primary path generator. It will only spawn rooms from the exits of the last room, but the list of all the old exits still exists so we can spawn the auxiliary rooms.

After that we spawn aux rooms. Making rooms spawn after the exit means running code adapted from the original generator after the initial room spawn limit is reached, which we will need to change to something like primary path limit for the first generator. I created some integer variables a function to set the aux rooms limit from a total room limit minus the primary path limit, and exposed them in the editor to make testing simpler.

The code to spawn the aux rooms was copied straight out of my primary path code so during the polishing phase i would like to try and refactor it for them both, but for now it works. Well it took a while to work, first the aux rooms were spawning at the same time as the primary path so I moved the node to run after the primary path limit has been reached. Then they were only spawning on exits created by new aux room spawns, so i traced where I was missing my exit list and where it should have been appending and now the generator builds a primary path, places the exit at the end of that path, then spawns in the remaining rooms from any random exit still in the list. Tested with my safe room counts so far.

I began working with the wave function collapse experiment, I was able to successfully spawn a square grid of random rooms by running a nested for loop where the parent class is spawned (grid) times before repeating the grid row (grid) times, then replaces the actor with a random child, which are the rooms. Once it's working I'll test with different grid dimensions.

The collapsing part has been much harder than originally thought, but I am currently able to have it pick a random grid room and replace it with a empty room, so once I figure it out I can just attach it there instead.
