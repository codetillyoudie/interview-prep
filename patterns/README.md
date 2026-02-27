# 🎯 20 Essential Patterns for Staff+ Engineers

> Each pattern appears in **10+ LeetCode problems**. Master these to crack any top-tier interview.

---

## Quick Reference

| # | Pattern | Key Problem | Frequency | Difficulty |
|---|---------|-------------|-----------|------------|
| 1 | Two Pointers | 3Sum | 50+ problems | Medium |
| 2 | Sliding Window | Minimum Window Substring | 30+ problems | Hard |
| 3 | Binary Search Variants | Search in Rotated Array | 40+ problems | Medium |
| 4 | BFS Level Order | Rotting Oranges | 25+ problems | Medium |
| 5 | DFS Backtracking | Subsets | 35+ problems | Medium |
| 6 | Dynamic Programming (1D) | Coin Change | 60+ problems | Medium |
| 7 | Dynamic Programming (2D) | Longest Common Subsequence | 40+ problems | Medium |
| 8 | Topological Sort | Course Schedule II | 15+ problems | Medium |
| 9 | Union Find | Number of Connected Components | 20+ problems | Medium |
| 10 | Monotonic Stack | Largest Rectangle in Histogram | 20+ problems | Hard |
| 11 | Heap / Top K | Merge K Sorted Lists | 25+ problems | Hard |
| 12 | Trie | Word Search II | 15+ problems | Hard |
| 13 | Fast & Slow Pointers | Linked List Cycle II | 15+ problems | Medium |
| 14 | Interval Merge | Merge Intervals | 20+ problems | Medium |
| 15 | Tree DFS Patterns | Binary Tree Maximum Path Sum | 40+ problems | Hard |
| 16 | Graph DFS/BFS | Clone Graph | 30+ problems | Medium |
| 17 | Prefix Sum | Subarray Sum Equals K | 25+ problems | Medium |
| 18 | Bit Manipulation | Single Number | 20+ problems | Easy-Hard |
| 19 | Greedy | Jump Game II | 30+ problems | Medium |
| 20 | Divide & Conquer | Kth Largest Element | 15+ problems | Medium |

---

## Pattern 1: Two Pointers 🔥

**Used in:** 3Sum, Container With Most Water, Trapping Rain Water, Remove Duplicates, Two Sum II

### Representative Problem: [3Sum](https://leetcode.com/problems/3sum/)

```java
public List<List<Integer>> threeSum(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    Arrays.sort(nums);
    
    for (int i = 0; i < nums.length - 2; i++) {
        if (i > 0 && nums[i] == nums[i-1]) continue; // Skip duplicates
        
        int left = i + 1, right = nums.length - 1;
        int target = -nums[i];
        
        while (left < right) {
            int sum = nums[left] + nums[right];
            if (sum == target) {
                result.add(Arrays.asList(nums[i], nums[left], nums[right]));
                while (left < right && nums[left] == nums[left+1]) left++;
                while (left < right && nums[right] == nums[right-1]) right--;
                left++; right--;
            } else if (sum < target) {
                left++;
            } else {
                right--;
            }
        }
    }
    return result;
}
```

**Pattern Recognition:**
- Sorted array + find pairs/triplets
- Two ends moving toward center
- Avoid duplicates in sorted context

**Time:** O(n²) | **Space:** O(1)

---

## Pattern 2: Sliding Window 🔥

**Used in:** Minimum Window Substring, Longest Substring Without Repeating, Max Consecutive Ones III

### Representative Problem: [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)

