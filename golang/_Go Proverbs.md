# Go Proverbs

**Purpose:** Track Go proverbs (Rob Pike's talk) and whether they appear in the vault.

**Convention:** 
- ✅ = Proverb encountered and formatted in vault
- ⬜ = Not yet encountered or not applicable to vault scope

**Note:** This is a meta file for tracking only. No wikilinks to/from this file.

---

## The Proverbs

✅ Don't communicate by sharing memory, share memory by communicating.

✅ Concurrency is not parallelism.

✅ Channels orchestrate; mutexes serialize.

⬜ The bigger the interface, the weaker the abstraction.

✅ Make the zero value useful.

⬜ interface{} says nothing.

⬜ Gofmt's style is no one's favorite, yet gofmt is everyone's favorite.

⬜ A little copying is better than a little dependency.

⬜ Syscall must always be guarded with build tags.

⬜ Cgo must always be guarded with build tags.

⬜ Cgo is not Go.

⬜ With the unsafe package there are no guarantees.

⬜ Clear is better than clever.

⬜ Reflection is never clear.

⬜ Errors are values.

⬜ Don't just check errors, handle them gracefully.

⬜ Design the architecture, name the components, document the details.

⬜ Documentation is for users.

⬜ Don't panic.

---

## Update Workflow

When you encounter a proverb in vault content:
1. Format it with blockquote: `> **Go Proverb:** "Proverb text."`
2. Mark it ✅ in this file
3. Note which file(s) contain it (optional, for reference)

**Files containing proverbs:**
- Done Cancellation Pattern.md - "Don't communicate by sharing memory, share memory by communicating" (line 130, in "Why done channel is more idiomatic" section)
- Channels vs Mutex.md - "Don't communicate by sharing memory, share memory by communicating" (line 47, in "Go's Philosophy" section)
- Channels vs Mutex.md - "Channels orchestrate; mutexes serialize" (line 7, in "Core Difference" section)
- Sync Package.md - "Don't communicate by sharing memory, share memory by communicating" (line 7, in "Purpose and Philosophy" section)
- Zero Value Pattern.md - "Make the zero value useful" (line 7, in "Philosophy" section)
- Concurrency vs Parallelism.md - "Concurrency is not parallelism" (line 7, proverb section at top)
