# 🎯 LeetCode 219 — Contains Duplicate II

> Find whether the array contains two equal values whose indices are at most `k` apart.  
> **Language:** JavaScript (ES6+) · Python 3 (optional)  
> **Difficulty:** Easy 🟢

---

## 🧩 Problem

Given an integer array `nums` and an integer `k`, return `true` if there are two **distinct indices** `i` and `j` such that:

- `nums[i] === nums[j]`
- `|i - j| <= k`

Otherwise, return `false`.

### Example

```text
Input:  nums = [1, 2, 3, 1], k = 3
Output: true

Explanation:
nums[0] and nums[3] are both 1.
Their index difference is |0 - 3| = 3, which is <= k.
```

Another example:

```text
Input:  nums = [1, 0, 1, 1], k = 1
Output: true

Explanation:
nums[2] and nums[3] are both 1.
Their index difference is 1.
```

---

## 🐢 1. Brute-Force Solution

### 💡 Intuition

For every element, look ahead at the next `k` positions:

1. Pick an element at index `i`.
2. Compare it with elements at indices `i + 1` through `i + k`.
3. If an equal value is found, return `true`.
4. If no matching pair exists, continue.
5. If the entire array is checked, return `false`.

### JavaScript

```javascript
/**
 * @param {number[]} nums
 * @param {number} k
 * @return {boolean}
 */
var containsNearbyDuplicate = function(nums, k) {
    for (let i = 0; i < nums.length; i++) {
        for (let j = i + 1; j <= i + k && j < nums.length; j++) {
            if (nums[i] === nums[j]) {
                return true;
            }
        }
    }

    return false;
};
```

### ⏱️ Complexity

- **Time:** `O(n * min(n, k))` — in the worst case, `O(n²)` when `k` can be as large as the array.
- **Space:** `O(1)` — no extra data structure is used.

---

## 🧠 2. Hints to Reach the Optimal Solution

Try these hints one at a time before reading the solution!

<details>
<summary>💡 Hint 1 — What information do we need to remember?</summary>

When you see a number, you need to know whether it appeared before. A data structure that supports fast lookup can help.
</details>

<details>
<summary>💡 Hint 2 — Do we need every previous index?</summary>

No! For each value, only its **most recent index** matters. If the latest occurrence is already more than `k` positions away, an older occurrence cannot be closer.
</details>

<details>
<summary>💡 Hint 3 — Which data structure?</summary>

Use a hash map:

- Key: number from `nums`
- Value: most recent index where that number appeared

At each index, check the saved index before updating it.
</details>

### ✨ Optimization tricks

- Use a `Map` for clear key/value storage in JavaScript.
- Check the distance **before** updating the saved index.
- Store the latest index after every unsuccessful check.
- Return immediately when a valid nearby duplicate is found.
- You can also solve this with a sliding window and a `Set`.

---

## 🚀 3. Optimal Solution — Hash Map (Last Seen Index)

### 💡 Intuition

Instead of comparing every pair, remember the last position where each number appeared.

For every element:

1. Check whether the number is already in the map.
2. If it is, calculate `currentIndex - previousIndex`.
3. If the difference is `<= k`, return `true`.
4. Otherwise, update the map with the current index.
5. If the loop finishes, return `false`.

### JavaScript — Recommended

```javascript
/**
 * @param {number[]} nums
 * @param {number} k
 * @return {boolean}
 */
var containsNearbyDuplicate = function(nums, k) {
    const lastSeen = new Map();

    for (let i = 0; i < nums.length; i++) {
        const value = nums[i];

        if (lastSeen.has(value) && i - lastSeen.get(value) <= k) {
            return true;
        }

        lastSeen.set(value, i);
    }

    return false;
};
```

### 🐍 Python 3 — Optional

```python
class Solution:
    def containsNearbyDuplicate(self, nums: List[int], k: int) -> bool:
        last_seen = {}

        for i, value in enumerate(nums):
            if value in last_seen and i - last_seen[value] <= k:
                return True

            last_seen[value] = i

        return False
```

### ⏱️ Complexity

