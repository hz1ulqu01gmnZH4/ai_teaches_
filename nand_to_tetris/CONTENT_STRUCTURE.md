# Content Structure & Curriculum
## Complete Chapter-by-Chapter Breakdown

---

## 📖 Overall Learning Journey

**From NAND to Tetris: Building a Computer from Scratch**

The curriculum follows a bottom-up approach, where each chapter builds upon the previous:
1. Boolean logic gates
2. Arithmetic circuits
3. Memory and sequential logic
4. Machine language
5. Computer architecture
6. Assembler
7. Virtual machine (stack-based)
8. Virtual machine (program flow & functions)
9. High-level language (Jack)
10. Compiler (syntax analysis)
11. Compiler (code generation)
12. Operating system

---

## 🎯 Chapter Templates

Each chapter follows this structure:

### 1. **Introduction** (5-10 min)
- Motivating question: "Why do we need this?"
- Visual preview of what we'll build
- Connection to previous chapter

### 2. **Core Concepts** (20-30 min)
- 3-5 animated lessons
- Interactive demonstrations
- Truth tables, diagrams, visualizations

### 3. **Hands-On Challenges** (30-60 min)
- Progressive difficulty (5-10 challenges per chapter)
- Sandbox mode for experimentation
- Hints system, not direct answers

### 4. **Synthesis** (5-10 min)
- Summary animation
- Connection to next chapter
- "What we built" showcase

---

## 📚 Detailed Chapter Breakdown

---

## **Chapter 1: Boolean Logic**
**Theme**: Building all logic gates from just NAND

### Learning Objectives
- Understand Boolean algebra fundamentals
- Grasp NAND gate universality
- Build composite gates from primitives
- Work with multi-bit buses

### Lessons

#### 1.1 The NAND Gate (10 min)
**Animation Sequence:**
1. Fade in: "Every computer is built from one gate..."
2. Reveal NAND symbol with smooth animation
3. Truth table materializes row by row
4. Highlight key property: "Only false when both true"
5. Show physical transistor implementation (optional deep dive)
6. Interactive: Click inputs to see output change

**Key Concepts:**
- Truth tables
- Binary logic (0 = false, 1 = true)
- NAND as universal gate

**Interactive Element:**
- NAND simulator: drag sliders for inputs, see output light up

#### 1.2 Building NOT from NAND (8 min)
**Animation Sequence:**
1. Challenge: "Can we invert a signal using only NAND?"
2. Show thought process: connect both inputs together
3. Animate truth table derivation
4. Morph NAND into NOT abstraction
5. HDL code appears with syntax highlighting

**Interactive Element:**
- Connect-the-wires puzzle: wire up NAND to create NOT

#### 1.3 Building AND & OR (12 min)
**Animation Sequence:**
1. AND: NAND + NOT composition
2. Animate signal flow: input → NAND → NOT → output
3. Truth table verification
4. OR: De Morgan's law visualization
   - NOT(a) NAND NOT(b) = a OR b
5. Show multiple implementation paths

**Interactive Element:**
- Gate builder: construct AND and OR from available gates

#### 1.4 XOR and Boolean Arithmetic (10 min)
**Animation Sequence:**
1. XOR truth table: "True when inputs differ"
2. Sum-of-products form
3. Build from AND, OR, NOT
4. Optimize gate count
5. Preview: "XOR is the heart of addition..."

#### 1.5 Multiplexers (15 min)
**Animation Sequence:**
1. Real-world analogy: railroad switch
2. 2-way MUX: select between two inputs
3. Truth table with selector bit highlighted
4. Implementation from basic gates
5. 4-way, 8-way MUX (show scaling pattern)
6. DMUXes: reverse operation

**Interactive Element:**
- MUX control panel: switch between data sources

#### 1.6 Multi-Bit Logic (8 min)
**Animation Sequence:**
1. Single bit → 16-bit bus transition
2. Array of gates operating in parallel
3. Visual: 16 NOT gates become "Not16"
4. Bus notation and HDL syntax

### Challenges

