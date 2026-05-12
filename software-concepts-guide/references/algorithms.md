# Algorithms — Analogies & Deep Dives

Recipes, instructions, and step-by-step strategies. Algorithms are about HOW you solve a problem — and the choice determines how fast and efficiently you get the answer.

---

## Binary Search

**The Simple Version:** Find something fast by repeatedly cutting the search area in half.

**Think of it like this:** You're looking up "Nguyen" in a phone book. You don't start at page one — you flip to the middle. "M"? Too early. You flip to the middle of the remaining right half. "R"? Too far. You keep halving until you land on "N." Each flip eliminates half the remaining pages.

**How it actually works:** Binary search requires a sorted collection. You start by comparing the target value to the middle element. If the target is smaller, you discard the right half and repeat on the left half. If the target is larger, you discard the left half and repeat on the right half. You keep narrowing the window until you either find the target or the window is empty. Each step cuts the problem size in half, giving you O(log n) time complexity — searching a million items takes at most about 20 steps.

**Where the analogy breaks down:** A phone book has visible letters on the page edges, giving you hints about where to flip. Binary search has no such hints — it always goes to the exact mathematical midpoint. Also, the phone book analogy hides the critical prerequisite: the data must already be sorted.

**Why it matters:** Binary search is the difference between checking every row in a million-row database (seconds to minutes) and finding your answer in 20 comparisons (microseconds). It underpins database indexes, dictionary lookups, and debugging strategies like `git bisect`.

**Quick example:**
```python
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2       # find the midpoint
        if arr[mid] == target:
            return mid              # found it
        elif arr[mid] < target:
            lo = mid + 1            # target is in the right half
        else:
            hi = mid - 1            # target is in the left half
    return -1                       # not found
```

**Common confusion:** People try to use binary search on unsorted data. It only works when the collection is sorted. If your data isn't sorted, you either sort it first (and pay that cost) or use a different search strategy.

---

## Bubble Sort

**The Simple Version:** Repeatedly walk through the list, swapping neighbors that are out of order, until everything is sorted.

**Think of it like this:** Imagine a line of students standing by height, but they're all mixed up. A teacher walks down the line and compares each pair of neighbors. If the taller one is in front, they swap. After one full pass, the tallest student has "bubbled" to the end. The teacher repeats until no more swaps are needed.

**How it actually works:** Bubble sort iterates through the array from left to right, comparing adjacent elements. If the left element is greater than the right element, they swap positions. After the first complete pass, the largest element is guaranteed to be in its correct final position at the end. The algorithm then repeats for the remaining unsorted portion. It keeps making passes until a full pass completes with zero swaps, meaning the array is sorted. In the worst case, this requires n-1 passes of up to n-1 comparisons each, giving O(n^2) performance.

**Where the analogy breaks down:** The teacher analogy implies one person doing the work sequentially, which is accurate. But it hides how wasteful this process is — in a real classroom, a teacher would just eyeball the tallest kid and send them to the back directly, rather than doing pairwise swaps all the way down.

**Why it matters:** Bubble sort is almost never used in production code because it's slow on large datasets. Its value is educational: it's the simplest sorting algorithm to understand and implement, and it introduces the idea of iterative improvement — each pass makes the data "a little more sorted."

**Quick example:**
```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        swapped = False
        for j in range(n - 1 - i):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]  # swap neighbors
                swapped = True
        if not swapped:             # no swaps means already sorted
            break
    return arr
```

**Common confusion:** People assume bubble sort is always O(n^2). With the early-exit optimization (stop if no swaps happened), it runs in O(n) on already-sorted data. Still, its average and worst cases are terrible compared to better algorithms.

---

## Merge Sort

**The Simple Version:** Split the list in half, sort each half, then merge the two sorted halves together.

**Think of it like this:** You have a giant pile of unsorted exams. You split the pile in half and hand each half to a friend. They each split their pile in half and pass it along. Eventually someone has just one exam — which is trivially "sorted." Then everyone merges their two sorted piles back together by comparing the top sheet of each pile and always taking the smaller one. The merged piles flow back up until the whole stack is sorted.

