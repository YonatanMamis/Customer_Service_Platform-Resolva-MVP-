

# Authentication and Session Management

## 1. Purpose

This document defines the authentication and session-management architecture for the Resolva MVP.

It establishes how users authenticate, how authenticated sessions are created and maintained, how trusted identity information is established and propagated through the backend, and how account security incidents are handled.

The authentication system is responsible for establishing and maintaining the identity of authenticated users.

It does not determine what business operations users are permitted to perform. Authorization is handled separately through the shared Authorization Policy and Application Services.

The design prioritizes:

- Server-side control over authenticated identity.
- Secure session creation, validation, expiration, and revocation.
- Isolation between authenticated users and requests.
- Centralized account security enforcement.
- Compatibility with PostgreSQL Row-Level Security.
- Integration with AI Orchestration and request-scoped AI tools.

## 2. Architectural Decisions

The following decisions are authoritative for the MVP.

| Area | Decision |
|---|---|
| Authentication mechanism | Server-side sessions |
| Session identifier | Cryptographically random opaque identifier |
| Session storage | PostgreSQL |
| Browser session storage | Secure HttpOnly cookie |
| JWT authentication | Not used |
| Trusted identity | Server-created `authContext` |
| Identity propagation | Request-scoped |
| Account security states | `active`, `temporarily_locked` |
| Password hashing | Argon2id |
| Email delivery | Resend |
| Email verification tokens | Random, single-use tokens stored as hashes |
| Session revocation | Individual or global |
| Role assignment | External to the MVP |
| Registration | External to the MVP |
| Account deletion | Hard deletion |
| Database identity context | Transaction-scoped PostgreSQL context |

Authentication and session management are divided into three modules:

1. Authentication Middleware
2. Authentication Service
3. Session Service

Email delivery is delegated to the Email Service.

## 3. Component Responsibilities

### 3.1 Authentication Middleware

Location:

`backend/authentication/authenticationMiddleware.ts`

The Authentication Middleware validates the current request's session and establishes its trusted authentication context.

Responsibilities:

- Extract the session identifier from the session cookie.
- Call `SessionService.validateSession()`.
- Verify that the session exists, is valid, and has not expired or been revoked.
- Verify that the associated account exists and is active.
- Obtain the authenticated user's identity and role from server-side records.
- Construct and attach `req.authContext`.
- Reject unauthenticated or locked requests before they reach protected functionality.

The middleware must not:

- Authenticate credentials.
- Create or revoke sessions directly.
- Accept identity information from the frontend.
- Accept identity information supplied by an AI model.
- Implement business authorization.
- Determine resource ownership.

The middleware establishes identity, not permission.

### 3.2 Authentication Service

Location:

`backend/authentication/authenticationService.ts`

The Authentication Service coordinates authentication-related operations.

Responsibilities:

- Verify login credentials.
- Coordinate session creation after successful authentication.
- Coordinate session revocation during logout.
- Generate email verification tokens.
- Persist verification-token hashes and associated metadata.
- Invalidate previously issued unused verification tokens when issuing a replacement.
- Validate verification tokens.
- Coordinate account unlocking.
- Coordinate security-related account operations.

The Authentication Service does not:

- Implement low-level session persistence.
- Directly execute SQL queries.
- Implement session validation middleware.
- Send email directly through Resend.
- Implement authorization policies.

It delegates session operations to the Session Service and email delivery to the Email Service.

### 3.3 Session Service

Location:

`backend/authentication/sessionService.ts`

The Session Service owns the lifecycle and persistence of authenticated sessions.

Responsibilities:

- Create new sessions.
- Generate unpredictable session identifiers.
- Persist session records securely.
- Validate existing sessions.
- Retrieve the associated account's identity and security status.
- Validate stored session security characteristics.
- Revoke individual sessions.
- Revoke all sessions belonging to an account.
- Expire sessions.
- Clean up expired session records.

The Session Service is called directly by Authentication Middleware during request validation.