Let `n` be the length of `nums`.

| Complexity | Cost | Why? |
|---|---:|---|
| Time | `O(n)` average | One pass; hash map operations are `O(1)` on average. |
| Space | `O(n)` | In the worst case, the map stores every distinct value. |

> <strong>Result:</strong> `true` ✅

---

## 🎬 4. Step-by-Step Animation (Walkthrough)

Let's animate the optimal approach with:

```text
nums = [1, 2, 3, 1]
k = 3
```

The map stores each value's **most recent index**.

| Step | Index `i` | Value | Map before check | Action |
|---:|---:|---:|---|---|
| 1 | 0 | 1 | `{}` | Not found → store `1: 0` |
| 2 | 1 | 2 | `{1: 0}` | Not found → store `2: 1` |
| 3 | 2 | 3 | `{1: 0, 2: 1}` | Not found → store `3: 2` |
| 4 | 3 | 1 | `{1: 0, 2: 1, 3: 2}` | Found! `3 - 0 = 3 <= k` |

<details open>
<summary>▶️ Visual trace</summary>

```text
Array:       [ 1,  2,  3,  1 ]
Index:         0   1   2   3
                           ↑
                     Current index

Last seen map:
Step 1: { 1: 0 }
Step 2: { 1: 0, 2: 1 }
Step 3: { 1: 0, 2: 1, 3: 2 }
Step 4: Found 1 at index 0!

Distance = 3 - 0 = 3
k = 3

3 <= 3  →  true 🎉
```
</details>

> <strong>Result:</strong> `true` ✅

---

## 🪟 5. Another Optimal Approach — Sliding Window + Set

A sliding window can also solve the problem in linear time.

### 💡 Intuition

Maintain a set containing the previous at most `k` elements.

- If the current value is already in the set, a nearby duplicate exists.
- Otherwise, add it.
- If the set grows beyond `k` elements, remove the value that has just moved outside the allowed window.

### JavaScript

```javascript
var containsNearbyDuplicate = function(nums, k) {
    const window = new Set();

    for (let i = 0; i < nums.length; i++) {
        if (window.has(nums[i])) {
            return true;
        }

        window.add(nums[i]);

        if (window.size > k) {
            window.delete(nums[i - k]);
        }
    }

    return false;
};
```

### Complexity

- **Time:** `O(n)` average.
- **Space:** `O(min(n, k))`.

> Note: The set contains earlier elements within distance `k`. The current value is checked before the element that has become too old is removed.

---

## ⚖️ 6. Brute Force vs. Optimal

| Approach | Time | Extra Space |
|---|---:|---:|
| Brute force | `O(n * min(n, k))` | `O(1)` |
| Hash map — last seen index | `O(n)` average | `O(n)` |
| Sliding window + set | `O(n)` average | `O(min(n, k))` |

### 🏆 Which should you use?

The **hash map approach** is a great default: it is simple, easy to explain, and remembers exactly the information needed — the last index of each value.

Choose the sliding-window set when you specifically want to maintain only the most recent `k` elements.

---

## 🧪 7. Edge Cases to Remember

| Input | `k` | Output | Reason |
|---|---:|---|---|
| `[1, 2, 3, 1]` | 3 | `true` | Duplicate distance is exactly `k`. |
| `[1, 2, 3, 1]` | 2 | `false` | Duplicate distance is too large. |
| `[1, 0, 1, 1]` | 1 | `true` | Adjacent duplicate exists. |
| `[1, 2, 3]` | 2 | `false` | No duplicate exists. |
| `[1, 1]` | 0 | `false` | Distinct indices cannot have distance 0. |
| `[]` | 1 | `false` | Empty array. |

---

## 🎯 Key Takeaways

- A brute-force solution checks pairs; a hash map avoids repeated comparisons.
- Store the **last seen index**, not every index.
- Check the distance before updating the map.
- Hash maps provide average `O(1)` lookup and update.
- The optimal one-pass solution runs in `O(n)` average time.

**Pattern to remember:** Hash Map + Last Seen Index 🔥

Happy coding, and keep solving! 💻✨
