# Flask User Management Application

## Setup Instructions

1. Install Python 3.x
2. Install dependencies:

pip install flask mysql-connector-python

3. Create MySQL database:

CREATE DATABASE users;

4. Create table:

CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100),
    role VARCHAR(50)
);

5. Run the application:

python app.py

Application runs on:
http://127.0.0.1:5000

## Routes

/hello – Returns Hello World  
/users – Displays all users  
/new_user – Add new user  
/users/<id> – View specific user  

## Git Workflow

- Created branch `assignment`
- Implemented features
- Pushed to GitHub
- Created Pull Request to main branch