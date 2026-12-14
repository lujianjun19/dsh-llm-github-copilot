# Changelog

All notable changes to this project are documented here. The project follows Semantic Versioning.

## [0.4.15] - 2026-12-14

### Changed

- **DeepSeek Harness `0.3.0-rc.1` support.** Every DSH peer range adds
  `^0.3.0-rc.1` while retaining the older lines; the React peer becomes
  `^18.2.0 || ^19.0.0` because Harness 0.3 clients use React 19. Without
  this, Harness 0.3 rejects the plugin at install time. Host/Client logic,
  the credential handoff and its write-back check are unchanged.
- Development dependencies and the lockfile use `0.3.0-rc.1`, Cordis
  `4.2.0` and React 19; `dsh-error` is added as the new peer of
  `dsh-atomic-write`.
- Harness `0.3.0-rc.1` itself requires Node.js `^24.22.3 || >=26.13.1`; the
  plugin's own floor stays at Node.js 24.
- CI adds blocking `0.3.0-rc.1` coverage on Node 24 plus a Node 26 run. The
  Harness smoke test defaults to `0.3.0-rc.1`, checks that the profile
  installs no React of its own, and on 0.3 checks that the Plugins page
  renders the plugin's own sign-in page.

### Verified

- Packed installation and Chromium checks pass on `0.3.0-rc.1` (Node
  `26.15.0` and `24.22.3`) and on `0.1.7-rc.1`, `0.2.0-rc.2`, `0.2.1-rc.2`,
  `0.2.1-rc.3`, `0.2.1-rc.5`, `0.2.2-rc.1` and `0.2.2-rc.5`. GitHub
  responses are fixtures; real account authorization and Copilot inference
  were not repeated.
- Known test flake: under parallel load, two smoke runs (`0.2.1-rc.5`,
  `0.3.0-rc.1`) once saw a signed-out status right after the device-code
  dialog closed. Both passed on rerun and it did not recur in 13 further
  concurrent runs; the cause is not identified.

## [0.4.14] - 2026-11-26

### Changed

- **DeepSeek Harness `0.2.2-rc.1`–`0.2.2-rc.5` support.** Development
  dependencies and the lockfile use `0.2.2-rc.5`; the existing peer range
  already covers this line. The credential handoff and runtime logic are
  unchanged. `0.2.3-alpha.2` remains unsupported.
- CI adds blocking `0.2.2-rc.5` coverage while retaining the existing
  matrix. The Harness smoke test defaults to rc.5 and now covers the chat
  commands, device-code overlay and logout confirmation as well as Settings.
  The Web process and test workspace use a disposable home.

### Verified

- Packed installation and Chromium checks pass on `0.1.7-rc.1`,
  `0.2.0-rc.2`, `0.2.1-rc.2`, `0.2.1-rc.3`, `0.2.1-rc.5`, and each
  `0.2.2-rc.1` through `0.2.2-rc.5`. GitHub responses are fixtures; real
  account authorization and Copilot inference were not repeated.
- On rc.5, `/copilot-status` completes in a new empty session but its result
  was not visible on the empty-session page; the test checks the session
  event rather than claiming a visible receipt.

## [0.4.13] - 2026-11-11

### Changed

- **DeepSeek Harness `0.2.2-rc.1` support.** All DSH peer ranges explicitly
  include `^0.2.2-rc.1` while retaining older supported lines. Development
  dependencies and the lockfile use `0.2.2-rc.1` / Cordis `4.1.0`; runtime
  utilities align with Cosmokit `1.9.0` and Schemastery `3.19.0`. Host/Client
  logic and the credential handoff are unchanged.
- CI replaces the non-blocking `0.2.2-alpha.3` preview with blocking
  `0.2.2-rc.1` coverage. `test:harness` accepts the new RC line and defaults
  to `0.2.2-rc.1`; alpha inputs remain available only for manual comparisons.
- **Shorter bilingual READMEs.** Each quick start is reduced from 214 to
  76 lines. Compatibility details, troubleshooting, proxies, old-version
  migration, development, and rollback instructions move to the English
  and Chinese user guides under `docs/`.
- Documentation tests now cover both guides' shell examples and local links
  and anchors, alongside README commands, configuration, and manifest checks
  (41 tests total).

### Verified

- Packed installation and Chromium login/logout checks pass on
  `0.2.0-rc.2`, `0.2.1-rc.2`, `0.2.1-rc.3`, `0.2.1-rc.5`, and
  `0.2.2-rc.1`; the minimum baseline `0.1.7-rc.1` also passes locally.
  GitHub responses are fixtures; real account authorization and inference
  were not repeated for this release.

## [0.4.12] - 2026-11-04

### Changed

