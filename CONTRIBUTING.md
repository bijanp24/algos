# Contributing

Use this guide whenever adding a new question to the repo. Consistency is the goal — every question should feel like it came from the same author.

---

## Step 1 — Pick the right category

Place the question in the most specific applicable folder:

```
arrays-and-strings/
linked-lists/
trees-and-graphs/
dynamic-programming/
sorting-and-searching/
recursion-and-backtracking/
system-design/
```

If a question legitimately spans two categories (e.g. BFS on a grid which is also an array problem), place it in the **dominant** category and note the secondary topic in the `README.md` tags.

---

## Step 2 — Name the folder

Use `kebab-case`. Be descriptive but concise.

```
✅ two-sum
✅ longest-substring-without-repeating
❌ problem1
❌ twoSum
```

---

## Step 3 — Create the four files

### `README.md` — Problem Statement

Use the [question template](./templates/question_template.md). Every section is required:

- Title, difficulty, tags
- Problem statement (clear, self-contained)
- Constraints
- Examples (at least 2, including an edge case)
- Hints (optional, but helpful — use a `<details>` block so they're hidden by default)

### `solution.pseudo` — Pseudocode + Analysis

Use the [solution template](./templates/solution_template.md).

Rules for pseudocode:
- Language-agnostic. No Python-specific syntax. No JS arrow functions.
- Use `FUNCTION`, `FOR`, `IF`, `RETURN`, `WHILE`, `ARRAY`, `MAP`, `SET`, `QUEUE`, `STACK`
- Indent with 2 spaces
- Every solution MUST include Time Complexity and Space Complexity with a written explanation

### `solution.py` — Python

- Python 3.10+
- Type hints on all function signatures
- Include a `# --- complexity ---` comment block at the top of each solution function
- No external libraries (standard library only)

### `solution.ts` — TypeScript

- Strict mode compatible
- Explicit return types on all functions
- Include a `// --- complexity ---` comment block at the top of each solution function

### `solution.cpp` — C++

- C++17 or later
- Use STL freely (`unordered_map`, `priority_queue`, `vector`, etc.)
- Include a `// --- complexity ---` comment block at the top of each solution function
- Compile-clean with `g++ -std=c++17 -Wall`

---

## Step 4 — Update the index

Add the question to the index table in the root `README.md` under the appropriate category section.

Format:
```
| [Two Sum](./questions/arrays-and-strings/two-sum/) | 🟢 Easy | Hash Map, Arrays |
```

---

## Complexity Notation Reference

| Notation | Meaning |
|----------|---------|
| O(1) | Constant |
| O(log n) | Logarithmic |
| O(n) | Linear |
| O(n log n) | Linearithmic |
| O(n²) | Quadratic |
| O(2ⁿ) | Exponential |
| O(n!) | Factorial |

Always state complexity in terms of the relevant input variable. If there are multiple inputs (e.g. `m` and `n`), define each one.
