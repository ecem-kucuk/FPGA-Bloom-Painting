# FPGA Color-by-Number Bloom Painting

An interactive VGA painting game developed as a digital design project at Boğaziçi University (June 2026). Players select colors using FPGA switches, move a cursor using directional push buttons, and paint six numbered regions of a pixel-art flower.

## Features
- Modular VHDL hardware design
- 48 × 47 logical image grid; 640 × 480 VGA display (reported system design)
- Six selectable colors and region-based paint validation
- Cursor movement delay, boundary checking and paint-button edge detection
- Six-bit completion register and game completion signal

## Architecture
| Module | Purpose | Availability |
|---|---|---|
| `cursor_controller.vhd` | Cursor movement and paint pulse | Included |
| `flower_region.vhd` | Pixel coordinate to region mapping | Included |
| `paint_logic.vhd` | Color validation and completion tracking | Included |
| `top_flower_paint.vhd` | System integration and rendering | Not in recovered files |
| `vga_sync.vhd` | VGA synchronization and coordinates | Not in recovered files |
| `clk_enable_25Mhz.vhd` | Pixel clock enable | Not in recovered files |

## Controls
Three switches select a color; four directional buttons move the cursor; the paint button applies the selected color if it matches the region. Region 0 is not paintable. Completing all six regions asserts `game_done`.

## Project status
The original project report describes successful hardware operation using Xilinx ISE. This repository is a partial source archive recovered from Word documents. The top-level, VGA timing, clock-enable and board constraints files are not included. The recovered sources have not been compiled or tested again, and the full design cannot be rebuilt from this archive alone.

## Known limitation
The original report notes horizontal stretching of the flower on the VGA monitor.

## Authors
Ecem Küçük and Elif Ravza Menki — Boğaziçi University.
