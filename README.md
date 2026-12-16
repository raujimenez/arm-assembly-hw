# arm-assembly-hw

ARM (32-bit, ARMv6/v7 with VFP) assembly homework programs, written for a
Raspberry Pi running Raspberry Pi OS (32-bit). Each file defines `main` and
calls libc (`scanf`, `printf`, and, in p2, `time`/`rand`), so they are linked
with `gcc`, which provides the C runtime.

| File | What it does |
| --- | --- |
| `rxj1737_p1.s` | Tiny integer calculator. Reads `<int><op><int>` (for example `3+4`, with no spaces) and prints the result. Supported operators: `+`, `-`, `*`, `<` (prints 1 if the first operand is less than the second). |
| `rxj1737_p2.s` | Seeds the random number generator, fills a 10-element array with random numbers modulo 1000, prints every element, then prints the minimum and maximum. |
| `rxj1737_p3.s` | Reads `n` and `m` and prints the number of partitions of `n` using integers up to `m`, computed with recursion. Loops, reading further pairs, until interrupted (Ctrl-C). |
| `rxj1737_p4.s` | Reads a numerator and a denominator (integers) and prints their quotient as a floating-point value using the VFP unit. |
| `rxj1737_pfinal.s` | Reads 10 integers into an array, prints the array, then prompts for a search value and reports the match or that the value is not in the array. |

## Build and run

On a Raspberry Pi (or any ARM Linux machine with `gcc`):

```sh
gcc -o p1 rxj1737_p1.s      # same for p2, p3, p4, pfinal
./p1
```

Equivalent two-step form using the assembler directly:

```sh
as -o p1.o rxj1737_p1.s
gcc -o p1 p1.o
```

Programs read from standard input, so run them interactively or pipe input,
for example `echo "3+4" | ./p1`.

These sources are 32-bit ARM and will not assemble on x86 or Apple Silicon
machines; build them on a Raspberry Pi or an ARM Linux VM/emulator (for
example `qemu-user` with an `arm-linux-gnueabihf` toolchain).

Compiled binaries (`a.out`, `*.o`) are ignored by git.
