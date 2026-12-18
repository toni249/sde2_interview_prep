# Strings — Pattern Deep Dive
> FAANG Level | Java | Easy → Hard

---

## Pattern Map

```
STRINGS
├── P1: Two Pointers          → palindrome, reverse words, compare
├── P2: Sliding Window        → min window, longest without repeat, anagram
├── P3: Hashing / Freq Map    → anagram check, permutation, group anagrams
├── P4: Stack-based           → valid parentheses, decode string, calculator
├── P5: KMP / Z-algorithm     → pattern matching, find all occurrences
└── P6: Trie-based            → prefix search, word dictionary (see Tries topic)
```

---

## How to Think — String Intuition

### A string is just a char array with a small alphabet
Most string problems are array patterns in disguise. The one extra superpower is that the **alphabet is tiny** (26 or 128 characters). So:
- A frequency map can be a plain `int[26]` → O(1) space, and comparing two of them costs O(26).
- "Same characters, any order" (anagram, permutation) → compare **frequency arrays**, never the order.

### Match the wording to a pattern

| You read... | Think... |
|-------------|----------|
| "palindrome", "reverse", "compare from both ends" | Two pointers (P1) |
| "longest / shortest **substring** with ..." | Sliding window (P2) |
| "anagram", "permutation", "same characters" | Frequency array (P3), plus a fixed window if it's "inside another string" |
| Nested structure: brackets, `k[...]`, expressions | Stack (P4) |
| "find pattern in text", "repeated", "prefix that is also a suffix" | KMP / string matching (P5) |
| "many words share prefixes", "autocomplete" | Trie (P6) |
| "minimum edits / ways to match / subsequence of two strings" | DP (see DP topic) |

### Substring vs subsequence (don't mix them up)
- **Substring** = contiguous → sliding window, two pointers, expand around center.
- **Subsequence** = can skip characters → greedy two pointers (is `s` a subsequence of `t`?) or DP (LCS, edit distance).

### Java habits that matter
- Strings are **immutable** → build results with `StringBuilder`, otherwise `+=` in a loop is O(n²).
- `s.charAt(i) - 'a'` maps a letter to `0..25` for array indexing.

---

## P1: Two Pointers on Strings

### Intuition — How to Think
- A palindrome is a **mirror**: character `i` from the left must equal character `i` from the right. So compare from **both ends inward**. One mismatch means it's not a palindrome.
- **Ask: "Do I need to look at both ends together?"** → converging pointers. **"Am I rebuilding the string in place?"** → read/write pointers.
- To **find** palindromes rather than check them, flip it around: start from the **center** and expand outward. Every palindrome has a center.
- "In place with O(1) space" usually means **reverse tricks**: reverse the whole thing, then reverse each piece.

### Core Idea
Same as arrays — use two indices moving toward each other or same direction.

### Variation 1: Palindrome Check (LC 125)

**Problem:** Given a string `s`, return `true` if it reads the same forward and backward after considering only alphanumeric characters and ignoring case.

**Intuition:** Compare the mirror pairs (first with last, second with second-to-last) and move inward. Junk characters don't count, so **skip them** instead of building a cleaned copy of the string.

**Approach (Two pointers, in-place):**
- Place pointers `l = 0`, `r = n-1` and walk them toward each other.
- Skip non-alphanumeric characters on each side (FAANG trap — punctuation/spaces).
- Compare characters after lowercasing; mismatch → `false`.
- This avoids building a cleaned string (saves O(n) extra space).
- Time: O(n). Space: O(1).

```java
boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        while (left < right && !Character.isAlphanumeric(s.charAt(left)))  left++;
        while (left < right && !Character.isAlphanumeric(s.charAt(right))) right--;
        if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right)))
            return false;
        left++; right--;
    }
    return true;
}
```
> FAANG trap: "Valid Palindrome" — skip non-alphanumeric chars.

### Variation 2: Palindrome with One Deletion Allowed (LC 680)

**Problem:** Given a string `s`, return `true` if it can become a palindrome by deleting **at most one** character.

**Intuition:** Everything before the first mismatch already matches, so it's irrelevant. At the mismatch, **one of the two characters has to go**, but you don't know which. Try both: skip the left one or skip the right one, and check whether the rest is a plain palindrome. Only two options, so no full recursion is needed.

**Approach (Two pointers + greedy branch):**
- Walk pointers `l`, `r` inward; while characters match, keep going.
- On the **first mismatch**, the only legal moves are to drop `s[l]` *or* `s[r]`. Recurse/verify both substrings `(l+1, r)` and `(l, r-1)` as plain palindromes.
- If either is a palindrome → answer is `true`. Otherwise `false`.
- Key insight: we only branch once — after the first mismatch we've already "used" our one allowed deletion.
- Time: O(n). Space: O(1).

```java
// LC 680: Valid Palindrome II
boolean validPalindrome(String s) {
    int l = 0, r = s.length() - 1;
    while (l < r) {
        if (s.charAt(l) != s.charAt(r))
            return isPalin(s, l+1, r) || isPalin(s, l, r-1);
        l++; r--;
    }
    return true;
}
boolean isPalin(String s, int l, int r) {
    while (l < r) {
        if (s.charAt(l++) != s.charAt(r--)) return false;
    }
    return true;
}
```

