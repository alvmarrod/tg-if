# Subscriber Interface

This doc is the schema reference for subscriber services that interact with tg-if via RabbitMQ (AMQP): incoming event envelopes, outgoing response envelopes, inline buttons and callbacks. For durability, acknowledgements, retries, dead-lettering and what happens while a consumer is down, see [`delivery_semantics.md`](delivery_semantics.md).

## Overview

Subscribers use two exchanges (tg-if also declares an internal `tg-if.dlq` for failed messages):

| Exchange | Type | Direction |
|----------|------|-----------|
| `tg-if.events` | topic, durable | tg-if publishes → subscribers consume |
| `tg-if.responses` | direct, durable | subscribers publish → tg-if consumes |

Subscribers **create their own queues** and bind them to `tg-if.events` with routing key patterns (e.g., `incoming.events.aibot.#`). tg-if never creates subscriber queues and keeps no event history: an event published while no matching queue is bound is discarded.

On `tg-if.responses`, tg-if declares and consumes from three durable queues: `outgoing.responses` (key `response`), `media-config` (key `media-config`) and `subscriber-commands` (key `subscriber-commands`). All subscriber-published messages are persistent JSON bodies.

All examples use `aibot` as the bot and follow the routing key convention from `config/bots.example.json`; see [Routing Keys](#routing-keys).

---

## Incoming Events (`tg-if.events`)

**Purpose:** tg-if publishes Telegram events here. Subscribers create queues and bind with routing key patterns to receive the events they need.

**Exchange:** `tg-if.events` (topic, durable)

### Routing Keys

tg-if does **not** derive the routing key from the event. Each routing rule in `config/bots.json` has an explicit `target`; the event is published with that target as routing key. Rules are evaluated top to bottom and the first matching rule wins. If no rule matches, nothing is published (tg-if only logs a warning) unless a catch-all rule with an empty condition `{}` routes it somewhere.

The example configuration uses this convention for targets:

```text
incoming.events.{bot_name}.{event_type_category}.{detail}
```

Examples from `config/bots.example.json`:

| Rule condition | Target |
|----------------|--------|
| `event_type: command`, `command_starts_with: /admin` | `incoming.events.aibot.commands.admin` |
| `event_type: message`, `media_type: photo` | `incoming.events.aibot.messages.image` |
| `event_type: message`, `has_media: false` | `incoming.events.aibot.messages.text` |
| `event_type: callback_query` | `incoming.events.aibot.callbacks` |
| `{}` (catch-all) | `incoming.events.aibot.unhandled` |

`incoming.events.aibot.unhandled` exists only because the example has that catch-all rule; tg-if does not publish to an `unhandled` key automatically. Bind your queue to the actual targets you configured, using RabbitMQ topic wildcards (`*` matches one word, `#` matches zero or more), for example `incoming.events.aibot.#` or `incoming.events.*.messages.#`.

### Event Types

`event_type` identifies the kind of Telegram update. `event_subtype` is `text` for commands, callbacks and reactions, or the Telegram media type (for example `photo`, `video`, `audio`, `document`, `animation`, `voice`, `video_note`, `sticker`) for media messages; it is `text` for plain text messages.

| `event_type` | Produced when | Extra top-level fields |
|--------------|---------------|------------------------|
| `message` | A non-command message (text or media) is received | `media_status` on all message events; `file_id`, `file_unique_id`, `media_url` and a populated `payload` when media is present |
| `command` | A message's text starts with `/` | Same as `message` except commands carry no media fields; `command_args` lists the arguments |
| `callback_query` | A user presses an inline button that carries `callback_data` | `callback_id`, `callback_data`; `message_id` and `chat_id` identify the message holding the button |
| `edited_message` | A message, command or media caption is edited | Same shape as the original; content reflects the edited state |
| `message_reaction_updated` | A user adds, changes or removes a reaction on a message | `reaction_emoji`, `old_reaction_emoji` |
| `message_reaction_count_updated` | Aggregate reaction counts on a message change | `reactions` (list of `{emoji, count}`) |

`inline_query` exists in the `EventType` enum but tg-if does not emit it.

Command names are parsed by stripping the leading `/` and any `@bot_username` suffix and converting hyphens to underscores: both `/gb-start` and `/gb-start@aibot` produce command `gb_start`. `command_args` is the list of whitespace-separated tokens after the command (`["help"]` for `/start help`). Command parsing also applies to edited messages, which then arrive as `edited_message` with `command_args` and `text` set.

### Envelope

All events share these top-level fields:

| Field | Type | Description |
|-------|------|-------------|
| `event_id` | string | Identifier of this envelope: a generated UUID for messages, commands and edits, the callback query ID for `callback_query` events, and a derived `ru_<message_id>_<date>` / `rc_<message_id>_<date>` ID for reactions |
| `timestamp` | float | Unix timestamp of when the envelope was built |
| `bot_id` | string | Bot that received the event |
| `event_type` | string | `"message"`, `"command"`, `"callback_query"`, `"edited_message"`, `"message_reaction_updated"` or `"message_reaction_count_updated"` (see [Event Types](#event-types)) |
| `event_subtype` | string or null | `"text"` for text, commands, callbacks and reactions; the Telegram media type (`photo`, `video`, `audio`, `document`, `animation`, `voice`, `video_note`, `sticker`, ...) for media messages |
| `chat_id` | integer | Telegram chat ID (`0` for reactions if unavailable, otherwise always set) |
| `user_id` | integer | Telegram user ID of the sender; `0` if the sender is unknown (for example aggregate reaction counts) |
| `message_id` | integer or null | Telegram message ID (null for callback queries without a message) |
| `text` | string or null | Full message text for text and command events; `null` for callbacks, reactions and media messages without text |
| `caption` | string or null | Media caption; `null` for non-media messages |
| `command_args` | array of strings or null | Arguments after the command; `null` for non-command events |
| `from_user` | object or null | Sender info: `id`, `is_bot`, `first_name`, `last_name`, `username`, `language_code` |
| `reply_to_message_id` | integer or null | The message ID this event is replying to; `null` if not a reply |
| `reply_to_message` | object or null | The replied-to message: `message_id`, `from_user` (user dict), `text`, `caption`; `null` if not a reply. Legacy keys `from` and `from_` mirror `from_user` and are deprecated — they will be removed in a future release |
| `routing_context` | object | Context used for routing decisions: `chat_type`, `has_media`, `media_type`, `user_role`, `command`, `is_reply`, `is_forward`, `reaction_emoji`, `old_reaction_emoji`. Only fields relevant to the event are populated; missing values are `false` or `null` |
| `payload` | object | Media metadata for messages with media (see [Media payload](#media-payload)); `{}` for text, commands, callbacks and reactions |

`from_user` has `id`, `is_bot`, `first_name`, `last_name`, `username` and `language_code`; fields Telegram does not provide are `null`. `reply_to_message` has `message_id`, `from_user`, `text` and `caption`; `from_user` is the supported sender key, while the legacy `from` and `from_` keys mirror it and are deprecated.

Conditional fields:

| Field | Condition |
|-------|-----------|
| `file_id` | Present when the event carries a media file with a Telegram file ID; format is media-specific and session-specific |
| `file_unique_id` | Present when the event carries a media file; stable content identifier used by the HTTP media endpoint |
| `media_status` | Present on every `message` and `edited_message` event, including text-only ones. Currently always `"pending"` (reserved; no other value is emitted yet) |
| `media_url` | Present when `file_unique_id` is set; URL of the media on tg-if's HTTP endpoint (see [`media_retrieval.md`](media_retrieval.md)) |
| `callback_id` | Present when `event_type` is `"callback_query"` — pass this as `callback_query_id` when answering |
| `callback_data` | Present when `event_type` is `"callback_query"` — the data string from the pressed inline button |
| `reaction_emoji` | Present when `event_type` is `"message_reaction_updated"` — the new emoji, or `""` when the last reaction was removed |
| `old_reaction_emoji` | Present when `event_type` is `"message_reaction_updated"` — previous emoji, or `null` if there was none |
| `reactions` | Present when `event_type` is `"message_reaction_count_updated"` — list of `{"emoji": ..., "count": ...}` for the message |

Fields set to `null` remain in the envelope; only the conditional fields above are omitted when they do not apply.

### Media payload

For `message` and `edited_message` events carrying media, `payload` is an object extracted from the Pyrogram media object. Keys are included only when Telegram provides a non-null value:

| Key | Type | Description |
|-----|------|-------------|
| `file_id` | string | Telegram file ID (also repeated at top level) |
| `file_unique_id` | string | Stable file identifier (also repeated at top level) |
| `file_size` | integer | Size in bytes; for photos, the largest available size |
| `mime_type` | string | MIME type of the file |
| `width`, `height` | integer | Media dimensions |
| `duration` | integer | Duration in seconds (audio, video, voice, video note) |
| `title`, `performer` | string | Audio metadata |
| `file_name` | string | Original file name (documents and similar) |
| `emoji` | string | Sticker emoji |

The scanned media attributes are, in order: `photo`, `video`, `audio`, `document`, `animation`, `voice`, `video_note`, `sticker`. `event_subtype` is the Telegram media type. `routing_context.media_type` carries the same value and `routing_context.has_media` is `true`.

Example:

```json
{
  "event_id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": 1706543210.123,
  "bot_id": "aibot",
  "event_type": "command",
  "event_subtype": "text",
  "chat_id": 12345,
  "user_id": 67890,
  "message_id": 100,
  "text": "/start",
  "caption": null,
  "command_args": [],
  "from_user": {
    "id": 67890,
    "is_bot": false,
    "first_name": "John",
    "last_name": null,
    "username": "john_doe",
    "language_code": "en"
  },
  "reply_to_message_id": null,
  "reply_to_message": null,
  "routing_context": {
    "chat_type": "private",
    "command": "start",
    "has_media": false,
    "user_role": null
  },
  "payload": {}
}
```

Example (message replying to another message):

```json
{
  "event_id": "550e8400-e29b-41d4-a716-446655440001",
  "timestamp": 1706543215.456,
  "bot_id": "aibot",
  "event_type": "message",
  "event_subtype": "text",
  "chat_id": 12345,
  "user_id": 67890,
  "message_id": 101,
  "text": "Thanks!",
  "caption": null,
  "command_args": null,
  "from_user": {
    "id": 67890,
    "is_bot": false,
    "first_name": "John",
    "last_name": null,
    "username": "john_doe",
    "language_code": "en"
  },
  "reply_to_message_id": 100,
  "reply_to_message": {
    "message_id": 100,
    "from_user": {
      "id": 11111,
      "is_bot": false,
      "first_name": "Alice",
      "last_name": "Smith",
      "username": "alice",
      "language_code": "en"
    },
    "from": {
      "id": 11111,
      "is_bot": false,
      "first_name": "Alice",
      "last_name": "Smith",
      "username": "alice",
      "language_code": "en"
    },
    "from_": {
      "id": 11111,
      "is_bot": false,
      "first_name": "Alice",
      "last_name": "Smith",
      "username": "alice",
      "language_code": "en"
    },
    "text": "What time works for you?",
    "caption": null
  },
  "routing_context": {
    "chat_type": "private",
    "command": null,
    "has_media": false,
    "user_role": null,
    "is_reply": true,
    "is_forward": false
  },
  "payload": {}
}
```

> **Deprecation note:** `reply_to_message.from` and `reply_to_message.from_` mirror
> `reply_to_message.from_user` and will be removed in a future release. New
> subscribers must read `from_user`.

### Edited Message Events

When `event_type` is `"edited_message"`, the envelope carries the same fields as a regular message or command, but reflects the **updated** content after a user edited their message. Edited commands arrive with `event_type: "edited_message"`, `command_args` set and the updated `text`; the routing rule must therefore match `event_type: edited_message` (not `command`). Edited media (for example a changed photo caption) includes `file_id`, `file_unique_id`, `media_status`, `media_url` and the media `payload` when the edited message carries media.

The routing key is the `target` of the matched rule, for example `incoming.events.aibot.edited_message.text` by convention. Example (edited command):

```json
{
  "event_id": "550e8400-e29b-41d4-a716-446655440002",
  "timestamp": 1706543220.789,
  "bot_id": "aibot",
  "event_type": "edited_message",
  "event_subtype": "text",
  "chat_id": 12345,
  "user_id": 67890,
  "message_id": 100,
  "text": "/start help",
  "caption": null,
  "command_args": ["help"],
  "from_user": {
    "id": 67890,
    "is_bot": false,
    "first_name": "John",
    "last_name": null,
    "username": "john_doe",
    "language_code": "en"
  },
  "reply_to_message_id": null,
  "reply_to_message": null,
  "routing_context": {
    "chat_type": "private",
    "command": "start",
    "has_media": false,
    "user_role": null
  },
  "payload": {}
}
```

### Callback Events

When a user presses an inline button carrying `callback_data`, tg-if publishes an event with `event_type: "callback_query"`. The event identifies the user (`user_id`, `from_user`), the chat and message holding the button (`chat_id`, `message_id`), the query (`callback_id`) and the button data (`callback_data`).

| Field | Type | Description |
|-------|------|-------------|
| `callback_id` | string | Telegram callback query ID — pass it as `callback_query_id` in `answer_callback_query` |
| `callback_data` | string | Data attached to the pressed inline button (decoded to text if Telegram sent bytes) |
| `message_id` | integer or null | ID of the message containing the button — use it with `chat_id` in `edit_message_text` or `edit_message_reply_markup`; `null` if the button came from an inline-mode result without a message |
| `chat_id` | integer | Chat containing the button message, or `0` if unavailable |
| `routing_context` | object | Only `chat_type` is populated; every other routing field is `false` or `null` |

`text`, `caption`, `command_args`, `reply_to_message_id` and `reply_to_message` are `null`, and `payload` is `{}`. Buttons that use `url` or `web_app` do not produce callback events.

```json
{
  "event_id": "550e8400-e29b-41d4-a716-446655440001",
  "timestamp": 1706543215.456,
  "bot_id": "aibot",
  "event_type": "callback_query",
  "event_subtype": "text",
  "chat_id": 12345,
  "user_id": 67890,
  "message_id": 42,
  "text": null,
  "caption": null,
  "command_args": null,
  "from_user": {
    "id": 67890,
    "is_bot": false,
    "first_name": "John",
    "last_name": null,
    "username": "john_doe",
    "language_code": "en"
  },
  "reply_to_message_id": null,
  "reply_to_message": null,
  "routing_context": {
    "chat_type": "private"
  },
  "callback_id": "cq_99",
  "callback_data": "option_1",
  "payload": {}
}
```

How to answer and edit the message in response is described in [Callback Query Flow](#callback-query-flow).

### Reaction Events

Reaction events are ordinary envelopes routed by rules like any other event. Both have `event_subtype: "text"`, `text`, `caption` and `command_args` set to `null`, and `payload` set to `{}`.

`message_reaction_updated` fires per user when a reaction is added, changed or removed:

```json
{
  "event_id": "ru_42_1706543215",
  "timestamp": 1706543215.456,
  "bot_id": "aibot",
  "event_type": "message_reaction_updated",
  "event_subtype": "text",
  "chat_id": 12345,
  "user_id": 67890,
  "message_id": 42,
  "text": null,
  "caption": null,
  "command_args": null,
  "from_user": {
    "id": 67890,
    "is_bot": false,
    "first_name": "John",
    "last_name": null,
    "username": "john_doe",
    "language_code": "en"
  },
  "reply_to_message_id": null,
  "reply_to_message": null,
  "routing_context": {
    "chat_type": "supergroup",
    "has_media": false,
    "media_type": null,
    "user_role": null,
    "command": null,
    "is_reply": false,
    "is_forward": false,
    "reaction_emoji": "👍",
    "old_reaction_emoji": null
  },
  "reaction_emoji": "👍",
  "old_reaction_emoji": null,
  "payload": {}
}
```

`message_reaction_count_updated` fires when the aggregate counts on a message change. It carries the full `reactions` list (`{"emoji": ..., "count": ...}`) at top level; `routing_context.chat_type` is always `"private"` for this event because Telegram does not include the chat type in the update:

```json
{
  "event_id": "rc_42_1706543215",
  "timestamp": 1706543215.456,
  "bot_id": "aibot",
  "event_type": "message_reaction_count_updated",
  "event_subtype": "text",
  "chat_id": -1001234567890,
  "user_id": 0,
  "message_id": 42,
  "text": null,
  "caption": null,
  "command_args": null,
  "from_user": null,
  "reply_to_message_id": null,
  "reply_to_message": null,
  "routing_context": {
    "chat_type": "private",
    "has_media": false,
    "media_type": null,
    "user_role": null,
    "command": null,
    "is_reply": false,
    "is_forward": false
  },
  "reactions": [
    { "emoji": "👍", "count": 3 }
  ],
  "payload": {}
}
```

---

## 1. `outgoing.responses`

**Purpose:** Subscribers send Telegram messages, edits, callback answers and deletions.

**Route:** publish to exchange `tg-if.responses` with routing key `response`. tg-if consumes from the durable `outgoing.responses` queue. See [`delivery_semantics.md`](delivery_semantics.md) for ack, retry and failure behaviour.

### Envelope

```json
{
  "response_id": "660e8400-e29b-41d4-a716-446655440001",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": 1706543215.456,
  "bot_id": "aibot",
  "chat_id": 12345,
  "response_type": "text",
  "payload": { "text": "Hello from tg-if", "reply_to_message_id": 100 },
  "reply_to": "amq.gen-my-reply-queue"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `response_id` | string | yes | Caller-generated identifier for this response; echoed in the delivery result. Not checked for uniqueness |
| `correlation_id` | string | yes | Identifier of the originating event (normally the event's `event_id`); echoed in the result |
| `timestamp` | number or string | no | Defaults to the current time; informational only |
| `bot_id` | string | yes | Configured bot that performs the action |
| `chat_id` | integer | yes | Target chat. Always required, even for `answer_callback_query` (where it is not forwarded to Telegram) |
| `response_type` | string | yes | One of the ten values in [Supported Response Types](#supported-response-types) |
| `payload` | object | no | Method arguments; defaults to `{}`. See [Payload rules](#payload-rules) |
| `reply_to` | string | no | Queue name for the delivery result. See [Delivery Results](#delivery-results) |

Unknown top-level fields are ignored. A body that is missing a required field or has the wrong type fails validation; it is retried and then dead-lettered, and no `reply_to` result is sent because the envelope itself could not be parsed.

### Supported Response Types

tg-if maps `response_type` to a method on its Telegram client. There are **ten** supported types: six send operations, two message edits, the callback answer and message deletion.

| `response_type` | Telegram call | Required payload keys | Optional payload keys | Notes |
|-----------------|---------------|-----------------------|-----------------------|-------|
| `text` | `send_message` | `text` | `parse_mode`, `reply_to_message_id`, `reply_markup`, `disable_web_page_preview`, `disable_notification`, `protect_content`, and other PyroTGFork `send_message` kwargs | Basic text message |
| `photo` | `send_photo` | `photo` | `caption` (default `""`), `parse_mode`, `reply_to_message_id`, `reply_markup`, and other `send_photo` kwargs | `photo` is a file ID, URL or `upl_<hash>` |
| `video` | `send_video` | `video` | `caption` (default `""`), `parse_mode`, `reply_to_message_id`, `reply_markup`, and other `send_video` kwargs | Same media value forms as `photo` |
| `document` | `send_document` | `document` | `caption` (default `""`), `parse_mode`, `reply_to_message_id`, `reply_markup`, and other `send_document` kwargs | Same media value forms as `photo` |
| `audio` | `send_audio` | `audio` | `caption` (default `""`), `parse_mode`, `reply_to_message_id`, `reply_markup`, and other `send_audio` kwargs | Same media value forms as `photo` |
| `media_group` | `send_media_group` | `media`: list of `{"type": "photo" \| "video", "media": string, "caption"?: string}` | `reply_to_message_id`, plus other `send_media_group` kwargs | Only `type`, `media` and `caption` are read from each item and converted to `InputMediaPhoto`/`InputMediaVideo`; any other item type fails. An empty list sends nothing but is still reported as delivered. `reply_markup` is not supported |
| `edit_message_text` | `edit_message_text` | `message_id`, `text` | `parse_mode`, `reply_markup`, and other `edit_message_text` kwargs | Edits the text of a message in `chat_id`. Include `reply_markup` to replace the keyboard; omitting it sends no markup with the edit |
| `edit_message_reply_markup` | `edit_message_reply_markup` | `message_id` | `reply_markup` | Replaces only the inline keyboard. Omit `reply_markup` to remove the keyboard. No other payload keys are accepted |
| `answer_callback_query` | `answer_callback_query` | `callback_query_id` | `text`, `show_alert` (default `false`), `url`, `cache_time` (default `0`), plus other `answer_callback_query` kwargs | Acknowledges a button press. Use the event's `callback_id` as `callback_query_id`. `chat_id` is required in the envelope but **not forwarded** |
| `delete_message` | `delete_messages` | `message_ids` (integer or list of integers); `message_id` is accepted as an alias | — | Deletes one or more messages in `chat_id`. No other payload keys (including `revoke`) are accepted |

### Payload rules

- `payload` keys become keyword arguments of the corresponding Telegram client method. `chat_id` is added from the envelope for every type except `answer_callback_query`; do **not** put `chat_id` inside `payload` or the call fails with a duplicate keyword argument and is retried/dead-lettered.
- `reply_to_message_id` is converted to Telegram reply parameters. It applies to the send methods (`text`, `photo`, `video`, `document`, `audio`, `media_group`).
- `parse_mode` accepts Pyrogram `ParseMode` values such as `"html"`, `"markdown"` and `"disabled"`. If omitted, Pyrogram's default applies.
- Media values (`photo`, `video`, `document`, `audio` and each `media_group` item's `media`) may be a Telegram `file_id`, an HTTP(S) URL, an `upl_<hash>` reference from the upload endpoint, or a path that exists on tg-if's own filesystem. See [Media File Upload](#11-media-file-upload).
- Unknown payload keys are passed through to PyroTGFork. A key the underlying method does not accept raises an error, which is retried and then dead-lettered with no `reply_to` result; validate payloads on the subscriber side and monitor the `dead-letter` queue.
- An unsupported `response_type` is logged and the message is acked without sending anything or publishing a delivery result.

### Inline Buttons (`reply_markup`)

Buttons are attached with the `reply_markup` payload key on `text`, `photo`, `video`, `document`, `audio`, `edit_message_text` and `edit_message_reply_markup`. Construct the markup as **a JSON array of rows, each row an array of button objects** — not the Bot API `{"inline_keyboard": [...]}` wrapper:

```json
"reply_markup": [
  [
    { "text": "Open site", "url": "https://example.com" },
    { "text": "Open app", "web_app": { "url": "https://app.example.com" } }
  ],
  [
    { "text": "Option A", "callback_data": "option_a" },
    { "text": "Option B", "callback_data": "option_b" }
  ]
]
```

Each button object requires `text` and at least one of these keys:

| Key | Type | Result |
|-----|------|--------|
| `callback_data` | string | Pressing the button publishes a `callback_query` event carrying this string. Telegram limits it to 1–64 bytes; tg-if does not validate the length |
| `url` | string | Opens an external URL; no callback event is produced |
| `web_app` | object | `{"url": "https://..."}` with a non-empty URL; opens a Telegram Web App; no callback event is produced |

If a button contains more than one of these keys, tg-if applies precedence `web_app` > `callback_data` > `url`. Unknown button keys are ignored. A button without any of the three keys fails validation inside the handler, and an empty outer list `[]` also fails; both are retried and dead-lettered. Omit `reply_markup` when no keyboard is wanted.

To remove an existing keyboard, send `edit_message_reply_markup` with only `message_id` and no `reply_markup`. To replace it, include the new array.

### Callback Query Flow

1. A user presses a button with `callback_data`. tg-if publishes a `callback_query` event containing `callback_id`, `callback_data`, `chat_id` and `message_id` (see [Callback Events](#callback-events)).
2. Publish `answer_callback_query` using the event's `callback_id` as `callback_query_id`. Telegram requires answers to be quick, so send this first. `text` shows a toast; `show_alert: true` shows a modal alert instead; `url` opens a URL.
3. Publish `edit_message_text` with `chat_id` and `message_id` from the event to replace the message text and/or callback keyboard.
4. Alternatively publish `edit_message_reply_markup` with the same `chat_id` and `message_id` to change only the keyboard without touching the text.

Both messages below are complete `outgoing.responses` envelopes for the event shown in [Callback Events](#callback-events):

```json
{
  "response_id": "resp-cb-1",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440001",
  "bot_id": "aibot",
  "chat_id": 12345,
  "response_type": "answer_callback_query",
  "payload": {
    "callback_query_id": "cq_99",
    "text": "Processing...",
    "show_alert": false
  }
}
```

```json
{
  "response_id": "resp-cb-2",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440001",
  "bot_id": "aibot",
  "chat_id": 12345,
  "response_type": "edit_message_text",
  "payload": {
    "message_id": 42,
    "text": "Done! Choose another option:",
    "reply_markup": [
      [{ "text": "Restart", "callback_data": "restart" }]
    ]
  }
}
```

The callback handler takes no action automatically: the pressed button stays as it is until a subscriber sends an edit or answers the query. Each response is an independent AMQP message with its own `response_id`; tg-if processes them in publish order.

### Delivery Results

If the request includes `reply_to`, tg-if publishes a delivery status to that queue (via the default exchange).

| Field | Type | Description |
|-------|------|-------------|
| `response_id` | string | Echoes the original `response_id` |
| `correlation_id` | string | Echoes the original `correlation_id` |
| `bot_id` | string | Echoes the original `bot_id` |
| `chat_id` | integer | Echoes the original `chat_id` |
| `message_id` | integer or null | ID of the message returned by Telegram on successful single-message sends; `null` on failure and for operations that return no single message (`media_group`, `answer_callback_query`, `delete_message`) |
| `status` | string | `"delivered"` or `"failed"` |
| `error_type` | string or null | Error identifier, e.g. `"USER_IS_BLOCKED"`, `"CHAT_WRITE_FORBIDDEN"`, `"PEER_ID_INVALID"`, or `"UNKNOWN_BOT"`; `null` on success |
| `error_message` | string or null | Full error description; `null` on success |
| `timestamp` | string (ISO-8601) | When the result was produced |

```json
{
  "response_id": "660e8400-e29b-41d4-a716-446655440001",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440000",
  "bot_id": "aibot",
  "chat_id": 12345,
  "message_id": null,
  "status": "failed",
  "error_type": "USER_IS_BLOCKED",
  "error_message": "Telegram says: [400 USER_IS_BLOCKED] ... The user blocked you",
  "timestamp": "2025-01-01T00:00:01.234"
}
```

A result is sent for successful deliveries, terminal Telegram errors and unknown `bot_id`. No result is sent for unknown `response_type`, invalid JSON, envelope validation failures, or errors that exhausted their retries (those go to the dead-letter queue). Results are best-effort: if the broker connection is unavailable or the `reply_to` queue does not exist, the result is dropped and not retried (tg-if logs a warning when the broker connection is unavailable). See [`delivery_semantics.md`](delivery_semantics.md#outcomes) for the complete outcome table.

---

## 1.1 Media File Upload

For files larger than ~16 MB — or when the subscriber prefers not to inline binary data in AMQP messages — tg-if supports a two-step upload flow:

1. **POST /upload/{bot_id}** — upload the file via HTTP multipart
2. **OutgoingResponse** — reference the file via `upl_<SHA256>` in the payload

tg-if resolves `upl_<hash>` at send time: if a Telegram `file_id` is already cached it uses it directly (fast path); otherwise it sends the bytes via PyroTGFork and caches the returned `file_id` for reuse.

See the full protocol spec (Español): [`doc/subscriber_media_interface_esp.md`](subscriber_media_interface_esp.md)

### Supported key types

Any file-typed payload key works with `upl_<hash>`:

- `photo`, `video`, `document`, `audio`
- `media` items inside `media_group`

Non-`upl_` values pass through unchanged — mixed usage is supported (e.g. `document: "upl_abc", thumb: "file_id_xyz"`).

> **Raw filesystem paths are not shared.** A media value like `/mnt/ram/clip.mp4`
> is resolved against tg-if's own filesystem. If the file does not exist on
> tg-if, the send fails with an error explaining the upload contract (the
> message is retried and then dead-lettered) — the subscriber's local
> filesystem is not visible to tg-if. Files that live
> on the subscriber side must be uploaded via `POST /upload/{bot_id}` and
> referenced as `upl_<hash>`.

### Admin commands

Use these via the admin bot:

| Command | Purpose |
|---------|---------|
| `/upload-list [--bot B]` | List upload records |
| `/upload-prune --older-than Nd [--bot B] [--keep-first N] [--max-size M]` | Prune old records matching criteria |
| `/upload-purge [--confirm] [--bot B]` | Purge all upload data |

---

## 2. `media-config`

**Purpose:** Subscribers set media download policies (eager vs lazy caching) per scope.

**Route:** publish to exchange `tg-if.responses` with routing key `media-config`; tg-if consumes from the durable `media-config` queue.

Invalid messages are logged, acked and dropped (an admin notification is sent when configured); they do not go to the dead-letter queue. Rules are applied in arrival order while tg-if is running, and the queue buffers messages while tg-if is down.

### Message

```json
{
  "scope": "user",
  "scope_id": "12345",
  "content_types": ["photo", "video"],
  "action": "eager"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `scope` | string | `"global"`, `"chat"`, or `"user"` |
| `scope_id` | string | `chat_id` or `user_id` (null for global) |
| `content_types` | list | Media types, or `["all"]` |
| `action` | string | `"eager"` (download immediately) or `"lazy"` (download on first access) |

Precedence: user > chat > global. Last-added rule wins at same scope.

---

## 3. `subscriber-commands`

**Purpose:** Subscribers register bot commands for Telegram's bot command menu. tg-if merges registrations across subscribers and calls `set_bot_commands` on the affected bot for each accepted request.

**Route:** publish to exchange `tg-if.responses` with routing key `subscriber-commands`; tg-if consumes from the durable `subscriber-commands` queue. Messages are processed as they arrive after the consumer starts, not only once at startup, and the queue buffers them while tg-if is down. The registry is in memory: after a tg-if restart, subscribers should re-register their commands so conflicts and the Telegram menu stay accurate.

A message with an invalid envelope is logged, acked and dropped with no response and no dead-letter entry. For a valid envelope targeting an unknown bot, a conflicting command, or a failed `set_bot_commands` call, tg-if replies with `status: "nok"` if `reply_to` was provided.

> **Command naming rules:** Command names may only contain lowercase letters (`a-z`),
> digits (`0-9`), and underscores (`_`). Hyphens are automatically converted to
> underscores when stored. Incoming commands from Telegram users also normalize
> hyphens to underscores — both `/gb-start` and `/gb_start` produce
> `command: "gb_start"` in the event envelope. This convention ensures
> compatibility with Telegram's Bot API while accepting both forms from users.

### Request — Register

```json
{
  "action": "register",
  "bot_id": "aibot",
  "subscriber_id": "svc_1",
  "commands": [
    { "command": "start", "description": "Start the bot" },
    { "command": "help", "description": "Show help" }
  ],
  "reply_to": "amq.gen-abc123"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `action` | string | `"register"` or `"deregister"` |
| `bot_id` | string | Which bot to register commands for |
| `subscriber_id` | string | Your unique identifier |
| `commands` | list | `[{command, description}, ...]` |
| `reply_to` | string | Queue name for the response (optional) |

### Request — Deregister

```json
{
  "action": "deregister",
  "bot_id": "aibot",
  "subscriber_id": "svc_1",
  "reply_to": "amq.gen-abc123"
}
```

### Response

Published to the `reply_to` queue via the default exchange:

```json
{
  "status": "ok",
  "registered": ["start", "help"],
  "conflicts": []
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | `"ok"` or `"nok"` |
| `registered` | list | Command names that were registered/removed |
| `conflicts` | list | Conflict details if status is `"nok"` |

On conflict (same command name registered by another subscriber):

```json
{
  "status": "nok",
  "registered": [],
  "conflicts": [
    "command 'start' already registered by subscriber 'svc_2'"
  ]
}
```
