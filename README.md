# IITK Campus Navigation System using Dijkstra's Algorithm

## Overview

This project models important locations within the IIT Kanpur campus as a weighted graph and computes the shortest path between any two selected locations using Dijkstra's Algorithm.

The campus is represented as a graph where nodes correspond to landmarks and edge weights represent approximate distances between locations. The system enables users to identify efficient routes across the campus through graph-based pathfinding.

## Features

* Graph representation using adjacency lists
* Weighted edges based on travel distances
* Shortest path computation using Dijkstra's Algorithm
* Interactive source and destination selection
* Path reconstruction using parent tracking
* Efficient implementation using a priority queue (min-heap)

## Technologies Used

* C++
* Graph Data Structures
* Dijkstra's Shortest Path Algorithm
* Priority Queue (Min Heap)
* STL Containers (Vector, Map, Priority Queue)

## How It Works

1. Important IIT Kanpur locations are represented as graph nodes.
2. Distances between locations are represented as weighted edges.
3. Users select source and destination nodes.
4. Dijkstra's Algorithm computes the shortest path.
5. The program reconstructs and displays the optimal route.

## Sample Locations

* Hall 11
* Hall 10
* Hall 9
* Hall 13
* Hall 12
* Hall 8
* Hall 7
* Hall 6
* Hall 5
* Hall 4
* Hall 3
* Hall 2
* Hall 1
* Health Centre
* Open Air Theatre
* Events Ground
* Pronite Ground
* Kargil Chowk
* Counselling Service
* New Shopping Complex

## Learning Outcomes

* Graph modeling and representation
* Adjacency list implementation
* Priority queue optimization
* Dijkstra's shortest path algorithm
* Path reconstruction using parent arrays
* Time and space complexity analysis of graph algorithms

## Campus Map

The project uses a modified IIT Kanpur campus map to model locations and connections between landmarks.

## Future Improvements

* Graphical user interface (GUI)
* Real-time navigation support
* Dynamic edge weights based on traffic conditions
* Visualization of computed routes on the campus map

## Note

This project was developed as an academic learning exercise to understand graph-based pathfinding, shortest-path algorithms, and practical applications of graph theory.
