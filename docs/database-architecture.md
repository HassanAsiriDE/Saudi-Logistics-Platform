
# Database Architecture

## Entity Relationship Diagram (ERD)

```mermaid
erDiagram

    EMPLOYEES {
        int employee_id PK
        string full_name
        string department
        string job_title
        date joining_date
        string employee_status
    }

    CUSTOMERS {
        int customer_id PK
        string full_name
        string email
        string phone
        date created_at
    }

    ORDERS {
        int order_id PK
        int customer_id FK
        date order_date
        string order_status
        string shipping_address
    }

    PRODUCTS {
        int product_id PK
        string product_name
        string category
        decimal base_price
    }

    ORDER_ITEMS {
        int order_item_id PK
        int order_id FK
        int product_id FK
        int quantity
        decimal unit_price
    }

    WAREHOUSES {
        int warehouse_id PK
        string warehouse_number
        string city
        string address
    }

    INVENTORY {
        int inventory_id PK
        int warehouse_id FK
        int product_id FK
        int quantity
    }

    STOCK_MOVEMENTS {
        int movement_id PK
        int product_id FK
        int source_warehouse_id FK
        int destination_warehouse_id FK
        string movement_type
        int quantity
        date movement_date
    }

    WAREHOUSE_LOCATIONS {
        int location_id PK
        int warehouse_id FK
        string zone
        string shelf_number
    }

    DRIVERS {
        int driver_id PK
        int employee_id FK
        string driver_license
        string driver_status
    }

    VEHICLES {
        int vehicle_id PK
        string vehicle_model
        string vehicle_type
        decimal load_capacity
        string vehicle_status
        string license_plate
    }

    DELIVERIES {
        int delivery_id PK
        int driver_id FK
        int vehicle_id FK
        int warehouse_id FK
        int order_id FK
        date delivery_date
        string delivery_status
        string destination
        int attempt_number
    }

    PAYROLL {
        int payroll_id PK
        int employee_id FK
        decimal salary
        string pay_status
        date payment_date
    }

    OPERATING_EXPENSES {
        int expense_id PK
        string expense_type
        date payment_date
        decimal amount
        string description
    }

    EMPLOYEES ||--o| DRIVERS : has_driver_profile
    EMPLOYEES ||--o{ PAYROLL : receives

    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : included_in

    WAREHOUSES ||--o{ INVENTORY : stores
    PRODUCTS ||--o{ INVENTORY : stocked_as

    PRODUCTS ||--o{ STOCK_MOVEMENTS : involved_in
    WAREHOUSES ||--o{ STOCK_MOVEMENTS : source_warehouse
    WAREHOUSES ||--o{ STOCK_MOVEMENTS : destination_warehouse

    WAREHOUSES ||--o{ WAREHOUSE_LOCATIONS : contains

    DRIVERS ||--o{ DELIVERIES : handles
    VEHICLES ||--o{ DELIVERIES : assigned_to
    WAREHOUSES ||--o{ DELIVERIES : dispatches
    ORDERS ||--o{ DELIVERIES : delivered_through
```
