# Files

Part of the [Pin built-in reference](README.md). Generated from `spec/pin_builtins.py` in the [pin repository](https://github.com/pin-language/pin); every example below is compiled and run by its test suite, and the output shown is the real output.

| | |
|---|---|
| [`file_get_contents`](#file_get_contents) | The whole text of a file. |
| [`file_put_contents`](#file_put_contents) | Write a whole file (or add to its end with `FILE_APPEND`); returns the number of bytes written. |
| [`FILE_APPEND`](#file_append) | For `file_put_contents()`: add to the end of the file instead of replacing it. |
| [`file_exists`](#file_exists) | Whether a file or directory is there. |
| [`is_file`](#is_file) | Whether `$path` is a file (not a directory). |
| [`is_dir`](#is_dir) | Whether `$path` is a directory. |
| [`filesize`](#filesize) | The size of a file in bytes. |
| [`unlink`](#unlink) | Delete a file. |
| [`mkdir`](#mkdir) | Make a directory and any missing parents; one already there is fine. |
| [`scandir`](#scandir) | The names in a directory, sorted, without `.` and `..`. |

## file_get_contents

```php
file_get_contents(string $path): string throws
```

The whole text of a file.

```php
try file_put_contents("hello.txt", "สวัสดี\n");
echo try file_get_contents("hello.txt");
echo try file_get_contents("missing.txt") catch ($e) { "error " . $e->code . "\n"; };
```

Output:

```
สวัสดี
error 404
```

- Fails with an HTTP-like code: 400 bad path (empty, a zero byte, over 4 KB), 403 not allowed, 404 not there, 409 a directory where a file was wanted or the other way round, 507 disk full.
- A file that is not UTF-8 text (an image, a Latin-1 file) fails with 415: every Pin string is valid UTF-8, and changing the bytes silently would damage the file when it is written back. A file over 64 MB fails with 413.
- Relative paths start where the program was started. A path built from a request needs checking first (no `..`, not absolute): Pin does not limit which files a program may read.
- The call holds its thread while the disk answers (local disks are quick; there is no event loop for files).
- **PHP:** Local paths only (use `http_get()` for URLs); fails instead of returning `false`; text files only.

## file_put_contents

```php
file_put_contents(string $path, string $data, int $flags = 0): int throws
```

Write a whole file (or add to its end with `FILE_APPEND`); returns the number of bytes written.

```php
echo try file_put_contents("log.txt", "one\n"), "\n";
try file_put_contents("log.txt", "two\n", FILE_APPEND);
echo try file_get_contents("log.txt");
```

Output:

```
4
one
two
```

- Fails with an HTTP-like code: 400 bad path (empty, a zero byte, over 4 KB), 403 not allowed, 404 not there, 409 a directory where a file was wanted or the other way round, 507 disk full.
- Without `FILE_APPEND` the text is written to a temporary file next to it, which then replaces the old file in one step: another request reading the file sees the old text or the new text, never half of it (the new file gets default permissions, not the old file's).
- The directory must exist (`mkdir()` makes it). `FILE_APPEND` is the only flag (others fail with 400).
- **PHP:** No `LOCK_EX` or stream contexts; fails instead of returning `false`.

## FILE_APPEND

```php
FILE_APPEND: int
```

For `file_put_contents()`: add to the end of the file instead of replacing it.

```php
echo FILE_APPEND, "\n";
```

Output:

```
8
```

## file_exists

```php
file_exists(string $path): bool
```

Whether a file or directory is there.

```php
echo file_exists("nothing-here.txt") ? "yes" : "no", "\n";
```

Output:

```
no
```

- Symbolic links are followed (a link to nothing is `false`). A path that cannot be one (empty, a zero byte) is `false`.

## is_file

```php
is_file(string $path): bool
```

Whether `$path` is a file (not a directory).

```php
try file_put_contents("a.txt", "x");
echo is_file("a.txt") ? "file" : "not a file", "\n";
```

Output:

```
file
```

## is_dir

```php
is_dir(string $path): bool
```

Whether `$path` is a directory.

```php
try mkdir("uploads");
echo is_dir("uploads") ? "dir" : "no", "\n";
```

Output:

```
dir
```

## filesize

```php
filesize(string $path): int throws
```

The size of a file in bytes.

```php
try file_put_contents("a.txt", "ไทย");
echo try filesize("a.txt"), "\n";
```

Output:

```
9
```

- Fails with an HTTP-like code: 400 bad path (empty, a zero byte, over 4 KB), 403 not allowed, 404 not there, 409 a directory where a file was wanted or the other way round, 507 disk full.
- **PHP:** Fails instead of returning `false`.

## unlink

```php
unlink(string $path): void throws
```

Delete a file.

```php
try file_put_contents("tmp.txt", "x");
try unlink("tmp.txt");
echo file_exists("tmp.txt") ? "still there" : "gone", "\n";
```

Output:

```
gone
```

- Fails with an HTTP-like code: 400 bad path (empty, a zero byte, over 4 KB), 403 not allowed, 404 not there, 409 a directory where a file was wanted or the other way round, 507 disk full.
- A directory fails with 409 (there is no `rmdir()` yet).
- **PHP:** Fails instead of returning `false`.

## mkdir

```php
mkdir(string $path): void throws
```

Make a directory and any missing parents; one already there is fine.

```php
try mkdir("storage/app/avatars");
echo is_dir("storage/app/avatars") ? "made" : "no", "\n";
```

Output:

```
made
```

- Fails with an HTTP-like code: 400 bad path (empty, a zero byte, over 4 KB), 403 not allowed, 404 not there, 409 a directory where a file was wanted or the other way round, 507 disk full.
- A file where a directory should be fails with 409.
- **PHP:** Always recursive (like `mkdir($p, 0777, true)`), and not an error when the directory exists.

## scandir

```php
scandir(string $dir): list<string> throws
```

The names in a directory, sorted, without `.` and `..`.

```php
try mkdir("d");
try file_put_contents("d/b.txt", "");
try file_put_contents("d/a.txt", "");
echo json_encode(try scandir("d")), "\n";
```

Output:

```
["a.txt","b.txt"]
```

- Fails with an HTTP-like code: 400 bad path (empty, a zero byte, over 4 KB), 403 not allowed, 404 not there, 409 a directory where a file was wanted or the other way round, 507 disk full.
- Names are sorted by bytes. A name that is not UTF-8 is shown with U+FFFD in place of the bad bytes.
- **PHP:** Leaves out `.` and `..`; no sorting flag.
