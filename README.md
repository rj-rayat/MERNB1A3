#  JavaScript Foundation & Logic Building

Welcome to the **JavaScript Foundation & Logic Building Assignment**! 

এই assignment-এর মাধ্যমে JavaScript-এর basic concepts যেমন **Array, String, Loop, Condition, Object এবং Array Methods** সম্পর্কে তোমাদের understanding এবং problem-solving skill যাচাই করা হবে।

---

##  Assignment Overview

**Total Problems:** 10
**Language:** JavaScript
**Level:** Beginner / Foundation
**Focus:** Logic Building & JavaScript Fundamentals

---






#  Problems

## 1. Odd or Even Counter

###  Description

একটি number array দেওয়া থাকবে। Loop ব্যবহার করে বের করতে হবে array-তে কয়টি **Even (জোড়)** এবং কয়টি **Odd (বিজোড়)** number আছে।

###  Input

``` js
[12, 7, 5, 20, 33, 42, 8]
```

###  Expected Output

```text
Even: 4, Odd: 3
```

### Requirements

* Loop ব্যবহার করতে হবে।
* প্রতিটি number Even নাকি Odd তা check করতে হবে।
* Even এবং Odd-এর total count দেখাতে হবে।

---





##  2. Reverse a String

###  Description

একটি string parameter হিসেবে নিতে হবে এবং string-টি reverse করে return করতে হবে।

### Input

``` js
"javascript"
```

###  Expected Output

```text
"tpircsavaj"
```

### Bonus

Direct `.reverse()` method ব্যবহার না করে `for` loop দিয়ে problem টি solve করার চেষ্টা করো।

---






## 3. Student Grading System

###  Description

একজন student-এর `name` এবং `mark` নিয়ে একটি object থাকবে। Mark-এর উপর ভিত্তি করে student-এর grade determine করতে হবে।

###  Grading Rules

| Marks    | Grade |
| -------- | ----- |
| 80+      | A+    |
| 70–79    | A     |
| 60–69    | B     |
| 50–59    | C     |
| Below 50 | Fail  |

###  Input

``` js
{
  name: "Rayat",
  mark: 85
}
```

###  Expected Output

```text
Rayat got Grade: A+

```

---





## 4. Find the Largest Number

### Description

একটি number array থেকে সবচেয়ে বড় number বের করতে হবে।

### Input

``` js
[45, 12, 89, 23, 99, 67]
```

### Expected Output

```text
99
```

### Important

`Math.max()` ব্যবহার করা যাবে না।

###  Requirements

* `for` loop অথবা `forEach()` ব্যবহার করতে পারো।
* নিজস্ব logic দিয়ে largest number বের করতে হবে।

---





## 5. Remove Duplicate Items

###  Description

একটি array-তে একই value একাধিকবার থাকতে পারে। Duplicate values remove করে শুধুমাত্র unique values-এর একটি নতুন array return করতে হবে।

### Input

``` js
["apple", "banana", "apple", "orange", "banana"]
```

### Expected Output

``` js
["apple", "banana", "orange"]
```

###  Hint

JavaScript-এর array methods অথবা `Set` ব্যবহার করতে পারো।

---






## 6. Shopping Cart Total Price

### escription

একটি shopping cart-এ একাধিক product object থাকবে। প্রতিটি product-এর:

* `name`
* `price`
* `quantity`

থাকবে।

প্রতিটি product-এর `price × quantity` হিসাব করে পুরো shopping cart-এর total price বের করতে হবে।

### Input

``` js
[
  { name: "Shirt", price: 1200, quantity: 2 },
  { name: "Pants", price: 1500, quantity: 1 },
  { name: "Socks", price: 200, quantity: 3 }
]
```

### Expected Output

```text
4500
```

### Requirement

Dynamicভাবে total calculate করতে হবে। অর্থাৎ product বা quantity পরিবর্তন করলে result-ও automatically পরিবর্তন হতে হবে।

---






## 7. Count Vowels in a Sentence

### Description

একটি sentence দেওয়া থাকবে। Sentence-এর মধ্যে মোট কয়টি vowel আছে তা count করতে হবে।

### Vowels

```text

a, e, i, o, u

```

Uppercase এবং lowercase উভয়ই consider করতে হবে।

### Input

```text
"Learn JavaScript with Passion"
```

### Expected Output

```text
10
```

###  Requirement

* Case-insensitive হতে হবে।
* Loop ব্যবহার করে problem টি solve করতে হবে।

---





## 9. Filter Adult Users

### Description

একটি array-এর মধ্যে বিভিন্ন user-এর `name` এবং `age` থাকবে।

`` for loop method ব্যবহার করে শুধুমাত্র যাদের বয়স **18 বা তার বেশি**, তাদের information বের করতে হবে।

### Input

``` js
[
  { name: "Rahim", age: 16 },
  { name: "Karim", age: 22 },
  { name: "John", age: 17 },
  { name: "Sara", age: 25 }
]
```

###  Expected Output

``` js
[
  { name: "Karim", age: 22 },
  { name: "Sara", age: 25 }
]
```

###  Important

