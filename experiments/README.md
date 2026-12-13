# Experiments — proposed roadmap

**Status: planned, not conducted. No experimental results are available.**

## Research question

How does a specification-driven workflow change the effort and quality of AI-assisted software delivery compared with an exploratory prompt-based workflow and a manual baseline?

## Proposed design

- Use equivalent tasks, starting repositories and acceptance tests across conditions.
- A: manual development without generative AI.
- B: exploratory prompting with a coding agent, without a prescribed persistent specification workflow.
- C: the same coding agent and model, using a versioned specification, plan and task list.
- Record model/tool versions, environment, task order, prior familiarity and all manual intervention.
- Use repeated runs and randomized or counterbalanced task order where feasible; separate tasks or developers to reduce learning effects.
- Evaluate with independent acceptance tests and a common quality rubric.

## Candidate measurements

Elapsed time to accepted delivery; human effort by activity; acceptance test pass rate; defects; cognitive complexity; test coverage; rework; token consumption and cost; requirements traceability. Keep quality and time measurements separate. Any small single-developer experiment should be reported as exploratory, not a generalizable causal finding.
