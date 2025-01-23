# Dungeon Generation
The application (app) that can be used to gather pathfinding performance results is a Unity executable. The app features simple buttons and input fields that enable the creation of a dungeon.

The input fields relevant for dungeon creation are:
* Dungeon width (X)
* Dungeon height (Y)
* A random seed

The dungeon creation process was inspired by a [YouTube video tutorial by SilverlyBee](https://youtu.be/gHU5RQWbmWE?list=LL). It is based on a depth-First Search (DFS) algorithm. An modification was made to the original which opens all doors of 10% of the rooms, enabling the potiential of having multiple valid paths to a destination.

The dungeon generation process might take a while to complete, while displaying a loading indicator. For the system this application was developed on (Ryzen 7 5800H, 16 GB RAM, Laptop RTX 3050 ti), the limit seems to be around an input of 100 X * 100 Y = ~10000 rooms.

Resetting the dungeon is done by resetting the scene. This should be kept in mind as any custom parameters will be reset to their defaults.

![dungeonsizeandbuttons.jpg](https://github.com/DenSheneer/AT_PathfindingPerformance/blob/main/WikiMedia/dungeonsizeandbuttons.jpg)