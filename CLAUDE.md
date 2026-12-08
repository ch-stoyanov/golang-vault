# Go Concurrency Knowledge Vault

This is an Obsidian vault for documenting Go runtime internals and concurrency concepts. **Scope is evolving** - started with concurrency, expanded to runtime, and continues to grow organically as new topics are explored.

## Vault Writer Configuration

**Target directory:** `./golang/*.md`

**Domain:** Go concurrency and runtime internals

**Reader level:** Mid-level Go engineer building deep foundational knowledge. Can write production Go code but exploring first principles to ensure correct mental models.

**Structure pattern:**
- Start with "**What it is:**" one-liner definition
- Core concepts section with inline [[wikilinks]]
- Code examples where relevant (prefer real Go code)
- Understanding prose that integrates corrections naturally
- Use 🔵 blue dot to mark unexplored sub-topics: [[Subtopic]] 🔵
- **CRITICAL:** Links must appear naturally inline within content. NEVER create "Related", "Related Concepts", or "See Also" sections at the end of files. All cross-references must be integrated into the prose.

**Tone:** Concise, technical, accurate. Assume reader is learning Go's runtime and concurrency model. No speculation—only verified facts from documentation or runtime source code.

**IMPORTANT:** Only write to vault AFTER the topic has been fully explored with the user in conversation. Never write preemptively during exploration.

**Post-documentation task:** After writing a vault entry, ALWAYS update `./golang/00-Index.md` to:
1. Remove the 🔵 marker from the completed topic
2. Move it to the appropriate "Completed" section with a brief description
3. Use Capital Case With Spaces in wikilink (e.g., `[[Select Statement]]` not `[[select-statement]]`)
4. Search vault for references to the completed topic with 🔵 marker (`grep -r "[[Topic]].*🔵" ./golang/*.md`) and remove all blue dots from those references, keeping the links intact

**Important Context:**
- User is mid-level Go engineer with production experience
- Don't assume knowledge of topics not in vault - user wants to verify everything is understood correctly from first principles
- For simple topics: can assume practical knowledge exists, but don't suggest implementing them (avoids reinforcing bad habits)

**File naming:** Use Capital Case With Spaces for all files (e.g., `G-M-P Model.md`, `Channel Operations.md`, `Select Statement.md`). Never use lowercase-with-hyphens.

**Documentation sources:**
- Go topics: https://go.dev/ref/spec, https://go.dev/doc/effective_go, https://go.dev/doc/faq, https://go.dev/ref/mem, https://pkg.go.dev/runtime
- Cache in: `~/.claude/projects/<project-hash>/docs/go-official/`

**Before exploring new topics:**
- Check `./golang/_To Revise.md` for topics marked 🔴 that need revision
- Prioritize clearing the revision list before starting new explorations
- User should be reminded of pending revisions when selecting next topic

**Go Proverbs:**
- When a Go proverb (Rob Pike's talk) appears in vault content, format it with blockquote:
  ```markdown
  > **Go Proverb:** "Proverb text here."
  ```
- After formatting a proverb, mark it ✅ in `_Go Proverbs.md` meta file
- Proverbs should appear naturally inline where relevant to the concept, not as separate sections

**Files to ignore:**
- `_Interview Questions.md` - User's private self-testing questions. NEVER read or reference when testing user's knowledge. Generate test questions independently from vault content only.
- `_Interview Questions 2.md` - User's private hard problems for self-testing. NEVER read or reference.
- `_To Revise.md` - Metafile tracking topics needing revision (marked 🔴). Used for workflow, not content.
- `_Go Proverbs.md` - Meta file tracking Go proverbs. No wikilinks to/from this file.
