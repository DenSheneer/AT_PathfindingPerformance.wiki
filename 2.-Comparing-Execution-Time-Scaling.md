# Overview
This test aims to discover the differences in execution time scaling over increasing dungeon sizes between Depth-First-Search (DFS) and A* algorithms. The implementation of the DFS algortihm is inspired from a YouTube video tutorial by [YouTube video tutorial by SilverlyBee](https://youtu.be/gHU5RQWbmWE), with some modifications to make the method recursive instead of using a while-loop. The A* algorithm was obtained from another [YouTube video tutorial by Sebastian Lague](https://youtu.be/-L-WgKMFuhE), slightly modified to work within the already-established dungeon generation context.

# Methodology
The application was used to run 110 tests with both algorithms. Between runs, the level was reloaded to use the same sequence produced by the same random seed. The random seed differed from dungeon size to dungeon size but never from run to run. The first 10 runs were excluded from the results so the program's warm-up period is not included (these execution times were always longer). The average execution time was taken per 100 tests per dungeon, per algorithm.

The execution time was 

This was repeated for map sizes:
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
![executiontimeperdungeondepth.jpg](https://github.com/DenSheneer/AT_PathfindingPerformance/blob/main/WikiMedia/executiontimeperdungeondepth.jpg)

# Observations
For smaller dungeons (size 10x10 to 30x30), the algorithms have very similar execution times. Even though both algorithms seem to scale linearly with the increasing dungeon dimensions, DFS seems to do so at a higher rate. In big O terms: both algorithms are presumably O(N) but `(DFS N > A* N)`.

Based on these results we can observe that A* is faster on avarage.