The Authentication Service calls it when creating or revoking sessions.

It does not implement credential authentication or email verification.

### 3.4 Email Service

Location:

`backend/email/emailService.ts`

The Email Service abstracts communication with Resend.

Responsibilities:

- Send email verification messages.
- Send account-unlock verification messages.
- Handle email-provider failures.
- Return controlled delivery outcomes to the Authentication Service.

The Email Service must not:

- Generate authentication tokens.
- Validate verification tokens.
- Unlock accounts.
- Create or revoke sessions.
- Make authorization decisions.

The Authentication Service owns verification logic; the Email Service only handles delivery.

## 4. Account Model and Security State

Every account has a security status.

The supported values are:

| Status | Meaning |
|---|---|
| `active` | The account can authenticate and use permitted application functionality. |
| `temporarily_locked` | The account is blocked from authentication and protected application functionality until successfully verified. |

The security status is stored in PostgreSQL and is authoritative.

The frontend must never determine or override this value.

### 4.1 Active Accounts

An account with `security_status = active` may authenticate if its credentials are valid.

Existing sessions remain valid only while:

- The session exists.
- The session has not expired.
- The session has not been revoked.
- The associated account remains active.
- Session security validation succeeds.

### 4.2 Temporarily Locked Accounts

An account becomes temporarily locked when:

- An authorized manual database operation changes its security status.
- Session security-characteristic validation detects a mismatch.

When an account is locked:

1. Its `security_status` changes to `temporarily_locked`.
2. All existing sessions belonging to the account are revoked.
3. New login attempts are rejected.
4. Existing authenticated requests are rejected.
5. AI conversations and protected business operations cannot continue.
6. The account must complete email verification before it can become active again.

The account-status change and global session revocation must occur atomically within a database transaction.

No existing session may remain usable after the lock operation commits.

### 4.3 Unlocking an Account

An account can be unlocked through the email verification process.

The user requests an unlock verification email.

After successful token validation:

1. The verification token is marked as consumed.
2. The account security status changes to `active`.
3. The unlock operation commits transactionally.
4. The user must authenticate again.

Unlocking an account does not restore previously revoked sessions.

A new session is created only after successful authentication.

## 5. Registration and Account Provisioning

Registration and role assignment are outside the MVP.

Accounts are provisioned externally by the business's authorized team.

The MVP does not implement:

- Public registration.
- Customer self-registration.
- Employee self-registration.
- Admin self-registration.
- User-selected roles.
- Role modification through the application.

Each account must already have a valid role assigned in PostgreSQL before it can authenticate.

Supported roles:

- `Customer`
- `Employee`
- `Admin`

The role stored in the database is authoritative.

The frontend cannot supply or change a user's role.

Changing an account's role is an externally managed account operation, not a normal application feature.

## 6. Credential Management

### 6.1 Password Storage

Passwords must never be stored in plaintext.

The backend uses Argon2id to hash passwords before persistence.

The database stores:

- Account identifier.
- Email address.
- Password hash.
- Assigned role.
- Security status.
- Other required account metadata.

The plaintext password must never be:

- Logged.
- Included in an AI prompt.
- Returned in an API response.
- Stored in session records.
- Included in application error messages.

Password hashing parameters must follow current Argon2id security recommendations and be configurable.

### 6.2 Login Attempts

Login requests are processed exclusively by the backend.

The backend must:

1. Validate the request structure.
2. Apply rate limiting.
3. Retrieve the account using the supplied email address.
4. Verify the password against the stored hash.
5. Check the account's security status.
6. Create a session only if authentication succeeds.

Invalid credentials must produce a generic authentication error.

The response must not reveal whether an email address belongs to an existing account.

An account with `temporarily_locked` status must not receive a new authenticated session.

The login endpoint must not return the user's trusted role or other unnecessary account information.

## 7. Session Management

### 7.1 Session Identifier

The application uses an opaque, cryptographically random session identifier.

