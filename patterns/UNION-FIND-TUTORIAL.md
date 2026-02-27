# 🔗 Union-Find (Disjoint Set) - Complete Tutorial

## 🎯 What is Union-Find?

Union-Find is a data structure that efficiently tracks **disjoint sets** (groups that don't overlap). It supports two main operations:

1. **Find**: Which set does an element belong to?
2. **Union**: Merge two sets into one

Think of it as: *"Which group does this belong to, and can I merge groups?"*

---

## 💡 Why Use Union-Find for Number of Islands?

### The Problem
Count **connected components** of '1's in a grid.

### Why Union-Find?

**Hint 1**: Each '1' starts as its own island. When we find adjacent '1's, they should be **merged** into one island.

**Hint 2**: We need to track which '1's are **connected** (same island) without traversing the entire grid each time.

**Hint 3**: Union-Find gives us **O(1) amortized** find/union operations, making it efficient for dynamic connectivity.

### Visual Example

```
Grid:
1 1 0 0
1 1 0 0
0 0 1 0
0 0 0 1

Step 1: Each '1' is its own island (count = 5)
  [0,0] → Island 0
  [0,1] → Island 1
  [1,0] → Island 2
  [1,1] → Island 3
  [2,2] → Island 4
  [3,3] → Island 5

Step 2: Union adjacent '1's
  [0,0] ↔ [0,1] → Same island! (union)
  [0,0] ↔ [1,0] → Same island! (union)
  [1,0] ↔ [1,1] → Same island! (union)
  Result: Islands 0,1,2,3 all merged → count = 3

Final: 3 islands
```

---

## 🏗️ How Union-Find Works

### Core Data Structures

```java
int[] parent;  // parent[i] = parent of element i
int[] rank;    // rank[i] = approximate height of tree rooted at i
int count;     // Number of disjoint sets
```

### Two Optimizations

#### 1. **Path Compression** (in `find`)
```java
// Without path compression:
find(5) → find(4) → find(3) → find(2) → find(1) → 1

// With path compression:
find(5) → directly points to 1 (flattens the tree)
```

#### 2. **Union by Rank** (in `union`)
```java
// Always attach smaller tree to larger tree
// Keeps tree height low → faster finds
if (rank[rootX] > rank[rootY]) {
    parent[rootY] = rootX;  // Y is smaller, attach to X
} else {
    parent[rootX] = rootY;  // X is smaller, attach to Y
    if (rank[rootX] == rank[rootY]) rank[rootY]++;
}
```

---

## 📝 Step-by-Step: Number of Islands

```java
Grid:
1 1 0
1 0 0
0 0 1

Initialize UnionFind:
- parent[0] = 0  (cell [0,0])
- parent[1] = 1  (cell [0,1])
- parent[4] = 4  (cell [1,0])
- parent[8] = 8  (cell [2,2])
- count = 4

Process [0,0]:
  Check neighbor [0,1]: '1' found!
    union(0, 1)
    find(0) = 0, find(1) = 1
    parent[1] = 0, count = 3

Process [0,1]:
  Already processed (parent[1] = 0)

Process [1,0]:
  Check neighbor [0,0]: '1' found!
    union(4, 0)
    find(4) = 4, find(0) = 0
    parent[4] = 0, count = 2

Process [2,2]:
  No adjacent '1's
  count = 2

Result: 2 islands
```

---

## 🎯 10 LeetCode Problems Using Union-Find

### 1. **Number of Islands** (200)
**Problem**: Count connected '1's in grid  
**Why Union-Find**: Track which cells belong to same island  
**Key Insight**: Union adjacent '1's, count remaining sets

```java
// Union adjacent '1's
if (grid[i][j] == '1' && grid[i+1][j] == '1') {
    uf.union(i*cols+j, (i+1)*cols+j);
}
```

---

### 2. **Number of Connected Components** (323)
**Problem**: Given n nodes and edges, count connected components  
**Why Union-Find**: Perfect use case - track which nodes are connected  
**Key Insight**: Union nodes connected by edges, count sets

```java
for (int[] edge : edges) {
    uf.union(edge[0], edge[1]);
}
return uf.getCount();
```

---

### 3. **Redundant Connection** (684)
**Problem**: Find edge that creates a cycle in undirected graph  
**Why Union-Find**: If two nodes are already connected, adding edge creates cycle  
**Key Insight**: If `find(u) == find(v)` before union, that edge is redundant

```java
for (int[] edge : edges) {
    if (uf.find(edge[0]) == uf.find(edge[1])) {
        return edge;  // Cycle detected!
    }
    uf.union(edge[0], edge[1]);
}
```

---

### 4. **Accounts Merge** (721)
**Problem**: Merge accounts that share emails  
**Why Union-Find**: Group accounts with common emails  
**Key Insight**: Union accounts with same email, then merge email lists

```java
// Union accounts with same email
Map<String, Integer> emailToAccount = new HashMap<>();
for (int i = 0; i < accounts.size(); i++) {
    for (int j = 1; j < accounts.get(i).size(); j++) {
        String email = accounts.get(i).get(j);
        if (emailToAccount.containsKey(email)) {
            uf.union(i, emailToAccount.get(email));
        } else {
            emailToAccount.put(email, i);
        }
    }
}
```

---

### 5. **Longest Consecutive Sequence** (128)
**Problem**: Find longest consecutive sequence  
**Why Union-Find**: Union consecutive numbers, track largest set  
**Key Insight**: Union n with n-1 and n+1 if they exist

```java
Set<Integer> set = new HashSet<>(Arrays.asList(nums));
for (int num : nums) {
    if (set.contains(num - 1)) {
        uf.union(num, num - 1);
    }
    if (set.contains(num + 1)) {
        uf.union(num, num + 1);
    }
}
// Find largest set size
```

---

### 6. **Friend Circles** (547)
**Problem**: Count friend circles (connected components in adjacency matrix)  
**Why Union-Find**: Group friends who know each other  
**Key Insight**: Union i and j if M[i][j] == 1

```java
for (int i = 0; i < n; i++) {
    for (int j = i + 1; j < n; j++) {
        if (M[i][j] == 1) {
            uf.union(i, j);
        }
    }
}
return uf.getCount();
```

---

### 7. **Surrounded Regions** (130)
**Problem**: Flip 'O's surrounded by 'X's  
**Why Union-Find**: Group 'O's, mark border 'O's as special  
**Key Insight**: Union all 'O's, if border 'O' is in set, don't flip that set

```java
// Create dummy node for border
int dummy = rows * cols;
for (int i = 0; i < rows; i++) {
    for (int j = 0; j < cols; j++) {
        if (board[i][j] == 'O') {
            if (i == 0 || i == rows-1 || j == 0 || j == cols-1) {
                uf.union(i*cols+j, dummy);  // Connect to border
            }
            // Union with neighbors
        }
    }
}
// Flip 'O's not connected to dummy
```

---

### 8. **Satisfiability of Equality Equations** (990)
**Problem**: Check if equations like "a==b" and "b!=c" can be satisfied  
**Why Union-Find**: Group variables that must be equal  
**Key Insight**: Union variables in "==", check "!=" don't have same root

```java
// First pass: union all "=="
for (String eq : equations) {
    if (eq.charAt(1) == '=') {
        uf.union(eq.charAt(0)-'a', eq.charAt(3)-'a');
    }
}
// Second pass: check "!="
for (String eq : equations) {
    if (eq.charAt(1) == '!') {
        if (uf.find(eq.charAt(0)-'a') == uf.find(eq.charAt(3)-'a')) {
            return false;  // Contradiction!
        }
    }
}
```

---

### 9. **Regions Cut By Slashes** (959)
**Problem**: Count regions in grid divided by slashes  
**Why Union-Find**: Each cell split into 4 triangles, union adjacent triangles  
**Key Insight**: Split each cell into 4 parts (top=0, right=1, bottom=2, left=3)

```java
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        int base = 4 * (i * n + j);
        char c = grid[i].charAt(j);
        
        if (c != '\\') {
            uf.union(base + 0, base + 3);  // top-left
            uf.union(base + 1, base + 2);  // bottom-right
        }
        if (c != '/') {
            uf.union(base + 0, base + 1);  // top-right
            uf.union(base + 2, base + 3);  // bottom-left
        }
        // Union with neighbors
    }
}
```

---

### 10. **Remove Max Number of Edges** (1579)
**Problem**: Remove max edges so graph remains connected for Alice and Bob  
**Why Union-Find**: Track connectivity separately for Alice and Bob  
**Key Insight**: Process type 3 edges first (both can use), then type 1/2

```java
UnionFind alice = new UnionFind(n);
UnionFind bob = new UnionFind(n);
int removed = 0;

// Process type 3 first (both can use)
for (int[] edge : edges) {
    if (edge[0] == 3) {
        if (alice.find(edge[1]) == alice.find(edge[2])) {
            removed++;  // Already connected
        } else {
            alice.union(edge[1], edge[2]);
            bob.union(edge[1], edge[2]);
        }
    }
}

// Process type 1 (Alice) and type 2 (Bob)
// Similar logic...
```

---

## 🎓 Pattern Recognition

### When to Use Union-Find?

✅ **Use Union-Find when:**
- Finding **connected components**
- Detecting **cycles** in graphs
- Merging **groups** based on relationships
- Dynamic connectivity (adding/removing edges)
- Problems with "merge", "group", "connected", "disjoint"

❌ **Don't use Union-Find when:**
- Need to traverse paths (use DFS/BFS)
- Need shortest path (use Dijkstra/BFS)
- Need to know exact path (use DFS with backtracking)

---

## 📊 Complexity Analysis

| Operation | Without Optimization | With Path Compression + Union by Rank |
|-----------|---------------------|----------------------------------------|
| Find | O(n) worst case | O(α(n)) amortized |
| Union | O(n) worst case | O(α(n)) amortized |
| Space | O(n) | O(n) |

Where **α(n)** is inverse Ackermann function (effectively constant for all practical purposes).

---

## 💻 Generic Union-Find Template

```java
class UnionFind {
    private int[] parent;
    private int[] rank;
    private int count;
    
    public UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        count = n;
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }
    
    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);  // Path compression
        }
        return parent[x];
    }
    
    public boolean union(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);
        
        if (rootX == rootY) return false;  // Already connected
        
        // Union by rank
        if (rank[rootX] > rank[rootY]) {
            parent[rootY] = rootX;
        } else if (rank[rootX] < rank[rootY]) {
            parent[rootX] = rootY;
        } else {
            parent[rootY] = rootX;
            rank[rootX]++;
        }
        count--;
        return true;
    }
    
    public int getCount() {
        return count;
    }
    
    public boolean connected(int x, int y) {
        return find(x) == find(y);
    }
}
```

---

## 🎯 Practice Problems (Ordered by Difficulty)

1. **Easy**: Friend Circles (547), Number of Connected Components (323)
2. **Medium**: Redundant Connection (684), Accounts Merge (721), Satisfiability (990)
3. **Hard**: Regions Cut By Slashes (959), Remove Max Edges (1579)

---

## 🚀 Key Takeaways

1. **Union-Find excels at**: Dynamic connectivity, grouping, cycle detection
2. **Two optimizations are critical**: Path compression + Union by rank
3. **Time complexity**: O(α(n)) per operation (effectively constant)
4. **Space complexity**: O(n) for parent and rank arrays
5. **Pattern**: Initialize → Union related elements → Query count/connectivity

---

**Master Union-Find and you'll breeze through connectivity problems!** 🔥




