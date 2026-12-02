# Changelog

## [Unreleased]

## [0.4.1] - 2026-12-02

### Changed
- Re-vendored `EnchiladaCurl` and `EnchiladaHTTP` from Extras master (Extras#63): `curl_close()` calls dropped. The function is deprecated in PHP 8.5 and has had no effect since PHP 8.0; handles are freed when the last reference goes. Removes the per-request deprecation notices on stderr under PHP 8.5.

## [0.4.0] - 2026-10-22

### Changed
- Re-vendored the Enchilada libraries onto the merged EnchiladaCurl split (Extras master 48fc849): `EnchiladaMultiHTTP` now rides the abstract `EnchiladaCurl` base; `EnchiladaHTTP`, `EnchiladaWebSocket`, `EnchiladaMCP`, Tortilla and Comal refreshed from canonical master; Tortilla gains `OAuthCallbackHelper.php`; EnchiladaMCP gains `ElicitationRequired`, `McpComplete`, `McpPrompt` and `mcp.inc.php`

### Added
- New vendored libraries `libraries/EnchiladaCurl/` and `libraries/EnchiladaWorkerHTTP/` (from Extras HTTP/)
- `tests/enchilada-curl/`: the curl behaviour suite and `lint_curl_door.php` vendored from engineering-docs; CI runs both against `libraries/` on FreeBSD and Windows

## v0.3.5 — 2026-09-27

### Changed
- Tool and parameter descriptions compacted to cut `tools/list` size (2,931 -> 2,517 Qwen tokens); element/dialog wait defaults, `press_key` key names and the `acceptInsecureCerts`/`headless` guidance from the server instructions are now stated on the tools

## v0.3.4 — 2026-09-13

### Fixed
- Re-vendored `EnchiladaMultiHTTP`: a response body that fails JSON decoding (e.g. a proxy error page) now completes the request with an error instead of leaving the await loop spinning forever
- Re-vendored Tortilla `StdioTransport`: in-flight requests are answered before stdin EOF is honoured, and a regular-file stdin degrades to blocking mode (`server < request.json` no longer hangs)

## v0.3.3 — 2026-09-13

### Fixed
- Re-vendored Tortilla `StdioTransport` 8367bb8: bounded blocking-mode stdin read retries (`feof()` never reports true on a closed Windows pipe, which hot-looped the server)

## v0.3.2 — 2026-09-10

### Changed
- Vendored HTTP library layout moved from `libraries/HTTP/` to eponymous directories (`libraries/EnchiladaHTTP/`, `libraries/EnchiladaMultiHTTP/`) — the layout the framework autoloader resolves natively for legacy global classes (no behavior change; nothing in this project guards those loads)
- Enchilada transport split: `EnchiladaMCP` re-vendored as the slim protocol core; the stdio transport moves to the new `Enchilada\Tortilla` library with the composition root wired in `bin/selenium-mcp`. **Comal is vendored** and the transport runs in reactor mode, so per-session BiDi WebSocket streams (registered via `addStream`) keep continuous servicing — the v0.3.0 non-blocking behavior is preserved. `SessionManager` retargets to `Enchilada\Tortilla\StdioTransport` (`addStream`/`removeStream` unchanged).
- The unused legacy `libraries/EnchiladaHTTP/` directory was replaced by `libraries/HTTP/` (EnchiladaHTTP + EnchiladaMultiHTTP refreshed; the JWT/OAuth classes were never referenced by this project and are dropped).

## v0.3.1 — 2026-07-23

### Added
- Graceful lifecycle handling for IDE multi-session resilience (EnchiladaMCP re-vendor: `onReinitialize` hook, stdout write-failure detection)

## v0.3.0 — 2026-07-14

### Changed
- **WebSocket: non-blocking buffered transport** — vendored EnchiladaWebSocket rewritten with fully non-blocking buffered API. Fixes critical bug where a closed TLS fd stayed level-triggered readable, causing infinite reactor spin. Breaking API: `read()`/`readExact()`/`setBlocking()` replaced with `drain()`/`consume()`/`buffered()`/`prepend()`.
- **BiDiClient** adapted to new WebSocket API — uses `poll()` + `onMessage()` callback pattern instead of blocking `receive()`.

### Fixed
- **Concurrent browser sessions** — `SessionManager` now tracks sessions and BiDi clients per explicit `session_id` parameter. All 18 tool methods accept optional `session_id` to target a specific browser. Prevents silent session-swap corruption when multiple MCP client sessions share one stdio process.

## v0.2.1 — 2026-06-30

### Added
- MCP tool annotations (`readOnlyHint`) on read-only tools: `take_screenshot`, `get_cookies`, `diagnostics`, `get_element_text`, `get_element_attribute`. Vendored from updated EnchiladaMCP library. Lets MCP clients distinguish safe observation calls from browser-state-mutating tools.

## v0.2.0 — 2026-05-31

### BiDi Diagnostics — Now Working

The `diagnostics` tool now returns real browser console logs, JS errors, and network
activity captured via WebDriver BiDi WebSocket events.

### New Capabilities
- **`acceptInsecureCerts`** — accept invalid/self-signed TLS certificates (required for sites using private CAs)
- **`platformName`** — target a specific Grid node OS (e.g. `WINDOWS`, `UNIX`, `LINUX`, `MAC`)
- **Page load timeout** — defaults to 30s (configurable via `timeout` in instances.json), prevents indefinite hangs on unreachable hosts
- **Agent guidance** — server instructions inform agents about `acceptInsecureCerts` and `platformName` upfront; element lookup errors suggest reading `accessibility://current`

### BiDi Wiring
- Wire BiDi WebSocket connection in `start_browser` — connects automatically when the Grid returns a `webSocketUrl` capability
- Integrate BiDi stream into StdioTransport's `stream_select()` event loop for passive event capture between tool calls
- Add `drainEvents()` to BiDiClient for buffered event retrieval before returning results
- Move BiDi lifecycle management to `SessionManager` (connectBidi/disconnectBidi/getBiDiClient)
- Simplify `DiagnosticsTools` — reads BiDiClient from SessionManager directly
- Auto-disconnect BiDi on `close_session`

### Bug Fixes
- Fix RFC 6455 GUID constant in EnchiladaWebSocket (was `5AB5DC76B97E`, correct: `5AB0FAB11C10`) — fixed upstream in Enchilada Extras, re-vendored
- Handle Selenium Grid BiDi proxy not forwarding client's Sec-WebSocket-Key (proxy-tolerant `strictAccept` option added upstream)

### Verified
- Firefox + Chrome on FreeBSD and Windows Grid nodes
- Console logs, warnings, JS errors with stack traces, network responses (URL, status, MIME type)
- `clear` parameter correctly resets log buffers
- `acceptInsecureCerts` tested against private-CA sites on all 3 Grid nodes
- `platformName` routing confirmed (WINDOWS targets Windows node)

## v0.1.0 — 2026-05-31

Initial release.

### Features
- 18 MCP tools with full Selenium WebDriver coverage
- 2 resource templates (`accessibility://current`, `browser-status://current`)
- Multi-instance configuration (multiple Selenium Grid servers)
- PHAR archive distribution
- CI/CD workflows (lint, release)

### Tool Categories
- **Browser Lifecycle**: start_browser (chrome/firefox/edge/safari, headless, custom args), close_session, navigate, take_screenshot (PNG image content)
- **Element Interaction**: interact (click/doubleclick/rightclick/hover), send_keys, get_element_text, get_element_attribute, upload_file
- **Keyboard & Script**: press_key (named keys + characters), execute_script (with arguments)
- **Window/Frame/Alert**: window (list/switch/close), frame (by locator/index/default), alert (accept/dismiss/get_text/send_text)
- **Cookie Management**: add_cookie, get_cookies, delete_cookie
- **Diagnostics**: console logs, JS errors, network activity via WebDriver BiDi

### Resources
- `accessibility://current` — DOM accessibility tree snapshot (compact JSON)
- `browser-status://current` — current session status

### Infrastructure
- Enchilada Framework 3.0 with ToolResult typed returns (new `ToolResult` value object)
- EnchiladaWebSocket library — I/O-agnostic WebSocket client for BiDi (new, contributed upstream as Extras PR #14)
- php-webdriver vendored (remote Grid subset, no symfony/process dependency)
- Forgejo Actions CI + release workflows
- PHAR builder
