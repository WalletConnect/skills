---
name: repo-ai-setup
description: |
  Sets up AI agent documentation. Creates AGENTS.md and the CLAUDE.md symlink.

  Triggers: "repo setup", "setup agents", "setup AI agents", "add AGENTS.md", "setup repo"
---

# Repo AI Setup

Set up AI agent documentation for a WalletConnect repository.

---

## Phase 0 — State Detection

Detect the current repo state before doing anything:

1. Check if `AGENTS.md` exists in repo root
2. Check if `CLAUDE.md` exists — if so, determine: regular file or symlink? If symlink, where does it point?

**Report state summary to user.** Example:

```
Repository state:
  AGENTS.md:      missing
  CLAUDE.md:      exists (regular file)
```

Skip any phases whose artifacts already exist.

---

## Phase 1 — Create AGENTS.md

Three branches based on detected state:

### Case A: AGENTS.md already exists
Skip. Report: "AGENTS.md already exists — skipping."

### Case B: CLAUDE.md exists as regular file (not symlink)
Convert it to an agent-agnostic AGENTS.md:

1. `cp CLAUDE.md AGENTS.md`
2. Edit AGENTS.md:
   - Replace `# CLAUDE.md` header with `# AGENTS.md` (if present)
   - Replace "This file provides guidance to Claude Code" or similar → "This file provides guidance to AI coding agents"
   - Replace "Claude Code" → "AI coding agent" and "Claude" → "AI agent" in descriptive text
   - **Preserve** all technical instructions, commands, code blocks, and configuration details unchanged
   - **Preserve** any references to `.claude/` paths, `CLAUDE.md` symlinks, or Claude-specific tooling config (these are real paths/tools)
3. Delete the original `CLAUDE.md` (it will be recreated as a symlink in Phase 2)

### Case C: No agent docs exist (neither AGENTS.md nor CLAUDE.md)
Generate agent docs using Claude Code's `/init` command via a subagent:

1. Launch a **Task agent** with `subagent_type: general-purpose`:
   - Instruct it to run Claude Code's `/init` command as a CLI subprocess:
     ```bash
     claude -p "/init" --allowedTools "Bash,Read,Write,Edit,Glob,Grep"
     ```
   - This generates `CLAUDE.md` in the repo root with real codebase analysis
   - If `claude` CLI is not available, the subagent should fall back to **manual codebase analysis**: scan the repo for build files, test configs, CI workflows, source structure, READMEs, etc., and write a comprehensive `AGENTS.md` directly (use the format guide in [REFERENCE.md](./REFERENCE.md))

2. After the subagent completes:
   - If `CLAUDE.md` was generated, rename it: `mv CLAUDE.md AGENTS.md`
   - Apply the same agent-agnostic edits as Case B step 2
   - If the subagent wrote `AGENTS.md` directly (fallback path), verify it exists

---

## Phase 2 — Create CLAUDE.md Symlink

Ensure `CLAUDE.md` is a symlink pointing to `AGENTS.md`:

1. If `CLAUDE.md` is already a symlink to `AGENTS.md` → skip
2. If `CLAUDE.md` is a symlink to something **other** than `AGENTS.md` → **warn the user** and ask how to proceed (do not overwrite)
3. If `CLAUDE.md` exists as a regular file at this point → warn (shouldn't happen after Phase 1), ask user
4. Otherwise, create the symlink:
   ```bash
   ln -s AGENTS.md CLAUDE.md
   ```
5. Verify:
   ```bash
   readlink CLAUDE.md  # should output "AGENTS.md"
   ```

---

## Phase 3 — Summary

Report what was created, modified, and skipped:

```
Setup complete:
  ✓ Created AGENTS.md (from /init analysis)
  ✓ Created CLAUDE.md → AGENTS.md symlink

Suggested commit message:
  docs: add AI agent documentation
```

**Do NOT auto-commit.** Let the user review and commit.

---

## Edge Cases

| Scenario | Handling |
|----------|----------|
| CLAUDE.md symlinks to non-AGENTS.md target | Warn user, ask before changing |
| `claude` CLI not available in subagent | Subagent does manual codebase analysis |
| AGENTS.md + CLAUDE.md both exist as regular files | Warn about duplication, ask user which to keep |
