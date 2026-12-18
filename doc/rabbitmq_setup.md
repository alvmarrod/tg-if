# RabbitMQ Setup for tg-if

## Version

`rabbitmq:4-alpine` — standard AMQP 0-9-1 protocol.

## Connection

| Parameter | Default | Override |
|-----------|---------|----------|
| Host | `localhost` | `RABBITMQ_HOST` |
| Port | `5672` | `RABBITMQ_PORT` |
| User | `guest` | `RABBITMQ_USER` |
| Password | `guest` | `RABBITMQ_PASSWORD` |
| VHost | `/` | `RABBITMQ_VHOST` |

tg-if passes these values directly to `aio_pika.connect_robust` as explicit `host`, `port`, `login`, `password` and `virtualhost` arguments; it does not build an AMQP URL. Credentials containing characters such as `@`, `:`, `/`, `#`, `?` or `%` are therefore used literally. Set `RABBITMQ_VHOST` to the literal vhost name (for example `/` or `/prod`).

## Topology

The broker must allow application-level exchange and queue declaration.

### Exchanges

tg-if declares these when its broker connection opens:

| Name | Type | Durable |
|------|------|---------|
| `tg-if.events` | topic | yes |
| `tg-if.responses` | direct | yes |
| `tg-if.dlq` | direct | yes |

### Queues (Declared by tg-if)

The queues and the `dead-letter` binding are declared on connect. The bindings of the three subscriber-facing queues to `tg-if.responses` are created when the corresponding consumers start as part of service startup.

| Queue | Durable | Bound To | Routing Key | Consumer |
|-------|---------|----------|-------------|----------|
| `outgoing.responses` | yes | `tg-if.responses` | `response` | tg-if |
| `media-config` | yes | `tg-if.responses` | `media-config` | tg-if |
| `subscriber-commands` | yes | `tg-if.responses` | `subscriber-commands` | tg-if |
| `dead-letter` | yes | `tg-if.dlq` | `dlq` | operator only; tg-if never consumes it |

Failed messages retain their original payload and error metadata in `dead-letter`; see [`delivery_semantics.md`](delivery_semantics.md#dead-letter-queue).

### Queues (Declared by Subscribers)

Subscribers create their own queues and bind them to `tg-if.events` with routing key patterns. tg-if never creates subscriber queues and keeps no event history.

Routing keys are the explicit `target` values of the routing rules in `config/bots.json`, not values generated from the event. Bind to the targets you actually route to. With the target convention in `config/bots.example.json` (`incoming.events.{bot}.{category}.{detail}`), typical subscriptions are:

| Queue | Binding Pattern | Receives |
|-------|----------------|----------|
| `my-subscriber.alerts` | `incoming.events.aibot.#` | All targets under `incoming.events.aibot.*` |
| `my-subscriber.aibot-messages` | `incoming.events.aibot.messages.#` | `messages.text`, `messages.image`, etc. for `aibot` |
| `my-subscriber.all-messages` | `incoming.events.*.messages.#` | Message targets for every bot |
| `my-subscriber.callbacks` | `incoming.events.*.callbacks` | The example callback target for every bot |

Make subscriber queues durable if they must survive a broker restart; use a non-durable, exclusive or auto-delete queue only when losing buffered events is acceptable. Message schemas and routing-key rules are in [`subscriber_interface.md`](subscriber_interface.md); durability and ack rules are in [`delivery_semantics.md`](delivery_semantics.md).

## Event Flow

```text
Telegram → PyroTGFork → tg-if → tg-if.events (topic) → Subscriber queue
                                              ↑
Subscriber → tg-if.responses (direct) → outgoing.responses → tg-if → Telegram
```

1. A Telegram event that matches a routing rule is published to `tg-if.events` with the rule's `target` as routing key (for example `incoming.events.aibot.messages.text`). Events with no matching rule are not published
2. RabbitMQ copies the event to every subscriber queue bound to `tg-if.events` with a matching pattern
3. Subscribers publish responses to `tg-if.responses` with routing key `response`
4. tg-if consumes from `outgoing.responses` and sends replies via Telegram

## Minimal Docker Test

```text
docker run -d --name tg-if-rabbitmq -p 5672:5672 rabbitmq:4-alpine
```

Connection succeeds with defaults (guest/guest, localhost:5672, vhost /). The integration tests under `tests/integration/` use testcontainers to spin this up automatically.

## Required Broker Capabilities

- Standard AMQP 0-9-1 (not Streams)
- Virtual host support
- Application-level exchange and queue declaration
- Topic exchange routing
- Direct exchange routing