The session identifier must:

- Be generated using a cryptographically secure random number generator.
- Contain at least 256 bits of entropy.
- Be unpredictable.
- Not contain user IDs, roles, or other meaningful information.

The raw session identifier is delivered to the browser through a secure cookie.

Only a cryptographic hash of the session identifier is stored in PostgreSQL.

This limits the usefulness of a database compromise involving session records.

### 7.2 Session Cookie

The session cookie uses the following attributes:

| Attribute | Configuration |
|---|---|
| `HttpOnly` | `true` |
| `Secure` | `true` |
| `SameSite` | `Strict` |
| `Path` | `/` |
| `Domain` | Omitted unless deployment requirements demand otherwise |
| Expiration | Controlled by server-side session expiration |

The cookie must not be accessible to frontend JavaScript.

The browser sends it automatically with applicable requests.

The frontend never reads, generates, or modifies the session identifier.

### 7.3 Session Lifetime

The MVP uses two expiration limits:

- Idle timeout: 30 minutes.
- Absolute session lifetime: 7 days.

A session becomes invalid when either limit is exceeded.

The idle expiration is extended after successful authenticated activity.

The absolute expiration is fixed at session creation and cannot be extended by activity.

These values are initial MVP defaults and should be configurable through backend configuration.

Session expiration is enforced by the backend, not the frontend.

### 7.4 Session Rotation

A new session identifier must be generated after successful authentication.

The identifier must never be reused from an unauthenticated session.

When a user successfully authenticates:

1. Any existing pre-authentication session identifier is invalidated.
2. A new session identifier is generated.
3. A new server-side session record is created.
4. The new identifier is issued through the secure session cookie.

This prevents session fixation.

### 7.5 Session Persistence

Each session record contains the information required for validation and revocation.

Conceptually:

| Field | Purpose |
|---|---|
| `id` | Internal session record identifier |
| `session_token_hash` | Hash of the browser's session identifier |
| `user_id` | Associated account |
| `created_at` | Session creation timestamp |
| `last_activity_at` | Most recent successful authenticated activity |
| `expires_at` | Absolute expiration timestamp |
| `revoked_at` | Revocation timestamp, nullable |
| `user_agent_fingerprint` | Normalized browser/device characteristics |
| `ip_network_fingerprint` | Network characteristics recorded at creation |

The exact database representation will be finalized during implementation.

The raw session identifier must never be persisted.

### 7.6 Session Security Characteristics

At session creation, the backend records:

- A normalized User-Agent fingerprint.
- An IP network fingerprint.

For the MVP, the User-Agent fingerprint consists of stable browser family, major version, operating-system family, and device class.

The IP network fingerprint uses the originating address's network prefix rather than retaining the complete IP address as the comparison value.

For IPv4, use a `/24` network prefix.

For IPv6, use a `/56` network prefix.

On each authenticated request, the backend compares the current characteristics with those recorded at session creation.

**Decision:** A mismatch in either fingerprint is treated as a security anomaly.

When a mismatch is detected:

1. The current request is rejected.
2. The associated account is temporarily locked.
3. All account sessions are revoked.
4. The account must complete email verification to regain access.

This is intentionally strict for the MVP.

It can create false positives for users whose network or browser characteristics change legitimately. The behavior is therefore documented as a security trade-off rather than treated as a perfect device-identification mechanism.

The application must not claim that these fingerprints prove the physical identity of a device or user.

### 7.7 Session Validation

Every protected HTTP request must pass through Authentication Middleware.

The validation process is:

1. Extract the session cookie.
2. Hash the supplied session identifier.
3. Retrieve the matching session record.
4. Verify that the session has not been revoked.
5. Verify that the session has not exceeded its absolute expiration.
6. Verify that its idle timeout has not been exceeded.
7. Retrieve the associated account.
8. Verify that the account exists.
9. Verify that the account security status is `active`.
10. Compare current security characteristics with the stored fingerprints.
11. Update session activity after successful validation.
12. Return the trusted identity information to Authentication Middleware.

