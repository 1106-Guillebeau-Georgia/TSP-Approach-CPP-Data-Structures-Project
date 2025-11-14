##  TSP Approach (C++ Data Structures Project)

---

## Overview:
Console-based program that solves the Traveling Salesman Problem (TSP) for five cities using a brute-force permutation approach. The program uses an adjacency-matrix graph to store distances and computes total travel cost using a 40-mpg fuel conversion, identifying the most cost-efficient route.

---

## Features
- Computes the optimal Traveling Salesman route among five cities starting and ending in Reno
- Uses a brute-force permutation algorithm to evaluate every possible path
- Represents the graph using an adjacency matrix
- Utilizes array-based stacks and queues as supporting data structures
- Converts the distance in miles to fuel cost (in gallons) using a standard 40 mpg conversion
- Ensures that edges exist only when a direct path between cities is possible
- Tracks and outputs all possible paths and the most cost-efficient route in an external .txt file
- Demonstrates understanding of:
  - Graph representation
  - Stack and queue ADTs
  - Brute-force permutation generation
  - Modular C++ program design

  ---
  
  ## Installation:
  1. Clone the repository
  ```bash
  git clone https://github.com/1106-Guillebeau-Georgia/TSP-Approach-CPP-Data-Structures-Project.git
  ```
  
  2. Compile the program
  ```bash
  make
  ```

  ---
## Usage
After compiling the program, run it from the console:
```bash
./travelingSalesman
```

Example Output:
```text
Reno -> Seattle -> San Francisco -> Las Vegas -> Salt Lake City -> Reno ~ Cost: $75.5/gallon
Reno -> Las Vegas -> Salt Lake City -> Seattle -> San Francisco -> Reno ~ Cost: $67.9/gallon
Reno -> Las Vegas -> San Francisco -> Seattle -> Salt Lake City -> Reno ~ Cost: $79.1/gallon
The cheapest trips are:
Reno -> Las Vegas -> Salt Lake City -> Seattle -> San Francisco -> Reno ~ Cost: $67.9/gallon
```

## Technologies
- C++ Programming Language
- Object-Oriented Programming (OOP)
- Abstract Data Types (ADT)
- Templates and Class Inheritance
- Dynamic Memory Management (Pointers)
- Array-based Stacks and Queues Data Structures 
- Makefile for compilation automation

---

## Notes
- City input file formatting:
  - Format: City1, City2, Distance (in miles)
  - Example Reno, San Francisco, 218
- Assume that input file consists of paths that are direct
- Currently supports exactly 5 cities using brute-force permutation generation.

---

## About
Created by Georgia Guillebeau — Computer Science & Engineering student at UNR.
[LinkedIn](https://www.linkedin.com/in/georgia-guillebeau-3b3636285)
