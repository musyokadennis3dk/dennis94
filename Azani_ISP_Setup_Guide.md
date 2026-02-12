# Azani ISP Information System Setup Guide

## Table Creation Scripts

```sql
-- Create Customers Table
CREATE TABLE Customers (
    CustomerID AUTOINCREMENT PRIMARY KEY,
    FirstName TEXT(50),
    LastName TEXT(50),
    Email TEXT(100),
    Phone TEXT(15),
    Address TEXT(255)
);

-- Create Services Table
CREATE TABLE Services (
    ServiceID AUTOINCREMENT PRIMARY KEY,
    ServiceName TEXT(100),
    Description TEXT(255),
    Price CURRENCY
);

-- Create Subscriptions Table
CREATE TABLE Subscriptions (
    SubscriptionID AUTOINCREMENT PRIMARY KEY,
    CustomerID LONG,
    ServiceID LONG,
    StartDate DATE,
    EndDate DATE,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID),
    FOREIGN KEY (ServiceID) REFERENCES Services(ServiceID)
);
```

## VBA Code for Automation

```vba
Sub SendReminderEmails()
    Dim db As DAO.Database
    Dim rst As DAO.Recordset
    Dim email As String
    
    Set db = CurrentDb()
    Set rst = db.OpenRecordset("SELECT Email FROM Customers WHERE RenewalDate < DateAdd('d', 30, Date)")
    
    While Not rst.EOF
        email = rst!Email
        ' Logic to send email
        ' (Use Outlook Automation to send emails)
        rst.MoveNext
    Wend
    
    rst.Close
    Set rst = Nothing
    Set db = Nothing
End Sub
```

## Form Instructions
1. **Create Customer Form**:
   - Open MS Access and navigate to the "Create" tab.
   - Select "Form Design".
   - Add controls for First Name, Last Name, Email, Phone, and Address linked to `Customers` table.

2. **Create Service Form**:
   - Follow similar steps as above to create a form for adding/editing services.

3. **Create Subscription Form**:
   - Create a form that allows users to select a customer and a service and enter the subscription dates.
