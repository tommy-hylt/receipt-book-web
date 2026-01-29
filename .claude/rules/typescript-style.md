---
paths:
  - "src/**/*.{ts,tsx}"
---

# TypeScript Style Guide

## 1. Single Responsibility

- **One File, One Export**: Each file should contain exactly one component, interface, or function.
  - _Exception_: A component's `Props` interface or tightly coupled internal types may reside in the same file.

## 2. Self-Documenting Code

- **Refactor over Explain**: If logic requires explanation, refactor it into properly named functions or variables instead of adding comments.
- **Explicit Types**: Use TypeScript interfaces to document data structures rather than comments.

## 3. Inline Functions

- **Inline Functions**: Directly put code inside event handlers and component props. Do not name or declare functions that are used only once.
- **Anonymous Functions**: Prefer anonymous arrow functions for callbacks and one-offs.

## 4. Concise Logic

- **Immutability**: Avoid `let` and mutation. Use `const` and method chaining.
- **Functional Methods**: Prefer `.map`, `.filter`, `.reduce`, and `.find` over `for` loops.
- **Nullable Types**: Prefer `undefined` over `null` where possible.
- **Coalescing**: Use `??` for default values instead of `||` to respect falsy values like `0`.
- **Conciseness**: Use concise syntax (implicit returns) where possible.
- **Minimalism**: Avoid over-engineering. Use the simplest native solution.
