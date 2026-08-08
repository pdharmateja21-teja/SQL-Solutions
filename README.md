# SQL-Solutions
A curated collection of SQL solutions with detailed explanations and query optimization insights. ✅
# SQL Solutions

A structured collection of SQL problems and solutions covering fundamental to advanced SQL concepts. Each problem is solved using clean and efficient queries, accompanied by detailed explanations to understand the logic, approach, and SQL concepts involved.

This repository is built for **learning, practice, problem solving, and SQL interview preparation**.

---

## 📌 About This Repository

This repository contains my SQL problem-solving journey, with solutions organized in a clear and systematic manner.

The primary goal is not just to provide the final query, but to understand **how and why the query works**.

Each solution focuses on:

* Understanding the problem statement
* Identifying the required SQL concepts
* Developing the query step by step
* Writing clean and readable SQL
* Understanding the output
* Analyzing the approach
* Improving query efficiency where applicable

---

## 🎯 Objectives

The main objectives of this repository are:

* Build a strong foundation in SQL
* Improve database query-solving skills
* Practice SQL problems consistently
* Understand SQL concepts through practical problems
* Develop efficient and optimized queries
* Prepare for SQL-based coding interviews
* Maintain a structured collection of solved problems
* Track progress from basic to advanced SQL

---

## 📚 Topics Covered

The repository will gradually cover SQL concepts from beginner to advanced levels.

### 1. SQL Fundamentals

* SQL Syntax
* Database Basics
* Tables
* Rows and Columns
* `SELECT`
* `WHERE`
* `DISTINCT`
* `ORDER BY`
* `LIMIT`
* Aliases

### 2. Filtering and Conditions

* Comparison Operators
* Logical Operators
* `AND`
* `OR`
* `NOT`
* `IN`
* `BETWEEN`
* `LIKE`
* Pattern Matching
* `IS NULL`
* `IS NOT NULL`

### 3. SQL Functions

* Aggregate Functions
* String Functions
* Numeric Functions
* Date and Time Functions
* Conversion Functions
* Conditional Functions

Common functions include:

* `COUNT()`
* `SUM()`
* `AVG()`
* `MIN()`
* `MAX()`
* `CONCAT()`
* `UPPER()`
* `LOWER()`
* `ROUND()`
* `COALESCE()`
* `CASE`

### 4. Grouping and Aggregation

* `GROUP BY`
* `HAVING`
* Aggregate Queries
* Grouped Calculations
* Filtering Aggregated Results

### 5. Joins

* `INNER JOIN`
* `LEFT JOIN`
* `RIGHT JOIN`
* `FULL OUTER JOIN`
* `CROSS JOIN`
* Self Join
* Multiple Table Joins

### 6. Subqueries

* Single-Row Subqueries
* Multi-Row Subqueries
* Correlated Subqueries
* Nested Queries
* Subqueries with `IN`
* Subqueries with `EXISTS`

### 7. Set Operations

* `UNION`
* `UNION ALL`
* `INTERSECT`
* `EXCEPT`

### 8. Common Table Expressions

* `WITH`
* CTEs
* Multiple CTEs
* Recursive CTEs
* CTE-Based Problem Solving

### 9. Window Functions

* `ROW_NUMBER()`
* `RANK()`
* `DENSE_RANK()`
* `LEAD()`
* `LAG()`
* `NTILE()`
* `PARTITION BY`
* Window Aggregations

### 10. Advanced SQL

* Conditional Aggregation
* Advanced Joins
* Complex Subqueries
* Ranking Problems
* Top-N Problems
* Duplicate Handling
* Running Totals
* Moving Averages
* Gaps and Islands
* Analytical Queries

### 11. Database Concepts

* Primary Keys
* Foreign Keys
* Constraints
* `NOT NULL`
* `UNIQUE`
* `CHECK`
* `DEFAULT`
* Indexes
* Views
* Stored Procedures
* Triggers
* Transactions

### 12. Query Optimization

* Query Performance
* Index Usage
* Efficient Joins
* Reducing Unnecessary Operations
* Avoiding Duplicate Work
* Query Execution Concepts
* Writing Efficient SQL

---

## 🗂️ Repository Structure

The repository follows a topic-based organization so that solutions remain easy to find and maintain.

```text
SQL-Solutions/
│
├── Basics/
│   ├── 001-Select.md
│   ├── 002-Where.md
│   └── ...
│
├── Filtering/
│   ├── 001-In.md
│   ├── 002-Between.md
│   └── ...
│
├── Functions/
│   ├── 001-Count.md
│   ├── 002-Sum.md
│   └── ...
│
├── Grouping/
│   ├── 001-Group-By.md
│   └── ...
│
├── Joins/
│   ├── 001-Inner-Join.md
│   ├── 002-Left-Join.md
│   └── ...
│
├── Subqueries/
│   ├── 001-Subquery.md
│   └── ...
│
├── CTE/
│   ├── 001-CTE.md
│   └── ...
│
├── Window-Functions/
│   ├── 001-Row-Number.md
│   ├── 002-Rank.md
│   └── ...
│
├── Advanced-SQL/
│   ├── 001-...
│   └── ...
│
└── README.md
```