**How it actually works:** Merge sort is a divide-and-conquer algorithm. It recursively splits the array into two halves until each sub-array has one element (a single element is inherently sorted). Then it merges pairs of sorted sub-arrays by comparing elements from the front of each and placing the smaller one into a new result array. This merge operation takes O(n) time for each level of recursion. Since the array is split in half each time, there are O(log n) levels, giving a total time complexity of O(n log n) in all cases. The trade-off is that it needs O(n) extra space for the temporary arrays during merging.

**Where the analogy breaks down:** In the exam analogy, people work in parallel. Real merge sort on a single CPU is sequential — it finishes one branch of the recursion before starting the other. Also, the analogy doesn't show the memory cost: each merge step creates a new temporary pile, which is a real concern in memory-constrained environments.

**Why it matters:** Merge sort guarantees O(n log n) performance regardless of input — no pathological worst cases. It's the algorithm behind many standard library sort functions and is the go-to choice when stable sorting is required (equal elements keep their original relative order). It's also naturally parallelizable.

**Quick example:**
```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])       # sort left half
    right = merge_sort(arr[mid:])      # sort right half
    merged, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            merged.append(left[i]); i += 1
        else:
            merged.append(right[j]); j += 1
    return merged + left[i:] + right[j:]  # append remaining
```

**Common confusion:** People conflate merge sort with quick sort because both use divide-and-conquer. The key difference: merge sort does the hard work during the merge step (combining), while quick sort does the hard work during the partition step (splitting).

---

## Quick Sort

**The Simple Version:** Pick an element as a "pivot," put everything smaller to its left and everything larger to its right, then repeat for each side.

**Think of it like this:** A gym teacher lines up students and picks one kid as the benchmark. "Everyone shorter than Alex, go left. Everyone taller, go right." Now Alex is in the right spot. The teacher repeats this process within each group until everyone is in order. The magic is that each round, at least one person (the pivot) ends up in their final position.

**How it actually works:** Quick sort selects a pivot element from the array. It then partitions the remaining elements into two groups: those less than the pivot and those greater than the pivot. The pivot is placed between the two groups in its final sorted position. The algorithm then recursively applies the same process to the left group and the right group. When done in-place, partitioning uses two pointers that scan from opposite ends, swapping elements that are on the wrong side. The average time complexity is O(n log n), but if the pivot consistently lands at the extreme end (e.g., already sorted data with first-element pivot), it degrades to O(n^2).

**Where the analogy breaks down:** The gym teacher picks the benchmark with some visual intuition, but basic quick sort may pick poorly (e.g., always the first element in nearly-sorted data). Real implementations use strategies like "median of three" or random pivots to avoid worst-case scenarios. The analogy also hides that the in-place version is tricky — elements don't neatly walk to sides, they get swapped through pointer logic.

**Why it matters:** Quick sort is the most widely used general-purpose sorting algorithm. Despite its O(n^2) worst case, its average performance is excellent because it sorts in-place (no extra memory), has good cache locality, and the constant factors in its O(n log n) average case are small. Most language standard libraries (C's `qsort`, Java's `Arrays.sort` for primitives) use variants of quick sort.

**Quick example:**
```python
def quick_sort(arr):
    if len(arr) <= 1:
        return arr
    pivot = arr[len(arr) // 2]                       # pick middle as pivot
    left = [x for x in arr if x < pivot]             # smaller elements
    middle = [x for x in arr if x == pivot]           # equal elements
    right = [x for x in arr if x > pivot]             # larger elements
    return quick_sort(left) + middle + quick_sort(right)
```

**Common confusion:** People think quick sort is always faster than merge sort. It usually is in practice (due to cache efficiency and lower constant factors), but its worst case is O(n^2), while merge sort guarantees O(n log n). If you need a guarantee, merge sort is safer.

---

