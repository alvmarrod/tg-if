# Broker Delivery Semantics

This doc describes exchanges, queues, durability, acknowledgements and failure handling for subscribers that use RabbitMQ with tg-if. Message payloads are specified in [`subscriber_interface.md`](subscriber_interface.md); topology setup is in [`rabbitmq_setup.md`](rabbitmq_setup.md).

## Topology

| Name | Kind | Type | Durable | Used by |
|------|------|------|---------|---------|
| `tg-if.events` | exchange | topic | yes | tg-if publishes incoming events |
| `tg-if.responses` | exchange | direct | yes | subscribers publish outgoing responses, media config and commands |
| `tg-if.dlq` | exchange | direct | yes | tg-if publishes permanently failed messages |
| `outgoing.responses` | queue | — | yes | tg-if consumes responses (bound to `tg-if.responses`, key `response`) |
| `media-config` | queue | — | yes | tg-if consumes media config rules (bound to `tg-if.responses`, key `media-config`) |
| `subscriber-commands` | queue | — | yes | tg-if consumes command registrations (bound to `tg-if.responses`, key `subscriber-commands`) |
| `dead-letter` | queue | — | yes | failed messages (bound to `tg-if.dlq`, key `dlq`) |

What tg-if declares and when:

- On broker connect (`RabbitMQManager.connect`): the three exchanges, the four queues, and the `dead-letter` binding.
- When each consumer starts (`Consumer.start`, part of service startup): the bindings of `outgoing.responses`, `media-config` and `subscriber-commands` to `tg-if.responses` with their routing keys.
- tg-if **never** declares, binds or deletes subscriber queues.

## Incoming Events (`tg-if.events`)

### Publish and ack

tg-if publishes each event that matches a routing rule to `tg-if.events` as a **persistent** message (`delivery_mode=2`) with the rule's `target` as routing key. Both the exchange and messages are durable.

There is no acknowledgement from subscribers back to tg-if. A subscriber acknowledging or rejecting a message only affects its own queue. Each queue bound to the topic exchange receives its own copy.

### If no subscriber queue matches

The topic exchange discards the event. tg-if does not store history, does not replay events, and does not redeliver because no queue was bound. A queue must be declared and bound **before** the event is published, or the event is lost for that subscriber.

The same applies when the subscription is later deleted: events published while no matching binding exists are gone.

### If a subscriber is down

- The queue keeps buffering messages while the subscriber is disconnected, as long as the queue exists.
- If the queue is **durable** and the messages are persistent, buffered messages survive a broker restart, provided the broker itself is configured with persistent storage (for example a mounted volume for the RabbitMQ data directory).
- If the queue is **non-durable**, it disappears on broker restart together with its messages.
- If the queue is `exclusive` or `auto-delete`, it is removed when the consumer connection closes and its messages are lost.
- Messages stay until consumed, deleted by the subscriber, or removed by queue limits (`x-message-ttl`, `x-max-length`, etc.). tg-if sets no TTL or length limit on subscriber queues.

When the subscriber reconnects and consumes from the same durable queue, it receives the buffered messages in queue order. Deliveries are at-least-once: a message is redelivered if the subscriber's channel closes before it acks.

### If publishing fails

If the publish to `tg-if.events` raises (for example, the broker connection is down), tg-if logs the failure and does not retry. The event is not queued anywhere by tg-if. A message returned as unroutable by the broker is discarded.

## Outgoing Responses (`tg-if.responses` → `outgoing.responses`)

### Publish

Subscribers publish a JSON response envelope to the `tg-if.responses` exchange with routing key `response` and persistent delivery (`delivery_mode=2`). Any other routing key matches no tg-if binding and is discarded by the direct exchange.

### Consumption and ack

tg-if runs one consumer on `outgoing.responses` and processes messages **one at a time in queue order**. The message is not acked until its handler finishes:

1. The body is parsed and validated as an outgoing response.
2. The Telegram method is called, including retries when applicable.
3. A delivery result is published if `reply_to` is set.
4. The original message is acked.

Retries happen inside the handler, so a slow or failing message delays every message behind it in `outgoing.responses`. The separately consumed `media-config` and `subscriber-commands` queues are not blocked by this.

### Outcomes

