# Projects

Every app is a project in `projects/<project-name>/`. Names are lowercase, with words separated by hyphens.

## Structure

```
projects/<project-name>/
  CLAUDE.md            AI instructions for this project
  .gitignore           what is not versioned
  app/                 source code
  build/               build output, never versioned
  docs/                the project's memory
    brief.md           Product
    spec.md            Product
    design.md          Designer
    architecture.md    Architect
    decisions.md       coordinator, records the decisions
    status.md          coordinator
    rounds/NN-title/   coordinator, except assignments written by the roles
      request.md
      assignment-<document>.md
      questions.md
      review-<document>-<attempt>.md
```

A new project starts as a copy of `method/templates/project/`. The other documents are created when needed.

## What is global and what is not

| Level | Contains | Where |
|---|---|---|
| Method | Roles, cycle, review: the same for everyone | `method/`, `.claude/` |
| Standards | Technical and design choices recommended to all | `method/standards/`, to be created with the first standard |
| Project | Requirements, design, architecture, decisions, status | `projects/<project-name>/` |

- A project may depart from a standard by writing the reason in `decisions.md`. The method does not change for a single project.
- Whoever works on a project neither reads nor edits the others.
- A solution that is useful elsewhere is proposed as a standard. The user approves it.

## Build output

Everything that is generated and can be recreated goes into `build/`. If a tool insists on writing elsewhere, its path is added to the project's `.gitignore`, never to one in the root.

## Git

Today there is a single repository, the root one, and projects are versioned there. In the future a project may get its own. To keep that possible at any time:

- A project's files do not use paths that leave its folder. The method is mentioned by name, without links.
- A project's code does not import code from other projects or from `method/`.
- A commit concerns a single project or the method, not both.

When a project gets its own repository it stays in `projects/<project-name>/`: roles and commands will keep finding it in the same place. Claude Code is always opened from the root.
