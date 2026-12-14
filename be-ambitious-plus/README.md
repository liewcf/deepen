# Be Ambitious Plus

An explicit Codex rewrite of [Be ambitious](https://github.com/DannyMac180/skills/tree/main/be-ambitious)
from [Attention Heads](https://www.attentionheads.ai/), adapted from a prompt
shared by Felix Rieseberg (Anthropic). See the [MIT licence](../LICENSE).

The skill names the field, expert approach, primary sources, methods and
independent checks. It returns one copyable prompt and waits for you to ask
before running it.

Inspired by [Sharpen](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md),
the prompt asks the future agent to use existing evidence first. Only a
material open question warrants a small, permitted test. Taste stays with you.

## Install and invoke

Copy only the `be-ambitious-plus` directory from the approved `custom` commit
into your Codex user skills directory. Invoke it explicitly in Codex.

```text
$be-ambitious-plus Which local CSV parser is faster without changing the output?
```

```text
$be-ambitious-plus Find out why checkout slowed down using only the supplied logs. Read-only.
```
