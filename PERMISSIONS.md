

# Permissions and Authorization

## 1. Purpose

This document defines the authorization model for the Resolva MVP.

It establishes:

- The permissions associated with each user role.
- The operations available through the dashboard and AI interfaces.
- The authorization rules governing access to orders and tickets.
- The ticket lifecycle and permitted status transitions.
- The responsibilities of the Authorization Policy and Application Services.
- The relationship between application-level authorization and PostgreSQL Row-Level Security (RLS).

The authorization system ensures that every operation is performed by an appropriately authenticated and authorized user.

Authentication establishes the user's identity.

Authorization determines what that identity is permitted to do.

The server is the sole authority for both identity and permission enforcement.

## 2. Authorization Principles

The MVP follows these architectural principles:

1. **Server-side enforcement:** The frontend and LLM cannot establish or modify permissions.
2. **Role-based access control:** Each account has one assigned role: Customer, Employee, or Admin.
3. **Resource-level authorization:** Access to individual resources is determined using the authenticated identity and resource ownership.
4. **Interface-specific permissions:** AI and dashboard operations may have different permissions even when they perform related business operations.
5. **Centralized authorization:** A shared Authorization Policy defines the application's authorization rules.
6. **Application Service enforcement:** Application Services perform authoritative authorization checks before executing protected operations.
7. **Defense in depth:** PostgreSQL RLS provides an additional database-level security boundary.
8. **Fail-closed behavior:** Missing identity, invalid permissions, or failed authorization checks must never result in access being granted.

## 3. User Roles

The MVP supports three roles.

### 3.1 Customer

Customers interact with the application exclusively through the AI interface.

They can:

- Retrieve their own orders.
- Retrieve their own tickets.
- Create tickets associated with their account.
- Request cancellation of their own eligible tickets.
- Ask questions about approved store policies and procedures.
- Obtain department and contact-channel guidance based on approved information.

Customers cannot:

- Access the employee or admin dashboards.
- View another customer's orders or tickets.
- Create tickets on behalf of another customer.
- Manually edit tickets.
- Directly change ticket statuses.
- Approve or reject cancellation requests.
- Approve or reject completion requests.
- Delete tickets.
- Retrieve identity information through AI.

### 3.2 Employee

Employees have access to the general ticket-management dashboard and selected AI functionality.

They can:

- View all tickets through the dashboard.
- Filter the ticket dashboard by `created_at`.
- Mark Open tickets as Finished through the dashboard.
- Request cancellation of Open tickets through the dashboard.
- Retrieve orders belonging to any customer through AI.
- Retrieve tickets belonging to any customer through AI.
- Create tickets through the dashboard.
- Create tickets on behalf of customers through AI.
- Request cancellation of Open tickets through AI.

Employees cannot:

- Access the Admin review interface.
- Approve or reject cancellation requests.
- Approve or reject completion requests.
- Delete tickets.
- Directly edit tickets through AI.
- Change ticket statuses through AI.
- Retrieve identity information through AI.

### 3.3 Admin

Admins have all general Employee permissions, along with additional ticket-review capabilities.

They can:

- Access the general ticket-management dashboard.
- View all tickets.
- Perform all general Employee dashboard operations.
- Perform all general Employee AI operations.
- Access the Admin-only cancellation and completion review interface.
- Approve or reject cancellation requests.
- Approve or reject completion requests.
- Delete tickets through the authorized review workflow.

Admins cannot:

- Retrieve identity information through AI.
- Use AI to approve or reject requests.
- Use AI to directly change ticket statuses.
- Use AI to delete tickets.

Admin status does not grant unrestricted access to every application resource or bypass the authorization system.

## 4. Interface Access Matrix

The application exposes two primary operational interfaces:

1. AI interface.
2. Dashboard interface.

Their permissions are evaluated separately.

### 4.1 Interface Access

