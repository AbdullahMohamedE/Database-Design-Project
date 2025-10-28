# 📚 Library Management System (Database Project)

This simple project is a **Library Management System** designed to demonstrate relational database modeling and SQL implementation.
It includes an **Entity-Relationship Diagram (ERD)** and a fully implemented **SQL script** for creating and populating the database.

---

## 🗂️ Project Overview

The system manages information about:

* **Patrons** (library users)
* **Books**
* **Borrowing Records**

The database allows tracking of which patron borrowed which book, along with borrowing, due, and return dates.

---

## 🧩 ERD (Entity-Relationship Diagram)

The **ERD** defines three main entities and their relationships:

* **Patron**

  * Attributes: `patron_id`, `patron_name`, `patron_SSN`, `p_phone_num`
* **Books**

  * Attributes: `book_id`, `book_name`, `author`, `genre`
* **Borrowings**

  * Attributes: `borrow_id`, `patron_id`, `book_id`, `borrow_date`, `due_date`, `return_date`

**Relationships:**

* A **Patron** can borrow many **Books**.
* Each **Book** can be borrowed multiple times by different patrons.
* These relationships are represented through the **Borrowings** table.

📄 *See the included ERD image (`Project ERD.png`) for the full schema visualization.*

---

## 🧱 SQL Structure

The SQL script (`library_management_system_project.sql`) includes:

1. **Table Creation**

   * `Patron`
   * `Books`
   * `Borrowings` (with foreign keys referencing both `Patron` and `Books`)

2. **Data Insertion**

   * 100 patrons
   * 90+ books across different genres
   * Multiple borrowing transactions simulating real library use

3. **Relationships**

   * Proper **foreign key constraints** ensure referential integrity between tables.

---

## ⚙️ How to Use

1. Open your SQL environment (e.g., MySQL Workbench, PostgreSQL, or SQLite).
2. Execute the contents of `library_management_system_project.sql`.
3. Explore with queries such as:

   ```sql
   -- List all borrowed books and their patrons
   SELECT p.patron_name, b.book_name, br.borrow_date, br.return_date
   FROM Borrowings br
   JOIN Patron p ON br.patron_id = p.patron_id
   JOIN Books b ON br.book_id = b.book_id;

   -- Find books that are still borrowed (not returned yet)
   SELECT book_name FROM Books 
   WHERE book_id IN (SELECT book_id FROM Borrowings WHERE return_date IS NULL);
   ```

---

## 🧠 Learning Outcomes

This project demonstrates:

* Designing a normalized relational database
* Translating ER diagrams into SQL schema
* Implementing primary and foreign key constraints
* Populating databases with sample data for testing

---

## 📷 Files Included

| File                                    | Description                               |
| --------------------------------------- | ----------------------------------------- |
| `Project ERD.png`                       | Entity-Relationship Diagram of the system |
| `library_management_system_project.sql` | SQL script for schema and data population |

---

## 👤 Author

**Abdullah**
A student project for practicing **database design** and **SQL fundamentals**.
