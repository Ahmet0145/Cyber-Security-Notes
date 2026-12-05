# 🧪 Lab: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

* **Platform:** PortSwigger Web Security Academy
* **Difficulty:** Apprentice
* **Target Goal:** Display one or more unreleased products by exploiting the product category filter.

---

### 🎯 Vulnerability Analysis

When a user selects a product category, the application runs the following SQL query on the backend:

```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```

Because the category parameter is placed directly into the query without proper validation or parameterization, we can manipulate the WHERE condition. By closing the single quote and adding an OR 1=1 condition along with a comment (--), we force the query to always evaluate to true and ignore the AND released = 1 check.

### Proof of Concept (PoC) & Exploitation Steps

1. Opened the lab and selected a product category (e.g., Gifts).

2. Intercepted the HTTP GET request using Burp Suite (or modified the URL parameter directly in the browser).

3. Located the category parameter and changed its value to:

```
'+OR+1=1--
```
4. The modified backend SQL query became:

```
SELECT * FROM products WHERE category = '' OR 1=1--' AND released = 1
```

5. Sent the request and confirmed that all products—including the hidden, unreleased ones—were displayed on the page.

---

### Proof of Completion

![Lab Solved](../assets/lab-01-sqli-where.png)
