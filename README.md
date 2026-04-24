## Inventory Management System 
<sup>Now that I look back to the codebase after a few years being a Software Engineer, it feels like a nightmare to me! I broke every rules SOLID suggests like a king! Thanks for understanding! LOL</sup>

[![forthebadge](https://forthebadge.com/images/badges/contains-cat-gifs.svg)](https://forthebadge.com)

**Multi-user, RDBMS system for inventory management**
<br>Worked on this project for my RDBMS course in DIU 

**Tech Stack**
<br>JavaFX, MySQL


**Environment**
- Intellij Idea
- MySQL Workbench 8 on Legacy Mode
- JDK 8 originally, or a modern JDK with OpenJFX
- Gluon Scene Builder

## Installation
1. Make sure **MySQL** is installed properly and running at port **3306** with username **'root'** and password **'root'** 
2. <code>git clone https://github.com/afifaniks/InventorySystem.git</code>
3. Open **MySQL Workbench** and login to your root account
4. From **File** menu click **Open SQL Script**
5. Navigate to: <code>../InventorySystem/sql</code> and select <code>inventory.sql</code> file
6. From **Query** menu select **Execute All** and wait till it finishes
7. Navigate to <code>InventorySystem/jar/</code>
8. Open CMD/Terminal and type: <code>java -jar InventorySystem.jar</code>
9. You're all set!

## Running With Newer JavaFX
This repository now includes a Gradle build for modern OpenJFX so it can be moved off the old Java 8 packaging model.

1. Install a recent JDK such as **Java 21**
2. Install **Gradle** or import the project into IntelliJ as a Gradle project
3. Ensure MySQL is running and the app's database settings match [src/main/java/others/DBConnection.java](/Users/srishanth/Desktop/InventorySystem-master/src/main/java/others/DBConnection.java:1)
4. Run: <code>gradle run</code>

Notes:
- The legacy JFoenix and icon libraries were replaced by small in-repo compatibility classes so the app can compile against current OpenJFX without those old Java 8-only jars.
- The current shell environment used for this migration did not have Gradle or a JavaFX runtime installed, so the GUI could not be launched here after the source changes alone.
 
**Watch this video for more:**
[https://youtu.be/Q35IDSXXz3Y](https://youtu.be/Q35IDSXXz3Y)

## Features
- Dashboard
- Multi-level Access Privilege
- Auto Due Update
- Elegant UI and Robust Visualization
- Relational Database Oriented System
- Multi-threaded


## CAUTION
- MySQL Workbench should be installed in port **3306** with username **'root'** and password **'root'**
- **JDK 1.8** should be installed and available to system path


## Project Skeleton
UML Class Diagram:

![UML](images/diagrams/simplified-uml.png)

Databse Schema:

![EER Diagram](images/diagrams/schema.png)

Prototypes:

![Dashboard](images/prototypes/Dashboard.png)

![Dashboard](images/prototypes/Customers.png)

**For any query contact through: https://afifaniks.github.io** 

