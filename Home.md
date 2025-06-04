## Project Assignment
**This is a project assignment for the 2025 Advanced Tools class of CMGT Saxion.**

For the assignment I edited the "SmartBoats" Unity Project by Yvens Serpa.
The original version of the projects was a simulation where boat and pirate actors were gathering points by retrieving boxes and conquering boats respectively. After a certain amount of seconds, the simulation resets, which causes a new set of boats and pirates to spawn using the stats of the previous rounds winners, though slightly altered for each boat. This sort of selective reproduction would find out which combination of stats would have the best overall results.

In my edited version I removed the boats from the project and focused on the pirates. I made it so that they gain points by either shooting projectiles at eachother or by collecting boxes. 

![image](https://github.com/user-attachments/assets/393b4e03-091b-4fb3-8493-c513d28ab97b)

The mutatable variables:
- **Steps**; the amount of sightlines that could detect objects.
- **Rayradius**; the width of the cone in which the sighltines fan out.
- **Sight**; the distance of the sightlines.
- **Moving speed**; the speed at which the ships move towards their chosen target.
- **Object weights**(enemy, box, projectile); how likely a ship is to move towards a certain object compared to other objects. A higher weight means the ship is more likely to chose one target over another.
- **Object distance factors**; how much the distance of an object matters for it to be chosen as a target.
- **Projectile speed**; how fast bullets move.
- **Fire rate**; how many projectiles are shot per minute.

### Test parameters
For my tests I first ran the simulation with the following "default" settings:
- **Manager**:
- Mutation factor: 	3.5
- Mutation chance: 	35
- Pirate parent size: 	2
- Timer:		15
- Kill points: 		3
- Box points: 		1
- Generations: 		50

**Boats**: 			
- Steps:  		10
- Ray radius: 		16
- Sight: 		30
- Random direction: 	-1, 1
- Moving speed:		4
- Projectile speed: 	10
- Fire rate: 		15

**Weights**:
- Enemy weight:		0
- Enemy distance:	0
- Bullet weight:	0
- Bullet distance:	0
- Box weight:		0
- Box distance:		0

I then increased and and reduced a single variable for my tests to compare the results to the defaults.

**Changes per test:**

**Test 1:**
- 25 generations
- 75 generations

I wanted to see which stats would just continue to grow or shrink over lots of generations.

**Test 2:**
- Mutation factor: 2.0
- Mutation factor: 5.0

I also wanted to test whether different mutation factors would create different dominant stats for the ships.

**Test 3:**
- Moving speed: 2
- Moving speed: 8

Finally I wanted to see if the starting stats would impact which stats would grow dominant over later generations, or if they would always favor a the same stratagies.

I ran each version of the simulation **5 times** and logged the winner data of each generation, which I then processed in excel to show the **average progression** for each variable in graphs.


## Test results

View all results [here](https://github.com/Vrechu/SmartBoats/wiki/All-graphs).

### Variable test 1: Generation count

The first variable I changed was the amount of generations I would let the simulation run for. The default amount of generations I set for the other tests was 50. For this test I did two sets of 5 runs with 25 and 75 generations. My expectation for this was that runs with higher generation counts would have similar results as those with lower generation counts, but with a continued trend. This proved to be true for most stats, for example: 

![image](https://github.com/user-attachments/assets/0e292639-fdcc-434a-8ef3-5e5cd646b5d6)

You can see here that the sight at 75 generations increases at the same rate as with fewer generations. 


I also expected to see certain stats stop increasing or decreasing after the "sweet spot" for that stat has been reached. You can see his happen for the fire rate stat. You can see here that after roughly 25 generations the curve flats out for the fire rate stat.

![image](https://github.com/user-attachments/assets/d5eacd0b-810f-4ed0-80e9-aea0dfcd2c99)


Though there are two notable exceptions, the bullet weight:

![image](https://github.com/user-attachments/assets/89e157cf-e013-4f3f-b50b-388b0dd69211)

You can see in this graph that 75 generations version follows a very different trend from the other two. 

And the enemy distance factor:

![image](https://github.com/user-attachments/assets/8fee5676-68df-4602-be14-d98790e7f010)

Here you see a similar situation with the 25 generation graph. 


This might mean these were just picked differently by chance and did not evolve optimally by "bad luck", but that is unlikely due to the multiple sample runs. What is more likely, is that these stats do not impact the win rate of a boat enough to make a difference, and therefore do not evolve as "purposefully" as other stats. 

If you compare these graphs with all other runs, you do see that they do evolve somewhat similarly, though at different scales:

![image](https://github.com/user-attachments/assets/091da952-1dee-4075-ba4c-2994ec5b7326)
![image](https://github.com/user-attachments/assets/8df9d35c-3b9f-497e-b3a5-4aa8b90f7a96)




### Variable test 2: Mutation factor

The second stat I tested was the mutation factor. This variable determines how much stats are increased whenever they mutate. The default mutation factor was 3,5. For this test I again did two sets of 5 runs: one set with mutation factor 2, and one set with mutation factor 5. For this test I expected to see whether the differences in mutation factors would change the boats' strategies or if a boat with a higher mutation factor would end up with the same stats, just faster. The latter proved to be true for almost all stats. All graphs move in the same directions for each of the stats, though at noticably different scales. Example: 

![image](https://github.com/user-attachments/assets/557cd823-9926-49d4-b991-4832a1b2b003)



There are two stats that differ slightly in that they seem to follow roughly the same line and scale for each mutation factor.
The fire rate:

![image](https://github.com/user-attachments/assets/21bdb77f-2a59-4cd2-8f69-f7498bb620e7)


And the enemy distance factor:

![image](https://github.com/user-attachments/assets/d38a3f7e-2d3c-4900-a395-a872f9c1ba74)



I also wanted to test whether a higher mutation factor would make the boat's strategy "unstable" because the stats would jump up and down too much each generation, to the point where a definitive stratagy would never be reached and all stats just keep swapping around. This seemed to be less common than I expected, though the 5 mutation factor graph does sometimes dip below or above the other graphs for certain stats like the ray radius: 

![image](https://github.com/user-attachments/assets/87e5974d-115e-4ec5-b331-0e28cbdad50d)


Though it seems that the optimal ray radius is already the same as the starting radius, so all graphs stay around that number. It does show how the higher mutation factor increases the jumps around the optimal number.




### Variable test 3: Movement speed

The third and final stat I tested was the starting movement speed. If the movement speed goes up the sight goes down. The default movement speed is 4. The test sets had a speed of 2 and 8. This stat mutates through generations and I wanted to test whether a different starting point would result in a different strategy in later generations for the boats, and whether the other stats are heavily influenced by this stat. 
The obvious first graph to look at is the speed per generation:

![image](https://github.com/user-attachments/assets/57b59806-60d3-4664-b2a2-ecf35a3100fc)

Here you can see that the movement speed for each set grew at a similar rate, just offset by their starting values. 


The most interesting stat is the bullet weight.

![image](https://github.com/user-attachments/assets/28efb3c9-21c3-4539-a247-b00607d6b674)

You can see that for boats with a low starting speed, the bullet weight does not matter much. This might be because their low speed at the start does not allow them to dodge bullets whether they choose to do so or not. And because of that high bullet weights do not survive more than others. Though the 2 starting speed graph does reach a movement speed of 8 by the 50th generation. I wonder if the bullet weight might start growing if the simulation goes on for more generations and the movement speed reaches a point where dodging bullets become viable. However the movement speed would have to be fast enough to overcome the increased projectile speed too.

![image](https://github.com/user-attachments/assets/b46f6025-277e-42ee-b938-de4b353cde42)

Here you can see that the projectile speed of 2 starting speed seems to plateau a bit around 15 m/s after generation 35.


These were the most interesting pieces of data from my smart boats simulation runs. In the [All graphs](https://github.com/Vrechu/SmartBoats/wiki/All-graphs) page, you can find the other combined graphs of all runs. You can also find the spreadsheet with more all data tables and more interactive graphs in the **Datasets folder** of this project. 