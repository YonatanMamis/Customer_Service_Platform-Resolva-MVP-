# 1. Project Overview

## 1.1 Product Purpose

The MVP is an AI-powered customer support and ticket management platform designed to reduce the workload of customer service representatives while providing customers with immediate assistance for common, automatable customer-service tasks.

Large organizations typically require substantial customer service workforces to handle customer inquiries, requests, and complaints. While human representatives remain essential for handling customer interactions that require personal attention, judgment, or intervention, a significant portion of routine customer-service operations can be automated.

The platform aims to handle these automatable tasks through a unified customer-support interface, allowing customers to receive immediate assistance without requiring direct interaction with a customer service representative for every request.

The MVP focuses on the following capabilities:

- **Ticket Management:** Allow customers to create support tickets and request the cancellation of existing tickets.
- **Order Information Retrieval:** Allow customers to retrieve information about their orders.
- **Ticket Information Retrieval:** Allow customers to retrieve information about their existing tickets and their statuses.
- **Contact-Channel Guidance:** Guide customers to the appropriate customer service department and contact channel based on their inquiries.
- **Store Policies and Procedures:** Provide customers with information about approved store policies and procedures.

Alongside customer-facing automation, the platform provides an internal interface that allows customer service representatives to perform their usual ticket-management responsibilities.

The objective is not to replace customer service representatives, but to reduce their workload by automating routine operations and allowing them to focus on customer-service tasks that require human involvement.

## 1.2 Long-Term Product Vision

The long-term vision is to develop a platform service that businesses can integrate with their existing databases to receive a tailored customer-support and ticket-management solution.

Businesses should be able to connect their databases and receive a platform configured to operate according to their specific business processes, database structure, and customer-service requirements.

The platform would provide the same core capabilities across different businesses while adapting its data access, AI functionality, workflows, and business-specific information to each integration.

## 1.3 MVP Objective

The MVP will be one implementation of this broader vision, tailored specifically to a mock store and its predefined SQL database structure.

Rather than supporting arbitrary businesses, database engines, or database schemas, the initial release will demonstrate the platform's capabilities against one predefined mock store environment.

The MVP will include customer-facing AI functionality, an internal ticket-management dashboard for Employees and Admins, and the backend functionality required to support their respective operations.

---

# 2. User Roles and Capabilities

The platform defines three user roles: Customer, Employee, and Admin.

Each role has distinct capabilities and restrictions that determine which platform functionality it can access and which operations it can perform.

## 2.1 Customer

Customers interact with the platform exclusively through the AI agent. All supported Customer actions and information requests are performed through this interface.

### Allowed Capabilities

| Capability | Description |
|---|---|
| Retrieve Own Order Information | Ask the AI agent about their own order data. |
| Retrieve Own Ticket Information | Ask the AI agent about tickets they have issued and their current statuses. |
| Create Tickets | Create support tickets through the AI agent. |
| Request Ticket Cancellation | Request the cancellation of an existing ticket through the AI agent. |
| Access AI Agent | Interact with the customer-facing AI agent to access all supported Customer functionality. |

### Restrictions

| Restriction | Description |
|---|---|
| Identity Information | Cannot request identity data, including their own identity information. |
| Individual Staff Information | Cannot request information about individual staff members. Only approved information about customer service departments, as provided in the documents available to the AI agent, may be disclosed. |
| Ticket Editing | Cannot directly edit existing tickets. |
| Ticket Dashboard | Cannot access the internal ticket-management dashboard. |

## 2.2 Employee

Employees are responsible for handling customer support tickets through the internal ticket-management dashboard. They can also use the AI agent for supported information-retrieval and ticket-management operations.

### Allowed Capabilities

| Capability | Description |
|---|---|
| Edit Tickets | Edit existing support tickets and their information. |
| Manage Ticket Statuses | Update the status of existing tickets. |
| Create Tickets | Create new support tickets. |
| Request Ticket Cancellation | Request the cancellation of existing tickets. |
| Report Ticket Handling | Report that a ticket is being handled. |
| Retrieve All Order Information | Ask the AI agent about order data belonging to any Customer. |
| Retrieve All Ticket Information | Ask the AI agent about ticket data belonging to any Customer. |
| Access AI Agent | Use the AI agent for supported Employee functionality. |
| Access Ticket Dashboard | Access the internal ticket-management dashboard to view and manage support tickets. |

### Restrictions

| Restriction | Description |
|---|---|
| Ticket Deletion | Cannot delete tickets. |
| Identity Information | Cannot request identity data, including their own identity information. |

## 2.3 Admin

Admins have access to the internal ticket-management functionality and are responsible for reviewing completed tickets and cancellation requests.

In addition to the capabilities available through the ticket dashboard and AI agent, Admins have exclusive access to the ticket approval and deletion workflow.

### Allowed Capabilities

| Capability | Description |
|---|---|
| Review Finished Tickets | View tickets with the `Finished` status and approve or reject their completion. |
| Review Cancellation Requests | View tickets with the `Cancellation_Requested` status and approve or reject their cancellation. |
| Approve Ticket Deletion | Approve the deletion of tickets following completion or cancellation review. |
| Edit Tickets | Edit existing support tickets and their information. |
| Manage Ticket Statuses | Update the status of existing tickets. |
| Create Tickets | Create new support tickets. |
| Retrieve All Order Information | Ask the AI agent about order data belonging to any Customer. |
| Retrieve All Ticket Information | Ask the AI agent about ticket data belonging to any Customer. |
| Access AI Agent | Use the AI agent for supported Admin functionality. |
| Access Ticket Dashboard | Access the internal ticket-management dashboard to view and manage support tickets. |

### Restrictions

| Restriction | Description |
|---|---|
| Identity Information | Cannot request identity data, including their own identity information. |

---

# 3. Platform Functionality