| # | Name | Difficulty | Description |
|---|------|------------|-------------|
| 1 | Not | ⭐ | Build NOT from NAND |
| 2 | And | ⭐ | Build AND from NAND & NOT |
| 3 | Or | ⭐⭐ | Build OR from basic gates |
| 4 | Xor | ⭐⭐ | Build XOR from AND, OR, NOT |
| 5 | Mux | ⭐⭐⭐ | Build 2-way multiplexer |
| 6 | DMux | ⭐⭐⭐ | Build demultiplexer |
| 7 | Not16 | ⭐ | 16-bit NOT |
| 8 | And16 | ⭐ | 16-bit AND |
| 9 | Mux16 | ⭐⭐ | 16-bit multiplexer |
| 10 | Mux4Way16 | ⭐⭐⭐ | 4-way 16-bit MUX |

### Key Animations
- **NAND Universality**: Morph NAND into all other gates
- **Gate Composition**: Zoom in/out of hierarchical design
- **Signal Flow**: Particles flowing through wires

---

## **Chapter 2: Boolean Arithmetic**
**Theme**: Building an ALU (Arithmetic Logic Unit)

### Learning Objectives
- Understand binary addition
- Build adder circuits
- Create arithmetic logic unit
- Handle overflow and negative numbers

### Lessons

#### 2.1 Binary Addition (10 min)
**Animation Sequence:**
1. Decimal addition review (carry mechanism)
2. Binary addition: same concept, simpler!
3. Column-by-column animation
4. Carry propagation visualization
5. 4-bit example with all carries shown

#### 2.2 Half Adder (8 min)
**Animation Sequence:**
1. Truth table: sum and carry outputs
2. Sum = XOR, Carry = AND
3. Circuit diagram appears
4. Test with all input combinations

**Interactive Element:**
- Half adder simulator with binary display

#### 2.3 Full Adder (12 min)
**Animation Sequence:**
1. Problem: need to handle carry-in
2. Truth table (3 inputs, 2 outputs)
3. Two half adders + OR gate construction
4. Signal flow animation
5. Chain full adders for multi-bit

#### 2.4 16-Bit Adder (10 min)
**Animation Sequence:**
1. Ripple-carry adder concept
2. Chain 16 full adders
3. Animate carry propagation (ripple effect)
4. Discuss speed limitation (future: look-ahead)
5. Example: 23 + 19 = 42 in binary

#### 2.5 Incrementer (5 min)
**Animation Sequence:**
1. Special case: add 1
2. Simplified adder circuit
3. Use case: program counter

#### 2.6 The ALU (20 min)
**Animation Sequence:**
1. ALU as computational heart
2. 6 control bits determine operation
3. Functions: add, subtract, AND, OR, zero, negate
4. Control logic breakdown
5. Flag outputs: zero flag, negative flag
6. Complete schematic reveal

**Interactive Element:**
- ALU control panel: adjust control bits, see operations

### Challenges

| # | Name | Difficulty | Description |
|---|------|------------|-------------|
| 1 | HalfAdder | ⭐⭐ | Sum and carry from XOR & AND |
| 2 | FullAdder | ⭐⭐⭐ | Three-input adder |
| 3 | Add16 | ⭐⭐ | 16-bit ripple-carry adder |
| 4 | Inc16 | ⭐ | 16-bit incrementer |
| 5 | ALU | ⭐⭐⭐⭐ | Full arithmetic logic unit |

### Key Animations
- **Ripple Carry**: Cascading carry bits with timing
- **ALU Operations**: Morph between different operations
- **Binary Arithmetic**: Interactive addition/subtraction

---

## **Chapter 3: Sequential Logic**
**Theme**: Memory and time-based circuits

### Learning Objectives
- Understand clock-based synchronization
- Build flip-flops and registers
- Create RAM units
- Implement program counter

### Lessons

#### 3.1 The Concept of Time (12 min)
**Animation Sequence:**
1. Combinational vs sequential logic
2. Feedback problem: oscillation
3. Solution: clock signal
4. Clock cycle visualization (rising/falling edge)
5. Data stability windows

#### 3.2 D Flip-Flop (10 min)
**Animation Sequence:**
1. The fundamental memory element
2. Clock-triggered storage
3. Truth table with time dimension
4. Internal structure (RS latch → DFF)
5. Symbol abstraction

