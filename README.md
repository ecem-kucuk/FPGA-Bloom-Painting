# Bloom Painting | FPGA-Based Interactive Graphics System

An interactive Color-by-Number painting game designed using **VHDL and FPGA technology**, combining real-time VGA graphics, digital hardware architecture, and user interaction.


## Project Overview

Bloom Painting is a hardware-based interactive graphics application developed as an Electrical and Electronics Engineering course project at Boğaziçi University.

The system displays a pixel-art flower divided into six color-coded regions on a VGA monitor. Users navigate through the image using FPGA push buttons, select colors through switches, and progressively reveal the flower by matching each region with its corresponding color.

The project demonstrates how real-time interactive applications can be implemented through modular digital hardware design.

## Key Features

- Real-time 640 × 480 VGA graphics
- 48 × 47 pixel-art image mapping
- Six independently paintable color regions
- Hardware-based cursor movement
- Cursor boundary protection
- Clock-based movement speed control
- Rising-edge detection for painting inputs
- Automatic color validation
- Register-based game state management
- Automatic game completion detection
- Modular VHDL architecture

## System Architecture

The original system consists of six interconnected hardware modules:

| Module | Function |
|---|---|
| Top-Level Integration | Coordinates the hardware components |
| Clock Enable Generator | Generates the 25 MHz pixel clock enable |
| VGA Synchronization | Generates horizontal and vertical synchronization signals |
| Cursor Controller | Manages user input and cursor coordinates |
| Flower Region Mapper | Maps pixel coordinates to color-coded regions |
| Paint Logic | Validates painting operations and tracks game progress |

<img width="1210" height="622" alt="project-architecture" src="https://github.com/user-attachments/assets/0e188776-1329-4a4a-b3b5-f63f0db915fe" />


## Hardware Implementation

### Cursor Controller

Controls cursor movement through directional push buttons using position registers, a movement counter, boundary checking, and rising-edge detection for the painting button.

### Flower Region Mapping

Implements coordinate-based combinational logic that associates each pixel with one of six predefined color regions.

### Paint Logic

Uses a six-bit register to store the completion status of the flower regions. Painting operations are accepted only when the selected color matches the corresponding region.

The game completion signal becomes active when all six regions have been successfully painted.

## Color Mapping

| Region | Color |
|---|---|
| 1 | Dark Pink |
| 2 | Light Pink |
| 3 | Orange |
| 4 | Yellow |
| 5 | Green |
| 6 | Dark Red |

## Technologies & Engineering Concepts

- VHDL
- FPGA Prototyping
- Xilinx ISE Design Suite
- RTL Design
- Combinational and Sequential Logic
- VGA Signal Generation
- Digital Image Mapping
- Clock Enable Generation
- Register-Based State Management
- Real-Time Hardware Control

## Repository Contents

| File | Description |
|---|---|
| `src/cursor_controller.vhd` | Cursor movement and input processing |
| `src/flower_region.vhd` | Pixel-to-region mapping |
| `src/paint_logic.vhd` | Color validation and game state logic |

## Project Results

According to the original project report, the implemented system successfully demonstrated VGA image generation, controlled cursor movement, color matching, and automatic game completion detection.

The project provided practical experience in integrating multiple digital hardware modules into a real-time interactive system.

## Future Improvements

- ROM-based image storage
- Improved image scaling and aspect ratio
- Additional images and color palettes
- Multiple difficulty levels
- Score and timer integration
- Automated VHDL testbenches
- Hardware resource optimization

## Repository Status

This repository contains the recovered core VHDL modules from the original academic project. The complete top-level integration, VGA synchronization, clock generation, and board constraint files are not currently included.

The archived source files have not been independently recompiled as a complete system.

## Project Information

**University:** Boğaziçi University

**Department:** Electrical and Electronics Engineering

**Project Date:** June 2026

**Developed by:** Ecem Küçük & Elif Ravza Menki

---

*Exploring the intersection of digital hardware design, real-time graphics, and interactive computing.*