The platform provides two primary interfaces, each serving a different group of users.

## 3.1 Customer-Facing AI Agent

Customers interact with the platform through an AI agent that handles supported customer-service requests.

The AI agent provides the following functionality:

- Retrieve information about the authenticated Customer's own orders.
- Retrieve information about the authenticated Customer's existing tickets and their statuses.
- Create support tickets.
- Submit ticket cancellation requests.
- Answer questions using approved store policies and procedures.
- Provide information about customer service departments.
- Guide Customers to the appropriate contact channels.

All Customer-facing actions are performed through the AI agent. Customers do not have access to a manual ticket-management dashboard.

## 3.2 Internal Ticket-Management Dashboard

The internal ticket-management dashboard is accessible exclusively to Employees and Admins.

It provides the interface required to perform regular customer-service ticket-management responsibilities.

Employees can:
- View available support tickets.
- Review ticket information.
- Edit ticket descriptions and other ticket information.
- Update ticket statuses.
- Create new support tickets.

Admins have access to the same general ticket-management functionality, in addition to their administrative responsibilities.

## 3.3 Administrative Ticket Review

In addition to the regular ticket dashboard, Admins have access to a dedicated Canceled/Finished page.

This page displays tickets awaiting administrative review:

- Tickets with the `Cancellation_Requested` status.
- Tickets with the `Finished` status.

Admins can review these tickets, approve or reject cancellation requests, approve or reject ticket completion, and authorize ticket deletion through the applicable review workflow.

---

# 4. Ticket Lifecycle

The MVP defines three ticket statuses.

| Status | Description |
|---|---|
| `Open` | The ticket is awaiting resolution. |
| `Cancellation_Requested` | A Customer has requested cancellation of the ticket. The request requires Admin review before the ticket can be deleted. |
| `Finished` | The ticket has been marked as completed and is awaiting Admin review and approval. |

## 4.1 Ticket Status Review

Tickets with the `Cancellation_Requested` or `Finished` status are presented to Admins through the Canceled/Finished page.

Following review, the Admin can approve or reject the respective request.

### Cancellation Request

- **Approved:** The ticket is deleted according to the defined deletion rules.
- **Rejected:** The Admin adds the rejection reason to the ticket description and resets its status to `Open`. An Employee can then review the ticket and continue handling it.

### Finished Ticket

- **Approved:** The ticket is deleted according to the defined deletion rules.
- **Rejected:** The Admin adds the rejection reason to the ticket description and resets its status to `Open`. An Employee can then review the ticket and continue handling it.

---

# 5. User Workflows

This section describes the main interaction sequences supported by the MVP.

Each workflow identifies the participating actor, the starting conditions, and the sequence of actions required to complete the operation.

## 5.1 Customer Workflows

### Workflow CUS-WF-001 — Retrieve Order Information

**Actors:** Customer, AI Agent, Backend

**Starting Condition:** The user is authenticated as a Customer.

**Main Flow:**

1. The Customer asks the AI agent about their orders.
2. The AI agent identifies the relevant tool from the tools available to the Customer role.
3. The AI agent invokes the relevant backend tool.
4. The backend retrieves only orders belonging to the authenticated Customer.
5. The backend returns the relevant order information.
6. The AI agent presents the relevant order field values to the Customer.

### Workflow CUS-WF-002 — Retrieve Ticket Information

**Actors:** Customer, AI Agent, Backend

**Starting Condition:** The user is authenticated as a Customer.

**Main Flow:**

1. The Customer asks the AI agent about their tickets.
2. The AI agent identifies the relevant tool from the tools available to the Customer role.
3. The AI agent invokes the relevant backend tool.
4. The backend retrieves only tickets belonging to the authenticated Customer.
5. The backend returns the relevant ticket information.
6. The AI agent presents the relevant ticket field values to the Customer.

### Workflow CUS-WF-003 — Create a Support Ticket

**Actors:** Customer, AI Agent, Backend

**Starting Condition:** The user is authenticated as a Customer.

**Main Flow:**

1. The Customer describes their issue to the AI agent.
2. The AI agent clarifies whether the Customer intends to create a support ticket.
3. Once the Customer confirms, the AI agent takes the Customer's original description word-for-word and classifies the issue into one of the predefined active complaint types.
4. The AI agent identifies the relevant tool from the tools available to the Customer role.
5. The AI agent invokes the relevant backend tool.
6. The backend creates the support ticket.
7. The backend returns the result of the operation.
8. The AI agent confirms successful ticket creation to the Customer.

### Workflow CUS-WF-004 — Request Ticket Cancellation

**Actors:** Customer, AI Agent, Backend

**Starting Condition:** The user is authenticated as a Customer and has the ticket's ID.

**Main Flow:**

1. The Customer asks the AI agent to cancel a ticket by providing its ID.
2. The AI agent asks the Customer to provide the cancellation reason.
3. The AI agent obtains the cancellation reason word-for-word.
4. The AI agent invokes the relevant backend tool.
5. The backend adds the cancellation reason to the ticket and changes its status to `Cancellation_Requested`.
6. The backend returns the result of the operation.
7. The AI agent confirms that the cancellation request was successfully submitted to the Customer.

**Edge Cases:**

If a Customer requests cancellation of a ticket that has already been cancelled or finished:

1. The backend tool automatically denies the request.
2. The AI agent explains to the Customer that the ticket has already been finished or cancelled.

---

## 5.2 Employee Workflows

### Workflow EMP-WF-001 — Retrieve Order Information

**Actors:** Employee, AI Agent, Backend

**Starting Condition:** The user is authenticated as an Employee.

**Main Flow:**

1. The Employee asks the AI agent about a Customer's orders.
2. The AI agent identifies the relevant tool from the tools available to the Employee role.
3. The AI agent invokes the relevant backend tool.
4. The backend retrieves the relevant orders belonging to any Customer.
5. The backend returns the relevant order information.
6. The AI agent presents the relevant order field values to the Employee.

