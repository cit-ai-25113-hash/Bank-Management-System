# Bank Management System

## Project Description
The Bank Management System is a simple C++ application designed to manage bank accounts. It allows users to create accounts, view account information, deposit money, withdraw money, search for accounts, and transfer money between accounts.

## Project Features
- Create a new bank account.
- Display all bank accounts.
- Search for an account by account number.
- Deposit money into an account.
- Withdraw money from an account.
- Transfer money between accounts.
- Display account balance.

## Object-Oriented Programming Concepts
This project uses the following OOP concepts:

1. **Classes and Objects:** Used to organize the program.
2. **Encapsulation:** Protects account data using private and protected access modifiers.
3. **Constructors:** Initialize account information.
4. **Destructors:** Release dynamically allocated account objects.
5. **Inheritance:** The SavingsAccount class inherits from the Account class.
6. **Polymorphism:** The virtual display function is overridden in the derived class.
7. **Function Overloading:** The deposit function has two different versions.
8. **Access Modifiers:** Public, private, and protected are used to control data access.

## Classes Used

### 1. Account Class
Stores account information such as account number, owner name, and balance.

### 2. SavingsAccount Class
Inherits from the Account class and represents a savings account.

### 3. Bank Class
Manages all bank accounts and performs banking operations.

## Requirements
- C++ Compiler
- C++11 or later
- Visual Studio Code or Code::Blocks

## How to Run
1. Copy the source code into a file named `main.cpp`.
2. Open the project using a C++ compiler.
3. Compile and run the program.

## How to Use
1. Run the program.
2. Choose an option from the main menu.
3. Enter the required information.
4. Follow the instructions displayed on the screen.
5. Choose 0 to exit the program.

## Important Notes
- This project is designed for educational purposes.
- Account information is stored temporarily in memory.
- Data will be lost when the program is closed.
- This project is not intended for real banking operations.

## Author
**Student Name:** Write Your Name Here

## Programming Language
C++