## Recursion

**The Simple Version:** A function that solves a problem by calling itself with a smaller version of the same problem.

**Think of it like this:** You're standing in a long line and want to know your position. You tap the person in front of you and ask, "What's your position?" They don't know either, so they tap the person in front of them. This chain continues until it reaches the first person, who says "I'm number 1." That answer flows back: "I'm 2," "I'm 3," all the way back to you. Each person solved their problem by asking someone closer to the front — that's recursion.

**How it actually works:** A recursive function has two parts: a base case (the condition where it stops calling itself and returns a direct answer) and a recursive case (where it calls itself with a smaller or simpler input). Each call creates a new frame on the call stack, holding its own local variables and return address. When the base case is reached, the stack begins to unwind as each call returns its result to the caller above it. The call stack has a limited size, so deeply recursive calls without proper base cases cause a stack overflow. Tail-call optimization (in languages that support it) can reuse stack frames to avoid this.

**Where the analogy breaks down:** In the line analogy, people ask forward and wait — it looks sequential. In reality, each recursive call pauses the current function mid-execution and starts a new one. The call stack isn't a line of people waiting; it's a stack of paused function states, each frozen until the one it spawned finishes. The analogy also doesn't convey the risk of infinite recursion (what if the line has no front?).

**Why it matters:** Recursion is the natural way to express problems with self-similar structure — trees, nested data, mathematical sequences, divide-and-conquer algorithms. Without recursion (or its simulation via explicit stacks), algorithms like merge sort, tree traversal, and backtracking would be far harder to write and understand.

**Quick example:**
```python
def factorial(n):
    if n <= 1:          # base case: stop here
        return 1
    return n * factorial(n - 1)  # recursive case: n * (n-1)!

# factorial(5) -> 5 * 4 * 3 * 2 * 1 = 120
```

**Common confusion:** Forgetting or writing the wrong base case. Without a base case, the function calls itself forever and crashes with a stack overflow. Every recursive function needs at least one base case that returns without making another recursive call.

---

## Dynamic Programming

**The Simple Version:** Solve a complex problem by breaking it into overlapping subproblems and remembering the answers so you never solve the same subproblem twice.

**Think of it like this:** Imagine you're climbing stairs and someone asks, "How many ways can you reach step 10?" You figure out steps 1 and 2 first. For step 3, you add the answers from steps 1 and 2. For step 4, you use the answers from steps 2 and 3. You write each answer on a sticky note on that step. When you need a previous answer, you just read the sticky note instead of recalculating. Without the sticky notes, you'd be recounting from scratch billions of times.

**How it actually works:** Dynamic programming (DP) applies when a problem has two properties: optimal substructure (the optimal solution can be built from optimal solutions to subproblems) and overlapping subproblems (the same subproblems are solved repeatedly). There are two approaches. Top-down (memoization) starts from the original problem, recurses into subproblems, and caches each result in a dictionary or array so it's computed only once. Bottom-up (tabulation) solves the smallest subproblems first, stores them in a table, and iteratively builds up to the final answer. Both approaches reduce exponential brute-force solutions to polynomial time by eliminating redundant computation.

**Where the analogy breaks down:** Sticky notes on stairs suggest a linear chain of subproblems. Real DP problems can have multi-dimensional state spaces — like a grid, a matrix, or combinations of multiple variables. The analogy also hides the hardest part: figuring out what the subproblems even are and how they relate to each other. That's the real skill in DP.

**Why it matters:** DP transforms problems that would take years to compute into ones that finish in milliseconds. It's behind shortest-path algorithms (Dijkstra, Floyd-Warshall), text comparison (diff tools, spell check), financial optimization (knapsack problems), bioinformatics (DNA sequence alignment), and countless interview questions.

**Quick example:**
```python
def fib(n, memo={}):
    if n <= 1:
        return n
    if n not in memo:                      # only compute once
        memo[n] = fib(n - 1) + fib(n - 2)  # store the result
    return memo[n]

# fib(50) returns instantly; without memo, it would take ages
```

