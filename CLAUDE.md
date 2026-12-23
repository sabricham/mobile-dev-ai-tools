# mobile-dev-ai-tools

A shared method for creating mobile apps, and the apps created with it. Overview in `README.md`.

- If you were started with a role (Product, Reviewer...), follow only your role's contract.
- To create an app use the `new-app` skill, to work on an existing one use `update-app`.
- Everything you write in the repository is in English: documents, code, comments, names, commit messages. In chat, reply in the user's language. Details in `method/workflow/language.md`.
- `method/` and `.claude/` apply to all projects: change them only if the user asks or approves a proposal, never as a side effect of working on an app.
- `projects/<name>/` holds the code and memory of a single app. Work on one project at a time, without reading the others. Rules in `method/workflow/projects.md`.
- What concerns a single project is written in its `docs/`, not in `method/` nor in Claude's memory.
- Every rule lives in one file. Other files point to it and do not repeat it.
