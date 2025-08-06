# 🧮 Problem: Count Number of Digits in an Integer (Python)

> Given an integer `n`, count the number of digits it has.  
> Example:  
> Input: `n = 12345` → Output: `5`

---

## ✅ Approaches

### 🔹 1. Using While Loop (Math-Based)

🧠 **Approach Explanation:**  
Keep dividing the number by 10 until it becomes 0. Each division removes one digit, so count how many times we do it.

💻 **Code:**
```python
def count_digits_math(n):
    n = abs(n)  # handle negative numbers
    if n == 0:
        return 1  # special case
    count = 0
    while n > 0:
        n //= 10
        count += 1
    return count
```

📌 **Points to Remember:**
- Works even for very large numbers.
- Handles `0` and negative numbers correctly.

⏱ **Time Complexity:** O(log₁₀(n))  
🧠 **Space Complexity:** O(1)

---

### 🔹 2. Using String Conversion

🧠 **Approach Explanation:**  
Convert the number to string, and count the number of characters (excluding minus sign).

💻 **Code:**
```python
def count_digits_string(n):
    return len(str(abs(n)))
```

📌 **Points to Remember:**
- Fast and one-liner.
- Best for scripting and quick calculations.
- Ignores negative sign using `abs()`.

⏱ **Time Complexity:** O(1) [or O(log₁₀(n)) internally]  
🧠 **Space Complexity:** O(log₁₀(n)) (for storing string)

---

### 🔹 3. Using Recursion

🧠 **Approach Explanation:**  
Recursively divide the number by 10 and add 1 at each level.

💻 **Code:**
```python
def count_digits_rec(n):
    n = abs(n)
    if n < 10:
        return 1
    return 1 + count_digits_rec(n // 10)
```

📌 **Points to Remember:**
- Elegant but not memory-efficient.
- Can cause stack overflow for very large numbers.

⏱ **Time Complexity:** O(log₁₀(n))  
🧠 **Space Complexity:** O(log₁₀(n)) (call stack)

---

### 🔹 4. Using Logarithmic Formula (Math Library)

🧠 **Approach Explanation:**  
Use `math.log10(n) + 1` to get digit count. Round down using `int()`.

💻 **Code:**
```python
import math

def count_digits_log(n):
    n = abs(n)
    if n == 0:
        return 1
    return int(math.log10(n)) + 1
```

📌 **Points to Remember:**
- Efficient and fast.
- Avoids loops.
- Needs to handle 0 separately (log10(0) is undefined).

⏱ **Time Complexity:** O(1)  
🧠 **Space Complexity:** O(1)

---

## 📊 Final Summary Table

| Method                 | Time Complexity | Space Complexity | Pros                                | Cons                            | Best Use Case                            |
|------------------------|------------------|-------------------|-------------------------------------|----------------------------------|------------------------------------------|
| While Loop             | O(log₁₀(n))      | O(1)              | Simple, no extra imports            | Slightly verbose                 | Teaching beginners, no library use       |
| String Conversion      | O(1)             | O(log₁₀(n))       | Short, Pythonic                     | Converts to string (not numeric) | Quick scripts, one-liners                |
| Recursion              | O(log₁₀(n))      | O(log₁₀(n))       | Elegant and expressive              | Risk of recursion depth overflow | Academic exercises, recursion practice   |
| Math Log Formula       | O(1)             | O(1)              | Fastest, no loop                    | Fails for n=0 without check      | High-performance, mathematical problems  |

---

## ✅ Additional Tips

- Always **handle `0`** as a special case since `log10(0)` is undefined.
- Use `abs()` to ignore sign for negative numbers.
- For very **large inputs**, prefer loop or logarithmic methods over recursion.
- When working with **BigIntegers**, string-based methods work consistently in Python since it handles big integers natively.