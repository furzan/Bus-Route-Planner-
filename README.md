# Bus Route Planning System

A C++ application that implements Dijkstra's shortest path algorithm for finding optimal bus routes between stops.

## Features

- Dijkstra's algorithm for shortest path finding
- Graph implementation using adjacency lists
- User authentication (Customer/Admin)
- File-based data storage
- Console interface

## Files

- `dijkstra.h` - Graph implementation and Dijkstra's algorithm
- `introfiling.cpp` - Main application with UI and authentication
- `pathinfo.txt` - Bus stop and route data
- `Test1.txt` - User credentials

## Usage

```bash
g++ -o bus_route introfiling.cpp dijkstra.h
./bus_route
```

**Customer**: Register/login → Select start/end stops → View route
**Admin**: Login (Username: ADMIN, Password: fastt123) → View statistics

## Bus Network

22+ stops across Karachi including Power House, Liquatabad, Numaish, Tower, Docklands, and more.

## Technical Details

- **Algorithm**: Dijkstra's shortest path
- **Complexity**: O(V²)
- **Data Structures**: Linked lists, adjacency lists, stacks
- **Platform**: Windows console
