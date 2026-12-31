# Challenge Resources

Links for both challenges.

## Both challenges

| Part / Layer | Concept | Resources |
| --- | --- | --- |
| Binary inspection | Stripped ELF, sections, imports, strings | [elf(5)](https://man7.org/linux/man-pages/man5/elf.5.html), [readelf(1)](https://man7.org/linux/man-pages/man1/readelf.1.html), [objdump(1)](https://man7.org/linux/man-pages/man1/objdump.1.html), [strings(1)](https://man7.org/linux/man-pages/man1/strings.1.html) |
| Assembly | x86-64 instruction semantics | [Felix Cloutier's x86 reference](https://www.felixcloutier.com/x86/) |
| Reversing fundamentals | Reading and reversing compiled binaries | [Reverse Engineering for Beginners](https://beginners.re/) |
| Dynamic analysis | GDB breakpoints and inspecting memory | [GDB manual](https://sourceware.org/gdb/current/onlinedocs/gdb.html/), [Breakpoints](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Breakpoints.html), [Examining Memory](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Memory.html) |

## Easy: winterass_beginner

| Part / Layer | Concept | Resources |
| --- | --- | --- |
| Hidden URL and path tables | XOR and bit rotation | [C bitwise operators](https://en.cppreference.com/w/c/language/operator_arithmetic), [Circular shift](https://en.wikipedia.org/wiki/Circular_shift) |
| Runtime HTTP fetch | libcurl easy interface | [libcurl easy interface](https://curl.se/libcurl/c/libcurl-easy.html), [`curl_easy_setopt`](https://curl.se/libcurl/c/curl_easy_setopt.html), [`curl_easy_perform`](https://curl.se/libcurl/c/curl_easy_perform.html), [simple libcurl example](https://curl.se/libcurl/c/simple.html) |
| Receive callback | Writing fetched bytes into a buffer | [`CURLOPT_WRITEFUNCTION`](https://curl.se/libcurl/c/CURLOPT_WRITEFUNCTION.html), [`CURLOPT_WRITEDATA`](https://curl.se/libcurl/c/CURLOPT_WRITEDATA.html) |
| Payload encryption | Repeating-key XOR | [XOR cipher](https://en.wikipedia.org/wiki/XOR_cipher) |
| Key recovery shortcut | Known `flag{` plaintext prefix | [Known-plaintext attack](https://en.wikipedia.org/wiki/Known-plaintext_attack) |

## Hard: winterassrev

| Part / Layer | Concept | Resources |
| --- | --- | --- |
| Gate 1 | XOR and bit rotation | [C bitwise operators](https://en.cppreference.com/w/c/language/operator_arithmetic), [Circular shift](https://en.wikipedia.org/wiki/Circular_shift) |
| Gate 2 | Linear system modulo prime 41 | [Gaussian elimination](https://en.wikipedia.org/wiki/Gaussian_elimination), [Finite field arithmetic](https://en.wikipedia.org/wiki/Finite_field_arithmetic), [Modular multiplicative inverse](https://en.wikipedia.org/wiki/Modular_multiplicative_inverse) |
| Gate 2 implementation | Modular inverse in Python | [`pow(base, -1, mod)`](https://docs.python.org/3/library/functions.html#pow) |
| Gate 2 alternative | SMT solving with Z3 | [Z3 Guide](https://microsoft.github.io/z3guide/), [Z3 Python API](https://z3prover.github.io/api/html/namespacez3py.html) |
| Gate 3 | Custom stack VM and bytecode emulation | [Write Your Own Virtual Machine](https://justinmeiners.github.io/lc3-vm/), [Crafting Interpreters: A Bytecode Virtual Machine](https://craftinginterpreters.com/a-bytecode-virtual-machine.html) |
| Gate 4 | FNV-1a-64 hash | [Official FNV specification](https://www.isthe.com/chongo/tech/comp/fnv/index.html) |
| Gate 4 | xorshift and xorshift64* | [Vigna's xorshift* paper](https://arxiv.org/abs/1402.6246), [Marsaglia's xorshift paper](https://www.jstatsoft.org/article/view/v008i14), [xorshift overview](https://en.wikipedia.org/wiki/Xorshift) |
| Gate 4 implementation | 64-bit unsigned wraparound | [C unsigned overflow](https://en.cppreference.com/w/c/language/operator_arithmetic#Overflows) |
