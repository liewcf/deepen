# Be Ambitious Plus

A Codex skill that rewrites your prompt while keeping your goal, scope and
voice. It explains what an expert would do, which primary sources and methods
to use, and how to check the result independently. You get one copyable
prompt. The skill waits for you to ask before doing the work.

## Install

Download the [main branch ZIP](https://github.com/liewcf/be-ambitious-plus/archive/refs/heads/main.zip).
Extract it, rename the folder to `be-ambitious-plus` and place it in
`~/.agents/skills/`. The file `~/.agents/skills/be-ambitious-plus/SKILL.md`
should now exist. Open a new Codex session.

## Use

Invoke the skill explicitly with `$be-ambitious-plus`.

```text
$be-ambitious-plus Which local CSV parser is faster without changing the output?
```

```text
$be-ambitious-plus Find out why checkout slowed down using only the supplied logs. Read-only.
```

## What Plus adds

The rewritten prompt asks the agent to use existing evidence first. If an
important choice remains open, it asks for the smallest permitted test that
could settle it. For the CSV example, that means checking identical output
and comparing timings on the same files. For the log review, the agent must
stay within the supplied evidence.

Recommendations depend on observed results. The agent should explain
trade-offs, missing evidence and inconclusive results. You decide matters
of taste.

## Credits

- [Be ambitious](https://github.com/DannyMac180/skills/tree/d31bdc9679ff2e51677981c2d6781cf53669a4f0/be-ambitious)
  by Dan McAteer at [Attention Heads](https://www.attentionheads.ai/) provided
  the four questions and rewrite format, adapted from a prompt shared by
  Felix Rieseberg (Anthropic). See the [MIT licence](LICENSE).
- [Sharpen](https://github.com/cursor/plugins/blob/0a7e681e52d45436846fd182ca728e7d5b5f7435/pstack/skills/sharpen/SKILL.md)
  from Cursor's pstack inspired the guidance on experiments and personal choices.

The credit links pin the original source revisions. Last reviewed
`DannyMac180/skills` commit — `d31bdc9679ff2e51677981c2d6781cf53669a4f0`.

## Reviewing upstream changes

1. Fetch upstream in a separate checkout. Compare the full `be-ambitious/`
   directory from the last reviewed commit to the latest upstream `main`.
   Identify improvements, overlap, conflicts and changes to skip.
2. Prepare proposals in a detached worktree of this repository. Check
   explicit invocation and rewrite-only behaviour for a useful experiment,
   personal taste, read-only work, sufficient evidence and a blocked test.
3. Show the diff, complete proposed `SKILL.md`, test results and effects on
   Plus. Wait for owner approval before applying, committing, pushing or
   installing. Record accepted and skipped changes in the commit message.
   Update the last reviewed commit and keep the original credit links fixed.
