# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [1.12.2] - 2026-11-30

### Fixed
- **A contact who scanned the invite is no longer refused on Delta Chat core 2.59** with
  `dm_policy: pairing`. That core still reports `is_verified`, false for such contacts, and the plugin
  took that as final instead of reading its SecureJoin marker. The marker now counts for key contacts;
  for other contacts a reported `is_verified` stays authoritative.

## [1.12.1] - 2026-11-30

### Fixed
- **Voice calls on Hermes installs that manage plugin packages** (Hermes 0.21.5 and later, and every
  per-user install with its own environment): `plugin.yaml` now declares `aiortc` and `av`, so Hermes
  installs them. Before, such an install had no voice packages and the log said
  `Voice calls disabled: No module named 'av'`. Older Hermes versions ignore the field; their voice
  setup is unchanged.

### Changed
- This project is now independent of
  [Simon-Laux/hermes-deltachat-platform](https://github.com/Simon-Laux/hermes-deltachat-platform):
  it left that repository's fork network on 2026-10-26. Upstream releases are
  still reviewed and ported where they fit. The README says what differs, and
  `plugin.yaml` now names the maintainer as author, crediting the original.

## [1.12.0] - 2026-10-26

Ports from upstream 2.1.0 (Simon-Laux/hermes-deltachat-platform).

### Upgrade notes: what can change on a working install

- **NixOS with voice calls: rebuild `~/.hermes/aiortc-env`.** It now needs
  `numpy`, and its Python must match Hermes's: 3.14 since Hermes 0.21.6, 3.12
  for 0.21.5. With the old env calls stay disabled and `gateway.log` shows
  `Voice calls disabled: ...`; text messaging keeps working. See
  [docs/nixos-installation.md](docs/nixos-installation.md).
- **Calls use your configured STT provider and model** (the `stt` section of
  `config.yaml`), like voice messages. They used to force Whisper `medium`,
  which made every cloud provider fail with `Invalid model: medium`. To keep
  `medium` for local Whisper, set `stt.local.model: medium`.
- **Replies arrive as one message.** Hermes no longer streams into Delta Chat:
  it used to send a first message with a `▉` cursor that this adapter could
  never edit away.
- **A bare `.xdc` path in a reply is only sent if the file exists on the
  host.** A path mentioned in prose stays text. In the Docker sandbox the agent
  must send apps with a `MEDIA:` tag; a bare `/workspace/…` mention is no longer
  sent (it was re-sent on every later reply that mentioned it).
- **Incoming calls need Hermes' explicit yes.** When Hermes' authorization
  check fails or returns no verdict, the call is now declined instead of
  answered.
- **The webxdc skill is registered as `deltachat-platform:webxdc-converter`**
  (the agent was told a name with a `plugin:` prefix that never resolved), and
  its unused `scripts/` were removed.

### New
- **"Call me" works.** `dc_start_call` without a `chat_token` rings the chat
  the request came from, and the agent is told it can phone the user. It
  refuses a chat that is already on a call or still dialling one.
- **Answer with reactions:** 👍 approves and 👎 cancels slash-command
  confirmations (`/reset`, `/new`, …), and 1️⃣–9️⃣ picks an option when the
  agent asks a multiple-choice question. Same authorization as approval
  reactions.
- **Quote-replies with a photo, file or voice message** carry the quoted
  message to the agent, as text replies already did.
- **The text chat can look up what was said on a call:** the "call ended"
  note names the call's session.
- **Videos arrive as videos** (Hermes `MessageType.VIDEO`), not documents.
- **Hermes' inbound size cap (`gateway.max_inbound_media_bytes`) applies to
  every attachment.** An oversized one reaches the agent as a note.
- **The bundled webxdc skill was reworked** (upstream): one script packages and
  checks the `.xdc`, the API reference matches the spec, and the skill lists
  Delta Chat's limits and pitfalls.
- **CI**: GitHub Actions run the test suite (Python 3.12 and 3.14), `black`
  and `flake8` on every push and pull request.

### Fixed
- Calls whose peer vanished (network lost, app killed) are hung up after about
  30 s instead of staying "active" forever.
- An outgoing call that died while connecting no longer sends its greeting as
  a text message; a bad answer SDP ends the call instead of leaving the chat
  "on a call".
- Two replies in one turn (a line before a tool, then the answer) are spoken
  one after the other instead of interleaved.
- "OK", "Thanks" and "Bye" spoken on a call are no longer dropped as Whisper
  hallucinations.
- The first call on a fresh install gets its Whisper warm-up; the warm-up runs
  off the call loop and only for local STT.
- STT failures, a missing TURN server and crashes of call background tasks are
  logged at ERROR instead of leaving a silent, deaf call.
- A missing `aiortc`, `av` or `numpy` disables calls only; it used to make
  connect() fail and take text messaging down.
- Redialling a chat no longer loses the new call's routing or (in
  shared-history mode) its `DELTACHAT_CALL_MODEL` when the old call is torn
  down.
- A hung `deltachat-rpc-server` no longer freezes the gateway: the transport
  closes in a worker thread with bounded waits (35 s for core's own shutdown,
  then a kill), and connect() waits for a previous server to exit. A reader
  that dies retires the server so the gateway reconnects; a JSON line that is
  not an object no longer kills the reader. No more fixed 1 s startup sleep.
- Each attachment is sent once, however many times and spellings a reply
  names it; removing a path from the reply no longer removes the same path in
  a code sample.
- A quote of the bot's message from another chat no longer counts as a reply
  to the bot (it opened the mention gate).
- Message content stays out of INFO logs: captions, transcripts and cached
  file names are logged at DEBUG only.

## [1.11.2] - 2026-10-26

### Fixed

- **A human's long conversation with the bot in a group paused replies.**
  The bot-loop guard (`DELTACHAT_MAX_CONSECUTIVE_REPLIES`, default 20)
  counted every run of messages from one sender, so one person who sent 20
  messages in a row to the bot in a multi-member group got "Pausing
  replies in this chat — 20 in a row from the same sender". The gateway
  log showed `loop_guard tripped in chat <id>: sender <id> hit
  max_consecutive_replies=20`. Now a human sender never counts toward a
  run. A message from a human still ends the run of another sender. The
  rule for "human" is the same as for the bot-exchange guard: a contact
  that is not flagged `is_bot`, or an address in `DELTACHAT_HUMAN_USERS`.

## [1.11.1] - 2026-10-23

### Fixed

