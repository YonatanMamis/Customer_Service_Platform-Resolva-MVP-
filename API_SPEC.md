

# API Specification

## 1. Purpose

This document defines the REST API contract for the Resolva MVP.

It establishes:

- Available HTTP endpoints.
- Authentication requirements.
- Request and response structures.
- Input validation requirements.
- Authorization requirements.
- Ticket-management operations.
- AI conversation operations.
- Error-handling conventions.
- Backend integration responsibilities.

The API is implemented using Express and acts as the communication boundary between the React frontend and backend application components.

The API does not implement business logic or access PostgreSQL directly.

Controllers delegate operations to the appropriate Application Services, Authentication Services, or AI Orchestration components.

## 2. API Design Principles

The API follows these principles:

1. **REST-oriented endpoints:** HTTP methods and resource paths represent the requested operation.
2. **Server-side authentication:** Authenticated identity is established through the server-side session cookie.
3. **No client-supplied trusted identity:** The frontend cannot determine or override the authenticated user ID or role.
4. **Backend authorization:** Every protected operation is authorized by the backend.
5. **Shared Application Services:** Dashboard and AI operations use the same underlying business logic.
6. **Input validation:** All incoming data is validated before reaching Application Services.
7. **Consistent errors:** API errors follow a standardized response structure.
8. **Non-streaming AI responses:** AI interactions return a completed response after processing.
9. **Secure defaults:** Sensitive information and internal implementation details are never exposed through API responses.

## 3. General API Configuration

### 3.1 Base Path

All application API endpoints use:

`/api`

Examples:

- `/api/auth/login`
- `/api/dashboard/tickets`
- `/api/ai/interactions`

### 3.2 Content Type

JSON is the default request and response format.

Requests containing JSON must use:

`Content-Type: application/json`

Responses containing JSON use:

`Content-Type: application/json`

### 3.3 HTTPS

All production API communication must use HTTPS.

The backend must enforce secure transport and configure appropriate HTTP security headers.

### 3.4 Authentication

Authenticated endpoints require a valid server-side session.

The browser automatically sends the session cookie.

The API must never accept a user ID, role, or session identifier in the request body as a substitute for authentication.

### 3.5 CSRF Protection

State-changing browser requests must include the CSRF token in the configured request header.

The API validates the token before processing protected state-changing operations.

The session cookie remains the authentication credential. The CSRF token is an additional request-integrity protection.

### 3.6 API Versioning

The MVP uses an unversioned `/api` prefix.

Formal API versioning is deferred until backward compatibility or independently deployed API consumers become necessary.

## 4. Standard Response Conventions

### 4.1 Successful Responses

Successful operations return a JSON object containing the relevant data.

Example:

```json
{
  "data": {
    "id": "ticket-123",
    "status": "Open"
  }
}
```

Responses must not include unnecessary internal database fields.

### 4.2 Error Responses

