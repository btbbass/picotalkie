---
description: >-
  Meet the Arm Cortex-M33 inside the Raspberry Pi Pico 2 W, see how it runs
  code straight from the flash chip, and find where every part of a program
  lives in memory, using the files the build leaves behind.
comments: true
---

# Intermezzo 1 · Inside the Pico 2: the CPU, the flash and the memory

**Goal:** a short introduction to the Cortex-M33, the processor that powers our
Pico 2, and where our program lives in memory.

!!! abstract "In this intermezzo"
    - Meet the Cortex-M33 and its registers
    - See how code runs from flash
    - Read the build outputs
    - Find anything in the memory map

## What you need

- The build of `step_01` from [part 1](01-blink-and-serial.md#5-build), made
  with `tools/build.sh step_01`. Every size and address on this page comes
  from that build.
- VS Code with the repository open, and its terminal.
- The toolchain's own tools ([`arm-none-eabi-objdump`](https://sourceware.org/binutils/docs/binutils/objdump.html),
  [`arm-none-eabi-nm`](https://sourceware.org/binutils/docs/binutils/nm.html)). VS
  Code's terminal already finds them, because the repository's
  `.vscode/settings.json` adds them to its `PATH`. In any other terminal, add
  them yourself:

```bash
export PATH="$HOME/.pico-sdk/toolchain/15_2_Rel1/bin:$PATH"
arm-none-eabi-objdump --version
```

**You should see:**

```text
GNU objdump (Arm GNU Toolchain 15.2.Rel1 (Build arm-15.86)) 2.45.1.20251203
```

## The CPU we are talking to

The RP2350 is a microcontroller, a single chip that contains the processor,
its RAM and the peripherals. Its processor has two cores, so it can run two
streams of instructions at the same time, while they share the same memory and
peripherals.

Each core is an [**Arm Cortex-M33**](https://support.arm.com/documentation/100230/latest/), a 32-bit core designed for
microcontrollers, which runs at 150 MHz by default. It also has a
floating-point unit for single-precision numbers, and DSP instructions that
speed up signal-processing arithmetic, the kind of work the audio filters later
in the series do. It
even has TrustZone, which can divide the chip into a secure and a non-secure
world, but we will meet it only much later.

Our program runs on the first core, core 0, while core 1 stays idle, because
our program never starts it, and one core is enough for everything the
walkie-talkie does in this series.

!!! tip "Did you know?"
    Next to its two Arm Cortex-M33 cores, the RP2350 also contains [two RISC-V cores](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf "RP2350 datasheet, chapter Hazard3 processor"), and the chip chooses which ones to start when it boots, depending on how the program was built. This series stays on Arm, but let me know if you want to know more about that!

The CPU does all its integer work in 16 registers of 32 bits, small slots inside the
core that it can read without going to memory:

| Register | What it holds |
|---|---|
| `r0` to `r12` | Data: the values being worked on |
| `sp` (`r13`) | The stack pointer: the top of the stack |
| `lr` (`r14`) | The link register: where to return after a function call |
| `pc` (`r15`) | The program counter: the address of the next instruction |

Next to them, four flags (negative, zero, carry and overflow) keep the result
of the last comparison, so that the next instruction can decide whether to
jump.

The instructions are [**Thumb-2**](https://support.arm.com/documentation/100235/latest/), the only set the Cortex-M33 runs. Most of
them are 2 bytes long and the others 4, mixed freely, which keeps the code
small. The Cortex-M33 is also a *load/store* design, so arithmetic works only on registers, and
data moves between registers and memory only through load and store
instructions (`ldr`, `str`, `push`, `pop`).

Our program itself sits outside the RP2350, in a separate 4 MB flash chip on
the board, connected by QSPI (a serial bus with four data lines). The RP2350's
flash interface makes that chip appear at address `0x1000_0000`, so the CPU
fetches its instructions from there as if it were ordinary memory, without
copying them first. This is called *execute in place*
([XIP](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf "RP2350 datasheet, chapter External flash and PSRAM (XIP)")).

Reading the flash chip is slow compared to the CPU, so a 16 KB cache inside
the RP2350 keeps the instructions used most recently. The flash interface goes
out to the chip only when the instruction the CPU asks for isn't there (a
*miss*).

![The Cortex-M33 with its registers fetches instructions from address 0x10000000 through the 16 KB XIP cache. On a miss, the flash interface reads them from the external 4 MB flash chip over four QSPI lines. Variables and the stack are in the 520 KB of on-chip SRAM](assets/intermezzo-1/d0-fetch.svg){ .diagram loading=lazy }

*The CPU reads almost all of its instructions from the flash chip through a
16 KB cache, so the ones it runs over and over, like those of the `while (true)`
in `main()`, don't have to wait for the flash chip each time.*

The whole of `main()` takes 236 bytes, so once its `while (true)` has
run the first time, its instructions should stay in the cache. The variables
and the stack live in 520 KB of
on-chip SRAM, starting at `0x2000_0000`.

## The big picture

Everything we look at on this page comes from the same build, and almost all of
it from one file, `step_01.elf`.

When we build, the compiler first turns `main.c` into an object file (`.o`), and it
does the same for every SDK source that our program needs. That is so the
linker can then join them all into the `.elf`, following a
[linker script](https://sourceware.org/binutils/docs/ld/), which tells it where the flash and
the RAM are, and which parts of the program go in each.

At the end, the build converts the `.elf` into the formats that other tools
want, among them the `.dis`, every instruction of the program in assembly.
Next to them, it leaves the `.map`, which the linker wrote, and which says
where every piece went.

![main.c and the SDK sources are compiled into .o files, the linker joins them into step_01.elf using the linker script, and the .elf is converted into .bin, .hex and .uf2. The linker also writes the .map, and the .dis is disassembled from the .elf](assets/intermezzo-1/d1-outputs.svg){ .diagram loading=lazy }

*The `.bin`, `.hex`, `.uf2` and `.dis` are all made from the `.elf`, while the
`.map` comes out of the link, together with the `.elf`.*

## 1. Meet the files

At first, open `build/step_01/` in VS Code's Explorer, in order to see the
`step_01.*` files the build left there (or, if you prefer, list them from the
terminal):

```bash
ls -l build/step_01/step_01.*
```

| File | Bytes | What it is |
|---|---:|---|
| `step_01.elf` | 1,184,112 | The whole program, with every address and the debug information. The `.bin`, `.hex`, `.uf2` and `.dis` are made from it |
| `step_01.bin` | 272,520 | Only the bytes that go into flash, from `0x1000_0000` on, with no addresses |
| `step_01.uf2` | 545,792 | The same bytes in 512-byte blocks, each with its address, for the [BOOTSEL drive](01-blink-and-serial.md#6-flash) |
| `step_01.hex` | 766,619 | The same bytes as text (Intel HEX), for flashing tools that want it |
| `step_01.elf.map` | 587,685 | The linker's report: where every section, function and variable went |
| `step_01.dis` | 718,658 | The disassembly: every instruction of the program, with its address |

The `.elf` is by far the largest, but most of it stays on your computer,
because about 860 KB of it is debug information, which tells a debugger which
line of C each instruction came from. The `.bin`, instead, is the program
exactly as it sits in flash, and its 272,520 bytes end at `0x1004_2888`, which
is the address that the linker calls `__flash_binary_end`.

**You should see** the six `step_01.*` files, next to a `CMakeFiles` folder
and a `cmake_install.cmake` file that we can ignore. The `.bin`, the `.uf2` and the `.hex` should
have the same sizes as in the table. Your `.elf`, `.dis` and `.map` can
differ, because they contain paths of your computer (your build folder, and
the SDK in your home folder). The `.map` has them thousands of times, so its
size can change by much more than a few bytes.

## 2. Where everything lives

```bash
arm-none-eabi-objdump -h build/step_01/step_01.elf
```

These are the six sections we need, without the unused columns:

```text
Idx Name          Size      VMA       LMA
  0 .text         000095a4  10000000  10000000
  1 .rodata       00037c70  100095a8  100095a8
  9 .data         00001630  20000110  10041244
 13 .bss          000012bc  20001740  10042874
 18 .heap         00000800  200029fc  200029fc
 21 .stack_dummy  00000800  20081000  20081000
```

Each line is a *section*, with its size and two addresses in hex:

- **VMA:** where the program uses the section while it runs.
- **LMA:** where its content is stored in the image you flash.

**You should see** `.text` at `0x10000000`, and `.data` with two addresses:
`0x20000110` in RAM and `0x10041244` in flash.

The first digits of the VMA tell you where each section lives:

- **In flash, at `0x1000…`:** `.text` is the code (38,308 bytes), and
  `.rodata` the constants (228,464 bytes, mostly the wireless chip's
  firmware). The CPU uses them in place, so their two addresses are the same.
- **In RAM, at `0x2000…`:** `.data` holds the variables that start with a
  value, plus some code (5,680 bytes in all), and `.bss` the variables that
  start at zero (4,796 bytes). `.heap` is where `malloc()` starts handing out
  memory.

`.data` is the section where we can find the variables used in the code, with
an initialisation value different from zero (and, as we will see, some code
too). In our case, for example, we can
find `_usbd_rhport`, a variable of the SDK's USB driver whose init value is
`0xff` (our `main.c` has none, because its variables are all local).

The program needs these variables in RAM, with their starting values, when it
starts, so those values are stored in flash, and in the table above, `.data` is
shown with two different addresses: the VMA indicates where this section
begins in RAM (`0x2000_0110`), and it is used at runtime to read and write the
values.

The LMA is where this section is stored in flash
(`0x1004_1244`): at startup, when the RAM is still uninitialised, the initial
values for the variables in `.data` are copied from this flash address to RAM.

In our build, most of `.data` is code, which the SDK keeps in RAM so that it
doesn't wait for the flash:

| Inside `.data` | Bytes |
|---|---:|
| 35 functions, such as `memcpy`, `memset` and `__aeabi_uldivmod` (the 64-bit division), from `0x2000_0110` to `0x2000_1650` | 5,440 |
| 9 variables (such as `_usbd_rhport`), a small table of handler slots (`irq_handler_chain_slots`) and padding | 240 |

[Intermezzo 2](intermezzo-2-reading-the-assembly.md#why-does-main-call-a-veneer)
shows one of those functions at work.

`.bss` shows two addresses too, but it doesn't need that copy, because its
variables all start at zero. The start-up code only fills its part of RAM with
zeros, so its LMA is never used, and the heap and the stack have nothing to
load at all.

The stack is the odd one out, because it isn't in the main RAM but in the
second of the two small 4 KB *scratch* banks that follow the main 512 KB of
RAM (together, they make the 520 KB we met at the start). It starts at the top of that bank,
`0x2008_2000`, and grows downwards, into the 2 KB that the linker reserves for
it, down to `0x2008_1800`.

The `.stack_dummy` line in the table only tells the linker how much to
reserve, which is why it shows the bottom of the bank, `0x2008_1000`, and not
the stack's own addresses.

![An address bar. Flash at 0x10000000 holds .text (38 KB), .rodata (228 KB, mostly the CYW43 firmware) and the flash copy of .data. RAM at 0x20000000 holds .data, .bss and the heap. The second scratch bank, at 0x20081000, holds the stack, which starts at 0x20082000. An arrow shows .data being copied from flash to RAM at boot](assets/intermezzo-1/d2-memory.svg){ .diagram loading=lazy }

*Code and constants stay in flash, while the variables, the stack and a few
library functions go to RAM.*

The `.map` lists the regions the linker was told about, under *Memory
Configuration*:

```text title="build/step_01/step_01.elf.map (excerpt)"
Name             Origin             Length             Attributes
FLASH            0x10000000         0x00400000         xr
RAM              0x20000000         0x00080000         xrw
SCRATCH_X        0x20080000         0x00001000         xrw
SCRATCH_Y        0x20081000         0x00001000         xrw
```

**You should see** `SCRATCH_Y` at `0x20081000`, 4 KB long: the bank that ends
at `0x2008_2000`, where the stack starts.

<a id="what-runs-before-main"></a>

??? info "What runs before `main()`?"
    The variables in `.data` start with a value, and that value has to be in
    RAM when `main()` begins. So the program carries it in flash, after
    `.rodata` (and two small sections we don't need here), at `0x1004_1244`,
    where `arm-none-eabi-objdump -h` shows it as
    the section's *load address* (LMA). From there, the SDK's start-up code,
    [`pico_crt0/crt0.S`](https://github.com/raspberrypi/pico-sdk/blob/2.3.0/src/rp2_common/pico_crt0/crt0.S), copies it over.

    By the time `crt0.S` runs, the [boot ROM](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf "RP2350 datasheet, chapter Bootrom") (the small program built into
    the chip) has already set up the flash interface (otherwise the CPU
    couldn't have fetched the start-up code at all). From its `_reset_handler`, `crt0.S` then:

    1. walks `data_cpy_table` and calls `data_cpy` for each entry. In our
       build only one entry has anything in it: the 5,680 bytes of `.data`,
       variables and RAM functions together, copied from `0x1004_1244` to
       `0x2000_0110`;
    2. fills `.bss` with zeros, from `__bss_start__` (`0x2000_1740`) to
       `__bss_end__` (`0x2000_29fc`), in `bss_fill_loop`;
    3. calls `runtime_init`, which sets up the clocks and the rest of the
       SDK;
    4. calls `main()`, and if it ever returns, calls `exit()`
       ([part 1](01-blink-and-serial.md#why-while-true)
       tells what happens then).

    This is why a global `int x = 5;` is already 5, and a global `int y;`
    already 0, on the first line of `main()`.

## 3. Find anything in the map

`arm-none-eabi-nm` lists every *symbol* of the program, which means every
function and every variable that has a fixed address, and with `-S` it also
tells you their size. That makes a long list (a function the compiler
inlined, like `to_ms_since_boot()`, has no address of its own, so it isn't
in it), so, in order to look at only three of them (our `main()`, the `cyw43_state` variable of the wireless driver, and the
wireless chip's firmware), we filter it with `grep`:

```bash
arm-none-eabi-nm -S build/step_01/step_01.elf | grep -E ' (main|cyw43_state|w43439A0_7_95_49_00_combined)$'
```

```text
20001c7c 000008dc B cyw43_state
100001e0 000000ec T main
10009d48 00036fd8 r w43439A0_7_95_49_00_combined
```

The columns are the address, the size and the kind (`T` is code, `r` is
read-only data, and `B` is a variable in `.bss`). The size is in bytes,
written in hex, so `000000ec` is 236. So `main` is in flash at `0x1000_01e0`, and it takes
236 bytes. The wireless chip's firmware, the symbol
`w43439A0_7_95_49_00_combined`, takes 225,240 bytes of flash, while its driver
keeps 2,268 bytes of state in RAM.

If you prefer to stay in VS Code, search the `.map` for `.text.startup.main`
(++ctrl+f++), and the next line has the same address and size.

Now that we know how to look up a symbol, we can do the same for the variable
we print on every blink, `count`:

```bash
arm-none-eabi-nm build/step_01/step_01.elf | grep -w count
```

**You should see** nothing at all, and if you search the `.map` for the whole word
`count` (the **Match Whole Word** button in VS Code's search box), you will
not find it there either.

That is because `nm` and the map only list what has
a fixed address, which means globals and `static` variables, while `count` is a
local variable of `main()`, so it could still be on the stack. In order to
find out where it really is, we have to read `main()` the way the CPU does.

## When it doesn't work

| Symptom | Likely cause | Check |
|---|---|---|
| `arm-none-eabi-objdump: command not found` | The toolchain isn't on this terminal's `PATH` | Run the `export` line above. `ls ~/.pico-sdk/toolchain` should list `15_2_Rel1` |
| Sizes and addresses differ from this page | A `Debug` build, or another SDK or compiler | `grep CMAKE_BUILD_TYPE build/CMakeCache.txt` should say `Release`. If it says `Debug`, run `tools/build.sh step_01` again, which always switches to `Release` (VS Code's CMake extension may have chosen `Debug` before) |
| Only the `.elf`, `.dis` and `.map` sizes are off | They contain paths of your computer | Nothing to fix |
| No `.map` or `.dis` in `build/step_01/` | `pico_add_extra_outputs()` missing | It's the last line of `step_01/CMakeLists.txt` |

## Try this

1. Find `stdio_init_all` with `nm`, and say from its address whether it runs
   from flash or from RAM.
2. Do the same for `__aeabi_uldivmod` (with `grep -w __aeabi_uldivmod`), a
   function of the compiler's own library that `main()` reaches through a
   small stub. Its address may surprise you, and
   [intermezzo 2](intermezzo-2-reading-the-assembly.md#why-does-main-call-a-veneer)
   explains it.

## Recap

- Our code runs on a Cortex-M33, which reads flash through a 16 KB cache.
- Code and constants stay in flash, while variables, the stack and a few
  library functions go to RAM.
- `nm` and the `.map` find any function or global that has a fixed address.

And yet `count`, the variable we print on every blink, is in neither, so the
next intermezzo looks for it in the assembly.

## Official references

- [RP2350 datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf), by Raspberry Pi: the chapters *Address map*, *SRAM*,
  *External flash and PSRAM (XIP)*, *Cortex-M33 processor* and *Bootrom* cover
  this page. *Hazard3 processor* and *Arm/RISC-V architecture switching* cover
  the RISC-V cores, and [Hazard3](https://github.com/Wren6991/Hazard3) is the core's own repository.
- [Arm Cortex-M33 Technical Reference Manual](https://support.arm.com/documentation/100230/latest/): the core itself.
- [Arm Cortex-M33 Devices Generic User Guide](https://support.arm.com/documentation/100235/latest/): the registers and the
  instructions, in a readable form.
- [Pico SDK documentation](https://www.raspberrypi.com/documentation/pico-sdk/), and the
  [SDK source](https://github.com/raspberrypi/pico-sdk/tree/2.3.0), version 2.3.0.
- GNU binutils: [`objdump`](https://sourceware.org/binutils/docs/binutils/objdump.html), [`nm`](https://sourceware.org/binutils/docs/binutils/nm.html) and the
  [linker](https://sourceware.org/binutils/docs/ld/), which also explains the linker script.

## Full listing

The program whose build we opened:

```c title="step_01/main.c"
--8<-- "step_01/main.c"
```

---

**Next:** [Intermezzo 2 · Reading the assembly →](intermezzo-2-reading-the-assembly.md).
We read `main()` in the `.dis` as the CPU runs it, in order to find out where
`count` lives.
