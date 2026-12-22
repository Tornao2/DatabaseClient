# Database Client

A desktop database client developed in Java with a JavaFX graphical interface. The application connects to an Oracle Database and provides tools for managing data, executing database operations and working with SQL queries.

## Features

### Basic Mode

Provides predefined operations for managing a cinema database:

- Adding and removing records related to cinemas, rooms, seats, screenings, reservations, employees, movies, reviews, accounts and tickets.
- Updating reservation statuses.
- Displaying seat availability for selected screenings.
- Searching for screenings within a specified date range.
- Counting tickets sold for individual movies.

### CRUD Mode

Provides a more flexible interface for working with database tables and views:

- Creating, reading, updating and deleting records.
- Selecting database tables and views.
- Choosing specific columns to display.
- Filtering records using comparison and range conditions.
- Performing aggregate operations such as COUNT, MIN, MAX, AVG and SUM.
- Grouping query results using GROUP BY.

## Technologies

- Java 23
- JavaFX
- Oracle Database
- JDBC
- PL/SQL
- Maven
- Oracle JDBC Driver

## Database

The application uses an Oracle Database backend. Database operations are performed through JDBC, with additional functionality provided by PL/SQL procedures and views.

The project includes SQL definitions for the database schema, views and procedures used by the application.
