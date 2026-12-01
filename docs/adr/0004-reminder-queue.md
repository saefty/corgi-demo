# ADR 0004: Send reminder mails through a queue

- Status: Proposed
- Date: 2026-11-28
- Deciders: library platform team

## Context

`library/reminders.py` sends reminder mails in a loop inside the nightly job. `send_reminders` calls
`mailer.send` for each loan that is due in two days and then sets `loan.reminded_on`. The loop has grown into the
slowest and least reliable part of the night:

- One failed `mailer.send` raises and stops the loop. Every member after that loan gets no mail that night, and the
  job has to be started again by hand.
- The mail provider limits us to 10 mails per second. On the first of the month, when many loans are due at once,
  the job runs past its time window and is killed half way.
- `reminded_on` is set in memory after the mail was sent. If the job dies between the two steps, the member gets
  the same mail again the next night.
- Overdue notices (`overdue`) are about to be added. A second loop with the same weaknesses would double the
  problem.

We want each reminder to be sent once, retried when the provider fails, and visible when it cannot be sent at all.

## Decision

The nightly job no longer sends mail. It writes one message per reminder to a queue, and a separate consumer
sends them.

1. **Producer.** The nightly job selects the loans from `due_soon` and `overdue` and puts one message per loan on
   the `reminders` queue: `{ "loan_id", "kind": "due_soon" | "overdue", "due_on", "attempt": 0 }`. It sets
   `reminded_on` only for loans whose message the queue accepted.
2. **Idempotency key.** Each message carries `loan_id + kind + due_on` as its key. The consumer stores the keys it
   sent for 30 days and drops a message whose key it has seen. A job that runs twice sends each mail once.
3. **Consumer.** A worker reads batches of 10, sends each mail through `mailer.send`, and acknowledges only the
   messages that were sent. It reports partial batch failures, so one bad message does not retry the other nine.
4. **Retries.** A failed send goes back to the queue with exponential backoff: 1, 5 and 30 minutes.
5. **Dead letter queue.** After 3 failed attempts a message moves to `reminders-dlq`. An alarm fires when the DLQ is
   not empty, and the on-call person can redrive the messages after the provider recovered.
6. **Rate limit.** The consumer runs with a concurrency of 1 and sends at most 8 mails per second, below the
   provider's limit.

## Alternatives considered

### Keep the loop and add try/except around each mail

The smallest change. It stops one failure from ending the run, but the run still has a fixed time window, there is
no retry for a mail that failed, and a crash still sends duplicates. Rejected because it fixes only the first of
the four problems.

### Send through the mail provider's own scheduling API

The provider can schedule mails for a later time. We would hand all mails over in one call and let the provider
retry. Rejected because it ties the reminder logic to one vendor, and the provider does not tell us which mails
finally failed, so a member could miss a reminder without anyone noticing.

### A database table as outbox, polled by a worker

A `reminder_outbox` table filled in the same transaction as `reminded_on`, read by a worker every minute. This gives
exactly-once writes, but we would build retries, backoff, locking between workers and a dead letter view ourselves.
We keep it in mind if we ever need the reminder and the loan update in one transaction.

## Consequences

### Good

- A failing provider delays mails instead of losing them; the DLQ shows what could not be sent.
- The nightly job finishes in seconds, independent of how many mails are due.
- Duplicate mails after a crash or a second run are dropped by the idempotency key.
- Overdue notices use the same path, with `kind: "overdue"`.

### Bad

- Two more moving parts: the queue and the consumer, each with its own deployment and monitoring.
- A mail can arrive up to 30 minutes later than today when the provider is down.
- The idempotency store needs a cleanup after 30 days and must survive consumer restarts.

### To do

- `status.py` gets a `reminder_failed` state for loans whose message ended in the DLQ.
- Tests for the producer (only accepted messages set `reminded_on`) and the consumer (partial batch failure,
  duplicate key, third failure goes to the DLQ).
- A runbook entry for redriving the DLQ.