If validation fails, the request must not reach protected application functionality.

A security-characteristic mismatch triggers the account-locking procedure rather than merely invalidating the current session.

### 7.8 Session Revocation

The Session Service supports two revocation operations.

**Individual revocation**

Used for normal logout.

The specified session is marked as revoked and can no longer authenticate requests.

**Global revocation**

Used for account locking and other authorized account-security operations.

All sessions belonging to the account are revoked.

Global revocation must be atomic with the associated account-security change.

Revoked session records may be retained temporarily for operational purposes before cleanup.

## 8. Trusted Authentication Context

### 8.1 Establishing `authContext`

Authentication Middleware creates a trusted authentication context after successful session validation.

The context contains:

```typescript
interface AuthContext {
  userId: string;
  role: "Customer" | "Employee" | "Admin";
}
```

The values are obtained exclusively from server-side database records.

They must never be obtained from:

- Frontend request bodies.
- Query parameters.
- Frontend-supplied headers.
- LLM messages.
- AI tool arguments.
- Client-side role state.

The middleware attaches the context to the current Express request:

```typescript
req.authContext = {
  userId: session.userId,
  role: session.role
};
```

The context is request-scoped.

It must not be stored in shared global variables, singleton mutable state, or shared service instances.

### 8.2 Propagation Through the Backend

The trusted context is propagated internally to the components that require it.

For dashboard requests:

```text
HTTP Request
    |
Authentication Middleware
    |
req.authContext
    |
Controller
    |
Application Service
    |
Authorization Policy
    |
Database Access Layer
```

For AI requests:

```text
HTTP Request
    |
Authentication Middleware
    |
req.authContext
    |
AI Orchestration
    |
Tool Factory
    |
Request-Scoped Tool
    |
Application Service
    |
Authorization Policy
    |
Database Access Layer
```

AI Orchestration may pass the trusted context to the Tool Factory.

The Tool Factory injects it into the appropriate request-scoped tools.

The LLM never receives the context.

Authentication Middleware does not perform operation-level authorization. That responsibility remains with Application Services.

### 8.3 Context Lifetime

The authentication context exists only for the duration of the associated backend request or interaction.

It must not be persisted as conversation data.

It must not be attached to LLM messages.

It must not be reused across requests or authenticated users.

## 9. Authentication Flows

### 9.1 Login Flow

```mermaid
sequenceDiagram
    participant Browser
    participant API
    participant Auth as Authentication Service
    participant Session as Session Service
    participant DB as PostgreSQL

    Browser->>API: Submit email and password
    API->>Auth: authenticate(credentials)
    Auth->>DB: Retrieve account
    DB-->>Auth: Account and password hash
    Auth->>Auth: Verify password and account status

    alt Credentials invalid or account locked
        Auth-->>API: Authentication failure
        API-->>Browser: Generic error
    else Authentication successful
        Auth->>Session: createSession(account)
        Session->>DB: Persist session record
        DB-->>Session: Session created
        Session-->>Auth: Raw session identifier
        Auth-->>API: Authentication success
        API-->>Browser: Set-Cookie and success response
    end
```

Detailed process:

1. The browser submits login credentials over HTTPS.
2. Express validates the request and applies rate limiting.
3. Authentication Service retrieves the account.
4. Authentication Service verifies the password.
5. Authentication Service verifies that the account is active.
6. Session Service generates a new random session identifier.
7. Session Service stores the session-token hash and security characteristics.
8. The raw identifier is returned internally to Authentication Service.
9. Express issues the session cookie.
10. The browser uses the cookie for subsequent requests.

No session is created if authentication fails.

### 9.2 Authenticated Request Flow

