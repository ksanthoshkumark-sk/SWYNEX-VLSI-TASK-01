SWYNEX VLSI DESIGN INTERNSHIP

Task 01: Specify Logic

1. Project Overview

This task implements and validates a simple digital controller logic using the supplied synthetic practice dataset.

2. Tools Used

- Microsoft Excel: Truth table and validation records.
- EDA Playground: Verilog/SystemVerilog simulation.
- Icarus Verilog: Simulation tool.

3. Logic Specification

The output logic is:

Y = Reset' . Enable . A . B

The logic was inferred from the supplied practice data.

4. Assumptions

- Inputs are treated as binary values (0 or 1).
- When Reset = 1, the output is 0 in the observed practice data.
- When Enable = 0, the output is 0.
- The task does not specify a clock signal or clock edge. The implemented logic is combinational, so no clock is used.
- Missing-input handling is treated as a validation assumption and is not specified in the original task.

5. Validation

Three test cases were considered:

- T01: Normal input condition.
- T02: Missing input condition.
- T03: Invalid input condition (A = 2).

Observed results and evidence are recorded in the validation sheet. T02 remains pending until missing-input handling is properly validated.

6. Limitations

- The logic is based on the supplied practice dataset.
- Clock timing and sequential behavior are not specified.
- Missing-input handling requires separate validation.

7. Deliverables

- Truth table
- Validation records
- Simulation output screenshot
- Original and working input files

8. Workflow

Original CSV files ? Data inspection ? Truth table ? Verilog design ? Testbench simulation ? Validation evidence ? Final submission.