All API errors use the following structure:

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "The request contains invalid information.",
    "details": []
  }
}
```

Fields:

| Field | Purpose |
|---|---|
| `error.code` | Stable machine-readable error identifier |
| `error.message` | Safe human-readable description |
| `error.details` | Optional validation or contextual information |

The backend may omit `details` when no additional information is appropriate.

Raw exceptions, SQL errors, stack traces, credentials, and internal implementation details must never be returned.

### 4.3 HTTP Status Codes

| Status | Meaning |
|---|---|
| `200 OK` | Request completed successfully |
| `201 Created` | Resource created successfully |
| `204 No Content` | Operation completed without a response body |
| `400 Bad Request` | Malformed request or invalid input |
| `401 Unauthorized` | Missing, invalid, expired, or revoked authentication |
| `403 Forbidden` | Authenticated user lacks permission |
| `404 Not Found` | Requested resource does not exist or must not be disclosed |
| `409 Conflict` | Business-rule conflict or incompatible resource state |
| `415 Unsupported Media Type` | Unsupported request content type |
| `422 Unprocessable Content` | Well-formed request that fails semantic validation |
| `429 Too Many Requests` | Rate limit exceeded |
| `500 Internal Server Error` | Unexpected internal failure |
| `503 Service Unavailable` | Required backend dependency temporarily unavailable |

The backend should use `404` for customer-facing resource access failures where revealing resource existence would disclose another customer's information.

### 4.4 Pagination

List endpoints use offset-based pagination for the MVP.

Query parameters:

| Parameter | Type | Default | Maximum |
|---|---|---:|---:|
| `limit` | Integer | 20 | 100 |
| `offset` | Integer | 0 | — |

Example:

`GET /api/dashboard/tickets?limit=20&offset=0`

Paginated responses use:

```json
{
  "data": [],
  "pagination": {
    "limit": 20,
    "offset": 0,
    "total": 125
  }
}
```

The backend must validate pagination values and apply reasonable database query limits.

## 5. Authentication Endpoints

Authentication endpoints are responsible for login, logout, session inspection, and account unlocking.

Registration and role assignment are outside the MVP.

### 5.1 Login

`POST /api/auth/login`

Authentication required: No.

Purpose:

Authenticate an existing account and create a new server-side session.

Request:

```json
{
  "email": "customer@example.com",
  "password": "example-password"
}
```

Successful response:

`200 OK`

```json
{
  "data": {
    "authenticated": true,
    "role": "Customer"
  }
}
```

The backend also sets the secure session cookie.

The returned role is presentation metadata for frontend interface selection. It is not a trusted authorization credential. The backend independently retrieves the role from server-side records on every authenticated request.

Possible errors:

- `400 INVALID_REQUEST`
- `401 INVALID_CREDENTIALS`
- `403 ACCOUNT_TEMPORARILY_LOCKED`
- `429 RATE_LIMIT_EXCEEDED`
- `500 INTERNAL_ERROR`

Invalid email/password combinations must produce a generic error that does not reveal whether an account exists.

### 5.2 Logout

`POST /api/auth/logout`

Authentication required: Yes, when a valid session exists.

Purpose:

Revoke the current session and clear the browser's session cookie.

Request:

No request body required.

Successful response:

`204 No Content`

The backend:

1. Revokes the current server-side session.
2. Clears the session cookie.
3. Returns a successful logout response.

The endpoint must also clear the browser cookie if the session has already expired or been revoked.

Logout does not revoke other sessions belonging to the account.

### 5.3 Current Session

`GET /api/auth/session`

Authentication required: Yes.

Purpose:

Determine whether the browser currently has an authenticated session and retrieve the minimal information required to initialize the frontend.

Successful response:

`200 OK`

```json
{
  "data": {
    "authenticated": true,
    "role": "Employee"
  }
}
```

The endpoint must not expose:

- Raw session identifiers.
- Session-token hashes.
- Password information.
- Internal account security metadata.
- Other users' information.

If the session is invalid, the endpoint returns `401 Unauthorized`.

### 5.4 Request Account Unlock Verification

`POST /api/auth/unlock/request`

Authentication required: No.

Purpose:

Request an email verification link for an account that has been temporarily locked.

Request:

```json
{
  "email": "customer@example.com"
}
```

Successful response:

`200 OK`

```json
{
  "data": {
    "message": "If the account is eligible, verification instructions will be sent."
  }
}
```

The response must not disclose whether the account exists or whether it is currently locked.

The Authentication Service generates and stores the verification token.

The Email Service sends the verification message through Resend.

### 5.5 Verify Account Unlock

`POST /api/auth/unlock/verify`

Authentication required: No.

Purpose:

Validate an account-unlock verification token and restore the account's active status.

Request:

```json
{
  "token": "verification-token"
}
```

Successful response:

`200 OK`

```json
{
  "data": {
    "verified": true,
    "message": "Account verification successful. Please log in again."
  }
}
```

The backend:

1. Validates the token.
2. Verifies its expiration and unused state.
3. Consumes the token.
4. Changes the account security status to `active`.
5. Commits the operation transactionally.

The endpoint does not create an authenticated session.

Possible errors:

- `400 INVALID_REQUEST`
- `422 INVALID_OR_EXPIRED_TOKEN`
- `500 INTERNAL_ERROR`

## 6. AI Conversation Endpoints

AI interactions are handled through AI Orchestration.

The API does not directly execute tools or communicate with the LLM.

Authentication is required for all AI conversation endpoints.

The authenticated user's role determines which AI interface and tool capabilities are available.

### 6.1 Retrieve Active Conversation

`GET /api/ai/conversations/active`

Authentication required: Yes.

Purpose:

Retrieve the authenticated user's active conversation and its persisted transcript.

Successful response:

`200 OK`

```json
{
  "data": {
    "conversationId": "conversation-123",
    "status": "active",
    "messages": [
      {
        "id": "message-1",
        "role": "user",
        "content": "Where is my order?",
        "createdAt": "2026-12-26T10:00:00Z"
      },
      {
        "id": "message-2",
        "role": "assistant",
        "content": "I can help you check your order.",
        "createdAt": "2026-12-26T10:00:03Z"
      }
    ]
  }
}
```

If no active conversation exists:

`200 OK`

```json
{
  "data": {
    "conversationId": null,
    "status": "none",
    "messages": []
  }
}
```

The Conversation Service retrieves conversations using the authenticated user's ID.

The frontend cannot retrieve another user's conversation by supplying a conversation ID.

Internal tool arguments and results must not be exposed as trusted application data in the customer-facing transcript.

The frontend may receive sanitized assistant and user messages, together with appropriate interaction status information.

### 6.2 Submit AI Interaction

`POST /api/ai/interactions`

Authentication required: Yes.

Purpose:

Submit a new user message to the AI agent and receive the completed assistant response.

Request:

```json
{
  "conversationId": "conversation-123",
  "message": "Where is my order?"
}
```

`conversationId` is optional.

When omitted, AI Orchestration requests the Conversation Service to create or retrieve the authenticated user's active conversation.

When provided, the Conversation Service verifies:

- The conversation exists.
- The conversation belongs to the authenticated user.
- The conversation is active.
- The conversation is eligible to accept another interaction.

Successful response:

`200 OK`

```json
{
  "data": {
    "conversationId": "conversation-123",
    "message": {
      "id": "message-3",
      "role": "assistant",
      "content": "Your order is currently being processed.",
      "createdAt": "2026-12-26T10:01:00Z"
    },
    "outcome": "completed"
  }
}
```

Possible outcomes:

| Outcome | Meaning |
|---|---|
| `completed` | Interaction completed successfully |
| `needs_user_input` | Additional information is required |
| `failed` | Interaction could not be completed |

The backend must not report a consequential business operation as successful unless the relevant Application Service confirms success.

Possible errors:

- `400 INVALID_REQUEST`
- `401 UNAUTHORIZED`
- `403 ACCOUNT_TEMPORARILY_LOCKED`
- `404 CONVERSATION_NOT_FOUND`
- `409 CONVERSATION_CLOSED`
- `409 INTERACTION_IN_PROGRESS`
- `429 RATE_LIMIT_EXCEEDED`
- `503 AI_SERVICE_UNAVAILABLE`
- `500 INTERNAL_ERROR`

The endpoint is non-streaming.

The backend returns only after AI Orchestration has completed processing and persisted the final assistant response.

### 6.3 Conversation Ownership and Concurrency

The Conversation Service is responsible for:

- Creating conversations.
- Retrieving conversations.
- Verifying ownership.
- Maintaining one active conversation per authenticated user.
- Persisting messages and interaction records.
- Enforcing conversation limits.
- Preventing concurrent interactions within the same conversation.

The API must not implement conversation ownership checks independently.

A conversation belonging to another user must never be accessible through an API request.

If an interaction is already being processed for a conversation, a second interaction must be rejected with `409 INTERACTION_IN_PROGRESS`.

The backend must not start duplicate tool execution as a consequence of an HTTP retry.

### 6.4 Conversation Closure

Conversations can close when configured limits are reached.

Examples:

- Maximum conversation age.
- Maximum persisted message count.
- Maximum context/token usage.

A closed conversation cannot accept new interactions.

The frontend must retrieve the active conversation again and allow a new conversation to be started.

A new conversation must not inherit the previous conversation's message history.

## 7. Dashboard Ticket Endpoints

All dashboard ticket endpoints require authentication.

Customers cannot access dashboard ticket endpoints.

Employees and Admins can access the general ticket dashboard.

Admin review operations require the Admin role.

### 7.1 Retrieve Ticket List

`GET /api/dashboard/tickets`

Authentication required: Employee or Admin.

Purpose:

Retrieve the ticket list for the general dashboard.

Query parameters:

| Parameter | Type | Description |
|---|---|---|
| `createdAtFrom` | ISO 8601 timestamp | Optional lower creation-time bound |
| `createdAtTo` | ISO 8601 timestamp | Optional upper creation-time bound |
| `limit` | Integer | Maximum results |
| `offset` | Integer | Pagination offset |

The MVP supports filtering by `created_at` only.

No additional filtering or sorting features are required.

Successful response:

`200 OK`

```json
{
  "data": [
    {
      "id": "ticket-123",
      "userId": "customer-456",
      "orderId": "order-789",
      "complaintType": "Delivery",
      "description": "My order has not arrived.",
      "cancellationReason": null,
      "handlingEmployee": null,
      "status": "Open",
      "createdAt": "2026-12-26T10:00:00Z"
    }
  ],
  "pagination": {
    "limit": 20,
    "offset": 0,
    "total": 1
  }
}
```

The endpoint returns all tickets available to the Employee or Admin dashboard.

It must not expose authentication credentials, session information, or unrelated private account data.

### 7.2 Retrieve Ticket Details

`GET /api/dashboard/tickets/:ticketId`

Authentication required: Employee or Admin.

Purpose:

Retrieve the details of a specific ticket.

Successful response:

`200 OK`

```json
{
  "data": {
    "id": "ticket-123",
    "userId": "customer-456",
    "orderId": "order-789",
    "complaintType": "Delivery",
    "description": "My order has not arrived.",
    "cancellationReason": null,
    "handlingEmployee": null,
    "status": "Open",
    "createdAt": "2026-12-26T10:00:00Z"
  }
}
```

The backend must verify that the authenticated role is Employee or Admin.

### 7.3 Create Ticket

`POST /api/dashboard/tickets`

Authentication required: Employee or Admin.

Purpose:

Create a ticket on behalf of a customer through the dashboard.

Request:

```json
{
  "userId": "customer-456",
  "orderId": "order-789",
  "complaint": "My order has not arrived.",
  "complaintType": "Delivery"
}
```

`orderId` is optional when the ticket is not associated with an order.

The backend must:

1. Validate the supplied customer ID.
2. Verify that the customer exists and is eligible for ticket creation.
3. Verify that the order belongs to the specified customer if an order ID is supplied.
4. Validate the complaint type against the active complaint-type list.
5. Preserve the original complaint.
6. Apply duplicate-prevention rules.
7. Create the ticket with status `Open`.

Successful response:

`201 Created`

```json
{
  "data": {
    "id": "ticket-123",
    "userId": "customer-456",
    "orderId": "order-789",
    "complaintType": "Delivery",
    "description": "My order has not arrived.",
    "status": "Open",
    "createdAt": "2026-12-26T10:00:00Z"
  }
}
```

The employee's authenticated identity must not be confused with the customer associated with the ticket.

The employee identity comes from `authContext`; the customer ID is an operation parameter validated by the Application Service.

### 7.4 Mark Ticket as Finished

`POST /api/dashboard/tickets/:ticketId/finish`

Authentication required: Employee or Admin.

Purpose:

Mark an Open ticket as Finished through the dashboard.

Request:

```json
{
  "reason": "The issue has been resolved."
}
```

The reason is required.

The Application Service must:

1. Retrieve the ticket.
2. Verify that it is currently `Open`.
3. Verify that the authenticated role is Employee or Admin.
4. Store the reason in the ticket's `description`.
5. Change the status to `Finished`.
6. Persist the operation.

Successful response:

`200 OK`

```json
{
  "data": {
    "id": "ticket-123",
    "status": "Finished"
  }
}
```

This endpoint is not available through AI.

### 7.5 Request Ticket Cancellation

`POST /api/dashboard/tickets/:ticketId/cancellation-requests`

Authentication required: Employee or Admin.

Purpose:

Request cancellation of an Open ticket through the dashboard.

Request:

```json
{
  "reason": "The customer no longer requires assistance."
}
```

The reason is required.

The Application Service must:

1. Retrieve the ticket.
2. Verify that it is currently `Open`.
3. Verify the authenticated role.
4. Store the cancellation reason.
5. Change the status to `Cancellation_Requested`.
6. Persist the operation.

Successful response:

`200 OK`

```json
{
  "data": {
    "id": "ticket-123",
    "status": "Cancellation_Requested"
  }
}
```

The operation does not delete the ticket.

Admin approval is required for permanent deletion.

## 8. Admin Review Endpoints

These endpoints are restricted to Admins.

They operate on tickets awaiting review.

### 8.1 Retrieve Tickets Awaiting Review

`GET /api/admin/ticket-reviews`

Authentication required: Admin.

Purpose:

Retrieve tickets awaiting cancellation or completion review.

Query parameters:

| Parameter | Type | Description |
|---|---|---|
| `status` | Enum | `Cancellation_Requested` or `Finished` |
| `limit` | Integer | Maximum results |
| `offset` | Integer | Pagination offset |

If `status` is omitted, both review categories are returned.

Successful response:

`200 OK`

```json
{
  "data": [
    {
      "id": "ticket-123",
      "userId": "customer-456",
      "orderId": "order-789",
      "complaintType": "Delivery",
      "description": "My order has not arrived.",
      "cancellationReason": "The customer no longer requires assistance.",
      "status": "Cancellation_Requested",
      "createdAt": "2026-12-26T10:00:00Z"
    }
  ],
  "pagination": {
    "limit": 20,
    "offset": 0,
    "total": 1
  }
}
```

Only tickets in the two reviewable statuses may appear.

### 8.2 Retrieve Review Details

`GET /api/admin/ticket-reviews/:ticketId`

Authentication required: Admin.

Purpose:

Retrieve a ticket's details for review.

The Application Service must verify that the ticket is currently in either `Cancellation_Requested` or `Finished`.

Successful response:

`200 OK`

```json
{
  "data": {
    "id": "ticket-123",
    "userId": "customer-456",
    "orderId": "order-789",
    "complaintType": "Delivery",
    "description": "My order has not arrived.",
    "cancellationReason": "The customer no longer requires assistance.",
    "status": "Cancellation_Requested",
    "createdAt": "2026-12-26T10:00:00Z"
  }
}
```

### 8.3 Approve Cancellation

`POST /api/admin/ticket-reviews/:ticketId/approve-cancellation`

Authentication required: Admin.

Purpose:

Approve a ticket's cancellation request.

Request:

No request body required.

The Application Service must:

1. Retrieve the ticket.
2. Verify that its status is `Cancellation_Requested`.
3. Verify the authenticated role is Admin.
4. Permanently delete the ticket.
5. Commit the deletion transactionally.

Successful response:

`204 No Content`

The endpoint does not change the ticket to another persistent status.

Approval results in permanent deletion.

### 8.4 Reject Cancellation

`POST /api/admin/ticket-reviews/:ticketId/reject-cancellation`

Authentication required: Admin.

Purpose:

Reject a ticket's cancellation request.

Request:

```json
{
  "reason": "The cancellation request cannot be approved."
}
```

The reason is required.

The Application Service must:

1. Retrieve the ticket.
2. Verify that its status is `Cancellation_Requested`.
3. Verify the authenticated role is Admin.
4. Store the rejection reason in `description`.
5. Change the status to `Open`.
6. Persist the operation.

Successful response:

`200 OK`

```json
{
  "data": {
    "id": "ticket-123",
    "status": "Open"
  }
}
```

The business team contacts the customer through phone or email.

The MVP does not automatically notify the customer.

### 8.5 Approve Completion

`POST /api/admin/ticket-reviews/:ticketId/approve-completion`

Authentication required: Admin.

Purpose:

Approve a ticket's completion.

The Application Service must:

1. Retrieve the ticket.
2. Verify that its status is `Finished`.
3. Verify the authenticated role is Admin.
4. Permanently delete the ticket.
5. Commit the deletion transactionally.

Successful response:

`204 No Content`

### 8.6 Reject Completion

`POST /api/admin/ticket-reviews/:ticketId/reject-completion`

Authentication required: Admin.

Purpose:

Reject a ticket's completion.

Request:

```json
{
  "reason": "The issue has not been fully resolved."
}
```

The reason is required.

The Application Service must:

1. Retrieve the ticket.
2. Verify that its status is `Finished`.
3. Verify the authenticated role is Admin.
4. Store the rejection reason in `description`.
5. Change the status to `Open`.
6. Persist the operation.

Successful response:

`200 OK`

```json
{
  "data": {
    "id": "ticket-123",
    "status": "Open"
  }
}
```

The ticket remains in the database.

## 9. AI Tool Operations and API Separation

AI tools are not exposed as individual public REST endpoints.

The frontend sends a message to AI Orchestration through:

`POST /api/ai/interactions`

AI Orchestration invokes the Tool Factory, which constructs role-appropriate tools.

Those tools call Application Services directly through backend dependency injection.

The architecture is:

```text
React Frontend
      |
      v