- **DeepSeek Harness `0.2.1-rc.5` support.** The supported range now runs
  through `0.2.1-rc.5`; development dependencies and the lockfile use
  `0.2.1-rc.5`. Peer ranges already covered it and are unchanged. An upstream
  review found no change to the credential handoff, credentials service,
  Connection Fetch, command UI, or session APIs this plugin uses.
- **Settings navigation icon uses the official slot when available.** Harness
  `0.2.2` declares `settings.section.icon`; the plugin registers the Copilot
  glyph there and suspends its DOM fallback first, restoring the shell's own
  node so React never reconciles a node it did not render. Older shells keep
  the DOM fallback.
- CI adds `0.2.1-rc.5` and runs `0.2.2-alpha.3` as a non-blocking preview;
  `npm run test:harness` accepts `0.2.2-alpha.N` previews. The `0.2.2` line is
  not declared supported. The browser smoke test now asserts a single
  navigation glyph rendered by the slot on `0.2.2` and by the fallback earlier.

### Fixed

- A client test stub keyed slot registrations by id alone, so a same-id
  registration could replace the settings section and let the close-label
  check pass without rendering it.

## [0.4.11] - 2026-10-24

### Fixed

- **Sign-out now reports credentials that remain outside the local grant.**
  Read-only references are no longer passed to `unset()`. On newer Harness
  releases, deleting a file override can reveal an environment or `.env`
  fallback; commands and the English/Chinese Web settings page now explain
  that the external token must be removed and DSH restarted instead of
  claiming a complete sign-out. The Web API exposes `credentialRemaining`
  without exposing the token.
- Supply the required localized close-button label to the settings page's
  logout confirmation, and remove the incorrect promise that signing out
  immediately hides Copilot models.

### Changed

- **DeepSeek Harness `0.2.1-rc.2` and `0.2.1-rc.3` compatibility.** Peer ranges
  explicitly include this RC line while retaining the previous supported
  lines. Development dependencies and the lockfile use `0.2.1-rc.3`, Cordis
  `4.0.5`, and Schemastery `3.18.5`.
- Synchronize both READMEs with the credential-provider implementation:
  automatic bundle registration, profile-managed updates, status semantics,
  token precedence, model-catalog ownership, development and rollback steps.
  Remove unsupported token-type and model-availability guarantees.

### Added

- Real credential-service regression tests, bilingual client contract tests,
  and README/manifest synchronization checks (38 tests total).
- A disposable packed-installation and Chromium smoke test, run by CI against
  Harness `0.2.0-rc.2`, `0.2.1-rc.2`, and `0.2.1-rc.3`, with explicit pnpm
  provisioning and fixture-only GitHub responses.
- A version-scoped compatibility assessment recording a user-authorized live
  device flow, built-in Copilot route inference, and local logout on Harness
  `0.2.1-rc.3`. Temporary credentials were cleared after verification.

## [0.4.10] - 2026-10-16

### Fixed

- **Adopting an environment-supplied token no longer logs a false failure.**
  When `GITHUB_COPILOT_OAUTH_TOKEN` came from the shell that launched `dsh`,
  Harness releases before 0.2.1 reject `credentials.set()` for that read-only
  reference, so adoption warned "could not adopt an existing token" even though
  the `llm-pi-ai/github-copilot` grant had already been written and verified.
  The reference write is now skipped when `credentials.describe()` reports it
  unwritable.

### Changed

- **DeepSeek Harness `0.2.0-rc.2` compatibility.** `0.2.0-rc.2` (npm's
  `latest`/`next`) is now the tested baseline: development dependencies and
  the lockfile resolve it, and the READMEs and agent contract list `0.2.0-rc.1`
  through `0.2.0-rc.2` as supported. Peer ranges are unchanged.
- Removed the unused `@deepseek-ai/dsh-llm`, `dsh-attachment`,
  `dsh-attachment-local`, and `dsh-timeout` development dependencies.
- ADR-0002 records the re-check against `0.2.0-rc.2`: no shipped generic
  sign-in surface exists yet, and the grant format the plugin seeds is
  unchanged.

## [0.4.9] - 2026-09-29

### Changed

- **DeepSeek Harness `0.2.0-rc.1` compatibility.** The plugin now accepts the
  `0.1.7` release-candidate line and npm's `next` `0.2.0-rc.1` release line;
  its development dependencies and lockfile test against `0.2.0-rc.1` while
  retaining the `@deepseek-ai/cordis ^4.0.4` requirement. The README and agent
  contract now identify both supported Harness lines.

## [0.4.8] - 2026-09-24

### Fixed