**Common confusion:** People confuse dynamic programming with recursion. Recursion is a technique (a function calling itself). DP is a strategy (caching subproblem results). You can do recursion without DP (no caching), and you can do DP without recursion (bottom-up tabulation). DP often uses recursion, but they're separate concepts.

---

## Greedy Algorithms

**The Simple Version:** At every step, make the choice that looks best right now, without worrying about the future.

**Think of it like this:** You're making change for $0.87 using the fewest coins. You grab the biggest coin that fits: a quarter (25c). Again: another quarter. Again: another quarter. Now you have 12c left. A dime. Then two pennies. You always took the largest coin possible — the locally optimal choice — and it happened to give you the globally optimal answer (fewest coins). That's the greedy approach.

**How it actually works:** A greedy algorithm builds a solution incrementally by making the locally optimal choice at each step, hoping that these local optima lead to a global optimum. It never backtracks or reconsiders previous choices. For the algorithm to produce an optimal answer, the problem must have the greedy-choice property (a locally optimal choice can lead to a globally optimal solution) and optimal substructure (an optimal solution contains optimal solutions to subproblems). Not all problems have these properties, so greedy algorithms don't always produce the best answer — but when they work, they're typically very fast and simple.

**Where the analogy breaks down:** The coin-change analogy works for US currency denominations, but change the denominations to, say, [1, 3, 4] and ask for 6 — the greedy approach picks 4+1+1 (three coins) but the optimal is 3+3 (two coins). The analogy makes greedy seem like it always works, but it only works on specific problem structures. Knowing when greedy applies is the hard part.

**Why it matters:** When applicable, greedy algorithms are fast, simple, and elegant. They power Huffman encoding (data compression), Dijkstra's shortest path (network routing), Kruskal's and Prim's minimum spanning tree (network design), activity selection (scheduling), and many real-time decision systems where you can't afford to explore all possibilities.

**Quick example:**
```python
def coin_change_greedy(amount, coins=[25, 10, 5, 1]):
    result = []
    for coin in coins:               # try biggest coins first
        while amount >= coin:
            result.append(coin)
            amount -= coin
    return result

# coin_change_greedy(87) -> [25, 25, 25, 10, 1, 1]
```

**Common confusion:** People assume greedy algorithms always give the optimal answer. They don't. They only work when the problem has the greedy-choice property. For general optimization problems, you usually need dynamic programming or other techniques. Always prove or verify that greedy works for your specific problem before trusting it.

---

## BFS (Breadth-First Search)

**The Simple Version:** Explore a graph level by level, visiting all neighbors before moving deeper.

**Think of it like this:** You've lost your keys somewhere in your house. BFS is searching room by room: first, check every spot in the room you're in. Then check every spot in each adjacent room. Then the rooms adjacent to those. You spread outward in layers, like ripples in a pond. You'll find the closest match first because you exhaust nearby options before going farther.

**How it actually works:** BFS uses a queue (first-in, first-out) to track which nodes to visit next. You start by enqueuing the source node and marking it as visited. Then you enter a loop: dequeue the front node, process it, and enqueue all its unvisited neighbors, marking each as visited. Because a queue processes nodes in the order they were discovered, BFS visits all nodes at distance 1 before distance 2, distance 2 before distance 3, and so on. This guarantees that the first time you reach a node, it's via the shortest path (in an unweighted graph). Time complexity is O(V + E) where V is vertices and E is edges.

**Where the analogy breaks down:** In a house, rooms have physical distance and you walk between them. In a graph, "distance" means number of edges, and traversal is instantaneous — there's no travel time. The analogy also hides the queue data structure, which is the engine that makes BFS work. Without the queue, you'd lose the level-by-level ordering.

**Why it matters:** BFS finds shortest paths in unweighted graphs, which powers GPS navigation (with modifications), social network features ("people 2 connections away"), web crawlers (explore pages layer by layer), and puzzle solvers (fewest moves to solve). Any time you want the closest or shortest-step solution, BFS is your tool.