```java
public String minWindow(String s, String t) {
    if (t.length() > s.length()) return "";
    
    Map<Character, Integer> need = new HashMap<>();
    Map<Character, Integer> window = new HashMap<>();
    for (char c : t.toCharArray()) need.merge(c, 1, Integer::sum);
    
    int left = 0, right = 0;
    int valid = 0;
    int start = 0, minLen = Integer.MAX_VALUE;
    
    while (right < s.length()) {
        char c = s.charAt(right);
        right++;
        
        if (need.containsKey(c)) {
            window.merge(c, 1, Integer::sum);
            if (window.get(c).equals(need.get(c))) valid++;
        }
        
        // Shrink window
        while (valid == need.size()) {
            if (right - left < minLen) {
                start = left;
                minLen = right - left;
            }
            char d = s.charAt(left);
            left++;
            if (need.containsKey(d)) {
                if (window.get(d).equals(need.get(d))) valid--;
                window.merge(d, -1, Integer::sum);
            }
        }
    }
    
    return minLen == Integer.MAX_VALUE ? "" : s.substring(start, start + minLen);
}
```

**Pattern Recognition:**
- Contiguous subarray/substring
- "At most K" or "minimum/maximum" constraint
- Expand right, shrink left

**Time:** O(n) | **Space:** O(k)

---

## Pattern 3: Binary Search Variants 🔥

**Used in:** Search in Rotated Array, Find Peak Element, Koko Eating Bananas, Capacity to Ship

### Representative Problem: [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)

```java
public int search(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (nums[mid] == target) return mid;
        
        // Left half is sorted
        if (nums[left] <= nums[mid]) {
            if (nums[left] <= target && target < nums[mid]) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        }
        // Right half is sorted
        else {
            if (nums[mid] < target && target <= nums[right]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
    }
    
    return -1;
}
```

**Pattern Recognition:**
- Sorted/partially sorted array
- "Find minimum/maximum that satisfies condition"
- O(log n) required

**Time:** O(log n) | **Space:** O(1)

---

## Pattern 4: BFS Level Order 🔥

**Used in:** Rotting Oranges, Word Ladder, Shortest Path in Binary Matrix, 01 Matrix

### Representative Problem: [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)

```java
public int orangesRotting(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    Queue<int[]> queue = new LinkedList<>();
    int fresh = 0;
    
    // Find all rotten oranges and count fresh
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 2) queue.offer(new int[]{i, j});
            else if (grid[i][j] == 1) fresh++;
        }
    }
    
    if (fresh == 0) return 0;
    
    int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
    int minutes = 0;
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            int[] curr = queue.poll();
            for (int[] d : dirs) {
                int ni = curr[0] + d[0], nj = curr[1] + d[1];
                if (ni >= 0 && ni < m && nj >= 0 && nj < n && grid[ni][nj] == 1) {
                    grid[ni][nj] = 2;
                    fresh--;
                    queue.offer(new int[]{ni, nj});
                }
            }
        }
        minutes++;
    }
    
    return fresh == 0 ? minutes - 1 : -1;
}
```

**Pattern Recognition:**
- Shortest path in unweighted graph
- Multi-source BFS
- Level-by-level processing

**Time:** O(m×n) | **Space:** O(m×n)

---

## Pattern 5: DFS Backtracking 🔥

**Used in:** Subsets, Permutations, Combination Sum, N-Queens, Word Search

### Representative Problem: [Subsets](https://leetcode.com/problems/subsets/)

```java
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, 0, new ArrayList<>(), result);
    return result;
}

private void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> result) {
    result.add(new ArrayList<>(path));  // Add current subset
    
    for (int i = start; i < nums.length; i++) {
        path.add(nums[i]);              // Choose
        backtrack(nums, i + 1, path, result);  // Explore
        path.remove(path.size() - 1);   // Un-choose
    }
}
```

**Pattern Recognition:**
- Generate all combinations/permutations
- "Find all possible..." questions
- Decision tree exploration

**Time:** O(n × 2ⁿ) | **Space:** O(n)

---

## Pattern 6: Dynamic Programming (1D) 🔥

**Used in:** Coin Change, House Robber, Climbing Stairs, Longest Increasing Subsequence

### Representative Problem: [Coin Change](https://leetcode.com/problems/coin-change/)

```java
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);  // Impossible value
    dp[0] = 0;
    
    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (coin <= i) {
                dp[i] = Math.min(dp[i], dp[i - coin] + 1);
            }
        }
    }
    
    return dp[amount] > amount ? -1 : dp[amount];
}
```

