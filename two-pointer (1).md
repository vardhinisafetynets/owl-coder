# Two Pointer: The Art of Coordinated Movement

> **Goal:** Learn how to solve problems efficiently by using two indices that move in a controlled and purposeful manner.

Two Pointer problems are about **making progress from both ends (or from different speeds)** instead of restarting scans or using nested loops.

---

## 1. Core Idea
**"Move with intent."**

Two Pointer is a technique where you use **two indices** that traverse the data structure based on problem-specific rules.

### Theory: Pointer State & Movement
Two Pointer works by maintaining **positions** and moving them strategically.

* **Pointers:** `i` and `j`
* **Movement:** Each pointer moves only when a rule is satisfied
* **Direction:**
  * Same direction (slow–fast)
  * Opposite direction (left–right)
* **Invariant:** A condition that must remain true while pointers move

* **No Nested Loops:** Typically O(N)
* **Deterministic Movement:** Pointers never move backward unnecessarily
* **The Goal:** Reduce search space step by step.

---

## 2. Why Two Pointer Matters
Two Pointer is a **core problem-solving technique** because:

1. **Drastically Improves Performance**
   - Converts O(N²) → O(N)
2. **Extremely Intuitive Once Mastered**
   - Logic follows human reasoning
3. **Foundation for Other Techniques**
   - Sliding Window is a specialized Two Pointer
4. **Very Interview-Friendly**
   - Clean, readable, and efficient solutions

> **Note:** Common in **LeetCode**, **Codeforces**, and interviews.

---

## 3. When to Use Two Pointer
How do you recognize a two pointer problem?

### The "Checklist"
*   [ ] The data is **sorted** or can be sorted
*   [ ] You are searching for **pairs or ranges**
*   [ ] You need to compare elements from **two positions**
*   [ ] Brute force would require checking all pairs

### Key Phrases to Watch For
If the problem says:
*   *"Find two numbers such that..."*
*   *"Check if a pair exists..."*
*   *"Remove duplicates in-place..."*
*   *"Compare from both ends..."*

…it almost always hints at **Two Pointer**.

---

## 4. Typical Elements in Two Pointer Problems

### A. Pointer Initialization
Where pointers start depends on the problem.
*   **Opposite Ends:**
    ```
    i = 0, j = n - 1
    ```
*   **Same Direction (Fast–Slow):**
    ```
    slow = 0, fast = 0
    ```

---

### B. Comparison Logic
The condition that determines pointer movement.
*   Examples:
    * Sum too large → move right pointer left
    * Duplicate found → move fast pointer
    * Valid pair → move both

---

### C. Pointer Movement Rules
Pointers must always move **closer to termination**.
```cpp
if (condition) i++;
else j--;
```

### D. Termination Condition
Most problems end when:
```cpp
i >= j
or
fast == n
```

## 5. Common Pitfalls to Avoid
Two Pointer is a **core problem-solving technique** because:

1. **Moving the Wrong Pointer**
   - Always reason why a pointer moves
2. **Breaking the Invariant**
   - Ensure sorted property or condition remains valid
3. **Infinite Loops**
   - At least one pointer must move every iteration
4. **Using Two Pointer Without Sorting**
   - Many problems require sorting first

## 6. Example Structures

### A. Opposite Direction (Pair Sum in Sorted Array)
```cpp
int i = 0, j = n - 1;
while (i < j) {
    int sum = arr[i] + arr[j];
    if (sum == target) return true;
    else if (sum < target) i++;
    else j--;
}
return false;
```

### B. Same Direction (Remove Duplicates In-Place)
```cpp
int slow = 0;
for (int fast = 1; fast < n; fast++) {
    if (arr[fast] != arr[slow]) {
        slow++;
        arr[slow] = arr[fast];
    }
}
```
