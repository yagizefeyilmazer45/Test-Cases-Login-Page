# Test Cases – Login Page

This repository contains a simple, single-page Login UI developed for a software testing school project. The project demonstrates frontend form validation, basic security measures, and boundary value testing using HTML, CSS, and Vanilla JavaScript.

## 🚀 Features & Test Cases Implemented

The application successfully handles the following test scenarios:

**Student Name:**  Yağız Efe Yılmazer
* **Student ID:**  22314904

## 🔑 System Credentials
To test a valid login scenario, please use the following credentials:
* **Username:** `admin`
* **Password:** `admin1234`

### Task 1: Login Page Test Cases
* **TC_01 (Valid Login):** Successful login redirection simulation.
* **TC_02 (Invalid Login):** Displays "Invalid credentials" error for wrong inputs.
* **TC_03 (Empty Fields):** Displays "Fields cannot be empty" validation message if inputs are left blank.
* **TC_04 (SQL Injection):** Blocks login attempts and shows an error if the username exactly matches `' OR '1'='1`.

### Task 2: Boundary Value Testing (Password Length)
The system checks if the password is between 8 and 12 characters before verifying credentials:
* **TC_BV_01:** Rejects passwords with 7 or fewer characters (Below minimum boundary).
* **TC_BV_02:** Accepts passwords with exactly 8 characters (Minimum boundary).
* **TC_BV_03:** Accepts passwords with exactly 12 characters (Maximum boundary).
* **TC_BV_04:** Rejects passwords with 13 or more characters (Above maximum boundary).

## 🛠️ Technologies Used
* HTML5
* CSS3
* Vanilla JavaScript

## 💻 How to Run
Since this is a vanilla frontend project, no installation or build process is required. 
1. Clone this repository or download the files.
2. Open the `index.html` file directly in any modern web browser.
