# Java_Work

> A student course selection and grade management system built with Java Swing and MySQL.

[![Java](https://img.shields.io/badge/Java-Swing-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![JDBC](https://img.shields.io/badge/JDBC-MySQL_Connector-4479A1?style=flat-square)](https://dev.mysql.com/doc/connector-j/en/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Rson9/Java_Work?style=flat-square&logo=github)](https://github.com/Rson9/Java_Work/commits/main)
[![Stars](https://img.shields.io/github/stars/Rson9/Java_Work?style=flat-square&logo=github)](https://github.com/Rson9/Java_Work/stargazers)
[![Forks](https://img.shields.io/github/forks/Rson9/Java_Work?style=flat-square&logo=github)](https://github.com/Rson9/Java_Work/forks)

**English** | [简体中文](README.zh_CN.md)

## Overview

A desktop teaching management system with separate student and teacher roles. Swing windows handle registration, login, password changes, course management, course selection and grade management, with data persisted in MySQL.

## Features

- **Two roles**: students log in with student IDs, teachers with staff IDs; new users can register.
- **Password changes**: both roles can change their own passwords.
- **Course management**: teachers can add, edit and delete courses and view enrollments.
- **Course selection**: students can enroll and withdraw, subject to course capacity.
- **Grade management**: teachers enter and update grades; students query personal grades.
- **Account validation**: registration checks whether an account already exists.

## Tech Stack

- Java (Swing / AWT desktop UI)
- JDBC + MySQL Connector/J 8.0.31
- MySQL 8

## Requirements

- JDK 8 or later
- MySQL 8
- IntelliJ IDEA (recommended) or command-line `javac` / `java`

## Quick Start

### 1. Initialize the Database

Create database `bigg` in MySQL:

```sql
CREATE DATABASE bigg DEFAULT CHARACTER SET utf8mb4;
USE bigg;
```

Create the tables used by the code:

| Table | Main columns |
| --- | --- |
| `studentab` | `ID`, `Name`, `Major`, `password` |
| `teachertab` | `id`, `name`, `password` |
| `coursetab` | `no`, `Name`, `Score`, `Allowance`, `teacherid` |
| `gradetab` | `no`, `student`, `course`, `grade` |

Then import the sample data:

```bash
mysql -u root -p bigg < sql_data/studentab.sql
mysql -u root -p bigg < sql_data/teachertab.sql
mysql -u root -p bigg < sql_data/coursetab.sql
mysql -u root -p bigg < sql_data/gradetab.sql
```

Sample accounts (password is `123456Aa` for all):

| Role | Account |
| --- | --- |
| Student | `2204020401` (张三) |
| Teacher | `2201010101` (张一) |

> [!WARNING]
> `sql_data/` only contains sample-data `INSERT` statements, not table definitions. Create the tables first using the columns above.

### 2. Update the Database Connection

The connection is hardcoded in `src/dao/Dao.java`:

```java
String dbURL = "jdbc:mysql://localhost:3306/bigg";
String userName = "root";
String userPwd = "123456";
```

Adjust the username and password to match your local MySQL.

### 3. Run the Project

Open the project root in IntelliJ IDEA, make sure `lib/mysql-connector-j-8.0.31.jar` is added to the module dependencies, then run `src/main/Main.java`.

Or compile and run from the command line:

```bash
javac -encoding UTF-8 -cp lib/mysql-connector-j-8.0.31.jar -d out $(find src -name '*.java')
java -cp out:lib/mysql-connector-j-8.0.31.jar main.Main
```

On Windows, use `;` as the classpath separator.

## Usage

After launch, the main menu offers:

1. Student login / registration or teacher login / registration.
2. Students can change passwords, manage course selection and query grades.
3. Teachers can change passwords, manage course information and manage grades.

## Project Structure

```text
src/
  main/        Entry point, login/registration and main menu UI
  user/        Student and teacher models
  course/      Course model and course management UI
  grade/       Grade model and grade management UI
  dao/         JDBC data access and account validation
sql_data/      Sample data for students, teachers, courses and grades
lib/           MySQL JDBC driver
out/           Compiler output directory
```

## Notes

> [!NOTE]
> This is a coursework-style project with database credentials and demo passwords hardcoded in source, intended for local learning only. `out/` contains IDE build artifacts and needs no manual maintenance.

## License

Licensed under the [MIT License](LICENSE).