| Interface | Customer | Employee | Admin |
|---|:---:|:---:|:---:|
| Customer AI chat | Yes | No | No |
| Employee/Admin AI chat, if enabled | No | Yes | Yes |
| General ticket dashboard | No | Yes | Yes |
| Admin review interface | No | No | Yes |

The Employee and Admin roles share the same general ticket-management dashboard.

The Admin role receives additional access to the separate review interface.

Customers have no dashboard access.

## 5. AI Permissions

AI permissions define which business operations can be initiated through AI tools.

The Central Tool Registry determines which tools are provisioned for each role.

The registry is not the final authorization authority. Application Services must independently enforce the relevant permissions.

### 5.1 AI Tool Permission Matrix

| Operation | Customer | Employee | Admin |
|---|:---:|:---:|:---:|
| Retrieve own orders | Yes | — | — |
| Retrieve own tickets | Yes | — | — |
| Retrieve customer orders | No | Yes | Yes |
| Retrieve customer tickets | No | Yes | Yes |
| Create ticket | Yes | Yes | Yes |
| Request ticket cancellation | Yes | Yes | Yes |
| Update ticket status | No | No | No |
| Approve cancellation | No | No | No |
| Reject cancellation | No | No | No |
| Approve completion | No | No | No |
| Reject completion | No | No | No |
| Delete ticket | No | No | No |

### 5.2 Customer AI Restrictions

Customer tools must operate within the authenticated customer's resource scope.

The customer's identity is obtained from the trusted `authContext`.

A Customer cannot specify another user's ID to expand their access.

For customer order and ticket retrieval:

- The Application Service scopes queries to the authenticated customer's ID.
- A customer-supplied resource identifier cannot override ownership restrictions.
- Requests involving another customer's resources must not disclose whether those resources exist.

Customer ticket creation must automatically associate the ticket with the authenticated customer's account.

Customer cancellation requests must operate only on the authenticated customer's tickets.

### 5.3 Employee and Admin AI Restrictions

Employees and Admins can retrieve orders and tickets belonging to any customer.

When retrieving a specific customer's records, the tool must receive the required customer identifier and pass it to the Application Service.

Employee and Admin AI tools may:

- Retrieve orders.
- Retrieve tickets.
- Create tickets.
- Request ticket cancellation.

They may not:

- Edit existing tickets.
- Change ticket statuses directly.
- Approve or reject requests.
- Delete tickets.

These restrictions apply equally to Employees and Admins.

### 5.4 AI Identity and Data Restrictions

The LLM never receives the trusted `authContext`.

AI tools obtain identity information through backend closures and dependency injection.

The LLM cannot choose or modify:

- Authenticated user ID.
- Authenticated role.
- Session identifier.
- Resource ownership.
- Authorization scope.

AI tools must not retrieve or expose sensitive identity information.

This restriction applies to Customer, Employee, and Admin AI interactions.

The AI may provide approved department and contact-channel information from the knowledge sources made available to it.

It must not expose individual employee information or private customer identity records.

## 6. Dashboard Permissions

Dashboard permissions define operations performed through authenticated Express API endpoints.

### 6.1 General Ticket Dashboard

Both Employees and Admins can access the general ticket dashboard.

They can:

- View all tickets.
- Retrieve ticket details.
- Filter tickets by `created_at`.
- Mark Open tickets as Finished.
- Request cancellation of Open tickets.
- Create tickets.

Customers cannot access this dashboard.

The MVP does not introduce additional dashboard filtering requirements beyond the specified `created_at` filter.

### 6.2 Admin Review Interface

The Admin review interface is separate from the general ticket dashboard.

Only Admins can access it.

It provides access to tickets awaiting review, including:

- `Cancellation_Requested` tickets.
- `Finished` tickets.

Admins can inspect these tickets and decide whether to approve or reject the requested outcome.

The review interface is not available to Employees or Customers.

### 6.3 Dashboard Permission Matrix