POST /api/ai/interactions
      |
      v
Express Controller
      |
      v
AI Orchestration
      |
      v
Tool Factory
      |
      v
Request-Scoped AI Tools
      |
      v
Application Services
      |
      v
Authorization Policy
      |
      v
Database Access Layer
      |
      v
PostgreSQL
```

AI tools do not make HTTP requests to the application's own REST endpoints.

This prevents unnecessary internal HTTP calls and preserves the shared Application Service boundary.

The following operations are available through AI tools:

| Operation | Customer | Employee | Admin |
|---|:---:|:---:|:---:|
| Retrieve own orders | Yes | — | — |
| Retrieve own tickets | Yes | — | — |
| Retrieve customer orders | — | Yes | Yes |
| Retrieve customer tickets | — | Yes | Yes |
| Create ticket | Yes | Yes | Yes |
| Request cancellation | Yes | Yes | Yes |
| Update ticket status | No | No | No |
| Approve/reject review | No | No | No |
| Delete ticket | No | No | No |

The AI tools use the same Application Services as their equivalent dashboard operations.

The API does not expose a generic ticket status-update endpoint.

## 10. Validation Requirements

All request bodies and query parameters must be validated on the backend.

Validation must occur before the corresponding Application Service is invoked.

### 10.1 General Validation

The backend must validate:

- Required fields.
- Data types.
- String lengths.
- Identifier formats.
- Allowed enum values.
- Timestamp formats.
- Pagination parameters.
- Unexpected or unsupported fields.

Unknown fields should be rejected for state-changing requests unless explicitly allowed.

### 10.2 Ticket Validation

Ticket-related operations must validate:

- Ticket identifiers.
- Customer identifiers where required.
- Order identifiers where supplied.
- Complaint content.
- Complaint type.
- Cancellation reasons.
- Completion reasons.
- Admin rejection reasons.
- Current ticket status.

### 10.3 Business Validation

Syntactically valid input does not guarantee a valid business operation.

Application Services remain responsible for verifying:

- Resource ownership.
- Ticket status.
- Complaint-type activity.
- Order/customer relationships.
- Duplicate-ticket restrictions.
- Operation-specific role permissions.

## 11. Transaction and Consistency Requirements

The API itself does not manage database transactions.

Application Services own the business-operation transaction boundary and use the Database Access Layer to execute database operations.

Important transactional requirements include:

| Operation | Required consistency |
|---|---|
| Create ticket | Ticket creation and associated validation must be handled consistently |
| Request cancellation | Reason and status change must be committed together |
| Mark as Finished | Reason and status change must be committed together |
| Reject cancellation | Rejection reason and status reset must be committed together |
| Reject completion | Rejection reason and status reset must be committed together |
| Approve cancellation | Ticket deletion must commit atomically |
| Approve completion | Ticket deletion must commit atomically |
| Lock account | Account lock and global session revocation must commit atomically |
| Unlock account | Token consumption and account activation must commit atomically |

Operations must not return successful responses before their required database transaction has committed.

### 11.1 Concurrent Ticket Changes

The Application Service must verify the ticket's current status as part of the operation.

For the MVP, concurrent updates to the same ticket are not supported as a separate feature.

However, operations must not knowingly execute against a stale ticket status.

A ticket whose status no longer permits the requested operation must produce a business-rule conflict.

## 12. Idempotency and Retry Behavior

The MVP does not implement a general-purpose idempotency-key system.

However, operations must be designed to avoid duplicate execution where possible.

Examples:

- A second cancellation request must fail if the ticket is already `Cancellation_Requested`.
- A second completion request must fail if the ticket is no longer `Open`.
- A second approval request must fail if the ticket has already been deleted.
- A consumed verification token cannot be used again.

AI interactions require additional protection.

The Conversation Service must ensure that retrying an HTTP request does not result in duplicate tool execution.

Once tool execution begins, AI Orchestration must not blindly retry the entire interaction.

The frontend must not automatically resubmit a consequential operation after an ambiguous network failure without first determining the previous interaction's outcome.

## 13. Error Codes

The API uses stable error codes to help the frontend distinguish failure categories.

Suggested codes:

| Error code | Meaning |
|---|---|
| `INVALID_REQUEST` | Request structure is invalid |
| `VALIDATION_FAILED` | One or more fields failed validation |
| `INVALID_CREDENTIALS` | Login credentials are invalid |
| `UNAUTHORIZED` | No valid authenticated session |
| `FORBIDDEN` | User lacks required permissions |
| `ACCOUNT_TEMPORARILY_LOCKED` | Account requires verification |
| `RESOURCE_NOT_FOUND` | Resource unavailable or nonexistent |
| `RESOURCE_CONFLICT` | Resource is in an incompatible state |
| `INVALID_TICKET_STATUS` | Requested ticket operation is invalid for its current status |
| `DUPLICATE_TICKET` | Ticket creation violates duplicate-prevention rules |
| `INVALID_ORDER_OWNERSHIP` | Specified order does not belong to the specified customer |
| `INVALID_COMPLAINT_TYPE` | Complaint type is not active or supported |
| `CONVERSATION_CLOSED` | Conversation cannot accept further messages |
| `INTERACTION_IN_PROGRESS` | Another interaction is already running |
| `AI_SERVICE_UNAVAILABLE` | AI provider or required AI service is unavailable |
| `EMAIL_DELIVERY_FAILED` | Verification email could not be delivered |
| `RATE_LIMIT_EXCEEDED` | Request rate limit reached |
| `INTERNAL_ERROR` | Unexpected internal failure |

The backend may map multiple internal error conditions to the same public error code where necessary to prevent information disclosure.

## 14. Endpoint Summary

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/auth/login` | Public |
| POST | `/api/auth/logout` | Authenticated |
| GET | `/api/auth/session` | Authenticated |
| POST | `/api/auth/unlock/request` | Public |
| POST | `/api/auth/unlock/verify` | Public |
| GET | `/api/ai/conversations/active` | Authenticated |
| POST | `/api/ai/interactions` | Authenticated |
| GET | `/api/dashboard/tickets` | Employee, Admin |
| GET | `/api/dashboard/tickets/:ticketId` | Employee, Admin |
| POST | `/api/dashboard/tickets` | Employee, Admin |
| POST | `/api/dashboard/tickets/:ticketId/finish` | Employee, Admin |
| POST | `/api/dashboard/tickets/:ticketId/cancellation-requests` | Employee, Admin |
| GET | `/api/admin/ticket-reviews` | Admin |
| GET | `/api/admin/ticket-reviews/:ticketId` | Admin |
| POST | `/api/admin/ticket-reviews/:ticketId/approve-cancellation` | Admin |
| POST | `/api/admin/ticket-reviews/:ticketId/reject-cancellation` | Admin |
| POST | `/api/admin/ticket-reviews/:ticketId/approve-completion` | Admin |
| POST | `/api/admin/ticket-reviews/:ticketId/reject-completion` | Admin |