```mermaid
sequenceDiagram
    participant Browser
    participant API
    participant Middleware as Authentication Middleware
    participant Session as Session Service
    participant DB as PostgreSQL
    participant Controller

    Browser->>API: Protected request + session cookie
    API->>Middleware: Authenticate request
    Middleware->>Session: validateSession(sessionId, characteristics)
    Session->>DB: Validate session and account
    DB-->>Session: Session and account records

    alt Session invalid or account locked
        Session-->>Middleware: Validation failure
        Middleware-->>API: Reject request
        API-->>Browser: 401 or 403
    else Session valid
        Session-->>Middleware: Trusted identity
        Middleware->>Middleware: Create authContext
        Middleware->>Controller: Continue request
        Controller-->>Browser: Application response
    end
```

The frontend does not need to submit a user ID or role.

The backend establishes identity from the session record.

### 9.3 Logout Flow

Logout revokes the current authenticated session.

Process:

1. Browser sends a logout request with its session cookie.
2. Authentication Middleware validates the session.
3. Authentication Service requests individual session revocation.
4. Session Service marks the session as revoked.
5. The backend clears the session cookie.
6. The browser returns to the unauthenticated state.

Logout does not revoke other sessions belonging to the same account.

A logout request must also clear the browser cookie when the server-side session has already expired or been revoked.

### 9.4 Account Locking Flow

```mermaid
flowchart TD
    A[Security anomaly detected] --> B[Reject current request]
    B --> C[Begin database transaction]
    C --> D[Set account security_status to temporarily_locked]
    D --> E[Revoke all account sessions]
    E --> F[Commit transaction]
    F --> G[Block authenticated functionality]
    G --> H[User requests verification email]
    H --> I[Complete email verification]
    I --> J[Set account security_status to active]
    J --> K[User logs in again]
    K --> L[Create new session]
```

The same locking procedure is used for manual security locking.

A locked account cannot continue using an existing session.

The account's previous sessions remain revoked even after the account becomes active again.

### 9.5 Email Verification and Account Unlock Flow

Email verification is used to prove control of the account's registered email address before unlocking it.

The process is:

1. User requests an unlock verification email.
2. Authentication Service verifies that the account is eligible for verification.
3. Authentication Service generates a cryptographically random verification token.
4. The token hash and associated metadata are persisted.
5. Previously issued unused tokens for the same verification purpose are invalidated.
6. Email Service sends the verification link through Resend.
7. User opens the verification link.
8. Frontend submits the token to the backend.
9. Authentication Service validates its hash, expiration, purpose, and unused state.
10. Authentication Service consumes the token and unlocks the account transactionally.
11. The user is instructed to log in again.

Email verification tokens must:

- Be cryptographically random.
- Be single-use.
- Be stored as hashes rather than plaintext.
- Have a limited expiration period.
- Be invalidated after successful consumption.
- Be invalidated when replaced by a newer token.

**MVP expiration:** 15 minutes.

The verification endpoint must not create an authenticated session.

Successful verification only changes the account's security status.

### 9.6 Verification Token Storage

Conceptual verification-token record:

| Field | Purpose |
|---|---|
| `id` | Internal record identifier |
| `user_id` | Associated account |
| `token_hash` | Hash of the verification token |
| `purpose` | Verification operation, such as `account_unlock` |
| `created_at` | Issuance timestamp |
| `expires_at` | Expiration timestamp |
| `used_at` | Successful consumption timestamp, nullable |

Verification tokens must not be included in application logs or error messages.

### 9.7 Concurrent Verification Requests

Only one unused token per account and verification purpose should remain valid at a time.

Issuing a replacement token invalidates the previous token.

Token validation and consumption must be atomic.

Two simultaneous requests attempting to consume the same token must not both succeed.

## 10. CSRF Protection

Because authentication uses browser cookies, the backend must protect state-changing endpoints against Cross-Site Request Forgery.

`SameSite=Strict` provides an additional browser-level restriction, but it is not the only protection.

The MVP uses a synchronizer CSRF token for authenticated state-changing requests.

The process:

1. The backend generates a CSRF token associated with the authenticated session.
2. The frontend obtains it through an authenticated endpoint.
3. The frontend includes it in a dedicated request header for state-changing operations.
4. The backend validates it before processing the request.

The CSRF token is not an authentication credential.

It does not replace the session cookie.

Login, logout, verification, and other sensitive endpoints must receive appropriate CSRF and origin protections based on their authentication state.

All authenticated application traffic must use HTTPS.

## 11. Account Deletion

Account deletion is a hard-delete operation.

It is not an ordinary customer-facing operation in the MVP.

Account deletion must be initiated through an authorized backend administrative process.

The deletion process must:

1. Begin a database transaction.
2. Revoke all sessions associated with the account.
3. Delete the account.
4. Allow configured database foreign-key cascades to delete dependent records.
5. Commit the transaction.

If any required database operation fails, the transaction must roll back.

The database schema must define the relevant foreign-key deletion behavior explicitly.

Account deletion must not be implemented by the Authentication Middleware or Session Service.

The Authentication Service may coordinate the operation if an application-level account-management workflow is introduced later.

No account history or audit-log system is introduced for the MVP.

## 12. PostgreSQL Integration and RLS

PostgreSQL Row-Level Security is an additional enforcement layer.

It does not replace Authentication Middleware or Application Service authorization.

### 12.1 Database Role Restrictions

The application database role must not have:

- PostgreSQL superuser privileges.
- `BYPASSRLS` privileges.

Applicable tables must use:

- Row-Level Security.
- `FORCE ROW LEVEL SECURITY`.

This prevents the ordinary application role from bypassing configured RLS policies.

### 12.2 Transaction-Scoped Identity Context

Application Services receive the trusted `authContext`.

When an operation requires database access, the Database Access Layer establishes the appropriate identity context inside the transaction.

Conceptually:

```sql
BEGIN;

SET LOCAL app.current_user_id = 'trusted-user-id';
SET LOCAL app.current_user_role = 'Customer';

-- Execute authorized application queries.

COMMIT;
```

The values must originate from the server-established `authContext`, never from frontend or LLM input.

`SET LOCAL` ensures the identity context applies only to the current transaction.

It must not leak into another request when a pooled database connection is reused.

Every protected database operation must execute inside the appropriate transaction context.

### 12.3 Transaction Ownership

The Application Service owns the business operation and its transaction boundary.

The Database Access Layer is responsible for:

- Establishing transaction-scoped database identity.
- Executing parameterized queries.
- Managing database operations.
- Committing or rolling back the transaction.

Authentication and Session Services use the Database Access Layer for their own persistence operations.

Session validation must also check the authoritative account security status. It must not rely on a stale cached account status.

## 13. HTTP Authentication Responses

The API uses consistent authentication error responses.

| HTTP status | Meaning |
|---|---|
| `200` | Authentication operation successful |
| `400` | Malformed or invalid request |
| `401` | Missing, invalid, expired, or revoked session; invalid credentials |
| `403` | Authenticated account is temporarily locked, or operation is forbidden by applicable endpoint policy |
| `429` | Rate limit exceeded |
| `500` | Unexpected internal error |

The frontend should interpret a `401` response on a protected endpoint as an unauthenticated session.

A `403` response indicating `temporarily_locked` should direct the user to the account verification flow.

The backend may provide a controlled error code such as:

```json
{
  "error": {
    "code": "ACCOUNT_TEMPORARILY_LOCKED",
    "message": "Account verification is required."
  }
}
```

No raw database errors, stack traces, session identifiers, password information, or verification tokens may be returned.

Authentication failures must not reveal unnecessary account-existence information.

## 14. Session Cleanup

Expired and revoked session records may be retained temporarily for operational purposes.

A scheduled cleanup process removes records that are no longer required.

The cleanup process:

- Deletes expired session records after the configured retention period.
- Deletes revoked session records after the configured retention period.
- Does not modify active sessions.
- Does not unlock accounts.
- Does not restore revoked sessions.