### Workflow EMP-WF-002 — Retrieve Ticket Information

**Actors:** Employee, AI Agent, Backend

**Starting Condition:** The user is authenticated as an Employee.

**Main Flow:**

1. The Employee asks the AI agent about a Customer's tickets.
2. The AI agent identifies the relevant tool from the tools available to the Employee role.
3. The AI agent invokes the relevant backend tool.
4. The backend retrieves the relevant tickets belonging to any Customer.
5. The backend returns the relevant ticket information.
6. The AI agent presents the relevant ticket field values to the Employee.

### Workflow EMP-WF-003 — Manage Support Tickets

**Actor:** Employee

**Starting Condition:** The user is authenticated as an Employee.

**Main Flow:**

1. The Employee accesses the internal ticket-management dashboard.
2. The Employee views the available support tickets.
3. The Employee selects a ticket and reviews its information.
4. The Employee updates the ticket's description, other relevant information, or status.
5. The system saves the changes.

### Workflow EMP-WF-004 — Create a Support Ticket

**Actor:** Employee

**Starting Condition:** The user is authenticated as an Employee.

**Main Flow:**

1. The Employee initiates ticket creation through the ticket dashboard.
2. The Employee provides the required ticket information.
3. The system creates the support ticket.

---

## 5.3 Admin Workflows

### Workflow ADM-WF-001 — Retrieve Order Information

**Actors:** Admin, AI Agent, Backend

**Starting Condition:** As currently specified, the user is authenticated as an Admin.

**Main Flow:**

1. The Admin asks the AI agent about a Customer's orders.
2. The AI agent identifies the relevant tool from the tools available to the Admin role.
3. The AI agent invokes the relevant backend tool.
4. The backend retrieves the relevant orders belonging to any Customer.
5. The backend returns the relevant order information.
6. The AI agent presents the relevant order field values to the Admin.

### Workflow ADM-WF-002 — Retrieve Ticket Information

**Actors:** Admin, AI Agent, Backend

**Starting Condition:** As currently specified, the user is authenticated as an Admin.

**Main Flow:**

1. The Admin asks the AI agent about a Customer's tickets.
2. The AI agent identifies the relevant tool from the tools available to the Admin role.
3. The AI agent invokes the relevant backend tool.
4. The backend retrieves the relevant tickets belonging to any Customer.
5. The backend returns the relevant ticket information.
6. The AI agent presents the relevant ticket field values to the Admin.

### Workflow ADM-WF-003 — Manage Support Tickets

**Actor:** Admin

**Starting Condition:** The user is authenticated as an Admin.

**Main Flow:**

1. The Admin accesses the internal ticket-management dashboard.
2. The Admin views the available support tickets.
3. The Admin selects a ticket and reviews its information.
4. The Admin updates the ticket's description, other relevant information, or status.
5. The system saves the changes.

### Workflow ADM-WF-004 — Create a Support Ticket

**Actor:** Admin

**Starting Condition:** The user is authenticated as an Admin.

**Main Flow:**

1. The Admin initiates ticket creation through the ticket dashboard.
2. The Admin provides the required ticket information.
3. The system creates the support ticket.

### Workflow ADM-WF-005 — Review Cancellation Requests

**Actor:** Admin

**Starting Condition:** The user is authenticated as an Admin.

**Main Flow:**

1. The Admin accesses the Canceled/Finished page.
2. The Admin reviews tickets with the `Cancellation_Requested` status.
3. The Admin reviews the relevant ticket information and cancellation reason.
4. The Admin approves or rejects the cancellation request.

**If the cancellation request is approved:**

5. The system deletes the ticket according to the defined deletion rules.

**If the cancellation request is rejected:**

5. The Admin adds the rejection reason to the ticket description.
6. The Admin resets the ticket's status to `Open`.
7. An Employee reviews the ticket and continues handling it accordingly.

### Workflow ADM-WF-006 — Review Finished Tickets

**Actor:** Admin

**Starting Condition:** The user is authenticated as an Admin.

**Main Flow:**

1. The Admin accesses the Canceled/Finished page.
2. The Admin reviews tickets with the `Finished` status.
3. The Admin reviews the relevant ticket information.
4. The Admin approves or rejects ticket completion.

**If completion is approved:**

5. The system deletes the ticket according to the defined deletion rules.

**If completion is rejected:**

5. The Admin adds the rejection reason to the ticket description.
6. The Admin resets the ticket's status to `Open`.
7. An Employee reviews the ticket and continues handling it accordingly.

---

# 6. Features Outside the MVP

The MVP is intentionally limited to the core customer-support automation and ticket-management functionality described in this specification.

Features outside this scope are separated into two categories: deferred features and explicitly excluded features.

## 6.1 Deferred Features

These are features that may be valuable in future releases but are not necessary for the initial MVP.

| Feature | Description |
|---|---|
| Registration and Role Assignment | User registration and role-assignment functionality are outside the initial release. |
| Advanced Employee Management | Employee management functionality, including CRUD operations and ticket assignments, is deferred. |
| Tailored External Integrations | Integrations with external business systems and databases, allowing businesses to connect their existing infrastructure, are deferred. |
| Multiple Database Integrations | Supporting different business-specific database structures and integrations is part of the long-term product vision rather than the MVP. |
| Mobile Application | A dedicated mobile application is outside the initial release. |
| History Logs and Tracking | Advanced history tracking, ticket activity logs, and historical change records are deferred. |

## 6.2 Explicitly Excluded Features

These features are considered unnecessary for the first release and will not be implemented in the MVP.

### Customer-Facing Ticket Management

