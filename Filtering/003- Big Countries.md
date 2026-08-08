# 003. Big Countries

## 📌 Problem Statement

Write a SQL query to find the countries that are considered **big**.

A country is considered big if it satisfies **at least one** of the following conditions:

* Its area is at least `3,000,000` square km.
* Its population is at least `25,000,000`.

Return the country's `name`, `population`, and `area`.

---

## 🧠 SQL Concepts Used

* `SELECT`
* `FROM`
* `WHERE`
* Comparison Operators
* `>=`
* `OR`
* Filtering rows using multiple conditions

---

## 💡 Approach

We need to retrieve three columns from the `World` table:

* `name`
* `population`
* `area`

A country should be included if **either** its area is at least `3,000,000` or its population is at least `25,000,000`.

Since either condition is sufficient, we use the `OR` operator.

---

## 💻 SQL Solution

```sql
SELECT
    name,
    population,
    area
FROM
    World
WHERE
    area >= 3000000
    OR population >= 25000000;
```

---

## 🔍 Detailed Explanation

### 1. `SELECT`

```sql
SELECT
    name,
    population,
    area
```

This specifies the columns that should appear in the final result.

We need:

* `name` → Country name
* `population` → Number of people
* `area` → Country's area

---

### 2. `FROM World`

```sql
FROM World
```

The required information is stored in the `World` table, so we use `FROM World`.

---

### 3. `WHERE area >= 3000000`

```sql
area >= 3000000
```

This condition checks whether the country's area is at least `3,000,000` square kilometers.

The `>=` operator means **greater than or equal to**.

Therefore:

```text
3,000,000  → ✅
4,000,000  → ✅
5,000,000  → ✅
2,999,999  → ❌
```

---

### 4. `OR population >= 25000000`

```sql
OR population >= 25000000
```

This checks whether the country's population is at least `25,000,000`.

Because we use `OR`, a country does **not** need to satisfy both conditions.

It only needs to satisfy **one** of them.

---

## 🔄 Understanding `OR`

The complete condition is:

```sql
area >= 3000000
OR population >= 25000000
```

This means:

| Area ≥ 3M | Population ≥ 25M | Selected? |
| :-------: | :--------------: | :-------: |
|     ✅     |         ✅        |     ✅     |
|     ✅     |         ❌        |     ✅     |
|     ❌     |         ✅        |     ✅     |
|     ❌     |         ❌        |     ❌     |

The only situation where a country is excluded is when **both conditions are false**.

---

## 📊 Example

Suppose the `World` table contains:

| name      | population |      area |
| --------- | ---------: | --------: |
| Country A | 30,000,000 | 2,000,000 |
| Country B | 20,000,000 | 4,000,000 |
| Country C | 10,000,000 | 1,000,000 |
| Country D | 50,000,000 | 5,000,000 |

The query evaluates each country.

### Country A

```text
Area = 2,000,000
Population = 30,000,000
```

Area condition → ❌
Population condition → ✅

**Selected.**

---

### Country B

```text
Area = 4,000,000
Population = 20,000,000
```

Area condition → ✅
Population condition → ❌

**Selected.**

---

### Country C

```text
Area = 1,000,000
Population = 10,000,000
```

Area condition → ❌
Population condition → ❌

**Not selected.**

---

### Country D

```text
Area = 5,000,000
Population = 50,000,000
```

Area condition → ✅
Population condition → ✅

**Selected.**

---

### Output

| name      | population |      area |
| --------- | ---------: | --------: |
| Country A | 30,000,000 | 2,000,000 |
| Country B | 20,000,000 | 4,000,000 |
| Country D | 50,000,000 | 5,000,000 |

---

## 🔄 Query Flow

```text
World Table
     ↓
Check Area
     ↓
Is area >= 3,000,000?
     │
     ├── YES ──→ Select Country
     │
     └── NO
          ↓
   Check Population
          ↓
Is population >= 25,000,000?
          │
          ├── YES ──→ Select Country
          │
          └── NO ──→ Exclude Country
```

---

## ⚡ Key Takeaways

* `WHERE` is used to filter rows.
* `>=` means greater than or equal to.
* `OR` means at least one condition must be true.
* A country qualifies if its **area OR population** meets the required threshold.
* The country does not need to satisfy both conditions.

---

## ⏱️ Complexity

Without relevant indexes, the database may need to examine every row in the `World` table.

* **Time Complexity:** `O(n)`
* **Space Complexity:** `O(k)` for the returned result set

where `n` is the number of countries and `k` is the number of qualifying countries.

---

## 🔗 Problem Source

**Platform:** LeetCode

**Problem:** [Big Countries](https://leetcode.com/problems/big-countries/)
