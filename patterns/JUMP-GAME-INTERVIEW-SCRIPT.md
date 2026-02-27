# 🎤 Jump Game - Principal Engineer Interview Script

## 📋 Problem Understanding (2-3 minutes)

### Step 1: Restate the Problem

**You say:**
> "So I need to determine if I can reach the last index starting from index 0. Each element represents the maximum jump length from that position. I can jump any distance from 1 up to that maximum."

### Step 2: Clarify with Examples

**You say:**
> "Let me walk through examples:
> 
> **Example 1**: `[2,3,1,1,4]`
> - Start at index 0, can jump up to 2 steps
> - Jump to index 2 (value 1), can jump 1 step
> - Jump to index 3 (value 1), can jump 1 step  
> - Jump to index 4 (last index) → **true**
> 
> **Example 2**: `[3,2,1,0,4]`
> - Start at index 0, can jump up to 3 steps
> - Best: jump to index 3 (value 0)
> - From index 3, can only jump 0 steps → stuck!
> - Cannot reach last index → **false**"

### Step 3: Identify the Pattern

**You say:**
> "This is a **greedy algorithm** problem. The key insight is:
> - I don't need to know the exact path
> - I just need to track the **farthest reachable index** so far
> - If at any point, my current index exceeds the farthest reachable, it's impossible"

---

## 🧠 Approach Discussion (3-4 minutes)

### Step 4: Discuss Multiple Approaches

**You say:**
> "I can think of several approaches:
> 
> **1. Greedy (Optimal)**: Track farthest reachable index
> - Time: O(n), Space: O(1)
> - Best for this problem
> 
> **2. Dynamic Programming**: `dp[i] = can reach index i?`
> - Time: O(n²), Space: O(n)
> - More general but overkill here
> 
> **3. Backtracking**: Try all possible jumps
> - Time: O(2^n), Space: O(n)
> - Too slow, only mention if asked
> 
> I'll go with the **greedy approach** as it's optimal and elegant."

### Step 5: Explain Greedy Strategy

**You say:**
> "The greedy insight:
> 
> **Key observation**: At each index, I can reach any index from `i+1` to `i+nums[i]`.
> 
> **Strategy**: 
> - Track `maxReach` = farthest index I can reach so far
> - At each step, update `maxReach = max(maxReach, i + nums[i])`
> - If `i > maxReach` at any point → cannot reach last index
> - If `maxReach >= n-1` → can reach last index
> 
> **Why it works**: If I can reach index `i`, I can reach any index up to `i+nums[i]`. So I only need to track the maximum reachable index, not the exact path."

---

## 💻 Coding (10-12 minutes)

### Step 6: Start Coding with Explanation

**You say:**
> "Let me implement the greedy solution:"

```java
public boolean canJump(int[] nums) {
    int maxReach = 0;  // Farthest index we can reach so far
    
    for (int i = 0; i < nums.length; i++) {
        // If current index is beyond what we can reach, impossible
        if (i > maxReach) {
            return false;
        }
        
        // Update farthest reachable index
        maxReach = Math.max(maxReach, i + nums[i]);
        
        // Early exit: if we can already reach the end
        if (maxReach >= nums.length - 1) {
            return true;
        }
    }
    
    return maxReach >= nums.length - 1;
}
```

**You explain:**
> "I iterate through each index. At each step:
> 1. Check if current index is reachable (i <= maxReach)
> 2. Update maxReach to include current position's jump range
> 3. Early exit if we can already reach the end"

### Step 7: Optimize and Refine

**You say:**
> "I can make this cleaner by combining the checks:"

```java
public boolean canJump(int[] nums) {
    int maxReach = 0;
    int n = nums.length;
    
    for (int i = 0; i < n; i++) {
        // If we can't reach current index, return false
        if (i > maxReach) {
            return false;
        }
        
        // Update max reachable index
        maxReach = Math.max(maxReach, i + nums[i]);
        
        // Early exit optimization
        if (maxReach >= n - 1) {
            return true;
        }
    }
    
    return true;  // If we processed all indices, we can reach the end
}
```

---

## 🧪 Testing (2-3 minutes)

### Step 8: Walk Through Test Cases

**You say:**
> "Let me trace through examples:

**Test 1: [2,3,1,1,4]**
```
i=0: maxReach = max(0, 0+2) = 2, can reach up to index 2
i=1: i <= maxReach ✓, maxReach = max(2, 1+3) = 4, can reach index 4 ✓
Early exit: maxReach >= 4 → return true
```

**Test 2: [3,2,1,0,4]**
```
i=0: maxReach = max(0, 0+3) = 3, can reach up to index 3
i=1: i <= maxReach ✓, maxReach = max(3, 1+2) = 3
i=2: i <= maxReach ✓, maxReach = max(3, 2+1) = 3
i=3: i <= maxReach ✓, maxReach = max(3, 3+0) = 3
i=4: i=4 > maxReach=3 → return false ✓
```

