# Rolleys Plugin API & Developer Guide

This reference is generated from the committed UniFFI binding and host API metadata.
Regenerate with `python3 scripts/generate_plugin_api.py` (`--check` verifies zero drift).

## Quick overview

Plugins are declarative JSON files — no JavaScript runtime, shell, or `eval`:

- **Incoming hooks (`rules.autoResponder`, `rules.onIncoming` / `rules.onMessage`)**: match commands, text patterns, media, reactions, **button/list/Flow taps (`buttonId`, `buttonIds`, `buttonIdPrefix`, `buttonName`, `buttonText`)**, **multi-step flow states (`step`, `steps`, `stepScope`)**, sender/chat scopes, and input gates (`requireArgs`, `requireQuoted`, `requireMedia`, `cooldown`).
- **Pre-send & post-send hooks (`rules.onBeforeSend` / `rules.onOutgoing`, `rules.onAfterSend`)**: filter, rewrite, tag, or cancel outgoing messages before send, and run follow-up actions (logs, receipts, DB sync, auto-reactions) right after a message is sent.
- **Built-in actions & shorthands**: `reply`, `react`, `delete`, `forward`/`replicate`, `edit`, `delay`, `download`, `image`/`video`/`audio`/`document`/`sticker`/`toImage`/`saveViewOnce`, `relayMessage`, `query`, `disappearingMessagesInChat`, group admin actions, `when`/`each`/`repeat`/`parse`/`math`, and `remember`/`recall`/`forget`.
- **Interactive button & Flow actions**: send `interactive` quick replies/URL/call/copy/location/Flow buttons, `list` menus, and `carousel` cards right inside any action sequence, advance flow state (`nextStep`/`setStep`/`clearStep` on any action or standalone), and read `{buttonId}`, `{buttonText}`, `{buttonName}`, `{buttonParams.*}`, `{cardIndex}`, `{quotedId}`.
- **Built-in Local SQLite & Online Databases**: zero-setup per-plugin on-device SQLite (`provider: "sqlite"`/`"local"`, automatic default when no `url` is given — with `autoCreate` tables, rich `where` filters, `offset`, `increment` counters, and SQL batches), OR connect to **Supabase (PostgREST)**, **Turso (libSQL)**, **Neon**, **Cloudflare D1**, **Firebase RTDB / Firestore**, **Upstash Redis**, or any **HTTP SQL / REST gateway** using named `databases` profiles + `{secret.*}` + `HostPolicy` via `dbQuery`, `dbGet`, `dbInsert`, `dbUpdate`, `dbUpsert`, `dbDelete`, `dbRpc`, `dbRequest` (or `{"db": ...}` / `{"dbGet": "table"}` shorthands).
- **Web & AI**: `httpRequest`, `httpStream` (SSE/NDJSON live message editing), `curl`, `storageRead`/`Write`/`Append`/`List`/`Stat`/`Mkdir`/`Delete`.
- **Outgoing rules**: `textTransform`, `shortcodes`, `template`, `fakeQuote`, `externalAdReply`, `openGraph`, `interactiveButtons` (including carousels/lists), `messageParams`, `viewOnce`/`spoiler`, `forceForwarded`/`forwardingScore`, `disappearingMode`, `afterReadDuration`, `contextInfo`, `mentionAll`.

```json
{
  "id": "example_bot",
  "name": "Example bot",
  "enabled": false,
  "rules": {
    "autoResponder": {
      "commands": {
        ".ping": "Pong, {sender}!",
        ".menu": {
          "reply": "Choose an option:",
          "nextStep": "awaiting_menu",
          "buttons": [
            { "type": "quick_reply", "id": "opt_status", "text": "Server Status" },
            { "type": "url", "text": "Docs", "url": "https://example.com" }
          ]
        },
        "opt_status": { "reply": "All systems green.", "clearStep": true }
      }
    }
  }
}
```

## Parameters, types & results

- Use camelCase method/argument names (snake_case method aliases are also accepted).
- Every non-nullable parameter (`type` without `?`) is required; nullable (`?`) parameters may be omitted or `null`.
- Results return `{"result": ...}`. Set `"saveAs": "varName"` to chain values using `{varName.path}` templates or `{"$ref": "varName.path"}` typed references.
- `ByteArray` accepts standard base64 strings or byte arrays `0..255`. Use decimal strings for `ULong` or large `Long` values.
- `start`, `setAutoReadViewOnce`, `downloadViewOnce`, and active call controls are reserved for the app service/UI.
- Keep secrets (`{secret.NAME}`) in **Plugin settings → Secrets**; they expand only inside HTTP/DB calls and are redacted in logs and replies.
- Topic-by-topic explanations and runnable examples live in the Guide sections below and offline in the in-app Info dialog.

## Verification commands

```sh
python3 scripts/generate_plugin_api.py --check
python3 scripts/check_ui_static.py
git diff --check
```

## Native methods

### Send (77)

| Kotlin / plugin method | Rust export | Arguments | Result | Description |
|---|---|---|---|---|
| `sendAiProgressMessage` | `send_ai_progress_message` | `targetJid: String, text: String, title: String, isInProgress: Boolean` | `String` | Sends a native AI Progress "Glowing" message matching the WhatsApp GenAI Bot protocol. |
| `sendAlbum` | `send_album` | `toJid: String, expectedImageCount: UInt, expectedVideoCount: UInt` | `String` | Sends an album container with expected image/video counts; the counts do not upload or attach files. |
| `sendAudio` | `send_audio` | `toJid: String, audioBytes: ByteArray, ptt: Boolean, seconds: UInt?` | `String` | Encrypts, uploads, and sends an audio message or voice note (PTT). |
| `sendBotPrompt` | `send_bot_prompt` | `prompt: String, targetChat: String?` | `String` | Sends a prompt to Meta AI, optionally inside an existing chat. |
| `sendButtonReply` | `send_button_reply` | `messageId: String, buttonIndex: UInt, rowId: String?, cardIndex: UInt?` | `String` | Answers a button (quick reply) or a list row of a stored business/bot message; `card_index` picks a carousel card's buttons. |
| `sendCallFlowcontrol` | `send_call_flowcontrol` | `callId: String, bitrateBps: UInt` | `Unit` | Sends a flowcontrol bitrate hint for an active call. |
| `sendCallPeerState` | `send_call_peer_state` | `callId: String, state: String` | `Unit` | Sends a peer_state update (e.g. "invisible", "visible", "paused") for an active call. |
| `sendChatThemeSetting` | `send_chat_theme_setting` | `toJid: String, colorSchemeId: String?, solidLightArgb: UInt?, solidDarkArgb: UInt?, customWallpaperJpeg: ByteArray?, dimLevel: Float?, clearTheme: Boolean` | `String` | Sends a chat/group theme setting (`CHAT_THEME_SETTING` = 34) for color scheme, solid color, encrypted custom wallpaper JPEG, or theme reset (`clear_theme`). |
| `sendChatThemeSettingFull` | `send_chat_theme_setting_full` | `toJid: String, input: RolleysChatThemeInput` | `String` | Sends a full chat/group theme setting (`CHAT_THEME_SETTING` = 34) supporting all 5 WA 2.26.48.6 wallpaper types (`default`, `solid`, `stock`, `custom`, `animated`), `color_scheme_id`, and `clear_theme`. |
| `sendComment` | `send_comment` | `toJid: String, targetMessageId: String, targetFromMe: Boolean, targetParticipant: String?, text: String` | `String` | Comments on a message (e.g. a channel or community post). |
| `sendContact` | `send_contact` | `toJid: String, displayName: String, phoneNumber: String` | `String` | Sends a contact card built from a display name and phone number. |
| `sendContactsArray` | `send_contacts_array` | `toJid: String, displayName: String, contacts: List<RolleysContactCard>` | `String` | Sends a collection of contact cards, each containing a display name and vCard. |
| `sendCustomContent` | `send_custom_content` | `toJid: String, contentJson: String` | `String` | Sends content that may use a custom Baileys alias (tableMessage, richResponse, quizMessage, interactiveMessage with media...). Content without an alias is sent like send_message_json. Returns the message ID. |
| `sendCustomMethod` | `send_custom_method` | `method: String, toJid: String, optionsJson: String` | `String` | Calls a custom Baileys send method by name (sendCodeMessage, sendRichResponse, sendInvoice, sendOrder...) with its options as JSON. Returns the message ID. |
| `sendCustomStickerPack` | `send_custom_sticker_pack` | `toJid: String, name: String, publisher: String, description: String, zipBytes: ByteArray, thumbJpeg: ByteArray, stickersMetaJson: String` | `String` | Encrypts, uploads, and sends a custom sticker pack (.zip + tray thumbnail) as `StickerPackMessage`. |
| `sendDocument` | `send_document` | `toJid: String, documentBytes: ByteArray, fileName: String, mimetype: String, title: String?` | `String` | Encrypts, uploads, and sends a document/file message. |
| `sendDocumentAttachment` | `send_document_attachment` | `toJid: String, docBytes: ByteArray, filename: String, mimetype: String, title: String?, pageCount: UInt?, caption: String?` | `String` | Sends a document attachment with title, page count, and caption. |
| `sendEvent` | `send_event` | `toJid: String, name: String, description: String?, startTime: Long, endTime: Long?, locationName: String?` | `String` | Sends an event message with name, timestamps and optional description/location. |
| `sendEventResponse` | `send_event_response` | `chatJid: String, eventMsgId: String, responseType: Int, extraGuestCount: Int?` | `String` | Sends an RSVP response to a calendar event (`response_type`: 1 = GOING, 2 = NOT_GOING, 3 = MAYBE). |
| `sendFakeQuoteJson` | `send_fake_quote_json` | `toJid: String, contentJson: String, quoteSpecJson: String` | `String` | Sends any outgoing message JSON with a full fake quote (`quoted` / `contextInfo`) payload. |
| `sendFakeQuotedMessage` | `send_fake_quoted_message` | `toJid: String, replyText: String, fakeSenderJid: String, fakeQuotedText: String` | `String` | Sends text with synthetic quoted context; it does not authenticate the quoted sender. |
| `sendGroupInvite` | `send_group_invite` | `toJid: String, groupJid: String, inviteCode: String, inviteExpiration: Long, groupName: String, caption: String?` | `String` | Sends a group invite message with its code, expiry and group name. |
| `sendGroupStatus` | `send_group_status` | `toGroupJid: String, messageJson: String` | `String` | Sends a 24-hour group status message (`groupStatusMessageV2`) to a group chat. |
| `sendHtml` | `send_html` | `toJid: String, htmlPayload: String, fallbackUrl: String?` | `String` | Sends a GenAI HTML webview message with an optional fallback URL. |
| `sendImage` | `send_image` | `toJid: String, imageBytes: ByteArray, caption: String?` | `String` | Encrypts, uploads, and sends an image message. |
| `sendImagePoll` | `send_image_poll` | `targetJid: String, question: String, optionsJson: String, selectableCount: UInt` | `String` | Sends an encrypted WhatsApp image poll with option images/hashes. |
| `sendInteractive` | `send_interactive` | `targetJid: String, message: RolleysInteractiveMessage` | `String` | Sends an interactive message: buttons of every kind, or a carousel of cards. Header media given as bytes is uploaded first. |
| `sendInteractiveButtons` | `send_interactive_buttons` | `targetJid: String, body: String, buttons: List<RolleysInteractiveButton>, header: String?, footer: String?` | `String` | Sends native flow interactive action buttons (quick reply, cta_url, etc.). |
| `sendLegacyButtons` | `send_legacy_buttons` | `targetJid: String, text: String, buttons: List<RolleysLegacyButton>, footer: String?, header: RolleysInteractiveHeader?` | `String` | Sends the older buttons message: text, reply buttons, a footer, and a header (title, media or a place). |
| `sendLinkStatus` | `send_link_status` | `url: String, title: String?, description: String?, customText: String?, backgroundColor: String?, font: Int?, thumbnailBytes: ByteArray?, audience: List<String>?` | `String` | Publishes a link Status with optional custom text, preview metadata, thumbnail bytes and audience. |
| `sendListMessage` | `send_list_message` | `targetJid: String, title: String, description: String, buttonText: String, sections: List<RolleysListSection>, footer: String?` | `String` | Sends an interactive single-selection list message. |
| `sendLiveLocation` | `send_live_location` | `toJid: String, latitude: Double, longitude: Double, accuracyInMeters: UInt?, caption: String?` | `String` | Sends a live-location message payload with coordinates and optional accuracy/caption. |
| `sendLocation` | `send_location` | `toJid: String, latitude: Double, longitude: Double, name: String?, address: String?` | `String` | Sends a static location with coordinates and optional name/address. |
| `sendMediaFile` | `send_media_file` | `chatJid: String, filePath: String, mediaType: String, caption: String?` | `String` | Sends a local media file using the streaming upload pipeline (zero-OOM spooling for >= 10MB) and emits real-time RolleysEvent::MediaProgress events. |
| `sendMessageJson` | `send_message_json` | `toJid: String, messageJson: String, messageId: String?` | `String` | `send_text`. Sends protobuf JSON or message shorthands. The optional message_id is retained across retries. |
| `sendNewsletterForward` | `send_newsletter_forward` | `toJid: String, text: String, newsletterJid: String, serverMessageId: Int, newsletterName: String` | `String` | Sends a text message to `to_jid` forwarded from a WhatsApp Channel (Newsletter). |
| `sendOrderMessage` | `send_order_message` | `toJid: String, sellerJid: String, orderId: String, title: String, itemCount: Int, totalAmount1000: Long, currency: String, message: String?` | `String` | Sends an order message with seller, item count, amount and currency. |
| `sendPoll` | `send_poll` | `targetJid: String, question: String, options: List<String>, selectableCount: UInt` | `String` | Sends an encrypted WhatsApp poll. |
| `sendPollExtended` | `send_poll_extended` | `targetJid: String, question: String, options: List<String>, selectableCount: UInt, hideParticipantName: Boolean, allowAddOption: Boolean` | `String` | Sends an encrypted WhatsApp poll with extended options (anonymous, participant option adding). |
| `sendPollVote` | `send_poll_vote` | `targetJid: String, pollId: String, selectedOptions: List<String>` | `String` | Casts an encrypted AES-256-GCM vote on an existing poll. |
| `sendPresence` | `send_presence` | `state: String, toJid: String?` | `Unit` | Updates client presence status (e.g. "available", "unavailable", "composing", "paused"). |
| `sendPreview` | `send_preview` | `toJid: String, previewJson: String` | `String` | Sends a text message with custom link preview metadata (parity with rafael-bails sendPreview). |
| `sendProductMessage` | `send_product_message` | `toJid: String, bizOwnerJid: String, productId: String, title: String, priceAmount1000: Long, currency: String, caption: String?` | `String` | Sends a business product message referencing a catalog product and price. |
| `sendReaction` | `send_reaction` | `toJid: String, targetMsgId: String, emoji: String` | `String` | Sends an emoji reaction to a message. |
| `sendRead` | `send_read` | `remoteJid: String, msgId: String, participant: String?` | `Unit` | Sends a read receipt for a message. |
| `sendReadRevealing` | `send_read_revealing` | `remoteJid: String, msgId: String, participant: String?` | `Unit` | Sends a read receipt that shows blue ticks on the other phone, even when read receipts are off for this account. |
| `sendRevoke` | `send_revoke` | `toJid: String, targetMsgId: String` | `String` | Revokes (deletes for everyone) a sent message. |
| `sendRichMenu` | `send_rich_menu` | `toJid: String, title: String, optionsJson: String` | `String` | Sends a native flow interactive rich menu with sections and actions. |
| `sendSplitText` | `send_split_text` | `toJid: String, primaryText: String, linkedText: String` | `String` | Sends `primary_text` to the recipient's main phone and `linked_text` to their linked devices, as one message. Private chats only; our own devices keep `primary_text`. |
| `sendStatusAudio` | `send_status_audio` | `audioBytes: ByteArray, seconds: UInt, mimetype: String?, audience: List<String>?` | `String` | Uploads audio and publishes an audio Status with its duration and optional MIME type/audience. |
| `sendStatusAudioAs` | `send_status_audio_as` | `audioBytes: ByteArray, seconds: UInt, mimetype: String?, ptt: Boolean, audience: List<String>?` | `String` | Audio status as a voice note (`ptt`) or as a music/audio file, with its real mimetype. |
| `sendStatusAudioWithBackground` | `send_status_audio_with_background` | `audioBytes: ByteArray, seconds: UInt, mimetype: String?, ptt: Boolean, backgroundColor: String?, audience: List<String>?` | `String` | Audio status as a voice note (`ptt`) or music/audio file with an optional custom background color (`#RRGGBB` / `#AARRGGBB`). |
| `sendStatusImage` | `send_status_image` | `imageBytes: ByteArray, caption: String?, mimetype: String?, audience: List<String>?` | `String` | Uploads image bytes and publishes an image Status with optional caption/MIME type/audience. |
| `sendStatusQuestionAnswer` | `send_status_question_answer` | `statusId: String, authorJid: String, fromMe: Boolean, text: String` | `String` | Sends an answer to a status Q&A prompt (`statusQuestionAnswerMessage`). |
| `sendStatusReaction` | `send_status_reaction` | `statusId: String, authorJid: String, fromMe: Boolean, emoji: String` | `String` | Reacts to a status update with an emoji, sent to status@broadcast for the story author. |
| `sendStatusReadReceipt` | `send_status_read_receipt` | `msgId: String, authorJid: String` | `Unit` | Sends a status read receipt to mark a story as viewed. |
| `sendStatusStickerInteraction` | `send_status_sticker_interaction` | `statusId: String, authorJid: String, fromMe: Boolean, stickerKey: String` | `String` | Sends a sticker reaction/interaction on a status (`statusStickerInteractionMessage`). |
| `sendStatusStoryWithMentions` | `send_status_story_with_mentions` | `contentJson: String, targetJids: List<String>` | `String` | Broadcasts a status story to status@broadcast with `<meta><mentioned_users>` and notifies each target JID with a native status mention protocol message (parity with rafael-bails sendStatusMention). |
| `sendStatusVideo` | `send_status_video` | `videoBytes: ByteArray, caption: String?, mimetype: String?, audience: List<String>?` | `String` | Uploads video bytes and publishes a video Status with optional caption/MIME type/audience. |
| `sendStatusVideoClip` | `send_status_video_clip` | `videoBytes: ByteArray, caption: String?, mimetype: String?, seconds: UInt, thumbnail: ByteArray?, audience: List<String>?` | `String` | Video status with its length in seconds and an optional JPEG preview. |
| `sendSticker` | `send_sticker` | `toJid: String, stickerBytes: ByteArray, isAnimated: Boolean` | `String` | Encrypts, uploads, and sends a sticker message. |
| `sendStickerReaction` | `send_sticker_reaction` | `toJid: String, parentKeyJson: String, stickerBytes: ByteArray, isAnimated: Boolean` | `String` | Sends a sticker reaction annotating an existing parent message. |
| `sendStickerWithAudio` | `send_sticker_with_audio` | `toJid: String, stickerBytes: ByteArray, isAnimated: Boolean, audioBytes: ByteArray, metadataJson: String?` | `String` | Encrypts, uploads, and sends a sticker paired with an audio clip (`audioStickerMessage`), optionally stamping sticker EXIF/Lottie metadata first. |
| `sendStickerWithMetadata` | `send_sticker_with_metadata` | `toJid: String, stickerBytes: ByteArray, isAnimated: Boolean, metadataJson: String` | `String` | Sends a WebP sticker stamped with author and pack EXIF metadata. |
| `sendText` | `send_text` | `toJid: String, text: String, messageId: String?` | `String` | Sends a text message to a WhatsApp user or group JID. `message_id` (see `new_message_id`) makes a retry safe: a message already sent under it is not sent again. |
| `sendTextStatus` | `send_text_status` | `text: String, backgroundColor: String?, font: Int?, audience: List<String>?` | `String` | Publishes a text status story to `status@broadcast`. |
| `sendTextStatusStyled` | `send_text_status_styled` | `text: String, backgroundColor: String?, textColor: String?, font: Int?, audience: List<String>?` | `String` | Like `send_text_status` with a text colour (`#RRGGBB` or `#AARRGGBB`). |
| `sendTextWithPreview` | `send_text_with_preview` | `toJid: String, text: String, messageId: String?` | `String` | Sends a text with the preview of its first link (plain when there is none). `message_id`: see `send_text`. |
| `sendTextWithQuote` | `send_text_with_quote` | `toJid: String, text: String, quotedId: String, quotedParticipant: String?, quotedText: String?, messageId: String?` | `String` | Sends a text message quoting/replying to a previous message. |
| `sendTextWithQuoteJson` | `send_text_with_quote_json` | `toJid: String, text: String, quotedJson: String` | `String` | Sends text with a Baileys-style JSON quote, preserving its key and full message. |
| `sendVcard` | `send_vcard` | `toJid: String, displayName: String, vcard: String` | `String` | Sends a vCard string with the supplied contact display name. |
| `sendVideo` | `send_video` | `toJid: String, videoBytes: ByteArray, caption: String?, seconds: UInt?, gifPlayback: Boolean` | `String` | Encrypts, uploads, and sends a video message. |
| `sendVideoWithInfo` | `send_video_with_info` | `toJid: String, videoBytes: ByteArray, caption: String?, seconds: UInt?, width: UInt?, height: UInt?, mimetype: String?, thumbnail: ByteArray?, gifPlayback: Boolean` | `String` | Sends a video as it is, with what the app read of it: length, size, container mimetype and a JPEG preview. |
| `sendViewOnce` | `send_view_once` | `toJid: String, messageJson: String, v2: Boolean` | `String` | Wraps a JSON-described message in view-once (`v2` uses viewOnceMessageV2). |
| `sendViewOnceVersion` | `send_view_once_version` | `toJid: String, messageJson: String, version: UInt` | `String` | Wraps a JSON-described message in view-once version (1 = viewOnceMessage, 2 = viewOnceMessageV2, 3 = viewOnceMessageV2Extension). |
| `sendVoiceNote` | `send_voice_note` | `toJid: String, audioBytes: ByteArray, seconds: UInt, waveform: ByteArray?` | `String` | Sends a voice note / PTT audio message (Opus format, waveform). |
| `sendWaitingRoomHeartbeat` | `send_waiting_room_heartbeat` | `callId: String` | `Unit` | Sends a waiting-room heartbeat while waiting to be admitted into a group call. |

### Chat (8)

| Kotlin / plugin method | Rust export | Arguments | Result | Description |
|---|---|---|---|---|
| `chatModifyArchive` | `chat_modify_archive` | `jid: String, archive: Boolean` | `Unit` | Archives or unarchives a chat. |
| `chatModifyClear` | `chat_modify_clear` | `chatJid: String, keepStarred: Boolean` | `Unit` | Clears message history for a chat while optionally keeping starred messages. |
| `chatModifyDelete` | `chat_modify_delete` | `chatJid: String` | `Unit` | Deletes a chat conversation thread from WhatsApp and local SQLite store. |
| `chatModifyLock` | `chat_modify_lock` | `jid: String, locked: Boolean` | `Unit` | Locks or unlocks a chat via AppState `LockChatAction`. |
| `chatModifyMarkUnread` | `chat_modify_mark_unread` | `chatJid: String, unread: Boolean` | `Unit` | Marks a chat as read or unread across devices. |
| `chatModifyMute` | `chat_modify_mute` | `jid: String, durationSecs: ULong?` | `Unit` | Modifies chat mute status (None = unmuted, Some(duration_seconds) = muted until now + duration, or Some(u64::MAX) for indefinite mute). |
| `chatModifyPin` | `chat_modify_pin` | `jid: String, pin: Boolean` | `Unit` | Pins or unpins a chat. |
| `chatModifyStar` | `chat_modify_star` | `jid: String, msgId: String, fromMe: Boolean, star: Boolean` | `Unit` | Stars or unstars an individual message. |

