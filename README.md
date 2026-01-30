# Interrupt-Priority-Systems-Logisim

> A complete interrupt handling system implementation in Logisim — from detection to ISR address generation.

## 📋 Overview

This project implements a **complete interrupt handling system** in Logisim, covering the full pipeline from interrupt detection to interrupt service routine (ISR) address generation. It was developed as part of the Computer Architecture 2 (ARCHI2) practical coursework at ESI (École Nationale Supérieure d'Informatique).

## 🏗️ System Architecture

The system is divided into three main parts that work together:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              MAIN CIRCUIT                                    │
│                                                                              │
│   ┌──────────────┐      ┌──────────────┐      ┌──────────────────────────┐  │
│   │   PART A     │      │   PART B     │      │        PART C            │  │
│   │              │      │              │      │                          │  │
│   │  Interrupt   │─────▶│  Daisy-Chain │─────▶│  Sequencer + ROM         │  │
│   │  Detection   │ Level│   System     │ Cause│                          │  │
│   │  + Priority  │  #   │              │  #   │  ┌─────────────────────┐ │  │
│   │   Encoder    │      │  (per level) │      │  │ Phase Distributor  │ │  │
│   │              │      │              │      │  └─────────────────────┘ │  │
│   │  4 Levels    │      │ Find cause   │      │           ▼              │  │
│   │  of priority │      │ within level │      │  ┌─────────────────────┐ │  │
│   └──────────────┘      └──────────────┘      │  │       ROM           │ │  │
│                                               │  │ (ISR Addresses)     │ │  │
│                                               │  └─────────────────────┘ │  │
│                                               │           ▼              │  │
│                                               │    ISR Address Output    │  │
│                                               └──────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 🎯 Components

### Part A — Interrupt Detection & Priority Encoder

**Purpose:** Detect incoming interrupts and determine which priority level should be serviced first.

| Feature               | Description                                            |
| --------------------- | ------------------------------------------------------ |
| **4 Priority Levels** | Accepts interrupts from 4 different priority levels    |
| **Priority Encoder**  | Outputs the highest priority level number              |
| **Level Detection**   | Identifies which level has an active interrupt request |

### Part B — Daisy-Chain System

**Purpose:** Within the selected priority level, determine which specific cause triggered the interrupt.

| Feature                  | Description                                                         |
| ------------------------ | ------------------------------------------------------------------- |
| **Daisy-Chain Cells**    | Modular cells connected in chain topology                           |
| **Cause Identification** | Outputs which device/cause within the level triggered the interrupt |
| **Priority Ordering**    | Position in chain determines priority among causes                  |
| **ACK Propagation**      | Acknowledge signal flows through the chain                          |

### Part C — Sequencer & Address Generation

**Purpose:** Take the level number and cause number to generate the ISR memory address.

| Feature               | Description                                                     |
| --------------------- | --------------------------------------------------------------- |
| **Sequencer**         | Coordinates the address lookup process                          |
| **Phase Distributor** | Ensures proper timing and sequence of operations                |
| **ROM Lookup**        | Stores interrupt causes mapped to their ISR addresses           |
| **Address Output**    | Provides the memory address of the interrupt handler to execute |

## 🔄 How It Works

1. **Interrupt Detection (Part A)**

   - Multiple interrupts arrive at different priority levels
   - Priority encoder determines the highest priority active level
   - Outputs the level number (0-3)

2. **Cause Identification (Part B)**

   - Daisy-chain system examines the selected priority level
   - Identifies which specific cause within that level triggered the interrupt
   - Outputs the cause number

3. **Address Generation (Part C)**
   - Sequencer receives: `Level Number` + `Cause Number`
   - Phase distributor ensures proper timing
   - ROM lookup maps (level, cause) → ISR address
   - System outputs the memory address of the interrupt service routine

## 🚀 Getting Started

### Prerequisites

- [Logisim](http://www.cburch.com/logisim/) or [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution)

### Usage

1. Clone this repository:
   ```bash
   git clone https://github.com/AbdouPrognoz/Interrupt-Priority-Systems-Logisim.git
   ```
2. Open `Benalia_Abderrahmane_G9.circ` in Logisim
3. Navigate between circuits using the left panel:
   - `main` — Complete integrated system
   - `PartA` — Interrupt detection & priority encoder
   - `PartB` / `PartB2` — Daisy-chain implementations
   - `PartC` — Sequencer with ROM
   - Individual components (Daisy-cell, Phase-distributor, etc.)
4. Use the **Poke Tool** to toggle inputs and observe outputs
5. Enable the **clock signal** to see sequential circuits in action

## 📁 Project Structure

```
├── Benalia_Abderrahmane_G9.circ    # Main Logisim project file
│   ├── main                         # Complete integrated system
│   ├── PartA                        # Interrupt detection + priority encoder
│   ├── PartB / PartB2               # Daisy-chain system
│   ├── PartC                        # Sequencer + ROM address generation
│   ├── Daisy-chain                  # Daisy-chain controller
│   ├── Daisy-cell                   # Individual daisy-chain cell
│   ├── Highest-priority             # Priority encoder logic
│   ├── Phase-distributor            # Timing phase generator
│   ├── Rom                          # ISR address lookup table
│   └── Timing-diagram               # Signal timing visualization
└── README.md                        # This file
```

## 🧪 Testing

### Test Part A (Priority Detection)

1. Navigate to `PartA` circuit
2. Apply interrupts at different priority levels
3. Verify the output shows the highest priority level number

### Test Part B (Daisy-Chain)

1. Navigate to `Daisy-chain` circuit
2. Trigger multiple causes within a level
3. Observe `which-cause` output and ACK propagation

### Test Part C (Sequencer)

1. Navigate to `PartC` circuit
2. Input level and cause numbers
3. Enable clock and observe phase distributor sequence
4. Verify correct ISR address from ROM

### Test Complete System

1. Navigate to `main` circuit
2. Apply various interrupt combinations
3. Observe the full pipeline: detection → cause identification → address generation

## 📚 Concepts Covered

- **Interrupt Handling** — Detection, prioritization, and servicing
- **Priority Encoding** — Multi-level priority schemes
- **Daisy-Chain Topology** — Hardware priority arbitration
- **Sequencer Design** — Multi-phase control logic
- **ROM-based Lookup** — ISR address mapping
- **Phase Distribution** — Timing and synchronization
- **D Flip-Flops** — Sequential logic and state machines
- **Controlled Buffers** — Tri-state logic for bus access

## 👤 Author

**Benalia Abderrahmane** - Group 9  
ESI (École Nationale Supérieure d'Informatique) - 2CP  
Computer Architecture 2 (ARCHI2) - S3

## 📄 License

This project is for educational purposes as part of university coursework.

## 🙏 Acknowledgments

- ESI ARCHI2 Teaching Staff
- Logisim Development Team
