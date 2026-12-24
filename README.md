🤖 Smart Robot Management System

<p align="center">
  <strong>A C++ Object-Oriented Programming Project</strong>
</p><p align="center">
  🤖 Robot Management • 🔋 Battery Control • 🧹 Cleaning • 📦 Delivery
</p>---

🌟 About The Project

The Smart Robot Management System is a console-based C++ application designed to manage different types of robots.

The system allows users to create robots, monitor their battery levels, perform cleaning tasks, manage package deliveries, and recharge robots.

This project demonstrates the practical use of Object-Oriented Programming (OOP) concepts in C++.

✨ Features

- 🤖 Add Robots: Create cleaning and delivery robots.
- 🧹 Cleaning System: Clean specific areas with normal or deep cleaning modes.
- 📦 Package Management: Load packages with weight limits.
- 🚚 Delivery System: Deliver packages using battery power.
- 🔋 Battery Management: Recharge batteries fully or by a specific amount.
- 📊 Robot Information: Display robot status, battery level, and activities.
- 🔢 Automatic IDs: Assign a unique ID to every robot.

🏗️ Project Structure

The project contains three main classes:

Class| Description
🤖 Robot| The base class containing common robot properties and functions.
🧹 CleaningRobot| A derived class responsible for cleaning tasks.
📦 DeliveryRobot| A derived class responsible for package delivery.

🧠 OOP Concepts Used

This project applies several important C++ concepts:

- Inheritance: CleaningRobot and DeliveryRobot inherit from Robot.
- Encapsulation: Private and protected members control data access.
- Function Overloading: Different versions of charge(), clean(), and loadPackage().
- Templates: A template function is used to select robots.
- Constructors: Initialize robot objects.
- Destructors: Display a message when robots are destroyed.
- Dynamic Memory Allocation: Create and delete robot objects using "new" and "delete".
- Vectors: Store and manage robot objects.

⚙️ Technologies

- 💻 Programming Language: C++
- 🛠️ Programming Concept: Object-Oriented Programming
- 📚 Standard Library: iostream, string, vector

🎮 How To Use

When you run the program, a menu appears with the following options:

1. Add Cleaner
2. Add Courier
3. Show All Robots
4. Clean an Area
5. Load a Package
6. Deliver a Package
7. Charge a Robot
8. Exit

Choose an option and follow the instructions displayed on the screen.

🎯 Project Goal

The main goal of this project is to apply C++ programming concepts in a practical example by building a simple system that manages multiple robot types and their activities.

---

<p align="center">
  🤖 <strong>Smart Robot Management System</strong>
</p><p align="center">
  Made with ❤️ using C++
</p>
