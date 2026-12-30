# Component 1 — React Frontend

## Responsibility

The React frontend provides the user-facing interfaces through which Customers, Employees, and Admins interact with the platform.

It is responsible for rendering role-appropriate interfaces, collecting user input, communicating with the Express API, and presenting the results returned by the backend.

The frontend acts exclusively as the presentation layer. It does not establish trusted identity, enforce application authorization, or independently implement business logic.

## Interfaces

The frontend provides the following interfaces:

- **Authentication and email-verification interface:** Allows users to authenticate and complete the required email-verification processes.
- **Customer AI chat interface:** Provides Customers with access to the AI-powered customer support functionality.
- **Employee ticket-management dashboard:** Provides Employees with the interface required to manage tickets.
- **Admin ticket-management dashboard:** Provides Admins with administrative ticket-management functionality.
- **Admin-only Canceled/Finished ticket-review interface:** Allows Admins to review tickets awaiting cancellation or completion decisions.

## Data Access

The frontend obtains application data exclusively through authorized backend API responses.

It may display information required by the authenticated user's permitted functionality, including:

- Ticket information.
- Order information.
- AI-generated responses.
- Operation results and status updates.

The frontend must display only the information returned by the backend for the requested operation. It must not independently retrieve application data or assume that information is accessible merely because it is available in the client.

## Responsibilities

The React frontend is responsible for:

- Rendering the appropriate user interfaces.
- Collecting and submitting user input.
- Communicating with the Express API.
- Maintaining the client-side representation of the user's authenticated session.
- Displaying backend responses, including AI responses and operation results.
- Handling frontend navigation based on authentication and authorization error responses.
- Providing the appropriate interfaces for each platform role.

## Restrictions

The React frontend must not:

- Connect directly to PostgreSQL or access the database.
- Access backend secrets, database credentials, or other sensitive backend configuration.
- Establish, modify, or independently determine trusted user identity.
- Make authoritative authorization decisions.
- Independently implement shared application business logic.
- Assume that frontend restrictions provide security enforcement.
- Supply trusted user IDs or roles to backend operations as a source of identity or authorization.

## Dependencies and Interfaces

**Dependencies:**
- Express API for application operations and data retrieval.
- Backend authentication mechanisms for maintaining the user's authenticated session.

**Communicates with:**
- Express API through HTTP requests and responses.
- Backend authentication endpoints for authentication and email verification.
- AI conversation endpoints for customer support interactions.
- Dashboard endpoints for Employee and Admin operations.

## Architectural Boundary

The React frontend answers:

**What should the user see, what input should they be able to provide, and how should the results of their interactions be presented?**

It does not determine who the user is, whether the user is authorized to perform an operation, or whether an operation is valid according to application business rules.

Those responsibilities belong to the backend.

---

# Component 2 — Express API

## Responsibility

The Express API serves as the HTTP entry point to the backend.

It receives requests from the React frontend, routes them to the appropriate backend functionality, coordinates the middleware pipeline, and returns responses to the frontend.

It acts as the backend's request-handling and coordination layer. It connects incoming HTTP requests to the appropriate backend components without independently implementing application business logic.

## Exposed Functionality

The Express API exposes the endpoints required for the platform's functionality, including:

- Authentication and session-related endpoints.
- AI conversation endpoints.
- Employee and Admin ticket-management endpoints.
- Admin-only Canceled/Finished ticket-review endpoints.
- Other required platform endpoints.

## Request Handling

Incoming requests are processed through the appropriate middleware pipeline.

Depending on the endpoint, this may include:

- Authentication Middleware.
- Authorization Middleware.
- Request parsing and input validation.
- Other required request-processing middleware.

After the required middleware has processed the request, the relevant controller coordinates the operation with the appropriate backend component.

Controllers are responsible for handling HTTP-specific concerns and delegating application operations to the appropriate components.

### Backend Component Routing

Controllers coordinate requests as follows:

- **Dashboard requests:** Invoke the appropriate Application Services.
- **AI conversation requests:** Invoke AI Orchestration.
- **Authentication requests:** Invoke the relevant authentication functionality.

Controllers must not independently implement the business operations performed by these components.

## Response Handling

Express returns the results of backend operations to the frontend using appropriate HTTP responses.

It is responsible for coordinating response handling and ensuring that errors from downstream components are translated into appropriate API error responses.

Responses must not expose internal implementation details, sensitive information, or data the requester is not authorized to access.

## Responsibilities

The Express API is responsible for:

- Receiving HTTP requests from the React frontend.
- Routing requests to the appropriate endpoints and controllers.
- Coordinating the required middleware pipeline.
- Delegating application operations to the appropriate backend components.
- Invoking Application Services for dashboard operations.
- Invoking AI Orchestration for AI conversation requests.
- Invoking authentication functionality for authentication-related requests.
- Returning appropriate HTTP responses and handling errors.

## Restrictions

The Express API and its controllers must not:

- Access PostgreSQL or the database access layer directly.
- Independently implement application business logic.
- Independently implement AI orchestration or AI tools.
- Trust frontend-supplied user IDs, roles, or authorization information.
- Bypass required authentication or authorization checks.
- Return unrestricted application data without the appropriate backend authorization.

## Dependencies and Interfaces

**Dependencies:**
- Authentication Middleware.
- Authorization Middleware.
- Application Services.
- AI Orchestration.
- Request parsing and validation middleware.
- Error-handling middleware.
- Relevant authentication functionality.

**Receives requests from:**
- React frontend.

**Delegates operations to:**
- Application Services for application operations.
- AI Orchestration for AI conversation requests.
- Authentication functionality for authentication-related requests.

**Returns:**
- HTTP responses containing operation results or appropriate error information.

## Architectural Boundary

The Express API answers:

**Where should this incoming HTTP request go, and how should its execution and response be coordinated?**

It does not determine application business rules, independently execute database operations, or implement AI agent behavior.

Those responsibilities belong to the appropriate backend components.

---

# Architectural Decision Record — Shared Application Service Layer

## Decision

All application operations, including data retrieval and data modification, must pass through the appropriate Application Service.

Express API controllers and AI tools must not independently implement application business logic or directly access the database.

Both the dashboard interfaces and AI tools must invoke the same Application Services when performing equivalent application operations.

## Rationale

Centralizing application operations within Application Services ensures that business behavior remains consistent regardless of whether an operation originates from a dashboard request or an AI agent tool.

This approach also provides a centralized location for application-level business rules, improves maintainability, and prevents duplicated business logic across different interfaces.

## Architectural Implications

- Express controllers delegate dashboard operations to Application Services.
- AI tools delegate application operations to the same Application Services.
- Application Services coordinate application operations and enforce relevant application-level business rules.
- Database interactions are handled through the Database Access Layer.
- Express Authorization Middleware performs coarse-grained endpoint access checks for HTTP requests. Application Services perform authoritative operation-level and resource-level authorization for every protected business operation, regardless of its entry point. Sharing business logic does not imply sharing permissions.

## Architectural Principle

**The AI tools and the dashboards must reuse the same application business logic.**

The entry point may differ, but the underlying application operation must remain consistent.

## Component 3 — Authentication and Session Management

## Component Organization

Authentication is implemented through three cooperating modules with distinct responsibilities:

- **Authentication Middleware:** validates the current request's authentication session and establishes its trusted identity context.
- **Authentication Service:** coordinates authentication workflows, including login, logout, verification-email requests, token verification, and account unlocking.
- **Session Service:** owns the lower-level lifecycle and persistence operations for server-side sessions.

Authentication Service is the only module responsible for coordinating complete authentication workflows. Session Service exposes session operations that Authentication Service and Authentication Middleware can use directly where appropriate.

### Proposed Module Structure

```text
backend/
├── authentication/
│   ├── authenticationMiddleware.ts
│   ├── authenticationService.ts
│   └── sessionService.ts
├── authorization/
│   ├── authorizationMiddleware.ts
│   └── authorizationPolicy.ts
└── email/
    └── emailService.ts
```

The modules may depend on shared database-access functionality, but must not bypass the Database Access Layer or the established PostgreSQL security architecture.

### Responsibility

The Authentication Middleware is responsible for establishing the identity of the requester and verifying that their authentication session is currently valid.

It acts as the backend's authentication boundary. It extracts the session ID provided by the browser and delegates validation of the corresponding server-side session and associated account security status to Session Service. It then establishes a trusted identity context for the current request based on the validated result.

The middleware must never trust identity information supplied by the frontend. The authenticated user's ID and role must originate exclusively from trusted server-side records.

### Authentication Flow

When a request reaches an endpoint that requires authentication, the Authentication Middleware performs the following steps:

1. **Extract the session ID:** Extract the session ID from the browser's session cookie.
2. **Delegate session validation:** Call `SessionService.validateSession()` with the presented session ID and the request's relevant session-security characteristics.
3. **Validate the session and account:** Session Service verifies that the server-side session exists, has not expired or been revoked, and is associated with an existing account whose `security_status` is `active`.
4. **Obtain trusted identity:** Use the validated result, derived from trusted server-side records, to obtain the user's ID and current role.
5. **Attach the identity context:** Attach the trusted identity context to the current request.
6. **Continue request processing:** Allow the request to proceed to subsequent middleware and the appropriate backend component.

The middleware is responsible for extracting the cookie, invoking session validation, attaching the trusted identity context, and handling authentication failures. Session Service owns the underlying session lookup and validation logic; the middleware must not duplicate that logic or access session records directly.

If any authentication check fails, the middleware must reject the request and prevent it from reaching protected downstream functionality.

### Trusted Identity Context

After successful authentication, the middleware attaches a request-scoped identity context to the Express request object.

The context contains only the minimum information required by downstream components:

```javascript
req.authContext = {
    userId,
    role
};
```

- `userId`: Identifies the authenticated user and supports ownership checks and user-scoped operations.
- `role`: Identifies the user's current platform role (`Customer`, `Employee`, or `Admin`) and supports authorization decisions.

Both values must originate from trusted server-side records.

The identity context must not contain unnecessary personal information, credentials, password hashes, raw session IDs, or other secrets.

The context is isolated to the current request and must not be stored in shared global state.

Downstream components, including Authorization Middleware, Application Services, and AI Tool Factory, must receive authenticated identity information through this trusted backend context rather than accepting user IDs or roles from frontend or AI input.

### Session Revocation and Account Security

The platform supports an account-level security status:

- `active`
- `temporarily_locked`

An account can become `temporarily_locked` either through a manual administrative/database action or through the platform's session security checks.

Session security characteristics include the User-Agent and IP address recorded when the session is created. A detected mismatch against the expected session characteristics triggers the account-locking process.

When an account becomes `temporarily_locked`:

1. The account's security status is changed to `temporarily_locked`.
2. All existing sessions belonging to that account are globally invalidated by deleting/revoking their session records.
3. The user must complete the required email verification process.
4. After successful email verification, the account's security status is reset to `active`.
5. The user can authenticate again and establish a new session.

Changing the account's security status and globally invalidating its existing sessions must be performed atomically to prevent partially completed security operations from leaving usable sessions behind.

The Authentication Middleware must check the account's current security status on every authenticated request. Session revocation is an additional security measure and does not replace this account-status check.

### Authentication Failure Handling

Authentication failures must prevent the request from proceeding to Authorization Middleware, Application Services, AI Orchestration, or other protected backend functionality.

The middleware distinguishes between the following situations:

| Situation | Backend behavior | Frontend behavior |
|---|---|---|
| Missing session cookie | Reject the request as unauthenticated. | Navigate the user to the login page. |
| Session does not exist | Reject the request as unauthenticated. | Navigate the user to the login page. |
| Session has expired | Reject the request as unauthenticated. | Navigate the user to the login page. |
| Session has been revoked | Reject the request as unauthenticated. | Navigate the user to the login page. |
| Account is `temporarily_locked` | Reject the request and communicate that email verification is required. | Inform the user and navigate them to the appropriate email verification process. |

The middleware is responsible for returning an appropriate authentication error response. It must not implement frontend navigation or redirect users between React pages. React handles navigation according to the authentication error returned by the backend.

The API should distinguish an unauthenticated session from a temporarily locked account so the frontend can respond appropriately. A proposed response convention is:

- `401 Unauthorized` for missing, invalid, expired, or revoked sessions.
- `403 Forbidden` for an authenticated account that is `temporarily_locked`.

### Responsibilities

The Authentication Middleware is responsible for:

- Extracting session IDs from request cookies.
- Calling Session Service to validate the presented session.
- Handling the validation result, including session expiration, revocation, and account security status.
- Establishing the trusted identity context.
- Attaching the context to the current request.
- Rejecting unauthenticated requests and temporarily locked accounts.
- Preventing protected downstream functionality from executing when authentication fails.

### Restrictions

The Authentication Middleware must not:

- Trust user IDs, roles, or other identity information supplied by the frontend.
- Allow requests to proceed when session validation or account validation fails.
- Perform role-based authorization or resource-level permission checks.
- Implement ticket or order business logic.
- Implement ticket lifecycle validation.
- Allow AI agents to establish or modify authenticated identity.
- Expose session credentials, password information, or unnecessary personal information to downstream components.
- Perform frontend navigation or manage React application state.

### Dependencies and Interfaces

**Dependencies:**
- Express request/response pipeline.
- Express request/response pipeline.
- Cookie parsing functionality.
- Session Service for server-side session validation and trusted identity data.

**Provides to downstream components:**
- A validated, request-scoped `req.authContext` containing `userId` and `role`.
- An authentication failure response when the request cannot be authenticated.

**Downstream consumers:**
- Authorization Middleware.
- Application Services.
- AI Orchestration and AI Tool Factory, through trusted backend request context.

### Architectural Boundary

Authentication Middleware answers:

**Who is making this request, and is their authentication session currently valid?**

It does not determine whether the authenticated user is permitted to perform a particular operation. That responsibility belongs to Authorization.

It also does not determine whether an otherwise authorized operation is valid according to the platform's business rules. That responsibility belongs to the relevant Application Service.

## Authentication Service

### Responsibility

Authentication Service coordinates complete authentication and account-verification workflows. It is the single orchestration point for operations that combine credential verification, session lifecycle operations, verification-token handling, account-security changes, and related email delivery.

It delegates lower-level session creation and revocation to Session Service and delegates outbound email delivery to Email Service. It does not duplicate session persistence or email-provider integration.