### Variation 3: Reverse Words in String (LC 151)

**Problem:** Given a string `s`, reverse the order of **words** (space-separated tokens). Trim leading/trailing spaces and collapse multiple inner spaces to a single space.

**Intuition:** The easy way is to split into words and join them backwards. For the in-place follow-up, use the **double-reverse trick**. Reversing the whole string puts the words in the right order, but each word is now spelled backwards. Reverse each word again to fix the spelling.

**Approach (Split + reverse join):**
- `trim()` removes outer whitespace; `split("\\s+")` collapses any internal run of whitespace and tokenizes.
- Walk the resulting array right-to-left, appending each word with a single space separator.
- Time: O(n). Space: O(n) for the split array.
- In-place variant (FAANG follow-up): reverse the entire char array, then reverse each word in place — O(1) extra space.

```java
// Trim, split on spaces, reverse order
String reverseWords(String s) {
    String[] words = s.trim().split("\\s+");
    StringBuilder sb = new StringBuilder();
    for (int i = words.length - 1; i >= 0; i--) {
        sb.append(words[i]);
        if (i != 0) sb.append(" ");
    }
    return sb.toString();
}
```

### Questions

| # | Problem | LC# |
|---|---------|-----|
| E1 | Valid Palindrome | 125 |
| E2 | Reverse String | 344 |
| M1 | Valid Palindrome II (one deletion) | 680 |
| M2 | Reverse Words in a String | 151 |
| M3 | Longest Palindromic Substring (expand around center) | 5 |
| H1 | Shortest Palindrome (KMP) | 214 |

### Longest Palindromic Substring — Expand Around Center (LC 5)

**Problem:** Given a string `s`, return the **longest substring** that is a palindrome.

**Intuition:**
- **Brute force:** check every substring → O(n²) substrings × O(n) check = O(n³).
- **Flip it:** instead of checking substrings, **grow** palindromes. Pick a center and expand while both sides match. When expansion stops, that's the longest palindrome at that center.
- There are only `2n − 1` centers: each character (odd length) and each gap between characters (even length, like `"abba"`). So it's O(n) centers × O(n) expansion = O(n²) with O(1) space.

**Approach (Expand around center):**
- Every palindrome has a center. There are `2n - 1` possible centers: `n` single-character centers (odd length) and `n - 1` between-character centers (even length).
- For each center, expand two pointers outward while characters match; the final span length is the longest palindrome centered there.
- Track the global maximum and recompute `start = i - (len - 1) / 2` to map center back to substring start.
- Time: O(n²). Space: O(1).
- Alternatives: DP `dp[i][j]` is palindrome → O(n²) time + O(n²) space; Manacher's algorithm is O(n) but rarely required in interviews.

```java
// For each center (n chars + n-1 between-chars), expand outward
String longestPalindrome(String s) {
    int start = 0, maxLen = 0;
    for (int i = 0; i < s.length(); i++) {
        // Odd length palindromes
        int len1 = expand(s, i, i);
        // Even length palindromes
        int len2 = expand(s, i, i + 1);
        int len = Math.max(len1, len2);
        if (len > maxLen) {
            maxLen = len;
            start = i - (len - 1) / 2;
        }
    }
    return s.substring(start, start + maxLen);
}
int expand(String s, int l, int r) {
    while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) { l--; r++; }
    return r - l - 1;
}
```

---

## P2: Sliding Window on Strings

### Intuition — How to Think
- **Trigger:** "longest / shortest / count **substrings** where some condition holds".
- **Define "valid" first**, as something you can check in O(1) using counters. For example:
  - no duplicates → "count of `c` ≤ 1"
  - covers `t` → `have == need`
  - at most `k` replacements → `windowLen − maxFreq ≤ k`
- **Then decide the window type:**
  - Length is given (anagram of `p`, permutation of `s1`) → **fixed window** of size `|p|`.
  - Length is what you're optimizing → **variable window**: expand right, and shrink left while invalid.
- **Avoid re-comparing all 26 counts each step:** keep a single counter (`matches`, `have`) and update it only when one character's count crosses its target.

### Variation 1: Longest Substring Without Repeating Characters (LC 3)

**Problem:** Given a string `s`, return the length of the **longest substring** that contains no repeated characters.

**Intuition:** Grow the window to the right. When a character repeats, the window is broken, and any bigger window that still contains both copies is broken too. So the left edge must move **past the old copy**. If you remember where each character was last seen, you can **jump** left there in one step instead of shrinking one character at a time.

**Approach (Variable-size sliding window + last-seen map):**
- Maintain a window `[left, right]` that always contains unique characters.
- For each new character `s[right]`, if we've seen it inside the current window (`lastSeen[c] >= left`), **jump** `left` past that prior occurrence — this dodges the inner shrink loop and gives O(n) with one pass.
- Update `lastSeen[c] = right`, then refresh `maxLen` with `right - left + 1`.
- Edge case: if the previous occurrence is *outside* the window (`< left`), do **not** move `left` — that's a stale entry.
- Time: O(n). Space: O(min(n, alphabet)).

