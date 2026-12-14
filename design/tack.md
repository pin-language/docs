# Tack — the web framework for Pin

**Status (2026-11-09):** **M1–M6 built** in github.com/pin-language/tack (package `tack.pn`, the `tack`
command, `examples/shop`, CI on Linux and macOS); needs Pin from `next`. Prerequisites P1–P5 are built
(table below); Tack runs on SQLite or PostgreSQL (see "PostgreSQL as built"). Open questions for the owner are
in the last section.

### M1 as built (decisions made while building; they change the text below where it differs)
- **The generator is in the `tack` command, not in the Pin compiler** (answers Q2 for M1): it reads `routes/`
  with pinac's parser and writes `_tack_app.pn` / `_tack_main.pn` / `_tack_test.pn` as plain Pin. The only
  compiler changes: `[name]` parts in import paths, and `Error` as a type in modules. Compile errors still
  point at the route files.
- Return types: `string` → 200 as is, class/list/map → 200 `json_encode`, `void` → 204, `tack::Res` → as
  chosen. A thrown 4xx → `{"error": message}`; anything else is thrown on to the server (500, message logged).
- T9 tests without a port need no runtime change: tests call the generated `app::get/post/...`, which run
  the dispatcher with headers from the test (`tack::Req` reads real headers only in a live server).
- Not in M1: guards (every route is public until M3 — T4's deny-by-default arrives with them), `HEAD` /
  `OPTIONS` (405), CORS settings, `stream`, deadlines, OpenAPI/MCP. Path values are not percent-decoded.
- **M3 as built:** T4 as written — `_guard.pn` per folder, nearest wins, a route no guard covers does not
  build, the guard's return type is what a route may ask for (asking for another folder's type does not
  build). The guard runs before any value is read (401 before 400). `tack::api_key()` (unset or < 16 chars →
  500, never open), sessions in SQLite storing only SHA-256 of a 256-bit token, expiry by SQLite's clock (Pin
  has none). Not yet: cookies, CSRF, rate limits.
- **M2 as built:** `tack openapi`, `build/openapi.json`, `GET /_tack/openapi.json` behind the root guard; the
  input schema follows json_decode (constructor parameters, defaults optional, `additionalProperties:
  false`), the output schema follows json_encode (public properties); security is read from the guard's
  source (`tack::api_key` → apiKey header, sessions → bearer). Validated in CI with openapi-spec-validator.
- **M6 as built:** opt-in `{"mcp": true}` in tack.json (Q4 answered: off by default). Streamable HTTP at
  `POST /_tack/mcp` (2025-06-18 / 2025-03-26, JSON answers, no SSE stream, no sessions), behind the root
  guard. Tools come from the OpenAPI document (one per operation, body under `body`, `$defs` inlined);
  `tools/call` re-enters the dispatcher with the caller's headers, so guards apply per tool; 4xx/5xx →
  `isError: true` with the route's message. `Origin` refused unless listed (DNS rebinding). Checked in CI with
  the official MCP Python SDK. tack.json may set `"name"`. Needed Pin's new `rawurlencode()`.
- **M4 (first half) as built:** T5 — `stream()` returns the topic; `Accept: text/event-stream` selects it when
  the file also has `get()`; stream-only files answer 406 without it; in tests a stream answers its topic.
  Deadlines (T6) built afterwards: Pin's new `request_deadline(ms)` puts the request on its thread's list and
  the worker loop cancels it on time (the client-left path), waits fail with 504 and the answer is 504;
  Tack calls it from a route's or a folder guard's `deadline(): int`.
- **M5 as built:** without compiler changes — the `tack` command finds every `db_exec` / `db_query` / `db_json`
  whose SQL is literal in the routes and their local modules and prepares it (`EXPLAIN`) against
  `migrations/*.sql` in an in-memory SQLite; also checks `?` against a literal value list. Migrations run at
  start (table `tack_migrations`) and with `tack migrate`. Not built from T7: checks of SQL assembled in variables
  (`db_all` / `db_one` were built later, see below).
