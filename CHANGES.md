# Changes

## Original input
- `practice-data.csv` and `data-dictionary.csv` are the supplied files, **unchanged**.
- The file has 16 records with the fields case_id, reset, enable, input_a, input_b and expected_output. No values were missing, and nothing was replaced or filled in.

## Working files
- `controller_digital.v`: design written from the truth table (y = ~reset & enable & input_a & input_b).
- `controller_tb.v` and `controller_tt.v`: testbenches. The expected values were copied by hand from the CSV (only case T08 is 1).
- `controller_val_tb.v`: validation cases V1 to V5.

## Additions made by me (not in the supplied input)
- Assumptions: reset is active-high, and the design is combinational with no clock.
- Constraint: all inputs must be driven to a definite 0 or 1.
- Validation cases: two normal cases (V1, V2), two missing-input cases (V3, V4) and one constraint-violation case (V5).
- Evidence screenshots: the waveform and the Transcript output. Local file paths were cropped out of the screenshots.

## Results
- Truth table: 16 of 16 cases passed.
- Validation cases: [fill in after running controller_val_tb.v]

## Not done
- No synthesis and no hardware testing. Simulation only.