**Test 3: [0] (single element)**
```
i=0: maxReach = max(0, 0+0) = 0
maxReach >= 0 → return true ✓
```"

---

## 🎯 Edge Cases (1-2 minutes)

### Step 9: Discuss Edge Cases

**You say:**
> "Let me think about edge cases:
> 
> 1. **Single element**: `[0]` → already at last index → **true** ✓
> 2. **All zeros except last**: `[0,0,0,1]` → cannot reach → **false** ✓
> 3. **Large jumps**: `[5,0,0,0,0]` → can jump directly to end → **true** ✓
> 4. **Stuck at start**: `[0,1,2]` → cannot move from start → **false** ✓
> 5. **Exactly reachable**: `[1,1,1,1]` → can reach exactly → **true** ✓"

---

## ⚡ Complexity Analysis (1 minute)

### Step 10: Analyze Complexity

**You say:**
> "**Time Complexity**: O(n)
> - Single pass through array
> - Each element processed once
> 
> **Space Complexity**: O(1)
> - Only using constant extra space (maxReach variable)
> 
> This is optimal - we can't do better than O(n) since we must examine each element."

---

## 🔄 Alternative Approaches (if time permits)

### Step 11: Discuss DP Approach

**You say:**
> "If the interviewer asks about alternatives, I can mention:
> 
> **DP Approach**:
> ```java
> boolean[] dp = new boolean[n];
> dp[0] = true;
> 
> for (int i = 0; i < n; i++) {
>     if (dp[i]) {
>         for (int j = 1; j <= nums[i] && i + j < n; j++) {
>             dp[i + j] = true;
>         }
>     }
> }
> return dp[n - 1];
> ```
> 
> **Trade-offs**:
> - DP: O(n²) time, O(n) space - more general but slower
> - Greedy: O(n) time, O(1) space - optimal for this problem
> 
> The greedy approach is better here because we only need to know if it's possible, not the exact path."

---

## 🎓 Principal-Level Considerations

### Step 12: Discuss Design Decisions

**You say:**
> "For a Principal Engineer role, I'd also consider:
> 
> **1. Extensibility**: If we needed to return the path, we'd need DP or backtracking
> 
> **2. Follow-up**: Jump Game II (minimum jumps) - would use greedy with different logic
> 
> **3. Real-world analogy**: This is similar to network routing - can we reach destination given link capacities?
> 
> **4. Optimization**: The early exit (`maxReach >= n-1`) is important for performance on large arrays"

---

## ✅ Final Checklist

Before you finish, make sure you:

- [ ] ✅ Explained the problem clearly with examples
- [ ] ✅ Identified it as a greedy algorithm problem
- [ ] ✅ Explained why greedy works (tracking max reachable)
- [ ] ✅ Coded the solution with clear logic
- [ ] ✅ Walked through test cases
- [ ] ✅ Discussed edge cases
- [ ] ✅ Analyzed time/space complexity
- [ ] ✅ Mentioned alternative approaches (DP)
- [ ] ✅ Discussed trade-offs and design decisions
- [ ] ✅ Code is clean and well-commented

---

## 🎤 Key Phrases to Use

- "This is a greedy algorithm problem"
- "The key insight is tracking the farthest reachable index"
- "We don't need to know the exact path, just if it's possible"
- "Time complexity is O(n) which is optimal"
- "Space complexity is O(1) - constant space"
- "Early exit optimization improves performance"
- "DP would work but is overkill - O(n²) vs O(n)"

---

## 🚨 Common Mistakes to Avoid

1. ❌ **Trying all paths**: Don't use backtracking (O(2^n))
2. ❌ **DP when greedy works**: Don't overcomplicate
3. ❌ **Forgetting edge cases**: Single element, stuck at start
4. ❌ **Not explaining why greedy works**: Must justify the approach
5. ❌ **Missing early exit**: Should optimize when maxReach >= n-1

---

## 💡 Principal-Level Bonus Points

**Mention these if time permits:**

1. **Follow-up problem**: "If asked for minimum jumps, I'd use a similar greedy approach but track minimum jumps needed"

2. **Real-world application**: "This pattern appears in network routing, resource allocation, and game theory"

3. **Optimization**: "For very large arrays, we could parallelize the check, but the sequential greedy is already optimal"

4. **Testing strategy**: "I'd test with edge cases: single element, all zeros, large jumps, and random arrays"

---

## 📝 Complete Code (Final Version)

```java
public boolean canJump(int[] nums) {
    int maxReach = 0;  // Farthest index reachable so far
    int n = nums.length;
    
    for (int i = 0; i < n; i++) {
        // If current index is beyond reachable, impossible
        if (i > maxReach) {
            return false;
        }
        
        // Update farthest reachable index
        maxReach = Math.max(maxReach, i + nums[i]);
        
        // Early exit: already can reach the end
        if (maxReach >= n - 1) {
            return true;
        }
    }
    
    return true;  // Processed all indices successfully
}
```

---

**This script will help you demonstrate Principal-level problem-solving skills! 🎯**




