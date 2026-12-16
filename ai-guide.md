# Writing Pin — guide for AI coding agents

Pin 0.7. Give this file to the agent, or point it at the raw URL:
`https://raw.githubusercontent.com/pin-language/docs/HEAD/ai-guide.md`. It is complete for this version: if a feature is not
in this file, Pin does not have it yet. Pin looks like PHP 8 but is statically typed and has no garbage
collector, so a lot of PHP habits do not compile. The compiler explains each error and the fix.

## Loop

```bash
pin check --json app.pn   # one JSON line per error: {"file","line","severity","message"}; {"file","ok":true} if clean
pin run app.pn            # compile and run
pin build app.pn -o app   # native binary
```

Write → `pin check --json` → fix the reported line → repeat → `pin run`. Errors stop at the first one,
so fix and re-check. Exit code 0 = ok, 1 = compile error or run-time panic, 2 = toolchain problem.

## Program shape and output

- A program is one `.pn` file. Do not write `<?php` (it is ignored if present). Statements outside functions run from top
  to bottom; functions can be declared anywhere in the file (before or after use).
- Top-level variables are local to the top level: functions cannot see them (there are no globals).
- Print with `echo`, several values separated by commas: `echo "total: ", $t, "\n";`. Double-quoted
  strings interpolate `"$name"` and `"{$name}x"`; single-quoted strings do not. `PHP_EOL` is `"\n"`. Escapes as PHP: `\n \t \r \e \v \f \\ \$ \"`, `\x41`, octal `\101`, `\u{e9}`; escapes that would make bytes that are not UTF-8 (`"\x89"`) do not compile.
- Printing a float uses PHP's format: `380.5` → `380.5`, `380.0` → `380`, `1/3` → `0.33333333333333`.
  `json_encode` of a whole float keeps `.0` (`380.0`; PHP would print `380`). `true` prints `1`, `false` prints nothing.
- Maps keep insertion order (like PHP arrays), in `foreach` and in `json_encode`.

- Split a big program into files: `import prices;` loads `prices.pn` from the project folder (where the main
  file is — the same path from every file, no `../`); call
  `prices::price($x)`. Only `export function ...` / `export class ...` can be used from another file
  (`new prices::Item(...)`, type `prices::Item`). Imported files contain only functions, classes and imports.
  `import util/text as t;` for folders and short names. A file named like the class it exports
  (`Models/Product.pn` with `export class Product`) gives the class as plain `Product` after
  `import Models/Product;` — `new Product(...)`, `Product $p` — while `Product::find()` calls its functions.

## The rules that matter

1. **Types.** `int float bool string list<T> map<K,V> void`, plus your classes. `K` ∈ int/string; `T` and `V`
   can be any type, nested: `list<Order>`, `list<list<int>>`, `map<string,list<string>>`, `map<int,User>`.
2. **Every parameter and return type is written.** `function f(int $n, list<int> $xs): string`.
3. **A variable keeps the type of its first value**, in the whole function (two `if` branches cannot use one name
   for two types: give each its own name). Empty containers need the type: `list<int> $ids = [];`
   `map<string,int> $count = [];`
4. **Conditions are bool.** `if ($n != 0)`, `if (count($xs) > 0)`, `if (strlen($s) > 0)` — never `if ($n)`.
5. **A variable must have a value on every path before use.** Initialise before `if` / loops.
6. **Lists, maps and objects move on `=`.** After `$b = $a;` do not use `$a`. Want two? `$b = copy($a);`
7. **Parameters are read-only loans.** To change the caller's value, declare `&` and write `&` at the call
   too: `function discount(Order &$o): void {...}` … `discount(&$order);`. Otherwise copy:
   `$out = copy($xs);` then change `$out` and `return $out;`. A `string` or scalar parameter may simply be
   assigned to (`$q = trim($q);`): the function works on its own copy.
8. **Do not add to / remove from / replace a list or map inside a `foreach` over it.** Collect changes in
   another variable, apply after the loop.
9. **Strings copy on `=`** (PHP-like). Join with `.`; `+` on strings is an error.
10. **No globals.** Pass everything as parameters. Functions may be declared anywhere in the file.
11. **Non-void functions must return on every path.**
12. **Missing map key / bad index panic.** Use `isset($m[$k])` or `$m[$k] ?? $default`. Panics are bugs and
    cannot be caught; expected failures use `throws` / `try` (below).
13. **A map literal has one value type.** `["a" => 1, "b" => 2.5]` becomes `map<string,float>`;
    `["a" => 1, "b" => "x"]` is an error — for a JSON object with mixed values, use a class and
    `json_encode($obj)` (see Classes).
14. **Both sides of `?:` and `??` have the same type.** `$n < 10 ? "0" . $n : strval($n)`, not `... : $n`.
15. **`unset()` works on maps only.** To drop items from a list, build a new list without them.
16. **`/` always gives a float** — for list indexes and counts use `intdiv($a, $b)`.
17. **Numbers from text never fail.** `intval("abc")` is 0; a number too big for an int becomes
    `PHP_INT_MAX` / `PHP_INT_MIN` (like PHP), so your range check rejects it. `floatval("2.5kg")` and
    `(float)"2.5"` read the leading number. Always range-check numbers that come from a request.

## Errors: throws / try / catch

```php
class User { public function __construct(public int $id, public string $name) {} }

function findUser(int $id): User throws {               // can fail: `throws` after the return type
    if ($id <= 0) { throw error(400, "bad id $id"); }   // error(int $code, string $message)
    if ($id > 100) { throw error(404, "user $id not found"); }
    return new User($id, "user$id");
}

function nameOf(int $id): string throws {
    $u = try findUser($id);                 // pass the error on: allowed only in a `throws` function
    return $u->name;
}

$name = try nameOf(500) catch ($e) { "guest"; };        // handle: the block ends with the value to use
try {                                                     // several lines, PHP style
    echo nameOf(7), "\n";
    echo nameOf(-1), "\n";                               // fails: goes to catch
} catch ($e) {
    echo "failed ", $e->code, ": ", $e->message, "\n";   // failed 400: bad id -1
}
$u = try findUser(0) catch ($e) { return; };            // ...or the block returns / throws
```

