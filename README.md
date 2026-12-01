
https://github.com/user-attachments/assets/4040c654-9f93-48e0-a2e3-c1ebd869b024

# Multifunction FPGA Digital Watch

A digital watch in SystemVerilog with a clock, stopwatch, countdown timer, alarm, and world time, inspired by Casio digital watches.

## Why I Redesigned It

I built the first version as my final project for CSE 2600. As I added modes, similar timekeeping logic accumulated across the design, making changes harder to test. Over the summer, I implemented a RISC-V processor from a datapath diagram provided in class, which gave me a clearer way to organize the watch.

## Design

The redesign uses a processor-style datapath that separates input handling, control, time storage, arithmetic, and display.

- **Shared ALU:** The clock, stopwatch, countdown timer, and alarm each have their own register bank and share one ALU.
- **FSM sequencing:** A finite-state machine selects the ALU inputs and operation, then uses write enables to update the intended register bank.
- **Independent display:** Display selection is separate from timekeeping, so the countdown can keep running while the watch shows the main clock.
- **World time:** The display adds a time-zone offset to the stored hour, wraps it at 24, and reuses the clock's minutes and seconds.
- **Button input:** Rising-edge detection turns button signals into single-cycle events for mode switching and editing.

## Testing

- `ALU_tb.sv` checks ALU behavior against a reference model.
- `top_tb.sv` is a self-checking testbench for the integrated design, including background countdown operation. It drives the button signals and one-second tick directly.

## What I Learned

The redesign taught me to think about how data moves, how state changes, and how people actually use the finished device.

## Credits

**Course starter code.** This project uses FPGA startup code provided by my CSE 2600 instructor. I designed the watch’s shared-ALU datapath and control logic and integrated the timekeeping and display modules at the top level.

**AI assistance.** I used AI to help debug the SystemVerilog testbench. I checked the suggested fixes against the expected behavior of the design.