- **GitHub Copilot sign-in did nothing in the browser (regression in 0.4.7).**
  The 0.1.7-rc.1 migration in 0.4.7 moved only the *client's* fetch URL to
  `/api/github-copilot-auth/*`; the *Host* stayed registered on
  `ctx.webServer.register()` at the old unprefixed path. That raw route table
  is a separate mechanism from the browser's shared `/api` channel —
  unauthenticated, and never dispatched to from `/api/*` — so every login,
  status, and logout request from the browser 404'd. (The v0.4.7 CHANGELOG
  entry describing this as fixed was itself wrong; see that entry's own
  "Host routes retain their unprefixed paths" claim, which is the bug.)
  Status, login, and logout now register through
  `ctx.connection.fetch.register()`, the harness's actual mechanism for an
  authenticated Fetch-style (`Request -> Response`) endpoint under `/api`;
  unauthenticated requests now correctly receive `401` instead of bypassing
  authentication entirely, which the old raw `webServer` route never enforced.

### Changed

- Added the `@deepseek-ai/dsh-client-connection` peer/development dependency
  (`^0.1.7-rc.1`) the corrected routing depends on.
- Documented, in both READMEs, the step that trips up a fresh sign-in even
  once login itself works: publishing the credential does not add a model
  route. `github-copilot` must still be added once under **Settings →
  Models** before it appears in the chat model selector.

## [0.4.7] - 2026-09-24

### Fixed

- **DeepSeek Harness `0.1.7-rc.1` compatibility.** The credential reference is
  now a Loader-owned volatile Config field and the plugin uses the replacement
  `settings.configure({ auto: false }, ctx.fiber)` presentation API instead of
  the removed `settings.installSection()` API.
- **The Web settings page reaches its Host endpoints on `0.1.7-rc.1`.** Browser
  requests now traverse the Harness API gateway under
  `/api/github-copilot-auth`; the Host routes retain their unprefixed paths.
- **Local deploy includes Schemastery's runtime closure.** `@deepseek-ai/cosmokit`
  is bundled with `@deepseek-ai/schemastery`, preventing an import failure for
  its `createVolatile` export in deployed profiles.

### Changed

- The supported Harness baseline is now `0.1.7-rc.1`, with
  `@deepseek-ai/cordis ^4.0.4` and `@deepseek-ai/schemastery ^3.18.4`.
  Peer/development ranges and the lockfile now resolve against that family.
- Documented that the shipped `dsh-authorization` service has no generic
  Copilot Web sign-in consumer yet. This plugin remains the device-flow UI and
  must not register a competing authorization flow.

## [0.4.6] - 2026-09-10

### Fixed

- **The plugin now loads on DeepSeek Harness `0.1.5-rc.1`.** The Harness moved
  optional settings-section wiring from package exports onto
  `ctx.settings.installSection()`. The plugin now scopes that current API to
  the settings service, preserving its composition configuration when the
  service detaches.

- **The Web sign-in dialog observes current credential commits.** It now listens
  for the forwarded `credentials/reference-updated` event, so a completed device
  flow closes the dialog immediately instead of waiting for its polling fallback.

### Changed

- The supported Harness baseline is now `0.1.5-rc.1`, with
  `@deepseek-ai/cordis ^4.0.2`. Peer and development dependencies now resolve
  against that release family, and the removed `dsh-client-runtime` package is
  no longer declared as a client dependency.

### Added

- Documented the unresolved ownership of removing GitHub Copilot models from
  the input model list after logout in
  [`docs/issues/github-copilot-model-list-refresh.md`](docs/issues/github-copilot-model-list-refresh.md).

## [0.4.5] - 2026-08-28

### Added

- **Request images carry a read-only recovery path.** On Harness
  `0.1.2-alpha.1` and newer, every image the model sees is annotated with the
  path of its normalized copy in the tool execution world. The model receives a
  downscaled preview but can re-read the full file when it needs detail, and an
  image offloaded to fit a request limit stays recoverable instead of being
  simply gone — which is what makes oldest-first offload cheap rather than
  lossy.

  Both halves of the path are provider-owned: the attachment store locates the
  normalized object, the filesystem provider maps it into the tool world.
  Workspace and sandbox confinement still apply, and an unmapped path resolves
  to nothing. Resolution is failure-tolerant by design — the path only enriches
  model-visible text, so a rejected lookup degrades to the pathless wording
  rather than failing the request.

- **Model discovery is cancellable.** Harness `0.1.2-alpha.1` passes an
  `AbortSignal` to the discovery callback; it is now honoured by both the
  `/models` request and the token exchange behind it.

  A cancelled lookup deliberately does *not* reuse the discovery-failure path,
  which caches a fallback catalog under a short negative TTL: caching that for
  a cancellation would empty every model picker for the whole TTL. Cancellation
  surfaces and leaves the cached catalog untouched, while an ordinary discovery
  failure keeps its existing fallback behaviour.

### Changed

