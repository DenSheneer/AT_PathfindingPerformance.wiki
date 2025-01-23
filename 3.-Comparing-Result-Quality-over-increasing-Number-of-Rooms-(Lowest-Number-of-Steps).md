# Overview
Algorithm result quality is measured by the number of steps the algorithms returns. The less amount of steps, the better.

The implementation of the DFS algortihm is inspired from a YouTube video tutorial by [YouTube video tutorial by SilverlyBee](https://youtu.be/gHU5RQWbmWE), with some modifications to make the method recursive instead of using a while-loop. The A* algorithm was obtained from another [YouTube video tutorial by Sebastian Lague](https://youtu.be/-L-WgKMFuhE), slightly modified to work within the already-established dungeon generation context.

# Methodology
The application was used to run 110 tests with both algorithms. Between runs, the level was reloaded to use the same sequence produced by the same random seed. The random seed differed from dungeon size to dungeon size but never from run to run. The first 10 runs were excluded from the results so the program's warm-up period is not included. (This was only nessecary for [Execution Time Test](https://github.com/DenSheneer/AT_PathfindingPerformance/wiki/Comparing-Execution-Time-Scaling), not for this test specifically.) The average step count was taken per 100 tests per dungeon, per algorithm.

The test was performed on a system with the following specifications:
* Ryzen 7 5800H
* 16 GB DDR4
* Laptop RTX 3050 ti

During the test, no additional applications were opened on the system and none were closed.

The test was run with the following dungeon sizes and random seeds:

* 10x10 (78 rooms, seed 9999)
* 20x20 (248 rooms, seed 9999)
* 30x30 (833 rooms, seed 9999)
* 40x40 (1551 rooms, seed 50)
* 50x50 (2076 rooms, seed 50)
* 60x60 (1958 rooms, seed 80)
* 70x70 (4261 rooms, seed 50)
* 80x80 (4752 rooms, seed 10)
* 90x90 (3051 rooms, seed 10)
* 100x100 (5172 rooms, seed 50)

# Result
![stepsperdungeonsize.jpg](https://github.com/DenSheneer/AT_PathfindingPerformance/blob/main/WikiMedia/stepsperdungeonsize.jpg)

# Observations
It is expected that the avarage solution's number would increase as the dungeon gets larger. However, based on the results, DFS clearly seems to perform increasingly worse compared to A*. This is presumably due to the nature of DEPTH first. When a dungeon's depth increases, the likelihood of DFS returning a solution with a large number of unnessecary steps also increases. A* does not suffer from this; it always find the shortest path.
