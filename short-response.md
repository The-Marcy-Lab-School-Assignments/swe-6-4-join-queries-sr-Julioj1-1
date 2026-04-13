# Short Response: JOIN Queries and Connecting to Postgres

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is the difference between `INNER JOIN` and `LEFT JOIN`? Give a concrete example of when you would use each.

**Your answer:**

An `INNER JOIN` returns only the rows where there is a match in both tables, filtering out anything that does not have a corresponding pair.

On the other hand, a `LEFT JOIN` returns all rows from the left table, regardless of whether a match exists in the right table; if no match is found, the right side of the result set will contain NULL values.

When to use `INNER JOIN`: Use this when you only need records that have related data in **both** tables, such as querying a Customers table and an Orders table to list only customers who have placed at least one order.

When to use `LEFT JOIN`: Use this when you want to retain all data from the primary table, even if it lacks corresponding data, such as listing all customers and their orders, ensuring customers with zero orders still appear in the final report with a `NULL` order value.

## Question 2

Look at this query. What will it return, and why do users with zero bookmarks still appear in the results?

```sql
SELECT users.username, COUNT(bookmarks.bookmark_id) AS total_bookmarks
FROM users
LEFT JOIN bookmarks ON users.user_id = bookmarks.user_id
GROUP BY users.user_id;
```

**Your answer:**

This query returns a list of every `username` alongside the total number of bookmarks each person has saved. Users with zero bookmarks still appear because the `LEFT JOIN` retaining all data from the primary table, even if it lacks corresponding data in the bookmarks table. When no match is found, the join creates a row of `NULL` values for the bookmark columns, which the `COUNT` function then processes. Since `COUNT(bookmarks.bookmark_id)` ignores `NULL` values, these users will correctly show a total of 0 rather than being excluded from the list entirely.

## Question 3

What is the `pg` library and why can't you write SQL directly in a `.js` file without it? And what is a connection pool?

**Your answer:**

The `pg` library acts as the **bridge** between your `Node.js` application and a PostgreSQL database. You cannot write SQL directly in a `.js` file because JavaScript has no native "knowledge" of how to communicate with external databases; it requires a driver to handle the complex network protocols, and data translation required to talk to the database server.

1. The `pg` library is responsible for translating JavaScript commands into a format the PostgreSQL server understands. It implements the specific PostgreSQL frontend/backend protocol over a network socket. It provides mechanisms for parameterized queries, which prevent SQL injection by safely separating your SQL logic from user-provided data.

2. Why a Library is Required
   Without a driver like pg, your JavaScript code is just a text file. `Node.js` core modules handle files and basic networking, but they do not include built-in clients for specific databases like PostgreSQL or MySQL.

3. A connection pool is a cache of database connections that are kept open and reused for multiple requests. It helps with opening and closing a new connection for every single query.

Instead of destroying a connection after a query finishes, the pool keeps it "alive." When a new query comes in, it "borrows" an existing connection from the pool, uses it, and then returns it for the next user.

## Question 4

What is a parameterized query and what problem does it solve? Rewrite the unsafe query below as a safe parameterized query using `pg`:

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

A parameterized query is a technique where you use placeholders (like $1, $2) instead of inserting user-provided data directly into a SQL string. This approach separates the query's logic from its data, ensuring that the database treats the input strictly as a literal value rather than executable code. It primarily solves the problem of **SQL Injection**, a critical security vulnerability where an attacker could input malicious SQL commands to bypass authentication or delete your entire database.

```js
pool.query(`SELECT * FROM users WHERE username = $1`, [username]);
```
