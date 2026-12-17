Prior spreadsheet benchmarks (cite all, be honest about overlap):
- SheetCopilot (Li et al. 2023): 221 tasks, mostly single-step or 2-step, synthetic workbooks.
- SpreadsheetBench (Ma et al. 2024): 912 real questions from forums, mostly single-step manipulation.
- InstructExcel (Payan et al. 2023): Office scripts, single instruction.
None of these controls or reports dependency depth. We are NOT the first spreadsheet benchmark, and not the
first with real workbooks (SpreadsheetBench uses real ones).
Main finding we want to push: success collapses with depth, and the cause is state drift, not formula knowledge
(oracle state experiment).
