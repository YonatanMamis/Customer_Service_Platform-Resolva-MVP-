# 1. Purpose

This document defines the tools used by Resolva's AI agent, Employee/Admin dashboard, and Admin Canceled/Finished review interface.

It specifies each tool's purpose, input parameters, expected behavior, output, and operational restrictions.

The tools are divided into three primary categories:

1. **AI Tools** — Backend operations exposed to the AI agent according to the authenticated user's role.
2. **Dashboard Tools** — Backend operations invoked directly by the Employee/Admin dashboard.
3. **Admin Review Tools** — Backend operations exclusively available through the Admin Canceled/Finished review interface.

These categories represent different application entry points. Similar business operations may be available through multiple interfaces, but their authorization and execution must follow the same backend business rules.

# 2. General Tool Conventions

## 2.1 Parameter Origins

Tool definitions use the following notation:

- `<- AI` — The AI agent supplies the parameter based on the user's request and the information available in the conversation.
- `<- dashboard` — The frontend dashboard supplies the parameter based on the Admin's or Employee's interaction.
- `<- backend` — The backend supplies the trusted authentication context. This information is never supplied or controlled by the AI agent or frontend.

## 2.2 Authentication Context

Every protected tool receives a trusted `authContext` from the backend.

The authentication context identifies the authenticated user and their role.

It is not an AI-generated parameter or a frontend-provided identity claim.

The backend must use this context when executing the requested operation and enforcing authorization.

## 2.3 General Output Rules

Unless otherwise specified:

- Retrieval tools return the relevant database fields and their stored values.
- Mutation tools return confirmation of the operation and the resulting resource information where appropriate.
- Failed operations return an appropriate error.
- Tools must not expose information that the authenticated role is not authorized to access.
- The AI agent must not receive direct database access or execute arbitrary SQL queries.

## 2.4 Shared Business Logic

AI tools, dashboard tools, and Admin review tools must use the same underlying Application Services for shared business operations.

The tools are entry points into the application, not independent implementations of business logic.

Application Services remain responsible for enforcing business rules, validating resources, and performing authoritative authorization checks.

# 3. AI Tools

AI tools are exposed to the AI agent according to the authenticated user's role.

The AI agent does not determine its own permissions. The backend provisions the appropriate tools using the trusted authentication context.

## 3.1 Shared AI Support Tools

### 3.1.1 Retrieve Active Complaint Types

**`get_active_complaint_types(auth <- backend)`** - Retrieve the currently available complaint types from PostgreSQL.

This is a support tool available to all three AI roles: Customer, Employee, and Admin.

The tool provides the AI agent with the currently active complaint categories so that it can classify a new complaint into an approved category.

**Output** - Return all active complaint types, including:

- The complaint type identifier/name.
- A short explanation of the complaints belonging to that category.
- A few examples of complaints belonging to that category.

The returned list must reflect the currently active complaint types stored in PostgreSQL.

The AI agent must use the returned values when classifying complaints. It must not invent new complaint types.

The backend must independently validate the selected complaint type when creating a ticket.

---

# 4. Customer AI Tools

Customers interact with Resolva exclusively through the AI agent.

Customer tools must automatically apply the authenticated Customer's ownership scope. The AI agent must not supply a Customer ID to access another Customer's information.

## 4.1 Retrieve Order Information

### 4.1.1 Retrieve My Orders

**`Cus_get_my_orders(args <- AI, auth <- backend)`** - Retrieve a list of the authenticated Customer's orders, filtered by `args` (the AI determines the filters based on the Customer's request).

This tool should help the agent answer questions such as:

- "Show me my recent orders."
- "What orders have I placed?"
- "What's the status of my latest order?"
- "Did I place an order last week?"
- "Which of my orders contains Product X?"

**No args = No filters** - The AI inputs `NULL`. Return the Customer's latest five orders by default, sorted by creation date descending.

**Possible argument values and example triggers — filter modes cannot be combined:**

- **[createdAfter & createdBefore]** - Filter orders by their creation date.
  - "Did I place an order yesterday?"
  - "Show me my orders between November 1 and November 15."
  - "Did I order anything this month?"

- **[Sorting by creation date ascending | descending]** - Sort orders by creation date.
  - "When was my first order?"
  - "When was my last order?"

- **[status]** - Filter orders by their status.
  - "Which of my orders are still being processed?"
  - "Have any of my orders been delivered?"
  - "Which of my orders have been cancelled?"
  - "Show me my shipped orders."

- **[productNames]** - Filter orders by one or more product names.
  - "Show me my orders containing Product X."
  - "Which of my orders included Product A and Product B?"

When multiple product names are supplied, an order must contain all requested products to match the filter.

