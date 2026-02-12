# Azani Internet Service Provider Information System Database Schema

## 1. Overview
The Azani Internet Service Provider Information System (AISPIS) is designed to manage customer information, service subscriptions, billing, and support requests. This document outlines the complete database schema, including all tables, their relationships, and relevant queries.

## 2. Database Tables

### 2.1 Customers Table
- **Table Name**: `Customers`
- **Description**: Stores customer information.
- **Columns**:
  - `customer_id` (INT, PRIMARY KEY, AUTO_INCREMENT)
  - `first_name` (VARCHAR(50))
  - `last_name` (VARCHAR(50))
  - `email` (VARCHAR(100), UNIQUE)
  - `phone` (VARCHAR(15))
  - `address` (VARCHAR(255))
  - `created_at` (DATETIME)
  - `updated_at` (DATETIME)

### 2.2 Services Table
- **Table Name**: `Services`
- **Description**: Lists all available internet services.
- **Columns**:
  - `service_id` (INT, PRIMARY KEY, AUTO_INCREMENT)
  - `service_name` (VARCHAR(50))
  - `description` (TEXT)
  - `price` (DECIMAL(10, 2))
  - `created_at` (DATETIME)
  - `updated_at` (DATETIME)

### 2.3 Subscriptions Table
- **Table Name**: `Subscriptions`
- **Description**: Links customers to the services they have subscribed to.
- **Columns**:
  - `subscription_id` (INT, PRIMARY KEY, AUTO_INCREMENT)
  - `customer_id` (INT, FOREIGN KEY references Customers(customer_id))
  - `service_id` (INT, FOREIGN KEY references Services(service_id))
  - `start_date` (DATETIME)
  - `end_date` (DATETIME)
  - `status` (ENUM('Active', 'Inactive'))

### 2.4 Billing Table
- **Table Name**: `Billing`
- **Description**: Stores billing information for each subscription.
- **Columns**:
  - `billing_id` (INT, PRIMARY KEY, AUTO_INCREMENT)
  - `subscription_id` (INT, FOREIGN KEY references Subscriptions(subscription_id))
  - `amount_due` (DECIMAL(10, 2))
  - `billing_date` (DATETIME)
  - `due_date` (DATETIME)
  - `paid_status` (ENUM('Paid', 'Unpaid'))

### 2.5 Support_Tickets Table
- **Table Name**: `Support_Tickets`
- **Description**: Tracks customer support requests.
- **Columns**:
  - `ticket_id` (INT, PRIMARY KEY, AUTO_INCREMENT)
  - `customer_id` (INT, FOREIGN KEY references Customers(customer_id))
  - `issue_description` (TEXT)
  - `created_at` (DATETIME)
  - `resolved_at` (DATETIME)
  - `status` (ENUM('Open', 'Closed'))

## 3. Relationships
1. **Customers to Subscriptions**: One-to-Many (one customer can have many subscriptions)
2. **Subscriptions to Services**: Many-to-One (many subscriptions can belong to one service)
3. **Subscriptions to Billing**: One-to-One (each subscription has one billing record)
4. **Customers to Support Tickets**: One-to-Many (one customer can submit many support tickets)

## 4. Sample Queries
### 4.1 Get Active Subscriptions for a Customer
```sql
SELECT s.service_name, subs.start_date, subs.end_date 
FROM Subscriptions subs 
JOIN Services s ON subs.service_id = s.service_id 
WHERE subs.customer_id = ? AND subs.status = 'Active';
```

### 4.2 Total Amount Due for a Customer
```sql
SELECT SUM(b.amount_due) AS total_due 
FROM Billing b 
JOIN Subscriptions subs ON b.subscription_id = subs.subscription_id 
WHERE subs.customer_id = ? AND b.paid_status = 'Unpaid';
```

## 5. Business Logic
- When a customer signs up for a service, a new record is created in the `Subscriptions` table.
- Billing is triggered at the start of each subscription cycle.
- Customers can submit support tickets for any issues encountered, which will be handled by support staff.