## Student Names: NIYOMWUNGERE Elyse
## Student ID: 28273
## DEPARTMENT: SOFTWARE Engineering
## Course: Database Development with PL/SQL (INSY 8311)
## Instructor: MANIRAGUHA Eric
## Date: 08/10/2025

## Introduction of assignment

In modern database management, efficiency, scalability, and isolation are key requirements. Oracle Database introduced the concept of **Multitenant Architecture**, which allows multiple **Pluggable Databases (PDBs)** to exist within a single **Container Database (CDB)**. This structure enables database administrators to manage many databases as one while maintaining isolation and security for each PDB.

This assignment focuses on creating and managing Pluggable Databases (PDBs) within Oracle. The goal is to understand how to create, open, close, delete, and manage PDBs, as well as how to monitor them using **Oracle Enterprise Manager (OEM)**. Through this practical task, students gain hands-on experience with Oracle’s database container model and basic administrative operations.

## Problem Study / Background

Traditional Oracle databases were standalone, meaning each database instance required its own memory, background processes, and maintenance. As organizations grew and required multiple databases for different applications, managing these separate instances became resource-intensive and complex.

To solve these challenges, Oracle introduced **Multitenant Architecture**, where:

- A single **Container Database (CDB)** hosts multiple **Pluggable Databases (PDBs)**.
- Each PDB acts as an independent database with its own schemas, users, and objects.
- Administrators can create, clone, plug, unplug, and drop PDBs easily, improving flexibility and reducing overhead.

In this assignment, the problem being addressed is how to:

- Create a new PDB for class work (`el_pdb_28273`),
- Create and delete another PDB (`el_to_delete_pdb_28273`) to demonstrate management operations,
- Configure and monitor the environment using **Oracle Enterprise Manager (OEM)**.

---

## Assignment II: Database Creation, Deletion & OEM (with Comments)

### Task 1: Create a New Pluggable Database (PDB)


This screenshot below id for Task 1 – Creating a New Pluggable Database (PDB).
In this screenshot, I connected to the Oracle Database 21c Express Edition as SYSDBA using SQL*Plus.
Then, I created a new PDB named plsql_class2025db with my admin user elyse_plsqlauca_28273 and password 28273.

The commands executed are:

CREATE PLUGGABLE DATABASE plsql_class2025db → to create the PDB.

ALTER PLUGGABLE DATABASE plsql_class2025db OPEN; → to open it for use.

ALTER SESSION SET CONTAINER = plsql_class2025db; → to switch the session into the new PDB.

When you open the screenshot, you’ll see the messages:
“Pluggable database created.”, “Pluggable database altered.”, and “Session altered.”,
which confirm that the PDB was successfully created and opened.
![alt text](./Images/Task1%20Create%20PDB.png)

### Task 2: Create and Delete Another PDB
## Part1
In this screenshot below, I connected as SYSDBA and demonstrated the creation of a temporary pluggable database named EL_to_delete_pdb_28273.

CREATE PLUGGABLE DATABASE → I created the new PDB and assigned it an admin user EL_to_delete_pdb_28273 with password 28273. The file_name_convert parameter was used to generate the new PDB’s datafiles from the pdbseed.
Result: “Pluggable database created”

ALTER PLUGGABLE DATABASE … OPEN → I opened the PDB to make sure it was active and functioning.
Result: Pluggable database altered

ALTER PLUGGABLE DATABASE … CLOSE IMMEDIATE: I closed the PDB immediately, preparing it for permanent deletion in the next step.
![alt text](./Images/Task2%20Create%20&%20Close%20PDB%20to%20Delete”%20(EL_to_delete_pdb_28273).png)

## Part2
In this screenshot, I completed the final step of Task 2 by permanently deleting the temporary pluggable database.

CREATE PLUGGABLE DATABASE … → A new PDB named El_to_delete_pdb_28273 was created with its admin user.
Result: “Pluggable database created”

ALTER PLUGGABLE DATABASE … OPEN → The PDB was opened to confirm that it was functional.
Result: “Pluggable database altered”

ALTER PLUGGABLE DATABASE … CLOSE IMMEDIATE → The PDB was closed immediately, which is required before deletion.
Result: “Pluggable database altered”

DROP PLUGGABLE DATABASE … INCLUDING DATAFILES → This command permanently deleted the PDB El_to_delete_pdb_28273 along with its associated datafiles from storage.
![alt text](./Images/Task2%20Drop%20PDB”%20(EL_to_delete_pdb_28273).png)

---

### Task 3: Oracle Enterprise Manager (OEM)

## Oracle Enterprise Manager (OEM) Dashboard
This screenshot below shows the OEM dashboard under the Tablespace section, displaying system tablespaces like SYSAUX, SYSTEM, TEMP, and UNDOTBS1, along with their sizes and usage.
The database name PLSQL_CLASS2025DB and the connection to OEM through localhost:5500 confirm proper setup.
My user is logged in as SYS, and the green status indicators show that all tablespaces are healthy.
This verifies that OEM is running and connected to the database where I completed Task 1 and Task 2 (PDB creation and deletion).
![alt text](./Images/Task3%20of%20OEM%20%20Tablespace%20(Storage).png)

## OEM Performance Monitoring
This screenshot shows the Performance Hub section in Oracle Enterprise Manager (OEM) for my database PLSQL_CLASS2025DB.
It provides a visual overview of Average Active Sessions over the last hour, using ASH Analytics (Active Session History).
This dashboard helps monitor performance, including CPU usage, I/O, and wait times.
The data confirms that the database instance is running and accessible via OEM.
I captured this after completing Task 1 (PDB creation) and Task 2 (PDB deletion), verifying OEM is correctly configured.
![alt text](./Images/Task3%20ofOEM%20Performance%20Hub.png)


## References

1. Oracle Corporation. (2023).** Oracle Database 19c Multitenant Architecture Concepts and Administration Guide.  
  Retrieved from [https://docs.oracle.com/en/database/oracle/oracle-database/19/multi](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi)

2. Oracle Corporation. (2023).** Oracle Enterprise Manager Cloud Control Documentation.  
  Retrieved from [https://docs.oracle.com/en/enterprise-manager](https://docs.oracle.com/en/enterprise-manager)

3. W3Schools. (2024).** Oracle SQL Tutorial.  
  Retrieved from [https://www.w3schools.com/sql](https://www.w3schools.com/sql)

4. TutorialsPoint. (2024).** Oracle PDB Administration Tutorial.  
  Retrieved from [https://www.tutorialspoint.com/oracle/oracle_pdbs.htm](https://www.tutorialspoint.com/oracle/oracle_pdbs.htm)

5. Stack Overflow. (n.d.).** Community discussions on Oracle PDB creation and deletion errors.  
  Retrieved from [https://stackoverflow.com](https://stackoverflow.com)