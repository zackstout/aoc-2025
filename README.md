# Advent of Code 2025

[Advent of Code](https://www.adventofcode.com/2025) is a yearly set of increasingly challenging DSA-flavored problems. It is very fun and I look forward to it every year.

All of my solutions (and written reflections below) are hand-crafted, without the use of AI-generative tools. However, I do sometimes use these tools to help me understand unfamiliar algorithms.

Here are my solutions from other years:

- [2026](https://github.com/zackstout/advent-of-code-2026)
- [2024](https://github.com/zackstout/advent-of-code-2024)
- [2023](https://github.com/zackstout/aoc-2023)
- [2022](https://github.com/zackstout/Advent-of-Code-2022)
- [2019](https://github.com/zackstout/aoc-2019)
- [2018](https://github.com/zackstout/advent-of-code-2018)

---

## Day 1

### Problem

You are given a list of rotation instructions and a dial of size `100`, and asked to enact the list of actions against that register.

#### Part 1

Determine how many times `0` is reached at the end of an instruction.

#### Part 2

Detemrine how many times `0` is reached or crossed over by an instruction.

### Sample Input

```text
L68
L30
R48
L5
R60
L55
L1
L99
R14
L82
...
```

### Approach

For both parts, simple simulation works.

---

## Day 2

### Problem

We are given a list of IDs (represented as intervals), and asked to filter out the *invalid* ones.

#### Part 1

*Invalid* IDs are made of sequences of digits repeated twice.

#### Part 2

*Invalid* IDs are made of sequences of digits repeated at least twice.

### Sample Input

```text
11-22,95-115,998-1012,1188511880-1188511890,222220-222224,
1698522-1698528,446443-446449,38593856-38593862,565653-565659,
824824821-824824827,2121212118-2121212124
...
```

### Approach

We use regular expressions to find matching numbers as we walk though the specified intervals.

---

## Day 3

### Problem

Select a certain number of digits, `n`, from each candidate number to produce the highist possible `n-digit` number.

#### Part 1

`n` is 2.

#### Part 2

`n` is 12.

### Sample Input

```text
987654321111111
811111111111119
234234234234278
818181911112111
...
```

### Approach

We construct a recursive function, exploiting the close relation between the largest `n-digit` number that lies embedded within the string and the largest `(n-1)-digit` number.

---

## Day 4

### Problem

There is a grid of "@" symbols and "."s. We want to remove the "@", but it can only be done if the node has three or fewer "@" neighbors.

#### Part 1

Determine how many "@" nodes in the initial grid meet this criteria.

#### Part 2

Iterate until no more "@" nodes can be removed, and determine how many remain.

### Sample Input

```text
..@@.@@@@.
@@@.@.@.@@
@@@@@.@.@@
@.@@@@..@.
@@.@@@@.@@
.@@@@@@@.@
.@.@.@.@@@
@.@@@.@@@@
.@@@@@@@@.
@.@.@@@.@.
```

### Approach

A straightforward advance-the-grid simulation a la Game of Life. One snare to keep in mind to to make sure you're not mutating the grid in the process of computing the current step. 

---

## Day 5

### Problem

We are given a list of ranges, and a separate list of IDs.

#### Part 1

Determine which of the IDs fall within at least one of the ranges.

#### Part 2

Sum up the number of elements within any of the ranges (ignore the IDs).

### Sample Input

```text
3-5
10-14
16-20
12-18

1
5
8
11
17
32
```

### Approach

Part 1 is straightforward. For Part 2, we use a `mergeIntervals` algorithm to efficiently merge all the given ranges to find their cumulative size.

---

## Day 6

### Problem

Perform a series of math problems (addition and multiplication) that are arranged in columns rather than the expected rows.

#### Part 1

Each column represents a straightforward operation.

#### Part 2

Each column is further divided into subcolumns that represent significant digits, and the subcolumns become the values in the operation.

### Sample Input

```text
123 328  51 64 
 45 64  387 23 
  6 98  215 314
*   +   *   +  
```

### Approach

Mostly a parsing problem; some tricky snares involving white space.

---

## Day 7

### Problem

There is a tachyon beam splitting at each "^".

#### Part 1

Count how many times the beam is split within the diagram. (Note: beams are consolidated as they travel downward.)

#### Part 2

Count how many "timelines" the particle can possibly travel along, or how many total paths it can take to reach the bottom.

### Sample Input

```text
.......S.......
...............
.......^.......
...............
......^.^......
...............
.....^.^.^.....
...............
....^.^...^....
...............
...^.^...^.^...
...............
..^...^.....^..
...............
.^.^.^.^.^...^.
...............
```

### Approach

For Part 1, a simple DFS works.

For Part 2, we use a dynamic programming approach to count up the paths from the bottom-up (or literally, in the diagram, from the top down).

---

## Day 8

### Problem

We are given a list of `{x,y,z}` coordinates of different nodes.

#### Part 1

Connect together the `1000` pairs which are closest together acoording to Euclidean distance. Determine the size of the three largest circuits that are produced.

#### Part 2

Continue connceting the closest unconnected pairs until they're all in the same circuit.

### Sample Input

```text
162,817,812
57,618,57
906,360,560
592,479,940
352,342,300
...
```

### Approach

We use Union-Find to keep track of which nodes belong to the same circuit.

---

## Day 9

### Problem

We are given a list of `{x},{y}` positions in a grid.

#### Part 1

Determine the size of the largest possible rectangle (in terms of area) that can be spanned by any two chosen corners.

#### Part 2

Ditto above, but with the additional constraint that the rectangle must entirely fit within the shape that is drawn by connecting all the original vertices, in order, wrapping around. NOT YET COMPLETE.

### Sample Input

```text
7,1
11,1
11,7
9,7
9,5
2,5
2,3
7,3
...
```

### Approach

Part 1 is straightforward; we iterate through all the pairs of points and find the largest rectangle formed from those corners.

---

## Day 10

### Problem

We are given a list of machines, each of which is a target SETUP state, and a list of possible actions, and a JOLTAGE count series.

#### Part 1

The actions toggle the nodes at certain indices, within the current state (which starts with all OFF).

Determine the minimum number of actions needed to reach the target state for each machine.

#### Part 2

The actions increment a set (initialized at [0,0,...]) at the specified indices.

Determine the minimum numnber of actions needed to reach the target state for each machine (JOLTAGE).

### Sample Input

```text
[.##.] (3) (1,3) (2) (2,3) (0,2) (0,1) {3,5,4,7}
[...#.] (0,2,3,4) (2,3) (0,4) (0,1,2) (1,2,3,4) {7,5,12,7,2}
[.###.#] (0,1,2,3,4) (0,3,4) (0,1,2,4,5) (1,2) {10,11,11,5,10,5}
...
```

### Approach

We use Python to solve this with the [z3](https://ericpony.github.io/z3py-tutorial/guide-examples.htm) SAT-solver.

---

## Day 11

### Problem

We are given a list of connections in a directed graph, from an input node to one or more output nodes.

#### Part 1

Determine how many paths exist from a specific input (`you`) to a specific output (`out`).

#### Part 2

Determine how many paths exist from a specific input to a specific output that pass through two given nodes.

### Sample Input

```text
aaa: you hhh
you: bbb ccc
bbb: ddd eee
ccc: ddd eee fff
ddd: ggg
eee: out
fff: out
ggg: out
hhh: ccc fff iii
iii: out
...
```

### Approach

For Part 1, a simple DFS works.

For Part 2, we use topological sort to get the nodes in proper order, and then apply dynamic programming.

---

## Day 12

### Problem

Given a list of shapes ("presents"), and a list of regions (consisting of a size and a target "present" distribution), determine how many of the regions are valid, in the sense that they are able to contain their specified list of shapes.

### Sample Input

```text
0:
###
##.
##.

1:
###
##.
.##

...

4x4: 0 0 0 0 2 0
12x5: 1 0 1 0 2 2
12x5: 1 0 1 0 3 2
```

### Approach

Thanks to the puzzle creator's benevolence, we can get away with using a simple pruning check: discard any cases where the given room area is not large enough to contain the summed sizes of the required presents. We don't have to care about their shapes at all! Merry Christmas!