```java
// Variable window — shrink when a char repeats
int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> lastSeen = new HashMap<>();
    int left = 0, maxLen = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (lastSeen.containsKey(c) && lastSeen.get(c) >= left) {
            left = lastSeen.get(c) + 1;   // jump left past the duplicate
        }
        lastSeen.put(c, right);
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}
```
> Key: `lastSeen.get(c) >= left` — only jump if the repeat is inside the window.

### Variation 2: Minimum Window Substring (LC 76) — Classic Hard

**Problem:** Given strings `s` and `t`, return the **smallest** substring of `s` that contains every character of `t` (with at least the required multiplicities). Return `""` if no such window exists.

**Intuition:** This is a **shortest** window, so the order is: expand until valid, then shrink as much as possible while it stays valid, recording every valid size along the way. The trick is how to check "valid" in O(1). Treat `need[c]` as a **debt**. Each useful character pays off one unit and bumps `have`. When `have == t.length()`, every debt is paid. Shrinking gives a character back, and if that creates a debt again, the window is invalid.

**Approach (Variable-size sliding window with `have`/`need` counter):**
- Build a `need[]` frequency array from `t`. We want the window's frequencies to "cover" `need[]`.
- Maintain `have` = number of *characters of `t`* currently fully satisfied by the window. Window is valid when `have == total = t.length()`.
- Expand `right`: decrement `need[c]`; if `need[c]` was `> 0` before decrementing, increment `have` (we used a still-needed character).
- When valid, **shrink** from `left` as long as it stays valid; record the smallest window each time we're about to break validity.
- Trick: increment `have` only when `need[c] > 0` *before* decrement — this naturally handles duplicates in `t` (e.g., `t = "aab"`).
- Time: O(|s| + |t|). Space: O(128) for the freq array.

```java
// Find smallest window in s containing all chars of t
String minWindow(String s, String t) {
    int[] need = new int[128];
    for (char c : t.toCharArray()) need[c]++;
    int have = 0, total = t.length();
    int left = 0, minLen = Integer.MAX_VALUE, start = 0;

    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (need[c] > 0) have++;    // this char was still needed
        need[c]--;

        while (have == total) {     // window is valid — try to shrink
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                start = left;
            }
            char lc = s.charAt(left++);
            need[lc]++;
            if (need[lc] > 0) have--;   // window became invalid
        }
    }
    return minLen == Integer.MAX_VALUE ? "" : s.substring(start, start + minLen);
}
```

### Variation 3: Permutation in String (LC 567) — Fixed Window

**Problem:** Given strings `s1` and `s2`, return `true` if `s2` contains a **permutation** of `s1` as a contiguous substring.

**Intuition:** "Permutation" is a hint that **order doesn't matter, only counts do**. A permutation of `s1` has exactly `|s1|` characters, so the window size is **fixed**. Slide a window of that size over `s2` and check whether its letter counts equal `s1`'s. Each slide changes just two counts: one character in, one character out.

**Approach (Fixed-size sliding window over 26-letter frequency):**
- "Permutation of `s1`" = any anagram = same character multiset. So we want a window of size `k = s1.length()` whose multiset equals `s1`'s.
- Initialize `freq[26]` with `s1`'s counts. As we slide the window over `s2`, **subtract** entering chars and **add back** leaving chars; the window contains a permutation when all 26 counts are zero.
- Optimization (avoids 26-element scan per step): keep a `matches` counter — number of letters whose `freq` slot is exactly 0. Maintain it incrementally; window matches when `matches == 26`. O(n) total.
- Time: O(|s1| + |s2|). Space: O(26).

```java
// LC 567: Does s2 contain a permutation of s1?
boolean checkInclusion(String s1, String s2) {
    int[] freq = new int[26];
    for (char c : s1.toCharArray()) freq[c - 'a']++;
    int k = s1.length(), matches = 0;
    // Count how many characters are fully matched
    for (int i = 0; i < 26; i++) if (freq[i] == 0) matches++;

    for (int right = 0; right < s2.length(); right++) {
        int c = s2.charAt(right) - 'a';
        freq[c]--;
        if (freq[c] == 0) matches++;
        if (right >= k) {
            int lc = s2.charAt(right - k) - 'a';
            if (freq[lc] == 0) matches--;
            freq[lc]++;
        }
        if (matches == 26) return true;
    }
    return false;
}
```

### Variation 4: Find All Anagrams in String (LC 438)

**Problem:** Given strings `s` and `p`, return **all starting indices** in `s` where a substring is an anagram of `p`.

**Intuition:** This is exactly LC 567. Instead of stopping at the first matching window, record every window start that matches.

**Approach (Fixed-size sliding window — same engine as LC 567):**
- Identical sliding-window logic to "Permutation in String"; instead of returning early on the first match, record `left` (or `right - k + 1`) into the result list every time the window equals `p`'s multiset.
- Use the `matches == 26` shortcut to detect anagram windows in O(1) per step.
- Time: O(|s| + |p|). Space: O(26) plus the answer.