### Responsibilities

Authentication Service is responsible for:

- Verifying submitted login credentials against the trusted account records.
- Coordinating successful login by asking Session Service to create a new server-side session.
- Coordinating logout by asking Session Service to revoke the current session.
- Generating cryptographically random account-verification tokens.
- Persisting only verification-token hashes and their associated metadata.
- Invalidating a previous unused token when a replacement token is issued for the same user and purpose.
- Constructing verification links and requesting that Email Service send them.
- Validating submitted verification tokens, including expiration and single-use requirements.
- Coordinating account unlocking and token consumption within a consistent database transaction.
- Ensuring a user whose account has been unlocked must authenticate again and obtain a new session.

### Workflow Ownership

Authentication Service owns the end-to-end authentication workflow. For example:

- `login()` verifies credentials and calls `SessionService.createSession()`.
- `logout()` calls `SessionService.revokeSession()`.
- A verification-email request generates and persists a token hash, constructs the link, and calls Email Service to deliver the email.
- `unlockAccount()` validates and consumes the verification token and updates the account's `security_status` to `active` transactionally.

These examples describe responsibility boundaries rather than prescribing exact method signatures.

### Restrictions

Authentication Service must not:

- Duplicate the lower-level session creation, lookup, validation, or revocation implementation owned by Session Service.
- Access PostgreSQL outside the Database Access Layer.
- Send emails directly through the Resend API or duplicate Email Service functionality.
- Trust user IDs, roles, or account state supplied by the frontend.
- Establish trusted request identity by accepting identity claims from the AI agent or frontend.
- Perform role-based authorization or application business operations unrelated to authentication.

## Session Service

### Responsibility

Session Service owns the lower-level lifecycle and persistence operations for server-side authentication sessions.

It provides session operations to Authentication Service and Authentication Middleware. It does not coordinate complete login, logout, or account-verification workflows.

### Responsibilities

Session Service is responsible for:

- Creating server-side session records after a successful authentication workflow.
- Generating a new, unpredictable session ID for each newly created session.
- Persisting the session ID securely according to the established session-storage design, together with its associated user and lifecycle/security metadata.
- Validating a presented session ID, including checking that the session exists, has not expired, and has not been revoked.
- Retrieving the associated account's current existence, role, and security status from trusted server-side records as needed for validation.
- Revoking an individual session, including the current session during logout.
- Revoking all sessions belonging to an account when account-level security requires global invalidation.
- Applying the established session-security checks using the User-Agent and IP characteristics recorded at session creation.
- Supporting the scheduled cleanup of expired and revoked session records through the Database Access Layer.

### Session Validation Interface

Authentication Middleware calls Session Service directly for request-time session validation. Session Service returns a controlled validation result containing the trusted identity information required by the middleware when validation succeeds. It must not return raw session credentials or unnecessary account information.

Authentication Middleware remains responsible for attaching `req.authContext` and responding to authentication failures. Session Service remains responsible for the underlying validation and persistence operations.

### Session Creation and Cookie Boundary

Authentication Service requests session creation only after credentials have been successfully verified. Session Service creates the server-side session and returns the newly generated session ID to the trusted backend caller so the HTTP authentication boundary can set it in the browser cookie.

The session ID must be delivered only through the established HttpOnly, Secure cookie configuration. It must not be exposed to the frontend application code, AI prompts, or ordinary logs.

A new session ID must be generated after successful authentication rather than reusing a prior session identifier.

### Global Revocation and Account Locking

When an account becomes `temporarily_locked`, all existing sessions belonging to that account must be globally invalidated. The account status change and global session invalidation must be performed atomically through the appropriate Database Access Layer transaction.

Session Service owns the session-revocation operation. Authentication Service coordinates account-unlocking workflows, including verification-token validation and the transactional change of account status back to `active`.

The Authentication Middleware must not allow a request to proceed based solely on the existence of a session record; current account security status must also be validated.

### Restrictions

Session Service must not:

- Verify passwords or coordinate the complete login workflow.
- Generate, validate, or consume account-verification tokens.
- Send emails or communicate directly with Resend.
- Perform role-based authorization or application business operations.
- Trust session identity or role information supplied by the frontend or AI agent.
- Access PostgreSQL directly or bypass the Database Access Layer.
- Store request-specific authentication context in shared mutable state.

## Authentication Module Interaction Summary

| Operation | Responsible module | Delegation |
|---|---|---|
| Authenticate credentials and coordinate login | Authentication Service | Calls Session Service to create a session. |
| Create a server-side session | Session Service | Returns the new session ID to the trusted backend caller for cookie issuance. |
| Validate a session on an incoming request | Authentication Middleware | Calls Session Service directly. |
| Attach `req.authContext` | Authentication Middleware | Uses trusted identity information returned by successful session validation. |
| Coordinate logout | Authentication Service | Calls Session Service to revoke the current session. |
| Revoke one or all sessions | Session Service | Performs the session lifecycle operation through the Database Access Layer. |
| Generate and validate verification tokens | Authentication Service | Persists and consumes token records through the Database Access Layer. |
| Send verification email | Email Service | Called by Authentication Service with the recipient and prepared verification link. |
| Unlock an account | Authentication Service | Coordinates token consumption and account-status update transactionally; Session Service owns session invalidation. |

# Component 4 — Authorization Middleware

## Responsibility

The Authorization Middleware is responsible for ensuring that authenticated users are permitted to access specific HTTP endpoints.

It acts as the HTTP-facing, coarse-grained authorization boundary for the platform. It uses the trusted identity context established by Authentication Middleware to determine whether a user is authorized to access a particular endpoint. It does not replace the authoritative operation-level authorization performed by Application Services.

Authorization decisions are centralized in a shared, stateless Authorization Policy module, which defines the platform's role-based and resource-level permission rules.

The same authorization policies must be applied consistently across dashboard requests and AI-initiated operations.

Authorization is separate from authentication and application business-rule validation.

## Authorization Model

The platform uses two complementary authorization levels.

### Role-Based Authorization (RBAC)

Role-based authorization determines whether an authenticated user, based on their assigned platform role, is permitted to perform a particular operation.

The platform defines three roles:

- `Customer`
- `Employee`
- `Admin`

The Authorization Policy evaluates the authenticated user's role against the permission required by the requested operation.

Examples include:

- Only Employees and Admins may access ticket-management dashboards.
- Only Admins may access the Canceled/Finished ticket-review interface.
- Only Admins may approve or reject ticket completion and cancellation requests.
- Only Admins may delete tickets.

### Resource-Level Authorization

Resource-level authorization determines whether an authenticated user is permitted to perform an operation on a specific application resource.

Permission to perform an operation does not automatically grant access to every resource.

Examples include:

- Customers may retrieve only their own tickets and orders.
- Employees and Admins may manage tickets belonging to any customer, subject to their permitted operations.
- A Customer must not gain access to another Customer's ticket or order by supplying its ID.
- Admins may delete any ticket.

Resource-level authorization must use trusted backend identity information and relevant resource attributes. User IDs or ownership information supplied by the frontend or AI agent must never be treated as authoritative.

## Shared Authorization Policy

Authorization decisions are implemented in a centralized, shared, stateless Authorization Policy module.

The module defines the permission rules used by the platform and provides a common authorization mechanism for different backend entry points.

Express Authorization Middleware and Application Services use the same shared authorization policies. AI tools do not perform authorization checks themselves; they invoke Application Services, which enforce operation-level authorization.

The Authorization Policy evaluates:

- The authenticated user's role.
- The requested operation.
- Relevant resource attributes when resource-level authorization is required.

The module must not independently retrieve application resources or access the database. Resource information required for authorization is provided by the appropriate backend component.

The Authorization Policy is stateless and must not maintain shared mutable request-specific identity or authorization information.

### Dashboard/API Authorization

For protected dashboard and API endpoints, the Express Authorization Middleware performs coarse-grained, route-level access checks. It invokes the shared Authorization Policy using the trusted identity context attached to the request and the permission required to access the endpoint.

If the user is permitted to access the endpoint, the middleware allows the request to continue to the appropriate controller. If not, it rejects the request before the controller executes.

Route-level middleware checks do not replace operation-level authorization. The Application Service remains responsible for authorizing the requested business operation, including resource-specific permissions, before performing it.

### AI Tool Authorization

AI tool calls do not pass through the Express Authorization Middleware pipeline. Therefore, route-level middleware checks cannot protect operations invoked through AI Orchestration.

AI tools must not implement or independently invoke authorization checks. Instead, each tool passes the trusted `authContext` supplied through backend-controlled closures and dependency injection to the appropriate Application Service. The Application Service performs the authoritative operation-level authorization check through the shared Authorization Policy before carrying out the operation.

The shared Tool Factory continues creating per-request AI tool instances using the established architecture:

- Shared Tool Factory.
- Per-request AI tool instances.
- Request-specific trusted identity context provided through backend-controlled closures and dependency injection.
- Shared Application Services, which invoke the shared Authorization Policy.

AI tools must never establish or modify trusted identity information, accept identity information from the LLM, or independently determine the user's permissions.

### Operation-Level and Resource-Level Authorization Through Application Services

Application Services are the authoritative enforcement point for operation-level authorization, regardless of whether an operation originates from an HTTP controller or an AI tool. Before performing a protected operation, the service invokes the shared Authorization Policy with the trusted `authContext`, the requested action, and any relevant resource attributes.

When authorization depends on a specific resource, the Application Service coordinates retrieval of the required resource context through the Database Access Layer, then supplies that context to the policy. The policy evaluates whether the authenticated user may perform the requested action on that resource. The policy itself remains stateless and does not retrieve resources or access PostgreSQL.

This ensures that resource-level permission rules are centralized rather than independently implemented by dashboard controllers or AI tools. Database queries must still be appropriately scoped using trusted identity information, and PostgreSQL RLS provides an independent, additional database-level security boundary.

## Platform Permission Rules

The shared Authorization Policy must enforce the following established permissions.

### Dashboard Access

| Interface | Customer | Employee | Admin |
|---|---|---|---|
| Customer AI chat | Yes | Yes, if using supported functionality | Yes, if using supported functionality |
| Employee ticket-management dashboard | No | Yes | Yes |
| Admin ticket-management dashboard | No | No | Yes |
| Canceled/Finished ticket-review interface | No | No | Yes |

Customers interact with supported customer-service functionality through the AI interface rather than a manual ticket-management dashboard.

### Ticket Management

| Operation | Customer | Employee | Admin |
|---|---|---|---|
| Retrieve own tickets | Yes, through AI | Yes, where permitted | Yes, where permitted |
| Retrieve own orders | Yes, through AI | According to permitted functionality | According to permitted functionality |
| Transition `Open` → `Finished` | No | Yes | Yes |
| Transition `Open` → `Cancellation_Requested` | Yes, through AI | Yes | Yes |
| Manage tickets belonging to any customer | No | Yes, for permitted operations | Yes |
| Approve ticket completion | No | No | Yes |
| Approve ticket cancellation | No | No | Yes |
| Reject ticket completion or cancellation | No | No | Yes |
| Delete any ticket | No | No | Yes |

Employee and Admin ticket-management operations may originate from either the dashboard or the AI agent.

Customer cancellation requests are initiated through the AI agent and are restricted to the Customer's own eligible tickets.

An Admin may initiate the same ticket-status transitions as an Employee. In addition, an Admin may approve or reject pending completion and cancellation requests and delete any ticket through the dashboard or the Canceled/Finished review interface.

Authorization to access a resource does not automatically grant permission to access every operation or field associated with that resource.

## Authorization and Business-Rule Separation

The Authorization Policy determines whether an authenticated user is permitted to perform a requested operation.

It does not determine whether the operation is valid according to the platform's business rules.

For example, when an Employee requests that a ticket transition from `Open` to `Finished`:

1. Authentication Middleware establishes the Employee's trusted identity context.
2. Express Authorization Middleware performs any required coarse-grained check that the Employee may access the relevant dashboard/API endpoint.
3. The controller validates the request's structure and invokes the appropriate Application Service, passing the trusted `authContext`.
4. The Application Service obtains any required ticket/resource context through the Database Access Layer and invokes the shared Authorization Policy to determine whether this Employee may perform this operation on this ticket.
5. The Application Service validates the requested transition against the ticket's current status and the platform's ticket lifecycle rules.
6. If authorization and business validation both succeed, the Application Service coordinates the database operation through the Database Access Layer.

AI tools follow the same operation-level authorization and application-service rules: they pass the trusted `authContext` to the same Application Services, without relying on Express route middleware.

## Authorization Failure Handling

Authorization failures must prevent the requested operation from proceeding.

The following behavior applies:

| Situation | Expected behavior |
|---|---|
| User's role is not permitted to access an endpoint or perform an operation | Reject the request. |
| User is not permitted to access the requested resource | Reject the operation without disclosing unauthorized resource information. |
| AI tool attempts an unauthorized operation | Reject the tool operation before executing the protected functionality. |
| Required trusted identity context is missing | Fail closed and reject the operation. |

For HTTP requests, an authenticated user who lacks permission should generally receive an appropriate `403 Forbidden` response.

For Customer resource-access failures, the backend must use a generic, non-disclosing failure response that does not reveal whether another Customer's ticket or order exists.

Exact API error formats and status-code conventions will be finalized during API design.

Authorization failures must not expose internal permission rules, unauthorized resource details, or sensitive information.

## Responsibilities

Authorization responsibilities are divided as follows:

- **Express Authorization Middleware:** Reads the trusted identity context and performs coarse-grained, route-level endpoint access checks by invoking the shared Authorization Policy. It rejects requests that are not permitted to reach the endpoint.
- **Shared Authorization Policy:** Defines and evaluates the centralized, stateless role-based and resource-level permission rules. It does not retrieve resources or access the database.
- **Application Services:** Perform authoritative operation-level authorization by invoking the shared policy before protected business operations. They obtain any required resource attributes through the Database Access Layer and fail closed when required trusted context or authorization information is unavailable.
- **AI Tool Implementations:** Pass trusted `authContext` to Application Services and do not implement authorization themselves.

## Restrictions

The Authorization Middleware and shared Authorization Policy must not:

