# Recursion & Backtracking — Pattern Deep Dive
> FAANG Level | Java | Easy → Hard

---

## Pattern Map

```
BACKTRACKING
├── P1: Subsets              → all subsets, subsets with duplicates
├── P2: Permutations         → all permutations, with duplicates
├── P3: Combinations         → combination sum, phone number letters
├── P4: Grid Backtracking    → word search, N-Queens, Sudoku, rat in maze
└── P5: Pruning Strategies   → how to make backtracking efficient
```

---

## How to Think — Backtracking Intuition

### When to reach for backtracking
- The problem says **"return ALL"** (all subsets, all permutations, all valid boards, all paths).
- Or it asks **"is there ANY arrangement that satisfies these constraints?"** and there's no smarter structure (Sudoku, N-Queens, word search).
- The input is **small** (n ≤ ~15–20). An exponential answer is expected.

> If it asks for a **count** or **min/max** instead of the list itself, check DP first. Backtracking with overlapping subproblems = memoization.

### Think of it as walking a decision tree
Every backtracking problem is: **"I make a sequence of choices. At each step, what are my options?"**
```
            []                 ← start: nothing chosen
       /    |    \
     [a]   [b]   [c]           ← choice 1
    /  \    |
 [a,b][a,c][b,c]               ← choice 2
```
You walk this tree with DFS. **Choose** → go deeper → **un-choose** (undo) → try the next option.

### Before coding, answer 4 questions
1. **What is one "choice"?** Pick an element? Pick a column for this row? Pick where to cut?
2. **What are the options at each step?** All unused elements (permutations)? Only elements after `start` (subsets/combinations)? 4 directions (grid)?
3. **When is a path complete (base case)?** Length `n`? Sum hits target? Every row filled?
4. **When can I stop early (pruning)?** Sum exceeds target? Queen is attacked? Character mismatch?

### Order matters or not? This decides `start` vs `used[]`
| | Order matters? | How to pick next |
|-|----------------|------------------|
| Subsets / Combinations | No (`[1,2]` = `[2,1]`) | Only pick from `start` onwards → never look back |
| Permutations | Yes (`[1,2]` ≠ `[2,1]`) | Pick any **unused** element → `used[]` array |

### Duplicates in input → sort + skip same value at the same level
If two siblings in the tree would make the same choice, their whole subtrees are identical. Sort, then skip `nums[i] == nums[i-1]` at the same level.

---

## The Backtracking Template

```java
void backtrack(result, currentPath, choices) {
    if (baseCase) {
        result.add(new ArrayList<>(currentPath));  // ← always copy!
        return;
    }
    for (choice : choices) {
        if (isValid(choice)) {
            currentPath.add(choice);       // choose
            backtrack(result, currentPath, remaining choices);
            currentPath.remove(last);      // unchoose (undo)
        }
    }
}
```
> **The #1 mistake:** not copying `currentPath` when adding to result. Pass `new ArrayList<>(currentPath)`.

---

## P1: Subsets

### Intuition — How to Think
- For every element, you make one yes/no decision: **take it or leave it**. n elements → 2ⁿ subsets.
- To avoid producing the same subset twice in different orders (`[1,2]` and `[2,1]`), **only move forward**: after choosing index `i`, the next choice comes from `i+1` onwards. That's the `start` parameter.
- **Every node in the tree is a valid subset**, not just the leaves. So record the path at the **start** of every call, with no base-case check needed.

### Variation 1: All Subsets — No Duplicates (LC 78)

**Problem:** Given an integer array `nums` with all distinct elements, return all possible subsets (the power set). Order of output doesn't matter; no duplicates.

**Intuition:** Build subsets by adding elements only in increasing index order. That way `[1,3]` can be built but `[3,1]` never is, so each subset appears exactly once. Every partial path you build along the way is itself a subset, so save it at every step.