এই problem-এ for loop and condition ব্যবহার করতে হবে।

---





## 9. Capitalize the First Letter of Each Word

###  Description

একটি sentence-এর প্রতিটি word-এর প্রথম letter uppercase করে নতুন sentence return করতে হবে।

###  Input

```text
"hello world from rj rayat"
```

### Expected Output

```text
"Hello World From Rj Rayat"
```

###  Hint

`split()`, `map()`, `charAt()` / string indexing এবং `join()` ব্যবহার করতে পারো।

---





#  Submission Structure

প্রতিটি student-এর GitHub repository-এর structure নিচের মতো রাখার চেষ্টা করবে:

```text
javascript-foundation-assignment/
│
├── README.md
├── problem-01.js
├── problem-02.js
├── problem-03.js
├── problem-04.js
├── problem-05.js
├── problem-06.js
├── problem-07.js
├── problem-08.js
├── problem-09.js
```

প্রতিটি problem-এর solution আলাদা `.js` file-এ রাখতে হবে।

---





#  Rules & Regulations

### 1. নিজের Code নিজে লিখতে হবে

অন্য student-এর code copy করা যাবে না।

---

### 2. AI ব্যবহার সংক্রান্ত নিয়ম

AI tools যেমন ChatGPT, Gemini, Claude বা অন্য কোনো AI ব্যবহার করে **সরাসরি পুরো solution copy-paste করা যাবে না**।

AI ব্যবহার করে concept বুঝতে, error debug করতে বা hint নিতে পারো; কিন্তু final code-এর logic তোমাকে নিজে বুঝে লিখতে হবে।

> **যে code তুমি explain করতে পারবে না, সেই code submission দিও না।**

---

### 3. Code অবশ্যই Run করতে হবে

Submission দেওয়ার আগে প্রতিটি problem-এর code নিজে run করে দেখতে হবে।

---

### 4. Problem অনুযায়ী Requirement Follow করতে হবে

যেখানে নির্দিষ্ট method বা restriction দেওয়া আছে, সেটি অবশ্যই follow করতে হবে।

উদাহরণ:

* Problem 4 → `Math.max()` ব্যবহার করা যাবে না।
* Problem 8 → `.filter()` ব্যবহার করতে হবে।


---

### 5. Clean & Readable Code

Code যতটা সম্ভব clean এবং readable রাখতে হবে।

ভালো variable/function name ব্যবহার করবে।

Avoid:

``` js
let x = 0;
let a = [];
```

Prefer:

``` js
let vowelCount = 0;
let uniqueItems = [];
```

---



### 6. Meaningful Comments

যেখানে logic একটু complex, সেখানে ছোট comment দিতে পারো।

``` js
// Check whether the number is even
if (number % 2 === 0) {
  evenCount++;
}
```

অপ্রয়োজনীয় comment দিয়ে code ভরিয়ে ফেলবে না।

---

### 7. GitHub Repository

Assignment GitHub repository-তে submit করতে হবে।

Repository-এর নাম meaningful রাখবে।

Example:

```text
javascript-foundation-assignment
```

---

### 9. Git Commit

কাজ করার সময় meaningful commit message ব্যবহার করার চেষ্টা করবে।

Example:

```text
Add problem 01 solution
Add problem 02 solution
Complete grading system
Fix duplicate removal logic
```

শুধু:

```text
update
final
asdf
done
```

এরকম meaningless commit message avoid করবে।

---

### 10. Late Submission

Deadline-এর পরে submission দিলে instructor-এর অনুমতি ছাড়া submission গ্রহণ করা হবে না ।

---

### 11. Plagiarism

অন্য student-এর solution copy করা অথবা code সামান্য পরিবর্তন করে নিজের নামে submit করা **strictly prohibited**।

Copy করলে assignment-এর marks বাতিল হতে পারে।

---

### 12. Explanation

Instructor চাইলে যেকোনো student-কে তার submitted code explain করতে বলা হতে পারে।

নিজের code-এর প্রতিটি important অংশ বুঝে submission করবে।

---

# 🎯Learning Goals

এই assignment শেষ করার পর তোমাদের নিচের বিষয়গুলোতে basic confidence তৈরি হওয়ার কথা:

*  Variables
*  Data Types
*  `if / else`
*  Loops
*  Arrays
*  Strings
*  Objects
*  Array of Objects
*  Basic Problem Solving
*  Git & GitHub workflow

---

#  Final Checklist

Submission দেওয়ার আগে নিশ্চিত হও:

* [ ] সব problem solve করেছি
* [ ] সব code নিজে run করেছি
* [ ] কোনো solution copy করিনি
* [ ] Required methods/restrictions follow করেছি
* [ ] Function ও variable names meaningful
* [ ] Code readable এবং organized
* [ ] GitHub repository ঠিকভাবে তৈরি করেছি
* [ ] সব files push করেছি
* [ ] README.md আছে
* [ ] প্রয়োজনে নিজের code explain করতে পারব

---

##  Keep Learning, Keep Coding!

> **Don't just write code. Understand the logic behind the code.**

Happy Coding! 