**Quick example:**
```python
from collections import deque

def bfs(graph, start):
    visited, queue = {start}, deque([start])
    while queue:
        node = queue.popleft()           # process in FIFO order
        print(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)    # mark before enqueuing
                queue.append(neighbor)
```

**Common confusion:** People confuse BFS with DFS. The only structural difference is the data structure: BFS uses a queue (FIFO), DFS uses a stack (LIFO). This one change completely alters the traversal order — BFS goes wide first, DFS goes deep first.

---

## DFS (Depth-First Search)

**The Simple Version:** Explore a graph by going as deep as possible down one path before backtracking.

**Think of it like this:** You're in a maze. At every fork, you pick one path and follow it all the way until you hit a dead end. Then you backtrack to the last fork and try the next untried path. You go deep before going wide. It's how most people naturally explore mazes — commit to one direction, retreat only when stuck, then try another.

**How it actually works:** DFS uses a stack (last-in, first-out) to track which nodes to visit next — either an explicit stack or the implicit call stack via recursion. You start at the source node, mark it as visited, and then immediately recurse into (or push) its first unvisited neighbor. You keep going deeper until you reach a node with no unvisited neighbors, at which point the stack unwinds and you try the next unvisited neighbor of the previous node. This continues until all reachable nodes are visited. DFS is O(V + E) in time and uses O(V) space for the visited set and the stack depth.

**Where the analogy breaks down:** In a physical maze, you can see dead ends and walls. In a graph, you can't see ahead — you only discover what's at a node when you arrive. Also, the maze analogy implies a single solution path, but DFS explores all reachable nodes, not just a path to one target. Additionally, the maze is planar (2D), while graphs can have arbitrary connections.

**Why it matters:** DFS is the foundation for topological sorting (build systems, task scheduling), cycle detection (dependency validation), connected component discovery, solving puzzles (Sudoku, N-Queens via backtracking), and generating mazes. It uses less memory than BFS on deep, narrow graphs, and its recursive form maps naturally onto problems with recursive structure like tree traversal.

**Quick example:**
```python
def dfs(graph, node, visited=None):
    if visited is None:
        visited = set()
    visited.add(node)
    print(node)
    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)  # go deeper immediately
```

**Common confusion:** People think DFS finds shortest paths. It doesn't — it finds a path, but not necessarily the shortest one. For shortest path in an unweighted graph, use BFS. DFS is great for exhaustive exploration and problems where you need to visit everything, but path length is not guaranteed to be minimal.

---

## Hashing

**The Simple Version:** Convert data into a fixed-size number (a hash) to enable instant lookups.

**Think of it like this:** Imagine a library where books aren't shelved alphabetically — instead, a magic formula turns each book title into a shelf number. "Moby Dick" becomes shelf 42. Want to find it? Run the formula, go to shelf 42. No browsing required. Occasionally two books map to the same shelf (a "collision"), and the librarian has a strategy for that — maybe a small secondary list on that shelf.

**How it actually works:** A hash function takes an input (a key) and computes a fixed-size integer called a hash code. This hash code is then mapped to an index in an array (the hash table), typically using modulo: `index = hash(key) % table_size`. The value associated with the key is stored at that index. Lookups, insertions, and deletions are O(1) on average because you compute the index directly rather than searching. Collisions (two keys mapping to the same index) are handled by chaining (storing a linked list at each slot) or open addressing (probing for the next empty slot). A good hash function distributes keys uniformly to minimize collisions.

**Where the analogy breaks down:** The library analogy suggests each shelf holds one book, but real hash tables must handle collisions gracefully. It also hides the importance of the hash function quality — a bad function could send all books to the same shelf, turning O(1) lookups into O(n). The analogy also doesn't convey that hash functions are one-way: you can go from key to index, but not from index back to key.

