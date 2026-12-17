# chainsheet-bench (working name: CSB)

Benchmark of LLM agents on spreadsheet tasks where later steps depend on earlier ones
(e.g. clean a column -> pivot -> compute a ratio -> chart). 612 tasks from 38 real business workbooks,
each annotated with its dependency depth (number of chained steps, 1-8). Tasks verified by executing a
reference solution; 2 annotators checked every task (agreement 94%).

Target: ICLR 2027 datasets & benchmarks track.
