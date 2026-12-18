# DSA-ABA

**Data Structures and Applications – III Semester CSE**

- **Course:** BCSPCC313 – Data Structures and Applications
- **Activity:** Problem Solving Using Data Structures and Algorithms
- **Language:** C

## Topics and Programs

All source files are located under `DSA-ABA-main/DSA-ABA-main/`.

### 1. Stack and Queue Applications (`01-Stack-Queue/`)
- `P01-Infix-Postfix/infix_postfix.c` – Infix to postfix conversion and postfix evaluation
- `P02-Circular-Queue/circular_queue.c` – Circular queue with insertion, deletion, and display

### 2. Trees and Tree Traversals (`02-Trees/`)
- `P01-Tree-Traversals/tree_traversals.c` – Binary tree creation and preorder, inorder, and postorder traversals
- `P02-Tree-Construction/tree_construction.c` – Construct binary tree from inorder and preorder; count leaves and height

### 3. Threaded Binary Trees (`03-Threaded-Binary-Trees/`)
- `P01-Threaded-Tree-Insertion/threaded_insertion.c` – Inorder threaded binary tree insertion
- `P02-Threaded-Tree-Traversal/threaded_traversal.c` – Inorder traversal without recursion or stack

### 4. Binary Search Trees (`04-Binary-Search-Trees/`)
- `bst_operations.c` – BST insertion, searching, deletion, and inorder display
- `bst_count.c` – Count nodes, leaves, height, minimum, and maximum

### 5. Graphs and Traversals (`05-Graphs-and-Traversals/`)
- `dfs_bfs_matrix.c` – DFS and BFS using an adjacency matrix
- `dfs_bfs_list.c` – DFS and BFS using an adjacency list
- `connected_components.c` – Connected components and connectivity of an undirected graph

### 6. Hashing (`06-Hashing/`)
- `linear_probing.c` – Static hashing using linear probing
- `chaining.c` – Static hashing using chaining with linked lists

### 7. Leftist Trees (`07-Leftist-trees/`)
- `leftist_insert_merge.c` – Leftist tree insertion and merge
- `Leftist_priority_queue.c` – Delete-min and priority queue implementation

## Repository Structure

```text
DSA-ABA-main/DSA-ABA-main/
├── 01-Stack-Queue/
│   ├── P01-Infix-Postfix/
│   └── P02-Circular-Queue/
├── 02-Trees/
│   ├── P01-Tree-Traversals/
│   └── P02-Tree-Construction/
├── 03-Threaded-Binary-Trees/
│   ├── P01-Threaded-Tree-Insertion/
│   └── P02-Threaded-Tree-Traversal/
├── 04-Binary-Search-Trees/
├── 05-Graphs-and-Traversals/
├── 06-Hashing/
└── 07-Leftist-trees/
```

## How to Compile and Run

Using `gcc`:

```bash
gcc path/to/program.c -o program
./program
```

On Windows PowerShell:

```powershell
gcc path\to\program.c -o program.exe
.\program.exe
```

## Objectives
- Understand and implement data structures using C.
- Practice algorithmic problem-solving.
- Analyze time and space complexity.
- Maintain source code using Git and GitHub.