**Why it matters:** Hash tables power the most commonly used data structures in programming: Python's `dict`, JavaScript's objects and `Map`, Java's `HashMap`. They enable O(1) average-case lookups, which is essential for caches, databases, symbol tables in compilers, duplicate detection, counting frequencies, and set membership tests. Nearly every non-trivial program uses hashing.

**Quick example:**
```python
# Python dicts are hash tables under the hood
phone_book = {}
phone_book["Alice"] = "555-1234"       # hash("Alice") -> index -> store
phone_book["Bob"] = "555-5678"

print(phone_book["Alice"])             # O(1) lookup: "555-1234"
print("Charlie" in phone_book)         # O(1) membership check: False
```

**Common confusion:** People think hash functions and encryption are the same thing. Hash functions are one-way (you can't reverse them) and produce fixed-size output. Encryption is two-way (you can decrypt with a key). Cryptographic hash functions (SHA-256) are a specialized subset. The hash functions inside hash tables don't need to be cryptographically secure — they just need to be fast and distribute keys well.

---

## Big O Notation

**The Simple Version:** A way to describe how an algorithm's performance scales as the input size grows.

**Think of it like this:** You're estimating delivery time for a pizza shop. "We deliver in about 30 minutes" is O(1) — it doesn't matter if you order 1 pizza or 10, the time is roughly constant. "We deliver in about 5 minutes per pizza" is O(n) — order twice as many, wait twice as long. "For each pizza, we compare it to every other pizza for quality" is O(n^2) — 10 pizzas means 100 comparisons, 100 pizzas means 10,000. Big O captures the growth pattern, not the exact number.

**How it actually works:** Big O notation describes the upper bound of an algorithm's growth rate as input size (n) approaches infinity. It strips away constants and lower-order terms to focus on the dominant factor. O(1) means constant time regardless of input. O(log n) means time grows logarithmically (doubling input adds one step). O(n) means time grows linearly. O(n log n) is typical for efficient sorting. O(n^2) means time grows quadratically. O(2^n) means time doubles with each additional input element. When analyzing code, you count the number of fundamental operations as a function of n and keep only the fastest-growing term.

**Where the analogy breaks down:** The pizza analogy implies exact times, but Big O intentionally ignores constant factors. An O(n) algorithm with huge constants can be slower than an O(n^2) algorithm for small inputs. Big O is about long-term growth trends, not precise performance measurement. It also doesn't tell you about memory usage (that's space complexity, often analyzed separately).

**Why it matters:** Big O is how engineers communicate about algorithm efficiency. Choosing an O(n log n) sort over an O(n^2) sort means the difference between sorting a million items in seconds versus hours. It guides every architectural decision: which data structure to use, which algorithm to pick, whether a solution will scale. Ignoring Big O leads to software that works in testing but collapses in production.

**Quick example:**
```python
# O(1) - constant: one operation regardless of size
def get_first(arr): return arr[0]

# O(n) - linear: one pass through the data
def find_max(arr): return max(arr)

# O(n^2) - quadratic: nested loop over the data
def all_pairs(arr):
    return [(a, b) for a in arr for b in arr]
```

**Common confusion:** People think Big O measures speed. It measures growth rate. An O(n) algorithm isn't "fast" — it means if you double the input, the time roughly doubles. An O(1) algorithm isn't "instant" — it could take 10 seconds, but it takes that same 10 seconds regardless of input size. Big O is about scaling behavior, not absolute performance.

---

## Two Pointers Technique

**The Simple Version:** Use two index variables that move through a data structure, often from opposite ends, to solve problems in a single pass.

**Think of it like this:** You're tightening a long rope with two hands. Your left hand starts at the left end, your right hand at the right end. You move them toward each other, adjusting as you go. By the time your hands meet, you've processed the entire rope without ever needing to go back over the same section twice. Two pointers is this idea applied to arrays and strings.