- **Every call to a `throws` function or method needs `try`** — also as a statement: `try $from->withdraw($n);`.
  A constructor that can fail is `function __construct(int $start) throws { ... }`; then `try new Account(5)`.
  Inside `try { ... } catch` the calls need no `try`.
- A route that matches nothing in a `throws` handler: `throw error(404, "no route $route");`.
- One error type `Error` (`$e->code`, `$e->message`, `json_encode($e)`); `catch ($e)` / `catch (Error $e)` /
  `catch (Exception $e)` all work; one catch, no `finally`.
- Panics (bad index, missing key, division by zero) are not errors and are not caught.
- An error escaping the top level prints `error: message (code N)` and exits 1.
- A `serve()` handler may be `: string throws`: an escaping error answers its code (400–599, else 500) with
  `{"error":"Not Found"}`-style standard text, without the headers set before it; the message goes only to
  the log. For a custom error body, catch it and return your own JSON with `http_status()`.

## Tasks: go / await, Hub, streams

```php
function lookup(int $id): string throws {
    sleep_ms(50);                                   // waits without holding the thread (milliseconds!)
    if ($id < 0) { throw error(404, "no user $id"); }
    return "user$id";
}

$a = go lookup(1);                                  // starts at once; $a is a Task<string>
$b = go lookup(2);
echo try await $a, " ", try await $b, "\n";       // both ran at the same time: ~50 ms, not 100

list<Task<string>> $ts = [];
foreach ([3, 4, 5] as $id) { $ts[] = go lookup($id); }
$names = try await_all($ts);                        // list<string>, in order
$t = go lookup(6);
$n = try await_timeout($t, 20) catch ($e) { "too slow"; };   // cancels the task, 504
```

A catch block's value is its **last line, outside any if**: `catch ($e) { if ($e->code != 504) { return ""; } "fallback"; }`.
The top level may use `try` too (`try main();`): an error escaping it prints and exits 1.

- **Every task is awaited** (`await $t`, or `await_all($list)` for a list) before the function that started it
  returns — forgetting is a compile error. A task gives its result once. `Task<T>` lives only in local
  variables and lists (not parameters, returns, properties, maps).
- A task **borrows** its arguments until the await: changing them before is a compile error. `go f(&$x)` lends
  `$x` for changing: no other use of `$x` until the await. Pass `copy($x)` to give a task its own.
- `go` starts your functions (not built-ins or methods): wrap a method call in a function.
- Calls to a `throws` function through a task need `try await`.
- **Hub** — the only way requests talk to each other (no globals):
  `hub_publish($topic, $text)`; `$s = hub_subscribe($topic)`; `$m = try hub_next($s, 25000)` (504 when nothing
  came in time — the limit is required); `hub_resume($topic, $lastId)` also replays the last kept messages
  (100 per topic) after `$lastId`; `hub_last_id($s)`. Messages are in memory only: store what must survive
  (SQLite) and use the Hub to wake readers.
- **Long-poll** in a handler: subscribe, `try hub_next($inbox, 25000) catch ($e) { http_status(204); return ""; }`.
- **Server-Sent Events** in a `throws` handler: `try sse_start();` then loop
  `try sse_send_id(hub_last_id($inbox), $msg);` / `try sse_comment("ping");` on 504. When the client leaves,
  `hub_next` / `sse_*` fail with 499: return. Resume with
  `hub_resume($topic, intval(request_header("Last-Event-ID")))`.
- **Calling other servers** (http:// only, by design — for an https API call a local egress proxy, e.g. Caddy on
  `http://127.0.0.1:9001` forwarding to `https://api...`; never write `https://` in Pin): `try http_get($url, $headers, $ms)`,
  `try http_post($url, $headers, $body, $ms)` (status ≥ 400 fails with that code; `[]` for no headers);
  streams: `$s = try http_stream($url, $headers, $lastId, $ms); $ev = try stream_next($s, 60000);` — `$lastId`
  0 = no `Last-Event-ID` (a Pin `hub_resume` server then replays what it kept); pass `stream_last_id($s)` when
  reconnecting. With SSE, send `hub_last_id($inbox)` as the id: `try sse_send_id(hub_last_id($inbox), $msg);`.
- **Running a program**: `try run("git", ["log", "-1"], 5000)` returns stdout. No shell: arguments are passed
  as they are (safe with request text). Non-zero exit fails with the exit code; too slow → 504 (killed).

## Classes

```php
class Item {
    public function __construct(public string $name, public int $price) {}   // promoted: declares + sets
}

class Order {
    public int $id;
    public list<Item> $items = [];          // defaults are literals: 0, "", false, [], [1, 2]
    private int $discount = 0;              // private: only Order's methods; left out of json_encode

    function __construct(int $id) { $this->id = $id; }      // must set every property without a default

    function add(string $name, int $price): void { $this->items[] = new Item($name, $price); }

    function total(): int {
        $t = 0;
        foreach ($this->items as $it) { $t += $it->price; }
        return $t - $this->discount;
    }
}

$o = new Order(1);
$o->add("tea", 40);
$o->items[0]->price = 35;                   // change through a path
echo $o->total(), "\n";
echo json_encode($o), "\n";               // {"id":1,"items":[{"name":"tea","price":35}]}
```