## 15. Explicitly Excluded Endpoints

The MVP does not implement:

- Public registration.
- User role modification.
- Customer dashboard endpoints.
- Customer manual ticket creation.
- Customer manual ticket editing.
- Customer manual ticket cancellation.
- Customer ticket deletion.
- Generic ticket status modification.
- AI ticket approval endpoints.
- AI ticket deletion endpoints.
- Order creation, editing, or deletion.
- Product management.
- Cart and checkout.
- Purchase processing.
- Ticket history retrieval.
- Ticket activity-log endpoints.
- Customer notification management.
- External business integrations.

## 16. Backend Module Responsibilities

The Express API should follow this responsibility structure:

| Component | Responsibility |
|---|---|
| Routes | Define HTTP methods, paths, and middleware |
| Authentication Middleware | Validate sessions and establish `authContext` |
| Authorization Middleware | Perform coarse endpoint-level permission checks |
| Validation Middleware | Validate request parameters and bodies |
| Controllers | Coordinate requests and translate results into HTTP responses |
| Authentication Service | Handle login, logout, and account verification |
| AI Orchestration | Coordinate LLM interactions and tool execution |
| Application Services | Enforce authorization and business rules |
| Conversation Service | Manage conversation ownership, persistence, and lifecycle |
| Tool Factory | Construct request-scoped AI tools |
| Database Access Layer | Perform database operations and transaction handling |

