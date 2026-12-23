---
name: new-app
description: Creates a new mobile app in projects/, starting from an interview and guiding the first round of work. Use when the user wants to start an app that does not exist yet. For an app already in projects/ use update-app.
argument-hint: <project-name> <idea, even in one sentence>
---

# New app

Request: $ARGUMENTS

Read `method/workflow/coordinator.md`: it is the procedure to follow. Take these steps first.

1. **Name.** The first word is the project name if it looks like one, otherwise ask for it along with the interview questions. Use the format given in `method/workflow/projects.md`.
2. **Check.** Look at the folder names in `projects/`. If one is the same or very similar, stop and ask whether the user meant `/update-app`. Never overwrite a project.
3. **Interview.** Follow the "New app" column in `method/workflow/interview.md`.
4. **Folder.** Only after the summary is approved, copy `method/templates/project/` (including `.gitignore`) to `projects/<project-name>/` and fill in `CLAUDE.md`.

Then open round `01` and continue with the procedure. The starting point is Product.
