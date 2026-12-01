# Day 4 – Building a RISC-V CPU Using TL-Verilog in Makerchip

## Index

1. [Introduction to RISC-V Architecture](#1-introduction-to-risc-v-architecture)
2. [Instruction Fetch and Decode](#2-instruction-fetch-and-decode)
3. [Control Logic and Instruction Execution](#3-control-logic-and-instruction-execution)
4. [Complete RISC-V Implementation and Simulation](#4-complete-risc-v-implementation-and-simulation)
5. [Learning Outcomes and Conclusion](#5-learning-outcomes-and-conclusion)

---

## 1. Introduction to RISC-V Architecture

RISC-V is an open-standard Instruction Set Architecture (ISA) based on the Reduced Instruction Set Computer (RISC) principles.

In this experiment, we started building a simple RISC-V processor using TL-Verilog in Makerchip.

The objective was to understand how a processor executes instructions internally, starting from instruction fetching and decoding to executing operations and storing the results.

### 1.1 Understanding the RISC-V Block Diagram

The following block diagram represents the basic architecture of a RISC-V processor.

![RISC-V Architecture Block Diagram](images/riscv_architecture_block.png)

**Explanation of the major blocks:**

| Block                       | Function                                                                      |
| --------------------------- | ----------------------------------------------------------------------------- |
| PC (Program Counter)        | Stores the address of the next instruction to be executed.                    |
| PC Incrementer              | Generates the address of the next sequential instruction.                     |
| Instruction Memory (IMem)   | Stores the instructions that need to be executed.                             |
| Decoder                     | Decodes the fetched instruction and identifies the operation to be performed. |
| Register File Read (RF Rd)  | Reads the source operands from the register file.                             |
| ALU                         | Performs arithmetic and logical operations.                                   |
| Data Memory (DMem)          | Performs memory read and write operations.                                    |
| Register File Write (RF Wr) | Writes the final result back into the destination register.                   |
| Branch Target Adder         | Calculates the target address for branch instructions.                        |

### 1.2 Working of the Processor

The processor follows an instruction execution sequence:

1. **Fetch:** The Program Counter provides the address of the instruction to be fetched from instruction memory.
2. **Decode:** The fetched instruction is passed to the decoder to identify its type and operation.
3. **Register Read:** The source registers are identified and their contents are read from the register file.
4. **Execute:** The ALU performs the required arithmetic, logical or comparison operation.
5. **Memory Access:** For load and store instructions, the data memory is accessed.
6. **Write Back:** The result is written into the destination register.
7. **PC Update:** The PC is updated to the next sequential instruction or the branch target address.

This architecture forms the foundation for implementing a simple RISC-V processor using TL-Verilog.

---

## 2. Instruction Fetch and Decode

In this section, we started implementing the RISC-V processor from left to right in Makerchip.

The first steps involve initializing the Program Counter, fetching instructions from instruction memory, identifying instruction types and generating immediate values.

### 2.1 Program Counter Initialization

The Program Counter (PC) stores the address of the instruction that needs to be executed.

Initially, we initialize the PC with a reset condition so that the processor starts execution from the initial instruction address.

![PC Initialization](images/pc_initialization.png)

**Working:**

* During reset, the PC is initialized to its starting address.
* Once reset is released, the processor starts fetching instructions.
* For normal sequential execution, the PC is incremented by 4 because each standard RISC-V instruction occupies 32 bits (4 bytes).

The sequential PC update is:

```verilog
$pc = $reset ? 32'b0 : $pc + 32'd4;
```

This is a conceptual representation of the PC update; the actual implementation uses the corresponding TL-Verilog pipeline logic.

### 2.2 Instruction Fetch from Instruction Memory

After initializing the PC, the next step is fetching the instruction from instruction memory.

![Instruction Fetch](images/instruction_fetch.png)

**Working:**

1. The PC contains the byte address of the instruction.
2. The instruction memory uses the address to identify the corresponding instruction.
3. The fetched 32-bit instruction is stored in `$instr[31:0]`.
4. The instruction is passed to the decoder for further processing.

**Understanding PC increment and instruction memory addressing:**

In RISC-V, each standard instruction is 4 bytes long.

Therefore, the PC changes as follows:

| Instruction   | PC Address |
| ------------- | ---------: |
| Instruction 1 |          0 |
| Instruction 2 |          4 |
| Instruction 3 |          8 |
| Instruction 4 |         12 |
| Instruction 5 |         16 |

However, instruction memory can be indexed using word addresses instead of byte addresses.

Since every instruction occupies 4 bytes, the two least significant bits of the PC are discarded:

```verilog
IMem address = PC[31:2];
```

For example:

| PC | PC[31:2] |
| -- | -------: |
| 0  |        0 |
| 4  |        1 |
| 8  |        2 |
| 12 |        3 |
| 16 |        4 |

Thus, the PC increments by 4, whereas the instruction memory index increments by 1.

This allows us to fetch the correct instruction from instruction memory.

### 2.3 Identifying Instruction Types

Once the instruction is fetched, the next step is decoding it.

RISC-V instructions have different formats depending on the operation being performed.

The instruction decoder examines specific opcode bits to identify the instruction category.

In this experiment, we used:

* `instr[6:5]`
* `instr[4:2]`

These bits are used together as part of the opcode decoding logic.

![Instruction Decode Table](images/instruction_decode_table.png)

Based on the combinations of these bits, the decoder identifies the instruction category and selects the corresponding decoding path.

The instruction type determines how the remaining instruction fields are interpreted.

### 2.4 Implementing Instruction Decode Logic in Makerchip

After understanding the decoding table, we implemented the corresponding logic in Makerchip using TL-Verilog.

![Instruction Decode Logic](images/instruction_decode_logic.png)

The decoder identifies the instruction type using the opcode fields and generates the necessary control signals.

This step is important because different instruction types use different source registers, destination registers and immediate formats.

### 2.5 Immediate Value Assignment

An immediate value is a constant value directly encoded inside an instruction.

Different RISC-V instruction formats store immediate values in different bit positions.

Therefore, we need to identify the instruction type before generating the correct immediate value.

![Immediate Assignment](images/immediate_assignment.png)

The immediate value is selected according to the instruction format.

### 2.6 RISC-V Instruction Formats

RISC-V uses different instruction formats depending on the operation.

The major instruction formats are:

| Format | Purpose                                                |
| ------ | ------------------------------------------------------ |
| R-Type | Register-to-register arithmetic and logical operations |
| I-Type | Immediate arithmetic and load operations               |
| S-Type | Store operations                                       |
| B-Type | Conditional branch operations                          |
| U-Type | Upper immediate operations                             |
| J-Type | Jump operations                                        |

![RISC-V Instruction Formats](images/instruction_formats.png)

### 2.7 Immediate Generation

After identifying the instruction type, the immediate value is extracted from the appropriate instruction bits.

![Immediate Generation](images/immediate_generation.png)

The immediate generation logic handles the different formats:

* **I-Type:** Extracts the immediate from `instr[31:20]` and sign-extends it.
* **S-Type:** Combines the immediate fields from `instr[31:25]` and `instr[11:7]`.
* **B-Type:** Rearranges the encoded immediate bits and includes the required zero bit for the branch offset.
* **U-Type:** Extracts the upper immediate bits.
* **J-Type:** Rearranges the encoded immediate fields and includes the required zero bit for the jump offset.

The immediate generation logic ensures that the processor receives the correct constant value for each instruction.

### 2.8 Extracting Other Instruction Fields Using Valid

Apart from the immediate value, the processor also needs other fields from the instruction.

These include:

| Field    | Description                                                |
| -------- | ---------------------------------------------------------- |
| `rd`     | Destination register                                       |
| `rs1`    | First source register                                      |
| `rs2`    | Second source register                                     |
| `funct3` | Additional operation identification bits                   |
| `funct7` | Additional operation identification bits                   |
| `opcode` | Identifies the instruction category                        |
| `valid`  | Indicates whether the instruction is valid in the pipeline |

![Instruction Fields and Valid Signal](images/instruction_fields_valid.png)

The valid signal helps identify whether the instruction in the current pipeline stage should be processed.

### 2.9 Instruction Decode Output in Makerchip

After implementing the decoding and immediate generation logic, we inspected the resulting output in Makerchip.

![Instruction Decode Output](images/instruction_decode_output.png)

At this stage, the processor can fetch an instruction, identify its type, extract its register fields and generate the corresponding immediate value.

---

## 3. Control Logic and Instruction Execution

After completing instruction fetching and decoding, we moved towards implementing the control logic.

The control logic connects the register file, ALU, branch logic and write-back path.

### 3.1 Register File Read

The instruction decoder identifies the source register addresses:

* `rs1` – First source register.
* `rs2` – Second source register.

These register addresses are supplied to the register file read logic.

The corresponding register contents are retrieved and provided to the ALU.

For example, consider:

```assembly
add x10, x11, x12
```

Here:

* `x11` is the first source register.
* `x12` is the second source register.
* `x10` is the destination register.

The ALU receives the contents of `x11` and `x12` and performs addition.

### 3.2 ALU Operations – ADD and ADDI

The ALU performs arithmetic operations based on the decoded instruction.

We implemented the logic for ADD and ADDI instructions.

**ADD instruction:**

```assembly
add x10, x11, x12
```

The contents of two source registers are added and the result is stored in the destination register.

**ADDI instruction:**

```assembly
addi x10, x11, 5
```

The immediate value 5 is added to the contents of `x11`, and the result is stored in `x10`.

The ALU result is connected to the register file write-back path.

### 3.3 Register File Write Enable and Write Data

After the ALU performs the operation, the result must be stored in the destination register.

For this purpose, the register file uses:

* **Write Enable:** Controls whether the destination register should be updated.
* **Write Address:** Identifies the destination register.
* **Write Data:** Contains the result to be written.

For ADD and ADDI instructions, the ALU output is selected as the write-back data.

The register file is updated when the write-enable signal is asserted.

### 3.4 Implementing Branch Instructions

Apart from arithmetic instructions, we also implemented branch instruction support.

Branch instructions modify the normal sequential execution of the processor.

The processor checks the branch condition using the source register values.

If the condition is satisfied, the PC is updated with the branch target address. Otherwise, normal sequential execution continues.

The branch target PC is calculated using:

```verilog
$br_tgt_pc[31:0] = $pc + $imm;
```

Here:

* `$br_tgt_pc` represents the branch target address.
* `$pc` represents the current program counter.
* `$imm` represents the generated branch immediate.

The PC selection logic determines whether the next instruction address comes from the normal PC increment or the branch target.

### 3.5 Pass and Fail Conditions

Finally, we implemented the pass and fail conditions to verify the processor's functionality.

**TL-Verilog verification logic:**

```verilog
*passed = |cpu/xreg[10]>>5$value == (1+2+3+4+5+6+7+8+9);

*failed = 1'b0;
```

**Explanation:**

* `cpu/xreg[10]` refers to register x10 in the CPU hierarchy.
* `>>5` identifies the specified pipeline stage in the TL-Verilog hierarchy.
* The expected result is the sum of numbers from 1 to 9.
* If the value in register x10 matches the expected result, the pass condition becomes true.
* The fail condition is kept at zero in this implementation.

The expected result is:

`1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 = 45`

This condition is used to verify whether the processor has generated the correct result.

---

## 4. Complete RISC-V Implementation and Simulation

After implementing the PC, instruction memory, instruction decoder, register file, ALU and control logic, we completed the RISC-V processor implementation in Makerchip.

### 4.1 Complete RISC-V TL-Verilog Code

The complete TL-Verilog implementation combines all the previously implemented blocks.

![Complete RISC-V TL-Verilog Code](images/riscv_tlv_code.png)

The implementation includes:

1. Program Counter initialization and update.
2. Instruction fetching from instruction memory.
3. Instruction decoding.
4. Immediate generation.
5. Register file read operations.
6. ALU operations for ADD and ADDI.
7. Branch instruction handling.
8. Register file write-back.
9. Pass and fail verification logic.

### 4.2 Simulation Waveform

After completing the implementation, we executed the design and inspected the waveform in Makerchip.

![RISC-V Simulation Waveform](images/riscv_waveform.png)

The waveform helps us observe the changes in the processor signals during execution.

We can inspect the PC, fetched instruction, decoded fields, register values and other control signals at different clock cycles.

### 4.3 Complete RISC-V Architecture

After connecting all the blocks, Makerchip generated the complete processor architecture.

![Complete RISC-V Architecture](images/complete_riscv_architecture.png)

The architecture shows how the individual components work together:

* The PC provides the instruction address.
* Instruction memory provides the instruction.
* The decoder identifies the instruction and extracts its fields.
* The register file supplies the operands.
* The ALU performs the required operation.
* The branch logic determines the next PC when required.
* The write-back logic stores the result in the destination register.

This demonstrates how the different processor blocks are connected to form a working RISC-V CPU.

### 4.4 Makerchip Visualization – Verifying the Final Result

Finally, we inspected the Makerchip visualization to verify the execution of the program.

![RISC-V Sum Visualization](images/riscv_sum_visualization.png)

**Observation:**

* The processor executes the instructions through its fetch, decode and execution stages.
* The arithmetic operations are performed by the ALU.
* The intermediate and final results are stored in the register file.
* At approximately the 38th cycle, register `x10` (also known as `a0`) contains the final result, 45.

The expected sum is:

`1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 = 45`

The final result confirms that the processor successfully executes the implemented program.

---

## 5. Learning Outcomes and Conclusion

Through this experiment, I learned:

1. **RISC-V Architecture:** Understood the basic architecture of a RISC-V processor and the role of its individual functional blocks.

2. **Program Counter:** Learned how the PC is initialized, incremented and updated during sequential and branch execution.

3. **Instruction Fetching:** Understood how instructions are fetched from instruction memory using the PC address and word indexing.

4. **Instruction Decoding:** Learned how opcode bits are used to identify instruction types and extract their corresponding fields.

5. **Immediate Generation:** Understood how immediate values are extracted and rearranged for different RISC-V instruction formats.

6. **Register File:** Learned how source operands are read and how results are written back into destination registers.

7. **ALU Operations:** Implemented arithmetic operations such as ADD and ADDI.

8. **Branch Logic:** Understood how branch conditions and branch target addresses affect the next PC value.

9. **TL-Verilog and Makerchip:** Gained practical experience in building and visualizing processor architecture using TL-Verilog.

10. **Processor Verification:** Used waveforms and Makerchip visualization to verify the execution of the program and the final result.

### Conclusion

This experiment provided practical experience in building a basic RISC-V processor using TL-Verilog in Makerchip. Starting from PC initialization and instruction fetching, we gradually implemented instruction decoding, immediate generation, register file operations, ALU functionality and branch control logic.

By connecting all these blocks, we developed a processor capable of executing the required instructions and verified its functionality using simulation waveforms and Makerchip visualization.

The final result of 45 in register x10 demonstrated the successful execution of the sum-of-1-to-9 program and helped us understand how individual hardware components work together to implement a processor.
