# Tutorial Demo — Students & Courses

A minimal Java + MySQL example that demonstrates how to connect to a database,
create tables, load data, and run queries from a Java program using JDBC.

---

## Prerequisites

- MySQL installed and running
- JDK installed (`java` and `javac` available)
- `mysql-connector-java-8.0.29.jar` in the project folder (you can find one in the project folder on quercus or download it from mysql website for specific versions)

---

## Project Structure

```
c43/
├── schema.sql     -- creates the tables (and drops them first if they exist)
├── load.sql       -- inserts sample data
├── drop.sql       -- drops all tables
├── demo.java      -- Java program that connects and queries the database
├── data/
│   ├── students.txt
│   ├── courses.txt
│   └── enrollments.txt
└── README.md
```

---

## Step 1 — Set up the database (run once)

Open a terminal and log into MySQL:

```bash
sudo mysql
```

Create the database for the application:
```sql
CREATE DATABASE IF NOT EXISTS mydb;
EXIT;
```

---

## Step 2 — Create the tables

```bash
sudo mysql mydb < schema.sql
```

`schema.sql` does two things every time it runs:
1. Drops the tables if they already exist (so you start fresh)
2. Creates three tables: `student`, `course`, and `enrollment`

### Tables

**student** — one row per student

| Column     | Type           | Notes                        |
|------------|----------------|------------------------------|
| student_id | INT            | auto-incremented primary key |
| name       | VARCHAR(100)   | up to 100 characters         |
| email      | VARCHAR(255)   | must be unique               |
| dob        | DATE           | format: YYYY-MM-DD           |
| gpa        | DECIMAL(3,2)   | e.g. 3.85 — exact, not float |

**course** — one row per course

| Column    | Type          | Notes                        |
|-----------|---------------|------------------------------|
| course_id | INT           | auto-incremented primary key |
| code      | VARCHAR(10)   | e.g. CSCA08, must be unique  |
| title     | VARCHAR(200)  | full course name             |
| credits   | DECIMAL(2,1)  | e.g. 1.0 or 0.5             |

**enrollment** — records which student is in which course

| Column      | Type         | Notes                                  |
|-------------|--------------|----------------------------------------|
| student_id  | INT          | foreign key → student                  |
| course_id   | INT          | foreign key → course                   |
| grade       | DECIMAL(4,1) | nullable — blank until graded          |
| enrolled_at | DATE         | defaults to today if not provided      |

The combination of (student_id, course_id) is the primary key,
meaning a student can only be enrolled in the same course once.

> **Note:** `schema.sql` only creates the table structure — it contains no data.
> Sample data is inserted separately in Step 3 via `load.sql`.

### Why drop tables in a specific order?

enrollment references student and course via foreign keys.
If you try to drop student before enrollment, MySQL will refuse because
enrollment still points to it. Always drop child tables before parent tables.

```sql
DROP TABLE IF EXISTS enrollment;  -- child first
DROP TABLE IF EXISTS course;
DROP TABLE IF EXISTS student;     -- parent last
```

---

## Step 3 — Load sample data

```bash
sudo mysql mydb < load.sql
```

---

## Step 4 — Compile and run the Java program

```bash
javac -cp mysql-connector-java-8.0.29.jar demo.java
java  -cp .:mysql-connector-java-8.0.29.jar demo
```

The `-cp` flag tells Java where to find extra classes — in this case,
the MySQL JDBC driver that lives inside the `.jar` file.

---

## How demo.java works

### Connecting to the database

```java
Connection conn = DriverManager.getConnection(URL, USER, PASS);
```

`Connection` is the live link between your Java program and MySQL.
The URL format is: `jdbc:mysql://host:port/database`
Always close the connection when done — the `try (Connection ...)` block
does this automatically (try-with-resources).

### Statement vs PreparedStatement

**Statement** — use for fixed SQL that contains no user input:

```java
Statement stmt = conn.createStatement();
stmt.executeUpdate("INSERT INTO course (code, title) VALUES ('CS101', 'Intro')");
```

**PreparedStatement** — use whenever values come from the user.
The `?` placeholders are handled safely by the driver, which prevents SQL injection:

```java
PreparedStatement ps = conn.prepareStatement(
    "INSERT INTO student (name, email, dob, gpa) VALUES (?, ?, ?, ?)"
);
ps.setString(1, name);
ps.setDouble(4, gpa);
ps.executeUpdate();
```

Never build SQL by concatenating user input directly into a string.
That opens your program to SQL injection attacks.

### executeUpdate vs executeQuery

| Method          | Use for                  | Returns              |
|-----------------|--------------------------|----------------------|
| executeUpdate() | INSERT, UPDATE, DELETE   | number of rows changed |
| executeQuery()  | SELECT                   | ResultSet            |

### Reading results with ResultSet

```java
ResultSet rs = stmt.executeQuery("SELECT * FROM student");
while (rs.next()) {               // move to the next row; false when done
    rs.getInt("student_id");      // read an integer column by name
    rs.getString("name");         // read a string column
    rs.getDouble("gpa");          // read a decimal column
}
```

Column index starts at 1, but using column names (as above) is clearer
and won't break if you change the column order in the SELECT.

### Getting the auto-generated key after INSERT

When you insert a row with an AUTO_INCREMENT primary key, you often need
to know what ID was assigned:

```java
PreparedStatement ps = conn.prepareStatement(
    "INSERT INTO student ...", Statement.RETURN_GENERATED_KEYS
);
ps.executeUpdate();
ResultSet keys = ps.getGeneratedKeys();
if (keys.next()) {
    int newId = keys.getInt(1);
}
```

---

## Resetting everything

To wipe the database and start over:

```bash
sudo mysql mydb < drop.sql    -- drops all tables
sudo mysql mydb < schema.sql  -- recreates them
sudo mysql mydb < load.sql    -- reloads sample data
```
