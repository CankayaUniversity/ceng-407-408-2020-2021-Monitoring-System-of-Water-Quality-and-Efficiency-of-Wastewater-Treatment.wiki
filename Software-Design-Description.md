**Version 1.0**, 25 December 2020

**Acquirer:** The Ministry of Environment and Urban Planning

**Prepared By:**
- Abdulkerim GÜVEN
- Alp ÖZEREN
- Mustafa Kayhan ARICAN
- Oğuzhan SALTIK

# Table of contents

- [Table of contents](#table-of-contents)
- [Introduction](#introduction)
  - [Purpose](#purpose)
  - [Scope](#scope)
  - [Glossary](#glossary)
  - [Overview](#overview)
- [Design Considerations](#design-considerations)
  - [Approach](#approach)
  - [Tools Used](#tools-used)
  - [Constraints](#constraints)
  - [Assumptions and Dependencies](#assumptions-and-dependencies)
- [Architecture](#architecture)
  - [Software Architecture](#software-architecture)
  - [Hardware Architecture](#hardware-architecture)
- [System Interfaces](#system-interfaces)
  - [External System Interfaces](#external-system-interfaces)
- [User Interface Design](#user-interface-design)
  - [Screen Definitions](#screen-definitions)
    - [Login](#login)
    - [Decision Maker](#decision-maker)
    - [Data Entry Operator](#data-entry-operator)
    - [Admin](#admin)
- [Process Design](#process-design)
  - [Use Cases](#use-cases)
    - [Administrator Use Case](#administrator-use-case)
    - [Data Entry Operator Use Case](#data-entry-operator-use-case)
    - [Decision Maker Use Case](#decision-maker-use-case)
  - [Sequence Diagrams](#sequence-diagrams)
    - [Administrator Scenario Sequence Diagram](#administrator-scenario-sequence-diagram)
    - [Monitoring Scenario Sequence Diagram](#monitoring-scenario-sequence-diagram)
    - [Data Entry Scenario Sequence Diagram](#data-entry-scenario-sequence-diagram)
- [Database Design](#database-design)
  - [Table Definitions](#table-definitions)
    - [User](#user)
    - [Reading](#reading)
    - [Location](#location)
    - [Reading Type](#reading-type)
  - [ER Diagram](#er-diagram)
- [References](#references)


Introduction
============

Purpose
-------

The Water Quality Prediction and Monitoring System aims to visualize and
predict water quality parameters from a given water sample. Collected
data from various different rivers, seas, lakes and underwater sources
are uploaded to the database by data entry operators. Using the
collected data, future values of water quality parameters will be
predicted and visualised along with the present parameter readings for
use by the decision makers.

Scope
-----

The scope of this document is to elucidate the essential components of
the system. Existing data structure of administrator, data entry
operator and decision maker defined on SRS document will be used [1].
This document comprises WQPMS design principles with its specifications,
functionalities and meanings.

Glossary
--------

|            |                                                |
|------------|------------------------------------------------|
| The Agency | The Ministry of Environment and Urban Planning |
| WQPMS      | Water Quality Prediction and Monitoring System |
| WQP        | Water Quality Prediction                       |
| ML         | Machine Learning                               |
| GUI        | Graphical User Interface                       |

Overview
--------

- In the “Design Considerations” section, tools used while designing the system and why we decided to use them are explained.

- “Architecture” section includes software and hardware architecture diagrams.

- In the “System Interfaces” section, information about the database and application framework is given.

- “User Interface Design” section includes figures and their explanations about GUI design.

- “Process Design” section has use case and sequence diagrams for each type of user.

- “Database Design” section includes an ER diagram of the database and explanations of fields in tables.

Design Considerations
=====================
Approach
----------
- Data will be broken into several different categories depending on water quality parameters, location and name of the sample that was taken from a specific water source.
- Attributes listed above that belong to each data sample will be stored in the database.
- Administrators will be able to add new parameters to be entered by the Data Entry Operators.
- The specific ML algorithm that will be used is going to be decided upon reviewing similar projects and research papers.
- The ML algorithm that achieves the highest accuracy, precision, recall and F1 score will be used for the prediction.
- User selected water quality parameters of a sample will be visualized as bar-charts line-charts or tables.


Tools Used
----------

- React will be used for front-end programming. React helps to building user interfaces or UI components.

- React-Bootstrap will be used for design of the webpage. React-Bootstrap saves a lot of time in terms of designing the site.

- Chart.js will be used to generate box plots and other graphs.

- Django web framework will be used for back-end programming. Django provides useful features such as easy communication with the database, generating web pages from template files and so on.

- PostgreSQL will be used for persistent data storage. The database connection is handled by Django.

- Docker will be used for distributing the WQPMS to the Agency’s servers as an image that needs a minimal amount of work to set up.

- Python and Tensorflow will be used for training and deploying Machine Learning and Deep Learning models to predict future values of water quality parameters.

Constraints
-----------

Data Entry Operator should not be able to see previously entered data.

Assumptions and Dependencies
----------------------------

There are no assumptions nor dependencies for the design of WQPMS.

Architecture
============

Software Architecture
---------------------

<figure>
  <img src="sdd_images/sw_arch.png" alt="Software Architecture" style="width:100%">
  <figcaption>Figure 1: Software Architecture</figcaption>
</figure>


Hardware Architecture
---------------------

<figure>
  <img src="sdd_images/hw_arch.png" alt="Hardware Architecture" style="width:100%">
  <figcaption>Figure 2: Hardware Architecture</figcaption>
</figure>

System Interfaces
=================

For persistent data storage, the system uses PostgreSQL 13.1. Django
framework version 3.1 is used to serve web pages and communicate with
the database. The system will be distributed with a SQL definition file
detailing the first configuration of data tables that will be used to
configure the persistent data storage by the administrator at the
agency.

External System Interfaces
--------------------------

There are no external system interfaces needed.

User Interface Design
=====================

Water Quality Monitoring and Prediction System is a web-based
recommendation system that has 3 different types of user. Decision
Maker, Data Entry Operator and Admin. Therefore, system will include 3
different interfaces:

- An interface of visualizing and predicting data for only Decision Makers to see.

- An interface of entering data for only Data Entry Operators to see.

- An interface of managing users for Admin.

Screen Definitions
------------------

### Login

The WQPMS is only reachable with a registered account. Accounts contain
a username and a password. There are two input areas for that purpose
and a button to log in. Accounts can only be created by an
administrator. Therefore, there is no “Create a User” button. The logo
and the name of the system which is “Water Quality Prediction and
Monitoring System” is shown in the login page top of the input boxes.

<figure>
  <img src="sdd_images/login_page.png" alt="login page screenshot" style="width:100%">
  <figcaption>Figure 3: Login Page</figcaption>
</figure>

### Decision Maker 

<figure>
  <img src="sdd_images/decision_maker_page.jpg" alt="Decision Maker screenshot" style="width:100%">
  <figcaption>Figure 4: Decision Maker Page After Successful Login</figcaption>
</figure>

Decision Maker page is a single page that has 3 parts. Nav-bar, Search container, Graph container.

First part is the nav-bar at the top of the page. There are the logo and “WQMP” on the left of the nav-bar and when clicked, it should clear the search container, graphs and return the welcome page as shown in figure 1. On the right of the nav-bar there is a button “Log out”. When clicked the system should return to the login page and the user should be logged out. Between logo and the logout button there are 4 water source types. After selecting one of the water types, search container will show up. Each one of the dropdown list options should be part of the selected water type. 

The second part is the search box between the nav-bar and the graph box. In order to see the graph, table or the predicted value, decision makers must select the water source, region, location, value and the year. 

When “Akarsu” is clicked, options of the “Bolge” should be only the river locations. After selecting location, options of the “Yer” should be only the places that inside selected location. “Parametre” contains only parameters that are tested according to the water source type. Also, decision makers can select the option “Hepsi” inside “Parametre” for system to draw graph of all parameters in selected year. “Yıl” options will contain from 2005 to present year if there are recorded data.

Below dropdown lists there are button group. Button group contains “Bar”, “Çizgi”, “Tablo” and “Tahmin” buttons. “Bar” button will draw the bar-chart with selected values. “Çizgi” button will draw the line-chart with selected values. “Tablo” will bring the data in table from the first month to the last month of the selected year. “Tahmin” button will draw a bar-chart with predicted value at the end with a label that shows which values are predicted.

The third part is the graph container. System should draw the graph or show a table in this container. In order to read and understand the data graph, there should be a reference range of the water quality classes that shows which value is in which class. This reference range may be a horizontal line in the chart or a table next to the chart. There should also be a button for exporting the graph or table as an image or pdf.

### Data Entry Operator

<figure>
  <img src="sdd_images/deo_page.png" alt="DEO screenshot" style="width:100%">
  <figcaption>Figure 5: Data Entry Operator Page With Selected “River” to Enter Data</figcaption>
</figure>

The Data Entry Operator page is also a single page with 3 parts.
Nav-bar, Water Source Selection, Data Entry Box. After the Data Entry
Operator logged in to the system, there should be the nav-bar at the top
of the page and the water source selection box.

The Nav-bar should be at the top of the page with similar features in
Decision Maker Page. There are the logo and name of the system at the
left of the nav-bar and “Logout” button at the right of the nav-bar.

The Water Source Selection part only contains a selection box. Data
Entry Operators should select between the options “River”, “Waste
Water”, “Sea”, “Lake”. After selection of the water source, the system
brings the data entry box.

The Data Entry Box part will change according to the selected water
source. The input may change between different water sources. Therefore,
the system should bring predetermined data entry boxes. Also, in order
to prevent wrong input all the inputs should be checked to see the
entered value is between the determined interval. If it is not in the
given internal system should give warning about it that shows the
acceptable interval. After every data has been entered correctly, the
Data Entry Operator clicks the “Enter Data” button in the bottom of the
data entry part.

### Admin

Admin interface is automatically generated by Django. Since it is
automatically generated, it is subject to constant change. Admin page may be able to select and show raw data and make changes.

Process Design
==============

Use Cases
---------

### Administrator Use Case

**Actor** : Administrator

**Use Case:**

- Manage Users
    - Create User
    - Delete User
- Manage User Permissions
- Update Data

**Diagram:**

<figure>
  <img src="sdd_images/man_usecase.png" alt="Management Use Case" style="width:100%">
  <figcaption>Figure 6: Management System Use Case Diagram</figcaption>
</figure>

**Brief Description:**

Figure 6 shows the management system use case diagram. The administrator
has authority to manage the system. Administrators are able to add and
delete users and manage user permissions.

**Initial Step by Step Description:**

- Users can not register.
- Administrators are able to create users.
- Administrators can give users specific permissions and prohibitions.
    - Administrators can assign the user to the data entry operators group or decision makers group.
- Administrators can delete users.
- Administrators may update data.
    - Administrators may add new locations.
    - Administrators may change the existing values.
    - Administrators may delete the locations.

### Data Entry Operator Use Case

**Actor**: Data Entry Operator

**Use Case:**

- Enter Data
    - Validation
    - Save to Database

**Diagram:**

<figure>
  <img src="sdd_images/deo_usecase.png" alt="Data Entry Use Case" style="width:100%">
  <figcaption>Figure 7: Data Entry System Use Case Diagram</figcaption>
</figure>

**Brief Description:**

Figure 7 shows the data entry system use case diagram. Data entry
operators do not have the same permissions as Decision Makers, therefore
they can only enter data in appropriate format to aid decision making.

**Initial Step by Step Description:**

- Data entry operator can insert data to system
    - If data is not entered in the proper format, a request will be sent to a user to enter the data in proper format.
    - If data is in proper format, data can be inserted to the database.

### Decision Maker Use Case

**Actor:** Decision Maker

**Use case:**

- Visualize Data
    - Show Graph
        - Export
    - Show Table
        - Export
    - Show Predicted Graph
        - Export

**Diagram:**

<figure>
  <img src="sdd_images/decision_usecase.png" alt="Decision Maker Use Case" style="width:100%">
  <figcaption>Figure 8: Decision Maker Use Case</figcaption>
</figure>

**Description:** Decision Makers are allowed to use the system for
visualizing selected samples. The graph of a sample includes, time,
water quality parameters and prediction results of the selected sample.
As you can see in Figure 8, Decision Makers select which graph they want
to see. The system displays the actual and predicted results of a
sample. Also, the reports can be exported.

**Initial Step by Step Description:**

- Decision Maker log in to the system with username and password.
- The Decision maker can select Visualize Data.
    - The Decision maker can choose parameters to see the graph.
        - These parameters can be a place, time and value.
        - If Decision Maker selects “Bar”:
            - The system shows a bar-chart value over time.
            - The graph can be exported as an image or pdf.
        - If Decision Maker selects “Line”:
            - The system shows a line-chart value over time.
            - The graph can be exported as an image or pdf.
        - If Decision Maker selects “Table”:
            - The system shows a table of selected place and time.
            - The graph can be exported as an image or pdf.
        - If Decision Maker selects “Predicted Graph”:
            - The system shows a bar-chart value over time that ends with predicted value.
            - The graph can be exported as an image or pdf.

Sequence Diagrams
-----------------

###  Administrator Scenario Sequence Diagram

<figure>
  <img src="sdd_images/admin_sequence.png" alt="Administrator Scenario Sequence Diagram" style="width:100%">
  <figcaption>Figure 9: Administrator Scenario Sequence Diagram</figcaption>
</figure>


### Monitoring Scenario Sequence Diagram

<figure>
  <img src="sdd_images/monitoring_sequence.png" alt="Monitoring Scenario Sequence Diagram" style="width:100%">
  <figcaption>Figure 10: Monitoring Scenario Sequence Diagram</figcaption>
</figure>


### Data Entry Scenario Sequence Diagram

<figure>
  <img src="sdd_images/deo_sequence.png" alt="Data Entry Scenario Sequence Diagram" style="width:100%">
  <figcaption>Figure 11: Data Entry Scenario Sequence Diagram</figcaption>
</figure>


Database Design
===============

There are 4 tables in the planned database of the system. The tables are
User, Reading, Location and Reading Type. Their content is explained in
their respective table definition sections.

Table Definitions
-----------------

### User

| **Field**     | **Type**      | **Description**                                    |
|---------------|---------------|----------------------------------------------------|
| id            | AutoField     | Auto generated positive integer id for table entry |
| email         | EmailField    | Email address for the user                         |
| first_name    | CharField     | First name of the user                             |
| last_name     | CharField     | Last name of the user                              |
| username      | CharField     | Username of the user                               |
| password      | CharField     | Password of the user                               |
| last_login    | DateTimeField | Last login time                                    |
| is_dmaker     | BooleanField  | True if user is a decision maker                   |
| is_dataent    | BooleanField  | True if user is a data entry operator              |
| is_superuser  | BooleanField  | True if user is an administrator                   |

### Reading

| **Field**             | **Type**       | **Description**                                    |
|-----------------------|----------------|----------------------------------------------------|
| id                    | AutoField      | Auto generated positive integer id for table entry |
| added_by              | ForeignKey(id) | FK to User table                                   |
| location              | ForeignKey(id) | FK to Location table                               |
| reading_type          | ForeignKey(id) | FK to ReadingType table                            |
| date                  | DateField      | The date that reading has been taken               |
| reading_string_value  | TextField      | The reading in string format                       |
| reading_value         | FloatField     | The reading in floating point format, if possible  |

### Location

| **Field**   | **Type**             | **Description**                                    |
|-------------|----------------------|----------------------------------------------------|
| id          | AutoField            | Auto generated positive integer id for table entry |
| bolge_adi   | CharField            | The general location name                          |
| numune_adi  | CharField            | The code for a reading taken at this location      |
| yer         | CharField            | Specific location                                  |
| utm_x       | PositiveIntegerField | Universal Transverse Mercator x coordinate         |
| utm_y       | PositiveIntegerField | Universal Transverse Mercator y coordinate         |

### Reading Type

| **Field**  | **Type**   | **Description**                                    |
|------------|------------|----------------------------------------------------|
| id         | AutoField  | Auto generated positive integer id for table entry |
| name       | CharField  | Can be “pH”, “Toplam Koliform”, etc.               |
| max_value  | FloatField | Maximum value for a reading of this type           |
| min_value  | FloatField | Minimum value for a reading of this type           |

ER Diagram
----------

<figure>
  <img src="sdd_images/er_diagram.png" alt="ER Diagram" style="width:100%">
  <figcaption>Figure 12: ER Diagram</figcaption>
</figure>


References
==========

- [1] "CankayaUniversity, Ceng-407-408-2020-2021 - Monitoring System of Water Quality and Efficiency of Wastewater Treatment", *GitHub*, 2020. [Online]. Available:
https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Monitoring-System-of-Water-Quality-and-Efficiency-of-Wastewater-Treatment/wiki/Software-Requirement-Specification. [Accessed: 22-Dec-2020].