**Output** - Return the matching orders' fields and values as they appear in the database, filtered by the arguments supplied by the AI agent.

The backend must restrict the results to orders belonging to the authenticated Customer.

### 4.1.2 Retrieve My Order Details

**`Cus_get_my_order_details(orderId <- AI, auth <- backend)`** - Retrieve the database details of one particular order belonging to the authenticated Customer.

This tool is useful for requests such as:

- "Give me more information about order ORD-10452."
- "What's the tracking status of order ORD-10452?"

**Output** - Return the order's database fields and their values as they appear in the database.

The backend must verify that the requested order belongs to the authenticated Customer.

Follow-up questions about information already returned, such as "What exactly did I purchase?", "How much did I pay for each item?", or "Has that order shipped?", can be answered by the AI agent using the existing conversation context and do not require another tool call unless additional database information is needed.

## 4.2 Retrieve Ticket Information

### 4.2.1 Retrieve All My Tickets

**`Cus_get_all_my_tickets(auth <- backend)`** - Retrieve information about all tickets created by the authenticated Customer, sorted by creation date descending.

This tool should help the agent answer questions such as:

- "Did you receive my complaint?"
- "Which of my tickets are still open?"
- "Have any of my tickets been resolved?"

This tool is intended for requests that do not identify a specific `ticketId` or `orderId`.

**Output** - Return the fields and values of the Customer's tickets as they appear in the database, excluding `handling_employee_id`.

The backend must retrieve only tickets belonging to the authenticated Customer.

### 4.2.2 Retrieve My Ticket Details

**`Cus_get_my_ticket_details(ticketId <- AI, auth <- backend)`** - Retrieve the database details of one particular ticket belonging to the authenticated Customer.

This tool is useful for requests such as:

- "Can you check ticket T-102 for me?"
- "What's the status of ticket T-102?"

**Output** - Return the ticket's database fields and their values as they appear in the database, excluding `handling_employee_id`.

The backend must verify that the requested ticket belongs to the authenticated Customer.

### 4.2.3 Retrieve My Order Ticket Details

**`Cus_get_my_order_ticket_details(orderId <- AI, auth <- backend)`** - Retrieve the ticket information associated with a particular order belonging to the authenticated Customer.

This tool is useful for requests such as:

- "What's going on with my complaint about ORD-10781?"
- "Can you find my complaint regarding order ORD-10452?"

**Output** - Return the matching ticket fields and their values as they appear in the database, excluding `handling_employee_id`.

The backend must verify that the requested order belongs to the authenticated Customer and retrieve only tickets associated with that order.

If more than one ticket is associated with the order, return all matching tickets in descending creation-date order.

## 4.3 Create a Support Ticket

### 4.3.1 Create My Ticket

**`Cus_create_my_ticket(complaintBody, complaintType, orderId? <- AI, auth <- backend)`** - Create a new support ticket for the authenticated Customer.

The AI agent uses predefined backend functions to create a structured ticket. It collects the Customer's original complaint, classifies it into one of the active complaint types, and presents a ticket preview before requesting confirmation.

**Required arguments:**

- **[complaintBody]** - The Customer's original complaint, copied word-for-word.
- **[complaintType]** - The complaint category selected by the AI agent from the active complaint types returned by `get_active_complaint_types()`.

**Optional argument:**

- **[orderId]** - The ID of the order associated with the complaint, if applicable.

**Interaction requirements:**

1. The AI agent identifies that the Customer intends to create a support ticket.
2. The AI agent retrieves the active complaint types.
3. The AI agent asks the Customer to describe the complaint.
4. The AI agent preserves the original complaint word-for-word.
5. The AI agent classifies the complaint into one of the active complaint types.
6. The AI agent identifies an optional associated order.
7. The AI agent presents a preview of the ticket.
8. The Customer must explicitly confirm before the tool is invoked.

**Backend validation:**

- The backend obtains the Customer ID from the trusted authentication context.
- The backend validates that `complaintType` is currently active.
- If `orderId` is provided, the backend verifies that the order exists and belongs to the authenticated Customer.
- The backend constructs the ticket and supplies the required fields.

**Output** - Confirmation that the ticket was successfully created, together with its permitted database fields and values.

**Default behavior** - Every newly created ticket receives the `Open` status.

The Customer's original complaint must be preserved exactly as submitted.

## 4.4 Request Ticket Cancellation

### 4.4.1 Request My Ticket Cancellation

**`Cus_request_my_ticket_cancellation(ticketId, cancellationReason <- AI, auth <- backend)`** - Submit a cancellation request for one of the authenticated Customer's tickets.