### Group (22)

| Kotlin / plugin method | Rust export | Arguments | Result | Description |
|---|---|---|---|---|
| `groupAcceptInvite` | `group_accept_invite` | `code: String` | `String` | Joins a group using an invite code. |
| `groupAcceptInviteV4` | `group_accept_invite_v4` | `groupJid: String, inviteCode: String, inviteExpiration: Long, adminJid: String` | `String` | Accepts a v4 group invite directly via IQ stanza. Returns joined group JID. |
| `groupCreate` | `group_create` | `subject: String, participants: List<String>` | `String` | Creates a new WhatsApp group with subject and initial participants. |
| `groupFetchAllParticipating` | `group_fetch_all_participating` | `none` | `List<RolleysGroupMetadata>` | Fetches all participating groups for the authenticated account and caches them locally. |
| `groupFetchMetadata` | `group_fetch_metadata` | `groupJid: String` | `RolleysGroupMetadata` | Fetches comprehensive group metadata including participants, roles, and configuration. |
| `groupGetInviteCode` | `group_get_invite_code` | `groupJid: String` | `String` | Gets the invite code for a group. |
| `groupGetInviteInfo` | `group_get_invite_info` | `code: String` | `RolleysGroupMetadata` | Metadata of the group behind an invite code, without joining it. |
| `groupJoinApprovalMode` | `group_join_approval_mode` | `groupJid: String, mode: String` | `Unit` | Configures membership approval mode for a group ("on" or "off"). |
| `groupLabel` | `group_label` | `groupJid: String, text: String` | `String` | Sets our label in a group (30 characters at most). Alias for update_member_label. |
| `groupLeave` | `group_leave` | `groupJid: String` | `Unit` | Leaves a WhatsApp group. |
| `groupMemberAddMode` | `group_member_add_mode` | `groupJid: String, mode: String` | `Unit` | Configures member add mode for a group ("admin_add" or "all_member_add"). |
| `groupParticipantsUpdate` | `group_participants_update` | `groupJid: String, participants: List<String>, action: String` | `List<RolleysParticipantUpdateResult>` | Updates participants in a group ("add", "remove", "promote", "demote"). |
| `groupRequestParticipantsList` | `group_request_participants_list` | `groupJid: String` | `List<RolleysGroupJoinRequest>` | Fetches pending membership join requests for a group. |
| `groupRequestParticipantsUpdate` | `group_request_participants_update` | `groupJid: String, participants: List<String>, action: String` | `List<RolleysParticipantUpdateResult>` | Approves or rejects pending participant join requests ("approve" or "reject"). |
| `groupRevokeInvite` | `group_revoke_invite` | `groupJid: String` | `String` | Revokes the current invite code of a group and generates a new one. |
| `groupRevokeInviteV4` | `group_revoke_invite_v4` | `groupJid: String, invitedJid: String` | `Unit` | Revokes a participant's v4 group invite. |
| `groupSendHistoryBundle` | `group_send_history_bundle` | `groupJid: String, messageCount: UInt` | `String` | Packages recent group messages into a `MessageHistoryBundle` and sends it to the group. |
| `groupSettingUpdate` | `group_setting_update` | `groupJid: String, setting: String` | `Unit` | Updates group settings ("announcement", "not_announcement", "locked", "unlocked"). |
| `groupStatus` | `group_status` | `groupJid: String, messageJson: String` | `String` | Sends a 24-hour group status message (`groupStatusMessageV2`) to a group. |
| `groupToggleHistory` | `group_toggle_history` | `groupJid: String, enable: Boolean` | `Unit` | Toggles group history sharing mode via WhatsApp MEX GraphQL ("24688994337458819"). |
| `groupUpdateDescription` | `group_update_description` | `groupJid: String, description: String` | `Unit` | Updates the description of a group. |
| `groupUpdateSubject` | `group_update_subject` | `groupJid: String, subject: String` | `Unit` | Updates the subject/title of a group. |

### Newsletter (43)

| Kotlin / plugin method | Rust export | Arguments | Result | Description |
|---|---|---|---|---|
| `newsletterAdminCount` | `newsletter_admin_count` | `channelJid: String` | `UInt` | Fetches the administrator count for a newsletter. |
| `newsletterBlockUser` | `newsletter_block_user` | `jid: String, userJid: String, block: Boolean` | `String` | Blocks or unblocks a user from a WhatsApp Channel (`NewsletterBlockUser`). |
| `newsletterCachedHistory` | `newsletter_cached_history` | `jid: String` | `RolleysChannelHistory` | Reads account-local channel history without a network request. |
| `newsletterCachedSubscribed` | `newsletter_cached_subscribed` | `none` | `List<RolleysNewsletter>` | Reads the subscribed channel list saved for the active account without a network request. |
| `newsletterChangeOwner` | `newsletter_change_owner` | `jid: String, newOwnerJid: String` | `Unit` | Transfers channel ownership to another admin. |
| `newsletterCreate` | `newsletter_create` | `name: String, description: String?` | `RolleysNewsletter` | Creates a new WhatsApp Channel. |
| `newsletterCreateEnforcementAppeal` | `newsletter_create_enforcement_appeal` | `jid: String, enforcementId: String, reason: String?` | `String` | Submits an enforcement appeal for a WhatsApp Channel (`CreateEnforcementAppeal`). |
| `newsletterDelete` | `newsletter_delete` | `jid: String` | `Unit` | Deletes a newsletter owned by the signed-in account. |
| `newsletterDemote` | `newsletter_demote` | `jid: String, userJid: String` | `Unit` | Demotes a channel admin back to subscriber. |
| `newsletterDownloadMedia` | `newsletter_download_media` | `jid: String, serverId: ULong, directory: String` | `String` | Downloads a cached channel post attachment using its channel JID and server ID, returning the saved file path. |
| `newsletterEnforcements` | `newsletter_enforcements` | `jid: String` | `String` | Fetches enforcement actions for a WhatsApp Channel (`NewsletterEnforcements`). |
| `newsletterFetchMessages` | `newsletter_fetch_messages` | `jid: String, count: UInt, before: ULong?` | `List<RolleysNewsletterMessage>` | Fetches message history from a WhatsApp Channel. |
| `newsletterFollow` | `newsletter_follow` | `jid: String` | `Unit` | Follows a WhatsApp Channel. |
| `newsletterGetStatusUpdates` | `newsletter_get_status_updates` | `jid: String, count: UInt, since: ULong?, before: ULong?, after: ULong?` | `String` | Lists a channel's status updates and activity since a timestamp, as JSON, with optional before/after cursors. |
| `newsletterGetStatuses` | `newsletter_get_statuses` | `jid: String, count: UInt, before: ULong?, after: ULong?, viewRole: String?` | `String` | Lists the 24-hour status updates a channel published, as JSON, with optional before/after cursors and view role. |
| `newsletterGetSubscribed` | `newsletter_get_subscribed` | `none` | `List<RolleysNewsletter>` | Fetches all WhatsApp Channels the user is subscribed to. |
| `newsletterHide` | `newsletter_hide` | `jid: String, hide: Boolean` | `String` | Hides or unhides a WhatsApp Channel (`NewsletterHide`). |
| `newsletterMarkRead` | `newsletter_mark_read` | `jid: String, through: ULong` | `Unit` | Saves the local read position through a cached channel post server ID. |
| `newsletterMultipleFollow` | `newsletter_multiple_follow` | `jids: List<String>` | `List<String>` | Follows multiple WhatsApp Channels with slight pacing to prevent rate limits (parity with rafael-bails newsletterMultipleFollow). |
| `newsletterMute` | `newsletter_mute` | `jid: String, mute: Boolean` | `Unit` | Toggles mute status for a WhatsApp Channel. |
| `newsletterPollVoterList` | `newsletter_poll_voter_list` | `jid: String, serverId: ULong, optionHash: String` | `String` | Fetches poll voter list for a WhatsApp Channel poll (`NewsletterPollVoterList`). |
| `newsletterPromote` | `newsletter_promote` | `jid: String, userJid: String` | `Unit` | Promotes a channel subscriber to admin role. |
| `newsletterQueryMetadata` | `newsletter_query_metadata` | `jidOrInvite: String` | `RolleysNewsletter` | Queries metadata for a WhatsApp Channel by JID or invite link/code. |
| `newsletterReact` | `newsletter_react` | `jid: String, serverId: ULong, reaction: String` | `Unit` | Sends an emoji reaction to a channel message post. |
| `newsletterRecommended` | `newsletter_recommended` | `limit: UInt, countryCodes: List<String>` | `List<RolleysNewsletter>` | Fetches recommended WhatsApp Channels (`QUERY_RECOMMENDED_NEWSLETTERS`). |
| `newsletterRemovePicture` | `newsletter_remove_picture` | `jid: String` | `Unit` | Removes a newsletter profile picture. |
| `newsletterSendAudio` | `newsletter_send_audio` | `jid: String, audioBytes: ByteArray, ptt: Boolean, seconds: UInt?` | `String` | Converts, uploads, and sends an audio or voice note (PTT) to a newsletter and returns the message id. |
| `newsletterSendAudioSticker` | `newsletter_send_audio_sticker` | `jid: String, stickerBytes: ByteArray, isAnimated: Boolean, audioBytes: ByteArray` | `String` | Uploads and sends a sticker paired with Ogg/Opus audio to a newsletter and returns the message id. |
| `newsletterSendDocument` | `newsletter_send_document` | `jid: String, docBytes: ByteArray, filename: String, mimetype: String, caption: String?` | `String` | Uploads and sends a document attachment to a newsletter and returns the message id. |
| `newsletterSendImage` | `newsletter_send_image` | `jid: String, imageBytes: ByteArray, caption: String?` | `String` | Uploads and sends an image to a newsletter and returns the message id. |
| `newsletterSendImageStatusStory` | `newsletter_send_image_status_story` | `imageBytes: ByteArray, caption: String?, newsletterJid: String, serverMsgId: Int, newsletterName: String, statusRecipients: List<String>?` | `String` | Publishes an image Status referencing the specified newsletter message. |
| `newsletterSendPost` | `newsletter_send_post` | `jid: String, text: String` | `String` | Broadcasts a text message to an owned WhatsApp Channel. |
| `newsletterSendStatusStory` | `newsletter_send_status_story` | `newsletterJid: String, serverMsgId: Int, newsletterName: String, captionOrText: String, statusRecipients: List<String>?` | `String` | Publishes a text Status referencing the specified newsletter message. |
| `newsletterSendSticker` | `newsletter_send_sticker` | `jid: String, stickerBytes: ByteArray, isAnimated: Boolean` | `String` | Uploads and sends a WebP sticker to a newsletter and returns the message id. |
| `newsletterSendVideo` | `newsletter_send_video` | `jid: String, videoBytes: ByteArray, caption: String?, isGif: Boolean, seconds: UInt?` | `String` | Uploads and sends a video or GIF to a newsletter and returns the message id. |
| `newsletterSubscribers` | `newsletter_subscribers` | `jid: String` | `ULong` | Fetches the newsletter subscriber count as an unsigned 64-bit decimal string. |
| `newsletterUnfollow` | `newsletter_unfollow` | `jid: String` | `Unit` | Unfollows a WhatsApp Channel. |
| `newsletterUpdate` | `newsletter_update` | `jid: String, update: RolleysNewsletterUpdate` | `Unit` | Changes name, description and/or picture of a channel in one request. |
| `newsletterUpdateDescription` | `newsletter_update_description` | `jid: String, description: String` | `Unit` | Changes a newsletter description. |
| `newsletterUpdateName` | `newsletter_update_name` | `jid: String, name: String` | `Unit` | Changes a newsletter name. |
| `newsletterUpdatePicture` | `newsletter_update_picture` | `jid: String, imageBytes: ByteArray` | `Unit` | Sets the channel picture from any decodable image (cropped square, 640 px JPEG). |
| `newsletterUpdateReactionSetting` | `newsletter_update_reaction_setting` | `jid: String, mode: String` | `Unit` | Updates reaction settings (`ALL`, `BASIC`, `NONE`, `BLOCKLIST`) for a WhatsApp Channel. |
| `newsletterViewReceipt` | `newsletter_view_receipt` | `jid: String, serverIds: List<ULong>` | `Unit` | Sends view receipts for the specified newsletter server message ids. |

### Community (22)

| Kotlin / plugin method | Rust export | Arguments | Result | Description |
|---|---|---|---|---|
| `communityAcceptInvite` | `community_accept_invite` | `code: String` | `String` | Accepts an invite code to join a WhatsApp Community. |
| `communityAllowNonAdminSubgroupCreation` | `community_allow_non_admin_subgroup_creation` | `communityJid: String, allow: Boolean` | `Unit` | Toggles whether non-admin community members can create subgroups. |
| `communityCreate` | `community_create` | `subject: String, description: String?` | `RolleysCommunityMetadata` | Creates a new WhatsApp Community. |
| `communityCreateSubgroup` | `community_create_subgroup` | `parentCommunityJid: String, subject: String, participants: List<String>` | `String` | Creates a new subgroup linked under an existing parent Community. |
| `communityFetchAllParticipating` | `community_fetch_all_participating` | `none` | `List<String>` | Fetches community JIDs for the signed-in account. |
| `communityFetchSubgroups` | `community_fetch_subgroups` | `communityJid: String` | `List<RolleysCommunitySubgroup>` | Fetches all linked subgroups under a Community. |
| `communityGetInviteCode` | `community_get_invite_code` | `communityJid: String` | `String` | Gets an invite code for a Community. |
| `communityGetInviteInfo` | `community_get_invite_info` | `code: String` | `RolleysCommunityInviteInfo` | Resolves a community invite code to invite information. |
| `communityGetMetadata` | `community_get_metadata` | `communityJid: String` | `RolleysCommunityMetadata` | Queries interactive metadata for a Community. |
| `communityGetSuggestedGroups` | `community_get_suggested_groups` | `communityJid: String, hintGroupJid: String?` | `List<RolleysSuggestedGroup>` | Fetches pending member-suggested subgroups for a community. |
| `communityJoinApprovalMode` | `community_join_approval_mode` | `communityJid: String, mode: String` | `Unit` | Changes the community join approval mode. |
| `communityLeave` | `community_leave` | `communityJid: String` | `Unit` | Leaves an existing WhatsApp Community. |
| `communityLinkSubgroup` | `community_link_subgroup` | `parentCommunityJid: String, groupJid: String` | `Unit` | Links an existing WhatsApp group into a parent Community. |
| `communityMemberAddMode` | `community_member_add_mode` | `communityJid: String, mode: String` | `Unit` | Changes who may add community members. |
| `communityParticipantsUpdate` | `community_participants_update` | `communityJid: String, participants: List<String>, action: String` | `List<RolleysParticipantUpdateResult>` | Adds, removes, promotes or demotes community members ("add", "remove", "promote", "demote"); removing someone also removes them from the community's linked groups. |
| `communityRevokeInvite` | `community_revoke_invite` | `communityJid: String` | `String` | Revokes the current community invite and returns the replacement invite code. |
| `communitySettingUpdate` | `community_setting_update` | `communityJid: String, setting: String` | `Unit` | Updates the named community setting. |
| `communitySubgroupPictureUrl` | `community_subgroup_picture_url` | `parentGroupJid: String, subgroupJid: String, pictureType: String` | `String?` | Fetches the profile picture URL for a community subgroup using its parent community JID. |
| `communityToggleEphemeral` | `community_toggle_ephemeral` | `communityJid: String, duration: UInt` | `Unit` | Changes the community disappearing-message duration. |
| `communityTransferOwnership` | `community_transfer_ownership` | `communityJid: String, newOwnerJid: String` | `Unit` | Transfers community ownership to `new_owner_jid`. |
| `communityUnlinkSubgroup` | `community_unlink_subgroup` | `parentCommunityJid: String, groupJid: String` | `Unit` | Unlinks a subgroup from a parent Community. |
| `communityUpdateSuggestedGroups` | `community_update_suggested_groups` | `communityJid: String, action: String, suggestions: List<RolleysSuggestedGroupInput>` | `Unit` | Approves, rejects, or cancels member-suggested subgroups (`action`: `"approve"`, `"reject"`, or `"cancel"`). |

### Other (258)