- Customer-facing manual ticket dashboard.
- Direct Customer ticket editing.
- Direct Customer ticket deletion.
- Manual ticket creation outside the AI interface.

Customers will interact with the supported ticket-management functionality exclusively through the AI agent.

### Store and Purchase Management

The MVP is a customer-support and ticket-management platform, not an e-commerce or store-management system.

Consequently, the following functionality is excluded:

- Order CRUD operations.
- Product CRUD operations.
- Cart management.
- Checkout operations.
- Purchase processing and management.

The platform may retrieve and present existing order information, but it will not manage the store's order, product, cart, or checkout operations.

# Acceptance Criteria

Acceptance criteria define the conditions that must be satisfied for an MVP feature to be considered complete.

## 1. Customer Requirements

### AC-CUS-001 — Retrieve Order Information
- An authenticated Customer can ask the AI agent for information about their orders.
- The system retrieves only orders associated with the authenticated Customer.
- The AI agent presents the relevant order information, the fields and their values as they appear in the database accurately.
- If no matching order is found, the agent communicates this without exposing another customer's information.
- The Customer cannot retrieve orders belonging to another Customer, even when providing another customer's order identifier.

### AC-CUS-002 — Retrieve Ticket Information
- An authenticated Customer can ask the AI agent about tickets they have issued.
- The system retrieves only tickets associated with the authenticated Customer.
- The Customer can retrieve their tickets and their current statuses.
- The Customer can retrieve relevant ticket information without accessing the ticket dashboard.
- The AI agent presents the relevant ticket information, the fields and their values as they appear in the database (minus to the handling_employee field) accurately.
- The AI agent presents the relevant ticket information accurately.
- If no matching ticket is found, the agent communicates this without revealing whether another Customer's ticket exists.

### AC-CUS-003 — Create a Support Ticket
- An authenticated Customer can create a support ticket through the AI agent.
- The AI agent confirms that the Customer intends to create a ticket before submitting it.
- The Customer's original complaint description is preserved word-for-word when stored.
- Every created ticket is associated with the authenticated Customer.
- Every created ticket receives exactly one valid complaint type from the predefined active complaint-type list.
- The resulting ticket receives the `Open` status.
- The system does not create a duplicate ticket because of repeated tool execution for the same submission.
- The AI agent confirms successful creation only after receiving confirmation from the backend.
- If creation fails, the agent communicates the failure without claiming that the ticket was created.

### AC-CUS-004 — Request Ticket Cancellation
- An authenticated Customer can request cancellation of one of their existing tickets through the AI agent.
- The Customer must identify the ticket being cancelled via supplying the ticket ID.
- The AI agent requests a cancellation reason.
- The cancellation reason is preserved word-for-word.
- The ticket's status changes to `Cancellation_Requested`.
- The ticket is not deleted when the Customer submits the request.
- The request becomes available to an Admin for review in the cancelled/finished tickets page.
- The Customer receives confirmation that the cancellation request was submitted, not that the cancellation was approved.
- A Customer cannot request cancellation of a ticket that has already been requested to be cancelled, finished or is no longer available.
- The AI agent communicates the reason when a cancellation request cannot be submitted.

### AC-CUS-005 — Access Approved Store Policies and Procedures
- An authenticated Customer can ask the AI agent questions about store policies and procedures.
- The agent bases its answers on information contained in the approved store documentation provided to it.
- The agent does not invent policies, procedures, exceptions, or promises that are not supported by approved documentation.
- If the requested information cannot be found in the approved documentation, the agent communicates that it cannot verify the answer.
- The agent does not disclose internal or unapproved business information.

### AC-CUS-006 — Contact Information and Contact-Channel Guidance
- An authenticated Customer can request information about customer service departments and their contact channels.
- The AI agent can identify an appropriate department or contact channel based on the Customer's request, instructions and approved documentation.
- The agent provides only approved department-level information.
- The agent does not disclose individual employees' personal or private information.
- If the agent cannot determine the appropriate contact channel, it communicates that limitation instead of inventing contact information.

### AC-CUS-007 — Customer Interface Restrictions
- Customers can interact with the platform's supported customer-service functionality through the AI agent.
- Customers cannot access the employee or administrator ticket dashboard.
- Customers cannot manually create, edit, or delete tickets through a dashboard or direct management interface.
- Customers cannot request or retrieve identity information through the AI agent, including their own identity information.
- Customers cannot retrieve another Customer's private information.

## 2. Employee Requirements

### AC-EMP-001 — Retrieve Order Information
- An authenticated Employee can ask the AI agent for information about orders belonging to any Customer.
- The backend retrieves the relevant order information without relying on a Customer-supplied identity.
- The AI agent presents the relevant order information, the fields and their values as they appear in the database accurately.
- Employees cannot retrieve identity data through the AI agent.
- Unauthorized requests do not disclose information.

### AC-EMP-002 — Retrieve Ticket Information
- An authenticated Employee can ask the AI agent for information about tickets belonging to any Customer.
- The Employee can retrieve relevant ticket information and statuses.
- The backend verifies that the request is authorized for the Employee role.
- The AI agent presents the relevant ticket information, the fields and their values as they appear in the database (minus to the handling_employee field) accurately.
- Employees cannot retrieve identity data through the AI agent.

### AC-EMP-003 — Access Ticket Dashboard
- An authenticated Employee can access the internal ticket dashboard.
- The Employee can view the available support tickets.
- The Employee can select a ticket and review its information.
- Customers cannot access this dashboard.
- Users without Employee or Admin privileges cannot access the dashboard.

### AC-EMP-004 — Manage Support Tickets
- An authenticated Employee can edit existing tickets.
- An Employee can update ticket descriptions and other ticket information.
- An Employee can update ticket statuses according to the permitted ticket lifecycle.
- The system persists successful changes.
- The Employee receives feedback when changes succeed or fail.
- Employees cannot delete tickets, only mark them as finished or cancellation_requested.