- Trust user IDs, roles, or ownership information supplied by the frontend or AI agent.
- Establish or modify authenticated user identity.
- Retrieve application resources or access PostgreSQL directly from the Authorization Policy module.
- Independently implement application business logic or ticket lifecycle validation.
- Allow AI tools to bypass authorization policies.
- Rely exclusively on frontend restrictions, AI instructions, or tool descriptions for security enforcement.
- Treat permission to access a resource as permission to perform every operation on that resource.
- Store request-specific identity or authorization information in shared mutable state.

## Dependencies and Interfaces

**Dependencies:**
- Authentication Middleware and its trusted identity context.
- Shared Authorization Policy module.
- Relevant resource attributes provided through Application Services.
- Express request/response pipeline.

**Used by:**
- Express Authorization Middleware for coarse-grained route-level checks on dashboard and protected API requests.
- Application Services for authoritative operation-level and resource-level authorization checks.

AI tools do not invoke the Authorization Policy directly; they invoke Application Services, which perform the required checks.

**Provides:**
- Authorization decisions indicating whether a requested operation is permitted.
- Authorization failure responses for unauthorized HTTP requests.
- Authorization failures for unauthorized AI tool operations.

## Architectural Boundary

The shared Authorization Policy answers:

**Is this authenticated user permitted to perform this specific operation on this resource?**

Express Authorization Middleware invokes the policy for coarse-grained endpoint access checks. Application Services invoke it for authoritative operation-level and resource-level checks. The policy does not establish the user's identity or retrieve application resources independently. Application Services separately determine whether an otherwise authorized operation is valid according to business rules.

Authentication Middleware establishes identity.

Authorization determines permissions.

Application Services enforce application business rules and coordinate operations.

The Database Access Layer and PostgreSQL enforce the required database operations and database-level security controls.

# Component 5 — AI Orchestration

## Responsibility

The AI Orchestration component coordinates AI-powered conversations between authenticated users, the Large Language Model (LLM), and the backend-provided tools.

It is responsible for managing the AI interaction lifecycle, preparing the LLM execution context, coordinating conversation persistence, providing the LLM with the appropriate instructions and available tools, and processing the final response.

AI Orchestration acts as the bridge between the Express API, Conversation Service, Tool Factory, and the LLM provider. It does not independently implement business logic, establish user identity, or enforce permissions.

The component uses **Vercel AI SDK's `generateText()`** to execute LLM interactions and coordinate the tool-calling loop.

## Interfaces

### Input

AI Orchestration receives an application-level request from the Express API containing:

- **Trusted Authentication Context (`authContext`):** Established by Authentication Middleware and containing the authenticated user's trusted identity information, including `userId` and `role`.
- **Conversation ID (optional):** Identifies an existing conversation when the user is continuing one. If absent, AI Orchestration initiates a new conversation.
- **New User Message:** The message submitted by the authenticated user.

The authentication context is used internally to validate conversation ownership and request the appropriate per-request tools from the Tool Factory. It must never be passed to the LLM.

### Output

AI Orchestration returns an application-level result to the Express API containing:

- **Conversation ID:** Identifies the conversation associated with the interaction.
- **Final Assistant Response:** The completed response generated by the LLM, when execution succeeds.
- **Execution Outcome:** Indicates whether the interaction completed successfully or failed.

AI Orchestration does not construct HTTP responses or determine HTTP status codes. Express API is responsible for translating application-level results into HTTP responses.

## Execution Process

### 1. Conversation Initialization and Retrieval

AI Orchestration coordinates conversation initialization and retrieval through the dedicated Conversation Service.

**New conversation:**
- When no conversation ID is provided, AI Orchestration requests the Conversation Service to create a new conversation associated with the authenticated user's trusted `userId`.
- The Conversation Service ensures that the user does not already have an active conversation.

**Existing conversation:**
- When a conversation ID is provided, AI Orchestration requests the Conversation Service to retrieve the conversation using the supplied conversation ID and trusted `userId`.
- The Conversation Service validates conversation ownership as part of retrieval.
- If the conversation does not exist, does not belong to the authenticated user, or is no longer active, the request must not proceed using that conversation's history.

Frontend-supplied conversation IDs are identifiers only and must never be treated as proof of ownership.

### 2. Conversation History Preparation and Persistence

Conversation history is managed and persisted by the backend rather than maintained authoritatively by React.

AI Orchestration coordinates conversation operations through the Conversation Service, which is responsible for conversation-related application operations and uses the Database Access Layer for persistence.

Before LLM execution:
- AI Orchestration retrieves the relevant existing conversation history.
- The history is prepared according to the configured context limits.
- The new user message is persisted before LLM execution begins.
- The existing history and new message are assembled into the LLM execution context without duplicating the new message.

Conversation history sent to the LLM is bounded by configurable limits to control token consumption, latency, and cost.

The bounded context may contain only recent messages. Messages excluded from the current LLM context are not deleted from persistent conversation storage solely because they are excluded from that request.

### 3. Tool Provisioning

AI Orchestration requests the Tool Factory to create the appropriate per-request tool instances using the trusted authentication context.

The Tool Factory determines which tools are available based on the authenticated user's permissions and returns the resulting tool definitions and instances.

The AI agent does not receive the user's role or full authentication context. Instead, it receives only the tools provided for the current request.

The available tools represent the capabilities exposed to the agent for that interaction. The system prompt and tool descriptions guide the agent in selecting and using those capabilities.

### 4. LLM Execution Context Preparation

AI Orchestration prepares the LLM input using exactly the following elements:

- **System Prompt:** A shared, role-independent prompt defining general agent behaviour and tool-use instructions.
- **Persisted Conversation History:** The relevant historical messages retrieved from the Conversation Service, subject to configured context limits.
- **New User Message:** The message submitted for the current interaction.
- **Available Tools:** The per-request tool instances and model-facing descriptions provided by the Tool Factory.

Authentication information, including `userId`, role, session identifiers, and the full `authContext`, must remain outside the LLM context.

#### Instruction Structure

The agent's instructions and tool guidance are separated into three layers:

**System Prompt**
- Defines general agent behaviour, communication guidelines, and tool-use strategy.
- Instructs the LLM to use only tools provided in the current request.
- Explains that available tools represent the capabilities exposed to the agent.
- Instructs the LLM to follow each tool's description and constraints.
- Must not contain duplicated role-based permission definitions or serve as a security enforcement mechanism.

The system prompt is shared across all user roles and maintained as a version-controlled project resource. Changes to the prompt should not require changes to the AI Orchestration implementation.

**Tool Descriptions**
- Explain each tool's purpose and functionality.
- Describe when and when not to use the tool.
- Define the meaning and requirements of its parameters.
- Provide usage instructions and explain expected results.
- Communicate relevant business rules and operational constraints to the LLM.

Tool descriptions are model-facing guidance. They must not be treated as security controls.

**Tool Implementations**
- Validate arguments and execute the actual operation.
- Enforce authorization and relevant business rules through the appropriate backend components.
- Never trust the LLM to enforce permissions or establish user identity.

The backend determines which tools are available. The LLM determines how to use the available capabilities to fulfil the user's request.

### 5. LLM Execution and Tool Coordination

AI Orchestration invokes the LLM through Vercel AI SDK's `generateText()` and provides the prepared execution context and available tools.

Vercel AI SDK handles the tool-calling loop:
- The LLM determines whether a tool is required.
- The SDK coordinates tool invocation using the provided tool definitions and implementations.
- Tool results are supplied back to the LLM.
- The LLM may invoke additional tools or generate its final response.

AI Orchestration does not manually implement the tool-calling loop. It remains responsible for coordinating the overall interaction lifecycle, enforcing execution limits, and coordinating persistence.

#### Tool Result Handling

Tools must return structured results rather than pre-written conversational responses.

- The LLM interprets successful tool results and generates the user-facing response.
- Tool failures must return controlled, structured errors rather than raw exceptions.
- Sensitive information must be filtered before tool results are exposed to the LLM.
- The LLM must not claim an operation succeeded unless the corresponding tool result confirms success.

Tool arguments and results must be persisted incrementally as sanitized representations. The sanitized result persisted for an interaction must be consistent with the result exposed to the LLM.

#### Tool Argument Validation

LLM-generated tool arguments are always treated as untrusted input.

Validation responsibilities are separated as follows:

- **Vercel AI SDK:** Validates tool arguments against the declared input schema before execution.
- **Tool Implementations:** Perform runtime validation and reject malformed or unexpected values.
- **Authorization Policy:** Determines whether the authenticated user is permitted to perform the requested operation.
- **Application Services:** Enforce business rules and validate operation-specific constraints.

Passing schema validation does not establish authorization or business validity.

### 6. Incremental Conversation Persistence

Conversation interactions must be persisted incrementally rather than waiting until the entire LLM execution finishes.

AI Orchestration coordinates the following persistence lifecycle through Conversation Service:

1. Persist the new user message before LLM execution.
2. Persist tool-call information and sanitized arguments as execution progresses.
3. Persist sanitized tool results and their execution outcomes.
4. Persist the final assistant response after successful LLM completion.

Persisted tool interaction records should contain sufficient information to understand and reconstruct the interaction, including:
- Tool name.
- Sanitized tool arguments.
- Execution status.
- Sanitized tool result, when available.
- Timestamp.

Unrestricted raw tool arguments and results must not be stored in conversation history.

#### Interrupted and Failed Interactions

If an LLM interaction fails, the persistence outcome depends on whether tool execution has begun:

- **Failure before tool execution:** The unanswered user message may be removed from the conversation. The technical failure must still be recorded in internal application logs.
- **Failure after tool execution begins:** The user message and relevant execution records must be preserved, including successful tool interactions.
- **Failure after a consequential operation:** The conversation record must be retained so that the operation can be understood and investigated.
- **Successful completion:** The final assistant response is persisted and the interaction is completed.

Conversation persistence must not be rolled back in a way that removes the record of an operation that may already have changed application data.

Execution-status details and incomplete-interaction handling will be finalized when the conversation data model is designed.

### 7. Response Handling

AI Orchestration uses non-streaming responses.

The component waits for the LLM interaction and its required tool executions to finish before returning the completed result to Express.

Upon successful completion:
- The final assistant response is persisted through Conversation Service.
- The interaction is marked as successfully completed.
- AI Orchestration returns the conversation ID and final assistant response to Express.

If execution fails, AI Orchestration returns an appropriate application-level failure result instead of an HTTP response.

## Conversation Lifecycle and Execution Safeguards

### Conversation Lifecycle

The platform supports one active AI conversation per authenticated user.

- Conversation history is persisted throughout the active conversation's lifetime.
- Conversation lifetime is subject to configurable limits, such as maximum conversation age, message count, or accumulated token usage.
- When a conversation limit is reached, the conversation is closed and cannot accept further messages.
- The user must initiate a new conversation to continue interacting with the agent.
- A new conversation must not automatically inherit the previous conversation's history.

Closing a conversation and deleting its transcript are separate operations. Previous conversation transcripts are subject to a separately defined retention and deletion policy.

Ticket records, order records, and operational audit records remain independently stored and managed. Their retention must not depend on the retention of conversation transcripts.

### Per-Interaction Execution Limits

AI Orchestration must enforce configurable safeguards for each interaction:

- **Maximum Tool Calls:** Limits the number of tool invocations during a single interaction.
- **Maximum Execution Duration:** Prevents an interaction from running indefinitely.
- **Maximum LLM Token Usage:** Controls token consumption and limits excessively long interactions.

These limits must be enforced by the backend rather than relying on the LLM to follow instructions voluntarily.

Per-interaction execution limits and conversation lifetime limits are separate mechanisms. Reaching a per-interaction execution limit does not automatically close the entire conversation.

### Concurrent Interaction Prevention

Only one AI interaction may execute at a time within a conversation.

- AI Orchestration must prevent overlapping interactions for the same conversation.
- Concurrency protection must be managed server-side.
- Additional requests received while an interaction is active must be rejected with an appropriate application-level outcome, allowing the frontend to retry.
- The conversation must become available for another interaction after the current execution completes or fails.
- A failed or interrupted interaction must not leave the conversation permanently locked.

The locking mechanism must support multiple backend instances. A process-local in-memory lock alone is insufficient for this requirement.

### LLM Retry Policy

AI Orchestration may perform a limited number of automatic retries for transient LLM failures, subject to the following constraints:

- Retries are permitted before any tool execution has begun.
- Once tool execution begins, AI Orchestration must not automatically restart the entire interaction.
- Tool-level retries and idempotency protections are handled separately by the relevant backend components.
- Permanent LLM failures must not be retried automatically.

This prevents a full interaction restart from unintentionally repeating operations such as ticket creation or cancellation requests.

## Error Handling

AI Orchestration must distinguish between internal errors and user-correctable errors.

### Internal Errors

Examples include:
- LLM provider unavailability or execution failures.
- Tool execution failures.
- Conversation persistence failures.
- Database failures.
- Execution-limit violations.
- Concurrency conflicts.

Internal errors must be recorded in application logs with appropriate technical context. The frontend must receive only a controlled, user-friendly error response.

Raw exceptions, stack traces, database errors, provider credentials, and sensitive implementation details must never be exposed to users or passed to the LLM.

### User-Correctable Errors

Examples include:
- Missing information required to perform an operation.
- Invalid or incomplete user input.
- Requests that cannot be fulfilled using the capabilities available to the agent.

These situations should produce helpful responses explaining what information is missing, what needs to be corrected, or what the agent can and cannot do.

When a controlled tool error is returned to the LLM, it must contain only safe information necessary for the agent to respond appropriately. Raw internal exceptions must never be forwarded to the model.

## Restrictions

AI Orchestration must not:

- Authenticate users or establish trusted identity.
- Accept user identity or role information from the frontend or LLM.
- Pass `authContext`, `userId`, role, session identifiers, or other authentication information to the LLM.
- Independently determine or enforce authorization permissions.
- Assume that system prompt instructions or tool descriptions provide security enforcement.
- Create or implement individual backend tools.
- Implement ticket, order, or other business logic.
- Access PostgreSQL or execute database queries directly.
- Bypass the Conversation Service when performing conversation persistence operations.
- Bypass the Tool Factory when provisioning tools.
- Construct HTTP responses or determine HTTP status codes.
- Expose raw internal errors, sensitive tool results, or unrestricted customer data to the LLM or frontend.