| Kotlin / plugin method | Rust export | Arguments | Result | Description |
|---|---|---|---|---|
| `acceptCall` (unavailable to plugins) | `accept_call` | `callId: String` | `Unit` | Answers a ringing incoming call. It carries no audio yet. |
| `acceptTos` | `accept_tos` | `noticeIds: List<String>, stage: String?` | `Unit` | Accepts the specified WhatsApp terms-of-service notice ids, optionally at a given stage. |
| `addChatLabel` | `add_chat_label` | `chatJid: String, labelId: String` | `Unit` | Associates an existing label id with a chat. |
| `addMessageLabel` | `add_message_label` | `chatJid: String, messageId: String, labelId: String` | `Unit` | Associates a label id with a message in a chat. |
| `addOrEditContact` | `add_or_edit_contact` | `jid: String, contact: RolleysContactEdit` | `Unit` | Adds or edits a contact (Baileys `addOrEditContact`). |
| `addOrEditQuickReply` | `add_or_edit_quick_reply` | `timestamp: String?, shortcut: String, message: String` | `String` | Adds or edits a quick reply (WhatsApp Business); returns its id. |
| `admitWaitingRoomUser` | `admit_waiting_room_user` | `callId: String, userJid: String` | `Unit` | Admits a waiting-room participant into an active group call. |
| `banAppealCheck` | `ban_appeal_check` | `appealToken: String, lang: String?` | `String` | Checks a WhatsApp ban appeal token status and returns formatted JSON. |
| `banAppealGetToken` | `ban_appeal_get_token` | `cc: String, phone: String, fdid: String?, expid: String?, gpia: String?` | `String` | Retrieves a ban `appeal_token` and violation metadata via `/v2/exist` with `context="ban_appeal"`. |
| `banAppealLastToken` | `ban_appeal_last_token` | `none` | `String?` | Returns the last captured login-refusal ban appeal token metadata JSON, if available. |
| `banAppealSubmit` | `ban_appeal_submit` | `appealToken: String, description: String, debugInfo: String?, lang: String?` | `String` | Submits an encrypted WhatsApp ban appeal and returns formatted status JSON. |
| `buildMessageFromBuilder` | `build_message_from_builder` | `builderJson: String` | `String` | Builds an interactive, interactiveTemplate, legacyButtons, carousel, richResponse, raw or custom (a custom Baileys builder by name) descriptor. Media sources are prepared first. |
| `callPhase` | `call_phase` | `callId: String` | `String?` | Where a call stands (`ringing`, `calling`, `calling_ringing`, `connecting`, `active`, `ended_*`), or nothing for a call not known. |
| `cancelGroupCallInvite` | `cancel_group_call_invite` | `callId: String, userJid: String` | `Unit` | Cancels an unanswered group-call invite. |
| `checkConnection` | `check_connection` | `none` | `Boolean` | Tests the connection now and replaces it if dead. Takes up to 4 s: call it off the main thread. |
| `checkOnWhatsapp` | `check_on_whatsapp` | `phoneNumbers: List<String>` | `List<RolleysOnWhatsAppResult>` | Checks the supplied phone numbers for WhatsApp registration and returns matching account information. |
| `cleanDirtyBits` | `clean_dirty_bits` | `cleanType: String, timestamp: ULong?` | `Unit` | Clears a named server dirty-bit category, optionally with a timestamp. |
| `clearAllMessageLog` | `clear_all_message_log` | `none` | `Unit` | Forgets everything kept of edits and deletes. |
| `clearChatMessageLog` | `clear_chat_message_log` | `chatJid: String` | `Unit` | Forgets what was kept of every message of a chat. |
| `clearMessageLog` | `clear_message_log` | `chatJid: String, msgId: String` | `Unit` | Forgets what was kept of one message: its earlier versions and, if it was deleted, the message itself. |
| `confirmPasskeyPairing` | `confirm_passkey_pairing` | `none` | `Unit` | Confirms Shortcake passkey pairing after the user verifies the matching code. |
| `convertLidJid` | `convert_lid_jid` | `jid: String` | `RolleysLidJidResult` | Converts a PN JID, phone number, or @lid JID between LID and PN forms, checking local self creds and SQLite/Signal mappings before querying USync. |
| `createCallLink` | `create_call_link` | `isVideo: Boolean` | `String?` | Requests a voice or video call link; null means no link was returned. |
| `customBuilder` | `custom_builder` | `builder: String, optionsJson: String` | `String` | Runs a custom Baileys builder by its source name (buildQuizMessage, buildRichResponse, buildExternalAdReply, toJid...) with its options as JSON; media options are uploaded first. Returns Baileys-style JSON: a message, a fragment such as contextInfo, or a helper value. |
| `decryptMediaMessage` | `decrypt_media_message` | `messageId: String` | `ByteArray` | Downloads and decrypts the media attachment for a message entirely in memory. |
| `deleteLabel` | `delete_label` | `id: String` | `Unit` | Deletes a label by id. |
| `deleteLocalMessage` | `delete_local_message` | `chatJid: String, msgId: String` | `Unit` | Removes a message from this device only. Other devices keep it. |
| `deleteMessageForMe` | `delete_message_for_me` | `jid: String, messageId: String, fromMe: Boolean, timestampSecs: ULong, deleteMedia: Boolean` | `Unit` | Deletes a message across own companion devices (`DeleteMessageForMe` AppState mutation). |
| `deleteStatus` | `delete_status` | `storyId: String` | `Unit` | Deletes our status for its original audience and waits for server acknowledgement. |
| `denyWaitingRoomUser` | `deny_waiting_room_user` | `callId: String, userJid: String` | `Unit` | Denies a waiting-room participant from joining an active group call. |
| `disconnect` | `disconnect` | `none` | `Unit` | Disconnects the WhatsApp session. |
| `downloadChatWallpaper` | `download_chat_wallpaper` | `directPath: String, mediaKey: ByteArray, fileSha256: ByteArray?` | `ByteArray` | Downloads and decrypts an encrypted chat wallpaper (`MediaType::ChatWallpaper`). |
| `downloadHeaderMedia` | `download_header_media` | `msgId: String, cardIndex: UInt?, destPath: String?` | `String` | Downloads the media of a buttons message's header, or of carousel card `card_index`'s header, to `dest_path` (or the media folder) and returns the path. |
| `downloadMedia` | `download_media` | `msgId: String, destDir: String` | `String` | Downloads and decrypts media from a message ID into dest_dir, returning the saved path. |
| `downloadMediaStreaming` | `download_media_streaming` | `msgId: String, destPath: String?` | `String` | Downloads and decrypts media from a message ID using the streaming pipeline (~64KB RAM), saving it to dest_path (or a default path if not specified) and returning the resulting path. |
| `downloadStickerAudio` | `download_sticker_audio` | `msgId: String, destDir: String` | `String` | Downloads and decrypts the paired audio clip attached to a sticker message (`StickerMessage.audio`), returning the saved `.ogg` path. |
| `downloadViewOnce` (unavailable to plugins) | `download_view_once` | `msgId: String, destDir: String` | `String` | Downloads and decrypts media from a view-once message, saving it to dest_dir. |
| `editBuiltMessage` | `edit_built_message` | `toJid: String, targetMessageId: String, messageJson: String, messageId: String?` | `String` | Edits a built rich message using a bot-forwarded protocol envelope. The target id is explicit and retry id is optional. |
| `editMessage` | `edit_message` | `chatJid: String, targetMessageId: String, newText: String` | `String` | Edits a previously sent message and returns the edit message id. |
| `editMessageAdvanced` | `edit_message_advanced` | `chatJid: String, targetMessageId: String, newText: String?, mentions: List<String>?, contentJson: String?, useSecretEdit: Boolean, wrapFutureProof: Boolean` | `String` | Edits any from-me message (preserving media/style or morphing content via JSON, with optional mentions, secret encryption, and FutureProof wrapper). |
| `editStatusStory` | `edit_status_story` | `storyId: String, newText: String?, contentJson: String?` | `String` | Edits an own status story (text, media caption, or custom JSON payload) without time or type restrictions. |
| `endCall` (unavailable to plugins) | `end_call` | `callId: String` | `Unit` | Ends a call: declines one that is ringing here, cancels or hangs up any other. |
| `enterGroupCallLobby` | `enter_group_call_lobby` | `callId: String, video: Boolean` | `Unit` | Enters or queries the group-call lobby before joining media. |
| `extractLinkPreviewFromProto` | `extract_link_preview_from_proto` | `protoBytes: ByteArray` | `RolleysUrlPreview?` | The link preview in a message's protobuf bytes, if it has one. |
| `fetchAccountReachoutTimelock` | `fetch_account_reachout_timelock` | `none` | `RolleysAccountReachoutTimelock?` | Fetches the account reachout timelock state, if available. |
| `fetchBlocklist` | `fetch_blocklist` | `none` | `List<String>` | Fetches the full list of blocked contact JIDs from WhatsApp server and syncs to SQLite. |
| `fetchDisappearingDuration` | `fetch_disappearing_duration` | `jids: List<String>` | `List<RolleysDisappearingDuration>` | Fetches disappearing-message durations for the supplied JIDs. |
| `fetchMessageHistory` | `fetch_message_history` | `chatJid: String, count: UInt, oldestMsgId: String, oldestFromMe: Boolean, oldestTimestamp: ULong` | `String` | Requests on-demand message history for a chat via w:sync:history IQ. |
| `fetchNewChatMessageCap` | `fetch_new_chat_message_cap` | `none` | `String?` | Fetches the account new-chat message cap response, if present. |
| `fetchPrivacySettings` | `fetch_privacy_settings` | `none` | `RolleysPrivacySettings` | Fetches the user's current privacy settings from WhatsApp gateway. |
| `fetchStatus` | `fetch_status` | `jid: String` | `RolleysProfileStatus?` | Fetches the About / Bio status string of a user. |
| `fetchTwofaStatus` | `fetch_twofa_status` | `none` | `String` | Fetches two-factor authentication status (`GetTwofaQuery` MEX). |
| `fetchUrlPreview` | `fetch_url_preview` | `text: String` | `RolleysUrlPreview?` | Fetches link preview metadata for text containing a URL. |
| `forceReconnect` | `force_reconnect` | `none` | `Unit` | Unconditionally closes the current socket, invalidates cached HTTP/media connections, resets backoff, and reconnects immediately. |
| `forwardMessage` | `forward_message` | `toJid: String, messageId: String` | `String` | Forwards a message this client has seen (recent cache or store) by its id. |
| `forwardNewsletterMessage` | `forward_newsletter_message` | `toJid: String, messageId: String, newsletterJid: String, serverMessageId: Int, newsletterName: String` | `String` | Forwards an existing message to `to_jid` with WhatsApp Channel (Newsletter) attribution. |
| `getAllChatThemes` | `get_all_chat_themes` | `none` | `List<RolleysStoredChatTheme>` | Returns all stored per-chat themes as `(chat_jid, theme_json)` entries. |
| `getAllPinnedMessages` | `get_all_pinned_messages` | `none` | `String` | Returns JSON map of all active non-expired pinned messages across all chats. |
| `getBlockedContacts` | `get_blocked_contacts` | `none` | `List<String>` | Reads all locally stored blocked contacts from SQLite. |
| `getBotListV2` | `get_bot_list_v2` | `none` | `List<RolleysBotEntry>` | Fetches the WhatsApp bot directory entries returned by the server. |
| `getBusinessProfile` | `get_business_profile` | `jid: String` | `RolleysBusinessProfile?` | Queries business profile metadata for a WhatsApp Business account. |
| `getButtonType` | `get_button_type` | `messageJson: String` | `String?` | Auto-detects the button type of a message JSON (parity with rafael-bails getButtonType). Returns "list", "buttons", "order_details", "order_status", "payment_info", "payment_status", "payment_method", "interactive", or None. |
| `getCachedCatalog` | `get_cached_catalog` | `bizJid: String` | `List<RolleysCatalogProduct>` | Reads locally cached catalog products for a business JID. |
| `getCachedCollections` | `get_cached_collections` | `bizJid: String` | `List<RolleysCatalogCollection>` | Reads locally cached catalog collections for a business JID. |
| `getCachedOrders` | `get_cached_orders` | `chatJid: String, limit: UInt` | `List<RolleysOrder>` | Reads cached orders for a chat, up to the requested limit. |
| `getCachedPrivacySettings` | `get_cached_privacy_settings` | `none` | `RolleysPrivacySettings?` | Reads the locally cached privacy settings and disallowed contact lists. |
| `getCachedStatusPrivacy` | `get_cached_status_privacy` | `none` | `RolleysStatusPrivacy?` | Reads the locally cached Status Privacy settings synced from the primary phone. |
| `getCallHistory` | `get_call_history` | `limit: UInt` | `List<RolleysStoredCall>` | Fetches VoIP call history from SQLite. |
| `getCatalog` | `get_catalog` | `bizJid: String, limit: UInt, cursor: String?` | `RolleysCatalogResult` | Fetches a business catalog page using an optional pagination cursor. |
| `getChatButtons` | `get_chat_buttons` | `chatJid: String, limit: UInt` | `List<RolleysChatButtons>` | Buttons of the latest `limit` messages of a chat (business/bot menus), by message id. |
| `getChatEphemeral` | `get_chat_ephemeral` | `chatJid: String` | `UInt?` | Reads the stored disappearing-message duration for a chat, if set. |
| `getChatLabels` | `get_chat_labels` | `chatJid: String` | `List<String>` | Reads label ids associated with a chat. |
| `getChatLinkPreviews` | `get_chat_link_previews` | `chatJid: String, limit: UInt` | `List<RolleysChatMessagePreview>` | Link previews of the latest `limit` stored messages of a chat, by message id. |
| `getChatPreviewsBatch` | `get_chat_previews_batch` | `chatJids: List<String>, limitPerChat: UInt` | `List<RolleysChatPreviewBatchItem>` | Bulk-loads latest messages and ephemeral timers for many chats in one FFI/SQLite pass. |
| `getChatTheme` | `get_chat_theme` | `chatJid: String` | `String?` | Returns the stored chat theme for `chat_jid` as canonical `camelCase` JSON, if any. |
| `getChats` | `get_chats` | `none` | `List<RolleysChat>` | Returns all saved chats ordered by recent activity. |
| `getChatsByLabel` | `get_chats_by_label` | `labelId: String` | `List<String>` | Reads chat identifiers associated with a label. |
| `getCollections` | `get_collections` | `bizJid: String, limit: UInt, cursor: String?` | `RolleysCollectionsResult` | Fetches a business collection page using an optional pagination cursor. |
| `getConnectionState` | `get_connection_state` | `none` | `String` | Returns the current formal connection state string. |
| `getContact` | `get_contact` | `jid: String` | `RolleysContact?` | Queries contact info by JID from SQLite. |
| `getContacts` | `get_contacts` | `none` | `List<RolleysContact>` | Lists every contact stored for this account. |
| `getDefaultChatTheme` | `get_default_chat_theme` | `none` | `String?` | Returns the locally cached account-wide default chat theme JSON, if any. |
| `getDefaultDisappearingMode` | `get_default_disappearing_mode` | `none` | `UInt` | Returns the persisted default disappearing-messages duration in seconds (default `0` = Off). |
| `getDisplayDurationConfig` | `get_display_duration_config` | `none` | `String` | Returns the active displayed-duration override configuration as JSON. |
| `getFavoriteChats` | `get_favorite_chats` | `none` | `List<String>` | Returns the locally persisted list of WhatsApp favorite chat JIDs. |
| `getGroupInfo` | `get_group_info` | `groupJid: String` | `RolleysGroupInfo` | Queries group info (subject, participants) using the short-TTL metadata cache when warm. |
| `getGroupMemberLabelEntries` | `get_group_member_label_entries` | `groupJid: String` | `List<RolleysMemberLabelEntry>` | Returns persisted group member labels with admin-badge flags for `group_jid`. |
| `getGroupMemberLabels` | `get_group_member_labels` | `groupJid: String` | `Map<String, String>` | Returns persisted group member labels (`participant_jid -> label`) for `group_jid`. |
| `getLabel` | `get_label` | `id: String` | `RolleysLabel?` | Reads a label by id, or null if unavailable. |
| `getLabels` | `get_labels` | `none` | `List<RolleysLabel>` | Reads the available labels. |
| `getLastQr` | `get_last_qr` | `none` | `String?` | The most recent QR string, if one was issued. |
| `getLidForPn` | `get_lid_for_pn` | `pnJid: String` | `String?` | Looks up a known LID alias for a phone-number JID. |
| `getLinkedEmail` | `get_linked_email` | `none` | `String?` | Fetches the linked account email, if present. |
| `getLockedChats` | `get_locked_chats` | `none` | `List<String>` | Returns the locally persisted list of locked chat JIDs. |
| `getMeJid` | `get_me_jid` | `none` | `String?` | Returns the currently authenticated JID if paired/connected. |
| `getMediaSpoofConfig` | `get_media_spoof_config` | `none` | `String` | Returns the active media spoofing configuration as a JSON string. |
| `getMessageHistory` | `get_message_history` | `msgId: String` | `List<RolleysMessageRevision>` | The earlier versions of a message, oldest first. |
| `getMessageJson` | `get_message_json` | `messageId: String` | `String?` | Retrieves a message's JSON representation by ID from the recent cache or persistent SQLite store. |
| `getMessageLabels` | `get_message_labels` | `chatJid: String, messageId: String` | `List<String>` | Reads label ids associated with a chat message. |
| `getMessageLinkPreview` | `get_message_link_preview` | `messageId: String` | `RolleysUrlPreview?` | The link preview of a stored message, if it has one. |
| `getMessageRawRevisions` | `get_message_raw_revisions` | `messageId: String` | `List<RolleysRawMessageRevision>` | Returns tracked per-message raw `WebMessageInfo` revisions (newest first, up to 30 revisions). |
| `getMessageReceipts` | `get_message_receipts` | `msgId: String` | `List<RolleysReceipt>` | Who has received or read our message `msg_id` (see `RolleysReceipt`), most advanced first. |
| `getMessages` | `get_messages` | `chatJid: String, limit: UInt, beforeTimestamp: ULong?` | `List<RolleysMessage>` | Returns historical messages for a chat from SQLite. |
| `getMessagesByLabel` | `get_messages_by_label` | `labelId: String` | `List<String>` | Reads message identifiers associated with a label. |
| `getMessagesMeta` | `get_messages_meta` | `messageIds: List<String>` | `List<RolleysMessageMeta>` | What WhatsApp shows next to each of `message_ids` beyond its text: forwarded (and from which channel or bot), disappearing, spoiler, the ad it answers, a channel question, the sender's member label, group mentions. Messages with nothing to show, or not stored, are left out. |
| `getMessagesPage` | `get_messages_page` | `chatJid: String, limit: UInt, beforeTimestamp: ULong?, beforeId: String?` | `RolleysMessagesPage` | Single-pass cursor-paginated chat history read (`(before_timestamp, before_id)` tie-breaker). Returns newest-first enriched messages plus exact `has_more` with all metadata in one FFI call. |
| `getOrderDetails` | `get_order_details` | `orderId: String, tokenBase64: String` | `RolleysOrderDetails` | Details of an order, using the token carried by the order message. |
| `getPairedDevices` | `get_paired_devices` | `none` | `List<RolleysDeviceRecord>` | Fetches paired companion device records. |
| `getPinnedMessages` | `get_pinned_messages` | `chatJid: String` | `String` | Returns JSON array of active non-expired pinned messages for a chat (up to 3). |
| `getPnForLid` | `get_pn_for_lid` | `lidJid: String` | `String?` | Looks up a known phone-number JID for a LID. |
| `getPollTally` | `get_poll_tally` | `pollId: String` | `RolleysPollTally?` | Fetches the aggregated vote tally for a poll from the local SQLite database. |
| `getProduct` | `get_product` | `bizJid: String, productId: String` | `RolleysCatalogProduct` | Fetches a specific product from a business catalog. |
| `getProxyUrl` | `get_proxy_url` | `none` | `String?` | Returns the currently active proxy URL (if any). |
| `getRecentStories` | `get_recent_stories` | `limit: UInt, unviewedOnly: Boolean` | `List<RolleysStoredStory>` | Fetches recent status stories from SQLite cache. |
| `getRequestPaymentConfig` | `get_request_payment_config` | `none` | `String` | Returns the active RequestPaymentMessage intercept configuration as JSON. |
| `getStatusViewers` | `get_status_viewers` | `msgId: String` | `List<RolleysStatusViewer>` | Who viewed one of our own status stories, most recent first. |
| `getStealthMessagesConfig` | `get_stealth_messages_config` | `none` | `String` | Returns the active Stealth Messages configuration as JSON. |
| `getStoredSessionJid` | `get_stored_session_jid` | `none` | `String?` | Reads the persisted paired identity. Storage errors must not look like an unpaired account. |
| `getStoriesByAuthor` | `get_stories_by_author` | `authorJid: String` | `List<RolleysStoredStory>` | Fetches all active status stories posted by a specific contact. |
| `getStoryThumbnail` | `get_story_thumbnail` | `msgId: String` | `ByteArray?` | The JPEG preview embedded in a status story, if it carried one. |
| `getTelemetrySnapshot` | `get_telemetry_snapshot` | `none` | `RolleysTelemetrySnapshot` | Returns current health telemetry snapshot (message throughput, ping latency, Signal hit rate). |
| `getUnarchiveChatsSetting` | `get_unarchive_chats_setting` | `none` | `Boolean` | Returns whether archived chats automatically unarchive on new messages (default `false` = Keep chats archived ON). |
| `getUserDevices` | `get_user_devices` | `userJid: String` | `List<UInt>` | Fetches device identifiers for a user JID. |
| `getUserStatus` | `get_user_status` | `jid: String` | `RolleysUserStatus?` | Queries user profile status information for the supplied JID, if returned by the server. |
| `importPrimaryBackup` | `import_primary_backup` | `input: RolleysPrimaryBackupInput` | `String` | Imports an Android WhatsApp backup as a primary device (`device = 0`). |
| `inviteToGroupCall` | `invite_to_group_call` | `callId: String, jid: String` | `Unit` | Invites another person into an active group call we are in. |
| `isAppStateSyncing` | `is_app_state_syncing` | `none` | `Boolean` | Whether an app-state sync (contacts, mutes, pins) is running or about to start. |
| `isAutoDownload` | `is_auto_download` | `none` | `Boolean` | Returns whether auto-downloading is currently enabled. |
| `isAutoReadViewOnce` | `is_auto_read_view_once` | `none` | `Boolean` | Whether automatic view-once reading is enabled. |
| `isConnected` | `is_connected` | `none` | `Boolean` | Returns whether the client is currently connected. |
| `isDispatchingOutbound` | `is_dispatching_outbound` | `none` | `Boolean` | Returns true if an outbound message is currently being prepared, encrypted or transmitted in the sequential dispatch lane. |
| `isGhostMode` | `is_ghost_mode` | `none` | `Boolean` | Returns whether native ghost mode is enabled. |
| `isOneTick` | `is_one_tick` | `none` | `Boolean` | Whether one-tick mode is on: senders see a single tick while messages still arrive here. |
| `isPrimaryDevice` | `is_primary_device` | `none` | `Boolean` | Returns true if the active session is registered as a Primary Device (:0). |
| `isShowAllProtocolMessages` | `is_show_all_protocol_messages` | `none` | `Boolean` | Whether all protocol messages are shown in chats. |
| `isStealthMessages` | `is_stealth_messages` | `none` | `Boolean` | Whether stealth messages mode is on: injects BotPluginMetadata on outbound chat messages. |
| `joinCallLink` | `join_call_link` | `callLinkToken: String, video: Boolean` | `String` | Joins a group call via its call-link token. |
| `joinOngoingGroupCall` | `join_ongoing_group_call` | `callId: String, creatorJid: String, video: Boolean` | `Unit` | Joins an already-running group call by its id and creator (the rejoin path). |
| `keepInChat` | `keep_in_chat` | `chatJid: String, messageId: String, fromMe: Boolean, participant: String?, keepType: Int` | `String` | Keeps or unkeeps an ephemeral message (`keep_type`: 1 = KEEP_FOR_ALL, 2 = UNDO_KEEP_FOR_ALL). |
| `listPasskeysExist` | `list_passkeys_exist` | `none` | `String` | Checks whether passkeys exist for this account (`PasskeyListExistResponseQuery` MEX). |
| `loadMessageBuilder` | `load_message_builder` | `messageJson: String` | `String` | Loads protobuf JSON into a serializable builder document, preserving raw sections and metadata. |
| `logout` | `logout` | `none` | `Unit` | Unlinks this device on WhatsApp (connecting first when needed), then clears the session. Fails without touching anything local when WhatsApp cannot confirm the unlink; see `logout_local`. |
| `logoutLocal` | `logout_local` | `none` | `Unit` | Clears the session on this side only; the device stays linked until removed from the main phone. |
| `lookupUsername` | `lookup_username` | `username: String, pin: String?` | `RolleysResolvedUsername?` | Resolves a WhatsApp username (with its PIN when it has one). |
| `markStoryViewed` | `mark_story_viewed` | `msgId: String` | `Unit` | Marks a status story as viewed on this device only; its author is not told. |
| `meLid` | `me_lid` | `none` | `String?` | Returns the signed-in account LID JID, if available. |
| `meName` | `me_name` | `none` | `String?` | The account's own display name, if known. |
| `messageBuilderToolkit` | `message_builder_toolkit` | `operation: String, argsJson: String` | `String` | Runs builder utilities: extractInline, tokenizeCode, tableMetadata, escapedJson, newLayout, resizeImage, mp4Duration, mp4Preview, fetchBuffer, resolveMedia, uploadMedia and explicit synthetic proof generation. |
| `messageIdStyle` | `message_id_style` | `none` | `String` | Returns this session's active message ID style (`auto`, `web`, `android`, `ios`, `desktop`, or `random`). |
| `messageLogCounts` | `message_log_counts` | `none` | `RolleysMessageLogCounts` | How many earlier versions and deleted messages are kept. |
| `mobileRegExist` | `mobile_reg_exist` | `cc: String, phone: String, fdid: String, expid: String` | `String` | Checks WhatsApp Android registration existence via `https://v.whatsapp.net/v2/exist`. |
| `mobileRegRequestCode` | `mobile_reg_request_code` | `cc: String, phone: String, method: String, fdid: String, expid: String, gpia: String?` | `String` | Requests an SMS/Voice OTP code via `https://v.whatsapp.net/v2/code`. |
| `mobileRegVerifyCode` | `mobile_reg_verify_code` | `cc: String, phone: String, code: String, fdid: String, expid: String, pushName: String?` | `String` | Completes primary-device registration with an OTP code via `https://v.whatsapp.net/v2/register`. |
| `mobileRegVerifySecurity` | `mobile_reg_verify_security` | `cc: String, phone: String, pin: String, fdid: String, expid: String, pushName: String?` | `String` | Completes 2FA PIN verification during registration via `https://v.whatsapp.net/v2/security`. |
| `newMessageId` | `new_message_id` | `none` | `String` | Generates a new outbound message ID matching this session's message ID style and device profile. |
| `pairCompanionCode` | `pair_companion_code` | `code: String` | `String` | Pairs a new companion device from a Primary Device (:0) using an 8-character code. |
| `pairCompanionQr` | `pair_companion_qr` | `qrData: String` | `String` | Pairs a new companion device from a Primary Device (:0) using a scanned QR string. |
| `pinMessage` | `pin_message` | `chatJid: String, messageId: String, pin: Boolean, durationSecs: UInt` | `String` | Pins (`pin = true`) or unpins a message in a chat. |
| `ping` | `ping` | `none` | `ULong` | Returns round-trip gateway ping latency in milliseconds. |
| `presenceSubscribe` | `presence_subscribe` | `toJid: String` | `Unit` | Subscribes to presence updates for a contact or group. |
| `productCreate` | `product_create` | `product: RolleysCatalogProduct` | `String` | Creates a business catalog product and returns its id. |
| `productDelete` | `product_delete` | `productIds: List<String>` | `Unit` | Deletes the supplied business catalog product ids. |
| `productUpdate` | `product_update` | `productId: String, product: RolleysCatalogProduct` | `Unit` | Updates an existing business catalog product. |
| `profilePictureUrl` | `profile_picture_url` | `jid: String, pictureType: String` | `String?` | Fetches profile picture URL for a user or group. |
| `pushCallPcm` | `push_call_pcm` | `callId: String, pcm: ByteArray` | `Unit` | Sends 16 kHz mono 16-bit little-endian PCM from the microphone (any length; buffered into 60 ms frames) into an active call. |
| `pushCallVideo` | `push_call_video` | `callId: String, annexB: ByteArray, timestamp90khz: UInt, rotationDeg: UInt` | `Unit` | Sends an Annex-B H.264 video access unit into an active call. |
| `query` | `query` | `nodeJson: String` | `String` | Sends a JSON-encoded BinaryNode IQ query and returns the response node as JSON. |
| `queryTos` | `query_tos` | `noticeIds: List<String>` | `List<RolleysTosNotice>` | Fetches the specified terms-of-service notices. |
| `readMessages` | `read_messages` | `keys: List<RolleysReadKey>` | `Unit` | Marks many messages as read at once; uses read-self when read receipts are off. |
| `rejectCall` | `reject_call` | `callId: String, callFrom: String` | `Unit` | Rejects an incoming WhatsApp voice or video call. |
| `relayMessage` | `relay_message` | `toJid: String, messageJson: String` | `String` | Relays any message or protocol message described as JSON (same schema as `send_message_json`). |
| `removeChatLabel` | `remove_chat_label` | `chatJid: String, labelId: String` | `Unit` | Removes a label association from a chat. |
| `removeCompanionDevice` | `remove_companion_device` | `deviceId: UInt` | `Unit` | Unlinks a companion device by device id. |
| `removeContact` | `remove_contact` | `jid: String` | `Unit` | Removes a contact; it must exist in the synced app state. |
| `removeCoverPhoto` | `remove_cover_photo` | `photoId: String` | `Unit` | Removes the specified profile cover photo. |
| `removeGroupCallUser` | `remove_group_call_user` | `callId: String, userJid: String` | `Unit` | Removes one participant from an active group call we created or administer. |
| `removeMessageLabel` | `remove_message_label` | `chatJid: String, messageId: String, labelId: String` | `Unit` | Removes a label association from a chat message. |
| `removeProfilePicture` | `remove_profile_picture` | `jidOpt: String?` | `Unit` | Removes profile picture for self or a group. |
| `removeQuickReply` | `remove_quick_reply` | `timestamp: String` | `Unit` | Removes the business quick reply identified by its timestamp. |
| `reportSpam` | `report_spam` | `messageId: String, messageTimestamp: ULong, fromJid: String?, participantJid: String?, groupJid: String?, spamFlow: String` | `String` | Reports a message or chat as spam (`spam_flow`: `"message_menu"`, `"group_info_report"`, etc.). |
| `requestCallVideoKeyframe` | `request_call_video_keyframe` | `callId: String` | `Unit` | Requests a keyframe (PLI + FIR over SRTCP) from the remote peer in an active call. |
| `requestEmailCode` | `request_email_code` | `lang: String, locale: String` | `Unit` | Requests an account email verification code using the supplied language and locale. |
| `requestPairingCode` | `request_pairing_code` | `phone: String` | `String` | Asks the server for an 8-character pairing code for `phone` (link with phone number). |
| `requestPlaceholderResend` | `request_placeholder_resend` | `chatJid: String, messageId: String, fromMe: Boolean, participant: String?` | `String` | Asks our phone to resend a message that arrived undecryptable. |
| `requestVideoUpgrade` | `request_video_upgrade` | `callId: String` | `Unit` | Requests upgrading an active voice call to video. |
| `reshareStatusStory` | `reshare_status_story` | `storyId: String, caption: String?, audience: List<String>?, force: Boolean, customContextJson: String?` | `String` | Reshares an existing status story (`story_id`) to our own `status@broadcast` audience, optionally merging custom JSON attributions/context. |
| `resolveContactName` | `resolve_contact_name` | `jid: String` | `String` | Resolves saved name, push name, phone number, then normalized JID. |
| `resolveNewsletterUrl` | `resolve_newsletter_url` | `url: String` | `RolleysNewsletter` | Resolves a WhatsApp Channel URL (whatsapp.com/channel/ or wa.me/channel/) or JID to its metadata (parity with rafael-bails cekIDSaluran). |
| `respondVideoUpgrade` | `respond_video_upgrade` | `callId: String, accept: Boolean` | `Unit` | Accepts or rejects an inbound mid-call video upgrade request. |
| `resyncAppState` | `resync_app_state` | `collections: List<String>, forceSnapshot: Boolean` | `RolleysAppStateSyncSummary` | Re-synchronises app-state collections (`force_snapshot` rebuilds them from scratch). |
| `revokeMessage` | `revoke_message` | `chatJid: String, targetMessageId: String` | `String` | Requests deletion for everyone of a message and returns the protocol message id. |
| `setAutoDownload` | `set_auto_download` | `enabled: Boolean` | `Unit` | Toggles auto-downloading of incoming media. |
| `setAutoReadViewOnce` (unavailable to plugins) | `set_auto_read_view_once` | `enabled: Boolean` | `Unit` | Toggles automatic view-once reading (Auto-RVO Ghost Mode). |
| `setCallMusicActive` | `set_call_music_active` | `callId: String, active: Boolean` | `Unit` | Marks whether local music is playing into the call, selecting the music codec profile for outbound audio. |
| `setCallMuted` (unavailable to plugins) | `set_call_muted` | `callId: String, muted: Boolean` | `Unit` | Tells the other side of a call that our microphone is muted or live again. |
| `setCallRaisedHand` | `set_call_raised_hand` | `callId: String, raised: Boolean` | `Unit` | Raises or lowers our hand in an active group call. |
| `setCallVideoPaused` | `set_call_video_paused` | `callId: String, paused: Boolean` | `Unit` | Pauses or resumes local video on an active video call. |
| `setChatDeviceTarget` | `set_chat_device_target` | `chat: String, target: String?, jids: List<String>` | `Unit` | The devices `chat` sends to: `all`, `primary`, `linked`, `only`, or `exclude` with `jids` (people, or single devices as `user:3@server`). `None` follows the default. A message none of whose devices fits is refused. |
| `setChatEphemeral` | `set_chat_ephemeral` | `chatJid: String, expirationSeconds: UInt` | `Unit` | Changes a chat disappearing-message duration in seconds. |
| `setDeviceTargetDefault` | `set_device_target_default` | `target: String` | `Unit` | Which devices of a recipient messages go to when a chat sets nothing: `all` (the default), `primary` (the main phone) or `linked` (linked devices: Web, desktop, bots, other apps; WhatsApp does not say which is which). |
| `setDisplayDurationConfig` | `set_display_duration_config` | `configJson: String` | `Unit` | Sets the displayed-duration override JSON (enabled, seconds, voiceNotes, audioFiles, videos, videoNotes, keepActive, targetChatJid). |
| `setGhostMode` | `set_ghost_mode` | `enabled: Boolean` | `Unit` | When enabled, read receipts and presence are not sent. |
| `setGroupMemberLabel` | `set_group_member_label` | `groupJid: String, label: String` | `String` | Sets our member label in a group (trimmed, at most 30 characters). Returns the message ID. |
| `setGroupMemberLabelWithBadge` | `set_group_member_label_with_badge` | `groupJid: String, label: String, showAdminBadge: Boolean` | `String` | Sets our member label in a group, with WhatsApp's `showAdminBadge` flag (field 3). Returns the message ID. |
| `setGroupScreenShare` | `set_group_screen_share` | `callId: String, active: Boolean` | `Unit` | Announces screen share start or stop in an active group call. |
| `setHdStatusUpload` | `set_hd_status_upload` | `enabled: Boolean` | `Unit` | Status and channel photos go as they are (HD, the default); off, they are scaled to 1920 px. |
| `setHistorySyncPolicy` | `set_history_sync_policy` | `mode: String, daysLimit: UInt?` | `Unit` | Sets the history sync policy (`"full"`, `"recent"`, `"days"`, `"none"`) and optional `days_limit`. |
| `setLinkedEmail` | `set_linked_email` | `email: String` | `Unit` | Sets the linked account email address. |
| `setMarkOnlineOnConnect` | `set_mark_online_on_connect` | `markOnline: Boolean` | `Unit` | Whether later connections show the account online; sending "available" or "unavailable" also sets it. |
| `setMediaSpoofConfig` | `set_media_spoof_config` | `fileLength: ULong?, width: UInt?, height: UInt?` | `Unit` | Sets or updates the active media spoofing configuration. |
| `setMediaSpoofConfigJson` | `set_media_spoof_config_json` | `configJson: String` | `Unit` | Sets or updates the full media spoofing configuration from JSON (file size, dimensions, duration, thumbnail, waveform, document metadata, scope). |
| `setMessageIdStyle` | `set_message_id_style` | `style: String` | `Unit` | Sets this session's message ID style (`auto`, `web`, `android`, `ios`, `desktop`, or `random`) without affecting other connections. |
| `setMessageLogPolicy` | `set_message_log_policy` | `policy: RolleysMessageLogPolicy` | `Unit` | What the next edits and deletes keep. Takes effect at once. |
| `setOneTick` | `set_one_tick` | `enabled: Boolean` | `Unit` | Turns one-tick mode on or off. It also hides reads, presence and typing, like ghost mode. Another device of the account that is online still sends its own delivery receipts. |
| `setProxyUrl` | `set_proxy_url` | `proxyUrl: String?` | `Unit` | Sets or updates the active proxy URL (SOCKS5, HTTP, or WhatsApp Proxy). |
| `setRequestPaymentConfig` | `set_request_payment_config` | `configJson: String` | `Unit` | Sets the RequestPaymentMessage intercept configuration JSON (amount, currency, expiry, requestFrom, etc.). |
| `setShowAllProtocolMessages` | `set_show_all_protocol_messages` | `enabled: Boolean` | `Unit` | Toggles persisting and emitting all protocol messages (including device-control frames) in chats. |
| `setStealthMessages` | `set_stealth_messages` | `enabled: Boolean` | `Unit` | Turns stealth messages mode on or off. |
| `setStealthMessagesConfig` | `set_stealth_messages_config` | `configJson: String` | `Unit` | Sets the Stealth Messages BotPluginMetadata configuration JSON (provider, pluginType, CDN URLs). |
| `setTwofaPin` | `set_twofa_pin` | `code: String?, email: String?` | `String` | Updates two-factor authentication PIN/email (`SetTwofaMutation` MEX). |
| `start` (unavailable: service callback) | `start` | `listener: RolleysEventListener` | `Unit` | Starts the client connection and forwards real-time events to the native Kotlin listener. |
| `startCall` (unavailable to plugins) | `start_call` | `jid: String` | `String` | Places a voice call and returns its call id. The call rings and can be answered and ended; it carries no audio yet. |
| `startCallWithMedia` | `start_call_with_media` | `jid: String, video: Boolean` | `String` | Places a 1:1 call with optional video flag (`video = true`). |
| `startGroupCall` | `start_group_call` | `groupJid: String?, inviteeJids: List<String>, video: Boolean, isVoiceChat: Boolean` | `String` | Starts an outgoing group call or group voice chat. |
| `submitPasskeyPrologue` | `submit_passkey_prologue` | `credentialId: ByteArray, webauthnAssertion: ByteArray, pairingHandoffProof: ByteArray?, refId: String?` | `String` | Submits a WebAuthn passkey assertion for Shortcake companion pairing. |
| `subscribeNewsletterUpdates` | `subscribe_newsletter_updates` | `channelJid: String` | `String?` | Subscribes to newsletter updates and returns the server result if present. |
| `syncContactIdentities` | `sync_contact_identities` | `jids: List<String>` | `List<RolleysContact>` | Queries multi-protocol USync (<lid/>, <business><verified_name/></business>, <username/>) for a batch of JIDs, persists any discovered identity fields, and returns updated contacts. |
| `syncDefaultChatTheme` | `sync_default_chat_theme` | `colorSchemeId: String?, chatThemeId: String?, wallpaperId: Int?, isDoodleEnabled: Boolean?, stockWallpaperImageId: String?` | `Unit` | Synchronizes account-wide default chat theme settings via Syncd `SettingsSyncAction`. |
| `syncPrimaryContacts` | `sync_primary_contacts` | `contactsJson: String, full: Boolean` | `UInt` | Syncs primary-device phonebook contacts (`[{"phone":"...","name":"..."}]`) to WhatsApp servers via USync. |
| `toggleGroupHistory` | `toggle_group_history` | `groupJid: String, enable: Boolean` | `Unit` | Toggles group history sharing mode via WhatsApp MEX GraphQL ("24688994337458819"). Alias. |
| `toggleWaitingRoom` | `toggle_waiting_room` | `callId: String, enabled: Boolean` | `Unit` | Enables or disables the waiting room on an active group call. |
| `trimMemory` | `trim_memory` | `aggressive: Boolean` | `Unit` | Releases idle SQLite page caches, session caches, and optionally HTTP pools under memory pressure. |
| `updateBlockStatus` | `update_block_status` | `jid: String, action: String` | `Unit` | Blocks or unblocks a contact ("block" or "unblock"). |
| `updateBusinessProfile` | `update_business_profile` | `update: RolleysBusinessProfileUpdate` | `Unit` | Updates our business profile; unset fields stay as they are. |
| `updateCoverPhoto` | `update_cover_photo` | `photoId: String, token: String, ts: ULong` | `Unit` | Updates a cover photo using its server photo id, token and timestamp. |
| `updateDefaultDisappearingMode` | `update_default_disappearing_mode` | `durationSecs: UInt` | `Unit` | Default disappearing timer for new chats (0 = off). |
| `updateDisableLinkPreviewsPrivacy` | `update_disable_link_previews_privacy` | `isDisabled: Boolean` | `Unit` | Changes the account privacy preference for disabling link previews. |
| `updateMediaMessage` | `update_media_message` | `messageId: String` | `Unit` | Requests fresh media download metadata for a previously seen message id. |
| `updateMemberLabel` | `update_member_label` | `groupJid: String, label: String` | `String` | Sets our label in a group (30 characters at most). |
| `updateMemberLabelWithBadge` | `update_member_label_with_badge` | `groupJid: String, label: String, showAdminBadge: Boolean` | `String` | Sets our label in a group (30 characters at most), with WhatsApp's `showAdminBadge` flag (proto field 3). The flag is only sent with a non-empty label. |
| `updateMessageBuilder` | `update_message_builder` | `builderJson: String, operationsJson: String` | `String` | Applies atomic descriptor operations: add, delete, assignId, patch, refreshResponseId and refreshBotResponseId. |
| `updatePrivacyDisallowedList` | `update_privacy_disallowed_list` | `category: String, value: String, desiredJids: List<String>` | `RolleysPrivacySettings` | Updates a privacy category together with its contact blacklist/allowlist JIDs. |
| `updatePrivacySetting` | `update_privacy_setting` | `category: String, value: String` | `Unit` | Updates a privacy setting (e.g. category="last", value="all"/"contacts"/"none"). |
| `updateProfileName` | `update_profile_name` | `name: String` | `Unit` | Changes the signed-in account display name. |
| `updateProfilePicture` | `update_profile_picture` | `jidOpt: String?, imageBytes: ByteArray` | `Unit` | Updates profile picture for self or a group using image bytes. |
| `updateProfileStatus` | `update_profile_status` | `status: String` | `Unit` | Updates your WhatsApp About / Bio status string. |
| `updateStatusPrivacy` | `update_status_privacy` | `settings: RolleysStatusPrivacy` | `Unit` | Saves Status Privacy locally and syncs it to the primary device via App State (`setting_statusPrivacy`). |
| `updateUnarchiveChatsSetting` | `update_unarchive_chats_setting` | `unarchiveChats: Boolean` | `Unit` | Updates the account-wide unarchive-on-new-message setting. |
| `uploadLinkThumbnail` | `upload_link_thumbnail` | `imageBytes: ByteArray` | `String` | Encrypts and uploads a link-preview thumbnail image, returning JSON upload metadata. |
| `upsertLabel` | `upsert_label` | `id: String?, name: String, color: Int, predefinedId: Int?` | `String` | Creates or updates a label and returns its id; omit id for a new label. |
| `usernameCheck` | `username_check` | `username: String` | `String` | Checks whether a WhatsApp username is available (`UsernameCheck` MEX). |
| `usernameGet` | `username_get` | `none` | `String` | Fetches the current account's username (`UsernameGet` MEX). |
| `usernamePinSet` | `username_pin_set` | `pin: String?` | `String` | Sets or clears the username PIN (`UsernamePinSet` MEX). |
| `usernameSet` | `username_set` | `username: String?` | `String` | Sets or clears the current account's username (`UsernameSet` MEX). |
| `verifyEmailCode` | `verify_email_code` | `code: String` | `Unit` | Submits an account email verification code. |
| `waitForConnectionOpen` | `wait_for_connection_open` | `timeoutMs: ULong` | `Unit` | Waits until the session is open, returning at once when it already is. Reconnecting counts as on the way; a logout or the timeout ends the wait with an error. |
| `wakeReconnect` | `wake_reconnect` | `none` | `Unit` | Stops waiting between reconnect attempts. |
| `warmGroupSend` | `warm_group_send` | `groupJid: String` | `Unit` | Gets a big group ready to send to (members, devices, sessions) before anyone presses send, so the first message only has to encrypt. Cheap when already warm; failures are harmless (the send does the same work). |