- **Hermes 0.22 refused every Delta Chat message.** The user saw
  "Hermes refused this message (invalid_params), so it was not saved or
  answered", and the gateway log showed `Native admission refused:
  invalid_params (metadata) platform=deltachat-platform`. Hermes 0.22
  admits metadata on inbound events only from WhatsApp. This plugin put
  `chat_id`, `message_id`, `is_group`, `from_id`, `dc_token`, and
  `participants` there.

### Changed

- Incoming `MessageEvent`s no longer carry `metadata`. On Hermes 0.21 the
  agent never saw that metadata, so nothing it read is lost. The chat
  token still travels in the text as `[dc:chat=<token>]`.
- For group messages, the other members now reach the agent as
  `channel_context` (`[Delta Chat group. Other members: Name <address>,
  ...]`). Both Hermes 0.21 and 0.22 put this in front of the message text.
  Before, the roster sat in metadata, which no Hermes version showed to
  the agent. A malformed roster entry is skipped and never drops the
  message.
- Outgoing `SendResult` metadata is unchanged.

## [1.11.0] - 2026-10-07

### Upgrade notes: what can change on a working install

This release tightens several defaults. Check the points below before you
restart the gateway. [docs/UPGRADING.md](docs/UPGRADING.md) has the same list
as a short checklist.

**The plugin may refuse to start**

- *An `allowlist` policy with no list.* If `dm_policy` or `group_policy` is
  `allowlist`, and neither its own list (`dm_allowed_users` /
  `group_allowed_users`) nor `allowed_users` names anyone, and
  `allow_all_users` is off, the plugin does not load. The gateway log shows
  `config validation error: DELTACHAT_DM_POLICY is 'allowlist' but neither
  DELTACHAT_DM_ALLOWED_USERS nor DELTACHAT_ALLOWED_USERS names anyone`.
  Earlier versions let every sender in with that configuration. Add the
  addresses, or set the policy you meant.
- *A Delta Chat database that is not the one Hermes knows.* On its first
  start 1.11.0 writes `<HERMES_HOME>/.deltachat-db-id` and stores the same ID
  in the account. After that, if the accounts directory is deleted, recreated
  with `setup.py` or replaced by another database, the adapter stops with
  `deltachat_db_mismatch` and logs the steps to start over. Back up the marker
  file together with the accounts directory. `hermes send` and headless cron
  run the same check.

**People the bot stops answering**

- *Anyone who writes by plain email.* A sender without a Delta Chat key is
  dropped: no reply, no rejection notice, no read receipt, only a DEBUG line
  (`Dropping message N from contact M: no key`). Such mail has a forgeable
  From address, and the allowlists match on that address.
- *Callers who may not message the bot.* Incoming calls used to be answered
  for anyone. They are now declined unless the caller passes `allowed_users`,
  `dm_policy` and Hermes' own authorization. The log shows
  `Declining call N from unauthorized contact M`.
- *Photos, files and voice messages without a caption, in a mention-gated
  group.* They used to slip past the mention gate. Now they need a caption
  that mentions the bot, or must quote-reply to one of its messages.
- *Groups where only bots talk.* The bot-exchange guard is now active without
  `DELTACHAT_HUMAN_USERS`. In a group with two or more other members it
  pauses after 12 messages in a row from contacts flagged as bots, until a
  human writes. Set `DELTACHAT_MAX_BOT_EXCHANGES=0` to turn it off.

**Settings that are read differently**

- *On/off values.* Only `1`, `true`, `yes` and `on` (any case) mean on.
  Everything else means off. Check your environment for these two cases:
  - `on` used to read as **off** for `DELTACHAT_REQUIRE_MENTION`,
    `DELTACHAT_ALLOW_ALL_USERS` and `DELTACHAT_SEND_REJECTION_REPLIES`. It
    now takes effect. `DELTACHAT_ALLOW_ALL_USERS=on` opens the bot to every
    sender.
  - Any non-empty value used to turn **on** `DELTACHAT_ENABLE_RAW_RPC` and
    `DELTACHAT_DEBUG`, `0` and `false` included. Values such as `enabled` now
    leave them off.
- *`DELTACHAT_RAW_RPC_ALLOWLIST`* set to a value that names no method (for
  example `,`) now allows nothing. It used to allow everything.
- *Numbers.* A value that is not a number, or is out of range, in
  `rate_limit_max`, `rate_limit_window`, `max_consecutive_replies` or
  `max_bot_exchanges` falls back to the default with a warning. It used to
  stop the adapter from starting.

**Agent tools that now refuse**

- *A chat token outside its own chat.* `dc_safe_rpc_call` and `dc_start_call`
  answer `This chat_token belongs to a different conversation` when the token
  was taken from another chat. Use `dc_send_message` to write to another
  chat. `dc_end_call` only ends the call of the chat it is used in. Cron jobs
  and CLI sessions are not affected.
- *More RPC methods.* `forward_messages`, `add_contact_to_chat`,
  `set_chat_ephemeral_timer`, `block_chat`, `set_chat_mute_duration`,
  `set_chat_visibility`, `send_locations_to_chat`, `place_outgoing_call`,
  `init_webxdc_integration` and the two SecureJoin QR methods are refused by
  both RPC tools and no longer listed by the spec tools.
- *File paths in `dc_safe_rpc_call`.* A path must pass Hermes' delivery policy
  and must not lie in a Delta Chat data directory or in `logs/`.
- *Image URLs on internal addresses.* `send_image_file` answers `Image URL
  points at a private or internal address` for loopback, private and
  link-local targets. If you serve images from your LAN, allow that in Hermes
  (`security.allow_private_urls`).

**Voice calls**

- *A custom `DELTACHAT_CALL_PROMPT`* does not get the new hang-up instruction
  by itself. Add it: the model must end its goodbye with `[[hangup]]`.
  `dc_end_call` still works, but on Hermes 0.21.5 the model often misses it.
- *Each call has its own session.* Inside a call the bot no longer sees
  earlier calls. The text chat still gets a note when a call ends. With
  `DELTACHAT_CALL_SHARED_HISTORY=true` nothing changes.
- *Only the final reply of a turn is spoken* (Hermes 0.21.5 and newer).
  Memory notices and tool progress are no longer read aloud.
- *An outgoing call that nobody answers* no longer adds "call ended" notes to
  the conversation.

**Where the invite link is**

- The `Bot address` log line and `get_status()["account_addr"]` now show the
  email address. They used to show the SecureJoin invite link. The link is in
  `invite.txt` (mode 0600) in the accounts directory, rewritten on every
  connect, and in `get_status()["invite_link"]`.
- **Gateway logs written by earlier versions still contain the invite link.**
  Under `dm_policy: pairing`, anyone who can read them can pair with the bot.
  Restrict or delete those logs.

**Other things you may notice**

- Rejected senders no longer get a read receipt.
- Earlier versions left one `call_*.wav` recording per spoken sentence in
  `<HERMES_HOME>/audio_cache/`. New ones are deleted after transcription. Old
  ones stay until you delete them.
- `setup.py` now creates the account in `DELTACHAT_DATA_DIR` when that is
  set. It used to ignore it.
- Tested with Hermes 0.21.5. On an older Hermes the chat-token binding and
  the final-reply-only rule are inactive, because they rely on what newer
  Hermes provides.

Ports from upstream 2.0.0 (Simon-Laux/hermes-deltachat-platform).

### Security
- `dc_safe_rpc_call` validates file paths. `send_msg` (`data.file`),
  `misc_send_msg`, `misc_set_draft`, `set_chat_profile_image` and
  `send_sticker` used to hand any host path to core, so a steered agent could
  send `~/.hermes/.env` or the account database into the chat — also from the
  Docker sandbox, because the RPC server runs on the host. Paths now go
  through Hermes' delivery policy; on top of that every Hermes profile's Delta
  Chat data dir and `logs/` are refused, compared by inode. A path-shaped
  parameter this code does not know refuses the call.
- `dc_safe_rpc_call` binds parameters by name. `[accountId, chatId] + params`
  assumed `chatId` is parameter 1; `search_messages` has it last.
- The RPC tools refuse 11 more methods: `forward_messages` (copies out of any
  other chat), the two SecureJoin QR methods (the QR text is the invite),
  `add_contact_to_chat`, `set_chat_ephemeral_timer`, `block_chat`,
  `set_chat_mute_duration`, `set_chat_visibility`, `send_locations_to_chat`,
  `place_outgoing_call` (use `dc_start_call`), `init_webxdc_integration`.
  `dc_rpc_spec` / `dc_chat_rpc_spec` no longer list refused methods.
- `DELTACHAT_ENABLE_RAW_RPC=0`, `false`, `no` or `off` now disables
  `dc_rpc_call`; any non-empty value used to enable it.
  `DELTACHAT_RAW_RPC_ALLOWLIST` / `_BLOCKLIST` are read per call, and an
  allowlist that is set but names nothing allows nothing. Every raw call is
  logged at WARNING as ACCEPTED or REFUSED.
- Incoming calls are declined unless the caller passes the sender rules a DM
  gets (`allowed_users`, `dm_policy`) and Hermes' own authorization. Calls
  used to be answered for anyone, loading STT first.
- The adapter refuses to start on a Delta Chat database that isn't the one
  this Hermes state was paired with. Hermes keys pairing approvals, sessions,
  `DELTACHAT_HOME_CHANNEL` and cron targets on contact and chat IDs, which a
  recreated database hands out again. A random ID is stored in the account
  (`ui.hermes.db_id`) and in `<HERMES_HOME>/.deltachat-db-id`; on mismatch the
  adapter stops with recovery steps. Existing installs adopt their current
  database on first start. `hermes send` / headless cron run the same check.

### Added
- Exec-approval prompts can be answered by reacting 👍 (approve once) or 👎
  (deny) to the prompt; `/approve` and `/deny` still work. A reaction only
  answers the prompt it was given to, only from a key contact that passes the
  adapter's sender rules and Hermes' authorization for that chat, and not
  past `allow_admin_from`. Prompts arriving during a voice call are not
  delivered.
- `/cmd@<name>` command addressing. One addressed to this bot (display name
  or a `mention_aliases` entry) reaches Hermes as a plain `/cmd`; in a group,
  one addressed to another name is ignored. A bare `/cmd` still reaches every
  bot.
- `DELTACHAT_COMMANDS_BIO=1` (or `commands_bio: true`) lists the gateway's
  slash commands in the bot's profile bio, below a `Hermes commands:` line;
  text above that line is kept. Off by default: core sends the bio with every
  message (~5 KB). Turning it off again removes the list.
- Videos are sent as videos (`send_video`) instead of a "couldn't send video"
  notice.
- The SecureJoin invite link is written to `invite.txt` (mode 0600) in the
  accounts dir on every connect; the log names the file.
- Voice calls hang up on goodbye: the bot ends its goodbye with `[[hangup]]`,
  which is stripped before TTS. A custom `DELTACHAT_CALL_PROMPT` must keep
  that instruction. `dc_end_call` stays available.

### Fixed
- `DELTACHAT_CALL_MODEL` was ignored on Hermes 0.21.5 (the message handler is
  a closure there, so the gateway runner lookup returned nothing). It is also
  installed before the greeting turn now, and an unreachable runner logs a
  WARNING.
- Voice calls no longer read status sends aloud (memory notices, tool
  progress, busy notices). Only the turn's final reply is spoken, on Hermes
  cores that mark it.
- Each voice call gets its own session (`call-<msg_id>`) instead of one
  ever-growing `call` thread.
- Replies to the internal "call ended" note are recognised by what they reply
  to instead of a per-chat counter, which could leak the reply or swallow the
  next real one. A non-numeric `reply_to` sends unquoted instead of failing.
- Cron delivery to a chat token failed with `invalid literal for int()`. A
  chat token is now accepted wherever an outbound chat id is, including
  `hermes send`.

Found by re-reading the fork:

### Security
- Senders without a key are dropped, silently and unread. A sender without
  one is plain unencrypted mail, whose From address anyone can forge, and
  `allowed_users` and the allowlists match on that address. Calls and
  approval reactions refuse them too. A sender whose contact cannot be loaded
  is dropped as well; under `dm_policy: open` it used to be let through.
  **People who wrote to the bot by plain email, without Delta Chat, are no
  longer answered.**
- A chat token only works from the chat it belongs to. `dc_safe_rpc_call` and
  `dc_start_call` refuse a token carried in from another conversation (the
  agent could pick one up from memory or a cron listing), and `dc_end_call`
  hangs up the calling chat's own call instead of the first active one. Cron
  jobs and CLI sessions, which have no calling chat, are unaffected, and
  `dc_send_message` stays cross-chat by design.
- `send_image_file` no longer fetches URLs that resolve to loopback, private
  or link-local addresses (cloud metadata endpoints included). Hermes' own
  `is_safe_url` decides when available, so `allow_private_urls` is honoured.
- The SecureJoin invite link was written to the gateway log at INFO on every
  connect, as "Bot address". `get_my_address()` preferred the invite link over
  the address, and under `dm_policy: pairing` whoever holds that link can
  reach the agent. It now returns the email address; the link is only in
  `invite.txt` and `get_status()["invite_link"]`.
- An `allowlist` policy that named nobody admitted everybody. With
  `dm_policy: allowlist` (or `group_policy: allowlist`) and neither the
  scoped list nor `DELTACHAT_ALLOWED_USERS` set, every sender passed — and
  Hermes core trusts an adapter under an `allowlist` policy without checking
  again. It now admits nobody, and `validate_config` refuses to start.
- `DELTACHAT_REQUIRE_MENTION=on` (and every other boolean setting given as
  `on`) read as off.
- A read receipt was sent before the access check, so a rejected sender still
  learned the bot had read them, also with `send_rejection_replies: false`.
  It is now sent only for accepted senders.
- An existing account is only removed and reprovisioned when core itself
  reports it as `Unconfigured`. A missing `addr` config key alone used to be
  enough to delete the account, its keys and every pairing.
- `setup.py` created the accounts directory world-readable (0755) until the
  adapter's first connect tightened it. It also ignored `DELTACHAT_DATA_DIR`,
  creating the account where the adapter would never look.
- `DELTACHAT_DEBUG=0` enabled debug logging, which logs every RPC request and
  response, passwords and invite links included.
- One on/off rule for every setting: `1`, `true`, `yes` and `on` are on,
  anything else is off. A typo no longer enables `dc_rpc_call` or debug
  logging.

### Fixed
- v1.8.1 never reached `main` (it only exists on `upstream-pr-clean`). Its
  three fixes are back: captionless images/files/voice no longer bypass the
  mention gate; image/file/voice messages go through the bot-loop and
  bot-exchange guards; the bot-exchange guard counts `is_bot` contacts, so
  `DELTACHAT_HUMAN_USERS` is optional and an unlisted human resets the count.
- Voice calls: a caller who hung up while the call was being answered left a
  leaked peer connection, or a dead call that stayed "active" for the chat
  until restart. The session is now registered before the SDP/ICE work and
  torn down on any failure.
- Voice calls: what was being said at hang-up ("bye") was transcribed after
  the call ended and answered, and the answer arrived as a text message,
  `[[hangup]]` marker included. Utterances for an ended call are dropped.
- Voice calls: every utterance left a WAV recording of the caller in
  `<HERMES_HOME>/audio_cache/` that nothing deleted. It is removed after STT.
- Voice calls: an outgoing call that was never answered injected "call ended"
  notes into the AI's history, contrary to docs/voice-calls.md. Only a call
  that went live gets them now.
- Voice calls: the dedicated call event loop was never closed on disconnect
  (file descriptors leaked per reconnect); a peer connection leaked when an
  outgoing call could not be placed.
- RPC transport: a non-JSON line on the server's stdout killed the reader
  thread, after which every call hung forever with the server still running.
  Such lines are skipped; a dead reader or writer thread now counts as a dead
  server, and the event listener escalates instead of retrying each second.
  A reply written just before the server exits is no longer reported as a
  failure. Request and response logging no longer formats every payload when
  debug logging is off.
- A typo in `rate_limit_max`, `rate_limit_window`, `max_consecutive_replies`
  or `max_bot_exchanges` crashed adapter construction; `rate_limit_max: 0`
  let one message through and then none. They fall back to the default with
  a warning.
- Fire-and-forget tasks (answering a call, speaking a reply) are now
  referenced until done, so they cannot be garbage-collected mid-flight.
- `dc_send_message` accepts a chat token in `DELTACHAT_HOME_CHANNEL`.
- Two module-level `asyncio.Lock`s were shared between the gateway loop and
  the separate event loops Hermes runs tool handlers on; under contention
  that raises or leaves the waiter hanging. The token lock is a thread lock
  now and the spec fetch needs none.
- The rate limiter kept one bucket per sender address forever. Idle ones are
  swept once more than 1024 are tracked.

## [1.10.0] - 2026-10-04

### Fixed
- `dm_policy: pairing` works on Delta Chat core >= 2.6x, which removed
  `Contact.is_verified` from the JSON-RPC API (core commit b1da53a). On those
  cores the field comes back absent, and the adapter used to treat that as
  unverified, so every DM was rejected even after a completed SecureJoin.
  A contact now counts as paired only when this account has recorded a
  completed SecureJoin against its own invite (`SecurejoinInviterProgress` at
  progress 1000 for a 1:1 chat, stored as `ui.hermes.paired.<contact_id>`).
  On older cores a present `is_verified` stays authoritative, including an
  explicit false. Reading the contact or the marker fails closed.

## [1.9.0] - 2026-10-01

### Added
- `standalone_sender_fn`: `hermes send` and headless cron can deliver to Delta
  Chat without a running gateway. It starts a short-lived `deltachat-rpc-server`,
  waits for server-side delivery, then closes it. If the gateway holds the
  database (`accounts.lock`), it returns a retryable error instead of opening a
  second writer. Supports text, `media_files` and `force_document`;
  `thread_id` is ignored (Delta Chat has no threads).

### Fixed
- webxdc-converter skill no longer hardcodes `/workspace/` in its copy-paste
  snippets, which failed on non-Docker deployments where that path does not
  exist (upstream #3). Snippets are cwd-relative; only the `MEDIA:` line uses
  an absolute path.

## [1.8.0] - 2026-09-27

### Changed
- Internal refactor (no intended behavior change): extracted helpers for
  duplicated logic — `_send_msg_data` (all `send_*` attachment methods),
  `_gate_mention` (one mention/quote-reply-to-self gate for text and
  non-text paths), `_apply_bot_guards`/`_guard_tripped`, `_reject`,
  `_is_destructive`, `_cfg_bool`/`_cfg_bounded_int` (constructor and
  `validate_config` now share one set of message-limit bounds),
  `_remap_container_path`; `CallManager._call_source`, `_log_sdp`,
  `_wait_for_connection`, `_take_one`; `setup.py` split into
  `_configure_transport`/`_choose_relay`. `_parse_chatmail_servers` renamed
  to `_parse_csv_unique` (it also parses mention aliases).
- A non-numeric `max_message_length`/`max_message_lines` now logs a warning
  before falling back to the default (previously silent), and
  `validate_config` reports both invalid and out-of-range values as
  "must be an integer between X and Y".
- `CallManager.consume_call_ack` now takes the state lock like the other
  drop counters.
- `send_voice` no longer logs each call and its kwargs at INFO; a
  successful send logs at DEBUG like the other `send_*` methods.

## [1.7.10] - 2026-09-17

### Fixed
- `docs/version-compatibility.md` and `_check_dc_version`'s docstring named
  the RPC key as `deltachat_version`; the real key (confirmed against a
  live `deltachat-rpc-server`) is `deltachat_core_version`, and the value
  carries a leading `v`. Also documents the existing fail-closed behavior
  on an undeterminable version. Pulled from upstream
  (Simon-Laux/hermes-deltachat-platform@1245bfc), which had already
  ported the fail-closed fix itself back from this fork's v1.4.1.

## [1.7.9] - 2026-09-17

### Fixed
- An image/file/voice message sent as a quote-reply to the bot's own
  message in a mention-gated group (`require_mention`/
  `require_mention_channels`) was silently dropped, even though the
  equivalent *text* quote-reply worked. `_handle_incoming_message` (text
  path) already treats a quote-reply to the bot's own message as an
  implicit mention via `_quote_is_self_authored`, but
  `_handle_non_text_message` — the separate path for images, files, and
  voice/audio — checked the caption against `_check_mention` with no such
  exemption. Real-world case: sending a screenshot in reply to what the
  bot just said in a mention-gated group (e.g. "OCEAN Support") never got
  a response. `_handle_non_text_message` now runs the same quote check
  before the mention gate.

### Tests
- `tests/test_adapter_integration.py`: added
  `test_reply_to_own_message_is_implicit_mention_for_image`.
- `tests/conftest.py`: `MockMessageType` was missing `PHOTO` (the adapter
  sends images as `MessageType.PHOTO`, not `IMAGE`) and `MockMessageEvent`
  was missing `media_urls`/`media_types` — no prior test exercised a
  non-text message actually reaching `handle_message()`, only the gating
  logic that stops before it.

## [1.7.8] - 2026-09-16

### Fixed
- The bot-loop and bot-exchange guards no longer trip in a DC "Group" that
  has only one other member (e.g. a solo-topic group like "Household"
  created for a single human). That one member is structurally the only
  possible sender, identical to a DM, so the guards' "stops once someone
  else chimes in" recovery path could never fire — a tripped guard there
  went permanently, silently dark (worse still with
  `send_rejection_replies: false`, which drops even the one-time notice).
  `_handle_incoming_message` now fetches the group roster before running
  either guard and skips both when it has one or zero other members
  (#2).
- Both guards now log a WARNING the first time a streak trips, regardless
  of `send_rejection_replies`. A group with 2+ members can still trip
  permanently if the *other* members simply go quiet for a while (they
  don't have to be silent forever, just quiet long enough for one sender
  to cross the threshold) — previously that left zero trace anywhere with
  `send_rejection_replies: false`, indistinguishable from a silent outage.

### Tests
- `tests/test_adapter_integration.py`: `test_loop_guard_still_trips_in_group`
  now mocks a real multi-member roster so the guard still applies where
  intended; added `test_loop_guard_does_not_trip_in_solo_member_group`
  covering the new skip path.

## [1.7.7] - 2026-09-10

### Fixed
- Chatmail account provisioning now uses Delta Chat 2.59's atomic
  `add_transport_from_qr()` instead of the deprecated
  `set_config_from_qr()` + `configure()` pair. On DC core 2.59 the legacy
  `configure()` RPC stayed pending until the gateway's 30s platform
  timeout, leaving a configured IMAP login but no self address. The
  redundant explicit-email `configure()` call was dropped for the same
  reason.
- `_setup_account` now checks `get_config(addr)` on the reused account. A
  cancelled provisioning run leaves an account record with no transport
  and no address; it cannot recover by reconnecting, so it is removed with
  `remove_account()` and reprovisioned instead of being adopted as-is.

### Tests
- `tests/test_adapter_integration.py`: updated for the new RPC sequence
  (`add_transport_from_qr`, no trailing `configure`) and added the
  incomplete-account reprovision path.

## [1.7.6] - 2026-08-31

### Changed
- `_strip_markdown` now flattens GFM pipe tables in Delta Chat outbound text.
  A line containing `|` immediately followed by a delimiter row
  (`| --- | --- |`, alignment colons allowed, outer pipes optional) is
  treated as a table: each body row becomes `header1: cell1, header2: cell2`
  (or just the cells joined by `, ` when the row width doesn't match the
  header). Lines with stray `|` but no delimiter row underneath are left
  untouched. Runs first in the formatter, before fenced-code stripping — a
  pipe table written inside a ``` fence would also be flattened (noted in
  code; add fence tracking if it ever matters).

