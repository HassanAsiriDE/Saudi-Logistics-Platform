# Data Inventory

## 1. Overview

This document describes the main data entities and attributes managed by the four operational systems in the Saudi Logistics Platform.

The platform consists of:

- OMS – Order Management System
- WMS – Warehouse Management System
- FMS – Fleet Management System
- ERP – Enterprise Resource Planning

Each system owns its operational database and is responsible for maintaining its own data.

---

## 2. OMS – Order Management System

**Purpose:** Manage customer orders, order items, payment status, and customer-facing order status.

### Customers
- Customer_ID
- Customer_Name
- Phone_Number
- Customer_Location

### Orders
- Order_ID
- Customer_ID
- Order_Date
- Order_Status
- Order_Amount
- Collected_Amount
- Payment_Status

### Order Items
- Order_ID
- Product_ID
- Quantity
- Unit_Price

### Order Events
- Event_ID
- Order_ID
- Event_Type
- Event_Status
- Event_Time
- Version

---

## 3. WMS – Warehouse Management System

**Purpose:** Manage warehouse inventory, product locations, stock reservations, picking, and packing operations.

### Products
- Product_ID
- Product_Name
- Product_Type

### Warehouses
- Warehouse_ID
- Warehouse_Location

### Warehouse Inventory
- Product_ID
- Warehouse_ID
- Product_Location
- Shelf_ID
- On_Hand_Quantity
- Reserved_Quantity
- Available_Quantity

Available_Quantity = On_Hand_Quantity - Reserved_Quantity

The combination of Product_ID and Warehouse_ID identifies inventory for a product in a specific warehouse.

### Warehouse Operations / Events
- Event_ID
- Order_ID
- Product_ID
- Employee_ID
- Event_Type
- Event_Status
- Quantity
- Event_Time

Each event records the employee who performed the operation and the quantity involved.

Examples:
- Picking_Started
- Picking_Completed
- Packing_Started
- Packing_Completed
- Damaged_Detected
- Replacement_Picked

### Inventory Reservations

Inventory reservation records must support:
- Order_ID
- Product_ID
- Warehouse_ID
- Reserved_Quantity
- Reservation_Status

Reservation and release operations must be protected against duplicate processing and concurrent stock updates.

---

## 4. FMS – Fleet Management System

**Purpose:** Manage drivers, vehicles, trips, delivery attempts, and GPS tracking.

### Drivers
- Driver_ID
- Driver_Name
- Assigned_Zone

### Vehicles
- Vehicle_ID
- Plate_Number
- Vehicle_Type
- Vehicle_Capacity
- Max_Load_Weight

### Driver Vehicle Assignments
- Assignment_ID
- Driver_ID
- Vehicle_ID
- Start_Time
- End_Time

### Trips
- Trip_ID
- Driver_ID
- Vehicle_ID
- Zone_ID
- Warehouse_ID
- Trip_Status
- Trip_Start_Time
- Trip_End_Time

### Trip Orders / Deliveries
- Trip_ID
- Order_ID
- Delivery_Status

Trip_Status describes the entire trip, while Delivery_Status describes the delivery of an individual order.

### Delivery Attempts
- Attempt_ID
- Order_ID
- Trip_ID
- Driver_ID
- Attempt_Number
- Status
- Attempt_Time
- Failure_Reason

Previous attempts must be retained instead of being overwritten.

### GPS Tracking
- GPS_Record_ID
- Vehicle_ID
- Driver_ID
- Latitude
- Longitude
- Recorded_At

---

## 5. ERP – Enterprise Resource Planning

**Purpose:** Manage financial transactions, expenses, payroll, suppliers, and purchasing-related information.

### Payments
- Payment_ID
- Order_ID
- Product_ID
- Quantity
- Paid_Amount
- Collected_Amount
- Payment_Method
- Payment_Status
- Payment_Transaction_ID

Payment_Transaction_ID is used to identify the external payment transaction and prevent duplicate financial processing.

### Expenses
- Expense_ID
- Vehicle_ID
- Expense_Type
- Repair_Cost
- Breakdown_Description
- Breakdown_Date
- Repair_Date
- Supplier_ID

### Expense Payments
- Payment_ID
- Expense_ID
- Paid_Amount
- Payment_Date

One expense may have multiple payment records.

### Employees / Payroll
Payroll records include:
- Employee_ID
- Payroll_Period
- Basic_Salary
- Allowances
- Deductions
- Bonus
- Net_Salary

### Payroll Payments
- Payment_ID
- Payroll_ID
- Paid_Amount
- Payment_Date

One payroll record may have multiple payment records.

### Suppliers
- Supplier_ID
- Supplier_Name
- Contact_Number
- Email
- Address

### Supplier Products
- Supplier_ID
- Product_ID

### Supplier Product Prices
- Supplier_ID
- Product_ID
- Unit_Cost
- Effective_From
- Effective_To

Historical prices must be retained when supplier prices change.

---

## 6. Cross-System Data Integration

The operational systems maintain separate databases but exchange relevant business identifiers.

### Shared Identifiers

- Order_ID: Identifies the same order across OMS, WMS, and FMS.
- Product_ID: Identifies the same product across relevant systems.
- Employee_ID: Identifies an employee where employee data is shared.
- Vehicle_ID: Identifies a vehicle across FMS and relevant ERP expense records.

### Event Tracking

Events should include:
- Event_ID
- Order_ID (when applicable)
- Event_Type
- Event_Status
- Event_Time
- Version (where event ordering is required)

Event_ID supports duplicate-event detection.

Version supports ordering updates and prevents older updates from overwriting newer states.

---

## 7. Data Quality Considerations

The platform must account for:

1. Missing mandatory identifiers.
2. Duplicate records and events.
3. Invalid quantities and unexpected values.
4. Inconsistent identifiers between systems.
5. Out-of-order events.
6. Incomplete financial transactions.

Invalid records should be isolated in a Quarantine area with their rejection reasons retained.

Valid records should continue through processing when possible, rather than failing the entire batch.

---

## 8. Notes and Pending Design Decisions

This inventory is an initial logical inventory, not a finalized physical database schema.

The following details still require further design:

- Final primary keys and foreign keys.
- Complete event attributes for each operational event.
- Detailed payment and refund relationships.
- Employee and department structure.
- Supplier purchase order and invoice details.
- Exact data types and constraints.
- Source-to-target mapping for the analytical platform.
