# Lem_in
### Parsing
Both: the input and the output are in text mode to be able to focus on algorithm and pay more attention to the graph theory.
Map is represented in the following format:
* `number_of_ants`
* `the_rooms`
* `the_links`

It could contain comments, marked by the _#_ sign and commands, which start from _##_. A start and an end room marked by commands `##start` and `##end` on the previous line before room declaration.

Rooms are represented in the format: `name x y`. And there shouldn't be two rooms with the same name or with the same x y coordinates.

The links are represented in the format: `room1-room2`. A connection is undirected and there shouldn't be a duplicated connections.

### Algorithm
To represent a graph I use a list of rooms with lists for connections for each room.
To find the best combination of multiple disjoint paths i use _Bhandari Algorithm_. It contains a few steps:
* Find the shortest possible path using Breadth-first search
* If the new path contains a room, which is included into the other path, i split both paths into 2 parts: after the intersected room and before it. Then i swap the after-parts between paths.
* Count an efficiency for the new paths combination. If it's better then the previous one, i move to the new iteration, else i stop paths finding and leave the previous combination
* Delete the connections in this path from start to end room and save the new paths combination.

After i found the best paths combination i can move ants through this paths. They are moving using output in the following format: 
`L _and_id_-_room_name_`.