### Tests
- `tests/test_adapter.py`: added table cases to `TestStripMarkdown` — basic
  flatten, no outer pipes, alignment colons, table surrounded by prose, and
  stray non-table pipes left alone.

## [1.7.5] - 2026-08-31

### Changed
- A dead event listener is now reported to the Hermes gateway instead of being restarted in-process. Previously `_event_supervisor` restarted the listener up to 3 times in 60s and then called `disconnect()` — but the gateway was never told, so the platform was never queued for reconnect, and the inner `except Exception` in `_event_listener` swallowed every error so the give-up path was effectively unreachable anyway. A dead `deltachat-rpc-server` therefore produced a permanent 1-per-second error log with `is_connected` still `True` and no recovery. `_event_supervisor` is removed. `_event_listener` now runs the poll loop in a `try/finally`; if the loop ever exits while `self.is_connected` is still true — the RPC subprocess exited, or the task was cancelled by something other than `disconnect()` — it calls `_set_fatal_error(..., retryable=True)` + `_notify_fatal_error()`, the same `BasePlatformAdapter` contract IRC/Telegram and the other bundled adapters use. Hermes's `_handle_adapter_fatal_error` then drops this adapter and `_platform_reconnect_watcher` rebuilds a fresh one (respawning the RPC server) with 30s→300s backoff. The adapter deliberately does not restart the listener itself — an adapter-side supervisor races that watcher and keeps the RPC subprocess and accounts-dir lock alive, blocking the replacement.
- `_handle_listener_error()` distinguishes a transient RPC error (logged, retried after 1s, counted in `_crash_times` / the new `event_listener_errors` stat) from a dead subprocess: `_rpc_server_exit_code()` probes `transport.process.poll()`, and any exit code — `0` included — stops the loop and escalates as fatal code `rpc_server_died`. Builds on the v1.7.3 transport fix, which is what makes `get_next_event()` reliably *raise* (rather than hang) once the server is gone.