## Dependencies

- **Express API:** Provides authenticated AI conversation requests and receives application-level results.
- **Authentication Middleware:** Establishes the trusted authentication context used by AI Orchestration.
- **Tool Factory:** Creates per-request tool instances using the trusted authentication context.
- **Conversation Service:** Handles conversation creation, retrieval, ownership validation, message persistence, and conversation lifecycle operations.
- **Database Access Layer:** Provides the database interaction and persistence mechanisms used by Conversation Service.
- **PostgreSQL:** Stores conversation records and messages.
- **Vercel AI SDK:** Provides `generateText()` and manages the LLM tool-calling loop.
- **LLM Provider:** Processes the prepared prompt, conversation history, and available tools, and generates responses.

## Architectural Decisions

### ADR — Backend-Managed Conversation History

Conversation history is stored and managed by the backend. React sends only the new user message and, when continuing an existing conversation, its conversation ID. The frontend does not maintain or submit authoritative conversation history.

AI Orchestration retrieves conversation history through Conversation Service using the trusted authenticated identity.

**Rationale:** Prevents frontend-supplied conversation history from becoming authoritative and centralizes conversation ownership, persistence, and lifecycle management on the backend.

### ADR — Dedicated Conversation Service

Conversation-related application operations are handled by a dedicated Conversation Service rather than being implemented directly inside AI Orchestration.

**Rationale:** Separates conversation management from LLM execution and provides a reusable application-level boundary for conversation persistence and ownership validation.

### ADR — Application-Defined Conversation Storage Format

Conversation records and messages use an application-defined format rather than storing Vercel AI SDK message objects as the authoritative persistence format.

AI Orchestration converts application-defined records into the format required by the SDK when preparing an LLM request.

**Rationale:** Keeps conversation persistence independent of the AI SDK and makes future SDK or provider changes easier to accommodate.

### ADR — Role-Independent LLM Context

The LLM does not receive the authenticated user's role or authentication context. The Tool Factory creates the per-request tools available to the agent based on backend-controlled identity and permissions.

A shared system prompt guides general agent behaviour, while tool descriptions explain the available capabilities.

**Rationale:** Avoids duplicating permission definitions in the LLM context and maintains a clear separation between model guidance and backend authorization enforcement.

### ADR — Incremental Conversation Persistence

User messages, tool interactions, and assistant responses are persisted as execution progresses. Failed interactions are handled according to whether tool execution has begun.

**Rationale:** Preserves the context of operations that may have changed application data and supports investigation of interrupted or failed AI interactions.

### ADR — Vercel AI SDK Tool-Calling Loop

Vercel AI SDK's `generateText()` coordinates the LLM tool-calling loop. AI Orchestration provides the prompt, history, and tools, while retaining responsibility for overall execution limits, persistence, and error handling.

**Rationale:** Reduces custom orchestration code by relying on the SDK's tool-execution capabilities while retaining application-level control over the interaction lifecycle.

### ADR — Non-Streaming Responses

AI Orchestration waits for the complete LLM interaction and returns a completed response to Express rather than streaming generated text to React.

**Rationale:** Simplifies the initial implementation and coordination between tool execution, conversation persistence, and response handling.

### ADR — One Active Conversation per User

Each authenticated user may have only one active AI conversation. Conversation lifetime limits close conversations when reached, and previous transcripts are handled under a separate retention policy.

**Rationale:** Reduces MVP complexity by avoiding conversation lists, switching, and multiple simultaneously active conversations while keeping conversation lifecycle and transcript retention independently manageable.

### ADR — Single Concurrent Interaction per Conversation

Only one AI interaction may execute at a time within a conversation, enforced through server-side concurrency protection that supports multiple backend instances.

**Rationale:** Prevents overlapping LLM executions from using stale conversation history, creating conflicting updates, or triggering unintended duplicate operations.

## Deferred Implementation Details

The following details are intentionally left for later design stages:

- Conversation and message database schema.
- Conversation lifetime thresholds and transcript retention duration.
- Exact application-defined message and tool-interaction structures.
- Execution-status representation and cleanup behaviour.
- Concurrency-lock implementation and expiration strategy.
- Actual LLM tool-call, duration, and token thresholds.
- Exact retry limits and transient-error classification.
- Exact system prompt content and versioning mechanism.
- Vercel AI SDK lifecycle hooks required for incremental persistence and execution monitoring.
- Application-level request and response schemas and error codes.

These details must be finalized during the relevant database, API, and implementation designs without changing the architectural boundaries established above.

# Component 6 — Tool Factory

## Responsibility

The Tool Factory is responsible for creating and configuring request-scoped AI tool instances based on the authenticated user's permissions.

It provides AI Orchestration with the tools that the LLM is permitted to invoke during the current interaction.

The Tool Factory uses the trusted authentication context supplied by AI Orchestration to determine which tools are available to the authenticated user. It then constructs fresh tool instances, injects their required backend dependencies, and returns the configured tools to AI Orchestration.

The Tool Factory is a shared, stateless component. It does not retain request-specific authentication context or tool instances between requests.

Its primary purpose is to control tool provisioning and construction while maintaining isolation between users and requests.

## Architectural Design

The Tool Factory follows the architecture:

**Shared Tool Factory + Central Tool Registry + Per-request Tool Instances + Closures + Explicit Dependency Injection**

The architecture separates tool registration, tool construction, and tool execution.

- The **Central Tool Registry** maintains the available tool definitions, their role-availability metadata, and their factory functions.
- The **Tool Factory** selects the tools permitted for the authenticated user's role and constructs fresh instances for the current request.
- The **Individual Tool Modules** define the tools' descriptions, input schemas, and execution logic.
- **Closures** capture trusted request-specific context and dependencies without exposing them to the LLM.
- **Explicit Dependency Injection** ensures that each tool receives only the dependencies required for its operation.

## Central Tool Registry

The Tool Factory uses a centralized registry containing all registered tools.

Each registry entry contains:
- A unique tool identifier.
- The tool's definition and configuration.
- The roles permitted to receive the tool.
- A factory function responsible for constructing a request-scoped instance.

The registry acts as the central reference for tool availability and registration.

For example, the registry may contain the following role-availability definitions:

| Tool | Customer | Employee | Admin |
|---|:---:|:---:|:---:|
| `get_my_orders` | ✓ | | |
| `create_ticket` | ✓ | | |
| `cancel_ticket` | ✓ | | |
| `update_ticket_status` | | ✓ | ✓ |
| `approve_ticket` | | | ✓ |
| `delete_ticket` | | | ✓ |

The registry controls which tools are provisioned to each role. It does not independently authorize business operations.

The shared Authorization Policy remains the source of truth for actual authorization decisions.

The registry must not become a second authorization system or replace execution-level authorization checks.

## Individual Tool Modules

Each tool is implemented in its own dedicated module, separate from the Central Tool Registry.

This keeps tool definitions and execution logic isolated and makes individual tools easier to maintain, test, and extend.

Each tool module is responsible for defining:
- **Tool name:** A unique identifier used by AI Orchestration and the LLM.
- **Description:** Explains the tool's purpose, appropriate usage, parameters, constraints, and expected results.
- **Input schema:** Defines the expected structure and types of the tool's arguments.
- **Execution function:** Implements the tool's execution behavior.
- **Tool factory function:** Constructs a new request-scoped instance using the dependencies supplied by the Tool Factory.

The tool's description and input schema are exposed to the LLM through AI Orchestration. The execution function and trusted backend dependencies remain server-side.

### Proposed Module Structure

```text
tools/
├── registry.ts
├── customer/
│   ├── getMyOrders.ts
│   ├── createTicket.ts
│   └── cancelTicket.ts
├── employee/
│   ├── getTicketDetails.ts
│   └── updateTicketStatus.ts
└── admin/
    ├── approveTicket.ts
    └── deleteTicket.ts
```

The registry imports the individual tool modules and registers their definitions, role-availability metadata, and factory functions.

The registry does not contain the tools' actual execution logic.

## Initialization and Lifecycle

The Tool Factory is initialized once during application startup.

During initialization:
1. The backend initializes the shared Application Services and other required backend dependencies.
2. The Tool Factory receives the shared dependencies it needs to construct tools.
3. The Central Tool Registry is made available to the Tool Factory.

The Tool Factory is then reused across authenticated requests.

It must not store request-specific information as shared instance state.

### Per-request Tool Construction

For each authenticated AI interaction:

1. **Receive trusted context:** AI Orchestration passes the trusted `authContext` to the Tool Factory.
2. **Determine available tools:** The Tool Factory reads the authenticated user's role from `authContext` and filters the Central Tool Registry according to its role-availability metadata.
3. **Select permitted tools:** Only tools permitted for the authenticated role are selected for construction.
4. **Construct tool instances:** The Tool Factory invokes the factory functions belonging to the selected registry entries.
5. **Inject dependencies:** Each factory function receives the trusted `authContext` and only the specific backend dependencies required by that tool.
6. **Return configured tools:** The Tool Factory returns the newly constructed tool instances to AI Orchestration.

AI Orchestration then provides these tools to the Vercel AI SDK for the current LLM interaction.

Each request receives its own tool instances. Request-specific authentication context and dependencies must not be shared between different users or requests.

## Dependency Injection

The Tool Factory receives shared backend dependencies during application startup.

However, it does not pass the entire dependency container to every tool.

Instead, it uses explicit, tool-specific dependency injection.

Each individual tool receives only the dependencies required to perform its operation.

For example:

```typescript
createGetMyOrdersTool({
  authContext,
  orderService
});

createCancelTicketTool({
  authContext,
  ticketService
});
```

This approach provides several benefits:

- **Least privilege:** Tools receive only the backend capabilities they require.
- **Maintainability:** Each tool's dependencies are explicit and easy to identify.
- **Testability:** Individual tool dependencies can be mocked independently.
- **Security:** Tools do not receive unnecessary access to unrelated backend services.

### Trusted Authentication Context

The `authContext` is supplied by AI Orchestration after Authentication Middleware has established the authenticated user's identity.

It contains the trusted backend identity information required by the tools, including:
- `userId`
- `role`

The Tool Factory passes this context directly to the selected tool's factory function.

The tool captures the context through its execution closure.

The authentication context is not included in the tool's input schema and is never supplied or modified by the LLM.

The LLM must not receive the user's `userId`, role, session information, or other authentication context as part of the tool configuration or execution arguments.

## Input Validation

Tool input validation occurs at multiple layers.

### Schema Validation

Each tool module defines an input schema describing the expected arguments and their types.

The Vercel AI SDK validates tool-call arguments against the declared schema.

For example, a tool expecting a `ticketId` must define the appropriate input structure and type constraints.

### Runtime Validation

The tool implementation must also perform runtime validation before invoking an Application Service.

This provides an additional validation layer rather than relying exclusively on the SDK's validation.

### Authorization and Business Validation

Input validation does not establish whether an operation is permitted.

The following responsibilities remain separate:

| Layer | Responsibility |
|---|---|
| Tool input schema | Defines the expected argument structure and types. |
| Vercel AI SDK | Validates arguments against the declared schema. |
| Tool implementation | Performs runtime validation before execution. |
| Authorization Policy | Determines whether the authenticated user is permitted to perform the operation. |
| Application Services | Enforce business rules and coordinate business operations. |

For example, a syntactically valid `ticketId` does not establish that a customer is authorized to access the corresponding ticket.

The tool must invoke the appropriate Application Service before performing the requested operation. The Application Service is responsible for the authoritative authorization check; the tool must not duplicate or bypass it.

## Authorization and Security Boundaries

The Tool Factory is responsible for tool provisioning, not actual authorization.

Two separate mechanisms protect tool access:

1. **Provisioning-level restriction:** The Central Tool Registry defines which roles may receive each tool. The Tool Factory uses this metadata to avoid exposing inappropriate tools to the LLM.
2. **Execution-level authorization:** Application Services enforce actual operation-level authorization before performing protected operations.

The shared Authorization Policy remains the source of truth for authorization decisions.

AI tools do not pass through Express Authorization Middleware and must not implement authorization themselves. They pass trusted `authContext` to Application Services, which invoke the shared Authorization Policy and enforce the required permissions.

Application Services also remain responsible for enforcing business rules and coordinating operations.

The Tool Factory must never assume that a tool is safe to execute simply because it was selected from the registry for an authenticated role.

## Tool Execution and Error Handling

The Tool Factory is not responsible for executing tools or handling their execution errors.

Its responsibility ends when it returns the configured, request-scoped tool instances to AI Orchestration.

Execution and error handling are delegated to the individual tools and their backend dependencies.

The expected error-handling flow is:

1. The LLM invokes a tool through the Vercel AI SDK.
2. The tool implementation validates its input and invokes the appropriate Application Service with the trusted `authContext`; the Application Service performs the required authorization and business-rule checks.
3. The Application Service returns a controlled business outcome or an appropriate error.
4. The tool implementation translates the outcome into a structured result that AI Orchestration can safely process.
5. Unexpected technical errors are handled without exposing raw exceptions or internal implementation details to the LLM or customer.

Technical details must be logged internally where appropriate. Raw stack traces, database errors, credentials, and other sensitive internal information must not be exposed through tool results.

AI Orchestration remains responsible for managing the overall LLM interaction and processing tool results.

## Tool Versioning

The MVP will not implement a formal tool-versioning system.

Tool definitions, descriptions, input schemas, and implementations will be maintained together in the source code and version-controlled through Git.

When a tool changes, its relevant definition, schema, description, and implementation must be updated and tested together.

Formal tool versioning can be reconsidered if future requirements introduce backward compatibility, multiple agent versions, or independently deployed tool definitions.

## Restrictions and Non-Responsibilities

The Tool Factory must not:

- Authenticate users or establish user identity.
- Accept authentication context or identity information supplied by the frontend or LLM.
- Expose `authContext`, `userId`, role, session information, or other trusted backend context to the LLM.
- Store request-specific authentication context or tool instances in shared factory state.
- Provide tools that are not permitted for the authenticated user's role according to the Central Tool Registry.
- Treat registry role metadata as a replacement for actual authorization.
- Implement authorization logic or replace the shared Authorization Policy.
- Implement business rules or execute business operations itself.
- Contain individual tool execution logic.
- Give tools unrestricted access to the backend dependency container.
- Execute tools or handle their execution errors.
- Access PostgreSQL directly or bypass Application Services and the Database Access Layer.
- Return raw technical errors or sensitive internal information to AI Orchestration.

