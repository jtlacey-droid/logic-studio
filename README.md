# Logic Studio — Digital Logic Simulator

An educational Java desktop application for studying combinational digital logic. The project connects programming with topics from computer engineering, including Boolean algebra, logic gates and truth tables.

## Features

- Explore AND, OR, NOT, NAND, NOR, XOR and XNOR gates.
- Toggle binary inputs and observe the live output and circuit diagram.
- Generate truth tables for Boolean expressions using up to four variables (A, B, C and D).
- Try built-in half-adder, full-adder carry and De Morgan examples.
- Export generated expression truth tables to CSV.
- Convert decimal, binary, and hexadecimal values at 4, 8, 16, or 32 bits, including two’s complement.
- Add, subtract, and apply bitwise AND, OR, and XOR with overflow detection.
- Simulate 2:1 and 4:1 multiplexers with live select lines.
- Build up to eight connected logic gates using selectable input wires and generate a complete four-input truth table.
- View an automatically arranged live wiring diagram with green HIGH and gray LOW signals.
- Save and load circuits with a versioned, validated `.logic` file format, including input states and the selected output.
- Use a modern, dependency-free Swing theme with flat controls and navigation.
- Validate expressions and highlight the current input combination.

## Run in IntelliJ IDEA

1. Install a Java Development Kit (JDK) 17 or newer.
2. Extract or clone the repository.
3. Open the `logic-studio` folder in IntelliJ IDEA as a project.
4. Select a JDK in Project Structure if prompted.
5. If `src` is not marked as a source folder, right-click it and choose **Mark Directory as > Sources Root**.
6. Open `src/Main.java` and click the green Run arrow next to `main`.

No external libraries or JavaFX setup are needed.

## Run from a terminal

From the project root, with a JDK installed:

```
javac -d out src/*.java
java -cp out Main
```

In Windows PowerShell, if the wildcard is not accepted:

```powershell
javac -d out (Get-ChildItem src/*.java).FullName
java -cp out Main
```

## Expression syntax

| Symbol | Meaning |
| --- | --- |
| `!` | NOT |
| `&` | AND |
| `^` | XOR |
| `\|` | OR |

Operators are evaluated in the order listed above (highest to lowest precedence). Parentheses override precedence. Variables A–D and constants 0 and 1 are supported.

Examples:

- Half-adder sum: `A ^ B`
- Half-adder carry: `A & B`
- Full-adder carry: `(A & B) | (C & (A ^ B))`

## Project structure

| File | Purpose |
| --- | --- |
| `Main.java` | Starts the desktop application |
| `Gate.java` | Defines logic gates and their behavior |
| `BooleanExpression.java` | Parses expressions, builds expression trees and calculates truth tables |
| `LogicStudio.java` | Swing interface, circuit visualization and CSV export |
| `LogicTests.java` | Automated tests for logic and validation |
| `DigitalTools.java` | Binary arithmetic, MUX selection and connected-gate circuit model |
| `EngineeringPanels.java` | Binary, MUX and circuit-builder tabs |
| `EngineeringTests.java` | Additional calculation and Swing panel tests |
| `StudioTheme.java` | Flat Swing buttons, toggles and navigation |
| `CircuitDiagram.java` | Live automatic schematic layout and wiring |
| `CircuitFiles.java` | Validated circuit file persistence |
| `FinalTests.java` | Save/load, validation, rendering, and theme tests |

## Automated tests

Run `LogicTests.java` in IntelliJ, or compile and run:

```
java -cp out LogicTests
java -cp out EngineeringTests
java -cp out FinalTests
```

The tests cover gate outputs, expression precedence, invalid syntax, truth-table ordering, binary arithmetic, overflow, MUX selection, connected circuits and Swing panel interactions. Together with the final file-format and rendering tests they contain 105 checks.

## Scope

This is a software simulator of combinational logic, not an electrical circuit simulator. It does not model voltage, timing delays, sequential circuits or hardware behavior. The circuit builder connects gates via input selectors (not drag-and-drop) and shows a live block schematic, gate list and the selected output’s truth table. Large diagrams are scrollable. Gate inputs must refer to external inputs, constants, or earlier gates, so feedback loops are not supported.

## Future improvements

Drag-and-drop schematic editing, circuit saving/loading, and sequential logic simulation.

## Try the circuit builder

1. Choose a gate and its inputs, then click **Add gate**.
2. Connect the output of an earlier gate (G1, G2, etc.) to a new gate.
3. Select the circuit output and toggle A, B, C, or D.
4. The table updates instantly. Try the half-adder and full-adder carry presets.

The binary calculator treats nonnegative decimal inputs as unsigned bit patterns and negative decimal inputs as signed values; both signed and unsigned results are displayed. Arithmetic wraps to the selected bit width and flags overflow/borrow.

## Save and load circuits

In Circuit Builder, click **Save circuit** and choose a file ending in `.logic`. Use **Load circuit** to reopen it. The program validates the file before replacing the current circuit. The file stores gate types and connections, the four input bits, and the selected output. Example files are in `examples/`.