### Fixed
- `disconnect()` now runs `_cleanup()` from a `finally`, so a raising `CallManager.teardown()` can no longer skip it and leak the RPC subprocess + accounts-dir lock. `_on_listener_done` (was `_on_event_task_done`) logs an escaped listener crash with `exc_info`.

### Tests
- `tests/conftest.py`: `MockBasePlatformAdapter` gains the fatal-error contract (`is_connected`, `has_fatal_error`, `fatal_error_code`/`message`/`retryable`, `set_fatal_error_handler`, `_set_fatal_error`, `_notify_fatal_error`) and now mirrors the real base's `_running`-is-`is_connected` and its refusal to downgrade a recorded fatal error.
- `tests/test_adapter_integration.py`: `TestEventSupervisor` replaced with `TestListenerDeathEscalation` (transient-error retry vs dead-server escalation, cancellation-while-connected, gateway notify, deliberate-disconnect is not a crash, no self-restart) and `TestListenerDoneCallback`.
- Added `tests/test_rpc_server_death.py`: the `_rpc_server_exit_code()` probe, transient-vs-dead handling in `_handle_listener_error()`, and `disconnect()`/`_cleanup()` resilience.

## [1.7.4] - 2026-08-31

### Changed
- Delta Chat outbound text messages are now kept short and plain by default.
  The old behavior converted any reply over 40 lines into a styled HTML part
  (`_format_html_message`, now removed); Delta Chat's HTML view is a poor fit
  for conversational replies and the markdown markers still leaked into the
  plain-text fallback. Every outbound text reply now runs through a
  deterministic pipeline — markdown-strip → line/character split → send:
  - `_strip_markdown` additionally normalizes `*`/`+`/`•` bullet markers to
    `- `, handles closed ATX headings (`## x ##`), and drops fenced-code info
    strings while keeping the code body and its indentation. Headings,
    emphasis, links (`label (url)`), URLs, and ordinary punctuation are
    handled as before.
  - `_split_message` takes a new `max_lines` argument and splits a reply that
    exceeds either the line limit or the character limit at paragraph/line
    boundaries into ordered messages, each within both limits. Only a single
    line longer than the character limit falls back to a hard word-boundary
    split, which logs at `WARNING`. Nothing is truncated; only the first
    message carries the quote-reply.
  - New `DELTACHAT_MAX_MESSAGE_LINES` (config `max_message_lines`), default
    `20`, range 1–200. `DELTACHAT_MAX_MESSAGE_LENGTH` is unchanged.
  Attachments, voice messages, generated documents, replies, file delivery,
  the stored conversation, and every non-Delta Chat surface are unaffected.