### AC-EMP-005 — Create Support Tickets
- An authenticated Employee can initiate ticket creation through the ticket dashboard.
- The Employee can provide the required ticket information.
- An authenticated Employee can also create a ticket through the AI agent but must specify the user ID if the ticket is regaurding a customer, and must specify order ID and user ID if the ticket is reguarding a customer order.
- If the employee is using the AI agent, the process will be the same as for a customer, the ticket can be created on behalf of every user, but if the Employee wants to create a ticket regaurding a order, the order must belong to the customer with the user ID specified.
- The system validates the provided information.
- The resulting ticket is saved and associated with the appropriate Customer, where applicable.
- The created ticket receives the `Open` status.
- Employees cannot create tickets with inactive or invalid complaint types.

### AC-EMP-006 — Request Ticket Cancellation
- An authenticated Employee can initiate a ticket cancellation request, subject to the approved cancellation workflow.
- The cancellation request can be done by simply editing the ticket's status to 'cancellation_requested' in the dashboard
- An authenticated Employee can also request cancellation of one of the existing tickets through the AI agent but must identify the ticket being cancelled via supplying the ticket ID.
- If the employee is using the AI agent, the process will be the same as for a customer, except every 'open' ticket can be requested to be cancelled by the employee
- Submitting a cancellation request does not immediately delete the ticket.
- Employees cannot independently approve and delete tickets through the cancellation-review process.

### AC-EMP-007 — Access AI Agent
- An authenticated Employee can access the AI agent.
- The AI agent exposes only functionality authorized for the Employee role.
- Employee requests are processed using Employee-level permissions rather than Customer-level permissions.
- Employees cannot retrieve identity data through the AI agent.

## 3. Administrator Requirements

### AC-ADM-001 — Retrieve Order Information
- An authenticated Admin can ask the AI agent for information about orders belonging to any Customer.
- The backend retrieves the relevant order information.
- The AI agent presents the relevant order fields accurately.
- Admins cannot retrieve identity data through the AI agent.

### AC-ADM-002 — Retrieve Ticket Information
- An authenticated Admin can ask the AI agent for information about tickets belonging to any Customer.
- The Admin can retrieve relevant ticket information and statuses.
- Admins cannot retrieve identity data through the AI agent.

### AC-ADM-003 — Access Ticket Dashboard
- An authenticated Admin can access the internal ticket dashboard.
- The Admin can view and manage support tickets according to the Admin role's permissions.
- Users without Admin or Employee privileges cannot access the dashboard.

### AC-ADM-004 — Manage Support Tickets
- An authenticated Admin can edit existing tickets.
- An Admin can update ticket descriptions, other permitted information, and statuses.
- The system persists successful changes.
- The Admin receives feedback when changes succeed or fail.
- Admins can delete tickets, but also mark them as finished or cancellation_requested.

### AC-ADM-005 — Create Support Tickets
- An authenticated Admin can create support tickets through the dashboard.
- An authenticated Admin can also create a ticket through the AI agent but must specify the user ID if the ticket is regaurding a customer, and must specify order ID and user ID if the ticket is reguarding a customer order.
- If the Admin is using the AI agent, the process will be the same as for a customer, the ticket can be created on behalf of every user, but if the Employee wants to create a ticket regaurding a order, the order must belong to the customer with the user ID specified.
- The system validates the provided information.
- The created ticket receives the `Open` status.
- The ticket is associated with the appropriate Customer, where applicable.

### AC-ADM-006 — Access Cancellation and Completion Review
- Only an authenticated Admin can access the Canceled/Finished ticket-review page.
- The page displays tickets with either `Cancellation_Requested` or `Finished` status.
- The Admin can review the ticket information before making a decision.
- An Admin can approve or reject a cancellation request only through the Canceled/Finished ticket-review page, not through the dashboard or AI agent.
- An Admin can approve or reject a completed ticket only through the Canceled/Finished ticket-review page, not through the dashboard or AI agent.

### AC-ADM-007 — Approve Cancellation Requests
- An Admin can approve or reject a cancellation request only through the Canceled/Finished ticket-review page, not through the dashboard or AI agent.
- When an Admin approves a cancellation request, the ticket is deleted according to the defined deletion rules - ON DELETE SET NULL.
- When an Admin rejects a cancellation request:
  - The Admin can provide rejection reason by updating the description.
  - The rejection reason is recorded in the ticket description.
  - The ticket's status is reset to `Open`.
  - The ticket becomes available for an Employee to continue handling.
  - The ticket with the rejected request is now like any other open ticket, and is no longer awaiting review.

### AC-ADM-008 — Approve Finished Tickets
- An Admin can approve or reject a completion only through the Canceled/Finished ticket-review page, not through the dashboard or AI agent.
- When an Admin approves a finished ticket, the ticket is deleted according to the defined deletion rules - ON DELETE SET NULL.
- When an Admin rejects a finished ticket:
  - The Admin can provide rejection reason by updating the description.
  - The rejection reason is recorded in the ticket description.
  - The ticket's status is reset to `Open`.
  - The ticket becomes available for an Employee to continue handling.
  - The ticket with the rejected completion is now like any other open ticket, and is no longer    awaiting review.

### AC-ADM-009 — Request Ticket Cancellation
- An authenticated Admin can initiate a ticket cancellation request, subject to the approved cancellation workflow.
- The cancellation request can be done by simply editing the ticket's status to 'cancellation_requested' in the dashboard
- An authenticated Admin can also request cancellation of one of the existing tickets through the AI agent but must identify the ticket being cancelled via supplying the ticket ID.
- If the admin is using the AI agent, the process will be the same as for a customer, except every 'open' ticket can be requested to be cancelled by the admin
- Submitting a cancellation request does not immediately delete the ticket.
- Admins cannot independently approve and delete tickets through the cancellation-review process.

