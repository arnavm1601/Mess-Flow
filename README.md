# MessFlow Lite

**MessFlow Lite** is a browser-based hostel mess management system
developed as an MCA Database Management System (DBMS) mini project. It
helps organize student records, daily meal menus, meal attendance,
ingredient inventory, food production, and food-waste tracking in one
interface.

The application uses **SQLite through SQL.js and WebAssembly**. The
database is stored locally in the browser using **IndexedDB**, so a
separate database server is not required.

> **Project type:** Academic DBMS mini project / browser-based
> prototype\
> **Storage model:** Local to the browser and device\
> **Backend server:** Not required

------------------------------------------------------------------------

## Table of Contents

-   [Features](#features)
-   [Technology Stack](#technology-stack)
-   [Project Structure](#project-structure)
-   [Getting Started](#getting-started)
-   [Using the Application](#using-the-application)
-   [Database Design](#database-design)
-   [Backup and Restore](#backup-and-restore)
-   [Testing Checklist](#testing-checklist)
-   [Known Limitations](#known-limitations)
-   [Future Enhancements](#future-enhancements)
-   [Documentation](#documentation)
-   [Contributors](#contributors)

------------------------------------------------------------------------

## Features

### Dashboard

-   Displays active student and meal-related summaries.
-   Shows low-stock ingredient information.
-   Displays a seven-day food-waste chart based on recorded data.

### Student Management

-   Add, edit, search, and delete student records.
-   Store a unique student code, name, contact details, and optional
    hostel/room references.
-   Prevent duplicate student codes through a database uniqueness
    constraint.

### Menu Planning

-   Create date-specific breakfast, lunch, and dinner menus.
-   Add multiple food items to a menu plan.
-   Prevent duplicate plans for the same date and meal type.

### Meal Attendance

-   Record group meal headcounts or individual student attendance.
-   Associate attendance records with a service date and meal type.
-   Apply database constraints to prevent duplicate records in supported
    cases.

### Inventory Management

-   Maintain ingredient names, units, current stock, and minimum stock
    levels.
-   Record purchases, consumption, and stock adjustments.
-   Track inventory movement history.
-   Check stock availability before consumption.

### Food Production and Waste

-   Record food prepared and food served.
-   Record leftover/wasted quantities and reasons.
-   Validate quantities so served food does not exceed prepared food.

### Reports and Exports

-   Filter reports by date range.
-   Export food-waste and meal-attendance records as CSV files.
-   Download the complete SQLite database as a `.sqlite` backup.

------------------------------------------------------------------------

## Technology Stack

  Technology        Purpose
  ----------------- ------------------------------------------------
  HTML5             Application structure
  CSS3              Layout, styling, and responsive design
  JavaScript        Application logic and interactions
  Bootstrap 5.3.3   Responsive UI components
  SQLite            Relational database
  SQL.js 1.10.3     Runs SQLite in the browser through WebAssembly
  IndexedDB         Stores the database locally in the browser
  Chart.js 4.4.7    Dashboard charts

The libraries are loaded from public CDNs. An internet connection is
therefore required when the application loads these dependencies, unless
they are downloaded and configured locally.

------------------------------------------------------------------------

## Project Structure

``` text
Mess Flow/
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── app.js
│   └── database.js
├── database/
│   └── schema.sql
├── docs/
│   ├── PROJECT_REPORT.md
│   ├── ER_DIAGRAM.md
│   ├── DBMS_DEMONSTRATION.md
│   ├── DATABASE_DESIGN.md
│   └── VIVA_PREPARATION.md
└── README.md
```

  -----------------------------------------------------------------------
  File / Folder                       Description
  ----------------------------------- -----------------------------------
  `index.html`                        Main browser entry point

  `css/style.css`                     Application styling and responsive
                                      layouts

  `js/app.js`                         Page rendering, forms, validation,
                                      reports, exports, and user
                                      interactions

  `js/database.js`                    SQLite initialization, demo data,
                                      query helpers, persistence, and
                                      database export

  `database/schema.sql`               Standalone SQLite schema for
                                      database inspection

  `docs/`                             Project report, ER model, database
                                      design, SQL examples, and viva
                                      preparation
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Getting Started

### Option 1: Run locally

1.  Download or clone this repository.
2.  Extract the ZIP file if you downloaded the repository as a ZIP.
3.  Open the project folder.
4.  Open `index.html` in a recent version of Chrome, Edge, Firefox, or
    Safari.
5.  Keep an internet connection available so the browser can load
    SQL.js, Bootstrap, and Chart.js from their CDNs.

No Node.js, PHP, XAMPP, MySQL, or separate database server is required
for the current version.

If your browser blocks scripts or WebAssembly when opening the file
directly, use the GitHub Pages option below or serve the folder through
a simple local static web server.

### Option 2: Run using GitHub Pages

1.  Create a GitHub repository and upload the project files.
2.  Make sure `index.html` is in the repository root.
3.  Open the repository's **Settings → Pages**.
4.  Under **Build and deployment**, select **Deploy from a branch**.
5.  Select the `main` branch and the `/ (root)` folder.
6.  Save the settings and wait for GitHub Pages to publish the site.
7.  Open the Pages URL shown in the repository settings.

GitHub Pages hosts the static application files. The database is still
stored in each visitor's own browser using IndexedDB; it is not a shared
database between users.

------------------------------------------------------------------------

## Using the Application

On first launch, the application creates the SQLite database and inserts
fictional demonstration records so the dashboard and tables have data to
display.

Suggested workflow:

1.  Open **Students** and review or add student records.
2.  Open **Menus** and create a menu for a selected date and meal.
3.  Open **Meal Attendance** and record a group headcount or individual
    attendance.
4.  Open **Inventory** and add ingredients or record a purchase.
5.  Record ingredient consumption when stock is used.
6.  Open **Food Waste** and record prepared, served, and wasted
    quantities.
7.  Open **Reports** to filter records and export CSV files.

The sample student and operational records are fictional. Remove or
replace demonstration records before entering any real data.

------------------------------------------------------------------------

## Database Design

The project uses a relational SQLite database with the following 11 main
tables:

  -----------------------------------------------------------------------
  Table                               Purpose
  ----------------------------------- -----------------------------------
  `hostels`                           Stores hostel details

  `rooms`                             Stores rooms associated with
                                      hostels

  `students`                          Stores student and room/hostel
                                      references

  `meal_types`                        Stores meal categories such as
                                      breakfast, lunch, and dinner

  `menu_plans`                        Stores a meal plan for a date and
                                      meal type

  `menu_items`                        Stores individual food items within
                                      a menu plan

  `ingredients`                       Stores ingredient details and
                                      current stock

  `inventory_transactions`            Stores purchases, consumption, and
                                      adjustments

  `meal_attendance`                   Stores individual attendance or
                                      group headcounts

  `food_production`                   Stores food prepared and served
                                      quantities

  `food_waste`                        Stores waste quantities and related
                                      reasons
  -----------------------------------------------------------------------

### DBMS Concepts Demonstrated

-   Relational schema design
-   Primary keys and foreign keys
-   `UNIQUE`, `NOT NULL`, `DEFAULT`, and `CHECK` constraints
-   One-to-many relationships
-   Normalization principles (1NF, 2NF, and 3NF)
-   SQL `INSERT`, `UPDATE`, `DELETE`, and `SELECT`
-   Joins, aggregate functions, `GROUP BY`, `HAVING`, and subqueries
-   Indexes and transactions

See the files in [`docs/`](docs/) for the ER model, detailed database
design, SQL examples, and viva preparation.

------------------------------------------------------------------------

## Backup and Restore

### Download a backup

1.  Select **Backup** or **Download backup** in the application.
2.  Save the generated `.sqlite` file in a safe location.
3.  Keep periodic backups because browser site data can be cleared.

### Restore a backup

1.  Select **Restore**.
2.  Choose a valid MessFlow SQLite backup file (`.sqlite` or `.db`).
3.  Confirm the replacement when prompted.

**Warning:** Restoring a backup replaces the database currently stored
in that browser. Download a backup of the current data first if you need
to keep it.

CSV files are intended for spreadsheet analysis. They are not a
replacement for a full SQLite database backup.

------------------------------------------------------------------------

## Testing Checklist

Run these checks in a browser before presenting or submitting the
project:

-   [ ] Application opens and the local database initializes.
-   [ ] Dashboard displays the available demonstration data.
-   [ ] A student can be added, edited, searched, and deleted.
-   [ ] A duplicate student code is rejected.
-   [ ] A menu can be created for a date and meal type.
-   [ ] A duplicate menu plan for the same date and meal is rejected.
-   [ ] Group or individual meal attendance can be recorded.
-   [ ] Duplicate group attendance is rejected.
-   [ ] Inventory purchases and consumption update the stock correctly.
-   [ ] Consumption greater than available stock is rejected.
-   [ ] Food production and waste quantities are validated.
-   [ ] Date-filtered reports display the selected records.
-   [ ] CSV exports download successfully.
-   [ ] SQLite backup downloads successfully.
-   [ ] A backup can be restored after confirmation.
-   [ ] Saved data remains available after refreshing the same browser
    profile.

Do not mark a test as passed until it has actually been executed and
checked.

------------------------------------------------------------------------

## Known Limitations

-   This is a **single-browser, single-device prototype**. It does not
    synchronize data between users or devices.
-   There is no login system or role-based access control in the current
    version.
-   Data is stored in browser IndexedDB. Clearing browser site data can
    delete the locally stored database.
-   External libraries are loaded from CDNs, so an internet connection
    is needed unless dependencies are bundled locally.
-   Inventory movements are recorded, but ingredient consumption is not
    automatically calculated from recipes.
-   Quantities should be entered using consistent units. The application
    does not perform unit conversion.
-   The project is an academic prototype and has not been presented as a
    production-ready system.

------------------------------------------------------------------------

## Future Enhancements

-   Add user authentication and role-based permissions.
-   Add a centralized backend and shared database for multiple users.
-   Add audit logs for important changes.
-   Add unit-aware inventory and reporting.
-   Link recipes to ingredients and calculate ingredient consumption
    automatically.
-   Add supplier, purchase-order, and expense management.
-   Improve report generation and downloadable PDF summaries.
-   Bundle dependencies for offline use.
-   Add automated browser tests and expanded validation.

------------------------------------------------------------------------

## Documentation

Additional project documentation is available in the [`docs/`](docs/)
folder:

-   [Project Report](docs/PROJECT_REPORT.md)
-   [ER Diagram](docs/ER_DIAGRAM.md)
-   [Database Design](docs/DATABASE_DESIGN.md)
-   [DBMS Demonstration Queries](docs/DBMS_DEMONSTRATION.md)
-   [Viva Preparation](docs/VIVA_PREPARATION.md)

------------------------------------------------------------------------

## Contributors

-   **Arnav Mittal**
-   **Anirudh Govil**
-   **Debojeet Kumar Palit**

Developed as an academic mini project for the **Database Management
System (DBMS)** course.

------------------------------------------------------------------------

## License

This repository was created for academic and educational purposes. No
separate open-source license is currently specified. Third-party
libraries remain subject to their respective licenses.