### Questions

| # | Problem | LC# |
|---|---------|-----|
| M1 | Longest Substring Without Repeating Characters | 3 |
| M2 | Permutation in String | 567 |
| M3 | Find All Anagrams in a String | 438 |
| M4 | Longest Repeating Character Replacement | 424 |
| M5 | Max Consecutive Ones III (with k flips) | 1004 |
| H1 | Minimum Window Substring | 76 |
| H2 | Substring with Concatenation of All Words | 30 |

### Longest Repeating Character Replacement (LC 424) — FAANG Favorite

**Problem:** Given a string `s` (uppercase letters) and integer `k`, you may replace at most `k` characters with any letter. Return the length of the **longest substring** of identical characters achievable.

**Intuition:**
- Look at one window: the cheapest way to make it all one letter is to **keep the most common letter and replace the rest**. Cost = `windowLen − maxFreq`.
- So "valid" means `windowLen − maxFreq ≤ k`. Now it's a standard longest-window problem.
- **Why `maxFreq` never has to decrease:** you only care about windows **longer** than your best so far. A longer valid window needs a **bigger** `maxFreq` than you've ever seen. So an outdated (too high) `maxFreq` can never make you accept a wrong answer. It just stops the window from shrinking below the best length.

**Approach (Sliding window + max-frequency invariant):**
- For any window, the minimum replacements needed = `windowSize - maxFreq` (keep the most-frequent letter, replace the rest).
- Window is valid when `windowSize - maxFreq <= k`.
- Expand `right`, update `freq[c]++` and `maxFreq = max(maxFreq, freq[c])`. If window becomes invalid, slide `left` once (no inner while loop — we never need to *shrink* below the best size achieved so far).
- **Clever trick:** we **don't decrement `maxFreq`** when shrinking. It's a "high-water mark" — it can be stale but never lower than the true max of any window better than the current best. This keeps the algorithm O(n) without re-scanning.
- Time: O(n). Space: O(26).

```java
// LC 424: Replace at most k chars — max length of substring with same char
int characterReplacement(String s, int k) {
    int[] freq = new int[26];
    int left = 0, maxFreq = 0, result = 0;
    for (int right = 0; right < s.length(); right++) {
        freq[s.charAt(right) - 'A']++;
        maxFreq = Math.max(maxFreq, freq[s.charAt(right) - 'A']);
        // window size - maxFreq = replacements needed
        while (right - left + 1 - maxFreq > k) {
            freq[s.charAt(left++) - 'A']--;
        }
        result = Math.max(result, right - left + 1);
    }
    return result;
}
```
> Trick: `maxFreq` never decreases — we never shrink the window unnecessarily.

---

## P3: Hashing / Frequency Map

### Intuition — How to Think
- **Two strings are "the same up to rearrangement" exactly when their character counts match.** So whenever order doesn't matter, throw the order away and compare counts.
- **Comparing two strings** → one `int[26]`: add for one string, subtract for the other, and check that everything ends at zero.
- **Grouping many strings** → give each string a **canonical key**, a form that every anagram maps to, then group by key in a hashmap. Two common keys:
  - the sorted string: easy, O(L log L)
  - the count signature: faster, O(L)
- **General lesson:** when the problem asks you to group "equivalent" things, define a key that is identical for equivalent items and different otherwise.

### Variation 1: Anagram Check (LC 242)

**Problem:** Given two strings `s` and `t`, return `true` if `t` is an anagram of `s` (same characters with same multiplicities).

**Intuition:** An anagram uses exactly the same letters, the same number of times. Count the letters of `s` up and the letters of `t` down. If every count ends at zero, they match.

**Approach (Frequency-count compare):**
- Length mismatch → instantly `false`.
- Build a 26-slot freq array from `s` (assuming lowercase). For each char in `t`, decrement; if any slot goes negative, `t` has more of that letter than `s` → not an anagram.
- Single pass over `t` after the build → O(n) time, O(1) space.
- Unicode follow-up (FAANG): use a `HashMap<Character, Integer>` instead of `int[26]`.
- Alternative: sort both strings and compare — O(n log n), no extra space (besides sort buffer).

```java
boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] freq = new int[26];
    for (char c : s.toCharArray()) freq[c - 'a']++;
    for (char c : t.toCharArray()) {
        if (--freq[c - 'a'] < 0) return false;
    }
    return true;
}
```

### Variation 2: Group Anagrams (LC 49)

**Problem:** Given an array of strings, group those that are anagrams of each other.

**Intuition:** Comparing every pair of strings would be O(N²). Instead, give every string a **label** that all of its anagrams share. Sorting the letters is the simplest label: `"eat"`, `"tea"` and `"ate"` all become `"aet"`. Then a hashmap from label to list does the grouping in one pass.

**Approach (Canonical-key hashing):**
- Two strings are anagrams iff they share a **canonical form**. Choose any deterministic transform invariant under reordering:
  - **Sorted form:** `Arrays.sort(s.toCharArray())` → O(L log L) per word.
  - **Frequency form:** `"a3b1c0..."` (see Variation 3) → O(L) per word.
