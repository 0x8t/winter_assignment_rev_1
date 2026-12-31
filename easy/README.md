# Easy: winterass_beginner

A stripped Linux binary guards a 24-character flag, but it does not keep the encrypted bytes inside itself. At runtime it assembles a hidden server address in memory, retrieves an encrypted blob from that server, and decodes it in simple layers.

Recover the hidden address, read the server warning, obtain the blob, and undo the decoding.

This challenge makes live HTTPS requests from the binary and requires outbound network access plus libcurl.so.4. The server address is intentionally not listed here. It might trigger your antivirus, add it to exceptions. Using the provided binary as intended is expected.

## Flag format

`flag{...}` is 24 characters total. Characters inside the braces are `a-z`, `0-9`, or `_`.

## Binary

- Category: Reverse Engineering
- Platform: Linux x86-64 ELF, stripped, dynamically linked
- Binary: `winterass_beginner`
- Size: 14600 bytes
- SHA-256: `86bbbed8c8c500175d309b7e593f984a0eed7d189ca8e4e284f14a0c4e00969c`

## Hints

Hints are available in the binary's output and unlock as you progress through the checks.
