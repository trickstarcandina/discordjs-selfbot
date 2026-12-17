# Changelog

Every entry below was found by running the library against a real Discord account,
not by reading code. Where a claim is not proven, it says so.

## 0.5.1

### Security

- `ws` now requires `^8.22.3`. Versions 8.0.0 to 8.22.2 are open to
  [GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr), a
  memory-exhaustion DoS through unbounded automatic pong responses. `0.5.0`
  allowed them through `^8.22.0`. Found by `npm audit`, not on a live account.
- Dev dependencies in the lockfile refreshed (`cross-spawn`, `minimatch`,
  `semver`) to clear their advisories. Nothing published depends on them.

## 0.5.0

The web client identity now matches what the Discord web client sends, as
observed on `discord.com/app` (build `673764`, Chrome 153). Nothing is copied
from a fixed list: the `User-Agent`, the `sec-ch-ua*` client hints and
`x-super-properties` all name the same browser.

### Changed (behaviour)

- REST and the gateway default to API **v9**, the version the web client talks,
  instead of v10 (the bot default). Pass `rest.version` / `ws.version` to go
  back. The route table and types still come from `discord-api-types/v10`; the
  differences between v9 and v10 for each endpoint were not audited.
- `ws.properties` is merged per key with the defaults. Overriding one super
  property (say `os`) keeps the rest, where before it replaced the whole object.
  Replacing the identity wholesale is no longer possible through this option.
- The default gateway `capabilities` is `1734653` (was `161789`), which leaves
  channel obfuscation off.
- The identify payload carries no `compress` key and its `client_state` holds
  only `guild_versions`, as the web client sends them.
- Default browser identity moved from Chrome `134` / build `384477` to Chrome
  `153` / build `673764`.

### Changed (breaking for code that read the defaults)

- `DefaultSuperProperties` no longer contains `client_launch_id` and
  `launch_signature`. They are per client now: each `Client` draws its own from
  `createSuperProperties()`, so two clients in one process no longer share a
  launch id. Code that spread `DefaultSuperProperties` to build `ws.properties`
  should call `createSuperProperties()` instead.

### Added

- `sec-ch-ua`, `sec-ch-ua-mobile` and `sec-ch-ua-platform` headers, built from
  the `User-Agent` that is sent. They are sent for desktop Chrome only; a
  `browser_user_agent` for Firefox, Edge, Opera or a phone sends no hints. To
  claim another browser, override `browser_user_agent`, `browser_version`, `os`
  and `os_version` together.
- Launch signature with the client-mod bits cleared, `device_model_name` and
  `has_client_mods` in the super properties.
- New exports from the defaults module: `createSuperProperties`,
  `generateLaunchSignature`, `buildSecChUa`, `WebApiVersion`,
  `DefaultChromeVersion`, `DefaultClientBuildNumber`, `ClientModBits`.
  `buildSecChUa` throws a `RangeError` for a version that is not a number.

### Fixed

- Legacy `$`-prefixed super property keys (`$browser_user_agent`) now reach the
  `User-Agent` header and the client hints, not only the gateway identify.
- A non-numeric `browser_version` no longer crashes the client.

### Known issue

- `client.user.setPronouns()` sends `PATCH /users/@me`, which Discord answers
  with an hCaptcha challenge. `PATCH /users/@me/profile` accepted the same
  field in a manual probe. Not changed in this release; the smoke check for it
  is marked `SKIP`.

**Not proven:** run against one real account (`scripts/smoke/results.md`, run of
2026-11-16): login, read-only, message, voice and group DM suites passed;
the write suite passed except `setPronouns` (skipped) and the settings
write-back, which Discord sends as a protobuf the fork does not decode. The
`interaction` suite skipped `clickButton` and `selectMenu` because the test
command replied without components. Capability bits 19 and 20 are not
documented by Discord; they are set because the web client sets them.

## 0.4.1

Rebased on discord.js `14.28.1` (upstream `e19a9bd35`). Git merged every file on
its own; no selfbot patch needed rework. No dependency range changed.

### Fixed (from upstream)

- `channel.permissions` and `channel.appPermissions` are scoped to the
  interaction they came with. The resolved channel of an interaction carries the
  _invoker's_ computed permissions, and `BaseChannel._patch` wrote them onto the
  cached channel, so two interactions on the same channel from two users could
  read each other's values. The permissions now live on a clone owned by the
  interaction, and the cached channel keeps `null`.

**Not proven:** the fix is covered by unit tests, but has not yet been run
against a real account.

## 0.4.0

Rebased on discord.js `14.28.0` (upstream `88ff1bda5`). Git merged every file on
its own; no selfbot patch needed rework.

### Added (from upstream)

- Invites carry roles: `invite.roles` holds the roles a member gets on joining.
  For a guild the account is not in it holds `InviteRole`s, otherwise the
  guild's `Role`s. Friend invites have no roles, so it stays `null` there.
