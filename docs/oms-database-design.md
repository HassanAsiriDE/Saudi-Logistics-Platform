
# OMS Database Design

## 1. Customers
- customer_id (PK)
- full_name
- email
- phone
- created_at

## 2. Orders
- order_id (PK)
- customer_id (FK)
- order_date
- order_status
- shipping_address

## 3. Products
- product_id (PK)
- product_name
- category
- base_price

## 4. Order Items
- order_item_id (PK)
- order_id (FK)
- product_id (FK)
- quantity
- unit_price

## Relationships
- Customers 1:N Orders
- Orders 1:N Order_Items
- Products 1:N Order_Items