- Objects are **values with one owner**, like lists: `$b = $a;` moves, `copy($a)` makes a separate one, a
  parameter `Order $o` is read-only, `Order &$o` (called with `&$order`) may change it.
- A method that assigns `$this->...` (or calls such a method) is a **changing method**. You can call it on
  your own variables, `&` parameters, `foreach (... as &$x)` items and paths into them — not on read-only
  parameters or plain `foreach` variables.
- `$u = $users[0];` (an object, list or map read from a list, map or property) **borrows** it read-only, no
  copy. While `$u` is still used later, `$users` cannot be changed. Need your own? `$u = copy($users[0]);`
- Change items in place: `foreach ($users as &$u) { $u->visits += 1; }`
- No inheritance, interfaces or static members. A class cannot hold itself directly (use `?Node`,
  `list<Node>` or an id). `==` does not compare objects: compare properties.
- **null**: only a `?T` type can be null: `?int`, `?float`, `?bool`, `?string`, `?list<T>`, `?map<K,V>`,
  `?ClassName`, and items: `list<?int>`, `map<string,?string>`; all of them through `go` tasks too.
  `return 5;` from a `?int` function and `?float $f = 3;` just work. A new variable needs its type to start null:
  `?User $u = null;`. `?T` properties start as null, so `__construct` need not set them.
- Before using a `?T` **variable**, check it: inside `if ($u !== null) { ... }`, after
  `if ($u === null) { return ...; }`, on the right of `$u !== null && ...`, and in `isset($u) ? ... : ...` it
  counts as `T`. Assigning it again (or lending it with `&` to a `?T &` parameter) means checking again. A
  **property** checks the same way (`if ($u->email !== null) { strlen($u->email); }`, also
  `$u->addr !== null && $u->addr->zip !== null`) until `$u` is changed: assigning that property, a method that
  changes `$u`, lending `$u` with `&`, or a loop that does any of these. A call result does not carry over: put
  it in a variable.
- `$u?->name` (null if `$u` is null; gives `?T`), `$x ?? "default"`, and
  `$u = find($id) ?? throw error(404, "not found");` (a `User` from here on). `=== null` on a value that is
  never null is a compile error. `json_encode` writes `null`; `json_decode` gives null for a `?T` field that is
  `null` or missing. A null property is still written (`"email":null`); for an answer that leaves a key out,
  use a second class without that property.
- **Items that may be null:** `list<?int> $xs = [1, null, 3];` (`[1, null]` alone is already `list<?int>`),
  `$xs[] = null;`, `fill(3, null)`. `$xs[$i]` is `?int`: put it in a variable and check it, or write
  `$xs[$i] ?? 0` (the default also when the item is missing). `isset($m[$k])` is false for a null value, as in
  PHP; `array_key_exists($k, $m)` is true. `sort()` / `implode()` need items that are never null.
- **An optional JSON field:** make it a `?T` constructor parameter with `= null`:
  `class NewUser { public function __construct(public string $name, public ?string $email = null) {} }`.
  `json_decode` fills a class with a constructor **through the constructor's parameters only**: a `?T` property
  that is not a parameter is an `unknown field` in the body. A property default (`public string $name = "";`)
  does not make a field optional; only `?T` does.
- Promote `int float bool string` and their `?` forms (`public ?int $score = null` is an optional JSON number).
  For a list, map or object property, declare it
  (`public list<int> $scores = [];`) and set it with `$this->scores = copy($scores);` in `__construct`.
- `&` also takes paths: `drop_lowest(&$students[1])`, `f(&$o->items)`.
- `json_encode` writes public properties in declaration order (promoted ones sit where `__construct` is in the
  class body); objects, lists of objects and maps of objects all work. Strings: `"{$o->name}"`, `"$o->name"`, `"{$o->items[0]->name}"`.

## Idioms

```php
// build and return a list (caller owns it)
function evens(int $n): list<int> {
    list<int> $out = [];
    for ($i = 0; $i < $n; $i++) { if ($i % 2 == 0) { $out[] = $i; } }
    return $out;
}

// read a list without copying
function sum(list<int> $xs): int {
    $t = 0;
    foreach ($xs as $x) { $t += $x; }
    return $t;
}

// "modify" a parameter: copy, change, return
function bump(list<int> $xs): list<int> {
    $out = copy($xs);
    for ($i = 0; $i < count($out); $i++) { $out[$i] += 1; }
    return $out;
}

// counting with a map (a missing key starts at 0 for += -= *= ++ --)
function tally(list<int> $xs): map<int,int> {
    map<int,int> $c = [];
    foreach ($xs as $x) { $c[$x] += 1; }
    return $c;
}

// "not found": return ?T and check it (also for numbers: ?int, then $n ?? 0)
class Customer {
    public string $name;
    public ?string $email;                       // starts as null
    public function __construct(string $name) { $this->name = $name; }
}
function find_customer(list<Customer> $all, string $name): ?Customer {
    foreach ($all as $c) { if ($c->name == $name) { return copy($c); } }
    return null;
}
function email_of(list<Customer> $all, string $name): string throws {
    $c = find_customer($all, $name) ?? throw error(404, "no customer $name");
    return $c->email ?? "(no email)";            // $c is a Customer here; the ?string needs ??
}

// mixed JSON object: a class, then json_encode()
class UserOut {
    public function __construct(public int $id, public string $name, public bool $admin) {}
}
function user_json(int $id, string $name): string {
    return json_encode(new UserOut($id, $name, false));     // {"id":7,"name":"Ann","admin":false}
}
```

Sorting: `sort($xs)` / `rsort($xs)` sort a list variable you own, in place (ints, floats, bools, or strings
by byte order). A parameter is a loan, so copy it first.

