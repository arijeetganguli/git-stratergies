# Distributed and multi-time-zone teams

Time zones change the cost of waiting for reviews; they do not make a branch strategy inherently different. The goal is to make work small, visible, and safe to hand off asynchronously.

## Starting recommendation

Use short-lived topic branches and a protected trunk, with clear review ownership and written pull-request context. Avoid requiring a specific person to be online for routine integration. For teams with sufficient automation and collaboration practices, direct trunk integration can also work.

## Practices that help

- Open proposals early and describe purpose, risk, test evidence, and open questions.
- Keep changes narrow enough that one reviewer can understand the behavior.
- Use CODEOWNERS or equivalent ownership rules with backup reviewers.
- Make checks reproducible and report failures clearly.
- Agree on review service expectations across working hours; do not assume immediate responses.
- Use feature flags or staged interfaces to avoid blocking parallel work on unfinished functionality.

## Drawbacks and alternatives

- Pull-request review supports asynchronous work but may create overnight queues. Add reviewer coverage and improve change size before adding an integration branch.
- Long-lived branches can let people work independently for a while but tend to increase integration conflict and make handoffs harder.
- Direct commits reduce review wait for trusted teams but reduce the explicit asynchronous review boundary. Use only where acceptable for the change risk and organizational policy.

## Handoff rule

A branch should be understandable by another teammate without private context: include a useful description, current status, checks run, known risks, and the next step. Do not leave an unreviewed deployment or release action dependent on an absent person's local state.