### Docs
- `docs/CONFIGURATION.md` gains an "Outbound message formatting" section with
  the pipeline, the new variable, and profile-by-profile rollout/validation
  notes. `Agents.md` and `plugin.yaml` document the new variable.

### Tests
- `tests/test_adapter.py`: extended `TestStripMarkdown` (bullets, numbered
  lists, closed headings, fenced-code body, URL/punctuation/Unicode
  preservation) and `TestSplitMessage` (line-count split, exact-boundary,
  one-over boundary, long paragraph, lists, Unicode combining marks,
  multi-part ordering, default line limit).
- `tests/test_adapter_integration.py`: replaced `TestHTMLFormatting` with
  `TestPlainTextDelivery`, covering markdown-free delivery, ordered
  multi-message split, single-message short replies, and first-chunk-only
  quote-reply through the real `send()` path.

## [1.7.3] - 2026-08-31

### Fixed
- A dead `deltachat-rpc-server` no longer hangs its callers forever. `vendor/deltachat2/transport.py`'s `_Result.wait()` was a bare untimed `threading.Event.wait()`: when the RPC subprocess exited, the reader loop resolved every *in-flight* call with a disconnect error, but the writer loop then died silently on `BrokenPipeError`, so every *subsequent* `call()` queued a request that was never written and blocked its thread permanently — with `is_connected` still reporting `True`. `call()` now fast-fails when `process.poll()` shows the subprocess is gone, polls in 1s slices while it waits (a legitimate slow call keeps waiting as long as the server is alive), and raises `JsonRpcError` the moment the subprocess exits mid-call. The pending-caller wake-up (`_fail_all_pending()`) now fires from the writer loop's `finally` as well as the reader loop's. Reported by upstream as [issue #16](https://github.com/Simon-Laux/hermes-deltachat-platform/issues/16).
- `_cleanup()` now marks the adapter disconnected. It is the failure path out of `connect()` as well as part of `disconnect()`, so a failed connect previously left the prior runtime status in place.
- `disconnect()` wraps `CallManager.teardown()` in a guard. A raising teardown used to skip `_cleanup()` entirely, leaking the RPC subprocess and the accounts-dir lock — which then blocks any replacement adapter from connecting.
- The event supervisor task gets a done-callback that retrieves its exception, so an escaped crash is logged when it happens rather than surfacing as "Task exception was never retrieved" whenever the GC gets to it.

### Docs
- `README.md`'s "Development" section now documents that `vendor/deltachat2/` has diverged from upstream `adbenitez/deltachat2` (the dead-server handling above, `to_attrdict()` on results, `close()` guards, and the `rpc_server=` vs upstream `rpc_executable=` constructor kwarg), and tells re-vendorers to diff rather than copy.

### Tests
- Added `tests/test_transport_death.py`: already-dead fast-fail, server dies mid-`wait()` (raises within 5s instead of hanging, abandoned request cleared), and writer-loop failure waking pending callers.

## [1.7.2] - 2026-08-31

### Fixed
- A quote-reply to one of the bot's own messages is again treated as an implicit mention in a mention-gated group (`DELTACHAT_REQUIRE_MENTION`, or a chat listed in `DELTACHAT_REQUIRE_MENTION_CHANNELS`). The reply-to-self check compared `quote.author_display_name` against the configured `display_name`, but Delta Chat core reports that field as the localized "Me" stock string (`"Me"`/`"Ich"`/`"Já"`…) for a self-authored quote, never the displayname, so the match always failed and the reply was silently dropped. Now `_quote_is_self_authored()` fetches the quoted message and checks `from_id == DC_CONTACT_ID_SELF` (locale-independent); the old name match is kept only as a fallback for when the quoted message is not available locally. The `[replying to …]` context spliced into the text now uses the bot's real display name instead of "Me". Latent since the check was added in v1.5.11 — only reachable once a group is mention-gated, which `DELTACHAT_REQUIRE_MENTION_CHANNELS` (v1.6.0) made possible without gating every group. Explicit `@mention`, authorization, allowlist/open policy, and the bot-loop / bot-exchange guards are unaffected.

### Tests
- Added `test_reply_to_own_message_is_implicit_mention`, `test_reply_to_other_member_still_gated`, and `test_reply_to_own_message_explicit_mention_still_works` to `TestMentions` (integration), covering the real `MessageQuote.WithMessage` shape and the `DELTACHAT_REQUIRE_MENTION_CHANNELS` config.

