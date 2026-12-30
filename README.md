# Python: Data Structures – List, Dictionary, Set & Conditional Statements

This repository contains practical Python implementations covering core data structures (**Lists**, **Dictionaries**, and **Sets**) along with **Operators & Conditional Statements** (`if`, `elif`, `else`).

## 📋 Project Overview

The project is organized in a Google Colab / Jupyter Notebook and covers four foundational Python modules:

### 1. List (Creation, Modification & Access)
* **Creation:** Created `Age_List` (integers) and `Name_List` (strings).
* **Operations & Modifications:**
  * `.append("Yazhini")` — Added a new element to the end of `Name_List`.
  * `.insert(2, 30)` — Inserted `30` at index `2` in `Age_List`.
  * `.remove("Yazhini")` — Removed a specific value from `Name_List`.
  * `.pop()` — Removed and returned the last element from `Age_List`.
  * `.extend([29, 30, 26])` — Appended multiple ages to `Age_List`.
  * `.sort(reverse=True)` — Sorted `Age_List` in descending order.
  * Aggregate functions: `max()`, `min()`, and `sum()` on `Age_List`.
* **Accessing Elements:**
  * Indexed the first (`[0]`) and last (`[-1]`) elements.
  * Sliced indices `2` to `4` (`[2:5]`).
  * Reversed the list using slicing (`[::-1]`).

### 2. Dictionary (Creation, Modification & Access)
* Created `students_marks` mapping five student names to their scores.
* Accessed an individual student's mark by key (`students_marks['Harini']`).
* Added a new entry (`"Janani"`) and updated an existing entry (`"Ram": 82`) using `.update()`.
* Displayed keys, values, and key-value pairs using `.keys()`, `.values()`, and `.items()`.

### 3. Sets (Operations & Behavior)
* **Uniqueness:** Created `my_set` with duplicate characters (`{'a', 'e', 'i', 'o', 'u', 'a', 'a', 'i'}`) and verified that sets automatically remove duplicates.
* **No Indexing / Item Assignment:** Demonstrated that `my_set[4] = 's'` raises a `TypeError` because Python `set` objects are unordered collections and do not support positional indexing.
* **Set Operations:** Computed `.union()` and `.intersection()` on `set1 = {1, 3, 5, 7, 9}` and `set2 = {2, 3, 5, 8, 10}`.

### 4. Operators & Conditional Statements (`if`, `elif`, `else`)
* Prompted the user to enter a score between `0` and `10`.
* Categorized performance into:
  * **Above Average** (`score > 7`)
  * **Average** (`4 <= score <= 7`)
  * **Below Average** (`score < 4`)
* Printed a custom feedback message for each category.

## 🗂️ Repository Contents

| File Name | Description |
| :--- | :--- |
| `Python_Basics.ipynb` | Jupyter / Google Colab notebook containing all code cells and outputs. |
| `README_Python_Data_Structures.md` | Project documentation and overview for GitHub. |

## 🛠️ Tools & Technologies
* **Python 3**
* **Google Colab / Jupyter Notebook**

## 🚀 How to Run
1. Clone this repository or download the `.ipynb` notebook file.
2. Open it in **Google Colab** or **Jupyter Notebook**.
3. Run each cell sequentially (`Shift + Enter`) and enter a score (`0–10`) when prompted in the conditional statements section.