**Approach (Include/exclude choice tree):**
- **Choice tree:** at each index, two choices — include `nums[i]` or skip it. That gives 2^n leaves.
- We use a `start` index so subsequent recursion only considers `i ≥ start` — this enforces sorted order on subsets and prevents permutations of the same subset.
- **Base case:** none — every node of the recursion tree is itself a valid subset. So we `result.add(...)` at the top of every call (not just at depth n).
- **Backtrack step:** add → recurse → remove (canonical choose/unchoose).
- **Key pitfall:** must copy `path` (`new ArrayList<>(path)`) — `path` is mutated as we backtrack.
- Time: O(n · 2^n) — 2^n subsets × O(n) to copy each | Space: O(n) recursion depth.

```java
List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, 0, new ArrayList<>(), result);
    return result;
}
void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> result) {
    result.add(new ArrayList<>(path));    // add at every node, not just leaf
    for (int i = start; i < nums.length; i++) {
        path.add(nums[i]);
        backtrack(nums, i + 1, path, result);
        path.remove(path.size() - 1);
    }
}
// Time: O(n × 2^n) | Space: O(n) recursion depth
```

### Recursion Tree Visualization
```
subsets([1,2,3]):
                    []
           /        |        \
         [1]       [2]       [3]
        /   \       |
     [1,2] [1,3]  [2,3]
       |
    [1,2,3]

Result: [], [1], [1,2], [1,2,3], [1,3], [2], [2,3], [3]  → 2^3 = 8 subsets
```

### Variation 2: Subsets with Duplicates (LC 90)

**Problem:** Given an integer array `nums` that may contain duplicates, return all possible **unique** subsets.