- The model-catalog policy (TTL cache, credential gate, discovery attempt,
  static fallback, cancellation) moved out of `apply()` into
  `createCatalogResolver()`, alongside the discovery parsing it belongs with.
  `apply()` keeps transport and wiring. Behaviour is unchanged; the policy is
  now exercisable without a network or a live Harness context, and the
  negative-TTL fallback gained direct tests.

### Added (tests)

- 19 tests (152 total) covering read-only path resolution and its degradation
  modes, and the catalog resolver's cache, fallback, and cancellation policy.

## [0.4.4] - 2026-08-28

### Fixed

- **The Turn usage panel never rendered for GitHub Copilot.** Harness
  `0.1.2-alpha.1` added a per-turn token disclosure whose meter only reports a
  turn when it can prove an exact total. `TokenUsage.totalTokens` is that proof;
  without it the meter sums cache buckets instead and requires BOTH
  `cacheReadTokens` and `cacheWriteTokens`. GitHub reports no cache-write
  bucket, so every turn hit that fallback, was rejected, and the panel silently
  stayed hidden.

  `usage.total_tokens` was present on both wire formats all along and is now
  forwarded, so the panel shows uncached input, cached input, output, reasoning,
  and the cache hit rate. The total is emitted only when it is a usable count
  consistent with the buckets already reported — the meter derives
  `prompt = total - output` and rejects a sample that lands below the known
  prompt, so an inconsistent total is dropped where the reason can be stated
  rather than passed through to fail silently.

  Affects `0.1.2-alpha.1` and newer; earlier harness releases have no such panel.

### Added

- 9 tests covering the provider total across both wire formats (133 total),
  including the pre-fix shape pinned as rejected by the harness acceptance rule.

## [0.4.3] - 2026-08-28

### Fixed

- **Plugin tree failed to load on DeepSeek Harness `0.1.2-alpha.1`.** That
  release renamed `CallId` to `ToolCallId` in `@deepseek-ai/dsh-llm`. Because
  the adapter bound the old name with a static named import, ESM linking failed
  before any plugin code ran and `dsh web` aborted at boot with
  `The requested module '@deepseek-ai/dsh-llm' does not provide an export named
  'CallId'`.
- **Every image request threw a `TypeError` on `0.1.2-alpha.1`.**
  `requestImageHandleText(version)` became
  `requestImageHandleText(ref, version, access?)`; calling it the old way left
  the version argument undefined (`Cannot read properties of undefined (reading
  'width')`).
- **Request-image offload threw a `TypeError` on `0.1.2-alpha.1`.**
  `offloadRequestImagesWithPolicy` replaced the fixed `OFFLOADED_IMAGE_TEXT`
  constant with a now-required `policy.placeholder(ref)` callback, so the first
  real offload failed with `placeholder is not a function`. The stock
  replacement `offloadedImageText` is supplied when it is available.
- **A derived request image could exceed the model's published per-image byte
  limit.** `ImageRequestPolicy.maxBytes` is a target rather than a cap in
  `0.1.2-alpha.1`: when no encoder-ladder quality meets it, the attachment store
  returns its smallest output anyway. Derived bytes are now validated after
  derivation and rejected with `UNSUPPORTED_CONTENT` naming the limit, instead
  of surfacing an opaque provider rejection.

### Changed

- **Both `0.1.1-rc.2` and `0.1.2-alpha.1` are now supported.** A single feature
  probe in the new `llmCompat()` (`src/host/01-llm-compat.js`) selects the whole
  calling convention, since all three breaking changes shipped together.
  `peerDependencies` accept `^0.1.1-rc.2 || 0.1.2-alpha.1`.
- **Client package split declared.** `@deepseek-ai/dsh-client-runtime` does not
  exist in `0.1.2-alpha.1`, where `slots` comes from
  `@deepseek-ai/dsh-client-ui-renderer` and `sessions` from
  `@deepseek-ai/dsh-api-session-controller`. `dsh.client.inject` lists all three
  (both loaders skip inject entries absent from the graph) and the
  version-specific peers are marked optional.

### Added

- 10 cross-version regression tests (`tests/harness-compat.test.mjs`, 124 total).
  They exercise `llmCompat()` directly, so one test run covers both calling
  conventions — something no single `node_modules` tree can do.

## [0.4.2] - 2026-08-24

### Fixed

