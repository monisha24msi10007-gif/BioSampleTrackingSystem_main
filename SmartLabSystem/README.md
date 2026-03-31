# 🧬 Bio Sample Tracking System

## Bring Your Own Project (BYOP) – Programming in Java (CSE2006)

---

## 1. Introduction

In biotechnology laboratories and academic environments, biological samples such as blood, tissue, and microbial cultures are frequently handled. These samples are often recorded manually in notebooks or spreadsheets, which leads to inefficiencies, misplacement of data, and difficulty in tracking sample status over time.

This project aims to develop a **Bio Sample Tracking System**, a Java-based application that digitizes the management of biological samples using database integration.

---

## 2. Real-World Problem

During lab sessions, it is observed that:

* Sample records are maintained manually
* Data retrieval is slow and inefficient
* Errors occur due to duplication or mismanagement
* There is no centralized system for tracking sample status

This creates a need for a **reliable, digital tracking system**.

---

## 3. Proposed Solution

The Bio Sample Tracking System provides:

* Digital storage of sample records
* Easy retrieval and updates
* Efficient management using database connectivity
* A user-friendly interface for performing operations

---

## 4. Objectives

* To develop a system for tracking biological samples
* To apply Java programming concepts in a real-world scenario
* To implement database operations using JDBC
* To improve efficiency and reduce manual errors

---

## 5. Technologies Used

* Java (Core Programming)
* MySQL Database
* JDBC (Java Database Connectivity)
* Object-Oriented Programming Concepts

---

## 6. Methodology

The project is developed using a modular approach:

1. Requirement Analysis
2. System Design
3. Implementation
4. Testing and Debugging

The system is divided into:

* Model Layer
* Service Layer
* Database Layer
* User Interface Layer

---

## 7. System Design

### 7.1 Class Diagram (Conceptual)

Classes used:

* Sample
* SampleService
* DBConnection
* Main

### 7.2 Database Design

Table: **samples**

| Field           | Type    | Description             |
| --------------- | ------- | ----------------------- |
| sampleId        | INT     | Unique ID (Primary Key) |
| sampleType      | VARCHAR | Type of sample          |
| collectionDate  | VARCHAR | Date of collection      |
| storageLocation | VARCHAR | Storage location        |
| status          | VARCHAR | Current status          |

---

## 8. Implementation Details

### 8.1 Key Functionalities

* Add Sample
* View Samples
* Update Sample Status
* Delete Sample

### 8.2 Java Concepts Used

* Classes and Objects
* Encapsulation
* Exception Handling
* JDBC for database operations
* User input using Scanner

---

## 9. Key Decisions

* Used MySQL for persistent storage instead of files
* Used modular structure for better code organization
* Used menu-driven interface for simplicity

---

## 10. Challenges Faced

* Establishing JDBC connection
* Handling SQL exceptions
* Managing user input errors
* Debugging runtime issues

---

## 11. Results

The system successfully:

* Stores sample data in database
* Retrieves and displays records
* Updates and deletes records efficiently

---

## 12. Evaluation Mapping

| Criteria           | How Project Satisfies        |
| ------------------ | ---------------------------- |
| Real-world problem | Lab sample tracking          |
| Course relevance   | Uses OOP, JDBC, I/O          |
| Code quality       | Modular and structured       |
| Documentation      | Detailed report + README     |
| Usability          | Simple menu-driven interface |

---

## 13. Future Enhancements

* GUI using Java Swing or JavaFX
* File export using I/O streams
* Multithreading for background tasks
* Authentication system

---

## 14. Conclusion

The Bio Sample Tracking System demonstrates how Java programming can be applied to solve real-world problems efficiently. It integrates key concepts such as OOP, database connectivity, and exception handling to create a functional and scalable application.

---

## 15. Learning Outcomes

* Practical implementation of Java concepts
* Understanding of JDBC and databases
* Improved problem-solving skills
* Experience in real-world application development

---

## 16. References

* Oracle Java Documentation
* MySQL Documentation
* Course Material (CSE2006 Programming in Java)

---

**Submitted by:** Monisha
**Course:** Programming in Java
**Institution:** VIT Bhopal
