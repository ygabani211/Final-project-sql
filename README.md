<div align="center">

# 🎓 UniversityDB
### SQL Database Management System

<p>
  <strong>A practical relational database project built with MySQL</strong><br>
  Explore database design, data manipulation, joins, aggregations, subqueries and analytical SQL.
</p>

<p>
  <img src="https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Language-SQL-336791?style=for-the-badge&logo=databricks&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/Project-UniversityDB-6C63FF?style=for-the-badge" alt="UniversityDB">
  <img src="https://img.shields.io/badge/Queries-16-16A085?style=for-the-badge" alt="16 SQL queries">
</p>

</div>

---

> 💡 **Project at a glance**
>
> UniversityDB is a learning-focused database project demonstrating how a university's departments, students, courses, instructors and enrollments can be organized and queried using relational SQL.

Welcome to the **UniversityDB** project! 🚀 This repository contains a complete relational database schema, sample data population, and a comprehensive set of SQL queries demonstrating DDL, DML, Joins, Aggregations, Subqueries, Window Functions, and Conditional Logic.

---

## 📋 Table of Contents
- [🗄️ Database Schema](#️-database-schema)
- [🛠️ Setup & Installation](#️-setup--installation)
- [🔍 SQL Queries & Output Screenshots](#-sql-queries--output-screenshots)
  - [📌 Basic Queries, Filtering & Aggregations (1–9)](#-basic-queries-filtering--aggregations-19)
  - [🚀 Joins, Subqueries & Analytical Queries (10–16)](#-joins-subqueries--analytical-queries-1016)

---

## ✨ Project Highlights

| Area | What you'll find |
|:---|:---|
| 🗄️ **Database design** | 5 related tables forming a university database |
| 🧩 **SQL practice** | DDL, DML, filtering, joins and aggregations |
| 🔎 **Advanced querying** | Subqueries, window functions and `CASE` logic |
| 🖼️ **Query evidence** | 16 output screenshots (`1.png`–`16.png`) |

---

## 🗄️ Database Schema

The `UniversityDB` database consists of 5 relational tables:
1. **`Departments`** 🏢: Stores department details (`DepartmentID`, `DepartmentName`).
2. **`Students`** 👨‍🎓: Stores student profiles (`StudentID`, `FirstName`, `LastName`, `Email`, `BirthDate`, `EnrollmentDate`).
3. **`Courses`** 📚: Stores course offerings linked to departments (`CourseID`, `CourseName`, `DepartmentID`, `Credits`).
4. **`Instructors`** 👨‍🏫: Stores faculty details and salaries (`InstructorID`, `FirstName`, `LastName`, `Email`, `DepartmentID`, `Salary`).
5. **`Enrollments`** 📝: Junction table linking students to their enrolled courses (`EnrollmentID`, `StudentID`, `CourseID`, `EnrollmentDate`).

---

## 🛠️ Setup & Installation

1. Clone this repository or download the `FINALE PR SQL.sql` file.
2. Open **MySQL Workbench** (or your preferred SQL client).
3. Run the script to create the `UniversityDB` database, tables, and insert the initial records.
4. Make sure all screenshot images (`1.png` to `16.png`) are placed in the root directory alongside this `README.md` file so GitHub renders them properly! 🖼️

---

## 🔍 SQL Queries & Output Screenshots

### 📌 Basic Queries, Filtering & Aggregations (1–9)

#### 1️⃣ View All Students & Update Record
Retrieves all student records after updating John Doe's email address to `john.new@email.com`.
```sql
SELECT * FROM Students;
UPDATE Students SET Email = 'john.new@email.com' WHERE StudentID = 1;
```
**Output:**
![Query 1 Output](1.png)

---

#### 2️⃣ Filter Students Enrolled After 2022
Fetches students who enrolled after December 31, 2022.
```sql
SELECT * FROM Students 
WHERE EnrollmentDate > '2022-12-31';
```
**Output:**
![Query 2 Output](2.png)

---

#### 3️⃣ Courses in the Mathematics Department
Lists course names and credits offered by the Mathematics department.
```sql
SELECT c.CourseName, c.Credits 
FROM Courses c
JOIN Departments d ON c.DepartmentID = d.DepartmentID
WHERE d.DepartmentName = 'Mathematics'
LIMIT 5;
```
**Output:**
![Query 3 Output](3.png)

---

#### 4️⃣ Courses with Multiple Enrolled Students
Counts total students per course and filters for courses having more than 1 student.
```sql
SELECT CourseID, COUNT(StudentID) AS Total_Students
FROM Enrollments
GROUP BY CourseID
HAVING COUNT(StudentID) > 1;
```
**Output:**
![Query 4 Output](4.png)

---

#### 5️⃣ Students Enrolled in BOTH 'Introduction to SQL' AND 'Data Structures'
Uses self-joins on the `Enrollments` and `Courses` tables to find students taking both courses.
```sql
SELECT s.FirstName, s.LastName
FROM Students s
JOIN Enrollments e1 ON s.StudentID = e1.StudentID
JOIN Courses c1 ON e1.CourseID = c1.CourseID
JOIN Enrollments e2 ON s.StudentID = e2.StudentID
JOIN Courses c2 ON e2.CourseID = c2.CourseID
WHERE c1.CourseName = 'Introduction to SQL' AND c2.CourseName = 'Data Structures';
```
**Output:**
![Query 5 Output](5.png)

---

#### 6️⃣ Students Enrolled in EITHER 'Introduction to SQL' OR 'Data Structures'
Uses `DISTINCT` and `IN` to list all unique students enrolled in at least one of the two courses.
```sql
SELECT DISTINCT s.FirstName, s.LastName
FROM Students s
JOIN Enrollments e ON s.StudentID = e.StudentID
JOIN Courses c ON e.CourseID = c.CourseID
WHERE c.CourseName IN ('Introduction to SQL', 'Data Structures');
```
**Output:**
![Query 6 Output](6.png)

---

#### 7️⃣ Calculate Average Course Credits
Calculates the mean credit value across all available courses.
```sql
SELECT AVG(Credits) AS Average_Credits FROM Courses;
```
**Output:**
![Query 7 Output](7.png)

---

#### 8️⃣ Highest Salary in Computer Science Department
Finds the maximum instructor salary within the Computer Science department.
```sql
SELECT MAX(i.Salary) AS Max_CS_Salary
FROM Instructors i
JOIN Departments d ON i.DepartmentID = d.DepartmentID
WHERE d.DepartmentName = 'Computer Science';
```
**Output:**
![Query 8 Output](8.png)

---

#### 9️⃣ Total Distinct Students Enrolled per Department
Aggregates unique student enrollments grouped by each department.
```sql
SELECT d.DepartmentName, COUNT(DISTINCT e.StudentID) AS Students_Enrolled
FROM Departments d
JOIN Courses c ON d.DepartmentID = c.DepartmentID
JOIN Enrollments e ON c.CourseID = e.CourseID
GROUP BY d.DepartmentName;
```
**Output:**
![Query 9 Output](9.png)

---

### 🚀 Joins, Subqueries & Analytical Queries (10–16)

#### 🔟 Student Course Enrollments (`INNER JOIN`)
Maps students to their enrolled courses by returning only matching records across `Students`, `Enrollments`, and `Courses`.
```sql
SELECT s.FirstName, s.LastName, c.CourseName
FROM Students s
INNER JOIN Enrollments e ON s.StudentID = e.StudentID
INNER JOIN Courses c ON e.CourseID = c.CourseID;
```
**Output:**
![Query 10 Output](10.png)

---

#### 1️⃣1️⃣ All Students and Their Courses (`LEFT JOIN`)
Retrieves all students along with their enrolled courses, preserving every student record even if no enrollment exists.
```sql
SELECT s.FirstName, s.LastName, c.CourseName
FROM Students s
LEFT JOIN Enrollments e ON s.StudentID = e.StudentID
LEFT JOIN Courses c ON e.CourseID = c.CourseID;
```
**Output:**
![Query 11 Output](11.png)

---

#### 1️⃣2️⃣ Students in High-Capacity Courses (Nested Subquery)
Uses nested subqueries to find students enrolled in courses having more than 10 students (returns an empty result set since the maximum enrollment per course is 5).
```sql
SELECT FirstName, LastName 
FROM Students 
WHERE StudentID IN (
    SELECT StudentID 
    FROM Enrollments 
    WHERE CourseID IN (
        SELECT CourseID 
        FROM Enrollments 
        GROUP BY CourseID 
        HAVING COUNT(StudentID) > 10
    )
);
```
**Output:**
![Query 12 Output](12.png)

---

#### 1️⃣3️⃣ Extract Student Enrollment Year (`YEAR()` Function)
Extracts the calendar year from each student's `EnrollmentDate`.
```sql
SELECT StudentID, FirstName, EnrollmentDate, YEAR(EnrollmentDate) AS Enrollment_Year
FROM Students;
```
**Output:**
![Query 13 Output](13.png)

---

#### 1️⃣4️⃣ Format Instructor Full Names (`CONCAT()` Function)
Combines `FirstName` and `LastName` into a single `Instructor_Full_Name` column.
```sql
SELECT CONCAT(FirstName, ' ', LastName) AS Instructor_Full_Name
FROM Instructors;
```
**Output:**
![Query 14 Output](14.png)

---

#### 1️⃣5️⃣ Cumulative Enrollment Count (Window Function)
Calculates a running total of enrollments ordered chronologically by `EnrollmentDate` and `EnrollmentID`.
```sql
SELECT EnrollmentID, EnrollmentDate, StudentID,
       SUM(1) OVER (ORDER BY EnrollmentDate, EnrollmentID) AS Running_Total_Enrollments
FROM Enrollments;
```
**Output:**
![Query 15 Output](15.png)

---

#### 1️⃣6️⃣ Classify Students as Senior or Junior (`CASE` Statement)
Dynamically labels students as `'Senior'` if they enrolled more than 4 years ago, and `'Junior'` otherwise.
```sql
SELECT StudentID, FirstName, LastName, EnrollmentDate,
CASE 
    WHEN EnrollmentDate < DATE_SUB(CURDATE(), INTERVAL 4 YEAR) THEN 'Senior'
    ELSE 'Junior'
END AS Student_Label
FROM Students;
```
**Output:**
![Query 16 Output](16.png)

---

✨ *Made with ❤️ for SQL Practice & Database Management*

---

<div align="center">

### 🌟 Thank You for Visiting UniversityDB!

*Built with curiosity, consistency and a passion for learning SQL.*

**Author: Yug Gabani**

<sub>UniversityDB · SQL Database Management System</sub>

</div>
