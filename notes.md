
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
