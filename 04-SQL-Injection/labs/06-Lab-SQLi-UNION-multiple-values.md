# 🧪 Lab: SQL injection UNION attack, retrieving multiple values in a single column

* **Platform:** PortSwigger Web Security Academy
* **Difficulty:** Practitioner
* **Target Goal:** Retrieve usernames and passwords from the `users` table using a `UNION` attack when only one column supports text, then log in as `administrator`.

---

### 🎯 Vulnerability Analysis

Sometimes the query returns multiple columns, but only one of them accepts string/text data (for example, the 2nd column). Since we want to read both `username` and `password` from the `users` table, we can combine them into a single string using the concatenation operator (`||` in SQL/Oracle/PostgreSQL/SQLite) with a separator like `~`.

That way, both values appear together inside the single string-compatible column.

---

### Proof of Concept (PoC) & Exploitation Steps

1. Intercepted the category filter request in **Burp Suite** (or edited the `category` parameter in the URL).
2. Confirmed that the query returns **2 columns** and only the **2nd column** supports text data using:
   ```text
   '+UNION+SELECT+NULL,'abc'--
   ```
3. Combined username and password with ~ inside the second column to pull all credentials from users:
```
'+UNION+SELECT+NULL,username||'~'||password+FROM+users--
```
4. Found the administrator username and password from the combined output, went to the login page, and logged in as administrator.

---

### Proof of Completion

![Lab Solved](../assets/lab-06-sqli-union-single-column.png)
