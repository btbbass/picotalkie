---
description: >-
  Read the main() of a Raspberry Pi Pico 2 W program in Arm Thumb-2 assembly,
  follow its loop instruction by instruction, see what the optimizer changed,
  and predict how the assembly changes when you change one line of C.
comments: true
---

# Intermezzo 2 · Reading the assembly

**Goal:** read `main()` from part 1 as the CPU runs it, one instruction at a
time, in the `.dis` file the build left behind. Along the way we see how much
the compiler rewrites our C before it reaches the chip, and we find out where
`count` went, since [intermezzo 1](intermezzo-1-inside-the-pico-2.md) couldn't
find it anywhere in memory.

!!! abstract "In this intermezzo"
    - Open `main()` in assembly
    - Follow the loop instruction by instruction
    - See what the optimizer did
    - Predict the effect of a change

## What you need

- [Intermezzo 1](intermezzo-1-inside-the-pico-2.md): the CPU's
  registers, and the toolchain on your terminal's `PATH`.
- The build of `step_01` from [part 1](01-blink-and-serial.md#5-build), made
  with `tools/build.sh`. A `Debug` build gives different assembly.
- `step_01/main.c` open next to it (it's also in the
  [full listing](#full-listing) at the bottom of this page).
- Optional, for colours: the **Arm Assembly** extension for VS Code
  (`dan-c-underwood.arm`). It recognises `.s` files only, so once the `.dis`
  is open, pick **Arm** from the language mode in the status bar.

## The big picture

The compiler reads the whole function at once, so it does not translate our C
line by line. It works out what the function has to do, and it writes the
fastest sequence of instructions it can find that has the same effect, as the
`Release` build of `tools/build.sh` asks with `-O3`. That is why some lines of
C become several instructions, some move somewhere else, and some disappear.

In part 1, `main()` ends in a `while (true)` loop that keeps the LED off for
200 ms and on for 800 ms, and prints a line each time it turns it off. This is
that `printf` line:

```text title="arm-none-eabi-objdump -S (excerpt)"
            printf("blink %" PRIu32 "\n", count++);
1000027e:	4631      	mov	r1, r6
10000280:	4811      	ldr	r0, [pc, #68]	@ (100002c8 <main+0xe8>)
10000282:	f003 fb1d 	bl	100038c0 <__wrap_printf>
```

The line of C became three instructions, and the `++` of `count++` is not
among them, because the compiler moved it further down the loop.

## 1. Open `main()` in assembly

Open `build/step_01/step_01.dis` in VS Code, and search for `<main>:`
(++ctrl+f++). These are its first six lines:

```text title="build/step_01/step_01.dis (excerpt)"
100001e0 <main>:
100001e0:	b5f8      	push	{r3, r4, r5, r6, r7, lr}
100001e2:	f003 faab 	bl	1000373c <stdio_init_all>
100001e6:	f005 fd53 	bl	10005c90 <cyw43_arch_init>
100001ea:	b110      	cbz	r0, 100001f2 <main+0x12>
100001ec:	f04f 30ff 	mov.w	r0, #4294967295	@ 0xffffffff
100001f0:	bdf8      	pop	{r3, r4, r5, r6, r7, pc}
```

Every line has three columns: the address of the instruction in flash, its
encoding in hex (2 bytes like `b5f8`, or 4 like `f003 faab`), and the
instruction itself. Arm's [Generic User Guide](https://support.arm.com/documentation/100235/latest/)
describes every one. In the order the CPU runs them:

1. `push` saves `r4` to `r7` and `lr` on the stack, because `main()` is going
   to use those registers and to call other functions (`r3` goes along only
   to keep the stack aligned to 8 bytes).
2. `bl` (*branch with link*) calls `stdio_init_all`: it jumps there, and puts
   the return address in `lr`.
3. `bl` calls `cyw43_arch_init`, which leaves its result in `r0`.
4. `cbz r0` (*compare and branch if zero*) jumps to `0x1000_01f2`, the rest of
   `main()`, when the result is 0, which means success.
5. Otherwise, `mov.w` puts −1 in `r0` (`0xffffffff` is −1 in 32 bits): this
   is the `return -1` of `main()`'s error path.
6. `pop` restores the registers, and it pops the saved `lr` straight into
   `pc`, so the CPU continues where `main()` was called from.

These lines show [the rule every function follows on Arm](https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst): the first arguments
go in `r0` to `r3`, and the result comes back in `r0`.

**You should see** `<main>:` at `100001e0`, starting with `push`.

<a id="why-does-main-call-a-veneer"></a>

??? info "Why does `main()` call a veneer?"
    A few lines further down, `main()` calls `____aeabi_uldivmod_veneer`, a
    function we never wrote:

    ```text title="build/step_01/step_01.dis (excerpt)"
    10009548 <____aeabi_uldivmod_veneer>:
    10009548:	f85f f000 	ldr.w	pc, [pc]	@ 1000954c <____aeabi_uldivmod_veneer+0x4>
    1000954c:	20001019 	.word	0x20001019
    ```

    `__aeabi_uldivmod` is the compiler library's (`libgcc`) 64-bit division,
    and it runs from RAM, at `0x2000_1018`. The SDK's linker script keeps
    `libgcc`, `libm` and the `mem*` functions of `libc` out of the flash code
    ([`default_text_excludes.incl`](https://github.com/raspberrypi/pico-sdk/blob/2.3.0/src/rp2_common/pico_standard_link/script_include/default_text_excludes.incl),
    in `pico_standard_link`). So they end up
    in `.data`, and they are copied to RAM at boot, like the variables.

    The SDK's own comment calls them "floating point and time critical (e.g.
    memset, memcpy) code". Code in RAM should not have to wait for a cache
    miss, which is probably why the SDK treats it as time critical.

    A `bl` can only jump about 16 MB away, and RAM is 256 MB away from the
    flash. So the linker adds a *veneer*, 8 bytes in flash that load the full
    address into `pc`. The last bit of `0x20001019` is set because it marks a
    Thumb instruction, so the real address is `0x2000_1018`.

## 2. Follow the loop

[`objdump -S`](https://sourceware.org/binutils/docs/binutils/objdump.html) puts each line of C right above the instructions it became, so
that its output is much easier to follow than the `.dis`:

```bash
arm-none-eabi-objdump -S --start-address=0x100001e0 --stop-address=0x100002cc build/step_01/step_01.elf
```

At first, the loop checks `(now - last_update) >= OFF_MS`, and that check
becomes three instructions:

```text title="arm-none-eabi-objdump -S (excerpt)"
1000021e:	1b63      	subs	r3, r4, r5
10000220:	2bc7      	cmp	r3, #199	@ 0xc7
10000222:	d80c      	bhi.n	1000023e <main+0x5e>
```

1. `subs` puts `now` (`r4`) minus `last_update` (`r5`) in `r3`.
2. `cmp` compares it with 199, and sets the flags.
3. `bhi` (*branch if higher*, unsigned) jumps to the code that switches the
   LED on when the gap is more than 199, which is the same as 200 or more. It
   is an unsigned comparison because the variables are `uint32_t`, and that is
   what keeps the [wrap-around](01-blink-and-serial.md#4-a-loop-that-never-waits)
   harmless.

Further down, the check against 800 is `cmp.w r3, #800`, followed by `bcs`.

`led_on` is gone, because the compiler turned our single loop into two small
loops, one that waits 200 ms with the LED off and one that waits 800 ms with
it on. The first runs only while the LED is off and the second only while it
is on, so the compiler has no reason to store `led_on` anywhere.

`count`, instead, lives in `r6`:

- `movs r6, #0` sets it to zero before the loop;
- `mov r1, r6` passes it to `printf` as the second argument (the first, in
  `r0`, is the address of the string `"blink %lu\n"`);
- `adds r6, #1` adds one after the call.

`nm` never lists local variables, so it could not have found `count` anyway,
but here there is even less to find, because no instruction of `main()` ever
stores `count` in memory, so it has no address of its own.

**You should see** `movs r6, #0`, `mov r1, r6` and `adds r6, #1` in the
output, and no `str` of `r6`.

??? info "Why is dividing by 1000 a multiplication?"
    `to_ms_since_boot()` turns the microseconds from the timer into
    milliseconds with the SDK's `us_to_ms()` (`pico/time.h`), and the SDK
    already splits the work in two. When the microseconds don't fit in 32
    bits, which happens after about 71.6 minutes, it does a 64-bit division,
    the `__aeabi_uldivmod` behind the veneer. Before that, it divides a
    32-bit number:

    ```c title="pico/time.h (SDK 2.3.0, excerpt)"
    static inline uint32_t us_to_ms(uint64_t us) {
        if (us >> 32u) {
            return (uint32_t)(us / 1000u);
        } else {
            return ((uint32_t)us) / 1000u;
        }
    }
    ```

    Inside the loop, that 32-bit division has no divide instruction at all:

    ```text title="arm-none-eabi-objdump -S (excerpt)"
    10000268:	fba7 3000 	umull	r3, r0, r7, r0
    1000026c:	0985      	lsrs	r5, r0, #6
    ```

    `r7` holds `0x10624dd3`, which is 2³⁸ / 1000 rounded up. `umull`
    multiplies the microseconds by it into a 64-bit result, and keeping only
    the high word (`r0`) already divides by 2³². Shifting that right by 6
    more bits divides by 2³⁸ in all, and leaves exactly microseconds / 1000
    for every 32-bit value.

    Inside the loop, which runs thousands of times a second, the compiler
    chose this multiplication and shift. Before the loop, where the same line
    runs only once, it used `udiv`, the Cortex-M33's own divide instruction.

## 3. Change one line, predict the assembly

Once you can follow `main()` in assembly, you can also guess how it changes
when you change one line of C, and then check your guess against the real
build. For each change below, write down what you expect to see, make the
change in `step_01/main.c`, rebuild with `tools/build.sh step_01`, and look
again.

1. **`#define ON_MS 500`.** The comparison with 800 should become a
   comparison with 500.
2. **`static uint32_t count = 0;`** A `static` local variable keeps its value
   for the whole program, so it needs a fixed address, and `count` should
   appear in `nm` and in `.bss`, since it starts at zero.

**You should see**, for the first change, `cmp.w r3, #500` twice in `main()`,
where `cmp.w r3, #800` was. For the second, `nm` lists it with GCC's suffix
for static locals:

```text
20001c70 00000004 b count.0
```

and the loop now reads it from memory with `ldr r1, [r7, #0]`, and writes
`count + 1` back with `str r3, [r7, #0]`, right before calling `printf`.
`main()` even gets shorter, 224 bytes instead of 236. When you are done, put the file back with
`git restore step_01/main.c`, and rebuild.

## When it doesn't work

| Symptom | Likely cause | Check |
|---|---|---|
| The assembly differs from this page | A `Debug` build, or another SDK or compiler | `grep CMAKE_BUILD_TYPE build/CMakeCache.txt` should say `Release` (if it says `Debug`, run `tools/build.sh step_01` again), and `arm-none-eabi-gcc --version` 15.2.1. The SDK's `Debug` uses `-Og`: `main()` is 148 bytes, and `count` is in `r7` |
| `objdump -S` shows no C | The `.elf` has no debug information | `grep CMAKE_C_FLAGS_RELEASE build/CMakeCache.txt` should show `-g -O3 -DNDEBUG` |
| The search finds no `<main>:` | The wrong file is open | Search the `.dis`, not the `.elf.map` |
| Your edits still show after the exercise | `step_01/main.c` not restored | `git status` should list nothing |

## Try this

1. Make `count` `volatile`, predict where it goes, and rebuild. (It moves to
   the stack, and the loop reads it with `ldr r1, [sp, #4]`.)
2. Put `__attribute__((optimize("O0")))` in front of `int main(void)`. This
   turns the optimizer off for `main()` only. How big is `main()` now, and
   where is `count`?

## Recap

`count` lives in `r6` for as long as `main()` runs, and since `main()` never
stores it in memory, it has no address of its own, which is also why a debugger
sometimes says *optimized out*.

- A `.dis` line is an address, an encoding and an instruction.
- The optimizer removed `led_on`, and turned `/ 1000` into a multiplication.
- One rebuild checks a guess about the assembly.

## Official references

- [Arm Cortex-M33 Devices Generic User Guide](https://support.arm.com/documentation/100235/latest/): every instruction on this
  page, with what it does and the flags it changes.
- [Armv8-M Architecture Reference Manual](https://support.arm.com/documentation/ddi0553/latest/): the formal definition, for
  the details the guide leaves out.
- [Procedure Call Standard for the Arm Architecture](https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst): which registers
  carry the arguments and the result, and who saves what.
- GNU binutils: [`objdump`](https://sourceware.org/binutils/docs/binutils/objdump.html).

## Full listing

The C we read in assembly:

```c title="step_01/main.c"
--8<-- "step_01/main.c"
```

---

**Next:** the third intermezzo opens the CMake files that drove this build,
and explains why the order of their lines matters. It's coming soon.