**Intuition:** With `[1, 2, 2]`, starting a branch with the first `2` and starting one with the second `2` produce identical subtrees. Sort so equal values sit together, then at each level **only try the first copy** of a value. Going **deeper** with the second copy is still fine (that's how you get `[2,2]`). Only **sibling** repeats are skipped.

**Approach (Sort + skip-duplicate-at-same-level):**
- **Sort first** so duplicates are adjacent.
- **Pruning rule:** at the **same recursion depth**, never start with a value identical to the one we just tried — that would generate a subset already produced.
- The condition `if (i > start && nums[i] == nums[i-1]) continue;` is the standard idiom:
  - `i == start` → first pick at this level, always allowed (even if duplicate of parent).
  - `i > start` AND same as previous → sibling duplicate → skip.
- Why `i > start` (not `i > 0`)? Because picking the same value at deeper levels is fine (e.g., `[1,1]` is a valid subset of `[1,1,2]`); we only need to avoid duplicates at the *same* level.
- Time: O(n · 2^n) worst case | Space: O(n).

```java
// Sort first, then skip duplicates at the same level
List<List<Integer>> subsetsWithDup(int[] nums) {
    Arrays.sort(nums);                      // ← must sort first
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, 0, new ArrayList<>(), result);
    return result;
}
void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> result) {
    result.add(new ArrayList<>(path));
    for (int i = start; i < nums.length; i++) {
        if (i > start && nums[i] == nums[i-1]) continue;  // skip duplicate at same level
        path.add(nums[i]);
        backtrack(nums, i + 1, path, result);
        path.remove(path.size() - 1);
    }
}
```
> Key: `i > start` (not `i > 0`). This allows the same value in a deeper level but not at the same sibling level.

---

## P2: Permutations

### Intuition — How to Think
- Think of filling `n` slots one by one. For slot 1 you have n options, for slot 2 you have n−1, and so on. That's n! arrangements.
- Order matters now, so you can't use the "only move forward" trick. Any **unused** element can go in the next slot. Track that with a `used[]` array.
- The base case is simple: all slots filled (`path.size() == n`).
- **Duplicates:** identical values are interchangeable. Force them to be used **left to right**, so the second copy can only be placed after the first one has been.

### Variation 1: All Permutations — No Duplicates (LC 46)

**Problem:** Given an array `nums` of distinct integers, return all possible permutations (n! total).

**Intuition:** At each position, try every number you haven't placed yet. Place it, fill the remaining positions the same way, then take it back and try the next number. `used[]` answers "is this one already placed?" in O(1).

**Approach (Used-array choice tree):**
- **Choice tree:** at each level, pick any *unused* index (not constrained by `start` because order matters).
- **Base case:** `path.size() == n` → push a copy.
- Track availability with a `boolean[] used` array; mark `used[i] = true` before recursing, false after (classic choose/unchoose).
- **No `start` index** here — at every level we may choose any remaining element (that's what makes it n! not 2^n).
- Alternative: swap-in-place — iterate `i` from `start` to `n-1`, swap `nums[start]` with `nums[i]`, recurse with `start+1`, swap back. Saves the `used` array but mutates input.
- Time: O(n · n!) (n! permutations × O(n) copy) | Space: O(n) recursion + O(n) used array.

```java
List<List<Integer>> permute(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, new boolean[nums.length], new ArrayList<>(), result);
    return result;
}
void backtrack(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> result) {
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

### Variation 2: Permutations with Duplicates (LC 47)

**Problem:** Array `nums` may contain duplicates. Return all **unique** permutations.

**Intuition:** Swapping two identical `1`s doesn't create a new permutation, but plain backtracking would count it as one. Fix: treat equal values as if they were labelled `1a, 1b`, and only allow `1b` to be placed **after** `1a` is already placed. That's the `!used[i-1]` check: if the earlier copy is still unused, skip this copy.

**Approach (Sort + canonical-pick rule):**
- **Sort** so duplicates are adjacent.
- **Pruning rule:** when several positions hold the same value, always use them in **left-to-right order**. Concretely: skip `nums[i]` if `nums[i] == nums[i-1]` AND `used[i-1] == false` (meaning we previously chose to skip the identical earlier copy at this level — so picking this one would just produce a permutation we already produced via the other branch).
- Why `!used[i-1]`? When `used[i-1] == true`, the earlier copy is "consumed" by an ancestor in the recursion, so picking `i` is a genuinely new permutation, not a duplicate.
- Time: O(n · n!) worst case (much better in practice due to pruning) | Space: O(n).

```java
// Sort + skip same value if previous identical element was NOT used
void backtrack(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> result) {
    if (path.size() == nums.length) {
        result.add(new ArrayList<>(path)); return;
    }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        // Skip if same value and previous wasn't used (would create duplicate permutation)
        if (i > 0 && nums[i] == nums[i-1] && !used[i-1]) continue;
        used[i] = true;
        path.add(nums[i]);
        backtrack(nums, used, path, result);
        path.remove(path.size() - 1);
        used[i] = false;
    }
}
```
> The condition `!used[i-1]` ensures we always pick duplicates in order (left before right), eliminating duplicates.

### Variation 3: Next Permutation (LC 31) — No Backtracking, Just Observation

**Problem:** Rearrange `nums` into the lexicographically next-greater permutation in-place. If it's already the largest permutation (descending), wrap around to the smallest (ascending). O(1) extra space.

**Intuition:**
- Think of a car odometer: to get the next number you change the **rightmost** digit that can still go up, and reset everything after it to the smallest possible.
- Scan from the right. A descending tail like `…5 4 3 1` is already at its **maximum**, so nothing in it can go up.
- The first element **before** that tail that is smaller than its right neighbour is the one to bump. Bump it to the next bigger value from the tail (swap), then make the tail as small as possible (reverse it to ascending).

**Approach (Three-step trick):**
- **Step 1 — Find the pivot:** Scan from the right, find the first index `i` such that `nums[i] < nums[i+1]`. Everything to the right of `i` is in descending order (a "suffix" that can't grow further on its own).
- **Step 2 — Swap:** Find the smallest element in the descending suffix that is still larger than `nums[i]` (scan from right, first `j` with `nums[j] > nums[i]`). Swap `nums[i]` and `nums[j]`.
- **Step 3 — Reverse suffix:** After the swap the suffix is still descending; reverse it to make it ascending → smallest possible suffix → exact next permutation.
- Edge case: no pivot found (array is fully descending) → skip step 2, just reverse whole array → wraps to smallest permutation.
- Time: O(n) | Space: O(1). Not actually backtracking — included here because it's a permutation classic.

```java
void nextPermutation(int[] nums) {
    int n = nums.length, i = n - 2;
    // Step 1: Find first decreasing element from right
    while (i >= 0 && nums[i] >= nums[i + 1]) i--;
    if (i >= 0) {
        // Step 2: Find smallest element to its right that is larger
        int j = n - 1;
        while (nums[j] <= nums[i]) j--;
        swap(nums, i, j);
    }
    // Step 3: Reverse the suffix
    int left = i + 1, right = n - 1;
    while (left < right) swap(nums, left++, right--);
}
```

---

## P3: Combinations

### Intuition — How to Think
- Same skeleton as subsets (order doesn't matter → `start` index), but with a **target**: a sum, a size `k`, or "the whole string is used up".
- **The recursion index controls reuse:**
  - Recurse with `i` → the same element can be picked **again** (unlimited reuse).
  - Recurse with `i + 1` → each element is used **at most once**.
- **Track what's left, not what's used:** pass `remaining = target − sum`. The base case becomes `remaining == 0`, and pruning becomes `if (cand > remaining) break`.
- **Sort first** so you can `break` (not just `continue`) as soon as a candidate is too big. Everything after it is bigger.
- **"Partition a string"** problems are combinations too: the choice is **where to make the next cut**, and pruning means the piece must be valid (a palindrome, a dictionary word, ...).

### Variation 1: Combination Sum (LC 39) — Unlimited Reuse

**Problem:** Given an array `candidates` of distinct positive integers and a target. Return all **unique combinations** that sum to target. Each candidate may be used **unlimited** times. Combinations are sets (order doesn't matter).

**Intuition:** It's subsets with two changes. (1) You may pick the same number again, so after picking `cands[i]`, stay at `i` instead of moving to `i+1`. (2) You stop when the remaining target hits 0. Since the array is sorted, once a candidate is bigger than what's left, every later one is too, so `break`.

**Approach (Start-index + same-index recurse):**
- **Choice tree:** at each call, choose any candidate from index `start` onwards (enforces sorted order in output → no duplicate combinations).
- **Reuse trick:** when recursing after picking `cands[i]`, pass `i` (not `i+1`) so the same element can be picked again.
- **Base case:** `remaining == 0` → push a copy of path.
- **Pruning:** sort candidates ascending; then `if (cands[i] > remaining) break` — since the array is sorted, no later candidate can fit either.
- Edge cases: empty result if no combination sums to target; target == 0 (single empty combo).
- Time: O(N^(T/M)) where T = target, M = min(candidates) — exponential but pruning helps massively | Space: O(T/M).

```java
// Can reuse the same element
List<List<Integer>> combinationSum(int[] candidates, int target) {
    List<List<Integer>> result = new ArrayList<>();
    Arrays.sort(candidates);
    backtrack(candidates, target, 0, new ArrayList<>(), result);
    return result;
}
void backtrack(int[] cands, int remaining, int start, List<Integer> path, List<List<Integer>> result) {
    if (remaining == 0) { result.add(new ArrayList<>(path)); return; }
    for (int i = start; i < cands.length; i++) {
        if (cands[i] > remaining) break;     // pruning: sorted, so no need to continue
        path.add(cands[i]);
        backtrack(cands, remaining - cands[i], i, path, result);  // i, not i+1 (reuse allowed)
        path.remove(path.size() - 1);
    }
}
```

### Variation 2: Combination Sum II (LC 40) — No Reuse, No Duplicates

**Problem:** Input may contain duplicates. Each element may be used **at most once**. Return all unique combinations summing to target.

**Intuition:** Take Combination Sum and apply two switches you already know. "Use at most once" means recurse with `i + 1`. "Duplicates in input" means sort and skip a value that equals its previous sibling at the same level. Nothing new, just combining rules from Subsets II.

**Approach (Sort + skip-at-level + i+1 recurse):**
- **Sort** the array to group duplicates.
- Use the same start-index pattern as LC 39, but recurse with `i + 1` (no reuse).
- **Duplicate suppression** (same as Subsets II): `if (i > start && cands[i] == cands[i-1]) continue;` — at the same recursion level, don't start with a value identical to the previous sibling.
- **Pruning:** sorted + `if (cands[i] > remaining) break`.
- This combines two pruning techniques: same-level dedup (for distinct output) + sorted break (for efficiency).
- Time: O(2^n) worst case, much better with pruning | Space: O(n).

```java
// Each element used once, duplicates in input but not in output
void backtrack(int[] cands, int remaining, int start, List<Integer> path, List<List<Integer>> result) {
    if (remaining == 0) { result.add(new ArrayList<>(path)); return; }
    for (int i = start; i < cands.length; i++) {
        if (i > start && cands[i] == cands[i-1]) continue;  // skip duplicates at same level
        if (cands[i] > remaining) break;
        path.add(cands[i]);
        backtrack(cands, remaining - cands[i], i + 1, path, result);  // i+1, no reuse
        path.remove(path.size() - 1);
    }
}
```

### Variation 3: Combination Sum III (LC 216)

**Problem:** Find all unique combinations of exactly `k` numbers from 1..9 that sum to `n`. Each digit used at most once.

**Intuition:** It's Combination Sum II on the fixed list `1..9` with **two** targets at once: size `k` and sum `n`. Stop a branch as soon as either target is hit or broken. It succeeds only when both hit exactly together.

**Approach (Bounded combination with two stop conditions):**
- **Choice tree:** at each step pick a digit from `start..9`; recurse with `start = digit + 1`.
- **Base cases (two):**
  - `path.size() == k && remaining == 0` → valid combination, push copy.
  - `path.size() == k || remaining < 0` → invalid branch, return.
- **Pruning:** since digits are 1..9 in order, break early when `digit > remaining`.
- Search space is tiny (9 digits) so brute enumeration is fine; pruning is just for elegance.
- Time: O(C(9, k)) | Space: O(k).

> Choose exactly k numbers from 1-9 summing to n.

### Variation 4: Letter Combinations of Phone Number (LC 17)

**Problem:** Given a string of digits 2–9 (e.g., "23"), return all possible letter combinations the digits could represent using the classic phone keypad mapping. "23" → ["ad","ae","af","bd","be","bf","cd","ce","cf"].

**Intuition:** Each digit is one level of the tree, and its letters are the branches. You're not choosing *whether* to use something. You're choosing *which* letter at each position. So depth = number of digits, and every leaf is an answer. No pruning is needed.

**Approach (Cartesian-product backtracking):**
- **Choice tree:** at depth `idx`, the choices are the 3–4 letters mapped to `digits[idx]`. Branching factor = letters per digit (3 or 4).
- **Base case:** `idx == digits.length()` → push current string.
- Use a `StringBuilder` and append/delete-last for O(1) choose/unchoose (vs string concatenation which is O(n)).
- This is a clean Cartesian product implementation; iterative BFS using a queue is an alternative.
- Edge case: empty input → return empty list (not `[""]`).
- Time: O(4^n · n) where n = digits.length | Space: O(n) recursion + output.

```java
String[] map = {"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"};
List<String> letterCombinations(String digits) {
    List<String> result = new ArrayList<>();
    if (digits.isEmpty()) return result;
    backtrack(digits, 0, new StringBuilder(), result);
    return result;
}
void backtrack(String digits, int idx, StringBuilder path, List<String> result) {
    if (idx == digits.length()) { result.add(path.toString()); return; }
    for (char c : map[digits.charAt(idx) - '0'].toCharArray()) {
        path.append(c);
        backtrack(digits, idx + 1, path, result);
        path.deleteCharAt(path.length() - 1);
    }
}
```

### Variation 5: Palindrome Partitioning (LC 131)

**Problem:** Partition string `s` such that every substring of the partition is a palindrome. Return all possible palindromic partitionings.

**Intuition:** Read the string left to right and ask "where does the **first piece** end?" Try every possible end. If that piece is a palindrome, keep it and solve the rest of the string the same way. If it isn't, skip the whole branch. When you've consumed the entire string, the pieces you collected are one valid answer.

**Approach (Choose-a-cut backtracking):**
- **Choice tree:** at position `start`, try every possible **end** position; the substring `s[start..end-1]` becomes a partition piece **only if** it is a palindrome (this is the pruning gate).
- **Base case:** `start == s.length()` → push a copy of the partition.
- **Pruning:** `if (isPalin(s, start, end-1))` — skip the entire subtree if the candidate piece isn't a palindrome.
- **Optimization:** precompute an `isPalin[i][j]` DP table in O(n²) to answer palindrome checks in O(1). Without DP, each check is O(n).
- Edge cases: empty string (single empty partition); single character (always palindrome).
- Time: O(n · 2^n) — 2^n partition points × O(n) palindrome check | Space: O(n) recursion.

```java
// Partition string so every substring is a palindrome
List<List<String>> partition(String s) {
    List<List<String>> result = new ArrayList<>();
    backtrack(s, 0, new ArrayList<>(), result);
    return result;
}
void backtrack(String s, int start, List<String> path, List<List<String>> result) {
    if (start == s.length()) { result.add(new ArrayList<>(path)); return; }
    for (int end = start + 1; end <= s.length(); end++) {
        if (isPalin(s, start, end - 1)) {
            path.add(s.substring(start, end));
            backtrack(s, end, path, result);
            path.remove(path.size() - 1);
        }
    }
}
```

---

## P4: Grid Backtracking

### Intuition — How to Think
- **Choice:** which cell to step to next (path problems), or which value to put in this cell (constraint puzzles).
- **Path problems (word search, maze):** DFS from a cell, **mark it visited** while it's on the current path, and **unmark** when you return so other paths can use it. That unmarking is the "backtrack".
- **Constraint puzzles (N-Queens, Sudoku):** fill one slot at a time and **check the constraints before going deeper**. A bad placement kills the whole subtree right away. That check is what makes these feasible at all.
- **Make the validity check O(1)** by tracking what's used: column / diagonal sets for N-Queens, row / col / box sets for Sudoku.
- **Return `boolean`** when you only need one solution (Sudoku, Word Search), so you can stop the moment it's found.

### Variation 1: Word Search (LC 79)

**Problem:** Given an `m × n` board of characters and a `word`, return true if `word` can be constructed from sequentially adjacent (up/down/left/right) cells where the same cell is not used more than once.

**Intuition:** Try every cell as the starting letter. From there, the word must continue into a neighbour that matches the next letter, which is a DFS. A cell can't be reused in the same path, so **mark it** while you're standing on it and **unmark** it when you step back. The moment any direction completes the word, stop.

**Approach (DFS + in-place visited marker):**
- **Choice tree:** from every starting cell, DFS in 4 directions matching the next character of `word`.
- **Base case:** `k == word.length()` → matched all → return true.
- **Pruning (early termination):**
  - Out-of-bounds → return false.
  - `board[i][j] != word.charAt(k)` → wrong char, dead branch.
- **Visited tracking:** overwrite the visited cell with a sentinel (`'#'`) and restore on backtrack. Saves an O(mn) visited array and naturally fails the char-mismatch check during the current path.
- Short-circuit OR across 4 directions — stop as soon as any direction succeeds.
- Time: O(m·n · 4^L) where L = word length | Space: O(L) recursion.

```java
boolean exist(char[][] board, String word) {
    int m = board.length, n = board[0].length;
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (dfs(board, word, i, j, 0)) return true;
    return false;
}
boolean dfs(char[][] board, String word, int i, int j, int k) {
    if (k == word.length()) return true;
    if (i < 0 || i >= board.length || j < 0 || j >= board[0].length) return false;
    if (board[i][j] != word.charAt(k)) return false;

    char tmp = board[i][j];
    board[i][j] = '#';    // mark as visited (in-place — no extra space)
    boolean found = dfs(board, word, i+1, j, k+1) ||
                    dfs(board, word, i-1, j, k+1) ||
                    dfs(board, word, i, j+1, k+1) ||
                    dfs(board, word, i, j-1, k+1);
    board[i][j] = tmp;    // restore
    return found;
}
```

### Variation 2: N-Queens (LC 51) — FAANG Classic

**Problem:** Place `n` queens on an `n × n` chessboard so that no two queens attack each other (share a row, column, or diagonal). Return all distinct solutions.

**Intuition:**
- Every row must contain **exactly one** queen. So don't choose cells, choose **"which column for this row?"** That removes all row conflicts for free.
- Go row by row. Before placing, check that the column and both diagonals are free. If no column works, back up and move the previous queen.
- **Diagonal trick:** cells on the same `↘` diagonal share `row − col`, and cells on the same `↙` diagonal share `row + col`. Three boolean arrays make the check O(1).

**Approach (Row-by-row placement with constraint check):**
- **Choice tree:** process **one row at a time** — pick a column for the queen in this row, then recurse to the next row. This automatically prevents two queens sharing a row.
- **Base case:** `row == n` → board is complete → save it.
- **`isValid(row, col)` check:** scan all previous rows for conflicts in (a) same column, (b) left diagonal `(r-1, c-1)`, (c) right diagonal `(r-1, c+1)`. No need to check the current row.
- **Pruning:** if invalid for column, skip — don't recurse. This is the entire reason N-Queens is tractable.
- **Optimization:** maintain three boolean sets — `cols[]`, `diag1[]` (indexed by `row + col`), `diag2[]` (indexed by `row - col + n`) — for O(1) validity. Reduces total work dramatically.
- Time: ~O(n!) (very pruned in practice) | Space: O(n²) for the board.

```java
List<List<String>> solveNQueens(int n) {
    List<List<String>> result = new ArrayList<>();
    char[][] board = new char[n][n];
    for (char[] row : board) Arrays.fill(row, '.');
    backtrack(board, 0, result);
    return result;
}
void backtrack(char[][] board, int row, List<List<String>> result) {
    if (row == board.length) {
        result.add(constructBoard(board)); return;
    }
    for (int col = 0; col < board.length; col++) {
        if (isValid(board, row, col)) {
            board[row][col] = 'Q';
            backtrack(board, row + 1, result);
            board[row][col] = '.';
        }
    }
}
boolean isValid(char[][] board, int row, int col) {
    int n = board.length;
    for (int i = 0; i < row; i++) if (board[i][col] == 'Q') return false;         // column
    for (int i = row-1, j = col-1; i >= 0 && j >= 0; i--, j--)
        if (board[i][j] == 'Q') return false;      // left diagonal
    for (int i = row-1, j = col+1; i >= 0 && j < n; i--, j++)
        if (board[i][j] == 'Q') return false;      // right diagonal
    return true;
}
```
> Optimization: Use 3 boolean arrays (col, diag1, diag2) for O(1) validity check.

### Variation 3: Sudoku Solver (LC 37)

**Problem:** Solve a 9×9 Sudoku puzzle in-place. Empty cells are marked `'.'`. Each row, each column, and each of the nine 3×3 sub-boxes must contain digits 1–9 exactly once. The puzzle is guaranteed to have a unique solution.

**Intuition:** It's exactly how a person solves Sudoku by trial and error. Find the next empty cell and try a digit that doesn't break its row, column or box. Then move on. If you reach a cell where **no** digit fits, an earlier guess was wrong, so erase it and try the next digit there. Return `true` as soon as the board is full, so the first solution stops the search.

**Approach (Cell-by-cell backtracking with three-fold constraint):**
- **Choice tree:** find the next empty cell; for each digit `1..9`, check (a) row, (b) column, (c) 3×3 sub-box for conflicts; if valid, place the digit and recurse.
- **Base case:** scanned all 81 cells with no empty → return true (solution found).
- **Pruning:** if no digit works for the current cell, return false → caller un-places its digit and tries another.
- **Box index:** for cell `(r, c)`, the box's top-left corner is `(3*(r/3), 3*(c/3))`. Iterate offsets `i = 0..8` → check cell `(3*(r/3) + i/3, 3*(c/3) + i%3)`.
- **Optimization:** maintain three `boolean[9][9]` arrays (rowUsed, colUsed, boxUsed) for O(1) validity. Further speedups: pick the cell with the fewest legal candidates first ("most-constrained-variable" / MRV heuristic).
- Time: O(9^(empty cells)) worst case, very fast in practice with constraints | Space: O(1) board is in place; O(81) recursion.

```java
boolean solveSudoku(char[][] board) {
    for (int i = 0; i < 9; i++) {
        for (int j = 0; j < 9; j++) {
            if (board[i][j] != '.') continue;
            for (char c = '1'; c <= '9'; c++) {
                if (isValid(board, i, j, c)) {
                    board[i][j] = c;
                    if (solveSudoku(board)) return true;
                    board[i][j] = '.';
                }
            }
            return false;    // no valid digit — backtrack
        }
    }
    return true;    // all cells filled
}
boolean isValid(char[][] board, int row, int col, char c) {
    for (int i = 0; i < 9; i++) {
        if (board[row][i] == c) return false;           // row check
        if (board[i][col] == c) return false;           // col check
        // 3×3 box check
        if (board[3*(row/3) + i/3][3*(col/3) + i%3] == c) return false;
    }
    return true;
}
```

---

## P5: Pruning Strategies

### Why Pruning Matters
Without pruning, backtracking is brute-force exponential.
Good pruning can reduce from `O(n!)` to near-polynomial.

### Intuition — How to Think
- Pruning means **cutting a branch as soon as you can prove nothing below it can succeed**. The earlier the cut, the bigger the subtree you skip.
- For every partial path, ask: **"Can I already tell this is doomed?"**
  - Sum already exceeds target → doomed.
  - Queen already under attack → doomed.
  - The next character doesn't match → doomed.
  - Already worse than the best answer found so far → doomed (for min/max problems).
- **Sort the input** to make pruning stronger. Once one candidate is too big, `break` instead of `continue`.
- **Check before you recurse, not after.** Validating at the top of the next call still pays for the function call and the state changes.

### Pruning Techniques

**1. Early termination:** Sort input, break when current choice exceeds remaining target.
```java
if (cands[i] > remaining) break;   // since sorted, rest also too large
```

**2. Deduplication at same level:** Skip duplicate choices at the same recursive level.
```java
if (i > start && nums[i] == nums[i-1]) continue;
```

**3. Constraint checking before recursing:** Don't recurse if current state is already invalid.
```java
if (!isValid(board, row, col)) continue;   // check BEFORE placing
```

**4. Bounding (for optimization problems):** If current partial solution already worse than best, stop.
```java
if (currentCost >= bestCost) return;
```

---

## Questions — Complete List

| Problem | Pattern | LC# | Difficulty |
|---------|---------|-----|------------|
| Subsets | P1 | 78 | M |
| Subsets II (with duplicates) | P1 | 90 | M |
| Permutations | P2 | 46 | M |
| Permutations II (with duplicates) | P2 | 47 | M |
| Next Permutation | Observation | 31 | M |
| Combination Sum | P3 | 39 | M |
| Combination Sum II | P3 | 40 | M |
| Combination Sum III | P3 | 216 | M |
| Letter Combinations of Phone Number | P3 | 17 | M |
| Palindrome Partitioning | P3 | 131 | M |
| Generate Parentheses | P3 | 22 | M |
| Word Search | P4 | 79 | M |
| N-Queens | P4 | 51 | H |
| N-Queens II (count) | P4 | 52 | H |
| Sudoku Solver | P4 | 37 | H |
| Expression Add Operators | P3 | 282 | H |
| Word Search II (Trie + BT) | P4 + Trie | 212 | H |

---

## Subsets vs Permutations vs Combinations — Key Difference

```
Subsets:       Order doesn't matter, each element used ≤ once
               → start index increases, no visited array needed

Permutations:  Order matters, each element used exactly once
               → no start index, use visited[] array

Combinations:  Order doesn't matter, pick exactly k elements
               → start index increases, stop when path.size() == k
```

---

> Back to [Master Index](../DSA_MASTER_INDEX.md)