## Record schemas

### OpusVoiceNote

`ogg: ByteArray`, `seconds: UInt`, `waveform: ByteArray`

### RolleysAccountReachoutTimelock

`isActive: Boolean`, `enforcementType: String?`, `timeEnforcementEnds: ULong?`

### RolleysAdReply

`title: String?`, `body: String?`, `sourceUrl: String?`, `thumbnailUrl: String?`

### RolleysAppStateSyncSummary

`collectionsSynced: UInt`, `mutationsApplied: UInt`, `collectionsFailed: UInt`

### RolleysAudioPeaks

`durationMs: ULong`, `peaks: ByteArray`, `speechStartMs: ULong`, `speechEndMs: ULong`

### RolleysBotEntry

`jid: String`, `personaId: String`

### RolleysBrowserPreset

`id: String`, `label: String`, `platform: String`, `browserName: String`, `browserVersion: String`, `manufacturer: String?`, `deviceBoard: String?`, `osBuildNumber: String?`

### RolleysBusinessHours

`timezone: String`, `days: List<RolleysBusinessHoursDay>`

### RolleysBusinessHoursDay

`day: String`, `mode: String`, `openTimeInMinutes: String?`, `closeTimeInMinutes: String?`

### RolleysBusinessProfile

`jid: String`, `address: String?`, `description: String?`, `websites: List<String>`, `email: String?`, `category: String?`

### RolleysBusinessProfileUpdate

`address: String?`, `email: String?`, `description: String?`, `websites: List<String>?`, `hours: RolleysBusinessHours?`

### RolleysButtonRow

`id: String`, `title: String`, `description: String?`

### RolleysButtonSection

`title: String?`, `rows: List<RolleysButtonRow>`

### RolleysButtonsCard

`header: RolleysButtonsHeader?`, `body: String?`, `footer: String?`, `buttons: List<RolleysMessageButton>`, `sections: List<RolleysButtonSection>`

### RolleysButtonsHeader

`title: String?`, `subtitle: String?`, `media: RolleysHeaderPreview?`

### RolleysButtonsSheet

`visible: UInt`, `listTitle: String?`, `buttonTitle: String?`

### RolleysCallEvent

`id: String`, `chatJid: String`, `from: String`, `callerPn: String?`, `isGroup: Boolean`, `groupJid: String?`, `isVideo: Boolean`, `status: String`, `timestamp: ULong`, `offline: Boolean`, `latencyMs: UInt?`

### RolleysCatalogCollection

`id: String`, `bizJid: String`, `name: String`, `productsCount: UInt`, `status: String`

### RolleysCatalogProduct

`id: String`, `bizJid: String`, `title: String`, `description: String?`, `currency: String`, `priceAmount1000: Long`, `salePriceAmount1000: Long?`, `retailerId: String?`, `url: String?`, `imageUrls: List<String>`, `isHidden: Boolean`, `availability: String`

### RolleysCatalogResult

`products: List<RolleysCatalogProduct>`, `cursor: String?`

### RolleysChannelHistory

`posts: List<RolleysChannelPost>`, `unreadCount: UInt`, `readServerId: ULong?`

### RolleysChannelPost

`serverId: ULong`, `timestamp: ULong`, `text: String?`, `mediaType: String?`, `mediaPath: String?`, `viewsCount: ULong`, `reactions: Map<String, UInt>`

### RolleysChat

`jid: String`, `name: String?`, `unreadCount: UInt`, `lastMessageTimestamp: ULong`, `lastMessageSummary: String?`, `pinned: Boolean`, `archived: Boolean`, `muteUntil: ULong?`

### RolleysChatButtons

`messageId: String`, `buttons: RolleysMessageButtons`

### RolleysChatMessagePreview

`messageId: String`, `preview: RolleysUrlPreview`

### RolleysChatPreviewBatchItem

`chatJid: String`, `messages: List<RolleysMessage>`, `ephemeralExpiration: UInt?`

### RolleysChatThemeInput

`colorSchemeId: String?`, `clearTheme: Boolean`, `wallpaperKind: String?`, `isDoodleEnabled: Boolean?`, `solidLightArgb: UInt?`, `solidDarkArgb: UInt?`, `doodleLightArgb: UInt?`, `doodleDarkArgb: UInt?`, `stockImageId: String?`, `animatedWallpaperId: String?`, `customWallpaperJpeg: ByteArray?`, `dimLevel: Float?`

### RolleysChatUpsert

`jid: String`, `name: String?`, `conversationTimestamp: Long?`

### RolleysClientConfig

`databasePath: String`, `browserName: String`, `platform: String`, `phoneNumber: String?`, `autoDownloadMedia: Boolean`, `browserVersion: String?`, `mediaDir: String?`, `markOnlineOnConnect: Boolean`, `workerThreads: UInt?`, `autoReadViewOnce: Boolean`, `proxyUrl: String?`, `deviceManufacturer: String?`, `deviceBoard: String?`, `osBuildNumber: String?`, `messageIdStyle: String?`, `noisePqMode: String?`

### RolleysCollectionsResult

`collections: List<RolleysCatalogCollection>`, `cursor: String?`

### RolleysCommunityInviteInfo

`jid: String`, `subject: String`, `creator: String?`, `size: UInt?`

### RolleysCommunityMetadata

`id: String`, `subject: String`, `subjectOwner: String?`, `subjectTime: ULong`, `size: UInt`, `creation: ULong`, `owner: String?`, `description: String?`, `descriptionId: String?`, `linkedParent: String?`, `isCommunity: Boolean`, `isCommunityAnnounce: Boolean`, `joinApprovalMode: Boolean`, `memberAddMode: Boolean`, `participants: List<RolleysCommunityParticipant>`

### RolleysCommunityParticipant

`jid: String`, `admin: String?`

### RolleysCommunitySubgroup

`id: String`, `subject: String`, `creation: ULong?`, `creator: String?`, `size: UInt?`, `isDefaultSubgroup: Boolean`

### RolleysContact

`jid: String`, `name: String?`, `pushName: String?`, `lid: String?`, `verifiedName: String?`, `username: String?`, `birthday: String?`

### RolleysContactCard

`displayName: String`, `phoneNumber: String`

### RolleysContactEdit

`fullName: String?`, `firstName: String?`, `lidJid: String?`, `pnJid: String?`, `username: String?`, `saveOnPrimaryAddressbook: Boolean?`, `birthday: String?`

### RolleysDeviceRecord

`id: UInt`, `keyIndex: UInt?`

### RolleysDisappearingDuration

`jid: String`, `durationSecs: UInt`, `setAt: ULong`

### RolleysEnrichedMessage

`message: RolleysMessage`, `meta: RolleysMessageMeta?`, `buttons: RolleysMessageButtons?`, `linkPreview: RolleysUrlPreview?`, `pollTally: RolleysPollTally?`, `editHistory: List<RolleysMessageRevision>`

### RolleysFeatureEligibilities

`cannotBeReactedTo: Boolean?`, `cannotBeRanked: Boolean?`, `canRequestFeedback: Boolean?`, `canBeReshared: Boolean?`, `canReceiveMultiReact: Boolean?`

### RolleysForwardedChannel

