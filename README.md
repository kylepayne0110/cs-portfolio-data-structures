# Data Structures and Algorithms Portfolio

## Overview
This repository contains work from two projects focused on data structures and algorithms. The first project analyzes runtime and memory usage of different data structures. The second project implements a C++ program that loads, sorts, and prints course data.

## Project One: Runtime and Memory Analysis
This project evaluates three data structures: vector, hash table, and binary search tree.

- The vector has a runtime of O(n^2) due to nested loops during prerequisite validation.
- The hash table has a runtime of O(n) because it allows constant time lookups.
- The binary search tree has a worst-case runtime of O(n^2) if it becomes unbalanced.

All three data structures use O(n) memory, but the hash table and tree require extra space for structure.

Based on this analysis, the hash table was the best choice due to its efficiency.

[View full analysis](./Project%201%20Evaluation.docx)

## Project Two: Course Sorting Program
This project implements a C++ program that:
- Loads course data from a file
- Stores the data using a hash table
- Sorts the courses alphanumerically
- Prints course information and prerequisites

The hash table was chosen for fast lookup and efficient validation of prerequisites.

## Reflection

### What problem was being solved?
The goal was to store, organize, and retrieve course data efficiently while validating prerequisites and displaying the courses in sorted order.

### How did you approach the problem?
I compared different data structures based on runtime and memory usage. This helped me choose the best structure for the program. Understanding data structures is important because it directly impacts performance and scalability.

### How did you overcome challenges?
The main challenge was understanding how each data structure affects runtime. Breaking the problem into smaller steps and analyzing each operation made the problem easier to understand. Testing and debugging also helped ensure the program worked correctly.

### How did this improve your software design approach?
This project made me focus more on choosing the right data structure before writing code. It showed that early design decisions can have a major impact on performance.

### How did this improve your coding practices?
I improved how I write structured and readable code. I also focused on making the program easier to maintain by organizing functions clearly and keeping logic simple.
