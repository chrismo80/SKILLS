---
name: coding
description: Use when coding.
---

# Coding

Clear file and folder structure keeps code quick to read, extend and change.

1. **File size:** Keep source files below 500 lines. When a file exceeds this limit, analyze its contents for independent responsibilities, hidden submodules, and cohesive groups of functionality. Extract them into appropriately named files and subdirectories. Do not split code arbitrarily; preserve logical cohesion.

2. **Directory structure:** Organize files into meaningful subdirectories based on functionality or responsibility. Avoid large flat directories. When existing directories accumulate unrelated modules, identify their natural boundaries and reorganize them into a clear hierarchy.