**Pattern Recognition:**
- Optimal substructure
- Overlapping subproblems
- "Minimum/maximum ways to..."

**Time:** O(n × amount) | **Space:** O(amount)

---

## Pattern 7: Dynamic Programming (2D) 🔥

**Used in:** Longest Common Subsequence, Edit Distance, Unique Paths, Interleaving String

### Representative Problem: [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/)

```java
public int longestCommonSubsequence(String text1, String text2) {
    int m = text1.length(), n = text2.length();
    int[][] dp = new int[m + 1][n + 1];
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1.charAt(i-1) == text2.charAt(j-1)) {
                dp[i][j] = dp[i-1][j-1] + 1;
            } else {
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
            }
        }
    }
    
    return dp[m][n];
}
```

**Pattern Recognition:**
- Two sequences comparison
- Grid-based problems
- State depends on previous row AND column

**Time:** O(m×n) | **Space:** O(m×n) or O(n) optimized

---

## Pattern 8: Topological Sort 🔥

**Used in:** Course Schedule, Alien Dictionary, Sequence Reconstruction, Build Order

### Representative Problem: [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/)

```java
public int[] findOrder(int numCourses, int[][] prerequisites) {
    List<List<Integer>> graph = new ArrayList<>();
    int[] inDegree = new int[numCourses];
    
    for (int i = 0; i < numCourses; i++) graph.add(new ArrayList<>());
    
    for (int[] pre : prerequisites) {
        graph.get(pre[1]).add(pre[0]);
        inDegree[pre[0]]++;
    }
    
    Queue<Integer> queue = new LinkedList<>();
    for (int i = 0; i < numCourses; i++) {
        if (inDegree[i] == 0) queue.offer(i);
    }
    
    int[] order = new int[numCourses];
    int idx = 0;
    
    while (!queue.isEmpty()) {
        int curr = queue.poll();
        order[idx++] = curr;
        
        for (int next : graph.get(curr)) {
            inDegree[next]--;
            if (inDegree[next] == 0) queue.offer(next);
        }
    }
    
    return idx == numCourses ? order : new int[0];
}
```

**Pattern Recognition:**
- Dependencies/prerequisites
- "Order of execution"
- Cycle detection in directed graph

**Time:** O(V + E) | **Space:** O(V + E)

---

## Pattern 9: Union Find 🔥

**Used in:** Number of Connected Components, Redundant Connection, Accounts Merge, Smallest String With Swaps

### Representative Problem: [Number of Connected Components](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/)

```java
class UnionFind {
    int[] parent, rank;
    int count;
    
    UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        count = n;
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    
    int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);  // Path compression
        }
        return parent[x];
    }
    
    void union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return;
        
        // Union by rank
        if (rank[px] < rank[py]) { parent[px] = py; }
        else if (rank[px] > rank[py]) { parent[py] = px; }
        else { parent[py] = px; rank[px]++; }
        count--;
    }
}

public int countComponents(int n, int[][] edges) {
    UnionFind uf = new UnionFind(n);
    for (int[] e : edges) {
        uf.union(e[0], e[1]);
    }
    return uf.count;
}
```

**Pattern Recognition:**
- Dynamic connectivity
- Grouping/clustering
- "Find if connected"

**Time:** O(α(n)) per operation ≈ O(1) | **Space:** O(n)

---

## Pattern 10: Monotonic Stack 🔥

**Used in:** Largest Rectangle in Histogram, Daily Temperatures, Next Greater Element, Trapping Rain Water

### Representative Problem: [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/)

```java
public int largestRectangleArea(int[] heights) {
    Deque<Integer> stack = new ArrayDeque<>();
    int maxArea = 0;
    int n = heights.length;
    
    for (int i = 0; i <= n; i++) {
        int h = (i == n) ? 0 : heights[i];
        
        while (!stack.isEmpty() && heights[stack.peek()] > h) {
            int height = heights[stack.pop()];
            int width = stack.isEmpty() ? i : i - stack.peek() - 1;
            maxArea = Math.max(maxArea, height * width);
        }
        
        stack.push(i);
    }
    
    return maxArea;
}
```