- **PostgreSQL as built (2026-11-09)** (answers T7's last point): `{"database": {"env": "DATABASE_URL"}}` in
  tack.json — the URL stays in the environment (Pin's G7). Decisions:
  - **Checked on a real server, not with a SQL parser:** `tack check` connects with libpq (ctypes; the library
    Pin loads), and in one transaction makes a schema, applies the migrations and `PQprepare`s every SQL
    literal (with `?` rewritten to `$n` as Pin does), then rolls back: nothing is written, so a development
    database is safe to use. PostgreSQL's planner checks types too (`text = integer`), which SQLite cannot.
    No server: an error that names the variable; `TACK_NO_SQL_CHECK=1` builds without the check (said on
    stderr). `TACK_CHECK_DATABASE` overrides the URL.
  - `db_last_id()` in a PostgreSQL project is a build error (Pin's compiler cannot see the URL; tack can):
    `INSERT ... RETURNING id`.
  - `tack test`: a new schema per run (`PGOPTIONS=-c search_path=...`, read by libpq), dropped afterwards;
    a URL with `options=` is refused, because it would override that and the tests would run in the app's schema.
  - Migrations at start: one transaction per file holding `pg_advisory_xact_lock` (a transaction lock, allowed
    by the pool rule K4), so copies of the app starting together apply each file once (tested with two).
    Statements are split at `;` outside quotes, comments and `$$` bodies.
  - Sessions used SQLite's `strftime('%s','now')`; they now use Pin's new `time()` (Unix seconds as a
    parameter), the same SQL on both. Columns `BIGINT` (existing SQLite tables keep working).
  - Tests: `tests/pg/notes` (sessions, `RETURNING`, `ON CONFLICT`, a G6 filter, a SQL function) and
    `tests/pg/bad/*`, run when `TACK_TEST_POSTGRES` is set — CI on Linux (service container) and macOS (Homebrew).
- **Cookies, CSRF, rate limits as built (2026-11-09):** decisions — (1) one session table for both kinds of
  client: the token goes as `Authorization: Bearer` or as the cookie `tack_session` (HttpOnly, Secure,
  SameSite=Lax), Bearer first. (2) CSRF by checking where the request comes from instead of a second token (OWASP's
  "verify origin" defence plus SameSite): a cookie-only request that is not GET/HEAD needs `Sec-Fetch-Site:
  same-origin` (or `none`) or an `Origin` equal to `Host`; otherwise 403. No token to store or render, nothing
  to forget in a form; Bearer requests are not affected (browsers never add them). (3) `rate_limit($db, $key,
  $max, $window_seconds)` counts in the app's database with one upsert (`ON CONFLICT ... DO UPDATE ...
  RETURNING n`, the same SQL on SQLite 3.35+ and PostgreSQL), because Pin has no globals and the count must be
  shared by threads and copies of the app; fixed windows, 429. Client IP built after (`tack::client_ip()`: Pin's
  `request_ip()`, and `X-Forwarded-For` only from a proxy on 127.0.0.1 / ::1). `Retry-After` on the 429 built too. The shop example limits `/login` to 5 a minute per email and
  sets the cookie; its tests cover the cookie, both CSRF refusals and the 429.
- **`db_all` / `db_one` as built (2026-11-09)** (the rest of T7): `list<C> $xs = db_all($db, $sql, $ps)`,
  `?C $x = db_one(...)`, the class from where the value goes (like `json_decode`). Built on `db_json` and the
  class's generated JSON reader, so no new reader code and the same rules (constructor parameters, `?T` and
  defaults may be missing). A row that does not fit **panics** (500): it is the program's bug, not the client's.
  `tack check` gets the column names from the database (SQLite: running the SELECT on the empty migrated
  schema; PostgreSQL: `PQdescribePrepared`, nothing runs) and compares them with the class when the call's
  value goes into a declared variable or a `return`: a missing needed column or an extra column is a build
  error at its line. Examples: shop `GET /products/{id}`, notes `GET /notes/{id}`.
- **Fresh-agent test 2 (Sonnet, README + AI guide only, 2026-11-09):** a blog API with sign-up / login (cookie and
  token), rate limits per email and per client IP, `db_one` into a class, an author-only DELETE with the CSRF
  check, and tests for each. No compile errors at all; 7/7 tests after fixing an off-by-one in its own test (it
  had not counted an earlier login against the limit). README gaps it named were fixed: test headers, one test
  database per run, public and signed-in methods on one path, the UNIQUE → 409 pattern, quoting `[id]` paths.
- Speed gate, measured: `GET /` through Tack 221k–277k req/s vs a hand-written `serve()` 220k–260k (M2, load
  generator on the same machine): no difference beyond the noise.

## Prerequisites (in the language, before Tack)

The review of this draft found that Tack would be fast only in hello-world: the language is missing parts
every web app needs, framework or not.

| # | what | why it blocks Tack |
|---|---|---|
| P1 | **resources that outlive a request** ([pool.md](pool.md)) — **built** (SQLite, 2026-10-26) | no globals means a new connection per request; fine for SQLite, far too slow for PostgreSQL |
| P2 | `json_decode` into a class — **built** (2026-10-26) | T3 validation, T8 typed client calls, class return values |
| P3 | `null` (null.md) and parameter defaults — **built** (defaults 2026-10-26; null steps 1–5 2026-11-08/09) | optional query values and JSON fields (defaults cover these now) |
| P4 | PostgreSQL on the pool, plus a safe way to build queries with optional filters and sorting — **built** (2026-11-08, [postgres.md](postgres.md)); in Tack 2026-11-09 | the literal-SQL rule allows no search/filter endpoints today; T7's build-time check covered only SQLite (now both) |
| P5 | crypto built-ins (random tokens, sha256/HMAC, password hashing) — **built** (2026-10-26) | real auth (T4); packages cannot contain C |

Then build **M1 only** and use it for one real app before deciding which of M2–M6 to build.

Decision rule: memory safety > speed > clarity > looking like PHP.
Main users are AI coding agents: every rule below is chosen so that a mistake is a **build error with the fix
in the message**, not a bug found in production.

## Why

`serve(8080, "handle")` plus `if ($route == ...)` works, but every app re-writes the same parts and an agent
can get each of them wrong: routing and 404/405, reading path and query values, checking request bodies,
remembering auth on every route, SSE details (resume, ping, client left), timeouts across parallel calls.
Tack does these once, mostly **at build time**, so the running program is the same kind of code a person
would write by hand.

Where it lives (HANDOFF §4b): the framework is a Pin package (`github.com/pin-language/tack`, Pin source
only). The parts that must run at build time — reading `routes/` and `migrations/`, the checks — are in the
`pin` compiler, because a package cannot take part in compiling. See open question Q2.

## Compared with other frameworks (from memory, not re-checked against their current docs)

| | routes declared by | validation | auth | test client | OpenAPI | ORM |
|---|---|---|---|---|---|---|
| Laravel (PHP) | route file → controller | Form Request | middleware | built in | package | Eloquent |
| Next.js (JS) | **files** | none (zod) | one `middleware.ts` | none | none | none |
| FastAPI (Python) | decorators | **from type hints** | `Depends()` | built in | **built in** | none |
| Django (Python) | `urls.py` | forms / DRF | middleware | built in | DRF + package | built in |
| Go net/http 1.22 | `"GET /users/{id}"` strings | none | wrap handlers | `httptest` | none | none |
| Gin (Go) | `r.GET` | struct tags | middleware | `httptest` | swaggo | none |
| Axum (Rust) | builder | **from types** | tower | by hand | utoipa | none |
| **Tack** | **files** | **from types + constructor** | **folder guards, deny by default** | built in | built in | none: SQL checked at build |

Tack takes file routing from Next.js and "types are the validation and the API description" from
FastAPI/Axum. Do not claim it is the first to combine them without searching.

## Install and commands

```bash
curl -fsSL https://raw.githubusercontent.com/pin-language/tack/HEAD/install.sh | sh   # Pin + the `tack` command
tack new myapi                                                                     # project; Tack locked in pin.lock
```

Like Laravel: one install per machine (Pin, as Herd/php.new install PHP), the framework itself per project
(as `vendor/laravel/framework` + `composer.lock`), so projects on one machine can use different Tack versions.
Pin's own `install.sh` stays for programs without Tack.

| command | does |
|---|---|
| `tack new <dir>` | project skeleton: `routes/_guard.pn`, `routes/health.pn`, `migrations/001_init.sql`, `pin.lock` |
| `tack dev` | build + run, rebuild when a file changes *(later)* |
| `tack build` | one native binary, plus `build/openapi.json` |
| `tack routes` | table: method, path, file, guard, deadline |
| `tack test` | runs `tests/*.pn` with the in-process client (T9) |
| `tack migrate` | applies `migrations/*.sql` not yet applied |

`tack` is a thin wrapper over `pin`. The Tack package states the lowest Pin version it needs; an older Pin
stops with "Tack x.y needs Pin ≥ a.b: run …" (pin.lock cannot express this yet).

## Rules

### T1 — a file is a route

```
routes/
  _guard.pn               guard for everything below (T4)
  health.pn               /health
  users/index.pn          /users
  users/[id].pn           /users/{id}
  users/new.pn            /users/new           (a fixed segment beats [id])
  orders/[id]/items.pn    /orders/{id}/items
  files/[...rest].pn      /files/{rest...}      (catch-all, the rest of the path)
```

- A route file exports functions named after methods: `get post put patch delete`, and `stream` (T5).
  Other exported names are a build error; helpers stay unexported.
- Matching order per segment: fixed name, then `[param]`, then `[...rest]`. Two files that can match the same
  path with the same rank (`[id].pn` and `[slug].pn` in one folder) are a build error.
- A path that matches no file: **404**. A file without that method: **405** with an `Allow` header.
  `HEAD` is answered from `get`. `OPTIONS` is answered by Tack (CORS, T4).
- A trailing slash is not stripped: `GET /users/` answers 308 to `/users`; other methods get 404.
- The build turns the tree into one generated `handle()` (segment by segment, not a long if-chain) and calls
  `serve()` with it. The generated file is kept in `build/` for reading; `tack routes` prints the table.

### T2 — you get what the parameters ask for, and pay only for that

The generated code reads the handler's parameters and passes only those:

| parameter | comes from | when it does not fit |
|---|---|---|
| `int $id`, `string $slug` named like a `[param]` | the path | `int` that does not parse → 400 |
| `int $limit`, `string $q`, … not in the path | the query string | missing or not an `int` → 400 |
| one class that is not the guard's type, e.g. `OrderInput $in` | the JSON body (T3) | 400 naming the field |
| the guard's type, e.g. `User $me` | the guard (T4) | the guard's own error (401/403) |
| `tack::Req $req` | the raw request: method, path, headers, query, body text | — |

- A `[param]` with no parameter of that name is fine (not read); a parameter that fits no row is a build error.
- Optional query values need parameter defaults, which Pin does not have yet; until then read them from
  `tack::Req` (`$req->query_has("limit")`).
- Return `string` (sent as it is), or a class / list / map (sent through `json_encode`; also gives the
  OpenAPI response type). Status: `http_status()`, or `throw error(code, msg)` from a `throws` handler.

```php
// routes/users/[id].pn
export function get(int $id, User $me): UserView throws {
    $db = db_open("app.db");
    return try users::view($db, $id);
}
```

### T3 — validation: decode into a class, rules in its constructor

```php
class OrderInput {
    public function __construct(public string $item, public int $qty) throws {
        if ($qty < 1 || $qty > 100) { throw error(400, "qty must be 1-100"); }
        if (strlen($item) == 0 || strlen($item) > 200) { throw error(400, "item must be 1-200 bytes"); }
    }
}
// routes/orders/index.pn
export function post(User $me, OrderInput $in): string throws { ... }
```

- Layer 1, generated: JSON → class. A missing field, a wrong type or an **unknown field** answers 400 with
  `{"error":"...","field":"qty"}`. Fields map to constructor parameters by name and the object is made with
  `try new`; a class without a constructor gets its properties filled.
- Layer 2, written by hand: business rules in `__construct ... throws` (already in Pin). Holding an
  `OrderInput` means it passed: there is no "forgot to validate" path.
- The first error is reported (a list of all field errors: later). Body size and UTF-8 limits stay in the
  server (0.6.0 limits; strings.md for UTF-8).
- The same decoder reads JSON from other servers: `$u = try tack::get_json($url, [], 2000)` into a typed
  variable `UserDto $u` (T8).

### T4 — guards per folder, deny by default

```php
// routes/_guard.pn — every route below needs a signed-in user
export function guard(tack::Req $r): User throws { return try auth::user($r); }

// routes/public/_guard.pn — public on purpose
export function guard(tack::Req $r): tack::Anon { return new tack::Anon(); }
```

- Every route is under at least one `_guard.pn`; **the root one is required** (missing = build error). A
  public route is one whose guard says so in code.
- The nearest `_guard.pn` up the tree runs, only that one. To build on another guard, call it: guards are
  one line that calls ordinary functions in a normal module (`auth::user`, `auth::admin`). No hidden chain.
- A handler asking for a type its guard does not return is a build error; not asking is fine (the guard
  still runs). `tack routes` shows the guard of each route.
- Cross-cutting settings are data, not code: CORS origins, request body limit, log format in `tack.json`.
- Auth helpers in the package: API keys (works today) and **session tokens kept in SQLite** (revocable;
  preferred over JWT: no algorithm choice to get wrong). A signed token checked without the database (HMAC)
  is an option for routes where the per-request SQLite lookup is too slow. Both need new built-ins (below).

### T5 — realtime: `stream` routes

```php
// routes/rooms/[room].pn
export function post(string $room, User $me, ChatInput $in): string throws {
    tack::emit("room:$room", json_encode($in));
    return "{\"ok\":true}";
}
export function stream(string $room, User $me): string {
    return "room:$room";                          // the Hub topic to follow
}
```

- `stream` answers `GET` when the request has `Accept: text/event-stream` (otherwise `get`, or 406).
- Tack does the rest: `sse_start`, `hub_resume` from `Last-Event-ID`, `sse_send_id` with `hub_last_id`, a
  ping comment when nothing came for 25 s, return when the client leaves (499). The guard runs first.
- `tack::emit($topic, $text)` is `hub_publish`. `tack::emit_saved($db, $topic, $text)` *(later)* also writes
  the event to SQLite, and a resume older than the Hub's 100 kept messages reads from there.

### T6 — a deadline for the whole request

```php
// routes/dashboard.pn
export function deadline(): int { return 300; }   // ms; may also be in a folder's _guard.pn
export function get(User $me): string throws {
    $a = go api::orders($me->id);
    $b = go api::stock();
    $o = try await $a;
    $s = try await $b catch ($e) { "[]"; };        // slow or failed: carry on without it
    ...
}
```

- When the time is up the request is cancelled the same way as when the client leaves (the server already
  sets `cancelled` and wakes the request's tasks): every wait (`await`, `sleep_ms`, `hub_next`, `http_*`,
  `run`) fails, pending tasks are cancelled, the answer is 504.
- No context parameter to pass around (Go's `ctx`): tasks are structured, so they all belong to the request.
- Limit: cancelling happens only at waits (concurrency.md C6); a long computing loop runs until its next wait.

### T7 — no ORM; SQL checked at build time

```
migrations/001_users.sql
migrations/002_orders.sql
```
```php
list<User> $us = try db_all($db, "SELECT id, name FROM users WHERE team = ?", [$team]);
User $u = try db_one($db, "SELECT id, name FROM users WHERE id = ?", [strval($id)]);   // none → 404
```

- An ORM is not a fit: lazy relations hide queries (N+1) and do not sit well with ownership (objects move),
  and Pin's literal-SQL rule (no injection) already makes SQL the safe path. Agents write SQL well.
- At build time the compiler applies every migration to an in-memory SQLite (Python's `sqlite3`, no extra
  package) and prepares every SQL literal: an unknown table or column, a wrong number of `?`, or selected
  columns that do not match the target class's properties are build errors.
- Prior art: sqlx (Rust) checks queries against a database at compile time; sqlc (Go) generates code from SQL.
- PostgreSQL (HANDOFF §4 item 7) is harder: checking needs a running server or a SQL parser. Decided
  2026-11-09: a running server, in a rolled-back transaction (see "PostgreSQL as built").

### T8 — the API describes itself: OpenAPI and MCP

- From T1–T3 the build knows every route, its parameters, body class and return type. `tack build` writes
  `build/openapi.json`; the app serves it at `/_tack/openapi.json` (behind the root guard).
- **MCP** *(opt-in, `"mcp": true` in tack.json)*: the same data becomes MCP tools served over HTTP at
  `/_tack/mcp`, e.g. `POST /orders` → tool `create_order {item: string, qty: int}`. An API written with Tack
  is a tool for AI agents without extra code. Guards apply. Builds on the stdio package `pin-language/mcp`.
- Typed client calls: `tack::get_json` / `tack::post_json` decode answers with the T3 decoder.

### T9 — testing without a port

```php
// tests/orders.pn
$r = try tack::test("POST", "/orders", ["Authorization" => "Bearer t1"], "{\"item\":\"cake\",\"qty\":2}");
if ($r->status != 201) { throw error(1, "POST /orders: want 201, got " . $r->status . ": " . $r->body); }
```

- `tack::test` calls the generated `handle()` in the same process with a made-up request: no server, no
  port, so agents can run it inside their `pin check` loop.
- Needs runtime support for a request that did not come from a socket (headers, status, response headers).

### T10 — workers and jobs *(later)*

Pin has no fire-and-forget tasks (structured on purpose), so no "dispatch a job and return". Instead: the
job goes into a SQLite table plus `tack::emit("jobs", $id)`; a worker is a separate Pin program that follows
`/_tack/jobs` with `http_stream` and reconnects with `stream_last_id`, running jobs in parallel with `go`.

## Speed

The rule: if a feature makes the scores drop, cut it first.

- Zero run-time cost: reading `routes/`, guard coverage, SQL checks, OpenAPI/MCP schemas — all at build time.
  (Laravel without Octane boots the framework on every request; Tack has nothing to boot.)
- Small: segment matching, parsing path values, one timer per request for routes with a deadline.
- Decoding a body once may be faster than today's `json_string($body, "k")` per field. Not measured.
- The real costs are the app's choices (a SQLite session lookup per request, `emit_saved` writes).
- **Gate in Tack's CI:** `GET /hello` and `GET /users/{id}` through Tack vs the same code with plain `serve()`:
  at most 5% slower, or no release. Nothing is measured yet; 5% is a starting value.

## What Pin needs

| need | for | kind |
|---|---|---|
| `json_decode` into a class (generated decoder per class, like the `json:` encoders) | T3, T8 | compiler |
| read `routes/`, generate `handle()`, check guards and parameters | T1, T2, T4 | compiler / `pin` CLI |
| apply migrations and prepare SQL literals at build time; `db_all` / `db_one` into classes | T7 | compiler |
| request deadline that cancels like a client leaving | T6 | runtime |
| a request not from a socket | T9 | runtime |
| `random_token()`, `sha256()`, `hmac_sha256()`, `password_hash()` / `password_verify()` | T4 | built-ins (C) |
| "needs Pin ≥ x" in a package | install | `pin get` / pin.lock |
| `tack` command and `install.sh` | install | tack repo |

## Error messages (examples of the style)

```
routes/users/[id].pn:3: parameter $uid matches nothing: the path has {id}, the guard gives User. Rename it to $id?
routes/admin/stats.pn: no _guard.pn covers this route. Add routes/_guard.pn (every route needs one;
  for a public route write a guard that returns tack::Anon)
routes/orders/index.pn:7: SQL: no column "qyt" in table orders (columns: id, item, qty)
routes/a/[id].pn and routes/a/[slug].pn match the same paths: keep one
```

## Laravel style (L1, built 2026-12-13)

**Why.** Laravel announced "Laravel for Rust" (first public beta, 1 Dec 2026, on Axum/Tokio; Laravel's own
benchmark on its own cloud claims 18× Laravel PHP's throughput). It brings Laravel's conventions to people who
learn Rust. Pin's position: the same conventions **without learning a new language**, since Pin already reads
like PHP. Owner's decision (2026-12-13, option A): give Tack a Laravel-shaped surface on top of what it has,
not a port of Laravel. A port (option B) would need inheritance, interfaces and global state in the language,
against memory safety > speed > clarity.

**What a Laravel developer finds** (`tack new myapi --laravel [--pg]`):

| Laravel | Tack (Laravel style) |
|---|---|
| `routes/api.php` (prefix `/api`), `routes/web.php` | `routes/api.pn` (prefix `/api`), `routes/web.pn` — the same `Route::` lines |
| `Route::get('/p/{id}', [C::class, 'show'])`, `C::show(...)`, `'C@show'` | the same |
| `Route::middleware('auth')->prefix('x')->name('x.')->group(function () {...})` | the same; one middleware per group, the inner one applies |
| `Route::apiResource('posts', C::class)->only([...])/->except([...])` | the same; `{post}` (singular), only the actions the controller exports |
| `->where('path', '.*')`, `->name('...')` | the same (`.*` only: types come from the parameter) |
| `app/Http/Controllers/PostController.php` class | `app/Http/Controllers/PostController.pn`: exported functions |
| FormRequest + `rules()` | `app/Http/Requests/StorePostRequest.pn`: a body class whose constructor runs `tack::Validator` with Laravel's rule strings; 422 `{"message", "errors"}` as Laravel |
| Eloquent model | `app/Models/Post.pn`: class + `Post::all() / find() / findOrFail() / create() / destroy()`, `$post->save() / delete()`, SQL generated from the schema and checked at build |
| `$hidden = ['password']` | `password` / `remember_token` are left out of the class, so never in JSON |
| `auth:sanctum` | `app/Http/Middleware/Auth.pn` (token or cookie session, SHA-256 stored) |
| `php artisan make:model -m / make:controller --api --model / make:request / make:middleware / make:test / make:migration`, `route:list`, `serve`, `migrate` | `tack make:...` the same names, `tack route:list`, `tack serve`, `tack migrate` |
| `config/database.php` | `app/DB.pn` (`DB::connection()`) and `tack.json` |

**What stays Tack (on purpose):**
- **Deny by default.** A route outside a middleware group does not build; `'public'` (built in) opens routes
  on purpose. Laravel's default is public.
- **Routes are read at build time**, not run: no closures as actions, no variables, no `Route::resource`
  (HTML forms), `match` / `any` / `view` / `redirect` (each refused with what to write instead).
- **One guard per route** ("middleware" returns who is asking). New: guards are per method, so
  `GET /posts/{post}` can be public while `DELETE` needs `auth` — which file routes could not do.
- **No query builder** (yet): queries are functions in the model file with literal SQL, checked against the
  migrations when you build (a wrong column is a build error with file and line). A builder would move that
  check to run time.
- Rules: an unknown rule or a rule without its value (`max`) is a build error when the rule string is a
  literal. Types are static, so `string` / `integer` rules are no-ops and a wrong JSON type is a 400 from the
  JSON reader, not a 422.

**One language change it needed** (Pin, `resolve_type`): a module named like its class — `app/Models/Post.pn`
holding `export class Post` — gives the class as plain `Post` after `import app/Models/Post;`, while
`Post::find()` stays the module's function. Without it every model would be `Post::Post`. A local class of
the same name wins (as before).

**Nullable columns** (L2, same day): Pin's `db_*` value lists now take null items (`[$name, null]`,
`list<?string>`, `?int` / `?float` lists) as SQL NULL on SQLite and PostgreSQL, so models bind NULL directly.

**Relationships and pages** (L2): for every `x_id` column `make:model` writes `Post::whereX_id($id)`
(`whereUserId`; Laravel's `$user->posts`), and when `app/Models/X.pn` exists and does not import this model, a
`$post->x()` method (belongsTo). hasMany lives on the child's side because Pin refuses import cycles (User
importing Post importing User). `Post::paginate($page, $per_page)` returns `Post::Page` in Laravel's JSON
shape (`data`, `current_page`, `per_page`, `total`, `last_page`; per_page 1–100, else 422); the generated
`index()` uses it.

**L3 (2026-12-13): queues, schedule, cache, policies, seeders, eager loading.**
- Queue in the app's database (`tack_jobs`, `tack_failed_jobs`; ids are random text so one SQL runs on SQLite
  and PostgreSQL). Claiming is one `UPDATE ... WHERE id = (SELECT ...) AND (reserved_at IS NULL OR stale)
  RETURNING`: SQLite has one writer; on PostgreSQL the second UPDATE re-checks the row after the first commits,
  so two workers never run the same job (no `SKIP LOCKED` needed). Jobs are `app/Jobs/X.pn` (class X + handle,
  tries, backoff); tack generates the dispatcher by job name, so a job that does not exist cannot be dispatched
  through `X::dispatch()`. `tack queue:work` is a generated Pin program.
- Schedule: `routes/console.pn` read at build time like routes/api.pn; frequencies become cron strings, matched
  in Pin (`tack::cron_match`, UTC). Once per minute across copies through a primary key (`tack_schedule`).
- Cache: database store (`tack_cache`), string values; `Cache::remember` takes `fn(): string throws`.
- Pin needed: `flush()` (worker logs), and a clear error for a function named like a built-in (`run`, so the
  seeder's entry is `seed()`).

**L4 (2026-12-13): views.** The owner did not want Blade; compared with what Node (JSX, EJS, Nunjucks), Go
(html/template, templ) and Rust (Askama, Maud, Tera/MiniJinja; Laravel for Rust uses Jinja) use, the owner chose
Twig/Jinja-style template files compiled at build time, like Askama (over templ/JSX-style components in .pn
files, which would need new syntax in the compiler).
- `resources/views/**/*.html`; tags `params`, `import`, `extends`/`block`, `include [with]`, `if`/`elseif`/`else`,
  `for [$k,] $v in` (+ `else` when empty), `set`; `{{ e }}` is always `htmlspecialchars(strval(e))`,
  `{{ raw(s) }}` writes a string as it is.
- tack writes `_tack_views.pn`: one function per template (`view::posts_index(...)`: tack::Res, `..._html`:
  string). Layouts are inlined into the child at build time, so a page is one function that appends to one
  string; nothing is parsed or read at run time. `{% params %}` makes the types: the generated module is compiled
  in `tack check`/`build`, and a Pin error in it is reported at the template's file and line (wrong type, null not
  checked, misspelt property, missing layout parameter, wrong include arguments: tests/bad/view_*).
- A tag (or comment) alone on its line leaves nothing behind; a tag inside a line leaves the line alone
  (Mustache's "standalone" rule; Jinja needs trim_blocks + lstrip_blocks for the same).
- Not built: filters (`|upper` — call the function: `{{ strtoupper($x) }}`), macros, auto-escaping by context
  (inside `<script>` or a URL attribute the value is still only HTML-escaped: do not put user data there),
  template inheritance at run time.

**L5 (2026-12-13): mail, many-to-many.**
- Mail: `tack::Mail` (to, subject, html, text, from), `mail_send` / `mail_queue` (a built-in job `tack:mail`
  in the same queue) / `mail_sent`. Mailer from the environment like Laravel's .env: `log` (default, rows in
  `tack_mail_log`; what tests read) or `http` (JSON to `MAIL_URL`, Bearer `MAIL_KEY`; the shape of Resend's API
  from memory, not checked against its current docs). No SMTP: Pin has no raw sockets and TLS stays in a proxy
  (design/tls.md). The address is checked with `FILTER_VALIDATE_EMAIL` and a subject with a line break is
  refused. `tack make:mail X` writes app/Mail/X.pn (a `build()` returning tack::Mail from a view) and the
  `app/Mail.pn` facade (`Mail::send`, `Mail::queue`, `Mail::sent`).
- Many-to-many: `make:model` finds pivot tables named as in Laravel (`post_tag`: both singulars, alphabetical,
  with `post_id` and `tag_id`) and writes, on each side, `attachX` / `detachX` / `syncXs` methods and a
  `whereYId()` reader joined through the pivot. Neither model imports the other (Pin modules cannot import in a
  cycle), so both sides get them. attach is `INSERT ... SELECT ... WHERE NOT EXISTS` (no duplicate without
  needing a unique key; `CAST(? AS BIGINT)` because PostgreSQL cannot type bare parameters there); sync is a
  delete of the others then attaches: two statements, not a transaction. A pivot with a required column other
  than the two ids and int timestamps gets no attach (write your own).

**L6 (2026-12-13): password reset, e-mail verification, query builder, factories.**
- One-time tokens (`tack::onetime_create/use`, table `tack_tokens`): random, only the SHA-256 stored, one purpose,
  expiry, used up by one `DELETE ... RETURNING` (two requests with the same link cannot both pass). A new token
  for the same user and purpose replaces the old one.
- forgot-password answers the same for unknown addresses (Laravel says "We can't find a user with that email
  address"; we chose not to tell who is registered), rate-limited per IP and per address; reset ends every
  session (`session_end_all`). Verification: `email_verified_at` in the skeleton's users table, a 24-hour link
  mailed at sign-up, the `verified` middleware. Links use `APP_URL`.
- Query builder: Pin refuses SQL built from anything but literals (design G6), so a builder that takes column
  names at run time cannot exist. `make:model` writes a `Query` class per model instead: a typed method per
  column and operator code, and one `rows()` method that turns the codes into SQL through if/elseif over
  literals. Values are parameters. Methods copy the query (immutable, unlike Laravel's), so a base query can be
  reused. `delete()` without a where is refused. `tack check` rejects a literal operator the builder does not know.
  The SQL fragments come from the schema when the model is made: after a schema change, `make:model --force`
  (the model's other literal SQL is checked at build and points at the change).
- Factories: `tack make:factory X` from the schema (fake values by column name; parents through their factory)
  and `tack::fake_*`. No sequences or states: edit the file.

- OR as `whereAny([query, ...])`: always parenthesised. Laravel's `orWhere` after a scope gives
  `user_id = ? AND a OR b`, which returns other users' rows; with whereAny that cannot be written.

**L7 (2026-12-13): files.** Pin strings are UTF-8 (design/strings.md ST1) and the server answers 400 to a body
that is not, so binary bytes can never be a Pin value. Files therefore split: text files come through
multipart/form-data (`tack::file`, parsed in Pin) and can be kept on the "database" disk (`tack_files`,
`Storage::put/get/download`, served as an attachment with nosniff and a sandbox CSP); binary files go from the
client straight to S3-compatible storage with presigned URLs (`tack::s3_presign`, SigV4 query auth, path-style
URLs). SigV4 chains HMACs over raw keys; PHP's raw output cannot exist under ST1, so Pin got
`hash_hmac_hex(, , )` (the key as hex). Checked: Pin's chain gives the signature of AWS's
documented presigned-URL example, and tack's URL equals an independent Python SigV4. Not checked against a live
S3/R2 (no account or MinIO in the test environment). Pin also got PHP's `\x`, octal, `\u{...}`, `\e \v \f`
escapes; one that would make a string that is not UTF-8 is a compile error.

**L8 (2026-12-13): a local disk.** The owner chose to give Pin file built-ins (design/files.md: whole text files,
`throws` with HTTP-like codes, UTF-8 only, atomic replace). `Storage` now has two disks for text files, chosen
by `FILESYSTEM_DISK` as in Laravel: `database` (the default, shared by every copy of the app) and `local`
(files under `STORAGE_ROOT`, default `storage/app`; content type from the extension). The path check got
stricter for it: no part may start with `.` (no `.env`, `.git`). Tested: examples/blog's ExportTest runs on
both disks. Binary files still go to S3/R2 only (a `.png` is not UTF-8).

**L9 (2026-12-13): related tables in the query builder.** For each table a model belongs to (an `X_id` column
whose plural is a table), the builder gets `whereXColumn`, `whereXColumnIn`, `whereXColumnNull/NotNull` and
`orderByXColumn[Desc]` for the parent's columns (not its `id`, not hidden ones, not a name the model already
uses). Laravel spells this `whereRelation('user', 'name', ...)` or an explicit `join`. Built as subqueries
(`user_id IN (SELECT id FROM users WHERE name = ?)`, `ORDER BY (SELECT name FROM users WHERE users.id =
posts.user_id)`), not as a JOIN: the SQL keeps one table in FROM, so no column becomes ambiguous, rows are never
repeated, `count()`/`delete()`/`whereAny` work unchanged, and every fragment is still a literal (G6). Two
conditions on the parent are about the same parent row because the key picks one. Not built: has-many
(`whereHas`), which would need the child model and an import cycle; many-to-many already has `whereTagId`.

**L10 (2026-12-14, owner: "do all of it, don't ask"):** `whereHasPosts()`, `whereDoesntHavePosts()` and
`whereHasPostViews(...)` on the parent's builder (subqueries on the child's `X_id`; each child condition is its
own subquery, unlike Laravel's closure). Mail: `MAIL_MAILER=smtp` through Pin's `smtp_send()` (design/smtp.md);
Tack builds the MIME (RFC 2047 subject, base64 UTF-8 parts). WebSockets: `Route::ws('/chat/{room}', [C::class,
'join'])` runs the middleware, refuses a browser `Origin` other than `APP_URL` / `WS_ALLOWED_ORIGINS` with 403,
then `ws_start()` (design/websocket.md) and the action runs the socket; examples/blog has a chat room over the Hub.

**L11 (2026-12-14): accounting.** The owner plans quotations and invoices with Tack + Next.js; a review of that
plan found two gaps. (1) Every generated model function opened its own pooled connection, so model calls inside a
transaction were not in it. Now each has an `...On($db, ...)` twin (`Post::createOn($db, ...)`,
`$post->saveOn($db)`, `->getOn($db)`), with `tack::begin / commit / rollback`; an error before `commit` rolls back
when the connection returns to the pool. Chosen over an implicit shared connection because Pin has no globals and
sharing one handle would need reference counting in the runtime. (2) Pin's `int` wraps, so money helpers fail
instead: `money_parse / format / add / sub / sum / mul / percent / tax_included` on whole minor units (VAT rounded
half away from zero); `make:model` refuses `NUMERIC` / `DECIMAL` (Pin reads them as floats). Also
`tack::next_number($db, series)` (gapless inside a transaction) and `tack::sign_url` (HMAC links with an expiry,
for a PDF service that serves what Pin strings cannot hold). Not tested: concurrent `next_number` on PostgreSQL.

**Not done (next):** `make:model` for a table without an integer `id`; WebSocket tried only with a Python
client (no browser, no proxy); SMTP only against a fake server.

**Measured (2026-12-13, pin-language/benchmarks `laravel/`, branch bench/laravel):** the same two routes,
the same JSON checked on every answer, Apple M2 with the load generator on the same machine. Pin + Tack
153.6k / 86.3k req/s (hello / one SQLite row), Laravel for Rust 0.3.0 103.8k / 53.8k: about 1.5× the
throughput and a fifth of the memory (1.8–2.5 MB vs 10.8–14.9 MB), **but a worse p99** (5.5 / 10.7 ms vs
2.2 / 3.1 ms). Cause: the client shared the 8 cores, and a Pin connection stays on one worker, so a worker the
OS deschedules holds up its connections; Tokio steals work. With the client held to 2 CPUs Pin's p99 is lower
(1.2 vs 1.5 ms, 2.1 vs 3.0 ms). Work stealing in Pin's scheduler is the open item. Laravel PHP ran only on `artisan serve` (~930 req/s at 8 connections, a
development server, not a production figure).

## Implementation order

1. **M1** — package core (`tack::Req`, errors), file routing + 404/405/308, path and query parameters,
   `tack routes`, `tack::test`, the speed gate. Enough for real apps with hand-written checks.
2. **M2** — `json_decode` into classes → body parameters, validation, class return values, OpenAPI.
3. **M3** — guards with deny-by-default; crypto built-ins; API keys and sessions.
4. **M4** — `stream` routes, request deadline.
5. **M5** — migrations and build-time SQL checks, `db_all` / `db_one`.
6. **M6** — MCP, `emit_saved`, workers, `tack dev`.

After each: tests for every feature and every new build error, ASAN/UBSAN for runtime parts, a fresh-agent
test with only the AI guide (HANDOFF §1), and the speed gate.

## Open questions for the owner

- **Q1** Deny by default (T4): every route must be under a guard, public routes say so. Strict but it closes
  the most common hole. Proposed: yes.
- **Q2** The compiler knows about `routes/` and `migrations/` (HANDOFF §4b says frameworks stay out of the
  language). Proposed: the compiler only checks and generates; Tack's code stays in the package.
- **Q3** Crypto built-ins in the language (needed for real auth; packages cannot contain C). Proposed: yes,
  a small set, from a reviewed C implementation.
- **Q4** MCP off by default (opt-in). Proposed: yes — exposing every route to agents should be a choice.
