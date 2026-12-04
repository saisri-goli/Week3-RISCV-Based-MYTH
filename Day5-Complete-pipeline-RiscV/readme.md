
# Day 5 - Pipelined RISC-V Processor Implementation

## Index

1. [Introduction to Pipelining in RISC-V](#1-introduction-to-pipelining-in-risc-v)
2. [Register File Bypass](#2-register-file-bypass)
3. [Arithmetic Logic Unit (ALU)](#3-arithmetic-logic-unit-alu)
4. [Load and Store Operations](#4-load-and-store-operations)
5. [Learning Outcomes](#5-learning-outcomes)

---

# 1. Introduction to Pipelining in RISC-V

## 1.1 What is Pipelining?

Pipelining is a technique used in processor design to improve instruction throughput by dividing instruction execution into multiple stages.

Instead of completing one instruction entirely before starting the next instruction, multiple instructions are processed simultaneously in different stages.

In our RISC-V implementation, we explore the following stages:

| Stage | Operation          | Description                                                         |
| ----- | ------------------ | ------------------------------------------------------------------- |
| @0    | Instruction Fetch  | Fetches the instruction from instruction memory using the PC.       |
| @1    | Instruction Decode | Decodes the instruction and identifies the operation and registers. |
| @2    | Register Read      | Reads source operands from the register file.                       |
| @3    | Execute            | Performs arithmetic or logical operations using the ALU.            |
| @4    | Register Write     | Writes the computed result back into the destination register.      |

### Pipelined RISC-V Architecture

The following diagrams illustrate how instructions move through different pipeline stages.

**Pipeline Architecture – 1**

![Pipeline Architecture](images/pipeline_architecture_1.png)

**Pipeline Architecture – 2**

![Pipeline Architecture](images/pipeline_architecture_2.png)

### Waterfall Logic Diagram

The waterfall diagram represents how multiple instructions overlap during execution.

It helps us understand how instructions progress through fetch, decode, register read, execution and write-back stages.

![Waterfall Logic Diagram](images/waterfall_logic.png)

### Instruction Execution and Timing

The pipeline timing diagram illustrates how different instructions occupy different stages during successive clock cycles.

![Pipeline Timing Diagram](images/pipeline_timing.png)

### RTL Implementation and Simulation

We implemented the pipelined RISC-V processor using TL-Verilog in Makerchip.

**RISC-V TL-Verilog Code**

![RISC-V Code](images/pipeline_riscv_code.png)

**Processor Visualization**

![RISC-V Visualization](images/pipeline_riscv_visualization.png)

**Architecture Diagram**

![Complete RISC-V Architecture](images/pipeline_architecture_complete.png)

**Waveform Analysis**

![Pipeline Waveform 1](images/pipeline_waveform_1.png)

![Pipeline Waveform 2](images/pipeline_waveform_2.png)

### Observation

* The processor executes multiple instructions simultaneously through different pipeline stages.
* Pipeline stages operate concurrently on different instructions.
* The visualization confirms that the sum of numbers from 1 to 9 is 45.
* The final result is observed in the 10th register (x10) at approximately cycle 38 in our implementation.

---

# 2. Register File Bypass

## 2.1 Introduction

Register File Bypass is a technique used to handle data dependencies between consecutive instructions in a pipelined processor.

In a pipeline, an instruction may require a value that was calculated by a previous instruction but has not yet been written back into the register file.

This situation can cause a data hazard.

Instead of waiting for the previous instruction to complete its register write-back stage, we can directly forward its result to the next instruction.

This technique is called **Register File Bypass or Data Forwarding**.

## 2.2 Why is Bypass Required?

Consider the following instructions:

```assembly
add  x5, x1, x2
add  x6, x5, x3
```

* The first instruction calculates the result and stores it in x5.
* The second instruction requires x5 as one of its source operands.
* However, the first instruction may not have written the result into the register file when the second instruction reads it.

Therefore, bypassing allows the previous result to be directly forwarded to the required source operand.

## 2.3 Register File Bypass Architecture

The following diagram illustrates the forwarding paths between pipeline stages.

![Register File Bypass](images/register_file_bypass.png)

## 2.4 Implementation in TL-Verilog

We implement the bypass logic by checking:

1. Whether the previous instruction writes a result into the register file.
2. Whether the previous destination register matches the current source register.
3. If both conditions are satisfied, the previous result is selected instead of the register-file value.

Conceptually:

```verilog
if (previous_valid && previous_rd == current_rs1)
    src1_value = previous_result;
else
    src1_value = register_file_rs1;
```

The same logic is applied to the second source operand.

**Register File Bypass Implementation**

![Register File Bypass Implementation](images/register_file_bypass_implementation.png)

**Waveform Analysis**

![Register File Bypass Waveform](images/register_file_bypass_waveform.png)

### Observation

* Bypass avoids unnecessary waiting for register write-back.
* The previous instruction's result can be directly supplied to the next instruction.
* Register comparison and forwarding selection help resolve data dependencies.
* This improves pipeline efficiency.

---

# 3. Arithmetic Logic Unit (ALU)

## 3.1 Introduction

The Arithmetic Logic Unit (ALU) is an important component of the RISC-V processor.

It performs arithmetic and logical operations based on the decoded instruction.

The ALU receives operands from the register file or immediate values and produces the required result.

## 3.2 Instruction Decode

Before performing an operation, the processor identifies the instruction using fields such as:

* Opcode
* funct3
* funct7

These fields help determine which operation must be performed.

**RV32I Instruction Decode Table**

![Instruction Decode](images/alu_instruction_decode.png)

## 3.3 ALU Operations

The following operations are implemented as part of the ALU functionality.

| Operation | Description                      |
| --------- | -------------------------------- |
| ADD       | Addition of two operands         |
| SUB       | Subtraction                      |
| AND       | Bitwise AND                      |
| OR        | Bitwise OR                       |
| XOR       | Bitwise XOR                      |
| ADDI      | Addition with an immediate value |
| ANDI      | Bitwise AND with immediate       |
| ORI       | Bitwise OR with immediate        |
| XORI      | Bitwise XOR with immediate       |
| SLL       | Shift left logical               |
| SRL       | Shift right logical              |
| SRA       | Shift right arithmetic           |
| SLT       | Set less than (signed)           |
| SLTU      | Set less than (unsigned)         |
| LUI       | Load upper immediate             |
| AUIPC     | Add upper immediate to PC        |
| JAL       | Jump and link                    |
| JALR      | Jump and link register           |

**ALU Operation Expressions**

![ALU Operations](images/alu_operations.png)

### Observation

* The ALU performs arithmetic, logical and comparison operations.
* Instruction decoding determines the required ALU operation.
* Immediate values and register operands are selected according to the instruction type.
* The computed result is forwarded towards the register write-back stage.

---

# 4. Load and Store Operations

## 4.1 Introduction

Load and Store instructions are used to transfer data between the processor registers and data memory.

* **Load:** Transfers data from memory into a destination register.
* **Store:** Transfers data from a source register into memory.

The effective memory address is calculated using the base register and immediate offset.

```text
Effective Address = rs1 + immediate
```

## 4.2 Load Instructions

Load instructions read data from memory and place it into a destination register.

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

* x10 contains the base address.
* 8 is the immediate offset.
* The effective address is x10 + 8.
* The data stored at that memory location is loaded into x5.

## 4.3 Store Instructions

Store instructions transfer data from a register into memory.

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
* The data from x5 is written into the calculated memory location.

## 4.4 Load and Store Architecture

The following diagram illustrates the connection between the register file, ALU and data memory.

![Load Store Architecture](images/load_store_architecture.png)

## 4.5 Load Redirect

Load operations introduce additional pipeline timing considerations because the data must first be obtained from memory.

The processor must handle the validity of instructions following a load and correctly manage the program counter.

![Load Redirect](images/load_redirect.png)

## 4.6 Load Data Path

The loaded data must be selected through the register write-data multiplexer before being written into the destination register.

![Load Data Path](images/load_data_path.png)

## 4.7 Data Memory Interface

We also explore the data memory interface and its signals.

The workshop uses a small data memory with:

* 16 entries
* 32 bits per entry
* Read enable
* Write enable
* Address input
* Write data input
* Read data output
* Reset

![Data Memory Interface](images/dmem_interface.png)

## 4.8 Load and Store in the Program

Finally, we modify the test program to store the final result at a memory address and load it back into another register.

The following instructions are used in the workshop:

```verilog
m4_asm(SW, r0, r10, 10000)
m4_asm(LW, r17, r0, 10000)
```

The passing condition is updated to check the result in `xreg[17]`.

**Load/Store Program**

![Load Store Program](images/load_store_program.png)

**Load/Store Waveform**

![Load Store Waveform](images/load_store_waveform.png)

### Observation

* Load instructions transfer data from memory into registers.
* Store instructions transfer register data into memory.
* The ALU calculates the effective memory address.
* The processor handles the memory read and write operations through the data memory interface.
* The loaded data is selected and written back into the destination register.

---

# 5. Learning Outcomes

Through this week's RISC-V MYTH workshop, I gained practical understanding of the following concepts:

1. Understood the fundamentals of pipelining and how multiple instructions execute concurrently.
2. Learned the different stages of a pipelined RISC-V processor.
3. Studied instruction dependencies and data hazards.
4. Understood the importance of register-file bypassing and data forwarding.
5. Explored instruction decoding using opcode, funct3 and funct7 fields.
6. Studied different arithmetic, logical and comparison operations performed by the ALU.
7. Understood how immediate and register operands are selected for ALU operations.
8. Learned how load and store instructions interact with data memory.
9. Explored pipeline timing, instruction validity and load redirection.
10. Used Makerchip and TL-Verilog to implement and visualize processor functionality.

## Conclusion

This week helped me understand how a simple RISC-V processor evolves into a pipelined processor with additional functionality.

By implementing register-file bypassing, ALU operations and load/store instructions, I gained practical knowledge of processor datapaths, instruction execution, data dependencies and memory interfacing.

The workshop provided valuable exposure to processor microarchitecture and the implementation of RISC-V functionality using TL-Verilog and Makerchip.
