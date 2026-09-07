# Fibonacci Heap — Project 2 (2024a)

Tel Aviv University · Data Structures · Semester A תשפ"ה  
Due date on the original assignment: **29 January 2025**

This folder is the contents of `proj2_2024a`: the official assignment PDF and the Java 21 skeleton. [`FibonacciHeap.java`](FibonacciHeap.java) is still the **course starter file** (method bodies are placeholders). The original Word copy of the spec was omitted because it is a 4.3 MB duplicate of the PDF; the assignment is transcribed below.

Original PDF: [`original-assignment.pdf`](original-assignment.pdf).

## What this project is

Implement a **Fibonacci heap** over positive integer keys, matching the lecture definition. Each item has:

- `key` — a natural number (keys are **not** required to be unique)
- `info` — a string payload

Heap order and all operations consider keys only. Implementation language: **Java 21**, in a single file, based on the skeleton.

## Required API

| Operation | Description |
| --- | --- |
| `insert(k, info)` | Insert key `k` with info; return the new `HeapNode`. |
| `findMin()` | Return the node with the minimum key, or `null` if empty. |
| `deleteMin()` | Remove the minimum item (no return value). |
| `decreaseKey(x, d)` | Subtract natural `d` from `x.key` (`0 < d < x.key`) and restore heap order. |
| `delete(x)` | Delete node `x`. |
| `totalLinks()` | Total number of links performed (two same-rank trees joined). |
| `totalCuts()` | Total number of cuts (a node detached from its parent). Cuts happen both when a parent is deleted and during `decreaseKey`. |
| `meld(heap2)` | Meld `heap2` into this heap. After the call, `heap2` is unusable. |
| `size()` | Number of items. |
| `numTrees()` | Number of trees in the root list. |

### `HeapNode` fields (do not rename)

| Field | Meaning |
| --- | --- |
| `key` | Key stored in this node |
| `info` | Payload |
| `child` | Some child of this node (assignment correction 16.1: not necessarily the maximum-rank child) |
| `next` / `prev` | Sibling links |
| `parent` | Parent in the heap |
| `rank` | Number of children |
| `mark` | Fibonacci-heap mark bit |

### Implementation notes from the spec

1. For `delete(x)`, if `x` is **not** the minimum, do **not** consolidate / successive-link. There is no need to find a new minimum. This matters for the experimental part.
2. `totalLinks` counts each time two equal-rank trees are linked.
3. `totalCuts` counts each time a node is cut from its parent.
4. Fill in the skeleton. You may add fields and helpers. You **must not** change existing method signatures or field names (the tester depends on them). Everything must stay in one file.
5. No library data-structure implementations.
6. Use the asymptotically optimal bounds (worst-case and amortized, in tight \(O\) notation, as a function of \(n\)).
7. No `main`, no leftover prints — they break the tester.

## Complexity (to document in code and in a write-up)

For every public method, state worst-case and amortized time as a function of the number of items \(n\). Constant-time methods only need a short note.

Typical Fibonacci-heap bounds (lecture):

| Operation | Amortized | Worst case (typical) |
| --- | --- | --- |
| `insert` | \(O(1)\) | \(O(1)\) |
| `findMin` | \(O(1)\) | \(O(1)\) |
| `meld` | \(O(1)\) | \(O(1)\) |
| `decreaseKey` | \(O(1)\) | \(O(n)\) |
| `deleteMin` / `delete` | \(O(\log n)\) | \(O(n)\) |
| `size` / `numTrees` / `totalLinks` / `totalCuts` | \(O(1)\) | \(O(1)\) |

## Experimental / theoretical part

Run three experiments on heap sizes \(n = 3^{i+7} - 1\) for \(i = 1,\ldots,5\). Average each measurement over **20** identical runs. Record runtime (ms), links, cuts, final heap size, and final tree count.

1. Insert \(1,\ldots,n\) in random order into an empty heap, then `deleteMin` once.
2. Insert \(1,\ldots,n\) in random order, then `deleteMin` \(n/2\) times.
3. Insert \(1,\ldots,n\) in random order, `deleteMin` once, then delete the current maximum (via a stored pointer) until \(2^5 - 1 = 31\) items remain. Keep an array of pointers: index \(i\) points to the node whose key is \(i\).

Then:

- Give an asymptotic runtime for each experiment as a function of \(n\).
- Explain which measurements can change with insertion order.
- Relate (by an equation) the number of links and cuts to the final heap size and the number of trees.

Do not submit the extra experiment-driver code.

## Submission checklist (from the assignment)

Pairs only. Upload a zip under **one** partner's Moodle user containing:

1. `FibonacciHeap.java`
2. `info.txt` — IDs, names, and usernames in English
3. External documentation PDF, including experiment results, named `FibonacciHeap_username1_username2.pdf`

## Current files in this folder

- [`FibonacciHeap.java`](FibonacciHeap.java) — official skeleton
- [`original-assignment.pdf`](original-assignment.pdf) — original Hebrew spec
