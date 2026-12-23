# Expense Tracker — C++ Console Project

By [Gautam Mishra](https://www.linkedin.com/in/gautam-mishra-pm/) · MCA (AI & ML), Chandigarh University

## What this is

A C++ console expense tracker (`main.cpp`) with simple file-based storage (`data.txt`) — an early coursework project and the seed of the personal-finance thread that later became [SpendSmart](https://github.com/gautam7003/spendsmart).

## Why I built it

The product problem is the same at every scale: people cannot manage spending they cannot see. Starting with a console tool forced the core questions first — what is an expense record, how is it stored, how is it retrieved — before any interface polish.

## What I learnt

- File handling and persistence in C++
- Structuring a small program around a clear data model
- That the hard part of finance tools is consistent logging, which later shaped SpendSmart's budget alerts

## Run it

```bash
g++ main.cpp -o expense-tracker
./expense-tracker
```