```php
function median(list<int> $xs): float {     // assumes count($xs) > 0
    $s = copy($xs);
    sort($s);
    $n = count($s);
    $mid = intdiv($n, 2);
    return $n % 2 == 1 ? (float)$s[$mid] : ($s[$mid - 1] + $s[$mid]) / 2;
}
```

Money: keep integer satang/cents; format at the end: `number_format($satang / 100, 2)` gives `"1,234.50"`.

Closures (`fn` and `function () use ()`) work where they are used, as in PHP; `<=>` gives -1 / 0 / 1:

```php
class Line { public function __construct(public string $item, public int $total) {} }
function top3(list<Line> $lines, int $min): list<Line> {
    $big = array_filter($lines, fn($l) => $l->total >= $min);       // $min is read, not copied
    usort($big, fn($a, $b) => $b->total <=> $a->total);              // stable: ties keep their order
    return array_slice($big, 0, 3);
}
function sum_by(list<Line> $lines, fn(Line): int $f): int {           // a parameter of fn type
    return array_reduce($lines, fn($s, $l) => $s + $f($l), 0);
}
```

- Parameter types come from where the closure goes (`array_map`, `usort`, an `fn(Line): int` parameter);
  elsewhere write them: `$small = fn(int $x): bool => $x < $limit;`. A named function is a value too: `label(...)`.
- A closure reads the variables around it as loans: nothing is copied. While a closure kept in a variable can still
  be called, what it reads cannot change (the error says so).
- `function () use (&$count) { $count++; }` changes `$count` (only in a closure passed to a call or kept in a
  variable). Each call of it counts as a change of `$count`: not inside a `foreach` over it, not in the same
  expression as another use of it.
- A closure that is **returned, stored** in a property, list or map, or **given to `go`** owns what it uses:
  ints, strings and bools are copied into it, lists, maps and objects are **moved** (use `copy($xs)` to keep yours).
  It cannot use `$this` or `use (&...)` — read what it needs into a variable first.
- In a loop, make a kept closure again after what it reads changes (or write it at the call); the compiler refuses
  a closure from the previous round that would read a replaced string, object or list.
- An `fn` parameter is a loan: to keep it, store `copy($f)`. `($this->onClick)($x)` calls a property.

```php
function discounter(int $percent): fn(int): int {
    return fn(int $p): int => intdiv($p * (100 - $percent), 100);
}
class Router {
    public map<string, fn(string): string> $routes = [];
    public function get(string $path, fn(string): string $h): void { $this->routes[$path] = copy($h); }
}
$tenOff = discounter(10);
echo $tenOff(4500);                                  // 4050
```

A map by value: `arsort($counts);` (largest first, keys kept), then `array_slice(array_keys($counts), 0, 3)`.

Checking client input: `filter_var($email, FILTER_VALIDATE_EMAIL)` is the string or null,
`filter_var($s, FILTER_VALIDATE_INT)` an `?int` — test with `=== null`, not `!`.

Text in columns: `sprintf("%-10s", $s)` and `str_pad` count **bytes** (as PHP); for Thai, cut with
`grapheme_substr($s, 0, 10)` and pad with `str_repeat(" ", 10 - grapheme_strlen($cut))`.

Strings in lists: `explode`, `implode`, `list<string>`.

```php
function count_words(string $text): map<string,int> {
    map<string,int> $counts = [];
    foreach (explode(" ", $text) as $w) {          // explode($separator, $string) like PHP
        if (strlen($w) > 0) { $counts[strtolower($w)] += 1; }
    }
    return $counts;
}

function initials(list<string> $names): string {
    list<string> $out = [];
    foreach ($names as $n) { $out[] = strtoupper(substr($n, 0, 1)); }
    sort($out);
    return implode(",", $out);                     // implode works on list<string|int|float>
}
```

HTTP API — GET with a query string, POST with a JSON or form body:

```php
class OrderIn {                                     // the shape of the POST body
    public function __construct(public string $item, public int $qty) throws {
        if ($item == "" || $qty < 1 || $qty > 20) { throw error(400, "item and qty 1-20"); }
    }
}

function handle(string $method, string $path, string $body): string {   // exactly this signature (`throws` allowed)
    $route = url_path($path);                       // "/quote?item=cake" -> "/quote"
    if ($method == "GET" && $route == "/health") { return "{\"ok\":true}"; }
    if ($method == "GET" && $route == "/quote") {
        $item = query_param($path, "item");         // "" when missing; %XX and + are decoded
        $qty = intval(query_param($path, "qty"));
        if ($item == "" || $qty < 1 || $qty > 20) { http_status(400); return "{\"error\":\"item and qty 1-20\"}"; }
        return "{\"item\":" . json_encode($item) . ",\"qty\":" . $qty . "}";
    }
    if ($method == "POST" && $route == "/orders") {
        // body {"item":"cake","qty":2}: json_decode checks every field and the constructor's rules
        OrderIn $in = try json_decode($body) catch ($e) {
            http_status(400);
            return json_encode(["error" => $e->message]);   // e.g. "$.qty: want an integer, got a string"
        };
        return json_encode($in);                    // {"item":"cake","qty":2}
    }
    http_status(404);
    return "{\"error\":\"not found\"}";
}
serve(8080, "handle");    // last statement; blocks forever
```

Request helpers (all take strings and never fail on bad input):
- `url_path($path)` — the path without `?query`.
- `query_param($path, "key")`, `form_param($body, "key")` — the decoded value, `""` if absent.
- `json_has($body, "key")` — bool. `json_string` → string (`""`), `json_int` → int (`0`), `json_float` →
  float (`0.0`), `json_bool` → bool (`false`), with the default when the key is missing, has another type, or
  the body is not a JSON object. Only top-level keys of an object are read; nested objects and arrays are
  skipped safely. `json_int` of a number too big for an int gives `PHP_INT_MAX` / `PHP_INT_MIN`, like `intval`.