**Interactive Element:**
- DFF simulator: set input, toggle clock, observe output

#### 3.3 1-Bit Register (8 min)
**Animation Sequence:**
1. DFF + load control
2. MUX for conditional write
3. Hold vs update modes
4. Timing diagram

#### 3.4 16-Bit Register (5 min)
**Animation Sequence:**
1. 16 DFFs in parallel
2. Shared load and clock lines
3. Bus notation

#### 3.5 Program Counter (12 min)
**Animation Sequence:**
1. Special register: auto-increment
2. Three modes: inc, load, reset
3. Control logic
4. Use case in CPU

#### 3.6 RAM (18 min)
**Animation Sequence:**
1. Array of registers
2. Address decoder (DMUX)
3. Output selector (MUX)
4. RAM8: 8 registers, 3-bit address
5. Hierarchical scaling:
   - RAM8 → RAM64 (8x8)
   - RAM64 → RAM512 (8x64)
   - RAM512 → RAM4K (8x512)
6. Address bit slicing visualization

**Interactive Element:**
- Memory inspector: write/read from RAM addresses

### Challenges

| # | Name | Difficulty | Description |
|---|------|------------|-------------|
| 1 | Bit | ⭐⭐ | 1-bit register with load |
| 2 | Register | ⭐ | 16-bit register |
| 3 | RAM8 | ⭐⭐⭐ | 8-register RAM |
| 4 | RAM64 | ⭐⭐⭐ | 64-register RAM |
| 5 | RAM512 | ⭐⭐ | 512-register RAM |
| 6 | RAM4K | ⭐⭐ | 4K RAM |
| 7 | RAM16K | ⭐⭐ | 16K RAM (full system) |
| 8 | PC | ⭐⭐⭐ | Program counter |

### Key Animations
- **Clock Cycles**: Rhythmic pulse with state changes
- **Memory Hierarchy**: Zoom out from single bit to 16K RAM
- **Address Decoding**: Signal routing through DMUX tree

---

## **Chapter 4: Machine Language**
**Theme**: Programming in binary

### Learning Objectives
- Understand machine-level instructions
- Learn Hack assembly language
- Master addressing modes
- Write simple programs

### Lessons

#### 4.1 Machine Language Basics (10 min)
**Animation Sequence:**
1. Von Neumann architecture overview
2. Instruction fetch-decode-execute cycle
3. Binary instruction format
4. Assembly as human-readable encoding

#### 4.2 Hack Computer Architecture (12 min)
**Animation Sequence:**
1. CPU, memory, I/O architecture
2. Registers: A, D, PC
3. Memory map: RAM, screen, keyboard
4. Instruction pointer visualization

#### 4.3 A-Instructions (8 min)
**Animation Sequence:**
1. Format: @value (loads constant)
2. Binary encoding: 0vvvvvvvvvvvvvvv
3. Sets A register
4. Example: @21 loads 21 into A

**Interactive Element:**
- Instruction encoder: type @123, see binary

#### 4.4 C-Instructions (15 min)
**Animation Sequence:**
1. Computation instruction format
2. dest = comp ; jump
3. ALU control bits
4. Destination bits (A, D, M)
5. Jump conditions
6. Example breakdown: D=D+A

#### 4.5 Addressing Modes (10 min)
**Animation Sequence:**
1. Direct: @17 (address 17)
2. Immediate: A=17 (value 17)
3. Indirect: M (memory[A])
4. Pointer visualization

#### 4.6 Writing Programs (20 min)
**Animation Sequence:**
1. Example: sum 1 to 10
2. Loop structure
3. Conditional jumps
4. Step-by-step execution
5. Register/memory state changes

**Interactive Element:**
- Assembly IDE with step debugger

### Challenges

| # | Name | Difficulty | Description |
|---|------|------------|-------------|
| 1 | Add | ⭐ | Add two numbers (2+3) |
| 2 | Max | ⭐⭐ | Find maximum of two numbers |
| 3 | Sum | ⭐⭐⭐ | Sum integers 1 to n |
| 4 | Mult | ⭐⭐⭐ | Multiply without * operator |
| 5 | Fill | ⭐⭐⭐⭐ | Fill screen based on keyboard |