**How it actually works:** The two pointers technique places two index variables (pointers) at strategic positions in a sorted array or sequence — typically one at the start and one at the end. At each step, you move one or both pointers inward based on a condition. For example, to find a pair that sums to a target in a sorted array: if the current sum is too small, move the left pointer right (to increase the sum); if too large, move the right pointer left (to decrease the sum). This avoids the brute-force O(n^2) approach of checking every pair, reducing it to O(n). Variations include the slow/fast pointer (tortoise and hare) for cycle detection, and the sliding window where both pointers move in the same direction.

**Where the analogy breaks down:** The rope analogy is physical and continuous. Arrays are discrete — you jump between indices. The analogy also doesn't capture the decision logic: which pointer to move and why depends entirely on the problem. The technique isn't mechanical (just move inward); it requires a clever invariant that ensures you never skip the answer by moving a pointer past it.

**Why it matters:** Two pointers transform O(n^2) brute-force solutions into O(n) single-pass solutions for a huge class of problems: pair sum, removing duplicates, palindrome checking, container with most water, merging sorted arrays, and partitioning. It's one of the most frequently tested patterns in coding interviews and one of the most useful optimizations in real code.

**Quick example:**
```python
def two_sum_sorted(arr, target):
    left, right = 0, len(arr) - 1        # start at both ends
    while left < right:
        current = arr[left] + arr[right]
        if current == target:
            return [left, right]          # found the pair
        elif current < target:
            left += 1                     # need a bigger sum
        else:
            right -= 1                    # need a smaller sum
    return []                             # no pair found
```

**Common confusion:** People think two pointers only works with two pointers starting at opposite ends. The technique has multiple variants: same-direction pointers (sliding window), slow/fast pointers (linked list cycle detection), and even three-pointer variations (Dutch National Flag problem). The name describes the core idea — maintaining two strategic positions — not a rigid pattern.

---

## Algorithm Complexity Cheat Sheet

| Algorithm | Best | Average | Worst | Space | Plain English |
|---|---|---|---|---|---|
| **Binary Search** | O(1) | O(log n) | O(log n) | O(1) | Each step halves the remaining data. Finding something in a billion items takes about 30 steps. |
| **Bubble Sort** | O(n) | O(n^2) | O(n^2) | O(1) | Best case is already sorted; otherwise, painfully slow. Every element potentially compared with every other. |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | Consistently fast regardless of input order, but needs extra memory to merge. |
| **Quick Sort** | O(n log n) | O(n log n) | O(n^2) | O(log n) | Usually the fastest in practice; worst case hits when pivot choices are consistently bad. |
| **Recursion** | -- | -- | -- | O(n) stack | Not an algorithm itself; stack depth equals recursion depth. Deep recursion risks stack overflow. |
| **Dynamic Programming** | -- | -- | Varies | Varies | Trades memory for time by caching subproblem results. Turns exponential problems into polynomial ones. |
| **Greedy Algorithms** | -- | -- | Varies | Varies | Fast and simple when applicable. No backtracking means low overhead, but only correct for specific problem structures. |
| **BFS** | O(V+E) | O(V+E) | O(V+E) | O(V) | Visits every vertex and edge once. Memory grows with the width of the graph (all nodes at current level). |
| **DFS** | O(V+E) | O(V+E) | O(V+E) | O(V) | Visits every vertex and edge once. Memory grows with the depth of the graph (current path length). |
| **Hashing** | O(1) | O(1) | O(n) | O(n) | Usually instant lookups. Worst case happens when all keys collide into one bucket (rare with good hash functions). |
| **Big O Notation** | -- | -- | -- | -- | Not an algorithm; it's the language we use to describe the rows above. |
| **Two Pointers** | O(n) | O(n) | O(n) | O(1) | One pass through the data with two positions tracked. Turns quadratic brute-force into linear elegance. |

> **How to read this table:** "Best/Average/Worst" refers to time complexity — how the number of operations grows as input size (n) grows. "Space" is additional memory needed beyond the input itself. V = vertices, E = edges (for graph algorithms). Dashes indicate the entry is a technique or notation, not a specific algorithm with fixed complexity.
