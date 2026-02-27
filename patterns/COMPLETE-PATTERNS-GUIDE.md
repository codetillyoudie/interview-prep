# 🎯 Complete LeetCode Patterns Guide

> **Data Source:** Analyzed 3,373 Python solutions from LeetCode-Solutions repository  
> **Language:** Java code templates  
> **Target Audience:** Staff+ Engineers preparing for FAANG interviews

---

## Table of Contents

1. [Pattern Frequency Overview](#-pattern-frequency-overview)
2. [Pattern 1: Greedy](#pattern-1-greedy-1485-problems---44)
3. [Pattern 2: Hash Map/Set](#pattern-2-hash-mapset-1080-problems---32)
4. [Pattern 3: Bit Manipulation](#pattern-3-bit-manipulation-908-problems---27)
5. [Pattern 4: Two Pointers](#pattern-4-two-pointers-636-problems---19)
6. [Pattern 5: Sorting](#pattern-5-sorting-495-problems---15)
7. [Pattern 6: Dynamic Programming](#pattern-6-dynamic-programming-380-problems---11)
8. [Pattern 7: Linked List](#pattern-7-linked-list-367-problems---11)
9. [Pattern 8: Prefix Sum](#pattern-8-prefix-sum-246-problems---7)
10. [Pattern 9: Graph Traversal](#pattern-9-graph-traversal-233-problems---7)
11. [Pattern 10: BFS](#pattern-10-bfs-216-problems---6)
12. [Pattern 11: DFS/Backtracking](#pattern-11-dfsbacktracking-203-problems---6)
13. [Pattern 12: Binary Search](#pattern-12-binary-search-183-problems---5)
14. [Pattern 13: Tree Traversal](#pattern-13-tree-traversal-168-problems---5)
15. [Pattern 14: Heap/Priority Queue](#pattern-14-heappriority-queue-144-problems---4)
16. [Pattern 15: Stack](#pattern-15-stack-129-problems---4)
17. [Pattern 16: Sliding Window](#pattern-16-sliding-window-103-problems---3)
18. [Pattern 17: Interval/Merge](#pattern-17-intervalmerge-80-problems---2)
19. [Pattern 18: Union Find](#pattern-18-union-find-68-problems---2)
20. [Pattern 19: Trie](#pattern-19-trie-66-problems---2)
21. [Pattern 20: Topological Sort](#pattern-20-topological-sort-20-problems---1)
22. [Appendix: All Problems by Pattern](#appendix-all-problems-by-pattern)

---

## 📊 Pattern Frequency Overview

| Rank | Pattern | Problems | % | Priority | Study Time |
|------|---------|----------|---|----------|------------|
| 1 | **Greedy** | 1,485 | 44.0% | 🔴 Critical | Week 1 |
| 2 | **Hash Map/Set** | 1,080 | 32.0% | 🔴 Critical | Week 1 |
| 3 | **Bit Manipulation** | 908 | 26.9% | 🔴 Critical | Week 2 |
| 4 | **Two Pointers** | 636 | 18.9% | 🔴 Critical | Week 1 |
| 5 | **Sorting** | 495 | 14.7% | 🟠 High | Week 1 |
| 6 | **Dynamic Programming** | 380 | 11.3% | 🟠 High | Week 2 |
| 7 | **Linked List** | 367 | 10.9% | 🟠 High | Week 2 |
| 8 | **Prefix Sum** | 246 | 7.3% | 🟡 Medium | Week 2 |
| 9 | **Graph Traversal** | 233 | 6.9% | 🟡 Medium | Week 3 |
| 10 | **BFS (Queue)** | 216 | 6.4% | 🟡 Medium | Week 3 |
| 11 | **DFS (Recursion)** | 203 | 6.0% | 🟡 Medium | Week 3 |
| 12 | **Binary Search** | 183 | 5.4% | 🟡 Medium | Week 3 |
| 13 | **Tree Traversal** | 168 | 5.0% | 🟢 Standard | Week 3 |
| 14 | **Heap/Priority Queue** | 144 | 4.3% | 🟢 Standard | Week 4 |
| 15 | **Stack** | 129 | 3.8% | 🟢 Standard | Week 4 |
| 16 | **Sliding Window** | 103 | 3.1% | 🟢 Standard | Week 4 |
| 17 | **Interval/Merge** | 80 | 2.4% | 🟢 Standard | Week 4 |
| 18 | **Union Find** | 68 | 2.0% | 🟢 Standard | Week 4 |
| 19 | **Trie** | 66 | 2.0% | 🟢 Standard | Week 4 |
| 20 | **Topological Sort** | 20 | 0.6% | 🟢 Standard | Week 4 |

---

## Pattern 1: Greedy (1,485 problems - 44%)

### When to Use
- Local optimal choice leads to global optimal solution
- Problems involving scheduling, intervals, or resource allocation
- "Maximum/Minimum number of..." questions

### Key Insight
> Make the locally optimal choice at each step and hope it leads to a globally optimal solution.

---

### Template 1.1: Activity Selection / Interval Scheduling

```java
/**
 * Maximum number of non-overlapping intervals
 * Sort by END time (greedy choice)
 */
public int maxNonOverlapping(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[1] - b[1]);
    
    int count = 0;
    int lastEnd = Integer.MIN_VALUE;
    
    for (int[] interval : intervals) {
        if (interval[0] >= lastEnd) {
            count++;
            lastEnd = interval[1];
        }
    }
    return count;
}
```

---

### Template 1.2: Jump Game

```java
/**
 * Jump Game - Can you reach the end?
 * Track the farthest reachable index
 */
public boolean canJump(int[] nums) {
    int maxReach = 0;
    
    for (int i = 0; i <= maxReach && i < nums.length; i++) {
        maxReach = Math.max(maxReach, i + nums[i]);
        if (maxReach >= nums.length - 1) return true;
    }
    return false;
}

/**
 * Jump Game II - Minimum jumps to reach end
 */
public int jump(int[] nums) {
    int jumps = 0, currentEnd = 0, farthest = 0;
    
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

---

### Template 1.3: Gas Station

```java
/**
 * Find starting point for circular route
 */
public int canCompleteCircuit(int[] gas, int[] cost) {
    int total = 0, tank = 0, start = 0;
    
    for (int i = 0; i < gas.length; i++) {
        int diff = gas[i] - cost[i];
        total += diff;  // Accumulate total (must persist across iterations)
        tank += diff;
        
        if (tank < 0) {
            start = i + 1;  // Greedy: restart from next station
            tank = 0;
        }
    }
    return total >= 0 ? start : -1;
}
```

---

### Template 1.4: Task Scheduler

```java
/**
 * Minimum intervals to complete all tasks with cooldown
 */
public int leastInterval(char[] tasks, int n) {
    int[] count = new int[26];
    for (char task : tasks) count[task - 'A']++;
    
    int maxCount = 0, maxCountTasks = 0;
    for (int c : count) {
        if (c > maxCount) {
            maxCount = c;
            maxCountTasks = 1;
        } else if (c == maxCount) {
            maxCountTasks++;
        }
    }
    
    // Formula: (maxCount - 1) * (n + 1) + maxCountTasks
    int minSlots = (maxCount - 1) * (n + 1) + maxCountTasks;
    return Math.max(tasks.length, minSlots);
}
```

---

### Template 1.5: Assign Cookies

```java
/**
 * Maximize number of content children
 */
public int findContentChildren(int[] greed, int[] cookies) {
    Arrays.sort(greed);
    Arrays.sort(cookies);
    
    int child = 0, cookie = 0;
    while (child < greed.length && cookie < cookies.length) {
        if (cookies[cookie] >= greed[child]) {
            child++;
        }
        cookie++;
    }
    return child;
}
```

---

### Template 1.6: Partition Labels

```java
/**
 * Partition string so each letter appears in at most one part
 */
public List<Integer> partitionLabels(String s) {
    int[] lastIndex = new int[26];
    for (int i = 0; i < s.length(); i++) {
        lastIndex[s.charAt(i) - 'a'] = i;
    }
    
    List<Integer> result = new ArrayList<>();
    int start = 0, end = 0;
    
    for (int i = 0; i < s.length(); i++) {
        end = Math.max(end, lastIndex[s.charAt(i) - 'a']);
        if (i == end) {
            result.add(end - start + 1);
            start = i + 1;
        }
    }
    return result;
}
```

---

## Pattern 2: Hash Map/Set (1,080 problems - 32%)

### When to Use
- O(1) lookup required
- Counting frequencies
- Finding duplicates or pairs
- Grouping elements

### Key Insight
> Trade space for time - use extra memory to achieve O(1) operations.

---

### Template 2.1: Two Sum (Classic HashMap)

```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>();
    
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement)) {
            return new int[] {map.get(complement), i};
        }
        map.put(nums[i], i);
    }
    return new int[] {};
}
```

---

### Template 2.2: Group Anagrams

```java
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    
    for (String s : strs) {
        char[] chars = s.toCharArray();
        Arrays.sort(chars);
        String key = new String(chars);
        
        map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(map.values());
}

// Alternative: Count-based key (faster for long strings)
public List<List<String>> groupAnagramsV2(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    
    for (String s : strs) {
        int[] count = new int[26];
        for (char c : s.toCharArray()) count[c - 'a']++;
        
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 26; i++) {
            sb.append('#').append(count[i]);
        }
        String key = sb.toString();
        
        map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(map.values());
}
```

---

### Template 2.3: Longest Consecutive Sequence

```java
public int longestConsecutive(int[] nums) {
    Set<Integer> set = new HashSet<>();
    for (int num : nums) set.add(num);
    
    int maxLen = 0;
    for (int num : set) {
        // Only start from sequence beginning (O(n) optimization!)
        if (!set.contains(num - 1)) {
            int len = 1;
            while (set.contains(num + len)) len++;
            maxLen = Math.max(maxLen, len);
        }
    }
    return maxLen;
}
```

---

### Template 2.4: Valid Anagram

```java
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    
    int[] count = new int[26];
    for (int i = 0; i < s.length(); i++) {
        count[s.charAt(i) - 'a']++;
        count[t.charAt(i) - 'a']--;
    }
    
    for (int c : count) {
        if (c != 0) return false;
    }
    return true;
}
```

---

### Template 2.5: Contains Duplicate II

```java
public boolean containsNearbyDuplicate(int[] nums, int k) {
    Map<Integer, Integer> map = new HashMap<>();
    
    for (int i = 0; i < nums.length; i++) {
        if (map.containsKey(nums[i]) && i - map.get(nums[i]) <= k) {
            return true;
        }
        map.put(nums[i], i);
    }
    return false;
}
```

---

### Template 2.6: Isomorphic Strings

```java
public boolean isIsomorphic(String s, String t) {
    if (s.length() != t.length()) return false;
    
    Map<Character, Character> sToT = new HashMap<>();
    Map<Character, Character> tToS = new HashMap<>();
    
    for (int i = 0; i < s.length(); i++) {
        char sc = s.charAt(i), tc = t.charAt(i);
        
        if (sToT.containsKey(sc) && sToT.get(sc) != tc) return false;
        if (tToS.containsKey(tc) && tToS.get(tc) != sc) return false;
        
        sToT.put(sc, tc);
        tToS.put(tc, sc);
    }
    return true;
}
```

---

### Template 2.7: LRU Cache

```java
class LRUCache {
    private final int capacity;
    private final Map<Integer, Node> cache = new HashMap<>();
    private final Node head = new Node(0, 0);
    private final Node tail = new Node(0, 0);
    
    class Node {
        int key, value;
        Node prev, next;
        Node(int k, int v) { key = k; value = v; }
    }
    
    public LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }
    
    public int get(int key) {
        Node node = cache.get(key);
        if (node == null) return -1;
        moveToHead(node);
        return node.value;
    }
    
    public void put(int key, int value) {
        Node node = cache.get(key);
        if (node != null) {
            node.value = value;
            moveToHead(node);
        } else {
            if (cache.size() == capacity) {
                cache.remove(tail.prev.key);
                removeNode(tail.prev);
            }
            Node newNode = new Node(key, value);
            cache.put(key, newNode);
            addToHead(newNode);
        }
    }
    
    private void addToHead(Node node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }
    
    private void removeNode(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
    
    private void moveToHead(Node node) {
        removeNode(node);
        addToHead(node);
    }
}
```

---

## Pattern 3: Bit Manipulation (908 problems - 27%)

### When to Use
- XOR for finding unique elements
- Checking power of 2
- Counting bits
- Subset generation with bitmask

### Key Insight
> XOR properties: `a ^ a = 0`, `a ^ 0 = a`, XOR is commutative and associative.

---

### Template 3.1: Single Number (XOR)

```java
// All elements appear twice except one
public int singleNumber(int[] nums) {
    int result = 0;
    for (int num : nums) {
        result ^= num;  // XOR cancels duplicates
    }
    return result;
}

// Single Number II: All appear 3 times except one
public int singleNumberII(int[] nums) {
    int ones = 0, twos = 0;
    for (int num : nums) {
        ones = (ones ^ num) & ~twos;
        twos = (twos ^ num) & ~ones;
    }
    return ones;
}

// Single Number III: Two unique numbers
public int[] singleNumberIII(int[] nums) {
    int xor = 0;
    for (int num : nums) xor ^= num;
    
    // Find rightmost set bit
    int rightmostBit = xor & (-xor);
    
    int[] result = new int[2];
    for (int num : nums) {
        if ((num & rightmostBit) == 0) {
            result[0] ^= num;
        } else {
            result[1] ^= num;
        }
    }
    return result;
}
```

---

### Template 3.2: Counting Bits

```java
public int[] countBits(int n) {
    int[] dp = new int[n + 1];
    for (int i = 1; i <= n; i++) {
        dp[i] = dp[i >> 1] + (i & 1);  // dp[i/2] + last bit
    }
    return dp;
}

// Count 1 bits (Hamming Weight)
public int hammingWeight(int n) {
    int count = 0;
    while (n != 0) {
        count++;
        n &= (n - 1);  // Remove rightmost 1 bit
    }
    return count;
}
```

---

### Template 3.3: Power of Two

```java
public boolean isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}

public boolean isPowerOfFour(int n) {
    // Power of 2 AND only set in odd positions (0x55555555)
    return n > 0 && (n & (n - 1)) == 0 && (n & 0x55555555) != 0;
}
```

---

### Template 3.4: Subsets using Bitmask

```java
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    int n = nums.length;
    
    for (int mask = 0; mask < (1 << n); mask++) {
        List<Integer> subset = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            if ((mask & (1 << i)) != 0) {
                subset.add(nums[i]);
            }
        }
        result.add(subset);
    }
    return result;
}
```

---

### Template 3.5: Reverse Bits

```java
public int reverseBits(int n) {
    int result = 0;
    for (int i = 0; i < 32; i++) {
        result <<= 1;
        result |= (n & 1);
        n >>= 1;
    }
    return result;
}
```

---

### Template 3.6: Missing Number

```java
public int missingNumber(int[] nums) {
    int n = nums.length;
    int xor = n;  // Start with n
    for (int i = 0; i < n; i++) {
        xor ^= i ^ nums[i];
    }
    return xor;
}
```

---

## Pattern 4: Two Pointers (636 problems - 19%)

### When to Use
- Sorted arrays
- Finding pairs with specific sum
- Palindrome checking
- Removing duplicates in-place

### Key Insight
> Two pointers moving toward each other or in the same direction can reduce O(n²) to O(n).

---

### Template 4.1: Two Sum II (Sorted Array)

```java
public int[] twoSum(int[] numbers, int target) {
    int left = 0, right = numbers.length - 1;
    
    while (left < right) {
        int sum = numbers[left] + numbers[right];
        if (sum == target) return new int[] {left + 1, right + 1};
        else if (sum < target) left++;
        else right--;
    }
    return new int[] {};
}
```

---

### Template 4.2: 3Sum

```java
public List<List<Integer>> threeSum(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    Arrays.sort(nums);
    
    for (int i = 0; i < nums.length - 2; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;  // Skip duplicates
        if (nums[i] > 0) break;  // Early termination
        
        int left = i + 1, right = nums.length - 1;
        int target = -nums[i];
        
        while (left < right) {
            int sum = nums[left] + nums[right];
            if (sum == target) {
                result.add(Arrays.asList(nums[i], nums[left], nums[right]));
                while (left < right && nums[left] == nums[left + 1]) left++;
                while (left < right && nums[right] == nums[right - 1]) right--;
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

---

### Template 4.3: Container With Most Water

```java
public int maxArea(int[] height) {
    int left = 0, right = height.length - 1;
    int maxArea = 0;
    
    while (left < right) {
        int area = Math.min(height[left], height[right]) * (right - left);
        maxArea = Math.max(maxArea, area);
        
        if (height[left] < height[right]) left++;
        else right--;
    }
    return maxArea;
}
```

---

### Template 4.4: Trapping Rain Water

```java
public int trap(int[] height) {
    int left = 0, right = height.length - 1;
    int leftMax = 0, rightMax = 0;
    int water = 0;
    
    while (left < right) {
        if (height[left] < height[right]) {
            if (height[left] >= leftMax) leftMax = height[left];
            else water += leftMax - height[left];
            left++;
        } else {
            if (height[right] >= rightMax) rightMax = height[right];
            else water += rightMax - height[right];
            right--;
        }
    }
    return water;
}
```

---

### Template 4.5: Remove Duplicates from Sorted Array

```java
public int removeDuplicates(int[] nums) {
    if (nums.length == 0) return 0;
    
    int slow = 0;
    for (int fast = 1; fast < nums.length; fast++) {
        if (nums[fast] != nums[slow]) {
            slow++;
            nums[slow] = nums[fast];
        }
    }
    return slow + 1;
}

// Allow at most 2 duplicates
public int removeDuplicatesII(int[] nums) {
    int i = 0;
    for (int num : nums) {
        if (i < 2 || num > nums[i - 2]) {
            nums[i++] = num;
        }
    }
    return i;
}
```

---

### Template 4.6: Valid Palindrome

```java
public boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    
    while (left < right) {
        while (left < right && !Character.isLetterOrDigit(s.charAt(left))) left++;
        while (left < right && !Character.isLetterOrDigit(s.charAt(right))) right--;
        
        if (Character.toLowerCase(s.charAt(left)) != 
            Character.toLowerCase(s.charAt(right))) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

---

## Pattern 5: Sorting (495 problems - 15%)

### When to Use
- Custom ordering required
- Meeting rooms, intervals
- Merge operations
- Top K problems (partial sort)

---

### Template 5.1: Custom Comparator

```java
// Sort intervals by start, then by end
public int[][] customSort(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> {
        if (a[0] != b[0]) return a[0] - b[0];
        return a[1] - b[1];
    });
    return intervals;
}

// Sort by multiple criteria with Comparator chain
Arrays.sort(items, Comparator
    .comparingInt((int[] a) -> a[0])
    .thenComparingInt(a -> a[1])
    .reversed());
```

---

### Template 5.2: Meeting Rooms II

```java
public int minMeetingRooms(int[][] intervals) {
    int[] starts = new int[intervals.length];
    int[] ends = new int[intervals.length];
    
    for (int i = 0; i < intervals.length; i++) {
        starts[i] = intervals[i][0];
        ends[i] = intervals[i][1];
    }
    Arrays.sort(starts);
    Arrays.sort(ends);
    
    int rooms = 0, endPtr = 0;
    for (int start : starts) {
        if (start < ends[endPtr]) {
            rooms++;
        } else {
            endPtr++;
        }
    }
    return rooms;
}
```

---

### Template 5.3: Largest Number

```java
public String largestNumber(int[] nums) {
    String[] strs = new String[nums.length];
    for (int i = 0; i < nums.length; i++) {
        strs[i] = String.valueOf(nums[i]);
    }
    
    Arrays.sort(strs, (a, b) -> (b + a).compareTo(a + b));
    
    if (strs[0].equals("0")) return "0";
    
    StringBuilder sb = new StringBuilder();
    for (String s : strs) sb.append(s);
    return sb.toString();
}
```

---

### Template 5.4: H-Index

```java
public int hIndex(int[] citations) {
    Arrays.sort(citations);
    int n = citations.length;
    
    for (int i = 0; i < n; i++) {
        if (citations[i] >= n - i) {
            return n - i;
        }
    }
    return 0;
}
```

---

## Pattern 6: Dynamic Programming (380 problems - 11%)

### When to Use
- Optimal substructure
- Overlapping subproblems
- Counting paths/ways
- Optimization problems

### Key Insight
> Define state, find recurrence relation, identify base cases.

---

### Template 6.1: 1D DP - Climbing Stairs

```java
public int climbStairs(int n) {
    if (n <= 2) return n;
    int prev2 = 1, prev1 = 2;
    
    for (int i = 3; i <= n; i++) {
        int curr = prev1 + prev2;
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

---

### Template 6.2: 1D DP - Coin Change

```java
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);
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

---

### Template 6.3: 1D DP - House Robber

```java
public int rob(int[] nums) {
    if (nums.length == 0) return 0;
    if (nums.length == 1) return nums[0];
    
    int prev2 = nums[0];
    int prev1 = Math.max(nums[0], nums[1]);
    
    for (int i = 2; i < nums.length; i++) {
        int curr = Math.max(prev1, prev2 + nums[i]);
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

---

### Template 6.4: 1D DP - Longest Increasing Subsequence

```java
// O(n²) DP solution
public int lengthOfLIS(int[] nums) {
    int[] dp = new int[nums.length];
    Arrays.fill(dp, 1);
    int maxLen = 1;
    
    for (int i = 1; i < nums.length; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                dp[i] = Math.max(dp[i], dp[j] + 1);
            }
        }
        maxLen = Math.max(maxLen, dp[i]);
    }
    return maxLen;
}

// O(n log n) Binary Search solution
public int lengthOfLISOptimized(int[] nums) {
    List<Integer> tails = new ArrayList<>();
    
    for (int num : nums) {
        int pos = Collections.binarySearch(tails, num);
        if (pos < 0) pos = -(pos + 1);
        
        if (pos == tails.size()) {
            tails.add(num);
        } else {
            tails.set(pos, num);
        }
    }
    return tails.size();
}
```

---

### Template 6.5: 2D DP - Longest Common Subsequence

```java
public int longestCommonSubsequence(String text1, String text2) {
    int m = text1.length(), n = text2.length();
    int[][] dp = new int[m + 1][n + 1];
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
    return dp[m][n];
}
```

---

### Template 6.6: 2D DP - Edit Distance

```java
public int minDistance(String word1, String word2) {
    int m = word1.length(), n = word2.length();
    int[][] dp = new int[m + 1][n + 1];
    
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1.charAt(i - 1) == word2.charAt(j - 1)) {
                dp[i][j] = dp[i - 1][j - 1];
            } else {
                dp[i][j] = 1 + Math.min(dp[i - 1][j - 1],  // Replace
                               Math.min(dp[i - 1][j],      // Delete
                                        dp[i][j - 1]));    // Insert
            }
        }
    }
    return dp[m][n];
}
```

---

### Template 6.7: 2D DP - Unique Paths

```java
public int uniquePaths(int m, int n) {
    int[][] dp = new int[m][n];
    
    for (int i = 0; i < m; i++) dp[i][0] = 1;
    for (int j = 0; j < n; j++) dp[0][j] = 1;
    
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
        }
    }
    return dp[m - 1][n - 1];
}
```

---

### Template 6.8: Knapsack 0/1

```java
public int knapsack(int[] weights, int[] values, int capacity) {
    int n = weights.length;
    int[][] dp = new int[n + 1][capacity + 1];
    
    for (int i = 1; i <= n; i++) {
        for (int w = 0; w <= capacity; w++) {
            if (weights[i - 1] <= w) {
                dp[i][w] = Math.max(dp[i - 1][w], 
                                   dp[i - 1][w - weights[i - 1]] + values[i - 1]);
            } else {
                dp[i][w] = dp[i - 1][w];
            }
        }
    }
    return dp[n][capacity];
}

// Space-optimized version
public int knapsackOptimized(int[] weights, int[] values, int capacity) {
    int[] dp = new int[capacity + 1];
    
    for (int i = 0; i < weights.length; i++) {
        for (int w = capacity; w >= weights[i]; w--) {
            dp[w] = Math.max(dp[w], dp[w - weights[i]] + values[i]);
        }
    }
    return dp[capacity];
}
```

---

## Pattern 7: Linked List (367 problems - 11%)

### When to Use
- In-place operations
- Reverse, merge, detect cycle
- Finding middle or kth element

---

### Template 7.1: Reverse Linked List

```java
// Iterative
public ListNode reverseList(ListNode head) {
    ListNode prev = null, curr = head;
    
    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}

// Recursive
public ListNode reverseListRecursive(ListNode head) {
    if (head == null || head.next == null) return head;
    
    ListNode newHead = reverseListRecursive(head.next);
    head.next.next = head;
    head.next = null;
    return newHead;
}
```

---

### Template 7.2: Detect Cycle (Floyd's)

```java
public boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}

// Find cycle start
public ListNode detectCycle(ListNode head) {
    ListNode slow = head, fast = head;
    
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        
        if (slow == fast) {
            slow = head;
            while (slow != fast) {
                slow = slow.next;
                fast = fast.next;
            }
            return slow;
        }
    }
    return null;
}
```

---

### Template 7.3: Merge Two Sorted Lists

```java
public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0);
    ListNode curr = dummy;
    
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) {
            curr.next = l1;
            l1 = l1.next;
        } else {
            curr.next = l2;
            l2 = l2.next;
        }
        curr = curr.next;
    }
    curr.next = (l1 != null) ? l1 : l2;
    return dummy.next;
}
```

---

### Template 7.4: Find Middle

```java
public ListNode middleNode(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```

---

### Template 7.5: Remove Nth Node From End

```java
public ListNode removeNthFromEnd(ListNode head, int n) {
    ListNode dummy = new ListNode(0);
    dummy.next = head;
    ListNode fast = dummy, slow = dummy;
    
    // Move fast n+1 steps ahead
    for (int i = 0; i <= n; i++) {
        fast = fast.next;
    }
    
    // Move both until fast reaches end
    while (fast != null) {
        fast = fast.next;
        slow = slow.next;
    }
    
    slow.next = slow.next.next;
    return dummy.next;
}
```

---

### Template 7.6: Reverse Nodes in k-Group

```java
public ListNode reverseKGroup(ListNode head, int k) {
    ListNode dummy = new ListNode(0);
    dummy.next = head;
    ListNode prevGroup = dummy;
    
    while (true) {
        ListNode kth = getKth(prevGroup, k);
        if (kth == null) break;
        
        ListNode nextGroup = kth.next;
        ListNode prev = nextGroup, curr = prevGroup.next;
        
        while (curr != nextGroup) {
            ListNode next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
        }
        
        ListNode temp = prevGroup.next;
        prevGroup.next = kth;
        prevGroup = temp;
    }
    return dummy.next;
}

private ListNode getKth(ListNode node, int k) {
    while (node != null && k > 0) {
        node = node.next;
        k--;
    }
    return node;
}
```

---

## Pattern 8: Prefix Sum (246 problems - 7%)

### When to Use
- Range sum queries
- Subarray sum equals K
- Product except self

---

### Template 8.1: Range Sum Query

```java
class NumArray {
    private int[] prefix;
    
    public NumArray(int[] nums) {
        prefix = new int[nums.length + 1];
        for (int i = 0; i < nums.length; i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }
    }
    
    public int sumRange(int left, int right) {
        return prefix[right + 1] - prefix[left];
    }
}
```

---

### Template 8.2: Subarray Sum Equals K

```java
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> prefixCount = new HashMap<>();
    prefixCount.put(0, 1);
    
    int sum = 0, count = 0;
    for (int num : nums) {
        sum += num;
        count += prefixCount.getOrDefault(sum - k, 0);
        prefixCount.merge(sum, 1, Integer::sum);
    }
    return count;
}
```

---

### Template 8.3: Product of Array Except Self

```java
public int[] productExceptSelf(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    
    // Left products
    result[0] = 1;
    for (int i = 1; i < n; i++) {
        result[i] = result[i - 1] * nums[i - 1];
    }
    
    // Right products
    int right = 1;
    for (int i = n - 1; i >= 0; i--) {
        result[i] *= right;
        right *= nums[i];
    }
    return result;
}
```

---

### Template 8.4: 2D Prefix Sum

```java
class NumMatrix {
    private int[][] prefix;
    
    public NumMatrix(int[][] matrix) {
        int m = matrix.length, n = matrix[0].length;
        prefix = new int[m + 1][n + 1];
        
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                prefix[i][j] = matrix[i-1][j-1] + prefix[i-1][j] 
                             + prefix[i][j-1] - prefix[i-1][j-1];
            }
        }
    }
    
    public int sumRegion(int r1, int c1, int r2, int c2) {
        return prefix[r2+1][c2+1] - prefix[r1][c2+1] 
             - prefix[r2+1][c1] + prefix[r1][c1];
    }
}
```

---

## Pattern 9: Graph Traversal (233 problems - 7%)

### When to Use
- Connected components
- Path finding
- Cycle detection

---

### Template 9.1: Build Adjacency List

```java
public List<List<Integer>> buildGraph(int n, int[][] edges) {
    List<List<Integer>> graph = new ArrayList<>();
    for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
    
    for (int[] edge : edges) {
        graph.get(edge[0]).add(edge[1]);
        graph.get(edge[1]).add(edge[0]);  // Undirected
    }
    return graph;
}
```

---

### Template 9.2: Number of Islands

```java
public int numIslands(char[][] grid) {
    int count = 0;
    for (int i = 0; i < grid.length; i++) {
        for (int j = 0; j < grid[0].length; j++) {
            if (grid[i][j] == '1') {
                dfs(grid, i, j);
                count++;
            }
        }
    }
    return count;
}

private void dfs(char[][] grid, int i, int j) {
    if (i < 0 || i >= grid.length || j < 0 || j >= grid[0].length 
        || grid[i][j] != '1') return;
    
    grid[i][j] = '0';  // Mark visited
    dfs(grid, i + 1, j);
    dfs(grid, i - 1, j);
    dfs(grid, i, j + 1);
    dfs(grid, i, j - 1);
}
```

---

### Template 9.3: Clone Graph

```java
public Node cloneGraph(Node node) {
    if (node == null) return null;
    
    Map<Node, Node> visited = new HashMap<>();
    return dfs(node, visited);
}

private Node dfs(Node node, Map<Node, Node> visited) {
    if (visited.containsKey(node)) return visited.get(node);
    
    Node clone = new Node(node.val);
    visited.put(node, clone);
    
    for (Node neighbor : node.neighbors) {
        clone.neighbors.add(dfs(neighbor, visited));
    }
    return clone;
}
```

---

## Pattern 10: BFS (216 problems - 6%)

### When to Use
- Shortest path in unweighted graph
- Level-order traversal
- Multi-source BFS

---

### Template 10.1: Level Order Traversal

```java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();
        
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}
```

---

### Template 10.2: Shortest Path in Grid

```java
public int shortestPath(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    if (grid[0][0] == 1 || grid[m-1][n-1] == 1) return -1;
    
    int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
    Queue<int[]> queue = new LinkedList<>();
    queue.offer(new int[]{0, 0});
    grid[0][0] = 1;
    int steps = 0;
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            int[] curr = queue.poll();
            if (curr[0] == m - 1 && curr[1] == n - 1) return steps;
            
            for (int[] d : dirs) {
                int ni = curr[0] + d[0], nj = curr[1] + d[1];
                if (ni >= 0 && ni < m && nj >= 0 && nj < n && grid[ni][nj] == 0) {
                    grid[ni][nj] = 1;
                    queue.offer(new int[]{ni, nj});
                }
            }
        }
        steps++;
    }
    return -1;
}
```

---

### Template 10.3: Rotting Oranges (Multi-source BFS)

```java
public int orangesRotting(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    Queue<int[]> queue = new LinkedList<>();
    int fresh = 0;
    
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

---

## Pattern 11: DFS/Backtracking (203 problems - 6%)

### When to Use
- Generate all combinations/permutations
- "Find all possible..." questions
- Decision tree exploration

---

### Template 11.1: Subsets

```java
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, 0, new ArrayList<>(), result);
    return result;
}

private void backtrack(int[] nums, int start, List<Integer> path, 
                       List<List<Integer>> result) {
    result.add(new ArrayList<>(path));
    
    for (int i = start; i < nums.length; i++) {
        path.add(nums[i]);
        backtrack(nums, i + 1, path, result);
        path.remove(path.size() - 1);
    }
}
```

---

### Template 11.2: Permutations

```java
public List<List<Integer>> permute(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, new boolean[nums.length], new ArrayList<>(), result);
    return result;
}

private void backtrack(int[] nums, boolean[] used, List<Integer> path,
                       List<List<Integer>> result) {
    if (path.size() == nums.length) {
        result.add(new ArrayList<>(path));
        return;
    }
    
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        
        used[i] = true;
        path.add(nums[i]);
        backtrack(nums, used, path, result);
        path.remove(path.size() - 1);
        used[i] = false;
    }
}
```

---

### Template 11.3: Combination Sum

```java
public List<List<Integer>> combinationSum(int[] candidates, int target) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(candidates, target, 0, new ArrayList<>(), result);
    return result;
}

private void backtrack(int[] nums, int remain, int start, 
                       List<Integer> path, List<List<Integer>> result) {
    if (remain == 0) {
        result.add(new ArrayList<>(path));
        return;
    }
    
    for (int i = start; i < nums.length; i++) {
        if (nums[i] > remain) continue;
        
        path.add(nums[i]);
        backtrack(nums, remain - nums[i], i, path, result);  // Can reuse
        path.remove(path.size() - 1);
    }
}
```

---

### Template 11.4: N-Queens

```java
public List<List<String>> solveNQueens(int n) {
    List<List<String>> result = new ArrayList<>();
    char[][] board = new char[n][n];
    for (char[] row : board) Arrays.fill(row, '.');
    
    backtrack(board, 0, result);
    return result;
}

private void backtrack(char[][] board, int row, List<List<String>> result) {
    if (row == board.length) {
        List<String> solution = new ArrayList<>();
        for (char[] r : board) solution.add(new String(r));
        result.add(solution);
        return;
    }
    
    for (int col = 0; col < board.length; col++) {
        if (isValid(board, row, col)) {
            board[row][col] = 'Q';
            backtrack(board, row + 1, result);
            board[row][col] = '.';
        }
    }
}

private boolean isValid(char[][] board, int row, int col) {
    for (int i = 0; i < row; i++) {
        if (board[i][col] == 'Q') return false;
    }
    for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {
        if (board[i][j] == 'Q') return false;
    }
    for (int i = row - 1, j = col + 1; i >= 0 && j < board.length; i--, j++) {
        if (board[i][j] == 'Q') return false;
    }
    return true;
}
```

---

## Pattern 12: Binary Search (183 problems - 5%)

### When to Use
- Sorted array
- Search space reduction
- Find boundary/minimum satisfying condition

---

### Template 12.1: Classic Binary Search

```java
public int binarySearch(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

---

### Template 12.2: Find Left/Right Boundary

```java
public int leftBoundary(int[] nums, int target) {
    int left = 0, right = nums.length;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] < target) left = mid + 1;
        else right = mid;
    }
    return left;
}

public int rightBoundary(int[] nums, int target) {
    int left = 0, right = nums.length;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] <= target) left = mid + 1;
        else right = mid;
    }
    return left - 1;
}
```

---

### Template 12.3: Search in Rotated Array

```java
public int search(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        
        if (nums[left] <= nums[mid]) {  // Left half sorted
            if (nums[left] <= target && target < nums[mid]) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        } else {  // Right half sorted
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

---

### Template 12.4: Binary Search on Answer

```java
// Koko Eating Bananas
public int minEatingSpeed(int[] piles, int h) {
    int left = 1, right = Arrays.stream(piles).max().getAsInt();
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (canFinish(piles, h, mid)) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }
    return left;
}

private boolean canFinish(int[] piles, int h, int speed) {
    int hours = 0;
    for (int pile : piles) {
        hours += (pile + speed - 1) / speed;
    }
    return hours <= h;
}
```

---

## Pattern 13: Tree Traversal (168 problems - 5%)

### When to Use
- Tree operations
- Path problems
- Validation

---

### Template 13.1: Inorder Traversal (Iterative)

```java
public List<Integer> inorderTraversal(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode curr = root;
    
    while (curr != null || !stack.isEmpty()) {
        while (curr != null) {
            stack.push(curr);
            curr = curr.left;
        }
        curr = stack.pop();
        result.add(curr.val);
        curr = curr.right;
    }
    return result;
}
```

---

### Template 13.2: Validate BST

```java
public boolean isValidBST(TreeNode root) {
    return validate(root, null, null);
}

private boolean validate(TreeNode node, Integer min, Integer max) {
    if (node == null) return true;
    
    if (min != null && node.val <= min) return false;
    if (max != null && node.val >= max) return false;
    
    return validate(node.left, min, node.val) && 
           validate(node.right, node.val, max);
}
```

---

### Template 13.3: Maximum Path Sum

```java
int maxSum = Integer.MIN_VALUE;

public int maxPathSum(TreeNode root) {
    maxGain(root);
    return maxSum;
}

private int maxGain(TreeNode node) {
    if (node == null) return 0;
    
    int leftGain = Math.max(maxGain(node.left), 0);
    int rightGain = Math.max(maxGain(node.right), 0);
    
    maxSum = Math.max(maxSum, node.val + leftGain + rightGain);
    
    return node.val + Math.max(leftGain, rightGain);
}
```

---

### Template 13.4: Lowest Common Ancestor

```java
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    
    TreeNode left = lowestCommonAncestor(root.left, p, q);
    TreeNode right = lowestCommonAncestor(root.right, p, q);
    
    if (left != null && right != null) return root;
    return left != null ? left : right;
}
```

---

### Template 13.5: Serialize and Deserialize

```java
public String serialize(TreeNode root) {
    if (root == null) return "null";
    return root.val + "," + serialize(root.left) + "," + serialize(root.right);
}

public TreeNode deserialize(String data) {
    Queue<String> nodes = new LinkedList<>(Arrays.asList(data.split(",")));
    return buildTree(nodes);
}

private TreeNode buildTree(Queue<String> nodes) {
    String val = nodes.poll();
    if (val.equals("null")) return null;
    
    TreeNode node = new TreeNode(Integer.parseInt(val));
    node.left = buildTree(nodes);
    node.right = buildTree(nodes);
    return node;
}
```

---

## Pattern 14: Heap/Priority Queue (144 problems - 4%)

### When to Use
- Top K elements
- Merge K sorted lists
- Find median
- Task scheduling with priorities

---

### Template 14.1: Top K Frequent Elements

```java
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> count = new HashMap<>();
    for (int num : nums) count.merge(num, 1, Integer::sum);
    
    PriorityQueue<Integer> heap = new PriorityQueue<>(
        (a, b) -> count.get(a) - count.get(b)
    );
    
    for (int num : count.keySet()) {
        heap.offer(num);
        if (heap.size() > k) heap.poll();
    }
    
    int[] result = new int[k];
    for (int i = 0; i < k; i++) result[i] = heap.poll();
    return result;
}
```

---

### Template 14.2: Merge K Sorted Lists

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
        if (node.next != null) pq.offer(node.next);
    }
    return dummy.next;
}
```

---

### Template 14.3: Find Median from Data Stream

```java
class MedianFinder {
    PriorityQueue<Integer> small = new PriorityQueue<>(Collections.reverseOrder());
    PriorityQueue<Integer> large = new PriorityQueue<>();
    
    public void addNum(int num) {
        small.offer(num);
        large.offer(small.poll());
        
        if (large.size() > small.size()) {
            small.offer(large.poll());
        }
    }
    
    public double findMedian() {
        if (small.size() > large.size()) return small.peek();
        return (small.peek() + large.peek()) / 2.0;
    }
}
```

---

### Template 14.4: Kth Largest Element

```java
public int findKthLargest(int[] nums, int k) {
    PriorityQueue<Integer> heap = new PriorityQueue<>();
    
    for (int num : nums) {
        heap.offer(num);
        if (heap.size() > k) heap.poll();
    }
    return heap.peek();
}
```

---

## Pattern 15: Stack (129 problems - 4%)

### When to Use
- Matching brackets
- Monotonic stack (next greater/smaller)
- Expression evaluation

---

### Template 15.1: Valid Parentheses

```java
public boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    
    for (char c : s.toCharArray()) {
        if (c == '(') stack.push(')');
        else if (c == '{') stack.push('}');
        else if (c == '[') stack.push(']');
        else if (stack.isEmpty() || stack.pop() != c) return false;
    }
    return stack.isEmpty();
}
```

---

### Template 15.2: Daily Temperatures (Monotonic Stack)

```java
public int[] dailyTemperatures(int[] temperatures) {
    int n = temperatures.length;
    int[] result = new int[n];
    Deque<Integer> stack = new ArrayDeque<>();
    
    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && temperatures[i] > temperatures[stack.peek()]) {
            int idx = stack.pop();
            result[idx] = i - idx;
        }
        stack.push(i);
    }
    return result;
}
```

---

### Template 15.3: Largest Rectangle in Histogram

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

---

### Template 15.4: Next Greater Element

```java
public int[] nextGreaterElements(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    Arrays.fill(result, -1);
    Deque<Integer> stack = new ArrayDeque<>();
    
    for (int i = 0; i < 2 * n; i++) {
        int num = nums[i % n];
        while (!stack.isEmpty() && nums[stack.peek()] < num) {
            result[stack.pop()] = num;
        }
        if (i < n) stack.push(i);
    }
    return result;
}
```

---

## Pattern 16: Sliding Window (103 problems - 3%)

### When to Use
- Contiguous subarray/substring
- "At most K" constraints
- Maximum/minimum with size constraint

---

### Template 16.1: Fixed Window

```java
public int maxSumSubarray(int[] nums, int k) {
    int sum = 0, maxSum = 0;
    
    for (int i = 0; i < nums.length; i++) {
        sum += nums[i];
        if (i >= k - 1) {
            maxSum = Math.max(maxSum, sum);
            sum -= nums[i - k + 1];
        }
    }
    return maxSum;
}
```

---

### Template 16.2: Longest Substring Without Repeating

```java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> map = new HashMap<>();
    int maxLen = 0, left = 0;
    
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (map.containsKey(c)) {
            left = Math.max(left, map.get(c) + 1);
        }
        map.put(c, right);
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

---

### Template 16.3: Minimum Window Substring

```java
public String minWindow(String s, String t) {
    Map<Character, Integer> need = new HashMap<>();
    Map<Character, Integer> window = new HashMap<>();
    for (char c : t.toCharArray()) need.merge(c, 1, Integer::sum);
    
    int left = 0, valid = 0;
    int start = 0, minLen = Integer.MAX_VALUE;
    
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (need.containsKey(c)) {
            window.merge(c, 1, Integer::sum);
            if (window.get(c).equals(need.get(c))) valid++;
        }
        
        while (valid == need.size()) {
            if (right - left + 1 < minLen) {
                start = left;
                minLen = right - left + 1;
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

---

## Pattern 17: Interval/Merge (80 problems - 2%)

### When to Use
- Overlapping ranges
- Meeting rooms
- Insert/merge intervals

---

### Template 17.1: Merge Intervals

```java
public int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
    List<int[]> result = new ArrayList<>();
    
    for (int[] interval : intervals) {
        if (result.isEmpty() || result.get(result.size() - 1)[1] < interval[0]) {
            result.add(interval);
        } else {
            result.get(result.size() - 1)[1] = 
                Math.max(result.get(result.size() - 1)[1], interval[1]);
        }
    }
    return result.toArray(new int[result.size()][]);
}
```

---

### Template 17.2: Insert Interval

```java
public int[][] insert(int[][] intervals, int[] newInterval) {
    List<int[]> result = new ArrayList<>();
    int i = 0;
    
    while (i < intervals.length && intervals[i][1] < newInterval[0]) {
        result.add(intervals[i++]);
    }
    
    while (i < intervals.length && intervals[i][0] <= newInterval[1]) {
        newInterval[0] = Math.min(newInterval[0], intervals[i][0]);
        newInterval[1] = Math.max(newInterval[1], intervals[i][1]);
        i++;
    }
    result.add(newInterval);
    
    while (i < intervals.length) {
        result.add(intervals[i++]);
    }
    
    return result.toArray(new int[result.size()][]);
}
```

---

## Pattern 18: Union Find (68 problems - 2%)

### When to Use
- Dynamic connectivity
- Connected components
- Detect cycle in undirected graph

---

### Template 18.1: Union Find with Rank and Path Compression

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
            parent[x] = find(parent[x]);
        }
        return parent[x];
    }
    
    void union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return;
        
        if (rank[px] < rank[py]) {
            parent[px] = py;
        } else if (rank[px] > rank[py]) {
            parent[py] = px;
        } else {
            parent[py] = px;
            rank[px]++;
        }
        count--;
    }
    
    boolean connected(int x, int y) {
        return find(x) == find(y);
    }
}
```

---

## Pattern 19: Trie (66 problems - 2%)

### When to Use
- Prefix matching
- Word search
- Autocomplete

---

### Template 19.1: Trie Implementation

```java
class Trie {
    private TrieNode root = new TrieNode();
    
    class TrieNode {
        TrieNode[] children = new TrieNode[26];
        boolean isEnd = false;
    }
    
    public void insert(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) {
                node.children[idx] = new TrieNode();
            }
            node = node.children[idx];
        }
        node.isEnd = true;
    }
    
    public boolean search(String word) {
        TrieNode node = searchPrefix(word);
        return node != null && node.isEnd;
    }
    
    public boolean startsWith(String prefix) {
        return searchPrefix(prefix) != null;
    }
    
    private TrieNode searchPrefix(String prefix) {
        TrieNode node = root;
        for (char c : prefix.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) return null;
            node = node.children[idx];
        }
        return node;
    }
}
```

---

## Pattern 20: Topological Sort (20 problems - 1%)

### When to Use
- Dependencies
- Course schedule
- Build order

---

### Template 20.1: Kahn's Algorithm (BFS)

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
            if (--inDegree[next] == 0) queue.offer(next);
        }
    }
    
    return idx == numCourses ? order : new int[0];
}
```

---

### Template 20.2: DFS Topological Sort

```java
public int[] topologicalSort(int n, int[][] edges) {
    List<List<Integer>> graph = new ArrayList<>();
    for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
    for (int[] e : edges) graph.get(e[0]).add(e[1]);
    
    int[] visited = new int[n];
    Deque<Integer> stack = new ArrayDeque<>();
    
    for (int i = 0; i < n; i++) {
        if (visited[i] == 0 && !dfs(graph, i, visited, stack)) {
            return new int[0];
        }
    }
    
    int[] result = new int[n];
    for (int i = 0; i < n; i++) result[i] = stack.pop();
    return result;
}

private boolean dfs(List<List<Integer>> graph, int node, 
                    int[] visited, Deque<Integer> stack) {
    visited[node] = 1;
    
    for (int next : graph.get(node)) {
        if (visited[next] == 1) return false;
        if (visited[next] == 0 && !dfs(graph, next, visited, stack)) return false;
    }
    
    visited[node] = 2;
    stack.push(node);
    return true;
}
```

---

## Appendix: All Problems by Pattern

### A1. Greedy Problems (1,485)
- Jump Game
- Jump Game II
- Gas Station
- Task Scheduler
- Assign Cookies
- Partition Labels
- Non-overlapping Intervals
- Queue Reconstruction by Height
- Minimum Number of Arrows to Burst Balloons
- Candy
- Boats to Save People
- Bag of Tokens
- Lemonade Change
- Car Pooling
- Maximum Units on a Truck
- Reduce Array Size to The Half
- Maximum Bags With Full Capacity of Rocks
- Minimum Rounds to Complete All Tasks
- Maximum Ice Cream Bars
- Minimum Cost to Make Array Equal
- ... and 1,465+ more

### A2. Hash Map/Set Problems (1,080)
- Two Sum
- Group Anagrams
- Longest Consecutive Sequence
- Valid Anagram
- Contains Duplicate
- Top K Frequent Elements
- Encode and Decode TinyURL
- LRU Cache
- LFU Cache
- Insert Delete GetRandom O(1)
- Subarray Sum Equals K
- Isomorphic Strings
- Word Pattern
- Valid Sudoku
- Longest Substring Without Repeating Characters
- ... and 1,065+ more

### A3. Bit Manipulation Problems (908)
- Single Number (I, II, III)
- Counting Bits
- Power of Two
- Power of Four
- Reverse Bits
- Number of 1 Bits
- Missing Number
- Sum of Two Integers
- Maximum XOR of Two Numbers
- Bitwise AND of Numbers Range
- Gray Code
- Subsets
- UTF-8 Validation
- Total Hamming Distance
- ... and 894+ more

### A4. Two Pointers Problems (636)
- Two Sum II
- 3Sum
- 3Sum Closest
- 4Sum
- Container With Most Water
- Trapping Rain Water
- Remove Duplicates from Sorted Array
- Valid Palindrome
- Reverse String
- Reverse Vowels
- Intersection of Two Arrays
- Sort Colors (Dutch Flag)
- Merge Sorted Array
- Move Zeroes
- Linked List Cycle
- ... and 621+ more

### A5. Sorting Problems (495)
- Meeting Rooms I & II
- Merge Intervals
- Largest Number
- H-Index
- Wiggle Sort
- Sort Characters By Frequency
- Relative Sort Array
- Sort Array By Parity
- Custom Sort String
- Reorder Data in Log Files
- ... and 485+ more

### A6. Dynamic Programming Problems (380)
- Climbing Stairs
- Coin Change
- House Robber
- Longest Increasing Subsequence
- Longest Common Subsequence
- Edit Distance
- Unique Paths
- Minimum Path Sum
- Word Break
- Decode Ways
- Maximum Subarray
- Best Time to Buy and Sell Stock
- Palindrome Partitioning II
- Regular Expression Matching
- Wildcard Matching
- ... and 365+ more

### A7. Linked List Problems (367)
- Reverse Linked List
- Merge Two Sorted Lists
- Remove Nth Node From End
- Linked List Cycle
- Add Two Numbers
- Intersection of Two Linked Lists
- Palindrome Linked List
- Copy List with Random Pointer
- Sort List
- Merge K Sorted Lists
- Reverse Nodes in k-Group
- Swap Nodes in Pairs
- Rotate List
- Flatten Multilevel Doubly Linked List
- ... and 353+ more

### A8. Prefix Sum Problems (246)
- Range Sum Query
- Subarray Sum Equals K
- Product of Array Except Self
- Continuous Subarray Sum
- Find Pivot Index
- Subarray Product Less Than K
- Maximum Size Subarray Sum Equals K
- Path Sum III
- ... and 238+ more

### A9. Graph Traversal Problems (233)
- Number of Islands
- Clone Graph
- Course Schedule
- Pacific Atlantic Water Flow
- Graph Valid Tree
- Number of Connected Components
- Alien Dictionary
- Reconstruct Itinerary
- Evaluate Division
- ... and 224+ more

### A10. BFS Problems (216)
- Level Order Traversal
- Shortest Path in Binary Matrix
- Word Ladder
- Rotting Oranges
- 01 Matrix
- Open the Lock
- Minimum Knight Moves
- Walls and Gates
- Perfect Squares
- ... and 207+ more

### A11. DFS/Backtracking Problems (203)
- Subsets
- Permutations
- Combination Sum
- N-Queens
- Sudoku Solver
- Letter Combinations
- Generate Parentheses
- Word Search
- Palindrome Partitioning
- Restore IP Addresses
- ... and 193+ more

### A12. Binary Search Problems (183)
- Binary Search
- Search in Rotated Array
- Find Minimum in Rotated Array
- Find Peak Element
- Koko Eating Bananas
- Capacity To Ship Packages
- Split Array Largest Sum
- Median of Two Sorted Arrays
- ... and 175+ more

### A13. Tree Traversal Problems (168)
- Inorder/Preorder/Postorder Traversal
- Validate Binary Search Tree
- Maximum Path Sum
- Lowest Common Ancestor
- Serialize/Deserialize Binary Tree
- Construct Binary Tree from Traversals
- Binary Tree Right Side View
- ... and 161+ more

### A14. Heap Problems (144)
- Top K Frequent Elements
- Merge K Sorted Lists
- Find Median from Data Stream
- Kth Largest Element
- Meeting Rooms II
- Task Scheduler
- Reorganize String
- ... and 137+ more

### A15. Stack Problems (129)
- Valid Parentheses
- Daily Temperatures
- Largest Rectangle in Histogram
- Min Stack
- Evaluate Reverse Polish Notation
- Basic Calculator
- Decode String
- ... and 122+ more

### A16. Sliding Window Problems (103)
- Minimum Window Substring
- Longest Substring Without Repeating
- Maximum Sum Subarray of Size K
- Longest Repeating Character Replacement
- Permutation in String
- Find All Anagrams
- ... and 97+ more

### A17. Interval Problems (80)
- Merge Intervals
- Insert Interval
- Non-overlapping Intervals
- Meeting Rooms I & II
- Interval List Intersections
- Employee Free Time
- ... and 74+ more

### A18. Union Find Problems (68)
- Number of Connected Components
- Redundant Connection
- Accounts Merge
- Longest Consecutive Sequence
- Graph Valid Tree
- Number of Islands II
- ... and 62+ more

### A19. Trie Problems (66)
- Implement Trie
- Word Search II
- Design Add and Search Words
- Longest Word in Dictionary
- Replace Words
- Maximum XOR of Two Numbers
- ... and 60+ more

### A20. Topological Sort Problems (20)
- Course Schedule I & II
- Alien Dictionary
- Sequence Reconstruction
- Minimum Height Trees
- Parallel Courses
- Sort Items by Groups
- ... and 14+ more

---

## 🎯 Study Priority Summary

### Week 1: Critical Patterns (80% of problems)
1. **Greedy** - 44%
2. **Hash Map/Set** - 32%
3. **Two Pointers** - 19%
4. **Sorting** - 15%

### Week 2: High Priority
5. **Bit Manipulation** - 27%
6. **Dynamic Programming** - 11%
7. **Linked List** - 11%
8. **Prefix Sum** - 7%

### Week 3: Medium Priority
9. **Graph Traversal** - 7%
10. **BFS** - 6%
11. **DFS/Backtracking** - 6%
12. **Binary Search** - 5%

### Week 4: Complete Coverage
13. **Tree Traversal** - 5%
14. **Heap** - 4%
15. **Stack** - 4%
16. **Sliding Window** - 3%
17. **Interval/Merge** - 2%
18. **Union Find** - 2%
19. **Trie** - 2%
20. **Topological Sort** - 1%

---

*Generated from analysis of 3,373 LeetCode solutions*  
*Last updated: December 2024*

