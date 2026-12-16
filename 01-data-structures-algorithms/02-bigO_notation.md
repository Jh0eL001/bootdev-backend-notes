# Data Structures & Algorithms Summary
*Boot.dev — Lessons of Today*

## Quick Reference: Big O Complexities

| Big O | Name | Growth Rate | Example |
| :--- | :--- | :--- | :--- |
| `O(1)` | Constant Time | No growth regardless of input size | Dictionary lookup by key |
| `O(log n)` | Logarithmic Time | Grows by 1 step each time input doubles | Binary Search |
| `O(n)` | Linear Time | Grows at the same rate as input size | Finding max in a list |
| `O(nm)` | Multilinear (2 inputs) | Grows proportionally to `n * m` | Nested loops over two distinct datasets |
| `O(n^2)` | Quadratic Time | Grows rapidly (input squared) | Nested loops over the same dataset |

---

## Lesson 1: `O(n)` — Linear Time

- `O(n)` is very common: when the number of steps in an algorithm grows at the same rate as its input size, it is classified as `O(n)`.

### Assignment: `find_max`
Complete the `find_max` function. It should take a list of numbers and return the largest value in the list.

```python
def find_minimum(nums: list[int]) -> float | None:
    minimum = float("inf")
    if not nums:
        return None
    else:
        for num in nums:
            if num < minimum:
                minimum = num
        return minimum
```

---

## Lesson 2: `O(n^2)` — Quadratic Time

- `O(n^2)` grows in complexity much more rapidly. That said, for small and medium input sizes, these algorithms can still be very useful.

### Assignment: `does_name_exist`
Complete the `does_name_exist` function.

```python
def does_name_exist(
    first_names: list[str], last_names: list[str], full_name: str
) -> bool:
    for first_name in first_names:
        for last_name in last_names:
            if f"{first_name} {last_name}" == full_name:
                return True
    return False
```

---

## Lesson 3: `O(nm)` — Two Separate Inputs

`O(nm)` is very similar to `O(n^2)`, but instead of a single input that we care about, there are two. If `n` and `m` increase at the same rate, then `O(nm)` is effectively the same as `O(n^2)`. However, if `n` or `m` increases faster or slower, then it's useful to track their complexity separately.

### Code: `get_avg_brand_followers`

```python
def get_avg_brand_followers(all_handles: list[list[str]], brand_name: str) -> float:
    loyal_followers = 0
    for handles in all_handles:
        for handle in handles:
            if brand_name in handle:
                loyal_followers += 1
    return loyal_followers / len(all_handles)
```

### Constants Don't Matter

Big-O notation only describes the theoretical growth rate of algorithms. It doesn't deal with the actual time an algorithm takes to run on a given machine. As such, when doing Big O analysis, we don't let ourselves get bogged down in details.

> **Question:** Why don't we care about constants?
> **Answer:** Because Big O measures the *long-term growth category* as the input scales toward infinity, not exact speed in seconds. For example, `O(2n)` or `O(100n)` still grows linearly (`O(n)`), and will eventually always outperform a slower growth category like `O(n^2)` once the dataset gets large enough.

---

## Lesson 4: `O(1)` — Constant Time

`O(1)` means that no matter the size of the input, there is no growth in the runtime of the algorithm. This is also referred to as a **"constant time"** algorithm.

In Python, a dictionary (`dict`) offers the ability to look items up by key, which is an operation that is independent of the size of the dictionary.

### Assignment: `find_last_name`
Write the function so that it runs quickly! It should be `O(1)`.

```python
def find_last_name(names_dict: dict[str, str], first_name: str) -> str | None:
    try:
        return names_dict[first_name]
    except KeyError:
        return None
```

> **Notes & Review:**
> - `KeyError` occurs when we try to access a key that does not exist.
> - Review `try / except` syntax, code & edge cases.

---

## Lesson 5: `O(log n)` — Logarithmic Time

`O(log(n))` algorithms are only slightly slower than `O(1)`, but much faster than `O(n)`. They do grow according to the input size, `n`, but only according to the logarithm of the input.

### Assignment 1: Binary Search
Implement Binary Search.

```python
def binary_search(target: int, arr: list[int]) -> bool:
    low = 0
    high = len(arr) - 1
    while low <= high:
        median = (low + high) // 2  # TU ERROR ESTUVO EN NO PONER LOS PARENTESIS POR ESO TENIAS UN INFINITE LOOP LOL
        if arr[median] == target:
            return True
        elif arr[median] > target:
            high = median - 1
        else:
            low = median + 1
    return False
```

### Assignment 2: `count_names`
Complete the `count_names` function. It should iterate over all the names in the nested `list_of_lists` and count all the instances of `target_name`, then return the count.

```python
def count_names(list_of_lists: list[list[str]], target_name: str) -> int:
    count = 0
    for list in list_of_lists:
        for item in list:
            if target_name == item:
                count += 1
    return count
```