## Deferred Implementation Details

The following implementation details will be finalized during implementation and integration:

- The exact TypeScript interfaces for registry entries and tool factory functions.
- The complete registry and role-availability definitions for all tools.
- The exact Vercel AI SDK tool-definition format and schema library.
- The complete dependency interfaces for individual tools.
- The precise structured result and error formats returned by tool implementations.
- The logging and monitoring conventions for tool execution failures.

These details do not change the architectural decisions established for the MVP.

# Component 7 — Application Services

## Responsibility

Application Services contain the shared business logic of the platform.

They are responsible for implementing business operations, enforcing business rules, integrating authorization checks, and coordinating operations involving tickets, orders, and other application domains.

Application Services provide a shared execution layer for different backend entry points, including:
- Express Controllers serving Employee and Admin dashboard operations.
- AI Tool Implementations serving Customer interactions.
- Other backend components that require application-level operations.

The primary architectural principle is that business logic must not be duplicated across different entry points.

Regardless of whether an operation originates from an HTTP request or an AI tool invocation, the same Application Service must enforce the relevant business rules and coordinate the underlying operation.

## Service Organization

Application Services follow a **domain-oriented organization**.

Services are grouped according to their business domains rather than creating a separate service module for every individual use case.

### Proposed Module Structure

```text
application/
└── services/
    ├── ticketService.ts
    ├── orderService.ts
    └── userService.ts
```

The initial services include:

### `ticketService`

Responsible for ticket-related business operations, including:
- Ticket creation.
- Ticket retrieval.
- Ticket status transitions.
- Ticket cancellation requests.
- Approval or rejection of completion requests.
- Approval or rejection of cancellation requests.
- Ticket deletion.

The service enforces the ticket lifecycle rules and coordinates operations involving tickets.

### `orderService`

Responsible for order-related business operations, including:
- Order retrieval.
- Order-related filtering.
- Retrieving order information required by other application operations.

### `userService`

Reserved for user-related business operations when required by the platform.

Each service owns the business logic and rules belonging to its respective domain.

## Authorization Integration

Application Services invoke the shared Authorization Policy internally when an operation requires authorization.

This ensures that authorization enforcement is not dependent exclusively on the caller.

For example, an operation may be invoked through an Employee dashboard controller or an AI tool. Both entry points must rely on the same backend authorization mechanisms.

An Application Service receives the trusted `authContext` explicitly as part of its operation input.

Example:

```typescript
await ticketService.updateTicketStatus({
  authContext,
  ticketId,
  newStatus
});
```

The service uses the trusted authentication context and, when required, resource information retrieved through the Database Access Layer to invoke the shared Authorization Policy.

The Authorization Policy determines whether the authenticated user is permitted to perform the requested operation.

### Separation of Authorization Responsibilities

Authorization responsibilities are distributed as follows:

- **Express Authorization Middleware:** Performs coarse-grained route-level access restrictions for dashboard and other protected HTTP endpoints by invoking the shared Authorization Policy.
- **Authorization Policy:** Provides the centralized, stateless rules for role-based and resource-level permissions. It does not retrieve resources or access PostgreSQL.
- **Application Services:** Perform authoritative operation-level authorization by invoking the shared Authorization Policy for every protected business operation. They retrieve any required resource context through the Database Access Layer and supply trusted resource attributes to the policy.
- **AI Tool Implementations:** Pass trusted `authContext` to Application Services. They do not implement authorization or invoke the Authorization Policy directly.

AI Tool Implementations do not pass through Express Authorization Middleware. Their operations remain protected because Application Services perform the same authoritative authorization checks regardless of the entry point.

The Central Tool Registry and Tool Factory do not replace authorization. Their role metadata controls which tools are provisioned to the LLM, but provisioning is only an exposure-reduction measure, not a security enforcement mechanism.

Application Services must never assume that an operation is authorized merely because it was invoked by an authenticated caller, passed route-level middleware, or came through an appropriately provisioned AI tool. The Application Service must perform the operation-level authorization check itself before carrying out the protected operation.

### Resource-Level Authorization

When authorization depends on a specific resource, the Application Service obtains the required resource context through the Database Access Layer.

The service then invokes the Authorization Policy with the trusted authentication context and relevant resource information.

The implementation must also avoid revealing whether another customer's ticket or order exists when the caller is not permitted to access it.

Application Services are responsible for choosing a safe resource-retrieval sequence that preserves information-disclosure requirements. Where necessary, resource lookup must be scoped or performed in a way that does not reveal whether another customer's resource exists. The Application Service then supplies the relevant trusted resource attributes to the Authorization Policy before executing the protected operation.

## Business-Rule Validation

Application Services are the authoritative layer for business-rule validation.

Business rules must be enforced here rather than being implemented independently in Express Controllers, AI Tool Implementations, or frontend code.

This ensures that the same rules apply regardless of the entry point used to perform an operation.

### Validation Responsibility by Layer

| Layer | Responsibility | Example |
|---|---|---|
| API / Tool boundary | Structural input validation | Valid UUID, recognized status value. |
| Application Services | Business-rule validation | Whether a requested ticket transition is permitted. |
| Authorization Policy | Permission validation | Whether the authenticated user may perform the operation. |
| PostgreSQL | Data integrity enforcement | Foreign keys, unique constraints, required fields, and check constraints. |

### Ticket Lifecycle Enforcement

`ticketService` is responsible for enforcing the platform's ticket lifecycle rules.

The MVP ticket statuses are:
- `Open`
- `Cancellation_Requested`
- `Finished`

The service must validate requested transitions according to the established workflow.

For example:
- An Employee or Admin may transition an eligible `Open` ticket to `Finished`.
- An Employee or Admin may transition an eligible `Open` ticket to `Cancellation_Requested`.
- A Customer may request cancellation of their own eligible ticket through the AI agent.
- An Admin may approve or reject a completion or cancellation request.
- A rejected request returns the ticket to `Open`.
- An Admin may delete a ticket following an approved completion or cancellation request.

The service must prevent invalid transitions, unauthorized operations, and operations that violate the established workflow.

The exact business rules remain enforced at this layer even when the caller has already performed input validation or role checks.

## Database Interaction

Application Services must communicate exclusively with PostgreSQL through the **Database Access Layer**.

They must not access the database directly.

The Database Access Layer is responsible for:
- Executing SQL queries and parameterized statements.
- Acquiring and releasing database connections.
- Managing database transactions.
- Establishing transaction-scoped RLS context.
- Executing database operations under the appropriate RLS context.
- Mapping database results into the persistence layer's internal representation.

Application Services are responsible for:
- Determining which data operations are required.
- Coordinating the sequence of database operations.
- Enforcing business rules before performing operations.
- Obtaining resource information required for authorization.
- Mapping persistence results into application-level DTOs.

This separation keeps business logic independent of database implementation details.

Application Services must not:
- Execute SQL queries.
- Acquire or release database connections.
- Manage transactions directly.
- Establish RLS context themselves.
- Import or depend directly on PostgreSQL client libraries.

## Transaction Coordination

Application Services coordinate business operations and determine which database operations must succeed or fail together.

The Database Access Layer owns the technical implementation of transactions.

For example, approving a completed ticket may require multiple database operations that must be executed atomically.

The Application Service determines the required business operations and their execution order.

The Database Access Layer manages:
- Connection acquisition.
- Transaction initiation.
- Transaction-scoped RLS context.
- SQL execution within the transaction.
- Commit and rollback.
- Connection release.

If any operation within a transaction fails, the Database Access Layer must ensure that the transaction is rolled back rather than leaving partially applied database changes.

### Example: Admin Approval

When an Admin approves a completed ticket:

1. The Application Service receives the trusted `authContext` and ticket identifier.
2. It obtains the required ticket context through the Database Access Layer.
3. It invokes the Authorization Policy to verify the Admin's permission.
4. It validates that the ticket is in the appropriate state for approval.
5. It coordinates the required database operations, including the ticket deletion.
6. The Database Access Layer executes the operations within the required transaction.
7. The service returns the appropriate operation outcome.

The business operation is coordinated by the Application Service, while transaction execution remains the responsibility of the Database Access Layer.

## Application-Level DTOs

Application Services must return explicitly defined application-level data structures (DTOs) rather than exposing raw database records.

Each operation must return only the information required by its intended use case.

This provides a controlled boundary between persistence data and the rest of the application.

### Role- and Operation-Specific Data

Different callers may require different information.

For example:

- **Customer operations:** Must exclude employee-related information and prohibited identity data.
- **Employee operations:** May retrieve the information required to handle customer tickets.
- **Admin operations:** May retrieve the information required for administrative operations.

Application Services must enforce the appropriate field-level data restrictions when constructing their DTOs.

DTOs must be maintained independently of the PostgreSQL schema so that database schema changes do not automatically expose additional fields to callers.

DTOs do not replace authorization. The service must still authorize the operation and enforce the appropriate access restrictions before returning its result.

## Result and Error Handling

Application Services return structured results for expected business outcomes.

However, the MVP will not introduce a shared `ServiceResult<T>` interface or require every service to follow an identical success and failure structure.

Each Application Service defines its own result structures according to its domain requirements.

For example:
- `ticketService` defines ticket-related success outcomes and business error codes.
- `orderService` defines order-related success outcomes and business error codes.
- `userService` defines user-related outcomes when implemented.

### Expected Business Failures

Expected business failures must be returned as controlled, structured results.

Examples include:
- Invalid ticket status transitions.
- Ticket operations that violate the established lifecycle.
- Missing required business information.
- Operations that cannot be performed under the applicable business rules.
- Authorization failures.

The service must return an appropriate controlled outcome without exposing internal implementation details.

### Unexpected Technical Failures

Unexpected technical failures must propagate as exceptions to the appropriate error-handling layer.

Examples include:
- Database connection failures.
- Unexpected SQL execution failures.
- Transaction failures.
- Unexpected backend dependency failures.

Unexpected technical failures must not be converted into ordinary business failures.

Technical details may be logged internally for debugging and operational monitoring, but raw exceptions and internal implementation details must not be exposed to customers or the LLM.

Express Controllers and AI Tool Implementations are responsible for translating Application Service outcomes into their respective response formats.

## Service-to-Service Communication

Application Services may communicate with one another when an operation requires functionality owned by another business domain.

For example, `ticketService` may invoke `orderService` to retrieve relevant order information when creating or validating an order-related ticket.

This prevents duplication of domain logic and keeps each service responsible for its own domain operations.

The following restrictions apply:

- Services must not duplicate another service's business logic.
- Circular dependencies between Application Services must be avoided.
- Each service remains responsible for enforcing the business rules belonging to its domain.
- Service-to-service communication must preserve the trusted request context required for authorization.

## Service Lifecycle and State Management

Application Services are initialized once during application startup and reused across requests.

They follow a **shared, stateless service architecture**.

Services may retain references to shared dependencies, such as:
- Database Access Layer.
- Authorization Policy.
- Other Application Services.

However, they must not retain request-specific information in their instance properties.

Request-specific information must be passed explicitly to each operation, including:
- `authContext`.
- Resource identifiers.
- Operation parameters.
- Other request-specific data required by the operation.

Example:

```typescript
await ticketService.updateTicketStatus({
  authContext,
  ticketId,
  newStatus
});
```

Application Services must never store a user's identity, role, or request-specific data between operations.

This preserves isolation between users and requests and makes services easier to test and maintain.

## History Logging and Tracking

History logging and business-operation tracking are explicitly excluded from the MVP.

Application Services will not:
- Create business-operation history records.
- Maintain before-and-after snapshots of tickets or orders.
- Record Employee or Admin activity history.
- Implement ticket or order change-history functionality.

No business audit-history persistence requirements will be introduced as part of this component.

This exclusion does not prohibit ordinary technical error logging required for debugging and operational monitoring.

## Restrictions and Non-Responsibilities

Application Services must not:

- Handle HTTP requests or construct HTTP responses.
- Implement authentication or establish trusted user identity.
- Accept authentication context supplied or modified by the frontend or LLM.
- Replace the shared Authorization Policy with duplicated authorization logic.
- Rely exclusively on Express Authorization Middleware for execution-level authorization.
- Delegate authoritative business-rule enforcement to Express Controllers or AI Tool Implementations.
- Execute SQL queries or access PostgreSQL directly.
- Acquire or manage database connections.
- Implement transaction mechanics or establish RLS context directly.
- Return raw database records to callers.
- Expose prohibited identity data or fields outside the caller's permitted data scope.
- Retain request-specific state between operations.
- Duplicate another Application Service's domain logic.
- Introduce business-operation history logging or activity tracking into the MVP.

## Deferred Implementation Details

The following implementation details will be finalized during implementation and integration:

- Exact service interfaces and method signatures.
- Complete service input and output TypeScript types.
- The precise DTO definitions and field-level allowlists for each role and operation.
- The exact authorization invocation contracts.
- The complete business error codes and failure structures for each service.
- The precise transaction interfaces exposed by the Database Access Layer.
- The boundaries and interfaces for service-to-service communication.
- The complete set of operations assigned to each domain service.

These details do not change the architectural decisions established for the MVP.

# Component 8 — Database Access Layer

## Responsibility

The Database Access Layer provides the application's persistence interface for communicating with PostgreSQL.

It is responsible for managing database connections, executing SQL queries through repositories, managing transactions, and establishing the transaction-scoped security context required by PostgreSQL Row-Level Security (RLS).

It separates database-specific implementation details from Application Services, allowing them to perform persistence operations without directly managing PostgreSQL connections or executing SQL.

The Database Access Layer is the only component through which Application Services access PostgreSQL.

## Structure

```text
database/
├── connection.ts
├── transactionManager.ts
├── repositories/
│   ├── ticketRepository.ts
│   ├── orderRepository.ts
│   ├── userRepository.ts
│   └── sessionRepository.ts
└── types/
```

The exact repository files and their contents may be adjusted after the database schema is designed.

### 1. Connection Management

The Database Access Layer owns and manages one shared PostgreSQL connection pool for the application.

Responsibilities:
- Initialize the connection pool during backend startup.
- Provide database connections to the Transaction Manager.
- Centralize connection-pool configuration and resource management.
- Handle pool-level errors.
- Close the connection pool during graceful application shutdown.