The AI agent must identify the intended ticket, obtain the Customer's cancellation reason word-for-word, and receive explicit confirmation before invoking the tool.

**Required arguments:**

- **[ticketId]** - The ID of the ticket the Customer wants to cancel.
- **[cancellationReason]** - The Customer's cancellation reason, preserved word-for-word.

**Interaction requirements:**

1. The AI agent identifies the Customer's cancellation intent.
2. If the intended ticket is unclear, the AI agent retrieves the Customer's tickets and asks which ticket they want to cancel.
3. The AI agent obtains the cancellation reason.
4. The AI agent presents the cancellation request for confirmation.
5. The Customer explicitly confirms the request.
6. The AI agent invokes the tool.

**Backend validation:**

- The ticket must belong to the authenticated Customer.
- The ticket must currently have the `Open` status.
- The backend saves the cancellation reason and changes the ticket status to `Cancellation_Requested`.
- The operation must be performed atomically.

**Output** - Confirmation that the cancellation request was successfully submitted.

The ticket becomes available for Admin review through the Canceled/Finished interface.

Submitting a cancellation request does not immediately delete the ticket.

---

# 5. Employee AI Tools

Employees can use the AI agent for supported order retrieval, ticket retrieval, ticket creation, and cancellation-request operations.

Employee AI tools may retrieve information belonging to any Customer, subject to the defined restrictions.

Employees cannot use the AI agent to edit existing tickets, change ticket statuses directly, report ticket handling, approve/reject review requests, or delete tickets.

## 5.1 Retrieve Order Information

### 5.1.1 Retrieve Customer Orders

**`Emp_get_orders(userId, args <- AI, auth <- backend)`** - Retrieve a list of orders belonging to the Customer identified by `userId`, filtered by `args`.

The AI agent obtains `userId` from the Employee's request and supplies the selected filters through `args`.

This tool should help the agent answer questions such as:

- "Show the recent orders of customer [userId]."
- "What orders has customer [userId] placed?"
- "What's the status of customer [userId]'s latest order?"
- "Did customer [userId] place an order last week?"
- "Which of customer [userId]'s orders contain Product X?"

**No args = No filters** - The AI inputs `NULL`. Return the specified Customer's latest five orders by default, sorted by creation date descending.

**Possible argument values and example triggers — filter modes cannot be combined:**

- **[createdAfter & createdBefore]** - Filter orders by creation date.
- **[Sorting by creation date ascending | descending]** - Sort orders by creation date.
- **[status]** - Filter orders by their status.
- **[productNames]** - Filter orders by one or more product names. When multiple names are supplied, an order must contain all requested products.

**Output** - Return the matching order fields and their values as they appear in the database, filtered by the arguments supplied by the AI agent.

The backend must verify that the specified Customer exists and restrict the retrieval to that Customer's orders.

### 5.1.2 Retrieve Order Details

**`Emp_get_order_details(orderId <- AI, auth <- backend)`** - Retrieve the database details of one particular order.

This tool is useful for requests such as:

- "Give me more information about order ORD-10452."
- "What's the tracking status of order ORD-10452?"

**Output** - Return the order's database fields and their values as they appear in the database.

Follow-up questions about information already returned, such as "What exactly was purchased?", "How much did they pay for each item?", and "Has that order shipped?", can be answered by the AI agent using the existing conversation context without another tool call unless additional information is required.

The backend must verify that the order exists.

## 5.2 Retrieve Ticket Information

### 5.2.1 Retrieve All Customer Tickets

**`Emp_get_all_customer_tickets(userId <- AI, auth <- backend)`** - Retrieve information about all tickets created by the Customer identified by `userId`, sorted by creation date descending.

This tool should help the agent answer questions such as:

- "Which of [userId]'s tickets are still open?"
- "Have any of [userId]'s tickets been resolved?"

It is intended for requests that do not include a specific `ticketId` or `orderId`.

**Output** - Return the fields and values of the matching tickets as they appear in the database, excluding `handling_employee_id`.

The backend must verify that the Customer exists.

### 5.2.2 Retrieve Ticket Details

**`Emp_get_ticket_details(ticketId <- AI, auth <- backend)`** - Retrieve the database details of one particular ticket.

This tool is useful for requests such as:

- "Can you check ticket T-102 for me?"
- "What's the status of ticket T-102?"

**Output** - Return the ticket's database fields and their values as they appear in the database, excluding `handling_employee_id`.

The backend must verify that the ticket exists.

### 5.2.3 Retrieve Order Ticket Details

**`Emp_get_order_ticket_details(orderId <- AI, auth <- backend)`** - Retrieve ticket information associated with a particular order.

This tool is useful for requests such as:

- "What's going on with the complaint about ORD-10781?"
- "Can you find the complaint regarding order ORD-10452?"

**Output** - Return the matching ticket fields and their values as they appear in the database, excluding `handling_employee_id`.

The backend must verify that the order exists and retrieve all tickets associated with that order.

If more than one ticket is associated with the order, return all matching tickets in descending creation-date order.

## 5.3 Create a Support Ticket

### 5.3.1 Create a Ticket

**`Emp_create_ticket(complaintBody, complaintType, customerId, orderId? <- AI, auth <- backend)`** - Create a new support ticket on behalf of a Customer.

The AI agent collects the Employee's original description, classifies the issue into one of the active complaint types, and presents a ticket preview before requesting confirmation.

**Required arguments:**

- **[complaintBody]** - The original complaint description, preserved word-for-word.
- **[complaintType]** - The complaint category selected from the active complaint types returned by `get_active_complaint_types()`.
- **[customerId]** - The ID of the Customer for whom the ticket is being created.

**Optional argument:**

- **[orderId]** - The ID of the Customer's order associated with the complaint, if applicable.

**Interaction requirements:**

1. The AI agent identifies the Employee's intention to create a ticket.
2. The AI agent clarifies whether the ticket is being created on behalf of a Customer or relates to an existing order.
3. The AI agent obtains the required Customer ID.
4. If the ticket relates to an order, the AI agent obtains the order ID.
5. The AI agent preserves the original complaint word-for-word.
6. The AI agent retrieves the active complaint types and classifies the complaint.
7. The AI agent presents a ticket preview.
8. The Employee explicitly confirms before the tool is invoked.

**Backend validation:**

- The backend validates that the Customer exists.
- The backend validates that `complaintType` is currently active.
- If `orderId` is provided, the backend verifies that the order exists and belongs to the specified Customer.
- The backend constructs the ticket and supplies the required fields.

**Output** - Confirmation that the ticket was successfully created, together with its permitted database fields and values.

**Default behavior** - Every newly created ticket receives the `Open` status.

The Customer ID is required because every ticket must belong to a Customer. An associated order must belong to that same Customer.

## 5.4 Request Ticket Cancellation

### 5.4.1 Request Ticket Cancellation

**`Emp_request_ticket_cancellation(ticketId, cancellationReason <- AI, auth <- backend)`** - Submit a cancellation request for an existing ticket.

The AI agent identifies the intended ticket, obtains the Employee's cancellation reason word-for-word, and receives explicit confirmation before invoking the tool.

**Required arguments:**

- **[ticketId]** - The ID of the ticket the Employee wants to cancel.
- **[cancellationReason]** - The Employee's cancellation reason, preserved word-for-word.

**Interaction requirements:**

1. The AI agent identifies the Employee's cancellation intent.
2. The AI agent identifies the intended ticket.
3. The AI agent obtains the cancellation reason.
4. The AI agent presents the cancellation request for confirmation.
5. The Employee explicitly confirms the request.
6. The AI agent invokes the tool.

**Backend validation:**

- The ticket must exist.
- The ticket must currently have the `Open` status.
- The backend saves the cancellation reason and changes the ticket status to `Cancellation_Requested`.
- The operation must be performed atomically.

**Output** - Confirmation that the cancellation request was successfully submitted.

The ticket becomes available for Admin review through the Canceled/Finished interface.

Submitting a cancellation request does not immediately delete the ticket.

---

# 6. Admin AI Tools

Admins can use the AI agent for supported order retrieval, ticket retrieval, ticket creation, and cancellation-request operations.

Admin AI tools must not expose customer identity information or individual employee information.

Admins cannot use the AI agent to edit existing tickets, change ticket statuses directly, report ticket handling, approve/reject review requests, or delete tickets.

## 6.1 Retrieve Order Information

### 6.1.1 Retrieve Customer Orders

**`Adm_get_orders(userId, args <- AI, auth <- backend)`** - Retrieve a list of orders belonging to the Customer identified by `userId`, filtered by `args`.

The AI agent obtains `userId` from the Admin's request and supplies the selected filters through `args`.

This tool should help the agent answer questions such as:

- "Show the recent orders of customer [userId]."
- "What orders has customer [userId] placed?"
- "What's the status of customer [userId]'s latest order?"
- "Did customer [userId] place an order last week?"
- "Which of customer [userId]'s orders contain Product X?"

**No args = No filters** - The AI inputs `NULL`. Return the specified Customer's latest five orders by default, sorted by creation date descending.

**Possible argument values and example triggers — filter modes cannot be combined:**

