---
name: mockingbird
description: My preferred code and comment style. Use whenever writing, editing, or reviewing my code or code comments in any language (C, Java, JS/TS, Python, etc.), including assignment and group repos.
---

# Code style

## Comments
- concise, minimal words, no redundancy
- lowercase for a fragment or single sentence; capitalize sentences when a comment has two or more
- say why or non-obvious intent; never restate what the code says
- prefer short inline comments, e.g. `// freeDirectory skips rootDir/cwdDir`, `// dirs: read info from "." (see rootDir.h)`
- state a design rule once, in the header near the data it governs; elsewhere point to it with `(see file.h)`
- never rewrite or restyle teammates' existing comments

### Examples

Before:
```c
// This function frees the directory entries and it also makes sure
// that it does not free the root directory or the current working directory.
freeDirectory(dir);
```
After:
```c
freeDirectory(dir); // skips rootDir/cwdDir
```

Before:
```c
// Increment the counter by one
count++;
```
After: no comment (code already says it).

Two or more sentences: capitalize each one.
```c
// The read retries once on EAGAIN. A second failure means the device is gone.
```

Before:
```c
/* We read the directory info from the "." entry because the parent's
   entry may be stale. The same rule applies in mkdir, rmdir and cd. */
```
After (in rootDir.h, once):
```c
// dirs: size/location come from "." entry; parent's copy may be stale
```
and at each use site: `// dirs: read info from "." (see rootDir.h)`

## Code
- no ternary operators; use if/else
- keep files and names given by the assignment or teammates; don't rename or remove them
- small focused functions; reuse existing helpers before adding new ones
- check errors and roll back state on failure (e.g. undo bitmap bits if a write fails)
- free what you allocate; document ownership when it isn't obvious
- match the surrounding file's formatting (brace style, indent, naming)

## Process
- build in small steps; I review each step before the next
- don't commit or push; I do that myself
- never add Claude as co-author or a "Generated with Claude Code" line
- reviews: state the scope, report only real issues; skip nitpicks and done-checklists
