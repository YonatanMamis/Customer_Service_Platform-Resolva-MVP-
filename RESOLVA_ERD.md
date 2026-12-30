# Resolva — Entity Relationship Diagram

## 1. Purpose and source of truth

This ERD visualizes the structural database design defined in `DATABASE_SCHEMA.md`. It covers all twelve entities currently specified for the MVP, including the existing store-owned `orders` table as it will exist after the selected UUID-normalization migration.

`DATABASE_SCHEMA.md` remains authoritative for full SQL semantics, deletion behavior, RLS, operation contexts, triggers, transaction rules, indexes, and migration prerequisites. This ERD is a structural companion, not a replacement for that document.

## 2. Entity relationship diagram

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : has
    USERS ||--o{ EMAIL_VERIFICATION_TOKENS : receives
    USERS ||--o{ ORDERS : owns
    USERS ||--o{ TICKETS : customer
    USERS o|--o{ TICKETS : handles
    ORDERS o|--o{ TICKETS : optionally_referenced_by

    USERS ||--o{ CONVERSATIONS : owns
    CONVERSATIONS ||--o{ MESSAGES : contains
    MESSAGES ||--o{ TOOL_EXECUTIONS : initiates
    CONVERSATIONS ||--o| CONVERSATION_INTERACTION_LOCKS : coordinates

    KNOWLEDGE_DOCUMENTS ||--o{ KNOWLEDGE_CHUNKS : contains

    USERS {
        UUID id PK
        TEXT email UK
        TEXT password_hash
        TEXT role
        TEXT security_status
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    SESSIONS {
        UUID id PK
        UUID user_id FK
        CHAR_64 session_token_hash UK
        BYTEA user_agent_fingerprint
        BYTEA ip_prefix_fingerprint
        TIMESTAMP created_at
        TIMESTAMP expires_at
        TIMESTAMP revoked_at
    }

    EMAIL_VERIFICATION_TOKENS {
        UUID id PK
        UUID user_id FK
        CHAR_64 token_hash UK
        TEXT purpose
        TIMESTAMP created_at
        TIMESTAMP expires_at
        TIMESTAMP used_at
    }

    ORDERS {
        UUID id PK
        UUID customer_id FK
    }

    TICKETS {
        UUID id PK
        UUID customer_id FK
        UUID order_id FK "nullable; composite FK"
        UUID handling_employee_id FK "nullable"
        TEXT complaint_type
        TEXT description
        TEXT status
        TEXT cancellation_reason "nullable"
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    ACTIVE_COMPLAINT_TYPES {
        TEXT complaint_type PK
        TIMESTAMP created_at
    }

    CONVERSATIONS {
        UUID id PK
        UUID user_id FK
        INTEGER message_count
        BIGINT token_count
        TIMESTAMP created_at
        TIMESTAMP closed_at "nullable"
    }

    MESSAGES {
        UUID id PK
        UUID conversation_id FK
        INTEGER sequence_number
        TEXT role
        TEXT content
        JSONB metadata "nullable"
        TIMESTAMP created_at
    }

    TOOL_EXECUTIONS {
        UUID id PK
        UUID message_id FK
        TEXT message_role
        TEXT tool_name
        TEXT tool_call_id
        JSONB arguments
        JSONB result "nullable"
        TEXT status
        TIMESTAMP created_at
    }

    CONVERSATION_INTERACTION_LOCKS {
        UUID conversation_id PK, FK
        UUID lock_token UK
        TIMESTAMP acquired_at
        TIMESTAMP lease_expires_at
    }

    KNOWLEDGE_DOCUMENTS {
        UUID id PK
        TEXT source_key UK
        TEXT title
        TEXT source_path
        CHAR_64 content_hash
        INTEGER version
        TEXT status
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    KNOWLEDGE_CHUNKS {
        UUID id PK
        UUID document_id FK
        INTEGER chunk_index
        TEXT content
        VECTOR embedding
        TEXT embedding_model
        TIMESTAMP created_at
    }
```

### Rendered diagram

![Resolva database entity relationship diagram](RESOLVA_ERD.png)

In the rendered image, solid connectors represent declared foreign-key relationships. The dashed violet connector shows the separate optional employee-assignment foreign key from `users` to `tickets`. The dashed amber connector represents trigger-based validation against `active_complaint_types`; it is deliberately not a foreign key.

## 3. Relationship and constraint notes

### 3.1 User-owned records

- A user may have zero or many sessions, email-verification tokens, orders, tickets, and conversations.
- Every session, verification token, order, ticket, and conversation belongs to exactly one user.
- A ticket's `customer_id` identifies its customer. Its optional `handling_employee_id` references a user who must have the `Employee` role; this role check is enforced by the Application Service, not by the foreign key.

### 3.2 Orders and tickets

- The selected integration is UUID normalization: `orders.id` and `orders.customer_id` use UUIDs, and `orders.customer_id` references `users.id`.
- The complete existing store-specific `orders` columns are retained; they are intentionally not enumerated here because the source store DDL must be inspected before migration.
- `orders` must expose `UNIQUE (id, customer_id)`.
- `tickets` references `orders` through `FOREIGN KEY (order_id, customer_id) REFERENCES orders (id, customer_id) ON DELETE SET NULL (order_id)`. The `order_id` column is nullable.
- Deleting an order sets only `tickets.order_id` to `NULL`; it does not delete the ticket.

### 3.3 Complaint-type validation (not a foreign-key relationship)

`active_complaint_types` is deliberately shown without a foreign-key edge to `tickets`. `tickets.complaint_type` is validated by:

1. A permanent `CHECK` constraint containing exactly these 20 recognized values:
   - `order_status`
   - `order_cancellation`
   - `order_modification`
   - `shipping_delay`
   - `delivery_issue`
   - `tracking_issue`
   - `missing_item`
   - `wrong_item`
   - `damaged_item`
   - `defective_item`
   - `product_quality`
   - `product_information`
   - `product_availability`
   - `payment_failure`
   - `duplicate_charge`
   - `refund_request`
   - `refund_delay`
   - `return_request`
   - `exchange_request`
   - `other`
2. A `BEFORE INSERT OR UPDATE OF complaint_type` trigger that checks the selected value against `active_complaint_types`.

The active table initially contains all 20 values. Deactivation removes a value from the active table but does not remove it from the permanent recognized-value constraint, so existing tickets can retain a deactivated classification.

### 3.4 Conversation records

- A conversation belongs to one user and may contain zero or many messages.
- A message may initiate zero or many tool executions. Each tool execution references an assistant message through the composite key `(message_id, message_role)` → `messages(id, role)`.
- Each conversation may have zero or one interaction-lock record. The lock row is coordination state, not a conversation message.
- `messages` enforces `UNIQUE (conversation_id, sequence_number)` and `UNIQUE (id, role)`.
- `conversations.message_count` is the per-conversation sequence-allocation counter. The counter increment and message insertion occur in one transaction.

### 3.5 Knowledge records

Each knowledge chunk belongs to exactly one knowledge document. Deleting a document cascades to its chunks. The embedding dimension and vector index remain dependent on the embedding model selected for implementation.

## 4. Column conventions

- Every timestamp column shown as `TIMESTAMP` is `TIMESTAMP WITHOUT TIME ZONE` and represents Israeli local wall-clock time.
- UUID primary keys are generated with `gen_random_uuid()` unless the relationship key is also the primary key, as with `conversation_interaction_locks.conversation_id`.
- `BYTEA` session fingerprints contain 32-byte HMAC-SHA-256 outputs. The raw User-Agent and raw IP address are not stored.
- `ip_prefix_fingerprint` is calculated from the normalized `/24` IPv4 or `/56` IPv6 network prefix.
- `CHAR_64` in the diagram means `CHAR(64)`; it is used for hexadecimal SHA-256 hashes and the content hash.
- `VECTOR` represents the pgvector `vector` type. Its dimension is intentionally not fixed until the embedding model is selected.
- Nullable fields are marked in the entity attributes or relationship notes.

## 5. Deliberately excluded from the ERD

The ERD does not attempt to depict RLS policies, PostgreSQL operation contexts, database roles, transaction boundaries, lock acquisition algorithms, triggers as relational edges, or application-level authorization. Those are specified in `DATABASE_SCHEMA.md`.

## 6. Implementation prerequisites

Before implementing migrations, inspect the actual store schema and all foreign keys that reference the current order ID or customer identifier. Establish the customer-to-`users.id` mapping, migrate dependent identifiers consistently, preserve all store-specific order fields, and verify that the existing store application continues to work. The UUID target is decided; the source schema and safe migration procedure are not assumed.