- **[createdAfter & createdBefore]** - Filter orders by creation date.
- **[Sorting by creation date ascending | descending]** - Sort orders by creation date.
- **[status]** - Filter orders by their status.
- **[productNames]** - Filter orders by one or more product names. When multiple names are supplied, an order must contain all requested products.

**Output** - Return the matching order fields and their values as they appear in the database, filtered by the arguments supplied by the AI agent.

The backend must verify that the specified Customer exists and restrict the retrieval to that Customer's orders.

### 6.1.2 Retrieve Order Details

**`Adm_get_order_details(orderId <- AI, auth <- backend)`** - Retrieve the database details of one particular order.

This tool is useful for requests such as:

- "Give me more information about order ORD-10452."
- "What's the tracking status of order ORD-10452?"

**Output** - Return the order's database fields and their values as they appear in the database.

Follow-up questions about information already returned can be answered by the AI agent using the existing conversation context without another tool call unless additional information is required.

The backend must verify that the order exists.

## 6.2 Retrieve Ticket Information

### 6.2.1 Retrieve All Customer Tickets

**`Adm_get_all_customer_tickets(userId <- AI, auth <- backend)`** - Retrieve information about all tickets created by the Customer identified by `userId`, sorted by creation date descending.

This tool should help the agent answer questions such as:

- "Which of [userId]'s tickets are still open?"
- "Have any of [userId]'s tickets been resolved?"

It is intended for requests that do not include a specific `ticketId` or `orderId`.

**Output** - Return the fields and values of the matching tickets as they appear in the database, excluding `handling_employee_id`.

The backend must verify that the Customer exists.

### 6.2.2 Retrieve Ticket Details

**`Adm_get_ticket_details(ticketId <- AI, auth <- backend)`** - Retrieve the database details of one particular ticket.

This tool is useful for requests such as:

- "Can you check ticket T-102 for me?"
- "What's the status of ticket T-102?"

**Output** - Return the ticket's database fields and their values as they appear in the database, excluding `handling_employee_id`.

The backend must verify that the ticket exists.

### 6.2.3 Retrieve Order Ticket Details

**`Adm_get_order_ticket_details(orderId <- AI, auth <- backend)`** - Retrieve ticket information associated with a particular order.

This tool is useful for requests such as:

- "What's going on with the complaint about ORD-10781?"
- "Can you find the complaint regarding order ORD-10452?"

**Output** - Return the matching ticket fields and their values as they appear in the database, excluding `handling_employee_id`.

The backend must verify that the order exists and retrieve all tickets associated with that order.

If more than one ticket is associated with the order, return all matching tickets in descending creation-date order.

## 6.3 Create a Support Ticket

### 6.3.1 Create a Ticket

**`Adm_create_ticket(complaintBody, complaintType, customerId, orderId? <- AI, auth <- backend)`** - Create a new support ticket on behalf of a Customer.

The AI agent collects the Admin's original description, classifies the issue into one of the active complaint types, and presents a ticket preview before requesting confirmation.

**Required arguments:**

- **[complaintBody]** - The original complaint description, preserved word-for-word.
- **[complaintType]** - The complaint category selected from the active complaint types returned by `get_active_complaint_types()`.
- **[customerId]** - The ID of the Customer for whom the ticket is being created.

**Optional argument:**

- **[orderId]** - The ID of the Customer's order associated with the complaint, if applicable.

**Interaction requirements:**

1. The AI agent identifies the Admin's intention to create a ticket.
2. The AI agent clarifies whether the ticket is being created on behalf of a Customer or relates to an existing order.
3. The AI agent obtains the required Customer ID.
4. If the ticket relates to an order, the AI agent obtains the order ID.
5. The AI agent preserves the original complaint word-for-word.
6. The AI agent retrieves the active complaint types and classifies the complaint.
7. The AI agent presents a ticket preview.
8. The Admin explicitly confirms before the tool is invoked.

**Backend validation:**

- The backend validates that the Customer exists.
- The backend validates that `complaintType` is currently active.
- If `orderId` is provided, the backend verifies that the order exists and belongs to the specified Customer.
- The backend constructs the ticket and supplies the required fields.

**Output** - Confirmation that the ticket was successfully created, together with its permitted database fields and values.

**Default behavior** - Every newly created ticket receives the `Open` status.

The Customer ID is required because every ticket must belong to a Customer. An associated order must belong to that same Customer.

## 6.4 Request Ticket Cancellation

### 6.4.1 Request Ticket Cancellation

**`Adm_request_ticket_cancellation(ticketId, cancellationReason <- AI, auth <- backend)`** - Submit a cancellation request for an existing ticket.

The AI agent identifies the intended ticket, obtains the Admin's cancellation reason word-for-word, and receives explicit confirmation before invoking the tool.

