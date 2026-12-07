# 🏨 Hotel Reservation System – Java Inheritance

## 📌 Project Description
Hotel Reservation System is a Java-based application developed using **BlueJ IDE** as part of an Object-Oriented Programming (OOP) project.
This project implements the concept of **Inheritance (Class Inheritance)** to organize hotel reservation data and integrates a MySQL database to support data storage and management.
The application is designed to manage hotel reservation-related information through Java classes and database connectivity.

## 🛠️ Technologies Used
- **Java** – Main programming language.
- **BlueJ IDE** – Java development environment.
- **MySQL** – Relational database management system.
- **JDBC** – Java Database Connectivity.
- **MySQL Connector/J 8.2.0** – MySQL database driver.

## 🧩 OOP Concepts
### Inheritance
Implements inheritance to establish relationships between parent and child classes, allowing classes to inherit attributes and methods.
### Class and Object
Uses Java classes and objects to represent different components of the hotel reservation system.
### Database Integration
Uses JDBC to establish a connection between the Java application and MySQL database.

## 📂 Project Structure

reservasihotel-inheritance/
│
├── libraries/
│   ├── mysql-connector-j-8.2.0.jar
│   └── sqlitejdbc-v053.jar
│
├── reservasihotel/
│   ├── Fasilitas.java
│   ├── Main.java
│   ├── Tamu.java
│   ├── dataTamu.java
│   ├── koneksi.java
│   ├── tipeTamu.java
│   ├── package.bluej
│   └── *.ctxt
│
├── reservasi.sql
├── .gitattributes
└── README.md

## 🗄️ Database
The project includes an SQL file (`reservasi.sql`) for the database setup.
MySQL connectivity is implemented using JDBC and MySQL Connector/J.

## 🚀 How to Run
1. Clone this repository:
   git clone https://github.com/mriizkifadillah/reservasihotel-inheritance.git
2. Install Java Development Kit (JDK).
3. Install BlueJ IDE.
4. Install and run MySQL Server.
5. Import `reservasi.sql` into MySQL.
6. Make sure MySQL Connector/J is available in the project libraries.
7. Open the project using BlueJ.
8. Compile the Java classes.
9. Run the `Main` class.

## 📚 Learning Objectives
- Understanding Java programming fundamentals.
- Implementing Object-Oriented Programming.
- Applying Inheritance in Java.
- Understanding class relationships.
- Connecting Java applications with MySQL databases using JDBC.
- Managing structured data using relational databases.

## 👨‍💻 Author
**Muhammad Rizki Fadillah**

GitHub: [@mriizkifadillah](https://github.com/mriizkifadillah)

---

*This project was developed for educational purposes to demonstrate Java Inheritance and MySQL Database Integration.*