- `query_has($path, "key")` / `form_has($body, "key")` tell "missing" from "present but empty" (`?limit=`).
- **Nested JSON**: `json_raw($json, "key")` gives the JSON text of a nested object/array, to read again:
  `json_int(json_raw(json_raw($body, "params"), "arguments"), "n")`. Arrays: `json_len($arr)` items,
  `json_at($arr, $i)` one item; read a plain item with key `""`: `json_string(json_at($tags, 0), "")`.
- **Standard input**: `$line = try read_line() catch ($e) { break; };` (note the `;` after `}`) (end of input fails with code 1; output
  is flushed before it waits). An MCP server over stdio: the `github.com/pin-language/mcp` package.

Database (SQLite) — open one connection per request; it goes back to a per-thread pool automatically (a task opens its own).
The pool needs no setup (4 connections per thread); `db_pool("app.db", 8, 60000)` at the top level before `serve()`
changes that, e.g. for handlers that hold a connection while they wait:

```php
function handle(string $method, string $path, string $body): string {
    $db = db_open("shop.db");
    db_exec($db, "CREATE TABLE IF NOT EXISTS orders (id INTEGER PRIMARY KEY, item TEXT NOT NULL, qty INTEGER NOT NULL)", []);
    if ($method == "POST" && url_path($path) == "/orders") {
        $n = db_exec($db, "INSERT INTO orders (item, qty) VALUES (?, ?)", [json_string($body, "item"), strval(json_int($body, "qty"))]);
        if ($n < 0) { http_status(409); return json_encode(["error" => db_error($db)]); }
        http_status(201);
        return "{\"id\":" . db_last_id($db) . "}";
    }
    return db_json($db, "SELECT id, item, qty FROM orders ORDER BY id", []);   // a JSON array of objects
}
serve(8080, "handle");
```

Rows into objects: `list<Order> $os = db_all($db, "SELECT id, item, qty FROM orders", []);` and
`?Order $o = db_one($db, "SELECT id, item, qty FROM orders WHERE id = ?", [strval($id)]);` (null when no row).
The class comes from where the value goes; the column names are its constructor's parameters. A row that does
not fit panics (a bug); under Tack, `tack check` compares the columns with the class.

- Long SQL reads best as a heredoc (PHP 7.3+), which is still a literal: `$sql = <<<SQL` on one line, the SQL
  on the next lines, `SQL;` on its own line (its indentation comes off every line). `<<<'SQL'` does no `$var`.
- **The SQL must be a string literal**; values go in `?` placeholders and the list (`list<string>` is
  simplest — SQLite converts `"2"` for INTEGER columns). Building SQL from variables does not compile.
- `db_exec` returns rows changed, or -1 when a constraint refuses (`db_error($db)` says which); bad SQL panics.
- Row by row: `$r = db_query(...); while (db_next($r)) { db_int($r, "qty"); db_string($r, "item"); }`.
  NULL reads as 0 / `""`; check with `db_is_null`.
- Optional filters and sorting: build the SQL in a variable **from literals only**, choosing pieces with `if`;
  values still go in `?`: `$sql = "SELECT id, item FROM orders WHERE 1 = 1"; if ($item != "") { $sql .= " AND
  item = ?"; $ps[] = $item; } if ($sort == "qty") { $sql .= " ORDER BY qty"; }`. Appending a non-literal
  (`$sql .= $sort`) does not compile. Also literal: an item of a list or map built only from literals (a
  whitelist: `$cols = ["name" => "name", "newest" => "id"]; $sql .= $cols[$key];` after checking
  `array_key_exists`), `$desc ? " DESC" : ""`, and a function that returns only literals (shared SQL written
  once). Secrets such as a database URL: `env("DATABASE_URL")`.
- **PostgreSQL**: the same functions — `$db = db_open(env("DATABASE_URL"));` with
  `postgres://user:password@host/name` (a `postgres://` literal in the code does not compile). Differences:
  no `db_last_id` (it panics) — use `$r = db_query($db, "INSERT ... VALUES (?) RETURNING id", [...]);
  db_next($r); db_int($r, "id")`; insert-unless-exists with `ON CONFLICT (name) DO NOTHING RETURNING id` (no row
  back = already there; works in SQLite too); `db_int` is strict (a non-integer panics; a numeric with only zero decimals, such as `SUM(x) * 7 / 100` or
  `AVG(x)` of a whole value, reads as that integer, so no `CAST(... AS bigint)` is needed); `bool` reads as
  `db_int` 1/0 and `db_string` `"t"`/`"f"`; `db_json` keeps `json`/`jsonb` as JSON. Use `SET LOCAL` inside
  `BEGIN ... COMMIT`, never plain `SET` (does not compile: connections are reused). A query never blocks the
  thread; `request_deadline()` cuts it with 504.