**Required arguments:**

- **[ticketId]** - The ID of the ticket the Admin wants to cancel.
- **[cancellationReason]** - The Admin's cancellation reason, preserved word-for-word.

**Interaction requirements:**

1. The AI agent identifies the Admin's cancellation intent.
2. The AI agent identifies the intended ticket.
3. The AI agent obtains the cancellation reason.
4. The AI agent presents the cancellation request for confirmation.
5. The Admin explicitly confirms the request.
6. The AI agent invokes the tool.

**Backend validation:**

- The ticket must exist.
- The ticket must currently have the `Open` status.
- The backend saves the cancellation reason and changes the ticket status to `Cancellation_Requested`.
- The operation must be performed atomically.

**Output** - Confirmation that the cancellation request was successfully submitted.

The ticket becomes available for Admin review through the Canceled/Finished interface.

Submitting a cancellation request does not immediately delete the ticket.

An Admin may request cancellation through the AI agent, but cannot approve or reject that request through the AI agent.

---

# 7. Shared Employee/Admin Dashboard Tools

The Employee and Admin dashboards share the following tools.

These tools are invoked directly by the dashboard. They are not exposed to the AI agent.

The backend identifies the authenticated Employee or Admin through the trusted authentication context and enforces the permissions applicable to that role.

## 7.1 Manage Support Tickets

### 7.1.1 Manage Support Tickets

**`Manage_support_tickets(action, args <- dashboard, auth <- backend)`** - Retrieve available support tickets, retrieve an individual ticket's details, or update an existing support ticket.

The dashboard supplies `action` and `args`.

`auth` is supplied by the backend and identifies the authenticated Employee or Admin.

**Possible action values:**

- **[list]** - Retrieve a list of available support tickets.
- **[get]** - Retrieve the details of a specific support ticket.
- **[update]** - Update permitted information or the status of a specific support ticket.

**Possible argument values and behavior:**

**For [list]:**

- **[createdAfter & createdBefore]** - Filter tickets by creation date.
- **[Sorting by creation date ascending | descending]** - Sort tickets by `created_at`.
- **No filters** - Return the five most recently created tickets by default.

The dashboard may retrieve all available tickets. Creation date is the only supported list-filter dimension.

**For [get]:**

- **[ticketId]** - Retrieve a specific support ticket and its information.

**For [update]:**

- **[ticketId]** - Identify the ticket to update.
- **[descriptionAppend]** - Append additional information to the existing ticket description without replacing the original complaint.
- **[status]** - Change the ticket's status according to the permitted ticket lifecycle transitions.
- **[cancellationReason]** - Required when changing the ticket's status to `Cancellation_Requested`.

**Permitted status transitions through the dashboard:**

- `Open` → `Finished`
- `Open` → `Cancellation_Requested`

Both Employees and Admins may perform these transitions.

**Output:**

For retrieval operations, return the matching ticket fields and their values as they appear in the database, including:

- `id`
- `customer_id`
- `order_id`
- `handling_employee_id`
- `complaint_type`
- `description`
- `cancellation_reason`
- `status`
- `created_at`
- `updated_at`

For update operations, return confirmation of the successful update and the updated ticket information, or an appropriate error if the operation could not be completed.

**Important restrictions:**

- The backend validates the requested status transition against the ticket's current status.
- Employees and Admins cannot use this tool to delete tickets.
- Employees and Admins cannot use this tool to approve or reject cancellation or completion requests.
- Admin approval and rejection operations must use the dedicated Admin review tools.
- The tool does not introduce ticket assignment or advanced Employee management functionality.

## 7.2 Create a Support Ticket

### 7.2.1 Create Support Ticket

**`EmpAdm_create_support_ticket(customerId, complaintType, description, orderId? <- dashboard, auth <- backend)`** - Create a new support ticket on behalf of the Customer identified by `customerId`.

The dashboard supplies the required ticket information and optional `orderId`.

`auth` is supplied by the backend and identifies the authenticated Employee or Admin.

**Required arguments:**

- **[customerId]** - The ID of the Customer for whom the ticket is being created.
- **[complaintType]** - The complaint category assigned to the ticket. It must correspond to an active complaint type.
- **[description]** - The description of the Customer's issue.

**Optional argument:**

- **[orderId]** - The ID of the Customer's order associated with the complaint.

**Backend validation:**

- The backend verifies that the Customer exists.
- The backend verifies that `complaintType` is currently active.
- If `orderId` is provided, the backend verifies that the order exists and belongs to the specified Customer.
- The backend validates all supplied information before inserting the ticket.

**Output** - Confirmation that the ticket was successfully created, together with its database fields and values, including:

