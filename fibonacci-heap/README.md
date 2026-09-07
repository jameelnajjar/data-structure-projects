# Fibonacci Heap — High-Level Design

Tel Aviv University · Data Structures · Practical exercise 2  
Authors: **Muhammad Khamaisee** (214636672) and **Jameel Najjar** (213727837)  
Date: 29 January 2025

This document is a human-readable transcription of the original Hebrew report (`original-report.pdf`). Source: [`FibonacciHeap.java`](FibonacciHeap.java).

## Overview

A **Fibonacci heap** over positive integer keys. Each item has a `key` (natural number, not necessarily unique) and an `info` string. Roots and siblings sit in circular doubly-linked lists. Rank is the number of children. The mark bit drives cascading cuts.

## `FibonacciHeap` fields

| Field | Meaning |
| --- | --- |
| `min` | Pointer to the root with the smallest key |
| `size` | Number of nodes |
| `root_num` | Number of trees in the root list |
| `links` | Total successive-link operations |
| `cuts` | Total cuts (parent–child disconnects) |

The constructor zeros `size` (other fields default to `0` / `null`). `O(1)`.

Getters/setters for every field (`findMin`, `size`, `numTrees`, `totalLinks`, `totalCuts`) are `O(1)`.

## Helpers

**`AddToRoots(x)`** — splice `x` into the circular root list next to `min`, increment `root_num`. `O(1)`.

**`RemoFroRoots(node)`** — unlink a root. If it was the only root, the heap becomes empty. If it was `min`, `min` moves to `next`. `O(1)`.

**`cut(father, son)`** — detach `son` from `father`, add `son` to the roots, clear `son`'s mark. Mark `father` if it was unmarked. Returns whether cascading should continue (`father` was already marked). `O(1)` worst-case and amortized.

**`maxrank()`** — walk the root list, return the largest rank. `O(#roots) = O(log n)` in the worst case after consolidation.

**`UpdateMin()`** — walk the root list and return the node with the smallest key (used after removing the current min). `O(#roots)`.

**`empty()`** — `root_num == 0`. `O(1)`.

## Public operations

### `insert(key, info)`

Create a new node. If the heap is empty it becomes `min`; otherwise it is added as a new root. Update `min` if the new key is smaller. Increment `size`.

- Worst case / amortized: `O(1)`

### `deleteMin()`

Empty / singleton: clear the heap.

Otherwise:

1. Count the min's children as cuts, promote every child into the root list.
2. Find the next minimum (`UpdateMin`), unlink the old min, decrement `size`.
3. **Consolidate**: array indexed by rank; walk the roots and `link` any two trees of equal rank (smaller key becomes parent via `addtochild`). Increment `links` for each link.

- Amortized: `O(log n)` (promote children + at most `O(log n)` links)
- Worst case: `O(n)` if the root list is long before consolidation

### `decreaseKey(x, diff)`

Subtract `diff` from `x.key`. If `x` is a root, only `min` may change. If heap order with the parent still holds, stop. Otherwise cascading-cut up the marked path, then update `min`.

- Amortized: `O(1)`
- Worst case: `O(n)` (a long marked chain)

### `delete(x)`

If `x` is `min`, call `deleteMin`. If `x` is a childless root, unlink it. Otherwise swap `key`/`info` down to a rank-0 descendant, detach that leaf, then cascading-cut from the parent. Decrement `size`. (No full consolidate when `x` is not the minimum, as required by the assignment.)

- Amortized: `O(1)` (as argued in lecture for this variant)
- Worst case: `O(n)`

### `meld(heap2)`

Concatenate the two circular root lists, keep the smaller `min`, add sizes and root counts. `heap2` is left unusable.

- Worst case / amortized: `O(1)`

## `HeapNode`

| Field | Meaning |
| --- | --- |
| `key` / `info` | Payload |
| `child` | Some child (circular sibling list) |
| `next` / `prev` | Sibling links; a lone node points to itself |
| `parent` | Parent, or `null` for a root |
| `rank` | Number of children |
| `mark` | Fibonacci-heap mark |

Constructor: rank `0`, mark `false`, `next`/`prev` = self. `O(1)`.

**`addtochild(x)`** / **`remofrochild(x)`** — insert or remove a child in the circular child list and update rank. `O(1)`.

## Complexity summary

| Operation | Amortized | Worst case |
| --- | --- | --- |
| insert | `O(1)` | `O(1)` |
| findMin / size / numTrees / totalLinks / totalCuts | `O(1)` | `O(1)` |
| meld | `O(1)` | `O(1)` |
| decreaseKey | `O(1)` | `O(n)` |
| deleteMin | `O(log n)` | `O(n)` |
| delete (non-min) | `O(1)` | `O(n)` |

## Experiments

Sizes \(n = 3^{i+7}-1\) for \(i = 1,\ldots,5\). Runtime is in the original units from the report (not converted).

**Experiment 1** — insert \(1..n\) in random order, then one `deleteMin`.

| i | runtime | final size | links | cuts | trees |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 2038565 | 6559 | 3279 | 0 | 3280 |
| 2 | 2955605 | 19681 | 9840 | 0 | 9841 |
| 3 | 7090030 | 59047 | 29523 | 0 | 29524 |
| 4 | 23416915 | 177145 | 88572 | 0 | 88573 |
| 5 | 269083195 | 531439 | 265719 | 0 | 265720 |

**Experiment 2** — insert \(1..n\), then `deleteMin` \(n/2\) times.

| i | runtime | final size | links | cuts | trees |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 5605735 | 3280 | 35926 | 32660 | 14 |
| 2 | 13095930 | 9841 | 123400 | 113576 | 17 |
| 3 | 53727280 | 29524 | 417055 | 387550 | 19 |
| 4 | 206146270 | 88573 | 1391838 | 1303283 | 18 |
| 5 | 1390568905 | 265720 | 4596483 | 4330786 | 23 |

**Experiment 3** — insert \(1..n\), one `deleteMin`, then delete maxima until 31 items remain.

| i | runtime | final size | links | cuts | trees |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 3931555 | 31 | 3279 | 3278 | 30 |
| 2 | 4513390 | 31 | 9840 | 9839 | 30 |
| 3 | 14023720 | 31 | 29523 | 29522 | 30 |
| 4 | 54606660 | 31 | 88572 | 88571 | 30 |
| 5 | 223520550 | 31 | 265719 | 265718 | 30 |

Figures and the theoretical discussion of links vs. cuts are in [`original-report.pdf`](original-report.pdf).

## Files

- [`FibonacciHeap.java`](FibonacciHeap.java) — implementation (`package Fibonacciheap`)
- [`info.txt`](info.txt) — submitter IDs / usernames
- [`original-report.pdf`](original-report.pdf) — original Hebrew write-up
- [`original-assignment.pdf`](original-assignment.pdf) — course spec (2024a)

Compile:

```bash
javac fibonacci-heap/FibonacciHeap.java
```
