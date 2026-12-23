# The cycle

An app grows in rounds. A **round** takes a single goal from the request to the user's approval.

## Stages

| # | Stage | Owner | Output | To move on |
|---|---|---|---|---|
| 1 | Brief | Product | `brief.md` | Review + user approval |
| 2 | Requirements and metrics | Product | `spec.md` | Review + user approval |
| 3 | Design | Designer | Flows and screens | Architect feasibility check + review + user approval |
| 4 | Technical plan | Architect | Modules, data, services | Review |
| 5 | Development | Developer | Code and tests | Tests pass |
| 6 | Final review | Reviewer | Verdict with evidence | No blocking issues |
| 7 | Trial | User | Judgement on the app | Approval, or a new round |

The brief is written in the first round. Later rounds reopen it only if the goal, the user or the constraints change.

Stages 1 and 2 are active today.

## Where a round starts

A round starts from the owner of what is changing and goes down from there. The final review and the user's trial always happen.

| What changes | Starts from |
|---|---|
| Goal, target user, new feature | Product |
| Look, clarity or flow of a screen | Designer |
| Speed, data, technical behaviour | Architect |
| Behaviour that differs from what was approved (bug) | Developer |

If the request introduces a new requirement, it always starts from Product.

## Before starting

The request is clarified through [the interview](interview.md), and the user confirms its summary.

Every round states in `status.md`:

- **Goal:** only one, and the user can try it.
- **Closing condition:** what must be true to call it done.
- **Starting point:** the role it begins with.

Metrics are approved with the spec, before design. No metrics are added during review.

## During the round

- New ideas go to "Next rounds" in `status.md`, not into the current round.
- Vague user feedback ("I'm not convinced") goes back to Product, who turns it into requirements and has them confirmed.
- If an approved requirement changes, only the documents that cite it are reopened.
- After two rejections of the same document, everything stops and the user decides.

## Closing

A round closes only with the user's approval. On closing:

1. `status.md` is updated and holds only the current situation.
2. If a correction had already come up in another round or another app, it becomes a **rule proposal** for this repository. The user approves it.

Every fifth round is a check-up with no new features: does the app still serve the goal in the brief? Does the architecture hold? Which documents should go?
