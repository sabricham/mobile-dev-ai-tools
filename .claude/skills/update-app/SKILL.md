---
name: update-app
description: Works on an app already in projects/, to add or change features, give feedback, fix a bug or resume an open round. For an app that does not exist yet use new-app.
argument-hint: <project-name> [what to change]
---

# Update app

Request: $ARGUMENTS

Read `method/workflow/coordinator.md`: it is the procedure to follow. Take these steps first.

1. **Project.** It must exist in `projects/`. If it is missing or the name is ambiguous, show the existing ones and ask which. Do not create a project from here: that is what `/new-app` is for.
2. **Status.** Read the project's `CLAUDE.md`, `docs/status.md` and `docs/brief.md`.
3. **Open round.** If there is one:
   - with no new request, resume from the stage shown in `status.md`, without repeating the interview;
   - if the request concerns that round, treat it as a change to the document in progress;
   - if it concerns something else, ask whether to postpone it to the next rounds or close the current one.
4. **New round.** If none is open, run the interview with the "Change" or "Bug" column in `method/workflow/interview.md`. Use what the project's documents already say, without asking again. If there is no request, ask what the user wants to change and offer the items in "Next rounds".

Then open the round with the next number and continue with the procedure.