- Use a `HashMap<canonicalKey, List<String>>` and append each input string to its bucket.
- Time: O(N · L log L) with sort, O(N · L) with freq form. Space: O(N · L).

```java
// Key insight: sorted version of a word is the canonical form
Map<String, List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    for (String s : strs) {
        char[] chars = s.toCharArray();
        Arrays.sort(chars);
        String key = new String(chars);
        map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return map;
}
```
> FAANG variation: use freq array as key instead of sorting → O(n) per word.

### Variation 3: Encode String as Key (Frequency canonical form)

**Problem:** Build a canonical key per string so anagrams produce identical keys — without sorting.

**Intuition:** Sorting just to build a key wastes time. The letter counts already describe an anagram group completely. Turn the 26 counts into a string and use that as the key. Include the letter next to each count, so two different count patterns can never produce the same string.

**Approach (Frequency-array serialization):**
- Build `freq[26]` from the string, then serialize as `count + letter` pairs (e.g., `"aab" → "2a1b"`).
- Use **count + letter** (not just counts) to avoid ambiguity: `"ab"` and `"ba"` should collide, but `"11ab"` and `"1a1b"` shouldn't be confusable with `"1aabbb"` style strings.
- Time per string: O(L + 26). Space: O(26) per key.
- Useful as a drop-in for LC 49 when L is large and you want better-than `L log L`.

```java
// Frequency-based key: "aab" → "2a1b" (no sorting needed, O(n))
String encode(String s) {
    int[] freq = new int[26];
    for (char c : s.toCharArray()) freq[c-'a']++;
    StringBuilder sb = new StringBuilder();
    for (int i = 0; i < 26; i++) {
        if (freq[i] > 0) sb.append(freq[i]).append((char)('a'+i));
    }
    return sb.toString();
}
```

### Questions

| # | Problem | LC# |
|---|---------|-----|
| E1 | Valid Anagram | 242 |
| E2 | Ransom Note | 383 |
| M1 | Group Anagrams | 49 |
| M2 | Top K Frequent Words | 692 |
| M3 | Sort Characters By Frequency | 451 |
| H1 | Minimum Number of Steps to Make Two Strings Anagram II | 2186 |

---

## P4: Stack-Based String Problems

### Intuition — How to Think
- **Trigger:** the string has **nesting**, meaning something opens and must close later, innermost first. That's LIFO, so use a stack.
- **A stack is recursion done by hand.** At `(` or `[` you "enter a function", so save the outer state on the stack and start fresh. At `)` or `]` you "return", so pop the outer state and combine it with the inner result.
- **Ask: "What context do I need to restore when this scope ends?"** Push exactly that. It's the open bracket for validation, the `(count, prefix)` for decode, and the `(result, sign)` for a calculator.
- Removing **adjacent** pairs ("remove adjacent duplicates") also fits: the stack top is "the character just before me" after all earlier removals.

### Variation 1: Valid Parentheses (LC 20)

**Problem:** Given a string `s` of `()[]{}`, return `true` if every opening bracket is correctly matched and closed in the right order.

**Intuition:** The bracket opened **last** must close **first**, so every closer must match the top of the stack. At the end, anything left open is unmatched.

**Approach (Stack of opens):**
- Iterate left to right. Push every opening bracket.
- On a closing bracket, the stack top must be the **matching** opener; else invalid.
- After processing, stack must be **empty** (otherwise unmatched opens remain).
- Why a stack: nested brackets close in LIFO order — exactly stack semantics.
- Time: O(n). Space: O(n) in the worst case (all opens).

```java
boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '[' || c == '{') {
            stack.push(c);
        } else {
            if (stack.isEmpty()) return false;
            char top = stack.pop();
            if (c == ')' && top != '(') return false;
            if (c == ']' && top != '[') return false;
            if (c == '}' && top != '{') return false;
        }
    }
    return stack.isEmpty();
}
```

### Variation 2: Decode String (LC 394)

**Problem:** Decode strings of the form `k[encoded]` where `encoded` may itself contain nested `k[...]`. Example: `"3[a2[c]]" → "accaccacc"`.

**Intuition:** Every `k[` starts a **new, independent sub-problem**: build the inside string, then repeat it `k` times. But you can't finish the outer string until the inner one is done. So at `[`, **save** the outer progress (what you've built so far and the repeat count) on stacks and start an empty builder. At `]`, the inner part is complete: repeat it and glue it back onto the saved outer part.

**Approach (Two stacks — count + string-builder):**
- Walk the input character by character; track a current count `k` and current `StringBuilder`.
- On a digit: `k = k * 10 + digit` (handles multi-digit counts like `"12[ab]"`).
- On `'['`: push `k` and the current builder onto their stacks, then reset both — we're entering a nested scope.
- On `']'`: pop the saved count and builder; repeat the current builder `count` times and **append** it to the popped builder; that becomes the new current.
- On a letter: append to current builder.
- This essentially simulates recursion iteratively. Time: O(output length). Space: O(nesting depth).