**Pattern Recognition:**
- "Next greater/smaller element"
- Histogram problems
- Range queries with ordering

**Time:** O(n) | **Space:** O(n)

---

## Pattern 11: Heap / Top K 🔥

**Used in:** Merge K Sorted Lists, Top K Frequent Elements, Find Median, Task Scheduler

### Representative Problem: [Merge K Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)

```java
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>((a, b) -> a.val - b.val);
    
    for (ListNode head : lists) {
        if (head != null) pq.offer(head);
    }
    
    ListNode dummy = new ListNode(0);
    ListNode curr = dummy;
    
    while (!pq.isEmpty()) {
        ListNode node = pq.poll();
        curr.next = node;
        curr = curr.next;
        
        if (node.next != null) {
            pq.offer(node.next);
        }
    }
    
    return dummy.next;
}
```

**Pattern Recognition:**
- "Top K" / "Kth largest/smallest"
- Merge multiple sorted sequences
- Stream of data

**Time:** O(n log k) | **Space:** O(k)

---

## Pattern 12: Trie 🔥

**Used in:** Word Search II, Implement Trie, Design Add and Search Words, Longest Word

### Representative Problem: [Word Search II](https://leetcode.com/problems/word-search-ii/)

```java
class TrieNode {
    TrieNode[] children = new TrieNode[26];
    String word = null;
}

public List<String> findWords(char[][] board, String[] words) {
    TrieNode root = buildTrie(words);
    List<String> result = new ArrayList<>();
    
    for (int i = 0; i < board.length; i++) {
        for (int j = 0; j < board[0].length; j++) {
            dfs(board, i, j, root, result);
        }
    }
    
    return result;
}

private void dfs(char[][] board, int i, int j, TrieNode node, List<String> result) {
    if (i < 0 || i >= board.length || j < 0 || j >= board[0].length) return;
    
    char c = board[i][j];
    if (c == '#' || node.children[c - 'a'] == null) return;
    
    node = node.children[c - 'a'];
    if (node.word != null) {
        result.add(node.word);
        node.word = null;  // Avoid duplicates
    }
    
    board[i][j] = '#';
    dfs(board, i+1, j, node, result);
    dfs(board, i-1, j, node, result);
    dfs(board, i, j+1, node, result);
    dfs(board, i, j-1, node, result);
    board[i][j] = c;
}

private TrieNode buildTrie(String[] words) {
    TrieNode root = new TrieNode();
    for (String word : words) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            if (node.children[c - 'a'] == null) {
                node.children[c - 'a'] = new TrieNode();
            }
            node = node.children[c - 'a'];
        }
        node.word = word;
    }
    return root;
}
```

**Pattern Recognition:**
- Prefix matching
- Dictionary word problems
- Autocomplete features

**Time:** O(m × 4^L) | **Space:** O(total chars in words)

---

## Pattern 13: Fast & Slow Pointers 🔥

**Used in:** Linked List Cycle II, Find Duplicate Number, Happy Number, Middle of Linked List

### Representative Problem: [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/)

```java
public int findDuplicate(int[] nums) {
    // Phase 1: Find intersection point
    int slow = nums[0];
    int fast = nums[0];
    
    do {
        slow = nums[slow];
        fast = nums[nums[fast]];
    } while (slow != fast);
    
    // Phase 2: Find cycle entrance
    slow = nums[0];
    while (slow != fast) {
        slow = nums[slow];
        fast = nums[fast];
    }
    
    return slow;
}
```

**Pattern Recognition:**
- Cycle detection
- Finding middle element
- Floyd's algorithm applications

**Time:** O(n) | **Space:** O(1)

---

## Pattern 14: Interval Merge 🔥

**Used in:** Merge Intervals, Insert Interval, Meeting Rooms II, Non-overlapping Intervals

