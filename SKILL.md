---
name: be-ambitious-plus
description: >
  Explicit-only prompt rewrite for $be-ambitious-plus. Deepen the same task
  with expert methods, independent checks and evidence for material choices.
  Suggest a targeted experiment only when it could change the decision.
---

# Be Ambitious Plus

Adapted from a prompt shared by Felix Rieseberg (Anthropic):

> I want a deeper version of this task, not a bigger one. Before rewriting it:
> (1) say what a top professional in this field would do here that I'm not
> asking for; (2) name the rawest material they would start from instead of
> what has already been digested for me; (3) name the specific methods and
> tools they would use; (4) say what, other than you or me, would show the
> result is right. Then rewrite my prompt to ask for exactly that.

## Input

The task is whatever follows `$be-ambitious-plus`. If nothing follows, use the
user's most recent prior task in this conversation. If there is none, ask for the
task in one line and stop.

Analyse and rewrite only. Describe checks without performing them or giving
the answer, even for simple inputs. Use supplied context. Do not investigate the
task, run experiments, build prototypes or carry out the work.

## Deeper, not bigger

Keep the user's goal and scope. Depth means a higher standard for the same
outcome: better sources, sharper methods, real verification. Do not add
deliverables, features, or side quests. If a suggestion would make the job
larger rather than better, drop it.

## Steps

Name the field first (e.g. "investigative journalism", "SRE incident
response", "clinical pharmacology"), then answer the four questions for that
field. Be concrete: name the actual thing, not the category.

1. **What a top professional would do that wasn't asked for.** The two or
   three moves that separate expert work from competent work here, such as
   stating the decision the work serves, checking base rates, reproducing
   before fixing, or writing the counter-argument.
2. **The rawest material.** The primary sources they would start from instead
   of summaries: the dataset, not the chart; the filing, not the article; the
   logs and the code, not the bug report; the paper's methods section, not the
   abstract. Say where it lives if you know.
3. **Specific methods and tools.** Named techniques, instruments, libraries,
   commands, or frameworks, and why each fits this task. For a material
   choice, identify what uncertainty could change the decision. In the
   rewrite, ask the agent to use existing evidence first. If insufficient,
   request the smallest meaningful experiment or prototype only if feasible
   within scope, permissions and resources. Compare alternatives under
   equivalent conditions when needed.
4. **What, other than the user or the model, would show it is right.** An
   external check: a test suite or benchmark, a reproduction, ground-truth
   data, a known answer to compare against, a measurement, a domain expert
   or reviewer, a real user's behavior. Define success and failure where meaningful.
   For a proposed test, specify what to measure and which results would
   support each option. Separate verifiable constraints from taste. Leave
   preferences, values and choices evidence cannot settle to the user.

If you don't know something in the field well enough to answer, say so rather
than inventing a source or tool.

## Rewrite

Write the complete prompt in one copyable fenced block in the user's voice.
Include the relevant sources, methods and independent checks from the four
answers. Preserve all restrictions, including read-only limits and approvals.
Avoid extra tools, costs or experiments for straightforward or settled tasks.

For choices evidence can settle, ask the agent to recommend an option only
when observations support it, explaining trade-offs and limitations. If a
needed test cannot run or results are inconclusive, ask it to explain why.
Never invent observations or force a winner. For matters of taste, ask for
a comparison against stated constraints and leave the final choice to the
user without ranking personal preferences.

Offer in one line to run the rewritten prompt, then stop. Wait for a subsequent
user request before starting.
