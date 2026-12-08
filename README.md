# Nutec Event Registration

A small PHP and MySQL web app for registering students for Nutec events and searching the records.

## Pages
| File | What it does |
|---|---|
| `registration.php` | Form for roll number, name, email, department and event. Saves the entry and shows a thank-you message. |
| `record.php` | Searches registrations by roll number, event name or department and lists the matches in a table. |

**Departments:** Computer Science, Software Engineering, Electrical Engineering
**Events:** Speed Programming, SE Quiz, CS Quiz

## Setup
1. Create the database and table:
```sql
CREATE DATABASE nutec;
USE nutec;
CREATE TABLE registration (
    RollNo     VARCHAR(20),
    Name       VARCHAR(100),
    Email      VARCHAR(100),
    Department VARCHAR(50),
    Event      VARCHAR(50)
);
```
Column types are a suggestion; the repository does not include a schema file.

2. The pages connect to `localhost` as `root` with an empty password. Change the values in both PHP files if your setup differs.
3. Serve the folder with PHP (XAMPP, or `php -S localhost:8000`) and open `registration.php`.

The "back" link on the thank-you page points to `/lab-task-09/registration.php`, so place the files in a `lab-task-09` folder for it to work.

## Limitations
This is a lab exercise and is not safe to deploy publicly: the search column name is inserted directly into the SQL query, submitted values are echoed without escaping, and there is no input validation or authentication.