### Representative Problem: [Merge Intervals](https://leetcode.com/problems/merge-intervals/)

```java
public int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
    
    List<int[]> result = new ArrayList<>();
    int[] current = intervals[0];
    
    for (int i = 1; i < intervals.length; i++) {
        if (intervals[i][0] <= current[1]) {
            // Overlapping - extend current
            current[1] = Math.max(current[1], intervals[i][1]);
        } else {
            // Non-overlapping - add current and start new
            result.add(current);
            current = intervals[i];
        }
    }
    
    result.add(current);
    return result.toArray(new int[result.size()][]);
}
```

**Pattern Recognition:**
- Overlapping ranges
- Calendar/scheduling problems
- Sort by start time

**Time:** O(n log n) | **Space:** O(n)

---

## Pattern 15: Tree DFS Patterns 🔥

**Used in:** Binary Tree Maximum Path Sum, Diameter of Binary Tree, Path Sum III, Validate BST

### Representative Problem: [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)

```java
int maxSum = Integer.MIN_VALUE;

public int maxPathSum(TreeNode root) {
    maxGain(root);
    return maxSum;
}

private int maxGain(TreeNode node) {
    if (node == null) return 0;
    
    // Only take positive gains
    int leftGain = Math.max(maxGain(node.left), 0);
    int rightGain = Math.max(maxGain(node.right), 0);
    
    // Path through this node
    int pathSum = node.val + leftGain + rightGain;
    maxSum = Math.max(maxSum, pathSum);
    
    // Return max one-sided path
    return node.val + Math.max(leftGain, rightGain);
}
```

**Pattern Recognition:**
- Return value vs. global max (different things!)
- Post-order traversal
- Path problems in trees

**Time:** O(n) | **Space:** O(h)

---

## Pattern 16: Graph DFS/BFS 🔥

**Used in:** Clone Graph, Number of Islands, Pacific Atlantic Water Flow, Word Ladder

### Representative Problem: [Clone Graph](https://leetcode.com/problems/clone-graph/)

```java
public Node cloneGraph(Node node) {
    if (node == null) return null;
    
    Map<Node, Node> visited = new HashMap<>();
    return dfs(node, visited);
}

private Node dfs(Node node, Map<Node, Node> visited) {
    if (visited.containsKey(node)) {
        return visited.get(node);
    }
    
    Node clone = new Node(node.val);
    visited.put(node, clone);
    
    for (Node neighbor : node.neighbors) {
        clone.neighbors.add(dfs(neighbor, visited));
    }
    
    return clone;
}
```

**Pattern Recognition:**
- Graph traversal with visited tracking
- Connected components
- Clone/copy problems

**Time:** O(V + E) | **Space:** O(V)

---

## Pattern 17: Prefix Sum 🔥

**Used in:** Subarray Sum Equals K, Continuous Subarray Sum, Product of Array Except Self

### Representative Problem: [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/)

```java
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> prefixCount = new HashMap<>();
    prefixCount.put(0, 1);  // Empty prefix
    
    int sum = 0, count = 0;
    
    for (int num : nums) {
        sum += num;
        
        // If (sum - k) exists, we found subarrays summing to k
        count += prefixCount.getOrDefault(sum - k, 0);
        
        prefixCount.merge(sum, 1, Integer::sum);
    }
    
    return count;
}
```

**Pattern Recognition:**
- "Subarray sum equals X"
- Range sum queries
- Cumulative operations

**Time:** O(n) | **Space:** O(n)

---

## Pattern 18: Bit Manipulation 🔥

**Used in:** Single Number, Counting Bits, Reverse Bits, Power of Two

### Representative Problem: [Single Number II](https://leetcode.com/problems/single-number-ii/)

```java
public int singleNumber(int[] nums) {
    int ones = 0, twos = 0;
    
    for (int num : nums) {
        ones = (ones ^ num) & ~twos;
        twos = (twos ^ num) & ~ones;
    }
    
    return ones;
}
```

