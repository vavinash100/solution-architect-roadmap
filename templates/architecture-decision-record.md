# ADR <number>: <decision in one sentence>

- **Status:** Proposed | Accepted | Replaced by ADR <number>
- **Date:** <YYYY-MM-DD>
- **Decided by:** <names or roles>

## Context
<What forces this decision now? Facts, limits and deadlines. Two or three sentences.>

## Options
| Option | Good | Bad |
|---|---|---|
| <A> | <...> | <...> |
| <B> | <...> | <...> |
| Do nothing | <...> | <...> |

## Decision
We will <choice> because <the one or two reasons that mattered most>.

## Consequences
- **We gain:** <...>
- **We accept:** <the real cost or risk>
- **We must now:** <follow-up work and owner>

## Look again when
<A trigger, for example "more than 50 services" or "the preview becomes generally available".>

---
**Example.** *We will use Container Apps for the shop because the team has no Kubernetes operators. We accept less control over networking. Look again when we run more than 20 services or need a custom operator.*
