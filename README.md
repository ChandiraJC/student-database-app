# Student Database App
This is a simple Student Database Management system where users can add, delete, update, and view student records.

## Setup Instructions

1. **Install Java** (if not already installed): [https://www.java.com/download/](https://www.java.com/download/)
2. **Install MySQL** (if not already installed): [https://dev.mysql.com/downloads/mysql/](https://dev.mysql.com/downloads/mysql/)
3. **Create the database**:
   - Open MySQL and run:
     ```sql
     CREATE DATABASE studentdb;
     ```
   - Create the `students` table:
     ```sql
     CREATE TABLE students (
       id INT PRIMARY KEY AUTO_INCREMENT,
       name VARCHAR(50),
       age INT,
       grade VARCHAR(5)
     );
     ```
4. **Run the program**:
   - Clone the repository:
     ```bash
     git clone https://github.com/ChandiraJC/student-database-app.git
     ```
   - Navigate to the project folder:
     ```bash
     cd student-database-app
     ```
   - Compile and run (for Java):
     ```bash
     javac Main.java
     java Main
     ```

## Assumptions
- MySQL is running on localhost with default port 3306.
- User has basic understanding of database setup.
- Program runs in the command-line interface (no GUI).