Cleanup is an operational maintenance responsibility, not part of request authentication.

## 15. Logging and Security Monitoring

Authentication events should be logged internally where appropriate.

Examples include:

- Successful login.
- Failed login.
- Session creation.
- Session revocation.
- Logout.
- Account locking.
- Successful account unlocking.
- Verification delivery failure.
- Session security-characteristic mismatch.

Logs must not contain:

- Plaintext passwords.
- Raw session identifiers.
- Verification tokens.
- Full authentication cookies.
- Sensitive request contents.

Security logs should identify the event and relevant internal account/session references without exposing authentication secrets.

## 16. Failure Handling

Authentication-related operations must fail closed.

Examples:

| Failure | Required behavior |
|---|---|
| Session database unavailable | Reject protected request |
| Session record missing | Reject request |
| Account missing | Reject request |
| Account locked | Reject request |
| Session expired | Reject request |
| Session revoked | Reject request |
| Security fingerprint mismatch | Lock account and revoke all sessions |
| Verification token invalid | Reject verification |
| Verification token expired | Reject verification |
| Verification token already consumed | Reject verification |
| Resend delivery failure | Do not report successful delivery |
| Database transaction failure during locking | Do not report a successful lock operation |

Unexpected technical failures must not result in access being granted.

If account locking cannot be committed, the current request must still be rejected. The backend must not treat the session as valid merely because the locking transaction failed.

## 17. Authentication Module Structure

The proposed backend structure is:

```text
backend/
├── authentication/
│   ├── authenticationMiddleware.ts
│   ├── authenticationService.ts
│   └── sessionService.ts
│
├── authorization/
│   ├── authorizationMiddleware.ts
│   └── authorizationPolicy.ts
│
├── email/
│   └── emailService.ts
│
├── application/
│   └── ...
│
├── database/
│   └── ...
│
└── ...
```

Authentication and authorization remain separate modules.

Authentication establishes identity.

Authorization determines whether that identity can perform a particular operation.

## 18. Explicit Non-Responsibilities

The Authentication and Session Management modules must not:

- Assign user roles through public registration.
- Implement business-operation authorization.
- Determine ticket ownership.
- Implement ticket lifecycle rules.
- Execute AI tools.
- Expose trusted authentication context to the LLM.
- Allow the frontend to establish authenticated identity.
- Allow the LLM to establish or modify authenticated identity.
- Access PostgreSQL outside the Database Access Layer.
- Implement business operations directly.
- Use JWTs as the application's session authentication mechanism.

## 19. Deferred Implementation Details

The following details will be finalized during implementation:

- Exact TypeScript interfaces for Authentication Service and Session Service.
- Exact PostgreSQL table definitions and indexes.
- Argon2id parameter configuration.
- Exact rate-limiting thresholds.
- Session cleanup schedule and retention period.
- Resend template and deployment configuration.
- Exact CSRF token endpoint and middleware implementation.
- Operational logging format.
- Production secrets configuration.

These details do not change the architectural decisions established in this document.

## 20. Architectural Invariants

The following rules must remain true throughout implementation:

1. The server is the sole authority for authenticated identity.
2. Authentication uses server-side sessions, not JWT authentication.
3. Session identifiers are unpredictable and stored only as hashes in PostgreSQL.
4. The browser receives the session identifier only through a secure HttpOnly cookie.
5. Authentication Middleware establishes a request-scoped `authContext`.
6. The frontend and LLM cannot supply or modify trusted identity information.
7. The account security status is checked during authenticated request validation.
8. Locking an account revokes all its sessions atomically.
9. Unlocking an account requires successful email verification.
10. Unlocking does not restore previous sessions.
11. AI tools receive trusted context through backend dependency injection.
12. Application Services and the Authorization Policy remain responsible for authorization.
13. Database identity context is transaction-scoped and cannot leak through pooled connections.
14. Authentication failures must never grant access by default.