- `id`
- `customer_id`
- `order_id`
- `handling_employee_id`
- `complaint_type`
- `description`
- `status`
- `created_at`
- `updated_at`

**Default behavior** - Every newly created ticket receives the `Open` status.

The backend associates the ticket with the specified Customer.

---

# 8. Admin Canceled/Finished Review Tools

The following tools are exclusively available through the Admin Canceled/Finished review interface.

They are not available to the AI agent and are not available through the regular Employee/Admin ticket-management dashboard.

Only an authenticated Admin may invoke these operations.

## 8.1 Review Cancellation Requests

### 8.1.1 Retrieve Cancellation Requests

**`Adm_get_cancellation_requests(args <- dashboard, auth <- backend)`** - Retrieve a list of tickets with the `Cancellation_Requested` status, filtered by `args`.

The dashboard supplies the selected filters.

`auth` is supplied by the backend and identifies the authenticated Admin.

**No args = No filters** - Return the five most recently created tickets with the `Cancellation_Requested` status, sorted by `created_at` descending.

**Possible argument values and behavior:**

- **[createdAfter & createdBefore]** - Filter cancellation requests by ticket creation date.
- **[Sorting by creation date ascending | descending]** - Sort the returned cancellation requests by `created_at`.
- **[ticketId]** - Retrieve a specific cancellation request.

**Output** - Return the matching tickets' database fields and values, including:

- `id`
- `customer_id`
- `order_id`
- `handling_employee_id`
- `complaint_type`
- `description`
- `cancellation_reason`
- `status`
- `created_at`
- `updated_at`

The backend must return only tickets currently awaiting cancellation review.

### 8.1.2 Approve Cancellation Request

**`Adm_approve_cancellation_request(ticketId <- dashboard, auth <- backend)`** - Permanently delete the ticket identified by `ticketId`, following the defined ticket-deletion rules.

The backend verifies that:

- The authenticated user is an Admin.
- The ticket exists.
- The ticket currently has the `Cancellation_Requested` status.

The deletion must be performed atomically.

**Output** - Confirmation that the ticket was successfully deleted, or an appropriate error if the operation could not be completed.

### 8.1.3 Reject Cancellation Request

**`Adm_reject_cancellation_request(ticketId, rejectionReason <- dashboard, auth <- backend)`** - Reject the cancellation request for the ticket identified by `ticketId`.

The Admin supplies the rejection reason through the dashboard.

The backend:

1. Verifies that the authenticated user is an Admin.
2. Verifies that the ticket exists and currently has the `Cancellation_Requested` status.
3. Appends the Admin's `rejectionReason` to the existing ticket description without replacing the original complaint.
4. Resets the ticket status to `Open`.
5. Clears the stored `cancellation_reason` because the cancellation request is no longer pending.

These changes must be performed atomically.

**Output** - Confirmation that the cancellation request was rejected and the ticket status was reset to `Open`, or an appropriate error if the operation could not be completed.

The ticket becomes available for an Employee to continue handling.

## 8.2 Review Finished Tickets

### 8.2.1 Retrieve Finished Tickets

**`Adm_get_finished_tickets(args <- dashboard, auth <- backend)`** - Retrieve a list of tickets with the `Finished` status, filtered by `args`.

The dashboard supplies the selected filters.

`auth` is supplied by the backend and identifies the authenticated Admin.

**No args = No filters** - Return the five most recently created tickets with the `Finished` status, sorted by `created_at` descending.

**Possible argument values and behavior:**

- **[createdAfter & createdBefore]** - Filter finished tickets by ticket creation date.
- **[Sorting by creation date ascending | descending]** - Sort the returned finished tickets by `created_at`.
- **[ticketId]** - Retrieve a specific finished ticket.

**Output** - Return the matching tickets' database fields and values, including:

- `id`
- `customer_id`
- `order_id`
- `handling_employee_id`
- `complaint_type`
- `description`
- `cancellation_reason`
- `status`
- `created_at`
- `updated_at`

The backend must return only tickets currently awaiting completion review.

### 8.2.2 Approve Ticket Completion

**`Adm_approve_ticket_completion(ticketId <- dashboard, auth <- backend)`** - Permanently delete the ticket identified by `ticketId`, following the defined ticket-deletion rules.

The backend verifies that:

- The authenticated user is an Admin.
- The ticket exists.
- The ticket currently has the `Finished` status.

The deletion must be performed atomically.

**Output** - Confirmation that the ticket was successfully deleted, or an appropriate error if the operation could not be completed.

### 8.2.3 Reject Ticket Completion

