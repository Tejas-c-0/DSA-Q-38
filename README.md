# 📊 LeetCode 84 — Largest Rectangle in Histogram

<p align="center">

<img src="https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white">

<img src="https://img.shields.io/badge/Difficulty-Hard-red?style=for-the-badge">

<img src="https://img.shields.io/badge/Pattern-Monotonic%20Stack-success?style=for-the-badge">

<img src="https://img.shields.io/badge/Status-Solved-brightgreen?style=for-the-badge">

</p>

---

# 📖 Problem Statement

Given an array `heights` representing the height of histogram bars, find the **largest rectangular area** that can be formed.

Each bar has:

* Width = **1**
* Height = `heights[i]`

Return the maximum possible rectangle area.

---

# 🧠 Pattern Used

* Monotonic Stack
* Previous Smaller Element
* Next Smaller Element
* Stack
* Array

---

# 💡 Intuition

For every histogram bar, consider it as the **minimum height** of a rectangle.

Then determine:

* How far it can extend to the **left**
* How far it can extend to the **right**

The rectangle stops expanding when a **smaller bar** is encountered.

Finally,

```text
Area = Height × Width
```

The maximum area among all bars is the answer.

---

# 🏗️ Visual Example

Input

```text
heights = [2,1,5,6,2,3]
```

Histogram

```text
Height

6 |         █
5 |       █ █
4 |       █ █
3 |       █ █   █
2 | █     █ █ █ █
1 | █ █   █ █ █ █
  +----------------
    2 1 5 6 2 3
```

The largest rectangle is formed using bars:

```text
5   6
```

Rectangle

```text
████████
████████
████████
████████
████████
```

Height

```text
5
```

Width

```text
2
```

Area

```text
10
```

---

# ⚙️ Algorithm

```text
Create an empty stack

Append 0 to heights

For every index

    While current height is smaller
    than the height at stack top

        Pop the index

        Calculate rectangle height

        Calculate width

        Update maximum area

    Push current index

Return maximum area
```

---

# 💻 Python Solution

```python
class Solution(object):
    def largestRectangleArea(self, heights):
        stack = []
        max_area = 0

        heights.append(0)

        for i in range(len(heights)):

            while stack and heights[stack[-1]] > heights[i]:

                height = heights[stack.pop()]

                if stack:
                    width = i - stack[-1] - 1
                else:
                    width = i

                area = height * width

                max_area = max(max_area, area)

            stack.append(i)

        return max_area
```

---

# 🔍 Dry Run

Input

```python
heights = [2,1,5,6,2,3]
```

After appending `0`

```python
[2,1,5,6,2,3,0]
```

Processing

| Current Height | Action             | Max Area |
| -------------: | ------------------ | -------: |
|              2 | Push               |        0 |
|              1 | Pop 2              |        2 |
|              5 | Push               |        2 |
|              6 | Push               |        2 |
|              2 | Pop 6, Pop 5       |       10 |
|              3 | Push               |       10 |
|              0 | Pop remaining bars |       10 |

Final Answer

```text
10
```

---

# 📊 Complexity Analysis

| Operation    | Complexity |
| ------------ | ---------: |
| Traversal    |       O(n) |
| Push         |       O(1) |
| Pop          |       O(1) |
| Overall Time |   **O(n)** |
| Space        |   **O(n)** |

---

# 🎯 Key Learning

* ✅ Learned the **Monotonic Increasing Stack** pattern.
* ✅ Understood why indices are stored instead of heights.
* ✅ Learned how Previous Smaller and Next Smaller boundaries determine the rectangle width.
* ✅ Used a sentinel value (`0`) to process all remaining bars.
* ✅ Solved a classic Hard interview problem in linear time.

---

# 🔗 Related Problems

* Valid Parentheses
* Min Stack
* Evaluate Reverse Polish Notation
* Daily Temperatures
* Car Fleet
* Sum of Subarray Minimums
* Maximal Rectangle
* Trapping Rain Water

---

# ⭐ Conclusion

Largest Rectangle in Histogram is one of the most important **Monotonic Stack** interview problems. The key insight is to treat every bar as the limiting height of a rectangle, efficiently determine its maximum width using stack operations, and update the largest area in **O(n)** time.

Mastering this problem builds a strong foundation for many advanced Stack and Array interview questions.
