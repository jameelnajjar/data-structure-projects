# AVL Tree — High-Level Design

Tel Aviv University · Data Structures · Practical exercise 1  
Authors: **Muhammad Khamaisee** (214636672) and **Jameel Najjar** (213727837)

This document is a human-readable transcription of the original Hebrew design report (`original-report.pdf`). Source code: [`AVLTree.py`](AVLTree.py).

## Overview

The project implements a dictionary on top of an **AVL tree**: a height-balanced BST where every node's balance factor is in `{-1, 0, 1}`. Height is therefore `O(log n)`, and search / insert / delete / join / split all run in logarithmic time.

Virtual (sentinel) nodes are used for empty children. A node is real iff its height is not `-1`.

## `AVLNode`

Each node stores:

| Field | Meaning |
| --- | --- |
| `key` | Unique search key |
| `value` | Payload |
| `left` / `right` | Child nodes (real or virtual) |
| `parent` | Parent node |
| `height` | Height as defined in lecture (`-1` for a virtual node) |

Getters and setters exist for every field.

### Helpers

- **`update_height()`** — `height = max(left.height, right.height) + 1`
- **`inc_height()` / `dec_height()`** — bump height by ±1
- **`get_bf()`** — balance factor = `left.height - right.height`
- **`is_real_node()`** — true iff the node exists and height ≠ `-1`
- **`place()`** — `"left"` or `"right"` relative to the parent
- **`successor()`** — next key in in-order:
  - if the right child is real, take the minimum of the right subtree
  - otherwise walk up until a left-child edge is used
  - worst case `O(log n)` (one root-to-leaf path)

## `AVLTree`

The tree object keeps three fields:

| Field | Meaning |
| --- | --- |
| `root` | Tree root |
| `max` | Node with the largest key (cached) |
| `tree_size` | Number of real nodes |

Size and max are maintained during updates so they are `O(1)` to read. Recomputing max (`update_max_node`) walks right from the root in `O(log n)`.

### Search

**`search(key)`** — standard BST search from the root. Returns `(node, edges+1)` or `(None, edges+1)`. Worst case `O(log n)`.

**`finger_search(key)`** — starts at the maximum node, climbs until the key may sit in the current right subtree, then searches downward. Same worst-case bound `O(log n)`, cheaper when the target is near the max.

### Insert

**`insert(key, val)`** — BST insert from the root, then rebalance toward the root:

1. Walk from the root to a virtual leaf (`e` counts edges).
2. Replace that virtual node with the new real node.
3. Walk up: update heights; if `|BF| < 2` and height did not change, stop; if height changed, count a **promote** and continue; if `|BF| ≥ 2`, rotate (LL / RR / LR / RL).
4. Update root and max if needed; increment size.

Returns `(new_node, e, promote_count)`. Insert plus at most two rotations is `O(log n)`.

**`finger_insert(key, val)`** — same as insert, but the search path starts at the max node (same idea as `finger_search`). Still `O(log n)`.

### Rotations

All four AVL rotations are implemented as pointer rewires in `O(1)`:

- `right_rotate` / `left_rotate` — single rotations
- `left_right_rotate` — left then right
- `right_left_rotate` — right then left

### Delete

**`delete(node)`**

- Last remaining node: empty the tree.
- Root with one child: promote that child.
- Two children: swap with successor, then delete the successor (which has at most one child).
- One child / leaf: splice the child (or a virtual node) into the parent's child slot.
- Rebalance upward (same promote / rotate logic as insert; BF of `0` is allowed after a delete).
- Decrement size; refresh max and root.

Successor + rebalance is `O(log n)`.

### Join

**`join(tree2, key, val)`** concatenates `self` and `tree2` around a separator `(key, val)`.

Precondition: every key in one tree is smaller than `key`, and every key in the other tree is larger.

1. Empty-tree shortcuts: reduce to a single insert.
2. Compare heights.
3. Walk down the taller tree until the heights match, hang the new node as the join root, attach the shorter tree as the other child.
4. Rebalance on the way up.
5. Update root, size, and max.

Join is `O(|h1 − h2|)` which is `O(log n)` for AVL trees.

### Split

**`split(node)`** returns `(left, right)`: keys `< node.key` and keys `> node.key`.

Special cases: splitting at min or max is a delete plus an empty tree.

Otherwise: take the left and right subtrees of `node`, then walk to the original root, `join`-ing each uncle subtree on the correct side. Each join's height gap is bounded, so the sum of join costs along the path is `O(log n)`.

Helpers `get_left_tree` / `get_right_tree` detach a child subtree in `O(1)`.

### Other operations

| Method | What it does | Time |
| --- | --- | --- |
| `order_walk` / `avl_to_array` | In-order list of `(key, value)` | `O(n)` |
| `min_node` | Walk left from the root | `O(log n)` |
| `max_node` | Return the cached max | `O(1)` |
| `size` / `get_root` | Accessors | `O(1)` |

`is_real_node(node)` is a module-level helper used throughout.

## Complexity summary

| Operation | Worst case |
| --- | --- |
| search / finger_search | `O(log n)` |
| insert / finger_insert | `O(log n)` |
| delete | `O(log n)` |
| join | `O(log n)` |
| split | `O(log n)` |
| avl_to_array | `O(n)` |

## Experiments (from the original report)

Three experiments measure **rebalance cost**, **inversion count**, and **finger-search cost** on arrays of growing size, for four input orders:

1. Sorted
2. Reverse sorted
3. Random
4. Sorted with random adjacent swaps

The theoretical bound used for total rebalance cost when inserting `n` keys with `finger_insert` is:

\[
O(n \log n) + 2 \cdot O(n) = O(n \log n)
\]

because each level of the growing tree contributes a linear number of nodes and rotations are a constant per insertion.

Part 4 of the report relates inversions \(I = \sum d_j\) to finger-insert search cost. Search for the \(i\)-th key costs \(O(\log d_i + 1)\). By AM-GM:

\[
\sum_i \log(d_i + 2) \le n \log\!\left(\frac{I}{n} + 2\right)
\]

A numerical check for \(n = 5\) with \(d_i \in \{15.2, 33.4, 65.75, 133.4, 265.25\}\) gives \(I = 513\), left side \(21.12\), right side \(23.25\).

Full tables and figures are in [`original-report.pdf`](original-report.pdf).

## Files

- [`AVLTree.py`](AVLTree.py) — implementation
- [`info.txt`](info.txt) — submitter IDs / usernames
- [`original-report.pdf`](original-report.pdf) — original Hebrew write-up
