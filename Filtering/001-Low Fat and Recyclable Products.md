# 001. Low Fat and Recyclable Products

## 📌 Problem Statement

Write a SQL query to find the `product_id` of products that are both **low fat** and **recyclable**.

A product is considered suitable only when:

* `low_fats` is `'Y'`
* `recyclable` is `'Y'`

Return the `product_id` of all such products.

---

## 🧠 SQL Concepts Used

* `SELECT`
* `FROM`
* `WHERE`
* `AND`
* Filtering rows based on multiple conditions

---

## 💡 Approach

We need to retrieve the `product_id` from the `Products` table.

Since both conditions must be satisfied at the same time, we use the `AND` operator:

1. Check whether `low_fats = 'Y'`.
2. Check whether `recyclable = 'Y'`.
3. Return only the products for which **both conditions are true**.

---

## 💻 SQL Solution

```sql
SELECT
    product_id
FROM
    Products
WHERE
    low_fats = 'Y'
    AND recyclable = 'Y';
```

---

## 🔍 Detailed Explanation

### 1. `SELECT product_id`

```sql
SELECT product_id
```

This specifies that we only want the `product_id` column in the result.

---

### 2. `FROM Products`

```sql
FROM Products
```

This tells SQL to retrieve the required data from the `Products` table.

---

### 3. `WHERE low_fats = 'Y'`

```sql
WHERE low_fats = 'Y'
```

This filters the table and keeps only products where the `low_fats` column contains `'Y'`.

So, products with:

```text
low_fats = 'N'
```

are excluded.

---

### 4. `AND recyclable = 'Y'`

```sql
AND recyclable = 'Y'
```

The `AND` operator requires this second condition to also be true.

Therefore, a product is selected only when:

```text
low_fats = 'Y'
AND
recyclable = 'Y'
```

---

## 📊 Example

Suppose the `Products` table contains:

| product_id | low_fats | recyclable |
| ---------: | :------: | :--------: |
|          1 |     Y    |      Y     |
|          2 |     Y    |      N     |
|          3 |     N    |      Y     |
|          4 |     Y    |      Y     |

The query checks both conditions for every row.

| product_id | Low Fat? | Recyclable? | Selected? |
| ---------: | :------: | :---------: | :-------: |
|          1 |     ✅    |      ✅      |     ✅     |
|          2 |     ✅    |      ❌      |     ❌     |
|          3 |     ❌    |      ✅      |     ❌     |
|          4 |     ✅    |      ✅      |     ✅     |

### Output

| product_id |
| ---------: |
|          1 |
|          4 |

---

## 🔄 Query Flow

The SQL query can be understood as:

```text
Products Table
      ↓
Check low_fats = 'Y'
      ↓
Check recyclable = 'Y'
      ↓
Keep rows satisfying BOTH conditions
      ↓
Return product_id
```

---

## ⚡ Key Point

The important concept in this problem is the **`AND` operator**.

`AND` returns a row only when **all specified conditions are true**.

```text
Condition 1 AND Condition 2

TRUE  AND TRUE  → TRUE
TRUE  AND FALSE → FALSE
FALSE AND TRUE  → FALSE
FALSE AND FALSE → FALSE
```

Therefore, the query returns only products that are **both low fat and recyclable**.

---

## ⏱️ Complexity

The query filters the `Products` table based on two conditions.

* **Time Complexity:** `O(n)` in the basic case, where `n` is the number of products.
* **Space Complexity:** `O(k)` for the result set, where `k` is the number of matching products.

Database indexes on the filtering columns can improve performance for larger datasets.

---

## 🎯 Key Takeaways

* `SELECT` specifies the columns to return.
* `FROM` specifies the table to query.
* `WHERE` filters rows.
* `AND` requires multiple conditions to be true.
* Only products satisfying **both** conditions are returned.

---

## 🔗 Problem Source

**Platform:** LeetCode

**Problem:** [Low Fat and Recyclable Products](https://leetcode.com/problems/recyclable-and-low-fat-products/)

