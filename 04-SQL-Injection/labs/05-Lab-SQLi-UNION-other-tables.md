# 🧪 Lab: SQL injection UNION attack, retrieving data from other tables

* **Platform:** PortSwigger Web Security Academy
* **Difficulty:** Practitioner
* **Target Goal:** Retrieve usernames and passwords from the `users` table using a `UNION` attack and log in as `administrator`.

---

### 🎯 Vulnerability Analysis

Since the application shows query results in the response and the `category` parameter is vulnerable to SQL injection, we can use `UNION SELECT` to read data from another table (`users`).

The `users` table and its `username` and `password` columns were already known from the lab details. After confirming that the query returns **2 columns** that both accept string data, we can select `username` and `password` directly from `users`.

---

### Proof of Concept (PoC) & Exploitation Steps

1. Intercepted the category filter request in **Burp Suite** (or edited the `category` parameter in the URL).
2. Confirmed that the query returns **2 columns** and both support text data using:
   ```text
   '+UNION+SELECT+'abc','def'--
   ```

3. Retrieved usernames and passwords from the users table using:

```
'+UNION+SELECT+username,+password+FROM+users--
```
4. Found the administrator credentials in the response, went to the login page, and signed in as administrator.

---

### Proof of Completion

![Lab Solved](../assets/lab-05-sqli-union-other-tables.png)
