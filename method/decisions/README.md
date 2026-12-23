# Decisions about the method

Decisions about a single app live in `docs/decisions.md` of its project.

## Taken (2026-12-23)

| Decision | Why |
|---|---|
| Start from scratch, without deriving conventions from earlier apps | User's choice |
| Whoever validates is not who produced | An outside point of view is less biased |
| Roles on a ladder, each seeing the step above and the step below | Less context to know, clear responsibilities |
| A shared page, and numbered requirements that are never rewritten | They prevent a game of telephone between the steps |
| The hierarchy lives in the files; the coordinator starts roles one at a time | Easier to control; nested agents have a depth limit |
| Work in rounds, with the user's approval | A quality product does not come without intervention |
| A round starts from the owner of what is changing | A small change should not involve everyone |
| The user judges final quality; metrics are approved before design | Whoever does the work must know the target |
| Method in `method/`, apps in `projects/` with their own code and memory | Decisions and architecture differ for each app |
| A single git repository for now; every project must be detachable | User's choice: each project may get its own in the future |
| Two commands, `/new-app` and `/update-app`, with the same procedure | Different questions, and a mistyped name does not create an app |
| An interview before every round; problem and result must come from the user | A vague request costs less when clarified early |
| Everything in the repository is in English, chat is free | User's choice |

Processes can change: edit the rule and update this page.

## Open

| Question | Needed by |
|---|---|
| Recommended platforms: Android, iOS or both from the start? | Before the Architect |
| Recommended stack and backend for all projects | Before the Architect |
| Own apps to monetise, client work or both? | Before the growth playbooks |
| In a conflict, does speed, perceived quality or cost win? | The first app: for now the brief says so |

## To measure in the trial

Product + Reviewer compared with a single agent on the same idea: errors found, questions that reached the user, corrections needed, usage. If the two roles do no better, simplify before adding others.
