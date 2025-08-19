# 📦 Inventory Management System
<img width="236" height="213" alt="download (1)" src="https://github.com/user-attachments/assets/3deb111c-b0e3-45c3-9535-2c755bac0afe" />




## 📌 Project Title
**InventraX – Inventory Management System**

---

## 👥 Team Information
**Team Name:** InventraX  
**Course:** CSE-404 (Software Engineering & ISD Laboratory)  
**Semester:** 4th Year, 1st Semester  
**University:** Jahangirnagar University  

### 🧑‍💻 Team Members
- **Rownak Ashique Haque (361)**
- **Jannatul Ferdous Ankhi (374)**
- **Saifur Rahman (385)**
- **Kazi Mashfiq Hossain Mahi (401)**

---

## 🎯 Objective
The main objective of the *Inventory Management System (InventraX)* is to design and implement a software solution that:

- Simplifies and automates **inventory tracking**.  
- Provides role-based access for **Admin, Employees, and Suppliers**.  
- Supports efficient **billing and sales management**.  
- Ensures **scalability** and **usability** for real-world business operations.  
- Improves accuracy, reduces manual effort, and enhances decision-making through digital inventory control. 


## Project Flow Screens and Flow

### 1. Login Screen
- **Action:** User enters username and password.
- **Flow:**
  - If login successful → **Dashboard**
  - If login fails → **Error message** displayed

---

### 2. Dashboard
- **Description:** Displays shortcuts to all modules.
- **Modules:**
  - Employee Management
  - Supplier Management
  - Product Management
  - Billing & Sales
- **Notes:** User role controls visibility (e.g., Salesperson only sees Billing).

---

### 3. Employee Management
- **Options:** Add, Edit, Delete, Search Employee
- **Flow:**  
  `Dashboard → Employee Management → Action → Confirmation`

---

### 4. Supplier Management
- **Options:** Add, Edit, Delete, Search Supplier
- **Flow:**  
  `Dashboard → Supplier Management → Action → Confirmation`

---

### 5. Product Management
- **Options:** Add Product, Edit Product, Delete Product, Search Product, Category Management
- **Flow:**  
  `Dashboard → Product Management → Action → Updated List`

---

### 6. Billing & Sales
- **Subscreens:** 
  1. Product List
  2. Add to Cart
  3. Bill Calculation
  4. Generate Invoice
  5. Print Invoice
- **Flow:**  
  `Dashboard → Billing & Sales → Cart → Invoice → Print → Back to Dashboard`

---

### 7. Logout
- **Action:** Redirects to Login screen after confirmation
- **Flow:**  
Login → Dashboard 
Dashboard → Employee → [Add/Edit/Delete/Search] 
Dashboard → Supplier → [Add/Edit/Delete/Search] 
Dashboard → Product → [Add/Edit/Delete/Category] 
Dashboard → Billing → [Cart → Bill Calculation → Invoice → Print] 
Dashboard → Logout

# InventraX – Inventory & Employee Management System

## 4. User Interface (UI Details)

### Login Screen
- **Visuals:** 
  - Two input fields (Username, Password)
  - Login button
  - Forgot Password link
- **Sounds:** 
  - Button click sound on Login
  - Error alert sound if login fails

---

### Dashboard
- **Visuals:** 
  - Tiles/cards for each module (Employee, Supplier, Product, Billing)
  - Sidebar navigation
- **Sounds:** 
  - Soft notification when a module tile is clicked

---

### Employee Management Screen
- **Visuals:** 
  - Form fields: Employee ID, Name, Contact, Email
  - Table showing employee list
- **Sounds:** 
  - Confirmation “ding” sound after successful Add/Edit/Delete

---

### Supplier Management Screen
- **Visuals:** 
  - Form with supplier details (Name, Contact, Invoice No)
  - Table of suppliers
- **Sounds:** 
  - Alert sound if deleting a supplier
  - Success sound on update

---

### Product Management Screen
- **Visuals:** 
  - Form for product details: Name, Category, Price, Stock
  - Buttons: Add Product, Edit Product, Delete Product
  - Category Management section
- **Sounds:** 
  - Notification sound when product is added or stock updated

---

### Billing & Sales Screen
- **Visuals:** 
  - Product list with “Add to Cart” buttons
  - Cart view on side
  - Total Calculation box
  - Invoice preview popup with “Print” option
- **Sounds:** 
  - Click sound when adding to cart
  - Cash register sound when generating invoice

---

### Logout
- **Visuals:** 
  - Confirmation dialog box (“Are you sure you want to logout?”)
- **Sounds:** 
  - Short exit sound when logged out


## 5. Usage / Mechanics

The system supports multiple user roles such as **Admin**, **Employee**, **Supplier**, and **Salesperson**.  
Each role interacts with different modules of the system. The mechanics are as follows:

- **User Login & Authentication:**
  - Users (admin, employees, suppliers) log in with valid credentials.
  - If credentials are valid → Redirect to their respective dashboard.
  - If invalid → Show error message with retry option.
  - Password recovery available via OTP (sent to email/phone).

- **Employee Management:**
  - Admin can add, edit, delete, and search employees.
  - Employee Dashboard displays all employee details.
  - Events such as updating details trigger a success message.

- **Supplier Management:**
  - Admin can add, update, delete supplier profiles.
  - Supplier Dashboard shows supplier details.
  - Searching by invoice number helps quick access.

- **Product & Category Management:**
  - Admin adds/edit/deletes products and categories.
  - Products searchable by name or category.
  - Product Dashboard shows stock levels and product details.
  - Deleting obsolete products triggers confirmation.

- **Billing & Sales:**
  - Salesperson creates invoices by selecting products from the product list.
  - Products are added to a **Cart**.
  - Cart supports updates (add/remove items, quantity adjustments).
  - System automatically calculates total price, tax, and discount.
  - Salesperson generates bill → Invoice is finalized.
  - Option to print invoice as a physical copy for the customer.

- **Logout:**
  - Any user can log out.
  - Session ends and system redirects back to login screen.

👉 Each of these actions triggers events (like messages, invoice generation, cart update) supported by **rules**, **validations**, and optional **visual or sound feedback**.

---

## 6. Assets Needed

**Images/Graphics:**
- Application logo (InventraX branding)
- Dashboard backgrounds (Admin, Employee, Supplier, Salesperson)
- Icons:
  - Login / Logout
  - Add, Edit, Delete, Search
  - Employee & Supplier profiles
  - Products & Categories
  - Cart, Invoice, Print
- Invoice template design
- Error/Success icons (e.g., red cross, green tick)

**Sounds:**
- Button click sound (for navigation & form submission)
- Notification alert (for OTP received, errors, or updates)
- Success sound (for invoice generation, successful login, profile update)
- Error alert (for invalid login, product not found, stock unavailable)
- Optional soft background music for dashboard/home screen

---

 