### Key Animations
- **Fetch-Decode-Execute**: CPU cycle visualization
- **Jump Logic**: Control flow branches
- **Memory Access**: Pointer dereferencing

---

## **Chapter 5: Computer Architecture**
**Theme**: Building the CPU

### Learning Objectives
- Design CPU datapath
- Implement instruction decoding
- Integrate CPU with memory
- Complete Hack computer

### Lessons

#### 5.1 CPU Design Overview (10 min)
#### 5.2 Instruction Decoding (12 min)
#### 5.3 ALU Integration (10 min)
#### 5.4 Control Logic (15 min)
#### 5.5 Memory Interface (10 min)
#### 5.6 Complete Computer (18 min)

**Major Interactive Element:**
- CPU visualizer: watch datapath during program execution

### Challenges

| # | Name | Difficulty | Description |
|---|------|------------|-------------|
| 1 | CPU | ⭐⭐⭐⭐⭐ | Implement Hack CPU |
| 2 | Memory | ⭐⭐⭐ | Integrate RAM, screen, keyboard |
| 3 | Computer | ⭐⭐⭐ | Connect CPU and memory |

---

## **Chapter 6: Assembler**
**Theme**: From assembly to machine code

### Learning Objectives
- Parse assembly language
- Build symbol table
- Generate binary code
- Handle labels and variables

### Lessons

#### 6.1 Assembler Architecture (10 min)
#### 6.2 Lexical Analysis (8 min)
#### 6.3 Symbol Tables (12 min)
#### 6.4 Code Generation (15 min)

**Interactive Element:**
- Live assembler: type assembly, see binary output

### Challenges

| # | Name | Difficulty | Description |
|---|------|------------|-------------|
| 1 | Assembler | ⭐⭐⭐⭐ | Full two-pass assembler |

---

## **Chapters 7-8: Virtual Machine**
**Theme**: Stack-based computation

### Learning Objectives
- Understand stack machines
- Implement VM translator
- Handle function calls
- Manage memory segments

### Major Challenges
- Stack arithmetic operations
- Memory segment access
- Function call mechanism
- Full VM translator

---

## **Chapters 9-10: High-Level Language**
**Theme**: Jack programming language

### Learning Objectives
- Object-oriented programming
- Language syntax and semantics
- Standard library usage
- Game development

### Major Project
- Build a game in Jack (Tetris!)

---

## **Chapters 11-12: Compiler & OS**
**Theme**: Complete software stack

### Learning Objectives
- Syntax analysis
- Code generation
- Memory management
- I/O operations

### Final Project
- Working Tetris game on custom computer

---

## 🎨 Pedagogical Patterns

### The "Building Up" Pattern
Start with the problem, show failed attempts, then reveal the solution:
1. "What if we try this?" (naive approach)
2. "Oh no, it doesn't work because..." (failure)
3. "But what if we modify it like this?" (solution)

### The "Zoom In/Out" Pattern
Move between abstraction levels:
- Zoom in: show internal implementation
- Zoom out: use as black box

### The "Interactive Discovery" Pattern
Don't tell, let users discover:
- Pose question
- Provide sandbox
- Give hints
- Reveal answer

### The "Real-World Connection" Pattern
Always connect to tangible concepts:
- MUX = railroad switch
- ALU = calculator
- RAM = filing cabinet

---

## 📊 Progress Tracking

### Per Chapter
- Lessons completed (%)
- Challenges solved
- Time spent
- Animations watched

### Overall
- Total progress (0-100%)
- Current chapter
- Achievements unlocked
- Custom circuits created

---

## 🏆 Achievement System

### Badges
- **Gate Builder**: Complete Chapter 1
- **Arithmetic Master**: Build working ALU
- **Memory Architect**: Create 16K RAM
- **Assembly Wizard**: Write 5 programs
- **CPU Designer**: Complete Chapter 5
- **Full Stack**: Complete all 12 chapters
- **Optimizer**: Minimize gate count
- **Creative**: Build custom chips
- **Speedrunner**: Complete chapter in under 1 hour

---

This content structure provides a comprehensive roadmap for the entire learning journey. Each chapter is designed to be engaging, interactive, and builds naturally on previous knowledge.