> The folder structure may evolve as the repository grows.

---

## 📝 Solution Format

Each SQL problem is documented using a consistent format to make the repository easy to understand and navigate.

A typical solution contains:

### Problem

A clear description of the problem that needs to be solved.

### SQL Concepts Used

The important SQL concepts required to solve the problem.

### Approach

A step-by-step explanation of the logic used to solve the problem.

### Solution

The final SQL query written in a clean and readable format.

```sql
SELECT
    column_name
FROM table_name
WHERE condition;
```

### Explanation

A detailed breakdown of how the query works and why each part is required.

### Example

A practical example showing the input data and expected output whenever useful.

### Complexity / Performance

Where applicable, the solution discusses query efficiency and possible optimization considerations.

---

## 🔢 Problem Numbering

Problems are organized using sequential numbering.

```text
001
002
003
004
...
```

This makes it easier to:

* Track progress
* Maintain a consistent order
* Add new problems
* Reference specific solutions
* Build a long-term SQL problem collection

---

## 📊 Learning Progress

The repository will continuously grow as more SQL problems are solved.

| Category               | Status         |
| ---------------------- | -------------- |
| SQL Fundamentals       | 🟡 In Progress |
| Filtering              | 🟡 In Progress |
| Functions              | 🟡 In Progress |
| Grouping & Aggregation | 🟡 In Progress |
| Joins                  | 🟡 In Progress |
| Subqueries             | 🟡 In Progress |
| CTEs                   | 🟡 In Progress |
| Window Functions       | 🟡 In Progress |
| Advanced SQL           | 🟡 In Progress |
| Query Optimization     | 🟡 In Progress |

> Progress will be updated as new problems and topics are added.

---

## 🎯 Problem Sources

Problems may be collected from multiple platforms and resources, including:

* LeetCode
* HackerRank
* StrataScratch
* SQLZoo
* DataLemur
* Interview-based SQL problems
* Database exercises
* Custom practice problems

The source of each problem will be mentioned whenever applicable.

---

## 💡 What You Can Learn

By working through this repository, you can develop skills in:

* Writing SQL queries
* Understanding relational databases
* Data filtering and manipulation
* Joining multiple tables
* Aggregating data
* Solving analytical problems
* Using subqueries and CTEs
* Working with window functions
* Handling real-world database problems
* Writing cleaner and more efficient queries
* Preparing for SQL interviews

---

## 🚀 Recommended Learning Path

For beginners, the following order is recommended:

```text
SQL Basics
    ↓
Filtering & Sorting
    ↓
Functions
    ↓
GROUP BY & HAVING
    ↓
Joins
    ↓
Subqueries
    ↓
Set Operations
    ↓
CTEs
    ↓
Window Functions
    ↓
Advanced SQL
    ↓
Query Optimization
```

Building these concepts progressively makes it easier to solve complex SQL problems.

---

## 🧠 Problem-Solving Approach

For every problem, try to follow this process:

```text
1. Understand the Problem
          ↓
2. Identify Required Tables
          ↓
3. Identify Required Columns
          ↓
4. Determine Filtering Conditions
          ↓
5. Determine Joins / Relationships
          ↓
6. Apply Aggregation if Required
          ↓
7. Apply Sorting / Ranking
          ↓
8. Write the SQL Query
          ↓
9. Test the Query
          ↓
10. Analyze and Optimize
```

This approach helps develop SQL problem-solving skills instead of simply memorizing queries.

---

## ⭐ Key Principles

The solutions in this repository aim to follow these principles:

* **Clarity** — Queries should be easy to read and understand.
* **Correctness** — Solutions should accurately solve the given problem.
* **Efficiency** — Avoid unnecessary operations wherever possible.
* **Consistency** — Maintain a common structure across solutions.
* **Explanation** — Understand the reasoning behind every query.
* **Practicality** — Focus on concepts useful for real-world databases and interviews.

---

## 📈 Long-Term Goal

The long-term goal of this repository is to build a comprehensive SQL problem-solving resource covering a wide range of concepts and difficulty levels.

Rather than focusing only on the number of problems solved, the emphasis is on **understanding the SQL concepts, improving problem-solving ability, and writing efficient queries**.

---

## 🤝 Contributions

Suggestions, improvements, corrections, and additional problem ideas are welcome.

If you find an issue with a solution or have a better approach, feel free to open an issue or submit a pull request.

---

## 📜 License

This repository is licensed under the **MIT License**.

See the [`LICENSE`](LICENSE) file for more information.

---

## 👨‍💻 Author

**Dharmateja**

Computer Science and Engineering Student

GitHub: [@pdharmateja21-teja](https://github.com/pdharmateja21-teja)

---

## ⭐ Support

If you find this repository useful for learning SQL, interview preparation, or database practice, consider giving it a ⭐ **Star** and sharing it with others.

---

> **Learn SQL. Solve Problems. Understand the Logic. Write Better Queries.**
