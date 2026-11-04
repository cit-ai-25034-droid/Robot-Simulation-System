# Robot Simulation System

## Project Description
Robot Simulation System is a console-based C++ program that simulates the
management of different types of robots. The user can create cleaning robots
and delivery robots, assign them tasks, monitor their battery levels, and
recharge them through a simple text menu. The project is built using
Object-Oriented Programming principles.

## Project Objectives
- Apply the OOP concepts studied in class in a practical program.
- Model real-world entities (robots) using classes and objects.
- Show how inheritance reduces code duplication through a base class.
- Build a functional program with a clear user interface.

## Classes
- **Robot** (base class): stores the robot's ID, name, and battery level, and
  provides charging and information display.
- **CleaningRobot** (derived from Robot): cleans areas, with normal and deep
  cleaning modes.
- **DeliveryRobot** (derived from Robot): loads packages within a weight limit
  and delivers them.

## OOP Concepts Applied
- **Classes and Objects:** `Robot`, `CleaningRobot`, `DeliveryRobot`.
- **Encapsulation:** data members are private or protected and accessed
  through getters and setters.
- **Constructors and Destructors:** several constructors in `Robot`, and
  destructors that print a message when an object is destroyed.
- **Inheritance:** `CleaningRobot` and `DeliveryRobot` inherit from `Robot`.
- **Function Overloading:** `charge()` / `charge(int)`, `clean(int)` /
  `clean(int, bool)`, `loadPackage(item)` / `loadPackage(item, weight)`.
- **Access Modifiers:** `private` (id), `protected` (name, battery), and
  `public` (interface methods).
- **Polymorphism:** (add this after the lesson).

## How to Compile and Run
```
g++ -std=c++11 -Iinclude src/*.cpp -o robotsim
./robotsim
```
On Windows, run `robotsim.exe` instead.

## Project Structure
```
include/   header files (.h)
src/       source files (.cpp)
Makefile
README.md
```
