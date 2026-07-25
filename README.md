# EMPLOYEE_MANAGEMENT_SYSTEM

This is a simple Java desktop application developed using Java AWT and MySQL. The project allows users to store and manage employee records through a graphical user interface. It performs basic database operations such as inserting, searching, updating and deleting employee information.

## Features

- Insert new employee records
- Search employee using Employee ID
- Update employee details
- Delete employee records
- Simple GUI using Java AWT
- MySQL database connectivity using JDBC

## Technologies Used

- Java
- Java AWT
- JDBC
- MySQL

## Database

Database Name

```
emp
```

Table Structure

```sql
CREATE TABLE emp (
    eno INT PRIMARY KEY,
    ename VARCHAR(100),
    esal VARCHAR(50)
);
```

## How to Run

1. Install Java JDK and MySQL.
2. Create the database and table shown above.
3. Add the MySQL Connector JAR file to the project.
4. Update the database username and password in the `DBConn` class if necessary.
5. Compile and run the program.

## Project Structure

- `DBConn` - Creates the database connection.
- `Employee` - Stores employee information.
- `EmpFrame` - Contains the GUI and all CRUD operations.
- `EmployeeInfoSystemDemo` - Main class that starts the application.

## Working

The application opens a window where the user can enter an employee ID, name and salary. Depending on the button selected, the application performs one of the following operations:

- Insert a new employee into the database.
- Search an employee using the ID.
- Update the employee's details.
- Delete an employee from the database.

All database operations are performed using SQL queries through JDBC.
<img width="725" height="547" alt="image" src="https://github.com/user-attachments/assets/9096d6a4-69d9-4219-b437-0ba0b10fda21" />


## Limitations

- Uses Java AWT, so the interface is basic.
- SQL queries are written using `Statement` instead of `PreparedStatement`.
- Salary is stored as text instead of a numeric datatype.
- Does not include input validation.

## Future Improvements

- Use Swing or JavaFX for a better interface.
- Replace `Statement` with `PreparedStatement`.
- Add validation for user input.
- Display all employees in a table.
- Add more employee details such as department, email and phone number.
  