`jid: String?`, `name: String?`, `serverMessageId: Int?`, `contentType: String?`, `accessibilityText: String?`, `profileName: String?`

### RolleysGroupCallParticipant

`jid: String`, `state: String?`

### RolleysGroupInfo

`jid: String`, `subject: String`, `owner: String?`, `participantCount: UInt`, `participants: List<String>`

### RolleysGroupJoinRequest

`jid: String`, `requestedTime: Long`, `requestMethod: String?`

### RolleysGroupMention

`jid: String`, `subject: String?`

### RolleysGroupMetadata

`id: String`, `subject: String`, `subjectOwner: String?`, `subjectTime: Long?`, `size: UInt`, `creation: Long`, `owner: String?`, `description: String?`, `descriptionId: String?`, `restrict: Boolean`, `announce: Boolean`, `isCommunity: Boolean`, `isCommunityAnnounce: Boolean`, `linkedParent: String?`, `joinApprovalMode: Boolean`, `memberAddMode: String`, `ephemeralDuration: UInt?`, `participants: List<RolleysGroupParticipant>`

### RolleysGroupParticipant

`jid: String`, `phoneNumber: String?`, `lid: String?`, `admin: String?`

### RolleysGroupUpdate

`id: String`, `author: String?`, `subject: String?`, `subjectOwner: String?`, `subjectTime: Long?`, `description: String?`, `descriptionDeleted: Boolean`, `descriptionId: String?`, `announce: Boolean?`, `restrict: Boolean?`, `joinApprovalMode: Boolean?`, `memberAddMode: String?`, `ephemeralDuration: UInt?`, `inviteCode: String?`

### RolleysHeaderLocation

`latitude: Double`, `longitude: Double`, `name: String?`, `address: String?`

### RolleysHeaderMedia

`kind: RolleysHeaderMediaKind`, `bytes: ByteArray`, `mimetype: String?`, `fileName: String?`, `seconds: UInt?`

### RolleysHeaderPreview

`kind: String`, `jpegThumbnail: ByteArray?`, `fileName: String?`, `mimetype: String?`, `seconds: UInt?`, `latitude: Double?`, `longitude: Double?`, `name: String?`, `address: String?`

### RolleysInteractiveButton

`name: String`, `buttonParamsJson: String`

### RolleysInteractiveCard

`body: String`, `footer: String?`, `header: RolleysInteractiveHeader?`, `actions: List<RolleysInteractiveAction>`

### RolleysInteractiveHeader

`title: String?`, `subtitle: String?`, `media: RolleysHeaderMedia?`, `location: RolleysHeaderLocation?`

### RolleysInteractiveListRow

`id: String`, `title: String`, `description: String?`, `header: String?`

### RolleysInteractiveListSection

`title: String`, `rows: List<RolleysInteractiveListRow>`, `highlightLabel: String?`

### RolleysInteractiveMessage

`body: String`, `footer: String?`, `header: RolleysInteractiveHeader?`, `actions: List<RolleysInteractiveAction>`, `cards: List<RolleysInteractiveCard>`, `paramsJson: String?`

### RolleysLabel

`id: String`, `name: String`, `color: Int`, `predefinedId: Int?`, `deleted: Boolean`

### RolleysLegacyButton

`id: String`, `displayText: String`

### RolleysLidJidResult

`input: String`, `inputKind: String`, `pnJid: String?`, `lidJid: String?`, `convertedJid: String?`, `source: String`

### RolleysListRow

`title: String`, `description: String?`, `rowId: String`

### RolleysListSection

`title: String`, `rows: List<RolleysListRow>`

### RolleysMemberLabelEntry

`participantJid: String`, `label: String`, `showAdminBadge: Boolean`, `timestamp: ULong`

### RolleysMessage

`id: String`, `remoteJid: String`, `participantJid: String?`, `fromMe: Boolean`, `timestamp: ULong`, `summary: String`, `hasMedia: Boolean`, `isStarred: Boolean`, `status: String`, `isViewOnce: Boolean`, `rawMessageJson: String?`, `isEdited: Boolean`, `isRevoked: Boolean`, `statusKind: String?`

### RolleysMessageButton

`kind: String`, `label: String`, `value: String?`

### RolleysMessageButtons

`title: String?`, `body: String?`, `footer: String?`, `buttons: List<RolleysMessageButton>`, `sections: List<RolleysButtonSection>`, `header: RolleysButtonsHeader?`, `cards: List<RolleysButtonsCard>`, `sheet: RolleysButtonsSheet?`, `inline: Boolean`

### RolleysMessageCapInfo

`totalQuota: Long?`, `usedQuota: Long?`, `cycleStartTimestamp: String?`, `cycleEndTimestamp: String?`, `serverSentTimestamp: String?`, `oteStatus: String?`, `mvStatus: String?`, `cappingStatus: String?`

### RolleysMessageLogCounts

`revisions: ULong`, `deletedMessages: ULong`

### RolleysMessageLogPolicy

`logDeletes: Boolean`, `logEdits: Boolean`, `logDeleteForMe: Boolean`, `logStatusDeletes: Boolean`, `ignoreSelf: Boolean`, `ignoredJids: List<String>`

### RolleysMessageMeta

`messageId: String`, `forwarded: Boolean`, `forwardingScore: UInt`, `forwardedFromChannel: RolleysForwardedChannel?`, `forwardedFromBot: String?`, `expiration: UInt`, `spoiler: Boolean`, `adReply: RolleysAdReply?`, `question: Boolean`, `memberLabel: String?`, `memberShowAdminBadge: Boolean`, `groupMentions: List<RolleysGroupMention>`, `mentions: List<String>`, `quotedParticipant: String?`, `quotedRemoteJid: String?`, `quotedKind: String?`, `mentionsMe: Boolean`, `repliesToMe: Boolean`, `isGroupStatus: Boolean`, `statusMentionGroup: Boolean?`, `statusAttributions: List<RolleysStatusAttribution>`, `featureEligibilities: RolleysFeatureEligibilities?`, `forwardOrigin: String?`, `instagramThreadLinkUrl: String?`, `pairedMediaType: String?`, `partiallySelectedText: String?`, `questionReplyQuote: RolleysQuestionReplyQuote?`, `quotedType: String?`, `statusAttributionType: String?`, `statusAudienceMetadata: RolleysStatusAudienceMetadata?`, `statusSourceType: String?`, `utm: RolleysUtmInfo?`

### RolleysMessageReaction

`chatJid: String`, `messageId: String`, `targetFromMe: Boolean`, `targetParticipant: String?`, `sender: String`, `senderFromMe: Boolean`, `text: String`, `removed: Boolean`, `senderTimestampMs: Long?`

### RolleysMessageRevision

`revision: UInt`, `summary: String`, `replacedAt: ULong`

### RolleysMessagesPage

`items: List<RolleysEnrichedMessage>`, `hasMore: Boolean`

### RolleysNewsletter

`jid: String`, `name: String`, `description: String?`, `inviteCode: String?`, `pictureUrl: String?`, `subscribersCount: ULong`, `role: String?`, `muted: Boolean`, `verified: Boolean`

### RolleysNewsletterMessage

`serverId: ULong`, `viewsCount: ULong?`, `timestamp: ULong`, `summary: String`, `hasMedia: Boolean`

### RolleysNewsletterUpdate

`name: String?`, `description: String?`, `picture: String?`

### RolleysOnWhatsAppResult

`jid: String`, `exists: Boolean`, `phoneNumber: String`

### RolleysOrder

`orderId: String`, `chatJid: String`, `sellerJid: String`, `itemCount: Int`, `status: String`, `surface: String?`, `orderTitle: String?`, `message: String?`, `totalAmount1000: Long`, `totalCurrencyCode: String`, `token: String?`, `createdAt: ULong`

### RolleysOrderDetails

`total: Long`, `currency: String`, `products: List<RolleysOrderProduct>`

### RolleysOrderProduct

`id: String`, `name: String`, `imageUrl: String`, `price: Long`, `currency: String`, `quantity: Long`

### RolleysParticipantUpdateResult

`jid: String`, `status: String`

### RolleysPoll

`id: String`, `chatJid: String`, `senderJid: String`, `question: String`, `options: List<String>`, `selectableCount: UInt`, `createdAt: ULong`

### RolleysPollTally

`pollId: String`, `question: String`, `totalVoters: UInt`, `optionVotes: Map<String, UInt>`

### RolleysPreKeyEntry

`id: UInt`, `publicKey: ByteArray`, `privateKey: ByteArray`

### RolleysPrimaryBackupInput

`phoneNumber: String`, `meLid: String?`, `meName: String?`, `noisePriv: ByteArray`, `noisePub: ByteArray`, `identityPriv: ByteArray`, `identityPub: ByteArray`, `registrationId: UInt`, `signedPrekeyId: UInt`, `signedPrekeyPub: ByteArray`, `signedPrekeyPriv: ByteArray`, `signedPrekeySig: ByteArray`, `nextPreKeyId: UInt`, `prekeys: List<RolleysPreKeyEntry>`, `sessions: List<RolleysRawKeyEntry>`, `senderKeys: List<RolleysRawKeyEntry>`, `loginCounter: Int`

### RolleysPrivacySettings

`readreceipts: String?`, `profile: String?`, `status: String?`, `online: String?`, `last: String?`, `groupadd: String?`, `calladd: String?`, `raw: Map<String, String>`, `disallowedLists: Map<String, List<String>>`, `listHashes: Map<String, String>`

### RolleysProfileStatus

`status: String`, `setAt: ULong?`

### RolleysQuestionReplyQuote

`serverQuestionId: Int?`, `questionText: String?`, `responseText: String?`

### RolleysRawKeyEntry

`id: String`, `data: ByteArray`

### RolleysRawMessageRevision

`msgId: String`, `revision: UInt`, `changeKind: String`, `messageType: String`, `status: String`, `summary: String`, `rawJson: String`, `createdAt: ULong`

### RolleysReadKey

`remoteJid: String`, `id: String`, `participant: String?`, `fromMe: Boolean`

### RolleysReceipt

`jid: String`, `status: String`, `deliveredAt: ULong`, `readAt: ULong`, `playedAt: ULong`

### RolleysResolvedUsername

`username: String`, `jid: String`, `phoneJid: String?`, `verifiedName: String?`

### RolleysStatusAttribution

`kind: String`, `source: String?`, `title: String?`, `author: String?`, `authorJid: String?`, `actionUrl: String?`

### RolleysStatusAudienceMetadata

`audienceType: String?`, `listName: String?`, `listEmoji: String?`, `orgId: String?`

### RolleysStatusPrivacy

`mode: String`, `modes: List<String>`, `userJids: List<String>`, `shareToFb: Boolean?`, `shareToIg: Boolean?`, `customLists: List<RolleysStatusPrivacyCustomList>`

### RolleysStatusPrivacyCustomList

`listId: String`, `name: String`, `emoji: String?`, `isSelected: Boolean`, `userJids: List<String>`

### RolleysStatusViewer

`viewerJid: String`, `timestamp: ULong`

### RolleysStoredCall

`callId: String`, `chatJid: String`, `callerJid: String`, `isGroup: Boolean`, `groupJid: String?`, `isVideo: Boolean`, `status: String`, `timestamp: ULong`, `duration: UInt?`

### RolleysStoredChatTheme

`chatJid: String`, `themeJson: String`

### RolleysStoredStory

`msgId: String`, `authorJid: String`, `authorName: String?`, `timestamp: ULong`, `messageType: String`, `content: String?`, `caption: String?`, `hasMedia: Boolean`, `viewed: Boolean`, `backgroundArgb: UInt?`, `textArgb: UInt?`, `font: Int?`, `mimetype: String?`, `seconds: UInt?`, `isPtt: Boolean`, `width: UInt?`, `height: UInt?`, `groupJid: String?`, `questionPrompt: String?`

### RolleysSuggestedGroup

`jid: String`, `creatorJid: String`, `subject: String`, `description: String?`, `creation: ULong`, `participantCount: ULong`

### RolleysSuggestedGroupInput

`groupJid: String`, `creatorJid: String`

### RolleysTelemetrySnapshot

`messagesIn: ULong`, `messagesOut: ULong`, `lastPingLatencyMs: ULong`, `signalCacheHitRatePct: Double`, `reconnectCount: ULong`

### RolleysTosNotice

`id: String`, `stage: String?`, `state: String?`

### RolleysUrlPreview

`matchedText: String`, `canonicalUrl: String`, `title: String?`, `description: String?`, `jpegThumbnail: ByteArray?`

### RolleysUserStatus

`jid: String`, `status: String`, `timestamp: ULong`

### RolleysUtmInfo

`source: String?`, `campaign: String?`

## In-app HTTP and storage reference

The full guide and native/host catalog are available offline from the Info icon in both Plugins and the editor.

### Quick Start: Everything a Plugin Can Do

A Rolleys plugin is **one JSON file** — no JavaScript runtime, shell, or build step.

Every plugin can hook into up to three message lifecycle stages:
1. **Listen on incoming (`rules.autoResponder` / `rules.onIncoming`)**: match commands, text, media, reactions, button/list/Flow taps, or step state.
2. **Act (`actions`)**: reply, send interactive buttons/carousels/lists, query online databases (`Supabase`, `Turso`, `Neon`, `D1`, `Firebase`, `Upstash`), call web/AI APIs, read/write storage, or call any native WhatsApp method.
3. **Transform & observe outgoing (`rules.onBeforeSend`, top-level outgoing rules, `rules.onAfterSend`)**: filter, rewrite, cancel, watermark, attach interactive buttons/previews/fake quotes, and run post-send actions.

### Minimal working plugin

Save this in **Plugins → New**, switch it on, and send `.ping` or `.menu` (you can test directly in **Note to Self**!):

| Section | What you learn |
|---|---|
| **Plugin Files, Lifecycle & Hooks** | `autoResponder`, `onIncoming`/`onMessage`, `onBeforeSend`, `onAfterSend`, filters & scopes |
| **Multi-Step Interactive Button Flows** | Sending buttons/lists/carousels & continuing when someone clicks |
| **Outgoing Message Rules & Send Hooks** | `onBeforeSend`, outgoing transforms, and `onAfterSend` hooks |
| **Online Databases** | Connecting `Supabase`, `Turso`, `Neon`, `D1`, `Firebase`, `Upstash`, or REST SQL |
| **Web APIs, curl & AI Streaming** | `httpRequest`, `curl`, SSE `stream`, `extract` & `parse` |
| **Control Flow, Memory & Placeholders** | `when`, `each`, `remember`/`recall`, `{placeholders|filters}`, `math:...` |

**Safety defaults**: Secrets (`{secret.NAME}`) live in the encrypted **Secrets** vault and only expand inside HTTP/DB calls (logs show `•••`). Offline messages older than 120s are skipped on reconnect.

```json
{
  "id": "quick_start_menu",
  "name": "Quick Start Bot",
  "version": "1.0.0",
  "author": "You",
  "enabled": false,
  "rules": {
    "autoResponder": {
      "commands": {
        ".ping": "Pong, {sender}! Time is {time}.",
        ".menu": {
          "reply": "Hi {sender}, pick an action:",
          "nextStep": "main_menu",
          "buttons": [
            {
              "type": "quick_reply",
              "id": "btn_info",
              "text": "About"
            },
            {
              "type": "url",
              "text": "GitHub",
              "url": "https://github.com"
            }
          ]
        },
        "btn_info": {
          "reply": "Running inside Rolleys!",
          "clearStep": true
        }
      }
    }
  }
}
```

### Plugin Files, Lifecycle & Hooks

Top-level JSON fields:
- Required: `id` (`A-Za-z0-9_-`, 1..128) and `rules`.
- Optional: `name`, `description`, `version`, `author`, `enabled` (`false` default), `type` (`"JSON"` | `"PRESET_JSON"`), `secrets` (`["API_KEY"]`), `databases` (`{"default": {...}}`), and `setup` (declarative Setup wizard fields).

Every enabled plugin (evaluated in displayed name order) can participate in three lifecycle phases inside `rules`:
1. **Incoming (`rules.drop`, `rules.autoResponder`, `rules.onIncoming` / `rules.onMessage`)**
2. **Outgoing pre-send (`rules.onBeforeSend` / `rules.onOutgoing`, plus top-level outgoing transforms)**
3. **Outgoing post-send (`rules.onAfterSend`)**

### 1. Incoming Matching & `rules.autoResponder`
On each incoming message (after paused/chat-type/stale `>120s`/self-echo checks and Plugin Access Mode):
- **`rules.drop` / `rules.block`** (`true`): drops/suppresses the incoming message for all remaining plugins.
- **`rules.autoResponder`** (`enabled`: `true` default; accepts `quote`/`quoted`, `drop`/`block`, and scope filters):
  1. **`autoResponder.rules`**: array of `{ "keyword": "...", "exact": false, "reply": "...", "drop": false }`. *(Skips `fromMe` unless Access Mode is `Owner Only`.)*
  2. **`autoResponder.commands`**: object mapping key → reply string, action object, or action array. Case-insensitive exact match against `text`, caption, `rawSummary`, **or clicked `buttonId`**.
  3. **`autoResponder.echoPrefix`**: string prefix echoed back after placeholder expansion.
  4. **`autoResponder.autoReply`**: `{ "enabled": false, "match": "...", "quote": false, "actions": ..., "reply": "...", "drop": false }` (+ optional scope overrides).
- If `autoResponder` did not handle the message, **`rules.onIncoming`** (alias **`rules.onMessage`** — accepts an array of hooks or a single hook object) is scanned top-to-bottom. A matching hook that passes input gates and cooldown runs its actions and stops further `onIncoming` hooks in that plugin (while other enabled plugins still run unless the message is dropped).

### 2. `onIncoming` / `onMessage` Hook Fields

| Category | Fields |
|---|---|
| **Lifecycle** | `enabled` (`true` default), `actions` / `action` / `reply` (string, object, or array), `quote` / `quoted` (bool), `drop` / `block` (bool) |
| **Text Triggers** | `command` (`cmd`), `aliases` (`alias`), `exact`, `contains`, `prefix` (remainder -> `{args}`), `regex` (`ignoreCase` default `true`; last group -> `{args}`), `always` / `all` |
| **Button & Flow** | `buttonId` / `buttonIds` (string, comma list, or array), `buttonIdPrefix`, `buttonIdRegex`, `buttonName` (`quick_reply` \| `single_select` \| `flow` \| `buttons_response` \| `list_response` \| `template_reply`), `buttonText`, `quotedId`, `step` / `steps`, `stepScope` (`chat_user` default \| `chat` \| `user`), `stateKey` / `stepKey` |
| **Message Kind** | `messageType` / `messageTypes` (`text`, `image`, `video`, `audio`, `voice`, `sticker`, `document`, `location`, `contact`, `reaction`, `button_reply`, `list_reply`, `poll`), `mediaType` / `mediaTypes`, `hasMedia`, `hasQuote` / `quotedOnly`, `quotedMediaType` / `quotedMediaTypes`, `quotedHasMedia`, `reactionEmoji` / `reaction`, `mentionsMe`, `hasMentions`, `isViewOnce`, `isSpoiler`, `isEdited` |
| **Who / Where (Scope)** | `scope` / `senderScope` (`self` \| `me` \| `owner` vs `other` \| `others` \| `public` vs `any` \| `all` \| `both`), `fromMe`, `allowSelf`, `all`, `ownerOnly` / `owner` / `isOwner`, `chatType` (`group` \| `dm`), `groupOnly` / `isGroup`, `dmOnly` / `privateOnly`, `chats` / `allowedChats` / `excludeChats`, `senders` / `allowedSenders` / `excludeSenders`, `adminOnly`, `botAdminRequired`, `ignoreBots`, `isBot` |
| **Input Gates & State** | `requireArgs` (`requiredInput`, `requireInput`), `minArgs` (int), `allowQuotedInput`, `requireQuoted` (`requireQuote`), `requireMedia`, `usage` (`onMissingInput`, `onMissing`), `cooldown` (per chat+sender seconds), `nextStep` / `setStep`, `clearStep`, `stepTtlSec` (`86400`), `stepScope`, `stateKey` |

*Scope inheritance & self-testing*: `autoResponder`, `autoReply`, and `onIncoming` hooks inherit `scope`, `fromMe`, `allowSelf`, `ownerOnly`, and `all` from `rules`. Commands, reactions, and explicit button triggers (`buttonId`, `buttonIds`, `buttonIdPrefix`, `buttonIdRegex`, `buttonName`, `buttonText`) work for `fromMe` / Note to Self testing unless restricted by `scope: "others"`, `fromMe: false`, or `allowSelf: false`.

### 3. `onBeforeSend` (`onOutgoing`) & `onAfterSend` Hooks
- **`rules.onBeforeSend` (alias `rules.onOutgoing`)**: object or array executed before sending any message. Supports `enabled`, `messageType`/`messageTypes`, `chats`, `isGroup`, `cancel`/`drop` + `reason`, `prefix`/`suffix`/`replace`/`textTransform`, `template`, `injectContextInfo`/`contextInfo`, `isForwarded`/`forceForwarded`, `forwardingScore`, and `mentions`/`tagall`/`mentionAll`.
- **`rules.onAfterSend`**: object or array executed after sending succeeds. Supports `enabled`, `messageType`/`messageTypes`, `chats`, `isGroup`, `quote`/`quoted`, and `actions`/`action`/`reply` with pre-seeded `{chat}`, `{id}` (`{messageId}`), `{text}`, `{timestamp}`, and `{type}` (`{messageType}`).

```json
{
  "id": "trigger_filter_example",
  "name": "Filtered Hooks Example",
  "version": "1.0.0",
  "author": "You",
  "enabled": false,
  "rules": {
    "onIncoming": [
      {
        "command": ".kick",
        "aliases": [
          ".remove"
        ],
        "groupOnly": true,
        "adminOnly": true,
        "botAdminRequired": true,
        "requireQuoted": true,
        "cooldown": 5,
        "usage": "Reply to someone with .kick",
        "actions": [
          {
            "kick": true
          }
        ]
      },
      {
        "messageType": "sticker",
        "command": ".toimg",
        "requireMedia": true,
        "actions": [
          {
            "toImage": true
          }
        ]
      }
    ],
    "onBeforeSend": [
      {
        "enabled": true,
        "messageTypes": [
          "text"
        ],
        "replace": [
          {
            "from": "btw",
            "to": "by the way",
            "ignoreCase": true
          }
        ]
      }
    ],
    "onAfterSend": [
      {
        "enabled": false,
        "messageTypes": [
          "text"
        ],
        "actions": [
          {
            "method": "storageWrite",
            "args": {
              "path": "last_sent.json",
              "encoding": "json",
              "content": {
                "id": "{id}",
                "chat": "{chat}",
                "type": "{type}",
                "timestamp": "{timestamp}"
              }
            }
          }
        ]
      }
    ]
  }
}
```

### Built-in Actions & Media Shorthands

Each item inside `actions: [...]` runs sequentially. Any action object may also carry `toJid` (`targetJid`), `quote` (`quoted`), `saveAs`, `onError`, and step transition fields (`nextStep`/`setStep`/`clearStep`/`stepTtlSec`/`stepScope`/`stateKey`), which apply once that action completes without skipping or erroring.