Controllers must not:

- Query PostgreSQL directly.
- Implement ticket lifecycle rules.
- Implement resource authorization.
- Construct AI tools.
- Manage conversation persistence directly.
- Implement authentication logic.

## 17. Deferred Implementation Details

The following details will be finalized during implementation:

- Exact Express route and controller filenames.
- Exact TypeScript request and response interfaces.
- Exact validation library and schemas.
- Exact database field-to-response mapping.
- Pagination implementation details.
- Exact rate-limiting thresholds.
- CSRF token endpoint and implementation.
- Frontend error-message mapping.
- AI interaction timeout configuration.
- Detailed API integration tests.

These details do not change the architectural decisions established in this document.

## 18. Architectural Invariants

The following rules must remain true throughout implementation:

1. The API is the only HTTP interface between React and the backend.
2. All authenticated identity is established by Authentication Middleware.
3. The frontend cannot supply trusted identity or role information.
4. Controllers do not implement business logic or access PostgreSQL directly.
5. Dashboard and AI tools share Application Services.
6. Application Services enforce authoritative authorization.
7. The Authorization Policy remains the source of authorization rules.
8. Customers cannot access dashboard endpoints.
9. Employees and Admins share the general ticket-management dashboard.
10. Only Admins can access review endpoints.
11. AI cannot directly update ticket statuses, approve/reject requests, or delete tickets.
12. Ticket status transitions are performed through explicit operations.
13. Ticket deletion occurs only after Admin approval.
14. AI interactions are non-streaming.
15. Conversation ownership and concurrency are enforced by the Conversation Service.
16. Database transactions are coordinated by Application Services and the Database Access Layer.
17. API errors never expose raw internal implementation details.
18. Operations must not report success before the required backend operation has committed.

