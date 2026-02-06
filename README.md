# Gilded-Rose-Refactoring-Kata (Python)

This repository contains my Python implementation of the **Gilded Rose Refactoring Kata**, a well-known programming exercise focused on refactoring legacy code while preserving existing behavior.

The goal of the kata is to improve **readability, maintainability, and extensibility** of an existing codebase without modifying the original `Item` class or breaking any business rules.

---

## About the Kata

The Gilded Rose is a small inventory management system that updates the **quality** and **sell-by date** of various items each day. While the rules themselves are simple, the original code is intentionally written with deeply nested conditionals and poor structure to simulate a real-world legacy system.

This exercise emphasises:

- Refactoring safely using tests
- Understanding and preserving existing behavior
- Replacing complex conditionals with cleaner design
- Applying object-oriented principles and patterns

---

## Item Rules Overview

Each item type follows specific rules:

- **Normal items**
  - Quality decreases by 1 each day
  - Quality decreases twice as fast after the sell-by date
- **Aged Brie**
  - Quality increases as it ages
- **Sulfuras**
  - Legendary item, never decreases in quality
  - Never has to be sold
- **Backstage passes**
  - Quality increases as the sell-by date approaches
  - Quality drops to 0 after the concert

Quality is always kept between **0 and 50**, except for Sulfuras.

---

## Implementation Details

- Language: **Python**
- The original `Item` class remains unchanged
- Refactoring focuses on:
  - Improving readability
  - Reducing conditional complexity
  - Making the system easy to extend with new item types
- Design approaches may include:
  - Polymorphism
  - Strategy pattern
  - Clear separation of responsibilities

---

## Testing

Tests are used to ensure that refactoring does **not change existing behavior**.  
They act as a safety net while restructuring the code.

---

## Lessons Learned

- **Tests enable fearless refactoring**  
  Having reliable tests made it possible to restructure the code confidently while ensuring that existing behavior remained unchanged.

- **Legacy code often reflects business complexity, not poor intent**  
  What initially appears as “bad code” usually encodes many subtle rules. Understanding those rules is essential before attempting improvements.

- **Polymorphism reduces conditional complexity**  
  Replacing large conditional blocks with item-specific behavior resulted in clearer, more maintainable code.

- **Design for extension, not modification**  
  The refactored structure makes it easier to introduce new item types without changing existing logic, reducing the risk of regressions.

- **Small, incremental changes are safer than large rewrites**  
  Refactoring in small steps helped keep the system stable and made it easier to reason about each change.


To run the tests:

```bash
python -m unittest test_gilded_rose.py

