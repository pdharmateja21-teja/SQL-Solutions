# 005. Not Boring Movies

## 📌 Problem Statement

Write a SQL query to report movies with an odd-numbered `id` and a description that is not `'boring'`.

Return the `id`, `movie`, `description`, and `rating` of the qualifying movies.

The result must be sorted by `rating` in descending order, meaning movies with higher ratings should appear first.

---

## 🖼️ Problem Screenshot


**Screenshot to be uploaded here:**

<img width="1887" height="836" alt="Screenshot 2026-12-11 165505" src="https://github.com/user-attachments/assets/da1915c9-caa7-4ac5-a4a1-54fd35f979f3" />



---

## 🧠 SQL Concepts Used

- `SELECT` – Retrieving specific columns.
- `FROM` – Specifying the source table.
- `WHERE` – Filtering records.
- `AND` – Applying multiple conditions.
- Modulo Operator (`%`) – Checking whether a number is odd or even.
- `!=` – Not equal comparison.
- `ORDER BY` – Sorting query results.
- `DESC` – Sorting in descending order.

---

## 💡 Approach

We need to retrieve movies that satisfy two conditions:

1. The movie's `id` must be an odd number.
2. The movie's `description` must not be `'boring'`.

After filtering the records, we need to sort the resulting movies based on their ratings in descending order.

To achieve this:

1. Select the required columns from the `Cinema` table.
2. Use the modulo operator (`%`) to identify odd IDs.
3. Use the `!=` operator to exclude movies with a boring description.
4. Combine both conditions using `AND`.
5. Apply `ORDER BY rating DESC` to arrange the results from highest to lowest rating.

---

## 💻 SQL Solution

```sql
SELECT
    id,
    movie,
    description,
    rating
FROM
    Cinema
WHERE
    id % 2 != 0
    AND description != 'boring'
ORDER BY
    rating DESC;
```

---

## 🔍 Detailed Explanation

### 1. SELECT

```sql
SELECT
    id,
    movie,
    description,
    rating
```

Specifies the columns that should be displayed in the final output.

- `id` – Unique movie identifier.
- `movie` – Movie name.
- `description` – Movie description.
- `rating` – Movie rating.

### 2. FROM Cinema

```sql
FROM Cinema
```

Specifies that the records must be retrieved from the `Cinema` table.

### 3. WHERE id % 2 != 0

```sql
WHERE id % 2 != 0
```

This condition identifies movies whose IDs are odd numbers.

The modulo operator (`%`) returns the remainder after division.

When a number is divided by 2:
- Odd numbers produce a remainder of `1`.
- Even numbers produce a remainder of `0`.

Therefore, `id % 2 != 0` selects only odd-numbered IDs.

**Example:**

| ID | ID % 2 | Condition | Result |
|---:|---:|---|---|
| 1 | 1 | 1 != 0 | ✅ Selected |
| 2 | 0 | 0 != 0 | ❌ Excluded |
| 3 | 1 | 1 != 0 | ✅ Selected |
| 4 | 0 | 0 != 0 | ❌ Excluded |
| 5 | 1 | 1 != 0 | ✅ Selected |

### 4. AND description != 'boring'

```sql
AND description != 'boring'
```

This condition excludes movies whose description is exactly `'boring'`.

The `!=` operator means **not equal to**.

For example:

| Description | Condition | Result |
|---|---|---|
| boring | boring != boring | ❌ Excluded |
| interesting | interesting != boring | ✅ Selected |
| exciting | exciting != boring | ✅ Selected |

The `AND` operator ensures that a movie must satisfy both the odd-ID condition and the description condition.

### 5. ORDER BY rating DESC

```sql
ORDER BY rating DESC;
```

This sorts the filtered movies according to their ratings.

- `ORDER BY` specifies the column used for sorting.
- `DESC` arranges the values in descending order.

For example:

| Movie | Rating |
|---|---:|
| Movie A | 9.5 |
| Movie B | 8.7 |
| Movie C | 7.9 |
| Movie D | 6.5 |

The highest-rated movie appears first.

---

## 📊 Example

Consider the following `Cinema` table:

| id | movie | description | rating |
|---:|---|---|---:|
| 1 | Movie A | interesting | 8.5 |
| 2 | Movie B | boring | 9.0 |
| 3 | Movie C | exciting | 9.2 |
| 4 | Movie D | interesting | 7.5 |
| 5 | Movie E | boring | 8.8 |
| 7 | Movie F | interesting | 9.5 |

### Step-by-Step Evaluation

| ID | Odd ID? | Not Boring? | Selected? |
|---:|:---:|:---:|:---:|
| 1 | ✅ | ✅ | ✅ |
| 2 | ❌ | ❌ | ❌ |
| 3 | ✅ | ✅ | ✅ |
| 4 | ❌ | ✅ | ❌ |
| 5 | ✅ | ❌ | ❌ |
| 7 | ✅ | ✅ | ✅ |

After filtering, the qualifying movies are sorted by rating in descending order.

### Expected Output

| id | movie | description | rating |
|---:|---|---|---:|
| 7 | Movie F | interesting | 9.5 |
| 3 | Movie C | exciting | 9.2 |
| 1 | Movie A | interesting | 8.5 |

---

## 🔄 Query Execution Flow

```text
          Cinema Table
                |
                ↓
       Check id % 2 != 0
                |
                ↓
       Check description
         != 'boring'
                |
                ↓
        Apply AND Operator
                |
                ↓
       Keep Matching Movies
                |
                ↓
       ORDER BY rating DESC
                |
                ↓
          Final Output
```

---

## ⚡ Important Observations

1. The modulo operator (`%`) helps identify odd and even numbers.
2. `id % 2 != 0` selects odd-numbered IDs.
3. `!=` excludes records matching a specified value.
4. `AND` requires both filtering conditions to be true.
5. `ORDER BY` sorts the resulting records.
6. `DESC` arranges ratings from highest to lowest.
7. Filtering and sorting are different operations: `WHERE` determines which rows are returned, while `ORDER BY` determines their sequence.

---

## ⏱️ Complexity Analysis

Let `n` represent the total number of records in the `Cinema` table.

- **Filtering Time:** `O(n)` for a full-table scan.
- **Sorting Time:** `O(k log k)` for `k` qualifying records.
- **Overall Time Complexity:** `O(n + k log k)` under the usual comparison-sort model.
- **Space Complexity:** Depends on the database execution plan and sorting implementation.

---

## 🎯 Key Takeaways

- Use `%` to check whether a number is odd or even.
- Use `!=` to exclude a particular value.
- Use `AND` when all conditions must be satisfied.
- Use `ORDER BY` to arrange query results.
- Use `DESC` for highest-to-lowest sorting.
- Apply filtering before considering the final sorted output.

---

## 🔗 Problem Source

**Platform:** LeetCode

**Problem:** [Not Boring Movies](https://leetcode.com/problems/not-boring-movies/)
