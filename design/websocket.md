# Pin — WebSocket

**Status (built 2026-12-14, branch `feat/laravel-style`, not released):** `ws_start()`, `ws_receive($ms)` and
`ws_send($text)` inside a `serve()` handler. Decided by me under the owner's "do all of it, don't stop to ask".

Decision rule: memory safety > speed > clarity > looking like PHP.

```php
function handle(string $method, string $path, string $body): string throws {
    try ws_start();
    $t = go forward("chat");                 // a second task: Hub messages -> this client (ws_send)
    while (true) {
        $m = try ws_receive(60000) catch ($e) { break; };
        hub_publish("chat", $m);             // this client -> everyone
    }
    $n = await $t;
    return "";
}
```

## Decisions and why

1. **The handler is the connection,** as with SSE: after `ws_start()` the request stays open until the handler
   returns, then the server sends close 1000. No callbacks, no new kind of route; a WebSocket is a loop in a
   function, and the request's memory is freed the same way as any request's (panics included).
2. **Text only, UTF-8, at most 1 MB a message.** Strings are UTF-8 (strings.md ST1). A binary message closes with
   1003, text that is not UTF-8 with 1007, a bigger message with 1009, a broken frame (unmasked, reserved bits,
   a long or fragmented control frame, a continuation with nothing to continue) with 1002. The connection's
   unread input is capped at 4 MB, so a client that sends without the handler reading is dropped.
3. **One reader, many writers.** Only the handler's own task may `ws_receive()`; any task of the request may
   `ws_send()`. Tasks of a request run on one thread and switch only when they wait, so two sends never
   interleave inside a frame. Reading plus a second task fed by the Hub gives a chat room or live updates
   without locks.
4. **Ending.** A close frame from the client or the client vanishing cancels the request: every wait of its tasks
   ends with 499 (the second task's `hub_next()` returns at once). `ws_receive` timing out (504) leaves the
   socket open. A request deadline stops applying at `ws_start()`. Slow readers: 1 MB waiting to be sent fails
   `ws_send` with 503, and the server's write timeout closes the connection.
5. **No `Origin` check in the language.** Browsers send cookies with WebSockets from any site (cross-site
   WebSocket hijacking), so a handler that trusts a cookie must check `Origin`. Tack's `Route::ws()` does this
   against `APP_URL`; Pin documents it.
6. **Not built:** binary messages, permessage-deflate, subprotocols, server-side pings (send an app-level message
   if a proxy closes idle sockets), a WebSocket client.

## Tested

`tests/server/ws.pn` with a Python client in `tests/run_tests.py`: the handshake (`Sec-WebSocket-Accept`), UTF-8
text, fragments with a ping between them, 70 KB, each close code above, a client close, a plain GET (400), a chat
room over the Hub with a second task, and 200 clients vanishing mid-frame; also under ASAN + UBSan (macOS).
Not tested with a browser or behind a proxy.