| Operation | Customer | Employee | Admin |
|---|:---:|:---:|:---:|
| Access general dashboard | No | Yes | Yes |
| View all tickets | No | Yes | Yes |
| Filter by `created_at` | No | Yes | Yes |
| Create ticket | No | Yes | Yes |
| Mark Open ticket as Finished | No | Yes | Yes |
| Request cancellation | No | Yes | Yes |
| Access Admin review interface | No | No | Yes |
| Review cancellation requests | No | No | Yes |
| Approve cancellation | No | No | Yes |
| Reject cancellation | No | No | Yes |
| Review completion requests | No | No | Yes |
| Approve completion | No | No | Yes |
| Reject completion | No | No | Yes |
| Delete ticket | No | No | Yes |

## 7. Resource-Level Authorization

Role-based permissions alone are insufficient.

The backend must also verify whether the authenticated user is allowed to access the specific resource involved in an operation.

### 7.1 Customer Resource Ownership

Customers can access only their own orders and tickets.

For example:

A Customer requests ticket `T-100`.

The Application Service retrieves the ticket and verifies that its `customer_id` matches the authenticated user's ID.

If the ticket belongs to another customer, access is denied.

The backend must not disclose whether the requested resource exists.

Customer-facing responses for inaccessible and nonexistent resources should use the same controlled error behavior.

### 7.2 Employee and Admin Resource Access

Employees and Admins can retrieve orders and tickets across customers through AI and the general dashboard.

However, this does not grant access to unrelated protected account information.

The authorization policy must still verify the operation being requested.

### 7.3 Identity Information

Identity information is not exposed through AI tools.

This restriction applies to all three roles.

AI tools must not provide:

- Passwords or password hashes.
- Authentication tokens.
- Session identifiers.
- Private account records.
- Sensitive customer identity information.
- Individual employee information.

The general dashboard and ticket-review interface may expose only the operational customer contact information necessary to handle tickets, where such information is part of the approved dashboard requirements.

They must not expose authentication credentials or unrelated private account records.

## 8. Ticket Lifecycle Authorization

The ticket lifecycle uses three statuses:

- `Open`
- `Cancellation_Requested`
- `Finished`

Ticket status transitions are controlled by Application Services and must be enforced regardless of whether an operation originates from the dashboard or AI.

### 8.1 Permitted Ticket Transitions

| Current status | Requested operation | Result | Authorized roles |
|---|---|---|---|
| Open | Request cancellation | Cancellation_Requested | Customer, Employee, Admin |
| Open | Mark as Finished | Finished | Employee, Admin |
| Cancellation_Requested | Approve cancellation | Permanently delete ticket | Admin |
| Cancellation_Requested | Reject cancellation | Open | Admin |
| Finished | Approve completion | Permanently delete ticket | Admin |
| Finished | Reject completion | Open | Admin |

No other ticket status transitions are permitted in the MVP.

### 8.2 Open to Cancellation_Requested

An Open ticket can be moved to `Cancellation_Requested`.

Authorized actors:

- Customer, through AI, for their own ticket.
- Employee, through AI or dashboard.
- Admin, through AI or dashboard.

The operation must:

1. Retrieve the ticket.
2. Verify the actor's permissions.
3. Verify the ticket is currently Open.
4. Store the cancellation reason where supplied.
5. Change the status to `Cancellation_Requested`.
6. Persist the operation.

For Customers, the cancellation reason must be stored word-for-word.

The request does not delete the ticket.

### 8.3 Open to Finished

An Employee or Admin can mark an Open ticket as `Finished` through the dashboard.

This operation is not available through AI.

The employee's reason for marking the ticket as finished must be stored in the ticket's `description`.

The ticket is not immediately deleted.

It becomes available for Admin review.

### 8.4 Admin Approval of Cancellation

An Admin can approve a ticket with status `Cancellation_Requested`.

Approval results in permanent deletion of the ticket.

No cancellation approval operation is available through AI.

### 8.5 Admin Rejection of Cancellation

An Admin can reject a ticket with status `Cancellation_Requested`.

Rejection:

