# JSON Adult Filter Task

## Overview
This Harbor task requires the agent to read a JSON file from `/app/input.json`, filter users whose age is greater than or equal to 18, sort them by age in ascending order, and write the result to `/app/output.json`.

The goal of this task is to evaluate the agent's ability to:
- Read structured data
- Apply filtering logic
- Perform sorting
- Produce deterministic output

---

## Input
`/app/input.json`

Example format:
```json
[
  {"id": 1, "name": "A", "age": 15},
  {"id": 2, "name": "B", "age": 25},
  {"id": 3, "name": "C", "age": 18}
]