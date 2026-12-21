# System architecture

[Back to README](../README.md#system-architecture) � [Deployment guide](deployment.md)

Schedlane separates synchronous booking requests from durable asynchronous event processing. PostgreSQL is the source of truth for appointments; RabbitMQ carries events, not the authoritative booking state.

## Runtime overview

[![Schedlane runtime overview: browser, API, PostgreSQL transaction, dispatcher, RabbitMQ, consumer, and email](architecture/overview.png)](#end-to-end-flow)

The overview follows a single customer booking. The dispatcher and consumer are two responsibilities of the same Node.js Worker service, not separate deployed microservices. The complete topology, including organization and publication events, is shown below.

| Runtime | Responsibility | Deployment |
| --- | --- | --- |
| Web | React/Vite UI and browser-facing API proxy | Cloudflare Pages |
| API | Validation, authorization, scheduling rules and transactions | Northflank |
| PostgreSQL | Booking state, reminders, outbox events and consumer receipts | Private Northflank addon |
| Worker | Outbox dispatcher, reminder scheduler and three event consumers | Northflank (no public HTTP port) |
| RabbitMQ | Durable exchange, queue routing, retries and dead-letter queues | CloudAMQP |
| Resend | Transactional email delivery | External provider |

## End-to-end flow

### 1. Request, transaction and event publication

[![Detailed request, database transaction, outbox dispatcher, reminder scheduler and RabbitMQ exchange routing](architecture/booking-and-outbox.png)](architecture/booking-and-outbox.png)

*Click the diagram to inspect the full-resolution image.*

1. The customer submits the booking form. The frontend sends an HTTPS request through the Cloudflare Pages `/api/*` proxy to the Fastify API.
2. The API validates the request and rechecks availability inside a PostgreSQL `SERIALIZABLE` transaction. A database exclusion constraint prevents overlapping confirmed occupancy.
3. The booking, eligible reminder changes and an `outbox_event` record are committed together. The HTTP success response is independent of email processing and is returned after commit. If the transaction fails, the database changes roll back together.
4. The outbox dispatcher polls for unpublished events, claims them with `FOR UPDATE SKIP LOCKED`, and publishes persistent messages to the `schedlane.events` topic exchange. It marks events as published only after a successful publisher confirmation and routing checks.
5. RabbitMQ routes events to the appropriate durable queue using the event type as the routing key.

The reminder scheduler is another asynchronous loop in the Worker. It checks due eligible reminders and creates reminder events in the outbox transactionally, rather than sending mail directly.

### 2. Consumption, idempotency and failure recovery

[![Detailed message delivery, consumer idempotency, Resend, acknowledgments, retry and dead-letter paths](architecture/consumers-and-recovery.png)](architecture/consumers-and-recovery.png)

*Part 2 continues with the same RabbitMQ queues, Worker process and PostgreSQL database shown in Part 1.*

1. Each consumer validates its event and invokes the corresponding handler. Deliveries are acknowledged manually.
2. A PostgreSQL advisory transaction lock and `consumer_receipt` lookup guard the handler against concurrent or repeated execution of the same event. When a receipt already exists, the side effect is skipped.
3. When an email is needed, the handler calls Resend with a provider idempotency key. The successful outcome is recorded before the consumer acknowledges the original delivery. Provider acceptance is not the same as delivery to the recipient's inbox.
4. A transient failure is republished through the retry exchange and matching retry queue. After the queue's TTL expires, RabbitMQ routes the message back to the main exchange. Permanent failures or exhausted attempts go to the matching dead-letter queue.
5. The original delivery is acknowledged only after handling succeeds or a retry/dead-letter republish is confirmed. A crash or failed republish can therefore cause redelivery.

## Messaging topology

All three event families use the same main topic exchange (`schedlane.events`), retry exchange (`schedlane.events.retry`) and dead exchange (`schedlane.events.dead`).

| Event family | Routing pattern | Main queue |
| --- | --- | --- |
| Booking lifecycle and reminders | `booking.#` | `schedlane.booking.events` |
| Organization requests | `organization_request.#` | `schedlane.organization-request.events` |
| Organization publication lifecycle | `organization.#` | `schedlane.publication.events` |

Each main queue has corresponding `.retry` and `.dlq` queues. The Worker uses configurable defaults of 5 processing attempts (1 initial attempt plus 4 retries), a 5-second retry delay and a prefetch of 5 per consumer. The dispatcher polls every 1 second with a batch size of 25 by default; the reminder scheduler polls every 60 seconds with a batch size of 25. These are application defaults, not a claim about live infrastructure settings.

## Failure behavior

| Failure | Expected behavior |
| --- | --- |
| Two customers request overlapping slots | The transaction and database constraint protect the booking invariant; one conflicting request cannot create a second overlapping confirmed booking. |
| API/database failure before commit | The booking and outbox write roll back together. |
| HTTP response is lost after commit | The booking may already exist; the UI must not infer rollback from a network error. A repeated booking request may conflict. |
| RabbitMQ unavailable or publish not confirmed | The outbox event remains unpublished and is retried by the dispatcher; this is not a consumer DLQ failure. |
| Dispatcher crashes after broker confirm but before marking published | The event may be published again. |
| Consumer crashes before acknowledgement | RabbitMQ may redeliver the message; the receipt and provider idempotency key reduce duplicate side effects. |
| Temporary handler, database or email-provider failure | Confirmed republish to the retry exchange, delayed delivery, then another processing attempt. |
| Malformed/permanent error or attempts exhausted | Confirmed republish to the matching dead-letter queue for investigation. |

The transport provides **at-least-once delivery**, not exactly-once delivery. A publisher confirmation and a consumer acknowledgement are distinct signals. The attempt limit applies to the consumer's retry path; broker redeliveries can add deliveries.

## Implementation map

| Concern | Source |
| --- | --- |
| Public booking request | [`public-routes.ts`](../apps/api/src/modules/bookings/http/public-routes.ts), [`create-public-booking.ts`](../apps/api/src/modules/bookings/application/create-public-booking.ts) |
| Atomic booking write and concurrency guard | [`confirmed-booking-write.ts`](../apps/api/src/modules/bookings/persistence/confirmed-booking-write.ts), [`0017_create_booking.ts`](../apps/api/src/migrations/0017_create_booking.ts) |
| Outbox persistence | [`persistence.ts`](../apps/api/src/outbox/persistence.ts), [`0020_create_outbox_event.ts`](../apps/api/src/migrations/0020_create_outbox_event.ts) |
| Worker lifecycle and defaults | [`index.ts`](../apps/worker/src/index.ts), [`config.ts`](../apps/worker/src/config.ts) |
| Outbox claiming and publishing | [`dispatcher.ts`](../apps/worker/src/outbox/dispatcher.ts), [`postgres-outbox.ts`](../apps/worker/src/outbox/postgres-outbox.ts), [`rabbitmq-publisher.ts`](../apps/worker/src/messaging/rabbitmq-publisher.ts) |
| Reminder scheduler | [`scheduler.ts`](../apps/worker/src/bookings/reminders/scheduler.ts) |
| Routing and recovery | [`topology.ts`](../apps/worker/src/messaging/topology.ts), [`reliable-consumer.ts`](../apps/worker/src/messaging/reliable-consumer.ts) |
| Idempotent handling and email | [`idempotency.ts`](../apps/worker/src/bookings/idempotency.ts), [`handler.ts`](../apps/worker/src/bookings/email/handler.ts), [`resend-email-service.ts`](../apps/worker/src/bookings/email/resend-email-service.ts) |

## Editable diagrams

- [Overview (Draw.io)](architecture/overview.drawio)
- [Complete vertical runtime architecture (Draw.io)](architecture/runtime.drawio) - both detailed diagrams on a single scrollable canvas.

Download the `.drawio` files and open them in [diagrams.net](https://app.diagrams.net/) to inspect or update the diagrams. Keep the exported PNGs and source files in sync when the architecture changes.
