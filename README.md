# Student Attendance Tracker

A student attendance system built from scratch with sorting algorithms and abstract data types, comparing their efficiency on 2,000 attendance records.

> Data Structures and Algorithms · BSc in Data Science, ISCTE · 2024/25 · Individual project

## What it does
- Sorts attendance records by date with two hand-written algorithms, **Insertion Sort** and **Merge Sort**, in ascending and descending order.
- Stores the sorted records in a **queue** (list-based ADT) that keeps chronological order, and in a **dictionary of lists** for fast lookup by student.
- Discusses the trade-offs between stacks and queues, and between the two sorting algorithms, for this problem.

## Key results
Merge Sort sorted the dataset in about **0.32 s**, against **6.6–7.6 s** for Insertion Sort, showing the difference between O(n log n) and O(n²) in practice.

## Repository structure
```
attendance_tracker.py   sorting algorithms, Queue ADT and attendance logic
report/relatorio.pdf    report (Portuguese)
```

## Tech stack
Python · pandas · NumPy · timeit
