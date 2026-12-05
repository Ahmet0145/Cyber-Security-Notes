# 🧪 Lab: SQL injection UNION attack, determining the number of columns returned by the query

* **Platform:** PortSwigger Web Security Academy
* **Difficulty:** Practitioner
* **Target Goal:** Determine the number of columns returned by the product category query using a `UNION` attack with `NULL` values.

---

### 🎯 Vulnerability Analysis

To combine results from another query using `UNION SELECT`, both queries must return the exact same number of columns. Using `NULL` is a safe way to test column counts because `NULL` can be converted to almost any data type.

By starting with one `NULL` and adding more (`NULL,NULL`, `NULL,NULL,NULL`) with `--` to comment out the rest of the original query, we can see when the database stops throwing an error and accepts the `UNION`.

---

### Proof of Concept (PoC) & Exploitation Steps

1. Intercepted the category filter request in **Burp Suite** (or edited the `category` parameter in the URL).
2. Tested a single column first:
   ```text
   '+UNION+SELECT+NULL--
   ```
3. Added a second NULL ('+UNION+SELECT+NULL,NULL--) and observed the response.

4. Added a third NULL:
```
'+UNION+SELECT+NULL,NULL,NULL--
```

5. Confirmed that the error disappeared and the page returned a valid response, showing that the query returns 3 columns.

---

### Proof of Completion
![Lab Solved](../assets/lab-03-sqli-union-columns.png)
