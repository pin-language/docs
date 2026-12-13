# Pin — files on the local disk

**Status (built 2026-12-13, branch `feat/laravel-style`, not released):** Pin reads and writes whole text files.
The owner chose "add file built-ins" so that Tack's `Storage` can use a local disk, and left the design to me.

Decision rule: memory safety > speed > clarity > looking like PHP.

## What there is

| built-in | does | on failure |
|---|---|---|
| `file_get_contents($path): string throws` | the whole file | 404 / 403 / 409 (a directory) / 413 (over 64 MB) / 415 (not UTF-8) |
| `file_put_contents($path, $data, $flags = 0): int throws` | write the whole file; `FILE_APPEND` adds to its end | 404 (no directory) / 403 / 409 / 507 (disk full) |
| `file_exists`, `is_file`, `is_dir($path): bool` | what is at the path | `false` |
| `filesize($path): int throws` | bytes | 404 / 409 |
| `unlink($path): void throws` | delete a file | 404 / 409 (a directory) |
| `mkdir($path): void throws` | the directory and its parents; there already is fine | 409 (a file is in the way) |
| `scandir($dir): list<string> throws` | names, sorted, without `.` and `..` | 404 / 409 |

Every path is checked first: empty, a zero byte, or longer than 4 KB fails with 400 (and is `false` for the three
`bool` functions). Runtime: `runtime/files.c`. Test: `tests/files.pn` (in the CI sanitizer list).

## Decisions and why

1. **Text only (ST1).** Every Pin string is valid UTF-8 (design/strings.md). A file that is not UTF-8 fails with
   415 rather than being repaired with U+FFFD: repairing would silently damage an image or a Latin-1 file the
   moment the program writes it back. Binary files stay outside Pin strings: in Tack they go straight to S3/R2
   with presigned URLs. A binary type (`bytes`) would be a language change and is not part of this.
2. **Failing calls use `throws`, never `false`.** Same as `http_get()` and `run()`; the code says why (HTTP-like
   codes, so a handler can pass them on). `file_exists` / `is_file` / `is_dir` answer a question and cannot fail.
3. **Whole files, no handles.** No `fopen`/`fread`/`fclose`: a handle is a resource whose lifetime the ownership
   checker would have to follow, and web handlers rarely need one. 64 MB is the read limit (as for `run()`).
4. **Writes replace in one step.** `file_put_contents()` without `FILE_APPEND` writes a temporary file next to the
   target and renames it over the target, so another request never reads half a file. Cost: the new file gets
   default permissions, and a crash can leave a `*.pin-tmp-*` file behind. PHP writes in place.
5. **`mkdir()` is always `mkdir -p`** and accepts an existing directory: the common case, and one fewer way to fail.
6. **No sandbox in the language.** Pin does not restrict which paths a program may open, like PHP without
   `open_basedir`. Checking a path built from a request is the framework's job: Tack's `Storage` refuses `..`,
   absolute paths and hidden names before touching the disk.
7. **Blocking.** The calls hold their thread while the disk answers. Local disks answer in microseconds; a
   network file system would stall the other tasks on that thread. Not solved here.

## Not built (yet)

`rmdir`, `rename`, `copy` for files, `file()` (lines), `filemtime`, `fopen` and handles, locking, binary files.