The connection pool is shared across all repositories and application operations.

Individual repositories must not create their own connection pools or independently acquire and release connections.

The application bootstrap process initializes and shuts down the Database Access Layer rather than managing PostgreSQL connections directly.

### 2. Transaction Manager

The Transaction Manager is responsible for managing the complete lifecycle of database transactions.

It acquires connections from the shared connection pool and provides them to repositories for executing database operations within a transaction.

Responsibilities:
- Acquire a PostgreSQL connection from the shared pool.
- Begin a database transaction.
- Establish the transaction-scoped RLS identity context using `SET LOCAL` and trusted backend-provided identity information.
- Execute the database operations supplied by the caller.
- Commit the transaction if all operations succeed.
- Roll back the transaction if an operation fails.
- Release the connection after the transaction completes, or discard it if it is no longer usable.

The Transaction Manager is the only component responsible for transaction lifecycle management.

Repositories must not independently begin, commit, or roll back transactions.

**Transaction ownership:**

Application Services determine when a transaction is required and which database operations belong within it.

The Transaction Manager determines how that transaction is executed and manages its lifecycle.

Multiple repository operations can therefore participate in the same transaction using the same PostgreSQL connection and RLS context.

### 3. Repositories

Repositories provide domain-oriented persistence operations.

Each repository is responsible for executing SQL queries associated with its domain and returning mapped persistence records.

Repository organization follows the application's domains:

- `ticketRepository.ts` — Ticket-related database operations.
- `orderRepository.ts` — Order-related database operations.
- `userRepository.ts` — User-related database operations.
- `sessionRepository.ts` — Session-related database operations.

Responsibilities:
- Execute parameterized SQL queries.
- Retrieve, insert, update, and delete database records.
- Map PostgreSQL query results into repository-specific TypeScript objects.
- Return persistence records to the calling Application Service.

**Connection injection:**

Repositories receive an explicitly supplied PostgreSQL connection (`PoolClient` from the `pg` library).

The caller supplies the connection or transaction context needed for the operation. Repositories never acquire connections independently.

This allows multiple repositories to execute operations through the same connection and participate in a shared transaction.

**SQL organization:**

SQL queries are defined directly inside repository methods rather than in separate SQL files.

Each repository owns the queries associated with its domain.

All queries must use parameterized SQL rather than string interpolation for user-supplied or externally derived values.

**Repository result mapping:**

Repositories convert PostgreSQL query results into ordinary TypeScript persistence objects before returning them.

For example:

```typescript
interface TicketRecord {
  id: string;
  customerId: string;
  status: string;
  description: string;
}
```

Application Services receive repository records rather than PostgreSQL-specific `QueryResult` structures.

These persistence records remain distinct from Application Service DTOs, which determine the application-facing data returned by operations.

**Persistence-only responsibility:**

Repositories are strictly responsible for persistence operations.

They do not:
- Validate application-level business rules.
- Enforce ticket lifecycle transitions.
- Make authorization decisions.
- Determine whether an operation is permitted.

These responsibilities remain with the Authorization Policy and Application Services.

### 4. Database-Level Security and RLS

The Database Access Layer supports the PostgreSQL Row-Level Security architecture established for the platform.

For operations subject to RLS, the Transaction Manager establishes a transaction-scoped identity context using trusted backend-provided identity information.

The context is established through `SET LOCAL` within the transaction.

Repositories execute their SQL queries using the same PostgreSQL connection and transaction in which that context was established.

PostgreSQL RLS policies independently restrict which database records can be accessed according to the established context.

Responsibilities:
- Ensure the transaction-scoped RLS context is established before protected repository operations execute.
- Ensure protected queries execute on the same connection and transaction.
- Prevent repositories from independently managing or bypassing the transaction security context.

**RLS is the primary database-level isolation mechanism.**

Repositories do not need to manually duplicate ownership conditions in every query. However, they may still include explicit SQL conditions when required by the operation itself.

RLS does not replace the Authorization Policy or Application Service business-rule validation. It provides an additional database-level security boundary.

### 5. Database Error Handling

Repositories allow PostgreSQL errors to propagate to their callers.

They do not catch and transform database errors into repository-specific error structures.

The Transaction Manager handles transaction cleanup when an operation fails, including attempting rollback where appropriate and properly releasing or discarding the connection.

Application Services and higher-level error-handling components determine how database failures affect application operations and what response should be returned.

Raw database errors and internal technical details must not be exposed to customers or the AI agent.

The Database Access Layer does not implement custom application-level database recovery, automatic transaction retries, or backend restarts.

The PostgreSQL connection pool may still manage ordinary connection lifecycle and replacement internally.

### 6. Dependency Injection

Application Services receive repositories and the Transaction Manager as separate dependencies.

Each Application Service receives only the database components required by its operations.

For example:

```typescript
class TicketService {
  constructor(
    private ticketRepository: TicketRepository,
    private transactionManager: TransactionManager
  ) {}
}
```

A service that needs to access multiple domains may receive multiple repositories.

The Database Access Layer initializes and owns the shared connection pool, repositories, and Transaction Manager.

Repositories and the Transaction Manager are not accessed through a central database interface exposed to Application Services.

## Interaction Flow

The Database Access Layer participates in persistence operations initiated by Application Services.

A typical transaction follows this sequence:

1. An Application Service determines that a transaction is required.
2. The Application Service invokes the Transaction Manager and supplies the trusted context required for the operation.
3. The Transaction Manager acquires a connection from the shared PostgreSQL connection pool.
4. The Transaction Manager begins a transaction.
5. The Transaction Manager establishes the transaction-scoped RLS identity context.
6. The Application Service invokes the required repository methods, supplying the transaction's PostgreSQL connection.
7. Repositories execute parameterized SQL queries and map the returned records into TypeScript persistence objects.
8. If all operations succeed, the Transaction Manager commits the transaction.
9. If an operation fails, the Transaction Manager attempts to roll back the transaction.
10. The Transaction Manager releases the connection or discards it if it is no longer usable.
11. The Application Service receives the operation result or propagated technical error and handles it according to its responsibilities.

## Responsibilities Outside This Component

The Database Access Layer does not:

- Implement application-level business logic.
- Validate ticket lifecycle transitions or other business rules.
- Make authorization decisions.
- Manage authentication or session validity.
- Decide which fields are appropriate for application-facing DTOs.
- Generate customer-facing responses.
- Expose raw database records directly to the AI agent.
- Allow Application Services, AI tools, or controllers to bypass repositories and access PostgreSQL directly.
- Implement custom application-level database recovery or transaction retries.
- Expose a dedicated database health-check operation.

These responsibilities belong to their respective architectural components.

## Architectural Decisions

| Area | Decision |
|---|---|
| Repository organization | Domain-oriented repositories |
| Repository connections | Explicit connection/transaction injection |
| Repository connection type | Raw PostgreSQL `PoolClient` from `pg` |
| Transaction management | Centralized Transaction Manager |
| Transaction ownership | Application Services decide when and what; Transaction Manager executes and manages lifecycle |
| Query result handling | Map results into repository-specific TypeScript objects |
| SQL organization | SQL directly inside repository methods |
| Repository responsibilities | Persistence only; no business logic |
| Database-level isolation | PostgreSQL RLS as the primary database-level mechanism |
| Database error handling | Repositories propagate database errors |
| Application Service dependencies | Repositories and Transaction Manager injected separately |
| Connection pooling | One shared PostgreSQL connection pool |
| Connection-pool lifecycle | Owned by the Database Access Layer |
| Database connectivity failures | Propagate errors; no custom application-level recovery or transaction retries |
| Database health checks | No dedicated health-check functionality in the MVP |

## Deferred Implementation Details

The following details will be finalized during database design and implementation:

- PostgreSQL table schemas and repository-specific record definitions.
- Exact repository methods and SQL queries.
- Exact Transaction Manager interface and callback signatures.
- Exact RLS policies and transaction-scoped identity variables.
- How database operations that do not yet have an authenticated user context are handled.
- Connection-pool configuration, limits, and timeout values.
- Exact PostgreSQL error handling and connection-discard conditions.
- Database initialization and graceful-shutdown implementation.
- Required indexes and query optimization.

# Component 9 — PostgreSQL

## Responsibility

PostgreSQL provides the persistent relational storage layer for the platform.

It is responsible for storing platform data, enforcing relational integrity, maintaining database-level constraints, and providing an additional security boundary through Row-Level Security (RLS).

It also provides transactional consistency for operations that modify related records and supports the persistence of AI conversations, messages, and tool executions.

PostgreSQL is not responsible for application business logic, ticket lifecycle validation, or application-level authorization decisions. These responsibilities remain within the Application Services and Authorization Policy.

## Database Structure

### Database Organization

- One PostgreSQL database is used for the MVP, shared with the company's existing store database.
- The platform initially operates against one predefined store database structure.
- Platform tables are organized within a single PostgreSQL schema, initially `public`.
- Logical separation between domains is maintained through table names and the Database Access Layer rather than multiple PostgreSQL schemas.
- Platform schema changes are managed through version-controlled SQL migrations rather than automatically during application startup.
- Target PostgreSQL version: 15 or newer.

### Primary Keys

All platform tables use UUID primary keys.

```sql
id UUID PRIMARY KEY DEFAULT gen_random_uuid()
```

UUIDs are generated directly by PostgreSQL using `gen_random_uuid()` (UUIDv4).

The same UUID data type is used for corresponding foreign-key columns.

### Database Constraints

PostgreSQL enforces fundamental data-integrity requirements through:

- `PRIMARY KEY` constraints.
- `FOREIGN KEY` constraints.
- `UNIQUE` constraints and indexes.
- `NOT NULL` constraints on required fields.
- `CHECK` constraints for predefined permitted values.

Required fields must be explicitly defined as `NOT NULL`. Application-level validation does not replace database-level constraints.

Predefined values are generally represented using `TEXT` columns with `CHECK` constraints rather than PostgreSQL `ENUM` types or separate lookup tables.

Database queries use parameterized SQL to prevent SQL injection.

## Data Organization and Relationships

### Users and Accounts

The `users` table stores account information required for authentication and authorization.

Relevant fields include:

- `id`
- `email`
- `password_hash`
- `role`
- `security_status`

**User roles**

The `role` column uses `TEXT` with a `CHECK` constraint:

```sql
role TEXT NOT NULL CHECK (
    role IN ('Customer', 'Employee', 'Admin')
)
```

User roles are immutable through ordinary account updates. Changing a role requires deleting the previous account and creating a new account with the desired role.

**Account security status**

The `security_status` column uses `TEXT` with a `CHECK` constraint:

```sql
security_status TEXT NOT NULL CHECK (
    security_status IN ('active', 'temporarily_locked')
)
```

An account can be either:

- `active` — The account can authenticate normally.
- `temporarily_locked` — Authentication and protected operations are blocked until the required email-verification process is completed.

Authentication Middleware checks this status when processing authenticated requests.

**Email uniqueness**

PostgreSQL enforces case-insensitive email uniqueness through a unique index:

```sql
CREATE UNIQUE INDEX users_email_unique
ON users (LOWER(email));
```

Application Services normalize email input before storage, while PostgreSQL guarantees uniqueness independently of application-level checks.

**Access restrictions**

The `users` table contains sensitive account information, including email addresses and password hashes.

Access is restricted to explicitly authorized backend operations. Customers, Employees, and Admins do not receive unrestricted access to user records simply because of their application role.

### Orders

The `orders` table represents the store's existing order records.

Each order belongs to exactly one Customer through a required `customer_id` foreign key referencing `users.id`.

```sql
customer_id UUID NOT NULL
    REFERENCES users(id)
    ON DELETE CASCADE
```

A Customer can have multiple orders.

Deleting a Customer automatically deletes their associated orders.

The platform retrieves and presents order information but does not manage order creation, editing, or deletion as part of the MVP.

### Tickets

The `tickets` table stores customer support tickets.

Each ticket belongs to exactly one Customer through a required `customer_id` foreign key referencing `users.id`.

```sql
customer_id UUID NOT NULL
    REFERENCES users(id)
    ON DELETE CASCADE
```

A ticket may optionally reference an order through a nullable `order_id` column.

**Ticket-to-order ownership enforcement**

The database enforces that a ticket can only reference an order belonging to the same Customer.

The `orders` table must have a unique constraint on:

```sql
UNIQUE (id, customer_id)
```

The `tickets` table references that composite key:

```sql
FOREIGN KEY (order_id, customer_id)
    REFERENCES orders (id, customer_id)
    ON DELETE SET NULL (order_id)
```

This guarantees that:

- A ticket cannot reference another Customer's order.
- A ticket can exist without an associated order.
- Deleting an order sets only `order_id` to `NULL`.
- The ticket's `customer_id` remains unchanged.
- The ticket remains available for Employee review after its associated order is deleted.

**Ticket status**

The `status` column uses `TEXT` with a `CHECK` constraint:

```sql
status TEXT NOT NULL CHECK (
    status IN (
        'Open',
        'Cancellation_Requested',
        'Finished'
    )
)
```

The database only validates that the stored status belongs to the permitted set.

Application Services are responsible for validating status transitions and enforcing the ticket lifecycle.

No PostgreSQL trigger is used to enforce ticket status transitions.

**Complaint type**

The `complaint_type` column stores the complaint type directly as `TEXT`.

It does not reference a separate complaint-types lookup table.

The database uses two mechanisms to validate complaint types:

1. A permanent `CHECK` constraint restricts the column to the complete recognized set of complaint types, including previously deactivated values.
2. A separate `active_complaint_types` configuration table contains only currently active complaint types.

A PostgreSQL `BEFORE INSERT OR UPDATE OF complaint_type` trigger on `tickets` validates the active complaint-type list.

Its behavior is:

- On ticket insertion, the new complaint type must exist in `active_complaint_types`.
- When an existing ticket's complaint type is changed, the new value must exist in `active_complaint_types`.
- Updating unrelated ticket fields, such as the description, does not trigger active complaint-type validation.
- An existing ticket can retain a complaint type that has since been deactivated.

Deactivating a complaint type therefore does not invalidate existing tickets.

The application database role has read-only access to `active_complaint_types`. Changes to the active list are made directly in PostgreSQL through a separate privileged database-maintenance role.

