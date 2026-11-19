# Security Review: geometry_overflow.c

## Summary

The original signed-overflow demonstration performed `int * 2` and `int * int` operations after reading an untrusted radius. Signed integer overflow is undefined behavior in C, so the compiler could produce unexpected results or optimize the code unpredictably.

The program is otherwise interactive and has no file, network, authentication, or memory-allocation security boundary.

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | geometry_overflow.c | 38-45 | Signed integer overflow in the geometry calculations caused undefined behavior | 10/10 |
| 2 | ⚪ LOW | geometry_overflow.c | 48-58 | Negative radii could be converted to unsigned values and produce meaningless geometry results | 8/10 |

## Mitigation

The signed-overflow demo now:

- Rejects negative radii.
- Calculates diameter and area with `int64_t`.
- Simulates signed 32-bit wraparound with modulo arithmetic.
- Formats the simulated values with `int32_t` types.
- Never executes a signed 32-bit overflow in C.

The unsigned demo retains defined modulo-2^32 wraparound behavior for teaching purposes. The overflow-safe demo uses `int64_t` intermediate values and rejects results outside the 32-bit signed range.

Input parsing uses `fgets`, `strtol`, range checks, and newline validation to prevent malformed numeric input and integer range errors.

## Verification

The program was compiled with:

```text
gcc -std=c11 -Wall -Wextra -Wpedantic -fsanitize=undefined,address
```

It was tested with valid, negative, malformed, and overflow-producing inputs. No sanitizer findings were reported.
