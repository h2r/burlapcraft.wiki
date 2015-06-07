### Getting Started
To test the MOD, start Minecraft by running the following command from the forge directory (created by following the [installation instructions](https://github.com/h2r/burlapcraft/wiki/Installing-BurlapCraft))
```
./gradlew build
```
```
./gradlew runClient
```
Once Minecraft is running, click on "Mods" and verify that BurlapCraft is listed and click "Done" once verified. Create a new world in Survival mode.  Enter the world.  The new world has several existing dungeons created by the mod.   If you look straight upwards from your spawn point, you should see them floating in the air. Depending on your system speed, you may need to wait for the dungeons to load before teleporting.

Note that new worlds creating in this instance of Minecraft will not have the dungeon.  To start over, you have to exit Minecraft, restart the gradlew runClient command, and then create a new dungeon.  Similarly, going back to existing worlds and using the dungeons is not yet supported. 

### Controls
For those of us new to Minecraft, here are some basic controls.
* Use 'w', 'a', 's', and 'd' to move around in Cartesian coordinates.
* 'Shift' crouches and 'Space' jumps.
* Use the mouse to look around and change direction. 
* Use the mouse wheel to change the item in your hand.
* Left click to strike with the item in your hand. Right click to use the item's alternate ability.
* To enter commands, you will first need to press 't' to bring up a blank prompt, or press '/' to bring up a prompt with '/' already inserted.

### Grid Dungeon
The Grid dungeon is a grid-world where the agent needs to move around the world to achieve a goal.  The goal is marked with a gold block.  (Note:  If you spawned in a snowy Biome, there are some bugs and planning will not work; just kill Minecraft, start over until you get one without snow.)
  * Teleport to the finder dungeon. Enter `/tele grid`.
  * Leave a dungeon. To leave a dungeon at any time, enter `/tele out`.
  * Run bread-first search planning.  This module uses a pre-defined model of the dungeon. From within the finder dungeon, run `/bfs`. You should see the plan printed out on the console, and the agent should move and follow the plan to reach the cell adjacent to the yellow block.  If you move the agent around the cell, and rerun /bfs, it should move to the yellow block from wherever it is currently standing.
  * Run A-star planning. This algorithm works similarly to BFS, using a pre-defined model, but incorporates a reward function that says "lava is bad". To run it, enter `/astar`. The default mode executes the algorithm in a closed-loop mode which will account for commands entered by the user and recover from errors online. To run in open-loop mode, enter `/astar open`; this plans once upon execution and will not account for input given by the user mid-execution.
  * Next try to learn a model.  This algorithm learns the transition and reward function for the dungeon using a tabular representation. To run it, enter `/rmax`
When you run it, you should see the agent begin moving around the dungeon.

### Maze Dungeons
Try your hand at a maze!
  * Enter `/tele maze0` and you will be transported to the zeroth maze. This maze is easily solved with BFS or astar. Go ahead and give it a try! Both algorithms should take you to the golden goal block.
  * It's also fun to watch from third person mode. Press F5 to have an out-of-body experience. If you press F5 some more, you can cycle back into first person mode.
  * Now let's try the first maze. Enter `/tele maze1` to get there. This maze is similar to the zeroth but has some blocks in the way. Try to solve it as before. What happens? Nothing. Why? The state space has now exploded. Each block can be destroyed, collected, and potentially placed in many locations. There is not enough memory in the world to enumerate the configurations that could result.
  * Fortunately, there is an elementary action prior that can prune the resulting search space down to a tractable size. Enter `/astar closed noplace` to tell the agent that it need not consider placing blocks when forming its plan. The agent should make its way to the goal block, destroying only those blocks that lie in its path. BFS should work, too.

### Bridge Dungeon
* Teleport to the bridge dungeon by typing `/tele small_bridge` in the Minecraft console.   The agent should teleport to a small dungeon with lava.   Run `/astar` and the agent should approach the block, mine it, go to the trench, create a bridge with the mined block, and walk across the bridge to the goal.