```java
String decodeString(String s) {
    Deque<Integer> countStack = new ArrayDeque<>();
    Deque<StringBuilder> strStack = new ArrayDeque<>();
    StringBuilder current = new StringBuilder();
    int k = 0;

    for (char c : s.toCharArray()) {
        if (Character.isDigit(c)) {
            k = k * 10 + (c - '0');
        } else if (c == '[') {
            countStack.push(k);
            strStack.push(current);
            current = new StringBuilder();
            k = 0;
        } else if (c == ']') {
            int repeat = countStack.pop();
            StringBuilder prev = strStack.pop();
            String repeated = current.toString().repeat(repeat);
            current = prev.append(repeated);
        } else {
            current.append(c);
        }
    }
    return current.toString();
}
```

### Variation 3: Basic Calculator (LC 224)

**Problem:** Implement a calculator that evaluates a string expression containing non-negative integers, `+`, `-`, `(`, `)`, and spaces. No `*` or `/`.

**Intuition:**
- With no brackets it's easy: keep a running `result` and the `sign` of the next number, so each number gets `result += sign * num`.
- A bracket is a **mini-expression** whose final value gets multiplied by the sign in front of it. So at `(`, save the outer `result` and that `sign`, then evaluate the inside from scratch.
- At `)`, the inner value is finished. Apply the saved sign and add it to the saved outer result. It's the same "save context, then restore" idea as Decode String.

**Approach (Stack of (result, sign) snapshots):**
- Maintain four running variables: `result`, `num` (current number being parsed), `sign` (`+1` or `-1`), and a `stack`.
- Digit → extend `num` (multi-digit safe).
- `+` / `-` → finalize: `result += sign * num`, reset `num = 0`, set new `sign`.
- `(` → push the **current `result`** and **current `sign`** (these are the "context outside the parens"), reset `result = 0, sign = +1` to start fresh on the sub-expression.
- `)` → finalize the inner sub-expression into `result`; pop the saved outer sign and multiply; pop the saved outer result and add. This collapses the parenthesized sub-expression back into the surrounding context.
- After the loop, do one final `result += sign * num` for the trailing number.
- Time: O(n). Space: O(depth of nesting).

```java
// Handle +, -, (, ) with no * or /
int calculate(String s) {
    Deque<Integer> stack = new ArrayDeque<>();
    int result = 0, num = 0, sign = 1;

    for (char c : s.toCharArray()) {
        if (Character.isDigit(c)) {
            num = num * 10 + (c - '0');
        } else if (c == '+') {
            result += sign * num;
            num = 0; sign = 1;
        } else if (c == '-') {
            result += sign * num;
            num = 0; sign = -1;
        } else if (c == '(') {
            stack.push(result);     // save current result
            stack.push(sign);       // save current sign
            result = 0; sign = 1;
        } else if (c == ')') {
            result += sign * num;
            num = 0;
            result *= stack.pop();  // apply outer sign
            result += stack.pop();  // add outer result
        }
    }
    return result + sign * num;
}
```

### Questions

| # | Problem | LC# |
|---|---------|-----|
| E1 | Valid Parentheses | 20 |
| M1 | Decode String | 394 |
| M2 | Remove All Adjacent Duplicates in String | 1047 |
| M3 | Remove K Digits | 402 |
| H1 | Basic Calculator | 224 |
| H2 | Basic Calculator II (with * /) | 227 |
| H3 | Largest Rectangle in String (parentheses height) | — |
| H4 | Minimum Remove to Make Valid Parentheses | 1249 |

---

## P5: KMP — Pattern Matching

### Why KMP?
Naive: O(n × m). KMP: O(n + m).

### Intuition — How to Think
- **Naive matching wastes work.** After matching `ababa` and failing on the next character, it slides the pattern by one and re-compares characters it has **already seen**.
- **Key insight:** at the moment of a mismatch, you already know what the last few text characters are, because they're the pattern characters you just matched. So the question "where could the next match start?" depends only on the **pattern**, not the text.
- The answer is the **longest prefix of the pattern that is also a suffix** of what you matched, because that part is already lined up. Precompute it for every position: that's the `lps` array.
- So on a mismatch, **never move the text pointer back**. Just slide the pattern pointer to `lps[j−1]` and continue. The text is read once → O(n + m).
- **Also use LPS directly** for "longest prefix that is also a suffix" problems (Shortest Palindrome, repeated pattern). Often you build it on `pattern + '#' + text`.

### The LPS Array (failure function)
LPS = `Longest Proper Prefix which is also Suffix`.

For every index `i` in the pattern:
- look at `pattern[0..i]`
- find the longest prefix that is also a suffix
- store its length in `lps[i]`

Important:
- "proper prefix" means the whole string itself does **not** count
- LPS tells us how much of the pattern we can reuse after a mismatch

```
pattern = "ababc"
lps     = [0, 0, 1, 2, 0]

lps[i] = length of longest proper prefix of pattern[0..i]
         that is also a suffix.
```