1. Returns the ticket to `Open`.
2. Stores the Admin's rejection reason in the ticket's `description`.
3. Preserves the ticket.

The business team contacts the customer by phone or email.

The MVP does not automatically notify the customer or provide a customer response workflow.

### 8.6 Admin Approval of Completion

An Admin can approve a ticket with status `Finished`.

Approval results in permanent deletion of the ticket.

No completion approval operation is available through AI.

### 8.7 Admin Rejection of Completion

An Admin can reject a ticket with status `Finished`.

Rejection:

1. Returns the ticket to `Open`.
2. Stores the Admin's rejection reason in the ticket's `description`.
3. Preserves the ticket.

No automatic customer notification is implemented.

### 8.8 Ticket Deletion

Ticket deletion is permanent.

A ticket is deleted only after an Admin approves its cancellation or completion through the review interface.

The MVP does not implement:

- Soft deletion.
- Ticket restoration.
- Ticket history.
- Ticket activity logs.
- A separate ticket archive.

Database foreign-key behavior must be defined independently for relationships affected by ticket deletion.

## 9. Ticket Creation Authorization

Ticket creation is available through AI and the dashboard, subject to the role and interface restrictions defined earlier.

### 9.1 Customer Ticket Creation

Customers can create tickets through AI only.

The Application Service must:

1. Obtain the authenticated customer ID from `authContext`.
2. Preserve the original complaint word-for-word.
3. Validate the complaint classification against the active complaint-type list.
4. Verify any referenced order belongs to the authenticated customer.
5. Apply duplicate-prevention rules.
6. Create the ticket with status `Open`.
7. Associate the ticket with the authenticated customer.

The Customer cannot provide a different user ID to create a ticket on behalf of another customer.

The AI must obtain confirmation before submitting the ticket.

### 9.2 Employee and Admin Ticket Creation

Employees and Admins can create tickets through the dashboard or AI.

When creating a ticket on behalf of a customer, the operation must identify the customer using `userId`.

If the ticket is associated with an order, both `userId` and `orderId` must be provided.

The Application Service must verify that the specified order belongs to the specified customer.

A ticket must not be created for an order belonging to a different customer.

All newly created tickets begin with status `Open`.

## 10. Authorization Architecture

Authorization is implemented through a shared, stateless Authorization Policy.

The policy is used by:

- Express Authorization Middleware.
- Application Services.

The policy is the central definition of authorization rules.

It does not perform database queries or execute business operations.

### 10.1 Authorization Policy

Location:

`backend/authorization/authorizationPolicy.ts`

Responsibilities:

- Define role-based permission rules.
- Evaluate operation-level authorization.
- Evaluate resource-level authorization using supplied resource attributes.
- Return an authorization decision.
- Fail closed when required information is missing or invalid.

The policy must not:

- Query PostgreSQL.
- Retrieve resources itself.
- Modify tickets.
- Execute business operations.
- Depend on Express request objects.
- Maintain request-specific mutable state.

### 10.2 Express Authorization Middleware

Location:

`backend/authorization/authorizationMiddleware.ts`

The middleware performs coarse endpoint-level authorization.

Examples:

- Prevent Customers from accessing dashboard endpoints.
- Prevent Employees from accessing the Admin review interface.
- Restrict Admin review routes to Admin accounts.

The middleware uses the trusted `req.authContext` established by Authentication Middleware.

It must not be treated as the only authorization mechanism.

A request that passes middleware must still be authorized by the relevant Application Service.

### 10.3 Application Service Authorization

Application Services perform authoritative authorization checks.

Every protected business operation must validate the actor's permissions before executing.

The Application Service:

1. Receives trusted `authContext`.
2. Retrieves any required resource information through the Database Access Layer.
3. Supplies the relevant identity and resource attributes to the Authorization Policy.
4. Rejects unauthorized operations.
5. Enforces business rules.
6. Coordinates the database operation.

The Application Service is responsible for ensuring that authorization cannot be bypassed by invoking an operation through a different interface.

