# Binary Search: The Art of Eliminating Half

> **Goal:** Learn how to efficiently find answers by repeatedly discarding half of the search space.

Binary Search problems are about **using order and monotonicity** to reduce a large problem into a very small one in logarithmic time.

---

## 1. Core Idea
**"Cut the search space in half."**

Binary Search is a technique where you repeatedly divide the search space and decide which half can be safely discarded.

### Theory: Monotonic Decision Space
Binary Search works on the idea that the answer lies in a **monotonic space**.

* **Search Space:** Indices, values, or answers
* **Mid Point:** The probe to make a decision
* **Monotonic Property:**
  * `false false false true true true`
  * or `true true true false false false`
* **Decision:** Based on `mid`, discard one half

* **Logarithmic Time:** O(log N)
* **Deterministic Elimination:** Half the space removed each step
* **The Goal:** Shrink uncertainty quickly.

---

## 2. Why Binary Search Matters
Binary Search is one of the **most powerful and misunderstood techniques** because:

1. **Massive Performance Gains**
   - O(N) → O(log N)
2. **Used Beyond Arrays**
   - Answer-based binary search
   - Optimization problems
3. **Core Interview Skill**
   - Expected knowledge in most technical interviews
4. **Foundation for Advanced Topics**
   - Lower bound, upper bound, search on answer

> **Note:** Appears everywhere: **LeetCode**, **Codeforces**, **System Design**, and interviews.

---

## 3. When to Use Binary Search
How do you recognize a binary search problem?

### The "Checklist"
*   [ ] The data is **sorted** OR can be made monotonic
*   [ ] You can answer a **yes/no** question for a given guess
*   [ ] Brute force would be too slow
*   [ ] The answer space is bounded

### Key Phrases to Watch For
If the problem says:
*   *"Find the minimum such that..."*
*   *"Maximum possible value..."*
*   *"First / last occurrence..."*
*   *"Optimize the answer..."*

…it almost always hints at **Binary Search**.

---

## 4. Typical Elements in Binary Search Problems

### A. Search Space Definition
Binary Search does not always search an array.
*   **Examples:**
    * Index range `[0, n - 1]`
    * Value range `[1, 10^9]`
    * Answer space `[low, high]`

---

### B. Mid Calculation
Always compute mid safely.
```cpp
mid = low + (high - low) / 2;
```

### C. Decision Function
The heart of binary search.

*   **Given mid, decide:**

    *   *"Is it valid?"*
    *   *"Too small?"*
    *   *"Too large?"*
This function must be monotonic.

### D. Boundary Updates
Based on the decision:
```cpp
if (valid(mid)) high = mid;
else low = mid + 1;
```

## 5. Common Pitfalls to Avoid
* **Wrong Mid Formula**
    * (low + high) / 2 can overflow
* **Infinite Loops**
    * Incorrect boundary updates

* **Confusing Lower vs Upper Bound**
    * Be clear whether you want first true or last false
* **Binary Searching Without Monotonicity**
    * Binary search fails without a monotonic property

## 6. Example Structures
### A. Classic Binary Search (Find Element)
```cpp
int low = 0, high = n - 1;
while (low <= high) {
    int mid = low + (high - low) / 2;
    if (arr[mid] == target) return mid;
    else if (arr[mid] < target) low = mid + 1;
    else high = mid - 1;
}
return -1;
```

### B. Binary Search on Answer (Minimum Valid)
```cpp
int low = 1, high = 1e9;
while (low < high) {
    int mid = low + (high - low) / 2;
    if (isValid(mid)) high = mid;
    else low = mid + 1;
}
return low;
```
