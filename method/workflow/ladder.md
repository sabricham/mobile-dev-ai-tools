# The ladder

**User → Product → Designer → Architect → Developer**

The **Reviewer** sits outside the ladder. The **coordinator** is the session the user talks to: it starts the roles and delivers the documents, without deciding on their content. Its procedure is in [coordinator.md](coordinator.md).

## Who decides what

Several roles may read the same information. Every decision and every file has a single owner.

| Role | Decides | Does not decide |
|---|---|---|
| Product | What the app does, for whom, with which metrics | Look, technologies |
| Designer | How it looks and is used, what the user sees in each state | Requirements, internals |
| Architect | Module boundaries, data, services, technologies | Requirements, look |
| Developer | The inside of each module, the tests | Module boundaries, requirements |
| Reviewer | Whether a piece of work passes or goes back | How to fix it |

Whoever finds an error in someone else's file reports it and does not fix it.

## What a role reads

Only files from the method and from its own project:

1. Its assignment.
2. `brief.md`, the page shared by everyone.
3. The documents listed in the assignment, usually those of the step above.
4. A single original requirement, when in doubt.

## Downwards: the assignment

The role above writes the assignment using [the template](../templates/assignment.md). It says what to achieve, not how.

Requirements are cited by number (`R-12`) and never rewritten. Numbers do not change and are not reused, even after a removal.

| Prefix | Meaning | Defined in |
|---|---|---|
| `R-n` | Requirement | `spec.md` |
| `M-n` | Metric | `spec.md` |
| `A-n` | Assumption | The document that contains it |
| `Q-n` | Question | The round's `questions.md` |

## Upwards: questions

| Situation | What the role does |
|---|---|
| Within its scope and reversible | Decides and records it as an assumption |
| Touches someone else's scope | Asks, proposing a solution |
| Changes approved requirements, cost, time or privacy, or is irreversible | Asks the user |

Questions use [the template](../templates/question.md) and are delivered together. The coordinator takes them to the owner of the decision **without changing their meaning**, then resumes the role with the answer. Answers that still matter after the round go into the project's `decisions.md`.

## Sideways: review

The Reviewer receives the document, the assignment and the original sources: the request and the user's answers. It does not receive the producer's reasoning. Every review starts from scratch.