**Pattern Recognition:**
- XOR for finding unique elements
- Bit counting
- Power of 2 checks

**Time:** O(n) | **Space:** O(1)

---

## Pattern 19: Greedy 🔥

**Used in:** Jump Game II, Gas Station, Task Scheduler, Queue Reconstruction by Height

### Representative Problem: [Jump Game II](https://leetcode.com/problems/jump-game-ii/)

```java
public int jump(int[] nums) {
    int jumps = 0;
    int currentEnd = 0;
    int farthest = 0;
    
    for (int i = 0; i < nums.length - 1; i++) {
        farthest = Math.max(farthest, i + nums[i]);
        
        if (i == currentEnd) {
            jumps++;
            currentEnd = farthest;
        }
    }
    
    return jumps;
}
```

**Pattern Recognition:**
- Local optimal → Global optimal
- Interval scheduling
- "Minimum number of..." without DP

**Time:** O(n) | **Space:** O(1)

---

## Pattern 20: Divide & Conquer 🔥

**Used in:** Kth Largest Element, Merge Sort, Count of Smaller Numbers, Different Ways to Add Parentheses

### Representative Problem: [Kth Largest Element](https://leetcode.com/problems/kth-largest-element-in-an-array/)

```java
public int findKthLargest(int[] nums, int k) {
    int targetIndex = nums.length - k;
    return quickSelect(nums, 0, nums.length - 1, targetIndex);
}

private int quickSelect(int[] nums, int left, int right, int k) {
    if (left == right) return nums[left];
    
    int pivotIndex = partition(nums, left, right);
    
    if (k == pivotIndex) {
        return nums[k];
    } else if (k < pivotIndex) {
        return quickSelect(nums, left, pivotIndex - 1, k);
    } else {
        return quickSelect(nums, pivotIndex + 1, right, k);
    }
}

private int partition(int[] nums, int left, int right) {
    int pivot = nums[right];
    int i = left;
    
    for (int j = left; j < right; j++) {
        if (nums[j] <= pivot) {
            swap(nums, i, j);
            i++;
        }
    }
    swap(nums, i, right);
    return i;
}

private void swap(int[] nums, int i, int j) {
    int temp = nums[i];
    nums[i] = nums[j];
    nums[j] = temp;
}
```

**Pattern Recognition:**
- Reduce problem size by half
- "Kth element" without full sort
- Recursive splitting

**Time:** O(n) average, O(n²) worst | **Space:** O(1)

---

## 📊 Pattern Selection Guide

| If the problem mentions... | Think about... |
|---------------------------|----------------|
| "Sorted array" | Binary Search, Two Pointers |
| "Substring" / "Subarray" | Sliding Window, Prefix Sum |
| "All combinations" | Backtracking |
| "Minimum/Maximum optimal" | DP, Greedy |
| "Dependencies" / "Order" | Topological Sort |
| "Connected components" | Union Find, DFS/BFS |
| "Next greater" / "Previous smaller" | Monotonic Stack |
| "Top K" / "Kth element" | Heap, Quick Select |
| "Prefix matching" | Trie |
| "Cycle detection" | Fast & Slow Pointers |
| "Overlapping intervals" | Sort + Merge |
| "Shortest path" | BFS |
| "Tree path" | DFS with return value |

---

## 🎯 Study Strategy for Staff+ Interviews

### Week 1: Foundation Patterns
- Day 1-2: Two Pointers + Sliding Window
- Day 3-4: Binary Search + BFS/DFS
- Day 5-6: Backtracking + DP basics
- Day 7: Review + Practice

### Week 2: Advanced Patterns
- Day 1-2: Advanced DP (2D, state machines)
- Day 3: Topological Sort + Union Find
- Day 4: Monotonic Stack + Heap
- Day 5: Trie + Bit Manipulation
- Day 6: Interval problems + Greedy
- Day 7: Mock interviews

---

**Master these 20 patterns and you'll recognize 90%+ of interview problems!** 🚀

