# 002. Find Customer Referee

## 📌 Problem Statement

Write a SQL query to find the names of customers whose `referee_id` is either `NULL` or is **not equal to `2`**.

Return the `name` of all such customers.

---

## 🧠 SQL Concepts Used

* `SELECT`
* `FROM`
* `WHERE`
* `IS NULL`
* `!=`
* `OR`
* Handling `NULL` values
* Filtering rows using multiple conditions

---

## 💡 Approach

We need to find customers who satisfy at least one of the following conditions:

1. Their `referee_id` is `NULL`.
2. Their `referee_id` is not equal to `2`.

Since either condition is sufficient, we use the `OR` operator.

The important point is that `NULL` cannot be compared using `=` or `!=`. SQL requires the `IS NULL` operator to check whether a value is `NULL`.

---

## 💻 SQL Solution

```sql
SELECT
    name
FROM
    Customer
WHERE
    referee_id IS NULL
    OR referee_id != 2;
```

---

## 🔍 Detailed Explanation

### 1. `SELECT name`

```sql
SELECT name
```

We only need the customer's name in the final result, so we select the `name` column.

---

### 2. `FROM Customer`

```sql
FROM Customer
```

This specifies that the data should be retrieved from the `Customer` table.

---

### 3. `WHERE referee_id IS NULL`

```sql
WHERE referee_id IS NULL
```

This condition selects customers who do not have a referee.

For example:

```text
referee_id = NULL
```

matches this condition.

It is important to remember that we cannot write:

```sql
referee_id = NULL
```

or:

```sql
referee_id != NULL
```

because `NULL` represents an unknown or missing value in SQL.

The correct way to check for `NULL` is:

```sql
IS NULL
```

---

### 4. `OR referee_id != 2`

```sql
OR referee_id != 2
```

This condition selects customers whose referee is someone other than customer `2`.

For example:

```text
referee_id = 1 → Selected
referee_id = 3 → Selected
referee_id = 5 → Selected
```

But:

```text
referee_id = 2 → Not Selected
```

---

## 🔄 Why Do We Use `OR`?

The problem requires customers who satisfy **either** condition.

```text
referee_id IS NULL
        OR
referee_id != 2
```

Therefore:

| `referee_id` | `IS NULL` |  `!= 2` | Selected? |
| -----------: | :-------: | :-----: | :-------: |
|       `NULL` |     ✅     | Unknown |     ✅     |
|          `1` |     ❌     |    ✅    |     ✅     |
|          `2` |     ❌     |    ❌    |     ❌     |
|          `3` |     ❌     |    ✅    |     ✅     |

Notice that the `NULL` row is selected because the first condition is true.

---

## 📊 Example

Suppose the `Customer` table contains:

| id | name | referee_id |
| -: | ---- | ---------: |
|  1 | Will |       NULL |
|  2 | Jane |       NULL |
|  3 | Alex |          2 |
|  4 | Bill |       NULL |
|  5 | Zack |          1 |
|  6 | Mark |          3 |

The query checks each customer's `referee_id`.

### Step-by-Step

**Will**

```text
referee_id = NULL
```

`IS NULL` → ✅

Selected.

---

**Jane**

```text
referee_id = NULL
```

`IS NULL` → ✅

Selected.

---

**Alex**

```text
referee_id = 2
```

`referee_id != 2` → ❌

Not selected.

---

**Bill**

```text
referee_id = NULL
```

`IS NULL` → ✅

Selected.

---

**Zack**

```text
referee_id = 1
```

`1 != 2` → ✅

Selected.

---

**Mark**

```text
referee_id = 3
```

`3 != 2` → ✅

Selected.

---

### Output

| name |
| ---- |
| Will |
| Jane |
| Bill |
| Zack |
| Mark |

---

## 🧩 Important SQL Concept: `NULL`

One of the most important concepts demonstrated by this problem is handling `NULL`.

`NULL` does not mean:

```text
0
```

or:

```text
''
```

or:

```text
False
```

It represents a missing or unknown value.

Therefore, use:

```sql
IS NULL
```

to check for `NULL`.

And:

```sql
IS NOT NULL
```

to check that a value exists.

### Correct

```sql
referee_id IS NULL
```

### Incorrect

```sql
referee_id = NULL
```

---

## 🔄 Query Flow

```text
Customer Table
      ↓
Check referee_id
      ↓
Is referee_id NULL?
      ↓
        YES ───────→ Select Customer
         │
         NO
         ↓
Is referee_id != 2?
      ↓
      YES ───────→ Select Customer
         │
         NO
         ↓
    Exclude Customer
      ↓
Return name
```

---

## ⚡ Key Takeaways

* Use `WHERE` to filter rows.
* Use `OR` when at least one condition should be true.
* Use `IS NULL` to check for missing values.
* Use `IS NOT NULL` to check for non-null values.
* Do not compare `NULL` using `=` or `!=`.
* `referee_id = 2` is excluded.
* `referee_id = NULL` and all other non-2 referee IDs are included.

---

## ⏱️ Complexity

Assuming no relevant indexes are available, the database may need to examine each customer.

* **Time Complexity:** `O(n)`
* **Space Complexity:** `O(k)` for the returned result set

where `n` is the number of customers and `k` is the number of customers satisfying the conditions.

---

## 🔗 Problem Source

**Platform:** LeetCode

**Problem:** [Find Customer Referee](https://leetcode.com/problems/find-customer-referee/)
