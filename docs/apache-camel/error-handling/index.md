# Error Handling – Introduction

Error handling is a core part of reliable integration design. A route should define what happens when a processing step fails.

Common concerns include:

- Which exceptions should be handled?
- Should Camel retry the operation?
- When should a message be moved to a dead-letter destination?
- What information should be logged?
- How should duplicate processing be avoided?

## Start with these concepts

1. Exception handling with `onException`.
2. Redelivery and retry policies.
3. Dead Letter Channel.
4. Logging and monitoring failures.
5. Idempotency and safe reprocessing.

Do not copy retry settings blindly. Retry behavior should reflect the downstream system, error type, timeout, and idempotency characteristics.

Official reference: [Camel Error Handler](https://camel.apache.org/manual/error-handler.html).
