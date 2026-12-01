<h1 align="center">👔 Elite Wardrobe POS</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Java_11-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 11" />
  <img src="https://img.shields.io/badge/Java_Swing-007396?style=for-the-badge&logo=java&logoColor=white" alt="Swing" />
  <img src="https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/JasperReports-333333?style=for-the-badge" alt="JasperReports" />
</p>

<p align="center">
  <strong>Elite Wardrobe</strong> is a comprehensive desktop Point of Sale (POS) and inventory management system built with Java Swing. It features integrated invoicing, stock management, and a customer loyalty program.
</p>

> *Note: This is one of my early foundational projects, built to explore desktop application development, complex relational database management, and report generation. It served as a stepping stone to my later enterprise web and mobile applications.*

---

## 📖 Overview

**Elite Wardrobe** is an offline retail management application designed for clothing businesses. It streamlines the entire retail workflow—from receiving stock via GRNs (Goods Received Notes) to generating customer invoices, applying discounts, and awarding loyalty points. It uses a monolithic Swing MVC-style architecture backed by a local MySQL database.

## ✨ Key Features

### 🛒 Point of Sale (POS) & Invoicing
- Interactive product selection and invoice generation.
- Automatic calculation of totals, discounts, and payment balances.
- Printable PDF invoices generated via JasperReports.
- Integrated customer loyalty point earning, redemption, and history.

### 📦 Inventory & Stock Management
- Track products across brands, categories, sizes, colors, and seasons.
- Generate GRNs (Goods Received Notes) for supplier deliveries.
- Automated stock quantity updates upon GRN creation and sales.

### 👥 User & Supplier Management
- Role-based navigation for Admin, Cashier, Stores, HR, and Sales.
- Customer registration, search, and invoice history tracking.
- Supplier management with company and supplier type categorizations.

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Language** | Java 11 |
| **UI Framework** | Java Swing / AWT, FlatLaf 3.4.1 (Modern Themes) |
| **Database** | MySQL (Connector/J 8.0.33) |
| **Reporting** | JasperReports 6.20.5, OpenPDF |
| **Utilities** | Jackson (JSON), JCalendar, Swing Toast Notifications |
| **Build Tool** | Apache Ant (NetBeans) |

*(Note: Java 11 is the recommended runtime environment. Compatibility with later Java versions has not been fully tested. All dependencies are bundled within the NetBeans Ant project configuration.)*

## 📸 System Showcase

| Login Screen | Stores Dashboard |
| :---: | :---: |
| <img src="assets/login-screen.png" alt="Login"> | <img src="assets/stores-role-screen.png" alt="Dashboard"> |

| Product Management | Employee Management |
| :---: | :---: |
| <img src="assets/product-management-screen.png" alt="Products"> | <img src="assets/employee-managament-screen.png" alt="Employees"> |

## 📊 Feature Status

| Module | Status |
| :--- | :--- |
| User Authentication & Roles | ✅ Complete |
| Point of Sale & Invoicing | ✅ Complete |
| Inventory & Stock (GRN) | ✅ Complete |
| Customer & Loyalty | ✅ Complete |
| Supplier Management | ✅ Complete |
| JasperReports Integration | ✅ Complete |
| Advanced Analytics Dashboards | 🚧 Partial (Basic JFreeChart utilities exist, but comprehensive dashboard integration is incomplete) |
| Employee HR/Scheduling | 🚧 Partial (Employee data management exists, but advanced scheduling workflows are not implemented) |

## 🏗️ System Architecture

The project is a **monolithic desktop application** utilizing a Swing MVC-style architecture:

1. **UI Layer:** NetBeans-generated Swing frames (launched via `gui.SignInWindown`) capture user input and trigger event handlers.
2. **Data Access Layer:** A centralized JDBC utility (`model.MySQL21`) manages database connections and executes SQL queries. Database operations are handled through direct JDBC calls using dynamically constructed SQL statements.
3. **Reporting Pipeline:** Swing table data is converted directly using a `JRTableModelDataSource` and sent to `.jasper` templates to generate dynamic PDF reports and invoices.
4. **Session State:** The logged-in employee's email is stored in a static in-memory field, while the role is passed directly to the dashboard UI to manage navigation visibility.

## 🗄️ Database Schema

The application uses a relational MySQL database to manage employees, products, inventory, sales, customers, and suppliers.

Key entities include:
- **Users:** `employee`, `employee_type`, `employee_details`, `employee_address`
- **Catalog:** `product`, `brand`, `product_category`, `size`, `color`, `fashion_season`
- **Inventory:** `stock`, `grn` (Goods Received Note), `grn_item`
- **Sales:** `invoice`, `invoice_item`, `payment_method`, `discount`
- **Loyalty:** `customer`, `loyalty_point_transaction`
- **Suppliers:** `supplier`, `supplier_type`, `company`

**Key Relationships:**
- An invoice contains multiple invoice items.
- A GRN contains multiple GRN items.
- Products are associated with categories, brands, sizes, and colors.
- Loyalty transactions track points earned and redeemed by customers.

**Entity-Relationship Diagram (Quadrants):**
*(Hover or click to view the full schema)*
<p align="center">
  <img src="assets/left-top-er-diagram.png" width="49%" alt="ER Diagram Left Top">
  <img src="assets/right-top-er-diagram.png" width="49%" alt="ER Diagram Right Top">
</p>
<p align="center">
  <img src="assets/left-bottom-er-diagram.png" width="49%" alt="ER Diagram Left Bottom">
  <img src="assets/right-bottom-er-diagram.png" width="49%" alt="ER Diagram Right Bottom">
</p>

> *Note: The raw database design file (`.mwb`) and SQL schema (`.sql`) can be found in the `database/` folder of this repository.*

## ⚙️ Installation & Setup

### Prerequisites
- JDK 11 or later
- MySQL Server
- NetBeans IDE with Java support

### Database Setup
1. Import the SQL file located in the `database/` folder. *(Note: The script automatically creates the `elite_wardrobe` database).*
2. Configure the database connection credentials in `model/MySQL21.java`.

### Running the Application
1. Clone or download this repository.
2. Open the project in NetBeans.
3. Resolve any missing project dependencies.
4. Build the project using Apache Ant.
5. Run the application using the `gui.SignInWindown` login frame.

## 🚀 Known Limitations & Future Enhancements

*(Note: As an early foundational project, the following production-level improvements were identified for future iterations).*
- [ ] **Security:** Implement Prepared Statements to prevent SQL injection (currently uses string concatenation).
- [ ] **Security:** Add password hashing (e.g., BCrypt) instead of plaintext storage.
- [ ] **Security:** Enforce role-based authorization at the application and data-access layers rather than relying solely on UI component visibility and button restrictions.
- [ ] **Infrastructure:** Move hardcoded database credentials and report templates to external config files.
- [ ] **Database:** Wrap critical operations (like invoice generation and stock deduction) in ACID transactions (current implementation uses auto-commit, risking partial saves).
- [ ] **Testing:** Add JUnit tests for pricing calculations, discounts, and stock updates.

## 👨‍💻 Author

**Himansu Nethsara Ranasinghe**
- 🎓 BSc (Hons) Software Engineering Undergraduate (JIAT / BCU)
- 🔗 [LinkedIn](https://www.linkedin.com/in/himansu-nethsara/)
- 🐙 [GitHub](https://github.com/HimansuNethsara)