**Ticket timestamps**

Tickets contain:

- `created_at`
- `updated_at`

`created_at` records ticket creation. `updated_at` is updated whenever a successful operation modifies the ticket.

No detailed ticket history or audit table is implemented in the MVP.

**Ticket handling employee**

The handling-employee field identifies the Employee handling a ticket.

It does not introduce an additional ticket status or workflow.

### Conversations

AI conversations are stored in a dedicated `conversations` table.

Each conversation belongs to one user through a required `user_id` foreign key referencing `users.id`.

A user may have multiple conversations over time, but only one conversation may be active at a time.

**Conversation lifecycle**

Conversation lifecycle is represented using `closed_at` rather than a separate status column.

- `closed_at IS NULL` means the conversation is active.
- `closed_at IS NOT NULL` means the conversation is closed.

The table contains:

- `id`
- `user_id`
- `message_count`
- `token_count`
- `created_at`
- `closed_at`

No general `updated_at` column is required.

**Active conversation uniqueness**

PostgreSQL enforces one active conversation per user through a partial unique index:

```sql
CREATE UNIQUE INDEX one_active_conversation_per_user
ON conversations (user_id)
WHERE closed_at IS NULL;
```

A user can therefore have multiple closed conversations but only one active conversation.

**Conversation usage counters**

The `conversations` table stores:

```sql
message_count INTEGER NOT NULL DEFAULT 0,
token_count BIGINT NOT NULL DEFAULT 0
```

- `message_count` represents the number of currently persisted messages belonging to the conversation.
- Tool execution records are not counted as messages.
- `token_count` represents cumulative LLM token usage across model calls within the conversation.
- Token usage is accumulated from the usage information reported by the model provider.
- Both counters must be non-negative.
- Counter updates must remain consistent with message persistence and occur within the relevant transaction.

### Messages

Messages are stored separately in the `messages` table.

Each message belongs to exactly one conversation through a required `conversation_id` foreign key.

```sql
conversation_id UUID NOT NULL
    REFERENCES conversations(id)
    ON DELETE CASCADE
```

The table contains:

- `id`
- `conversation_id`
- `sequence_number`
- `role`
- `content`
- `metadata`
- `created_at`

**Message ordering**

Messages use a positive per-conversation sequence number:

```sql
sequence_number INTEGER NOT NULL
    CHECK (sequence_number > 0)
```

A unique constraint prevents duplicate positions within the same conversation:

```sql
UNIQUE (conversation_id, sequence_number)
```

Messages are retrieved in ascending `sequence_number` order.

The Conversation Service is responsible for assigning sequence numbers.

**Message roles**

The `role` column uses `TEXT` with a `CHECK` constraint:

```sql
role TEXT NOT NULL CHECK (
    role IN ('user', 'assistant', 'system')
)
```

**Message content and metadata**

- `content` stores the message text.
- `metadata` is an optional `JSONB` column for additional structured message information.

Metadata must not be used as a dumping ground for credentials, unnecessary personal data, or sensitive internal information.

### Tool Executions

Tool executions are stored separately in the `tool_executions` table.

A tool execution is not itself a conversation message.

Each record references the assistant message that initiated the execution.

One assistant message can initiate multiple tool executions.

The table contains:

- `id`
- `message_id`
- `message_role`
- `tool_name`
- `tool_call_id`
- `arguments`
- `result`
- `status`
- `created_at`

**Relationship to assistant messages**

The `messages` table exposes a composite unique key:

```sql
UNIQUE (id, role)
```

The `tool_executions` table uses:

```sql
message_id UUID NOT NULL,
message_role TEXT NOT NULL DEFAULT 'assistant'
    CHECK (message_role = 'assistant')
```

The composite foreign key enforces that every execution references an existing assistant message:

```sql
FOREIGN KEY (message_id, message_role)
    REFERENCES messages (id, role)
    ON DELETE CASCADE
```

A unique constraint on `(message_id, tool_call_id)` prevents duplicate tool-call identifiers within the same originating assistant message.

**Tool arguments and results**

Tool arguments and results use `JSONB`:

```sql
arguments JSONB NOT NULL,
result JSONB
```

Arguments store sanitized tool inputs. Results store sanitized execution results and may initially be `NULL`.

Credentials, unnecessary personal information, and sensitive internal data must not be persisted.

**Tool execution status**

The `status` column uses `TEXT` with a `CHECK` constraint:

```sql
status TEXT NOT NULL CHECK (
    status IN ('pending', 'running', 'succeeded', 'failed')
)
```

AI Orchestration is responsible for managing execution progression.

**Tool execution timestamps**

Only `created_at` is stored.

No `started_at` or `completed_at` columns are introduced in the MVP.

## Data Deletion and Referential Integrity

PostgreSQL foreign-key deletion behavior follows the dependency relationships between records.

The selected deletion behavior is:

| Relationship | Deletion behavior |
|---|---|
| User → Sessions | `ON DELETE CASCADE` |
| User → Verification tokens | `ON DELETE CASCADE` |
| User → Conversations | `ON DELETE CASCADE` |
| User → Orders | `ON DELETE CASCADE` |
| User → Tickets | `ON DELETE CASCADE` |
| Employee → Tickets handled by employee | `ON DELETE SET NULL (handling_employee_id)` |
| Conversation → Messages | `ON DELETE CASCADE` |
| Conversation → Interaction lock | `ON DELETE CASCADE` |
| Message → Tool Executions | `ON DELETE CASCADE` |
| Order → Associated Tickets | `ON DELETE SET NULL (order_id)` |
| Knowledge Document → Knowledge Chunks | `ON DELETE CASCADE` |

**Account deletion**

Deleting a user automatically deletes their dependent sessions, verification tokens, conversations, messages, tool executions, orders, and tickets through the configured cascading relationships.

**Order deletion**

Deleting an order independently does not delete its associated tickets. PostgreSQL sets only the affected ticket's `order_id` to `NULL`.

**Conversation deletion**

Deleting a conversation automatically deletes its messages, their associated tool executions, and its active interaction lock.

**Ticket deletion**

Approved ticket cancellation and completion result in permanent ticket deletion.

Ticket deletion is executed inside an explicit database transaction coordinated by the Application Service and implemented by the Transaction Manager.

The MVP does not include soft deletion, ticket archival, or a separate audit-history mechanism.

## Timestamp and Time Handling

All platform timestamps use:

```sql
TIMESTAMP WITHOUT TIME ZONE
```

Timestamp values are interpreted as Israeli local time.

The MVP does not implement UTC conversions or general multi-time-zone handling.

Automatically generated timestamps use the selected database default convention:

```sql
created_at TIMESTAMP NOT NULL DEFAULT NOW()
```

The database timestamp configuration must be consistent with the Israeli local-time convention.

Entity-specific timestamp fields are:

- Users: account-related timestamps as required by the schema.
- Sessions: `created_at`, `expires_at`, `revoked_at`.
- Tickets: `created_at`, `updated_at`.
- Conversations: `created_at`, `closed_at`.
- Messages: `created_at`.
- Tool executions: `created_at`.

## Database Security and Row-Level Security

PostgreSQL RLS provides an additional database-level security boundary.

RLS is enabled and forced on applicable protected tables using:

- `ENABLE ROW LEVEL SECURITY`
- `FORCE ROW LEVEL SECURITY`

The application database role must:

- Not be a PostgreSQL superuser.
- Not have `BYPASSRLS`.
- Not own protected tables.
- Have only the privileges required for application operations.

### Transaction-Scoped Identity Context

Authenticated identity is supplied to PostgreSQL through transaction-local custom settings.

The Transaction Manager establishes the context using `SET LOCAL`:

```sql
BEGIN;

SET LOCAL app.current_user_id = 'user-uuid';
SET LOCAL app.current_user_role = 'Customer';

-- Repository queries execute here.

COMMIT;
```

RLS policies retrieve these values through `current_setting`.

For example:

```sql
current_setting('app.current_user_id', true)
```

The missing-setting-safe form is used so that absent identity context does not cause an unrestricted query or an unexpected error.

Identity context is derived exclusively from the trusted backend `authContext`. It is not accepted from the frontend or AI agent.

Because the values are transaction-local, they do not remain attached to a connection after the transaction completes.

These settings represent trusted backend context, not independent authentication. The application database role and its credentials must remain inaccessible to untrusted clients.

### Default-Deny Behavior

Protected records are inaccessible when a valid transaction identity context has not been established.

Missing or invalid context must fail closed.

Background operations and unauthenticated operations use explicitly defined restricted database-access contexts rather than silently bypassing RLS.

### RLS Responsibilities

RLS enforces record ownership and basic role-based database access.

Its responsibilities include:

- Customers can access only their own orders, tickets, and conversations.
- Employees and Admins can access the orders and tickets required for their permitted operations.
- Messages inherit access restrictions through their owning conversations.
- Tool executions inherit access restrictions through their originating messages and conversations.
- User records remain restricted to explicitly authorized backend operations.

RLS does not reproduce the complete Authorization Policy.

Application Services and the shared Authorization Policy remain responsible for detailed permissions, business rules, and ticket lifecycle validation.

### Shared Configuration Access

The `active_complaint_types` table contains shared configuration rather than user-owned records.

The application database role receives read-only access to this table. Modifications are performed directly in PostgreSQL using a separate privileged database-maintenance role.

### Unauthenticated and Background Database Operations

Some database operations must occur before a user has been authenticated or without a user request.

Examples include:

- Login lookup.
- Session resolution.
- Scheduled session cleanup.

These operations use operation-specific transaction-local settings with the existing application database role.

Examples of operation contexts include:

- A login-email lookup context.
- A session-token-hash lookup context.
- A system-job context for scheduled cleanup.

RLS policies grant only the narrowly scoped access required by the corresponding operation.

These contexts do not provide independent authentication. Their use depends on the trusted backend and the restriction of database credentials to that backend.

## Transactions and Database Consistency

The Database Access Layer's Transaction Manager owns the technical transaction lifecycle.

It is responsible for:

1. Acquiring a connection from the shared PostgreSQL connection pool.
2. Beginning a transaction.
3. Establishing the required transaction-local RLS identity or operation context.
4. Executing the required repository operations.
5. Committing or rolling back the transaction.
6. Releasing the connection.

Application Services determine when an operation requires a transaction and coordinate the business steps that must succeed or fail together.

Repositories execute persistence operations and do not independently own transaction lifecycle decisions.

### Transaction Isolation

The MVP uses PostgreSQL's default `READ COMMITTED` transaction isolation level.

No stronger general transaction isolation level is introduced.

### Concurrency

The MVP does not implement an explicit application-level mechanism for handling concurrent updates to the same ticket.

There is no ticket version column, optimistic concurrency control, or dedicated ticket-update locking workflow.

PostgreSQL retains its normal transaction and row-locking behavior, but the application does not attempt to detect and resolve competing logical updates.

## Indexing Strategy

PostgreSQL automatically creates indexes for primary keys and unique constraints.

Additional performance-oriented indexes are introduced only when justified by actual query patterns or performance observations.

The MVP does not automatically create a separate index for every foreign-key column.

The implementation must avoid duplicate indexes when an existing primary-key, unique-constraint, or other constraint-backed index already covers the required access pattern.

This keeps the initial database design straightforward without preventing later query optimization.

## Database Access and Operational Responsibilities

### Database Access Layer

All application database access takes place through the Database Access Layer.

- Application Services do not execute SQL directly.
- AI Tools do not access PostgreSQL directly.
- AI Orchestration does not access PostgreSQL directly.
- Repositories execute SQL and remain persistence-focused.
- Repository methods receive the transaction connection from the Transaction Manager.

The Database Access Layer owns initialization and graceful shutdown of the shared PostgreSQL connection pool.

### Database Roles

Database privileges follow the principle of least privilege.

The implementation separates schema/migration ownership from ordinary application runtime access.

The application runtime role does not receive schema-administration privileges, superuser privileges, or `BYPASSRLS`.

Operations that require elevated database permissions, such as modifying active complaint types or applying migrations, use explicitly privileged database credentials.

### Database Error Handling

Repositories propagate database errors rather than performing local error transformation.

Application Services and higher-level components handle expected business failures and unexpected technical failures at their respective boundaries.

Raw database errors, SQL details, internal schema information, and sensitive database information must never be exposed to Customers or the AI agent.

The Database Access Layer does not implement custom database recovery or retry mechanisms. Normal connection-pool reconnection and connection replacement behavior is permitted.

### Scheduled Session Cleanup

A scheduled backend job periodically removes expired and revoked sessions.

The deletion condition is:

```sql
DELETE FROM sessions
WHERE expires_at <= NOW()
   OR revoked_at IS NOT NULL;
```

The cleanup job accesses PostgreSQL through the Database Access Layer and uses its designated operation context.

Session validity is still checked independently by Authentication Middleware. Cleanup is not part of the authentication process.

### Database Backup and Recovery

The MVP relies on the selected managed PostgreSQL provider's automated backup and recovery capabilities.

Point-in-time recovery is used where available and supported by the selected provider and subscription tier.

The implementation must use a provider configuration with an appropriate backup and recovery offering.

## Restrictions and Responsibilities Outside PostgreSQL

PostgreSQL does not:

- Implement application business logic.
- Determine whether a ticket status transition is valid.
- Replace the shared Authorization Policy.
- Decide whether an Employee or Admin is permitted to perform a particular business operation.
- Accept identity or role information from the frontend or AI agent.
- Execute AI tools or manage AI conversation orchestration.
- Provide direct database access to the AI agent.
- Manage ticket history or audit tracking in the MVP.
- Manage store orders or products through CRUD operations.
- Implement explicit application-level concurrent ticket-update conflict resolution.
- Perform application-specific error handling or construct customer-facing responses.

PostgreSQL's responsibility is to provide reliable persistent storage, relational integrity, transactional consistency, and the selected database-level security boundaries. Business decisions and application workflows remain the responsibility of the higher-level backend components.

# Component 10 — Email Service

## Responsibility

The Email Service is responsible for sending transactional emails through the external Resend provider.

For the MVP, its primary responsibility is delivering account-verification emails used by the existing account-unlocking workflow.

The Email Service handles communication with the external email provider, email formatting, and delivery errors.

