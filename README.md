# Library Management Test Project

## Overview

Library Management Test Project is a lightweight web application developed with **Python** and **Docker** to serve as a sample system for **Software Testing** and **Test Management** activities.

The application is intentionally simple so that students and instructors can focus on designing, organizing, executing, and tracking software tests rather than implementing complex business logic.

This project is intended exclusively for educational and demonstration purposes.

---

## Objectives

* Demonstrate Software Testing concepts.
* Practice Test Management using Kiwi TCMS.
* Create and organize Test Plans.
* Design Test Cases.
* Execute Test Runs.
* Record defects and test results.
* Analyze testing metrics.

---

## Technologies

* Python 3.13
* Flask
* HTML5
* Bootstrap 5
* Docker
* Docker Compose

---

## Functional Requirements

### Authentication

* Users can log in using email and password.
* Invalid credentials display an error message.
* Authentication is required to access the system.

### Book Catalog

* View available books.
* Search books by title.
* Search books by author.
* Display a message when no books are found.

### Borrowing

* Borrow an available book.
* Prevent borrowing books already on loan.
* View active loans.

### Returns

* Return borrowed books.
* Returned books become available again.

### User Profile

* View user information.

---

## Test Accounts

### Administrator

```text
Email: admin@test.com
Password: Admin123*
```

### Standard User

```text
Email: user@test.com
Password: User123*
```

---

## Initial Dataset

| Book                     | Author           | Status    |
| ------------------------ | ---------------- | --------- |
| Clean Code               | Robert C. Martin | Available |
| Design Patterns          | Gang of Four     | Available |
| The Pragmatic Programmer | Andrew Hunt      | Borrowed  |
| Refactoring              | Martin Fowler    | Available |
| Code Complete            | Steve McConnell  | Available |

---

## Purpose

This repository was created exclusively as a sample application for Software Testing courses and Test Management demonstrations. Its primary goal is to provide a realistic environment for creating and executing test artifacts using tools such as Kiwi TCMS.

---

### Structure

```text
library-management-test-project/
│
├── app/
│   ├── routes/
│   ├── services/
│   ├── models/
│   ├── templates/
│   ├── static/
│   └── app.py
│
├── tests/
│
├── docker/
│
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── README.md
└── .gitignore
```