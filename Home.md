# 📦 **Inventory Management System**
![Inventrax](https://github.com/saifur552/inventory_management/blob/main/images/inventrax.png)



## 🏷️ **Project Title**
### ******InventraX – Inventory Management System******

---

## 👥 **Team Information**
**Team Name:** InventraX  
**Course:** CSE-404 (Software Engineering & ISD Laboratory)  
**Semester:** 4th Year, 1st Semester  
**University:** Jahangirnagar University  

### 🧑‍💻 **Team Members**
- **Rownak Ashique Haque (361)**
- **Jannatul Ferdous Ankhi (374)**
- **Saifur Rahman (385)**
- **Kazi Mashfiq Hossain Mahi (401)**

---

## 🎯 **Overview of the Project**
*Inventory Management System (InventraX)* is to design and implement a software solution that:

- Simplifies and automates **inventory tracking**.  
- Provides role-based access for **Admin, Employees, and Suppliers**.  
- Supports efficient **billing and sales management**.  
- Ensures **scalability** and **usability** for real-world business operations.  
- Improves accuracy, reduces manual effort, and enhances decision-making through digital inventory control.  

---

## 🗂️ **Project Flow Screens and Flow**

### 🔑 Login Screen
- **Action:** User enters username and password.
- **Flow:**
  - If login successful → **Dashboard**
  - If login fails → **Error message** displayed

---

### 🖥️ Dashboard
- **Description:** Displays shortcuts to all modules.
- **Modules:**
  - Employee Management
  - Supplier Management
  - Product Management
  - Billing & Sales
- **Notes:** User role controls visibility (e.g., Salesperson only sees Billing).

---

### 👨‍💼 Employee Management
- **Options:** Add, Edit, Delete, Search Employee
- **Flow:**  
  `Dashboard → Employee Management → Action → Confirmation`

---

### 🚚 Supplier Management
- **Options:** Add, Edit, Delete, Search Supplier
- **Flow:**  
  `Dashboard → Supplier Management → Action → Confirmation`

---

### 📦 Product Management
- **Options:** Add Product, Edit Product, Delete Product, Search Product, Category Management
- **Flow:**  
  `Dashboard → Product Management → Action → Updated List`

---

### 🧾 Billing & Sales
- **Subscreens:** 
  1. Product List
  2. Add to Cart
  3. Bill Calculation
  4. Generate Invoice
  5. Print Invoice
- **Flow:**  
  `Dashboard → Billing & Sales → Cart → Invoice → Print → Back to Dashboard`

---

### 🔒 Logout
- **Action:** Redirects to Login screen after confirmation
- **Flow:**  
Login → Dashboard  
Dashboard → Employee → [Add/Edit/Delete/Search]  
Dashboard → Supplier → [Add/Edit/Delete/Search]  
Dashboard → Product → [Add/Edit/Delete/Category]  
Dashboard → Billing → [Cart → Bill Calculation → Invoice → Print]  
Dashboard → Logout  

---

## 🎨 **User Interface (UI Details)**

### 🔑 Login Screen
- **Visuals:** 
  - Two input fields (Username, Password)
  - Login button
  - Forgot Password link
- **Sounds:** 
  - Button click sound on Login
  - Error alert sound if login fails

---

### 🖥️ Dashboard
- **Visuals:** 
  - Tiles/cards for each module (Employee, Supplier, Product, Billing)
  - Sidebar navigation
- **Sounds:** 
  - Soft notification when a module tile is clicked

---

### 👨‍💼 Employee Management Screen
- **Visuals:** 
  - Form fields: Employee ID, Name, Contact, Email
  - Table showing employee list
- **Sounds:** 
  - Confirmation “ding” sound after successful Add/Edit/Delete

---

### 🚚 Supplier Management Screen
- **Visuals:** 
  - Form with supplier details (Name, Contact, Invoice No)
  - Table of suppliers
- **Sounds:** 
  - Alert sound if deleting a supplier
  - Success sound on update

---

### 📦 Product Management Screen
- **Visuals:** 
  - Form for product details: Name, Category, Price, Stock
  - Buttons: Add Product, Edit Product, Delete Product
  - Category Management section
- **Sounds:** 
  - Notification sound when product is added or stock updated

---

### 🧾 Billing & Sales Screen
- **Visuals:** 
  - Product list with “Add to Cart” buttons
  - Cart view on side
  - Total Calculation box
  - Invoice preview popup with “Print” option
- **Sounds:** 
  - Click sound when adding to cart
  - Cash register sound when generating invoice

---

### 🔒 Logout
- **Visuals:** 
  - Confirmation dialog box (“Are you sure you want to logout?”)
- **Sounds:** 
  - Short exit sound when logged out


## 🖼️ **Assets Needed**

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
## UML Diagram
![UML Diagram](https://github.com/saifur552/inventory_management/blob/main/images/uml.png)

## Use Case Diagram
![Use Case Diagram](https://github.com/saifur552/inventory_management/blob/main/images/usecase.png)