| Group | Action Shorthands |
|---|---|
| **Reply & Edit** | Plain `"text"` or `{"reply"\|"text": "...", "quote": true, "mentions": "auto"\|"all"\|[...], "tagall": true, "spoiler": true, "viewOnce": true}`, `{"react": "👍", "targetId": "quoted"\|"self"\|"{id}"}`, `{"edit": "{msg.id}", "text": "Updated", "messageId": "..."}`, `{"delete": true\|{"remoteJid": "...", "id": "...", "fromMe": false, "participant": "..."}}`, `{"delay": 500}` (0..10000 ms) |
| **Interactive & Flow** | `{"reply": "...", "buttons": [...]}`, `{"interactive": {...}}`, `{"carousel": {...}}`, `{"list": {...}}`, `{"setStep": "name"}`, `{"nextStep": "name"}`, `{"clearStep": true}` |
| **Media & View-Once** | `{"image": "src", "caption": "..."}`, `{"video": "src"}`, `{"audio": "src", "ptt": true}`, `{"document": "src"}`, `{"sticker": true, "packName": "...", "author": "...", "isPremium": false}`, `{"toImage": true}`, `{"saveViewOnce": true}` (`rvo`), `{"forward": true, "to": "..."}`, `{"replicate": true, "preserveQuote": true, "asForward": false}`, `{"media": {"url": "..."}, "as": "image"}` |
| **Download** | `{"download": true\|"quoted"\|"https://..."}` — sets `{downloadedPath}`, `{mediaPath}`, `{downloadedFileName}`, `{downloadedSize}`, `{downloadedMime}`, `{downloadedMediaType}` (or `{saveAs}` object) |
| **Raw Protocol & Ephemeral** | `{"relayMessage": {...}, "toJid": "...", "messageId": "...", "saveAs": "..."}`, `{"query": {...}, "saveAs": "..."}`, `{"disappearingMessagesInChat": 86400\|"on"\|"off", "toJid": "..."}` |
| **Groups** | `{"kick": true}`, `{"promote": true}`, `{"demote": true}`, `{"muteGroup": true}`, `{"openGroup": true}`, `{"setSubject": "..."}`, `{"setDescription": "..."}`, `{"leaveGroup": true}` |
| **Online DB & Web** | `{"db": {...}}` / `{"dbQuery": {...}}` / `dbGet` / `dbInsert` / `dbUpdate` / `dbUpsert` / `dbDelete` / `dbRpc`, `{"curl": "..."}`, `{"stream": {...}}`, `{"method": "name", "args": {...}}` |
| **Logic & Memory** | `when` (`is`/`isNot`/`contains`/`matches`/`gt`/`gte`/`lt`/`lte`/`notEmpty`/`empty`, `then`/`else`), `each` (`limit`, `prefetch`), `repeat` (`actions`, `last`, `delayMs`), `math` (`saveAs`, `reply`), `parse` (`extract`, `saveAs`), `remember`/`recall`/`forget`, `drop`/`block` |

### Multi-Step Interactive Button Flows

Build complete conversational flows where **Plugin A** sends interactive buttons, **User B** taps a button/list/carousel/Flow, and **Plugin A** reads what B clicked and moves cleanly to the next step.

### 1. Sending Interactive, List & Carousel Messages
- **Quick Action (`reply` + `buttons`)**: button types `quick_reply` (`reply`), `url` (`cta_url`), `call` (`cta_call`), `copy` (`cta_copy`), `list` (`single_select` with `sections`), `reminder`, `cancel_reminder`, `address`, `send_location`, `flow` (`galaxy_message`), or raw `name` + `params`.
- **Carousel (`carousel` or `interactive.cards`)**: swipeable cards with per-card `header`, `subtitle`, `body`, `footer`, and `buttons`.
- **List menu (`list`)**: `{"list": {"title": "Menu", "description": "...", "buttonText": "Open", "sections": [{"title": "Plans", "rows": [{"id": "pro", "title": "Pro", "description": "Full access"}]}]}}`.

### 2. Reading Button & Flow Taps
When B clicks any button or submits a Flow, Rolleys automatically extracts:
- `{buttonId}` / `{selectedRowId}` / `{button.id}` — clicked button or list row ID
- `{buttonText}` / `{buttonTitle}` / `{button.text}` — button/row display text
- `{buttonName}` (`quick_reply`, `single_select`, `flow`, `buttons_response`, `list_response`, `template_reply`)
- `{buttonParams}` / `{buttonParams.<field>}` / `{button.cardIndex}` / `{quotedId}` — full parsed `paramsJson` (including Flow form fields and tapped carousel card index)

### 3. Continuing with Step State (`nextStep`, `step`, `clearStep`)
- Set `"nextStep": "awaiting_confirm"` (or `"setStep"` action) when sending Step 1.
- Match the click or follow-up reply with `"step": "awaiting_confirm"` + `"buttonIds": ["btn_confirm", "btn_cancel"]` (default scope is per-chat+sender `chat_user`; set `"stepScope": "chat"` or custom `"stateKey"` as needed).
- Clear with `"clearStep": true` alongside your final `"reply"` (or standalone) when the flow finishes. *Tip: In **Note to Self**, tapping your own quick-reply/list buttons is unlocked so you can test flows locally without a second phone!*

```json
{
  "id": "interactive_order_flow",
  "name": "Interactive Multi-Step Flow",
  "version": "1.0.0",
  "author": "You",
  "enabled": false,
  "rules": {
    "onIncoming": [
      {
        "command": ".shop",
        "actions": [
          {
            "reply": "Step 1/2 — Pick an item:",
            "header": "Rolleys Store",
            "footer": "Tap any option to continue",
            "nextStep": "awaiting_item",
            "buttons": [
              {
                "type": "quick_reply",
                "id": "buy_starter",
                "text": "Starter ($5)"
              },
              {
                "type": "quick_reply",
                "id": "buy_pro",
                "text": "Pro ($15)"
              }
            ]
          }
        ]
      },
      {
        "step": "awaiting_item",
        "buttonIds": [
          "buy_starter",
          "buy_pro"
        ],
        "actions": [
          {
            "reply": "Step 2/2 — Confirm *{buttonText}* (`{buttonId}`)?",
            "nextStep": "awaiting_confirm",
            "buttons": [
              {
                "type": "quick_reply",
                "id": "confirm_yes",
                "text": "Confirm"
              },
              {
                "type": "quick_reply",
                "id": "confirm_no",
                "text": "Cancel"
              }
            ]
          }
        ]
      },
      {
        "step": "awaiting_confirm",
        "buttonId": "confirm_yes",
        "clearStep": true,
        "actions": [
          {
            "reply": "✅ Order confirmed for {sender}!"
          }
        ]
      },
      {
        "step": "awaiting_confirm",
        "buttonId": "confirm_no",
        "clearStep": true,
        "actions": [
          {
            "reply": "Order cancelled."
          }
        ]
      }
    ]
  }
}
```

### Local SQLite & Online Databases (Supabase, Turso, Neon, D1, Firebase, Upstash)

Every plugin can store structured records with full **CRUD** (`dbQuery`, `dbGet`, `dbInsert`, `dbUpdate`, `dbUpsert`, `dbDelete`, or `{"db": ...}` shorthands) either **locally on-device with built-in SQLite (zero setup!)** or **online over HTTPS** using **Secrets Vault** (`{secret.NAME}`) and **Host Policy**.

