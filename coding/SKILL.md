---
name: code-structure
description: Use when coding.
---

# Coding

Clear file and folder structure keeps code quick to read, extend and change.

1. **A file holds one unit.** Give each function, method, class or module its own file. When a file crosses 1000
   lines, assume a unit is hidden inside and start looking for what to extract. Split by responsibility, not line count.

2. **Folders show the hierarchy.** Group similar files in folders and subfolders; never leave a growing directory flat.
   General units sit high in the tree, detailed ones deeper, in the deepest folder that still describes them.
