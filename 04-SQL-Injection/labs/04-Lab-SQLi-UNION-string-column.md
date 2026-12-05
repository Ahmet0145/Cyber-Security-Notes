# 🧪 Lab: SQL injection UNION attack, finding a column containing text

* **Platform:** PortSwigger Web Security Academy
* **Difficulty:** Practitioner
* **Target Goal:** Find a column that supports string data using a `UNION` attack and display the given random value on the page.

---

### 🎯 Vulnerability Analysis

After finding the total number of columns (3 columns), we need to know which column(s) can hold text/string data so we can pull strings like usernames or passwords later.

By placing the lab's string value inside `NULL` slots one by one, we can see which column accepts text without causing a type conversion error and shows up in the response.

---

### Proof of Concept (PoC) & Exploitation Steps

1. Verified that the query returns **3 columns** using:
   ```text
   '+UNION+SELECT+NULL,NULL,NULL--
   ```

 2. Tested the first column with the string value ('+UNION+SELECT+'6e5m7g',NULL,NULL--), then moved to the second column:
```
'+UNION+SELECT+NULL,'6e5m7g',NULL--
```

3. Sent the request and confirmed that 6e5m7g appeared on the page without any error, meaning the 2nd column supports string data.

---

### Proof of Completion

![Lab Solved](../assets/lab-04-sqli-union-string.png)
