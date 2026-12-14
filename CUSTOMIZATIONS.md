# Maintaining Be Ambitious Plus

## Provenance

- [Be ambitious](https://github.com/DannyMac180/skills/blob/main/be-ambitious/SKILL.md)
  at [d31bdc9679ff2e51677981c2d6781cf53669a4f0](https://github.com/DannyMac180/skills/tree/d31bdc9679ff2e51677981c2d6781cf53669a4f0/be-ambitious).
  Last change to that directory was `6ac2463d48e83bc68310cb305c3c3e7f59d80b0e`.
- [Sharpen](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md)
  at [0a7e681e52d45436846fd182ca728e7d5b5f7435](https://github.com/cursor/plugins/blob/0a7e681e52d45436846fd182ca728e7d5b5f7435/pstack/skills/sharpen/SKILL.md).
  Last file change was `bf0c7cd80abdbf7fe47b634978a7d1b4071f71a7`.
  Only the idea of testing consequential choices was adapted.

Original starting baseline (permanent) — `d31bdc9679ff2e51677981c2d6781cf53669a4f0`

Last reviewed upstream commit — `d31bdc9679ff2e51677981c2d6781cf53669a4f0`

## Preserve

This standalone repository contains one skill lineage. `main` holds the
original `be-ambitious/` bundle and MIT licence. Extracted commits have new
IDs and record their source SHAs. `custom` holds `be-ambitious-plus/` instead.
Updating the reference branch never updates Plus or its installation.
Preserve attribution and the MIT licence on both branches.

- Explicit `$be-ambitious-plus` only, with implicit invocation disabled.
- Keep input fallback, the field and four expert questions, primary sources,
  concrete methods, honest unknowns and independent verification.
- Preserve the user's voice, goal, scope, read-only limits and approvals.
  Return one fenced prompt and a one-line offer. Wait for a new request.
- Only the future agent may investigate or test. Use sufficient evidence
  first, then the smallest feasible test for material uncertainty. Compare
  fairly, define measurements and decision criteria, explain observed
  trade-offs and limits, and leave inconclusive or subjective choices open.

## Review without applying

1. Check remotes, branch tips, worktrees and local changes. In a fresh
   temporary location outside this checkout, fetch upstream with
   `git clone --bare --single-branch --branch main --filter=blob:none https://github.com/DannyMac180/skills.git "$SOURCE_DIR"`.
   Run step 2 inside that bare repository. Set `HEAD_TO_REVIEW=$(git rev-parse main)`.
   Keep the full upstream history out of this standalone repository.
2. Set BASE to the last reviewed SHA above. Inspect history and the entire
   bundle with `git log "$BASE..$HEAD_TO_REVIEW" -- be-ambitious/` and
   `git diff "$BASE" "$HEAD_TO_REVIEW" -- be-ambitious/`. Check licence and
   repository instruction changes too. Stop for unexpected history divergence.
3. Back in the standalone repository, compare those changes with `custom:be-ambitious-plus`. Explain what to
   adopt, what is covered, conflicts and intentional skips.
4. Create a fresh detached review worktree from the verified approved tip
   with `git worktree add --detach "$REVIEW_DIR" custom`. Edit only that
   worktree. Leave both branches and the installation untouched.
5. Check YAML, naming and bundle structure. Run synthetic rewrite-only cases
   for a useful comparison, taste, read-only diagnosis, sufficient evidence
   and a blocked experiment. Check scope, evidence, verification, output and
   stopping behavior. Never run the example tasks.
6. Show the full proposed diff including new files, complete proposed
   SKILL.md, validation results, limitations and effects on custom behavior.
   Wait for explicit owner approval before applying to custom, committing,
   pushing or installing. Never automate replacement.
7. Once resolved with approval, record accepted and intentionally skipped
   changes and reasons here. Advance only the last reviewed SHA to the
   reviewed tip, even for a skip-only review. Preserve the starting SHA.
   Recheck tips and apply only approved actions. Verify each resulting copy.