### 10.4 Authorization Flow: Dashboard

```mermaid
flowchart TD
    A[HTTP Request] --> B[Authentication Middleware]
    B --> C[Trusted authContext]
    C --> D[Authorization Middleware]
    D --> E[Controller]
    E --> F[Application Service]
    F --> G[Retrieve required resource attributes]
    G --> H[Authorization Policy]
    H --> I{Authorized?}
    I -->|No| J[Reject operation]
    I -->|Yes| K[Validate business rules]
    K --> L[Database Access Layer]
    L --> M[PostgreSQL]
```

### 10.5 Authorization Flow: AI Tool

```mermaid
flowchart TD
    A[Authenticated AI Request] --> B[AI Orchestration]
    B --> C[Tool Factory]
    C --> D[Role-appropriate Tool Instances]
    D --> E[LLM invokes tool]
    E --> F[Tool validates arguments]
    F --> G[Application Service]
    G --> H[Retrieve required resource attributes]
    H --> I[Authorization Policy]
    I --> J{Authorized?}
    J -->|No| K[Reject operation]
    J -->|Yes| L[Validate business rules]
    L --> M[Database Access Layer]
    M --> N[PostgreSQL]
```

AI tools do not pass through Express Authorization Middleware.

They rely on the same Application Service authorization enforcement used by dashboard operations.

## 11. Application Service Responsibilities

Application Services enforce both authorization and business rules.

These responsibilities must remain separate conceptually.

| Responsibility | Description |
|---|---|
| Authorization | Determines whether the authenticated actor can perform the requested operation. |
| Business validation | Determines whether the operation is valid under the ticket lifecycle and product rules. |
| Transaction coordination | Ensures related database changes are performed consistently. |
| Data access coordination | Uses the Database Access Layer for persistence. |

For example, an Employee may be authorized to mark an Open ticket as Finished through the dashboard.

However, the operation must still fail if the ticket is already `Cancellation_Requested`.

Authorization does not automatically make an otherwise invalid business operation valid.

## 12. PostgreSQL Row-Level Security

PostgreSQL RLS provides an additional enforcement layer.

Application-level authorization remains authoritative for deciding whether an operation is permitted.

RLS ensures that database queries are also constrained by the trusted transaction identity and configured database policies.

### 12.1 General Requirements

Applicable tables must:

- Enable Row-Level Security.
- Use `FORCE ROW LEVEL SECURITY`.
- Have policies appropriate to the application's access requirements.

The application database role must not have superuser or `BYPASSRLS` privileges.

### 12.2 Transaction Identity

The Database Access Layer establishes the trusted identity context inside the current database transaction.

Conceptually:

```sql
BEGIN;

SET LOCAL app.current_user_id = 'trusted-user-id';
SET LOCAL app.current_user_role = 'Customer';

-- Execute application queries.

COMMIT;
```

Identity values must originate from the server-established `authContext`.

They must never originate from frontend or LLM input.

The identity context must not leak between transactions or pooled connections.

### 12.3 Customer Data Scope

Customer database access must be constrained to the authenticated customer's own resources.

For example:

- Customer order queries are scoped to the authenticated user.
- Customer ticket queries are scoped to the authenticated user.
- Customer ticket creation associates the new record with the authenticated user.

Customer-supplied identifiers must never override the transaction's trusted identity.

### 12.4 Employee and Admin Data Scope

Employee and Admin operations may access orders and tickets belonging to any customer where permitted by the Application Service and Authorization Policy.

RLS policies must support these explicitly authorized cross-customer operations.

They must not grant unrestricted access to unrelated account or authentication data.

### 12.5 RLS Is Not a Replacement for Authorization

RLS does not replace:

- Application Service authorization.
- Resource ownership checks.
- Ticket lifecycle validation.
- Interface-specific restrictions.
- Admin-only review restrictions.

All of these must be enforced before the corresponding business operation is performed.

## 13. Authorization Errors

Authorization failures must produce controlled responses.