- **Model catalog never refreshed on credential changes (Harness 0.1.1-rc.2+).**
  Harness 0.1.1-rc.2 renamed the credentials change event from
  `credentials/updated` to `credentials/reference-updated`; the old name is no
  longer emitted. The plugin's cache-invalidation `ctx.on()` listener used the
  old name and therefore never fired, meaning that logout, login, or any
  external credential edit would not clear the exchange/catalog caches.
  The listener is updated to use the correct event name via a new exported
  `CREDENTIALS_EVENT` constant. Combined with the short negative-TTL and
  explicit-clear-on-login from v0.4.1, the model list now recovers immediately
  on any credential change without restarting `dsh web`.
  _(Regression originally reported in community PR #10.)_

## [0.4.1] - 2026-08-24

### Fixed

- **Model catalog stuck at 0 after logout → re-login.** The catalog cache used
  one 5-minute TTL for every result, including the empty catalog written while
  logged out or on a discovery failure. After a re-login the model picker could
  stay empty for the full TTL if the `credentials/updated` invalidation was
  missed or raced the next poll. Empty/failed catalogs now use a short 5-second
  TTL (`NEGATIVE_CATALOG_TTL_MS`) via a pure `catalogCacheEntry` policy, and
  sign-in clears the exchange/catalog caches directly. The model list now
  recovers within seconds—no `dsh web` restart required.

> Note: `0.4.0` was published to npm but its GitHub tag/release were removed in
> favor of `0.4.1`, which supersedes it.

## [0.4.0] - 2026-08-24

### Changed

- **DeepSeek Harness baseline raised to `0.1.1-rc.2`.** Peer/dev dependencies
  now require `@deepseek-ai/dsh-*` `^0.1.1-rc.2` (with `@deepseek-ai/cordis`
  `^4.0.1`). The vision path depends on APIs added in `0.1.1-rc.2`
  (`AttachmentStore.readImageRequest`, `offloadRequestImagesWithPolicy`,
  `requestImageHandleText`); earlier releases cannot run this adapter.

### Added

- **Request images derived through the Harness attachment service.** A new
  `prepareRequestImages()` projection module replaces the old
  `createImageResolver`: it derives each request image via
  `AttachmentStore.readImageRequest()` under a per-route pixel/byte policy,
  validates the derived MIME type, and emits a stable per-image handle
  (`requestImageHandleText`). Image occurrences are counted for the provider
  limit while attachment I/O is de-duplicated by attachment id.
- **Image overflow policy.** New `imageOverflowPolicy` setting
  (`offload-oldest` default, or `error`). `offload-oldest` replaces the oldest
  eligible request images in two phases (conservative estimate, then exact
  Base64 length) while protecting the most recent user message and the latest
  tool-result batch; a stable placeholder marks omitted images and the durable
  history is never changed. `error` rejects any request that exceeds the model
  image count or the inline byte budget. New settings:
  `defaultImagePixelBudget`, `maxInlineRequestImageBytes`,
  `inlineImageOffloadByteQuantum`.
- **Tool-result images.** Images from `read_image`, MCP servers, and other
  tools are now sent to vision models. Chat Completions keeps the `role:tool`
  text and appends the images in a following `role:user` message, tagged per
  `tool_call_id`; the Responses API mirrors the official Copilot shape
  (`function_call_output` text + a following `role:user` `input_image`).
- **Static vision catalog.** Static fallback models may declare
  `inputModalities` and `vision` limits explicitly (used only when live
  `/models` discovery fails). Capability is never inferred from a model name.

### Notes

- System and assistant image content remain rejected with
  `UNSUPPORTED_CONTENT`.
- Documentation: `docs/VISION_AND_DOCUMENT_HANDOFF.zh-CN.md` is the v0.4.0
  implementation authority; `docs/adr/0001-request-image-overflow-policy.md`
  records the overflow-policy decision.

## [0.3.10] - 2026-08-19

### Fixed

- **Model picker: eliminate duplicate display names (GPT-4o × 4, GPT 4 × 2, …)**
  The GitHub Copilot API returns ~42 models, including legacy versioned
  snapshots (`gpt-4o-2024-08-06`, `gpt-4o-2024-11-20`, `gpt-4-0613`, …) that
  GitHub's own clients hide via `model_picker_enabled: false`. These caused
  multiple entries with identical display names to appear in the DSH model
  picker. `isServedByAdapter()` now skips any model where
  `model_picker_enabled` is explicitly `false`; absent/`true` is treated as
  enabled for forward compatibility. Result: 42 raw models → 24 shown, zero
  duplicate names.

## [0.3.9] - 2026-08-19

### Added

- **Settings › GitHub Copilot tab: plugin version display**
  The bottom of the GitHub Copilot settings panel now shows the installed plugin
  version as a `Plugin version:` / `插件版本：` label followed by a clickable
  `@lujianjun19/dsh-llm-github-copilot vX.Y.Z` link that opens the corresponding
  GitHub Releases tag page. The version is injected at build time from
  `package.json` — no runtime API calls are needed.

## [0.3.8] - 2026-08-19

### Changed

- Extracted `BlockStream` reducer shared by both SSE translators; eliminates
  duplicate block-accumulator logic between the chat-completions and Responses
  API paths. `BlockStream` and `translate` are now exported for direct testing.
- Introduced `WireProtocol` seam (`chatProtocol` / `responsesProtocol` /
  `selectProtocol`) in `07-wire-protocol.js`; the three independent
  `useResponses` ternaries in `request()` are replaced by a single protocol
  object.
- Centralized chat-completions reasoning-field names in `chatReasoningFrom()`;
  `translate()` and `traceSse()` now share a single field list.
- Unified empty-response rule across both wire formats; error-kind finish
  reasons from the chat path now preserve their specific error message.
- Fixed reverse fragment dependency: `reasoningMetadata` / `wireReasoning`
  moved from `08-adapter.js` to `07-wire-protocol.js` so dependency direction
  matches file ordering.

## [0.3.7] - 2026-08-19

### Fixed

- **gpt-5.x dual-endpoint models (gpt-5.4, gpt-5-mini): empty Think block — reasoning hidden on `/chat/completions`**

  Models that advertise BOTH `/responses` and `/chat/completions` (currently
  `gpt-5.4` and `gpt-5-mini`) were routed to `/chat/completions`, where GitHub
  Copilot does **not** stream the reasoning text — the response reports
  `reasoning_tokens` in usage (e.g. 1792) but emits zero `reasoning_text`
  chunks, so the Think block stayed empty even though the model reasoned
  heavily. The `/responses`-only gpt-5.x models (gpt-5.4-mini, gpt-5.5,
  gpt-5.6-*) were unaffected because they already used the Responses API.

  **Fix:** the adapter now prefers `/responses` whenever a model offers it
  (`useResponses = endpoints.includes("/responses")`), instead of only when
  `/chat/completions` is absent. Verified at the wire level: on `/responses`
  with `reasoning.summary: "detailed"`, gpt-5.4 streamed 475 B of reasoning
  (87 deltas) and gpt-5-mini 1344 B (280 deltas across 3 summary parts) — both
  now drive a live Think block exactly like gpt-5.6-luna. Chat-only models
  (kimi-k3, gpt-4o, gemini-*) are unchanged.

  A diagnostic tap (`traceSse`, gated behind the `DSH_COPILOT_TRACE`
  environment variable) was added to log the reasoning events/fields each model
  emits on both wire formats; it produces no output and has zero overhead when
  the variable is unset.

- **Responses API (gpt-5.x, e.g. gpt-5.6 "luna"): Think block appeared but never updated + a stream-invariant error**

  Two distinct bugs in `translateResponses()`:

  1. **Think content "not dynamically changing".** GitHub Copilot's gpt-5.x
     `/responses` stream delivers raw reasoning as
     `response.reasoning_text.delta` (the same `reasoning_text` field naming
     already recognised for chat-completions in the Claude fix), *not* the
     `response.reasoning_summary_text.delta` variant the translator handled.
     The reasoning block was therefore opened (`block-start`) and closed
     (`block-end`) with **zero** `reasoning-delta` chunks in between — the Think
     row rendered but its content never streamed. The translator now handles
     `response.reasoning_text.delta`/`.done` alongside the summary events, and
     backfills from the terminal `.done` text when an endpoint sends no deltas.

  2. **Stream-invariant error on text output.** When a `response.output_text.delta`
     arrived without a preceding `response.content_part.added`, the old
     `ensureText()` opened a text block but emitted no `block-start`, so the
     following `text-delta` addressed a block the harness never saw open. The
     `@deepseek-ai/dsh-llm` stream invariant rejected it
     (`text delta ... requires an open text block`), throwing an `InvariantError`
     that surfaced as an error message and aborted the stream. Text block-start
     is now emitted lazily and exactly once from whichever event opens the block.

  New regression tests in `tests/responses-reasoning-stream.test.mjs` cover raw
  `reasoning_text` streaming, `.done`-only backfill, and the missing
  `content_part.added` case.

## [0.3.12] - 2026-08-18

### Fixed

- **Responses API (gpt-5.x): tool-call arguments dropped → `presenter failed for tool/call: Unexpected end of JSON input`**

  Same opaque-`item_id` mismatch as the reasoning bug, but for tool calls:
  gpt-5.x assigns a **different** id to `output_item.added`,
  `function_call_arguments.delta`, `function_call_arguments.done`, and
  `output_item.done`. Matching the tool-call block by `toolBlocks.get(item_id)`
  never hit, so **every argument delta was dropped** and the block's `arguments`
  stayed empty. The client then did `JSON.parse("")`, throwing
  `Unexpected end of JSON input` and falling back to a generic card
  (`api-proxy: presenter failed for tool/call`).

  **Fix:** `translateResponses()` now tracks the current open tool-call block by
  reference (`toolBlock`) and routes argument deltas / `.done` / close through it
  instead of the mismatched id. Verified against the live stream: the
  authoritative complete arguments arrive on `function_call_arguments.done` and
  `output_item.done`, both now correctly applied. New file
  `tests/responses-toolcall-stream.test.mjs` adds 4 regression tests.

## [0.3.11] - 2026-08-18

### Changed

- **Responses API (gpt-5.x): use `reasoning.summary: "detailed"` instead of `"concise"`**

  With `"concise"`, GitHub Copilot's gpt-5.x emits only a single one-line title
  per reasoning step (e.g. `**Checking user input relevance**`, ~25-34 chars),
  which made the Think block look like it was "stuck" after one short line even
  though the block-start/delta/block-end cycle was completing correctly.
  `"detailed"` yields multi-sentence summaries per step, so the Think block now
  shows substantive reasoning content.

  Diagnosed via event-stream tracing: each reasoning segment correctly produced
  `block-start → reasoning-delta → block-end`; the perceived "stuck" state was
  purely the one-line concise summary, not a streaming bug.

## [0.3.10] - 2026-08-18

### Fixed

- **Responses API (gpt-5.x): Think block stuck after first segment — reasoning routed by mismatched opaque `item_id`**

  GitHub Copilot's gpt-5.x (`/responses`) stream assigns a **different** opaque
  `item_id` to every reasoning event: `output_item.added`,
  `reasoning_summary_part.added`, `reasoning_summary_text.delta`, and
  `output_item.done` each carry a distinct encrypted token. The translator
  matched reasoning blocks by `reasoningBlocks.get(item_id)`, which therefore
  never hit:

  - `output_item.done` could not find the block, so `block-end` was never
    emitted — the Think row stayed "streaming" forever (appeared stuck), and
  - later reasoning segments fell back to the first still-open block via
    `order.find`, corrupting multi-segment display.

  **Fix:** `translateResponses()` now tracks the current open reasoning block by
  reference (`reasoningBlock`) instead of by id. Reasoning items are sequential
  and non-overlapping, so a single reference routes every delta and closes the
  block reliably. Multiple summary parts within one item are separated by a
  blank line. New file `tests/responses-reasoning-stream.test.mjs` adds 6
  regression tests replaying the mismatched-id event pattern.

  `translateResponses` is now exported from `lib/index.js` for testing.

## [0.3.9] - 2026-08-18

### Fixed

- **Responses API (GPT-5.x): Think block never appeared — missing `summary` field**

  The Responses API only emits `response.reasoning_summary_text.delta` streaming
  events when the request includes `reasoning.summary`. Without it the stream
  carries no reasoning content regardless of effort level, so the Think block
  never appeared in the UI.

  **Fix:** `serializeResponsesRequest()` now always includes
  `reasoning: { summary: "concise" }` when the model declares reasoning
  capability (`supportsReasoning`), even when no explicit effort is selected.
  When an effort is selected it is included alongside `summary`.

## [0.3.8] - 2026-08-18

### Fixed

- **Chat-completions: Claude `reasoning_text` delta field not recognised**

  GitHub Copilot proxies Claude's thinking content using the field name
  `reasoning_text` in streaming deltas, while the adapter only checked
  `reasoning_content` and `reasoning`.  As a result no `reasoning-delta`
  chunks were emitted and the Think block never appeared in the UI.

  **Fix:** `translate()` in `04-sse-translate.js` now checks
  `reasoning_text` as the second candidate (after `reasoning_content`,
  before `reasoning`), matching the actual field name GitHub Copilot uses.

  `serializeAssistant()` also serialises prior reasoning turns under both
  `reasoning_content` and `reasoning_text` for round-trip compatibility.

## [0.3.7] - 2026-08-18

### Fixed

- **Responses API: tool calls serialized as top-level `function_call` items**
  ([#bug](https://github.com/lujianjun19/dsh-llm-github-copilot))

  When a conversation contained a prior assistant tool call (i.e. any second+
  turn using a tool), the adapter placed tool calls inside the assistant
  message's `content` array with `type: "output_tool_call"`.  The Responses API
  rejects this with:

  > "Invalid value: 'output_tool_call'. Supported values are: 'output_text', …"

  **Root cause:** `OutputMessageContent` only accepts `output_text` and
  `refusal`.  Tool calls must be top-level `input[]` items with
  `type: "function_call"`, not nested inside any message.

  **Fix:** `serializeResponsesMessages()` now emits each tool call as an
  independent top-level `{ type: "function_call", id, call_id, name, arguments
  }` item and omits the assistant `message` item entirely when the turn
  contains only tool calls (no text).

  Only the gpt-5.x family is affected (models routed through `/responses`).
  Chat-Completions models (gpt-4.x, claude, gemini, …) are unaffected.

  5 new regression tests added to `vision-responses-serialize.test.mjs`.

## [0.3.6] - 2026-08-18

### Fixed

- Remove `bundledDependencies` 2014 it caused `github:` source installs to skip
  installing runtime deps (pnpm treats bundled deps as already present).
  All three install paths now work correctly: `npm run deploy`, `npm publish`,
  and `dsh plugin add github:`.


## [0.3.5] - 2026-08-18

### Fixed

- `client.js` module id was still `@deepseek-ai/dsh-llm-github-copilot`; updated
  to `@lujianjun19/dsh-llm-github-copilot` to match the installed package name.
  DSH rejected the bundle at browser startup with "loaded without registering".

## [0.3.4] - 2026-08-18

### Fixed

- Include `cordis.patch.yml` in `package.json` `files` and `scripts/deploy.mjs`
  `releaseEntries`. When installed via `dsh plugin add github:...`, DSH loads
  the package as a bundle and requires the file declared by `dsh.bundle.patch`
  to be present — it was missing and caused a boot-time `ENOENT` error.

## [0.3.3] - 2026-08-18

### Changed

- Replace `vendor/undici` with a proper npm `dependency`; `deploy.mjs` now
  bundles runtime deps from local `node_modules/` instead of a hand-copied
  vendor tree. `bundledDependencies` ensures the same packages are included
  in the npm publish tarball.
- Fix `deploy.mjs` release entries: swap removed `INSTALL.md` for `README.zh.md`.

## [0.3.2] - 2026-08-18

### Changed

- Merge INSTALL content into README and remove standalone INSTALL files.
- Remove debug step from release workflow.

## [0.3.1] - 2026-08-17

### Changed

- Switch to npm Trusted Publishing (OIDC) — no long-lived token required for CI/CD publish.
- Fix repository.url format in package.json to match GitHub URL exactly.
- Add package-lock.json for reproducible CI installs.

## [0.3.0] - 2026-08-17

### Added

- **Vision model support (Workflow A)**: Dynamic discovery of GitHub Copilot models with `capabilities.supports.vision === true`.
- `readModelsListing()` now parses vision limits (`max_prompt_image_size`, `max_prompt_images`, `supported_media_types`) from `/models` into a structured `vision` field per catalog entry.
- Models with `supports.vision === true` are declared with `inputModalities: ['text', 'image']`; all others remain `['text']`. No name-based inference.
- New `src/host/04-attachment-resolver.js`: `createImageResolver()` reads images from the DSH `AttachmentStore`, validates MIME type, byte size, and per-request unique image count against model-level limits, and produces Base64 data URIs for Provider wire payloads.
- `serializeRequest()` (Chat Completions) is now async and supports `image_url` content parts for user messages; pure-text messages retain the string `content` shape for provider-cache compatibility.
- `serializeResponsesRequest()` (Responses API) is now async and supports `input_image` items for user messages.
- System, assistant, and tool-result positions reject image content with explicit `UNSUPPORTED_CONTENT` errors.
- The adapter's `request()` method performs an image pre-flight check: model modality gate → attachment-service presence → per-resolver MIME/size/count validation.
- `resolveAttachments: () => ctx.get('attachments')` added to the adapter config in `apply()`; the attachment service is resolved lazily only when a request contains images.
- 47 new unit tests across `vision-catalog`, `vision-chat-serialize`, `vision-responses-serialize`, and `vision-adapter` test files.

### Changed

- `modelInfo()` now reads `model.inputModalities ?? ["text"]` instead of hardcoding `["text"]`.
- `resolveModel()` fallback for unconfigured models still uses `["text"]`; dynamic models use the catalog-resolved modalities.
- `serializeMessages()` and `serializeResponsesMessages()` are now async.
- Additional exports for internal testing: `readModelsListing`, `createImageResolver`, `serializeRequest`, `serializeResponsesRequest`.

## [0.2.1] - 2026-08-17

### Added

- Self-contained implementation handoff for Copilot vision support and the separate document-reading tool.
- Release packaging and deployment of repository governance and design documents.

## [0.2.0] - 2026-08-17

### Added

- GitHub OAuth device-flow login, status, and logout commands.
- Harness-styled GitHub Copilot Settings page with English and Chinese localization.
- Automatic login-dialog close after OAuth credential commit.
- Automatic model-directory refresh after credential changes.
- Logout confirmation through the Harness popup and risk-confirmation components.
- GitHub Copilot Settings navigation icon.
- Deterministic source-fragment build, tests, atomic deployment, packaging, and Git workflow.

### Changed

- Unauthenticated and failed-auth catalogs no longer advertise unusable fallback models.
- Source ownership moved from the live DSH profile to this repository.
