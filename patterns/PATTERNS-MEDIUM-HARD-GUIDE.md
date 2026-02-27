# 🚀 LeetCode Medium & Hard Patterns (Curated Templates)

> Scope: High-value patterns for Microsoft-style interviews. 10+ Medium/Hard canonical problems per pattern with concise Java templates.

---

## Contents
- [Greedy](#greedy)
- [Two Pointers / Sliding Window](#two-pointers--sliding-window)
- [Graph Traversal (BFS/DFS) & Union-Find](#graph-traversal-bfsdfs--union-find)
- [Topological Sort](#topological-sort)
- [Dynamic Programming](#dynamic-programming)
- [Heap / Priority Queue](#heap--priority-queue)
- [Interval / Merge](#interval--merge)
- [Stack / Monotonic Stack](#stack--monotonic-stack)
- [Binary Search (incl. search on answer)](#binary-search-incl-search-on-answer)
- [Strings / Parsing](#strings--parsing)
- [Trees (BST / Paths)](#trees-bst--paths)
- [Design / OOD](#design--ood)

---

## Greedy
When: Local optimal choice leads to global optimum (scheduling, coverage, minimal steps).

Problems (M/H): Jump Game II, Gas Station, Task Scheduler, Candy, Partition Labels, Non-overlapping Intervals, Queue Reconstruction by Height, Boats to Save People, Lemonade Change (M), Maximum Ice Cream Bars, Min Cost to Make Array Equal.

Template: Jump Game II (min jumps)
```java
public int jump(int[] nums) {
    int jumps = 0, end = 0, far = 0;
    for (int i = 0; i < nums.length - 1; i++) {
        far = Math.max(far, i + nums[i]);
        if (i == end) { jumps++; end = far; }
    }
    return jumps;
}
```

---

## Two Pointers / Sliding Window
When: Contiguous subarray/substring constraints; dedupe; k-distinct.

Problems (M/H): Longest Substring Without Repeat, Minimum Window Substring (H), Sliding Window Maximum (H), Longest Repeating Character Replacement, Permutation in String, Find All Anagrams, Subarrays with K Distinct (H), Shortest Subarray with Sum ≥ K (H), Trapping Rain Water (H), Container With Most Water.

Template: Minimum Window Substring
```java
public String minWindow(String s, String t) {
    int[] need = new int[128]; int required = 0;
    for (char c : t.toCharArray()) if (need[c]++ == 0) required++;
    int formed = 0, bestLen = Integer.MAX_VALUE, bestL = 0;
    int[] have = new int[128];
    for (int l = 0, r = 0; r < s.length(); r++) {
        char c = s.charAt(r);
        if (++have[c] == need[c]) formed++;
        while (formed == required) {
            if (r - l + 1 < bestLen) { bestLen = r - l + 1; bestL = l; }
            char d = s.charAt(l++);
            if (have[d]-- == need[d]) formed--;
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestL, bestL + bestLen);
}
```

---

## Graph Traversal (BFS/DFS) & Union-Find
When: Connectivity, components, shortest path (unweighted), dynamic connectivity.

Problems (M/H): Number of Islands, Pacific Atlantic Water Flow, Graph Valid Tree, Number of Connected Components, Word Ladder (H), Open the Lock, Rotting Oranges, Shortest Path in Binary Matrix, Accounts Merge (UF), Redundant Connection (UF), Evaluate Division (graph).

Template: Union-Find core
```java
class UF {
    int[] p, r; int count;
    UF(int n){ p=new int[n]; r=new int[n]; count=n; for(int i=0;i<n;i++)p[i]=i; }
    int find(int x){ return p[x]==x? x : (p[x]=find(p[x])); }
    boolean union(int a,int b){
        int pa=find(a), pb=find(b); if(pa==pb) return false;
        if(r[pa]<r[pb]) p[pa]=pb; else if(r[pa]>r[pb]) p[pb]=pa; else {p[pb]=pa; r[pa]++;}
        count--; return true;
    }
}
```

---

## Topological Sort
When: Dependencies, ordering, cycle detection in DAG.

Problems (M/H): Course Schedule I/II, Alien Dictionary (H), Parallel Courses, Minimum Height Trees (related), Sequence Reconstruction (H), Sort Items by Groups (H), Reconstruct Itinerary (Eulerian but topo mindset), Build Order variants.

Template: Kahn’s BFS
```java
public int[] findOrder(int n, int[][] pre) {
    List<Integer>[] g = new ArrayList[n]; int[] indeg = new int[n];
    for (int i=0;i<n;i++) g[i]=new ArrayList<>();
    for (int[] e: pre){ g[e[1]].add(e[0]); indeg[e[0]]++; }
    Queue<Integer> q=new ArrayDeque<>(); for(int i=0;i<n;i++) if(indeg[i]==0) q.offer(i);
    int[] order=new int[n]; int idx=0;
    while(!q.isEmpty()){ int u=q.poll(); order[idx++]=u; for(int v:g[u]) if(--indeg[v]==0) q.offer(v); }
    return idx==n? order : new int[0];
}
```

---

## Dynamic Programming
When: Optimal substructure, overlapping subproblems.

Problems (M/H): Coin Change, House Robber II, Longest Increasing Subsequence (O(n log n)), Edit Distance (H), Regular Expression Matching (H), Wildcard Matching (H), Word Break, Palindrome Partitioning II (H), Longest Palindromic Subsequence, Decode Ways, Burst Balloons (H).

Template: LIS O(n log n)
```java
public int lengthOfLIS(int[] nums) {
    List<Integer> tails = new ArrayList<>();
    for (int x : nums) {
        int i = Collections.binarySearch(tails, x);
        if (i < 0) i = -i - 1;
        if (i == tails.size()) tails.add(x); else tails.set(i, x);
    }
    return tails.size();
}
```

---

## Heap / Priority Queue
When: Top-K, streaming median, merging sorted streams, scheduling.

Problems (M/H): Top K Frequent Elements, Kth Largest Element in Array, Merge K Sorted Lists (H), Find Median from Data Stream (H), Task Scheduler, Meeting Rooms II, Reorganize String, IPO (H), Swim in Rising Water (H), Dijkstra variants.

Template: Merge K Lists
```java
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a.val));
    for (ListNode n : lists) if (n != null) pq.offer(n);
    ListNode dummy = new ListNode(0), cur = dummy;
    while (!pq.isEmpty()) {
        ListNode node = pq.poll();
        cur.next = node; cur = cur.next;
        if (node.next != null) pq.offer(node.next);
    }
    return dummy.next;
}
```

---

## Interval / Merge
When: Overlaps, scheduling, coverage.

Problems (M/H): Merge Intervals, Insert Interval, Non-overlapping Intervals, Meeting Rooms II, Minimum Arrows to Burst Balloons, Car Pooling, Employee Free Time (H), Interval List Intersections, Remove Covered Intervals, My Calendar I/II (H).

Template: Merge Intervals
```java
public int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a,b)->a[0]-b[0]);
    List<int[]> res = new ArrayList<>();
    for (int[] in : intervals) {
        if (res.isEmpty() || res.get(res.size()-1)[1] < in[0]) res.add(in);
        else res.get(res.size()-1)[1] = Math.max(res.get(res.size()-1)[1], in[1]);
    }
    return res.toArray(new int[0][]);
}
```

---

## Stack / Monotonic Stack
When: Next greater/smaller, span, histogram, parentheses.

Problems (M/H): Daily Temperatures, Next Greater Element II, Largest Rectangle in Histogram (H), Trapping Rain Water (two-pointer/stack), Min Stack (M), Basic Calculator I/II/III (H), Remove K Digits (M), Asteroid Collision, Decode String.

Template: Largest Rectangle
```java
public int largestRectangleArea(int[] h) {
    Deque<Integer> st = new ArrayDeque<>(); int max = 0;
    for (int i = 0; i <= h.length; i++) {
        int cur = (i == h.length) ? 0 : h[i];
        while (!st.isEmpty() && h[st.peek()] > cur) {
            int height = h[st.pop()];
            int width = st.isEmpty() ? i : i - st.peek() - 1;
            max = Math.max(max, height * width);
        }
        st.push(i);
    }
    return max;
}
```

---

## Binary Search (incl. search on answer)
When: Sorted arrays; or monotonic answer space.

Problems (M/H): Search in Rotated Sorted Array, Find Min in Rotated Array, Find Peak Element, Koko Eating Bananas, Capacity to Ship Packages, Split Array Largest Sum (H), Median of Two Sorted Arrays (H), Search 2D Matrix II, Aggressive Cows-style placement, Min Speed to Arrive on Time.

Template: Binary search on answer (Koko)
```java
public int minEatingSpeed(int[] piles, int h) {
    int lo = 1, hi = Arrays.stream(piles).max().getAsInt();
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (can(piles, h, mid)) hi = mid; else lo = mid + 1;
    }
    return lo;
}
private boolean can(int[] piles, int h, int k) {
    long hours = 0;
    for (int p : piles) { hours += (p + k - 1) / k; if (hours > h) return false; }
    return hours <= h;
}
```

---

## Strings / Parsing
When: Anagrams, compression, validation, expression eval.

Problems (M/H): Longest Palindromic Substring (M), String Compression (M), Decode String (M), Basic Calculator I/II/III (H), Valid Parenthesis String (H), Minimum Window Substring (H), Regular Expression Matching (H), Wildcard Matching (H), Group Anagrams, Word Break.

Template: Decode String
```java
public String decodeString(String s) {
    Deque<Integer> counts = new ArrayDeque<>();
    Deque<StringBuilder> stack = new ArrayDeque<>();
    StringBuilder cur = new StringBuilder(); int k = 0;
    for (char c : s.toCharArray()) {
        if (Character.isDigit(c)) k = k*10 + (c-'0');
        else if (c == '[') { counts.push(k); stack.push(cur); k=0; cur=new StringBuilder(); }
        else if (c == ']') { int rep = counts.pop(); StringBuilder prev = stack.pop(); while (rep-- > 0) prev.append(cur); cur = prev; }
        else cur.append(c);
    }
    return cur.toString();
}
```

---

## Trees (BST / Paths)
When: Path sums, validity, traversal variants, LCA.

Problems (M/H): Validate BST, Binary Tree Maximum Path Sum (H), Lowest Common Ancestor, Serialize/Deserialize (H), Binary Tree Right Side View, Boundary Traversal (M), Vertical Order Traversal (H), Recover BST (H), Kth Smallest in BST (M), Path Sum II.

Template: Max Path Sum
```java
int maxSum = Integer.MIN_VALUE;
public int maxPathSum(TreeNode root) { dfs(root); return maxSum; }
private int dfs(TreeNode n) {
    if (n == null) return 0;
    int left = Math.max(0, dfs(n.left));
    int right = Math.max(0, dfs(n.right));
    maxSum = Math.max(maxSum, n.val + left + right);
    return n.val + Math.max(left, right);
}
```

---

## Design / OOD
When: Caches, rate limiting, file systems, streaming stats.

Problems (M/H): LRU Cache, LFU Cache (H), Design Twitter (M), Design Hit Counter (M), Logger Rate Limiter (M), Insert Delete GetRandom (M), Snapshot Array (M), Design File System (M), Design Underground System (M), Autocomplete System (H).

Template: LRU (concise)
```java
class LRUCache {
    private final int cap;
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0,0), tail = new Node(0,0);
    static class Node { int k,v; Node prev,next; Node(int k,int v){this.k=k;this.v=v;} }
    LRUCache(int c){ cap=c; head.next=tail; tail.prev=head; }
    public int get(int k){ Node n=map.get(k); if(n==null) return -1; moveToHead(n); return n.v; }
    public void put(int k,int v){
        Node n = map.get(k);
        if(n!=null){ n.v=v; moveToHead(n); return; }
        if(map.size()==cap){ Node lru=tail.prev; map.remove(lru.k); remove(lru); }
        Node x=new Node(k,v); map.put(k,x); add(x);
    }
    private void add(Node n){ n.next=head.next; n.prev=head; head.next.prev=n; head.next=n; }
    private void remove(Node n){ n.prev.next=n.next; n.next.prev=n.prev; }
    private void moveToHead(Node n){ remove(n); add(n); }
}
```

---

## How to Use This Guide
- Start with patterns you’re weakest in.
- For each pattern, implement 2-3 templates from memory.
- Then solve a few related problems (listed per pattern).
- In interviews, lead with the pattern, give the key insight, then code the template.

**Time to practice. Good luck!** 🎯