- Every `db_*` function: [reference/database.md](https://github.com/pin-language/docs/blob/HEAD/reference/database.md).

`json_decode` errors (all code 400, message = path + reason): `$: missing field "qty"`, `$: unknown field
"extra"` (unknown fields are refused, not ignored; with a constructor, the fields are its parameters), `$: field "qty" appears twice`, `$.qty: want an integer, got
a string`, `invalid JSON: ... at byte N`; a constructor's own `throw error(400, "...")` comes through as it is.

Session tokens in a database: store `hash("sha256", $token)` and look the row up by that hash
(`WHERE token_hash = ?`): the client cannot steer a comparison against a value it does not know, and a stolen
database does not contain usable tokens. `hash_equals` is for comparing two secrets in memory (an API key from
the environment, an HMAC signature).

Sign-in and secrets: store `password_hash($password)` (PBKDF2-SHA256, slow on purpose: ~0.04 s on arm64, ~0.5 s on x86 — only at sign-up / login) and check
with `password_verify($password, $hash)`. Session tokens and API keys: `random_token(16)`, compared with
`hash_equals($known, $given)` (never `==`). Signatures: `hash_hmac("sha256", $data, $key)`. Random numbers:
`random_int($min, $max)` (there is no `rand()`). `hash()` / `hash_hmac()` accept only `"sha256"`.

Headers: `request_header("Authorization")` → string (`""` if absent; name case-insensitive),
`request_has_header("X-Api-Key")` → bool, `response_header("Location", "/orders/7")` (repeat for several
`Set-Cookie`; `response_header("Content-Type", "text/html; charset=utf-8")` replaces the default
`application/json`). A header value containing CR/LF panics (no header injection) — that is a 500 the client caused, so when a
value comes from the request, check it first and answer 400 (`str_contains($v, "\r")`, `"\n"`); `Content-Length`,
`Connection`, `Transfer-Encoding`, `Date` are set by the server. Handlers cannot keep state between requests
(no globals): compute each answer from the request.

The server closes slow or idle clients by itself (408 / idle close / 503 over 10 000 connections; tune with
`PN_READ_TIMEOUT_MS`, `PN_IDLE_TIMEOUT_MS`, `PN_WRITE_TIMEOUT_MS`, `PN_MAX_CONNS`). **No TLS, by design**: a
reverse proxy / load balancer does https in front of `serve()`.

JSON-RPC (MCP-style): read nested params with `json_raw`, send the id back exactly as it came (number or string):

```php
class Reply { public function __construct(public string $text) {} }

function rpc(string $body): string {
    $id = json_raw($body, "id");                       // "7" or "\"abc\"": copied as is
    if ($id == "") { $id = "null"; }                   // no id (bad JSON, or a notification): JSON null
    $params = json_raw($body, "params");
    $n = json_int(json_raw($params, "arguments"), "n");
    if (json_string($body, "method") != "tools/call") {
        return "{\"jsonrpc\":\"2.0\",\"id\":" . $id . ",\"error\":{\"code\":-32601,\"message\":\"Method not found\"}}";
    }
    return "{\"jsonrpc\":\"2.0\",\"id\":" . $id . ",\"result\":" . json_encode(new Reply("n is " . strval($n))) . "}";
}
echo rpc("{\"jsonrpc\":\"2.0\",\"id\":\"abc\",\"method\":\"tools/call\",\"params\":{\"arguments\":{\"n\":3}}}"), "\n";
```

**Build replies with classes and `json_encode`, not by writing JSON in strings.** In every test, hand-written
JSON strings were where AI-written servers broke: a missing `}` (invalid JSON the client cannot read), or text
pasted in unescaped. A class cannot get the braces wrong:

```php
class Info { public function __construct(public string $name, public string $version) {} }
class Caps { public Empty $tools; function __construct() { $this->tools = new Empty(); } }
class Empty {}
class InitResult {
    public string $protocolVersion = "2025-06-18";
    public Caps $capabilities;
    public Info $serverInfo;
    function __construct() { $this->capabilities = new Caps(); $this->serverInfo = new Info("my-server", "1.0.0"); }
}
$id = "7";                                              // from json_raw($body, "id")
echo "{\"jsonrpc\":\"2.0\",\"id\":" . $id . ",\"result\":" . json_encode(new InitResult()) . "}\n";
```

**Never answer a notification** (a message without `id`, such as `notifications/initialized`): over stdio send
nothing; over HTTP `http_status(202); return "";`. Simplest of all: use the package below, which does both.

**Never paste text into JSON by hand.** `"\"text\":\"Hello, " . $who . "\""` breaks (and lets a caller inject
JSON) as soon as `$who` contains `"` or a newline: write `"\"text\":" . json_encode("Hello, " . $who)`, or better
put the values in a class and `json_encode` the object, as above. Only `json_raw` output (already JSON) may be
pasted in as it is.

MCP's `initialize` answer must announce its tools, or clients may never list them:
`"capabilities":{"tools":{}}`.

Answer a body that is not JSON with `-32700` (`json_len($body) < 0` is a quick test).

For a full MCP server over stdio use the package [`github.com/pin-language/mcp`](https://github.com/pin-language/mcp)
(`pin get github.com/pin-language/mcp@v0.1.0`, then `import github.com/pin-language/mcp/mcp;`): it handles
initialize, ids, notifications and errors; its README has a complete server.

## PHP → Pin

| PHP | Pin |
|---|---|
| `array(1, 2)`, `[]` untyped | `[1, 2]`, `list<int> $a = [];` |
| `$a = ["x" => 1, "y" => "s"]` (mixed) | one value type per map; for a mixed JSON object, a class and `json_encode` |
| `null`, `?User`, `?string`, `?int` | the same; check before use (`!== null`, `??`) |
| `class`, `new`, `->`, `$this` | the same; no `extends` / `interface` / `static`; objects move on `=` |
| `function f(array &$a)`, `f($a)` | `function f(list<int> &$a)`, `f(&$a)` — `&` at the call too |
| `throw new InvalidArgumentException("x")` | `throw error(400, "x");` in a function declared `: T throws` |
| `try { ... } catch (Exception $e) { ... } finally` | the same without `finally`; calls outside it need `try f()` |
| `switch`, `match` | `if / elseif / else` |
| `function () {}`, `fn() =>` | named functions |
| `include`, `use`, `namespace` | `import prices;` (loads prices.pn from the project folder) and `prices::fn()`; mark callable functions `export` |
| Composer packages | `pin get github.com/owner/repo@v1.0.0`, then `import github.com/owner/repo/module;` (`pin vendor` copies them into `vendor/` for offline builds) |
| `composer.json` / `composer.lock`, `composer install / update / require`, `composer test` | in a Tack project: `tack.json` (`require` with `"pin": ">=0.13.0"` and packages at a git tag / branch / commit, `scripts`) / `tack.lock`, `tack install / update / require`, `tack script test`; the app's settings in `config/*.json`, secrets in `.env` |
| `global`, `static`, `const`, `define` | parameters / local variables |
| `strpos(...) === false` | `strpos(...) < 0` |
| `explode`, `implode`, `sort`, `rsort` | the same (`sort($xs)` needs a list variable you own) |
| `array_walk`… | write the loop; the error message names the replacement (`in_array`, `max`/`min`, `str_replace`, `round`, `array_keys`, `htmlspecialchars`, `base64_*`, `number_format`, `sprintf`, `date`, and `usort` / `array_map` / `array_filter` / `array_reduce` with closures, `ksort`/`asort`, `range`, `**`, math functions, `filter_var` (null when invalid), `ctype_*` exist) |
| `$_SERVER["HTTP_AUTHORIZATION"]`, `getallheaders()` | `request_header("Authorization")` |
| `header("Location: /x")`, `setcookie(...)` | `response_header("Location", "/x")`, `response_header("Set-Cookie", "...")` |
| `$_GET["x"]`, `$_POST["x"]` | `query_param($path, "x")`, `form_param($body, "x")` |
| `new PDO(...)`, `$stmt->execute([...])`, `fetch()` | `db_open`, `db_exec` / `db_query` + `db_next`, `db_json` for a JSON array, `db_all` / `db_one` into a class |
| `json_decode($body, true)` into arrays | a class + `Order $o = try json_decode($body);` (checked field by field); or read single values with `json_int(json_raw($body, "a"), "b")` |
| `fgets(STDIN)` | `try read_line()` |
| `json_decode($body, true)["x"]` | `json_string($body, "x")` / `json_int` / `json_float` / `json_bool` / `json_has` (lenient: `""` / `0` when missing) |
| `(bool)$x`, truthiness | compare explicitly |
| `$s + 1` on strings | `intval($s) + 1` |
| `list($a, $b) = ...` | assign separately |
| `sleep(1)`, `usleep()` | `sleep_ms(1000)` (milliseconds; does not block other tasks) |
| `exec()`, `shell_exec()`, `proc_open()` | `try run("prog", ["arg"], 5000)` — no shell |
| `file_get_contents("http://...")`, curl | `try http_get($url, [], 5000)` (http:// only) |
| `file_get_contents($path)`, `fopen`/`fwrite` | `try file_get_contents($path)` / `try file_put_contents($path, $text [, FILE_APPEND])`: whole files, UTF-8 text only, failures are errors (not `false`) |
| Swoole / ReactPHP coroutines, `Promise` | `$t = go f(); ... try await $t;` |
| `foreach ($xs as &$x)` | the same (not for bools); the `&` variable is gone after the loop |
| default parameter values `int $n = 1` | the same, literals only, last in the list |
| named arguments `f(1, status: "open")` | the same for your functions, methods and constructors (not built-ins); evaluated in parameter order |

## Built-ins (complete list)

<!-- builtins:start (generated by tools/gen_docs.py in the pin repo) -->
`ord chr rawurlencode strlen substr ctype_digit ctype_alpha ctype_alnum ctype_space ctype_upper ctype_lower ctype_xdigit nl2br mb_str_split mb_strlen mb_substr mb_strpos mb_chr mb_ord grapheme_strlen grapheme_substr mb_strtolower mb_strtoupper normalizer_normalize strpos strrpos stripos strripos substr_count str_contains str_starts_with str_ends_with str_repeat strtolower strtoupper trim sprintf printf date str_pad mb_str_pad ucwords strrev is_numeric str_replace ltrim rtrim ucfirst lcfirst htmlspecialchars base64_encode base64_decode rawurldecode urldecode number_format explode implode array_map array_filter array_key_first array_key_last ksort krsort asort arsort range array_count_values array_flip array_combine array_reduce usort array_pop array_shift array_slice array_merge array_reverse array_search array_unique in_array array_keys array_values array_sum count fill copy sort rsort isset array_key_exists unset intdiv round floor ceil abs max min pow fmod log log10 exp sin cos tan asin acos atan atan2 pi is_nan is_finite is_infinite sqrt wrapping_add wrapping_sub wrapping_mul time intval floatval strval json_validate json_encode json_raw json_len json_at json_has json_decode json_string json_int json_float json_bool serve http_status request_header request_has_header request_ip response_header url_path query_param query_has form_param form_has db_open db_pool db_exec db_query db_next db_int db_float db_string db_is_null db_json db_all db_one db_last_id db_error error sleep_ms await_all await_timeout hub_publish hub_subscribe hub_resume hub_next hub_last_id request_deadline sse_start sse_send sse_send_id sse_comment ws_start ws_receive ws_send http_get http_post http_stream stream_next stream_last_id read_line flush run smtp_send file_get_contents file_put_contents file_exists is_file is_dir filesize unlink mkdir scandir env filter_var hash hash_hmac hash_hmac_hex hash_equals random_token random_int password_hash password_verify` · constants `STR_PAD_LEFT STR_PAD_RIGHT STR_PAD_BOTH PHP_EOL M_PI M_E NAN INF PHP_FLOAT_EPSILON PHP_FLOAT_MAX PHP_FLOAT_MIN PHP_INT_MAX PHP_INT_MIN JSON_PRETTY_PRINT JSON_UNESCAPED_SLASHES JSON_UNESCAPED_UNICODE JSON_THROW_ON_ERROR FILE_APPEND FILTER_VALIDATE_EMAIL FILTER_VALIDATE_URL FILTER_VALIDATE_IP FILTER_VALIDATE_INT FILTER_VALIDATE_FLOAT FILTER_VALIDATE_BOOL FILTER_VALIDATE_BOOLEAN` · casts `(int)` from float/bool/string, `(float)` from int/string, `(string)` from int/float/bool. Details and examples for each: https://github.com/pin-language/docs/blob/HEAD/reference/README.md
<!-- builtins:end -->

Strings are always valid UTF-8. `strlen` / `substr` / `strpos` count bytes (`strlen("ไทย")` is 9), and a
`substr()` that would cut a character in half panics; positions from `strpos()` are always safe. `mb_strlen` /
`mb_substr` / `mb_strpos` count code points; **to shorten text for display use `grapheme_substr()`** (keeps Thai
vowels and tone marks, and emoji, whole). `mb_strtolower()` / `mb_strtoupper()` for non-ASCII letters;
**usernames, emails and lookup keys: `normalizer_normalize($s, Normalizer::FORM_KC)` before storing and before
comparing** (`$key = normalizer_normalize(mb_strtolower($email), Normalizer::FORM_KC);` into a `UNIQUE` column:
`"Café"` and `"Cafe" . mb_chr(769)` are then one user). `chr()` above 127 panics: use `mb_chr()`. Text from outside that is not
UTF-8 (a header, a database column, another server) arrives with U+FFFD in place of the bad bytes; a request
body or path that is not UTF-8 gets 400. `/` always gives a float; use `intdiv($a, $b)`.
Ints wrap around on overflow. Bit operators `| & ^ ~ << >>` work on ints; `0xFF`, `0b1010`, `1_000_000` literals.
`json_encode($v, JSON_PRETTY_PRINT)` indents with 4 spaces, as PHP. `array_pop($xs)` / `array_shift($xs)` give `?T` (null when empty).

## Errors → fixes

| message contains | fix |
|---|---|
| `was moved on line N` | use `copy($x)` at line N, or stop using the old name |
| `may have been moved on line N (on one path…)` | copy in that branch, or reassign after the `if` |
| `is moved inside a loop` | move after the loop, `copy()`, or `break` right after the move |
| `may be used before it is assigned` | give it a value before the `if`/loop |
| `is already T; a variable keeps one type` | use another name (the type holds for the whole function, every branch) |
| `substr() would cut a character in half` | `grapheme_substr()` for display, `mb_substr()` for code points, or a position from `strpos()` |
| `is a parameter lent to this function read-only` | declare `T &$p` and call with `&$x`, or `$copy = copy($p);` |
| `can change its argument $x, so write f(&$x)` | add `&` at the call |
| `borrows from it and is used again on line N` | finish using the borrowed variable first, or `copy()` it |
| `is borrowed (read-only) from another value` | change the original path (`$users[$i]->x = ...`) |
| `belongs to the value it is part of and cannot be moved out` | `copy($o->items)` |
| `does not set $this->x on every path` | set it in `__construct` in every branch, or give a default |
| `has no __construct(), so every property needs a default` | add defaults, or a `__construct` |
| `is a foreach variable lent read-only` | `foreach (... as &$x)` |
| `cannot store $x inside itself` | store `copy($x)` |
| `while a foreach is looping over it` | collect into another list/map, apply after the loop |
| `an empty [] needs a type` | `list<int> $a = [];` / `map<string,int> $m = [];` |
| `condition must be bool` | write the comparison: `$n != 0` |
| `expected int but got float` | the variable is int: use a new variable, `(int)`, or start it as `0.0` |
| `cannot combine string and int` | join with `.`; convert with `intval()` / `strval()` |
| `can reach its end without returning` | add a final `return` |
| `X::f() is not exported` | add `export` before `function f` in that file |
| there is no `import X;` in this file | add `import X;` at the top (each file lists its own imports) |
| `import X: there is no file X.pn in the project folder` | import paths start at the main file's folder: `import dir/file;` |
| `f() can fail. Write try f(...)` | `try f()` in a `throws` function, or `try f() catch ($e) { ...; value; }` |
| `is not declared throws, so try cannot pass the error on` | add `throws` after the return type, or use catch |
| `this catch block must return, throw, or end with a value` | end the block with a value: `0;` / `"";` |
| `nothing after this try can fail` | remove `try` (the function is not `throws`) |
| `the task in $t ... is not awaited` | `await $t` (or `await_all($ts)`) before the function returns |
| `the task in $t ... reads it until it is awaited` | change it after the await, or pass `copy()` to the task |
| `is lent with & to the task` | use it after `await` |
| `hub_next() can fail` / `run() can fail` / `http_get() can fail` | `try ...` or `try ... catch ($e) { ...; value; }` |
| `a task started with go must be kept in a variable` | `$t = go f();` or `await go f()` |
| `may only contain functions, classes and imports` | move top-level code from the imported file into a function or the main file |
| `import cycle: a.pn -> b.pn -> a.pn` | move what both need into a third file that both import |
| `is not in pin.lock. Run: pin get ...` | run that `pin get` with a version, e.g. `@v1.0.0` |
| `does not match pin.lock` | delete the package's cache folder named in the message (or run `pin vendor` again for `vendor/`); never just re-run `pin get` |
| `internal compiler error near this line` | a bug in Pin: report it; meanwhile rewrite the line (split the expression) |
| `Pin needs clang 15 or newer` | install a newer clang and put it first in PATH |
| `both sides of ?: / ?? must have the same type` | convert one side with `strval()` / `intval()` / `(float)` |
| `list index must be int but got float` | use `intdiv($a, $b)` instead of `/` |
| `unset() works on maps` | build a new list without the items |
| `… is not in Pin yet` | use the replacement in the message / the table above |
| run time `panic: key not found` | `isset($m[$k])` or `$m[$k] ?? default` |
| run time `panic: index N out of range` | check `$i < count($xs)` |
