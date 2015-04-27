Welcome to the CS 5621 Project 2 wiki!

# Jobs

Job descriptions:

_Note: The following table provides suggestions for data to be included in the key/value for each job; exact data format is not described here._

| Job | Task and description | Input | Map Output | Reduce Output |
|-----|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|---------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| 1 | Strip input data and identify intersections. The input data is grouped by node id . The reducer receives the node data as well as all of the way entries for each node. If there is more than one way entry for the node, it flags it as an intersection. It replaces each node reference with the node data for future analysis, keeping the node index intact. | Flattened data | Key: (Node ID) - Value: (Node data) OR (Way data, way tags, and node index) | Key: (Way ID, name, and node index) - Value: (Node ID, latitude, longitude, node index, and intersection flag) |
| 2 | Combine nodes by way. The input data is grouped by Way ID (and name) and sorted by node index. A custom Comparator and Partitioner make this possible. The reducer calculates the distances between each of the intersections in the way. | Output of Job 1 | Key: (Way ID, name, and node index) - Value: (Node data, node index, and intersection flag) | Key: (Way ID and name) - Value: (Set of distances between intersections: distance, start point, and end point) |
| 3 | Sorts distances | Output of Job 2 | Key: (Distance) - Value: (Start point, end point, way ID, and way name) | Key: (Distance) - Value: (Start point, end point, way ID, and way name) |