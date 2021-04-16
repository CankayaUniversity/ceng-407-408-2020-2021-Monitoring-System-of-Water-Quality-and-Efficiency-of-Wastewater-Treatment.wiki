Table of Contents
=================

[<span class="underline">Introduction</span>](#section)

> [<span class="underline">Version Control</span>](#version-control)
>
> [<span class="underline">Overview</span>](#overview)
>
> [<span class="underline">Scope</span>](#scope)
>
> [<span class="underline">Terminology</span>](#terminology)

[<span class="underline">Features To Be
Tested</span>](#features-to-be-tested)

> [<span class="underline">Graphical User Interface
> (GUI)</span>](#graphical-user-interface-gui)
>
> [<span class="underline">Administrator Mode
> (AD)</span>](#administrator-mode-ad)
>
> [<span class="underline">Data Entry Operator Mode
> (DE)</span>](#data-entry-operator-mode-de)
>
> [<span class="underline">Decision Maker Mode
> (DM)</span>](#decision-maker-mode-dm)

[<span class="underline">Item Pass/Fail
Criteria</span>](#item-passfail-criteria)

> [<span class="underline">Exit Criteria</span>](#exit-criteria)

[<span class="underline">References</span>](#references)

[<span class="underline">Test Design
Specifications</span>](#test-design-specifications)

> [<span class="underline">Graphical User
> Interface</span>](#graphical-user-interface)
>
> [<span class="underline">Subfeatures to be
> tested</span>](#subfeatures-to-be-tested)
>
> [<span class="underline">Login Button
> (UI.LG.BT)</span>](#login-button-ui.lg.bt)
>
> [<span class="underline">Test Cases</span>](#test-cases)
>
> [<span class="underline">Decision Maker
> Mode</span>](#decision-maker-mode)
>
> [<span class="underline">Subfeatures to be
> tested</span>](#subfeatures-to-be-tested-1)
>
> [<span class="underline">Navbar Logo and WQPMS
> (DM.NVB.LG)</span>](#navbar-logo-and-wqpms-dm.nvb.lg)
>
> [<span class="underline">Navbar Logout Button
> (DM.NVB.LO)</span>](#navbar-logout-button-dm.nvb.lo)
>
> [<span class="underline">Navbar Akarsu Button
> (DM.NVB.AK)</span>](#navbar-akarsu-button-dm.nvb.ak)
>
> [<span class="underline">Navbar Deniz Button
> (DM.NVB.DN)</span>](#navbar-deniz-button-dm.nvb.dn)
>
> [<span class="underline">Navbar Göl Button
> (DM.NVB.GL)</span>](#navbar-göl-button-dm.nvb.gl)
>
> [<span class="underline">Navbar Arıtma Button
> (DM.NVB.AR)</span>](#navbar-arıtma-button-dm.nvb.ar)
>
> [<span class="underline">Search Container Bölge Dropdown
> (DM.SRC.BL)</span>](#search-container-bölge-dropdown-dm.src.bl)
>
> [<span class="underline">Search Container Yer Dropdown
> (DM.SRC.YR)</span>](#search-container-yer-dropdown-dm.src.yr)
>
> [<span class="underline">Search Container Parametre Dropdown
> (DM.SRC.PR)</span>](#search-container-parametre-dropdown-dm.src.pr)
>
> [<span class="underline">Search Container Yıl Dropdown
> (DM.SRC.YL)</span>](#search-container-yıl-dropdown-dm.src.yl)
>
> [<span class="underline">Bar Button
> (DM.BR.BT)</span>](#bar-button-dm.br.bt)
>
> [<span class="underline">Çizgi Button
> (DM.CZ.BT)</span>](#çizgi-button-dm.cz.bt)
>
> [<span class="underline">Tablo
> Button(DM.TB.BT)</span>](#tablo-buttondm.tb.bt)
>
> [<span class="underline">Test Cases</span>](#test-cases-1)
>
> [<span class="underline">Data Entry Mode</span>](#data-entry-mode)
>
> [<span class="underline">Subfeatures to be
> tested</span>](#subfeatures-to-be-tested-2)
>
> [<span class="underline">Navbar Logo and WQPMS
> (DE.NVB.LG)</span>](#navbar-logo-and-wqpms-de.nvb.lg)
>
> [<span class="underline">Logout Button
> (DM.NVB.LO)</span>](#logout-button-dm.nvb.lo)
>
> [<span class="underline">Navbar Akarsu Button
> (DE.NVB.AK)</span>](#navbar-akarsu-button-de.nvb.ak)
>
> [<span class="underline">Navbar Deniz Button
> (DE.NVB.DN)</span>](#navbar-deniz-button-de.nvb.dn)
>
> [<span class="underline">Navbar Göl Button
> (DE.NVB.GL)</span>](#navbar-göl-button-de.nvb.gl)
>
> [<span class="underline">Navbar Arıtma Button
> (DE.NVB.AR)</span>](#navbar-arıtma-button-de.nvb.ar)
>
> [<span class="underline">Location Input Table
> (DE.LC.IN)</span>](#location-input-table-de.lc.in)
>
> [<span class="underline">Parameter Input Table
> (DE.PR.IN)</span>](#parameter-input-table-de.pr.in)
>
> [<span class="underline">Submit Button
> (DE.SB.BT)</span>](#submit-button-de.sb.bt)
>
> [<span class="underline">Test Cases</span>](#test-cases-2)
>
> [<span class="underline">Admin Mode</span>](#admin-mode)
>
> [<span class="underline">Subfeatures to be
> tested</span>](#subfeatures-to-be-tested-3)
>
> [<span class="underline">Add User
> Button(AD.US.AD)</span>](#add-user-buttonad.us.ad)
>
> [<span class="underline">Update User Button
> (AD.US.UP)</span>](#update-user-button-ad.us.up)
>
> [<span class="underline">Delete User Button
> (AD.US.DL)</span>](#delete-user-button-ad.us.dl)
>
> [<span class="underline">Add New Location Button
> (AD.LC.AD)</span>](#add-new-location-button-ad.lc.ad)
>
> [<span class="underline">Update Data Button
> (AD.DT.UP)</span>](#update-data-button-ad.dt.up)
>
> [<span class="underline">Delete Data Button
> (AD.DT.DL)</span>](#delete-data-button-ad.dt.dl)
>
> [<span class="underline">Test Cases</span>](#test-cases-3)

[<span class="underline">Detailed Test
Cases</span>](#detailed-test-cases)

> [<span class="underline">UI.LG.BT.01</span>](#ui.lg.bt.01)
>
> [<span class="underline">UI.LG.BT.02</span>](#ui.lg.bt.02)
>
> [<span class="underline">UI.LG.BT.03</span>](#ui.lg.bt.03)
>
> [<span class="underline">UI.LG.BT.04</span>](#ui.lg.bt.04)
>
> [<span class="underline">UI.LG.BT.05</span>](#ui.lg.bt.05)
>
> [<span class="underline">DM.NVB.LG</span>](#dm.nvb.lg)
>
> [<span class="underline">DM.NVB.LO</span>](#dm.nvb.lo)
>
> [<span class="underline">DM.NVB.AK</span>](#dm.nvb.ak)
>
> [<span class="underline">DM.NVB.DN</span>](#dm.nvb.dn)
>
> [<span class="underline">DM.NVB.GL</span>](#dm.nvb.gl)
>
> [<span class="underline">DM.NVB.AR</span>](#dm.nvb.ar)
>
> [<span class="underline">DM.SRC.BL</span>](#dm.src.bl)
>
> [<span class="underline">DM.SRC.YR.01</span>](#dm.src.yr.01)
>
> [<span class="underline">DM.SRC.YR.02</span>](#dm.src.yr.02)
>
> [<span class="underline">DM.SRC.PR.01</span>](#dm.src.pr.01)
>
> [<span class="underline">DM.SRC.PR.02</span>](#dm.src.pr.02)
>
> [<span class="underline">DM.SRC.YL.01</span>](#dm.src.yl.01)
>
> [<span class="underline">DM.SRC.YL.02</span>](#dm.src.yl.02)
>
> [<span class="underline">DM.SRC.YL.03</span>](#dm.src.yl.03)
>
> [<span class="underline">DM.BR.BT.01</span>](#dm.br.bt.01)
>
> [<span class="underline">DM.BR.BT.02</span>](#dm.br.bt.02)
>
> [<span class="underline">DM.BR.BT.03</span>](#dm.br.bt.03)
>
> [<span class="underline">DM.BR.BT.04</span>](#dm.br.bt.04)
>
> [<span class="underline">DM.BR.BT.05</span>](#dm.br.bt.05)
>
> [<span class="underline">DM.CZ.BT.01</span>](#dm.cz.bt.01)
>
> [<span class="underline">DM.CZ.BT.02</span>](#dm.cz.bt.02)
>
> [<span class="underline">DM.CZ.BT.03</span>](#dm.cz.bt.03)
>
> [<span class="underline">DM.CZ.BT.04</span>](#dm.cz.bt.04)
>
> [<span class="underline">DM.CZ.BT.05</span>](#dm.cz.bt.05)
>
> [<span class="underline">DM.TB.BT.01</span>](#dm.tb.bt.01)
>
> [<span class="underline">DM.TB.BT.02</span>](#dm.tb.bt.02)
>
> [<span class="underline">DM.TB.BT.03</span>](#dm.tb.bt.03)
>
> [<span class="underline">DM.TB.BT.04</span>](#dm.tb.bt.04)
>
> [<span class="underline">DM.TB.BT.05</span>](#dm.tb.bt.05)
>
> [<span class="underline">DE.NVB.LG</span>](#de.nvb.lg)
>
> [<span class="underline">DE.NVB.LO</span>](#de.nvb.lo)
>
> [<span class="underline">DE.NVB.AK</span>](#de.nvb.ak)
>
> [<span class="underline">DE.NVB.DN</span>](#de.nvb.dn)
>
> [<span class="underline">DE.NVB.GL</span>](#de.nvb.gl)
>
> [<span class="underline">DE.NVB.AR</span>](#de.nvb.ar)
>
> [<span class="underline">DE.LC.IN</span>](#de.lc.in)
>
> [<span class="underline">DE.PR.IN.01</span>](#de.pr.in.01)
>
> [<span class="underline">DE.PR.IN.02</span>](#de.pr.in.02)
>
> [<span class="underline">DE.SB.BT.01</span>](#de.sb.bt.01)
>
> [<span class="underline">DE.SB.BT.02</span>](#de.sb.bt.02)
>
> [<span class="underline">AD.US.AD.01</span>](#ad.us.ad.01)
>
> [<span class="underline">AD.US.AD.02</span>](#ad.us.ad.02)
>
> [<span class="underline">AD.US.UP.01</span>](#ad.us.up.01)
>
> [<span class="underline">AD.US.UP.02</span>](#ad.us.up.02)
>
> [<span class="underline">AD.US.DL</span>](#ad.us.dl)
>
> [<span class="underline">AD.LC.AD.01</span>](#ad.lc.ad.01)
>
> [<span class="underline">AD.LC.AD.02</span>](#ad.lc.ad.02)
>
> [<span class="underline">AD.DT.UP.01</span>](#ad.dt.up.01)
>
> [<span class="underline">AD.DT.UP.02</span>](#ad.dt.up.02)
>
> [<span class="underline">AD.DT.DL</span>](#ad.dt.dl)

Introduction
============

Version Control
---------------

| Version Number | Description of Changes | Date       |
|----------------|------------------------|------------|
| 1.0            | First Version          | 16/04/2021 |

Overview
--------

We have three different modes in our system we have specified in our
Project Report document, which are Administrator, Data Entry Operator
and Decision Maker. GUI’s of every user mode will be tested.

Scope
-----

This document provides a brief explanation about the test plan of use
cases, test cases and design features.

Terminology
-----------

| **Acronym** | **Definition**           |
|-------------|--------------------------|
| GUI         | Graphical User Interface |
| UI          | User Interface           |
| DM          | Decision Maker           |
| DE          | Data Entry               |
| AD          | Administrator            |

Features To Be Tested 
======================

Graphical User Interface (GUI)
------------------------------

GUI contains all buttons, drop-down lists and charts. We used different
GUI’s for each user mode.

Administrator Mode (AD)
-----------------------

Admin mode is automatically generated by Django hence it is subject to
constant change. Admin mode may be able to select and show raw data and
make changes.

Data Entry Operator Mode (DE)
-----------------------------

Data Entry Operator mode contains input text fields, drop-down list to
select which water source to input data for, a submit button and a
logout button.

Decision Maker Mode (DM)
------------------------

Decision Maker mode contains a top navigation bar, a logout button, four
drop-down lists to select water sources, 3 buttons to select which type
of visualization to use and the visualization area. The visualization
contains bar charts, line plots and a table for a given water sample.

Item Pass/Fail Criteria
=======================

Exit Criteria
-------------

-   %100 of the test cases are executed

-   %99 of the test cases are passed

-   All High (H) and Medium (M) priorities of test cases passed

References
==========

\[1\]"CankayaUniversity/ceng-407-408-2020-2021-Monitoring-System-of-Water-Quality-and-Efficiency-of-Wastewater-Treatment",
*GitHub*, 2021. \[Online\]. Available:
https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Monitoring-System-of-Water-Quality-and-Efficiency-of-Wastewater-Treatment/blob/main/Documents/Project%20Report%20-%20CENG407.pdf.
\[Accessed: 15- Apr- 2021\].

Test Design Specifications
==========================

Graphical User Interface
------------------------

### Subfeatures to be tested

#### Login Button (UI.LG.BT)

All users have to log in to the system. After login, the user will be
presented with a GUI depending on the user mode.

### Test Cases

| **TC ID**   | **Requirements** | **Priority** | **Scenario Description**                                    |
|-------------|------------------|--------------|-------------------------------------------------------------|
| UI.LG.BT.01 | \-               | H            | Successful login to system after pressing login button      |
| UI.LG.BT.02 | \-               | H            | Invalid user email or password is entered.                  |
| UI.LG.BT.03 | \-               | H            | Redirect to Decision Maker Mode after successful login      |
| UI.LG.BT.04 | \-               | H            | Redirect to Admin Mode after successful login               |
| UI.LG.BT.05 | \-               | H            | Redirect to Data Entry Operator mode after successful login |

Decision Maker Mode
-------------------

### Subfeatures to be tested

#### Navbar Logo and WQPMS (DM.NVB.LG)

User returns the welcome page by clicking the logo or the “WQPMS” in the
navbar.

#### Navbar Logout Button (DM.NVB.LO)

User logs out and returns to the login page by clicking the “Çıkış Yap”
button in the navbar.

#### Navbar Akarsu Button (DM.NVB.AK)

User selects the water source type by clicking the “Akarsu” button in
the navbar.

#### Navbar Deniz Button (DM.NVB.DN)

User selects the water source type by clicking the “Deniz” button in the
navbar.

#### Navbar Göl Button (DM.NVB.GL)

User selects the water source type by clicking the “Göl” button in the
navbar.

#### Navbar Arıtma Button (DM.NVB.AR)

User selects the water source type by clicking the “Arıtma” button in
the navbar.

#### Search Container Bölge Dropdown (DM.SRC.BL)

User selects the location of the selected water source type by clicking
the “Bölge” dropdown button.

#### Search Container Yer Dropdown (DM.SRC.YR)

User selects the place of the selected location by clicking the “Yer”
dropdown button.

#### Search Container Parametre Dropdown (DM.SRC.PR)

User selects the parameter of the selected place by clicking the
“Parametre” dropdown button.

#### Search Container Yıl Dropdown (DM.SRC.YL)

User selects the year of the selected parameter by clicking the “Yıl”
dropdown button.

#### Bar Button (DM.BR.BT)

User selects the “Bar” button to see the bar graph of selected options.

#### Çizgi Button (DM.CZ.BT)

User selects the “Çizgi” button to see the line graph of selected
options.

#### Tablo Button(DM.TB.BT)

User selects the “Tablo” button to see the table of selected options.

### Test Cases

| TC ID        | Requirements                                  | Priority | Scenario Description                                                                                      |
|--------------|-----------------------------------------------|----------|-----------------------------------------------------------------------------------------------------------|
| DM.NVB.LG    | UI.LG.BT.03                                   | M        | Click the logo and “WQPMS”. After clicking, the user will be returned to the welcome page.                |
| DM.NVB.LO    | UI.LG.BT.03                                   | H        | Click the “Çıkış Yap” button. After clicking, the user will be logged out and returned to the login page. |
| DM.NVB.AK    | UI.LG.BT.03                                   | H        | Select “Akarsu”. After selection options will be in the selected water source type.                       |
| DM.NVB.DN    | UI.LG.BT.03                                   | H        | Select “Deniz”. After selection options will be in the selected water source type.                        |
| DM.NVB.GL    | UI.LG.BT.03                                   | H        | Select “Göl”. After selection options will be in the selected water source type.                          |
| DM.NVB.AR    | UI.LG.BT.03                                   | H        | Select “Arıtma”. After selection options will be in the selected water source type.                       |
| DM.SRC.BL    | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR | H        | Select any option of selected water source type.                                                          |
| DM.SRC.YR.01 | DM.SRC.BL                                     | H        | Select any option of selected location.                                                                   |
| DM.SRC.YR.02 | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR | H        | Select any option without selecting location.                                                             |
| DM.SRC.PR.01 | DM.SRC.YR.01                                  | H        | Select any option of selected place.                                                                      |
| DM.SRC.PR.02 | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR | H        | Select any option without selecting place.                                                                |
| DM.SRC.YL.01 | DM.SRC.PR.01                                  | H        | Select any option of selected parameter.                                                                  |
| DM.SRC.YL.02 | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR | H        | Select any option without selecting parameter.                                                            |
| DM.SRC.YL.03 | DM.SRC.YL.01                                  | H        | Select the second option after selecting first option.                                                    |
| DM.BR.BT.01  | DM.SRC.YL.01                                  | H        | Click the “Bar” button.                                                                                   |
| DM.BR.BT.02  | DM.SRC.YL.01                                  | H        | Click the “Bar” button when option “Hepsi” in the parameter dropdown is selected.                         |
| DM.BR.BT.03  | DM.SRC.YL.01                                  | H        | Click the “Bar” button when option “Hepsi” in the year dropdown is selected.                              |
| DM.BR.BT.04  | DM.SRC.YL.01                                  | H        | Click the “Bar” button when option “Hepsi” in the year dropdown and in the parameter is selected.         |
| DM.BR.BT.05  | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR | H        | Click the “Bar” button when one or more options are not selected.                                         |
| DM.CZ.BT.01  | DM.SRC.YL.01                                  | H        | Click the “Çizgi” button.                                                                                 |
| DM.CZ.BT.02  | DM.SRC.YL.01                                  | H        | Click the “Çizgi” button when option “Hepsi” in the parameter dropdown is selected.                       |
| DM.CZ.BT.03  | DM.SRC.YL.01                                  | H        | Click the “Çizgi” button when option “Hepsi” in the year dropdown is selected.                            |
| DM.CZ.BT.04  | DM.SRC.YL.01                                  | H        | Click the “Çizgi” button when option “Hepsi” in the year dropdown and in the parameter is selected.       |
| DM.CZ.BT.05  | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR | H        | Click the “Çizgi” button when one or more options are not selected.                                       |
| DM.TB.BT.01  | DM.SRC.YL.01                                  | H        | Click the “Tablo” button.                                                                                 |
| DM.TB.BT.02  | DM.SRC.YL.01                                  | H        | Click the “Tablo” button when option “Hepsi” in the parameter dropdown is selected.                       |
| DM.TB.BT.03  | DM.SRC.YL.01                                  | H        | Click the “Tablo” button when option “Hepsi” in the year dropdown is selected.                            |
| DM.TB.BT.04  | DM.SRC.YL.01                                  | H        | Click the “Tablo” button when option “Hepsi” in the year dropdown and in the parameter is selected.       |
| DM.TB.BT.05  | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR | H        | Click the “Tablo” button when one or more options are not selected.                                       |

Data Entry Mode
---------------

### Subfeatures to be tested

#### Navbar Logo and WQPMS (DE.NVB.LG)

User returns the welcome page by clicking the logo or the “WQPMS” in the
navbar.

#### Logout Button (DM.NVB.LO)

User logs out and returns to the login page by clicking the “Çıkış Yap”
button in the navbar.

#### Navbar Akarsu Button (DE.NVB.AK)

User selects the water source type by clicking the “Akarsu” button in
the navbar.

#### Navbar Deniz Button (DE.NVB.DN)

User selects the water source type by clicking the “Deniz” button in the
navbar.

#### Navbar Göl Button (DE.NVB.GL)

User selects the water source type by clicking the “Göl” button in the
navbar.

#### Navbar Arıtma Button (DE.NVB.AR)

User selects the water source type by clicking the “Arıtma” button in
the navbar.

#### Location Input Table (DE.LC.IN)

User selects the predetermined locations of the selected water source
type.

#### Parameter Input Table (DE.PR.IN)

User enters value of the relevant parameter.

#### Submit Button (DE.SB.BT)

User enters test result values into the database.

### Test Cases

| TC ID       | Requirements                                  | Priority | Scenario Description                                                                                      |
|-------------|-----------------------------------------------|----------|-----------------------------------------------------------------------------------------------------------|
| DE.NVB.LG   | UI.LG.BT.05                                   | M        | Click the logo and “WQPMS”. After clicking, the user will be returned to the welcome page.                |
| DE.NVB.LO   | UI.LG.BT.05                                   | H        | Click the “Çıkış Yap” button. After clicking, the user will be logged out and returned to the login page. |
| DE.NVB.AK   | UI.LG.BT.05                                   | H        | Select “Akarsu”. After selection, options will be in the selected water source type.                      |
| DE.NVB.DN   | UI.LG.BT.05                                   | H        | Select “Deniz”. After selection, options will be in the selected water source type.                       |
| DE.NVB.GL   | UI.LG.BT.05                                   | H        | Select “Göl”. After selection, options will be in the selected water source type.                         |
| DE.NVB.AR   | UI.LG.BT.05                                   | H        | Select “Arıtma”. After selection, options will be in the selected water source type.                      |
| DE.LC.IN    | DE.NVB.AK - DE.NVB.DN - DE.NVB.GL - DE.NVB.AR |          | Enter location information.                                                                               |
| DE.PR.IN.01 | DE.NVB.AK - DE.NVB.DN - DE.NVB.GL - DE.NVB.AR | H        | Enter test result value for each parameter.                                                               |
| DE.PR.IN.02 | DE.NVB.AK - DE.NVB.DN - DE.NVB.GL - DE.NVB.AR | H        | Enter test result value for each parameter with one or more missing information.                          |
| DE.SB.BT.01 | DE.PR.IN.01 & DE.LC.IN                        | H        | Click the “Veri Gir” button with valid values of test results have entered.                               |
| DE.SB.BT.02 | DE.NVB.AK - DE.NVB.DN - DE.NVB.GL - DE.NVB.AR | H        | Click the “Veri Gir” button with invalid or missing values of test results have entered.                  |

Admin Mode
----------

### Subfeatures to be tested

#### Add User Button(AD.US.AD)

Admin registers a new user by clicking the “Add User” button.

#### Update User Button (AD.US.UP)

Admin updates information of a user by clicking the “Update User”
button.

#### Delete User Button (AD.US.DL)

Admin deletes a user by clicking the “Delete User” button.

#### Add New Location Button (AD.LC.AD)

Admin creates a new location by clicking the “Add New Location” button.

#### Update Data Button (AD.DT.UP)

Admin updates information of a location by clicking the “Update Data”
button.

#### Delete Data Button (AD.DT.DL)

Admin deletes data in the database by clicking the “Delete Data” button.

### Test Cases

| TC ID       | Requirements | Priority | Scenario Description                                                            |
|-------------|--------------|----------|---------------------------------------------------------------------------------|
| AD.US.AD.01 | UI.LG.BT.04  | H        | Click the “Add User” button.                                                    |
| AD.US.AD.02 | UI.LG.BT.04  | H        | Click the “Add User” button with one or more missing information.               |
| AD.US.UP.01 | UI.LG.BT.04  | H        | Click the “Update User” button.                                                 |
| AD.US.UP.02 | UI.LG.BT.04  | H        | Click the “Update User” button with deleting an information and leave it blank. |
| AD.US.DL    | UI.LG.BT.04  | H        | Click the “Delete User” button.                                                 |
| AD.LC.AD.01 | UI.LG.BT.04  | H        | Click the “Add New Location” button.                                            |
| AD.LC.AD.02 | UI.LG.BT.04  | H        | Click the “Add New Location” button with one or more missing information.       |
| AD.DT.UP.01 | UI.LG.BT.04  | H        | Click the “Update Data” button.                                                 |
| AD.DT.UP.02 | UI.LG.BT.04  | H        | Click the “Update Data” button with one or more missing information.            |
| AD.DT.DL    | UI.LG.BT.04  | H        | Click the “Delete Data” button.                                                 |

Detailed Test Cases
===================

UI.LG.BT.01
-----------

| TC ID                 | UI.LG.BT.01                                                                              |
|-----------------------|------------------------------------------------------------------------------------------|
| Purpose               | Sign in to the system.                                                                   |
| Requirements          | \-                                                                                       |
| Priority              | H                                                                                        |
| Estimated Time Needed | 1 min                                                                                    |
| Dependency            | A valid user account                                                                     |
| Setup                 | Sign in to system                                                                        |
| Procedure             | \[A01\] Enter a valid username.                                                          |
|                       | \[A02\] Enter the valid password of this user.                                           |
|                       | \[A03\] Click “Giriş Yap” button.                                                        |
|                       | \[V01\] Observe that the user is logged in and a message about successful login show up. |
| Cleanup               | Logout.                                                                                  |

UI.LG.BT.02
-----------

| TC ID                 | UI.LG.BT.02                                                           |
|-----------------------|-----------------------------------------------------------------------|
| Purpose               | Click “Giriş Yap” button with invalid or missing information entered. |
| Requirements          | \-                                                                    |
| Priority              | H                                                                     |
| Estimated Time Needed | 1 min                                                                 |
| Dependency            | \-                                                                    |
| Setup                 | Sign in to system                                                     |
| Procedure             | \[A01\] Enter a invalid or missing username or password.              |
|                       | \[A02\] Click “Giriş Yap” button                                      |
|                       | \[V01\] Observe that the a warning about missing information show up. |
| Cleanup               | Logout                                                                |

UI.LG.BT.03
-----------

| TC ID                 | UI.LG.BT.03                                                                       |
|-----------------------|-----------------------------------------------------------------------------------|
| Purpose               | Decision Maker user login.                                                        |
| Requirements          | \-                                                                                |
| Priority              | H                                                                                 |
| Estimated Time Needed | 1 min                                                                             |
| Dependency            | User account should be Decision Maker.                                            |
| Setup                 | Sign in to system                                                                 |
| Procedure             | \[A01\] Enter a valid Decision Maker username.                                    |
|                       | \[A02\] Enter the valid password of this user.                                    |
|                       | \[A03\] Click “Giriş Yap” button.                                                 |
|                       | \[V01\] Observe that the user is logged in and redirected to Decision Maker page. |
| Cleanup               | Logout.                                                                           |

UI.LG.BT.04
-----------

| TC ID                 | UI.LG.BT.04                                                              |
|-----------------------|--------------------------------------------------------------------------|
| Purpose               | Admin user login.                                                        |
| Requirements          | \-                                                                       |
| Priority              | H                                                                        |
| Estimated Time Needed | 1 min                                                                    |
| Dependency            | User account should be Admin.                                            |
| Setup                 | Sign in to system                                                        |
| Procedure             | \[A01\] Enter a valid Admin username.                                    |
|                       | \[A02\] Enter the valid password of this user.                           |
|                       | \[A03\] Click “Giriş Yap” button.                                        |
|                       | \[V01\] Observe that the user is logged in and redirected to Admin page. |
| Cleanup               | Logout.                                                                  |

UI.LG.BT.05
-----------

| TC ID                 | UI.LG.BT.05                                                                            |
|-----------------------|----------------------------------------------------------------------------------------|
| Purpose               | Data Entry Operator user login.                                                        |
| Requirements          | \-                                                                                     |
| Priority              | H                                                                                      |
| Estimated Time Needed | 1 min                                                                                  |
| Dependency            | User account should be Data Entry Operator.                                            |
| Setup                 | Sign in to system                                                                      |
| Procedure             | \[A01\] Enter a valid Data Entry Operator username.                                    |
|                       | \[A02\] Enter the valid password of this user.                                         |
|                       | \[A03\] Click “Giriş Yap” button.                                                      |
|                       | \[V01\] Observe that the user is logged in and redirected to Data Entry Operator page. |
| Cleanup               | Logout.                                                                                |

DM.NVB.LG
---------

| TC ID                 | DM.NVB.LG                                   |
|-----------------------|---------------------------------------------|
| Purpose               | Return to the welcome page.                 |
| Requirements          | UI.LG.BT.03                                 |
| Priority              | H                                           |
| Estimated Time Needed | 1 min                                       |
| Dependency            | Admin should create the user.               |
| Setup                 | Return to the welcome page.                 |
| Procedure             | \[A01\] Click the logo or the “WQPMS”       |
|                       | \[V01\] Observe that welcome page shows up. |
| Cleanup               | Logout.                                     |

DM.NVB.LO
---------

| TC ID                 | DM.NVB.LO                                                               |
|-----------------------|-------------------------------------------------------------------------|
| Purpose               | Logout from the system.                                                 |
| Requirements          | UI.LG.BT.03                                                             |
| Priority              | H                                                                       |
| Estimated Time Needed | 1 min                                                                   |
| Dependency            | User should be logged in to the system.                                 |
| Setup                 | Logout from the system.                                                 |
| Procedure             | \[A01\] Click the “Çıkış Yap” button.                                   |
|                       | \[V01\] Observe that the user is logged out and the login page appears. |
| Cleanup               | \-                                                                      |

DM.NVB.AK
---------

| TC ID                 | DM.NVB.AK                                                                      |
|-----------------------|--------------------------------------------------------------------------------|
| Purpose               | Select water source type.                                                      |
| Requirements          | UI.LG.BT.03                                                                    |
| Priority              | H                                                                              |
| Estimated Time Needed | 10 seconds.                                                                    |
| Dependency            | User should be logged in to the system.                                        |
| Setup                 | Select water source type.                                                      |
| Procedure             | \[A01\] Click the “Akarsu” button                                              |
|                       | \[V01\] Observe that “Akarsu” button is selected and search containers appear. |
| Cleanup               | Click the logo or the “WQPMS”.                                                 |

DM.NVB.DN
---------

| TC ID                 | DM.NVB.DN                                                                     |
|-----------------------|-------------------------------------------------------------------------------|
| Purpose               | Select water source type.                                                     |
| Requirements          | UI.LG.BT.03                                                                   |
| Priority              | H                                                                             |
| Estimated Time Needed | 10 seconds.                                                                   |
| Dependency            | User should be logged in to the system.                                       |
| Setup                 | Select water source type.                                                     |
| Procedure             | \[A01\] Click the “Deniz” button                                              |
|                       | \[V01\] Observe that “Deniz” button is selected and search containers appear. |
| Cleanup               | Click the logo or the “WQPMS”.                                                |

DM.NVB.GL
---------

| TC ID                 | DM.NVB.GL                                                                   |
|-----------------------|-----------------------------------------------------------------------------|
| Purpose               | Select water source type.                                                   |
| Requirements          | UI.LG.BT.03                                                                 |
| Priority              | H                                                                           |
| Estimated Time Needed | 10 seconds.                                                                 |
| Dependency            | User should be logged in to the system.                                     |
| Setup                 | Select water source type.                                                   |
| Procedure             | \[A01\] Click the “Göl” button                                              |
|                       | \[V01\] Observe that “Göl” button is selected and search containers appear. |
| Cleanup               | Click the logo or the “WQPMS”.                                              |

DM.NVB.AR
---------

| TC ID                 | DM.NVB.AR                                                                      |
|-----------------------|--------------------------------------------------------------------------------|
| Purpose               | Select water source type.                                                      |
| Requirements          | UI.LG.BT.03                                                                    |
| Priority              | H                                                                              |
| Estimated Time Needed | 10 seconds.                                                                    |
| Dependency            | User should be logged in to the system.                                        |
| Setup                 | Select water source type.                                                      |
| Procedure             | \[A01\] Click the “Arıtma” button                                              |
|                       | \[V01\] Observe that “Arıtma” button is selected and search containers appear. |
| Cleanup               | Click the logo or the “WQPMS”.                                                 |

DM.SRC.BL
---------

| TC ID                 | DM.SRC.BL                                                                               |
|-----------------------|-----------------------------------------------------------------------------------------|
| Purpose               | Select location.                                                                        |
| Requirements          | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR                                           |
| Priority              | H                                                                                       |
| Estimated Time Needed | 10 seconds.                                                                             |
| Dependency            | Water source type should be selected                                                    |
| Setup                 | Select location.                                                                        |
| Procedure             | \[A01\] Select the dropdown labeled as “Bölge”.                                         |
|                       | \[V01\] Observe that the options of the dropdown are in the selected water source type. |
|                       | \[A02\] Select one option.                                                              |
|                       | \[V01\] Observe that the option is selected.                                            |
| Cleanup               | Select different water source type.                                                     |

DM.SRC.YR.01
------------

| TC ID                 | DM.SRC.YR.01                                                                   |
|-----------------------|--------------------------------------------------------------------------------|
| Purpose               | Select place.                                                                  |
| Requirements          | DM.SRC.BL                                                                      |
| Priority              | H                                                                              |
| Estimated Time Needed | 10 seconds.                                                                    |
| Dependency            | Location option should be selected.                                            |
| Setup                 | Select place.                                                                  |
| Procedure             | \[A01\] Select the dropdown labeled as “Yer”.                                  |
|                       | \[V01\] Observe that the options of the dropdown are in the selected location. |
|                       | \[A02\] Select one option.                                                     |
|                       | \[V02\] Observe that the option is selected.                                   |
| Cleanup               | Select different option of dropdown “Bölge”                                    |

DM.SRC.YR.02
------------

| TC ID                 | DM.SRC.YR.02                                                                                |
|-----------------------|---------------------------------------------------------------------------------------------|
| Purpose               | Select place without selecting location.                                                    |
| Requirements          | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR                                               |
| Priority              | H                                                                                           |
| Estimated Time Needed | 10 seconds.                                                                                 |
| Dependency            | Water source type should be selected                                                        |
| Setup                 | Select place without selecting location.                                                    |
| Procedure             | \[A01\] Select the dropdown labeled as “Yer”.                                               |
|                       | \[V01\] Observe that there is no option and a warning about not selecting location show up. |
| Cleanup               | Select different option of dropdown “Bölge”                                                 |

DM.SRC.PR.01
------------

| TC ID                 | DM.SRC.PR.01                                                                |
|-----------------------|-----------------------------------------------------------------------------|
| Purpose               | Select parameter.                                                           |
| Requirements          | DM.SRC.YR.01                                                                |
| Priority              | H                                                                           |
| Estimated Time Needed | 10 seconds.                                                                 |
| Dependency            | Place option should be selected.                                            |
| Setup                 | Select parameter.                                                           |
| Procedure             | \[A01\] Select the dropdown labeled as “Parametre”.                         |
|                       | \[V01\] Observe that the options of the dropdown are in the selected place. |
|                       | \[A02\] Select one option.                                                  |
|                       | \[V02\] Observe that the option is selected.                                |
| Cleanup               | Select different option of dropdown “Yer”                                   |

DM.SRC.PR.02
------------

| TC ID                 | DM.SRC.PR.02                                                                             |
|-----------------------|------------------------------------------------------------------------------------------|
| Purpose               | Select parameter without selecting option of place dropdown.                             |
| Requirements          | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR                                            |
| Priority              | H                                                                                        |
| Estimated Time Needed | 10 seconds.                                                                              |
| Dependency            | Water source type should be selected                                                     |
| Setup                 | Select parameter without selecting option of place dropdown.                             |
| Procedure             | \[A01\] Select the dropdown labeled as “Parametre”.                                      |
|                       | \[V01\] Observe that there is no option and a warning about not selecting place show up. |
| Cleanup               | Select different option of dropdown “Yer”                                                |

DM.SRC.YL.01
------------

| TC ID                 | DM.SRC.YL.01                                                                    |
|-----------------------|---------------------------------------------------------------------------------|
| Purpose               | Select year.                                                                    |
| Requirements          | DM.SRC.PR.01                                                                    |
| Priority              | H                                                                               |
| Estimated Time Needed | 10 seconds.                                                                     |
| Dependency            | Parameter option should be selected.                                            |
| Setup                 | Select year.                                                                    |
| Procedure             | \[A01\] Select the dropdown labeled as “Yıl”.                                   |
|                       | \[V01\] Observe that the options of the dropdown are in the selected parameter. |
|                       | \[A02\] Select one option.                                                      |
|                       | \[V02\] Observe that the option is selected.                                    |
| Cleanup               | Select different option of dropdown “Parametre”                                 |

DM.SRC.YL.02
------------

| TC ID                 | DM.SRC.YL.02                                                                                 |
|-----------------------|----------------------------------------------------------------------------------------------|
| Purpose               | Select year without selecting option of parameter dropdown.                                  |
| Requirements          | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR                                                |
| Priority              | H                                                                                            |
| Estimated Time Needed | 10 seconds.                                                                                  |
| Dependency            | Water source type should be selected                                                         |
| Setup                 | Select year without selecting option of parameter dropdown.                                  |
| Procedure             | \[A01\] Select the dropdown labeled as “Yıl”.                                                |
|                       | \[V01\] Observe that there is no option and a warning about not selecting parameter show up. |
| Cleanup               | Select different option of dropdown “Parametre”                                              |

DM.SRC.YL.03
------------

| TC ID                 | DM.SRC.YL.03                                                                                                       |
|-----------------------|--------------------------------------------------------------------------------------------------------------------|
| Purpose               | Select the second year value.                                                                                      |
| Requirements          | DM.SRC.YL.01                                                                                                       |
| Priority              | H                                                                                                                  |
| Estimated Time Needed | 10 seconds.                                                                                                        |
| Dependency            | First year value should be selected.                                                                               |
| Setup                 | After selecting the option of the dropdown labeled “Yıl”, there will be a box for selecting the second year value. |
| Procedure             | \[A01\] Select the second dropdown labeled as “Yıl”                                                                |
|                       | \[V01\] Observe that the options of the dropdown are in the selected parameter.                                    |
|                       | \[A02\] Select one option.                                                                                         |
|                       | \[V02\] Observe that the option is selected.                                                                       |
| Cleanup               | Select different option of dropdown “Parametre”                                                                    |

DM.BR.BT.01
-----------

| TC ID                 | DM.BR.BT.01                                                     |
|-----------------------|-----------------------------------------------------------------|
| Purpose               | Draw bar graph of the selected options.                         |
| Requirements          | DM.SRC.YL.01                                                    |
| Priority              | H                                                               |
| Estimated Time Needed | 15 seconds.                                                     |
| Dependency            | User should select all options.                                 |
| Setup                 | Draw bar graph of the selected options.                         |
| Procedure             | \[A01\] Click the “Bar” button                                  |
|                       | \[V01\] Observe that bar graph of the selected options show up. |
| Cleanup               | Select different water source type.                             |

DM.BR.BT.02
-----------

| TC ID                 | DM.BR.BT.02                                                                               |
|-----------------------|-------------------------------------------------------------------------------------------|
| Purpose               | Draw a bar graph of the selected options for each parameter.                              |
| Requirements          | DM.SRC.YL.01                                                                              |
| Priority              | H                                                                                         |
| Estimated Time Needed | 15 seconds.                                                                               |
| Dependency            | All the options are selected without missing information with parameter “Hepsi” selected. |
| Setup                 | Draw a bar graph of the selected options for each parameter.                              |
| Procedure             | \[A01\] Click the “Bar” button                                                            |
|                       | \[V01\] Observe that bar graphs of the selected options for each parameter show up.       |
| Cleanup               | Select different water source type.                                                       |

DM.BR.BT.03
-----------

| TC ID                 | DM.BR.BT.03                                                                                                          |
|-----------------------|----------------------------------------------------------------------------------------------------------------------|
| Purpose               | Draw a bar graph of the selected options which contains data of the all years.                                       |
| Requirements          | DM.SRC.YL.01                                                                                                         |
| Priority              | H                                                                                                                    |
| Estimated Time Needed | 15 seconds.                                                                                                          |
| Dependency            | All the options are selected without missing information with year “Hepsi” selected.                                 |
| Setup                 | Draw a bar graph of the selected options which contains data of the all years.                                       |
| Procedure             | \[A01\] Click the “Bar” button                                                                                       |
|                       | \[V01\] Observe that a single bar graphs of the selected options show up where contains data of all years available. |
| Cleanup               | Select different water source type.                                                                                  |

DM.BR.BT.04
-----------

| TC ID                 | DM.BR.BT.04                                                                                                            |
|-----------------------|------------------------------------------------------------------------------------------------------------------------|
| Purpose               | Draw a bar graph of the selected options for each parameter which contains data of the all years.                      |
| Requirements          | DM.SRC.YL.01                                                                                                           |
| Priority              | H                                                                                                                      |
| Estimated Time Needed | 20 seconds.                                                                                                            |
| Dependency            | All the options are selected without missing information with year and parameter “Hepsi” selected.                     |
| Setup                 | Select different water source type.                                                                                    |
| Procedure             | \[A01\] Click the “Bar” button                                                                                         |
|                       | \[V01\] Observe that a bar graphs of the selected options for each parameter which contains data of all years show up. |
| Cleanup               | Select different water source type.                                                                                    |

DM.BR.BT.05
-----------

| TC ID                 | DM.BR.BT.05                                                        |
|-----------------------|--------------------------------------------------------------------|
| Purpose               | Click “Bar” button when one or more options are not selected.      |
| Requirements          | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR                      |
| Priority              | H                                                                  |
| Estimated Time Needed | 15 seconds.                                                        |
| Dependency            | Water source type should be selected.                              |
| Setup                 | Click “Bar” button when one or more options are not selected.      |
| Procedure             | \[A01\] Click the “Bar” button.                                    |
|                       | \[V01\] Observe that a warning about missing informations shows up |
| Cleanup               | Select different water source type.                                |

DM.CZ.BT.01
-----------

| TC ID                 | DM.BR.BT.01                                                      |
|-----------------------|------------------------------------------------------------------|
| Purpose               | Draw line graph of the selected options.                         |
| Requirements          | DM.SRC.YL.01                                                     |
| Priority              | H                                                                |
| Estimated Time Needed | 15 seconds.                                                      |
| Dependency            | User should select all options.                                  |
| Setup                 | Draw line graph of the selected options.                         |
| Procedure             | \[A01\] Click the “Çizgi” button                                 |
|                       | \[V01\] Observe that line graph of the selected options show up. |
| Cleanup               | Select different water source type.                              |

DM.CZ.BT.02
-----------

| TC ID                 | DM.CZ.BT.02                                                                               |
|-----------------------|-------------------------------------------------------------------------------------------|
| Purpose               | Draw a line graph of the selected options for each parameter.                             |
| Requirements          | DM.SRC.YL.01                                                                              |
| Priority              | H                                                                                         |
| Estimated Time Needed | 15 seconds.                                                                               |
| Dependency            | All the options are selected without missing information with parameter “Hepsi” selected. |
| Setup                 | Draw a line graph of the selected options for each parameter.                             |
| Procedure             | \[A01\] Click the “Çizgi” button                                                          |
|                       | \[V01\] Observe that line graphs of the selected options for each parameter show up.      |
| Cleanup               | Select different water source type.                                                       |

DM.CZ.BT.03
-----------

| TC ID                 | DM.CZ.BT.03                                                                                                           |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------|
| Purpose               | Draw a line graph of the selected options which contains data of the all years.                                       |
| Requirements          | DM.SRC.YL.01                                                                                                          |
| Priority              | H                                                                                                                     |
| Estimated Time Needed | 15 seconds.                                                                                                           |
| Dependency            | All the options are selected without missing information with year “Hepsi” selected.                                  |
| Setup                 | Draw a line graph of the selected options which contains data of the all years.                                       |
| Procedure             | \[A01\] Click the “Çizgi” button                                                                                      |
|                       | \[V01\] Observe that a single line graphs of the selected options show up where contains data of all years available. |
| Cleanup               | Select different water source type.                                                                                   |

DM.CZ.BT.04
-----------

| TC ID                 | DM.CZ.BT.04                                                                                                             |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------|
| Purpose               | Draw a line graph of the selected options for each parameter which contains data of the all years.                      |
| Requirements          | DM.SRC.YL.01                                                                                                            |
| Priority              | H                                                                                                                       |
| Estimated Time Needed | 20 seconds.                                                                                                             |
| Dependency            | All the options are selected without missing information with year and parameter “Hepsi” selected.                      |
| Setup                 | Select different water source type.                                                                                     |
| Procedure             | \[A01\] Click the “Çizgi” button                                                                                        |
|                       | \[V01\] Observe that a line graphs of the selected options for each parameter which contains data of all years show up. |
| Cleanup               | Select different water source type.                                                                                     |

DM.CZ.BT.05
-----------

| TC ID                 | DM.CZ.BT.05                                                        |
|-----------------------|--------------------------------------------------------------------|
| Purpose               | Click “Çizgi” button when one or more options are not selected.    |
| Requirements          | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR                      |
| Priority              | H                                                                  |
| Estimated Time Needed | 15 seconds.                                                        |
| Dependency            | Water source type should be selected.                              |
| Setup                 | Click “Çizgi” button when one or more options are not selected.    |
| Procedure             | \[A01\] Click the “Çizgi” button.                                  |
|                       | \[V01\] Observe that a warning about missing informations shows up |
| Cleanup               | Select different water source type.                                |

DM.TB.BT.01
-----------

| TC ID                 | DM.TB.BT.01                                                 |
|-----------------------|-------------------------------------------------------------|
| Purpose               | Draw table of the selected options.                         |
| Requirements          | DM.SRC.YL.01                                                |
| Priority              | H                                                           |
| Estimated Time Needed | 15 seconds.                                                 |
| Dependency            | User should select all options.                             |
| Setup                 | Draw table of the selected options.                         |
| Procedure             | \[A01\] Click the “Tablo” button                            |
|                       | \[V01\] Observe that table of the selected options show up. |
| Cleanup               | Select different water source type.                         |

DM.TB.BT.02
-----------

| TC ID                 | DM.TB.BT.02                                                                               |
|-----------------------|-------------------------------------------------------------------------------------------|
| Purpose               | Draw a table of the selected options which contains all parameters.                       |
| Requirements          | DM.SRC.YL.01                                                                              |
| Priority              | H                                                                                         |
| Estimated Time Needed | 15 seconds.                                                                               |
| Dependency            | All the options are selected without missing information with parameter “Hepsi” selected. |
| Setup                 | Draw a table of the selected options which contains all parameters.                       |
| Procedure             | \[A01\] Click the “Tablo” button                                                          |
|                       | \[V01\] Observe that table of the selected options which contains all parameters show up. |
| Cleanup               | Select different water source type.                                                       |

DM.TB.BT.03
-----------

| TC ID                 | DM.TB.BT.03                                                                          |
|-----------------------|--------------------------------------------------------------------------------------|
| Purpose               | Draw a table of the selected options for each year.                                  |
| Requirements          | DM.SRC.YL.01                                                                         |
| Priority              | H                                                                                    |
| Estimated Time Needed | 15 seconds.                                                                          |
| Dependency            | All the options are selected without missing information with year “Hepsi” selected. |
| Setup                 | Draw a table of the selected options for each year.                                  |
| Procedure             | \[A01\] Click the “Tablo” button                                                     |
|                       | \[V01\] Observe that a single table of the selected options for each year show up.   |
| Cleanup               | Select different water source type.                                                  |

DM.TB.BT.04
-----------

| TC ID                 | DM.TB.BT.04                                                                                               |
|-----------------------|-----------------------------------------------------------------------------------------------------------|
| Purpose               | Draw a table of the selected options for each year which contains all parameters.                         |
| Requirements          | DM.SRC.YL.01                                                                                              |
| Priority              | H                                                                                                         |
| Estimated Time Needed | 20 seconds.                                                                                               |
| Dependency            | All the options are selected without missing information with year and parameter “Hepsi” selected.        |
| Setup                 | Select different water source type.                                                                       |
| Procedure             | \[A01\] Click the “Tablo” button                                                                          |
|                       | \[V01\] Observe that a table of the selected options for each year which contains all parameters show up. |
| Cleanup               | Select different water source type.                                                                       |

DM.TB.BT.05
-----------

| TC ID                 | DM.BR.TB.05                                                        |
|-----------------------|--------------------------------------------------------------------|
| Purpose               | Click “Tablo” button when one or more options are not selected.    |
| Requirements          | DM.NVB.AK - DM.NVB.DN - DM.NVB.GL - DM.NVB.AR                      |
| Priority              | H                                                                  |
| Estimated Time Needed | 15 seconds.                                                        |
| Dependency            | Water source type should be selected.                              |
| Setup                 | Click “Tablo” button when one or more options are not selected.    |
| Procedure             | \[A01\] Click the “Tablo” button.                                  |
|                       | \[V01\] Observe that a warning about missing information shows up. |
| Cleanup               | Select different water source type.                                |

DE.NVB.LG
---------

| TC ID                 | DE.NVB.LG                                   |
|-----------------------|---------------------------------------------|
| Purpose               | Return to the welcome page.                 |
| Requirements          | UI.LG.BT.05                                 |
| Priority              | H                                           |
| Estimated Time Needed | 1 min                                       |
| Dependency            | Admin should create the user.               |
| Setup                 | Return to the welcome page.                 |
| Procedure             | \[A01\] Click the logo or the “WQPMS”       |
|                       | \[V01\] Observe that welcome page shows up. |
| Cleanup               | Logout.                                     |

DE.NVB.LO
---------

| TC ID                 | DE.NVB.LO                                                               |
|-----------------------|-------------------------------------------------------------------------|
| Purpose               | Logout from the system.                                                 |
| Requirements          | UI.LG.BT.05                                                             |
| Priority              | H                                                                       |
| Estimated Time Needed | 1 min                                                                   |
| Dependency            | User should be logged in to the system.                                 |
| Setup                 | Logout from the system.                                                 |
| Procedure             | \[A01\] Click the “Çıkış Yap” button.                                   |
|                       | \[V01\] Observe that the user is logged out and the login page appears. |
| Cleanup               | \-                                                                      |

DE.NVB.AK
---------

| TC ID                 | DE.NVB.AK                                                                                                 |
|-----------------------|-----------------------------------------------------------------------------------------------------------|
| Purpose               | Select water source type.                                                                                 |
| Requirements          | UI.LG.BT.05                                                                                               |
| Priority              | H                                                                                                         |
| Estimated Time Needed | 10 seconds.                                                                                               |
| Dependency            | User should be logged in to the system.                                                                   |
| Setup                 | Select water source type.                                                                                 |
| Procedure             | \[A01\] Click the “Akarsu” button                                                                         |
|                       | \[V01\] Observe that “Akarsu” button is selected and parameters of the selected water source type appear. |
| Cleanup               | Click the logo or the “WQPMS”.                                                                            |

DE.NVB.DN
---------

| TC ID                 | DE.NVB.DN                                                                                                |
|-----------------------|----------------------------------------------------------------------------------------------------------|
| Purpose               | Select water source type.                                                                                |
| Requirements          | UI.LG.BT.05                                                                                              |
| Priority              | H                                                                                                        |
| Estimated Time Needed | 10 seconds.                                                                                              |
| Dependency            | User should be logged in to the system.                                                                  |
| Setup                 | Select water source type.                                                                                |
| Procedure             | \[A01\] Click the “Deniz” button                                                                         |
|                       | \[V01\] Observe that “Deniz” button is selected and parameters of the selected water source type appear. |
| Cleanup               | Click the logo or the “WQPMS”.                                                                           |

DE.NVB.GL
---------

| TC ID                 | DE.NVB.GL                                                                                              |
|-----------------------|--------------------------------------------------------------------------------------------------------|
| Purpose               | Select water source type.                                                                              |
| Requirements          | UI.LG.BT.05                                                                                            |
| Priority              | H                                                                                                      |
| Estimated Time Needed | 10 seconds.                                                                                            |
| Dependency            | User should be logged in to the system.                                                                |
| Setup                 | Select water source type.                                                                              |
| Procedure             | \[A01\] Click the “Göl” button                                                                         |
|                       | \[V01\] Observe that “Göl” button is selected and parameters of the selected water source type appear. |
| Cleanup               | Click the logo or the “WQPMS”.                                                                         |

DE.NVB.AR
---------

| TC ID                 | DE.NVB.AR                                                                                                 |
|-----------------------|-----------------------------------------------------------------------------------------------------------|
| Purpose               | Select water source type.                                                                                 |
| Requirements          | UI.LG.BT.05                                                                                               |
| Priority              | H                                                                                                         |
| Estimated Time Needed | 10 seconds.                                                                                               |
| Dependency            | User should be logged in to the system.                                                                   |
| Setup                 | Select water source type.                                                                                 |
| Procedure             | \[A01\] Click the “Arıtma” button                                                                         |
|                       | \[V01\] Observe that “Arıtma” button is selected and parameters of the selected water source type appear. |
| Cleanup               | Click the logo or the “WQPMS”.                                                                            |

DE.LC.IN
--------

| TC ID                 | DE.LC.IN                                                                       |
|-----------------------|--------------------------------------------------------------------------------|
| Purpose               | Select location.                                                               |
| Requirements          | DE.NVB.AK - DE.NVB.DN - DE.NVB.GL - DE.NVB.AR                                  |
| Priority              | H                                                                              |
| Estimated Time Needed | 30 seconds.                                                                    |
| Dependency            | Water source type should be selected.                                          |
| Setup                 | Select location.                                                               |
| Procedure             | \[A01\] Select the dropdown labeled as “Numune Adı”.                           |
|                       | \[V01\] Observe that location information of the selected sample name show up. |
| Cleanup               | Select different water source type.                                            |

DE.PR.IN.01
-----------

| TC ID                 | DE.PR.IN.01                                          |
|-----------------------|------------------------------------------------------|
| Purpose               | Enter valid result values.                           |
| Requirements          | DE.NVB.AK - DE.NVB.DN - DE.NVB.GL - DE.NVB.AR        |
| Priority              | H                                                    |
| Estimated Time Needed | 5 minutes.                                           |
| Dependency            | Water source type should be selected.                |
| Setup                 | Enter valid result values.                           |
| Procedure             | \[A01\] Enter test result value for each parameters. |
|                       | \[V01\] Observe that entered value is valid.         |
| Cleanup               | Select different water source type.                  |

DE.PR.IN.02
-----------

| TC ID                 | DE.PR.IN.02                                                             |
|-----------------------|-------------------------------------------------------------------------|
| Purpose               | Enter missing or invalid result values.                                 |
| Requirements          | DE.NVB.AK - DE.NVB.DN - DE.NVB.GL - DE.NVB.AR                           |
| Priority              | H                                                                       |
| Estimated Time Needed | 5 minutes.                                                              |
| Dependency            | Water source type should be selected.                                   |
| Setup                 | Enter missing or invalid result values.                                 |
| Procedure             | \[A01\] Enter test result value with missing or invalid value.          |
|                       | \[V01\] Observe that a warning about missing or invalid values show up. |
| Cleanup               | Select different water source type.                                     |

DE.SB.BT.01
-----------

| TC ID                 | DE.SB.BT.01                                                                                |
|-----------------------|--------------------------------------------------------------------------------------------|
| Purpose               | Click the “Veri Gir” button with valid values of test results have entered.                |
| Requirements          | DE.PR.IN.01 & DE.LC.IN                                                                     |
| Priority              | H                                                                                          |
| Estimated Time Needed | 30 seconds.                                                                                |
| Dependency            | User should have entered valid values for each parameters.                                 |
| Setup                 | Click the “Veri Gir” button with valid values of test results have entered.                |
| Procedure             | \[A01\] Click the “Veri Gir” button.                                                       |
|                       | \[V01\] Observe that data has been added to the database and a successful massage show up. |
| Cleanup               | Select different water source type.                                                        |

DE.SB.BT.02
-----------

| TC ID                 | DE.SB.BT.02                                                                              |
|-----------------------|------------------------------------------------------------------------------------------|
| Purpose               | Click the “Veri Gir” button with invalid or missing values of test results have entered. |
| Requirements          | DE.NVB.AK - DE.NVB.DN - DE.NVB.GL - DE.NVB.AR                                            |
| Priority              | H                                                                                        |
| Estimated Time Needed | 30 seconds.                                                                              |
| Dependency            | User should have entered invalid or missing values.                                      |
| Setup                 | Click the “Veri Gir” button with invalid or missing values of test results have entered. |
| Procedure             | \[A01\] Click the “Veri Gir” button.                                                     |
|                       | \[V01\] Observe that a warning about missing or invalid values show up.                  |
| Cleanup               | Select different water source type.                                                      |

AD.US.AD.01
-----------

<table>
<thead>
<tr class="header">
<th>TC ID</th>
<th>AD.US.AD.01</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Purpose</td>
<td>Add a new user to the system</td>
</tr>
<tr class="even">
<td>Requirements</td>
<td>UI.LG.BT.04</td>
</tr>
<tr class="odd">
<td>Priority</td>
<td>H</td>
</tr>
<tr class="even">
<td>Estimated Time Needed</td>
<td>1 min</td>
</tr>
<tr class="odd">
<td>Dependency</td>
<td>Admin should be logged in to the system</td>
</tr>
<tr class="even">
<td>Setup</td>
<td>Add new user to the system</td>
</tr>
<tr class="odd">
<td>Procedure</td>
<td><p>[A01] Select “Add new user” button</p>
<p>[A02] Input user credentials and user type</p>
<p>[V01] “User successfully created” message shown</p></td>
</tr>
<tr class="even">
<td>Cleanup</td>
<td>Close page or log out</td>
</tr>
</tbody>
</table>

AD.US.AD.02
-----------

<table>
<thead>
<tr class="header">
<th>TC ID</th>
<th>AD.US.AD.02</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Purpose</td>
<td>Generate an error message if there is missing information present when adding a user</td>
</tr>
<tr class="even">
<td>Requirements</td>
<td>UI.LG.BT.04</td>
</tr>
<tr class="odd">
<td>Priority</td>
<td>H</td>
</tr>
<tr class="even">
<td>Estimated Time Needed</td>
<td>1 min</td>
</tr>
<tr class="odd">
<td>Dependency</td>
<td>Admin should be logged in to the system</td>
</tr>
<tr class="even">
<td>Setup</td>
<td>Generate an error message if there is missing information present when adding a user</td>
</tr>
<tr class="odd">
<td>Procedure</td>
<td><p>[A01] Select “Add new user” button</p>
<p>[A02] Input user credentials and user type with missing information</p>
<p>[V01] “An error occurred, please fill in the blanks” error message shown</p></td>
</tr>
<tr class="even">
<td>Cleanup</td>
<td>Close page or log out</td>
</tr>
</tbody>
</table>

AD.US.UP.01
-----------

<table>
<thead>
<tr class="header">
<th>TC ID</th>
<th>AD.US.UP.01</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Purpose</td>
<td>Update user information</td>
</tr>
<tr class="even">
<td>Requirements</td>
<td>UI.LG.BT.04</td>
</tr>
<tr class="odd">
<td>Priority</td>
<td>H</td>
</tr>
<tr class="even">
<td>Estimated Time Needed</td>
<td>1 min</td>
</tr>
<tr class="odd">
<td>Dependency</td>
<td>Admin should be logged in to the system</td>
</tr>
<tr class="even">
<td>Setup</td>
<td>Update user information</td>
</tr>
<tr class="odd">
<td>Procedure</td>
<td><p>[A01] Select “Update user” button</p>
<p>[A02] Input user credentials and user type</p>
<p>[V01] “User successfully updated” message shown</p></td>
</tr>
<tr class="even">
<td>Cleanup</td>
<td>Close page or log out</td>
</tr>
</tbody>
</table>

AD.US.UP.02
-----------

<table>
<thead>
<tr class="header">
<th>TC ID</th>
<th>AD.US.UP.02</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Purpose</td>
<td>Generate an error message if there is missing information present when updating user information</td>
</tr>
<tr class="even">
<td>Requirements</td>
<td>UI.LG.BT.04</td>
</tr>
<tr class="odd">
<td>Priority</td>
<td>H</td>
</tr>
<tr class="even">
<td>Estimated Time Needed</td>
<td>1 min</td>
</tr>
<tr class="odd">
<td>Dependency</td>
<td>Admin should be logged in to the system</td>
</tr>
<tr class="even">
<td>Setup</td>
<td>Generate an error message if there is missing information present when updating user information</td>
</tr>
<tr class="odd">
<td>Procedure</td>
<td><p>[A01] Select “Update user” button</p>
<p>[A02] Input user credentials and user type with missing information</p>
<p>[V01] “An error occurred, please fill in the blanks” error message shown</p></td>
</tr>
<tr class="even">
<td>Cleanup</td>
<td>Close page or log out</td>
</tr>
</tbody>
</table>

AD.US.DL
--------

<table>
<thead>
<tr class="header">
<th>TC ID</th>
<th>AD.US.DL</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Purpose</td>
<td>Delete a user from the system</td>
</tr>
<tr class="even">
<td>Requirements</td>
<td>UI.LG.BT.04</td>
</tr>
<tr class="odd">
<td>Priority</td>
<td>H</td>
</tr>
<tr class="even">
<td>Estimated Time Needed</td>
<td>1 min</td>
</tr>
<tr class="odd">
<td>Dependency</td>
<td>Admin should be logged in to the system</td>
</tr>
<tr class="even">
<td>Setup</td>
<td>Delete a user from the system</td>
</tr>
<tr class="odd">
<td>Procedure</td>
<td><p>[A01] Select “Delete user” button</p>
<p>[A02] Select user from drop-down list</p>
<p>[A03] Select “Submit” button</p>
<p>[V01] “User successfully deleted” message shown</p></td>
</tr>
<tr class="even">
<td>Cleanup</td>
<td>Close page or log out</td>
</tr>
</tbody>
</table>

AD.LC.AD.01
-----------

<table>
<thead>
<tr class="header">
<th>TC ID</th>
<th>AD.LC.AD.01</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Purpose</td>
<td>Add a new location to the system</td>
</tr>
<tr class="even">
<td>Requirements</td>
<td>UI.LG.BT.04</td>
</tr>
<tr class="odd">
<td>Priority</td>
<td>H</td>
</tr>
<tr class="even">
<td>Estimated Time Needed</td>
<td>1 min</td>
</tr>
<tr class="odd">
<td>Dependency</td>
<td>Admin should be logged in to the system</td>
</tr>
<tr class="even">
<td>Setup</td>
<td>Add a new location to the system</td>
</tr>
<tr class="odd">
<td>Procedure</td>
<td><p>[A01] Select “Add location” button</p>
<p>[A02] Input required information</p>
<p>[A03] Select “Submit” button</p>
<p>[V01] “Location successfully added” message shown</p></td>
</tr>
<tr class="even">
<td>Cleanup</td>
<td>Close page or logout</td>
</tr>
</tbody>
</table>

AD.LC.AD.02
-----------

<table>
<thead>
<tr class="header">
<th>TC ID</th>
<th>AD.LC.AD.02</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Purpose</td>
<td>Generate an error message if there is missing information present when adding a new location</td>
</tr>
<tr class="even">
<td>Requirements</td>
<td>UI.LG.BT.04</td>
</tr>
<tr class="odd">
<td>Priority</td>
<td>H</td>
</tr>
<tr class="even">
<td>Estimated Time Needed</td>
<td>1 min</td>
</tr>
<tr class="odd">
<td>Dependency</td>
<td>Admin should be logged in to the system</td>
</tr>
<tr class="even">
<td>Setup</td>
<td>Generate an error message if there is missing information present when adding a new location</td>
</tr>
<tr class="odd">
<td>Procedure</td>
<td><p>[A01] Select “Add location” button</p>
<p>[A02] Input missing information</p>
<p>[A03] Select “Submit” button</p>
<p>[V01] “Location could not be added, please fill in required areas” message shown</p></td>
</tr>
<tr class="even">
<td>Cleanup</td>
<td>Close page or log out</td>
</tr>
</tbody>
</table>

AD.DT.UP.01
-----------

<table>
<thead>
<tr class="header">
<th>TC ID</th>
<th>AD.DT.UP.01</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Purpose</td>
<td>Update data</td>
</tr>
<tr class="even">
<td>Requirements</td>
<td>UI.LG.BT.04</td>
</tr>
<tr class="odd">
<td>Priority</td>
<td>H</td>
</tr>
<tr class="even">
<td>Estimated Time Needed</td>
<td>1 min</td>
</tr>
<tr class="odd">
<td>Dependency</td>
<td>Admin should be logged in to the system</td>
</tr>
<tr class="even">
<td>Setup</td>
<td>Update data</td>
</tr>
<tr class="odd">
<td>Procedure</td>
<td><p>[A01] Select “Update data” button</p>
<p>[A02] Input required information</p>
<p>[A03] Select “Submit” button</p>
<p>[V01] “Data successfully updated” message shown</p></td>
</tr>
<tr class="even">
<td>Cleanup</td>
<td>Close page or log out</td>
</tr>
</tbody>
</table>

AD.DT.UP.02
-----------

<table>
<thead>
<tr class="header">
<th>TC ID</th>
<th>AD.DT.UP.02</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Purpose</td>
<td>Generate an error message if there is missing information present when updating data</td>
</tr>
<tr class="even">
<td>Requirements</td>
<td>UI.LG.BT.04</td>
</tr>
<tr class="odd">
<td>Priority</td>
<td>H</td>
</tr>
<tr class="even">
<td>Estimated Time Needed</td>
<td>1 min</td>
</tr>
<tr class="odd">
<td>Dependency</td>
<td>Admin should be logged in to the system</td>
</tr>
<tr class="even">
<td>Setup</td>
<td>Generate an error message if there is missing information present when updating data</td>
</tr>
<tr class="odd">
<td>Procedure</td>
<td><p>[A01] Select “Update” button</p>
<p>[A02] Input missing information</p>
<p>[A03] Select “Submit” button</p>
<p>[V01] “Data could not be updated, please fill in required areas” message shown</p></td>
</tr>
<tr class="even">
<td>Cleanup</td>
<td>Close page or log out</td>
</tr>
</tbody>
</table>

AD.DT.DL
--------

<table>
<thead>
<tr class="header">
<th>TC ID</th>
<th>AD.DT.DL</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Purpose</td>
<td>Delete data from the system</td>
</tr>
<tr class="even">
<td>Requirements</td>
<td>UI.LG.BT.04</td>
</tr>
<tr class="odd">
<td>Priority</td>
<td>H</td>
</tr>
<tr class="even">
<td>Estimated Time Needed</td>
<td>1 min</td>
</tr>
<tr class="odd">
<td>Dependency</td>
<td>Admin should be logged in to the system</td>
</tr>
<tr class="even">
<td>Setup</td>
<td>Delete data from the system</td>
</tr>
<tr class="odd">
<td>Procedure</td>
<td><p>[A01] Select “Delete data” button</p>
<p>[A02] Select data from drop-down list</p>
<p>[A03] Select “Submit” button</p>
<p>[V01] “Data successfully deleted” message shown</p></td>
</tr>
<tr class="even">
<td>Cleanup</td>
<td>Close page or log out</td>
</tr>
</tbody>
</table>