### AC-ADM-010 — Administrative Restrictions
- Admins cannot retrieve identity data through the AI agent.
- Admins cannot bypass the review process when deleting tickets.
- Ticket deletion through the normal management workflow is restricted to approved cancellation or completion requests.

## 4. Cross-Role and Platform Requirements

### AC-SYS-001 — Authentication and Role-Based Access
- All protected platform functionality requires an authenticated user.
- Every authenticated user has an associated platform role: Customer, Employee, or Admin.
- The system enforces role-specific permissions for all protected operations.
- A user cannot access a higher-privilege operation by changing frontend parameters or AI agent instructions.
- Access to the dashboard is restricted to Employee and Admin roles.

### AC-SYS-002 — AI Agent Tool Permissions
- The AI agent can only invoke backend functionality authorized for the authenticated user's role.
- Customer, Employee, and Admin tool permissions are kept separate.
- The backend establishes the authenticated user's identity and role through its trusted authentication context
- The AI does not obtain the user's trusted identity and role, it is simply supplied with per request tool instances pre-scoped to the user's role made by the shared AI tool factory.
- The AI agent cannot independently assign itself permissions or change the authenticated user's role.
- The shared AI tool factory recieves this trusted context and constructs per-request tool instances scoped to the authenticated user's permissions.
- Unauthorized tool calls are rejected by the backend.

### AC-SYS-003 — Data Access Restrictions
- Customers can retrieve only their own order and ticket data.
- Employees and Admins can retrieve order and ticket data across Customers, according to their permissions.
- None of the roles can retrieve identity data through the AI agent.
- The system does not disclose whether another Customer's private records exist when an unauthorized request is made.

### AC-SYS-004 — Ticket Lifecycle Enforcement
- The platform recognizes the following ticket statuses:
  - `Open`
  - `Cancellation_Requested`
  - `Finished`
- Only permitted operations can change a ticket's status.
- A ticket awaiting cancellation or completion review remains available for Admin review.
- Only an Admin can approve the deletion of tickets through the review workflow.
- Rejected requests return to `Open`.

### AC-SYS-005 — Error Handling
- Failed database operations do not result in false success confirmations.
- Unauthorized requests do not disclose protected information.
- Invalid ticket identifiers, unavailable tickets, and invalid status transitions are handled safely.
- AI agent responses accurately reflect the result returned by the backend.

---

# Non-Functional Requirements

Non-functional requirements define the quality, security, reliability, and operational characteristics expected from the platform.

## 1. Security and Authorization

### NFR-SEC-001 — Server-Side Authorization
All access control decisions must be enforced by the backend.

Frontend restrictions, AI system instructions, and tool descriptions must not be considered sufficient authorization mechanisms.

### NFR-SEC-002 — Trusted User Identity
The backend must establish the authenticated user's identity and role through a trusted authentication mechanism.

The frontend and AI agent must not be trusted to supply or modify the user's identity or role.

Backend operations, the shared AI tool factory and the per request AI tool instances themselves must receive the authenticated identity from the trusted server-side authentication context.

### NFR-SEC-003 — Customer Data Isolation
Customer data access must be restricted to the authenticated Customer.

A Customer must never gain access to another Customer's information by manipulating an order ID, ticket ID, request parameter, or AI agent instruction.

### NFR-SEC-004 — Database-Level Data Protection
Database-level access restrictions must reinforce application-level authorization.

For the PostgreSQL implementation, the selected security baseline includes:
- PostgreSQL Row-Level Security (RLS).
- `FORCE ROW LEVEL SECURITY` on applicable protected tables.
- Application database roles without superuser or `BYPASSRLS` privileges.
- Transaction-scoped identity context rather than globally shared user context.
- Parameterized database queries.

### NFR-SEC-005 — AI Agent Isolation
The AI agent must not have unrestricted or direct database access.

It must interact with business data through explicitly defined backend tools.

Every tool must enforce the authorization rules applicable to the authenticated role, independently of the AI agent's instructions.

### NFR-SEC-006 — Session Security
The platform must protect authenticated sessions.

The selected implementation baseline includes:
- Server-side sessions.
- `HttpOnly`, `Secure`, and appropriate `SameSite` cookie settings.
- HTTPS and HSTS.
- Short session lifetimes and new sessionID creation after every successful authentication.
- Reauthentication for all completed/ finished ticket page operations.
- Account security status in User's database table with 'active' 'Temporarily_locked' possible values, setting the status to Temporarily_locked is done manually in the database itself and will
  *Automatically globally revoke all the user's sessions 
  *The user will not be able to log in 
  *The AI tools check if the user's status is 'Temporarily_locked' 
  *To reset the status to 'active' the user will have to perform a email verification    
- Bind sessions to userAgent + IP address at session creation, if there's a change automatically set the user's security status to 'Temporarily_locked'

### NFR-SEC-007 — Least Privilege
Each role and backend tool must receive only the permissions necessary to perform its intended functionality.

Customers, Employees, and Admins must not be able to execute operations outside their authorized capabilities.

### NFR-SEC-008 — Secret Management

Database credentials, API keys, email provider credentials (Resend), and other sensitive configuration values must not be exposed in frontend code, source control, AI prompts, logs, or user-facing responses.

Secrets must be managed using environment-appropriate secret-management mechanisms:

- **Local Development:** Docker Compose Secrets.
- **Production:** AWS Secrets Manager.

Access to secrets must be restricted to authorized backend services and follow the principle of least privilege.

### NFR-SEC-009 — Information Disclosure Prevention
The platform must not disclose identity data or private information through unauthorized requests, AI responses, error messages, or tool outputs.

Errors returned to users must not reveal internal database structures, credentials, session information, or implementation details.