**`Adm_reject_ticket_completion(ticketId, rejectionReason <- dashboard, auth <- backend)`** - Reject the completion of the ticket identified by `ticketId`.

The Admin supplies the rejection reason through the dashboard.

The backend:

1. Verifies that the authenticated user is an Admin.
2. Verifies that the ticket exists and currently has the `Finished` status.
3. Appends the Admin's `rejectionReason` to the existing ticket description without replacing the original complaint.
4. Resets the ticket status to `Open`.

These changes must be performed atomically.

**Output** - Confirmation that ticket completion was rejected and the ticket status was reset to `Open`, or an appropriate error if the operation could not be completed.

The ticket becomes available for an Employee to continue handling.

---

# 9. Cross-Tool Rules and Restrictions

## 9.1 Ticket Status Lifecycle

All tools that create or modify tickets must follow the established ticket lifecycle.

The permitted ticket statuses are:

- `Open`
- `Cancellation_Requested`
- `Finished`

The permitted transitions are:

| Current status | Requested status | Permitted entry point |
|---|---|---|
| `Open` | `Cancellation_Requested` | Customer AI, Employee AI, Admin AI, Employee/Admin dashboard |
| `Open` | `Finished` | Employee/Admin dashboard |
| `Cancellation_Requested` | `Open` | Admin review interface, rejection |
| `Finished` | `Open` | Admin review interface, rejection |
| `Cancellation_Requested` | Deleted | Admin review interface, approval |
| `Finished` | Deleted | Admin review interface, approval |

No other status transitions are permitted.

## 9.2 Ticket Deletion

Ticket deletion is permanent in the MVP.

Only an Admin may delete a ticket, and only by approving an existing cancellation request or finished ticket through the Canceled/Finished review interface.

The following restrictions apply:

- Customers cannot delete tickets.
- Employees cannot delete tickets.
- The AI agent cannot delete tickets.
- The regular Employee/Admin dashboard cannot delete tickets.
- Admins cannot bypass the review workflow to delete a ticket directly.

No ticket restoration, soft deletion, archive, or ticket history-tracking workflow is included in the MVP.

## 9.3 Original Complaint Preservation

The original complaint submitted when a ticket is created must be preserved.

When additional information or an Admin rejection reason is appended to a ticket description, the existing description must not be overwritten.

The AI agent must preserve Customer and Employee complaint text word-for-word when creating tickets.

## 9.4 Customer and Order Ownership

Every ticket belongs to one Customer.

When a ticket references an order, that order must belong to the same Customer.

The backend must validate ownership independently of any Customer ID or order ID supplied by the AI agent or dashboard.

Customer AI tools must derive Customer identity from the trusted authentication context rather than accepting an arbitrary Customer ID.

## 9.5 AI Information Restrictions

The AI agent must not:

- Retrieve passwords or authentication information.
- Retrieve Customer identity information, including the authenticated Customer's own identity information.
- Retrieve individual Employee information.
- Access the store's order or product management functionality.
- Execute arbitrary database queries.
- Modify orders.
- Invent complaint types, store policies, or support contacts.
- Approve or reject cancellation or completion requests.
- Delete tickets.
- Edit existing tickets or change their statuses through AI tools.

AI ticket retrieval must exclude `handling_employee_id`.

## 9.6 Authorization Enforcement

The backend must not assume that a tool invocation is authorized merely because the tool was exposed to a particular role.

For every protected operation:

1. The backend supplies the trusted authentication context.
2. The Application Service validates the requested operation and resource.
3. The shared Authorization Policy evaluates the relevant permissions.
4. The Application Service validates the applicable business rules.
5. The Database Access Layer performs the authorized database operation.

PostgreSQL Row-Level Security remains an additional database-level security boundary.

Tool availability is not a substitute for backend authorization.

## 9.7 Atomicity and Current-State Validation

Every mutation must validate the current database state before applying changes.

In particular:

- Cancellation requests must only apply to tickets currently in `Open`.
- Completion approval must only apply to tickets currently in `Finished`.
- Cancellation approval must only apply to tickets currently in `Cancellation_Requested`.
- Cancellation rejection must only apply to tickets currently in `Cancellation_Requested`.
- Completion rejection must only apply to tickets currently in `Finished`.

Operations involving multiple related changes must be atomic.

The backend must not rely on a status previously displayed in the frontend as proof that the ticket is still in that state.

## 9.8 Date Filtering and Sorting

Date filtering and sorting use the ticket or order `created_at` field, as appropriate.

The current schema does not define separate timestamps for when a ticket enters `Cancellation_Requested` or `Finished`.

Consequently, sorting or filtering these review lists by `created_at` means sorting or filtering by the original ticket creation date, not by the date of the status transition.

