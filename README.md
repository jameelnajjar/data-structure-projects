# Data Structure Projects

Tel Aviv University course submissions by **Muhammad Khamaisee** and **Jameel Najjar**.

This repository holds two practical assignments from the Data Structures course (semester 2024a / תשפ"ה):

| Folder | Project | Language | Status |
| --- | --- | --- | --- |
| [`avl-tree/`](avl-tree/) | Practical exercise 1 — AVL tree dictionary | Python | Completed implementation + design report |
| [`fibonacci-heap/`](fibonacci-heap/) | Project 2 — Fibonacci heap | Java 21 | Course skeleton + assignment spec |

Original PDF reports are kept next to each project. The human-readable design notes (HLD) live in each folder's `README.md`, transcribed from those PDFs so GitHub can render them without opening a binary file.

## Authors

| | Student 1 | Student 2 |
| --- | --- | --- |
| Name | Muhammad Khamaisee | Jameel Najjar |
| ID | 214636672 | 213727837 |
| Username | Khamaisee | jameelnajjar |

## How to run

**AVL tree (Python)**

```bash
python3 avl-tree/AVLTree.py
```

The file defines `AVLNode` and `AVLTree`. Import it from another script to insert, search, delete, join, and split keys.

**Fibonacci heap (Java 21)**

```bash
javac fibonacci-heap/FibonacciHeap.java
```

`FibonacciHeap.java` is the official course skeleton. Method bodies still contain the placeholder comments (`should be replaced by student code`). See [`fibonacci-heap/README.md`](fibonacci-heap/README.md) for the required API.

## Layout

```
.
├── README.md
├── avl-tree/
│   ├── AVLTree.py
│   ├── README.md              # high-level design (from the original PDF)
│   ├── info.txt
│   └── original-report.pdf
└── fibonacci-heap/
    ├── FibonacciHeap.java
    ├── README.md              # assignment + required operations
    └── original-assignment.pdf
```