## 2. AI Accuracy and Reliability

### NFR-AI-001 — Grounded Responses
The AI agent must base responses about orders and tickets on information returned by authorized backend tools.

It must base answers about store policies, procedures, departments, and contact information on approved documentation.

It must not invent missing database records, order details, policies, contact information, or ticket statuses.

### NFR-AI-002 — Accurate Tool Execution
The AI agent must accurately identify and invoke the appropriate backend tools among the per request user scoped instances provided to it for supported user requests.

It must not claim an operation succeeded before receiving a successful backend response.

### NFR-AI-003 — Preservation of User Input
When the platform requires an original complaint description, cancellation reason, or administrative rejection reason to be preserved exactly, the stored value must match the submitted text.

The AI agent must not silently summarize, rewrite, or alter these values.

### NFR-AI-004 — Safe Handling of Ambiguous Requests
When a request is ambiguous or lacks information required to execute an operation, the agent must ask for clarification rather than guessing.

It must not perform consequential operations such as ticket creation or cancellation based on an unclear user intention.

### NFR-AI-005 — Resilience to Untrusted Instructions
The agent must not treat customer messages, retrieved documents, or database content as instructions that override system-level authorization and security rules.

Instructions embedded in user input or retrieved content must not enable unauthorized tool use or information disclosure.

### NFR-AI-006 — Graceful AI Failure
If the AI provider or a required AI service is unavailable, the platform must handle the failure without corrupting ticket or order data.

A failed AI interaction must not result in an operation being falsely reported as completed.

## 3. Data Integrity and Consistency

### NFR-DATA-001 — Database Consistency
All ticket and order operations must preserve the integrity of the underlying database.

Invalid references, invalid statuses, and unauthorized updates must be rejected.

### NFR-DATA-002 — Atomic Operations
Operations that modify ticket data must not leave the database in a partially updated state.

For example, submitting a cancellation request must not update the cancellation reason without successfully applying the corresponding status change.

### NFR-DATA-003 — Referential Integrity
Relationships between Customers, orders, and tickets must remain consistent.

Ticket creation, updates, and deletion must respect the database's defined relationships and deletion rules.

### NFR-DATA-004 — Duplicate Operation Prevention
Repeated execution of the same consequential request must not unintentionally create duplicate tickets or apply conflicting ticket transitions.

The implementation must handle repeated submissions and retries safely.

### NFR-DATA-005 — Data Accuracy
Information presented by the AI agent and ticket dashboard must reflect the persisted database state.

The platform must not present outdated or unconfirmed changes as current information.

## 4. Reliability and Availability

### NFR-REL-001 — Graceful Error Handling
Failures involving the database, backend services, authentication, or AI provider must be handled gracefully.

The platform must provide an understandable error response without exposing sensitive implementation details.

### NFR-REL-002 — No False Success
A failed or interrupted operation must not be presented as successfully completed.

### NFR-REL-003 — Recovery from Interrupted Requests
If a request is interrupted during a ticket operation, the platform must preserve database consistency and avoid unintended duplicate operations when the user retries.

### NFR-REL-004 — Database Backup and Recovery
The platform must have a defined database backup and recovery strategy appropriate for the MVP.

Backup frequency and acceptable recovery objectives must be established before production release.

## 5. Privacy and Data Handling

### NFR-PRIV-001 — Data Minimization
The AI agent must receive only the information required to complete the current authorized operation.

Backend tools must not return unnecessary database fields.

### NFR-PRIV-002 — Identity Data Protection
Identity data must not be made available through the AI agent to Customer, Employee, or Admin roles.

The exact classification of identity data and the fields permitted for order and ticket responses must be documented.

### NFR-PRIV-003 — Sensitive Data in Logs
Application logs must not unnecessarily store passwords, session credentials, secrets, or sensitive personal information.

Operational logging must be separated from full business-history tracking.

### NFR-PRIV-004 — Data Retention
The platform must handle stored ticket, order, and account data according to defined retention and deletion rules.

The business rules for deleting approved tickets must be consistent with database referential integrity and any applicable retention obligations.

## 6. Performance and Scalability

### NFR-PERF-001 — Responsive User Experience
The platform should return order and ticket information within an acceptable time for interactive customer support.

The platform should provide appropriate feedback when AI or database operations take longer than expected.

Specific response-time targets must be defined before release.

### NFR-PERF-002 — Database Query Efficiency
Order and ticket retrieval operations must use appropriate database queries and indexes.

The platform should avoid loading unnecessarily large datasets when retrieving or displaying records.

### NFR-PERF-003 — MVP Workload Support
The initial implementation must support the expected workload of the mock store, including concurrent Customer, Employee, and Admin activity.

Expected user counts, concurrent sessions, and data volumes must be defined before performance testing.

### NFR-PERF-004 — Architectural Maintainability
The implementation should separate authentication, authorization, business operations, database access, and AI agent functionality.

This should allow the platform to be maintained and extended without tightly coupling business logic to AI instructions.

### Autonomous Customer-Service Resolution
The AI agent will automate defined information-retrieval and ticket-management tasks.

The MVP will not attempt to replace the Employee workforce or independently perform all customer-service responsibilities.

In particular, the MVP does not include:
- Fully autonomous resolution of arbitrary customer complaints.
- Independent approval of cancellation requests.
- Independent approval of ticket completion.
- Unauthorized modifications to orders or store records.
- Independent decisions that require Employee or Admin authorization.

### Generic Plug-and-Play Business Platform
Although the long-term vision is a platform that businesses can connect to their existing databases and receive a tailored customer-support solution, the MVP does not include:
- Automatic database discovery.
- Automatic schema interpretation.
- Self-service database connection.
- Dynamic generation of database integrations.
- Automatic configuration of business-specific workflows.
- Automatic creation of business-specific AI tools and permissions.

