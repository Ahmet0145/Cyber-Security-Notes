# 🧪 Lab: SQL injection vulnerability allowing login bypass

* **Platform:** PortSwigger Web Security Academy
* **Difficulty:** Apprentice
* **Target Goal:** Log in to the application as the `administrator` user by exploiting the login function.

---

### 🎯 Vulnerability Analysis

When a user tries to log in, the application likely runs a SQL query similar to this on the backend:

```sql
SELECT * FROM users WHERE username = 'administrator' AND password = 'user_password'
```

Because the username input is placed directly into the query without parameterization, we can close the string with a single quote (') and use a SQL comment (--) to ignore the rest of the query, including the password check.

### Proof of Concept (PoC) & Exploitation Steps

1. Opened the login page and intercepted the login request using Burp Suite.

2. Changed the username parameter value to:
```
administrator'--
```

3. Left the password field with any dummy value (it gets commented out anyway).

4. The resulting backend SQL query works like this:
```
SELECT * FROM users WHERE username = 'administrator'--' AND password = '...'
```

5. Sent the request and confirmed that we logged in directly as administrator without needing the password.

---

### Proof of Completion
![Lab Solved](../assets/lab-02-sqli-login-bypass.png)
