# Data Flow Diagram

## 1. Overview

This document describes how data flows between the four operational systems of the Saudi Logistics Platform:

- OMS: Order Management System
- WMS: Warehouse Management System
- FMS: Fleet Management System
- ERP: Enterprise Resource Planning

OMS acts as the central system for managing customer-facing order status. Each operational system remains responsible for its own business processes and data.

The purpose of this integration is to ensure that operational events are shared between systems while maintaining clear ownership of data.

## 2. High-Level Data Flow

The platform follows these main integration flows:

- OMS → WMS: Order information and inventory reservation requests.
- WMS → OMS: Inventory reservation results and fulfillment progress events.
- WMS → FMS: Order preparation information and pickup readiness updates.
- FMS → OMS: Driver assignment, shipment tracking, and delivery events.
- OMS → ERP: Order and payment-related financial information.
- FMS → ERP: Approved delivery-related financial records and operational expenses, where FMS is the source of the information.

Each system remains responsible for its own operational data.

## 3. OMS to WMS

### Purpose

OMS sends order information to WMS after payment confirmation to request inventory reservation.

### Data Sent

- Order_ID
- Product_ID
- Product_Name
- Product_Type
- Quantity

### Process

1. OMS receives a customer order.
2. The payment gateway confirms the payment.
3. OMS sends an inventory reservation request to WMS.
4. WMS checks available inventory.
5. WMS attempts to reserve the required quantities.
6. WMS returns the reservation result to OMS.

### Possible Outcomes

**Inventory_Reservation_Succeeded**

- WMS confirms that the required inventory has been reserved.
- OMS continues processing the order.

**Inventory_Reservation_Failed**

- WMS informs OMS that the required inventory is unavailable.
- OMS updates the order status to Failed.
- OMS initiates a refund request through the payment system.
- ERP records the relevant financial transactions.
- The refund is only considered completed after confirmation from the payment gateway.

WMS is responsible for inventory availability and reservation. OMS is responsible for the customer-facing order status and refund initiation.

## 4. WMS to OMS

### Purpose

WMS sends inventory and fulfillment events to OMS so that OMS can update the customer-facing order status.

### Events Sent

- Inventory_Reservation_Succeeded
- Inventory_Reservation_Failed
- Picking_Started
- Picking_Completed
- Packing_Started
- Packing_Completed

### Process

1. WMS receives the reservation request.
2. WMS checks and reserves inventory.
3. WMS sends the reservation result to OMS.
4. WMS sends fulfillment progress events as warehouse operations proceed.
5. OMS receives these events and updates the order's customer-facing status.

### Important Notes

- WMS remains the source of truth for warehouse operations.
- OMS translates operational events into customer-facing statuses.
- An event describes something that happened, while a status describes the current business state.

For example:

`Picking_Started` is a WMS event that can be translated into the customer-facing status `Preparing`.

## 5. WMS to FMS

### Purpose

WMS shares order preparation information with FMS so that FMS can plan driver assignments and delivery operations.

### Data Sent

- Order_ID
- Warehouse_Location
- Delivery_Location
- Product_ID
- Quantity
- Expected_Ready_Time
- Order_Priority

### Events Sent

- Order_Preparation_Started
- Expected_Ready_Time_Updated
- Order_Ready_For_Pickup

### Process

1. WMS informs FMS when order preparation starts.
2. FMS can begin planning driver availability and assignments.
3. WMS sends Expected_Ready_Time.
4. If the expected ready time changes, WMS sends an update to FMS.
5. FMS processes the update and adjusts its delivery plan when necessary.
6. Once the order is ready, WMS sends Order_Ready_For_Pickup.
7. FMS confirms or performs the required driver assignment.

### Important Notes

- FMS may plan a primary driver before the order is ready.
- A backup driver is not reserved automatically.
- If no driver is available when the order becomes ready, the order waits until a driver becomes available.
- FMS should acknowledge important schedule updates to avoid inconsistent planning.

## 6. FMS to OMS

### Purpose

FMS sends driver assignment and delivery progress events to OMS so that OMS can maintain accurate customer-facing order statuses.

### Events Sent

- Driver_Assigned
- Shipment_Picked_Up
- Out_For_Delivery
- Delivery_Attempted
- Delivery_Failed
- Order_Delivered

### Process

1. FMS assigns a driver to the order.
2. FMS informs OMS about the driver assignment.
3. When the shipment is picked up, FMS sends Shipment_Picked_Up.
4. When the driver starts delivery, FMS sends Out_For_Delivery.
5. FMS records each delivery attempt.
6. If delivery fails, FMS sends Delivery_Failed with the failure reason.
7. If delivery succeeds, FMS sends Order_Delivered.

### Important Notes

- Each delivery attempt must be recorded separately.
- A failed delivery attempt does not necessarily mean the entire order has failed.
- OMS maintains the overall order status, while FMS maintains delivery operations and attempt history.
- If a driver or vehicle changes during a trip, FMS must preserve the assignment history.

## 7. OMS to ERP

### Purpose

OMS sends order and payment-related information to ERP for financial recording and reporting.

### Data Sent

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

### Process

1. OMS receives payment confirmation from the payment gateway.
2. OMS shares the relevant order and payment information with ERP.
3. ERP records the financial transaction.
4. ERP uses the information for financial reporting and reconciliation.

### Important Notes

- Payment status and order status are separate business concepts.
- Payment_Transaction_ID must be used to identify the external payment transaction and prevent duplicate financial recording.
- Refund information must be reconciled with the payment gateway confirmation.

## 8. FMS to ERP

### Purpose

FMS provides ERP with relevant operational and delivery-related financial information.

### Possible Data

- Delivery-related expenses.
- Vehicle breakdown and maintenance records.
- Lost shipment incidents with financial impact.
- Approved compensation information.

### Process

1. FMS records delivery incidents and operational expenses.
2. Relevant incidents are shared with OMS when they affect an order or customer.
3. The responsible business team investigates and approves any compensation when applicable.
4. Approved financial information is sent to ERP for financial recording.
5. ERP maintains the financial records and uses them for reporting.

### Important Notes

- FMS records operational incidents; it does not independently approve customer compensation.
- ERP is responsible for financial records.
- The source of each expense should be clearly identified to avoid duplicate financial recording.

## 9. Event Processing Rules

All systems must follow common event processing standards.

### Event Identification

Every event must contain a unique Event_ID.

Event_ID must remain stable when the same event is retried.

### Event Information

Events should contain the following information where applicable:

- Event_ID
- Event_Type
- Source_System
- Event_Time
- Order_ID
- Version

### Duplicate Events

Systems must identify duplicate events and ensure that the same business event is not processed more than once.

### Event Ordering

Events may arrive out of order.

Systems must not allow an older event to overwrite a newer business state.

Version or sequence information should be used when required to establish the correct order of updates.

### Data Ownership

Each system remains the source of truth for its own operational processes.

OMS is responsible for maintaining the customer-facing order status using events received from other systems.

### Failure Handling

Failed event processing must be logged.

Systems should support retry mechanisms and a process for handling events that continue to fail.

## 10. Design Notes

This document represents the initial logical data flow between the operational systems.

The following technical details will be defined in later design stages:

- Detailed event payload schemas.
- API and messaging protocols.
- Acknowledgment mechanisms (ACK).
- Retry and dead-letter handling.
- Event ordering and versioning strategies.
- Data retention policies.
- Analytical data ingestion and transformation.

The integration design should preserve data consistency, avoid duplicate processing, and maintain clear ownership between systems.