| Outcome | Telegram call | Retried | `reply_to` result | Original message |
|---------|---------------|---------|-------------------|------------------|
| Success | sent | — | `delivered` | acked |
| Terminal Telegram error (see below) | rejected by Telegram | no | `failed` | acked |
| Unknown `bot_id` | not called | no | `failed` (`UNKNOWN_BOT`) | acked |
| Unknown `response_type` | not called | no | none | acked, only logged |
| Invalid JSON | not called | no | none | acked and dropped, not dead-lettered |
| Invalid response envelope (missing required field, wrong type) | not called | yes, then dead-lettered | none | acked after dead-lettering |
| Upload reference `upl_<hash>` not found or local path missing | not called | yes, then dead-lettered | none | acked after dead-lettering |
| Transient or unexpected error, retries exhausted | attempted | yes | none | acked after dead-lettering |

Successful sends also increment `tg_if_responses_sent_total`; retries exhausted increment `tg_if_responses_failed_total` and trigger the admin notification when an admin bot is configured.

### Retries

A handler call has up to **4 attempts** (1 initial attempt + `max_retries=3`), with fixed delays of 1s, 2s and 3s between attempts. The same retry loop covers all three `tg-if.responses` consumers.

For responses, these errors are explicitly treated as transient and retried:

- `FloodWait`, `SlowmodeWait`, `ServiceUnavailable`, `Timeout`
- Any other unexpected exception (for example a network error or a payload key that the Telegram wrapper does not accept)

The retry delays are fixed; a `FloodWait` longer than the remaining retry window still ends in the dead-letter queue. Terminal errors are not retried. Terminal errors include all `ChatSend*Forbidden` and `ChatWriteForbidden` variants, `PeerIdInvalid`, `PeerFlood`, `UserIsBlocked`, `UserPrivacyRestricted`, `MessageIdInvalid`, `MessageNotModified`, `MessageEditTimeExpired`, `ReplyMarkupInvalid`, `MediaInvalid`, and the other errors listed in `TERMINAL_ERRORS` in `src/app/response_consumer.py`; `MessageDeleteForbidden` is additionally terminal for `delete_message`.

If the tg-if process or AMQP channel dies while a message is unprocessed or being retried, the message was never acked, so RabbitMQ redelivers it after the consumer reconnects.

### Duplicate sends

Delivery to Telegram is **at-least-once**. If tg-if sends a response to Telegram and crashes before publishing the result and acking the original message, the message is redelivered and the Telegram send is repeated. Subscribers that need idempotency should key their own state on `response_id` or `correlation_id` and reconcile with the `reply_to` result.

`response_id` is not checked for uniqueness by tg-if.

### If tg-if is down

- Messages wait in the durable `outgoing.responses` queue while tg-if is disconnected, provided the exchange, queue and binding still exist. They survive a broker restart with persistent storage.
- After broker restart, the exchanges and queues from the table above are recreated by tg-if on connect. The bindings for `outgoing.responses`, `media-config` and `subscriber-commands` are only recreated when the consumers start, so wait for tg-if to finish startup before relying on routing to them.
- If the broker was reset and tg-if has not yet run, `tg-if.responses` does not exist and publishing fails with a broker `NOT_FOUND` channel error. The subscriber is responsible for retrying or for declaring the exchange and queue itself with the same durable settings and binding before publishing.
- If the subscriber publishes to a routing key other than `response`, the direct exchange discards the message without notifying the publisher.

### Dead-letter queue

After the last failed retry, the consumer publishes a persistent JSON message to `tg-if.dlq` with routing key `dlq`, which lands in `dead-letter`:

```json
{
  "original": { "...": "the original message body" },
  "error": "the exception message",
  "queue": "outgoing.responses"
}
```

The original message is then acked; tg-if never automatically replays dead-letter messages. If publishing to the DLQ itself fails, it is logged and the original message is still acked, so the message is lost. Dead-letter messages must be inspected or replayed by an operator.

### Delivery results (`reply_to`)

Result notifications are published as persistent messages to the default exchange with the `reply_to` value as routing key, so `reply_to` must be the name of an existing queue. They are best-effort: if the broker connection is down or the queue does not exist, the result is dropped and not retried. Result payloads are specified in [`subscriber_interface.md`](subscriber_interface.md#delivery-results).

## Other Queues

| Queue | While tg-if is down | Invalid message |
|-------|---------------------|-----------------|
| `media-config` | durable queue buffers rules; applied when tg-if resumes | logged and acked, not dead-lettered; an admin notification is sent when configured; no `reply_to` exists |
| `subscriber-commands` | durable queue buffers register/deregister requests; processed when tg-if resumes | envelope validation failure is logged and acked; no DLQ and no reply. Unknown bot, conflicts and `set_bot_commands` failure return `status: "nok"` to `reply_to` when provided |

`subscriber-commands` is consumed continuously from startup, not only once at startup. The command registry is in memory and is not restored from the broker after a tg-if restart; subscribers that registered commands before the restart should re-register if the menu or conflict tracking matters.