- `guild.invites.create(channel, { roles, targetUsersFile })` creates an invite
  that grants roles and that only the listed users can accept.
- `fetchTargetUsers`, `updateTargetUsers` and `fetchTargetUsersJobStatus`, on
  both `Invite` and `GuildInviteManager`.
- New exports `BaseRole` (now the parent of `Role`) and `InviteRole`.
- `channel.permissions` / `appPermissions` and file types on attachment command
  options, the other two highlights of 14.28.0, were already in the base we
  forked from.

### Changed

- `@discordjs/builders` raised to `^1.15.0`, `@discordjs/formatters` to
  `^0.6.2` and `@discordjs/util` to `^1.2.0`, matching discord.js 14.28.0.

### Fixed (voice)

- A voice packet that fails to decrypt no longer kills the process. The
  decryption libraries throw on a bad auth tag, and that happens with legitimate
  traffic whenever Discord rotates the key while packets encrypted with the old
  one are still in flight; the throw happened inside the UDP socket's `message`
  listener, where nothing catches it. Such packets are now dropped, as are
  packets shorter than one RTP frame. A wrong IP-discovery reply is reported
  ignored, so the listener keeps waiting for the real reply, instead of thrown
  from the same place. A packet that fails to decrypt also no longer counts as
  the sender speaking.
- `SpeakingBitField` flags were read by their v13 names (`FLAGS.SPEAKING`),
  which are `undefined` in v14. In `PacketHandler` that was another crash on the
  first packet from a user with no speaking state; in `VoiceConnection` every
  SPEAKING event became an `error`, so streams created with `end: 'silence'`
  never ended.

### Security

- The voice `debug` output no longer contains the voice token, the session id
  or `secret_key`. They appeared in plain text in the token/session lines, in
  the "Ready with authentication details" dump and in the raw `[WS] >>` /
  `[WS] <<` packet logs (IDENTIFY and SESSION_DESCRIPTION). Anyone who wrote
  `client.on('debug')` to a file or pasted it into an issue was handing out the
  keys to that voice session. The values are replaced with `[redacted]`; the
  packets sent on the wire are unchanged. The IP-discovery reply is no longer
  dumped byte by byte either.

**Not proven:** the new invite features and the voice fixes are covered by unit
tests, but have not yet been run against a real account.

## 0.3.0

A security release. Three of the fixes change behaviour that code may rely on, so
read **Breaking** before upgrading.

### Breaking

- Node.js 22.12 or newer is required. Node 20 reached end of life on 2026-04-30
  and no longer gets security fixes.
- `receiver.createVideoStream(user, path)` throws when `path` already exists,
  instead of overwriting it. Pass `{ overwrite: true }` as the third argument for
  the old behaviour. A stream output is unaffected.
- `authorizeURL` only copies OAuth2 parameters from the URL into the body. Send
  anything else through `options`.
- `authorization` in `client.options.http.headers` is ignored; the token only
  comes from `login()`.

### Security

- `UserRoutes` encodes every parameter. `redeemNitro` fed with message content
  could be made to send an authenticated request to another endpoint, e.g.
  `'../../invites/<code>#'` joined a server. See [`SECURITY.md`](./SECURITY.md).
- `acceptInvite` rejects anything that is not a bare invite code.
- `undici` raised to `^6.29.1` for five advisories.
- `RemoteAuth` no longer crashes the process on a malformed packet, and
  `connect(client)` rejects instead of hanging when `client.login` fails.
- `Recorder.destroy` only kills the ffmpeg process it spawned.
- `uploadToSlot` refuses non-`https` upload URLs.
- The three **Breaking** changes above: a recording no longer silently replaces a
  file, an OAuth2 link can no longer smuggle extra fields into the body, and
  options built from outside data can no longer send requests with another token.
- GitHub Actions are pinned by commit SHA.
- Releases now also run `npm audit`, `npm audit signatures` and a check of the
  tarball contents before publishing; a weekly workflow runs the audits and CodeQL.

### Changed

- `discord-api-types` raised to `^0.38.57` and `ws` to `^8.22.0`.
- The npm package no longer ships the `typings/*.test-d.ts` type tests.

**Not proven:** every change above is covered by unit tests, but none has yet
been run against a real account.

## 0.2.1

No library code changed since 0.2.0 — `src/` and `typings/` are byte for byte the
same. Releases publish themselves from now on.

- Pressing **Publish release** on GitHub runs lint, the unit tests and the
  TypeScript checks, then publishes to npmjs and to GitHub Packages as two
  independent jobs.
- npmjs authenticates through OIDC trusted publishing rather than a stored token,
  so there is no long-lived credential to leak, and npm attaches provenance
  linking the tarball to the commit that built it.
- The pipeline refuses to publish when the git tag and `package.json` version
  disagree.

## 0.2.0

### Voice works