| Situation | Expected behavior |
|---|---|
| Missing authentication | Reject with `401 Unauthorized` |
| Invalid authentication | Reject with `401 Unauthorized` |
| Insufficient role permissions | Reject with `403 Forbidden` |
| Customer accesses another customer's resource | Return a non-disclosing resource error |
| Invalid ticket status transition | Reject as a business-rule conflict |
| Unauthorized Admin review operation | Reject with `403 Forbidden` |
| Missing required operation parameters | Reject with `400 Bad Request` |

### 13.1 Customer Resource Non-Disclosure

Customer-facing operations must not reveal whether another customer's resource exists.

For example, if a Customer requests a ticket belonging to another user, the response must not distinguish that situation from a nonexistent ticket.

The same principle applies to order retrieval and cancellation requests.

### 13.2 AI Error Handling

AI tool failures must return controlled results.

The tool must not expose:

- Raw SQL errors.
- Stack traces.
- Database implementation details.
- Sensitive account information.
- Internal authorization configuration.

AI Orchestration receives the structured tool result and decides how to communicate the outcome to the user.

The LLM must not be allowed to claim an operation succeeded without a successful backend result.

## 14. Permission Enforcement Requirements

The following requirements must be satisfied during implementation.

1. Every protected operation receives a trusted `authContext`.
2. Every protected Application Service operation performs an authoritative authorization check.
3. The Authorization Policy is shared between middleware and Application Services.
4. The Central Tool Registry controls AI tool provisioning but is not an authorization authority.
5. Dashboard and AI operations use the same Application Service business logic.
6. Interface-specific restrictions are enforced by the backend.
7. Customer resource access is restricted to the authenticated customer.
8. Employee and Admin cross-customer ticket and order retrieval is explicitly supported.
9. Customers cannot access dashboard endpoints.
10. Employees cannot access the Admin review interface.
11. Only Admins can approve or reject ticket cancellation and completion requests.
12. Only Admins can permanently delete tickets.
13. No AI tool can directly change ticket status, approve requests, or delete tickets.
14. Invalid ticket transitions are rejected regardless of interface.
15. PostgreSQL RLS provides additional data-access enforcement.
16. Authorization failures must fail closed.

## 15. Explicit Non-Responsibilities

The Authorization Policy and authorization modules must not:

- Authenticate credentials.
- Create or revoke sessions.
- Establish user identity.
- Modify account security status.
- Implement ticket business logic.
- Execute database operations.
- Implement AI tool construction.
- Decide which tools are registered in the Central Tool Registry.
- Replace Application Service validation.
- Depend on frontend permission checks for security.

## 16. Deferred Implementation Details

The following details will be finalized during implementation:

- Exact TypeScript permission types and interfaces.
- Exact Authorization Policy function signatures.
- Complete PostgreSQL RLS policy definitions.
- Exact structured authorization error format.
- Dashboard endpoint-level authorization configuration.
- Exact Application Service method signatures.
- Detailed test fixtures and authorization test cases.

These details do not change the architectural decisions established in this document.

## 17. Architectural Invariants

The following rules must remain true throughout implementation:

1. Authentication and authorization remain separate responsibilities.
2. The authenticated user's role is obtained exclusively from trusted server-side records.
3. Customers can only access their own orders and tickets.
4. Employees and Admins can retrieve orders and tickets across customers through permitted interfaces.
5. Employees and Admins share the general ticket dashboard.
6. Only Admins can access the ticket-review interface.
7. AI permissions are more restricted than dashboard permissions.
8. AI cannot approve, reject, directly update ticket statuses, or delete tickets.
9. Application Services are the final application-level authorization enforcement point.
10. The shared Authorization Policy is the source of authorization rules.
11. The Central Tool Registry does not replace execution-level authorization.
12. Business rules and authorization rules remain distinct.
13. Ticket deletion is permanent and occurs only after Admin approval.
14. PostgreSQL RLS provides an additional enforcement layer.
15. All authorization decisions fail closed.

