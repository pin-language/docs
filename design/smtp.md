# Pin — sending e-mail over SMTP

**Status (built 2026-12-14, branch `feat/laravel-style`, not released):** `smtp_send()` hands one message to an
SMTP server. Decided by me under the owner's "do all of it, don't stop to ask".

Decision rule: memory safety > speed > clarity > looking like PHP.

```php
$msg = "From: app@example.com\r\nTo: ann@example.com\r\nSubject: Hello\r\n\r\nHi Ann\r\n";
try smtp_send("127.0.0.1:25", "app@example.com", ["ann@example.com"], $msg, 10000);
```

## Decisions and why

1. **Plain SMTP to a relay, no STARTTLS and no AUTH.** Same reason as design/tls.md: Pin does not link a TLS
   library. The program talks to a relay next to it (Postfix configured as a smarthost, a provider's local
   agent, or Mailpit on :1025 while developing), and the relay does TLS and logs in to the provider. Sending
   a password over plain SMTP across a network would leak it, so AUTH is left out on purpose.
   For a provider with an HTTP API (Resend, Postmark, SES), Tack's `http` mailer through the egress proxy is the
   simpler choice.
2. **A built-in, not a raw socket API.** A general TCP API would be a bigger language change and easier to
   misuse; one function with a fixed conversation (EHLO, MAIL FROM, RCPT TO, DATA, QUIT) is enough for mail.
3. **Nothing reaches the server that could start another command.** Addresses must be plain (visible ASCII with
   an `@`, no spaces, `<>`, quotes, parentheses, commas or semicolons, at most 254 bytes) or the call fails with
   400 before connecting. The message's line endings become CRLF and every line starting with `.` gets a second
   one (dot-stuffing, RFC 5321 4.5.2), so text in the message cannot end DATA early.
4. **Errors**: 400 bad arguments, 502 cannot connect or the server refused (its reply line is in the message),
   504 no answer within `$ms`, 413 over 32 MB; at most 100 recipients. Waiting goes through the scheduler, so
   other tasks keep running. The server name goes through the same host check as `http_get()` (no `0x7f.1`).
5. **The message is the caller's.** Pin does not build headers or MIME; Tack does (Subject as an RFC 2047
   encoded word, body as base64 UTF-8 HTML), so what goes on the wire is ASCII.

## Tested

`tests/run_tests.py` runs `tests/server/smtp.pn` against a fake SMTP server written in Python: the envelope, CRLF,
dot-stuffing, a refused sender (502), and addresses with CR/LF or spaces never reaching the server. Not tested
against a real Postfix or provider.
