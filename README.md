# Employee Management System

A desktop-based Employee Management System developed using **Java Swing**.

## Overview

This application provides a graphical interface for managing employee information and job details. It uses Java object serialization to store and retrieve data from local `.dat` files.

## Features

- **Add Employee:** Add new employee records.
- **Edit Employee:** Modify existing employee information.
- **Add New Job:** Create job positions and assign salary details.
- **Data Persistence:** Save and load employee and job data using `.dat` files.
- **Graphical User Interface:** Interact with the application through Java Swing forms and menus.

## Technologies Used

- Java
- Java Swing
- Object Serialization
- Apache NetBeans IDE

## Project Structure

```text
Java8_practice/
├── src/
│   └── GUIVideo/
│       ├── Menu.java
│       ├── AddEmployee.java
│       ├── EditEmployee.java
│       ├── AddNewJob.java
│       ├── Employee.java
│       ├── Job.java
│       └── images/
├── nbproject/
├── build.xml
└── README.md
```

## How to Run

1. Install the Java JDK.
2. Open Apache NetBeans IDE.
3. Select **File → Open Project**.
4. Choose the project folder.
5. Run the project from NetBeans.

## Data Storage

The application uses serialized Java objects stored in `.dat` files to preserve employee and job information between application sessions.

## Author

**Cavid Isgenderli**