Example breakdown:
```text
pattern = a b a b c
index      0 1 2 3 4

i = 0 -> "a"      -> no proper prefix/suffix -> 0
i = 1 -> "ab"     -> no match               -> 0
i = 2 -> "aba"    -> "a" is both prefix and suffix -> 1
i = 3 -> "abab"   -> "ab" is both prefix and suffix -> 2
i = 4 -> "ababc"  -> no match               -> 0
```

Why this helps:
- suppose we matched `pattern[0..j-1]`
- then a mismatch happens at `pattern[j]`
- instead of starting from scratch, we jump to `lps[j-1]`
- that means we keep the part that is still guaranteed to match

### Building LPS
```java
int[] buildLPS(String pattern) {
    int m = pattern.length();
    int[] lps = new int[m];
    int len = 0, i = 1;
    while (i < m) {
        if (pattern.charAt(i) == pattern.charAt(len)) {
            lps[i++] = ++len;
        } else if (len > 0) {
            len = lps[len - 1];   // fall back (don't reset i)
        } else {
            lps[i++] = 0;
        }
    }
    return lps;
}
```

How the builder works:
- `len` = current length of matched prefix
- `i` = index we are computing
- if `pattern[i] == pattern[len]`, we extend the match
- if not, we do not restart from `0` immediately
- instead, we fall back to `lps[len - 1]`

This fallback is the whole KMP trick.

Example build trace for `ababc`:
```text
pattern: a b a b c
index:   0 1 2 3 4
lps:     0 0 1 2 0

i=1, len=0: b != a -> lps[1]=0
i=2, len=0: a == a -> lps[2]=1, len=1
i=3, len=1: b == b -> lps[3]=2, len=2
i=4, len=2: c != a -> fallback len = lps[1] = 0
            c != a -> lps[4]=0
```

### KMP Search
```java
List<Integer> kmpSearch(String text, String pattern) {
    int[] lps = buildLPS(pattern);
    List<Integer> result = new ArrayList<>();
    int i = 0, j = 0;
    while (i < text.length()) {
        if (text.charAt(i) == pattern.charAt(j)) {
            i++; j++;
            if (j == pattern.length()) {
                result.add(i - j);
                j = lps[j - 1];
            }
        } else if (j > 0) {
            j = lps[j - 1];     // don't move i
        } else {
            i++;
        }
    }
    return result;
}
```

Search intuition:
- `i` walks through the text
- `j` walks through the pattern
- if characters match, move both forward
- if they mismatch and `j > 0`, use `lps[j - 1]` to move `j` back
- `i` does not move backward, so each text character is processed at most once

Mini example:
```text
text    = abxabcabcaby
pattern = abcaby
```
Suppose we matched `abca` and then got a mismatch.
Instead of comparing from pattern start again, KMP asks:
- what is the longest prefix of `abc a` that is also a suffix?
- answer comes from `lps`
- jump `j` to that shorter valid prefix and continue

That is why KMP avoids repeated comparisons.

### FAANG Use Cases for KMP
1. "Find all occurrences of pattern in text"
2. "Shortest palindrome" — reverse + KMP on s + '#' + reverse(s)
3. "Repeated substring pattern" — check if s is in (s+s)[1..2n-2]

### Repeated Substring Pattern (LC 459)

**Problem:** Given a string `s`, return `true` if it can be constructed by repeating some non-empty substring two or more times.

**Intuition:** If `s` is made of repeated blocks, shifting it by one block gives back the same string. Gluing `s + s` contains every possible shift of `s`. Cut off the first and last character so the two trivial copies (shift 0 and shift n) can't match. If `s` still appears somewhere inside, some non-trivial shift reproduces it, so it must be built from a repeated block.

**Approach (Concatenation trick):**
- Form `doubled = s + s` and search for `s` in `doubled[1 : 2n-1]` (strip the very first and very last character).
- Why it works: if `s = p` repeated `k ≥ 2` times, then `s + s` contains `s` starting at index `|p|` (a rotation of `p`-blocks). Conversely, finding `s` in the trimmed `doubled` implies a rotation by some `d < n` maps `s` to itself, which forces a period `d | n`.
- Stripping endpoints prevents the trivial match at index 0.
- Time: O(n²) with `String.contains` (uses naive search). Use **KMP** for O(n) — that's the FAANG-grade variant.

```java
// LC 459: Does s consist of a repeated substring?
boolean repeatedSubstringPattern(String s) {
    String doubled = s + s;
    // If s can be formed by repeating a substring,
    // then s must appear in doubled[1..2n-2]
    return (doubled.substring(1, doubled.length() - 1)).contains(s);
    // Use KMP for O(n) — above is O(n²) due to String.contains
}
```

### Questions

| # | Problem | LC# |
|---|---------|-----|
| M1 | Implement strStr() / Find needle in haystack | 28 |
| M2 | Repeated Substring Pattern | 459 |
| H1 | Shortest Palindrome | 214 |
| H2 | String Matching in Array | 1408 |

---

## FAANG Tricky String Questions

### 1. Longest Common Prefix (LC 14)

