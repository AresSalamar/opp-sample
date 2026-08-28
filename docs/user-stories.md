# User Stories

This document contains the user stories for the OOP Sample.

## US01: Register a New Customer
**As a** CRM user,  
**I want to** register a new customer with their contact information,  
**so that** I can track and manage customer details effectively.

### Acceptance Criteria
- **Scenario: Successful Customer Registration**
    - **Given** a valid customer name, email, and address details are provided,
    - **When** the system creates a new customer,
    - **Then** a customer is registered with a unique ID and the provided details are stored.

- **Scenario: Invalid Customer Name**
    - **Given** an empty name is provided,
    - **When** the system attempts to create a new customer,
    - **Then** an exception is thrown with an appropriate error message.

- **Scenario: Invalid Customer Email**
    - **Given** an empty email is provided,
    - **When** the system attempts to create a new customer,
    - **Then** an exception is thrown with an appropriate error message.

- **Scenario: Missing Customer Address**
    - **Given** no address is provided,
    - **When** the system attempts to create a new customer,
    - **Then** an exception is thrown with an appropriate error message.

- **Scenario: Retrieve Customer Contact Info**
    - **Given** a registered customer named "John Doe", email "john.doe@gmail.com", address "123 Main St, Anytown, 12345, USA",
    - **When** the customer's contact info is requested,
    - **Then** it is returned as "John Doe \<john.doe@gmail.com\>, 123 Main St, Anytown, 12345, USA".

## US02: Update Customer Information
**As a** CRM user,  
**I want to** update a customer's name or contact information,  
**so that** I can keep customer records current.

### Acceptance Criteria
- **Scenario: Successful Contact Info Update**
    - **Given** an existing customer exists and valid new email and address details are provided,
    - **When** the system updates the contact information,
    - **Then** the customer's email and address are updated accordingly.

- **Scenario: Invalid Contact Info Update Details**
    - **Given** an existing customer exists and an empty email is provided,
    - **When** the system attempts to update the contact information,
    - **Then** an exception is thrown with an appropriate error message.

- **Scenario: Successful Name Update**
    - **Given** an existing customer exists and a valid new name is provided,
    - **When** the system updates the customer's name,
    - **Then** the customer's name is updated accordingly.

- **Scenario: Invalid Name Update**
    - **Given** an existing customer exists and an empty name is provided,
    - **When** the system attempts to update the customer's name,
    - **Then** an exception is thrown with an appropriate error message.

## US03: Create a Sales Order
**As a** sales representative,  
**I want to** create a sales order for a customer,  
**so that** I can process their purchase.

### Acceptance Criteria
- **Scenario: Successful Order Creation**
    - **Given** a valid customer ID is provided,
    - **When** the system creates a new sales order,
    - **Then** an order is created with a unique ID, linked to the customer, and initialized with zero total.

- **Scenario: Invalid Customer ID**
    - **Given** a null customer ID is provided,
    - **When** the system attempts to create a sales order,
    - **Then** an exception is thrown with an appropriate error message.

- **Scenario: Register an Offline Order with a Specific Date**
    - **Given** a valid customer ID and a specific past order date are provided,
    - **When** the system creates a sales order and sets its order date,
    - **Then** the order is created and its order date reflects the provided date instead of the current date and time.

- **Scenario: Create an Order in a Specific Currency**
    - **Given** a valid customer ID and a currency other than USD (e.g., EUR) are provided,
    - **When** the system creates a new sales order,
    - **Then** the order is created with zero total in that currency.

## US04: Add Item to Sales Order
**As a** sales representative,  
**I want to** add items to a sales order,  
**so that** I can specify what the customer is purchasing.

### Acceptance Criteria
- **Scenario: Successful Item Addition**
    - **Given** an existing sales order exists, and a product ID with quantity 2 and unit price $29.99 USD,
    - **When** the system adds the item to the order,
    - **Then** the item is added and the order's total amount is "59.98 USD".

- **Scenario: Invalid Item Quantity**
    - **Given** an existing sales order exists and a zero or negative quantity is provided,
    - **When** the system attempts to add an item,
    - **Then** an exception is thrown with an appropriate error message.

- **Scenario: Invalid Item Unit Price**
    - **Given** an existing sales order exists and a zero or negative unit price is provided,
    - **When** the system attempts to add an item,
    - **Then** an exception is thrown with an appropriate error message.

- **Scenario: Invalid Item Currency**
    - **Given** an existing sales order exists and a unit price in a currency different from the order's own is provided,
    - **When** the system attempts to add an item,
    - **Then** an exception is thrown with an appropriate error message.

- **Scenario: List Order Items**
    - **Given** an existing sales order with one or more items already added,
    - **When** the system retrieves the order's items,
    - **Then** the returned list matches the items added, in order, and cannot be modified directly.