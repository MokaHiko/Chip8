# Chip8

A CHIP-8 emulator in C++ with SDL2 for display and input. It follows Austin Morlan's [CHIP-8 emulator post](https://austinmorlan.com/posts/chip8_emulator/).

<img src="Chip8.png" alt="Opcode test ROM passing">

The screenshot is an opcode test ROM with every check passing.

## Features

- All CHIP-8 opcodes, decoded through function pointer tables
- 16 registers, stack, delay and sound timers
- 64 x 32 monochrome display drawn with SDL2
- Keypad mapped to the keyboard

## Usage

```sh
Chip8 <Scale> <Delay> <Program.ch8>
```

`Scale` multiplies the 64 x 32 display, and `Delay` is the cycle delay in milliseconds.

## Building

Open `Chip8.sln` in Visual Studio and build. SDL2 is included under `src/Libraries`.