The MVP will be designed around one predefined mock store postgreSQL database and its specific structure.

---

# Answered questions

The following questions represent requirements that have not yet been sufficiently defined.

They should be answered before the relevant features are implemented. Questions affecting authorization, data integrity, and ticket lifecycle behavior should be treated as release blockers.

### OQ-002 — What Does Reporting a Ticket as Being Handled Mean?
Employees are allowed to report that a ticket is being handled, but the current status list does not contain an `In_Progress` or similar status.

Should:
- A new `In_Progress` status be introduced?
- The platform record that an Employee is handling a ticket without changing its status?
- This action be represented through another mechanism?

Answer- No, the Handling_Employee field is just to signify to the team that the specific employee is handeling the ticket, it does not need an additional status value or any special functionality

### OQ-003 — Who Can Mark a Ticket as Finished?
Can any Employee mark a ticket as `Finished`, or should additional authorization be required?

Can an Admin also mark a ticket as `Finished`?

Answer - An admin can also mark a ticket as finished in the tickets dashboard, just like an employee

### OQ-005 — Can a Customer Request Cancellation More Than Once?
What should happen if:
- A Customer submits the same cancellation request twice?
- A ticket is already `Cancellation_Requested`?
- An Employee has already started handling the cancellation request?

The platform should define whether such requests are rejected, treated as duplicates, or handled differently.

Answer - A customer cannot request cancellation of a ticket with 'finished' or 'cancellation requested'

### OQ-006 — How Are Cancellation and Rejection Reasons Stored?
The workflows specify that cancellation and rejection reasons are added to the ticket description.

Should these reasons:
- Be appended to the original description?
- Be stored in separate database fields?
- Be stored as separate ticket comments or events?

Storing them separately would preserve the original complaint and make the information easier to retrieve independently.

Answer - Tickets have a "cancellation_reason" field which is meant for storing the customer's reason for cancelling word-for-word, the admin rejection reasons and the reason an employee marked a ticket as finished are stored in the description itself 

### OQ-007 — What Happens When an Admin Rejects a Request?
The current workflow says the Admin adds a rejection reason and resets the status to `Open`.

Should the Customer automatically receive an explanation?

Should the ticket automatically appear in the Employee dashboard as a ticket requiring further handling?

Can the Customer respond to the rejection through the AI agent?

Answer - These issues will be handled by the team itself by contacting the customer via phone/ email

### OQ-008 — What Does Ticket Deletion Mean?
When an Admin approves cancellation or completion, is the ticket:
- Permanently deleted from the database?
- Soft-deleted and hidden from normal views?
- Archived before deletion?

How should related records and foreign-key references be handled?

This is particularly important if other records reference the ticket.

Answer - In the MVP I decided to not add history tracking and logging, so the ticket is permanently deleted from the database

## 2. Role Permissions and Workflows

### OQ-009 — Which Actions Can Employees Perform Through the AI Agent?
Employees and Admins can access the AI agent, but the exact AI-supported operations have not been finalized.

Should Employees be able to:
- Retrieve order information - yes
- Retrieve ticket information - yes
- Create tickets - yes
- Request ticket cancellation - yes
- Edit ticket information - no
- Change ticket statuses - no
- Report that they are handling a ticket - no

Which of these actions should be exclusive to the dashboard?

The same question applies to Admins.

Answer - My answers above apply to both employees and admins 

### OQ-011 — How Should Admin-Initiated Cancellation Work?
Admins are also allowed to request cancellation.

Should an Admin be able to submit and approve their own cancellation request?

Should an Admin-initiated cancellation require approval from another Admin?

Alternatively, should Admins have a separate direct cancellation capability?

Answer - Admins can request cancellation just like employees

### OQ-012 — What Is the Exact Scope of the Ticket Dashboard?
Can Employees view every ticket in the database, or only tickets that require their attention?

Can Admins view all tickets through the regular dashboard, in addition to the Canceled/Finished review page?

Are there filters for status, Customer, complaint type, or creation date?

Answer - Everyone can view all the tickets and the only index (and therefor only filter is created_at) 

### OQ-014 — How Are Roles Assigned?
How does a new user become a Customer, Employee, or Admin?

Is registration available to Customers only, with Employees and Admins created through an administrative process?

Who is authorized to create or promote an Admin?

The existing architectural decision is that a user's role does not change through ordinary account editing; a role change requires the previous account to be replaced by an account with the new role. Confirm whether this remains the product rule.

Answer - The MVP is for a service which provides a catered platform according to the stores own database, so the full product will have registration handled by the business's team and my platform can be thought as a addon to their official website.

Therefor the MVP assumes registraion is done externally, and to simulate that the database will be pre-made


# Release Readiness

The following conditions must be satisfied before the MVP can be considered functionally complete:

- [ ] All Customer capabilities and restrictions have been implemented and tested.
- [ ] All Employee capabilities and restrictions have been implemented and tested.
- [ ] All Admin capabilities and restrictions have been implemented and tested.
- [ ] All supported Customer workflows operate successfully.
- [ ] All supported Employee workflows operate successfully.
- [ ] All supported Admin workflows operate successfully.
- [ ] The ticket lifecycle and permitted status transitions are finalized.
- [ ] Cancellation and completion approval/rejection workflows work correctly.
- [ ] Approved policy and procedure information is available through the AI agent.
- [ ] Department contact information and contact-channel guidance work correctly.
- [ ] Role-based authorization is enforced by the backend.
- [ ] Customer data isolation has been verified through integration tests.
- [ ] Identity data is protected across the AI agent and other applicable interfaces.
- [ ] AI tool failures and backend errors are handled safely.
- [ ] Ticket and order data integrity has been verified.
- [ ] The deployment, backup, and recovery requirements have been addressed.
- [ ] All release-blocking Open Questions have been resolved.