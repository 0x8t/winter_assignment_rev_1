# Hard: winterassrev

Four gates protect a single flag. Each gate uses a different reversing concept; each failure message names the primitive in play, and each cleared gate reveals a hint for the next.

No external services, no anti-debugging, no environment tricks. Just a stripped Linux x86-64 binary and the layers inside it.

## Flag format

`flag{xxxxxx-xxxxxx-xxxxxx-xxxxxx}` is 33 characters total. Each six-character group uses `a-z` and `0-9`.

## Binary

- Category: Reverse Engineering
- Platform: Linux x86-64 ELF, stripped, dynamically linked
- Binary: `winterassrev`
- Size: 14544 bytes
- SHA-256: `6f1e2b7c5ac03ab0c271ea90205f409e2161d0b3e5c57524f532d0a38e4fb6b0`

## Hints

Hints are available at runtime, one per cleared gate. Start with static analysis; a debugger is allowed.
