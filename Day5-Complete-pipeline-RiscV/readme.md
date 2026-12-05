# Day 5 – Pipelined RISC-V Processor: Hazards, ALU and Load/Store

## Index

1. [Introduction to Waterfall and Hazards](#1-introduction-to-waterfall-and-hazards)
2. [Arithmetic Logic Unit (ALU)](#2-arithmetic-logic-unit-alu)
3. [Load and Store Operations](#3-load-and-store-operations)
4. [Labs – RISC-V Implementation](#4-labs--risc-v-implementation)
5. [Learning Outcomes](#5-learning-outcomes)

---

# 1. Introduction to Waterfall and Hazards

## 1.1 Introduction to Waterfall Logic

In a pipelined RISC-V processor, instructions are executed across multiple stages. Instead of waiting for one instruction to complete before starting another, different instructions occupy different stages simultaneously.

The waterfall diagram represents the flow of instructions through the processor pipeline.

It helps us understand:

* How instructions move through different pipeline stages.
* How multiple instructions execute concurrently.
* How data is transferred between stages.
* How pipeline timing affects instruction execution.

## 1.2 Introduction to Pipeline Hazards

A pipeline hazard occurs when an instruction cannot execute in its intended pipeline stage because of a dependency or a change in the normal execution flow.

The important hazards studied in this workshop are:

### A. Read After Write (RAW) Hazard

A Read After Write hazard occurs when an instruction tries to read a register before a previous instruction has completed writing its result into that register.

Example:

```assembly
add x5, x1, x2
add x6, x5, x3
```

Here:

* The first instruction calculates the result and stores it in x5.
* The second instruction requires x5 as its source operand.
* If the updated value is not yet available, the second instruction may read an incorrect or outdated value.

### B. Register File Bypass

Register File Bypass is used to overcome data dependencies between instructions.

Instead of waiting for the result to be written into the register file and then reading it again, the result can be directly forwarded to the required source operand.

For example, when the destination register of a previous instruction matches the source register of the current instruction, the updated result is selected through bypass logic.

This reduces unnecessary pipeline stalls and helps maintain correct instruction execution.

### C. Control Flow Hazard

A control flow hazard occurs when the processor encounters a branch or jump instruction that changes the normal sequence of instruction execution.

For example, when a branch is taken, the processor must update the program counter with the branch target address.

```text
Branch Target PC = PC + Immediate
```

Instructions fetched along the sequential path may no longer be valid after the branch is taken.

To handle this, the processor uses control logic to redirect the PC and manage invalid pipeline cycles.

### D. Cycle Valid Signal and Invalid Cycles

A valid signal indicates whether the instruction currently present in a pipeline stage should be executed.

* Valid cycle: The instruction is meaningful and should be processed.
* Invalid cycle: The pipeline stage does not contain an instruction that should be executed.

Invalid cycles are useful when handling branch redirection, jumps and other pipeline-control situations.

### E. After-Write Hazard

The workshop also explores after-write hazards and the importance of correctly managing register-file access and instruction dependencies.

Proper bypass and pipeline control logic help ensure that the processor uses the correct register values.

## 1.3 Branch and Jump Handling

Branch and jump instructions modify the normal program flow.

The processor must calculate the correct target address and select the appropriate next PC.

The workshop extends control-flow handling to support:

* Conditional branch instructions.
* JAL (Jump and Link).
* JALR (Jump and Link Register).
* PC redirection.
* Invalid or shadow cycles after control-flow changes.

For JAL:

```text
Target PC = PC + Immediate
```

For JALR:

```text
Target PC = RS1 + Immediate
```

These operations require appropriate PC selection and pipeline control to avoid executing instructions from an incorrect path.

---

# 2. Arithmetic Logic Unit (ALU)

## 2.1 Introduction to ALU

The Arithmetic Logic Unit is one of the main components of a RISC-V processor.

It performs arithmetic, logical, shift and comparison operations based on the decoded instruction.

The ALU receives operands from the register file or immediate values and generates the required result.

## 2.2 Instruction Decoding

Before executing an instruction, the processor identifies its operation using different instruction fields.

The important fields are:

| Field  | Description                               |
| ------ | ----------------------------------------- |
| Opcode | Identifies the instruction category       |
| funct3 | Helps identify the specific operation     |
| funct7 | Further differentiates certain operations |
| rs1    | First source register                     |
| rs2    | Second source register                    |
| rd     | Destination register                      |

The decoded information determines which ALU operation must be performed.

## 2.3 ALU Operations

The ALU supports different operations, including:

| Operation | Description                |
| --------- | -------------------------- |
| ADD       | Addition                   |
| SUB       | Subtraction                |
| AND       | Bitwise AND                |
| OR        | Bitwise OR                 |
| XOR       | Bitwise XOR                |
| SLL       | Shift Left Logical         |
| SRL       | Shift Right Logical        |
| SRA       | Shift Right Arithmetic     |
| SLT       | Set Less Than (signed)     |
| SLTU      | Set Less Than (unsigned)   |
| ADDI      | Addition with immediate    |
| ANDI      | Bitwise AND with immediate |
| ORI       | Bitwise OR with immediate  |
| XORI      | Bitwise XOR with immediate |

## 2.4 ALU Implementation

During the workshop, we completed the instruction decoding logic and implemented the ALU operations in TL-Verilog.

The implementation involves:

1. Decoding the instruction using opcode, funct3 and funct7.
2. Identifying the required ALU operation.
3. Selecting the appropriate source operands.
4. Performing the required arithmetic or logical operation.
5. Generating the result for the destination register.

The ALU result is then passed towards the register write-back stage.

---

# 3. Load and Store Operations

## 3.1 Introduction

Load and Store instructions are used to transfer data between the processor registers and data memory.

* **Load:** Transfers data from memory into a register.
* **Store:** Transfers data from a register into memory.

Both operations require the processor to calculate an effective memory address.

```text
Effective Address = Base Register + Immediate Offset
```

## 3.2 Load Instructions

Load instructions read data from memory and transfer it into a destination register.

| Instruction | Description            |
| ----------- | ---------------------- |
| LB          | Load Byte              |
| LH          | Load Halfword          |
| LW          | Load Word              |
| LBU         | Load Byte Unsigned     |
| LHU         | Load Halfword Unsigned |

Example:

```assembly
lw x5, 8(x10)
```

Here:

* x10 is the base register.
* 8 is the immediate offset.
* The effective address is calculated by adding the base address and offset.
* The data from memory is loaded into x5.

### Load Redirection

Load instructions introduce additional pipeline considerations because the required data must be obtained from memory before it can be written into the destination register.

The processor must correctly manage the pipeline and ensure that subsequent instructions receive the correct data.

## 3.3 Loading Data into the Register File

After reading data from memory, the processor selects the loaded data through the write-data path and writes it into the destination register.

This requires:

* Data memory read control.
* Memory address calculation.
* Read data selection.
* Register file write enable.
* Destination register selection.

## 3.4 Store Instructions

Store instructions transfer data from a source register into memory.

| Instruction | Description    |
| ----------- | -------------- |
| SB          | Store Byte     |
| SH          | Store Halfword |
| SW          | Store Word     |

Example:

```assembly
sw x5, 8(x10)
```

Here:

* x5 contains the data to be stored.
* x10 contains the base address.
* 8 is the immediate offset.
* The effective address is calculated using the base register and offset.
* The data from x5 is written into the corresponding memory location.

## 3.5 Data Memory Integration

The workshop further extends the processor by integrating data memory into the CPU.

The processor must support:

* Memory address generation.
* Memory read operations.
* Memory write operations.
* Write data selection.
* Register write-back of loaded data.

Finally, load and store instructions are incorporated into the test program to verify correct memory operations.

---

# 4. Labs – RISC-V Implementation

In this section, the complete TL-Verilog implementation and simulation results are documented.

The processor was implemented using Makerchip and TL-Verilog. The following screenshots show the source code, processor visualization, architecture and waveform results.

## 4.1 RISC-V TL-Verilog Implementation

| Experiment              | Screenshot                                                          |
| ----------------------- | ------------------------------------------------------------------- |
| RISC-V Processor Code   | ![RISC-V Code](imagess/pipeline_riscv_code.png)                      |
| Makerchip Visualization | ![Makerchip Visualization](imagess/pipeline_riscv_visualization.png) |

## 4.2 Processor Architecture

| Experiment                | Screenshot                                                     |
| ------------------------- | -------------------------------------------------------------- |
| Pipeline Architecture – 1 | ![Pipeline Architecture 1](imagess/pipeline_architecture_1.png) |
| Pipeline Architecture – 2 | ![Pipeline Architecture 2](imagess/pipeline_architecture_2.png) |

## 4.3 Waveform Analysis

| Experiment            | Screenshot                                             |
| --------------------- | ------------------------------------------------------ |
| Pipeline Waveform – 1 | ![Pipeline Waveform 1](imagess/pipeline_waveform_1.png) |
| Pipeline Waveform – 2 | ![Pipeline Waveform 2](imagess/pipeline_waveform_2.png) |

### Observations

* The processor executes instructions through different pipeline stages.
* Register file bypassing helps resolve data dependencies.
* The ALU performs the required operations based on the decoded instructions.
* Load and store operations enable data transfer between registers and memory.
* The Makerchip visualization shows the processor's internal architecture.
* The final sum of numbers from 1 to 9 is **45**, observed in the 10th register (x10) at approximately cycle 38 in our simulation.

---

# 5. Learning Outcomes

Through this week's RISC-V MYTH workshop, I learned:

1. Understood the waterfall logic and instruction flow in a pipelined RISC-V processor.
2. Learned about Read After Write (RAW) hazards and control-flow hazards.
3. Understood register file bypassing and how forwarding resolves data dependencies.
4. Learned how valid signals and invalid cycles help manage pipeline execution.
5. Explored branch and jump instructions and their role in PC redirection.
6. Understood instruction decoding using opcode, funct3 and funct7 fields.
7. Studied different arithmetic, logical, shift and comparison operations performed by the ALU.
8. Learned how load instructions transfer data from memory to registers.
9. Understood how store instructions write register data into memory.
10. Gained practical experience implementing and visualizing a pipelined RISC-V processor using TL-Verilog and Makerchip.

## Conclusion

This workshop helped me understand the internal working of a pipelined RISC-V processor and the challenges involved in executing multiple instructions simultaneously.

By studying pipeline hazards, register file bypassing, ALU operations and load/store instructions, I gained practical knowledge of processor datapaths, instruction execution, data dependencies and memory interfacing.

It also strengthened my understanding of processor microarchitecture and hardware implementation using TL-Verilog and Makerchip.
