# Native 65816

Six balls falling and bouncing off the bottom of the screen, on a 65816 in native mode. Everything about a ball is a 16 bit value, so moving one is a `lda` and an `adc`, with no low and high bytes to look after.

![Six balls bouncing round the screen](native65816.png)

## How to run it

Open the folder in VSCode and press `F5`. The project has `autobootRun` set, so the balls start moving as soon as the emulator starts.

You should see six coloured balls bouncing, each to its own height. On an X16 with a 65C02 it prints `THIS NEEDS A 65816, AND YOU HAVE A 65C02` and goes back to BASIC.

Put a breakpoint in `move` and look at the CPU in the Variables view: `A`, `X` and `Y` are 16 bit, and `D` is the address of the ball being moved.

## Choosing the CPU

It's one line in `project.json`, and the compiler, the emulator and the debugger all follow it:

```json
"machine": "CommanderX16",
"cpu": "WDC65c816",
```

## Going native

A 65816 starts out acting like a 65C02. `xce` swaps the carry with the flag that says so:

```bmasm
    clc
    xce
    bcs is_65816
```

The flag starts set, so on a 65816 the carry comes back set. A 65C02 does nothing for that opcode and the carry stays clear, so these three lines also find out which one you have.

## Register sizes

`rep #$30` makes `A`, `X` and `Y` 16 bit, and the compiler follows it, so `lda #0` after it is three bytes and not two. A `.proc` says which sizes it expects:

```bmasm
.proc move a16 i16
```

The compiler gives a warning if it's called with any other size. The kernal needs 8 bit registers, so the title is printed before the `rep`.

## Moving the direct page

The 65816's direct page is the zero page, but it can start anywhere in the first 64K. `move` starts it at each ball in turn, so a field's offset is all that's needed to get at it:

```bmasm
    tcd                         ; the direct page starts at this ball, so Ball:x is its x

    clc
    lda Ball:x
    adc Ball:dx
```

Compare that to the [Structs](../Structs/README.md) example, which does the same on a 65C02 with a pointer and `y`. The kernal needs the direct page to be back at 0 before you call it, so `move` puts it back when it's done.

## Writing to VERA

A 16 bit `sta VERA:DATA0` writes to `DATA0` and then to the address after it, which is `DATA1`. `set_vram` points `DATA1` one byte after `DATA0` and has both go up in twos, so each store writes the next two bytes of VRAM, and a whole sprite is four stores.