## [1.7.1] - 2026-08-27

### Fixed
- `filter_media_delivery_paths`/`filter_local_delivery_paths` now forward `session_key` to `BasePlatformAdapter` only when the installed core's implementation actually declares that parameter (checked via `inspect.signature`, `_base_supports_session_key()`). v1.6.2 forwarded it unconditionally, which fixed newer cores but crashes on Hermes 0.15.1's single-positional-argument base with the exact same `TypeError` this was meant to fix — reported by upstream on [PR #6](https://github.com/Simon-Laux/hermes-deltachat-platform/pull/6).

### Added
- `enforces_own_access_policy` property (`True`), the documented `BasePlatformAdapter` contract Hermes core reads via `getattr(adapter, "enforces_own_access_policy", False)`. Lets core honor `dm_allowed_users`/`group_allowed_users` configured in `config.yaml`'s `extra:` block (as opposed to the `DELTACHAT_ALLOWED_USERS` env var) when the adapter's effective policy is exactly `"allowlist"` and no env allowlist is set at all — core previously had no way to know this adapter already gated such senders in that specific configuration and denied them regardless. Does not affect `dm_policy`/`group_policy: open` or `pairing` (core only trusts an actual `"allowlist"` policy) or any deployment using the `DELTACHAT_ALLOWED_USERS`/`DELTACHAT_ALLOW_ALL_USERS` env vars, which were already handled by the existing `allowed_users_env`/`allow_all_env` declaration.

### Tests
- Added `TestBaseSupportsSessionKey` and `TestEnforcesOwnAccessPolicy` (unit).
- Added `test_omits_session_key_when_base_does_not_support_it` covering the old-core (single positional argument) case end to end.

## [1.7.0] - 2026-08-26

### Changed
- **Breaking (reverts v1.6.0):** Plugin renamed back from `deltachat` to `deltachat-platform`. `-platform` turned out to be Hermes's own naming convention for messaging platform plugins, not something to drop — v1.6.0's rename was a mistake. `plugin.yaml`'s `name`, the registered `Platform` id, the `hermes plugins enable`/`disable` argument, and `skill_view('plugin:deltachat-platform:webxdc-converter')` are all back to the pre-v1.6.0 values. If your Hermes `config.yaml` has a `platforms: deltachat:` block from a v1.6.x install, rename that key back to `platforms: deltachat-platform:`. `DELTACHAT_*` env vars are unaffected — they were never part of the rename.
- Default Delta Chat account-data directory restored to `~/.hermes/deltachat-platform/` (`_default_dc_data_dir()` in `adapter.py`, mirrored in `setup.py`). Falls back to a v1.6.x install's `~/.hermes/deltachat/` automatically when it already holds an account and the restored default doesn't, so v1.6.x installs need no manual data migration — just update `config.yaml` (see below) and reconnect.
- `scripts/migrate_deltachat_platform_rename.py`'s default direction now restores `deltachat-platform` (matching this release); pass `--reverse` for the old v1.5.x→v1.6.x direction.
- `docs/UPGRADING.md` rewritten around this reversal: anyone coming from v1.5.x or earlier straight to v1.7.0+ has nothing to do; anyone on a v1.6.0–v1.6.4 install follows the same three steps as before (optional directory rename, two `config.yaml` keys, routing/session migration script) with the names swapped.

## [1.6.4] - 2026-08-26

### Fixed
- `_apply_profile` (runs on every `connect()`, including reconnects) now checks the account's current `displayname`/`bot` config via `get_config` before calling `set_config`, and skips the call when the value is already correct. Unconditionally re-setting an unchanged `displayname` on every reconnect causes DC core to gossip an updated Autocrypt header to 1:1 chat partners, which their Delta Chat clients surface as a "verification changed" system message in the chat on every gateway restart — even though nothing about the bot's identity or verification actually changed. `selfavatar` is left unconditional (DC stores its own copy at an internal blob path, so a simple value comparison against the source path would never match).

### Tests
- Added `test_apply_profile_skips_unchanged_displayname_and_bot`.
- Updated the three existing `_apply_profile`/`_configure_account` tests to mock `get_config` so the (now-conditional) `set_config` calls still fire as expected.

## [1.6.3] - 2026-08-25

### Added
- `docs/UPGRADING.md`: documents the update path from v1.5.x to v1.6.0+, previously undocumented — the three things a plain `git pull` doesn't handle after the `deltachat-platform` → `deltachat` rename: the (optional) install directory rename, the two `config.yaml` keys (`plugins.enabled`, `platforms.<name>`) that must be renamed by hand or the plugin silently shows as "not enabled", and existing chat routing/session state that's orphaned unless migrated.
- `scripts/migrate_deltachat_platform_rename.py`: a checked-in, dry-run-by-default migration tool for the routing/session part of the above — rewrites `session_key`/`platform`/`origin.platform` in a profile's `state.db` (`gateway_routing` table) and its `sessions.json` mirror from the old platform id to the new one. Backs up both files before writing (`*.bak-rename-<timestamp>`), never touches `session_id` or message content, and is safe to re-run (idempotent). This generalizes the ad-hoc script used to migrate the two profiles that hit the issue live.
- `docs/troubleshooting.md`: new "Plugin Shows 'not enabled' / 'not a valid Platform'" section pointing at the upgrade guide.

## [1.6.2] - 2026-08-25

### Fixed
- `filter_media_delivery_paths`/`filter_local_delivery_paths` now accept the `session_key: str = ""` keyword argument Hermes core passes when calling them on the adapter instance (`self.filter_media_delivery_paths(media_files, session_key=session_key)`), and forward it to `BasePlatformAdapter`'s implementation. Without it every reply containing a MEDIA directive or local file path crashed with `TypeError: ... got an unexpected keyword argument 'session_key'`, surfaced to the user as "Sorry, I encountered an error (TypeError)." Every other overridden `BasePlatformAdapter` method was audited against the installed Hermes core and either matches exactly or already absorbs new keyword arguments via `**kwargs`.

### Tests
- Added `test_accepts_session_key_kwarg` to `TestFilterLocalDeliveryPaths` covering the exact call shape Hermes core uses.
- Updated `MockBasePlatformAdapter.filter_media_delivery_paths`/`filter_local_delivery_paths` in `tests/conftest.py` to accept `session_key` too, matching the real base class.

## [1.6.1] - 2026-08-25

### Changed
- The "Delta Chat version is newer than the minimum required version" message now logs at `INFO` instead of `WARNING`. `MIN_DC_VERSION` is a floor, not a pin, so running a newer core is the common case and was producing a WARNING-level line on every single startup for no actionable reason. The "too old" rejection case is unchanged (still logged at `ERROR`, connection still refused).

### Tests
- `test_version_newer_warns` → `test_version_newer_logs_info_and_allows`: asserts the message is captured at `INFO` and that no `WARNING`-level record is emitted for this case.

## [1.6.0] - 2026-08-25

### Added
- `dc_send_message` gains a `file_path` parameter: pushes a proactive attachment (e.g. an agent-generated `.md` report) instead of/alongside `text`. Routed through `filter_local_delivery_paths()` — the same pipeline the reply-flow MEDIA directive uses — so a `/workspace/` path (Docker sandbox) goes through the cache-copy guard, and any other absolute path (non-Docker deployments) flows to Hermes's own denylist-aware host-path validator. Sent via `send_document` with `text` (if given) as the caption. At least one of `text`/`file_path` is now required (previously `text` alone).
- `DELTACHAT_REQUIRE_MENTION_CHANNELS` (comma-separated group chat IDs): the inverse of `DELTACHAT_FREE_RESPONSE_CHANNELS`. When `DELTACHAT_REQUIRE_MENTION=false` (the default), every group responds freely except the chat IDs listed here, which stay mention-gated. Lets most groups stay conversational while a specific noisy support/ops group requires `@DisplayName`.
- Non-Docker file delivery, adapted from an unmerged fix upstream (`Simon-Laux/hermes-deltachat-platform#3`, branch `fix/workspace-path-resolution-v2`): `extract_local_files`'s bare-`.xdc` regex now matches any absolute or `~/`-relative path, not just `/workspace/` (mirroring `extract_media`, which already did). The platform hint and the `webxdc-converter` skill now tell the agent to write output to its current working directory and reference it by absolute path, noting that the working directory is `/workspace/` specifically in the Docker sandbox. `_container_workspace_to_host`'s traversal-containment check (`.resolve()` + `is_relative_to()`) was already present here independent of that upstream branch.

### Changed
- **Breaking:** Plugin renamed from `deltachat-platform` to `deltachat` — `plugin.yaml`'s `name`, the registered `Platform` id, and the `hermes plugins enable`/`disable` argument all change. If your Hermes `config.yaml` has a `platforms: deltachat-platform:` block, rename that key to `platforms: deltachat:`. `DELTACHAT_*` env vars are unaffected. The recommended install directory is now `~/.hermes/plugins/deltachat/`; the `webxdc-converter` skill reference is now `plugin:deltachat:webxdc-converter`.
- Default Delta Chat account-data directory renamed from `~/.hermes/deltachat-platform/` to `~/.hermes/deltachat/` (`_default_dc_data_dir()` in `adapter.py`, mirrored in `setup.py`). Falls back to the old directory automatically when it already holds an account and the new one doesn't, so existing installs need no manual migration — just enable the plugin under its new name and reconnect.

### Fixed
- `dc_send_message`'s `file_path` no longer hard-requires `/workspace/` — it now accepts any path a non-Docker deployment's agent can reach, validated the same way the reply-flow MEDIA pipeline validates one, instead of a plugin-local `/workspace/`-only check.

### Tests
- Added `TestDcSendMessageFilePath` (file-path validation, sandbox-copy failure, success-with-caption, non-Docker path passthrough).
- Added `TestRequireMentionChannels` (unit) and 3 new `TestMentions` cases (integration) covering the opt-in mention mode alongside the existing legacy `require_mention=true` behavior.
- Added `tests/test_workspace_paths.py`: `_container_workspace_to_host` mapping + traversal containment, generalized `.xdc` extractors, and `filter_local_delivery_paths` remap-vs-passthrough split. Added matching mocks (`extract_media`, `extract_local_files`, `filter_media_delivery_paths`, `filter_local_delivery_paths`) to `MockBasePlatformAdapter` in `tests/conftest.py` — this pipeline had no test coverage before.
- Added `TestDefaultDcDataDir` and an integration test covering the deltachat-platform -> deltachat data-dir fallback.

## [1.5.11] - 2026-07-05

### Fixed
- Mention matching now requires an explicit `@` prefix. A bare display name in prose (e.g. "napiš Alici") is about the bot, not addressed to it.
- The mention gate now runs on the reply body only, before quoted text is spliced in, so quoting an old message that mentioned the bot does not count as a fresh mention.
- Updated mention tests to expect `@`-prefixed mentions.

## [1.5.10] - 2026-07-05

### Fixed
- The consecutive-reply and bot-exchange loop guards are now scoped to group chats only. In a DM the counterparty never changes, so the guards would trip permanently and lock out the only other participant.

### Tests
- Added `TestLoopGuardChatScope` with DM-ignored and group-still-tripped cases.

## [1.5.9] - 2026-07-05

### Added
- `_is_mentioned` now tolerates short case-ending variation so declined forms of a bot's name still count as a mention (e.g. Czech: "napiš Alici" mentions `display_name: Alice`; "Anikko" still mentions "Anikke"). Implemented generically via `_build_mention_pattern` (stem + up to 2 trailing word characters), not a Czech-specific grammar table. Names with a stem shorter than 3 characters fall back to an exact match to avoid matching unrelated words on a short shared prefix.
- `DELTACHAT_MENTION_ALIASES` (comma-separated): extra names/forms that also count as a mention, for cases the automatic stemming doesn't cover.

### Tests
- Added `TestCzechDeclensionMentions`: Alice's dative/instrumental forms, Anikke's (incorrect) vocative, Holly's unchanged dative, a short-name exact-match fallback, `DELTACHAT_MENTION_ALIASES`, and a same-prefix false-positive guard ("Hollywood" vs "Holly").

## [1.5.8] - 2026-07-05

### Fixed
- `MSG_FAILED` events now log `chat_id` and fetch `get_message().error` for the real failure reason. Previously only the bare `msg_id` was logged, giving no way to tell which chat a failed send belonged to or why Delta Chat core marked it `DC_STATE_OUT_FAILED`.

### Tests
- Added coverage for `MSG_FAILED` handling: chat_id/error surfaced correctly, and the handler still logs what it knows if `get_message` itself fails.

## [1.5.7] - 2026-07-05

### Added
- `dc_send_message` gains an `address` parameter: cold-opens a 1:1 chat with a Delta Chat email instead of requiring an existing `chat_token`. Resolution is `lookup_contact_id_by_addr` → `create_contact` (only if unknown) → `create_chat_by_contact_id`. Guarded by `_is_address_in_known_rosters()` — only addresses already seen via `get_chat_contacts` in a group this bot participates in are reachable; an unknown/arbitrary address is rejected. `chat_token` takes precedence when both are given.

### Tests
- Added `TestDcSendMessageAddress` (invalid email, address outside every roster, known-address send, create_contact fallback when unknown, chat_token precedence) and `TestIsAddressInKnownRosters`.

## [1.5.6] - 2026-07-05

### Fixed
- `register_platform()` now declares `allowed_users_env="DELTACHAT_ALLOWED_USERS"` and `allow_all_env="DELTACHAT_ALLOW_ALL_USERS"`. Without this, Hermes-core's own authorization gate (`gateway.authz_mixin._is_user_authorized`) had no way to know these env vars exist, and never trusted `dm_policy`/`group_policy: open` as authorization (by design), so it silently dropped every sender — including the account owner — regardless of this adapter's own access-control config.
- The group mention gate (`_check_mention`) no longer sends a "please mention me" reply on unmentioned messages — it now ignores them silently. In a multi-bot group every bot enforces this independently, so the old notice fired once per bot per unmentioned message.

### Tests
- Added `TestRegisterPlatformAuthEnv` asserting the auth env var names are declared.
- Added `TestUnmentionedGroupMessageIsSilent`; updated the existing `TestMentions::test_require_mention_blocks_unmentioned_group_message` to assert silence instead of a reply.

## [1.5.5] - 2026-07-05

### Added
- Group roster awareness: `_get_group_roster` fetches a group's member list via `get_chat_contacts` (excluding self), cached per `chat_id` for 5 minutes to avoid an RPC round-trip per message. `_message_metadata` now includes `participants` (`[{"name", "address"}, ...]`) for group messages, so the agent knows all group members, not just whoever has spoken.

### Tests
- Added `TestGroupRoster` covering fetch-and-exclude-self, caching, TTL expiry, and RPC-failure fallback to stale cache / empty list.
- Added `TestMessageMetadataRoster` covering participants inclusion for groups and omission for DMs / no-roster calls.

## [1.5.4] - 2026-07-05

### Fixed
- `free_response_channels` / `DELTACHAT_FREE_RESPONSE_CHANNELS` was bridged from YAML into `extra` but never actually read anywhere — `_check_mention` now exempts listed group chat IDs from `DELTACHAT_REQUIRE_MENTION`, so a shared multi-bot group can be configured to always respond without needing an `@mention`.

### Tests
- Added `TestFreeResponseChannels` covering the mention gate blocking an unlisted group, a listed group skipping the gate, other chats staying unaffected, and multiple configured channel IDs.

## [1.5.3] - 2026-07-04

### Added
- Bot-exchange guard: `DELTACHAT_MAX_BOT_EXCHANGES` (default 12) caps total messages in a chat from senders not in `DELTACHAT_HUMAN_USERS`, requiring a human check-in to resume. Catches 3+ bots round-robining a shared group — a case the existing `DELTACHAT_MAX_CONSECUTIVE_REPLIES` guard misses, since with more than 2 bots the sender keeps changing so no same-sender streak ever trips. Inactive unless `DELTACHAT_HUMAN_USERS` is set.
- `_apply_yaml_config` now also bridges `human_users` and `max_bot_exchanges`.

### Tests
- Added `TestBotExchangeGuard` covering the disabled-by-default state, tripping across alternating senders, reset on a human message, and single-warning-per-trip behavior.

## [1.5.2] - 2026-07-02

### Fixed
- `_apply_yaml_config` now preserves values already under `platform_cfg["extra"]` instead of silently dropping them.
- `_apply_yaml_config` now bridges access-control keys from YAML (`allowed_users`, `allow_all_users`, `dm_allowed_users`, `group_allowed_users`, `dm_policy`, `group_policy`).
- Code formatting (`black`) applied to `setup.py` and `tests/test_call_webrtc_loopback.py`.

### Tests
- Added `TestApplyYamlConfig` covering extra preservation, access-control bridging, and YAML-key precedence.

## [1.5.1] - 2026-07-02

### Added
- YAML config bridge: `_apply_yaml_config` maps platform YAML keys (`display_name`, `avatar_path`, `email`, `chatmail_server`, `chatmail_servers`, `data_dir`, `home_channel`, `require_mention`, `free_response_channels`, `auto_delete_interval`, `max_message_length`) into the adapter's `extra` config.

### Fixed
- `_env_enablement` no longer hardcodes a default `display_name`, letting the adapter constructor apply its own default when the env var is absent.

## [1.5.0] - 2026-07-02

### Added
- Proactive messaging tool: `dc_send_message` lets the agent push text to a chat without an inbound message (uses `[dc:chat=<token>]` or falls back to `DELTACHAT_HOME_CHANNEL`).
- Bot-loop guard: `DELTACHAT_MAX_CONSECUTIVE_REPLIES` (default 20, `<=0` disables) stops the adapter from processing further messages from the same sender after that many consecutive messages with no one else joining in.
- Quote-reply handling: replying to one of the bot's own messages is treated as an implicit mention, and the quoted text is surfaced in the incoming message context.

### Fixed
- `DeltaChatAdapter.connect()` now accepts the `is_reconnect` keyword for Hermes 0.18 compatibility.

## [1.4.1] - 2026-07-02

### Security / Hardening
- Workspace file delivery is now sandbox-escape-proof: `/workspace/` paths are resolved and verified to stay inside the sandbox; `..` and symlink escapes are rejected.
- Raw RPC is filtered: `dc_rpc_call` logs every invocation at `WARNING`, blocks destructive methods (`delete_*`, `remove_*`), and supports `DELTACHAT_RAW_RPC_ALLOWLIST` / `DELTACHAT_RAW_RPC_BLOCKLIST`.
- Account passwords are cleared from memory immediately after configuration succeeds or fails.
- Inbound access control is fail-closed: chat-info RPC failures now reject the message instead of bypassing policy checks.
- Delta Chat version check failures now reject the connection instead of falling through.
- Voice-call incoming audio buffer is capped at a 60-second utterance ceiling to prevent unbounded growth.
- Cross-loop call-manager state (`_sessions`, `_chat_to_msg`, drop counters) is now protected by a `threading.Lock`.
- Removed ~240 lines of dead code (`_handle_audio_message_UNUSED`).

### Fixed
- `DELTACHAT_MAX_MESSAGE_LENGTH <= 0` no longer causes an infinite split loop; values outside 100–10000 are clamped to the default.

### Tests
- Added `TestWorkspacePathMapping`, `TestSplitMessage::test_zero_or_negative_max_len_uses_default`, and `TestOnboarding::test_configure_account_clears_password_on_configure_failure`.

## [1.4.0] - 2026-07-02

### Added
- Group mention detection: `DELTACHAT_REQUIRE_MENTION=true` makes the bot ignore group messages (and image/voice/file captions) that do not mention its display name (`@Name` or whole-word name).
- URL image sending: `send_image_file()` now accepts `http(s)://` image URLs, downloads them via `httpx`, and sends them as Delta Chat images (25 MiB limit, `image/*` check, no redirects).
- Metadata enrichment: incoming `MessageEvent`s and outgoing `SendResult`s now carry `chat_id`, `message_id`, `from_id`, `is_group`, and `dc_token`.
- New docs: `docs/CONFIGURATION.md` (full env reference), `docs/SECURITY.md` (URL image and permissions notes).
- `httpx` added to `flake.nix` dev shell.

### Tests
- Added `TestMentionDetection`, `TestMentions`, `TestMetadata`, and `TestUrlImageSending`.

## [1.3.0] - 2026-07-02

### Added
- Account onboarding parity with the upstream project:
  - `DELTACHAT_DATA_DIR` is now honoured at runtime (created with `0o700`); falls back to `~/.hermes/deltachat-platform` when unset.
  - `DELTACHAT_DISPLAY_NAME` and `DELTACHAT_AVATAR_PATH` are applied to the Delta Chat account on connect.
  - Automatic account creation: when no account exists, the adapter creates one via chatmail (`DELTACHAT_CHATMAIL_SERVERS`) or manual credentials (`DELTACHAT_EMAIL` + `DELTACHAT_PASSWORD`).
  - Existing accounts are reused and their profile refreshed.
  - SecureJoin invite link generated after IO starts and exposed in `get_status()`.
- New `TestOnboarding` integration tests covering data-dir selection, profile application, manual/chatmail account setup, and invite-link generation.

### Fixed
- Restored `_DC2_AVAILABLE` cache state after the "deltachat2 not installed" test to avoid false negatives in later tests.

## [1.2.0] - 2026-07-02

### Added
- Graceful shutdown on `SIGTERM`/`SIGINT` with signal-handler registration in `connect()` and removal in `disconnect()`.
- `get_status()` health/metrics snapshot (connection state, account address, crash count, internal stats).
- Internal stats counters (`_bump_stat`) wired into inbound gating and outbound sending.
- Event-listener crash recovery: `_event_supervisor()` restarts the listener after a crash and disables the adapter after 3 crashes in 60 seconds.
- Cached bot address (`_self_addr`) for synchronous status reporting.

### Tests
- Added `TestStatusAndStats`, `TestSignalHandling`, and `TestEventSupervisor` integration tests.

## [1.1.0] - 2026-07-02

### Added
- Markdown stripping before sending plain-text messages.
- Smart message splitting at paragraph / line / sentence / word boundaries.
- Configurable `DELTACHAT_MAX_MESSAGE_LENGTH` (default 3600).
- Exponential-backoff retry (`_async_retry`) on outbound send operations.
- Strict config validation for email, data directory, RPC server path, avatar path, and chatmail servers.
- New `DELTACHAT_EMAIL`, `DELTACHAT_PASSWORD`, `DELTACHAT_DATA_DIR`, `DELTACHAT_CHATMAIL_SERVER`, `DELTACHAT_CHATMAIL_SERVERS`, `DELTACHAT_DISPLAY_NAME`, `DELTACHAT_AVATAR_PATH`, and `DELTACHAT_REQUIRE_MENTION` env vars declared in `plugin.yaml`.
- Unit tests for all new helper functions in `tests/test_adapter.py`.

### Fixed
- Updated stale integration tests to use current RPC method mocks (`send_msg`, `get_system_info`, `get_basic_chat_info`) and correct event types.
- Fixed call-handler tests that required a running event loop and a stale `_drop_next_response` assertion.

## [1.0.0] - 2026-06-30

### Added
- Initial release: Delta Chat platform adapter for Hermes Agent with support for text, voice messages, images, files, locations, voice calls, and webxdc mini-apps.