Voice was ported wholesale from the v13 fork and had never once run. It does now:
`joinChannel`, `playAudio`, `createStreamConnection`, `receiver.createStream` and
`disconnect` all pass against a real channel. Five separate faults stood in the way.

- **DAVE end-to-end encryption is implemented.** Discord has required it on every
  non-stage voice call since March 2026 and answered the IDENTIFY with
  `4017 E2EE/DAVE protocol required`. The stack now wraps
  [`@snazzah/davey`](https://www.npmjs.com/package/@snazzah/davey) — the same native
  MLS binding `@discordjs/voice` uses — speaks DAVE's binary frames, runs the epoch
  and transition handshake, and encrypts audio inside the existing transport
  encryption rather than instead of it.
- **The voice endpoint keeps its port.** `setTokenAndEndpoint` threw away everything
  after the colon, which was right when Discord appended a useless `:80` and wrong
  now that it hands out `:8443`. Dropping the port connected the websocket to port
  443 of a different voice process, which had never heard of our session and closed
  with `4006`. This was the last wall.
- **The DAVE session is created before the first MLS frame.** The voice server sends
  the external sender and proposals before it announces the epoch, so building the
  session inside `prepareEpoch` was too late.
- **Other people's voice states no longer hijack the connection.**
  `ClientVoiceManager` acted on every `VOICE_STATE_UPDATE` in the channel: someone
  else leaving ran `_disconnect()` on your connection, and someone else joining
  overwrote your `sessionId` with theirs.
- **A user account can reach the voice gateway at all.** `joinChannel` gated on
  `channel.joinable`, which asks `guild.members.me` — and a user token's `READY`
  never seeds the client's own member, so it was `false` for every channel.
- **The IDENTIFY carries `channel_id`**, required from gateway v9 and sent by every
  real client, and no longer carries the Go Live `streams`/`video` payload on plain
  voice connections.

**Not proven:** nobody has listened to the audio, and alone in a channel the DAVE
group never reaches an epoch, so `encryptOpus` and `decrypt` have never run against
Discord. Video and Go Live are not end-to-end encrypted.

### Added

- `@snazzah/davey` as an `optionalDependency`. Voice cannot connect without it;
  `joinChannel` throws a sentence naming the package rather than letting you
  discover `4017` yourself.
- TypeScript can finally see the voice API. `typings` only carried upstream's
  `ClientVoiceManager`, so `client.voice.joinChannel()` did not exist as far as
  `tsc` was concerned. `VoiceConnection`, `VoiceReceiver`, `DAVESession` and
  `VoiceStatus` are now exported and typed.
- `BaseActivityBuilder` is exported. `CustomStatus` and `RichPresence` extend it and
  the typings declared it, but nothing exported it.

### Fixed

- **Every request went out with a bot `User-Agent`.** `@discordjs/rest` appends its
  own after the headers it is given, and the key differed in case from the
  lowercase one the shim sets, so both were sent and Discord read the last.
  `POST /users/@me/invites` answered `204` with an empty body instead of creating an
  invite.
- **A user token cannot fetch a single message.**
  `GET /channels/:id/messages/:id` answers `403 code 20002`; `MessageManager` now
  goes through the list route and still throws `10008` when the message is gone.
- **Any `CHANNEL_UPDATE` for a group DM killed the client.** `recipients` was an
  own read-only accessor, so `Base#_clone()` threw. Renaming a group DM from any
  client would have done it.
- **`Invite` could not represent a friend invite** — they carry `channel: null`.
- **Guild application commands** are found through the guild command index; the
  channel search route returns nothing for them.
- `THREAD_LIST_SYNC` no longer crashes on a payload without `threads` or `members`.

### Performance

- Importing the library no longer loads `werift-rtp` and `prism-media`. Both are
  only reachable once RTP packets or audio actually flow. Measured over five runs:
  244.4ms → 229.9ms to require, 721 → 652 modules, 95.4MB → 93.9MB RSS.

### Removed

- `user.fetchBurstCredit()`. `GET /users/@me/burst-credits` answers a bare `404` on
  a live account on both API v9 and v10; the route is gone.

### Known gaps

- Account settings arrive as `USER_SETTINGS_PROTO_UPDATE`, a protobuf payload this
  fork does not decode, so `client.settings` goes stale when something else changes
  it. `fetch()` and `edit()` still work.
- Four profile writes (`setAboutMe`, `setPronouns`, `setGlobalName`,
  `setAccentColor`) need a `captchaSolver`; `PATCH /users/@me` answers with hCaptcha.
- Interaction components (`clickButton`, `selectMenu`, modal submit) are implemented
  and unit tested, but no bot reply with components has been found to run them
  against.

See [`scripts/smoke/results.md`](./scripts/smoke/results.md) for what has and has
not been run against a real account.

## 0.1.0

Initial rebuild of `discord.js-selfbot-v13` on top of `discord.js@14`, with a v13
compatibility layer and codemod. Never published.