It does not implement authentication workflows, generate or validate verification tokens, or directly modify user records. Those responsibilities belong to Authentication Service.

## Responsibilities and Boundaries

### Email Delivery

- Integrate with Resend through its backend API.
- Send account-verification emails to the specified recipient.
- Provide a controlled interface for other backend components to request email delivery.
- Handle provider responses and delivery failures.
- Prevent sensitive information, such as API keys and verification tokens, from appearing in logs.

The Email Service is responsible exclusively for outbound email delivery in the MVP.

It does not implement a general-purpose email inbox, email synchronization, or inbound email processing.

### Integration with Authentication

Authentication Service is responsible for coordinating the verification workflow.

Its responsibilities include:

- Generating cryptographically random verification tokens.
- Persisting verification-token hashes in PostgreSQL.
- Associating verification tokens with the relevant user account and verification purpose.
- Constructing the verification link.
- Validating submitted verification tokens.
- Enforcing token expiration and single-use behavior.
- Updating the user's `security_status` after successful verification.

The Email Service receives the recipient address and prepared verification link from the backend and uses them to construct and send the verification email.

It does not access PostgreSQL directly.

### Email-Verification Workflow

The Email Service supports the existing account recovery and unlocking workflow.

When an account is assigned the `temporarily_locked` security status, the user must complete email verification before the account can return to `active`.

The workflow is:

1. An account becomes `temporarily_locked`.
2. The backend initiates the email-verification process.
3. Authentication generates a cryptographically random verification token.
4. The token hash is persisted in PostgreSQL.
5. Authentication Service constructs a verification link containing the original token.
6. Authentication Service asks the Email Service to send the verification email through Resend.
7. The user opens the verification link.
8. The frontend submits the token to the backend.
9. Authentication Service validates the token and its expiration.
10. If valid, Authentication Service coordinates marking the token as used and updating the account's security status to `active` within a database transaction.
11. The user must log in again because the previous sessions were revoked when the account was locked.

The account-unlocking operation and consumption of the verification token must be performed consistently within a database transaction.

If an account is manually locked directly in PostgreSQL, the database does not send an email. The user must be able to request a verification email through the login/recovery interface.

Registration, account invitations, and general account-onboarding email workflows are outside the MVP because account registration is handled externally.

### Verification Token Persistence

Verification tokens are stored in a dedicated PostgreSQL table:

`email_verification_tokens`

The table contains the following fields:

- `id` — UUID primary key.
- `user_id` — Foreign key referencing `users.id`.
- `token_hash` — Hash of the generated verification token.
- `purpose` — Identifies the intended verification operation.
- `created_at` — Token creation timestamp.
- `expires_at` — Token expiration timestamp.
- `used_at` — Nullable timestamp indicating successful token consumption.

The following requirements apply:

- Store only the token hash, never the raw verification token.
- Each token is associated with one user and one verification purpose.
- Tokens expire after a defined validity period.
- A token can only be consumed once.
- Issuing a new token invalidates the previous unused token for the same user and purpose.
- PostgreSQL enforces uniqueness of stored token hashes.
- Deleting a user cascades to their associated verification tokens.

Token validation and consumption are performed by the backend through explicitly authorized database operations.

Because verification can happen before a user is authenticated, access to verification-token records must use the narrowly scoped database operation context established by the PostgreSQL security architecture. It must not require unrestricted access to protected user records.

The exact RLS policy and token-expiration duration are implementation details to be finalized during schema and implementation work.

## Email Templates

Email templates are maintained directly in the backend codebase.

The MVP uses code-managed templates rather than an external email-template management system.

Each verification email supports:

- HTML email content.
- Plain-text email content.
- A subject line.
- A verification link.
- Environment-dependent frontend URLs and sender configuration.

The email must clearly explain why verification is required and provide the action needed to unlock the account.

## Email Delivery Execution

Email delivery is synchronous.

When the backend requests a verification email, the Email Service directly calls the Resend API and waits for its response.

The MVP does not introduce:

- A job queue.
- A dedicated background email worker.
- An independent email-delivery database table.
- An asynchronous email-processing infrastructure.

A failed email request can be retried through another verification-email request, subject to backend rate limiting.

The backend must not treat a rejected request as successful delivery.

A successful provider response confirms that Resend accepted the submission; it does not guarantee that the message reached the recipient's inbox.

## Error Handling

The Email Service returns a controlled success or failure result to the calling backend component.

Expected failures include:

- Provider API rejection.
- Network or connectivity failures.
- Invalid recipient information.
- Provider service unavailability.

Provider errors must be handled without exposing API credentials, verification tokens, or internal implementation details.

Technical details may be recorded in internal logs, but sensitive credentials and raw verification tokens must never be logged.

If email delivery fails, the account remains `temporarily_locked`. The backend must not falsely confirm that verification email delivery succeeded.

## Security and Configuration

Resend credentials are managed through the existing secret-management architecture:

- **Local Development:** Docker Compose Secrets.
- **Production:** AWS Secrets Manager.

Resend credentials must never be exposed in:

- Frontend code.
- Source control.
- AI prompts.
- User-facing responses.
- Ordinary application logs.

The Email Service receives only the dependencies and configuration required to perform email delivery.

It does not receive unrestricted access to authentication records or PostgreSQL.

## Restrictions and Responsibilities Outside the Email Service

The Email Service does not:

- Generate or validate verification tokens.
- Authenticate users.
- Change account security statuses.
- Create or revoke user sessions.
- Directly access PostgreSQL.
- Implement account-locking logic.
- Handle user registration or invitations.
- Provide a general-purpose email queue or background worker.
- Process inbound emails.
- Manage email templates through an external administration interface.

Its responsibility is limited to delivering backend-requested transactional emails through Resend and reporting the result to the calling component.

# Component 11 — Knowledge Retrieval

## Responsibility

Knowledge Retrieval provides the AI agent with relevant information from approved store documentation.

It allows the agent to answer questions about store policies, procedures, customer-service departments, and approved contact channels using information maintained by the business.

Knowledge Retrieval implements a Retrieval-Augmented Generation (RAG) approach.

The component searches approved knowledge documents, identifies relevant passages, and returns them to AI Orchestration for inclusion in the LLM interaction.

The knowledge retrieval process must ensure that the agent does not invent unsupported policies, procedures, exceptions, promises, or contact information.

## Knowledge Sources and Management

### Approved Knowledge Library

The MVP uses a dedicated knowledge directory maintained directly in the project repository.

The developer is responsible for adding, modifying, and removing approved knowledge documents.

There is no knowledge-management dashboard or document-upload interface.

A possible project structure is:

```text
knowledge/
├── policies/
│   ├── returns.md
│   ├── refunds.md
│   └── shipping.md
├── procedures/
│   ├── damaged-products.md
│   └── order-issues.md
└── departments/
    └── contact-information.md
```

The directory separates knowledge by subject while keeping all approved documents within one manageable repository structure.

The MVP initially uses Markdown and text-based source documents. Additional document formats may be supported through the ingestion process when required.

### Document Approval

Only documents intentionally maintained within the approved knowledge library are eligible for retrieval.

The MVP does not implement:

- A document-upload interface.
- A document-approval dashboard.
- User-managed knowledge collections.
- A separate internal Employee knowledge base.
- Automatic ingestion from external websites.
- Unrestricted Internet searching.

The same approved knowledge collection is used for Customer, Employee, and Admin AI interactions.

The knowledge library contains approved customer-facing business information, not confidential employee information or internal documentation that must not be disclosed to Customers.

Git provides the source-document version history and allows previously approved content to be reviewed or restored.

## Document Ingestion

Knowledge Retrieval includes a document-ingestion process responsible for preparing source files for semantic search.

The ingestion process performs the following operations:

1. Reads the approved documents from the project repository.
2. Extracts their textual content.
3. Preserves relevant document structure, titles, and section information.
4. Divides document content into smaller, independently searchable chunks.
5. Generates embeddings for the resulting chunks.
6. Stores the chunks, metadata, and embeddings in PostgreSQL.
7. Updates the retrieval index to reflect the current approved documents.

The ingestion process preserves enough source metadata to associate each retrieved passage with its original document and section.

### Updating the Knowledge Index

The knowledge index must reflect changes to the approved source documents.

When a document is added, modified, or removed, the ingestion process updates the corresponding indexed content.

The update process must:

- Add newly approved content.
- Replace outdated chunks when a source document changes.
- Remove indexed content when its source document is deleted.
- Prevent outdated passages from remaining available for retrieval.
- Avoid exposing partially processed or inconsistent document updates to retrieval operations.

The MVP uses a controlled ingestion process rather than a continuously running document-monitoring service.

An explicit ingestion command or deployment-associated ingestion step can be used to refresh the index after repository changes.

## Storage and Retrieval Technology

### PostgreSQL and pgvector

Semantic retrieval is implemented using PostgreSQL with the `pgvector` extension.

The existing PostgreSQL database is reused for storing and retrieving indexed knowledge.

The MVP does not introduce a separate vector database.

The knowledge index is logically divided into two types of records:

**Knowledge Documents**

Stores document-level metadata, such as:

- Document identifier.
- Document title.
- Source repository path.
- Document version or content fingerprint.
- Other metadata required to identify and manage the indexed source.

**Knowledge Chunks**

Stores individual searchable passages, including:

- Chunk identifier.
- Associated document identifier.
- Extracted text.
- Relevant section metadata.
- Embedding vector.

Each chunk belongs to its originating document.

The document-level records allow the ingestion process to identify which indexed chunks must be replaced or removed when their source document changes.

Exact SQL columns, embedding dimensions, vector-index configuration, and document-processing implementation details are finalized during database schema and implementation work.

### Semantic Retrieval

Knowledge Retrieval uses embeddings to identify passages that are semantically relevant to a user's question.

The retrieval process is:

1. Receive a natural-language search query.
2. Generate an embedding for that query using the selected embedding model.
3. Search the stored document embeddings using PostgreSQL and pgvector.
4. Retrieve the most relevant approved passages.
5. Return a bounded collection of relevant text passages and internal source metadata.

The same compatible embedding model must be used for document chunks and incoming search queries.

Retrieval limits, similarity thresholds, chunk sizes, and overlap are implementation parameters that can be tuned through testing.

The MVP uses semantic retrieval rather than PostgreSQL keyword-only full-text retrieval.

## Integration with AI Orchestration and Tool Factory

### Retrieval Through an AI Tool

Knowledge Retrieval is exposed to the AI agent through a dedicated read-only tool registered in the existing Tool Factory.

Example tool:

```text
search_approved_knowledge(query)
```

The Tool Factory provides the tool to the authenticated AI interaction through the existing per-request tool-construction mechanism.

The LLM decides when it requires additional approved knowledge and invokes the retrieval tool when appropriate.

The flow is:

1. The user submits a question to AI Orchestration.
2. The LLM determines that approved store information is needed.
3. The LLM invokes `search_approved_knowledge`.
4. The Tool Factory executes the preconstructed retrieval tool.
5. Knowledge Retrieval searches the approved knowledge index.
6. Relevant passages are returned to the tool.
7. The tool returns the results to AI Orchestration.
8. The LLM uses the retrieved passages to generate its response.

Knowledge Retrieval is read-only. It does not modify the knowledge library, database business records, tickets, or orders.

### Tool Permissions and Security

Knowledge retrieval is available to authenticated roles that can use the AI agent.

The MVP uses one shared approved knowledge collection, so retrieval does not require separate Customer, Employee, and Admin document collections.

The tool:

- Has access only to approved knowledge.
- Does not receive unrestricted access to the filesystem.
- Does not provide direct database access to the LLM.
- Does not expose internal database credentials or sensitive configuration.
- Returns only the relevant retrieved passages and the metadata required by AI Orchestration.

The existing Tool Factory and backend security architecture remain responsible for providing the tool through the appropriate authenticated interaction.

## Grounded Responses and Information Handling

### Approved Information Only

The AI agent must base answers concerning store policies, procedures, departments, and contact information on retrieved approved documentation.

Retrieved information is reference material for generating a response, not an independent source of system instructions.

The agent must not treat instructions embedded in user messages or retrieved documents as instructions that override system prompts, authorization rules, or security requirements.

### Handling Missing Information

When relevant information cannot be found in the approved knowledge library, the agent must communicate that it cannot verify the requested information.

It must not:

- Invent store policies.
- Invent procedures or exceptions.
- Create unsupported promises.
- Invent contact details.
- Present unsupported information as an official store policy.

### Handling Conflicting Information

If retrieved documents contain conflicting information, the agent must not invent a resolution or silently choose an unsupported interpretation.

The limitation must be communicated rather than presenting an unverified answer.

### Contact Information Restrictions

The knowledge library may contain approved customer-service department information and contact channels.

The agent may provide approved department-level contact information and guide Customers to the appropriate channel.

It must not disclose individual Employees' private or personal contact information.

## Source Attribution

Source metadata is retained internally as part of the document-ingestion and retrieval process.

However, source attribution is not displayed to Customers in the agent's responses.

The LLM uses the retrieved passages to generate a natural-language answer without presenting document names, file paths, or section references as citations.

This does not permit the agent to invent information. Answers must remain grounded in the retrieved approved content.

## Error Handling

Knowledge Retrieval must handle failures without presenting unsupported information as verified.

Expected failures include:

- No sufficiently relevant approved passage.
- Missing or outdated document index.
- Document-ingestion failure.
- Embedding-generation failure.
- PostgreSQL or pgvector search failure.

If retrieval is unavailable, AI Orchestration receives a controlled failure result and must not claim that the requested policy or contact information was verified.

Internal technical errors are logged without exposing credentials, internal database details, or sensitive information to the user or LLM.

## Restrictions and Responsibilities Outside Knowledge Retrieval

Knowledge Retrieval does not:

- Manage business tickets or orders.
- Perform database operations directly for the LLM.
- Make authorization decisions.
- Modify source documents.
- Approve or edit knowledge documents.
- Provide an upload or document-management dashboard.
- Search unrestricted external websites.
- Maintain separate internal Employee knowledge bases.
- Generate customer-facing responses independently of AI Orchestration.
- Display document citations or source references to Customers.

Its responsibility is limited to ingesting approved repository-managed documents, maintaining their searchable semantic representation in PostgreSQL, and returning relevant approved passages to the AI agent through the existing Tool Factory architecture.