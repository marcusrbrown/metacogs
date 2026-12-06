---
'metacogs': patch
---

The OpenCode v2 adapter now closes a skill's frontmatter only at a `---` line by itself. A line such as `---x` no longer ends the block early.
