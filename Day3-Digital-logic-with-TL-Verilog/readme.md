# Day 3 - Digital Logic Design using TL-Verilog and Makerchip

## Introduction

Day 3 of the RISC-V MYTH workshop focused on understanding digital logic design using **TL-Verilog and Makerchip IDE**. We explored combinational circuits, sequential circuits, pipelining and validity.

The main objective was to understand how digital hardware can be described using TL-Verilog, simulated and visualized using Makerchip.

## Table of Contents

1. [Introduction to Makerchip](#1-introduction-to-makerchip)
2. [Combinational Circuits](#2-combinational-circuits)
3. [Sequential Logic](#3-sequential-logic)
4. [Validity](#4-validity)
5. [Learning Outcomes](#5-learning-outcomes)

---

# 1. Introduction to Makerchip

## 1.1 What is Makerchip?

Makerchip is an online IDE used for designing, simulating and visualizing digital hardware. It supports Verilog and TL-Verilog, allowing us to write hardware descriptions and understand their implementation.

Website: https://makerchip.com/

Makerchip provides an interactive environment where we can write TL-Verilog code, compile it, simulate the design and observe the hardware behavior.

## 1.2 Understanding the Makerchip Interface

The Makerchip IDE provides different sections that help us design and analyze digital circuits.

### 1. Editor

The Editor is where we write our TL-Verilog code and visualization code.

- Used to define input and output signals.
- Implement combinational and sequential logic.
- Define pipeline stages using `@` notation.
- Write hardware descriptions using TL-Verilog syntax.

### 2. NAT-TLV (Nav-TLV)

NAT-TLV provides a navigation and expanded view of the TL-Verilog design.

It helps us understand the hierarchy and organization of the design, including pipeline stages, scopes and signals.

It provides a structured view of the design compared to the main Editor.

### 3. Log

The Log section displays compilation and simulation messages.

It helps us identify:
- Syntax errors.
- Compilation errors.
- Warnings.
- Simulation status.
- Successful execution messages.

For example, after successful compilation and simulation, we can observe:

`Simulation PASSED!!!`

### 4. Waveform

The Waveform window displays the behavior of signals over time.

It helps us understand:
- Clock and reset signals.
- Input and output transitions.
- Signal values during different clock cycles.
- Sequential behavior.
- Pipeline execution.

Waveforms are particularly useful for debugging and verifying hardware functionality.

### 5. VIZ (Visualization)

VIZ displays the graphical output of the design.

It helps us visualize the operation of the implemented logic, including inputs, outputs and graphical representations of the circuit.

### 6. Diagram

The Diagram window displays the hardware hierarchy and connectivity.

It helps us understand how different signals and logic blocks are connected and how data flows through the design.

## 1.3 Makerchip Design Flow

The general design flow in Makerchip is:

1. Editor – Write TL-Verilog code and visualization code.
2. SandPiper – Translate TL-Verilog into SystemVerilog.
3. Verilator – Compile and simulate the generated design.
4. Output windows – Observe Waveform, Diagram and VIZ.

### Understanding the flow

**Editor:**
We write the hardware description using TL-Verilog.

↓

**SandPiper:**
SandPiper translates the TL-Verilog description into SystemVerilog and generates the required design files.

↓

**Verilator:**
Verilator compiles the generated SystemVerilog and performs simulation.

↓

**Output:**
The simulation results are displayed through:
- Waveform – Signal behavior.
- Diagram – Hardware hierarchy and connectivity.
- VIZ – Graphical output.

This flow helps us move from writing RTL to understanding the actual hardware behavior.

### Image 1 – Makerchip Design Flow

![Makerchip Flow](images/01-understanding-makerchip-flow.png)

## 1.4 Pythagorean Example

We started by opening the built-in Pythagorean example in Makerchip.

The example helped us understand how TL-Verilog code is translated into hardware and how different sections of Makerchip work together.

We explored four important windows:

1. **Editor:** To understand the TL-Verilog implementation.
2. **Log:** To check compilation and simulation messages.
3. **Waveform:** To observe the input and output signals over clock cycles.
4. **Block Diagram:** To understand the hardware structure and connections.

This example provided an initial understanding of the complete Makerchip workflow.

---

# 2. Combinational Circuits

## 2.1 Introduction to Combinational Logic

Combinational circuits are digital circuits in which the output depends only on the present inputs.

They do not require memory elements or previous input values.

Examples include:
- Logic gates.
- Multiplexers.
- Adders.
- Subtractors.
- Arithmetic circuits.

## 2.2 Basic Logic Gates

We studied six fundamental logic gates and implemented them using TL-Verilog in Makerchip.

### Logic Gate Truth Tables

| A | B | AND | NAND | OR | NOR | XOR | XNOR |
|---|---|-----|------|----|-----|-----|------|
| 0 | 0 |  0  |  1   | 0  |  1  |  0  |  1   |
| 0 | 1 |  0  |  1   | 1  |  0  |  1  |  0   |
| 1 | 0 |  0  |  1   | 1  |  0  |  1  |  0   |
| 1 | 1 |  1  |  0   | 1  |  0  |  0  |  1   |

### Explanation of Logic Gates

### Image 2 – Digital Logic Gates and Truth Tables

![Logic Gates](images/02-logic-gates-truth-tables.png)

## 2.3 Implementation of Logic Gates in Makerchip

We implemented AND, NAND, OR, NOR, XOR and XNOR gates using TL-Verilog.

The inputs were generated using a counter, which produced different combinations of input values.

The outputs of the gates were observed in the waveform.

We also used visualization code to display the logic gate symbols and their corresponding truth tables.

The active truth-table row changes according to the current input combination.

### Image 3 – Logic Gates Implementation in Makerchip

![Makerchip Logic Gates](images/03-makerchip-logic-gates.png)

## 2.4 Multiplexer (MUX)

A multiplexer is a combinational circuit that selects one input from multiple inputs and forwards it to a single output based on the select signal.

For a 2:1 multiplexer:

- Two inputs: A and B.
- One select line: S.
- One output: Y.

The output equation is:

`Y = S ? B : A`

Truth table:

| S | Output |
|---|--------|
| 0 | A |
| 1 | B |

When S = 0, input A is selected.

When S = 1, input B is selected.

### Image 4 – 2:1 Multiplexer in Makerchip

![MUX](images/04-multiplexer.png)

## 2.5 Multiplexer with Vectors

We also explored multiplexers using vector signals.

A vector represents multiple bits grouped together into a single signal.

For example:

`$a[31:0]`

represents a 32-bit signal.

A vector multiplexer selects an entire vector instead of selecting only a single bit.

This concept is useful when designing datapaths that process 32-bit data.

### Image 5 – Vector Multiplexer

![Vector MUX](images/05-vector-multiplexer.png)

## 2.6 Full Adder

A full adder is a combinational circuit that adds three input bits:

- A – First input.
- B – Second input.
- Cin – Carry input.

It produces two outputs:

- Sum.
- Carry output (Cout).

Equations:

`Sum = A ^ B ^ Cin`

`Cout = (A & B) | (B & Cin) | (A & Cin)`


### Image 6 – Full Adder Implementation in Makerchip

![Full Adder](images/06-full-adder.png)

## 2.7 Combinational Calculator

Finally, we implemented a basic combinational calculator using TL-Verilog.

The calculator performs four arithmetic operations:

1. Addition.
2. Subtraction.
3. Multiplication.
4. Division.

The two operands are generated using random values.

The arithmetic operations are performed simultaneously, and a multiplexer selects the required result based on the select signal.

The output is generated based on the selected operation.

The select signal determines which arithmetic operation is forwarded to the output.

### Image 7 – Combinational Calculator in Makerchip

![Combinational Calculator](images/07-combinational-calculator.png)

---

# 3. Sequential Logic

## 3.1 Introduction to Sequential Circuits

Sequential circuits are digital circuits in which the output depends on both the present inputs and the previous state.

Unlike combinational circuits, sequential circuits contain memory elements such as flip-flops.

The previous values are stored and used during subsequent clock cycles.

Examples:
- Counters.
- Registers.
- Shift registers.
- Finite State Machines.
- Sequential calculators.

In TL-Verilog, previous values can be accessed using the `>>` operator.

## 3.2 Counter Logic

We implemented a simple counter using TL-Verilog.

A counter increments its value for every clock cycle.

Example:

`$count[3:0] = $reset ? 4'b0 : (>>1$count + 1'b1);`

Explanation:

- `$count` stores the counter value.
- `$reset` initializes the counter to zero.
- `>>1$count` accesses the previous cycle's counter value.
- `+ 1'b1` increments the counter.

### Understanding `>>1`

The operator `>>1` represents the previous value of a signal from one pipeline stage earlier.

For example:

`$count = >>1$count + 1;`

This means the current counter value is calculated using the previous cycle's value.

This is an important concept in sequential logic design.

### Image 8 – Counter Implementation

![Counter](images/08-sequential-counter.png)

## 3.3 Fibonacci Series

We implemented the Fibonacci series using sequential logic.

The Fibonacci series is generated by adding the previous two values.

Example:

`0, 1, 1, 2, 3, 5, 8, 13, 21 ...`

Mathematical expression:

`F(n) = F(n-1) + F(n-2)`

In TL-Verilog, previous values can be accessed using:

- `>>1` – Previous cycle value.
- `>>2` – Two cycles earlier value.

The Fibonacci implementation uses previous values to calculate the next number.

### Image 9 – Fibonacci Series in Makerchip

![Fibonacci](images/09-fibonacci-sequence.png)

## 3.4 Sequential Calculator

We then modified the combinational calculator to make it sequential.

In the combinational calculator, the operands were generated independently.

In the sequential calculator, the previous output is fed back as the next input.

The important modifications were:

1. Connect the previous output to input A.
2. Introduce a reset signal.
3. Add reset functionality to the output multiplexer.
4. Use previous-cycle values for sequential operation.

The feedback connection allows the calculator to use its previous result for the next calculation.

The reset signal initializes the output and helps bring the design to a known state.

### Image 10 – Sequential Calculator

![Sequential Calculator](images/10-sequential-calculator.png)

## 3.5 Pipelined Pythagorean Example

Pipelining is a technique used to divide a large operation into multiple smaller stages.

Instead of performing all operations in a single stage, the computation is distributed across different pipeline stages.

We explored the Pythagorean example and understood how its computation could be divided into three stages.

The general Pythagorean calculation is:

`C² = A² + B²`

The calculation can be organized into three stages:

- Stage 1: Calculate the square of A.
- Stage 2: Calculate the square of B.
- Stage 3: Add the two squared values.

Each stage performs a portion of the complete operation.

Pipelining helps distribute the logic across clock cycles and can improve the maximum operating frequency by reducing the amount of combinational logic in each stage.

### Image 11 – Pipelined Pythagorean Example

![Pipelined Pythagoras](images/11-pipelined-pythagoras.png)

## 3.6 Adding a Counter to the Sequential Calculator

We further modified the sequential calculator by introducing a counter.

The counter was used to track the number of clock cycles and observe the sequential behavior of the calculator.

It helped us understand how the calculator performs operations across successive cycles.

### Image 12 – Sequential Calculator with Counter

![Calculator Counter](images/12-counter-sequential-calculator.png)

## 3.7 Introducing Pipelining in the Calculator

We then introduced pipelining into the sequential calculator.

The main modifications included:

1. Changing the alignment of the output.
2. Using `>>2$out` to obtain the output from two cycles earlier.
3. Changing the counter to a single-bit counter.
4. Using the counter to indicate alternate cycles.
5. Retiming the output multiplexer to stage `@2`.

### Why use a single-bit counter?

A single-bit counter can toggle between 0 and 1.

It helps indicate alternate cycles, allowing the calculator to perform calculations every other cycle.

### Why use `>>2$out`?

The output is taken from two pipeline stages earlier to maintain the required timing alignment after introducing the pipeline.

### Retiming the multiplexer

The output multiplexer is moved to stage `@2` to distribute the logic and ease timing.

These changes help us understand how pipeline stages and signal alignment affect sequential hardware.

### Image 13 – Pipelined Calculator with Single-Bit Counter

![Pipelined Calculator](images/13-pipelined-calculator-one-bit-counter.png)

---

# 4. Validity

## 4.1 What is Validity?

Validity is an important concept in TL-Verilog used to indicate whether a transaction or data value is meaningful in a particular pipeline stage.

In a pipelined design, not every clock cycle necessarily contains useful data.

Some cycles may contain invalid or unused data.

Validity helps identify which cycles contain meaningful transactions.

It allows the design to distinguish between valid data and invalid data without unnecessarily performing operations on unused transactions.

### Why is validity important?

- Avoids unnecessary switching activity in logic.
- Helps manage valid and invalid pipeline transactions.
- Makes pipeline control easier.
- Helps reduce unnecessary power consumption.
- Supports cleaner pipelined hardware design.

In TL-Verilog, validity can be represented using the `?$valid` condition.

## 4.2 Validity in Pythagorean Example

We introduced validity into the Pythagorean example.

The validity signal determines whether the current transaction should be processed.

Instead of performing operations during every cycle, the design processes meaningful transactions when the valid condition is active.

This helps us understand how validity controls pipeline execution.

### Image 14 – Validity in Pythagorean Example

![Validity Pythagoras](images/14-validity-pythagoras.png)

## 4.3 Introducing $retain in Pythagorean Example

We explored the `$retain` concept in the Pythagorean implementation.

`$retain` is used to retain the previous value of a signal when a new valid transaction is not available.

This is useful in pipelined designs where the output or intermediate result should be preserved rather than overwritten with invalid data.

It helps maintain meaningful values across invalid cycles.

### Image 15 – Pythagorean Example with $retain

![Retain Pythagoras](images/15-pythagoras-retain.png)

## 4.4 Two-Cycle Calculator

We implemented a two-cycle calculator to understand how pipelining and validity work together.

At high operating frequencies, it may be necessary to perform calculations on alternate cycles.

The calculator performs arithmetic operations such as:

- Addition.
- Subtraction.
- Multiplication.
- Division.

### Changes made to the previous sequential calculator

**1. Change the output alignment**

We changed the output alignment to:

`$a[31:0] = >>2$out;`

This takes the output from two pipeline stages earlier and feeds it back as the next input.

**2. Change the counter to a single-bit counter**

We modified the counter to a single bit so that it indicates alternate cycles.

This allows the calculator to calculate every other cycle.

**3. Introduce $valid**

We introduced a validity signal to identify the cycles in which calculations should take place.

**4. Introduce $valid_or_reset**

We used:

`$valid_or_reset = $valid || $reset;`

This combines the valid signal and reset signal.

**5. Use validity as a condition for calculation**

Instead of simply zeroing the output during invalid cycles, we use `$valid_or_reset` as the condition for executing the calculation.

The reference structure is:

```tlv
|calc
   @1
      $valid_or_reset = $valid || $reset;
      ?$valid_or_reset
         @1
            // Calculation logic
            $sum[31:0] = $a + $b;
            ...
```

**6. Retiming the output multiplexer**

We moved the output multiplexer to stage `@2` to improve timing.

### Understanding the final design

The two-cycle calculator uses pipelining to distribute the computation across two cycles.

The validity signal identifies useful calculation cycles, while the single-bit counter helps track alternate cycles.

The output is aligned with the required pipeline stage and fed back for subsequent calculations.

### Image 16 – Two-Cycle Calculator with Validity

![Two Cycle Calculator](images/16-two-cycle-calculator-validity.png)

## 4.5 Calculator with Single-Value Memory

We further explored extending the calculator with a single-value memory.

The objective was to support memory and recall operations.

A calculator can store a value in memory and retrieve it later.

The modifications included:

1. Extending the operation select signal `$op` from 2 bits to 3 bits.
2. Adding a memory multiplexer.
3. Selecting the recalled memory value in the output multiplexer.
4. Verifying the memory and recall operations through the waveform.

The three-bit operation signal allows additional operations to be selected beyond the original four arithmetic operations.

The memory multiplexer selects between the value to be stored and the previously stored value based on the selected operation.

This exercise helped us understand how memory functionality can be integrated into a pipelined calculator.

### Image 17 – Calculator with Single-Value Memory

![Single Value Memory Calculator](images/17-single-value-memory-calculator.png)

---

# 5. Learning Outcomes

Through Day 3 of the RISC-V MYTH workshop, I gained practical knowledge of digital logic design using TL-Verilog and Makerchip.

The major learning outcomes were:

1. **Makerchip IDE:** Understood the Editor, NAT-TLV, Log, Waveform, VIZ and Diagram sections.

2. **TL-Verilog:** Learned the basic syntax and how to describe hardware using pipeline stages.

3. **Combinational Logic:** Implemented basic logic gates, multiplexers, full adders and arithmetic circuits.

4. **Sequential Logic:** Understood counters, Fibonacci series and sequential calculators.

5. **Previous Cycle Values:** Learned the use of `>>1` and `>>2` to access previous pipeline values.

6. **Pipelining:** Understood how a large computation can be divided into multiple pipeline stages.

7. **Validity:** Learned how valid signals identify meaningful transactions in a pipeline.

8. **Retain:** Understood how `$retain` helps preserve values when a new valid transaction is unavailable.

9. **Two-Cycle Calculator:** Implemented a calculator using pipeline alignment, validity and alternate-cycle operation.

10. **Memory Operations:** Explored storing and recalling a value using a memory multiplexer.

## Conclusion

Day 3 provided a practical understanding of digital logic design and the fundamentals of RTL implementation using TL-Verilog.

Starting from basic logic gates, we progressed towards sequential circuits, pipelining, validity and memory operations.

These concepts form an important foundation for understanding processor architecture and implementing a RISC-V CPU in the upcoming workshop sessions.

---

## References

- Makerchip IDE: https://makerchip.com/
- TL-Verilog: https://www.tl-x.org/
- Redwood EDA: https://www.redwoodeda.com/
