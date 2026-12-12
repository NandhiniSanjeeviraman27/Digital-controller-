# Digital Controller (Simulated) – Verilog

Task 01: Specify logic. A small digital controller verified in ModelSim against a supplied 16-case truth table. The data is a fictional practice case, not a client project.

## Specification
Inputs: `reset`, `enable`, `input_a`, `input_b`. Output: `y`.

**y = (NOT reset) AND enable AND input_a AND input_b**

The output is 1 only when enable, input_a and input_b are 1 and reset is 0. Reset overrides all other inputs.

## Truth table
| Case | reset | enable | input_a | input_b | y |
|---|---|---|---|---|---|
| T01–T07 | 0 | see CSV | | | 0 |
| T08 | 0 | 1 | 1 | 1 | **1** |
| T09–T16 | 1 | see CSV | | | 0 |

The full 16-row table is in `practice-data.csv` and in the report.

## Clock and reset assumptions
- Reset is active-high: reset = 1 forces y = 0.
- The design is combinational: no clock, no stored state.
- The supplied CSV is the complete specification (all 16 input combinations, once each).

## Constraints
- All inputs must be driven to a definite 0 or 1 (x and z are not valid inputs).
- Reset has priority over enable, input_a and input_b.

## Files
| File | Purpose |
|---|---|
| `controller_digital.v` | Design |
| `controller_tb.v` | Testbench for all 16 cases, with waveform |
| `controller_tt.v` | Testbench that prints the truth table |
| `controller_val_tb.v` | Validation cases V1–V5 (normal, missing input, rule violation) |
| `practice-data.csv` | Original supplied input (unchanged) |
| `data-dictionary.csv` | Original field definitions (unchanged) |
| `validation-template.csv` | Test record: expected, observed, evidence |
| `controller_op_waveform.PNG` | Waveform of the full run (0–160 ns) |
| `controller_tt.PNG` | Transcript showing the truth table results |
| `report` | Full report (PDF) |
| `CHANGES.md` | Explanation of changes |

## How to run (ModelSim)
```
vlib work
vlog controller_digital.v controller_tt.v
vsim work.truth_table_tb
run -all
```
For the waveform run:
```
vlog controller_digital.v controller_tb.v
vsim -voptargs=+acc work.controller_tb
add wave -radix binary /controller_tb/*
run -all
wave zoom full
```
For the validation cases:
```
vlog controller_digital.v controller_val_tb.v
vsim -voptargs=+acc work.controller_val_tb
run -all
```

## Results
- Truth table: 16 of 16 cases passed. y = 1 only for T08 (reset = 0, enable = 1, input_a = 1, input_b = 1).
- Validation cases: [fill in after running `controller_val_tb.v`]

![Truth table transcript](<img width="521" height="283" alt="controller_tt" src="https://github.com/user-attachments/assets/27fd2108-9540-4d71-9df7-8479a4ca8bd4" />
)
![Waveform](<img width="958" height="406" alt="controller_waveform" src="https://github.com/user-attachments/assets/d09be90f-e40a-4148-afb3-6031b13dd397" />
)

## Inputs and tools
Only the supplied `practice-data.csv` and `data-dictionary.csv` were used. Tool: ModelSim (Questa Starter Edition, free license). No credentials or personal data are included.

## Limitations
- Simulation only: not synthesized and not tested on hardware.
- No clock or timing behaviour is tested, because none is specified.
- Invalid inputs (x or z) are not rejected. The design passes unknown values to the output.
- Expected values in the testbenches were copied by hand from the CSV.
