# Expense Tracker Application

A simple Expense Tracker web application built using Spring Boot, Thymeleaf, JPA, and MySQL.

## Features
- Add, edit, delete expenses
- View all expenses
- Calculate total expense amount
- Server-side rendered UI using Thymeleaf

## Tech Stack
- Java
- Spring Boot
- Spring MVC
- Spring Data JPA
- Thymeleaf
- MySQL
- Maven

## Project Structure
- Controller → handles web requests
- Service → business logic
- Repository → database access
- Thymeleaf → UI rendering

## How to Run
1. Clone the repository
2. Create a MySQL database:
   ```sql
   CREATE DATABASE expense_tracker;
3. Set environment variables:

4. export DB_USERNAME=your_db_username
   export DB_PASSWORD=your_db_password


5. Run the application:

   ./mvnw spring-boot:run


Open browser:
http://localhost:8080