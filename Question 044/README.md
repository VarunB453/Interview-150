# 🧮 Two Sum

> **LeetCode #1 · Easy · JavaScript (primary) + Python 3**
>
> Find the indices of two distinct elements whose values add up to `target`.

## 🎯 Problem

Given an integer array `nums` and an integer `target`, return the indices of the two numbers such that they add up to `target`.

**Example**

```text
Input:  nums = [2, 7, 11, 15], target = 9
Output: [0, 1]
Explanation: nums[0] + nums[1] = 2 + 7 = 9
```

The problem guarantees exactly one valid answer, and the same element cannot be used twice.

## 1️⃣ Brute-force solution

### 💡 Idea

Try every possible pair `(i, j)` where `j > i`. If their sum equals `target`, return the two indices.

### JavaScript

```javascript
/**
 * @param {number[]} nums
 * @param {number} target
 * @return {number[]}
 */
var twoSum = function(nums, target) {
    for (let i = 0; i < nums.length; i++) {
        for (let j = i + 1; j < nums.length; j++) {
            if (nums[i] + nums[j] === target) {
                return [i, j];
            }
        }
    }
    return [];
};
```

### Python 3

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        for i in range(len(nums)):
            for j in range(i + 1, len(nums)):
                if nums[i] + nums[j] == target:
                    return [i, j]
        return []
```

### Complexity

- **Time:** `O(n²)` — in the worst case, every pair is checked.
- **Auxiliary space:** `O(1)` — only a fixed number of variables are used.

## 2️⃣ Optimal solution — Hash Map

### 🚀 Core intuition

For each number `x`, the number required to complete the target is:

```text
complement = target - x
```

Instead of searching the remaining array, store previously visited numbers and their indices in a hash map.

1. Start with an empty map.
2. For each index `i`, calculate `complement = target - nums[i]`.
3. If the complement is already in the map, return its stored index and `i`.
4. Otherwise, store `nums[i]` with its index and continue.

### JavaScript — optimal

```javascript
/**
 * @param {number[]} nums
 * @param {number} target
 * @return {number[]}
 */
var twoSum = function(nums, target) {
    const numMap = new Map();

    for (let i = 0; i < nums.length; i++) {
        const complement = target - nums[i];

        if (numMap.has(complement)) {
            return [numMap.get(complement), i];
        }

        numMap.set(nums[i], i);
    }

    return [];
};
```

### Python 3 — optimal

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        num_map = {}

        for i, num in enumerate(nums):
            complement = target - num

            if complement in num_map:
                return [num_map[complement], i]

            num_map[num] = i

        return []
```

### ⏱️ Complexity analysis

| Complexity | Result | Reason |
|---|---:|---|
| **Time** | `O(n)` average | One pass; hash-map lookup and insertion are `O(1)` on average. |
| **Auxiliary space** | `O(n)` | In the worst case, the map stores up to `n` numbers. |

Hash-map operations have `O(1)` average-case performance; pathological collisions can affect worst-case performance.

## 🎞️ Animated walkthrough

![Two Sum hash-map walkthrough](1.gif)

For `nums = [2, 7, 11, 15]` and `target = 9`:

| Step | Current value | Complement | Map before check | Action |
|---:|---:|---:|---|---|
| 1 | `2` | `7` | `{}` | `7` is absent; store `2 → 0`. |
| 2 | `7` | `2` | `{2: 0}` | `2` exists; return `[0, 1]`. |

## 🧠 Tips, tricks & interview hints

- **Think complement:** ask “What value do I need to reach the target?” rather than searching for every pair.
- **Check before inserting:** this prevents using the current element twice.
- **Store indices, not just values:** the required output is a pair of indices.
- **Duplicates are valid:** for `nums = [3, 3]`, `target = 6`, the first `3` is stored and the second finds it, producing `[0, 1]`.
- **Do not sort the array:** sorting changes the original indices unless extra index tracking is maintained.
- **Recognize the pattern:** when a problem asks for a pair satisfying a target sum, consider complement lookup with a hash map.

## ⚖️ Brute force vs. optimal

| Approach | Time | Auxiliary space |
|---|---:|---:|
| Brute force | `O(n²)` | `O(1)` |
| Hash map | `O(n)` average | `O(n)` |

## 🏁 Final takeaway

The brute-force approach checks all pairs. The optimal approach trades additional memory for faster lookup, reducing average time complexity from **`O(n²)` to `O(n)`**.

**Pattern to remember:** *Complement + Hash Map = Two Sum.*

Happy coding! 💻✨