### 1. Zero-Setup Local On-Device SQLite (`provider: "sqlite"` / default)
Omit `url`/`databases` (or set `"provider": "sqlite"` / `"local"`) to automatically store data in a private per-plugin SQLite database (`plugin.sqlite`, or custom `"database": "name"`) inside plugin storage:
- **Auto-created tables & columns (`autoCreate: true` default)**: `dbInsert` and `dbUpsert` automatically create the table (`_id INTEGER PRIMARY KEY AUTOINCREMENT` + inferred `INTEGER`/`REAL`/`TEXT` columns) and add new columns on the fly.
- **Rich `where` filters**: exact (`{"chat": "{chat}"}`), `null`, operators (`eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `like`, `ilike`, `contains`, `startsWith`, `endsWith`, `in`, `notIn`, `isNull` — e.g. `{"score": {"gte": 10}}`), or prefixed strings (`"gt.10"`, `"ilike.%foo%"`).
- **Pagination & sorting**: `select` (`"id, title"` or `["id", "title"]`), `order` (`"created_at.desc"` or `"-id"`), `limit`, `offset`.
- **Atomic counters & safety**: `dbUpdate` supports `increment` (`{"points": 1}`) alongside `data`, and both `dbUpdate` and `dbDelete` require a non-empty `where` (or explicit `"allowAll": true`).
- **Full SQL & batches**: `dbQuery` supports parameterized `sql` + `params` (`?`) and transactional `statements: [...]`.

### 2. Online Connection Profiles (`databases` / `rules.databases`)
For cloud DBs, give your connection a name (usually `"default"`) and set `provider` plus credentials with `{secret.*}`.

| `provider` | Required config fields | Best for |
|---|---|---|
| `sqlite` / `local` | None (`database` optional; default when `url` omitted) | Zero-setup on-device SQLite CRUD & SQL |
| `supabase` | `url`, `apiKey` (or `anonKey`/`serviceKey`), optional `schema` | PostgREST tables (`get`/`query`/`insert`/`upsert`/`update`/`delete`/`rpc`) |
| `turso` | `url` (`https://...` or `libsql://...`), `token` | Parameterized SQLite/libSQL (`sql`, `params`, `statements`) |
| `neon` | `url` (`https://<ep>.neon.tech/sql`), `connectionString` or `token` | Serverless Postgres SQL (`sql`, `params`) |
| `d1` | `accountId` + `databaseId` (or `url`), `apiToken` | Cloudflare D1 SQLite SQL (`sql`, `params`) |
| `firebase_rtdb` | `url`, optional `auth` | Realtime DB JSON paths (`path`, `orderBy`, `equalTo`) |
| `firestore` | `projectId`, `apiKey` or `token`, `collection` / `documentId` | Cloud Firestore documents (auto-converts typed Firestore fields!) |
| `upstash` | `url`, `token` | Serverless Redis (`command` array or `key`/`value`/`ttlSec`) |
| `http_sql` / `rest` | `url`, optional `token`, `headers`, `rowsPath` | Custom REST or SQL-over-HTTP gateways |

### 3. Normalized Result Shape (`saveAs` default `db`)
Every local or online provider returns the **same normalized object**:
- `{db.ok}` (`true`/`false`), `{db.status}`, `{db.provider}`, `{db.operation}`, `{db.count}`, `{db.affectedRows}`, `{db.lastInsertRowid}`, `{db.error}`
- `{db.rows}` (JSON array of row objects — ready for `each`!) and `{db.first}` (`db.rows[0]`, e.g. `{db.first.balance}`)

```json
{
  "id": "turso_notes_bot",
  "name": "Turso Notes DB Bot",
  "version": "1.0.0",
  "author": "You",
  "enabled": false,
  "secrets": [
    "TURSO_TOKEN"
  ],
  "databases": {
    "default": {
      "provider": "turso",
      "url": "https://your-db-org.turso.io",
      "token": "{secret.TURSO_TOKEN}"
    }
  },
  "rules": {
    "onIncoming": [
      {
        "command": ".savenote",
        "requireArgs": true,
        "actions": [
          {
            "method": "dbQuery",
            "args": {
              "connection": "default",
              "sql": "INSERT INTO notes (jid, note) VALUES (?, ?)",
              "params": [
                "{senderJid}",
                "{args}"
              ]
            },
            "saveAs": "res",
            "onError": "❌ DB error: {error}"
          },
          {
            "reply": "💾 Saved note (affected: {res.affectedRows})."
          }
        ]
      },
      {
        "command": ".mynotes",
        "actions": [
          {
            "method": "dbQuery",
            "args": {
              "connection": "default",
              "sql": "SELECT note FROM notes WHERE jid = ? ORDER BY id DESC LIMIT 5",
              "params": [
                "{senderJid}"
              ]
            },
            "saveAs": "notes"
          },
          {
            "when": "{notes.count}",
            "gt": "0",
            "then": [
              {
                "reply": "Latest note: {notes.first.note}"
              }
            ],
            "else": [
              {
                "reply": "No notes yet. Use .savenote <text>."
              }
            ]
          }
        ]
      }
    ]
  }
}
```

### Web APIs, curl & AI Streaming (httpRequest, httpStream)

`httpRequest` and `httpStream` make HTTPS calls with timeouts (`timeoutMs`), retries (`retry`), `HostPolicy`, and `{secret.NAME}` expansion.

### Common `httpRequest` arguments
- `url`, `method` (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), `query`, `headers`, `auth` (`{"bearer": "{secret.KEY}"}` or `{"basic": [u, p]}`)
- Choose at most one body: `json` (auto JSON), `body` (text/JSON), `form` (`x-www-form-urlencoded`), `bodyBase64`, or `multipart` (`[{name, value|file|base64}]`)
- `responseType`: `auto` | `json` | `text` | `base64`; `saveTo`: filename in plugin media folder; `failOnHttpError`: `true`/`false`
- **Paste `curl`**: use `{"curl": "curl -X POST https://...", "saveAs": "r"}` — parsed into `httpRequest`, never run in a shell.

### Extracting fields (`extract` & `parse`)
Add `"extract": {"answer": ["choices[0].message.content", "text"]}` on HTTP/DB calls (or use `{"parse": "{r.body}", "extract": {...}, "saveAs": "p"}`) to read `{r.extracted.answer}` cleanly across API formats.

### Live AI Streaming (`httpStream` / `stream`)
Use `{"stream": {...}, "reply": true, "live": true, "quote": true, "saveAs": "ai"}` to send one message and edit it live as SSE (`format: "sse"`), `ndjson`, or `lines` tokens arrive. Configure `events` (`text`, `done`, `save`) to capture fields like `{ai.meta.session}`.

```json
{
  "id": "curl_api_example",
  "name": "Curl API Example",
  "version": "1.0.0",
  "author": "You",
  "enabled": false,
  "secrets": [
    "OPENAI_API_KEY"
  ],
  "rules": {
    "onIncoming": [
      {
        "command": ".ai",
        "requireArgs": true,
        "actions": [
          {
            "curl": "curl -s https://api.openai.com/v1/chat/completions -H 'Authorization: Bearer {secret.OPENAI_API_KEY}' -H 'Content-Type: application/json' -d '{\"model\":\"gpt-4o-mini\",\"messages\":[{\"role\":\"user\",\"content\":\"{args|json}\"}]}'",
            "saveAs": "r",
            "onError": "❌ Request failed: {error}"
          },
          {
            "reply": "{r.json.choices[0].message.content}"
          }
        ]
      }
    ]
  }
}
```

### Control Flow, Memory & Placeholders

### Branching, Loops & Session Memory
- **`when`**: `{"when": "{db.count}", "is"|"isNot"|"contains"|"matches"|"gt"|"gte"|"lt"|"lte"|"notEmpty"|"empty": "0", "then": [...], "else": [...]}`.
- **`each`**: `{"each": "db.rows", "limit": 10, "actions": [...]}` exposes `{item}`, `{index}`, `{number}`, `{isFirst}`, `{isLast}` (up to 100 items, prefetches remote URLs when used).
- **`repeat`**: `{"repeat": 3, "actions": [...]}` loops N times.
- **`remember` / `recall` / `forget`**: lightweight persistent KV per plugin with optional `ttlSec` (`{"remember": "ai_{chat}", "value": "{sid}", "ttlSec": 86400}`).

### Placeholders & Filters (`{name}` or `{{name}}`)
- **Chat & Sender**: `{chat}`, `{chatNumber}`, `{isGroup}`, `{sender}`, `{senderJid}`, `{senderNumber}`, `{isAdmin}`, `{isBotAdmin}`, `{myJid}`, `{myNumber}`
- **Message & Quote**: `{messageId}`, `{text}`, `{rawSummary}`, `{messageType}`, `{mediaType}`, `{hasMedia}`, `{fileName}`, `{durationSecs}`, `{quotedId}`, `{quotedSender}`, `{quotedText}`, `{reactionEmoji}`, `{mentions}`, `{mentionsMe}`
- **Buttons & Flow**: `{buttonId}`, `{buttonText}`, `{buttonName}`, `{buttonParams}`, `{buttonParams.<key>}`, `{button.id}`, `{button.cardIndex}`, `{selectedIndex}`, `{cardIndex}`
- **Command Args & Time**: `{args}`, `{arg1}`/`{1}`, `{part1}` (pipe `|` split), `{time}`, `{date}`, `{timestamp}`, `{random_1_100}`
- **Filters**: `{args|url}`, `{args|json}`, `{text|upper}`, `{text|lower}`, `{text|trim}`, `{text|base64}`, `{items|join}`, `{items|lines}`, `{items|first}`, `{items|last}`, `{items|count}`, `{val|round}`
- **Math**: `{math: 1 + 2 * 3}` and `{math: {val} * 1.1|round}`
- **Typed Refs**: use `{"$ref": "var.path"}` when an API argument needs a real number/boolean/object/array instead of a string; use `{"$template": "..."}` for formatted multi-var strings.

### Persistent Storage & Uploaded Media

Each plugin has its own private sandboxed storage directory (64 MiB default quota, max 1000 files). Absolute paths and `..` traversal are blocked.

- **`storageRead`**: `path`, `encoding` (`utf8` | `json` | `base64`), optional `default`.
- **`storageWrite`**: `path`, `content` (text, JSON object, or base64), `encoding`, `overwrite`.
- **`storageAppend`**, **`storageList`**, **`storageStat`**, **`storageMkdir`**, **`storageDelete`**, **`prepareBuilderVideo`**.

### Reusable Media & OpenGraph Banners
Upload once with `messageBuilderToolkit` (`operation: "uploadMedia"`) and save metadata to `preview.json`, then reference it from `rules.openGraph.mediaRef: "preview.json"` or `{upload.NAME}` without re-uploading bytes every message.

```json
{
  "id": "upload_media",
  "name": "Upload Media",
  "version": "1.0.0",
  "author": "You",
  "enabled": false,
  "rules": {
    "onIncoming": [
      {
        "command": ".uploadphoto",
        "requireQuoted": true,
        "actions": [
          {
            "method": "messageBuilderToolkit",
            "args": {
              "operation": "uploadMedia",
              "argsJson": {
                "media": {
                  "bytes": "{photoBase64}"
                },
                "mediaType": "image",
                "mode": "both",
                "uploadThumbnail": true
              }
            },
            "saveAs": "uploaded"
          },
          {
            "method": "storageWrite",
            "args": {
              "path": "preview.json",
              "encoding": "json",
              "content": "{uploaded}"
            }
          },
          {
            "reply": "Uploaded: {uploaded.publicUrl}"
          }
        ]
      }
    ]
  }
}
```

### Games, RPG State, RNG & Turn-Locked Interactive Menus

Build Node.js-style WhatsApp RPGs, arcades, shops, and turn-based games directly in JSON:

- **Interactive menus & media**: `buttons` accept `single_select`/`list` (with `sections`), `quick_reply`, `cta_url`, `cta_call`, `cta_copy`, `flow`/`galaxy_message`, `cta_reminder`, `address_message`, and `send_location`. Attach `image`/`video`/`media` on interactive actions, or set `lockSender: true` + `boardKey` + `deletePrevious: true` so menus stay locked to the player who opened them and replace old boards.
- **Turn & cooldown gates**: `onIncoming` hooks support `onlyButtonOwner: true` + `lockMessage`, and `cooldown` + `cooldownScope` (`chat_user`|`user`|`chat`|`global`) + `cooldownReply` (`{cooldownRemaining}`). Inside `actions`, `{"cooldown": 30, "key": "hunt_{sender}", "scope": "user", "reply": "Wait {remaining}s"}` stops the sequence when on cooldown.
- **RNG, dice & loot**: inline `{rand:1:100}`, `{roll:2d6+3}`, `{pick:rock|paper|scissors}`, or `{"random": {"dice":"2d6+3"} | {"loot":[{"item":"...","weight":50}]} | {"pick":[...]} | {"shuffle":[...]} | {"min":1,"max":10}, "saveAs": "roll"}`.
- **Persistent RPG/Game state**: `{"state": "rpg_{sender}", "defaults": {...}, "set": {...}, "inc": {...}, "clamp": {"hp":[0,100]}, "addItem": {"name":"Potion","qty":1}, "removeItem": {"name":"Potion","qty":1}, "saveAs": "player"}` persists JSON stats/inventory and exposes `{player.*}` and `{itemRemoved}`.

### Outgoing Message Rules & Send Hooks

Every outgoing message passes through enabled plugins in displayed name order (gated by each plugin's Access Control target check): first **`onBeforeSend`** hooks, then top-level **`rules`** transforms, and after delivery **`onAfterSend`** hooks.

### 1. Pre-send hooks (`rules.onBeforeSend` / `rules.onOutgoing`)
Accepts a single object or array of hooks:
- **Filters**: `enabled` (`true` default), `messageType`/`messageTypes`, `chats` (`chat`, `chatJids`, `allowedChats`), `isGroup`.
- **Abort send**: `cancel` / `drop` (`true`), `reason` (shown as cancellation reason).
- **Mutations**: `prefix`, `suffix`, `replace` (array of `{from, to, regex, ignoreCase}`, single `{from, to}`, or key-value map), nested `textTransform` (`{prefix, suffix, replace}`), `template` (string replacing `{text}`, `{text|format, placeholders}`, or `true`), `injectContextInfo`/`contextInfo` (`isForwarded`, `forwardingScore`, `fields`), `isForwarded`/`forceForwarded`, `forwardingScore`, and `mentions` (`[...]` | comma list | `"all"`) / `tagall` / `mentionAll`.

### 2. Top-level outgoing transforms (`rules.*`)
1. `messageTypes` / `messageType`: gate top-level transforms by type (`text`, `image`, `video`, `voice`, `audio`, `document`, `sticker`, `location`, `contact`, `poll`, `edit`, `status_text`, `status_media`).
2. `textTransform` (`enabled` `true`, `prefix`, `suffix`, `replace`, `case`: `uppercase`|`lowercase`|`reverse`, `applyToCaptions`), `shortcodes`, `template.placeholders` (`true` default).
3. `viewOnce` (bool), `spoiler` (bool), `forceForwarded` (bool), `forwardingScore` (non-negative int).
4. `fakeQuote` (`enabled`, `text`, `sender`, `remoteJid`, `id`, `message`, `quotedType`, plus `forwardedNewsletterMessageInfo` / `newsletterJid`, `newsletterName`, `profileName`, `accessibilityText`, `serverMessageId`, `contentType`, `forwardOrigin`, `forwardingScore`).
5. `externalAdReply` (`enabled`, `title`, `body`, `thumbnailUrl`, `sourceUrl`, `mediaUrl`, `mediaType`, `renderLargerThumbnail`, `showAdAttribution`, `containsAutoReply`, `hiddenLinkPreview`, `thumbnailBase64`, `cacheSeconds`).
6. `openGraph` (`enabled`, `url`, `title`, `description`, `thumbnailUrl`, `thumbnailBase64`, `mediaRef`, `uploadMmsThumbnail`, `uploadFavicon`, `faviconUrl`, `faviconMmsMetadata`, `previewType`, `inviteLinkGroupTypeV2`, `appendUrlInText`, `cacheSeconds`, `fallbackToExternalAdReply`).
7. `interactiveButtons` (`enabled`, `header`/`title`, `subtitle`, `footer`, `buttons`, `cards`, `messageParams`/`messageParamsJson`), `messageParams` (`enabled`, `params`, `fallbackButton`), `contextInfo` (`enabled`, `chatType`, `fields`), `mentionAll` (`enabled`, `cacheTtlMinutes`: `1`|`5`|`10`|`30`), `afterReadDuration`, and `disappearingMode` (`enabled`, `afterReadDuration`, `expiration`, `initiator`, `trigger`).

### 3. Post-send hooks (`rules.onAfterSend`)
Accepts an object or array running after any message sends. Filters: `enabled`, `messageType`/`messageTypes`, `chats`, `isGroup`. Runs `actions` / `action` / `reply` (with `quote`/`quoted`) with `{chat}`, `{id}` (`{messageId}`), `{text}`, `{timestamp}`, and `{type}` (`{messageType}`) available.

*Note: The plugin editor's **Play** button previews outgoing transforms without sending messages.*

### Native WhatsApp Methods, Types & Multi-Account

Plugins can call any exported Rust method via `{"method": "methodName", "args": {...}, "saveAs": "res"}` (both camelCase and snake_case work).

- **Non-nullable args** are always required; nullable args ending in `?` can be omitted or `null`.
- **`ByteArray`**: pass standard base64 or a byte array `0..255`.
- **`ULong` / large `Long`**: pass decimal strings to avoid JSON integer precision loss.
- **`sendMessageJson` & `$builder`**: send combined contexts (`text`, `interactive` with `cards`/buttons, `list`, `buttons`, `image`/`video`/`sticker`, `quoted`, `externalAdReply`, `afterReadDuration`, `disappearingMode`) or invoke custom message builders via `buildCustomMessage` / `sendCustomMethod`.
- **Multi-account**: Account-management methods (`pairAccount`, `switchAccount`, etc.) require **Plugin settings → Allow account management** plus owner access mode.

### Plugin Settings, Security & Troubleshooting

- **Secrets Vault (`{secret.NAME}`)**: Never hardcode API keys or DB tokens in JSON. Declare `"secrets": ["MY_KEY"]` and enter the value in **Plugin Settings → Secrets**.
- **Network Host Policy**: Configure **Allowed hosts**, **Blocked hosts**, and **Block private/local IPs** in Plugin Settings. Both `httpRequest`/`httpStream` and all `db*` database calls enforce the same policy.
- **Rate & Resource Caps**: `cooldown` per rule, `actions per rule`, `actions per minute`, `max response MB`, `storage quota MB`, and `memory entries` prevent runaway loops.
- **Debugging**: Open **Plugins → Console** to inspect step-by-step execution path, timings, HTTP/DB errors, and skipped conditions in real time.

### Plugin cookbook: complete examples

Every plugin below is a whole file: paste it in Plugins → New, or import it. Keys never go in the file: a plugin names an empty slot in
`"secrets"` and the value is typed once under Plugin settings → Secrets (it is sealed on the phone and filled in only when an HTTP call is made).

## 1. An AI that writes live and remembers the conversation

`.ai <text>` sends one message, edits it while the answer arrives, and keeps the session id of each chat for the next question. `.reset` forgets it.
The `done` event of this kind of API repeats the whole answer; it is used only when nothing came before, so nothing appears twice.

```json
{
  "id": "my_ai", "name": "My AI", "version": "1.0.0", "author": "me", "type": "JSON", "enabled": true,
  "secrets": ["AI_API_KEY"],
  "rules": { "onIncoming": [
    { "command": ".ai", "requireArgs": true, "usage": "Usage: .ai <question>", "cooldown": 5, "actions": [
      { "recall": "ai_{chat}", "default": "", "saveAs": "sid" },
      { "react": "⏳" },
      { "stream": {
          "url": "https://api.example.com/chat-stream", "method": "POST",
          "json": { "apikey": "{secret.AI_API_KEY}", "text": "{args}", "session": "{sid}" },
          "format": "sse",
          "events": { "chunk": { "text": "text" }, "done": { "save": { "session": "session" } } }
        },
        "reply": true, "live": true, "quote": true, "saveAs": "ai", "onError": "❌ No answer." },
      { "when": "{ai.meta.session}", "notEmpty": true,
        "then": [ { "remember": "ai_{chat}", "value": "{ai.meta.session}", "ttlSec": 86400 } ] }
    ] },
    { "command": ".reset", "actions": [ { "forget": "ai_{chat}" }, { "reply": "🔄 New conversation." } ] }
  ] }
}
```

## 2. One plugin, any API shape

APIs name the answer differently. `extract` takes the first path that has something, so the same plugin works when you change the URL.

```json
{
  "id": "any_api", "name": "Any API", "version": "1.0.0", "author": "me", "type": "JSON", "enabled": true,
  "rules": { "onIncoming": [
    { "command": ".ask", "requireArgs": true, "actions": [
      { "method": "httpRequest", "args": {
          "url": "https://api.example.com/answer", "query": { "q": "{args}" },
          "extract": {
            "answer": ["choices[0].message.content", "candidates[0].content.parts[*].text", "data.result", "text"],
            "source": { "path": "meta.source", "default": "unknown" }
          } }, "saveAs": "r" },
      { "reply": "{r.extracted.answer}\n\n_via {r.extracted.source}_" }
    ] }
  ] }
}
```

## 3. A downloader that sends every item

`when` checks the answer, `each` loops over the list (at most 20), `media` sends each file as the kind it is. The caption goes on the first item only.

```json
{
  "id": "downloader", "name": "Downloader", "version": "1.0.0", "author": "me", "type": "JSON", "enabled": true,
  "secrets": ["DL_API_KEY"],
  "rules": { "onIncoming": [
    { "command": ".dl", "requireArgs": true, "usage": "Usage: .dl <link>", "cooldown": 10, "actions": [
      { "react": "⏳" },
      { "curl": "curl 'https://api.example.com/v1/download?url={args|url}&apikey={secret.DL_API_KEY}'", "saveAs": "r" },
      { "when": "{r.json.status}", "is": "true",
        "then": [ { "each": "r.json.media", "limit": 10, "actions": [
          { "when": "{index}", "is": "0",
            "then": [ { "media": { "url": "{item}" }, "caption": "{r.json.title}", "onError": "❌ Item {number} failed." } ],
            "else": [ { "media": { "url": "{item}" } } ] } ] } ],
        "else": [ { "reply": "❌ The API could not read that link." } ] }
    ] }
  ] }
}
```

## 4. Read events the way an API names them

Some APIs send `event: content_block_delta` (Anthropic style), others send the whole text so far in each piece, others send reasoning on its own event.
Rules go by event name; anything you do not list keeps the default.

```json
"events": {
  "content_block_delta": { "text": "delta.text" },
  "snapshot": { "text": "text", "mode": "replace" },
  "reasoning": { "thinking": "text" },
  "message_delta": { "save": { "tokens": "usage.output_tokens" } },
  "ping": { "ignore": true }
}
```

After the stream, `{ai.text}` is the answer, `{ai.thinking}` the reasoning, `{ai.meta.tokens}` the saved value and `{ai.events.content_block_delta}` how many came.

## 5. Remember a choice per chat

```json
{ "command": ".lang", "requireArgs": true, "actions": [
    { "remember": "lang_{chat}", "value": "{args}" }, { "reply": "Language set to {args}." } ] },
{ "command": ".hello", "actions": [
    { "recall": "lang_{chat}", "default": "en", "saveAs": "lang" },
    { "when": "{lang}", "is": "id", "then": [ { "reply": "Halo!" } ], "else": [ { "reply": "Hello!" } ] } ] }
```


### Which action for which job

| I want to… | Use |
|---|---|
| Send interactive buttons, lists, or carousels and handle clicks | `reply` + `buttons` / `interactive` / `list` / `carousel` + `nextStep`/`step`/`buttonIds` |
| Read or write an online database (Supabase, Turso, Neon, D1, Firebase, Upstash) | `databases` profile + `dbQuery` / `dbGet` / `dbInsert` / `dbUpdate` / `dbUpsert` / `dbDelete` / `dbRpc` |
| Send a text, react, quote | `reply`, `react`, `quote` (see Action object and ordering) |
| Call an API once and use the answer | `httpRequest` (or a `curl` line) with `saveAs` |
| Paste a curl command from API docs | `curl` action: the line is read, never run; `{args|url}` is safe inside a URL |
| Show an AI answer while it is written | `stream` with `reply` and `live` |
| Get only the values I need from any JSON | `extract` on the call, or the `parse` action on JSON I already have |
| Do something only if… | `when` with `is`, `isNot`, `contains`, `matches`, `notEmpty`, `empty` |
| Do something for every item of a list | `each` (at most 20) |
| Send a file whatever it is | `media` (kind from the file; `as` overrides; `ptt` for a voice note) |
| Keep a value between messages | `remember`, `recall`, `forget` |
| Keep files or longer data | plugin storage (`storageWrite`, `storageRead`) |
| Use an API key | `"secrets": ["NAME"]` and `{secret.NAME}` in an HTTP call |

Placeholder filters change a value as it is put in: `{args|url}` for a URL, `{args|json}` inside a JSON string, `|base64`, `|upper`, `|lower`, `|trim`,
and for a list `|join`, `|lines`, `|first`, `|last`, `|count`. They run in the order written: `{r.json.media[*].url|first|url}`.

### Serializable message builders

# Serializable message builders

Rust and Android JSON plugins share descriptors. They are ordinary JSON values, not native handles.
`buildMessageFromBuilder(builderJson)` returns a JSON string ready for `sendMessageJson`;
`loadMessageBuilder(messageJson)` loads a rich document or an exact raw protobuf descriptor;
`updateMessageBuilder(builderJson, operationsJson)` returns a new descriptor atomically;
`editBuiltMessage(toJid, targetMessageId, messageJson, messageId?)` edits a previously sent rich response.
Keep the target message id in plugin `saveAs`; operations do not depend on a global last-message variable.

## Rich content

```json
{"kind":"richResponse","document":{"items":[
  {"id":"intro","block":{"type":"text","data":"Hello"}},
  {"block":{"type":"footerActions","data":[{"text":"Open","url":"https://example.com"}]}}
]}}
```

Block types are text, plainText, code, table, sources, reels, images, videos, products, posts,
metadata, tip, widgets, footerActions and suggestions. Block data uses the Rust record's snake_case
fields. Media is a URL string or byte array. Prepare base64/file/remote input with the toolkit;
rich media bytes are uploaded as public URL media, unlike encrypted chat-header uploads.

Each item accepts `id`, `layout` (Single/HScroll/ActionRow or an explicit layout name), `extra`
(section properties), `primitiveOptions` (recursive primitive patch), hyperlink/citation/latex
booleans, or exact `sections` and `submessages`. Primitive options include media status/update_text,
estimated-time fields, widget header/body, and future primitive properties. An array replacement
replaces the whole array. A single item id identifies one section; omit it for multi-section media.
Raw sections use wire names; raw submessages use the protobuf serde snake_case/oneof representation.

Document options: `dynamic` (default true), `responseId`, `botResponseId`, `inBotEnvelope` (true),
`includesUnifiedResponse` (true), `includesSubmessages` (true), `unsupportedTypeAlert` (true),
`footer`, `disclaimer`, `contextInfo`, `botMetadata`, `messageContextInfo`, `extraUnified`,
`extraRich`, and `extraPayload`. Set dynamic:false for stable response IDs. Context/protobuf patches
accept camelCase or snake_case. Supply forwarding/bot identity/transparency metadata explicitly;
no personal bot JID or signature is installed by default. To reproduce send-then-edit, chain
buildMessageFromBuilder, sendMessageJson and editBuiltMessage with the returned message id.

Operations are `add` with `item` and optional `replace`/`insertAt`, `delete` with `target`,
`assignId` with `index`/`id`, `refreshResponseId`, `refreshBotResponseId`, and `patch` with `value`.
Targets are an id or `[id, offset]`. Insert uses the reference's before/after semantics:
negative offsets insert at the resolved position; other targets insert after it.
Replacing retains the previous id unless a new one is supplied. Duplicate IDs, missing items,
invalid offsets and incompatible section/submessage counts are errors; a failed operation list
leaves the input descriptor unchanged. `messageBuilderToolkit(documentInfo, argsJson)` returns
document ids and items for inspection.

## Buttons and carousels

```json
{"kind":"interactive","interactive":{"body_text":"Choose","buttons":[
  {"name":"quick_reply","button_params_json":"{\"display_text\":\"Reply\",\"id\":\"reply\"}"}
]},"contextInfo":{"mentionedJid":["123@s.whatsapp.net"]}}
```

`interactive` and `carousel` use the existing InteractiveMessageBuilder record: body_text,
footer_text, header, buttons, carousel_cards, and params. Header fields: title, subtitle, media.
Cards: body_text, footer_text, header, buttons. `legacyButtons` uses `legacy` with text, footer,
header, and `[id, displayText]` button pairs. Existing Rust header media enums remain supported.
All native flow kinds and arbitrary parameters are supported through name/button_params_json:
quick_reply, cta_url (including in-app/webview), cta_call, cta_copy, reminder, cancel_reminder,
address_message, send_location, single_select and flow actions. Selection sections/rows remain
ordinary JSON and can be constructed incrementally with descriptor patches.

Message params preserve limited_time_offer, bottom_sheet and tap_target_configuration.
`clearButtons`, `addButton` (button), `addCard` (card), and `patch` operate on interactive descriptors.
`messageBuilderToolkit(interactiveCard, argsJson)` converts an interactive record to a card.
Optional root contextInfo, extraPayload and payloadPatch retain context and expose raw button/header
fields, including legacy thumbnail/location/viewOnce options. Exact loaded messages use kind:raw
with a message property; patch that protobuf to retain every known wire field and wrapper.

Header `source` accepts kind:image/video/document and bytes (base64/array), filePath or url, with
optional mimeType, fileName and seconds. Build prepares encrypted uploads before returning JSON.
For rich video, prepare metadata explicitly with mp4Duration/mp4Preview or prepareBuilderVideo;
the videos block accepts file_length, duration_secs, mime_type and thumbnail_base64.

## Embedded HTML screens

`document.embeddedScreens` contains screen objects with title/content. Rust supplies EmbeddedScreen,
TabbedSheet, SheetTab and HtmlContent. A tab has id, tab_header, sections and step_entries.
TabbedSheet serializes as FOAIDNixelButtonSheets and HtmlContent as GenAIaeacdsnwHtmlPrimitive:
these are wire identifiers, not user-facing branding. HTML payload, URL and trusted_sources are
caller data. Building never executes HTML or adds a WebView to the Android app.

## Toolkit

`messageBuilderToolkit(operation, argsJson)` returns a JSON-encoded value. Operations:

- extractInline: text, extract/hyperlink/citation/latex booleans; returns text and inline_entities.
- tokenizeCode: code, language; returns legacy and unified code metadata.
- tableMetadata: rows; returns normalized legacy and unified rows.
- newLayout: name, data, optional extra. escapedJson: value, with Unicode escaped.
- resizeImage: bytes, width, height, fit:cover/contain/fill; returns PNG base64.
- mp4Duration: bytes, silent (true); parses movie-header versions 0 and 1.
- mp4Preview: bytes, time in seconds, silent (true). Desktop: build with feature ffmpeg and install
  FFmpeg. Android: prepareBuilderVideo uses MediaMetadataRetriever on a relative plugin-storage path,
  optional timeMs/width/height; returns durationSecs, fileLength and thumbnailBase64.
- fetchBuffer/resolveMedia: url or media (URL, bytes, or filePath object), result:base64/buffer/url,
  resolveUrl, resize, width, height, fit, mediaType:image/video/document. Use the existing httpRequest
  action for custom headers, methods and authentication. Rust awaits media operations; JavaScript
  waitAllPromises has no separate native handle or operation.
- generateVerificationMetadata: explicit synthetic random bytes with the reference proof shape.
  This is test data and does not authenticate an identity. Real proof fields are caller supplied.

Build success confirms payload construction, not client rendering. Embedded screens and rich
messages must be checked on recipient versions before claiming display support. Node.js and C ABI
retain their existing APIs; new descriptor exports are exposed through UniFFI and the Android plugin.

## Verification

`scripts/generate-builder-fixtures.cjs <MessageBuilder.js> <ButtonSheets.js>` regenerates the
committed fixtures using client/media adapters. It never executes embedded HTML. Generic sample
content replaces branding, personal IDs, domains, games and synthetic certificates; wire identifiers
are retained. Rust tests compare every rich block against decoded reference sections and protobuf
fallbacks, and test embedded screens, edits, errors and message round trips.

## Interactive templates

`kind:interactiveTemplate` accepts the same `interactive` record and button/card operations as
`interactive`, plus optional `templateId` and the existing root `contextInfo`, `extraPayload`, and
`payloadPatch`. It emits `templateMessage.format.InteractiveMessageTemplate` directly, with fresh
message context metadata. It does not wrap the template in view-once.

```json
{"kind":"interactiveTemplate","templateId":"your-template-id","interactive":{
  "body_text":"Your offer","header":{"source":{"kind":"image","filePath":"/path/to/photo.jpg"}},
  "buttons":[{"name":"cta_url","button_params_json":"{\"display_text\":\"Open\",\"url\":\"https://example.com\"}"}],
  "params":{"bottom_sheet":{"title":"Details"},"tap_target_configuration":{"title":"Open"}}
}}
```

Use current media uploads and your own IDs/context. Diagnostic dumps containing `hex:… (N bytes)`
are not wire JSON. Do not copy another message's media keys, encrypted tokens, or device metadata.
Loaded templates remain `kind:raw` to retain every protobuf field.

## Reusable photo and video uploads

`messageBuilderToolkit("uploadMedia", argsJson)` accepts `media` as an HTTP(S) URL or an object
with `bytes` (base64/integer array), `filePath`, or `url`; `mediaType` is `image` (default), `photo`,
or `video`. `mode` is `public` (default), `encrypted`, or `both`. Only requested uploads run.

The result contains `mimeType`, `fileLength`, available `width`/`height`/`seconds`, plus:

- `publicUrl`: renderable WhatsApp-hosted original, for public/both mode.
- `media`: encrypted URL, direct path, media key, hashes, length, MIME type, JPEG thumbnail and
  available video metadata, for encrypted/both mode. This object uses protobuf snake_case names
  and integer arrays for bytes; retain the complete object when reusing encrypted media.
- `thumbnailBase64`: a real JPEG preview. Photos generate it; videos accept it as input. Android
  plugin uploads prepare video facts and a frame automatically through MediaMetadataRetriever.
- `thumbnailUrl`: uploaded JPEG, only with `uploadThumbnail:true` and an available thumbnail.

Encrypted media URLs require their keys and are not public thumbnail URLs. A video's public URL
is a video, not an image; use its JPEG fields for OpenGraph or `externalAdReply.thumbnail`.
URLs remain reusable while WhatsApp serves them; there is no permanence or background refresh.
Rust toolkit returns JSON text; the Android plugin upload action unwraps it into a `saveAs` object.

Android upload actions retain existing plugin storage/media access restrictions and an 8 MiB input
limit. Relative `filePath` means this plugin's storage; absolute paths must be in allowed plugin
folders. Existing `storageWrite` with `encoding:json` can save the full result for future use.
`prepareBuilderVideo` also accepts `format:jpeg`; its default remains PNG.


```json
{
  "id": "rich_response_example",
  "name": "Rich Response Example",
  "enabled": false,
  "rules": {
    "onIncoming": [
      {
        "exact": ".rich",
        "actions": [
          {
            "method": "buildMessageFromBuilder",
            "args": {
              "builderJson": "{\"kind\": \"richResponse\", \"document\": {\"items\": [{\"id\": \"intro\", \"block\": {\"type\": \"text\", \"data\": \"Hello\"}}]}}"
            },
            "saveAs": "built"
          },
          {
            "method": "sendMessageJson",
            "args": {
              "toJid": "{chat}",
              "messageJson": {
                "$ref": "built"
              }
            }
          }
        ]
      }
    ]
  }
}
```

### Plugin Markets, Shareable Text & Providers

Rolleys Plugin Market installs, updates, and shares declarative JSON plugins from GitHub repositories, GitHub Gists, Pastebin, dpaste, Hastebin, Rentry, paste.rs, Paste.ee, GitLab, Codeberg, Bitbucket, or any HTTPS raw text URL. The default seeded market repository is https://github.com/Towartz/Rolleys_Plugin, and users can add any other provider alongside it.

### Single Plugin Format
Every plugin requires unique id (A-Za-z0-9_-), name, version (used by the market to show Update when a newer string is published), author, enabled (recommended false when sharing), and rules.

### Market Formats
1. Zero-Config Folder Auto-Discovery (Recommended): drop *.json plugin files directly into repo root, plugins/, or nested subfolders like plugins/tools/ — no manual manifest edits needed.
2. Multi-file Gist: upload one or more .json plugin files inside one GitHub Gist.
3. Shareable Text & URL Lists: Pastebin, Rentry, dpaste, Hastebin, and raw URLs are normalized to their raw endpoints automatically, markdown json code fences and UTF-8 BOM are unwrapped, and plain-text line lists of URLs (skipping # comments) are also supported.
4. Optional Index Catalog (market.json, plugins.json, rolleys-market.json, or index.json): for static CDN hosts without directory listing.

### Sharing from Rolleys
Use Copy JSON text or Share as text on any plugin card or in the editor to publish text directly to Pastebin, Gist, Rentry, or chat, and use Paste JSON text to import shared snippets.

```json
{
  "id": "market_ready_ping",
  "name": "Market Ready Ping",
  "description": "Shareable single-file Rolleys plugin example for GitHub, Gist, and Pastebin",
  "version": "1.0.0",
  "author": "Towartz",
  "enabled": false,
  "rules": {
    "autoResponder": {
      "commands": {
        ".ping": {
          "reply": "Pong, {sender}!",
          "quote": true
        }
      }
    }
  }
}
```

### httpRequest

Makes a general HTTP request, equivalent to configuring curl options (JSON/form/multipart bodies, auth, retry, save to file); no shell is executed.

Returns `HttpResponse`.

| Argument | Type | Meaning |
|---|---|---|
| `url` | `String` | HTTP(S) endpoint URL. Android transport policy applies. |
| `method` | `String?` | Default GET. GET, HEAD, POST, PUT, PATCH, DELETE, OPTIONS. |
| `headers` | `Map<String, String>?` | Request headers, including Authorization or Content-Type. Values must be strings. |
| `query` | `Map<String, Any>?` | Appended query parameters. Arrays repeat a key; null sends a valueless key. |
| `body` | `Any?` | Raw text or a JSON object/array/scalar. Mutually exclusive with json/bodyBase64/form/multipart. |
| `bodyBase64` | `String?` | Standard base64 bytes for a binary request body. |
| `form` | `Map<String, String>?` | URL-encoded form fields. Mutually exclusive with body/json/bodyBase64/multipart. |
| `responseType` | `String?` | auto (default), text, json, or base64. |
| `timeoutMs` | `Int?` | Whole-call/connect/read timeout: 1000..300000 ms, default 15000. |
| `maxResponseBytes` | `Int?` | Decoded response byte limit: 1..8388608, default 2097152. |
| `followRedirects` | `Boolean?` | Default false. true follows normal redirects. |
| `failOnHttpError` | `Boolean?` | Default false. true fails the sequence on non-2xx. |
| `json` | `Any?` | A JSON value sent as the body with Content-Type application/json. Like fetch/axios json:. Mutually exclusive with body/bodyBase64/form/multipart. |
| `auth` | `Map<String, Any>?` | {"bearer":"TOKEN"} or {"basic":["user","password"]}. Do not combine with an Authorization header. |
| `userAgent` | `String?` | User-Agent header. Default Rolleys/<version>. |
| `multipart` | `List<Map<String, Any>>?` | multipart/form-data parts: {name,value} text, {name,file,filename?,contentType?} for a file in the plugin storage or media folder, or {name,base64,filename?,contentType?}. At most 32 parts, 32 MiB in all. |
| `saveTo` | `String?` | A file name. A successful response is streamed to the plugin media folder instead of memory (like curl -o); the result has file, size and contentType. |
| `maxFileBytes` | `Long?` | Byte limit for saveTo: 1..268435456, default 67108864. |
| `retry` | `Map<String, Any>?` | {times:0..5, on:[429,500,502,503,504], delayMs:100..10000}. Tries again on those statuses and on network failures, waiting delayMs x attempt. |

### httpStream

Reads a streaming HTTP response (server-sent events, NDJSON or lines) and returns the gathered text, like curl -N. Used for AI APIs; the stream action can show the text while it grows.

Returns `HttpStreamResult`.

| Argument | Type | Meaning |
|---|---|---|
| `url` | `String` | HTTP(S) endpoint URL. |
| `method` | `String?` | Default POST. |
| `headers` | `Map<String, String>?` | Request headers. |
| `query` | `Map<String, Any>?` | Appended query parameters. |
| `json` | `Any?` | JSON request body (most AI APIs). Same body options as httpRequest. |
| `body` | `Any?` | Raw text or JSON body instead of json. |
| `bodyBase64` | `String?` | Binary request body. |
| `form` | `Map<String, String>?` | URL-encoded form body. |
| `auth` | `Map<String, Any>?` | {"bearer":"TOKEN"} or {"basic":["user","password"]}. |
| `userAgent` | `String?` | User-Agent header. |
| `format` | `String?` | sse (default), ndjson or lines. |
| `textPath` | `String?` | Path of the text inside each JSON piece, e.g. choices[0].delta.content. Default: tries the OpenAI, Gemini and Ollama shapes. |
| `textPaths` | `List<String>?` | Several paths tried in order, instead of textPath. |
| `stopOn` | `String?` | An event whose data ends the stream (besides [DONE]). |
| `maxChars` | `Int?` | Stops gathering after this many characters: 1..200000, default 16000. |
| `timeoutMs` | `Int?` | Whole-stream limit: 1000..300000 ms, default 120000. |
| `idleTimeoutMs` | `Int?` | Fails when nothing arrives for this long: 1000..120000 ms, default 30000. |
| `followRedirects` | `Boolean?` | Default false. |
| `retry` | `Map<String, Any>?` | Only the request is retried (before data starts), same fields as httpRequest. |

### storageRead

Reads a file as UTF-8 text, base64 bytes or parsed JSON; limited to 8 MiB.

Returns `StorageReadResult`.

| Argument | Type | Meaning |
|---|---|---|
| `path` | `String` | Relative path inside this plugin storage directory; no absolute paths or dot segments. |
| `encoding` | `String?` | Default utf8; accepts utf8, base64 or json. storageAppend rejects json. |

### storageWrite

Atomically replaces a plugin file, creating missing parent directories.

Returns `StorageFileResult`.

| Argument | Type | Meaning |
|---|---|---|
| `path` | `String` | Relative path inside this plugin storage directory; no absolute paths or dot segments. |
| `content` | `Any` | String for utf8/base64; any JSON value for json encoding. |
| `encoding` | `String?` | Default utf8; accepts utf8, base64 or json. storageAppend rejects json. |

### storageAppend

Appends bytes to a file, creating it when missing. JSON encoding is rejected.

Returns `StorageFileResult`.

| Argument | Type | Meaning |
|---|---|---|
| `path` | `String` | Relative path inside this plugin storage directory; no absolute paths or dot segments. |
| `content` | `String` | UTF-8 text or standard base64 bytes, according to encoding. |
| `encoding` | `String?` | Default utf8; accepts utf8, base64 or json. storageAppend rejects json. |

### storageList

Lists immediate directory entries in name order.

Returns `StorageListResult`.

| Argument | Type | Meaning |
|---|---|---|
| `path` | `String?` | Directory path; default empty string lists root. |

### storageStat

Reads existence/type/size/modified time without failing for a missing path.

Returns `StorageEntry`.

| Argument | Type | Meaning |
|---|---|---|
| `path` | `String?` | File/directory path; default empty string selects root. |

### storageMkdir

Creates a plugin directory and its missing parents.

Returns `StorageEntry`.

| Argument | Type | Meaning |
|---|---|---|
| `path` | `String` | Relative path inside this plugin storage directory; no absolute paths or dot segments. |

### storageDelete

Deletes a file or directory. The plugin storage root cannot be deleted.

Returns `StorageDeleteResult`.

| Argument | Type | Meaning |
|---|---|---|
| `path` | `String` | Relative path inside this plugin storage directory; no absolute paths or dot segments. |
| `recursive` | `Boolean?` | Default false; true deletes a non-empty directory tree. |

### prepareBuilderVideo

Extracts video duration and a thumbnail with Android MediaMetadataRetriever. Optional format: png (default) or jpeg. No FFmpeg dependency.

Returns `BuilderVideoResult`.

| Argument | Type | Meaning |
|---|---|---|
| `path` | `String` | Relative video path inside this plugin storage directory. |
| `timeMs` | `Int?` | Preview position in milliseconds; default 0. |
| `width` | `Int?` | Thumbnail width, 1..2048; default 300. |
| `height` | `Int?` | Thumbnail height, 1..2048; default 300. |
| `format` | `String?` | png (default) or jpeg |

### youtubeSearch

Searches YouTube via NewPipeExtractor and returns matching items with title, artist, url, durationSecs, and thumbnailUrl.

Returns `YouTubeSearchResult`.

| Argument | Type | Meaning |
|---|---|---|
| `query` | `String` | Search query for YouTube videos/songs. |
| `limit` | `Int?` | Maximum number of results (1..50, default 10). |

### youtubeResolve

Resolves a YouTube URL via NewPipeExtractor into direct audioUrl, progressive videoUrl, metadata, and optional lyricsLrc.

Returns `YouTubeResolveResult`.

| Argument | Type | Meaning |
|---|---|---|
| `url` | `String` | YouTube watch, youtu.be, Shorts, or Music URL. |
| `quality` | `String?` | data_saver, standard (default), or high. |
| `includeSubtitles` | `Boolean?` | Default true. Downloads and parses YouTube subtitles into lyricsLrc when available. |

### musicSearch

Searches YouTube and online music catalogs (Audius, Deezer, iTunes, MyInstants).

Returns `MusicSearchResult`.

| Argument | Type | Meaning |
|---|---|---|
| `query` | `String` | Search query text. |
| `source` | `String?` | auto (default), youtube, or online. |
| `limit` | `Int?` | 1..25 (default 10). |

### musicResolve

Resolves any URL, local file, playlist, live stream, or search query into playable call music tracks.

Returns `MusicResolveResult`.

| Argument | Type | Meaning |
|---|---|---|
| `input` | `String` | Local path/URI, YouTube, TikTok, Instagram, SoundCloud, Bandcamp, HLS .m3u8, .m3u/.pls radio, HTTP audio URL, or search query. |
| `title` | `String?` | Optional display title override. |
| `artist` | `String?` | Optional artist override. |
| `headers` | `Object?` | Optional HTTP headers map. |
| `source` | `String?` | Search source when input is plain text: auto, youtube, or online. |

### callMusicPlay

Resolves any audio source and plays or queues it in the active VoIP call.

Returns `CallMusicPlayResult`.

| Argument | Type | Meaning |
|---|---|---|
| `input` | `String` | URL, local path/URI, live radio stream, or search query. |
| `mode` | `String?` | play (default, replaces queue) or queue (appends). |
| `title` | `String?` | Optional display title override. |
| `artist` | `String?` | Optional artist override. |
| `headers` | `Object?` | Optional HTTP headers map. |
| `source` | `String?` | Search source: auto, youtube, or online. |

### callMusicControl

Controls active in-call music playback and returns the updated player state.

Returns `CallMusicControlResult`.

| Argument | Type | Meaning |
|---|---|---|
| `action` | `String` | pause, resume, toggle, stop, next, prev, seek, volume, monitor, shuffle, repeat, skipto, remove, or clear. |
| `positionMs` | `Long?` | Seek position in milliseconds. |
| `volume` | `Float?` | Volume multiplier 0.0..1.5. |
| `enabled` | `Boolean?` | Boolean value for monitor or shuffle. |
| `mode` | `String?` | Repeat mode: off, one, or all. |
| `index` | `Int?` | Queue index for skipto or remove. |

### callMusicState

Returns the active call music playback state, live flag, position, duration, volume, and queue.

Returns `CallMusicState`.

| Argument | Type | Meaning |
|---|---|---|

### callSoundboardPlay

Plays a saved soundboard clip (or resolved URL/path) into the active VoIP call.

Returns `CallSoundboardPlayResult`.

| Argument | Type | Meaning |
|---|---|---|
| `clipId` | `String?` | Saved soundboard clip ID. |
| `name` | `String?` | Saved soundboard clip name (exact or substring match). |
| `input` | `String?` | Optional URL or local path to resolve and play if not a saved pad. |

### callSoundboardList

Lists saved soundboard clips with id, name, emoji, durationMs, and volume.

Returns `CallSoundboardListResult`.

| Argument | Type | Meaning |
|---|---|---|

### callSoundboardStop

Stops all currently playing soundboard clips in the active call.

Returns `CallSoundboardStopResult`.

| Argument | Type | Meaning |
|---|---|---|

### callList

Lists the active call, incoming ringing call, and all known joinable group calls across every group and JID.

Returns `CallListResult`.

| Argument | Type | Meaning |
|---|---|---|

### callJoin

Joins, accepts, rejoins, or starts a call for any @g.us group JID, direct JID, call ID, or call link.

Returns `CallJoinResult`.

| Argument | Type | Meaning |
|---|---|---|
| `jid` | `String?` | Target @g.us group JID, @s.whatsapp.net, @lid, or phone digits. |
| `groupJid` | `String?` | Alias for jid pointing to a @g.us group. |
| `chatJid` | `String?` | Alias for jid pointing to the current chat. |
| `callId` | `String?` | Explicit call ID to accept or rejoin. |
| `creatorJid` | `String?` | Optional call creator JID when rejoining an explicit callId. |
| `callLink` | `String?` | WhatsApp call link URL (https://call.whatsapp.com/...) or raw token. |
| `url` | `String?` | Alias for callLink. |
| `token` | `String?` | Alias for callLink token. |
| `invitees` | `Array?` | Optional list of JIDs to invite when starting a group call. |
| `video` | `Boolean?` | Join or start with video (default false). |
| `isVoiceChat` | `Boolean?` | Start a lightweight group voice chat when starting a new @g.us call. |
| `startIfNone` | `Boolean?` | Start a new call if no active/joinable call exists for jid (default true). |

### callLeave

Leaves or ends the active call (keeping group calls rejoinable).

Returns `CallLeaveResult`.

| Argument | Type | Meaning |
|---|---|---|
| `callId` | `String?` | Optional call ID to leave (defaults to the active call). |

### callInvite

Invites one or more JIDs into the active group call.

Returns `CallInviteResult`.

| Argument | Type | Meaning |
|---|---|---|
| `jid` | `String?` | Single JID to invite into the active group call. |
| `jids` | `Array?` | Array of JIDs to invite into the active group call. |

### callVoiceChat

Creates a new group voice chat or joins/rejoins an active voice chat in a @g.us group.

Returns `CallVoiceChatResult`.

| Argument | Type | Meaning |
|---|---|---|
| `groupJid` | `String?` | Target @g.us group JID for the voice chat. |
| `jid` | `String?` | Alias for groupJid. |
| `chatJid` | `String?` | Alias for groupJid. |
| `action` | `String?` | auto (default: join/rejoin active or create), create, join, or rejoin. |
| `callId` | `String?` | Optional explicit voice chat call ID to join/rejoin. |
| `creatorJid` | `String?` | Optional creator JID when joining an explicit callId. |
| `invitees` | `Array?` | Optional participant JIDs to include when creating a voice chat. |

### dbQuery

Runs an online SQL query or table lookup across Supabase, Turso, Neon, D1, Firebase, Upstash, or REST gateways and normalizes the response into rows, first, count, and affectedRows.

Returns `DbResult`.

| Argument | Type | Meaning |
|---|---|---|
| `connection` | `String?` | Named profile in rules.databases / databases (default 'default'). |
| `provider` | `String?` | sqlite (local/default when url omitted), supabase, turso, neon, d1, firebase_rtdb, firestore, upstash, http_sql, rest. |
| `database` | `String?` | Optional local SQLite file stem inside plugin storage (default 'plugin'). |
| `url` | `String?` | Endpoint or project URL (required for remote providers unless set on connection profile). |
| `sql` | `String?` | Parameterized SQL statement for sqlite, turso, neon, d1, or http_sql. |
| `statements` | `List<Any>?` | Transactional SQL statement list for sqlite/turso. |
| `params` | `List<Any>?` | Positional parameters for parameterized SQL. |
| `table` | `String?` | Table, path, or collection for REST/Supabase/Firebase providers. |
| `where` | `Map<String, String>?` | Equality/PostgREST filter criteria. |
| `limit` | `Int?` | Maximum rows to return. |
| `token` | `String?` | Bearer/auth token (prefer {secret.NAME} in connection profile). |
| `apiKey` | `String?` | API key for Supabase/Firestore/D1. |

### dbGet

Reads rows, documents, or keys from local SQLite or the configured online database.

Returns `DbResult`.

| Argument | Type | Meaning |
|---|---|---|
| `connection` | `String?` | Named profile in databases (default 'default'). |
| `provider` | `String?` | Database provider override. |
| `table` | `String?` | Supabase table, RTDB path, or Firestore collection. |
| `documentId` | `String?` | Firestore document ID when reading one document. |
| `key` | `String?` | Redis key for Upstash GET. |
| `where` | `Map<String, String>?` | Filter map. |
| `select` | `String?` | Comma-separated columns for Supabase. |
| `order` | `String?` | Ordering clause (e.g. created_at.desc). |
| `limit` | `Int?` | Max rows. |
| `offset` | `Int?` | Rows to skip for pagination (sqlite/supabase). |

### dbInsert

Inserts a new record, document, or SQL row into local SQLite or the configured online database.

Returns `DbResult`.

| Argument | Type | Meaning |
|---|---|---|
| `connection` | `String?` | Named profile in databases (default 'default'). |
| `provider` | `String?` | Database provider override. |
| `table` | `String?` | Target table/collection/path. |
| `data` | `Any?` | Row object or array of objects to insert. |
| `documentId` | `String?` | Optional Firestore document ID. |
| `sql` | `String?` | INSERT SQL for SQL providers. |
| `params` | `List<Any>?` | SQL parameters. |
| `autoCreate` | `Boolean?` | Auto-create missing local SQLite table/columns (default true). |

### dbUpdate

Updates existing records/documents/rows in the configured online database.

Returns `DbResult`.

| Argument | Type | Meaning |
|---|---|---|
| `connection` | `String?` | Named profile in databases (default 'default'). |
| `provider` | `String?` | Database provider override. |
| `table` | `String?` | Target table/collection/path. |
| `where` | `Map<String, String>?` | Filter identifying rows to update. |
| `documentId` | `String?` | Firestore document ID to patch. |
| `data` | `Any?` | Fields to update. |
| `increment` | `Map<String, Number>?` | Numeric column increments for local SQLite (e.g. {"points": 1}). |
| `allowAll` | `Boolean?` | Must be true to update all rows in local SQLite without a where filter. |
| `sql` | `String?` | UPDATE SQL for SQL providers. |
| `params` | `List<Any>?` | SQL parameters. |

### dbUpsert

Inserts or updates records/documents/keys in the configured online database.

Returns `DbResult`.

| Argument | Type | Meaning |
|---|---|---|
| `connection` | `String?` | Named profile in databases (default 'default'). |
| `provider` | `String?` | Database provider override. |
| `table` | `String?` | Target table/collection/path. |
| `onConflict` | `String?` | Conflict column(s) for Supabase upsert. |
| `documentId` | `String?` | Firestore document ID. |
| `key` | `String?` | Redis key for Upstash SET. |
| `value` | `Any?` | Redis value for Upstash SET. |
| `ttlSec` | `Long?` | Optional TTL in seconds for Upstash SET. |
| `data` | `Any?` | Record payload. |

### dbDelete

Deletes matching rows, documents, or keys from the configured online database.

Returns `DbResult`.

| Argument | Type | Meaning |
|---|---|---|
| `connection` | `String?` | Named profile in databases (default 'default'). |
| `provider` | `String?` | Database provider override. |
| `table` | `String?` | Target table/collection/path. |
| `where` | `Map<String, String>?` | Filter identifying rows to delete. |
| `allowAll` | `Boolean?` | Must be true to delete all rows in local SQLite without a where filter. |
| `documentId` | `String?` | Firestore document ID. |
| `key` | `String?` | Redis key for Upstash DEL. |
| `sql` | `String?` | DELETE SQL for SQL providers. |
| `params` | `List<Any>?` | SQL parameters. |

### dbRpc

Invokes a database RPC / stored function (e.g. Supabase PostgREST RPC).

Returns `DbResult`.

| Argument | Type | Meaning |
|---|---|---|
| `connection` | `String?` | Named profile in databases (default 'default'). |
| `fn` | `String?` | Stored procedure/RPC name (Supabase /rest/v1/rpc/{fn}). |
| `params` | `Any?` | JSON object of RPC arguments. |

### dbRequest

Low-level unified online database dispatcher supporting custom operations, Redis commands, and SQL batches.

Returns `DbResult`.

| Argument | Type | Meaning |
|---|---|---|
| `connection` | `String?` | Named profile in databases (default 'default'). |
| `provider` | `String?` | Provider identifier. |
| `operation` | `String?` | get, query, insert, upsert, update, delete, rpc. |
| `url` | `String?` | Database endpoint URL. |
| `command` | `List<Any>?` | Raw Redis command array for Upstash. |
| `statements` | `List<Any>?` | Batch SQL statements for Turso pipeline. |
| `rowsPath` | `String?` | JSON path to rows for custom REST/SQL gateways. |
| `timeoutMs` | `Int?` | Request timeout in ms. |

### HttpResponse

| Field | Type | Meaning |
|---|---|---|
| `status` | `Int` | HTTP status code. |
| `ok` | `Boolean` | true for HTTP 200..299. |
| `url` | `String` | Final request URL. |
| `headers` | `Map<String, List<String>>` | Lowercase header names and all associated values. |
| `body` | `String` | Decoded response text; empty in base64 mode. |
| `json` | `Any?` | Parsed response JSON in auto/json mode, otherwise null. |
| `bodyBase64` | `String?` | Standard base64 bytes in base64 mode, otherwise null. |
| `contentType` | `String?` | The response Content-Type, if any. |
| `file` | `String?` | With saveTo: the saved file's path in the plugin media folder. |
| `size` | `Long?` | With saveTo: the saved file's size in bytes. |

### StorageEntry

| Field | Type | Meaning |
|---|---|---|
| `path` | `String` | Relative path. |
| `exists` | `Boolean` | Whether the target exists. |
| `isDirectory` | `Boolean` | Whether the target is a directory. |
| `sizeBytes` | `Long` | File length; zero for directories or missing paths. |
| `modifiedAtMs` | `Long` | Last modified time in epoch milliseconds; zero if absent. |

### StorageFileResult

| Field | Type | Meaning |
|---|---|---|
| `path` | `String` | Relative path. |
| `exists` | `Boolean` | Whether the target exists. |
| `isDirectory` | `Boolean` | Whether the target is a directory. |
| `sizeBytes` | `Long` | File length; zero for directories or missing paths. |
| `modifiedAtMs` | `Long` | Last modified time in epoch milliseconds; zero if absent. |
| `absolutePath` | `String` | Local absolute file path usable with sendMediaFile. |

### StorageReadResult

| Field | Type | Meaning |
|---|---|---|
| `path` | `String` | Relative path. |
| `exists` | `Boolean` | Whether the target exists. |
| `isDirectory` | `Boolean` | Whether the target is a directory. |
| `sizeBytes` | `Long` | File length; zero for directories or missing paths. |
| `modifiedAtMs` | `Long` | Last modified time in epoch milliseconds; zero if absent. |
| `absolutePath` | `String` | Local absolute file path. |
| `encoding` | `String` | Requested encoding. |
| `content` | `Any` | String for utf8/base64; parsed JSON value for json. |

### StorageListResult

| Field | Type | Meaning |
|---|---|---|
| `path` | `String` | Requested relative directory path. |
| `entries` | `List<StorageEntry>` | Immediate children, sorted by filename. |

### StorageDeleteResult

| Field | Type | Meaning |
|---|---|---|
| `path` | `String` | Requested relative child path. |
| `deleted` | `Boolean` | true if an existing entry was removed; false if already missing. |

### BuilderVideoResult

| Field | Type | Meaning |
|---|---|---|
| `durationSecs` | `Double` | Duration in seconds. |
| `fileLength` | `Long` | Source bytes. |
| `thumbnailBase64` | `String` | PNG thumbnail in base64. |
| `width` | `Int` | Thumbnail width. |
| `height` | `Int` | Thumbnail height. |

### HttpStreamResult

| Field | Type | Meaning |
|---|---|---|
| `status` | `Int` | HTTP status code. |
| `text` | `String` | All the text gathered from the stream. |
| `chunks` | `Int` | How many pieces of text arrived. |
| `finished` | `Boolean` | true when the stream ended normally ([DONE], done:true or end of stream). |
| `truncated` | `Boolean` | true when maxChars cut the text. |

### DbResult

| Field | Type | Meaning |
|---|---|---|
| `ok` | `Boolean` | true when HTTP succeeded and provider returned no error. |
| `status` | `Int` | HTTP status code. |
| `provider` | `String` | Resolved provider name. |
| `operation` | `String` | Executed operation (query, get, insert, update, upsert, delete, rpc). |
| `rows` | `List<Any>` | Normalized list of row/document objects. |
| `first` | `Any?` | First row object from rows, or null if empty. |
| `count` | `Int` | Number of rows returned. |
| `affectedRows` | `Int` | Number of inserted/updated/deleted rows. |
| `lastInsertRowid` | `Any?` | Inserted row id if returned by Turso/D1. |
| `data` | `Any?` | Decoded primary payload or scalar result. |
| `error` | `String?` | Provider or HTTP error message, if any. |