**Problem:** Given an array of strings, return their longest common prefix; return `""` if there is none.

**Intuition:** The common prefix can only get **shorter** as you add more strings. Start with the first string as your guess, and trim it until the next string starts with it. Repeat for every string. Whatever survives is common to all of them.

**Approach (Horizontal scan / shrink-to-fit):**
- Start with `prefix = strs[0]`. For each subsequent string, **shrink** the prefix from the right until `strs[i].startsWith(prefix)`.
- Early exit if `prefix` becomes empty — no common prefix possible.
- Time: O(S) where S = total characters across all strings. Space: O(1).
- Alternatives: vertical scan (compare char `j` across all strings, stop at first mismatch); divide-and-conquer; binary search on the prefix length (`O(S · log minLen)`).

```java
// Horizontal scan — shrink prefix until every string starts with it
String longestCommonPrefix(String[] strs) {
    if (strs.length == 0) return "";
    String first = strs[0];
    for (int i = 1; i < strs.length; i++) {
        while (!strs[i].startsWith(first)) {
            first = first.substring(0, first.length() - 1);
        }
    }
    return first;
}
```

### 2. String to Integer / atoi (LC 8) — Edge Cases

**Problem:** Convert a string to a 32-bit signed integer following these rules: skip leading whitespace; optional `+`/`-` sign; consume digits until a non-digit; clamp the result to `[Integer.MIN_VALUE, Integer.MAX_VALUE]`.

**Intuition:** There's no clever algorithm here. It tests whether you can turn rules into **ordered phases** without missing an edge case: spaces → sign → digits → stop. The one real idea is checking for overflow **before** it happens. `result * 10 + d` overflows exactly when `result > MAX/10`, or when `result == MAX/10` and `d > 7`.

**Approach (Single-pass state machine):**
- Walk left to right with an explicit phase: whitespace → sign → digits.
- Skip leading spaces only once (not interleaved).
- Read at most one `+`/`-`; remember the sign and advance.
- Accumulate digits: `result = result * 10 + digit`. **Before** the multiply/add, check for overflow:
  - If `result > MAX/10`, or `result == MAX/10 && digit > MAX%10` → clamp to `MAX_VALUE` (negative side: `MIN_VALUE`).
- Stop at the first non-digit.
- FAANG loves this because mishandling any one rule fails dozens of test cases (e.g., `"   -42"`, `"+-12"`, `"  0000001"`, `"-2147483649"`).

### 3. Count and Say (LC 38)

**Problem:** Define `countAndSay(1) = "1"`. For `n > 1`, `countAndSay(n)` is the **run-length encoding** of `countAndSay(n-1)`, where each run of identical digits is read as "count then digit" (e.g., `"1211" → "111221"` because it has *one* 1, *one* 2, *two* 1s). Return `countAndSay(n)`.

**Intuition:** Each step just **describes the previous string out loud** in groups: "one 2, two 1s" → `"1221"`. So it's run-length encoding applied `n − 1` times. Group consecutive equal characters with an inner pointer, and write out the count followed by the character.

**Approach (Iterative run-length encoding):**
- Start with `s = "1"`. Loop `n - 1` times.
- In each iteration, scan `s` and group consecutive identical characters; for each run, append `count` then the character to a `StringBuilder`.
- Two-pointer style: inner pointer `j` advances while `s[j]` matches the run's leading char.
- Time: O(n · L) where L is the length of the final string (grows roughly like the Conway constant ~ 1.303ⁿ). Space: O(L).

```java
String countAndSay(int n) {
    String s = "1";
    for (int i = 1; i < n; i++) {
        StringBuilder sb = new StringBuilder();
        int j = 0;
        while (j < s.length()) {
            char c = s.charAt(j);
            int count = 0;
            while (j < s.length() && s.charAt(j) == c) { j++; count++; }
            sb.append(count).append(c);
        }
        s = sb.toString();
    }
    return s;
}
```

### Complete FAANG String Question List

| Problem | Pattern | Difficulty | LC# |
|---------|---------|------------|-----|
| Valid Palindrome | Two Pointers | E | 125 |
| Longest Common Prefix | Greedy | E | 14 |
| Roman to Integer | HashMap | E | 13 |
| Longest Substring Without Repeating | Sliding Window | M | 3 |
| Longest Palindromic Substring | Expand Center | M | 5 |
| Group Anagrams | HashMap | M | 49 |
| Valid Anagram | Freq Array | E | 242 |
| String to Integer (atoi) | Simulation | M | 8 |
| Decode String | Stack | M | 394 |
| Permutation in String | Sliding Window | M | 567 |
| Find All Anagrams | Sliding Window | M | 438 |
| Longest Repeating Char Replacement | Sliding Window | M | 424 |
| Minimum Window Substring | Sliding Window | H | 76 |
| Basic Calculator | Stack | H | 224 |
| Shortest Palindrome | KMP | H | 214 |
| Wildcard Matching | DP | H | 44 |
| Regular Expression Matching | DP | H | 10 |
| Word Break | DP | M | 139 |

---

> Back to [Master Index](../DSA_MASTER_INDEX.md)
