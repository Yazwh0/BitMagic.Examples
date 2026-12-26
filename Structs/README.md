# Structs

Four balls bouncing round the text screen. Each ball is a struct, they're kept in an array of structs with their starting values, and a pointer walks the array each frame to move and draw them.

![Four balls on the text screen](structs.png)

## How to run it

Open the folder in VSCode and press `F5`. The project has `autobootRun` set, so the balls start moving as soon as the emulator starts.

Pause it and look at the Variables view: `balls` expands to each ball, and each ball to its fields, so you can see where they all are and which way they're going. `current` shows the ball it points at, and you can change any field and carry on.

## The struct

A ball is where it is, which way it's going, and how it looks:

```bmasm
.struct Ball
    .padvar byte  x
    .padvar byte  y
    .padvar sbyte dx
    .padvar sbyte dy
    .padvar byte  char          ; screen code
    .padvar byte  colour        ; background in the top nibble, foreground in the bottom
.endstruct
```

Defining it writes nothing. It gives each field's offset as a constant, `Ball:x` is 0, `Ball:dy` is 3, and `Ball:structsize` is 6.

## The balls

The four balls are an array of structs, with their starting values in brackets, one group a ball:

```bmasm
    .var Ball[4] balls = (10, 5, 1, 1, $51, $61), (40, 20, -1, 1, $51, $67), (70, 40, 1, -1, $51, $65), (25, 50, -1, -1, $51, $62)
```

## Walking the array

`current` is a pointer to a ball, in zero page so it can be used with `(zp),y`:

```bmasm
.segment ZP $22
    .padvar Ball ptr current
.endsegment
```

Each field is read with its offset in `y`, and moving on to the next ball is adding `Ball:structsize`:

```bmasm
    ldy #Ball:char
    lda (current),y

    clc
    lda current
    adc #Ball:structsize
    sta current
    lda current + 1
    adc #0
    sta current + 1
```

## Drawing

`draw` writes straight to the text screen in VRAM, using the machine's struct over VERA's registers, so `VERA:ADDRx_L` is the same register as `ADDRx_L`:

```bmasm
    ldy #Ball:x
    lda (current),y
    asl
    sta VERA:ADDRx_L
```

See [Structs](https://bitmagic.org/compiler/directives#structs) for everything structs can do.
