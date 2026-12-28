# LeetCode Two Sum — Explained

A beginner-friendly guide to [Two Sum](https://leetcode.com/problems/two-sum/), a classic array-and-hash-map problem.

## The idea

You are given an array of numbers and a target. Find the **two distinct positions** whose values add up to the target, then return those positions (indices). The problem guarantees exactly one valid answer, and you cannot use the same array element twice.

For example, with `nums = [2, 7, 11, 15]` and `target = 9`, the answer is `[0, 1]`, because `nums[0] + nums[1]` is `2 + 7 = 9`.

## A straightforward approach

Try every pair of indices and check whether their values add to the target. This is easy to understand, but it may check roughly `n * (n - 1) / 2` pairs, so its time complexity is **O(n²)**.

## A faster approach: remember what you've seen

As you scan from left to right, for the current number `x`, the number you need alongside it is `target - x` (the **complement**). Keep a hash map from each previously seen number to its index:

1. Calculate the current number's complement.
2. If that complement is already in the map, return its saved index and the current index.
3. Otherwise, save the current number and its index, then continue.

On the example, at index `0` the value is `2`, and its complement is `7`. We have not seen `7`, so remember that `2` is at index `0`. At index `1` the value is `7`, whose complement is `2`; the map tells us `2` was at index `0`, so we return `[0, 1]`.

### Why check before inserting?

The map contains only earlier elements. That ensures the two indices are distinct and prevents using the current element twice. It also handles repeated values correctly: for `[3, 3]` with target `6`, the second `3` finds the first one's index.

## Python solution

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        seen: dict[int, int] = {}

        for index, value in enumerate(nums):
            complement = target - value
            if complement in seen:
                return [seen[complement], index]
            seen[value] = index

        # The problem guarantees one answer, so this is unreachable for valid input.
        raise ValueError("No two numbers add up to the target")
```

## Complexity

- **Time:** O(n) expected — each number is processed once, with average constant-time hash-map lookups.
- **Extra space:** O(n) — in the worst case, the map stores all but the final number.

## Takeaway

When looking for two values with a required sum, ask whether storing previously seen values lets you find each current value's complement in one lookup.