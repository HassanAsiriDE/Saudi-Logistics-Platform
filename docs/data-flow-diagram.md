# Data Flow Diagram

## 1. Overview

This document describes how data flows between the four operational systems of the Saudi Logistics Platform:

- OMS: Order Management System
- WMS: Warehouse Management System
- FMS: Fleet Management System
- ERP: Enterprise Resource Planning

OMS acts as the central system for managing customer-facing order status. Each operational system remains responsible for its own business processes and data.

## 2. High-Level Data Flow

```mermaid
flowchart TD
    CUSTOMER[Customer] --> OMS[OMS]

    OMS -->|Order details and reservation request| WMS[WMS]

    WMS -->|Reservation result and fulfillment events| OMS

    WMS -->|Preparation notification and readiness updates| FMS[FMS]

    FMS -->|Driver assignment and delivery events| OMS

    OMS -->|Order and payment information| ERP[ERP]

    FMS -->|Delivery incidents and operational costs| ERP
```

## 3. OMS to WMS

OMS sends order information to WMS after payment confirmation.

### Data exchanged

- Order_ID
- Product_ID
- Product_Name
- Product_Type
- Quantity

### Process

1. OMS receives a customer order.
2. Payment is confirmed.
3. OMS requests inventory reservation from WMS.
4. WMS checks inventory availability.
5. WMS returns the reservation result.

### Possible outcomes

- Reservation_Succeeded
- Reservation_Failed

If reservation fails, OMS updates the order status to Failed and initiates the refund process through the appropriate payment system.

## 4. WMS to OMS

WMS sends reservation and fulfillment updates to OMS.

### Fulfillment events

- Reservation_Succeeded
- Reservation_Failed
- Picking_Started
- Picking_Completed
- Packing_Started
- Packing_Completed

OMS uses these events to update the customer-facing order status.

## 5. WMS to FMS

WMS sends early preparation information to FMS to support driver planning.

### Data exchanged

- Order_ID
- Warehouse_Location
- Delivery_Location
- Product_ID
- Quantity
- Expected_Ready_Time
- Order_Priority

### Main events

- Order_Preparation_Started
- Expected_Ready_Time_Updated
- Order_Ready_For_Pickup

FMS uses this information to plan driver assignments.

## 6. FMS to OMS

FMS sends driver assignment and delivery updates to OMS.

### Delivery events

- Driver_Assigned
- Shipment_Picked_Up
- Out_For_Delivery
- Delivery_Attempted
- Delivery_Failed
- Order_Delivered

OMS receives these events and updates the order status displayed to the customer.

## 7. OMS to ERP

OMS sends financial and order information to ERP.

### Data exchanged

- Order_ID
- Product_ID
- Quantity
- Unit_Price
- Order_Amount
- Collected_Amount
- Payment_Method
- Payment_Status
- Payment_Transaction_ID
- Order_Date

ERP uses this information for financial records and reporting.

## 8. FMS to ERP

FMS provides delivery-related incidents and operational cost information to ERP.

Examples include:

- Delivery incidents
- Lost shipment records
- Delivery-related expenses
- Approved compensation information

ERP records the financial impact of these events.

## 9. Event Processing Rules

- Every event must have a unique Event_ID.
- Every event must reference its related Order_ID.
- Duplicate events must not be processed more than once.
- Older events must not overwrite newer order states.
- Event timestamps must be recorded.
- Operational systems remain responsible for their own business processes.
- OMS maintains the customer-facing order status.

## 10. Design Notes

This diagram represents the initial logical data flow design.

Detailed event schemas, retry mechanisms, data contracts, and integration protocols will be defined in later project stages.
