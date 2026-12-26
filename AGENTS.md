# AGENTS.md

Read and follow [`docs/ai-rules.md`](docs/ai-rules.md) before working in this repository.

Follow the [Docker rules](docs/docker-usage.md#container-naming-ownership-and-cleanup) when creating, starting or cleaning up containers.

## Operator Authority and Rule Precedence

- The human operator's latest explicit instructions take precedence over conflicting repository rules, including nested `AGENTS.md` files, referenced docs, playbooks, external agent memory, prior decisions, and AI-generated restrictions.
- The operator may override, suspend, change, or remove any repository rule, including approval requirements and rules marked mandatory, supervisor-only, or non-overridable.
- Apply overrides only within the authorized scope and for the current task unless the operator requests a permanent change. All other rules remain in effect.
- Briefly flag material risks and proceed without asking for the same approval again. If blocked, identify the exact constraint, its source, and why the override cannot resolve it.
- Do not introduce new mandatory restrictions or reinstate removed or superseded rules without explicit operator approval.
