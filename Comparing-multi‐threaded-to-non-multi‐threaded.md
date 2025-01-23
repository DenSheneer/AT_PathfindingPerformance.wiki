# Overview
This is a smaller test compared to the other two. It aims to discover how running a DFS algorithm in multi-thread affects execution time compared to non multi-threaded DFS.

# Methodology
One dungeon of size 50x50 and random seed 9999 was used to test the application's supported algorithms.

These are:
* DFS (executed normally as a method)
* DFS as async Task (executed with the `await` keyword.
* DFS in multi-thread (same code as other DFS, but now ran through `Task.Run()`
* A* (executed normally as a method)

# Result
![executiontimeperdungeondepth.jpg](https://github.com/DenSheneer/AT_PathfindingPerformance/blob/main/WikiMedia/executiontimeperalgorithm.jpg)

# Observations
Based on the result, it is clear that the multi-threaded approach performs the worst. This is presumably due to overhead of making a new threaded process. However, this approach might actually be more benificial if it prevents drops in framerate, as the process is devided over multiple game Updates rather than just one.

The async approach differs slightly compared to the normal approach, however this is likely due to margin of error. The async approach compared to the normal approach might be functionally identical. This would make sense, as calling the method with `await` alone still executes it on the main thread. A possible benefit from async compared to normal execution is that processes such as a loading bar can be updated while the pathfinding code is still running.

A* and DFS seem within margin of error as well, but the differences between these algorithms are further explored in the [Comparing Execution Time Scaling section](https://github.com/DenSheneer/AT_PathfindingPerformance/wiki/Comparing-Execution-Time-Scaling).