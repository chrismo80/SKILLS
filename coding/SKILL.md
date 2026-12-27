---
name: coding
description: Use when coding.
---

# Coding

Clear file and folder structure keeps code quick to read, extend and change.

1. **File size:** Keep source files below 500 lines. When a file exceeds this limit, analyze its contents for independent responsibilities, hidden submodules, and cohesive groups of functionality. Extract them into appropriately named files and subdirectories. Do not split code arbitrarily; preserve logical cohesion.

2. **Directory size:** Keep directories below 20 files. When a directory exceeds this limit, group its files by shared purpose or responsibility and move cohesive groups into appropriately named subdirectories. Look for natural categories among the files rather than arbitrary splits, and keep related files together.

3. **Directory structure:** Organize files into meaningful subdirectories based on functionality or responsibility. Avoid large flat directories. When existing directories accumulate unrelated modules, identify their natural boundaries and reorganize them into a clear hierarchy.