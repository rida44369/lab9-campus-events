
# Campus Events Manager - Lab 9 Notes

Student:Rida Fatima
Roll No: 0024
Course: CIT331 Web Technologies

## Task 1: PHP Arrays

### Q1. What does unset() leave behind in the keys of an indexed array?

The unset() function removes an element but does not automatically change the remaining array keys. The keys stay the same.

### Q2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list?

array_filter keeps the original keys of the array. To get fresh numeric keys, use array_values().

### Q3. What is the PHP equivalent of JavaScript map, filter and reduce?

- map() equivalent: array_map()
- filter() equivalent: array_filter()
- reduce() equivalent: array_reduce()

### Q4. What does usort need as its second argument, and what does <=> return?

usort() needs a comparison function as its second argument. The spaceship operator (<=>) returns -1, 0 or 1 depending on whether the left value is smaller, equal or greater than the right value.

### Q5. Why is an array of records the same shape as JSON?

An array of records stores multiple items, and each item has the same keys. JSON objects and arrays use a similar structure, so PHP arrays can easily be converted into JSON.

---

## Task Progress

Task 1: PHP Arrays - Completed  


## Task 2: Storage

### Q1. What does LOCK_EX do and why does a web application need it?

LOCK_EX locks the file while writing. It prevents two requests from writing to the file at the same time and protects the data.

### Q2. What does loadEvents return when the file is damaged? Why not let the error show?

It returns an empty array. This prevents the application from crashing and allows it to handle damaged data safely.

### Q3. Why is the data folder blocked with .htaccess?

It prevents visitors from directly opening or downloading the JSON data file through a browser.

### Q4. What did the test page print for each row?

Events before: 6  
Next ID: 7  
Saved with a temporary event: yes  
Events during test: 7  
findEvent(7) found it: yes  
Restored the original list: yes  
Events after restoring: 6

### Q5. What would happen to the data if two visitors saved at the same instant without a lock?

Their writes could interfere with each other. Some data could be overwritten or lost.

---
## Task 3: list

| Address | Events shown |
|---|---:|
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 2 |
| category=Talk&when=past | 0 |

1. **What does `use ($category, $when, $q, $today)` do in the filter function?**

   It allows the function to use these variables from outside the function.

2. **Why is the date compared as a string and why does this work?**

   Dates are written in YYYY-MM-DD format. This format allows PHP to compare dates correctly as strings.

3. **Why are the flash messages looked up in an array instead of printed?**

   It only displays predefined messages and prevents users from injecting harmful code.

4. **Which array functions calculate the statistics?**

   `array_filter()`, `array_sum()`, `array_column()` and `array_count_values()`.

5. **What could go wrong if the code printed `$_GET["msg"]` directly?**

   An attacker could insert harmful JavaScript code into the page. This is called Cross-Site Scripting (XSS).
   ## Task 4: add

1. **What is Post-Redirect-Get and which problem does it solve?**

   After a successful POST, the server redirects to a GET page. It prevents the form from being submitted again when the user refreshes the page.

2. **Which function validated the seats? What does it return for "ten"?**

   `filter_var()` validates the seats. It returns `false` for "ten".

3. **How is the date validated (two checks)?**

   It checks that the date is a real date in YYYY-MM-DD format and that it is not in the past.

4. **What was the message when I changed the category value in DevTools?**

   "Choose a category from the list."

5. **Where should text be escaped: when it is saved or when it is printed? Why?**

   Text should be escaped when printed. This prevents harmful HTML or JavaScript from running while keeping the original data unchanged.
   ## Task 5: delete and export

| Address | Status | What the page shows |
|---|---:|---|
| events.php | 200 | Events list |
| delete.php (typed in address bar) | 405 | Method Not Allowed |
| nonexistent.php | 404 | Not Found |
| data/events.json | 403 | Forbidden |
| export.php | 200 | CSV file download |

1. **Why must delete use POST?**

   POST prevents accidental deletion through links, browser prefetching or crawlers.

2. **What do the two headers in export.php do?**

   Content-Type tells the browser the file is CSV. Content-Disposition makes the browser download it as a file.

3. **Why does delete.php use basename() before unlink()?**

   It prevents path tricks and keeps file deletion inside the uploads folder.

4. **What does fputcsv do for a value that contains a comma?**

   It handles commas and quotes by correctly formatting the value as one CSV field.
   ## Task 7: Attack Table

| # | What I did | What happened | Code that stopped it |
|---|---|---|---|
| 1 | Entered HTML code as event title | It was displayed as text | e() escaping |
| 2 | Entered script code in search | It was displayed as text | e() escaping |
| 3 | Opened delete.php directly | 405 Method Not Allowed | POST method check |
| 4 | Sent an invalid event ID | Event was not deleted | Integer validation |
| 5 | Uploaded an image larger than 1 MB | Upload was rejected | File size validation |
| 6 | Uploaded a fake image file | Upload was rejected | finfo and getimagesize |
| 7 | Opened data/events.json and uploads folder | Access was denied | .htaccess protection |
| 8 | Sent SQL-like text as API ID | Event not found (404) | Integer validation |

**Something I would still improve:**

I would add CSRF tokens to forms, login protection for admin pages, and use a database instead of JSON files.